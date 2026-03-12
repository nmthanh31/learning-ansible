# Sử dụng Hardening với Ansible

---

## Mục Lục

- [I. Lý thuyết liên quan](#i)
  - [1. Hardening là gì?](#1)
  - [2. Các cấp Hardening](#2)
- [II. Câu hình Hardening với Ansible cơ bản](#ii)

---

## <a name="i">I. Lý thuyết liên quan</a>

### <a name="1">1. Hardening là gì?</a>

Hardening là quá trình bảo mật một thống bằng cách giảm thiểu bề mặt tấn công (Attack Surface).

- Một hdh hoặc phần mềm khi mới cài đặt thường đi kèm với nhiều tính năng, dịch vụ mặc định để người dùng dễ sử dụng. Tuy nhiên, càng nhiều tính năng thừa thì càng nhiều lỗ hổng. Hardening là việc loại bỏ những thứ không cần thiết và thắt chặt cấu hình để kẻ tấn công khó xâm nhập hơn

### <a name="2">2. Các cấp Hardening</a>

#### Kernel Tuning (Tối ưu nhân hệ điều hành):

- Chống lại các kiểu tấn công mạng cơ bản (như SYN Flood) thông qua tcp_syncookies.

- Vô hiệu hóa tính năng chuyển tiếp gói tin (ip_forward) để tránh server bị lợi dụng làm router trung gian.

- Tối ưu quản lý bộ nhớ và tài nguyên hệ thống.

#### SSH Hardening (Gia cố kết nối từ xa):

- Đây là cửa ngõ chính vào server. Chúng ta sẽ vô hiệu hóa đăng nhập bằng root và tắt xác thực bằng mật khẩu (chỉ cho phép dùng SSH Key).

- Giới hạn số lần thử đăng nhập và thời gian chờ để chống Brute-force.

#### Package Baseline (Thiết lập gói phần mềm cơ bản):

- Đảm bảo các công cụ quản trị và bảo mật cần thiết (như curl, htop, vim) luôn hiện diện để phục vụ việc giám sát và ứng cứu sự cố.

#### Service Hardening (Quản lý dịch vụ):

- Tắt và vô hiệu hóa các dịch vụ không cần thiết (như dịch vụ in ấn cups, dịch vụ quảng bá mạng avahi-daemon) để giảm thiểu số lượng tiến trình chạy ngầm có khả năng bị khai thác.

## <a name="ii">II. Cấu hình Hardening với Ansible cơ bản</a>

#### Bước 1: Cài đặt Nginx (Chỉ cần cài trên Control Node [tại đây](/docs/ansible-install.md))

#### Bước 2: Cấu hình SSH key

- Tạo key và copy key:

```bash
ssh-keygen
ssh-copy-id nmthanh@10.1.1.131
```

- Test ssh => Phải login không hỏi password

```bash
ssh nmthanh@10.1.1.131
```

#### Bước 3: Tạo thư mục lưu trữ và file inventory

- Tạo inventory

```bash
mkdir ansible-dir
vi inventory

# Cấu hình inventory
[webserver]
web01 ansible_host=10.1.1.131 ansible_user=nmthanh ansible_become_password=1234
```

- Test:

```bash
ansible all -i inventory -m ping

# Kết quả
[WARNING]: Host 'web1' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.20/reference_appendices/interpreter_discovery.html for more information.
web1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
```

#### Bước 4: Tạo role

```bash
ansible-galaxy init linux_hardening_baseline

# Câu lệnh sẽ tạo ra thư mục lưu playbook mà Ansible có thể đọc
linux_hardening_baseline/
├── defaults/ #Chứa các biến mặc định có ưu tiên thấp nhất.
├── vars/ #Chứa các biến có ưu tiên cao hơn và ít khi thay đổi.
├── tasks/ #liệt kê tất cả các bước thực hiện.
├── handlers/ #Chứa các tác vụ chỉ chạy khi có sự thay đổi (notify).
├── templates/ #Chứa các file cấu hình mẫu sử dụng ngôn ngữ Jinja2
├── files/ #Chứa các file tĩnh sẽ được copy nguyên bản sang server mục tiêu.
├── meta/ #Chứa các thông tin về Role như tác giả, giấy phép và các Role phụ thuộc (dependencies).
└── README.md
```

### Kernel Tuning

#### Bước 5: Khai báo biến trong `defaults/main.yml`

```bash
sysctl_settings:
  net.ipv4.tcp_syncookies: 1
  net.ipv4.ip_forward: 0
  vm.swappiness: 10
  fs.file-max: 200000
  kernel.pid_max: 65535
```

#### Bước 6: Tạo task kernel trong `tasks/kernel.yml`

```bash
-   name: Aplly sysctl settings
    ansible.posix.sysctl:
        name: "{{ item.key }}"
        value: "{{ item.value }}"
        state: present
        reload: yes
    loop: "{{ sysctl_settings | dic2items }}"
```

#### Bước 7: Import vào `tasks/main.yml`

```bash
- import_tasks: kernel.yml
```

### SSH Hardening

#### Bước 8: Tạo template `templates/sshd_conf.j2`

```bash
Port 22
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

#### Bước 9: Tạo task SSH `tasks/ssh.yml`

```bash
- name: Deploy sshd config
  template:
    src: sshd_config.j2
    dest: /etc/ssh/sshd_config
    owner: root
    group: root
    mode: '0600'
  notify: restart ssh
```

#### Bước 10: Tạo handler `handlers/main.yml`

```bash
-   name: restart ssh
    service:
        name: sshd
        state: restarted
```

#### Bước 11: Import vào `tasks/main.yml`

```bash
- import_tasks: ssh.yml
```

### Package Baseline

#### Bước 12: Tạo task package `tasks/packages.yml` và import vào main

```bash
-   name: Install baseline packages
    package:
        name:
            - vim
            - curl
            - wget
            - htop
        state: present


# Import vào main
- import_tasks: packages.yml
```

### Disable Services

#### Bước 13: Khai báo services `defaults/main.yml`

```bash
disabled_services:
  - cups
  - avahi-daemon
```

#### Bước 14: Task disable service `tasks/services.yml`

```bash
- name: Disable unused services
  service:
    name: "{{ item }}"
    state: stopped
    enabled: no
  loop: "{{ disabled_services }}"

# import vào main
- import_tasks: services.yml
```

### Viết playbook triển khai

#### Bước 15: Tạo site:

```bash
- hosts: all
  become: yes
  roles:
    - linux_hardening_baseline
```

### Test

- Chạy lần: `ansible-playbook -i inventory site.yml`
  ![result](/imgs/result.png)

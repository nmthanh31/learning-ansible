# Cấu trúc và Triển khai Ansible Project 

## I. Cấu hình Ansible (ansible.cfg)

### 1. Thứ tự ưu tiên tìm file cấu hình

Ansible sẽ tìm file ansible.cfg theo thứ tự sau (file tìm thấy đầu tiên sẽ được sử dụng):

Project Directory: File nằm trong thư mục hiện tại của project (Khuyên dùng để kiểm soát cấu hình theo từng dự án).

User Home: ~/.ansible.cfg.

System Default: /etc/ansible/ansible.cfg.

### 2. Cấu trúc và Giải thích Chi tiết
```bash
[defaults]
# Đường dẫn đến file inventory mặc định
inventory = ./inventory
# User SSH mặc định nếu không khai báo trong playbook
remote_user = ubuntu
# Thư mục chứa các roles để tái sử dụng code
roles_path = ./roles
# False để bỏ qua kiểm tra SSH fingerprint (nên bật lại khi lên Production)
host_key_checking = False
# Không tạo file .retry khi playbook chạy lỗi
retry_files_enabled = False
# Thời gian chờ phản hồi SSH (giây)
timeout = 30
# Số lượng host được xử lý song song cùng một lúc
forks = 10

# Cấu hình thu thập thông tin hệ thống (Facts)
# implicit (mặc định); smart (tối ưu hơn); explicit (chỉ gather khi khai báo)
gathering = smart
fact_caching = jsonfile
fact_caching_connection = .ansible_cache

[privilege_escalation]
# Cho phép leo thang đặc quyền (sudo)
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

## II. Quản lý Inventory

### 1. Dạng INI (Truyền thống)
```bash
[web]
192.168.1.10
192.168.1.11

[db]
192.168.1.20

[all:vars]
ansible_user=ubuntu
```

### 2. Dạng YAML (Chuẩn hiện đại)
```bash
all:
  children:
    web:
      hosts:
        192.168.1.10:
        192.168.1.11:
    db:
      hosts:
        192.168.1.20:
```

## III. Playbook và Role

### 1. Cấu trúc Playbook cơ bản

Playbook đóng vai trò điều phối: Chọn host, thiết lập quyền và gọi role.
```bash
---
- hosts: all
  become: yes
  vars:
    package_name: nginx

  tasks:
    - name: Install package
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

# Khi sử dụng role:
- hosts: all
  become: yes
  roles:
    - linux_hardening_baseline
```

### 2. Cấu trúc Role Chuẩn
```bash
roles/
└── linux_hardening_baseline/
    ├── defaults/    # Biến mặc định (ưu tiên thấp nhất)
    ├── vars/        # Biến cố định (ưu tiên cao hơn defaults)
    ├── tasks/       # Logic thực thi chính
    ├── handlers/    # Chạy khi được notify
    ├── templates/   # File cấu hình động (.j2)
    ├── files/       # File tĩnh
    ├── meta/        # Khai báo phụ thuộc (dependencies)
    └── README.md    # Hướng dẫn sử dụng role
```

## IV. Cách viết các file quan trọng trong Role

### 1. Logic chính (tasks/main.yml)

Luôn sử dụng biến thay vì hardcode giá trị.
```bash
---
- name: Install baseline packages
  ansible.builtin.package:
    name: "{{ baseline_packages }}"
    state: present

- name: Disable unwanted services
  ansible.builtin.service:
    name: "{{ item }}"
    state: stopped
    enabled: no
  loop: "{{ disabled_services }}"

- name: Configure SSH from template
  ansible.builtin.template:
    src: sshd_config.j2
    dest: "{{ ssh_config_path }}"
  notify: Restart SSH
```

### 2. Trình xử lý (handlers/main.yml)
```bash
---
- name: Restart SSH
  ansible.builtin.service:
    name: ssh
    state: restarted
```

### 3. Quản lý biến

defaults/main.yml: baseline_packages: [vim, curl, wget], disabled_services: [telnet, cups], ssh_port: 22.

vars/main.yml: ssh_config_path: /etc/ssh/sshd_config.

### 4. Template động (templates/sshd_config.j2)
```bash
Port {{ ssh_port }}
PermitRootLogin no
PasswordAuthentication no
```

### 5. File tĩnh (files/)
```bash
- name: Copy banner
  ansible.builtin.copy:
    src: banner.txt
    dest: /etc/issue
```

## V. Nguyên tắc và Flow thực thi

### 1. Nguyên tắc viết Role chuẩn

Không hardcode: Luôn dùng biến.

Tách biệt: Tách task thành nhiều file nếu quá lớn.

Handlers: Dùng handler thay vì restart trực tiếp để tối ưu.

Idempotency: Chạy playbook 2 lần để kiểm tra tính bất biến (không có thay đổi ở lần 2).

### 2. Flow thực thi của Ansible

Load ansible.cfg.

Load inventory.

Xác định host mục tiêu.

Gather facts (Thu thập thông tin hệ thống).

Load role.

Load defaults -> vars.

Thực thi tasks.

Nếu có notify -> Chạy handlers.

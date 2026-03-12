# Cấu hình triển khai web tĩnh kèm Linux Hardening với Ansible

---

## Mục lục

- [I. Tổng quan bài lab](#i)
  - [1. Mục tiêu kiến trúc](#1)
  - [2. Kiến trúc hệ thống](#2)
- [II. Cấu hình chi tiết](#ii)

---

## <a name="i">I. Tổng quan bài lab</a>

---

### <a name="1">1. Mục tiêu kiến trúc</a>

Bài lab mô phỏng môi trường production nhỏ:

- Quản lý hạ tầng bằng code IaC
- Tự động hóa cấu hình
- Triển khai qua CI/CD
- Harden Linux và tuning kernel
- Triển khai webserver với NGINX
- Đảm bảo idempotency

### <a name="2">2. Kiến trúc hệ thống</a>

![flow](/imgs/flow-cicd.png)

Giải thích theo luồng

1. Developer push code.

2. GitLab trigger pipeline.

3. Pipeline validate (lint, syntax check).

4. Gọi Ansible để deploy.

5. Ansible SSH sang VM2.

6. VM2 update Nginx hoặc static content.

7. Kết quả trả ngược về pipeline.

---

## <a name="ii">II. Cấu hình chi tiết</a>

---

Ở bài lab này, sử dụng 2 VM Ubuntu 24.04 để thực hiện. Và cấu hịn repo git như sau:

```bash
ansible-cicd/                         # Root project (CI/CD + Ansible automation)
├── ansible/                          # Thư mục chứa toàn bộ Ansible code
│   ├── inventories/                  # Quản lý danh sách server
│   │   └── inventory                 # File khai báo host, group, user SSH
│   │
│   ├── playbooks/                    # Nơi chứa playbook chính
│   │   └── site.yml                  # Playbook entrypoint (gọi các roles)
│   │
│   ├── roles/                        # Chứa các role tách biệt theo chức năng
│   │   │
│   │   ├── linux_baseline/           # Hardening + baseline OS
│   │   │   ├── defaults/             # Biến mặc định (có thể override)
│   │   │   │   └── main.yml
│   │   │   ├── handlers/             # Task chạy khi có notify (restart service)
│   │   │   │   └── main.yml
│   │   │   ├── tasks/                # Logic chính của role
│   │   │   │   ├── firewall.yml      # Cấu hình firewall
│   │   │   │   ├── main.yml          # Entry task file
│   │   │   │   ├── ssh.yml           # SSH hardening
│   │   │   │   └── sysctl.yml        # Kernel tuning
│   │   │   └── templates/            # File template Jinja2
│   │   │       └── sshd_config.j2    # Template cấu hình SSH
│   │   │
│   │   ├── nginx/                    # Role cài đặt & cấu hình Nginx
│   │   │   ├── defaults/
│   │   │   │   └── main.yml
│   │   │   ├── handlers/
│   │   │   │   └── main.yml
│   │   │   ├── tasks/
│   │   │   │   ├── config.yml        # Cấu hình nginx
│   │   │   │   ├── install.yml       # Cài đặt nginx
│   │   │   │   └── main.yml
│   │   │   └── templates/
│   │   │       ├── nginx.conf.j2     # Template cấu hình chính
│   │   │       └── site.conf.j2      # Virtual host config
│   │   │
│   │   └── website/                  # Role deploy website
│   │       ├── defaults/
│   │       │   └── main.yml
│   │       └── tasks/
│   │           └── main.yml          # Copy source website lên server
│   │
│   └── ansible.cfg                   # Cấu hình Ansible (control node only)
│
├── scripts/                          # Script hỗ trợ (nếu có)
│
├── website/                          # Source code website (HTML/CSS/JS)
│
└── .gitlab-ci.yml                    # Pipeline CI/CD (Runner = Control Node)
```

Giải thích:

- roles tách chức năng
- playbooks chỉ orchestration
- website tách khỏi ansible để mô phỏng artifact

### Cài đặt các công cụ cần thiết

- #### Cài đặt GitLab-CE ([tại đây](https://docs.gitlab.com/install/package/ubuntu/?tab=Community+Edition))

- #### Cài đặt Ansible trên VM1 ([tại đây](/docs/ansible-install.md))

### Xây dựng role theo từng chức năng:

#### Chức năng Linux Harden trong role linux_baseline

- Khai báo các biến trong `linux_baseline/default`

```yml
# file default/main.yml
# Tối ưu nhân Kernel cho Web Server
sysctl_settings:
  net.core.somaxconn: 65535 # Tăng hàng đợi kết nối
  vm.swappiness: 10 # Hạn chế dùng RAM ảo (Swap)

# Các công cụ tối thiểu cần có
packages_baseline: [vim, curl, wget, ufw]
```

- khai báo tasks trong `linux_baseline/tasks`
  - file thực thi kernel tunning

  ```yml
  # file thực thi kernel tunning
  - name: Apply sysctl settings
    sysctl:
      name: "{{item.key}}"
      value: "{{item.value}}"
      state: present
      reload: yes
    loop: "{{ sysctl_settings | dict2items }}"
  ```

  - file thực thi cấu hình ssh

  ```yml
  # file thực thi ssh
  - name: Deploy SSH config
    ansible.builtin.template:
      src: sshd_config.j2
      dest: /etc/ssh/sshd_config
      owner: root
      group: root
      mode: "0600"
    notify: Restart ssh
  ```

  ```yml
  # file template config ssh
  Port 22
  PermitRootLogin no
  PasswordAuthentication no
  MaxAuthTries 3
  ClientAliveInterval 300
  ClientAliveCountMax 2
  ```

  ```yml
  # file handlers của ssh
  - name: Restart ssh
  service:
    name: ssh
    state: restarted
  ```

  - file thực thi cấu hình firewall

  ```yml
  # file thực thi mở port firewall
  - name: Allow SSH
  ufw:
    rule: allow
    port: 22

  - name: Allow HTTP
    ufw:
      rule: allow
      port: 80

  - name: Enable UFW
    ufw:
      state: enabled

  ```

  - import các file task vào `main.yml`

  ```yml
  - import_tasks: sysctl.yml
  - import_tasks: ssh.yml
  - import_tasks: firewall.yml
  ```

#### Chức năng cài đặt và cấu hình Nginx

- Khai báo các biến trong `nginx/default`

```yml
nginx_worker_connections: 4096 #So connect cung mot luc
nginx_worker_processes: auto #so processes cùng với số core

nginx_listen_port: 80 #Cổng nginx lắng nghe
nginx_server_name: _ #Server name đang lắng nghe
nginx_root: /var/www/company #Thư mục root
```

- Khai báo cách task trong `nginx/tasks`
  - Task đầu tiên là cái đặt nginx `nginx/tasks/install.yml`

  ```yml
  - name: Install Nginx # Tên tasks
    apt: # Quản lý cài đặt gói
      name: nginx # Tên gói
      state: present # Trạng thái gói - present: hiện có
      update_cache: yes # lưu trữ bộ đệm: có

  - name: Ensure nginx is enable # Tên tasks
    service: # Quản lý dịch vụ
      name: nginx # tên dịch vụ
      enabled: yes # đã enabled chưa
  ```

  - Task tiếp theo là cấu hình nginx `nginx/tasks/config.yml`

  ```yml
  - name: Deploy main nginx config
    template:
      src: nginx.conf.j2 # ==> templates
      dest: /etc/nginx/nginx.conf
      owner: root
      group: root
      mode: `0644`
    notify: Reload nginx # ==> Handlers

  - name: Deploy site config
    template:
      src: site.conf.j2 # ==> templates
      dest: /etc/nginx/sites-available/company.conf
    notify: Reload nginx # ==> Handlers

  - name: Enable site
    file:
      src: /etc/nginx/sites-available/company.conf
      dest: /etc/nginx/sites-enabled/company.conf
      state: link
    notify: Reload nginx # ==> Handlers

  - name: Delete default enabled site
    file:
      path: /etc/nginx/sites-enabled/default
      state: absent
    notify: Reload nginx # ==> Handlers

  - name: Ensure nginx is running
    service:
      name: nginx
      state: started
  ```

  - Tập hợp các task rồi import vào `nginx/tasks/main.yml`

  ```yml
  - import_tasks: install.yml

  - import_tasks: config.yml
  ```

- Viết Template
  - Viết template trong `nginx/templates/nginx.conf.j2`

  ```j2
  user www-data
  worker_processes {{ nginx_worker_proccesses }};

  event {
    worker_connections {{ nginx_worker_connections }}
    multi_accept on;
  }

  http {
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;

    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    include /etc/nginx/con.f/*.conf;
    include /etc/nginx/sites-enabled/*;
  }
  ```

  - Viết template trong `nginx/templates/site.conf.j2`

  ```j2
  server {
    listen {{ nginx_listen_port }};
    server_name {{ nginx_server_name }};

    root {{ nginx_root }};
    index index.html;

    location / {
      try_file $uri $uri/ =404;
    }

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
  }
  ```

- Viết Handlers xử lý khi notify:

```yml
- name: Reload nginx
  service:
    name: nginx
    state: reloaded
```

#### Chức năng đẩy một website tĩnh

- Khai báo biến trong `website/default/main.yml`

```yml
web_root: /var/www/company
website_artifact_path: "{{ playbook_dir }}/../../website/index.html"
```

- Viết file task trong `website/tasks/main.yml`

```yml
- name: Create web root directory
  file:
    path: "{{ web_root }}"
    state: directory
    owner: www-data
    group: www-data
    mode: "0755"

- name: Deploy website artifact
  copy:
    src: "{{ website_artifact_path }}"
    dest: "{{ web_root }}/index.html"
    owner: www-data
    group: www-data
    mode: "0644"
```

- Lưu file html website vào `website/index.html`

### Xây dựng pipeline và đẩy lên gitlab ci

- Viết file `.gitlab-ci.yml`

```yml
stages:
  - prepare
  - deploy

variables:
  ANSIBLE_CONFIG: ansible/ansible.cfg

before_script:
  - chmod +x scripts/install-ansible.sh

install_ansible:
  stage: prepare
  script:
    - ./scripts/install-ansible.sh
    - ansible --version

deploy:
  stage: deploy
  script:
    - cd ansible
    - ansible-playbook -i ./inventories/inventory ./playbooks/site.yml
```

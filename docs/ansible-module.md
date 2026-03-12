
Dưới đây là **các module phổ biến của Ansible**, kèm **mục đích của module + các key thường dùng**. Chỉ tập trung vào các module dùng nhiều trong automation hệ thống.

---

# 1. package

**Mục đích**

Quản lý cài đặt phần mềm theo cách **generic**, tự động chọn backend (`apt`, `yum`, `dnf`…).

Dùng khi muốn playbook **đa distro**.

```yaml
- name: Install package
  package:
    name: nginx
    state: present
```

Key thường dùng:

| Key     | Ý nghĩa                |
| ------- | ---------------------- |
| `name`  | tên package            |
| `state` | trạng thái package     |
| `use`   | ép dùng backend cụ thể |

`state` thường dùng:

* `present` → cài nếu chưa có
* `absent` → gỡ
* `latest` → update

Ví dụ:

```yaml
package:
  name:
    - nginx
    - git
  state: present
```

---

# 2. apt

**Mục đích**

Quản lý package trên **Debian/Ubuntu**.

```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
    update_cache: true
```

Key thường dùng:

| Key                | Ý nghĩa          |
| ------------------ | ---------------- |
| `name`             | package          |
| `state`            | trạng thái       |
| `update_cache`     | update apt cache |
| `cache_valid_time` | thời gian cache  |
| `deb`              | cài file `.deb`  |

Ví dụ cài file `.deb`:

```yaml
apt:
  deb: /tmp/app.deb
```

---

# 3. service

**Mục đích**

Quản lý service của hệ thống (start, stop, restart).

```yaml
- name: Start nginx
  service:
    name: nginx
    state: started
    enabled: true
```

Key thường dùng:

| Key       | Ý nghĩa            |
| --------- | ------------------ |
| `name`    | tên service        |
| `state`   | trạng thái service |
| `enabled` | enable khi boot    |

Các state phổ biến:

* `started`
* `stopped`
* `restarted`
* `reloaded`

---

# 4. systemd

**Mục đích**

Quản lý service khi hệ thống dùng **systemd** (Linux hiện đại).

Có nhiều option hơn `service`.

```yaml
systemd:
  name: nginx
  state: restarted
  daemon_reload: true
```

Key thường dùng:

| Key             | Ý nghĩa        |
| --------------- | -------------- |
| `name`          | service name   |
| `state`         | trạng thái     |
| `enabled`       | enable boot    |
| `daemon_reload` | reload systemd |

Dùng khi:

* thay đổi unit file
* cần reload daemon.

---

# 5. file

**Mục đích**

Quản lý **file system object**:

* file
* directory
* symlink
* permission

```yaml
file:
  path: /opt/app
  state: directory
  owner: app
  group: app
  mode: "0755"
```

Key thường dùng:

| Key     | Ý nghĩa             |
| ------- | ------------------- |
| `path`  | đường dẫn           |
| `state` | loại object         |
| `owner` | owner               |
| `group` | group               |
| `mode`  | permission          |
| `src`   | source khi tạo link |

`state` phổ biến:

* `file`
* `directory`
* `link`
* `absent`

---

# 6. copy

**Mục đích**

Copy **file tĩnh** từ control node sang target host.

```yaml
copy:
  src: app.conf
  dest: /etc/app/app.conf
  owner: root
  mode: "0644"
```

Key thường dùng:

| Key      | Ý nghĩa        |
| -------- | -------------- |
| `src`    | file local     |
| `dest`   | file remote    |
| `owner`  | owner          |
| `group`  | group          |
| `mode`   | permission     |
| `backup` | backup file cũ |
| `force`  | overwrite      |

Dùng khi file **không cần variable**.

---

# 7. template

**Mục đích**

Deploy file cấu hình **có variable** thông qua Jinja2 template.

```yaml
template:
  src: nginx.conf.j2
  dest: /etc/nginx/nginx.conf
```

Key thường dùng:

| Key     | Ý nghĩa     |
| ------- | ----------- |
| `src`   | template    |
| `dest`  | file output |
| `owner` | owner       |
| `group` | group       |
| `mode`  | permission  |

Ví dụ template:

```
listen {{ nginx_port }};
```

---

# 8. user

**Mục đích**

Quản lý user hệ thống.

```yaml
user:
  name: app
  shell: /bin/bash
  system: true
```

Key thường dùng:

| Key      | Ý nghĩa          |
| -------- | ---------------- |
| `name`   | username         |
| `uid`    | user id          |
| `group`  | primary group    |
| `groups` | secondary groups |
| `shell`  | shell            |
| `home`   | home directory   |
| `system` | system user      |
| `state`  | present / absent |

---

# 9. group

**Mục đích**

Quản lý group hệ thống.

```yaml
group:
  name: app
  state: present
```

Key thường dùng:

| Key     | Ý nghĩa          |
| ------- | ---------------- |
| `name`  | group name       |
| `gid`   | group id         |
| `state` | present / absent |

---

# 10. git

**Mục đích**

Clone hoặc update repository từ Git.

```yaml
git:
  repo: https://github.com/example/app.git
  dest: /opt/app
  version: main
```

Key thường dùng:

| Key       | Ý nghĩa        |
| --------- | -------------- |
| `repo`    | repository URL |
| `dest`    | thư mục clone  |
| `version` | branch/tag     |
| `force`   | force checkout |
| `update`  | pull update    |

---

# 11. command

**Mục đích**

Chạy command trực tiếp trên host.

Không hỗ trợ shell feature như pipe.

```yaml
command: nginx -t
```

Key thường dùng:

| Key       | Ý nghĩa                     |
| --------- | --------------------------- |
| `cmd`     | command                     |
| `chdir`   | working directory           |
| `creates` | skip nếu file tồn tại       |
| `removes` | chạy nếu file không tồn tại |

---

# 12. shell

**Mục đích**

Chạy shell command có:

* pipe
* redirect
* variable expansion

```yaml
shell: |
  echo hello >> /tmp/test.txt
```

Key thường dùng:

| Key          | Ý nghĩa           |
| ------------ | ----------------- |
| `cmd`        | shell command     |
| `chdir`      | working directory |
| `executable` | shell interpreter |

---

# 13. debug

**Mục đích**

In ra thông tin khi debug playbook.

```yaml
debug:
  var: my_variable
```

Key thường dùng:

| Key   | Ý nghĩa     |
| ----- | ----------- |
| `msg` | in message  |
| `var` | in variable |

---

# 14. set_fact

**Mục đích**

Tạo hoặc cập nhật biến runtime.

```yaml
set_fact:
  app_version: "1.0"
```

Key:

| Key          | Ý nghĩa       |
| ------------ | ------------- |
| `<var_name>` | variable name |
| `cacheable`  | cache fact    |

---

# 15. include_tasks / import_tasks

**Mục đích**

Chia nhỏ task file để role dễ quản lý.

```yaml
import_tasks: install.yml
```

Key:

| Key     | Ý nghĩa    |
| ------- | ---------- |
| `file`  | task file  |
| `apply` | apply tags |

---

# 16. Key chung của mọi task

Ngoài module, **task còn có các key chung**:

```yaml
- name: Install nginx
  package:
    name: nginx
    state: present
  become: true
  when: ansible_os_family == "Debian"
  register: result
  notify: Restart nginx
  tags:
    - install
```

Key phổ biến:

| Key        | Mục đích        |
| ---------- | --------------- |
| `name`     | mô tả task      |
| `become`   | chạy sudo       |
| `when`     | điều kiện       |
| `register` | lưu output      |
| `notify`   | trigger handler |
| `tags`     | group task      |
| `loop`     | lặp             |

---


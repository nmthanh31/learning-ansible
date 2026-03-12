# 1. Cấu trúc chuẩn của một file YAML trong role

Tất cả file `.yml` trong role nên theo format:

```yaml
---
# Mô tả ngắn gọn file làm gì

- name: <Task name rõ ràng>
  <module>:
    key: value
  when: <condition>        # nếu có
  register: <var_name>     # nếu cần
  notify: <handler_name>   # nếu có
  tags:
    - <tag_name>
```

Nguyên tắc:

* Bắt đầu bằng `---`
* Mỗi task phải có `name`
* Indent 2 spaces
* Không tab
* Không viết task vô danh

---

# 2. Cấu trúc chuẩn của tasks/main.yml

File này chỉ nên import task khác:

```yaml
---
# Entry point của role

- name: Precheck
  import_tasks: precheck.yml

- name: Install
  import_tasks: install.yml

- name: Configure
  import_tasks: configure.yml

- name: Service
  import_tasks: service.yml
```

Không nhét logic dài vào main.yml.

---

# 3. Cấu trúc file task con (ví dụ install.yml)

```yaml
---
# Cài đặt package

- name: Install package
  package:
    name: "{{ app_package_name }}"
    state: present
  become: true
  tags:
    - install
```

Chuẩn:

1. name
2. module
3. become (nếu cần)
4. when (nếu có)
5. register (nếu có)
6. notify (nếu có)
7. tags

---

# 4. Cấu trúc file có điều kiện

```yaml
---
- name: Install on Debian
  apt:
    name: "{{ app_package_name }}"
    state: present
  when: ansible_os_family == "Debian"

- name: Install on RedHat
  yum:
    name: "{{ app_package_name }}"
    state: present
  when: ansible_os_family == "RedHat"
```

Condition luôn nằm cùng cấp với module, không thụt vào trong module.

---

# 5. Cấu trúc handlers/main.yml

```yaml
---
# Handlers

- name: Restart app
  service:
    name: "{{ app_service_name }}"
    state: restarted
```

Handler không có `when` trừ khi thật sự cần.

---

# 6. Cấu trúc defaults/main.yml

File này chỉ chứa key-value, không có task.

```yaml
---
app_port: 8080
app_user: app
app_service_name: myapp
```

Không viết:

```yaml
- app_port: 8080   # sai
```

Phải là dạng dictionary, không phải list.

---

# 7. Cấu trúc vars/main.yml

Giống defaults nhưng dùng cho biến nội bộ:

```yaml
---
app_package_name: myapp
```

---

# 8. Cấu trúc meta/main.yml

```yaml
---
galaxy_info:
  author: your_name
  description: Install and configure my app
  license: MIT
  min_ansible_version: 2.14

dependencies: []
```

---

# 9. Cấu trúc template (.j2)

Ví dụ:

```jinja2
server {
    listen {{ app_port }};
    user {{ app_user }};
}
```

Không có `---` trong template.

---

# 10. Thứ tự chuẩn bên trong một task

Thứ tự đẹp và chuyên nghiệp:

```yaml
- name: Task name
  module:
    key: value
  become: true
  when: condition
  register: result
  notify: Restart service
  tags:
    - install
```

Không viết lộn xộn:

```yaml
- name: Task
  when: something
  apt:
    name: nginx
```

Module luôn đứng ngay sau name.

---

# 11. Checklist khi viết file role

* Có `---` đầu file
* Indent 2 spaces
* Mỗi task có name
* Không dùng tab
* Không hardcode biến
* Không dùng shell nếu có module

---


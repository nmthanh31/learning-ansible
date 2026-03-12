# Tổng quan về Ansible

---

## Mục lục
- [I. Tổng quan về Ansible](#i)
    - [1. Configuration Managemen](#1)
    - [2. Ansible](#2)
    - [3. Kiến trúc và cách hoạt động](#3)
- [II. Cài đặt Ansible](#ii)

---

## <a name="i">I. Tổng quan về Ansible</a>
### <a name="1">1. Configuration Management</a>
Configuration Management là tập hợp các quy trình kỹ thuật nhằm thiết lập và duy trì tính nhất quán về hiệu năng, chức năng và các thuộc tính vật lý của sản phẩm với yêu cầu thiết kế và vận hành trong suốt vòng đời của nó. Nó giúp hạ tầng luôn ở trạng thái mong muốn (Desired State) một cách tự động

Ba nguyên tắc cốt lõi:
- Infrastructure as Code (IaC): Hạ tầng được mô tat bằng mã nguồn, cho phép quản lý phiên bản (Git), kiểm thử và tái sử dụng

- Idempotency (Tính bất biến): Đây là đặc tính quan trọng nhất. Dù bạn chạy một script 1 lần hay 100 lần, kết quả cuối cùng trên hệ thống là như nhau. Nếu hệ thống đã ở đúng trạng thái, Ansible sẽ không thực hiện thay đổi nào.

- Declarative Model (Mô hình khai báo): Bạn chỉ cần định nghĩa một trạng thái, Ansible sẽ tự tính toán các bước thực hiện để đạt được điều đó, thay vì phải viết thủ công

### <a name="2">2. Ansible</a>
Ansible là một công cụ Automation mã nguồn mở, được viết bằng Python, dùng để tự động hóa việc cấu hình hệ thống, triển khai phần mềm và điều phối các tác vụ IT phức tạp

Điểm khác biệt lớn nhất: Ansible sử dụng mô hình Agentless (Không cần cài phần mềm đặc biệt lên các máy mục tiêu)

#### So sánh Agent-based vs Agentless

| Tiêu chí            | Agent-based (ví dụ: Puppet, SaltStack)                                | Agentless (ví dụ: Ansible)                          |
| ------------------- | --------------------------------------------------------------------- | --------------------------------------------------- |
| **Đặc điểm**        | Sử dụng mô hình có Agent cài trên từng node                           | Không cần cài Agent trên node                       |
| **Cơ chế**          | Cài phần mềm (Agent) trên từng máy                                    | Kết nối qua SSH (Linux) hoặc WinRM (Windows)        |
| **Luồng dữ liệu**   | Pull: Agent định kỳ hỏi Server để lấy cấu hình<br>Push (tùy hệ thống) | Push: Control Node đẩy cấu hình xuống Managed Nodes |
| **Quản trị**        | Phải quản lý version Agent trên hàng nghìn máy                        | Chỉ cần cài đặt trên một Control Node               |
| **Bảo mật**         | Agent thường chạy quyền root → tăng bề mặt tấn công                   | Dùng hạ tầng SSH có sẵn → bảo mật cao               |
| **Tốc độ & Quy mô** | Phù hợp hệ thống cực lớn, hỗ trợ self-healing tốt                     | Triển khai nhanh, không tốn tài nguyên chạy nền     |

### <a name="3">3. Kiến trúc và cách hoạt động</a>
Kiến trúc và các thành phần quan trọng:
- Control Node: Máy tính cài đặt Ansible
- Managed Node (Hosts): Các server đích cần được quản lý
- Inventory: File (INI hoặc YAML) chứa danh sách IP/DOMAIN của các Managed Nodes, được chia theo group
- Modules: Các thư viện thực thi nhiệm vụ
- Playbook: File YAML chứa các kịch bản tự động hóa
- Roles: Cách tổ chức Playbook theo cấu trúc thư mục chuẩn để dễ tái sử dụng và chia sẻ

Cách hoạt động của Ansible
- Đọc Inventory: Xác định đối tượng cần tác động
- Kết nối: Mở kết nối SSH tới các node
- Transfer: Copy các Python Script (Module) tạm thời vào thư mục `/tmp` trên máy đích
- Execute: Chạy script đó với quyền user được chỉ định 
- Cleanup: Sau khi chạy xong, Ansible xóa các script tạm thời để đảm bảo sạch sẽ

## <a name="ii">II. Cài đặt Ansible</a>
Phiên bản sử dụng để cài Ansible ở đây là Ubuntu
```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```


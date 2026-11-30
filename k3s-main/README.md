# Traffic HA Cluster - Hệ thống High Availability cho AI Cảnh Báo Vi Phạm Giao Thông

Author: **Traffic AI**


## Giới thiệu

**Traffic HA Cluster** là hệ thống triển khai cụm Kubernetes (K3s) có tính sẵn sàng cao (High Availability) được thiết kế riêng cho dự án **AI Cảnh Báo Vi Phạm Giao Thông**.

### Vấn đề cần giải quyết
- Hệ thống AI cảnh báo vi phạm giao thông hiện chỉ chạy trên **1 máy duy nhất** (máy 1).
- Nếu máy 1 gặp sự cố (hỏng phần cứng, mất điện, lỗi hệ thống...), toàn bộ hệ thống sẽ **ngưng hoạt động**.

### Giải pháp
- Triển khai cụm K3s cluster gồm **nhiều máy (nodes)**.
- Nếu máy 1 gặp trục trặc, **máy khác sẽ tự động thay thế** và project vẫn tiếp tục chạy mà **không bị dừng**.
- Hỗ trợ chế độ HA (High Availability) với embedded etcd khi có từ 3 server nodes trở lên.

## Hệ điều hành hỗ trợ

- [X] Debian
- [X] Ubuntu
- [X] Raspberry Pi OS
- [X] RHEL Family (CentOS, Redhat, Rocky Linux, Oracle Linux...)
- [X] SUSE Family (SLES, OpenSUSE Leap, Tumbleweed...)
- [X] ArchLinux

Kiến trúc vi xử lý:

- [X] x64
- [X] arm64
- [X] armhf

## Yêu cầu hệ thống

Máy điều khiển (control node) **bắt buộc** có Ansible 8.0+ (ansible-core 2.15+) và thư viện Python `netaddr` (`pip install netaddr`), cần cho filter `ansible.utils.ipwrap` hỗ trợ IPv6 `api_endpoint`.

Tất cả các node trong inventory phải có:
- SSH truy cập không cần mật khẩu (Passwordless SSH)
- Quyền root (hoặc user có quyền tương đương)

Khuyến nghị tắt firewall và swap trên tất cả các node. Xem thêm [K3s Requirements](https://docs.k3s.io/installation/requirements).

## Cài đặt

### Với ansible-galaxy

`traffic-ha-cluster` là một Ansible collection và có thể cài bằng lệnh `ansible-galaxy`:

```console
$ ansible-galaxy collection install git+https://github.com/traffic-ai-team/traffic-ha-cluster.git
```

Hoặc thêm vào file [`requirements.yaml` của project Ansible](https://docs.ansible.com/ansible/latest/collections_guide/collections_installing.html#install-multiple-collections-with-a-requirements-file):

```yaml
collections:
  - name: https://github.com/traffic-ai-team/traffic-ha-cluster.git
    type: git
    version: <comit-ish>
```

### Từ source

```console
$ git clone https://github.com/traffic-ai-team/traffic-ha-cluster.git
$ cd traffic-ha-cluster
```

## Sử dụng

Đầu tiên copy file inventory mẫu:

```bash
cp inventory-sample.yml inventory.yml
```

Chỉnh sửa file inventory phù hợp với cụm máy của bạn. Ví dụ:
```bash
k3s_cluster:
  children:
    server:
      hosts:
        192.168.1.10:    # Máy chủ chính (Server Node 1)
    agent:
      hosts:
        192.168.1.11:    # Máy phụ 1 (Agent Node 1)
        192.168.1.12:    # Máy phụ 2 (Agent Node 2)
```

Nếu cần, chỉnh sửa phần `vars` ở cuối file cho phù hợp với môi trường của bạn.

Nếu có nhiều host trong group server, playbook sẽ **tự động setup K3s ở chế độ HA** với embedded etcd.
Cần số lẻ server nodes (3, 5, 7). Đọc thêm [tài liệu chính thức](https://docs.k3s.io/datastore/ha-embedded).

### Chạy playbook

*Cài qua ansible-galaxy*

```bash
ansible-playbook traffic.ha_cluster.site -i inventory.yml
```

*Chạy từ trong repository*

```bash
ansible-playbook playbooks/site.yml -i inventory.yml
```

Hoặc import từ playbook khác:

*Cài qua ansible-galaxy*

```yaml
- name: Import kube cluster playbook
  ansible.builtin.import_playbook: traffic.ha_cluster.site
```

*Chạy từ trong repository*

```yaml
- name: Import kube cluster playbook
  ansible.builtin.import_playbook: traffic-ha-cluster/playbooks/site.yml
```

### Sử dụng external database

Nếu muốn dùng external database, truyền `--datastore-endpoint` và set cờ `use_external_database` thành true:

```bash
k3s_cluster:
  children:
    server:
      hosts:
        192.168.1.10:
        192.168.1.11:
    agent:
      hosts:
        192.168.1.12:

  vars:
    use_external_database: true
    extra_server_args: "--datastore-endpoint=postgres://username:password@hostname:port/database-name"
```

Cờ `use_external_database` bắt buộc khi có nhiều hơn 1 server, nếu không sẽ tạo embedded etcd cluster.

Xem thêm [K3s datastore endpoint format](https://docs.k3s.io/datastore#datastore-endpoint-format-and-functionality).

### Quyền truy cập file cấu hình server

Server role ghi `/etc/rancher/k3s/config.yaml` ở mode `0644`. File này có thể chứa cluster token. Set `k3s_server_config_mode` để giới hạn quyền:

```yaml
k3s_server_config_mode: "0640"
```

K3s đọc file bằng quyền root, nên `0600` là mức an toàn nhất.

## Nâng cấp

Cập nhật `k3s_version` trong `inventory.yml` và chạy:

*Cài qua ansible-galaxy*

```bash
ansible-playbook traffic.ha_cluster.upgrade -i inventory.yml
```

*Chạy từ trong repository*

```bash
ansible-playbook playbooks/upgrade.yml -i inventory.yml
```

Chạy lại `site.yml` sau khi thay đổi `k3s_version` cũng thực hiện nâng cấp. Với cụm multi-server (HA), thêm `-e k3s_server_serial=1` để restart từng server:

```bash
ansible-playbook playbooks/site.yml -i inventory.yml -e k3s_server_serial=1
```

## Cài đặt Airgap (Không có internet)

Hỗ trợ cài đặt offline qua biến `airgap_dir`. Download artifacts từ [K3s Releases](https://github.com/k3s-io/k3s/releases).

Ví dụ cho cụm x86_64:
```bash
$ ls ./playbooks/my-airgap/
total 248M
-rwxr-xr-x 1 $USER $USER  58M Nov 14 11:28 k3s
-rw-r--r-- 1 $USER $USER 190M Nov 14 11:30 k3s-airgap-images-amd64.tar.gz

$ cat inventory.yml
...
airgap_dir: ./my-airgap # Đường dẫn tương đối so với thư mục playbooks
```

## Kubeconfig

Sau khi triển khai thành công, kubeconfig được copy về control node và merge vào `~/.kube/config` dưới context `traffic-ha-cluster` (trừ khi thay đổi bằng biến `cluster_context`).

```bash
kubectl config use-context traffic-ha-cluster
kubectl get nodes
```

Nếu muốn copy kubeconfig ra nơi khác và không merge, set biến `kubeconfig` trong `inventory.yml`.

Để lấy lại kubeconfig sau cài đặt:

*Cài qua ansible-galaxy*

```bash
ansible-playbook traffic.ha_cluster.site -i inventory.yml --tags kubeconfig
```

*Chạy từ trong repository*

```bash
ansible-playbook playbooks/site.yml -i inventory.yml --tags kubeconfig
```

## Test cục bộ (Local Testing)

Có file Vagrantfile tạo cụm 5 nodes bằng Vagrant (LibVirt hoặc Virtualbox):

```bash
vagrant up
```

Mặc định mỗi node có 2 cores và 2GB RAM, chạy Ubuntu 24.04. Có thể tùy chỉnh trong `Vagrantfile`.

## Tài liệu tham khảo gốc

Project này được phát triển dựa trên các nguồn sau:
- **Repo gốc:** https://github.com/k3s-io/k3s-ansible.git (Apache License 2.0)
- https://github.com/PyratLabs/ansible-role-k3s
- https://github.com/techno-tim/k3s-ansible
- https://github.com/jon-stumpf/k3s-ansible
- https://github.com/alexellis/k3sup
- https://github.com/axivo/k3s-cluster

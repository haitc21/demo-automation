# Kubernetes Installation với Ansible - 3 Control-Plane Nodes

## Cấu trúc

### Kubernetes Cluster
- **k8s-master-1**: 192.168.159.101 (Control-plane node đầu tiên)
- **k8s-master-2**: 192.168.159.102 (Control-plane node thứ 2)
- **k8s-master-3**: 192.168.159.103 (Control-plane node thứ 3)
- **lb-server**: 192.168.159.100 (Load Balancer Server)

### Storage Servers (GlusterFS + NFS)
- **storage-master-1**: 192.168.159.104
- **storage-master-2**: 192.168.159.105
- **storage-master-3**: 192.168.159.106
- **Virtual IP**: 192.168.159.107 (Keepalived VIP)

## Cài đặt Ansible và các công cụ cần thiết

### Cài đặt trên Ubuntu

```bash
# Update package list
sudo apt update

# Cài đặt Python và pip
sudo apt install -y python3 python3-pip python3-venv

# Cài đặt Ansible
sudo apt install -y ansible

# Hoặc cài đặt qua pip (phiên bản mới nhất)
sudo pip3 install ansible

# Kiểm tra phiên bản
ansible --version
```

### Các công cụ cần thiết khác

```bash
# SSH client (thường đã có sẵn)
ssh -V

# OpenSSL (để tạo CA cert hash)
openssl version

# curl (để download files)
curl --version
```

## Thiết lập SSH Key

Để Ansible có thể kết nối không cần nhập password, cần thiết lập SSH key.

### 1. Tạo SSH key trên Ansible server (nếu chưa có)

```bash
# Kiểm tra xem đã có SSH key chưa
ls -la ~/.ssh/id_rsa* ~/.ssh/id_ed25519* 2>/dev/null

# Nếu chưa có, tạo mới với ed25519 (khuyến nghị)
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

**Giải thích lệnh:**

- `-t ed25519`: Loại key (ed25519 là khuyến nghị, nhanh và an toàn)
- `-f ~/.ssh/id_ed25519`: Đường dẫn file lưu key (private key: `~/.ssh/id_ed25519`, public key: `~/.ssh/id_ed25519.pub`)
- `-N ""`: Passphrase cho key (dấu `""` nghĩa là để trống, không đặt passphrase - phù hợp cho automation)

**Lưu ý:** Nếu muốn đặt passphrase để bảo mật hơn, thay `""` bằng passphrase của bạn, ví dụ: `-N "my-secret-passphrase"`. Tuy nhiên, với Ansible automation, thường không đặt passphrase để tránh phải nhập mỗi lần sử dụng.

### 2. Copy SSH public key đến các nodes

Sử dụng `ssh-copy-id` để tự động copy key:

```bash
# Copy key đến từng node Kubernetes
ssh-copy-id root@192.168.159.101
ssh-copy-id root@192.168.159.102
ssh-copy-id root@192.168.159.103

# Copy key đến từng node Storage (nếu có)
ssh-copy-id root@192.168.159.104
ssh-copy-id root@192.168.159.105
ssh-copy-id root@192.168.159.106

# Nếu dùng user khác root, thay root bằng username
ssh-copy-id username@192.168.159.101
```

Lệnh này sẽ yêu cầu nhập password một lần để copy key, sau đó sẽ không cần password nữa.

### 3. Kiểm tra kết nối SSH

```bash
# Test SSH đến từng node Kubernetes (không cần nhập password)
ssh root@192.168.159.101 "echo 'Connection successful'"
ssh root@192.168.159.102 "echo 'Connection successful'"
ssh root@192.168.159.103 "echo 'Connection successful'"

# Test SSH đến từng node Storage
ssh root@192.168.159.104 "echo 'Connection successful'"
ssh root@192.168.159.105 "echo 'Connection successful'"
ssh root@192.168.159.106 "echo 'Connection successful'"
```

### 4. Cấu hình SSH config (tùy chọn)

Tạo file `~/.ssh/config` để dễ quản lý:

```bash
cat >> ~/.ssh/config <<EOF
Host k8s-master-1
    HostName 192.168.159.101
    User root
    IdentityFile ~/.ssh/id_ed25519

Host k8s-master-2
    HostName 192.168.159.102
    User root
    IdentityFile ~/.ssh/id_ed25519

Host k8s-master-3
    HostName 192.168.159.103
    User root
    IdentityFile ~/.ssh/id_ed25519

Host storage-master-1
    HostName 192.168.159.104
    User root
    IdentityFile ~/.ssh/id_ed25519

Host storage-master-2
    HostName 192.168.159.105
    User root
    IdentityFile ~/.ssh/id_ed25519

Host storage-master-3
    HostName 192.168.159.106
    User root
    IdentityFile ~/.ssh/id_ed25519
EOF

chmod 600 ~/.ssh/config
```

Sau đó có thể SSH bằng tên:

```bash
ssh k8s-master-1
ssh k8s-master-2
ssh k8s-master-3
ssh storage-master-1
ssh storage-master-2
ssh storage-master-3
```

## Yêu cầu

- Ansible đã được cài đặt trên server chạy Ansible (xem phần trên)
- SSH access đến tất cả 3 nodes với quyền root hoặc sudo
- SSH key đã được thiết lập (xem phần trên)
- Tất cả nodes đã được cấu hình network và có thể ping được nhau
- Tất cả nodes đều là Ubuntu 20.04/22.04 hoặc tương đương

## Cấu hình

### 1. Kiểm tra kết nối

```bash
cd ansible
ansible all -m ping
```

### 2. Cấu hình biến (nếu cần)

Tất cả biến được khai báo tập trung trong `group_vars/all.yml`:

```yaml
# Kubernetes Configuration
k8s_version: "v1.30"
calico_version: "v3.25.0"

# Network Configuration
lb_server_ip: "192.168.159.100"
first_master_ip: "192.168.159.101"
master_ips:
  - "192.168.159.101"
  - "192.168.159.102"
  - "192.168.159.103"

# Control Plane Endpoint (trỏ đến load balancer)
control_plane_endpoint: "192.168.159.100:6443"

# Helm Configuration
helm_version: "v3.16.2"

# Storage Configuration (GlusterFS + NFS)
storage_ips:
  - "192.168.159.104"
  - "192.168.159.105"
  - "192.168.159.106"
storage_virtual_ip: "192.168.159.107"
storage_network_interface: "ens33"
storage_volume_name: "vol_shared_storage"
storage_data_dir: "/data/shared"
storage_nfs_shared_dir: "/data/nfs-shared"
storage_disk_device: "/dev/sdb"
keepalived_auth_pass: "ZNQDHQL3ZoFp58"
keepalived_virtual_router_id: 51
```

**Chỉ cần sửa file này nếu muốn thay đổi IP hoặc version!**

### 3. Chạy playbook

#### Cách 1: Chạy playbook chính (Khuyến nghị)

```bash
ansible-playbook site.yml
```

File `site.yml` sẽ tự động chạy các playbook theo đúng thứ tự:
1. `lb-server.yml` - Cài đặt Load Balancer Server
2. `k8s-install.yml` - Cài đặt Kubernetes Cluster
3. `ingress-nginx.yml` - Cài đặt Ingress NGINX Controller

**Lưu ý:** Playbook `storage-nfs.yml` có thể chạy độc lập, không nằm trong `site.yml`.

#### Cách 2: Chạy từng playbook riêng

Nếu muốn chạy từng bước:

```bash
# Bước 1: Cài đặt Load Balancer Server
ansible-playbook lb-server.yml

# Bước 2: Cài đặt Kubernetes Cluster
ansible-playbook k8s-install.yml

# Bước 3: Cài đặt Ingress NGINX Controller
ansible-playbook ingress-nginx.yml

# Bước 4: Cài đặt Storage Servers (GlusterFS + NFS)
ansible-playbook storage-nfs.yml
```

#### Chi tiết các playbook:

**lb-server.yml** sẽ:
- Cài đặt nginx trên lb-server
- Cấu hình load balancer cho Kubernetes API Server (port 6443)
- Cấu hình load balancer cho Ingress NGINX Controller (port 80)

**k8s-install.yml** sẽ:
- Cài đặt Kubernetes trên tất cả 3 master nodes
- Khởi tạo cluster với `control_plane_endpoint` trỏ đến lb-server
- Join các master nodes vào cluster
- Tạo alias `k` cho `kubectl` trên tất cả nodes

**ingress-nginx.yml** sẽ:
- Cài đặt Helm trên k8s-master-1
- Cài đặt Ingress NGINX Controller trên cluster (NodePort 30080/30443)

**storage-nfs.yml** sẽ:
- Kiểm tra và mount disk `/dev/sdb` vào `/data` (nếu chưa mount)
- Cài đặt GlusterFS server trên cả 3 storage nodes
- Thiết lập peer giữa các storage servers
- Tạo GlusterFS volume với replica 3
- Cài đặt và cấu hình NFS kernel server
- Cài đặt và cấu hình Keepalived cho High Availability (VIP: 192.168.159.107)
- Mount GlusterFS volume vào `/data/nfs-shared` và export qua NFS

## Quy trình cài đặt

1. **Cài đặt chung** (tất cả 3 nodes):
   - Update packages
   - Tắt swap
   - Cấu hình kernel modules (overlay, br_netfilter)
   - Cấu hình sysctl
   - Cài đặt containerd
   - Cài đặt kubelet, kubeadm, kubectl

2. **Khởi tạo cluster** (k8s-master-1):
   - Chạy `kubeadm init` với `--upload-certs`
   - Copy admin.conf vào ~/.kube/config
   - Apply Calico CNI
   - Tạo join token và certificate key

3. **Join các control-plane nodes** (k8s-master-2, k8s-master-3):
   - Lấy join command từ k8s-master-1
   - Join với `--control-plane` và `--certificate-key`
   - Copy admin.conf

4. **Cấu hình cuối cùng**:
   - Đợi tất cả nodes Ready
   - Remove taints để cho phép chạy pods trên control-plane
   - Hiển thị trạng thái cluster

## Kiểm tra sau khi cài đặt

### Kiểm tra Kubernetes Cluster

```bash
# SSH vào k8s-master-1
ssh root@192.168.159.101

# Kiểm tra nodes
kubectl get nodes

# Kiểm tra pods
kubectl get pods -n kube-system

# Kiểm tra tất cả control-plane pods
kubectl get pods -n kube-system | grep -E "(etcd|kube-apiserver|kube-controller-manager|kube-scheduler)"
```

### Kiểm tra Storage Servers (GlusterFS + NFS)

```bash
# SSH vào storage-master-1
ssh root@192.168.159.104

# Kiểm tra GlusterFS peer status
gluster peer status

# Kiểm tra GlusterFS volume status
gluster volume status vol_shared_storage

# Kiểm tra GlusterFS volume info
gluster volume info vol_shared_storage

# Kiểm tra mount point
df -h | grep -E "(/data|glusterfs)"

# Kiểm tra NFS exports
exportfs -v

# Kiểm tra Keepalived status
systemctl status keepalived

# Kiểm tra Virtual IP (từ bất kỳ storage server nào)
ip addr show ens33 | grep 192.168.159.107

# Test mount NFS từ client (nếu có)
# mount -t nfs 192.168.159.107:/data/nfs-shared /mnt/nfs-test
```

## Cấu trúc thư mục

```
ansible/
├── site.yml                    # Main playbook - run all (K8s only)
├── lb-server.yml               # Install Load Balancer Server
├── k8s-install.yml            # Install Kubernetes Cluster
├── ingress-nginx.yml          # Install Ingress NGINX Controller
├── storage-nfs.yml            # Install Storage Servers (GlusterFS + NFS)
├── inventory.ini              # Host list
├── ansible.cfg                # Ansible configuration
├── group_vars/
│   └── all.yml                # Global variables (only edit this when needed)
└── templates/
    ├── k8s-api-lb.conf.j2     # Nginx template for API Server
    └── ingress-lb.conf.j2     # Nginx template for Ingress
```

## Lưu ý

### Kubernetes Cluster
- **Control plane endpoint**: `192.168.159.100:6443` (IP của lb-server - load balancer)
- Cluster được cấu hình HA ngay từ đầu, nếu một master node tắt, cluster vẫn hoạt động bình thường
- Alias `k` đã được tạo cho `kubectl` trên tất cả nodes (ví dụ: `k get nodes` thay vì `kubectl get nodes`)

### Storage Servers
- **Virtual IP**: `192.168.159.107` (Keepalived VIP cho NFS access)
- GlusterFS volume được cấu hình với replica 3, đảm bảo dữ liệu được sao chép trên cả 3 nodes
- NFS được export qua Virtual IP, đảm bảo High Availability
- Playbook sẽ kiểm tra và bỏ qua các bước đã hoàn thành (ví dụ: nếu `/data` đã mount thì sẽ không mount lại)
- **Yêu cầu trước khi chạy**: 3 storage servers đã được setup cơ bản (SSH access, disk `/dev/sdb` đã được mount vào `/data`)

### Chung
- Tất cả biến được khai báo tập trung trong `group_vars/all.yml` - chỉ cần sửa file này khi cần thay đổi
- Playbook có thể chạy lại an toàn (idempotent) - sẽ bỏ qua các bước đã hoàn thành

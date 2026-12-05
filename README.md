# DevOps — Kho kiến thức

Ghi chú tự học và tổng hợp về DevOps: Linux, shell script, Git, container, Kubernetes, Helm, API gateway, network, kèm script cài đặt và bộ câu hỏi phỏng vấn.

---

## Mục lục

### Linux
| # | File | Nội dung |
|---|---|---|
| 1 | [1.cac-lenh-hay-dung.md](linux/1.cac-lenh-hay-dung.md) | Lệnh hay dùng: dung lượng, ssh key, nén, iptables, certbot, LVM thêm disk… |
| 2 | [2.phan-quyen-chmod.md](linux/2.phan-quyen-chmod.md) | Phân quyền file — `chmod`, `ls -l` |
| 3 | [3.shell-script.md](linux/3.shell-script.md) | Shell script: biến, điều kiện, vòng lặp, redirection, pipe, signal, function |

### Git
| # | File | Nội dung |
|---|---|---|
| 1 | [1.git-cheatsheet.md](git/1.git-cheatsheet.md) | Branch, push, merge, xử lý conflict |

### Docker
| # | File | Nội dung |
|---|---|---|
| 1 | [docker/1.docker-overview.md](docker/1.docker-overview.md) | Docker là gì, phiên bản, DockerHub, nền tảng OS |

### Kubernetes
| # | File | Nội dung |
|---|---|---|
| 1 | [1.kubernetes.md](kubernetes/1.kubernetes.md) | Tổng quan & kiến trúc |
| 2 | [2.yaml.md](kubernetes/2.yaml.md) | YAML — từ cú pháp đến file manifest |
| 3 | [3.namespace-resource.md](kubernetes/3.namespace-resource.md) | Các khái niệm cốt lõi: namespace, resource… |
| 4 | [4.cac-lenh-shell.md](kubernetes/4.cac-lenh-shell.md) | kubectl — sổ tay lệnh vận hành |
| 5 | [5.helm.md](kubernetes/5.helm.md) | Helm chart |
| 6 | [6.ambassador-loadbalancer.md](kubernetes/6.ambassador-loadbalancer.md) | Ambassador / Emissary sau Cloud LoadBalancer |
| 7 | [7.network-policy.md](kubernetes/7.network-policy.md) | NetworkPolicy — firewall giữa các Pod |

### Scripts
| File | Nội dung |
|---|---|
| [scripts/](scripts/) | Script cài LEMP + WordPress (Nginx, PHP-FPM, MariaDB) và kiểm tra kết nối port — xem [scripts/README.md](scripts/README.md) |

### Phỏng vấn
| File | Nội dung |
|---|---|
| [interview/cau-hoi-phong-van.md](interview/cau-hoi-phong-van.md) | Câu hỏi phỏng vấn DevOps: Docker, Linux & Bash, Networking, Kubernetes, vận hành & monitoring |

---

## Lộ trình đọc

Linux 1 → 2 → 3 → Git → Docker → Kubernetes 1 → 3 → 2 → 4 → 5 → 6 → 7 → ôn bằng bộ câu hỏi phỏng vấn.

## Quy ước

- Mỗi chủ đề một thư mục (`linux/`, `git/`, `docker/`, `kubernetes/`…), file đánh số theo thứ tự đọc: `<số>.<tên-khong-dau>.md`.
- Ảnh đặt cùng thư mục với bài viết dùng nó.
- Chủ đề mới (Terraform, Ansible, CI/CD, monitoring…) → thêm thư mục mới cùng cấp và một bảng mới vào mục lục.
- Repo này chỉ chứa **kiến thức chung**. Tài liệu hệ thống nội bộ của công ty để ở repo riêng (private), không để ở đây.

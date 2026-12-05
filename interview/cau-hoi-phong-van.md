# Câu hỏi phỏng vấn DevOps

## Mục lục

- [Docker](#docker) (Câu 1 – 3)
- [Linux & Bash](#linux--bash) (Câu 4 – 8)
- [Networking](#networking) (Câu 9 – 16)
- [Kubernetes](#kubernetes) (Câu 17 – 24)
- [Vận hành, Deploy & Monitoring](#vận-hành-deploy--monitoring) (Câu 25 – 31)

---

## Docker

### Câu 1: Bạn có thể phân biệt được sự khác nhau giữa RUN, CMD và ENTRYPOINT trong Docker không?

**Trả lời:**

**Câu lệnh RUN**

RUN được thực thi trong quá trình build. Khi build 1 docker image, Docker sẽ đọc các câu lệnh trong chỉ dẫn RUN và build tới một layer mới trong image sử dụng.

```dockerfile
# Use an existing Docker image as a base
FROM alpine:3.16.2
# Download and install a dependency
RUN apk add --no-cache iputils
# Tell the image what to do when it starts as a container
CMD ["/bin/sh"]
```

Chỉ dẫn RUN sẽ thực thi câu lệnh trong layer mới nằm trên images hiện đang sử dụng và commit kết quả. Kết quả là images đã được commit sẽ được sử dụng trong bước tiếp theo được khai báo trong Dockerfiles.

**Câu lệnh CMD**

CMD được thực thi khi container khởi động (không phải lúc build). Nó xác định **lệnh hoặc tham số mặc định** cho container, và rất dễ bị ghi đè khi `docker run`.

CMD có 3 cú pháp:

- **Exec form (khuyên dùng):** `CMD ["executable", "param1", "param2"]` — chạy trực tiếp tiến trình với PID 1, nhận được tín hiệu `SIGTERM`.
- **Shell form:** `CMD command param1 param2` — chạy bên trong `/bin/sh -c`, dùng được biến môi trường kiểu `$HOME`, nhưng ứng dụng không phải PID 1.
- **Tham số cho ENTRYPOINT:** `CMD ["param1", "param2"]` — khi có ENTRYPOINT, CMD chỉ đóng vai trò tham số mặc định được ghép vào sau ENTRYPOINT.

Đặc điểm quan trọng:

- Mỗi Dockerfile chỉ có **một CMD có hiệu lực**. Nếu khai báo nhiều CMD thì chỉ CMD **cuối cùng** được dùng.
- CMD **bị ghi đè hoàn toàn** khi truyền lệnh vào `docker run`.
- CMD của base image được kế thừa nếu Dockerfile của mình không khai báo CMD mới.

Ví dụ:

```dockerfile
FROM alpine:3.16.2
CMD ["echo", "Hello Docker"]
```

```bash
docker run my-image              # chạy: echo Hello Docker
docker run my-image ls -la /     # chạy: ls -la / (CMD bị ghi đè hoàn toàn)
```

CMD phù hợp với các image đa năng, nơi người dùng thường muốn chạy lệnh khác (ví dụ image `ubuntu`, `alpine` dùng `CMD ["/bin/sh"]`).

**Câu lệnh ENTRYPOINT**

ENTRYPOINT được thực thi khi container khởi động (không phải lúc build). Nó xác định file thực thi hoặc lệnh chính **luôn luôn chạy** khi container start, giúp container hoạt động như một ứng dụng độc lập (một "executable").

ENTRYPOINT có 2 cú pháp:

- **Exec form (khuyên dùng):** `ENTRYPOINT ["executable", "param1", "param2"]`
  - Chạy trực tiếp tiến trình với PID 1, nên nhận được tín hiệu hệ thống (như `SIGTERM` khi `docker stop`) và tắt gọn gàng (graceful shutdown).
  - Cho phép ghép thêm tham số từ `CMD` hoặc từ đối số truyền vào khi `docker run`.
- **Shell form:** `ENTRYPOINT command param1 param2`
  - Chạy bên trong `/bin/sh -c`, nên PID 1 là shell chứ không phải ứng dụng → ứng dụng không nhận trực tiếp tín hiệu dừng container (Docker phải chờ timeout rồi `SIGKILL`).
  - Bỏ qua hoàn toàn `CMD` và các đối số truyền vào lúc `docker run`.

Ví dụ kết hợp ENTRYPOINT và CMD (CMD đóng vai trò tham số mặc định):

```dockerfile
FROM alpine:3.16.2
RUN apk add --no-cache iputils
ENTRYPOINT ["ping", "-c", "3"]
CMD ["localhost"]
```

```bash
docker run my-ping              # chạy: ping -c 3 localhost
docker run my-ping google.com   # chạy: ping -c 3 google.com (ghi đè CMD, ENTRYPOINT giữ nguyên)
docker run --entrypoint sh -it my-ping   # ghi đè ENTRYPOINT bằng cờ --entrypoint
```

Như vậy, đối số truyền vào `docker run` chỉ ghi đè `CMD`; muốn thay ENTRYPOINT thì phải dùng cờ `--entrypoint`.

**Tổng kết**

| | Thời điểm chạy | Vai trò | Ghi đè khi `docker run` |
|---|---|---|---|
| `RUN` | Lúc build image | Cài đặt, tạo layer mới | Không áp dụng |
| `CMD` | Lúc container start | Lệnh/tham số mặc định | Dễ: truyền lệnh hoặc đối số sau tên image |
| `ENTRYPOINT` | Lúc container start | Lệnh chính, cố định | Khó: phải dùng cờ `--entrypoint` |

### Câu 2: Khi triển khai ứng dụng trên môi trường docker/k8s của khách hàng, bạn làm thế nào để bảo mật được mã nguồn, làm thế nào để khách hàng không thể xem được logic xử lý trong mã nguồn?

### Câu 3: Để tối ưu dung lượng của Docker Image bạn thường làm những gì?

**Trả lời:**

**1. Dùng base image có dung lượng nhỏ**

Chọn base image càng gọn càng tốt, vì mọi thứ trong base image đều nằm trong image cuối cùng:

| Base image | Dung lượng (xấp xỉ) | Ghi chú |
|---|---|---|
| `ubuntu` | ~75MB | Đầy đủ công cụ, dễ debug |
| `node:20-slim` / `python:3.12-slim` | ~50–200MB | Bản Debian rút gọn, ít lỗi tương thích |
| `alpine` | ~5MB | Rất nhỏ, dùng `musl` thay `glibc` nên đôi khi gặp lỗi tương thích |
| `distroless` / `scratch` | ~0–20MB | Không có shell, package manager → nhỏ và an toàn nhất, nhưng khó debug |

**2. Dùng `.dockerignore`**

Loại bỏ những file không cần thiết khỏi build context, tránh vô tình `COPY` chúng vào image (và tránh lộ file nhạy cảm):

```text
.git
node_modules
*.log
.env
tests/
Dockerfile
```

**3. Dùng Multi-Stage Build**

Đây là cách hiệu quả nhất. Stage đầu chứa đầy đủ compiler, dev dependency để build; stage cuối chỉ copy **kết quả build** sang một image gọn nhẹ. Toàn bộ công cụ build bị bỏ lại ở stage trước.

```dockerfile
# Stage 1: build
FROM golang:1.22 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o app .

# Stage 2: runtime — chỉ chứa file binary
FROM alpine:3.20
COPY --from=builder /app/app /usr/local/bin/app
ENTRYPOINT ["app"]
```

→ Image từ ~800MB (có Go toolchain) giảm xuống còn ~15MB.

**4. Giảm số layer, gộp các lệnh RUN**

Mỗi lệnh `RUN`, `COPY`, `ADD` tạo ra một layer mới. Gộp các lệnh liên quan lại với nhau bằng `&&`:

```dockerfile
# Không tốt: 2 layer
RUN npm ci
RUN npm run build

# Tốt hơn: 1 layer
RUN npm ci && npm run build
```

Khi cài nhiều package, gộp vào một lệnh và xuống dòng bằng `\` cho dễ đọc:

```dockerfile
RUN apt-get update && apt-get install -y \
        package-1 \
        package-2 \
        package-3
```

**5. Tránh cài package và dependency không cần thiết**

- Với `apt`, dùng `--no-install-recommends` để không cài các package "được khuyên dùng" nhưng không thực sự cần.
- Với Alpine, dùng `apk add --no-cache` để không lưu cache index.
- Với ứng dụng, chỉ cài dependency cho production: `npm ci --omit=dev`, `pip install --no-cache-dir`.

**6. Dọn dẹp ngay trong cùng một lệnh RUN**

Xóa cache của package manager sau khi cài: `rm -rf /var/lib/apt/lists/*` (Debian/Ubuntu) hoặc `yum clean all` (CentOS/RHEL).

Lưu ý quan trọng: lệnh dọn dẹp **phải nằm trong cùng lệnh RUN** với lệnh cài đặt. Nếu tách ra một RUN riêng, file chỉ bị ẩn ở layer mới, còn layer trước vẫn chứa nó → dung lượng image không giảm.

```dockerfile
# Đúng: cài và dọn trong cùng 1 layer
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

**7. Sắp xếp thứ tự lệnh để tận dụng cache**

Đặt các bước ít thay đổi (cài dependency) lên trước, các bước hay thay đổi (copy source code) xuống sau. Cách này không giảm dung lượng image nhưng giúp build nhanh hơn rất nhiều:

```dockerfile
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
```

**8. Dùng công cụ phân tích image**

- `docker history <image>`: xem dung lượng từng layer.
- [`dive`](https://github.com/wagoodman/dive): xem chi tiết nội dung từng layer, chỉ ra dung lượng bị lãng phí.
- [`hadolint`](https://github.com/hadolint/hadolint): kiểm tra Dockerfile và gợi ý theo best practice.

**Câu trả lời ngắn khi phỏng vấn:** *"Em dùng base image nhỏ như alpine hoặc distroless, dùng multi-stage build để chỉ giữ lại artifact cuối cùng, thêm `.dockerignore`, gộp các lệnh RUN, cài package với `--no-install-recommends` và xóa cache ngay trong cùng layer. Sau đó dùng `dive` hoặc `docker history` để kiểm tra lại dung lượng từng layer."*

---

## Linux & Bash

### Câu 4: Trong lập trình bash script, có những trường hợp câu lệnh trước đó bắt buộc chạy thành công rồi mới chạy câu lệnh tiếp theo. Vậy bạn làm thế nào để xử lý bài toán này?

### Câu 5: Bây giờ ví dụ như cần sửa nhanh nội dung ở trong một file nào đó mà không cần mở file thì bạn sử dụng công cụ gì và sử dụng như thế nào để thực hiện?

### Câu 6: Quá trình khởi động của một máy chủ Linux (từ lúc bật nguồn đến khi vào shell) diễn ra qua các bước nào?

### Câu 7: Khi nào sử dụng `systemctl restart` và khi nào sử dụng `systemctl reload`?

### Câu 8: Trong quản lý lưu trữ (storage) khi nào sử dụng ext4 và khi nào sử dụng xfs?

---

## Networking

### Câu 9: Khi truy cập vào nhập domain (giả sử như facebook.com) lên browser điều gì đã xảy ra để trả về kết quả cho người dùng?

### Câu 10: Mục đích của DNS là gì? DNS sử dụng giao thức gì? Giao thức đó dùng để làm gì?

### Câu 11: Khi API gọi sang service khác bị chậm hoặc connection refused, bạn thực hiện các bước nào để khắc phục?

### Câu 12: Subnetting và CIDR hoạt động thế nào?

### Câu 13: Load Balancer hoạt động khác nhau thế nào ở Layer 4 (TCP/UDP) và Layer 7 (HTTP/HTTPS)?

### Câu 14: Trong quá trình vận hành hệ thống microservices, bạn đã từng xử lý sự cố CORS chưa? Cụ thể, bạn thiết kế luồng routing và cấu hình kiểm soát header trên Nginx hoặc API Gateway như thế nào để đảm bảo vừa bảo mật vừa không xung đột với dịch vụ phía sau?

### Câu 15: Phân biệt lỗi Connection refused (service chưa chạy hoặc sai port) và Connection timed out (bị firewall chặn hoặc mất gói tin) và các bước bạn khắc phục nó?

### Câu 16: Trong cấu hình firewall iptables trong linux, bạn hiểu thế nào về luồng đi của gói tin qua các chain (PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING)?

---

## Kubernetes

### Câu 17: Kubernetes (K8s) có chức năng gì hơn so với Docker?

### Câu 18: Khi Pod bị Pending hoặc bị CrashLoopBackOff em thường làm gì để khắc phục?

### Câu 19: Làm thế nào để ngăn chặn downtime khi triển khai ứng dụng trên k8s?

### Câu 20: Trong quá trình vận hành K8s bạn đã từng gặp trường hợp Pod báo OOMKilled chưa? Nguyên nhân gây ra vấn đề này là do đâu? Bạn khắc phục nó thế nào?

### Câu 21: Tại sao K8s không chạy trực tiếp Container mà bọc qua Pod? Khi nào một Pod có nhiều hơn 1 container?

### Câu 22: etcd hoạt động ra sao (thuật toán đồng thuận Raft, nguyên tắc số lẻ node 3/5/7 để đảm bảo quorum)?

### Câu 23: Một node chuyển sang trạng thái NotReady, chuyện gì xảy ra với các Pod đang chạy trên node đó (Node Controller taint, Pod eviction timeout)?

### Câu 24: Ứng dụng gọi sang external API hoặc service nội bộ thỉnh thoảng bị delay đúng 5 giây khi phân giải tên miền DNS. Nguyên nhân trên Linux/K8s là gì và cách xử lý triệt để?

---

## Vận hành, Deploy & Monitoring

### Câu 25: Khi đội dev yêu cầu mở Port ra ngoài để đội dev vào thẳng hệ thống để xử lý yêu cầu GẤP của khách hàng, trong trường hợp em đang đảm nhận vị trí DevOps/Quản trị hệ thống chính của dự án này em sẽ xử lý thế nào? Tại sao em lại lựa chọn cách giải quyết như vậy?

### Câu 26: Tại sao cần triển khai HA cho hệ thống?

### Câu 27: Khi triển khai (deploy) một bản cập nhật ứng dụng mới, cần chuẩn bị và kiểm tra những gì trước và sau khi deploy? Bạn sẽ xử lý thế nào khi bị lỗi sau deploy?

### Câu 28: Khi monitor hệ thống bạn thường monitor những gì? Tại sao?

### Câu 29: Làm sao hạn chế hiện tượng Alert Fatigue (quá tải cảnh báo giả khiến đội vận hành bị "lờn" cảnh báo)?

### Câu 30: Trong trường hợp website thông báo lỗi 5xx thì bạn thường làm gì để khắc phục lỗi?

### Câu 31: Khi nào cần dùng Service Mesh (như Istio/Linkerd) và đánh đổi (trade-off) về latency/tài nguyên là gì?

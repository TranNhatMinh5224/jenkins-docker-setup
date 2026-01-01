# Jenkins Docker Compose Setup

Dự án này cung cấp môi trường Jenkins hoàn chỉnh sử dụng Docker Compose với cấu hình tự động thông qua JCasC (Jenkins Configuration as Code).

## 📁 Cấu trúc Project

```
jenkins/
├── docker-compose.yml    # Cấu hình Docker Compose
├── Dockerfile           # Custom Jenkins image
├── plugins.txt          # Danh sách plugins cần cài đặt
├── jenkins.yaml         # Cấu hình JCasC (bảo mật, user, etc.)
└── README.md           # Tài liệu này
```

## 🔧 Các Thành Phần

### 1. **docker-compose.yml**
File cấu hình chính để khởi chạy Jenkins container với các thiết lập:
- **Ports**: 
  - `8080`: Web UI của Jenkins
  - `50000`: Port cho Jenkins agents
- **Volumes**:
  - `jenkins_home`: Lưu trữ dữ liệu Jenkins (jobs, builds, configs)
  - `/var/run/docker.sock`: Mount Docker socket để Jenkins có thể chạy Docker commands
  - `./jenkins.yaml`: File cấu hình JCasC
- **Environment Variables**:
  - `JAVA_OPTS`: Tùy chọn JVM, bỏ qua setup wizard
  - `CASC_JENKINS_CONFIG`: Đường dẫn đến file cấu hình JCasC

### 2. **Dockerfile**
Build custom Jenkins image với:
- Base image: `jenkins/jenkins:lts`
- Cài đặt Docker CLI để Jenkins có thể chạy Docker commands
- Tự động cài đặt plugins từ `plugins.txt`

### 3. **plugins.txt**
Danh sách plugins được cài đặt tự động, bao gồm:
- **configuration-as-code**: JCasC plugin
- **workflow-aggregator**: Pipeline plugins
- **git/github**: Git integration
- **docker-workflow/docker-plugin**: Docker integration
- **cloudbees-folder**: Quản lý folders
- Và nhiều plugins khác cho CI/CD

### 4. **jenkins.yaml**
File cấu hình JCasC định nghĩa:
- **Security Realm**: Cấu hình authentication (local users)
- **Authorization Strategy**: Phân quyền (logged-in users can do anything)
- **Default Admin User**: Tự động tạo tài khoản admin khi khởi động

## 🚀 Hướng Dẫn Sử Dụng

### Khởi động Jenkins

```bash
docker compose up -d --build
```

### Truy cập Jenkins

- **URL**: http://localhost:8080
- **Username**: `admin`
- **Password**: `admin123` (nên đổi sau khi đăng nhập lần đầu)

### Dừng Jenkins

```bash
docker compose down
```

### Dừng và xóa dữ liệu (reset hoàn toàn)

```bash
docker compose down -v
```

### Xem logs

```bash
docker compose logs -f jenkins
```

## 🔍 Giải Thích Chi Tiết

### Docker Socket (`/var/run/docker.sock`)

Docker socket là file Unix socket cho phép giao tiếp với Docker daemon. Khi mount Docker socket vào Jenkins container:

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

**Công dụng:**
- Jenkins có thể chạy Docker commands (build, run, push images)
- Triển khai "Docker-in-Docker" pattern
- Cho phép Jenkins builds có thể build và chạy Docker containers
- Hỗ trợ CI/CD pipelines với Docker

**Lưu ý bảo mật:**
- Mount Docker socket cho Jenkins quyền root trên host
- Container có thể tạo/xóa bất kỳ container nào
- Chỉ nên dùng trong môi trường dev/test
- Production nên dùng Docker-out-of-Docker hoặc Kubernetes

**Ví dụ sử dụng trong Jenkins Pipeline:**
```groovy
pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build('my-app:latest')
                }
            }
        }
        stage('Run Container') {
            steps {
                sh 'docker run -d my-app:latest'
            }
        }
    }
}
```

### JCasC (Jenkins Configuration as Code)

Thay vì cấu hình Jenkins qua UI, JCasC cho phép:
- Định nghĩa cấu hình bằng YAML file
- Version control configuration
- Tự động hóa setup Jenkins
- Nhất quán giữa các environments

**Ưu điểm:**
- Dễ dàng backup và restore
- Reproducible setup
- GitOps workflow
- Giảm thiểu lỗi cấu hình thủ công

## 🔐 Bảo Mật

### Thay đổi mật khẩu mặc định

**Cách 1: Thông qua UI**
1. Đăng nhập với `admin/admin123`
2. Vào **Manage Jenkins** → **Security** → **Users**
3. Click vào user `admin` → **Configure** → **Password**

**Cách 2: Thông qua JCasC**
1. Chỉnh sửa `jenkins.yaml`:
```yaml
jenkins:
  securityRealm:
    local:
      users:
       - id: "admin"
         password: "your-strong-password"
```
2. Restart Jenkins: `docker compose restart jenkins`

### Sử dụng Environment Variables cho Secrets

Thay vì hard-code mật khẩu, dùng biến môi trường:

**docker-compose.yml:**
```yaml
environment:
  - JENKINS_ADMIN_PASSWORD=${JENKINS_ADMIN_PASSWORD}
```

**jenkins.yaml:**
```yaml
jenkins:
  securityRealm:
    local:
      users:
       - id: "admin"
         password: "${JENKINS_ADMIN_PASSWORD}"
```

**.env file:**
```
JENKINS_ADMIN_PASSWORD=your-strong-password
```

## 🛠️ Quản Lý Plugins

### Thêm plugin mới

1. Thêm plugin vào `plugins.txt`:
```
plugin-name:latest
```

2. Rebuild và restart:
```bash
docker compose up -d --build
```

### Plugins phổ biến

- **blue-ocean**: Modern UI cho Jenkins
- **kubernetes**: Deploy trên Kubernetes
- **slack**: Notifications qua Slack
- **sonarqube-scanner**: Code quality analysis
- **ansible**: Infrastructure automation

## 📊 Monitoring

### Kiểm tra trạng thái container

```bash
docker ps | grep jenkins
```

### Xem resource usage

```bash
docker stats jenkins
```

### Truy cập shell trong container

```bash
docker exec -it jenkins bash
```

## 🐛 Troubleshooting

### Jenkins không khởi động

```bash
# Xem logs
docker compose logs jenkins

# Kiểm tra permissions
ls -la /var/run/docker.sock
```

### Port 8080 đã được sử dụng

Thay đổi port trong `docker-compose.yml`:
```yaml
ports:
  - "9090:8080"  # Đổi thành port 9090
```

### Reset Jenkins hoàn toàn

```bash
docker compose down -v
docker compose up -d --build
```

## 📚 Tài Liệu Tham Khảo

- [Jenkins Official Documentation](https://www.jenkins.io/doc/)
- [JCasC Plugin Documentation](https://github.com/jenkinsci/configuration-as-code-plugin)
- [Jenkins Docker Image](https://hub.docker.com/r/jenkins/jenkins)
- [Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)

## 📝 Notes

- Jenkins data được lưu trong Docker volume `jenkins_home`
- Backup volume thường xuyên để tránh mất dữ liệu
- Không commit file `.env` chứa secrets vào git
- Sử dụng `.gitignore` để bảo vệ sensitive files

## 🔄 Updates

Để update Jenkins lên phiên bản mới:

```bash
docker compose pull
docker compose up -d --build
```

# Docker Cheat Sheet

---

# 1. Kiểm tra Docker

# Kiểm tra phiên bản Docker
docker --version

# Xem thông tin Docker Engine
docker info

# Kiểm tra Docker hoạt động chưa
docker run hello-world

---

# 2. Image

# Xem tất cả image
docker images

# Hoặc
docker image ls

# Tải image từ Docker Hub
docker pull nginx

# Xóa image
docker rmi nginx

# Xóa image theo ID
docker rmi IMAGE_ID

# Build image từ Dockerfile
docker build -t my-app .

# Build và đặt version
docker build -t my-app:v1 .

---

# 3. Container

# Xem container đang chạy
docker ps

# Xem tất cả container (kể cả đã stop)
docker ps -a

# Tạo và chạy container
docker run nginx

# Chạy container ở background
docker run -d nginx

# Đặt tên container
docker run --name web nginx

# Mapping port
docker run -p 8080:80 nginx

# Mapping nhiều port
docker run -p 8080:80 -p 443:443 nginx

# Mount thư mục
docker run -v $(pwd):/app ubuntu

# Chạy interactive
docker run -it ubuntu bash

---

# 4. Quản lý Container

# Stop container
docker stop container_name

# Start lại
docker start container_name

# Restart
docker restart container_name

# Kill ngay lập tức
docker kill container_name

# Xóa container
docker rm container_name

# Xóa container đang chạy
docker rm -f container_name

---

# 5. Logs

# Xem log
docker logs container_name

# Theo dõi log realtime
docker logs -f container_name

# Xem 100 dòng cuối
docker logs --tail 100 container_name

---

# 6. Exec

# Truy cập terminal của container
docker exec -it container_name bash

# Ubuntu
docker exec -it ubuntu bash

# Alpine
docker exec -it alpine sh

---

# 7. Copy File

# Copy từ máy vào container
docker cp file.txt container:/tmp/

# Copy từ container ra máy
docker cp container:/tmp/file.txt .

---

# 8. Inspect

# Xem thông tin container
docker inspect container_name

# Xem IP container
docker inspect container_name

---

# 9. Network

# Danh sách network
docker network ls

# Tạo network
docker network create my-network

# Kết nối container vào network
docker network connect my-network container_name

# Xóa network
docker network rm my-network

---

# 10. Volume

# Danh sách volume
docker volume ls

# Tạo volume
docker volume create my-volume

# Mount volume
docker run -v my-volume:/data nginx

# Xóa volume
docker volume rm my-volume

---

# 11. Docker Compose

# Khởi động
docker compose up

# Chạy background
docker compose up -d

# Build lại image
docker compose up --build

# Dừng
docker compose down

# Xem log
docker compose logs

# Theo dõi log
docker compose logs -f

# Restart service
docker compose restart

---

# 12. Cleanup

# Xóa container đã stop
docker container prune

# Xóa image không dùng
docker image prune

# Xóa volume không dùng
docker volume prune

# Xóa network không dùng
docker network prune

# Xóa toàn bộ tài nguyên không dùng
docker system prune

# Xóa tất cả kể cả image
docker system prune -a

---

# 13. Dockerfile

# Build image
docker build -t my-app .

# Build không cache
docker build --no-cache -t my-app .

# Chạy image vừa build
docker run my-app

---

# 14. Save & Load

# Export image
docker save -o myimage.tar my-app

# Import image
docker load -i myimage.tar

---

# 15. Push lên Docker Hub

# Login
docker login

# Tag image
docker tag my-app username/my-app:v1

# Push
docker push username/my-app:v1

# Pull
docker pull username/my-app:v1

---

# 16. Stats

# Xem CPU, RAM
docker stats

---

# 17. Process

# Xem process trong container
docker top container_name

---

# 18. Resource Limit

# Giới hạn RAM
docker run -m 512m nginx

# Giới hạn CPU
docker run --cpus="2" nginx

---

# 19. Một số option hay dùng

-d      Chạy background

-it     Interactive terminal

-p      Mapping port

-v      Mount volume

--name  Đặt tên container

-e      Environment Variable

--rm    Xóa container sau khi stop

-w      Working directory

--network Chỉ định network

---

# 20. Ví dụ đầy đủ

docker run \
-d \
--name my-nginx \
-p 8080:80 \
-v $(pwd):/usr/share/nginx/html \
-e TZ=Asia/Ho_Chi_Minh \
nginx
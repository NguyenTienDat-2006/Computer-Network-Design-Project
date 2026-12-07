# Computer Network Design Project

## 1. Giới thiệu
**Tên đề tài:** Xây dựng hệ thống mạng cho Công ty cổ phần Đại Hoàng tại các phòng 304, 404, 503 A8.

- Học phần: Mạng máy tính
- Trường: Đại học Công nghiệp Hà Nội (HaUI)
- Hình thức: Bài tập lớn nhóm
- Năm: 2026

## 2. Mục tiêu dự án
- Thiết kế hệ thống mạng LAN kết nối ba phòng làm việc.
- Lựa chọn mô hình mạng và thiết bị phù hợp.
- Tính toán phân chia subnet và phân phối địa chỉ IP.
- Lập kế hoạch đi dây và dự trù chi phí triển khai.
- Thực hành quản trị người dùng, nhóm và dịch vụ DHCP trên Windows Server 2008.

## 3. Thiết kế hệ thống mạng
Dự án sử dụng mô hình mạng hình sao (Star Topology) với các thiết bị chuyển mạch.

Các khu vực triển khai:
- Phòng 304 - A8
- Phòng 404 - A8
- Phòng 503 - A8

Báo cáo bao gồm sơ đồ bố trí thiết bị, sơ đồ kết nối và phương án đi dây cho từng phòng.
### Hình ảnh thiết kế hệ thống mạng

#### 1. Sơ đồ mạng tổng thể
![Sơ đồ mạng tổng thể](01-overall-network-draft.png)

#### 2. Sơ đồ bố trí phòng
![Sơ đồ bố trí](02-room-layout.png)

#### 3. Sơ đồ topology mạng
![Network Topology](03-network-topology.png)

#### 4. Sơ đồ kết nối các phòng
![Kết nối các phòng](04-room-connections.png)

#### 5. Thiết kế đi dây phòng 304
![Phòng 304](05-room-304-cabling.png)

#### 6. Thiết kế đi dây phòng 404
![Phòng 404](06-room-404-cabling.png)

#### 7. Thiết kế đi dây phòng 503
![Phòng 503](07-room-503-cabling.png)

## 4. Phân chia địa chỉ IP
Mạng được cấp theo đề bài: 177.0.0.0.

Báo cáo sử dụng subnet mask 255.255.224.0 (/19) để phân chia ba mạng:

| Phòng | Network Address | Subnet Mask |
|---|---|---|
| 304 - A8 | 177.0.32.0 | 255.255.224.0 |
| 404 - A8 | 177.0.64.0 | 255.255.224.0 |
| 503 - A8 | 177.0.96.0 | 255.255.224.0 |

Lưu ý: 177.0.0.0 là không gian địa chỉ công cộng được sử dụng theo đề bài học thuật, không phải dải IP riêng khuyến nghị cho mạng LAN thực tế.

## 5. Quản trị hệ thống Windows Server
Các nội dung thực hành trong báo cáo:
- Thiết lập Domain trên Windows Server 2008.
- Tạo và quản lý tài khoản người dùng.
- Tạo nhóm và thêm thành viên vào nhóm.
- Thiết lập giới hạn thời gian đăng nhập từ 07:00 đến 16:00, thứ Hai đến thứ Bảy.
- Cài đặt và cấu hình DHCP cho ba phòng.

## 6. Kỹ năng và kiến thức
- Network Topology Design
- IPv4 Addressing & Subnetting
- LAN Infrastructure Planning
- Windows Server Administration
- User & Group Management
- DHCP Configuration
- Network Equipment & Cost Planning
- Teamwork & Technical Documentation

## 7. Báo cáo dự án
[Báo cáo bài tập lớn Mạng máy tính (Word)](report/Computer-Network-Project-Report.docx)

## 8. Ghi chú
Đây là dự án nhóm được thực hiện phục vụ học phần Mạng máy tính tại Đại học Công nghiệp Hà Nội. Nội dung và kết quả được trình bày trong báo cáo của nhóm.

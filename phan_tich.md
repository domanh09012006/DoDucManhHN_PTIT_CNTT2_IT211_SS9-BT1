# Phân tích: Vì sao không dùng System.out.println() trên Production

- Không có khả năng quản lý mức độ log (INFO, WARN, ERROR, DEBUG), gây khó khăn khi lọc và phân tích lỗi.

- Thiếu thông tin quan trọng như timestamp, thread, class name nên khó truy vết lỗi trong môi trường thực tế.

- Log từ System.out.println() không bền vững, dễ mất khi server restart và khó tích hợp với hệ thống monitoring/log
  management như ELK, Grafana hoặc Splunk.
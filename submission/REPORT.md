# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phạm Văn Chiêu · `2A202604033` |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-2a202604033-tf` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:062aae324f4d9a5dcbf75b8b96b002ad37215f0571956ee72785e483ad063b35` |

## Deploy và kiểm chứng API

- Kết quả deploy ECS Fargate qua Terraform (`./aws/lab.sh deploy-tf v1`):
  - `ecs_cluster = "day16-2a202604033-tf"`
  - `task_definition = "arn:aws:ecs:ap-southeast-2:681011174059:task-definition/day16-2a202604033-tf:1"`
  - `Deployed v1 (sha256:062aae324f4d9a5dcbf75b8b96b002ad37215f0571956ee72785e483ad063b35). Run aws/lab.sh endpoint to get the task URL.`

- Kết quả kiểm chứng API (`./aws/lab.sh verify`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "12291d6f1f3c4f2aa423b48738cecbbe", "reply": "Theo ghi chú Day 16, triển khai chatbot trên AWS cloud gồm các bước chính là: \n1. Đưa image của chatbot lên ECR (Elastic Container Registry).\n2. ECS (Elastic Container Service) sẽ lên lịch chạy service chatbot.\n3. Fargate cung cấp tài nguyên tính toán để chạy container.\n4. CloudWatch nhận và quản lý logs từ chatbot."}
```

## Đối chiếu log

- Dòng log từ CloudWatch (`/ecs/day16-2a202604033-tf`, chạy `MSYS_NO_PATHCONV=1 ./aws/lab.sh logs`):

```text
2026-12-01T08:05:19.633000+00:00 ecs/chatbot/62150dc5876a4971b8cb7bd1d828e3e0 INFO:     14.238.145.227:56706 - "GET /version HTTP/1.1" 200 OK
2026-12-01T08:05:24.544000+00:00 ecs/chatbot/62150dc5876a4971b8cb7bd1d828e3e0 INFO:     chat_ok request_id=12291d6f1f3c4f2aa423b48738cecbbe version=v1 latency_ms=4422 tool_calls=1
2026-12-01T08:05:24.545000+00:00 ecs/chatbot/62150dc5876a4971b8cb7bd1d828e3e0 INFO:     14.238.145.227:22659 - "POST /chat HTTP/1.1" 200 OK
```

- Đối chiếu:
  - `request_id`: `12291d6f1f3c4f2aa423b48738cecbbe` (khớp với `DAY16_SMOKE`)
  - `version` (release): `v1`
  - `tool_calls`: `1` (`latency_ms=4422`)

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM User `pvchiu` (`arn:aws:iam::681011174059:user/pvchiu`) qua profile `day16`, chạy `./aws/lab.sh deploy-tf v1` (Terraform và AWS CLI) để tạo VPC, subnet, Internet Gateway, Security Group, ECR repository, CloudWatch log group, IAM role và ECS Fargate service, đồng thời build/push image lên ECR.
- **Danh tính runtime:** ECS Task Execution Role `day16-2a202604033-tf-execution` chỉ được cấp quyền pull image từ ECR repo `day16-2a202604033-tf`, ghi log vào `/ecs/day16-2a202604033-tf` và `secretsmanager:GetSecretValue` đối với đúng ARN secret đã tạo. Ứng dụng chatbot chỉ gọi OpenAI API qua HTTPS nên container không cần ECS task role.
- **Đường request:** Máy học viên gửi HTTP request qua Internet Gateway vào public subnet tới public IPv4 của task Fargate trên cổng TCP `8080` (được Security Group `day16-2a202604033-tf-chatbot` giới hạn đúng IPv4 `/32` của học viên). Từ container, ứng dụng gọi ra OpenAI API qua outbound HTTPS (TCP `443`).
- **Secret:** Key OpenAI được lưu trong AWS Secrets Manager secret tự tạo `day16/day16-2a202604033-tf/llm-api-key/openai` (ARN: `arn:aws:secretsmanager:ap-southeast-2:681011174059:secret:day16/day16-2a202604033-tf/llm-api-key/openai-i61Wkn`). Khi khởi động task, ECS đọc secret theo ARN và inject vào biến môi trường `LLM_API_KEY` của container.

## Dọn tài nguyên

- Tên lab đã dọn: `day16-2a202604033-tf` (Region `ap-southeast-2`)
- Lệnh dọn hạ tầng Terraform: `./aws/lab.sh destroy-tf`
  - Kết quả: `Destroy complete! Resources: 18 destroyed.`
  - Bằng chứng hoàn tất: `cleanup_ok lab=day16-2a202604033-tf`
- Lệnh xóa secret tự tạo: `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:681011174059:secret:day16/day16-2a202604033-tf/llm-api-key/openai-i61Wkn",
    "Name": "day16/day16-2a202604033-tf/llm-api-key/openai",
    "DeletionDate": "2026-12-31T15:09:57.777000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- Không thực hiện phần tự chọn L4 (`v1 → v2 → v1`). Lượt chạy chính (`v1`) đã hoàn thành đầy đủ từ CP0 đến CP4.

# HsT Homestay

Phân tích nghiệp vụ hệ thống quản lý homestay nhỏ (PMS + booking engine). Viết bằng tiếng Việt. Repo đang **public**.

- `docs/`: tài liệu BMAD sinh ra (`planning-artifacts/`, `test-artifacts/`).
- `docs-BA/`: tài liệu BA (Data Model, entity, state diagram). **Chỉ nằm trên máy, đã có trong `.gitignore`, không bao giờ đưa lên GitHub** vì repo public.

## Máy người dùng và GitHub (bắt buộc)
GitHub là bản chuẩn duy nhất; máy người dùng chỉ kéo nhánh chính về, không sửa trực tiếp trên nhánh chính.
Nhánh chính: `main`. Folder trên máy: `~/Desktop/AICoding/HsT Homestay`.
1. Mọi file thuộc repo đi qua nhánh → PR → người dùng merge. Không ghi tay file thuộc repo vào folder trên máy.
2. Sau khi người dùng merge PR, nếu máy đang kết nối: `git fetch origin main` rồi `git merge --ff-only origin/main`. Gặp file chưa theo dõi trùng tên hoặc thay đổi riêng thì dừng, so từng file, hỏi người dùng.
3. Công cụ chỉ dùng trên máy (BMAD `_bmad/`, `.claude/`, pipeline tracker `_pipeline/`, `_versions/`, hook, cài đặt riêng) nằm trong `.gitignore`.
4. Repo public: không đưa lên `docs-BA/`, ảnh tải từ web (`ảnh hs/`), mật khẩu, khoá API, file `.env`.

Hướng dẫn đầy đủ: `docs-BA/HUONG_DAN_GIT_MAY_VA_GITHUB.md` trong repo Learning-Chinese-Misa.

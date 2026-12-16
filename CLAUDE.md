# HsT Homestay — chỉ dẫn cho Claude Code

## Máy người dùng và GitHub (bắt buộc)
GitHub là bản chuẩn duy nhất; máy người dùng chỉ kéo nhánh chính về, không sửa trực tiếp trên nhánh chính (`main`).
1. Mọi file thuộc repo đi qua nhánh → PR → người dùng merge. Không ghi tay file thuộc repo vào folder trên máy (`~/Desktop/AICoding/HsT Homestay`).
2. Sau khi người dùng merge PR, nếu máy đang kết nối: `git fetch origin main` rồi `git merge --ff-only origin/main`. Gặp file chưa theo dõi trùng tên hoặc thay đổi riêng thì dừng, so từng file, hỏi người dùng.
3. Công cụ chỉ dùng trên máy (pipeline BA, BMAD, hook, cài đặt `.claude/`) và ảnh tham khảo `ảnh hs/` nằm trong `.gitignore`.

Hướng dẫn đầy đủ: `docs-BA/HUONG_DAN_GIT_MAY_VA_GITHUB.md` của repo Learning-Chinese-Misa.

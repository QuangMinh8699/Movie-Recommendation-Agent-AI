# 🎬 Movie Recommendation Agent

## 📌 Giới thiệu
**Movie Recommendation Agent** là một ứng dụng AI giúp người dùng tìm ra **bộ phim phù hợp nhất với sở thích** của mình.  
Dựa trên mô tả hoặc yêu cầu từ người dùng (ví dụ: thể loại, diễn viên, phong cách, cảm xúc...), hệ thống sẽ **phân tích, tìm kiếm và gợi ý phim** một cách thông minh, kèm đầy đủ thông tin chi tiết như thể loại, điểm IMDb, tóm tắt nội dung, đạo diễn, diễn viên nổi bật và hơn thế nữa.

---

## ⚙️ Chức năng chính
- 💡 Hiểu và phân tích sở thích người dùng qua ngôn ngữ tự nhiên.
- 🎥 Đưa ra **gợi ý phim chi tiết**, có thể là kinh điển, đang thịnh hành hoặc ít người biết.
- 🔍 Tích hợp công cụ **Exa** để tìm kiếm thông tin phim theo thời gian thực.
- 🧠 Sử dụng mô hình ngôn ngữ mạnh mẽ của **Groq** (ví dụ: `llama-3.1-8b-instant`).
- 🧾 Trình bày kết quả rõ ràng bằng **Markdown**, có bảng, emoji và định dạng đẹp mắt.
- 🎞️ Cung cấp thêm trailer, nền tảng xem phim, hoặc các tựa phim sắp ra mắt.

---

## 🧰 Công nghệ sử dụng
| Thành phần | Mô tả |
|-------------|-------|
| **Python 3.10+** | Ngôn ngữ lập trình chính |
| **Agno** | Framework dùng để tạo và quản lý Agent |
| **Groq API** | Nền tảng model xử lý ngôn ngữ tự nhiên |
| **Exa API** | Công cụ tìm kiếm phim và nội dung liên quan |
| **Markdown Rendering** | Giúp hiển thị kết quả dễ đọc và bắt mắt |

---

## 🔄 Luồng hoạt động

<img width="750" height="768" alt="image" src="https://github.com/user-attachments/assets/8e452f68-25fe-4764-bf24-d80f3562f230" />

**Giải thích:**
1. Người dùng nhập yêu cầu (ví dụ: “Tôi muốn xem phim trinh thám giống Sherlock Holmes”).  
2. Agent sẽ phân tích ngữ nghĩa và xác định ý định người dùng.  
3. Model **Groq** xử lý phần hiểu ngôn ngữ tự nhiên.  
4. **Exa** tìm kiếm thông tin chi tiết về phim trên web.  
5. Agent kết hợp dữ liệu và trả về kết quả được trình bày đẹp bằng Markdown.

---

## 🚀 Hướng dẫn sử dụng

### 1️⃣ Cài đặt thư viện cần thiết
```bash
pip install agno
```

### 2️⃣ Thiết lập API Key
Tạo 2 biến môi trường trong hệ thống:
```bash
export GROQ_API_KEY="YOUR_GROQ_API_KEY"
export EXA_API_KEY="YOUR_EXA_API_KEY"
```
> Trên Windows (PowerShell):
> ```powershell
> setx GROQ_API_KEY "YOUR_GROQ_API_KEY"
> setx EXA_API_KEY "YOUR_EXA_API_KEY"
> ```

### 3️⃣ Chạy chương trình
```bash
python agent_movie_recommendation.py
```

### 4️⃣ Nhập yêu cầu
Ví dụ:
```
Enter your query: suggest me a good romantic comedy from the 2010s
```

### 5️⃣ Thoát chương trình
```
Enter your query: exit
```

---

## 💬 Ví dụ kết quả
<img width="1690" height="811" alt="image" src="https://github.com/user-attachments/assets/d0ac80ba-df56-4b29-87d0-6d7740890997" />

---

## 📄 Giấy phép
Dự án này được phát hành dưới giấy phép **MIT License** – bạn có thể tự do sử dụng và chỉnh sửa.

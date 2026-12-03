
```markdown
# Lab 04 - Tạo phong cách cho trang web với CSS (CSS Cơ bản)

Repository lưu trữ trang Portfolio cá nhân và toàn bộ bài thực hành **Lab 04** thuộc học phần Phát triển ứng dụng Web. Dự án minh họa cách vận dụng CSS3 để thiết kế giao diện, kiểm soát bố cục và tối ưu hóa hiển thị trên đa thiết bị.

---

## 1. Thông tin sinh viên

- **Họ và tên:** Đinh Thị Yến Nhi
- **MSSV:** 88242020348
- **Lớp:** V124TP2EE1
- **Ngành:** Thương mại Điện tử
- **Trường:** Đại học Kinh tế TP. Hồ Chí Minh (UEH)
- **Tài khoản GitHub:** [yeninhidinh](https://github.com/yeninhidinh)
- **Repository:** [https://github.com/yeninhidinh/CSS-CoBan](https://github.com/yeninhidinh/CSS-CoBan)

---

## 2. Mục tiêu thực hiện Lab 04

Bài thực hành giúp làm chủ kỹ thuật định dạng giao diện và bố cục trang web bằng CSS thông qua các mục tiêu trọng tâm:
- **Bộ chọn & Độ ưu tiên (Selectors & Specificity):** Nắm vững cách chọn phần tử (tag, class, id, pseudo-class, thuộc tính) và quy tắc tính độ ưu tiên, thứ tự ghi đè (Cascade) trong CSS.
- **Mô hình hộp (Box Model):** Kiểm soát chính xác kích thước và khoảng cách phần tử thông qua `content`, `padding`, `border` và `margin`.
- **Thẩm mỹ & Kiểu chữ (Typography & Styling):** Phối màu hài hòa, tích hợp Google Fonts và căn chỉnh khoảng cách văn bản giúp tối ưu trải nghiệm đọc.
- **Kỹ thuật dàn trang (Layout):** Xây dựng bố cục linh hoạt và chuẩn xác bằng **Flexbox** và **CSS Grid**.
- **Tương tác & Đa thiết bị (Transitions & Responsive):** Tạo hiệu ứng chuyển động mượt mà khi tương tác và thiết kế giao diện thích ứng (Responsive) trên cả máy tính lẫn điện thoại thông qua Media Queries.

---

## 3. Cấu trúc thư mục

Dự án được tổ chức khoa học theo từng thư mục chức năng để giảng viên dễ dàng theo dõi và kiểm tra:

```text
CSS-CoBan/
├── css/
│   └── style.css                     # File định dạng giao diện cho trang chủ Portfolio
├── images/                           # Tài nguyên hình ảnh chung của dự án
│   ├── flags/                        # Biểu tượng quốc kỳ (CA, DE, GB, US)
│   ├── social/                       # Biểu tượng mạng xã hội (email, facebook, flickr, rss, twitter)
│   ├── square/                       # Bộ ảnh vuông minh họa bài viết
│   ├── avatar.jpg                    # Ảnh đại diện sinh viên
│   ├── central-park.jpg
│   ├── glyphicons-halflings.png
│   ├── gray-gradient.gif
│   └── large-central-park.jpg
├── Lab04/                            # Thư mục tổng hợp 13 bài thực hành Lab 04
│   ├── Exercise01/                   # Bài thực hành 4.1
│   ├── Exercise02/                   # Bài thực hành 4.2
│   ├── Exercise03/                   # Bài thực hành 4.3
│   ├── Exercise04/                   # Bài thực hành 4.4
│   ├── Exercise05/                   # Bài thực hành 4.5
│   ├── Exercise06/                   # Bài thực hành 4.6
│   ├── Exercise07/                   # Bài thực hành 4.7
│   ├── Exercise08/                   # Bài thực hành 4.8
│   ├── Exercise09/                   # Bài thực hành 4.9
│   ├── Exercise10/                   # Bài thực hành 4.10
│   ├── Exercise11/                   # Bài thực hành 4.11
│   ├── Exercise12/                   # Bài thực hành 4.12
│   └── Exercise13/                   # Bài thực hành 4.13
├── 88242020348_ĐinhThịYếnNhi_Lab04.docx  # Báo cáo chi tiết kết quả thực hành Lab 04
├── index.html                        # Trang chủ Portfolio & mục lục điều hướng bài thực hành
└── README.md                         # Tài liệu mô tả tổng quan repository

```

---

## 4. Mô tả nội dung các nhóm Exercise

Toàn bộ 13 bài tập trong thư mục `Lab04/` được chia thành 4 nhóm kỹ thuật cốt lõi:

| Nhóm bài tập | Phạm vi | Nội dung thực hành trọng tâm |
| --- | --- | --- |
| **Nhóm 1: Cú pháp & Nhúng CSS** | `Exercise01` – `Exercise03` | Làm quen với các cách nhúng CSS, định dạng văn bản, màu sắc nền và liên kết file `.css` ngoài. |
| **Nhóm 2: Selectors & Cascade** | `Exercise04` – `Exercise06` | Thực hành các bộ chọn phần tử (class, id, hậu duệ, pseudo-classes) và xử lý độ ưu tiên, thứ tự áp dụng quy tắc CSS. |
| **Nhóm 3: Box Model & Typography** | `Exercise07` – `Exercise09` | Tinh chỉnh lề, vùng đệm, đường viền (`margin`, `padding`, `border`) và định dạng kiểu chữ, thành phần trang. |
| **Nhóm 4: Bố cục & Hoàn thiện trang** | `Exercise10` – `Exercise13` | Thiết kế bố cục trang *Share Your Travels*, căn chỉnh nội dung, hình ảnh và hoàn thiện giao diện tổng thể. |

*(Bên cạnh các bài tập trên, trang chủ `index.html` là trang Portfolio cá nhân gồm đầy đủ các phần: Thông tin cá nhân, Giới thiệu Lab 04, Danh sách Exercise, Kiến thức đã học, Tự đánh giá, Hồ sơ học tập và dự án, Kinh nghiệm làm việc, Kỹ năng chuyên môn và kỹ năng mềm, Thông tin liên hệ.)*

---

## 5. Đường dẫn GitHub Pages

* **Đường dẫn GitHub Pages (Trang chủ Portfolio):**
👉 [https://yeninhidinh.github.io/CSS-CoBan/](https://yeninhidinh.github.io/CSS-CoBan/)
* **Đường dẫn trực tiếp đến từng bài thực hành (`Lab04/ExerciseXX/...`):**
* Exercise 01: `https://yeninhidinh.github.io/CSS-CoBan/Lab04/Exercise01/lab04-exercise01.html`
* Exercise 08: `https://yeninhidinh.github.io/CSS-CoBan/Lab04/Exercise08/lab04-exercise08.html`
* Exercise 13: `https://yeninhidinh.github.io/CSS-CoBan/Lab04/Exercise13/lab04-exercise13.html`



---

## 6. Hướng dẫn truy cập các bài thực hành

### Cách 1: Truy cập trực tuyến qua GitHub Pages

1. Truy cập trang chủ GitHub Pages tại: [https://yeninhidinh.github.io/CSS-CoBan/](https://yeninhidinh.github.io/CSS-CoBan/).
2. Chọn mục **Danh sách Exercise** trên trang để mở nhanh các bài thực hành, hoặc đi thẳng tới đường dẫn theo cấu trúc:
`https://yeninhidinh.github.io/CSS-CoBan/Lab04/ExerciseXX/lab04-exerciseXX.html` *(thay `XX` bằng số bài từ `01` đến `13`)*.

### Cách 2: Truy cập trực tiếp từ Repository / Máy tính

1. Mở repository tại [https://github.com/yeninhidinh/CSS-CoBan](https://github.com/yeninhidinh/CSS-CoBan) hoặc clone dự án về máy tính:
```bash
git clone [https://github.com/yeninhidinh/CSS-CoBan.git](https://github.com/yeninhidinh/CSS-CoBan.git)

```


2. Mở thư mục `CSS-CoBan` bằng **VS Code**.
3. Mở `index.html` hoặc file `.html` bên trong thư mục `Lab04/Exercise01` – `Lab04/Exercise13`.
4. Chạy bằng **Live Server** (hoặc mở trực tiếp file `.html` bằng trình duyệt web).

---

## Công nghệ sử dụng

* **HTML5 & CSS3** (Box Model, Flexbox, CSS Grid, Media Queries)
* **Google Fonts**
* **Visual Studio Code & Live Server**
* **Git & GitHub Pages**


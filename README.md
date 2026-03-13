<div align="center">

# 🏆 Kho Đề Luyện Thi Tin Học — Lớp 10 Chuyên
### Vietnamese Informatics Competition Training Archive — Grade 10

<br/>

[![Ngôn ngữ / Language](https://img.shields.io/badge/🇻🇳%20Tiếng%20Việt-blue?style=for-the-badge)](README.md)
[![Language](https://img.shields.io/badge/🇬🇧%20English-gray?style=for-the-badge)](README_EN.md)

<br/>

[![Problems](https://img.shields.io/badge/Số%20bài-400%20bài-green?style=flat-square)](.)
[![Language](https://img.shields.io/badge/Ngôn%20ngữ-C%2B%2B17-blue?style=flat-square)](.)
[![Level](https://img.shields.io/badge/Cấp%20độ-Lớp%2010%20Chuyên-orange?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

</div>

---

## 📖 Giới thiệu

Đây là bộ tài liệu luyện thi **400 bài tập lập trình** dành cho học sinh thi vào lớp 10 chuyên Tin Học tại Việt Nam. Mỗi bài được trình bày theo chuẩn đề thi quốc tế, bao gồm:

- 📄 Đề bài chi tiết (tiếng Việt)
- 📥 Định dạng input/output rõ ràng
- ⚙️ Ràng buộc cụ thể
- 💡 Giải thích mẫu
- ✅ Code C++ tham chiếu
- 🧪 Bộ test đầy đủ

---

## 📂 Cấu trúc thư mục

```
📦 tin-hoc-lop-10-chuyen/
├── 📄 README.md              ← Bạn đang ở đây (Tiếng Việt)
├── 📄 README_EN.md           ← English version
├── 📁 vi/                    ← Toàn bộ 400 bài (Tiếng Việt)
│   ├── 📁 p1_co_ban/         ← 100 bài Cơ bản
│   │   ├── 📄 README.md
│   │   ├── 📄 bai_001-025.md
│   │   ├── 📄 bai_026-050.md
│   │   ├── 📄 bai_051-075.md
│   │   └── 📄 bai_076-100.md
│   ├── 📁 p2_trung_cap/      ← 100 bài Trung cấp
│   │   ├── 📄 README.md
│   │   ├── 📄 bai_001-025.md
│   │   ├── 📄 bai_026-050.md
│   │   ├── 📄 bai_051-075.md
│   │   └── 📄 bai_076-100.md
│   ├── 📁 p3_nang_cao/       ← 100 bài Nâng cao
│   │   ├── 📄 README.md
│   │   └── 📄 bai_*.md
│   └── 📁 p4_kho/            ← 100 bài Khó / Phân loại
│       ├── 📄 README.md
│       └── 📄 bai_*.md
├── 📁 en/                    ← All 400 problems (English)
└── 📁 .github/               ← GitHub config
```

---

## 🎯 Cấu trúc đề thi

Mỗi đề thi gồm **4 bài**, tương ứng 4 mức độ:

| Bài | Mức độ | Thời gian | Bộ nhớ | Chủ đề chính |
|-----|--------|-----------|--------|--------------|
| **Bài 1** | 🟢 Cơ bản | 1 giây | 256 MB | Vòng lặp, mảng, xâu, toán cơ bản |
| **Bài 2** | 🟡 Trung cấp | 1–2 giây | 256 MB | Sắp xếp, tìm kiếm nhị phân, mảng cộng dồn |
| **Bài 3** | 🟠 Nâng cao | 2 giây | 256 MB | Tham lam, quy hoạch động, chia để trị |
| **Bài 4** | 🔴 Khó / Phân loại | 3 giây | 256 MB | CTDL, QHĐ tối ưu, đồ thị cơ bản |

---

## 📚 Danh sách bài theo cấp độ

### 🟢 Cấp độ 1 — Cơ bản (100 bài)
> Dành cho học sinh nắm vững cú pháp C++, có khả năng viết thuật toán đơn giản.

<details>
<summary><b>Xem danh sách 100 bài cơ bản</b></summary>

| # | Tên bài | Kỹ năng |
|---|---------|---------|
| P1-001 | [Tổng chữ số](vi/p1_co_ban/bai_001-025.md#p1-001--tổng-chữ-số) | Vòng lặp, xâu số |
| P1-002 | [Đếm số chẵn lẻ](vi/p1_co_ban/bai_001-025.md#p1-002--đếm-số-chẵn-và-lẻ) | Điều kiện |
| P1-003 | [Kiểm tra số nguyên tố](vi/p1_co_ban/bai_001-025.md#p1-003--kiểm-tra-số-nguyên-tố) | Duyệt ước số |
| P1-004 | [Dãy Fibonacci](vi/p1_co_ban/bai_001-025.md#p1-004--dãy-fibonacci) | Lặp, long long |
| P1-005 | [Giai thừa (mod)](vi/p1_co_ban/bai_001-025.md#p1-005--giai-thừa-modulo) | Số học modular |
| P1-006 | [ƯCLN và BCNN](vi/p1_co_ban/bai_001-025.md#p1-006--ưcln-và-bcnn) | Thuật Euclid |
| P1-007 | [Kiểm tra số chính phương](vi/p1_co_ban/bai_001-025.md#p1-007--kiểm-tra-số-chính-phương) | sqrt, brute force |
| P1-008 | [Đếm ước số](vi/p1_co_ban/bai_001-025.md#p1-008--đếm-ước-số) | Duyệt |
| P1-009 | [Chuỗi đối xứng](vi/p1_co_ban/bai_001-025.md#p1-009--chuỗi-đối-xứng-palindrome) | Xâu ký tự |
| P1-010 | [Vị trí phần tử lớn nhất](vi/p1_co_ban/bai_001-025.md#p1-010--vị-trí-phần-tử-lớn-nhất) | Quét tuyến tính |
| P1-011 | [Đảo ngược mảng](vi/p1_co_ban/bai_001-025.md#p1-011--đảo-ngược-mảng) | Mảng |
| P1-012 | [Đếm nguyên âm](vi/p1_co_ban/bai_001-025.md#p1-012--đếm-nguyên-âm) | Xâu ký tự |
| P1-013 | [Số chữ số 0 cuối N!](vi/p1_co_ban/bai_001-025.md#p1-013--số-chữ-số-0-cuối-trong-n) | Lý thuyết số |
| P1-014 | [Phần tử lớn thứ hai](vi/p1_co_ban/bai_001-025.md#p1-014--phần-tử-lớn-thứ-hai) | Sắp xếp |
| P1-015 | [Tổng các số nguyên tố](vi/p1_co_ban/bai_001-025.md#p1-015--tổng-các-số-nguyên-tố-đến-n) | Sàng Eratosthenes |
| P1-016 | [Số Armstrong](vi/p1_co_ban/bai_001-025.md#p1-016--số-armstrong) | Chữ số, lũy thừa |
| P1-017 | [Đếm bội số trong đoạn](vi/p1_co_ban/bai_001-025.md#p1-017--đếm-bội-số-trong-đoạn) | Chia có dư |
| P1-018 | [Nhị phân sang thập phân](vi/p1_co_ban/bai_001-025.md#p1-018--nhị-phân-sang-thập-phân) | Hệ cơ số |
| P1-019 | [Thập phân sang nhị phân](vi/p1_co_ban/bai_001-025.md#p1-019--thập-phân-sang-nhị-phân) | Hệ cơ số |
| P1-020 | [Đếm hoán đổi Bubble Sort](vi/p1_co_ban/bai_001-025.md#p1-020--đếm-số-lần-hoán-đổi-bubble-sort) | Mô phỏng |
| P1-021 | [Lũy thừa nhanh](vi/p1_co_ban/bai_001-025.md#p1-021--lũy-thừa-nhanh) | Fast exponentiation |
| P1-022 | [Đếm cặp có tổng K](vi/p1_co_ban/bai_001-025.md#p1-022--đếm-cặp-có-tổng-bằng-k) | Brute force O(N²) |
| P1-023 | [Chuyển vị ma trận](vi/p1_co_ban/bai_001-025.md#p1-023--chuyển-vị-ma-trận) | Mảng 2 chiều |
| P1-024 | [Dãy liên tiếp dài nhất](vi/p1_co_ban/bai_001-025.md#p1-024--dãy-số-liên-tiếp-dài-nhất) | Set |
| P1-025 | [Chuyển số La Mã](vi/p1_co_ban/bai_001-025.md#p1-025--chuyển-số-sang-la-mã) | Ánh xạ |
| P1-026 | [Dấu ngoặc hợp lệ](vi/p1_co_ban/bai_026-050.md#p1-026--kiểm-tra-dấu-ngoặc-hợp-lệ) | Stack |
| P1-027 | [Tổng đoạn mảng (truy vấn)](vi/p1_co_ban/bai_026-050.md#p1-027--tổng-đoạn-mảng) | Mảng cộng dồn |
| P1-028 | [Kiểm tra hoán vị chữ cái](vi/p1_co_ban/bai_026-050.md#p1-028--kiểm-tra-hoán-vị-chữ-cái) | Tần suất |
| P1-029 | [Dãy con có tổng lớn nhất](vi/p1_co_ban/bai_026-050.md#p1-029--dãy-con-liên-tiếp-có-tổng-lớn-nhất) | Kadane |
| P1-030 | [Tần suất chữ số](vi/p1_co_ban/bai_026-050.md#p1-030--tần-suất-chữ-số) | Đếm |
| P1-031–050 | [Xem tại đây](vi/p1_co_ban/bai_026-050.md) | Nhiều chủ đề |
| P1-051–075 | [Xem tại đây](vi/p1_co_ban/bai_051-075.md) | Nhiều chủ đề |
| P1-076–100 | [Xem tại đây](vi/p1_co_ban/bai_076-100.md) | Nhiều chủ đề |

</details>

---

### 🟡 Cấp độ 2 — Trung cấp (100 bài)
> Yêu cầu nắm vững các thuật toán cơ bản và độ phức tạp O(N log N).

<details>
<summary><b>Xem danh sách 100 bài trung cấp</b></summary>

| # | Tên bài | Kỹ năng |
|---|---------|---------|
| P2-001 | [Hai con trỏ — Tổng bằng K](vi/p2_trung_cap/bai_001-025.md#p2-001--hai-con-trỏ--tổng-bằng-k) | Two pointers |
| P2-002 | [Phần tử đa số](vi/p2_trung_cap/bai_001-025.md#p2-002--phần-tử-đa-số) | Boyer-Moore |
| P2-003 | [Độ dài LIS](vi/p2_trung_cap/bai_001-025.md#p2-003--độ-dài-dãy-tăng-dài-nhất-lis) | Patience sort |
| P2-004 | [Trộn hai mảng đã sắp xếp](vi/p2_trung_cap/bai_001-025.md#p2-004--trộn-hai-mảng-đã-sắp-xếp) | Merge |
| P2-005 | [Tìm kiếm nhị phân theo giá trị](vi/p2_trung_cap/bai_001-025.md#p2-005--tìm-kiếm-nhị-phân-theo-giá-trị) | Binary search |
| P2-006 | [Cửa sổ trượt — Giá trị lớn nhất](vi/p2_trung_cap/bai_001-025.md#p2-006--cửa-sổ-trượt--giá-trị-lớn-nhất) | Deque monotone |
| P2-007 | [Tổng ma trận con 2D](vi/p2_trung_cap/bai_001-025.md#p2-007--tổng-ma-trận-con-2d) | Prefix sum 2D |
| P2-008 | [Đếm mảng con có tổng K](vi/p2_trung_cap/bai_001-025.md#p2-008--đếm-mảng-con-có-tổng-bằng-k) | Prefix + HashMap |
| P2-009–025 | [Xem tại đây](vi/p2_trung_cap/bai_001-025.md) | Nhiều chủ đề |
| P2-026–050 | [Xem tại đây](vi/p2_trung_cap/bai_026-050.md) | Nhiều chủ đề |
| P2-051–075 | [Xem tại đây](vi/p2_trung_cap/bai_051-075.md) | Nhiều chủ đề |
| P2-076–100 | [Xem tại đây](vi/p2_trung_cap/bai_076-100.md) | Nhiều chủ đề |

</details>

---

### 🟠 Cấp độ 3 — Nâng cao (100 bài)
> Yêu cầu tư duy thuật toán, quy hoạch động, tham lam.

<details>
<summary><b>Xem danh sách 100 bài nâng cao</b></summary>

| # | Tên bài | Kỹ năng |
|---|---------|---------|
| P3-001 | [Chọn hoạt động tối ưu](vi/p3_nang_cao/bai_001-025.md#p3-001--chọn-hoạt-động-tối-ưu) | Tham lam |
| P3-002 | [Ba lô phân số](vi/p3_nang_cao/bai_001-025.md#p3-002--ba-lô-phân-số) | Tham lam |
| P3-003 | [Đổi tiền — Ít xu nhất](vi/p3_nang_cao/bai_001-025.md#p3-003--đổi-tiền--ít-xu-nhất) | QHĐ |
| P3-004 | [Ba lô 0/1](vi/p3_nang_cao/bai_001-025.md#p3-004--ba-lô-01) | QHĐ |
| P3-005 | [Dãy con chung dài nhất (LCS)](vi/p3_nang_cao/bai_001-025.md#p3-005--dãy-con-chung-dài-nhất-lcs) | QHĐ |
| P3-006–100 | [Xem tại đây](vi/p3_nang_cao/) | Nhiều chủ đề |

</details>

---

### 🔴 Cấp độ 4 — Khó / Phân loại (100 bài)
> Phân loại thí sinh xuất sắc. Yêu cầu CTDL nâng cao, tối ưu hóa.

<details>
<summary><b>Xem danh sách 100 bài khó</b></summary>

| # | Tên bài | Kỹ năng |
|---|---------|---------|
| P4-001 | [Phân chia công việc cho K thợ](vi/p4_kho/bai_001-025.md#p4-001--phân-chia-công-việc-cho-k-thợ) | Tìm nhị phân trên đáp án |
| P4-002 | [Hình chữ nhật lớn nhất trong cột](vi/p4_kho/bai_001-025.md#p4-002--hình-chữ-nhật-lớn-nhất-trong-biểu-đồ-cột) | Stack đơn điệu |
| P4-003 | [Đếm số nghịch thế](vi/p4_kho/bai_001-025.md#p4-003--đếm-số-nghịch-thế) | Merge sort |
| P4-004 | [Segment Tree — Truy vấn tổng + Cập nhật](vi/p4_kho/bai_001-025.md#p4-004--segment-tree--tổng-đoạn-với-cập-nhật-điểm) | Segment tree |
| P4-005–100 | [Xem tại đây](vi/p4_kho/) | Nhiều chủ đề |

</details>

---

## 🚀 Hướng dẫn sử dụng

### Biên dịch và chạy

```bash
# Biên dịch
g++ -O2 -std=c++17 -o solution solution.cpp

# Chạy với file test
./solution < input.txt > output.txt

# Kiểm tra đáp án
diff output.txt expected.txt
```

### Cấu trúc mỗi bài trong kho

```
## P1-001 — Tổng chữ số

### 📋 Đề bài
...

### 📥 Định dạng Input
...

### 📤 Định dạng Output
...

### 📊 Ràng buộc
...

### 💡 Ví dụ
Input: 1234
Output: 10

### 🔍 Giải thích
...

### ✅ Code C++ tham khảo
```cpp
...
```

### 🧪 Bộ test
...
```

---

## 📊 Thang điểm & Đánh giá

| Điểm | Xếp loại | Tiêu chí |
|------|----------|----------|
| 90–100% | 🥇 Xuất sắc | Giải được cả 4 bài trong thời gian |
| 75–89% | 🥈 Giỏi | Giải đúng 3 bài, làm được phần P4 |
| 60–74% | 🥉 Khá | Giải đúng P1, P2 và phần lớn P3 |
| 50–59% | ✅ Đạt | Giải được P1 và phần lớn P2 |
| < 50% | ❌ Chưa đạt | Không hoàn thành P1 |

---

## 🗺️ Lộ trình học tập gợi ý

```
Tuần 1–2:   P1-001 → P1-030  (Nền tảng C++, vòng lặp, mảng)
Tuần 3–4:   P1-031 → P1-060  (Xâu, toán số học, brute force)
Tuần 5–6:   P1-061 → P1-100  (Ma trận, đệ quy đơn giản)
Tuần 7–8:   P2-001 → P2-030  (Sắp xếp, tìm kiếm nhị phân)
Tuần 9–10:  P2-031 → P2-070  (Two pointers, sliding window)
Tuần 11–12: P2-071 → P2-100  (Prefix sum, frequency map)
Tuần 13–14: P3-001 → P3-040  (Tham lam cơ bản)
Tuần 15–16: P3-041 → P3-080  (Quy hoạch động)
Tuần 17–18: P3-081 → P3-100  (Chia để trị, tối ưu hóa)
Tuần 19–20: P4-001 → P4-040  (CTDL nâng cao)
Tuần 21–22: P4-041 → P4-070  (Đồ thị, xử lý xâu)
Tuần 23–24: P4-071 → P4-100  (Luyện đề thi tổng hợp)
```

---

## 💻 Yêu cầu hệ thống

| Mục | Yêu cầu |
|-----|---------|
| Compiler | GCC 9+ hoặc MSVC 2019+ |
| Chuẩn | C++17 |
| Tối ưu | `-O2` |
| Hệ điều hành | Windows / Linux / macOS |
| IDE gợi ý | VS Code + C/C++ Extension, CLion, Code::Blocks |

---

## 🤝 Đóng góp

Chào đón mọi đóng góp! Vui lòng:

1. **Fork** repository này
2. Tạo **branch** mới: `git checkout -b them-bai-moi`
3. **Commit** thay đổi: `git commit -m 'Thêm bài P1-101'`
4. **Push**: `git push origin them-bai-moi`
5. Tạo **Pull Request**

---

## 📜 Giấy phép

Dự án này sử dụng giấy phép [MIT License](LICENSE). Tự do sử dụng, sao chép, chỉnh sửa cho mục đích học tập và giảng dạy.

---

<div align="center">

**⭐ Nếu kho này hữu ích, hãy cho một ngôi sao nhé! ⭐**

Made with ❤️ for Vietnamese students

</div>

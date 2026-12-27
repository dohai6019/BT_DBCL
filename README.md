---
mssv: "K235480106019"
ho_ten: "Đỗ Ngọc Hải"
lop: "K59KTP.k01"
x: 0
y: 1
z: 9
min_val: 7
max_val: 26
x_mod_4: 0
y_mod_3: 1
z_mod_3: 0
---
## Cau_1_EP_BVA
### 1.1_Bang_Phan_Vung_EP

| Ma_Vung | Mo_Ta_Phan_Vung | Loai (Valid/Invalid) | Gia_Tri_Dai_Dien | Ket_Qua_Mong_Doi |
| :--- | :--- | :--- | :--- | :--- |
| EP1 | Tieu de dai tu 7 den 26 ky tu, khong co khoang trang va khong chua chuoi script | Valid | Demo_K235480106019 | Accept |
| EP2 | Tieu de ngan hon 7 ky tu | Invalid | Bai123 | Reject |
| EP3 | Tieu de dai hon 26 ky tu | Invalid | TieuDeQuaDai12345678901234567890 | Reject |
| EP4 | Tieu de co chua khoang trang | Invalid | Bai Viet | Reject |
| EP5 | Tieu de chua chuoi script | Invalid | <script>alert(1)</script> | Reject |

### 1.2_Bang_Gia_Tri_Bien_BVA
| Diem_Bien | Gia_Tri_Cu_The | Du_Lieu_Mau | Ket_Qua_Mong_Doi (Accept/Reject) |
| :--- | :--- | :--- | :--- |
| Min - 1 | 6 | BaiVt1 | Reject |
| Min | 7 | BaiViet | Accept |
| Min + 1 | 8 | BaiViet1 | Accept |
| Max - 1 | 25 | TieuDe_K235480106019_1234 | Accept |
| Max | 26 | TieuDe_K235480106019_12345 | Accept |
| Max + 1 | 27 | TieuDe_K235480106019_123456 | Reject |

## Cau_2_Decision_Table
### 2.1_Bang_Day_Du_8_Quy_Tac
| Dieu_Kien_Hanh_Dong | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| C1 | T | T | T | T | F | F | F | F |
| C2 | T | T | F | F | T | T | F | F |
| C3 | T | F | T | F | T | F | T | F |
| Ket_Qua | Hoan tien 100% | Tu choi | Doi moi/Bao hanh | Tu choi | Tu choi | Tu choi | Tu choi | Tu choi |

### 2.2_Bang_Rut_Gon
| Dieu_Kien_Hanh_Dong | G1 | G2 | G3 | G4 |
| :--- | :-: | :-: | :-: | :-: |
| C1 | F | T | T | T |
| C2 | - | - | T | F |
| C3 | - | F | T | T |
| Ket_Qua | Tu choi | Tu choi | Hoan tien 100% | Doi moi/Bao hanh |
- **So_Test_Case_Toi_Thieu:** 4

## Cau_3_State_Transition_Use_Case
### 3.1_Chuyen_Doi_Hop_Le
| STT | Trang_Thai_Hien_Tai | Su_Kien_Hanh_Dong | Trang_Thai_Dich |
| :---: | :--- | :--- | :--- |
| 1 | Chua co phieu | Khach hang gui yeu cau doi tra | Requested |
| 2 | Requested | He thong kiem tra va xac nhan du 3 dieu kien doi tra | Approved |
| 3 | Approved | Khach hang gui tra san pham va bo phan tiep nhan xac nhan da nhan hang | Returned |
| 4 | Returned | Bo phan xu ly hoan tat giao dich hoan tien | Refunded |
| 5 | Requested | He thong kiem tra khong du dieu kien doi tra | Rejected |

### 3.2_Chuyen_Doi_Cam
| STT | Trang_Thai_Hien_Tai | Su_Kien_Cam | Ket_Qua_Mong_Doi_Khi_Chan |
| :---: | :--- | :--- | :--- |
| 1 | Requested | Chuyen truc tiep sang Refunded khi chua duoc Approved va chua Returned | He thong chan chuyen trang thai, hien thong bao loi, phieu van giu trang thai Requested va khong tao giao dich hoan tien |
| 2 | Requested | Chuyen truc tiep sang Returned khi chua duoc Approved | He thong chan chuyen trang thai, hien thong bao khong the tiep nhan hang khi chua duoc duyet, phieu van giu trang thai Requested |

### 3.3_Use_Case_Testing
- **Tac_Nhan:** Khach hang.

- **Tien_Dieu_Kien:** Khach hang da nhan san pham, gui yeu cau doi tra trong vong 8 ngay ke tu khi nhan hang, san pham con nguyen tem niem phong va co hoa don dien tu hop le.

- **Luong_Chinh:**
  1) Khach hang dang nhap vao he thong va mo chuc nang yeu cau doi tra hang.
  2) Khach hang nhap thong tin don hang, ly do doi tra va gui yeu cau kem hoa don dien tu.
  3) He thong kiem tra 3 dieu kien C1, C2, C3. Neu tat ca deu hop le, he thong tao phieu RMA va chuyen trang thai Requested sang Approved.
  4) Khach hang gui tra san pham va bo phan tiep nhan xac nhan da nhan hang. He thong chuyen trang thai sang Returned.
  5) Bo phan xu ly thuc hien hoan tien 100%. Khi hoan tat, he thong chuyen trang thai sang Refunded va thong bao cho khach hang.

- **Luong_Ngoai_Le:**
  1) Neu khach hang gui yeu cau qua 8 ngay, he thong tu choi yeu cau va chuyen trang thai sang Rejected.
  2) Neu khach hang khong co hoa don dien tu hop le, he thong tu choi yeu cau va thong bao ly do.
  3) Neu san pham khong con nguyen tem niem phong nhung van gui dung han va co hoa don hop le, he thong chi ho tro doi moi/bao hanh, khong hoan tien 100%.
  4) Neu co yeu cau chuyen trang thai Requested truc tiep sang Refunded hoac Returned, he thong chan thao tac va giu nguyen trang thai hien tai.
  
## Cau_4_Test_Cases_Va_Phan_Bien
### 4.1_Hai_Test_Case_Chuan
| TC_ID | Ten_TC | Tien_Dieu_Kien | Du_Lieu_Dau_Vao | Cac_Buoc | Ket_Qua_Mong_Doi | Loai_Ky_Thuat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_01 | Tao bai viet voi tieu de hop le | Nguoi dung da dang nhap va co quyen tao bai viet tren Flask | title = Demo_K235480106019 (18 ky tu) | 1) Mo chuc nang tao bai viet. 2) Nhap tieu de Demo_K235480106019. 3) Nhap cac truong bat buoc. 4) Bam Luu. | He thong chap nhan tieu de, luu bai viet thanh cong, hien thong bao tao bai viet thanh cong va luu dung tieu de vao CSDL. | Positive / EP |
| TC_02 | Chan chuyen trang thai RMA khong hop le | Phieu RMA ton tai va dang o trang thai Requested | Yeu cau chuyen trang thai tu Requested sang Refunded | 1) Mo chi tiet phieu RMA. 2) Gui yeu cau chuyen thang sang Refunded. 3) Kiem tra phan hoi va trang thai phieu. | He thong tu choi chuyen trang thai, hien thong bao loi, phieu van giu trang thai Requested va khong tao giao dich hoan tien. | Negative / State Transition |

### 4.2_Phan_Bien_Peer_Review
- **Loi_1:** Tien dieu kien bi bo trong, khong xac dinh nguoi dung da dang nhap vao trang Dang nhap hay chua, tai khoan co ton tai va dang hoat dong hay khong. Dieu nay lam cho viec kiem thu khong co co so ro rang.

- **Loi_2:** Du lieu dau vao ghi "Tai khoan bat ky" nen khong cu the. Ket qua mong doi "He thong chay dung, khong co loi xay ra" qua chung chung, khong xac dinh ro dang nhap thanh cong thi he thong phai hien thi gi hoac chuyen den trang nao.

| TC_ID | Ten_TC | Tien_Dieu_Kien | Du_Lieu_Dau_Vao | Cac_Buoc | Ket_Qua_Mong_Doi | Loai_Ky_Thuat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_FIX | Kiem tra dang nhap voi tai khoan hop le | Nguoi dung dang o trang Dang nhap, tai khoan da duoc tao, dang hoat dong va co quyen truy cap | Ten dang nhap: tai_khoan_test_hop_le; Mat khau: mat_khau_dung_cua_tai_khoan_test | 1) Mo trang Dang nhap. 2) Nhap dung ten dang nhap va mat khau cua tai khoan kiem thu. 3) Bam nut Dang nhap. 4) Kiem tra ket qua dang nhap. | He thong xac thuc thanh cong, tao phien dang nhap, chuyen nguoi dung den trang chu hoac trang quan tri theo quyen tai khoan, hien thi thong tin nguoi dung va khong hien thong bao sai tai khoan hoac mat khau. | Positive / Functional |

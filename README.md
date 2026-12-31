# Quản lý kho — bản phát hành

Kho này là nơi phát hành chính thức của phần mềm **Quản lý kho**: bộ cài máy chủ, bộ cài máy trạm và gói cập nhật đã ký. Kho chỉ chứa tệp cài đặt và hướng dẫn, không chứa mã nguồn.

**[Tải bản mới nhất](https://github.com/gocnho/quanlykho-phat-hanh/releases/latest)** · [Tất cả các bản](https://github.com/gocnho/quanlykho-phat-hanh/releases)

## Phần mềm này là gì

Quản lý kho là phần mềm quản lý mua bán, kho hàng, thu chi và công nợ cho doanh nghiệp, chạy trong mạng nội bộ của chính doanh nghiệp.

- **Ứng dụng Windows gốc.** Máy trạm và máy chủ đều là chương trình Windows, không chạy trong trình duyệt.
- **Dữ liệu nằm tại doanh nghiệp.** Cơ sở dữ liệu đặt trên máy chủ của doanh nghiệp; phần mềm làm việc bình thường khi không có Internet. Internet chỉ cần khi máy chủ tự tải bản cập nhật từ kho này.
- **Nhiều máy trạm, một máy chủ.** Các máy trạm trong mạng tự tìm thấy máy chủ và kết nối qua kênh mã hoá.

Phạm vi nghiệp vụ:

| Nhóm | Nội dung |
|---|---|
| Hàng hoá, đối tác | Danh mục hàng hoá, đơn vị tính, kho, khách hàng, nhà cung cấp |
| Mua, bán | Phiếu bán, báo giá, khách trả hàng, phiếu mua |
| Kho | Phiếu nhập, xuất, chuyển kho, kiểm kê; tồn kho, sổ nhập – xuất – tồn, giá vốn |
| Tiền | Phiếu thu, phiếu chi, quỹ tiền mặt và ngân hàng, sổ quỹ |
| Công nợ | Phải thu, phải trả, đối trừ chứng từ |
| Kỳ kế toán | Số dư đầu kỳ, chốt kỳ, hoàn tác chốt kỳ |
| Báo cáo | Báo cáo bán hàng, mua hàng, tồn kho, công nợ, quỹ; in phiếu và xuất Excel |
| Vận hành | Sao lưu, phục hồi, cập nhật, nhật ký — thao tác trong ứng dụng Quản lý máy chủ |

## Các tệp trong mỗi bản phát hành

| Tệp | Dùng khi nào |
|---|---|
| `QuanLyKho-Server-<phiên bản>.exe` | Cài máy chủ lần đầu, hoặc sửa một bản cài bị dừng giữa chừng. Bộ cài này đã kèm cơ sở dữ liệu và bộ cài máy trạm. |
| `QuanLyKho-Client-<phiên bản>.exe` | Cài máy trạm bằng tay. Bình thường không cần tải ở đây: máy trạm lấy bộ cài từ trang tải của máy chủ. |
| `QuanLyKho-Client-<phiên bản>.exe.minisig` | Chữ ký của bộ cài máy trạm. |
| `quanlykho-server-<phiên bản>.qlkpkg` | Gói cập nhật máy chủ, dùng cho máy chủ đã cài. Máy chủ có Internet tự tải gói này; máy không có Internet thì chép tay. |
| `quanlykho-server-<phiên bản>.qlkpkg.minisig` | Chữ ký của gói cập nhật. Luôn đi cùng tệp `.qlkpkg`. |
| `SHA256SUMS.txt` | Mã SHA-256 của mọi tệp trong bản phát hành. |

## Yêu cầu

**Máy chủ**

- Windows 10 hoặc Windows 11, 64-bit; tài khoản có quyền quản trị để cài.
- Ổ cứng gắn trong, định dạng NTFS, còn trống ít nhất 4 GiB. Dữ liệu lớn thì cần thêm.
- Các cổng 5000, 5001, 5002 và 59002 chưa có chương trình nào dùng. Cổng 5000 đổi được lúc cài.
- Địa chỉ IP của máy chủ trong mạng nội bộ không đổi.

**Máy trạm**

- Windows 10 hoặc Windows 11, 64-bit, cùng mạng nội bộ với máy chủ.
- Với các bản tới 1.0.2: máy chưa có Microsoft Visual C++ Redistributable 2015–2022 (x64) thì cài gói đó của Microsoft trước.

## Cài mới

1. Tải `QuanLyKho-Server-<phiên bản>.exe` từ [bản mới nhất](https://github.com/gocnho/quanlykho-phat-hanh/releases/latest) và chạy trên máy chủ bằng tài khoản quản trị. Giữ các giá trị gợi ý trừ khi có lý do đổi.
2. Cài xong, ứng dụng **Quản lý máy chủ** hiện địa chỉ máy chủ và mã nhận diện. Ghi lại mã này.
3. Trên từng máy trạm, mở trình duyệt tới trang tải của máy chủ (địa chỉ máy chủ kèm `/downloads`), tải bộ cài máy trạm và chạy. Cài riêng cho từng tài khoản Windows, không chạy bằng "Run as administrator".
4. Mở **Quản lý kho** trên máy trạm, chọn máy chủ trong danh sách, so mã nhận diện trên màn hình với mã đã ghi ở bước 2. Chỉ bấm **Tin cậy** khi hai mã giống hệt nhau.
5. Đăng nhập.

Bộ cài hiện chưa có chứng thư ký mã của Windows, nên Windows SmartScreen có thể hiện cảnh báo khi chạy. Hãy kiểm tệp theo mục [Kiểm tra tệp tải về](#kiểm-tra-tệp-tải-về), sau đó chọn **More info** → **Run anyway**.

## Cập nhật

Nên cập nhật ngoài giờ làm việc. Máy chủ tự sao lưu trước khi cập nhật và tự quay về bản cũ nếu bản mới không chạy được.

**Máy chủ có Internet**

1. Mở Quản lý máy chủ → **Cập nhật** → **Kiểm tra lại**.
2. Bấm **Tải về**, chờ dòng "Đã tải, chữ ký hợp lệ".
3. Bấm **Cập nhật lên …**.

**Máy chủ không có Internet**

Tải cả hai tệp `quanlykho-server-<phiên bản>.qlkpkg` và `quanlykho-server-<phiên bản>.qlkpkg.minisig` ở một máy khác, chép vào cùng một thư mục trên máy chủ, rồi cập nhật từ thư mục đó theo tài liệu vận hành đi kèm bản cài.

**Máy trạm**

Không phải cài lại từng máy. Sau khi máy chủ lên bản mới, máy trạm mở lên sẽ báo "Cần cập nhật ứng dụng"; bấm **Cập nhật ngay** là máy trạm tự lấy bản mới từ máy chủ và mở lại.

## Kiểm tra tệp tải về

Mỗi bản phát hành được ký bằng [minisign](https://jedisct1.github.io/minisign/) (Ed25519). Máy chủ và máy trạm tự kiểm chữ ký trước khi cập nhật và từ chối gói không khớp. Người cài cũng có thể tự kiểm.

**Mã SHA-256** (PowerShell):

```powershell
Get-FileHash .\QuanLyKho-Server-1.0.2.exe -Algorithm SHA256
```

So kết quả với dòng tương ứng trong `SHA256SUMS.txt` của cùng bản phát hành.

**Chữ ký minisign:**

```powershell
# Gói cập nhật máy chủ
minisign -Vm quanlykho-server-1.0.2.qlkpkg -P RWTwSI+dSwI+87D9bBhAERmcmxnEfMqNyCwSUmE15DtHkSOwMof6Mne8

# Bộ cài máy trạm
minisign -Vm QuanLyKho-Client-1.0.2.exe -P RWQCugsE7hf6nIJ0uMvYAGeLFGe3xsGAGEbQ1w22TBk7tPYBQLPcIJ30
```

| Dùng cho | Mã khoá | Khoá công khai |
|---|---|---|
| Gói cập nhật máy chủ (`.qlkpkg`) | `F33E024B9D8F48F0` | `RWTwSI+dSwI+87D9bBhAERmcmxnEfMqNyCwSUmE15DtHkSOwMof6Mne8` |
| Bộ cài máy trạm (`.exe`) | `9CFA17EE040BBA02` | `RWQCugsE7hf6nIJ0uMvYAGeLFGe3xsGAGEbQ1w22TBk7tPYBQLPcIJ30` |

Chỉ dùng tệp tải từ trang Releases của kho này. Tệp có mã SHA-256 hoặc chữ ký không khớp thì không cài.

## Phiên bản

Số phiên bản có dạng `chính.phụ.sửa-lỗi`. Ghi chú của từng bản trên trang [Releases](https://github.com/gocnho/quanlykho-phat-hanh/releases) nêu những gì thay đổi, cách lên từ bản trước, cơ sở dữ liệu có đổi cấu trúc hay không, và các điểm đã biết nhưng chưa sửa.

Luôn cập nhật máy chủ trước; máy trạm tự theo sau.

## Hỗ trợ

Liên hệ khi cần cài đặt, cập nhật, chuyển dữ liệu hoặc gặp sự cố:

| Kênh | Thông tin |
|---|---|
| Điện thoại / Zalo | 0385085025 |
| Telegram | [daovina](https://t.me/daovina) |
| Email | [088284@gmail.com](mailto:088284@gmail.com) |
| Website | [inhanh.com](https://inhanh.com) |

Khi báo sự cố, cho biết phiên bản đang dùng (xem ở trang Cập nhật của Quản lý máy chủ), việc đang làm lúc xảy ra lỗi và câu thông báo trên màn hình.

Kho này là kho công khai. Không đăng dữ liệu kinh doanh, tên khách hàng, mật khẩu, tệp sao lưu hay nhật ký chưa lược thông tin lên mục Issues.

# Vườn Câu Pixel Online

Game làm vườn và câu cá nhiều người chơi. Mọi người thấy nhau đi lại trong làng, chat chung và dùng chung đồng hồ (thương nhân xuất hiện cùng giờ cho tất cả). Nông trại, túi đồ và thú cưng của mỗi người lưu riêng trên trình duyệt của họ.

## Cấu trúc
- `server.js`: máy chủ Node (HTTP + WebSocket tại `/ws`)
- `public/index.html`: toàn bộ game (client)
- `render.yaml`, `package.json`: cấu hình Render

## Chạy thử trên máy
```
npm install
npm start
```
Mở `http://localhost:3000` ở hai tab để thấy nhau.

## Đưa lên Render
1. Tạo repo GitHub và đẩy toàn bộ thư mục này lên.
2. Vào https://dashboard.render.com → **New → Blueprint** (hoặc **New → Web Service**) và chọn repo.
3. Nếu dùng Web Service thủ công: Runtime **Node**, Build Command `npm install`, Start Command `npm start`, Health Check Path `/healthz`.
4. Deploy xong, Render cấp link dạng `https://ten-game.onrender.com`. Gửi link này cho bạn bè.

## Lệnh trong chat
- `/who`: xem ai đang online
- `/taolagay`: mở khóa lệnh admin (cho đến khi tải lại trang)
- `/help`: danh sách lệnh admin (xu, do, hat, ca, thu, kn, no, gio, caylon, tuoi, dat, nangcap), dùng được sau khi gõ `/taolagay`

Mã mở khóa chỉ kiểm tra trên client, không an toàn tuyệt đối. Khi chơi online, `/gio` không đổi được giờ chung của server.

## Chuyển tài khoản sang web/máy chủ khác
- Đăng nhập ít nhất một lần, mở **Nhập / Xuất dữ liệu** và sao chép mã. Mã có kèm thông tin đăng nhập đã băm (không phải mật khẩu gốc), đừng gửi cho người lạ.
- Ở web/máy chủ mới: dán mã, bấm **Nhập từ mã đã dán**, rồi đăng nhập bằng tên và mật khẩu cũ. Máy chủ mới sẽ tự tạo lại tài khoản nếu mật khẩu khớp.

## Chọn nhạc
- Bấm nút **♪ Nhạc** để mở bảng chọn nhạc, chia thành 4 nhóm:
  1. **Nhạc chill**: Bài 1 (`music.mp3`), Bài 2 Rough Days - Rj Pasin (`music2.mp3`, lấy từ video), hoặc phát cả hai lần lượt.
  2. **Nhạc cháy**: Bài 1 (`music8.mp3`), lấy từ video bạn gửi.
  3. **Nhạc chỉ nên nghe một mình**: Bài 1 (`music3.mp3`, nhạc tải từ TikTok).
  4. **Nhạc trung**: Bài 1 (`music4.mp3`), Bài 2 (`music5.mp3`) và Bài 3 (`music6.mp3`), đều lấy từ video bạn gửi.
- Muốn thêm bài vào nhóm: thêm file mp3 vào `public/`, rồi thêm một dòng trong `MUSIC` của `index.html` với `g` là số nhóm (1 đến 5).
- Nhóm 5 là **Nhạc hay**, có Bài 1 (`music7.mp3`) lấy từ video bạn gửi.
- Có thể **Tải nhạc của bạn** (mp3, ogg, wav, m4a, tối đa 40 MB, lưu trong trình duyệt).
- Có thanh âm lượng kèm nút - và + (mỗi lần 10%), và nút bật/tắt. Lựa chọn được nhớ cho lần sau.

## Cây to và va chạm
- Cây nhỏ (cà rốt, dâu, cà chua, ớt, nho, bí, dưa, ngô, dứa...) đi xuyên qua được. Cây ăn quả (cam, chanh, xoài, táo, sầu riêng, dừa, mãng cầu) không đi xuyên qua được.
- Cây ăn quả có 15% cơ hội mọc thành **cây to** ngay khi trồng (cần 3x3 ô trống xung quanh), hoặc thành cây to sau 5 lần thu hoạch. Cây to vẽ lớn hơn nhiều, chiếm 3 ô ngang (không đi xuyên qua), các ô xung quanh không trồng được, và cho 3 quả mỗi lần. Bấm A vào tán cây cũng thu hoạch, tưới được.

## Bác Nông dân và nhiệm vụ
- Ở khu online, ngay cạnh **Quầy hạt giống** có bác Nông dân. Nói chuyện với bác để nhận chuỗi 10 nhiệm vụ (mang cây trồng hoặc cá), thưởng xu và hạt giống. Làm xong, bác tiếp tục giao các đơn hàng mới với giá tốt hơn cửa hàng.
- Xem nhiệm vụ hiện tại và số đồ đã có trong tab **Nhiệm vụ** của Sổ tay. Trên đầu bác hiện dấu ! (có việc) hoặc ? (đã đủ đồ để trả).

## Ngoại hình
- Ở màn hình bắt đầu, sau khi chọn Nam hoặc Nữ, bạn chọn kiểu tóc (ngắn, dài, mũ lưỡi trai, tóc buộc), màu tóc, màu da, màu áo và màu quần/váy, hoặc bấm Ngẫu nhiên. Đổi lại bất cứ lúc nào bằng nút **Trang phục** khi đang chơi. Người chơi khác thấy ngoại hình của bạn.

## Túi đồ và cửa hàng
- Túi đồ chia thành các tab (Dụng cụ, Hạt, Nông sản, Cá, Khác, Thú cưng), mỗi món là một ô có hình và số lượng. Bấm vào ô để xem chi tiết và trang bị.
- Công cụ có hình riêng, đổi sang bản sắt khi nâng cấp, và hiện trên tay nhân vật (vung lên khi dùng).
- Ở cửa hàng, mỗi món bán có thanh trượt (và nút -/+) để chọn số lượng muốn bán.

## Sổ tay
- Bấm nút **Sổ tay** (hoặc phím B) để xem danh sách các loài cây (thời gian lớn, giá hạt, giá bán...) và các loài cá (tỉ lệ gặp, độ khó, giá bán).

## Vườn chung (online)
- Từ làng, đi tới cổng gỗ (ở rìa phải làng, ngang hàng với cái ao) và bấm **A** để vào Vườn chung. Bấm lại ở cổng để về làng.
- Vườn chung có 8 ô vườn có hàng rào. Mỗi ô có một ngôi nhà giống nhau ở phía trên và luống đất ở phía dưới. Bấm **A** vào một ô trống để nhận ô (mỗi người chỉ có một ô).
- Chủ ô: cuốc, gieo, tưới và thu hoạch. Người khác có thể vào ô của bạn và tưới giúp, nhưng không thu hoạch được.
- Cây trong vườn chung lớn khi đã được tưới, tính trên server. Trạng thái vườn chung nằm trong bộ nhớ server nên sẽ mất khi server khởi động lại. Ô của bạn được nhận diện theo mã trình duyệt (lưu trong localStorage).
- Vườn chung chỉ dùng được khi chơi online.

## Nút Chạy
- Bấm nút **Chạy** (hoặc giữ Shift) để chạy nhanh hơn. Bấm lại để tắt.

## Cá
- 15 loài cá và giày cũ, mỗi loài có hình pixel riêng, xem trong **Sổ tay**.

## Cây trồng và cửa hàng
- Cà rốt, dâu, bí ngô: thu hoạch 1 lần.
- Cà chua, ớt: thu hoạch nhiều lần. Sau mỗi lần thu hoạch cây lùi về giai đoạn trước và cần tưới để ra quả lại.
- Dưa hấu: thu hoạch 1 lần, lớn lâu và giá cao.
- Kho hạt giống trong cửa hàng có số lượng giới hạn và được nhập lại đầy đủ mỗi 10 phút. Đồng hồ đếm ngược hiện trong cửa hàng.
- Kho được lưu theo từng máy (không đồng bộ lên server).

## Tài khoản và lưu dữ liệu
- Đăng ký, đăng nhập bằng tên và mật khẩu. Đăng nhập được từ bất kỳ trình duyệt hoặc thiết bị nào, miễn mở đúng link game và nhập đúng tài khoản.
- Mật khẩu được băm (scrypt), không lưu dạng chữ.
- Bản lưu tài khoản và trạng thái các ô vườn được ghi vào file `data/accounts.json` (hoặc thư mục đặt bằng biến môi trường `DATA_DIR`).
- **Quan trọng:** gói Free của Render không giữ file khi server khởi động lại hoặc deploy lại, nên tài khoản sẽ mất. Để giữ dữ liệu lâu dài, gắn một **Persistent Disk** (gói trả phí) vào service, đặt mount path (ví dụ `/var/data`) và đặt biến môi trường `DATA_DIR=/var/data`.
- Khi đăng nhập lần đầu trên một máy, cây đã trồng offline sẽ được đưa lên ô vườn của bạn.
- Khi vào khu online, bạn xuất hiện ngay trong vườn. Cây trong ô của bạn vẫn lớn khi bạn offline.

## Lưu ý với gói Free của Render
- Server tự ngủ sau khoảng 15 phút không có ai truy cập, lần mở đầu tiên sau đó mất khoảng một phút.
- Không có ổ đĩa lưu trữ, nên server không lưu dữ liệu người chơi. Tiến độ nằm trong localStorage của từng trình duyệt (xóa dữ liệu trình duyệt là mất).

## Vòi phun tự động (mua ở Thương nhân)
- **Vòi phun tự động**: 5.000 xu, tự tưới cả luống, cây lớn nhanh hơn 30%, tỉ lệ trái bự 8%.
- **Vòi phun cao cấp**: 20.000 xu, lớn nhanh hơn 60%, tỉ lệ trái bự 11%.
- **Vòi phun siêu cấp**: 500.000 xu, lớn nhanh hơn 100%, tỉ lệ trái bự 14%.
- Các cấp không cộng dồn, mua cấp cao hơn là thay cấp cũ. Bình tưới sắt cũ vẫn giữ nguyên.
- Trái bự: kg random từ 3 đến 10 kg, cộng vào kg của trái thường (chỉ áp dụng cho trái có kg).

## Ghế ven hồ và cây rơi lá
- Có một ghế ở bờ hồ. Đứng gần ghế và bấm A để ngồi xuống, sau đó hướng về hồ bấm A để câu cá. Bấm A khi không câu để đứng dậy.
- Cây to (kể cả cây trong vườn) có lá rơi xuống.
- Thương nhân và Bác Nông đứng ở bờ hồ, gần chỗ câu cá.

## Shop gear
- Shop gear nằm ở ô đối diện quầy hạt giống (qua lối đi). Bấm A vào quầy để mở.
- Shop gear bán: vòi phun tự động (3 cấp), Bình tưới sắt, Cuốc sắt, Cần câu tốt.
- Thương nhân chỉ còn bán thú cưng và thức ăn cho thú.
- Cây to cạnh ghế ven hồ được mở rộng thành cụm 5 ô, tán kéo sát bãi cát.
- Cây đại thụ cạnh ghế có tán lớn, cành vươn ra và phủ lên bãi cát. Thân cây chắn đường, tán thì đi qua được.
- Ghế ven hồ không đi qua được. Đứng sát ghế và bấm A để ngồi.
- Tán đại thụ cũng là vật cản, không đi lên được.

## Hiệu ứng thời tiết
- Nắng đẹp: nền vàng ấm, có vài hạt sáng lơ lửng.
- Mưa: nền xanh xám, mưa rơi chéo.
- Hạn hán: nền nâu bụi, bụi bay ngang.
- Sương giá: nền trắng mờ, bông tuyết rơi chậm.
- Bão: nền tối, gió quét ngang và lá bay.
- Hiệu ứng chỉ là hình ảnh, không thay đổi cách tính lớn của cây.

## Hướng dẫn người mới
- Lần đầu vào game sẽ hiện 10 bước hướng dẫn: di chuyển, cuốc đất, mua hạt, gieo, lấy nước, thu hoạch, bán, câu cá, shop gear, nhiệm vụ.
- Bấm **Bỏ qua hướng dẫn** để tắt hẳn. Bấm **Hướng dẫn** trên thanh để xem lại bất cứ lúc nào.

## Mùa
- Mỗi mùa kéo dài 20 phút thật, một năm có 4 mùa: xuân, hạ, thu, đông.
- Tỉ lệ thời tiết thay đổi theo mùa. Mùa hạ hay nắng và hạn hán, mùa đông hay sương giá, mùa thu nhiều bão và mưa.
- Lá rơi theo mùa: mùa thu rơi nhiều lá cam đỏ, mùa đông rơi ít lá nâu, mùa hạ hầu như không rơi lá.
- Màu tán đại thụ cũng đổi theo mùa.
- Thanh thời tiết hiện tên mùa và thời tiết, ví dụ "Mùa thu · Mưa".

## Vào nhà
- Đi chạm vào cửa nhà (cửa gỗ ở đường đi trong làng) là vào nhà. Đứng trước cửa và bấm A cũng vào được.

## Quyền admin
- Đặt biến môi trường **ADMIN_PASS** trên server (Render: Environment). Không đặt thì tắt hẳn quyền admin.
- Trong khu online, mở chat và gõ `/admin <mật khẩu>`. Mật khẩu không hiện lên chat. Đúng mật khẩu thì bảng admin hiện ra ngay dưới khung chat.
- Bảng admin có: cấm chat, bỏ cấm, đuổi khỏi làng, khóa tài khoản tạm thời (phút), gửi thông báo cho mọi người, bật/tắt sự kiện nhạc chung, xem ai đang online, xem nhật ký.
- Sự kiện nhạc chung: người chơi thấy thông báo và tự gõ `/nghe` để nghe, hoặc `/bo` để không nghe. Không ai bị đổi nhạc khi chưa đồng ý.
- Cấm chat, đuổi, khóa tạm đều ghi vào nhật ký. Nhật ký và danh sách cấm/khóa được giữ trong bộ nhớ server, khi server khởi động lại sẽ mất.

## Cách bật admin (không cần mật khẩu)
- Trên Render, thêm biến môi trường **ADMIN_NAMES** với tên tài khoản admin, cách nhau bằng dấu phẩy. Ví dụ: `TenCuaBan`.
- Vào game bằng đúng tài khoản đó, mở chat và gõ `/admin`. Bảng admin sẽ hiện ra.
- Tài khoản khác gõ `/admin` sẽ thấy "Bạn không có quyền admin".

## Lệnh bật admin
- Lệnh `/taolagay` không còn mở quyền admin nữa.
- Trên Render, đặt biến **ADMIN_PASS** bằng đúng chuỗi mã bí mật của bạn. Vào game, mở chat khu online và gõ chuỗi mã (có dấu `/` ở đầu). Chuỗi mã không hiện lên chat.
- Hoặc gõ `/admin` nếu tài khoản của bạn nằm trong biến ADMIN_NAMES.

## Khu giải trí (chú Ba Vui)
- Chú **Ba Vui** đứng ở bờ hồ, gần chỗ câu cá. Đứng gần và bấm A để mở khu giải trí.
- **Chọi lon đấu Boss:** nhân vật đứng sau vạch, cầm dép giơ lên. Đường ngắm chạy qua lại nhưng không hiện ra. Bấm NÉM DÉP khi cảm thấy trúng tâm chồng lon.
  - Nếu ném hụt, người canh cầm dép chạy đi. Giữ nút ĐUỔI để bắt lại trong khoảng 14 giây. Bắt được thì lấy lại dép và ném tiếp. Để người canh chạy thoát thì mất lượt.
  - Boss ném luân phiên, mỗi bên 5 lượt. Ai đổ được nhiều lon hơn thì thắng: thắng nhận 500 xu, hòa nhận 100 xu.
- **Chọc chó:** nhân vật đi ngang khu vườn bằng nút Đi. Tới gần con chó thì bấm CHỌC CHÓ, chó đuổi theo. Bấm CHẠY liên tục để chạy, bấm NHẢY qua hàng rào và hòn đá. Chạy tới cờ đích thắng nhận 5000 xu. Bị chó bắt kịp thì đi chích dại mất 1000 xu.
- **Bầu cua:** chọn một hình, đặt 100 xu, lắc 3 xúc xắc. Mỗi xúc xắc trúng được thêm 100 xu.
- Chưa có: đấu với người chơi khác, và các trò dân gian khác.

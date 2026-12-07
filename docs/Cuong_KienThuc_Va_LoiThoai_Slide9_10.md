# Tài Liệu Ôn Tập Chuyên Môn & Lời Thoại Thuyết Trình (Slide 9 & Slide 10)

- **Thành viên:** Đoàn Nhật Cường (`N24DTCN008`)
- **Vai trò trong nhóm:** Phụ trách MySQL, tầng Repository (DAO), Transaction, JDBC Connection Pool, kiểm thử lưu trữ, tạo SQL mẫu, vẽ sơ đồ dữ liệu và kiểm tra tích hợp cùng Duy.
- **Phần trình bày:** Slide 9 (*Mô hình và môi trường thực nghiệm*) & Slide 10 (*Quy trình và phạm vi kiểm thử*).

---

## PHẦN 1: KIẾN THỨC CỐT LÕI CẦN NẮM VỮNG

### 1. Kiến trúc lưu trữ: MySQL và Thư mục `uploads/` trên đĩa
Hệ thống tách làm **2 nơi lưu trữ** với vai trò rõ ràng:
1. **MySQL (`caesar_chat_db`)**: Lưu **dữ liệu nghiệp vụ, siêu dữ liệu (metadata) và trạng thái** (ai kết nối, tin nhắn mã hóa/giải mã, khóa $K$, bảng tần suất ký tự, nhật ký truyền tệp).
2. **Ổ đĩa Server (`uploads/<timestamp>_<tên_tệp>`)**: Lưu **nội dung nhị phân (raw bytes)** của tệp người dùng gửi lên.
   - *Lý do thiết kế:* Không lưu file nhị phân (có thể tới 500 MB) trực tiếp dưới dạng `BLOB` trong MySQL để tránh phình CSDL, nghẽn bộ nhớ và làm chậm các truy vấn chat.

---

### 2. Thiết kế Cơ sở dữ liệu (`schema.sql` & `docs/diagrams/db/`)

Database `caesar_chat_db` gồm **4 bảng** (xem `server/src/main/resources/schema.sql`):

| Bảng | Vai trò | Khóa chính & Cột quan trọng | Ghi chú liên kết |
| :--- | :--- | :--- | :--- |
| **`clients`** | Lưu lịch sử & trạng thái kết nối client | `client_id` (PK), `ip_address`, `port`, `status` (`CONNECTED` / `DISCONNECTED`), `connected_at`, `last_active_at` | `last_active_at` tự cập nhật `ON UPDATE CURRENT_TIMESTAMP` |
| **`messages`** | Lưu nội dung tin nhắn Caesar | `id` (PK, `BIGINT`), `client_ip`, `cipher_text`, `shift_key` (1–25), `plain_text`, `created_at` | Liên kết logic với `clients.ip_address` (chưa đặt FK cứng) |
| **`char_frequencies`** | Lưu tần suất từng ký tự của 1 tin nhắn | `id` (PK), `message_id` (FK), `ch` (`CHAR(1)`), `frequency` (`INT`) | **FK vật lý:** `message_id -> messages(id) ON DELETE CASCADE` |
| **`file_transfers`** | Lưu nhật ký truyền tệp | `id` (PK), `file_name`, `file_size`, `mime_type`, `saved_path`, `status` (`IN_PROGRESS` / `SUCCESS` / `FAILED`), `transfer_time` | **Điểm cần lưu ý:** Hiện chưa có cột `client_id`, nên chưa truy vết trực tiếp tệp thuộc phiên client nào chỉ bằng SQL |

#### Bộ sơ đồ dữ liệu đã vẽ (`docs/diagrams/db/`)
- `caesar-chat-db.dbml`: Lược đồ DBML (dùng cho dbdiagram.io).
- `01-erd-schema.mmd`: Sơ đồ thực thể kết hợp (ERD) giữa 4 bảng.
- `02-db-class-diagram.mmd`: Sơ đồ lớp tầng `com.tcpchat.server.db`.
- `03-config-and-pool-init.mmd`: Luồng nạp cấu hình `db.properties` / biến môi trường và khởi tạo Pool.
- `04-connection-pool-lifecycle.mmd`: Vòng đời mượn – kiểm tra – trả kết nối trong `DatabaseManager`.
- `05-message-acid-transaction.mmd`: Luồng Transaction ACID khi lưu `messages` + `char_frequencies`.
- `06a-client-status-lifecycle.mmd` & `06b-file-transfer-status-lifecycle.mmd`: Vòng đời trạng thái của bảng `clients` và `file_transfers`.
- `07-session-db-interaction.mmd`: Tương tác tổng thể giữa phiên Socket và DB.

---

### 3. Tự xây dựng JDBC Connection Pool (`DatabaseManager.java`)

Thay vì dùng thư viện ngoài như HikariCP, nhóm tự cài đặt **Connection Pool** bằng mô hình **Singleton** kết hợp **`ArrayBlockingQueue<Connection>`**:

1. **Cách nạp cấu hình linh hoạt (không cần build lại JAR khi đổi mật khẩu DB):**
   Thứ tự ưu tiên từ cao xuống thấp:
   1. Tham số JVM `-Ddb.config` hoặc biến môi trường `DB_CONFIG_PATH`.
   2. Tệp `./db.properties` ở thư mục đang đứng chạy lệnh.
   3. Tệp `db.properties` nằm cạnh tệp `.jar`.
   4. Tệp `db.properties` mặc định trong classpath (`server/src/main/resources/db.properties`).
   - Ngoài ra có thể ghi đè từng thông số qua biến môi trường: `DB_DRIVER`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `DB_POOL_SIZE`.

2. **Cơ chế mượn và trả kết nối (Thread-safe):**
   - Khởi tạo sẵn `poolSize = 5` kết nối đưa vào `ArrayBlockingQueue<Connection>`.
   - **`getConnection()`**: Gọi `connectionPool.poll(10, TimeUnit.SECONDS)` (chờ tối đa 10 giây để tránh treo vô hạn nếu pool cạn). Nếu tất cả 5 kết nối đang bận, luồng thứ 6 sẽ **chờ (block)** tối đa 10 giây; quá 10 giây sẽ ném `SQLException`.
   - **Tự phục hồi (Auto-healing):** Trước khi giao kết nối cho người mượn (và khi nhận lại ở `releaseConnection()`), code kiểm tra `conn.isClosed() || !conn.isValid(2)`. Nếu MySQL đã tự ngắt kết nối ngầm, pool sẽ đóng kết nối hỏng và tạo kết nối mới thay thế.
   - **Reset trạng thái Transaction:** Khi trả kết nối ở `releaseConnection()`, nếu `!conn.getAutoCommit()`, hệ thống tự bật lại `conn.setAutoCommit(true)` trước khi đưa về queue để không làm sai lệch phiên dùng sau.

3. **Phân biệt "50 worker" và "5 kết nối JDBC" (rất hay bị hỏi ở Slide 9):**
   - **50 worker** (`Executors.newFixedThreadPool(50)` trong `com.tcpchat.server.TCPServer`): Số luồng tối đa phục vụ các kết nối TCP Socket của client cùng lúc.
   - **5 kết nối JDBC** (`db.pool.size = 5` trong `DatabaseManager`): Số kết nối mở sẵn tới MySQL.
   - *Tại sao 50 luồng dùng chung 5 kết nối được?* Vì mỗi luồng client phần lớn thời gian chỉ chờ đọc/ghi mạng (`socket`), chỉ mượn kết nối DB trong vài mili-giây khi có tin nhắn hoặc tệp đến rồi trả ngay vào pool ở khối `finally`.
   - *Lưu ý học thuật trung thực:* Hai con số `50` và `5` là **thông số cấu hình trong mã nguồn**, **chưa phải** kết quả đo tải tối đa (benchmark) số người dùng đồng thời.

---

### 4. Tầng Repository (DAO) & Bảo mật SQL Injection
Nhóm tách 3 lớp Repository trong `com.tcpchat.server.db`:
- **`ClientRepository`**: `saveOrUpdateClient`, `updateClientStatus`, `getClientByIp`.
- **`MessageRepository`**: `saveMessage` (có Transaction), `getMessageById`, `getAllMessages`, `getCharFrequenciesByMessageId`.
- **`FileRepository`**: `saveFileTransfer`, `updateFileTransferStatus`, `getFileTransferById`, `getAllFileTransfers`.

**Điểm kỹ thuật cần nhớ:**
- **Chống SQL Injection 100%**: Tất cả câu lệnh đều dùng `PreparedStatement` với tham số `?` (không nối chuỗi SQL).
- **Lấy khóa tự tăng (`Statement.RETURN_GENERATED_KEYS`)**: Dùng để lấy `id` vừa `INSERT` ở bảng `messages` (làm khóa ngoại cho `char_frequencies`) và ở bảng `file_transfers` (để sau đó cập nhật `IN_PROGRESS` → `SUCCESS` hoặc `FAILED`).
- **Giải phóng tài nguyên an toàn**: Luôn đóng `ResultSet`, `PreparedStatement` và trả `Connection` về pool trong khối `finally`.

---

### 5. ACID Transaction trong `MessageRepository.saveMessage()`
Một tin nhắn khi gửi lên phải lưu vào **2 bảng**: 1 dòng ở `messages` và $N$ dòng ở `char_frequencies`. Nếu lưu xong `messages` mà bước chèn `char_frequencies` bị lỗi, dữ liệu sẽ bị lệch (có tin nhắn nhưng mất bảng thống kê). Vì vậy phải bọc trong **Transaction**:

1. `conn = dbManager.getConnection();`
2. `conn.setAutoCommit(false);` — Tắt tự động lưu từng câu lệnh, bắt đầu Transaction.
3. `INSERT INTO messages (...)` và lấy `messageId` tự tăng.
4. Nếu có bảng tần suất: dùng `addBatch()` + `executeBatch()` để chèn hàng loạt vào `char_frequencies` (giảm số lượt gửi qua JDBC).
5. Thành công tất cả → **`conn.commit()`** (chốt dữ liệu xuống MySQL).
6. Có bất kỳ ngoại lệ nào → **`conn.rollback()`** (hủy bỏ toàn bộ, không lưu nửa vời) và trả về `-1`.
7. Khối `finally` → đóng statement, gọi `dbManager.releaseConnection(conn)` (tự reset `autoCommit = true` và trả về pool).

Với **`FileReceiverHandler` (vòng đời trạng thái tệp):**
- Trước khi nhận byte: ghi bản ghi `file_transfers` với `status = "IN_PROGRESS"`.
- Nhận đủ `fileSize` byte và `flush()`: cập nhật `status = "SUCCESS"` và gửi `FILE_ACK`.
- Nếu đứt kết nối (`IOException`) giữa chừng: **xóa tệp nhận dở trên đĩa** (`saveFile.delete()`) và cập nhật `status = "FAILED"`.

---

### 6. Kiến trúc nhánh bàn giao & Môi trường thực nghiệm (Slide 9)
- **Luồng chạy thực tế (nhánh bàn giao):**
  - Client (Swing + FlatLaf) kết nối tới VPS **`103.20.102.126:9999`** (hoặc `127.0.0.1:9999` khi chạy cục bộ).
  - Bên Server: `ServerMain` → khởi tạo `DatabaseManager` pool → khởi tạo `com.tcpchat.server.TCPServer(port)`.
  - Mỗi kết nối mới tạo một `ClientHandlerThread` chạy trong `FixedThreadPool(50)`.
  - Nếu nhận `TEXT`: giải mã Caesar, đếm tần suất, gọi `MessageRepository.saveMessage()`, rồi `broadcast` kết quả cho người gửi (`broadcast=false`) và các client khác (`broadcast=true`).
  - Nếu nhận `FILE`: bật cờ `isReceivingFile = true` (tạm hoãn heartbeat `PING`), gọi `FileReceiverHandler` đọc stream nhị phân theo từng chunk 8 KB ghi xuống `uploads/`, cập nhật `FileRepository`.
- **Phân biệt mức biên dịch (Bytecode) và JVM chạy thật:**
  - `pom.xml` đặt `<maven.compiler.source>17</maven.compiler.source>` và `<maven.compiler.target>17</maven.compiler.target>` → **bytecode chuẩn Java 17**.
  - Thực tế vận hành ghi nhận: Client chạy trên **Oracle JDK 26**, Server chạy trên **OpenJDK 21.0.12** (Ubuntu 24.04 LTS) cùng **MySQL 8.0.46**.
  - *Lưu ý trung thực:* Nhóm đã kiểm chứng thực tế trên các phiên bản JVM này, không khẳng định đã test hết mọi bản Java $\ge 17$ khác.

---

### 7. Kiểm thử lưu trữ, H2 vs MySQL & Tích hợp cùng Duy (Slide 10)
1. **Tại sao Unit Test dùng H2 thay vì MySQL thật?**
   - Trong `pom.xml` của `server`, thư viện `com.h2database:h2` có `<scope>test</scope>` (chỉ dùng lúc chạy test, **không nằm trong JAR server bàn giao**).
   - Kết nối H2 dạng in-memory giả lập cú pháp MySQL: `jdbc:h2:mem:...;DB_CLOSE_DELAY=-1;MODE=MySQL`.
   - *Ưu điểm:* Test chạy nhanh, độc lập, không làm bẩn dữ liệu MySQL thật.
   - *Giới hạn:* H2 chỉ giả lập MySQL, nên sau khi test tự động pass vẫn phải chạy **kiểm thử tích hợp thủ công** trên Server thật + MySQL thật (cục bộ và trên VPS) cùng Duy để xác nhận schema, charset, timezone và network socket.

2. **Các bài test phần lưu trữ & tích hợp:**
   - `DatabaseManagerTest`: Kiểm tra khởi tạo đúng `poolSize`, mượn/trả đa luồng (`thread-safe`), cơ chế block khi cạn pool, và tự phục hồi khi kết nối bị đóng (`auto-healing`).
   - `ClientRepositoryTest`, `MessageRepositoryTest`, `FileRepositoryTest`: Kiểm tra CRUD, trường hợp `null`/rỗng, ID không tồn tại, và **test chống SQL Injection** (truyền payload `' OR '1'='1`, `DROP TABLE` vào nội dung/tên file).
   - `FileReceiverHandlerTest`: Kiểm tra nhận file thành công (`FILE_ACK`, `SUCCESS`) và trường hợp gửi thiếu byte (`IOException` → xóa file dở, ghi DB `FAILED`).
   - `BroadcastIntegrationTest` (kiểm thử tích hợp nhánh bàn giao `com.tcpchat.server.TCPServer`): Mở server thật với 2 client socket A và B gửi nhận tin nhắn 2 chiều và kiểm tra DB lưu đủ 2 tin nhắn.
   - Các test trong `server.network.*` (như `EndToEndIntegrationTest`): Chạy trên bộ lớp `com.tcpchat.server.network` + H2, nên cần nêu rõ phạm vi để không đánh đồng 100% với nhánh `ServerMain` bàn giao trên MySQL.

3. **Giải thích số liệu 2 đợt kiểm thử trên Slide 10 (tránh nhầm lẫn khi hỏi đáp):**
   - **Đợt trước sửa (ngày 27/10):** Surefire ghi nhận **119 lượt chạy** trên **17 lớp test** (`common`: 3 lớp / 36 ca; `client`: 3 lớp / 12 ca; `server`: 11 lớp / 71 ca), đạt `0 failure, 0 error, 0 skipped`.
   - **Đợt sau khi sửa lỗi truyền tệp:** Nhóm cung cấp thêm một đợt kiểm thử mới đạt **tổng 71 test pass** và `BUILD SUCCESS` trên cả 3 mô-đun (`common`, `client`, `server`).
   - **Nguyên tắc báo cáo trung thực:** Con số `71` ở đợt sau là **tổng toàn đợt**, khác với con số `71` của riêng mô-đun `server` ở đợt cũ. Nhóm **không cộng dồn** (119 + 71) và **không lấy đợt này thay thế hoàn toàn đợt kia**; đồng thời kết quả đóng gói JAR (`mvn package -DskipTests`) được ghi nhận tách biệt với kết quả chạy test.

---

### 8. Câu SQL mẫu dùng để kiểm tra / demo trực tiếp
```sql
USE caesar_chat_db;

-- 1. Xem 10 phiên client gần nhất
SELECT client_id, ip_address, port, status, connected_at, last_active_at
FROM clients
ORDER BY client_id DESC
LIMIT 10;

-- 2. Xem 10 tin nhắn gần nhất kèm khóa Caesar
SELECT id, client_ip, shift_key, cipher_text, plain_text, created_at
FROM messages
ORDER BY id DESC
LIMIT 10;

-- 3. Xem chi tiết tần suất ký tự của một tin nhắn cụ thể (JOIN 2 bảng)
SELECT m.id, m.plain_text, cf.ch, cf.frequency
FROM messages m
JOIN char_frequencies cf ON m.id = cf.message_id
WHERE m.id = 1
ORDER BY cf.frequency DESC;

-- 4. Xem lịch sử truyền tệp và trạng thái SUCCESS / FAILED
SELECT id, file_name, file_size, mime_type, saved_path, status, transfer_time
FROM file_transfers
ORDER BY id DESC
LIMIT 10;
```

---

### 9. Bộ câu hỏi phản biện thường gặp & Cách trả lời gọn

1. **Hỏi: Tại sao không dùng HikariCP mà tự viết `DatabaseManager`?**
   - *Trả lời:* Để hiểu rõ cơ chế lõi của Connection Pool (quản lý hàng đợi kết nối cố định bằng `ArrayBlockingQueue`, timeout khi chờ mượn `10s`, kiểm tra `isValid(2)` để tự phục hồi kết nối chết, và reset `autoCommit`) mà không phụ thuộc thư viện bên thứ ba trong bài tập Lập trình mạng.
2. **Hỏi: Nếu có 50 client nhắn tin cùng lúc mà pool MySQL chỉ có 5 kết nối thì có bị lỗi không?**
   - *Trả lời:* Không bị lỗi ngay. 50 luồng sẽ dùng luân phiên 5 kết nối qua `ArrayBlockingQueue.poll(10s)`. Vì thao tác ghi DB chỉ mất vài mili-giây, các luồng chờ lần lượt rất nhanh. Chỉ khi nào nghẽn quá 10 giây không lấy được kết nối mới ném `SQLException`.
3. **Hỏi: `MessageRepository` dùng Transaction để làm gì? Khi nào `rollback()`?**
   - *Trả lời:* Để đảm bảo tính nguyên tử (ACID) giữa bảng `messages` và `char_frequencies`. Nếu chèn tin nhắn thành công nhưng chèn batch tần suất ký tự gặp lỗi SQL, `rollback()` sẽ hủy cả dòng tin nhắn vừa thêm để tránh dữ liệu mồ côi hoặc thiếu thống kê.
4. **Hỏi: Nếu đang gửi file mà client rút dây mạng thì DB và ổ cứng xử lý thế nào?**
   - *Trả lời:* Trước khi nhận byte, `FileReceiverHandler` ghi trạng thái `IN_PROGRESS`. Khi đọc thiếu byte hoặc gặp `IOException`, khối `catch` sẽ xóa ngay tệp đang ghi dở trong `uploads/` và cập nhật bản ghi `file_transfers` thành `FAILED`.
5. **Hỏi: Tại sao trong test dùng H2 mà chạy thật lại dùng MySQL?**
   - *Trả lời:* H2 chạy trên RAM ở chế độ tương thích MySQL (`MODE=MySQL`), giúp chạy unit test nhanh và không cần cài MySQL khi build Maven, nhưng H2 không nằm trong JAR sản phẩm. Để xác nhận chạy thật, nhóm đối chiếu trực tiếp với MySQL 8.0.46 trên máy cục bộ và VPS.

---
---

## PHẦN 2: LỜI THOẠI THUYẾT TRÌNH DỄ HIỂU, TỰ NHIÊN

> **Mẹo trình bày:** Đọc chậm, ngắt nhịp ở các dấu gạch chéo `//` hoặc xuống dòng. Các chỗ ghi chú trong `[...]` là gợi ý chỉ tay lên slide, không đọc thành tiếng.

### SLIDE 9: Mô hình và môi trường thực nghiệm

#### Bản chuẩn (Đầy đủ ý, mạch lạc, dễ nghe — khoảng 60–75 giây)

> "Em xin chào thầy cô và các bạn, em là **Đoàn Nhật Cường**. Tiếp theo phần trình bày của nhóm, em xin giới thiệu **Slide 9** về **Mô hình kiến trúc và môi trường thực nghiệm** của hệ thống.
>
> **[Chỉ vào sơ đồ từ trái sang phải]**
> Trên sơ đồ, ứng dụng Client ở máy người dùng sẽ kết nối qua Internet tới máy chủ VPS tại địa chỉ `103.20.102.126`, cổng `9999`.
>
> Ở phía máy chủ, điểm khởi chạy `ServerMain` tạo ra `TCPServer` thuộc gói `com.tcpchat.server` — đây chính là nhánh máy chủ nhóm dùng để bàn giao. Khi có tin nhắn văn bản, `Handler` sẽ gọi tầng Repository để xử lý và lưu dữ liệu; còn khi nhận tệp, hệ thống sẽ chuyển sang `FileReceiverHandler`.
>
> **[Chỉ vào 2 khối bên phải: MYSQL và LƯU TRỮ TỆP]**
> Về phần lưu trữ, nhóm tách làm hai nơi có vai trò khác nhau:
> - **Thứ nhất là thư mục `uploads/` trên đĩa cứng**, nơi lưu nội dung nhị phân của các tệp người dùng gửi lên.
> - **Thứ hai là MySQL**, nơi lưu toàn bộ dữ liệu nghiệp vụ và nhật ký hệ thống qua 4 bảng:
>   - Với tin nhắn văn bản: bảng `messages` lưu bản mã, khóa $K$ và bản rõ; đồng thời liên kết qua `message_id` tới bảng `char_frequencies` để lưu danh sách tần suất từng ký tự. Khi lưu hai bảng này, Repository sử dụng **Transaction**: nếu mọi bước thành công thì `commit`, còn nếu có lỗi thì `rollback` để dữ liệu luôn đồng bộ.
>   - Với phiên làm việc và tệp tin: bảng `clients` ghi nhận trạng thái kết nối, còn bảng `file_transfers` lưu nhật ký truyền tệp. Nhóm cũng thẳng thắn ghi nhận một hạn chế hiện tại là bảng `file_transfers` chưa gắn khóa ngoại `client_id`, nên việc truy vết tệp theo từng phiên kết nối cụ thể vẫn là điểm nhóm cần hoàn thiện thêm.
>
> **[Chỉ xuống phần thông số môi trường phía dưới slide]**
> Cuối cùng về môi trường thực nghiệm:
> - Mã nguồn trong file `pom.xml` được biên dịch ở mức **Java 17**.
> - Khi chạy thực tế, **Client** đang chạy trên **Oracle JDK 26**, còn **Server trên VPS** chạy **OpenJDK 21.0.12** trên hệ điều hành **Ubuntu 24.04 LTS** cùng **MySQL 8.0.46**. Nhóm xin tách bạch đây là các JVM thực tế đã vận hành, chứ chưa kiểm chứng trên mọi phiên bản Java từ 17 trở lên. Tương tự, **H2** chỉ dùng khi chạy test tự động, không dùng thay thế MySQL trong bản chạy thật.
> - Còn hai con số **50 worker** của thread pool và **5 kết nối** của JDBC pool là thông số cấu hình hiện thực trong mã nguồn, chưa phải mức tải người dùng tối đa mà nhóm đã đo đạc."

---

### SLIDE 10: Quy trình và phạm vi kiểm thử

#### Bản chuẩn (Rõ số liệu, không gây rối khi nghe — khoảng 50–60 giây)

> "Chuyển sang **Slide 10**, em xin trình bày về **Quy trình và phạm vi kiểm thử** của hệ thống.
>
> **[Chỉ vào con số 119 và bảng phân bổ 3 mô-đun]**
> Đầu tiên là kết quả kiểm thử tự động **trước khi sửa lỗi**, ghi nhận vào ngày 27 tháng 10. Bộ Surefire đã thực thi tổng cộng **119 lượt test** trên **17 lớp**, gồm: mô-đun `common` 36 ca, `client` 12 ca và `server` 71 ca. Tất cả đều đạt **0 lỗi (error), 0 thất bại (failure) và không bỏ qua ca nào (0 skipped)**.
>
> **[Chỉ xuống phần ghi chú bên dưới bảng]**
> Tuy nhiên, nhóm xin làm rõ phạm vi của bộ test tự động này: các bài test dùng cơ sở dữ liệu **H2** giả lập trong bộ nhớ, và một phần test mạng chạy trên gói `server.network` (khác với nhánh `ServerMain` bàn giao). Vì vậy, nhóm không coi bộ test H2 này là kết quả xác nhận thay cho môi trường MySQL thật, mà đã chạy bổ sung các phiên kiểm thử cục bộ trên nhánh bàn giao và đối chiếu trực tiếp trên VPS.
>
> Sau khi phát hiện và sửa lỗi ở luồng truyền tệp, nhóm đã chạy lại một đợt kiểm thử mới với **tổng cộng 71 ca test đạt** và **`BUILD SUCCESS`** trên cả ba mô-đun. Nhóm lưu ý rằng con số **71** ở đợt mới là **tổng số ca của cả đợt**, khác với số **71** của riêng mô-đun `server` trong bảng cũ — nên nhóm trình bày tách bạch hai đợt, không cộng gộp hay dùng thay thế cho nhau; và kết quả đóng gói file JAR cũng được ghi nhận riêng với kết quả test.
>
> Phần trình bày về kiến trúc, lưu trữ và kiểm thử của em đến đây là hết. Sau đây, **em xin mời bạn Nguyễn Gia Huy** trình bày phần giao diện và thao tác gửi nhận văn bản ạ."

---

### PHỤ LỤC: Bản nói rút gọn (Nếu giảng viên yêu cầu nói nhanh ~35–40 giây/slide)

**Slide 9 (bản ngắn):**
> "Em là **Đoàn Nhật Cường**, xin trình bày Slide 9. Client kết nối tới VPS `103.20.102.126` cổng `9999`. Điểm vào `ServerMain` khởi tạo `TCPServer` trong gói `server` — nhánh bàn giao của nhóm. Handler xử lý tin nhắn `TEXT` qua Repository, hoặc chuyển sang `FileReceiverHandler` để ghi tệp nhị phân xuống thư mục `uploads/`.
> MySQL chịu trách nhiệm lưu trạng thái và nghiệp vụ: `messages` liên kết `char_frequencies` qua `message_id` và được bọc trong **Transaction** (`commit` hoặc `rollback` đồng bộ); `clients` và `file_transfers` lưu trạng thái phiên và lượt truyền — hiện `file_transfers` chưa gắn `client_id` nên nhóm ghi nhận cần hoàn thiện thêm.
> Về môi trường, code biên dịch mức Java 17; thực tế Client chạy Oracle JDK 26, Server VPS chạy OpenJDK 21.0.12 trên Ubuntu 24.04 và MySQL 8.0.46. H2 chỉ dùng cho test, còn 50 worker và 5 kết nối JDBC là cấu hình cài đặt chứ chưa phải mức chịu tải tối đa đã đo."

**Slide 10 (bản ngắn):**
> "Ở Slide 10 về kiểm thử: đợt test trước sửa ngày 27/10 ghi nhận **119 lượt** trên 17 lớp (`common` 36, `client` 12, `server` 71) với 0 failure, 0 error, 0 skipped. Do test tự động dùng H2 và một phần chạy qua gói `server.network`, nhóm đã kiểm tra bổ sung trực tiếp trên nhánh bàn giao cục bộ và VPS.
> Sau khi sửa lỗi truyền tệp, đợt kiểm thử mới đạt **tổng 71 test pass** và `BUILD SUCCESS` ở cả 3 mô-đun — con số 71 mới này là tổng toàn đợt, tách biệt với 71 ca riêng phần server ở đợt cũ và tách biệt với bước đóng gói JAR. Em xin mời bạn **Nguyễn Gia Huy** trình bày tiếp phần giao diện và thao tác `TEXT` ạ."

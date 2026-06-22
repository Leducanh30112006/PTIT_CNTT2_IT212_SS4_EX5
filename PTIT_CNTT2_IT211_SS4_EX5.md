# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

---

### 1. Ý đồ thiết kế quy trình 2 bước
Quy trình này được thiết kế dựa trên tư duy **Định hướng và Kiểm soát (Verify)** cốt lõi của một Augmented Developer, chia tách quá trình làm việc với AI thành 2 pha độc lập:
* **Bước 1 (Pha chức năng):** Tập trung tối đa vào việc hiện thực hóa chính xác các quy tắc nghiệp vụ phức tạp của hệ thống FinTech "SmartCheck". Đảm bảo AI bao bọc tốt các điều kiện biên của dữ liệu đầu vào. Tại bước này, AI thường có xu hướng sử dụng thuật toán duyệt thô (Brute Force) để giải quyết bài toán nhanh nhất.
* **Bước 2 (Pha tối ưu):** Chuyển đổi góc nhìn của AI sang vai trò một Chuyên gia tối ưu hóa hiệu năng cao cấp. Bước này ép AI tự phân tích điểm nghẽn (Bottleneck) về mặt tài nguyên khi dữ liệu phình to (10,000 phần tử), từ đó áp dụng cấu trúc dữ liệu nâng cao nhằm hạ độ phức tạp thuật toán xuống mức lý tưởng, đảm bảo hệ thống chạy mượt mà trên Production.

---

### 2. Thiết kế Prompt Hệ thống & Quy trình

#### BƯỚC 1: Prompt sinh mã nguồn (Code Generation Prompt)
> "Hãy đóng vai trò là một Java Backend Developer chuyên nghiệp. Nhiệm vụ của bạn là xây dựng tính năng phát hiện giao dịch đáng ngờ cho ứng dụng FinTech 'SmartCheck'.
> Hãy tạo ra lớp `FraudDetector` với phương thức `public static List<Transaction> detectFraud(List<Transaction> transactions)`.
>
> **Quy tắc nghiệp vụ phát hiện giao dịch đáng ngờ:**
> 1. Một giao dịch có giá trị đơn lẻ (`amount`) vượt quá 100,000,000 VND sẽ lập tức bị gắn cờ đáng ngờ.
> 2. Nếu xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (`cardId`) được thực hiện tại hai vị trí địa lý khác nhau (`location`) trong khoảng thời gian dưới 10 phút, cả hai giao dịch này đều bị gắn cờ đáng ngờ.
>
> **Ràng buộc kỹ thuật:**
> - Sử dụng Java 8 Date Time API (`LocalDateTime` và `ChronoUnit.MINUTES`) để tính toán chênh lệch thời gian.
> - Xử lý chặt chẽ dữ liệu lỗi biên: nếu danh sách đầu vào bị `null` hoặc trống, lập tức trả về danh sách rỗng thay vì ném ra ngoại lệ. Chặn lỗi `NullPointerException` nếu các trường `cardId`, `location`, hoặc `timestamp` của một đối tượng Transaction bị thiếu.
> - Trình bày kết quả dưới dạng khối mã nguồn Java sạch kèm theo cấu trúc lớp `Transaction` giả lập."

#### BƯỚC 2: Prompt kiểm chứng chéo hiệu năng (Performance Audit Prompt)
> "Bây giờ, hãy chuyển sang đóng vai trò là một Chuyên gia tối ưu hóa hiệu năng hệ thống (Performance Engineer) và Kiến trúc sư thuật toán cao cấp.
> Hãy rà soát lại toàn bộ lớp `FraudDetector` vừa viết ở Bước 1. Trong môi trường thực tế, khi danh sách lịch sử giao dịch tăng lên tới 10,000 phần tử hoặc lớn hơn, việc sử dụng thuật toán duyệt lặp lồng nhau lồng hai vòng `for` sẽ đẩy độ phức tạp thời gian lên mức $O(N^2)$, gây nghẽn và làm chậm toàn bộ hệ thống 'SmartCheck'.
>
> **Nhiệm vụ của bạn:**
> 1. Phân tích chi tiết điểm nghẽn hiệu năng (Bottleneck) và đánh giá chi phí bộ nhớ/thời gian của mã nguồn ở Bước 1.
> 2. Tiến hành tối ưu hóa toàn diện thuật toán: Hãy sử dụng giải pháp gom nhóm giao dịch theo `cardId` (ví dụ sử dụng `Map`) kết hợp sắp xếp (Sort) dòng thời gian của từng nhóm để so sánh các giao dịch lân cận. Mục tiêu là đưa độ phức tạp thời gian toàn cục về mức $O(N \log N)$ hoặc tốt hơn.
> 3. Trình bày mã nguồn Java tối ưu cuối cùng trong khối code markdown."

---

### 3. Minh chứng thực tế: Nhật ký hội thoại 2 lượt chat với AI

#### 💬 LƯỢT CHAT 1: Sinh mã nguồn chức năng ban đầu (Theo quy tắc nghiệp vụ)

##### **AI phản hồi (Mã nguồn sinh ra lần đầu ở Bước 1):**

Dưới đây là cấu trúc lớp `Transaction` và lớp `FraudDetector` xử lý các quy tắc nghiệp vụ của hệ thống SmartCheck:

```java
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Transaction {
    private String id;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime timestamp;

    public Transaction(String id, String cardId, double amount, String location, LocalDateTime timestamp) {
        this.id = id;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.timestamp = timestamp;
    }

    // Getters
    public String getId() { return id; }
    public String getCardId() { return cardId; }
    public double getAmount() { return amount; }
    public String getLocation() { return location; }
    public LocalDateTime getTimestamp() { return timestamp; }
}

public class FraudDetector {

    public static List<Transaction> detectFraud(List<Transaction> transactions) {
        // Ràng buộc biên: Kiểm tra danh sách null hoặc trống
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        // Sử dụng Set để lưu trữ các giao dịch gian lận nhằm tránh trùng lặp phần tử
        Set<Transaction> fraudResults = new HashSet<>();

        // Duyệt Brute Force qua tất cả các phần tử để đối chiếu
        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);

            // Chặn lỗi dữ liệu thiếu (Null Safety Check)
            if (t1 == null || t1.getCardId() == null || t1.getLocation() == null || t1.getTimestamp() == null) {
                continue;
            }

            // Quy tắc 1: Số tiền vượt quá 100,000,000 VND
            if (t1.getAmount() > 100000000) {
                fraudResults.add(t1);
            }

            // Quy tắc 2: Đối chiếu cặp giao dịch lồng nhau
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t2 = transactions.get(j);

                if (t2 == null || t2.getCardId() == null || t2.getLocation() == null || t2.getTimestamp() == null) {
                    continue;
                }

                // Kiểm tra điều kiện: Cùng một thẻ nhưng vị trí khác nhau
                if (t1.getCardId().equals(t2.getCardId()) && !t1.getLocation().equalsIgnoreCase(t2.getLocation())) {
                    // Tính độ chênh lệch thời gian giữa 2 giao dịch
                    long minutesBetween = Math.abs(ChronoUnit.MINUTES.between(t1.getTimestamp(), t2.getTimestamp()));
                    
                    if (minutesBetween < 10) {
                        fraudResults.add(t1);
                        fraudResults.add(t2);
                    }
                }
            }
        }

        return new ArrayList<>(fraudResults);
    }
}
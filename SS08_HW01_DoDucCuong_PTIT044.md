## **1\. Phân tích các trường hợp biên dữ liệu (Edge Cases)**

**Khi tích hợp với hệ thống Core Banking cũ (Legacy System), dữ liệu JSON thô thường gặp các vấn đề nghiêm trọng về cấu trúc và tính toàn vẹn. Các trường hợp biên cần xử lý bao gồm:**

* **Lỗi cấu trúc JSON tổng thể (Malformed JSON): Chuỗi JSON bị cắt cụt, thiếu dấu ngoặc `{}` hoặc `[]`, sai cú pháp khiến `ObjectMapper` không thể đọc được toàn bộ payload.**  
* **Dữ liệu thiếu trường bắt buộc (Missing Fields / Null Values): Trường `id` bị rỗng (`""`), `null`, hoặc hoàn toàn không xuất hiện trong object.**  
* **Sai định dạng kiểu dữ liệu (Data Type Mismatch): Trường `amount` thay vì là số lại truyền vào một chuỗi chứa chữ hoặc ký tự đặc biệt (ví dụ: `"1000$"` hoặc `"abc"`).**  
* **Vi phạm ràng buộc nghiệp vụ (Business Rule Violation): Giá trị số tiền `amount <= 0`.**  
* **Trạng thái không hợp lệ (Invalid Enum/Status): Trường `status` chứa các giá trị nằm ngoài tập quy định (ví dụ: `"PENDING"`, `"COMPLETED"`, hoặc chữ thường `"success"`).**  
* **Sai định dạng thời gian (Date-time Format Error): `transactionDate` không tuân theo chuẩn ISO hoặc định dạng cấu hình, chứa chuỗi ngày tháng không tưởng (ví dụ: `"2026-02-31"`).**

## **2\. Thiết kế Prompt tối ưu dành cho AI**

**Mục tiêu cấu trúc Prompt: Đảm bảo bao gồm bối cảnh (Role/Context), Nhiệm vụ cụ thể (Task), Ràng buộc kỹ thuật (Constraints) và yêu cầu thực hiện từng bước (Dry-run CoT).**

**Plaintext**

**Role & Context:**

**Bạn là một AI Expert Developer có kinh nghiệm sâu sắc về kiến trúc Spring Boot 3.x, Java 17 và xử lý dữ liệu lớn (Batch Processing). Hãy đóng vai trò là một Senior Java Developer để thực hiện nhiệm vụ dưới đây cho hệ thống SecureBank.**

**Task:**

**Hãy thiết kế và viết mã nguồn cho class \`TransactionParser\` nhằm phân tích và chuẩn hóa danh sách giao dịch từ một chuỗi JSON thô (Raw JSON string) được kết xuất từ hệ thống Core Banking cũ.** 

**\- Đầu vào: Một chuỗi \`String jsonString\` đại diện cho một mảng JSON các giao dịch.**

**\- Đầu ra: Trả về một danh sách các đối tượng hợp lệ \`List\<TransactionDTO\>\`.**

**Technical Constraints:**

**1\. Java Version: Sử dụng các tính năng của Java 17 (Record, Pattern Matching, Text Blocks nếu cần).**

**2\. JSON Library: Sử dụng duy nhất thư viện Jackson \`ObjectMapper\` (được tích hợp sẵn trong Spring Boot Starter Web) để parse JSON.**

**3\. Data Model:** 

   **\- \`TransactionDTO\` phải được định nghĩa dưới dạng một Java \`record\` bao gồm các trường: \`String id\`, \`BigDecimal amount\`, \`String status\`, và \`LocalDateTime localDateTime\`.**

**4\. Validation & Resiliency (Khả năng chống chịu lỗi):**

   **\- Phải kiểm duyệt nghiêm ngặt các dữ liệu lỗi biên: \`id\` không được rỗng/null; \`amount\` phải là số dương (\> 0); \`status\` chỉ chấp nhận hai giá trị viết hoa là "SUCCESS" hoặc "FAILED".**

   **\- Định dạng ngày tháng từ hệ thống cũ cần được parse chính xác sang \`LocalDateTime\`.**

   **\- BẮT BUỘC: Nếu một dòng dữ liệu (một object giao dịch) bị lỗi validate hoặc lỗi định dạng, hệ thống PHẢI bỏ qua dòng đó, ghi log lỗi (sử dụng SLF4J Log) và tiếp tục xử lý các dòng tiếp theo mà KHÔNG ĐƯỢC làm sập hoặc dừng toàn bộ tiến trình parse của mảng JSON.**

**Dry-run CoT Request:**

**Trước khi cung cấp mã nguồn Java, bạn phải thực hiện "Dry-run CoT" bằng cách:**

**1\. Trình bày luồng suy luận từng bước (Chain of Thought) phân tích cách bạn sẽ duyệt qua chuỗi JSON thô để vừa đảm bảo hiệu năng, vừa không làm dừng tiến trình khi gặp lỗi cục bộ.**

**2\. Phác thảo thuật toán chi tiết (bằng mã giả hoặc từng bước logic) thể hiện cơ chế try-catch và kiểm tra dữ liệu biên.**

**Sau đó, xuất mã nguồn Java hoàn chỉnh, sạch, có comment giải thích rõ ràng.**

## **3\. Minh chứng chạy thực tế (AI Log Response)**

## **Dry-run Chain of Thought (CoT)**

### **1\. Phân tích giải pháp & Luồng suy luận**

**Để xử lý một mảng JSON lớn từ hệ thống Core Banking cũ mà không làm sập toàn bộ tiến trình khi gặp một phần tử lỗi, chúng ta không thể parse trực tiếp cả chuỗi JSON thành một `List<TransactionDTO>` bằng cách dùng `objectMapper.readValue(jsonString, new TypeReference<List<TransactionDTO>>(){})`. Nếu làm vậy, chỉ cần một phần tử sai định dạng ngày tháng hoặc sai kiểu dữ liệu, Jackson sẽ ném ngoại lệ và toàn bộ tiến trình sẽ thất bại.**

**Giải pháp tối ưu và an toàn nhất là:**

* **Sử dụng Jackson Tree Model (`JsonNode`) để parse chuỗi JSON thô thành một cấu trúc cây (`ArrayNode`).**  
* **Duyệt qua từng `JsonNode` (từng object giao dịch) trong mảng.**  
* **Đặt toàn bộ logic bóc tách, chuyển đổi dữ liệu và validate của *mỗi* phần tử bên trong một khối `try-catch` độc lập.**  
* **Nếu một phần tử lỗi, log lại thông tin lỗi của phần tử đó qua SLF4J và tiếp tục vòng lặp cho phần tử kế tiếp.**

### **2\. Phác thảo thuật toán xử lý**

**Plaintext**

**Hàm parseTransactions(String jsonString):**

    **Khởi tạo list kết quả: List\<TransactionDTO\> result \= new ArrayList\<\>()**

    

    **Kiểm tra jsonString null hoặc rỗng \-\> Trả về result rỗng**

    

    **Thử (try):**

        **Parse jsonString thành JsonNode gốc (rootNode)**

        **Nếu rootNode không phải là một mảng (isArray() \== false) \-\> Trả về result rỗng**

        

        **Vòng lặp từng JsonNode node trong rootNode:**

            **Thử (try) bên trong vòng lặp:**

                **1\. Đọc id (String) \-\> Validate không null/empty**

                **2\. Đọc amount (BigDecimal) \-\> Validate không null và \> 0**

                **3\. Đọc status (String) \-\> Validate chỉ là "SUCCESS" hoặc "FAILED"**

                **4\. Đọc localDateTime (String) \-\> Parse sang LocalDateTime với Formatter phù hợp**

                

                **Nếu tất cả hợp lệ:**

                    **Tạo Record TransactionDTO mới**

                    **Thêm vào result**

                    

            **Bắt ngoại lệ (catch Exception e) cho RIÊNG phần tử này:**

                **Ghi log error: "Lỗi xử lý giao dịch tại node: \[nội dung node\] \- Lý do: \[e.getMessage()\]"**

                **// Tiếp tục vòng lặp, không dừng chương trình**

                

    **Bắt ngoại lệ (catch Exception e) ở tầng root (nếu chuỗi JSON sai cú pháp hoàn toàn):**

        **Ghi log error: "Chuỗi JSON không hợp lệ toàn cục"**

        

    **Trả về result**

## **Mã nguồn Java Hoàn Chỉnh (Spring Boot 3.x & Java 17\)**

**Dưới đây là cấu trúc code hoàn chỉnh bao gồm `TransactionDTO` record và class `TransactionParser`.**

### **1\. Data Model (`TransactionDTO.java`)**

**Java**

**package com.securebank.batch.dto;**

**import java.math.BigDecimal;**

**import java.time.LocalDateTime;**

**/\*\***

 **\* Data Transfer Object đại diện cho một giao dịch đã được chuẩn hóa.**

 **\* Sử dụng Java 17 Record để đảm bảo tính bất biến (Immutability) và code sạch sẽ.**

 **\*/**

**public record TransactionDTO(**

        **String id,**

        **BigDecimal amount,**

        **String status,**

        **LocalDateTime localDateTime**

**) {**

    **// Định nghĩa các hằng số trạng thái hợp lệ**

    **public static final String STATUS\_SUCCESS \= "SUCCESS";**

    **public static final String STATUS\_FAILED \= "FAILED";**

**}**

### **2\. Service Xử Lý (`TransactionParser.java`)**

**Java**

**package com.securebank.batch.parser;**

**import com.fasterxml.jackson.databind.JsonNode;**

**import com.fasterxml.jackson.databind.ObjectMapper;**

**import com.fasterxml.jackson.databind.node.ArrayNode;**

**import com.securebank.batch.dto.TransactionDTO;**

**import org.slf4j.Logger;**

**import org.slf4j.LoggerFactory;**

**import org.springframework.stereotype.Component;**

**import java.math.BigDecimal;**

**import java.time.LocalDateTime;**

**import java.time.format.DateTimeFormatter;**

**import java.time.format.DateTimeParseException;**

**import java.util.ArrayList;**

**import java.util.Collections;**

**import java.util.List;**

**@Component**

**public class TransactionParser {**

    **private static final Logger log \= LoggerFactory.getLogger(TransactionParser.class);**

    **private final ObjectMapper objectMapper;**

    

    **// Định dạng ngày tháng phổ biến từ các hệ thống Core cũ (ví dụ: "yyyy-MM-dd HH:mm:ss")**

    **// Thay đổi Pattern này tùy thuộc vào thực tế định dạng của Core Banking kết xuất**

    **private static final DateTimeFormatter DATE\_TIME\_FORMATTER \= DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");**

    **public TransactionParser(ObjectMapper objectMapper) {**

        **this.objectMapper \= objectMapper;**

    **}**

    **/\*\***

     **\* Phân tích chuỗi JSON thô và chuyển đổi thành danh sách các TransactionDTO hợp lệ.**

     **\* Đảm bảo không làm sập tiến trình khi một dòng dữ liệu bị lỗi.**

     **\***

     **\* @param jsonString Chuỗi JSON mảng thô đầu vào**

     **\* @return Danh sách TransactionDTO hợp lệ**

     **\*/**

    **public List\<TransactionDTO\> parseTransactions(String jsonString) {**

        **if (jsonString \== null || jsonString.isBlank()) {**

            **log.warn("Dữ liệu JSON đầu vào trống (null hoặc empty).");**

            **return Collections.emptyList();**

        **}**

        **List\<TransactionDTO\> validTransactions \= new ArrayList\<\>();**

        **try {**

            **// Parse cấu trúc cây để duyệt từng phần tử mà không ép kiểu toàn bộ mảng ngay lập tức**

            **JsonNode rootNode \= objectMapper.readTree(jsonString);**

            **if (\!rootNode.isArray()) {**

                **log.error("Dữ liệu JSON không phải là một mảng (ArrayNode). Toàn bộ tiến trình bị hủy.");**

                **return Collections.emptyList();**

            **}**

            **ArrayNode arrayNode \= (ArrayNode) rootNode;**

            **log.info("Bắt đầu xử lý mảng JSON gồm {} phần tử.", arrayNode.size());**

            **for (JsonNode node : arrayNode) {**

                **try {**

                    **// Xử lý và validate cục bộ cho từng node giao dịch**

                    **TransactionDTO dto \= parseSingleNode(node);**

                    **validTransactions.add(dto);**

                **} catch (Exception e) {**

                    **// Bắt toàn bộ lỗi validate/parse của phần tử hiện tại để không ảnh hưởng phần tử tiếp theo**

                    **log.error("Bỏ qua giao dịch lỗi do: {} | Nội dung raw node: {}", e.getMessage(), node.toString());**

                **}**

            **}**

        **} catch (Exception e) {**

            **// Lỗi nghiêm trọng: Cú pháp JSON thô bị sai cấu trúc hoàn toàn (Malformed JSON)**

            **log.error("Lỗi phân tích cú pháp JSON toàn cục. Không thể đọc cấu trúc cây.", e);**

            **return Collections.emptyList();**

        **}**

        **log.info("Hoàn thành phân tích. Số lượng giao dịch hợp lệ: {}/{}", validTransactions.size(), ((ArrayNode) rootNode).size());**

        **return validTransactions;**

    **}**

    **/\*\***

     **\* Parse và kiểm tra nghiêm ngặt dữ liệu biên của một JsonNode đơn lẻ.**

     **\*/**

    **private TransactionDTO parseSingleNode(JsonNode node) {**

        **// 1\. Validate & Parse ID**

        **JsonNode idNode \= node.get("id");**

        **if (idNode \== null || idNode.isNull() || idNode.asText().trim().isEmpty()) {**

            **throw new IllegalArgumentException("Trường 'id' không được để trống hoặc null.");**

        **}**

        **String id \= idNode.asText().trim();**

        **// 2\. Validate & Parse Amount**

        **JsonNode amountNode \= node.get("amount");**

        **if (amountNode \== null || amountNode.isNull()) {**

            **throw new IllegalArgumentException("Trường 'amount' không tồn tại hoặc bị null.");**

        **}**

        

        **BigDecimal amount;**

        **try {**

            **amount \= new BigDecimal(amountNode.asText().trim());**

        **} catch (NumberFormatException e) {**

            **throw new IllegalArgumentException("Trường 'amount' không đúng định dạng số: " \+ amountNode.asText());**

        **}**

        **if (amount.compareTo(BigDecimal.ZERO) \<= 0\) {**

            **throw new IllegalArgumentException("Trường 'amount' phải là số dương lớn hơn 0\. Giá trị nhận được: " \+ amount);**

        **}**

        **// 3\. Validate & Parse Status**

        **JsonNode statusNode \= node.get("status");**

        **if (statusNode \== null || statusNode.isNull()) {**

            **throw new IllegalArgumentException("Trường 'status' không được null.");**

        **}**

        **String status \= statusNode.asText().trim();**

        **if (\!TransactionDTO.STATUS\_SUCCESS.equals(status) && \!TransactionDTO.STATUS\_FAILED.equals(status)) {**

            **throw new IllegalArgumentException("Trường 'status' không hợp lệ. Chỉ chấp nhận 'SUCCESS' hoặc 'FAILED'. Giá trị nhận được: " \+ status);**

        **}**

        **// 4\. Validate & Parse LocalDateTime**

        **JsonNode dateNode \= node.get("localDateTime");**

        **if (dateNode \== null || dateNode.isNull()) {**

            **throw new IllegalArgumentException("Trường 'localDateTime' không được null.");**

        **}**

        

        **LocalDateTime localDateTime;**

        **try {**

            **localDateTime \= LocalDateTime.parse(dateNode.asText().trim(), DATE\_TIME\_FORMATTER);**

        **} catch (DateTimeParseException e) {**

            **throw new IllegalArgumentException("Trường 'localDateTime' sai định dạng cấu hình (" \+ dateNode.asText() \+ ").");**

        **}**

        **// Trả về Record nếu tất cả các bước validate trên đều vượt qua thành công**

        **return new TransactionDTO(id, amount, status, localDateTime);**

    **}**

**}**

### **Điểm nhấn kiến trúc & Khả năng chống chịu lỗi (Resiliency):**

1. **Sử dụng Jackson Tree Model: Phương thức `objectMapper.readTree()` chỉ bóc tách chuỗi thành các token dạng cây, giúp tối ưu bộ nhớ và cho phép can thiệp thủ công vào từng node trước khi ánh xạ vào Object.**  
2. **Cơ chế cô lập lỗi (Error Isolation): Khối `try-catch` đặt trực tiếp bên trong vòng lặp `for (JsonNode node : arrayNode)`. Khi một node phát sinh ngoại lệ (`IllegalArgumentException`, `DateTimeParseException`, v.v.), vòng lặp không bị break, lệnh `catch` sẽ ghi nhận log kèm theo dữ liệu thô (`node.toString()`) giúp dễ dàng truy vết (audit log) trong quá trình vận hành Batch dữ liệu lớn.**  
3. **Sử dụng Record (Java 17): `TransactionDTO` ngắn gọn, không có boilerplate code (getter/setter), bất biến (immutable), rất thích hợp làm Data trung chuyển trong xử lý luồng (Stream/Batch).**

   
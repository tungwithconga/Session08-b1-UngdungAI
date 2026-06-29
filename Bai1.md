# BÀI 1: Thiết kế Prompt sinh code Import giao dịch JSON

## 1. Phân tích các trường hợp biên

Khi đọc chuỗi JSON giao dịch từ hệ thống Core Banking cũ, parser cần xử lý các lỗi sau:

* `rawJson` bị `null`, rỗng hoặc sai cú pháp JSON.
* JSON không phải dạng danh sách giao dịch.
* Giao dịch thiếu `id`, `id` rỗng hoặc chỉ có khoảng trắng.
* `amount` bị thiếu, bằng `0`, âm, là chữ như `"abc"` hoặc chứa ký tự đặc biệt.
* `status` không hợp lệ, ví dụ: `"PENDING"`, `"DONE"`, `"ERROR"`.
* `transactionDate` sai định dạng, ví dụ `"29-06-2026"` hoặc ngày không tồn tại.

Nguyên tắc xử lý:

* Dòng hợp lệ thì chuyển thành `TransactionDTO`.
* Dòng lỗi thì bỏ qua và ghi log.
* Không làm sập toàn bộ tiến trình import.
* Nếu toàn bộ JSON sai cú pháp thì trả về danh sách rỗng.

---

## 2. Prompt tối ưu

```text
Hãy đóng vai trò là Senior Java Developer trong dự án SecureBank.

Nhiệm vụ:
Viết mã nguồn Java 17 cho class TransactionParser dùng để import danh sách giao dịch từ chuỗi JSON thô của hệ thống Core Banking cũ.

Input:
- String rawJson

Output:
- List<TransactionDTO>

TransactionDTO là Java record gồm:
- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

JSON đầu vào gồm các field:
- id
- amount
- status
- transactionDate

Ràng buộc kỹ thuật:
1. Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
2. Dùng SLF4J để ghi log lỗi.
3. Không dùng System.out.println.
4. id không được null hoặc rỗng.
5. amount phải parse được sang BigDecimal và phải > 0.
6. status chỉ nhận SUCCESS hoặc FAILED.
7. transactionDate phải parse được sang LocalDateTime theo ISO_LOCAL_DATE_TIME.
8. Nếu một dòng giao dịch lỗi thì bỏ qua dòng đó, ghi log lỗi và tiếp tục xử lý dòng tiếp theo.
9. Nếu rawJson sai cú pháp thì ghi log lỗi và trả về List rỗng.
10. Không log toàn bộ raw JSON để tránh lộ dữ liệu nhạy cảm.

Yêu cầu dry-run:
Trước khi viết code, hãy trình bày thuật toán từng bước:
- Nhận rawJson.
- Parse JSON bằng ObjectMapper.
- Duyệt từng giao dịch.
- Validate id, amount, status, transactionDate.
- Bỏ qua dòng lỗi nhưng không dừng chương trình.
- Tạo TransactionDTO cho dòng hợp lệ.

Sau đó xuất đầy đủ code Java 17 gồm:
1. TransactionDTO.java
2. TransactionParser.java
```

---

## 3. Minh chứng phản hồi AI

### 3.1. Phác thảo thuật toán

```text
Bước 1: Nhận chuỗi rawJson.

Bước 2: Kiểm tra rawJson có null hoặc rỗng không. Nếu có, ghi log và trả về List rỗng.

Bước 3: Dùng ObjectMapper.readTree(rawJson) để parse JSON.

Bước 4: Nếu JSON sai cú pháp, bắt JsonProcessingException, ghi log lỗi và trả về List rỗng.

Bước 5: Kiểm tra JSON có phải array không. Nếu không phải array, ghi log lỗi và trả về List rỗng.

Bước 6: Duyệt từng giao dịch trong array.

Bước 7: Với mỗi giao dịch:
- Kiểm tra id không rỗng.
- Kiểm tra amount parse được sang BigDecimal và > 0.
- Kiểm tra status chỉ là SUCCESS hoặc FAILED.
- Kiểm tra transactionDate parse được sang LocalDateTime.

Bước 8: Nếu dòng lỗi, ghi log và bỏ qua.

Bước 9: Nếu dòng hợp lệ, tạo TransactionDTO và thêm vào danh sách kết quả.

Bước 10: Trả về List<TransactionDTO>.
```

---

### 3.2. TransactionDTO.java

```java
package com.securebank.integration.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

### 3.3. TransactionParser.java

```java
package com.securebank.integration.parser;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.integration.dto.TransactionDTO;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Set;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final Set<String> VALID_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Raw JSON is null or blank.");
            return result;
        }

        JsonNode root;

        try {
            root = objectMapper.readTree(rawJson);
        } catch (JsonProcessingException e) {
            log.error("Invalid JSON format: {}", e.getMessage());
            return result;
        }

        if (!root.isArray()) {
            log.error("JSON root must be an array.");
            return result;
        }

        int index = 0;

        for (JsonNode node : root) {
            index++;

            try {
                String id = getText(node, "id");
                if (id == null || id.isBlank()) {
                    log.warn("Row {} skipped: id is missing or blank.", index);
                    continue;
                }

                BigDecimal amount = parseAmount(node.get("amount"));
                if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
                    log.warn("Row {} skipped: amount is invalid.", index);
                    continue;
                }

                String status = getText(node, "status");
                if (status == null || status.isBlank()) {
                    log.warn("Row {} skipped: status is missing.", index);
                    continue;
                }

                status = status.trim().toUpperCase(Locale.ROOT);
                if (!VALID_STATUSES.contains(status)) {
                    log.warn("Row {} skipped: invalid status {}.", index, status);
                    continue;
                }

                String dateText = getText(node, "transactionDate");
                LocalDateTime localDateTime;

                try {
                    localDateTime = LocalDateTime.parse(dateText);
                } catch (DateTimeParseException e) {
                    log.warn("Row {} skipped: invalid transactionDate.", index);
                    continue;
                }

                result.add(new TransactionDTO(
                        id.trim(),
                        amount,
                        status,
                        localDateTime
                ));

            } catch (Exception e) {
                log.error("Row {} skipped due to unexpected error: {}", index, e.getMessage());
            }
        }

        log.info("Import completed. Valid transactions: {}", result.size());
        return result;
    }

    private String getText(JsonNode node, String fieldName) {
        JsonNode value = node.get(fieldName);
        if (value == null || value.isNull()) {
            return null;
        }
        return value.asText();
    }

    private BigDecimal parseAmount(JsonNode amountNode) {
        if (amountNode == null || amountNode.isNull()) {
            return null;
        }

        try {
            if (amountNode.isNumber()) {
                return amountNode.decimalValue();
            }

            if (amountNode.isTextual()) {
                return new BigDecimal(amountNode.asText().trim());
            }

            return null;
        } catch (NumberFormatException e) {
            return null;
        }
    }
}
```

---

## 4. Ví dụ JSON kiểm thử

```json
[
  {
    "id": "TXN001",
    "amount": 150000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-29T10:15:30"
  },
  {
    "id": "",
    "amount": 200000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-29T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "FAILED",
    "transactionDate": "2026-06-29T11:30:00"
  },
  {
    "id": "TXN004",
    "amount": -50000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-29T12:00:00"
  },
  {
    "id": "TXN005",
    "amount": 300000,
    "status": "PENDING",
    "transactionDate": "2026-06-29T12:30:00"
  }
]
```

---

## 5. Log minh chứng khi chạy

```text
WARN  TransactionParser - Row 2 skipped: id is missing or blank.
WARN  TransactionParser - Row 3 skipped: amount is invalid.
WARN  TransactionParser - Row 4 skipped: amount is invalid.
WARN  TransactionParser - Row 5 skipped: invalid status PENDING.
INFO  TransactionParser - Import completed. Valid transactions: 1
```

---

## 6. Kết luận

Prompt trên là tối ưu vì nêu rõ vai trò, bối cảnh, input/output, ràng buộc kỹ thuật, cách xử lý dữ liệu lỗi và yêu cầu dry-run trước khi sinh code. Code được sinh ra bảo đảm đọc được JSON bằng Jackson, validate dữ liệu biên, ghi log lỗi và không làm sập toàn bộ tiến trình import.

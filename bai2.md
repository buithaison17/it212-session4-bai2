# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Prompt sau khi tối ưu

````text
Bạn là một Java Debugger có kinh nghiệm, chuyên phân tích Stack Trace, xác định nguyên nhân gốc rễ (root cause) và sửa lỗi theo hướng an toàn, đúng nguyên tắc OOP/Clean Code.

## Mục tiêu
Phân tích lỗi NullPointerException trong đoạn mã Java dưới đây, giải thích chính xác nguyên nhân gây lỗi dựa trên mã nguồn và Stack Trace, sau đó đề xuất cách sửa an toàn nhất. Yêu cầu giữ nguyên tính bao đóng (encapsulation), không để code bên ngoài truy cập trực tiếp vào danh sách nội bộ của lớp.

## Ngữ cảnh
Mã nguồn gây lỗi:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
````

Stack Trace thực tế:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

## Ràng buộc

1. Phải giải thích rõ root cause của lỗi, không chỉ nêu cách sửa.
2. Cách sửa phải an toàn nhất theo hướng khởi tạo danh sách bằng `ArrayList`.
3. Không phá vỡ tính bao đóng của OOP:

   * Thuộc tính `users` vẫn phải là `private`.
   * Không cho phép truy cập trực tiếp từ bên ngoài để sửa danh sách nội bộ.
4. Không thay đổi mục đích nghiệp vụ của lớp `UserManager`.
5. Sử dụng Java 11.

## Định dạng đầu ra

1. Giải thích ngắn gọn nguyên nhân lỗi NullPointerException.
2. Chỉ ra dòng nào gây lỗi và vì sao lỗi xảy ra.
3. Đưa ra phiên bản mã nguồn Java hoàn chỉnh đã sửa trong khối code Markdown.
4. Giải thích ngắn vì sao cách sửa này an toàn và phù hợp với OOP.

````

---

## 2. Giải thích nhanh vì sao prompt trên tối ưu

Prompt trên được tối ưu theo **cấu trúc 5 thành phần**:

### 2.1. Vai trò (Role)
Prompt chỉ định rõ AI là **Java Debugger có kinh nghiệm**.  
Điều này giúp AI tập trung vào đúng nhiệm vụ: **đọc Stack Trace, tìm root cause, sửa lỗi an toàn**, thay vì trả lời lan man.

### 2.2. Mục tiêu (Goal)
Mục tiêu được nêu rõ:
- phân tích lỗi `NullPointerException`,
- giải thích nguyên nhân gốc rễ,
- đề xuất cách sửa an toàn nhất,
- giữ đúng nguyên tắc OOP và encapsulation.

Nhờ đó AI biết chính xác cần làm gì, không chỉ “sửa cho chạy được”.

### 2.3. Ngữ cảnh (Context)
Prompt cung cấp đầy đủ:
- **mã nguồn gây lỗi**
- **Stack Trace thực tế**

Đây là phần rất quan trọng vì AI không phải suy đoán. Nó có thể bám trực tiếp vào dòng lỗi:

- `users.add(user);`
- `"this.users" is null`

để phân tích nguyên nhân.

### 2.4. Ràng buộc (Constraints)
Prompt đã khóa rõ các điều kiện:
- phải giải thích **root cause**;
- phải sửa bằng cách **khởi tạo `ArrayList`**;
- phải giữ `users` là **private**;
- không làm hỏng **encapsulation**;
- dùng **Java 11**.

Nhờ ràng buộc này, AI sẽ không chọn cách sửa ẩu như:
- cho `users` thành `public`,
- trả thẳng danh sách nội bộ ra ngoài,
- hoặc sửa sai mục tiêu bài toán.

### 2.5. Định dạng đầu ra (Output Format)
Prompt yêu cầu rõ:
- giải thích lỗi,
- chỉ ra dòng gây lỗi,
- đưa code hoàn chỉnh trong khối Markdown,
- giải thích vì sao cách sửa an toàn.

Điều này giúp đầu ra dễ đọc, dễ nộp bài và dễ đối chiếu với yêu cầu đề.

---

# 3. Mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
````

---

# 4. Giải thích đoạn mã đã sửa

## 4.1. Root cause của lỗi

Lỗi xảy ra vì thuộc tính:

```java
private List<String> users;
```

chỉ được **khai báo** nhưng **chưa được khởi tạo**.
Giá trị mặc định của biến tham chiếu kiểu đối tượng trong Java là `null`.

Khi phương thức `addUser()` chạy đến dòng:

```java
users.add(user);
```

thì `users` vẫn đang là `null`, nên Java không thể gọi phương thức `add()` trên một đối tượng chưa tồn tại. Vì vậy chương trình ném ra:

```java
NullPointerException
```

---

## 4.2. Dòng gây lỗi

Dòng gây lỗi là:

```java
users.add(user);
```

Lý do: `users == null` tại thời điểm gọi `add()`.

---

## 4.3. Vì sao cách sửa này an toàn?

### a) Khởi tạo danh sách ngay trong constructor

```java
public UserManager() {
    this.users = new ArrayList<>();
}
```

Cách này đảm bảo rằng ngay khi một đối tượng `UserManager` được tạo ra, danh sách `users` đã sẵn sàng để sử dụng và không còn nguy cơ `NullPointerException` khi gọi `addUser()`.

---

### b) Giữ đúng tính bao đóng (Encapsulation)

Thuộc tính vẫn là:

```java
private final List<String> users;
```

Điều này đảm bảo code bên ngoài **không thể truy cập trực tiếp** vào danh sách nội bộ để sửa dữ liệu tùy ý.

---

### c) Không trả trực tiếp danh sách nội bộ ra ngoài

Trong getter:

```java
public List<String> getUsers() {
    return new ArrayList<>(users);
}
```

thay vì trả về trực tiếp `users`, code trả về **một bản sao** của danh sách.
Như vậy:

* bên ngoài vẫn đọc được dữ liệu;
* nhưng không thể sửa trực tiếp danh sách thật bên trong `UserManager`.

Đây là cách an toàn hơn, đúng tinh thần OOP.

---

## 4.4. Ý nghĩa của `final`

```java
private final List<String> users;
```

`final` giúp đảm bảo tham chiếu `users` sau khi được gán trong constructor sẽ **không bị trỏ sang danh sách khác**.
Điều này làm thiết kế ổn định hơn và giảm rủi ro bug do gán lại ngoài ý muốn.

---

# 5. Kết luận

Prompt tối ưu cần:

* **giao đúng vai trò** cho AI (Java Debugger),
* **cung cấp đủ mã nguồn + Stack Trace thật**,
* **ràng buộc rõ cách sửa** (khởi tạo `ArrayList`, giữ encapsulation),
* **yêu cầu đầu ra cụ thể**.

Còn phần code sửa đúng và an toàn là:

* khởi tạo `users` trong constructor,
* giữ `users` là `private`,
* trả về bản sao của danh sách nếu cần getter,
* tránh để code bên ngoài can thiệp trực tiếp vào trạng thái nội bộ của đối tượng.

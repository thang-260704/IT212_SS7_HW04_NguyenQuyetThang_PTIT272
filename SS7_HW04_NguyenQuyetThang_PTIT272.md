# IT212_SS7_HW04 - Phân tích & Lựa chọn Prompt yêu cầu thêm test case, kiểm thử logic

// Đáp án lựa chọn

B

// Phân tích lý do lựa chọn

Theo em, phương án B là prompt tối ưu nhất vì nó mô tả rất rõ vai trò, mục tiêu, công cụ kiểm thử cần dùng và các trường hợp biên phải bao phủ. Với bài toán kiểm thử mật khẩu, nếu prompt không liệt kê cụ thể các edge cases thì AI rất dễ chỉ viết vài test case đơn giản như mật khẩu hợp lệ và mật khẩu quá ngắn, nhưng bỏ sót các trường hợp quan trọng khác.

Phương án B yêu cầu AI đóng vai Senior QA Engineer, sử dụng JUnit 5, Assertions và Parameterized Test. Đây là cách đặt prompt tốt vì nó không chỉ yêu cầu “viết test”, mà còn chỉ rõ phương pháp kiểm thử và phạm vi kiểm thử logic.

// Phân tích theo kỹ năng đặt prompt kiểm thử logic

1. Xác định rõ vai trò kiểm thử

Prompt B yêu cầu AI đóng vai chuyên gia kiểm thử phần mềm. Điều này giúp AI tập trung vào việc tìm lỗi và bao phủ trường hợp biên thay vì chỉ viết test cho có.

2. Chỉ rõ công cụ kiểm thử

Prompt B yêu cầu dùng JUnit 5 và `@ParameterizedTest`, `@ValueSource`. Nhờ vậy, AI sẽ sinh test code đúng framework và có thể kiểm thử nhiều input cùng lúc.

3. Bao phủ Edge Cases

Prompt B liệt kê rõ các trường hợp cần test:

- Mật khẩu null.
- Chuỗi rỗng.
- Mật khẩu chứa khoảng trắng.
- Mật khẩu quá ngắn 7 ký tự.
- Mật khẩu quá dài 21 ký tự.
- Thiếu chữ hoa.
- Thiếu chữ thường.
- Thiếu số.
- Thiếu ký tự đặc biệt.
- Mật khẩu hợp lệ.

Đây là phần rất quan trọng vì test tốt phải kiểm tra cả trường hợp đúng và sai, đặc biệt là các giá trị sát biên.

4. Định dạng đầu ra rõ ràng

Prompt B yêu cầu trả về mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt. Điều này giúp bài nộp dễ kiểm tra và dễ hiểu.

// Lý do loại trừ phương án A

Phương án A quá chung chung. Câu “test các trường hợp mật khẩu hợp lệ và không hợp lệ” không chỉ rõ thế nào là hợp lệ, không nhắc đến độ dài 8-20 ký tự, không nêu các thành phần bắt buộc như chữ hoa, chữ thường, chữ số và ký tự đặc biệt.

Nếu dùng phương án A, AI có thể chỉ viết vài test case đơn giản và bỏ sót nhiều trường hợp biên. Điều này làm bộ test không đủ độ tin cậy.

// Lý do loại trừ phương án C

Phương án C sai mục tiêu của đề bài. Đề bài yêu cầu viết unit test cho `PasswordValidator`, nhưng phương án C lại yêu cầu viết lại hàm validator để khỏi phải test.

Đây là cách làm không đúng tư duy kiểm thử. Dù code có được viết lại bằng regex ngắn hơn thì vẫn cần unit test để chứng minh logic hoạt động đúng. Việc né tránh test có thể làm hệ thống có lỗi mà không được phát hiện.

// Mã nguồn JUnit 5 test class do AI sinh ra

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class PasswordValidatorTest {

    private final PasswordValidator passwordValidator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "StrongPass1#",
            "Password123$",
            "ValidPass9%"
    })
    void shouldReturnTrueWhenPasswordIsValid(String password) {

        boolean result = passwordValidator.isValid(password);

        assertTrue(result);
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {
            "",
            "   "
    })
    void shouldReturnFalseWhenPasswordIsNullOrEmpty(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @Test
    void shouldReturnFalseWhenPasswordIsTooShort() {

        String password = "Abc1@xy"; // 7 ký tự

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @Test
    void shouldReturnFalseWhenPasswordIsTooLong() {

        String password = "Abcdefghijk123456@XYZ"; // 21 ký tự

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "abcdefg1@",
            "password123$"
    })
    void shouldReturnFalseWhenPasswordMissingUppercase(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "ABCDEFG1@",
            "PASSWORD123$"
    })
    void shouldReturnFalseWhenPasswordMissingLowercase(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefgh@",
            "PasswordTest#"
    })
    void shouldReturnFalseWhenPasswordMissingNumber(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefg12",
            "Password123"
    })
    void shouldReturnFalseWhenPasswordMissingSpecialCharacter(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc 123@",
            "Pass word1#"
    })
    void shouldReturnFalseWhenPasswordContainsWhitespace(String password) {

        boolean result = passwordValidator.isValid(password);

        assertFalse(result);
    }
}
```

// Giải thích ngắn gọn

```text
Bộ test trên sử dụng JUnit 5 và Parameterized Test để kiểm thử nhiều mật khẩu cùng lúc.

Các nhóm test chính:
- Mật khẩu hợp lệ.
- Mật khẩu null, rỗng hoặc chỉ chứa khoảng trắng.
- Mật khẩu quá ngắn hoặc quá dài.
- Mật khẩu thiếu chữ hoa.
- Mật khẩu thiếu chữ thường.
- Mật khẩu thiếu số.
- Mật khẩu thiếu ký tự đặc biệt.
- Mật khẩu chứa khoảng trắng.

Nhờ vậy, bộ test bao phủ được cả happy case và edge cases quan trọng của PasswordValidator.
```

// Kết luận

Tóm lại, em chọn phương án B vì đây là prompt rõ ràng nhất cho nhiệm vụ kiểm thử logic. Prompt này chỉ rõ vai trò QA, framework JUnit 5, kỹ thuật Parameterized Test và toàn bộ các edge cases cần kiểm thử. Với các chức năng validation như mật khẩu, việc viết test case đầy đủ là rất quan trọng để đảm bảo logic không bị sai ở các trường hợp biên.
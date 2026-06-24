1. Vì sao phương án B là lựa chọn tối ưu nhất

Phương án B đáp ứng đầy đủ các nguyên tắc viết prompt cho kiểm thử phần mềm:

Thành phần	Được thể hiện trong Prompt B
Role	Senior QA Engineer
Task	Viết unit test cho PasswordValidator
Technology	JUnit 5, Assertions, Parameterized Test
Constraints	Bao phủ đầy đủ Edge Cases
Output Format	Mã nguồn hoàn chỉnh + giải thích
Ưu điểm nổi bật
Xác định rõ công nghệ kiểm thử
@ParameterizedTest
@ValueSource

AI không phải đoán framework hay phong cách test.

Bao phủ đầy đủ Edge Cases

Prompt đã chỉ rõ:

null
chuỗi rỗng
chứa khoảng trắng
7 ký tự
21 ký tự
thiếu chữ hoa
thiếu chữ thường
thiếu số
thiếu ký tự đặc biệt

=> Giảm nguy cơ bỏ sót test case quan trọng.

Tối ưu khả năng tái sử dụng

Sử dụng Parameterized Test giúp:

ít code lặp lại
dễ mở rộng
bảo trì đơn giản hơn
Định hướng kiểm thử theo nghiệp vụ

Prompt tập trung vào:

Kiểm thử hành vi

thay vì

Viết lại thuật toán

đúng với mục tiêu của Unit Test.

2. Vì sao loại phương án A
   Prompt A
   Hãy viết unit test cho class PasswordValidator của tôi,
   test các trường hợp mật khẩu hợp lệ và không hợp lệ.
   Nhược điểm

Không chỉ rõ:

JUnit 4 hay JUnit 5
Có dùng Parameterized Test không
Các trường hợp biên cần kiểm thử
Tiêu chí hợp lệ cụ thể

AI có thể:

chỉ viết vài test case cơ bản
bỏ sót null
bỏ sót giới hạn độ dài
bỏ sót ký tự đặc biệt

=> Độ bao phủ thấp.

3. Vì sao loại phương án C
   Prompt C
   Hãy viết lại hàm PasswordValidator
   sử dụng regex ngắn hơn
   để tôi không phải viết unit test.
   Sai mục tiêu bài toán

Đề bài yêu cầu:

Viết Unit Test

Prompt C lại yêu cầu:

Viết lại code

Ngoài ra:

Không kiểm chứng logic
Không đánh giá được chất lượng chương trình
Vi phạm nguyên tắc phát triển phần mềm

Ngay cả khi regex ngắn hơn thì vẫn phải có test.

=> Không giải quyết yêu cầu kiểm thử.

Mã nguồn JUnit 5 Test Class
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    // ===== VALID PASSWORDS =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "Password1#",
            "StrongPass9$",
            "Hello123%",
            "ValidPwd1@"
    })
    void shouldReturnTrueForValidPasswords(
            String password) {

        assertTrue(
                validator.isValid(password)
        );
    }

    // ===== NULL & EMPTY =====

    @ParameterizedTest
    @NullAndEmptySource
    void shouldReturnFalseForNullOrEmpty(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== PASSWORD CONTAINS SPACE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcd 123@",
            "Pass word1#",
            "Hello 99$"
    })
    void shouldReturnFalseForPasswordWithSpaces(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== TOO SHORT =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@abc",
            "Aa1#123",
            "Xy9$abc"
    })
    void shouldReturnFalseForTooShortPassword(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== TOO LONG =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopqr12@",
            "PasswordPassword1234#",
            "VeryLongPassword999$X"
    })
    void shouldReturnFalseForTooLongPassword(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== MISSING UPPERCASE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "hello123#",
            "abcxyz9$"
    })
    void shouldReturnFalseWithoutUppercase(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== MISSING LOWERCASE =====

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "HELLO123#",
            "ABCXYZ9$"
    })
    void shouldReturnFalseWithoutLowercase(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== MISSING DIGIT =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "HelloWorld#",
            "Abcdefg$"
    })
    void shouldReturnFalseWithoutDigit(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== MISSING SPECIAL CHARACTER =====

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1",
            "Hello1234",
            "Abcdef99"
    })
    void shouldReturnFalseWithoutSpecialCharacter(
            String password) {

        assertFalse(
                validator.isValid(password)
        );
    }

    // ===== BOUNDARY VALUES =====

    @Test
    void shouldAcceptExactly8Characters() {

        assertTrue(
                validator.isValid("Abcde1@F")
        );
    }

    @Test
    void shouldAcceptExactly20Characters() {

        assertTrue(
                validator.isValid("Abcdefghijklmn12@XY")
        );
    }
}
Kết luận

Chọn B vì đây là prompt duy nhất:

Xác định rõ vai trò chuyên gia kiểm thử.
Chỉ rõ JUnit 5 và Parameterized Test.
Liệt kê đầy đủ Edge Cases.
Tăng độ bao phủ kiểm thử và giảm khả năng AI bỏ sót trường hợp biên.
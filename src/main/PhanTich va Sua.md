# Phan tich va sua

## Nguyen nhan loi

Van de xuat phat tu cach su dung `@CookieValue`.

Mac dinh, thuoc tinh nay co `required = true`, tuc la Spring bat buoc request phai co cookie `guest_name`.

O lan truy cap dau tien, trinh duyet chua tao cookie nay.

Vi vay, Spring khong gan `null` cho bien `guestName`, ma se nem ra `MissingRequestCookieException` ngay trong qua trinh binding tham so.

He qua la method khong kip duoc thuc thi, nen doan `if (guestName == null)` ben trong ham se khong bao gio chay toi.

Tom lai, van de khong nam o cau lenh `if`, ma do request da bi Spring chan truoc vi thieu cookie bat buoc.

## Phan sua code

```java
@GetMapping("/")
public String home(@CookieValue(value = "guest_name", required = false) String guestName,
Model model) {
if (guestName == null) {
guestName = "Khach la";
}
model.addAttribute("message", "Chao mung " + guestName);
return "home";
}
```
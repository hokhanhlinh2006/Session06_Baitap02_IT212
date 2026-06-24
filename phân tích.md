1. Tầm quan trọng của thứ tự ưu tiên tính toán

Trong các hệ thống:

Thương mại điện tử
Kế toán
ERP
Ngân hàng

Thứ tự tính toán quan trọng không kém công thức tính toán.

Ví dụ:

Giá sản phẩm: 1.000.000

Giảm giá 10%
VAT 10%
Trường hợp đúng
1.000.000
→ giảm giá 10%
= 900.000

VAT 10%
= 90.000

Tổng = 990.000
Trường hợp sai
1.000.000
→ VAT 10%
= 1.100.000

→ giảm giá 10%
= 990.000

Có thể trùng kết quả ở ví dụ đơn giản, nhưng với:

Coupon
Loyalty Discount
Shipping
VAT

thì sai thứ tự sẽ tạo ra:

Sai thuế
Sai doanh thu
Sai chiết khấu
Thất thoát tài chính

Vì vậy Prompt cần ép AI:

Phân tích logic
↓
Xác định thứ tự
↓
Dry-run
↓
Sinh code

thay vì sinh code ngay.

2. Prompt CoT tối ưu

Bạn là một Senior Java Backend Developer kiêm chuyên gia thiết kế hệ thống thương mại điện tử.

Bối cảnh

Tôi đang xây dựng hệ thống SpeedyCart.

Khi khách hàng thanh toán, hệ thống phải tính toán tổng tiền cuối cùng dựa trên các quy tắc:

Tính tổng tiền gốc.
Áp dụng Product Discount.
Áp dụng Coupon.
Áp dụng Loyalty Discount.
Tính VAT 10%.
Tính Shipping Fee.

Lưu ý:
Thứ tự thực hiện ảnh hưởng trực tiếp tới kết quả tài chính.

Nhiệm vụ
Bước 1 - Phân tích nghiệp vụ

Đừng viết code ngay.

Hãy phân tích:

Thứ tự thực hiện đúng.
Vì sao phải theo thứ tự đó.
Nếu đảo thứ tự sẽ gây hậu quả gì.
Bước 2 - Liệt kê công thức

Cho mỗi bước:

Công thức
Input
Output
Bước 3 - Dry Run

Thực hiện tính tay bằng văn bản với dữ liệu:

Sản phẩm A:

Giá 400.000
Số lượng 2
Giảm giá trực tiếp 10%

Sản phẩm B:

Giá 300.000
Số lượng 1
Không giảm giá

Coupon:

Giảm 50.000
Điều kiện đơn tối thiểu 500.000

Khách hàng:

Hạng Gold

Khoảng cách giao hàng:

12 km

Liệt kê chi tiết từng phép tính.

Bước 4 - Validation

Kiểm tra:

Coupon có hợp lệ không.
Miễn phí vận chuyển có áp dụng không.
VAT có tính đúng trên số tiền sau giảm giá hay không.
Bước 5 - Java Implementation

Sau khi hoàn thành phân tích:

Sinh class:

OrderCalculator

Yêu cầu:

Java 17
BigDecimal
Clean Code
Tách method riêng cho:
Product Discount
Coupon
Loyalty Discount
VAT
Shipping Fee

Có comment tiếng Việt.

3. Minh chứng phản hồi AI (mô phỏng)
   Bước 1 - Phân tích thứ tự
1. Tổng tiền gốc

2. Product Discount

3. Coupon

4. Loyalty Discount

5. Shipping Fee

6. VAT

7. Tổng thanh toán cuối cùng
   Giải thích
   Coupon phải tính sau Product Discount
   vì điều kiện xét trên giá thực tế.

Loyalty Discount phải tính sau Coupon
vì khách hàng được giảm trên số tiền còn lại.

Shipping phải được xác định sau khi biết
tổng tiền sau chiết khấu.

VAT phải tính cuối cùng
trên giá trị hàng hóa sau chiết khấu.
Bước 2 - Công thức
GrossTotal
=
Σ(ProductPrice × Quantity)
AfterProductDiscount
=
GrossTotal - ProductDiscount
AfterCoupon
=
AfterProductDiscount - CouponValue
AfterLoyalty
=
AfterCoupon - LoyaltyDiscount
VAT
=
AfterLoyalty × 10%
FinalTotal
=
AfterLoyalty + VAT + ShippingFee
Bước 3 - Dry Run
Tổng tiền gốc
A:
400.000 × 2
=
800.000

B:
300.000 × 1
=
300.000

GrossTotal
=
1.100.000
Product Discount
A giảm 10%

800.000 × 10%
=
80.000
AfterProductDiscount

=
1.100.000 - 80.000

=
1.020.000
Coupon

Điều kiện:

1.020.000 > 500.000

=> Hợp lệ

AfterCoupon

=
1.020.000 - 50.000

=
970.000
Loyalty Discount

Khách Gold:

5%
970.000 × 5%
=
48.500
AfterLoyalty

=
970.000 - 48.500

=
921.500
Shipping Fee

Điều kiện Free Shipping:

AfterLoyalty > 1.000.000
921.500 < 1.000.000

=> Không miễn phí.

Khoảng cách:

12km
30.000
+
2 × 5.000
=
40.000
VAT
921.500 × 10%
=
92.150
Tổng thanh toán
921.500
+
92.150
+
40.000

=
1.053.650
Kết quả cuối cùng
Final Total
=
1.053.650 VND
Java OrderCalculator
public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_RATE =
            new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                calculateAfterProductDiscount(order);

        subtotal =
                applyCoupon(order, subtotal);

        subtotal =
                applyLoyaltyDiscount(order, subtotal);

        BigDecimal shippingFee =
                calculateShippingFee(
                        subtotal,
                        order.getDistanceKm());

        BigDecimal vat =
                calculateVat(subtotal);

        return subtotal
                .add(vat)
                .add(shippingFee);
    }

    private BigDecimal calculateAfterProductDiscount(
            Order order) {

        return order.getItems()
                .stream()
                .map(item -> {

                    BigDecimal total =
                            item.getPrice()
                                    .multiply(
                                            BigDecimal.valueOf(
                                                    item.getQuantity()));

                    BigDecimal discount =
                            total.multiply(
                                    item.getDiscountRate());

                    return total.subtract(discount);
                })
                .reduce(
                        BigDecimal.ZERO,
                        BigDecimal::add);
    }

    private BigDecimal applyCoupon(
            Order order,
            BigDecimal subtotal) {

        if (subtotal.compareTo(
                new BigDecimal("500000")) >= 0) {

            return subtotal.subtract(
                    order.getCouponValue());
        }

        return subtotal;
    }

    private BigDecimal applyLoyaltyDiscount(
            Order order,
            BigDecimal subtotal) {

        if ("GOLD".equals(order.getMemberLevel())) {

            return subtotal.subtract(
                    subtotal.multiply(GOLD_RATE));
        }

        if ("PLATINUM".equals(
                order.getMemberLevel())) {

            return subtotal.subtract(
                    subtotal.multiply(PLATINUM_RATE));
        }

        return subtotal;
    }

    private BigDecimal calculateVat(
            BigDecimal subtotal) {

        return subtotal.multiply(VAT_RATE);
    }

    private BigDecimal calculateShippingFee(
            BigDecimal subtotal,
            int distanceKm) {

        if (subtotal.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        if (distanceKm <= 10) {
            return new BigDecimal("30000");
        }

        return new BigDecimal("30000")
                .add(
                        BigDecimal.valueOf(
                                (distanceKm - 10) * 5000L));
    }
}
Đáp án nộp bài nên gồm 3 phần
I. Giải thích tầm quan trọng của thứ tự tính toán

II. Prompt Chain-of-Thought tối ưu

III. Minh chứng phản hồi AI
1. Phân tích logic
2. Dry-run
3. Java OrderCalculator

Bố cục này bám sát toàn bộ yêu cầu đề bài và thể hiện rõ kỹ thuật CoT (Chain-of-Thought).
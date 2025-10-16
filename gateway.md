# مستندات درگاه پرداخت اعتباری (نسخه بروز شده)

این مستند نحوه‌ی اتصال و استفاده از درگاه پرداخت اعتباری را توضیح می‌دهد.

---

## 1. دریافت توکن تراکنش

برای شروع، باید از سرور درگاه یک توکن دریافت کنید.

**آدرس سرویس**
```
POST {gateWayBaseUrl}/api/get-token
```

**پارامترهای ورودی**

| نام فیلد | نوع داده | توضیحات |
|-----------|-----------|----------|
| invoiceId | string | شماره فاکتور |
| merchantNumber | number | شماره پذیرنده |
| amount | number | مبلغ تراکنش (ریال) |
| callBackUrl | string | آدرس برگشتی برای دریافت نتیجه تراکنش |
| payload | string | اطلاعات اضافی در صورت نیاز (اختیاری) |

**پاسخ سرویس**
```json
{
  "status": number,
  "token": string
}
```

- `status`: وضعیت درخواست طبق مقادیر تعریف‌شده در `GateWayResponseEnum`.
- `token`: در صورتی که `status = 0` باشد، توکن با موفقیت ایجاد می‌شود.

---

## 2. هدایت کاربر به صفحه پرداخت

بعد از دریافت توکن، کاربر باید به آدرس زیر هدایت شود:

```
GET {gateWayBaseUrl}/auth/login?token={token}
```

در این مرحله، کاربر وارد صفحه درگاه شده و فرآیند پرداخت را انجام می‌دهد.

---

## 3. دریافت نتیجه تراکنش (Callback)

پس از انجام تراکنش، نتیجه به آدرس `callBackUrl` شما ارسال خواهد شد.

**متد ارسال:** `POST`

**پارامترهای ارسالی**

| نام فیلد | نوع داده | توضیحات |
|-----------|-----------|----------|
| status | number | وضعیت تراکنش |
| invoiceId | string | شماره فاکتور |
| token | string | توکن ایجاد شده |
| amount | number | مبلغ تراکنش |
| refId | string | شماره پیگیری تراکنش |

---

## 4. تأیید (Verify) تراکنش

برای اطمینان از صحت تراکنش، باید آن را وریفای کنید.

**آدرس سرویس**
```
POST {gateWayBaseUrl}/api/verify
```

**پارامترهای ورودی**

| نام فیلد | نوع داده | توضیحات |
|-----------|-----------|----------|
| merchantNumber | number | شماره پذیرنده |
| refId | string | شماره پیگیری تراکنش |

**پاسخ سرویس**
```json
{
  "status": 0,
  "amount": 1000
}
```

در صورتی که همان `refId` دوباره ارسال شود، پاسخ با وضعیت "تراکنش تکراری" (`ALREADY_VERIFIED`) بازگردانده می‌شود.

---

## 5. ریفاند (Refund) تراکنش

در صورت نیاز به بازگشت وجه تراکنش (ریفاند)، از سرویس زیر استفاده کنید.

**آدرس سرویس**
```
POST {gateWayBaseUrl}/api/refund
```

**پارامترهای ورودی**

*توضیحات فیلدها**

| نام فیلد | نوع داده | توضیحات |
|-----------|-----------|----------|
| invoiceId | string | شماره فاکتور تراکنش مورد نظر |
| amount | number | مبلغ مورد نظر برای بازگشت وجه |
| merchantNumber | number | شماره پذیرنده |

**پاسخ سرویس (نمونه)**
```json
{
  "status": 0,
  "refId": "123456789"
}
```

---

## 6. چرخه کامل تراکنش

1. ارسال درخواست توکن  
2. هدایت کاربر به درگاه با توکن  
3. دریافت نتیجه در `CallbackUrl`  
4. بررسی صحت تراکنش با `Verify`  
5. در صورت نیاز، انجام بازگشت وجه با `Refund`

---

## GateWayResponseEnum

این ENUM مقادیر بازگشتی کلیه‌ی سرویس‌های درگاه پرداخت را مشخص می‌کند:

```typescript
export enum GateWayResponseEnum {
    SUCCESS = 0,
    DUPLICATE_INVOICE_ID = 2,
    TRANSACTION_NOT_FOUND = 4,
    CANCELED_BY_USER = 5,
    INVALID_IP_ADDRESS = 17,
    MERCHANT_NOT_FOUND = 3,
    ALREADY_VERIFIED = 6,
    INVALID_OR_EXPIRED_TOKEN = 7,
    TOO_MANY_ATTEMPTS = 8,
    SUSPENDED = 9,
    ACCOUNTBLOCKED = 10,
    REFUND_AMOUNT_GREATER_THAN_TOTAL = 11,
    REFUND_ALREADY_ISSUED = 12,
    REFUND_IS_NOT_POSSIBLE = 13,
    REFUND_REQUIRES_TRANSACTION_VERIFICATION = 14,
    INTERNAL_SERVER_ERROR = -1
}
```

---

### جدول توضیحات مقادیر

| مقدار | کلید | توضیحات |
|--------|------|----------|
| 0 | SUCCESS | عملیات با موفقیت انجام شده |
| 2 | DUPLICATE_INVOICE_ID | شماره فاکتور تکراری است |
| 4 | TRANSACTION_NOT_FOUND | تراکنش یافت نشد |
| 5 | CANCELED_BY_USER | کاربر پرداخت را لغو کرده است |
| 17 | INVALID_IP_ADDRESS | آدرس IP نامعتبر است |
| 3 | MERCHANT_NOT_FOUND | پذیرنده یافت نشد |
| 6 | ALREADY_VERIFIED | تراکنش قبلاً وریفای شده است |
| 7 | INVALID_OR_EXPIRED_TOKEN | توکن نامعتبر یا منقضی شده است |
| 8 | TOO_MANY_ATTEMPTS | تعداد تلاش‌های بیش از حد مجاز |
| 9 | SUSPENDED | پرداخت معلق (نیاز به بررسی دارد) |
| 10 | ACCOUNTBLOCKED | کارت یا حساب کاربر مسدود است |
| 11 | REFUND_AMOUNT_GREATER_THAN_TOTAL | مبلغ بازگشتی از کل مبلغ تراکنش بیشتر است |
| 12 | REFUND_ALREADY_ISSUED | ریفاند قبلاً انجام شده است |
| 13 | REFUND_IS_NOT_POSSIBLE | امکان بازگشت وجه برای این تراکنش وجود ندارد |
| 14 | REFUND_REQUIRES_TRANSACTION_VERIFICATION | پیش از بازگشت وجه باید تراکنش وریفای شود |
| -1 | INTERNAL_SERVER_ERROR | خطای داخلی سمت سرور |

---

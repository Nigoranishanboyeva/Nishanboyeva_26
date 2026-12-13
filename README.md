# Nishanboyeva_26
1. True yoki False?

a = 6, b = 15

Shart

Hisoblash

Javob

a > 5 and b < 10

True and False

False

a > 5 or b < 10

True or False

True

not (a == 6)

not True

False

a % 2 == 0 and b % 2 == 0

True and False

False

a < b or a > 100

True or False

True

not (b > 20)

not False

True

2. Shartni yozing

Gap

Flowgorithm sharti

Son 10 dan 20 gacha, chegaralar ham kiradi

son >= 10 and son <= 20

Kun shanba yoki yakshanba

kun == "shanba" or kun == "yakshanba"

Son 0 ga teng emas

not (son == 0)

Yosh 7 dan kichik yoki 65 dan katta

yosh < 7 or yosh > 65

Ball 0–100 oralig‘idan tashqarida

ball < 0 or ball > 100

3. Yosh guruhi

Yosh

Kutilgan natija

Sinov natijasi

5

Bog‘cha

Bog‘cha

6

Bog‘cha

Bog‘cha

7

Maktab

Maktab

17

Maktab

Maktab

18

Katta

Katta

40

Katta

Katta

2 ta If kerak. Yosh manfiy bo‘lmasa, birinchi If 0–6 yoshni ajratadi. Qolganlar uchun ikkinchi If 17 yoshgacha bo‘lganlarni «Maktab» guruhiga, boshqalarni «Katta» guruhiga kiritadi.


Sinov natijalari .fprg fayllarini o‘qiydigan Python konsolida olindi.

NISHANBOYEVA     /     26-DARS                                      FLOWGORITHM

4. Kabisa yili

(yil % 4 == 0 and yil % 100 != 0) or yil % 400 == 0

Yil

Kutilgan natija

Sinov natijasi

2024

Kabisa

Kabisa

2026

Kabisa emas

Kabisa emas

1900

Kabisa emas

Kabisa emas

2000

Kabisa

Kabisa

1900 yil 4 ga ham, 100 ga ham bo‘linadi. Demak, birinchi qism False. 400 ga bo‘lganda 300 qoldiq qoladi. Ikkinchi qism ham False, shuning uchun 1900 kabisa emas.

2000 yil ham 100 ga bo‘linadi, shu sababli birinchi qism False. Lekin 2000 = 400 × 5. Ikkinchi qism True bo‘lgani uchun butun shart True. Demak, 2000 kabisa yili.

5. Uchburchak

a + b > c and a + c > b and b + c > a

a

b

c

Kutilgan natija

Sinov natijasi

3

4

5

Mumkin

Mumkin

1

2

3

Mumkin emas

Mumkin emas

5

5

5

Mumkin

Mumkin

2

9

4

Mumkin emas

Mumkin emas

1 + 2 = 3. Birinchi shart (a + b > c) False, chunki 3 soni 3 dan katta emas. Qolgan ikki shart True bo‘lsa ham, and uchun uchalasi ham True bo‘lishi kerak.

6. Ijrochi jadvali

t

t >= 25

t >= 10

Natija

25

True

—

Futbolka

24

False

True

Kurtka

10

False

True

Kurtka

9

False

False

Palto

-5

False

False

Palto

Jadvalda faqat t = 25 da ikkinchi shart tekshirilmadi. Umuman, t >= 25 bo‘lsa, birinchi shart bajariladi va dastur darhol «Futbolka» deb chiqaradi.


Sinov natijalari .fprg fayllarini o‘qiydigan Python konsolida olindi.

NISHANBOYEVA     /     26-DARS                                      FLOWGORITHM

7. Xato-detektiv

Blok

Xato turi

To‘g‘ri yozilishi

a) Maktab yoshi

Mantiqiy

yosh >= 7 and yosh <= 17

b) Baho

Mantiqiy

If ball >= 86 → 5
Else If ball >= 71 → 4
Else If ball >= 56 → 3
Else → 2

c) Son oralig‘i

Sintaksis

son > 0 and son < 10

d) Dam olish kuni

Mantiqiy

kun == "shanba" or kun == "yakshanba"

Xatolar izohi

a)  Yosh ikkala chegaraga ham mos kelishi kerak. Masalan, 6 yosh uchun yosh <= 17 rost. Shuning uchun or ishlatilsa, 6 yosh ham maktab yoshiga kirib qoladi.

b)  95 ball 56 dan ham katta. Tekshiruv 56 dan boshlansa, dastur 3 baho chiqarib, qolgan shartlarga o‘tmaydi. Shu sababli eng yuqori chegaradan boshlaymiz.

c)  Ikkinchi taqqoslashda < belgisidan oldin qaysi son tekshirilayotgani yozilmagan.

d)  Bir kun bir vaqtda ham shanba, ham yakshanba bo‘la olmaydi. Ikkisidan biri mos kelsa yetarli.

«Baho» dasturi sinovlari

Ball

Kutilgan natija

Sinov natijasi

95

5

5

75

4

4

60

3

3

40

2

2

Topshiriqda 56 dan past ball uchun baho ko‘rsatilmagan. Bu holat uchun 2 baho qabul qilindi.

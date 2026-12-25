---
title: Çözümler
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/solutions.md
source_hash: "5c13a42a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:pzr-squares
1. Her çizgide 3 sayı var, bu yüzden her toplam 30 artar: $15 + 30 = 45$.
2. $2 + 3 + \dots + 10 = 54$ ve $54 \div 3 = 18$. Ortadaki $m$ sayısı için $54 + 3 \times m = 4 \times 18 = 72$ olur, yani $3 \times m = 18$ ve $m = 6$.
3. Hayır. @prop:pzr-fifteen ile gösterilen sonuca göre ortadaki sayı her zaman 5'tir.
:::

::: answer chk:pzr-handshakes
1. $10 \times 9 \div 2 = 45$.
2. Her maç iki takımın “el sıkışması”dır: $8 \times 7 \div 2 = 28$ maç.
3. 7 kişi: $7 \times 6 \div 2 = 21$.
:::

::: answer chk:pzr-tricks
1. 17, 34, 30, 15 ve $15 - 12 = 3$.
2. Kendi sayınız: $n + 3$, sonra $2 \times n + 6$, sonra $2 \times n$, sonra $n$.
3. “4 çıkarın” adımını “2 çıkarın” olarak değiştirin. O zaman $2 \times n + 8$, sonra $n + 4$ ve cevap olarak 4 elde edersiniz. Başka değişiklikler de işe yarar.
:::

::: answer chk:pzr-towers
1. 63'ün iki katı ve 1 fazlası: $2 \times 63 + 1 = 127$ hamle.
2. Bir kez: 3 küçük disk B çubuğundayken A çubuğundan C çubuğuna gider.
3. Tek numaralı hamlelerde: 1, 3, 5, 7, 9, 11, 13 ve 15.
:::

::: answer chk:pzr-backwards
1. “16, 17”. Kim, kazandıran 17 sayısını söyler.
2. Üçer üçer geriye doğru gidin: 21, 18, 15, 12, 9, 6 ve 3. İlk oyuncu 3'ü söyleyemez, bu yüzden ikinci oyuncu kazanır.
3. Dörder dörder geriye doğru gidin: 30, 26, 22, 18, 14, 10, 6 ve 2. İlk oynayın ve “1, 2” deyin.
:::

::: solution exr:pzr-fill-a
Satırlar 8, 1, 6, sonra 3, 5, 7, sonra 4, 9, 2 olur. Üst satır için $15 - 8 - 6 = 1$ gerekir. Ortadan geçen karşılıklı hücrelerin toplamı 10 eder, bu yüzden 9 alt ortaya, 4 alt sola gelir. Orta satırda 3 ve 7 vardır.
:::

::: solution exr:pzr-fill-b
Toplam 18'dir ve ortadaki sayı 6'dır (@chk:pzr-squares). Satırlar 9, 2, 7, sonra 4, 6, 8, sonra 5, 10, 3 olur. Ortadan geçen karşılıklı hücrelerin toplamı $18 - 6 = 12$ eder.
:::

::: solution exr:pzr-test
Hayır. Satırların ve sütunların toplamı 15'tir. Ama köşegenlerin toplamı $3 + 9 + 6 = 18$ ve $7 + 9 + 8 = 24$ eder.
:::

::: solution exr:pzr-double
Evet. Her çizginin toplamı da iki katına çıkar, bu yüzden her çizginin toplamı 30 eder.
:::

::: solution exr:pzr-six
$6 \times 5 \div 2 = 15$ ve $12 \times 11 \div 2 = 66$.
:::

::: solution exr:pzr-chess
$9 \times 8 \div 2 = 36$ oyun.
:::

::: solution exr:pzr-hexagon
6 kişide olduğu gibi 15 çizgi. Bunların 6'sı kenardır, $15 - 6 = 9$ tanesi içinden geçer.
:::

::: solution exr:pzr-glasses
Tabloyu deneyin: 6 konuk 15, 7 konuk 21, 8 konuk 28 eder. Demek ki 8 konuk var.
:::

::: solution exr:pzr-twenty
$20 + 5 = 25$, $25 \times 2 = 50$, $50 - 4 = 46$, $46 \div 2 = 23$ ve $23 - 20 = 3$.
:::

::: solution exr:pzr-four
$n$, sonra $2 \times n$, sonra $2 \times n + 8$, sonra $n + 4$ ve sonra 4.
:::

::: solution exr:pzr-ten
Örneğin: bir sayı tutun, 10 ekleyin, iki katını alın, yarıya bölün ve sayınızı çıkarın. Harfle: $n + 10$, sonra $2 \times n + 20$, sonra $n + 10$, sonra 10.
:::

::: solution exr:pzr-eight
5 disk: 31 hamle. 8 disk: $2 \times 2 \times \dots \times 2 - 1 = 256 - 1 = 255$ hamle, yani 255 saniye. 4 dakika 240 saniyedir, yani evet, 4 dakikadan biraz fazla sürer.
:::

::: solution exr:pzr-small
5 disk için 31 hamle gerekir. Tek numaralı hamleler 1, 3, 5 diye 31'e kadar gider: bunlardan 16 tane vardır.
:::

::: solution exr:pzr-pile
Geriye doğru gidin. 3 pul bırakırsanız diğer oyuncu 1 ya da 2 alır, kalanı siz alırsınız. Bu yüzden 3, 6 ya da 9 pul bırakın. İlk oynayın ve 9 pul bırakmak için 1 pul alın.
:::

::: solution exr:pzr-to-21
İki oyuncu bir turda her zaman 5 sayı söyleyebilir. Beşer beşer geriye doğru gidin: 21, 16, 11, 6 ve 1. İlk oynayın ve 1'i söyleyin.
:::

---
title: "Tam kareye tamamlama"
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/index.md
source_hash: "70c2761c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

825 yılı civarında Bağdat'ta Harezmî, cebire adını veren bir hesap kitabı yazdı. Problemlerinden biri şöyledir: “bir kare ve on kök, otuz dokuz birime eşittir” [@oconnor1999a]. Bizim harflerimizle kare $x^2$, kök $x$'tir ve problem şu denklemdir:
$$ x^2 + 10x = 39. $$
Sol taraf kolay bir biçimde çarpanlarına ayrılmaz ve denklem $x^2 = c$ biçiminde de değildir. $x$'i nasıl bulabiliriz?

::: figure fig:cs-opening {fig=s15-cs-opening width=1}
(a) Kenarı $x$ olan bir kare ile $5 \times x$ boyutlarında iki şeridin alanı $x^2 + 10x = 39$'dur. (b) Kenarı $5$ olan bir köşe karesi eksiktir; onu ekleyin. Alan şimdi $39 + 25 = 64$ olur. (c) Tamamlanmış şekil kenarı $x + 5$ olan bir karedir, bu yüzden $x + 5 = 8$ ve $x = 3$.
:::

$x^2$ karesini çizin ve $10x$'i $5 \times x$ boyutlarında iki şeride bölün. Şeritlerden birini karenin sağ kenarına, birini üst kenarına yerleştirin (@fig:cs-opening). Şeklin alanı 39'dur. Büyük bir kare elde etmek için bir parça eksiktir: köşede, kenarı $5$ olan bir kare. Onu ekleyin. Şimdi şekil kenarı $x + 5$ olan bir karedir ve alanı $39 + 25 = 64$'tür. Böylece
$$ (x + 5)^2 = 64, $$
olur ve alanı 64 olan bir karenin kenarı 8'dir. Yani $x + 5 = 8$ ve $x = 3$. Kontrol edin: $3^2 + 10 \cdot 3 = 9 + 30 = 39$.

$x^2 + 10x$ ifadesinden $(x + 5)^2$ ifadesine geçen adım bu bölümün konusudur. Eksik köşeyi ekleriz ve $x^2$ ile $x$ içeren bir denklem, tek bir kare içeren bir denkleme dönüşür. Sonra Bölüm 2'deki yöntemler onu çözer. Resim ikinci bir cevabı da saklar. Cebirde $(x + 5)^2 = 64$ denklemi $x + 5 = -8$ için de sağlanır, bu yüzden $x = -13$ de bir çözümdür: $169 - 130 = 39$. Bir uzunluk negatif olamaz, bu yüzden resim bu çözümü göstermez.

::: note {for=teachers}
Bu bölüm, çarpanlarına ayırma ile genel formül arasındaki köprüdür. Kısım 1, $(x + h)^2 = k$ biçimindeki denklemleri Bölüm 2'deki karekökler ile çözer. Kısım 2, Harezmî'nin resmi ve iki satırlık bir ispatla $x^2 + bx$ ifadesini tam kareye tamamlar. Kısım 3, $a \ne 1$ olan baş katsayıyı ele alır ve $a(x - h)^2 + k$ biçiminin tek olduğunu ispatlar. Kısım 4, her biri denk bir denklem veren bir adım listesiyle her ikinci dereceden denklemi çözer. Kısım 5, Bölüm 9 ve 10'a bir ön bakış olarak, tam kareye tamamlanmış biçimden bir ikinci dereceden ifadenin en küçük değerini okur. Resim için karolar ve kâğıt kareler işe yarar. En sık görülen hata, köşeyi denklemin bir tarafına eklemek ve diğer tarafına eklememektir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $(x + h)^2 = k$ biçimindeki bir denklemi çözmek ve $k$'nin işaretinden denklemin iki, bir ya da hiç çözümünün olup olmadığını söylemek;
2. $x^2 + bx + c$ ifadesini, bir resimle ve cebirle, $b$ tek sayı olduğunda da tam kareye tamamlamak;
3. $ax^2 + bx + c$ ifadesini $a(x - h)^2 + k$ biçiminde yazmak ve $h$ ile $k$'nin tek olduğunu ispatlamak;
4. her ikinci dereceden denklemi tam kareye tamamlayarak çözmek ve her adımın neden aynı çözümleri koruduğunu açıklamak;
5. bir ikinci dereceden polinomun en küçük ya da en büyük değerini tam kareye tamamlanmış biçiminden bulmak.

## Başlamadan önce

Bölüm 2'den karekökü ve $x^2 = c$ denkleminin çözümlerini bilmeniz gerekir (@prop:surd-square-equation). Bölüm 4'ten $(a + b)^2 = a^2 + 2ab + b^2$ ve $(a - b)^2 = a^2 - 2ab + b^2$ özdeşliklerini bilmeniz gerekir. Bölüm 6'dan ikinci dereceden denklemleri, köklerini ve sıfır çarpım özelliğini bilmeniz gerekir. Önceki yıllardan kesirleri ve denk denklemlerin kurallarını bilmeniz gerekir.

---
title: Tam kareye tamamlama
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/02-cs-completing.md
source_hash: "16660157"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1, $(x + h)^2 = k$ denklemini çözdü. Çoğu denklem bu biçimde gelmez. $x^2 + 6x = 7$ denkleminde bir $x^2$ ve bir $x$ vardır, ama bir parantezin karesi yoktur. Şimdi böyle bir kare oluşturmayı öğreneceğiz.

## Eksik köşe

Kenarı $x$ olan bir kare karo ile $x \times 1$ boyutlarında altı şerit alın. Alanları $x^2 + 6x$ eder. Üç şeridi karenin sağ kenarına, üçünü de üst kenarına koyun (@fig:cs-tiles). Ortaya, kenarı $x + 3$ olan neredeyse bir kare çıkar. Yalnızca köşe eksiktir ve köşe, kenarı $3$ olan bir karedir.

::: figure fig:cs-tiles {fig=s15-cs-tiles width=0.8}
(a) $x^2 + 6x$ ifadesinin karoları: kenarı $x$ olan bir kare, sağda üç şerit ve üstte üç şerit. Kenarı $3$ olan köşe karesi boştur. (b) Dokuz birim kare köşeyi doldurur ve karolar kenarı $x + 3$ olan bir kare oluşturur. Demek ki $x^2 + 6x + 9 = (x + 3)^2$.
:::

Köşede dokuz birim kare olunca karolar, kenarı $x + 3$ olan bir kare oluşturur:
$$ x^2 + 6x + 9 = (x + 3)^2. $$
Yani $x^2 + 6x + 9$, Bölüm 5'teki gibi bir [[perfect-square-trinomial|tam kare üç terimlidir]]. Dokuz birim kare olmadan alan 9 eksiktir:
$$ x^2 + 6x = (x + 3)^2 - 9. $$
İhtiyacımız olan özdeşlik budur. $x^2 + 6x$ ifadesini, bir parantezin karesi eksi bir sayıya dönüştürür. 3 sayısı 6'nın yarısıdır ve $9 = 3^2$.

Genel bir $b$ katsayısı için $bx$ ifadesini $\frac{b}{2} \times x$ boyutlarında iki şeride bölün. Bir şeridi sağa, birini üste koyun. Eksik köşe, kenarı $\frac{b}{2}$ olan ve alanı $\left(\frac{b}{2}\right)^2$ olan bir karedir.

::: definition def:cs-complete (Tam kareye tamamlama)
**Tam kareye tamamlama**, $x^2 + bx$ ifadesini bir parantezin karesi eksi bir sayı olarak yazan adımdır:
$$ x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \left(\frac{b}{2}\right)^2. $$
Eklenen $\left(\frac{b}{2}\right)^2$ sayısı, $x$'in katsayısının yarısının karesidir.
:::

$x^2 + bx$ ifadesini, bir sabit terim varsa $x^2 + bx + c$ ifadesini *tam kareye tamamladığımızı* da söyleriz. Resim, uzunluklar pozitif olduğu için $b > 0$ ve $x > 0$ ister. Cebir bütün sayılar için geçerlidir ve şimdi bunu ispatlıyoruz.

::: theorem thm:cs-complete (Tam kareye tamamlama)
Bütün $b$ ve $x$ sayıları için
$$ x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4}. $$
Dolayısıyla bütün $b$, $c$ ve $x$ sayıları için
$$ x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 + c - \frac{b^2}{4}. $$ {#eq:cs-complete}
:::

::: proof
| Adım | Gerekçe |
|---|---|
| $\left(x + \frac{b}{2}\right)^2 = x^2 + 2 \cdot x \cdot \frac{b}{2} + \left(\frac{b}{2}\right)^2$ | toplamın karesi (@thm:sp-square-sum) |
| $= x^2 + bx + \frac{b^2}{4}$ | $2 \cdot \frac{b}{2} = b$ ve $\left(\frac{b}{2}\right)^2 = \frac{b^2}{4}$ |
| $\left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4} = x^2 + bx$ | iki taraftan $\frac{b^2}{4}$ çıkarılır |
| $x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 + c - \frac{b^2}{4}$ | iki tarafa $c$ eklenir |
:::

İspat iki satırdır ve negatif $b$ için de kesirler için de geçerlidir. Tamamlanmış bir kareyi kontrol etmek için açın: sonuç, başladığımız polinom olmalıdır.

::: example ex:cs-complete
(a) $x^2 + 8x$. 8'in yarısı 4'tür ve $4^2 = 16$. Demek ki $x^2 + 8x = (x + 4)^2 - 16$.

(b) $x^2 - 10x + 3$. $-10$'un yarısı $-5$'tir ve $(-5)^2 = 25$. Demek ki $x^2 - 10x + 3 = (x - 5)^2 - 25 + 3 = (x - 5)^2 - 22$.

(c) $x^2 + 5x$. 5'in yarısı $\frac{5}{2}$'dir ve $\left(\frac{5}{2}\right)^2 = \frac{25}{4}$. Demek ki $x^2 + 5x = \left(x + \frac{5}{2}\right)^2 - \frac{25}{4}$.

(d) $x^2 - x + 1$. $-1$'in yarısı $-\frac{1}{2}$'dir ve $\left(-\frac{1}{2}\right)^2 = \frac{1}{4}$. Demek ki $x^2 - x + 1 = \left(x - \frac{1}{2}\right)^2 + \frac{3}{4}$.

\(b) için kontrol: $(x - 5)^2 - 22 = x^2 - 10x + 25 - 22 = x^2 - 10x + 3$.
:::

$b$ tek sayı olduğunda şeritlerin genişliği $\frac{b}{2}$ olur ve bu bir tam sayı değildir. Resim değişmez (@fig:cs-odd). Köşe, kenarı $\frac{5}{2}$ ve alanı $\frac{25}{4} = 6\frac{1}{4}$ olan bir karedir ve onu altı birim kare ile bir birim karenin dörtte biri doldurur.

::: figure fig:cs-odd {fig=s15-cs-odd width=0.55}
$x^2 + 5x$ ifadesinde tam kareye tamamlama. $\frac{5}{2} \times x$ boyutlarındaki iki şerit, kenarı $x$ olan karenin iki yanına gider. Köşenin kenarı $\frac{5}{2}$, alanı $\frac{25}{4}$'tür, bu yüzden $x^2 + 5x + \frac{25}{4} = \left(x + \frac{5}{2}\right)^2$.
:::

## Harezmî'ye dönüş

Şimdi bölümün başındaki denklemi cebirle çözüyoruz. $x^2 + 10x = 39$ denkleminde 10'un yarısı 5'tir, bu yüzden iki tarafa $5^2 = 25$ ekleriz:
$$ x^2 + 10x + 25 = 39 + 25, \quad\text{yani}\quad (x + 5)^2 = 64. $$
@prop:cs-shifted-square ile $x + 5 = 8$ ya da $x + 5 = -8$ olur. Demek ki $x = 3$ ya da $x = -13$.

Harezmî yalnızca pozitif çözüm olan $x = 3$'ü verdi. Onun zamanında bir çözüm bir uzunluk ya da bir para miktarıydı ve negatif sayılar kabul edilmezdi. Kendi şekli bizimkinden biraz farklıdır [@oconnor1999a]. $10x$ ifadesini, genişliği $\frac{10}{4} = 2\frac{1}{2}$ ve uzunluğu $x$ olan dört şeride böldü ve karenin her kenarına bir şerit koydu (@fig:cs-four-strips). O zaman dört köşe eksiktir ve her birinin alanı $\left(2\frac{1}{2}\right)^2 = 6\frac{1}{4}$'tür, hepsi birlikte 25 eder. Tamamlanan karenin alanı $39 + 25 = 64$, kenarı 8'dir. Kenarı aynı zamanda $x + 2\frac{1}{2} + 2\frac{1}{2} = x + 5$'tir, dolayısıyla $x = 3$.

::: figure fig:cs-four-strips {fig=s15-cs-four-strips width=0.55}
Harezmî'nin $x^2 + 10x = 39$ için şekli. Karenin her kenarında $2\frac{1}{2} \times x$ boyutlarında bir şerit durur. Kenarı $2\frac{1}{2}$ olan dört köşe karesinin toplam alanı 25'tir. Büyük karenin alanı $39 + 25 = 64$, kenarı $x + 5 = 8$'dir.
:::

İki şekil de eklenen alan olarak aynı 25'i verir. İkisinde de eklenen alan, $x$'in katsayısının yarısının karesidir: kenarı $\frac{b}{4}$ olan dört köşenin alanı $4 \cdot \frac{b^2}{16} = \frac{b^2}{4}$ eder.

::: pitfall pit:cs-one-side
Bir denklemde tam kareye tamamlarken sayıyı iki tarafa da eklemeliyiz. $x^2 + 6x = 7$ denkleminden $(x + 3)^2 = 7$ adımı yanlıştır: sol taraf 9 büyüdü, bu yüzden sağ taraf da 9 büyümelidir. Doğru adım $(x + 3)^2 = 16$ olur ve bu $x = 1$ ya da $x = -7$ verir.
:::

::: pitfall pit:cs-half
Parantezdeki sayı $b$'nin yarısıdır, $b$ değil. $(x + 6)^2 = x^2 + 12x + 36$ karesi $x^2 + 12x$ ifadesini tamamlar, $x^2 + 6x$ ifadesini değil. Eklenen sayı da $\left(\frac{b}{2}\right)^2$'dir, $\frac{b}{2}$ ya da $b^2$ değil. Açarak yapılan bir kontrol iki hatayı da bulur.
:::

## Eksi işaretiyle tam kareye tamamlama

$b$ negatif olduğunda resim eklemek yerine keser. Kenarı $x$ olan kareyi, $x > 3$ olacak şekilde alın ve $x^2 - 6x + 9 = (x - 3)^2$ ifadesine bakın (@fig:cs-minus). Sağ kenardan genişliği 3 olan bir şerit ve üst kenardan genişliği 3 olan bir şerit kesin. Her şeridin alanı $3x$'tir. İki şerit, kenarı $3$ olan bir köşe karesinde çakışır, bu yüzden birlikte $3x + 3x - 9 = 6x - 9$ alanı kaplarlar. Geriye kenarı $x - 3$ olan bir kare kalır:
$$ (x - 3)^2 = x^2 - (6x - 9) = x^2 - 6x + 9. $$

::: figure fig:cs-minus {fig=s15-cs-minus width=0.55}
Genişliği 3 olan iki şeridin çıkarıldığı, kenarı $x$ olan kare. Şeritler, kenarı $3$ olan bir köşe karesinde çakışır ve bu kare iki kez çıkarılmış olur. Demek ki $(x - 3)^2 = x^2 - 6x + 9$: $+9$, iki kez çıkarılan kareyi geri koyar.
:::

@thm:cs-complete içindeki cebir bu durumu $b = -6$ ile kapsar: $x^2 - 6x = (x - 3)^2 - 9$. Sayılarla, $x = 10$ için sol tarafta $100 - 60 = 40$, sağ tarafta $49 - 9 = 40$ bulunur.

## Başka harflerle tam kareye tamamlama

$x$ harfinin özel bir rolü yoktur. Teorem her harf için geçerlidir, $x$ yerine bir ifade konsa da geçerlidir. Bunun iki kullanımı aşağıdadır.

::: example ex:cs-letters
(a) $t^2 - 3t = \left(t - \frac{3}{2}\right)^2 - \frac{9}{4}$.

(b) $x^2 + 4xy$. $y$'yi bir sayı gibi görün. O zaman $b = 4y$, yarısı $2y$'dir ve $x^2 + 4xy = (x + 2y)^2 - 4y^2$.

(c) $x^4 + 6x^2 + 5$. $u = x^2$ deyin. O zaman $u^2 + 6u + 5 = (u + 3)^2 - 4$, yani $x^4 + 6x^2 + 5 = \left(x^2 + 3\right)^2 - 4$.

(d) $4x^2 + 12x$. Burada $4x^2 = (2x)^2$ ve $12x = 6 \cdot (2x)$. $u = 2x$ deyin. O zaman $u^2 + 6u = (u + 3)^2 - 9$, yani $4x^2 + 12x = (2x + 3)^2 - 9$.
:::

(c)'de tamamlanan kare, $4 = 2^2$ olduğu için daha da çarpanlarına ayrılır: $\left(x^2 + 3\right)^2 - 2^2 = \left(x^2 + 1\right)\left(x^2 + 5\right)$. Tam kareye tamamlama bazen bir çarpanlara ayırmaya giden yoldur. @exr:cs-quartic, Bölüm 5'teki yöntemlerin çarpanlarına ayıramadığı bir polinom için bu yolu kullanır.

::: check chk:cs-completing
1. Tam kareye tamamlayın: (a) $x^2 + 12x$ (b) $x^2 - 4x + 7$ (c) $x^2 + 3x - 1$.
2. $x^2 - 14x$ ifadesine hangi sayı eklenirse tam kare olur? Kareyi yazın.
3. $x^2 + 8x = 20$ denklemini tam kareye tamamlayarak çözün.
4. Bir öğrenci $x^2 - 6x = (x - 6)^2 - 36$ yazıyor. Hatayı bir $x$ değeriyle bulun.
:::

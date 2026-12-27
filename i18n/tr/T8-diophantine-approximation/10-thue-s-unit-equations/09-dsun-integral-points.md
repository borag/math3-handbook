---
title: Eğriler üzerindeki tam noktalar
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/09-dsun-integral-points.md
source_hash: "870a74a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi $f(x, y) = 0$ düzlem eğrileri, koordinatları tam sayı olan sonsuz çoklukta nokta taşır? Siegel bunu 1929'da yanıtladı.

::: theorem thm:dsun-siegel (Siegel, ispatsız) {lean="none: Mathlib has neither the genus of a curve in this form nor the theorem"}
$C$, $f(x, y) = 0$ eğrisi olsun; burada $f \in \mathbb{Z}[x, y]$, $\mathbb{C}$ üzerinde indirgenemezdir. $C$'nin $\mathbb{Z}^2$ içinde sonsuz çoklukta noktası varsa $C$'nin rasyonel fonksiyonlarla bir parametrelenmesi ve pürüzsüz modeli üzerinde sonsuzda en çok iki noktası vardır.
:::

Bu teoreme **Siegel'in tam noktalar teoremi** (Siegel's theorem on integral points) denir [@siegel1929]. Başka bir deyişle, cinsi en az $1$ olan bir eğrinin sonlu sayıda tam noktası vardır; cinsi $0$ olan ve sonsuzda en az üç noktası bulunan bir eğri için de aynısı geçerlidir. $n \geq 3$ olan bir Thue denkleminin sonsuzda $n$ noktası vardır; bunlar @fig:dsun-cubic içindeki asimptotik doğrultulardır. Teorem etkin değildir.

$y^2 = f(x)$ eğrileri için birim denklemi doğrudan bir ispat verir. Sıfırları rasyonel olan bir kübik $f$ alıyoruz. T4, eliptik eğriler üzerindeki tam noktaları genel olarak ele alır.

::: proposition prop:dsun-hyperelliptic (Üç rasyonel sıfır) {lean="none: rests on the finiteness of the S-unit equation, which is not in Mathlib"}
$f \in \mathbb{Z}[x]$, üç farklı rasyonel sıfırı olan üçüncü dereceden bir polinom olsun. O zaman $y^2 = f(x)$ denkleminin $x, y$ tam sayılarında yalnızca sonlu sayıda çözümü vardır.
:::

::: proof
$f = a(x - r_1)(x - r_2)(x - r_3)$ olsun ve $X = ax$, $Y = ay$ ve $e_i = ar_i$ koyalım. O zaman $Y^2 = a^2f(x) = (X - e_1)(X - e_2)(X - e_3)$ olur. $e_i$'ler tam sayı katsayılı monik bir polinomun sıfırlarıdır, dolayısıyla tam sayıdır. $Y = 0$ olan en çok üç $X$ vardır. Bu yüzden $Y \neq 0$ olsun.

*Kareler.* $X - e_i = d_iz_i^2$ yazalım; burada $d_i$, $> 1$ olan hiçbir kare çarpanı bulunmayan ve işareti taşıyan bir tam sayıdır. Bir $p$ asalı, $i \neq j$ olmak üzere $X - e_i$ ve $X - e_j$ sayılarını bölüyorsa $e_i - e_j$ farkını da böler. $p$ farkların hiçbirini bölmüyorsa üç çarpandan en çok birini böler ve bunu çift bir üsle yapar, çünkü çarpım $Y^2$'dir. Demek ki $d_i$, $D = (e_1 - e_2)(e_1 - e_3)(e_2 - e_3)$ sayısını bölen farklı asalların bir çarpımının $\pm$ işaretli hâlidir. Sonlu sayıda $(d_1, d_2, d_3)$ üçlüsü vardır. Birini sabit tutalım.

*Birimler.* $L = \mathbb{Q}(\sqrt{d_1}, \sqrt{d_2}, \sqrt{d_3})$ olsun ve $S$, $\mathcal{O}_L$'nin $D$'yi bölen asallarının kümesi olsun. $w_i = \sqrt{d_i}\,z_i \in \mathcal{O}_L$ koyalım; böylece $w_i^2 = X - e_i$ olur. $i \neq j$ için $(w_i - w_j)(w_i + w_j) = e_j - e_i$ elde ederiz. Her iki çarpan da $\mathcal{O}_L$ içindedir ve $D$'yi böler, dolayısıyla bunlar $S$-birimdir. $(w_1 - w_2) + (w_2 - w_3) = w_1 - w_3$ ve $(w_1 + w_2) - (w_2 + w_3) = w_1 - w_3$ özdeşlikleri, $w_1 - w_3$ ile bölündüğünde, $L$'nin $S$-birimlerinde iki $u + v = 1$ denklemidir. @thm:dsun-s-unit gereğince $\frac{w_1 - w_2}{w_1 - w_3}$ ve $\frac{w_1 + w_2}{w_1 - w_3}$ ifadelerinin her ikisi de sonlu sayıda değer alır. Çarpımları olan $\frac{e_2 - e_1}{(w_1 - w_3)^2}$ için de aynısı geçerlidir; dolayısıyla $w_1 - w_3$, sonra $w_1 + w_3 = \frac{e_3 - e_1}{w_1 - w_3}$, sonra $w_1$ ve $X = w_1^2 + e_1$ için de geçerlidir.
:::

@thm:dsun-s-unit yerine Győry'nin sınırı kullanılırsa ispat etkin olur. Rasyonel olmayan sıfırlar için aynı ispat, sınıf grubunun sonluluğuyla birlikte, bu sıfırların ürettiği cisim üzerinde işler.

::: example ex:dsun-congruent (y² = x³ - x eğrisi)
Bu eğrinin tam noktaları $(0, 0)$, $(1, 0)$ ve $(-1, 0)$'dır. $x \leq -2$ için değer negatiftir. $x \geq 1$ için $x$ ve $x^2 - 1$ sayıları aralarında asaldır ve çarpımları bir karedir. Demek ki $x^2 - 1 = s^2$ olur; bu da $(x - s)(x + s) = 1$, $x = 1$ ve $s = 0$ verir.
:::

## Alt uzay teoremiyle tam noktalar

2002'de Corvaja ve Zannier, Siegel teoreminin hiçbir Jacobi varyetesi kullanmayan yeni bir ispatını verdi [@corvajazannier2002b]. İspatın ana durumu, sonsuzda en az üç noktası olan bir eğridir. $C$ üzerinde, kutupları sonsuzda ve mertebesi en çok $N$ olan fonksiyonları alın. Bir taban, tam noktalarda paydaları sınırlı değerler alır. Sonsuzdaki bir $P$ noktasının yakınında, $P$'de gittikçe daha yüksek mertebeden sıfır olan fonksiyonlardan oluşan başka bir taban seçeriz. Bu, ilk tabana göre, çarpımı küçük olan doğrusal formlar verir. Alt uzay teoremi (@thm:dsub-p-adic) tam noktaları, her birinde sonlu sayıda nokta bulunan sonlu sayıda hiperdüzlem kesitine yerleştirir. Cinsi en az $1$ olan ve sonsuzda daha az noktası bulunan bir eğrinin yerine önce dallanmamış bir örtüsü konur.

::: check chk:dsun-integral-points
1. @prop:dsun-hyperelliptic önermesinin $y^2 = x^3 - x$ için ispatında hangi $d_i$'ler mümkündür?
2. $x^3 - 2y^3 = 1$ eğrisinin sonsuzda hangi noktaları vardır ve @thm:dsun-siegel ne söyler?
3. @prop:dsun-hyperelliptic önermesinin ispatı neden iki değil de üç sıfır gerektirir?
:::

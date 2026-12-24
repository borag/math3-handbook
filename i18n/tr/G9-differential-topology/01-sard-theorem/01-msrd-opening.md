---
title: Bir fonksiyon türevi sıfırken yükselebilir mi?
source: content/G9-differential-topology/01-sard-theorem/01-msrd-opening.md
source_hash: "856ffbc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \colon M \to N$, pürüzsüz manifoldlar arasında $C^1$ sınıfından bir dönüşüm olsun. G4'teki gibi, $df_p$ diferansiyeli örten değilse $p \in M$ noktasına kritik denir ve bir kritik noktanın görüntüsü bir [[critical-value-smooth-map|kritik değer]]dir (@def:sie-critical-point, @def:sie-regular-value). Gerçek değerli bir fonksiyon için kritik olmak $df_p = 0$ demektir.

## Bir değişken

::: example ex:msrd-circle (Kritik noktalardan oluşan bir çember)
$f(x, y) = (x^2 + y^2 - 1)^2$ olsun. O hâlde $df = 4(x^2 + y^2 - 1)(x \, dx + y \, dy)$ olur. Kritik noktalar, orijin ve birim çemberin bütün noktalarıdır. Yalnızca iki kritik değer vardır: orijinde $f = 1$ ve çember üzerinde $f = 0$.
:::

Demek ki noktaları değil, değerleri saymalıyız. $C^1$ sınıfından bir $f \colon [a, b] \to \mathbb{R}$ fonksiyonu alalım ve $\varepsilon > 0$ olsun. Türev düzgün süreklidir. Bu yüzden öyle bir $\delta > 0$ vardır ki uzunluğu en çok $\delta$ olan ve bir kritik nokta içeren her aralıkta $|f'| \leq \varepsilon$ olur. $[a, b]$ aralığını, uzunluğu $(b - a)/s \leq \delta$ olan $s$ aralığa bölelim. Kritik nokta içeren bir aralığın görüntüsünün uzunluğu en çok $\varepsilon(b - a)/s$ olur. Dolayısıyla bu görüntülerin toplam uzunluğu en çok şudur:
$$ s \cdot \varepsilon \, \frac{b - a}{s} = \varepsilon(b - a) . $$ {#eq:msrd-line}
Demek ki kritik değerlerin kümesi sıfır ölçülüdür. Kritik değerler sayılabilir olmak zorunda değildir.

::: example ex:msrd-uncountable (Sayılamaz çoklukta kritik değer)
$K$, ortadaki üçte birlerin çıkarılmasıyla elde edilen Cantor kümesi olsun. @prop:pou-zero-set gereğince öyle bir pürüzsüz $w \colon \mathbb{R} \to [0, 1]$ fonksiyonu vardır ki bu fonksiyonun $0$ olduğu noktalar tam olarak $K$'nin noktalarıdır. $W(x) = \int_0^x w(t) \, dt$ olsun. Pürüzsüz $W$ fonksiyonunun kritik noktaları $K$'nin noktalarıdır. $x < y$ ise $(x, y)$ aralığı $K$'nin dışında bir nokta içerir, çünkü $K$ hiçbir aralık içermez. Bu yüzden $w$ bir alt aralıkta pozitiftir ve $W(x) < W(y)$ olur. Dolayısıyla $W$ birebirdir ve kritik değerleri sayılamaz çokluktadır (@thm:cpt-cantor-set).
:::

## İki değişken

Aynı sayımı birim kare üzerinde $C^1$ sınıfından bir fonksiyon için, kenarı $1/s$ olan $s^2$ kareyle deneyelim. $s$ büyükse, kritik nokta içeren bir karenin görüntüsünün uzunluğu en çok $\varepsilon\sqrt{2}/s$ olur. Bütün kareler üzerinden toplam $\varepsilon\sqrt{2} \, s$ olur ve $s$ sonsuza gider.

İki türevle sayım daha iyi olur. $f$, $C^2$ sınıfından olsun ve $df_p = 0$ olsun. Taylor formülü (@thm:taylor-higher-order-rn) gereğince öyle bir $c$ sabiti vardır ki $|f(q) - f(p)| \leq c|q - p|^2$ eşitsizliği $p$ yakınında sağlanır. Bu yüzden kritik nokta içeren bir karenin görüntüsünün uzunluğu en çok $4c/s^2$, toplam da en çok $4c$ olur. Bu hâlâ sıfır değildir. Ama bize yalnızca kritik noktalardaki değerler gerekir. $q = p + v$ de kritik olsun. $f$'nin birinci türevleri $p$'de ve $q$'da $0$'dır. İkinci türevlerin $D^2f(p)$ matrisiyle, $\nabla f$ ve $f$ için Taylor formülü şunu verir:
$$ 0 = \nabla f(q) = D^2f(p)v + o(|v|) , \qquad f(q) - f(p) = \tfrac12 v \cdot D^2f(p)v + o(|v|^2) = o(|v|^2) . $$
Hata terimleri birim kare üzerinde düzgündür, çünkü ikinci türevler düzgün süreklidir. Bu yüzden $s$ büyükse, küçük karelerden birindeki kritik noktaların değerleri, uzunluğu $\varepsilon/s^2$ olan bir aralıkta bulunur. Toplam en çok $\varepsilon$ olur ve düzlem üzerinde $C^2$ sınıfından bir fonksiyonun kritik değerlerinin kümesi sıfır ölçülüdür.

## Üç değişken

Zorluk üçüncü mertebeyle başlar. Uzayda $s^3$ küp vardır ve şunun sağlanmasını isteriz:
$$ |f(q) - f(p)| \leq \varepsilon |q - p|^3 \qquad \text{birbirine yakın kritik noktalar } p \text{ ve } q \text{ için.} $$ {#eq:msrd-wish}
Ama üç türev bu kestirimi vermez.

::: example ex:msrd-third-order (Kritik nokta çiftleri)
$b(y) = y^8\bigl(2 + \sin\frac1y\bigr)$ ve $b(0) = 0$ olsun. Bu fonksiyon $C^3$ sınıfındandır, $f(x, y, z) = x^3 - 3b(y)x$ de öyledir. $b'(y) = y^6\bigl(8y(2 + \sin\frac1y) - \cos\frac1y\bigr)$ olur. $y \to 0$ iken parantezin işareti sonsuz kez değişir, bu yüzden $y_n > 0$ ve $b'(y_n) = 0$ olan $y_n \to 0$ noktaları vardır. $a_n = \sqrt{b(y_n)}$ olsun. O hâlde $(a_n, y_n, 0)$ ve $(-a_n, y_n, 0)$ noktaları kritiktir ve değerleri $-2a_n^3$ ve $2a_n^3$ olur. Uzaklık $2a_n$'dir ve değerler arasındaki fark $4a_n^3 = \frac12(2a_n)^3$ olur. Demek ki @eq:msrd-wish eşitsizliği, orijin yakınında $\varepsilon < \frac12$ için yanlıştır.
:::

Bu yüzden üç ya da daha fazla değişken için kritik noktaları bir küme olarak bütün hâlinde ele alamayız. @sec:msrd-flat kısmı böyle bir kümeyi sayılabilir çoklukta parçaya böler ve her parça boyunca gereken kestirimi elde ederiz.

Genel olarak, $\mathbb{R}^m$'den $\mathbb{R}^n$'ye bir dönüşüm için kenarı $1/s$ olan $s^m$ küp vardır. Kötü küplerin görüntülerinin çapı $s^{-k}$ dolayındaysa, hacimleri $s^{-kn}$ dolayındadır. $kn \geq m$ ise toplam sınırlı kalır. Bir fonksiyon için, yani $n = 1$ iken, $m$ türev gerekmesini bekleriz.

## Bu bölüm G4'e ne ekler

Sard teoremi (@thm:pou-sard), pürüzsüz bir dönüşümün kritik değerlerinin kümesinin sıfır ölçülü olduğunu söyler. Teoremin G4'teki ispatı her koordinat değişiminde bir türev harcar, bu yüzden teoremin gerektirdiğinden daha çok türev gerektirir. Bu bölümde $m \geq n$ ise $k \geq m - n + 1$ türev, $m < n$ ise bir türev yeterlidir (@thm:msrd-morse-sard). @sec:msrd-sharp kısmı, bundan bir eksik sayıda türevin yeterli olmadığını gösterir.

::: check chk:msrd-opening
1. $f(x, y) = x^2(y - 1)$ fonksiyonunun kritik noktalarını ve kritik değerlerini bulun.
2. Cantor fonksiyonu (N3, Bölüm 12) $K$'nin her boşluğunda sabittir ve $K$'yi $[0, 1]$ üzerine örten olarak resmeder. Bu neden @eq:msrd-line sayımıyla çelişmez?
3. $f \colon \mathbb{R}^2 \to \mathbb{R}$, $C^1$ sınıfından ve sonlu sayıda kritik değeri olan bir fonksiyon olsun. Kritik noktaları boş olmayan bir açık küme oluşturabilir mi?
:::

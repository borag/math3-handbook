---
title: Küçük kümeler üzerinde sayma
source: content/D7-extremal-combinatorics/10-flag-algebras/01-flga-opening.md
source_hash: "7235e059"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç köşeden bir ispat

$G$, $n \ge 3$ köşeli bir çizge olsun. $i = 0, 1, 2, 3$ için $d_i$, $G$'nin rastgele üç köşesinin tam $i$ ayrıt germesi olasılığı olsun. Üç farklı köşeden oluşan bir küme seçeriz ve bütün kümeler eşit olasılıklıdır. Bu yüzden $d_0 + d_1 + d_2 + d_3 = 1$ olur.

$\rho$, $G$'nin *ayrıt yoğunluğu*, yani ayrıt sayısının $\binom n2$'ye bölümü olsun. Bu, rastgele bir ikilinin ayrıt olması olasılığıdır. Rastgele bir ikiliyi iki adımda seçebiliriz: önce rastgele üç köşe, sonra bu üçünden ikisi. Bu yüzden $\rho$, örneklemdeki ayrıt yoğunluğunun ortalamasıdır:

$$ \rho = \frac{d_1 + 2 d_2 + 3 d_3}{3} . $$ {#eq:flga-edge-density}

Bu bağıntılar doğrusaldır. Mantel teoremini ispatlayamazlar, çünkü $d_2 = 1$ ve $d_0 = d_1 = d_3 = 0$ değerleri $\rho = \frac23$ ile her ikisini de sağlar. Örneklemlerin neden hepsinin birden iki ayrıtlı bir yol olamayacağını gösteren bir gerekçeye ihtiyacımız var.

Bu gerekçe köşelerde bulunur. Rastgele bir $v$ köşesi, sonra da diğer köşelerden rastgele bir ikili seçin. İkisinin de $v$'nin komşusu olması olasılığı şudur:

$$ \frac1n \sum_v \frac{\binom{d(v)}{2}}{\binom{n-1}{2}} = \frac{d_2}{3} + d_3 . $$ {#eq:flga-two-neighbors}

Nedeni şudur. Köşe ve ikili birlikte, biri işaretlenmiş rastgele üç köşe oluşturur. Üç köşe iki ayrıt geriyorsa işaretli köşe ortadaki köşe olmalıdır ve bunun olasılığı $\frac13$'tür. Bir üçgen geriyorlarsa her işaret uygundur. 0 ya da 1 ayrıt varsa hiçbir işaret uygun değildir.

Şimdi $x_v = \frac{d(v)}{n-1}$ koyalım. $x_v$'lerin ortalaması $\rho$'dur, çünkü derecelerin toplamı ayrıt sayısının iki katıdır. $\binom{d(v)}{2} / \binom{n-1}{2}$ kesri neredeyse $x_v^2$'dir. İki farklı komşu seçilir ve bu, kesri biraz küçültür:

$$ x_v^2 - \frac{\binom{d(v)}{2}}{\binom{n-1}{2}} = \frac{x_v (1 - x_v)}{n - 2} \le \frac{1}{4(n-2)} . $$ {#eq:flga-small-error}

Karelerin ortalaması en az ortalamanın karesi kadardır, çünkü $(x_v - \rho)^2$'nin ortalaması negatif değildir. Bu yüzden @eq:flga-two-neighbors eşitliğinden şu elde edilir:

$$ \frac{d_2}{3} + d_3 \ge \rho^2 - \frac{1}{4(n-2)} . $$ {#eq:flga-first-square}

Eksik olan bağıntı budur. $G$'de üçgen yoksa $d_3 = 0$ olur ve @eq:flga-edge-density eşitliği $\rho \ge \frac23 d_2 \ge 2 \rho^2 - \frac{1}{2(n-2)}$ verir. Büyük $n$ için son terim istediğimiz kadar küçüktür ve limitte $\rho \le \frac12$ elde ederiz. Bu, @thm:tur-mantel ile verilen sınırın kesin biçimi olmayan hâlidir.

::: example ex:flga-cube (Küpün çizgesi)
$G$, 8 köşesi ve 12 ayrıtı olan küp çizgesi olsun. Her köşenin 3 komşusu vardır ve hiç üçgen yoktur. Üç köşeli $\binom83 = 56$ küme vardır. İki ayrıtlı bir kümede bir orta köşe ve onun iki komşusu bulunur, bu yüzden bunlardan $8 \cdot 3 = 24$ tane vardır. Bir ayrıt ve başka bir köşeden oluşan $12 \cdot 6 = 72$ ikili vardır. Bunlar iki ayrıtlı her kümeyi iki kez sayar, bu yüzden $72 - 2 \cdot 24 = 24$ kümede tek bir ayrıt vardır. Diğer 8 kümede ayrıt yoktur. Demek ki $d_0 = \frac17$, $d_1 = d_2 = \frac37$ ve $d_3 = 0$ olur.

@eq:flga-edge-density formülü $\frac13 (\frac37 + \frac67) = \frac37$ verir ve bu $12/28$'dir. @eq:flga-first-square eşitsizliğinde sol taraf $\frac17 \approx 0.143$, sağ taraf $\frac{9}{49} - \frac{1}{24} \approx 0.142$'dir. Hata terimi burada önemlidir, çünkü $\frac{9}{49} > \frac17$.
:::

## Başka bir soru için aynı adımlar

$G$'nin ayrıtlarını kırmızıya, eksik ayrıtları maviye boyayın. Tek renkli üçgenlerin sayısı ne kadar az olabilir? Üç köşe, $G$'nin 0 ya da 3 ayrıtını gerdiğinde tek renkli bir üçgen oluşturur, bu yüzden $d_0 + d_3$ için bir alt sınır istiyoruz.

Yine bir köşeyi işaretleriz. 1 ya da 2 ayrıtlı üç köşede, bir ayrıt ile bir eksik ayrıtın buluştuğu tam iki işaret vardır. Bu yüzden $\frac23 (d_1 + d_2)$, rastgele bir $v$ köşesindeki rastgele bir ikilinin bir komşudan ve komşu olmayan bir köşeden oluşması olasılığıdır. Limitte bu, $2 x_v (1 - x_v)$'nin ortalamasıdır ve her gerçek $x$ için $2 x (1 - x) \le \frac12$ olur. $\frac1n$ mertebesinden bir hata farkıyla $d_1 + d_2 \le \frac34$ elde ederiz. Bu yüzden limitte $d_0 + d_3 \ge \frac14$ olur. Bu, Goodman teoremidir ve her $n$ için kesin biçimi @sec:flga-averaging kısmında gelir.

İki ispatın adımları aynıdır.

1. Bilinmeyen sayılar, $m$ köşeli bütün çizgelerin yoğunluklarıdır; burada $m = 3$. İstediğimiz nicelik bunların doğrusal bir fonksiyonudur.
2. İşaretli bir köşe ve bir kare, $\frac1n$ mertebesinden bir hata farkıyla, yoğunluklara göre doğrusal olan bir eşitsizlik verir. Goodman için kare $(1 - 2x)^2 \ge 0$ eşitsizliğindedir ve bu, $2x(1-x) \le \frac12$ ile aynı şeyi söyler.
3. Eşitsizliklerin bir bileşimi sınırı verir.

Fikir gerektiren adım, işaretlerin ve karelerin seçimidir. $m = 3$ için bunu tahmin edebiliriz. $m = 5$ için 34 çizge ve birçok kare vardır ve doğru bileşimi görmek zordur. Ama bütün bağıntılar doğrusaldır ve kareler katsayılarla verilir. Bu yüzden bir bilgisayar onları arayabilir.

::: pitfall pit:flga-limit-only (Yöntem ne verir)
Yöntem, $n$ sonsuza giderken yoğunluklar için sınırlar verir. $\frac1n$ mertebesinden hatası kesin sayıları gizler. @eq:flga-first-square eşitsizliğini alın. Bu eşitsizlik, @thm:tur-mantel ile verilen $\lfloor n^2/4 \rfloor$ sınırını vermez. Ek bir adım hatayı ortadan kaldırabilir ve @sec:flga-pentagons kısmında bunu bir şişirme yapar. Böyle bir adım her zaman mümkün değildir.
:::

::: check chk:flga-opening
1. $K_{3,3}$ için $d_0, \dots, d_3$ değerlerini hesaplayın ve @eq:flga-edge-density eşitliğini test edin.
2. $d_2 = 1$, $d_0 = d_1 = d_3 = 0$ vektörü büyük $n$ için @eq:flga-first-square eşitsizliğini neden bozar?
3. Hangi çizgeler için $(x_v - \rho)^2$'lerin ortalaması 0'a eşittir?
:::

---
title: Ağırlıklar ve karmaşık boyamalar
source: content/D11-olympiad-combinatorics/08-colouring-tiling/04-tile-weights.md
source_hash: "c9fc959a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$k$ renkli bir boyama her rengin hücrelerini sayar ve bir karo bu sayıların bazılarına bir ekler. Bir ağırlık aynı işi tek bir sayıyla yapar. Her $c$ hücresine bir $w(c)$ sayısı verin ve bir hücre kümesinin ağırlığı, hücrelerinin sayılarının toplamı olsun.

::: proposition prop:tile-weights (Ağırlıklar)
$w$, hücreler üzerinde öyle bir ağırlık olsun ki izin verilen şekillerdeki her karonun her yerdeki ağırlığı 0 olsun. O zaman bu şekillerle döşenebilen her tahtanın ağırlığı 0'dır.
:::

::: proof
Bir döşemenin karoları ayrıktır ve tahtayı örter. Bu yüzden tahtanın ağırlığı karolarının ağırlıklarının toplamıdır ve bunların her biri 0'dır.
:::

::: lean prop:tile-weights
:::

Satranç tahtası boyaması $w(x, y) = (-1)^{x + y}$ ağırlığıdır. Bu ağırlık koyu hücrelerde $+1$, açık hücrelerde $-1$'dir. Bir dominonun ağırlığı $1 - 1 = 0$'dır ve @prop:tile-balance, bu ağırlık için @prop:tile-weights önermesidir. Ağırlıklar herhangi bir değer, karmaşık değerler de alabilir ve doğru seçim bir ispatı kısaltabilir.

## Çubuklar için karmaşık bir boyama

$k \ge 2$ olsun ve $\omega = \cos(2\pi/k) + i \sin(2\pi/k)$ olsun. Bu, $\omega^k = 1$ ve $0 < j < k$ için $\omega^j \ne 1$ olan bir birim köktür. $(x, y)$ hücresine $\omega^{x + y}$ ağırlığını verin. Bu, @sec:tile-more-colours içindeki $(x + y) \bmod k$ boyamasıdır ve $j$ rengi yerine $\omega^j$ sayısı konmuştur.

$(x, y)$ hücresinden başlayan, bir satırda yan yana $k$ hücrelik bir çubuğun ağırlığı şudur:
$$ \omega^{x + y} \left( 1 + \omega + \omega^2 + \dots + \omega^{k-1} \right) = \omega^{x + y} \, \frac{\omega^k - 1}{\omega - 1} = 0, $$
ve bir sütundaki çubuğun ağırlığı da aynıdır. $a \times b$ tahtasının ağırlığı şudur:
$$ \sum_{y=0}^{a-1} \sum_{x=0}^{b-1} \omega^{x} \omega^{y} = \left( \sum_{x=0}^{b-1} \omega^x \right) \left( \sum_{y=0}^{a-1} \omega^y \right) = \frac{(\omega^b - 1)(\omega^a - 1)}{(\omega - 1)^2}. $$ {#eq:tile-board-weight}
Bu ağırlık ancak ve ancak $\omega^a = 1$ ya da $\omega^b = 1$ ise, yani $k$, $a$'yı ya da $b$'yi bölüyorsa 0'dır. @prop:tile-weights önermesiyle birlikte bu, @thm:tile-bars teoreminin zor yarısını üç satırda yeniden ispatlar. Tahtanın ağırlığı, satırlar üzerindeki bir toplamla sütunlar üzerindeki bir toplamın çarpımıdır, yani bütün hesap iki geometrik toplamdan ibarettir. Renkleri sayarak yapılan ispatta birbirinden farklı iki renk bulmak gerekiyordu. Karmaşık ağırlık bu aramayı gereksiz kılar.

## Bir kenarı tam sayı olan dikdörtgenler

Sıradaki teorem ızgaranın dışına çıkar. Karolar artık düzlemde kenarları eksenlere paralel, boyutları herhangi gerçek sayılar olan dikdörtgenlerdir. Bir kenarın uzunluğu bir tam sayı ise o kenara tam sayı uzunluklu kenar denir.

::: theorem thm:tile-integer-side (Tam sayı kenar teoremi)
Bir dikdörtgen, her birinin en az bir kenarı tam sayı uzunluklu olan sonlu sayıda dikdörtgene bölünürse, bu dikdörtgenin tam sayı uzunluklu bir kenarı vardır.
:::

S. Wagon 1987'de bu teoremin on dört ispatını derledi [@wagon1987]. Aşağıdaki ispat, satranç tahtasının ızgarasının yerine yarım birimlik bir ızgara koyar.

::: proof
Düzlemi kenarı $\tfrac12$ olan karelerle boyayın, @fig:tile-integer-side içindeki solda olduğu gibi: $[\tfrac i2, \tfrac{i+1}{2}] \times [\tfrac j2, \tfrac{j+1}{2}]$ karesi, $i + j$ çift olduğunda koyu, $i + j$ tek olduğunda açıktır. Kenarları eksenlere paralel bir $R$ dikdörtgeni için $D(R)$, koyu kısmının alanından açık kısmının alanını çıkarmakla bulunan sayı olsun.

$\lfloor 2x \rfloor$ çift olduğunda $g(x) = 1$, tek olduğunda $g(x) = -1$ olsun. Yani $g$, her $[j, j + 1)$ birim aralığının ilk yarısında $+1$, ikinci yarısında $-1$'dir. Bir $(x, y)$ noktası ancak ve ancak $g(x) g(y) = 1$ ise koyudur. Bir $I$ aralığı için $G(I)$, $I$'nın $g = 1$ olan kısmının uzunluğundan $g = -1$ olan kısmının uzunluğunu çıkarmakla bulunan sayı olsun. $x = \tfrac i2$ ve $y = \tfrac j2$ doğruları $R = I \times J$ dikdörtgenini, her biri boyamanın tek bir karesinin içinde kalan küçük $I_s \times J_t$ dikdörtgenlerine böler. Her birinin işareti $g(I_s) g(J_t)$'dir ($g$ içeride herhangi bir yerde hesaplanır) ve alanı $\lvert I_s \rvert \lvert J_t \rvert$'dir. Böylece şu eşitlik elde edilir:
$$ D(I \times J) = \sum_{s, t} g(I_s) \lvert I_s \rvert \, g(J_t) \lvert J_t \rvert = G(I) \, G(J). $$

Tam sayı uzunluklu bir aralık, uzunluğu 1 olan aralıkların, belki bir noktadan kesilmiş bir birleşimidir. $g$ fonksiyonunun periyodu 1'dir. $u$ tam sayı olmadığında $[u, u + 1)$ aralığını içindeki tam sayıdan kesin ve sol parçayı 1 kaydırın. İki parça, bir tam sayıdan başlayan uzunluğu 1 olan bir aralık oluşturur. Böylece $G([u, u + 1)) = \tfrac12 - \tfrac12 = 0$ olur. Dolayısıyla $I$ tam sayı uzunluklu olduğunda $G(I) = 0$'dır ve bir kenarı tam sayı olan her $R$ dikdörtgeni için $D(R) = 0$ olur. Karolar büyük dikdörtgeni örter ve yalnızca alanı olmayan kenarları boyunca çakışır. Bu yüzden büyük dikdörtgenin $D$ değeri, karoların $D$ değerlerinin toplamıdır ve bu toplam 0'dır.

Büyük dikdörtgeni sol alt köşesi orijin olacak biçimde kaydırın: $R = [0, A] \times [0, B]$. Kaydırma her karoyu aynı boyutta bir karoya götürür, bu yüzden kaydırılmış dikdörtgen için de $D(R) = 0$ olur. $A = m + \alpha$ yazın; burada $m$ bir tam sayıdır ve $0 \le \alpha < 1$'dir. O zaman $G([0, A]) = G([0, m]) + G([m, m + \alpha]) = h(\alpha)$ olur. Burada $\alpha \le \tfrac12$ için $h(\alpha) = \alpha$ ve $\alpha \ge \tfrac12$ için $h(\alpha) = 1 - \alpha$'dır. $0 < \alpha < 1$ için $h(\alpha)$ değeri pozitiftir. Aynı biçimde $B = n + \beta$ ile $0 = D(R) = h(\alpha) h(\beta)$ olur. Yani $\alpha = 0$ ya da $\beta = 0$'dır ve $A$ ya da $B$ bir tam sayıdır.
:::

::: figure fig:tile-integer-side {fig=d11-tile-integer-side}
Yarım birimlik dama tahtası. Solda: her birinin tam sayı uzunluklu bir kenarı olan altı dikdörtgene bölünmüş $3.5 \times 3$ dikdörtgeni; bu yüzden her biri açık alan kadar koyu alan örter. Sağda: $[0, 1.75] \times [0, 1.25]$ dikdörtgeni. Genişliği 1 olan şerit ile yüksekliği 1 olan şerit dengelidir. $0.75 \times 0.25$ boyutlu köşede $\tfrac18$ koyu, $\tfrac1{16}$ açık alan vardır, yani $D = h(0.75) h(0.25) = \tfrac1{16}$.
:::

İspat, renklerin sayı yerine alanlarla ölçüldüğü bir boyama argümanıdır. Orijinin seçimi önemlidir. Tam sayı kenarı olmayan bir dikdörtgen başka bir yerde yine de $D = 0$ olabilir, bu yüzden ispat önce büyük dikdörtgeni boyamanın bir köşesine kaydırır. $e^{2\pi i (x + y)}$ fonksiyonunun bir dikdörtgen üzerindeki integrali ikinci bir ispat verir. Bu, yukarıdaki karmaşık ağırlığın sürekli hâlidir (@exr:tile-integer-side-complex).

::: check chk:tile-weights
1. @eq:tile-board-weight ağırlığını $k = 4$, $a = 6$ ve $b = 6$ için hesaplayın. 0 mı?
2. $D([0, 0.3] \times [0, 0.8])$ ve $D([0.25, 1.25] \times [0, 0.4])$ değerlerini bulun.
3. @thm:tile-integer-side ispatı, büyük dikdörtgenin köşesi orijinde olacak biçimde bütün döşemeyi kaydırır. Kaydırılmış her karonun $D$ değeri neden hâlâ 0'dır?
:::

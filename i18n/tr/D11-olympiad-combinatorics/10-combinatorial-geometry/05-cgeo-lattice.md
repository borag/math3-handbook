---
title: Kafes noktaları
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/05-cgeo-lattice.md
source_hash: "8d52f123"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kafes noktası, koordinatları tam sayı olan bir düzlem noktasıdır. Kafes çokgeni, köşeleri kafes noktası olan bir çokgendir. Bir kafes çokgeni için içindeki kafes noktalarının sayısına $I$, sınırındaki kafes noktalarının sayısına $B$ deriz. Köşeler $B$ içinde sayılır, kenarların içindeki kafes noktaları da öyle.

## Bir doğru parçasındaki noktalar

::: lemma lem:cgeo-segment (Bir doğru parçasındaki kafes noktaları)
$P$ ve $Q$ kafes noktaları olsun, $Q - P = (a, b) \ne (0, 0)$ olsun ve $d = \gcd(a, b)$ olsun. O zaman $PQ$ doğru parçası tam olarak $d + 1$ kafes noktası içerir ve bu noktalar onu $d$ eşit parçaya böler.
:::

::: proof
$P$'yi orijine taşıyın. $a = d a'$ ve $b = d b'$ yazın, böylece $\gcd(a', b') = 1$ olur. $k = 0, 1, \dots, d$ için $k (a', b')$ olan $d + 1$ nokta, doğru parçası üzerinde eşit aralıklı kafes noktalarıdır. Tersine, $0 \le t \le 1$ olmak üzere $t (a, b)$ bir kafes noktası olsun, yani $ta$ ve $tb$ tam sayı olsun. [[greatest-common-divisor|Bézout özdeşliği]] ile $u a' + v b' = 1$ olacak şekilde $u$, $v$ tam sayıları vardır. O zaman $td = u (t a) + v (t b)$ bir tam sayıdır, dolayısıyla $0 \le k \le d$ olan bir $k$ tam sayısı için $t = k/d$ olur.
:::

Demek ki bir kafes çokgeninin sınırındaki kafes noktaları kenarlardan gelir: vektörü $(a, b)$ olan bir kenar $\gcd(a, b)$ nokta ekler. Bunlar kenarın uzak ucu ile kenarın içindeki noktalardır.

## Pick teoremi

::: theorem thm:cgeo-pick (Pick teoremi)
Her kafes çokgeninin alanı şudur:

$$
I + \frac{B}{2} - 1.
$$ {#eq:cgeo-pick}
:::

@fig:cgeo-pick formülü 9 köşeli bir çokgen üzerinde ve ispatın üçgenler için adımını gösteriyor. Teorem 1899'da ortaya çıktı [@pick1899]. İspat, bir çokgeni ikiye böldüğümüzde alanın ve formülün aynı biçimde değiştiğini gösterir, sonra ikisini küçük parçalar üzerinde kontrol eder.

::: figure fig:cgeo-pick {fig=d11-cgeo-pick}
Solda: 9 köşeli bir kafes çokgeni. İçinde dolu noktalarla gösterilen $I = 19$ kafes noktası, sınırında boş noktalarla gösterilen $B = 16$ kafes noktası vardır ve alanı $19 + 8 - 1 = 26$'dır. Sağda: köşeleri $(0, 0)$, $(5, 2)$ ve $(2, 4)$ olan üçgen, $5 \times 4$ dikdörtgenden boyalı üç dik üçgen çıkarılarak elde edilir. Alanı $20 - 5 - 4 - 3 = 8 = 7 + 2 - 1$'dir.
:::

::: proof
Bir kafes çokgeni $P$ için $f(P) = I + B/2 - 1$ yazın. İspat dört adımdan oluşur.

*Adım 1: $f$ toplanır.* $P$'nin sınırındaki iki kafes noktası arasındaki bir doğru parçası $P$'yi $P_1$ ve $P_2$ kafes çokgenlerine bölsün ve bu doğru parçası $k$ kafes noktası içersin. İki ucu $P$'nin sınırında, diğer $k - 2$ kafes noktası ise $P$'nin içinde ama $P_1$ ile $P_2$'nin sınırlarındadır. Böylece

$$
I = I_1 + I_2 + (k - 2), \qquad B = B_1 + B_2 - 2k + 2,
$$

olur, çünkü doğru parçasının $k$ noktası hem $B_1$ hem $B_2$ içinde sayılır ve $B$'ye yalnızca iki uç aittir. O zaman $f(P) = I_1 + I_2 + \frac{B_1 + B_2}{2} - 2 = f(P_1) + f(P_2)$ olur. Alan da aynı biçimde toplanır. Dolayısıyla $P$, $P_1$, $P_2$ çokgenlerinden ikisi Pick formülünü sağlıyorsa üçüncüsü de sağlar.

*Adım 2: dikdörtgenler.* $R$, kenarları kafes doğruları üzerinde bulunan ve kenar uzunlukları $a$ ve $b$ olan bir dikdörtgen olsun. O zaman $I = (a - 1)(b - 1)$ ve $B = 2a + 2b$ olur, dolayısıyla $f(R) = ab$ bulunur. Bu da alandır.

*Adım 3: üçgenler.* $R$ dikdörtgeninin bir köşegeni onu dik kenarları $a$ ve $b$ olan iki dik üçgene böler. $R$'nin merkezi etrafındaki yarım dönüş kafesi kendisine götürür ve iki üçgeni birbiriyle değiştirir, bu yüzden ikisinin $f$ değeri aynıdır. Adım 1 ile her birinin $f$ değeri $ab/2$'dir ve bu da alanıdır. Genel bir $T$ kafes üçgeni, onu içeren ve kenarları kafes doğruları üzerinde olan en küçük dikdörtgenin içinde durur. @fig:cgeo-pick içindeki olağan durumda dikdörtgen, $T$ ile $T$'nin kenarları boyunca yapıştırılmış bu türden üç dik üçgenin birleşimidir. Adım 1'i üç kez uygulamak $T$ için Pick formülünü verir. $T$'nin bir kenarının kafes doğrusu üzerinde olduğu ya da dikdörtgene bir küçük dikdörtgen daha gerektiği diğer durumlar da aynı biçimde çözülür (@exr:cgeo-pick-cases).

*Adım 4: çokgenler.* $P$'yi @thm:cgeo-triangulation ile üçgenleyin. Köşeleri $P$'nin köşeleri olduğu için üçgenler kafes üçgenleridir. Üçgen sayısı üzerinden tümevarım kullanırız. İki ya da daha fazla üçgen varsa üçgenlemenin bir köşegeni $P$'yi daha az üçgenli, üçgenlenmiş iki kafes çokgenine böler ve Adım 1 adımı tamamlar.
:::

::: corollary cor:cgeo-empty (Boş kafes üçgenleri)
İçinde ve kenarlarında köşelerinden başka kafes noktası bulunmayan bir kafes üçgeninin alanı $1/2$'dir.
:::

::: proof
Burada $I = 0$ ve $B = 3$'tür ve @eq:cgeo-pick ile $0 + 3/2 - 1 = 1/2$ bulunur.
:::

Pick teoremi üç boyuta genişlemez. 1957'de Reeve, köşelerinden başka kafes noktası olmayan ve hacmi istediğimiz kadar büyük olan kafes dörtyüzlüleri buldu [@reeve1957]. @exr:cgeo-reeve bunları ister.

## Görünür noktalar

Orijinde durun. Orijin dışındaki her kafes noktasında bir ağaç olan bir bahçe düşünün. $(a, b)$ noktasındaki bir ağaç, orijinden $(a, b)$'ye giden açık doğru parçası üzerinde başka ağaç yoksa görünürdür.

::: proposition prop:cgeo-visible (Görünür kafes noktaları)
$(a, b) \ne (0, 0)$ kafes noktası, orijinden ancak ve ancak $\gcd(a, b) = 1$ ise görünürdür.
:::

::: proof
@lem:cgeo-segment ile orijinden $(a, b)$'ye giden doğru parçası $\gcd(a, b) + 1$ kafes noktası içerir. İki ucu bunlardan ikisidir, dolayısıyla açık doğru parçası $\gcd(a, b) - 1$ ağaç içerir. Bu sayı ancak ve ancak $\gcd(a, b) = 1$ ise sıfırdır.
:::

::: lean prop:cgeo-visible
:::

::: example ex:cgeo-hidden-block (Gizli bir blok)
Her $n \ge 1$ için hiçbir noktası orijinden görünmeyen $n \times n$ boyutunda bir kafes noktaları bloğu vardır.

$\{0, 1, \dots, n - 1\}$ içindeki bütün $i, j$ için $\gcd(a + i, b + j) > 1$ olacak şekilde $a, b > 0$ tam sayıları istiyoruz. Her $(i, j)$ ikilisi için bir tane olmak üzere $n^2$ farklı $p_{ij}$ asalı alın. [[chinese-remainder-theorem|Çin kalan teoremi]] ile, modüller aralarında asal olduğundan öyle bir $a > 0$ vardır ki bütün ikililer için $a \equiv -i \pmod{p_{ij}}$ olur. Aynı biçimde öyle bir $b > 0$ vardır ki bütün ikililer için $b \equiv -j \pmod{p_{ij}}$ olur. O zaman $p_{ij}$ hem $a + i$ hem $b + j$ sayısını böler ve @prop:cgeo-visible ile $(a + i, b + j)$ noktası gizlidir. $n = 2$ için $p_{00} = 2$, $p_{01} = 7$, $p_{10} = 5$ ve $p_{11} = 3$ asalları $a = 14$ ve $b = 20$ verir ve $(14, 20)$, $(14, 21)$, $(15, 20)$, $(15, 21)$ bloğu gizlidir.
:::

Görünür noktalar seyrek değildir: @exr:cgeo-visible-count onları küçük bir karede sayar ve büyük bir karedeki noktaların yaklaşık $6/\pi^2$'si, yani $\%61$'i görünürdür.

::: check chk:cgeo-lattice
1. Köşeleri $(0, 0)$, $(4, 0)$ ve $(0, 6)$ olan üçgenin sınırında kaç kafes noktası, içinde kaç kafes noktası vardır?
2. $(12, 18)$ noktası orijinden görünür mü? Orijinden ona giden doğru parçası kaç kafes noktası içerir?
3. Köşeleri $(0, 0)$, $(1, 2)$, $(-1, 3)$ ve $(-2, 1)$ olan karenin alanı nedir; $B$ ve $I$ kaçtır?
4. @thm:cgeo-pick ispatının Adım 1'inde $I$ sayısı neden $k$ değil de $k - 2$ kazanır?
:::

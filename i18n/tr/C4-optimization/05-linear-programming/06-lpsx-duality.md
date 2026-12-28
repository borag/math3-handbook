---
title: Doğrusal programlar için dualite
source: content/C4-optimization/05-linear-programming/06-lpsx-duality.md
source_hash: "85745b5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, bir doğrusal programın dualini yazdı (@eq:ldual-lp-dual) ve onun için zayıf dualiteyi ispatladı. Güçlü dualite Slater koşulundan ya da afin kısıtlar için yalnızca bir olurlu noktanın yeterli olduğu açıklamasından geldi. Bu kısım doğrusal programlar için güçlü dualiteyi doğrudan, iki kez ispatlar: bir kez Farkas lemmasından, bir kez de simpleks yönteminin son tablosundan. İkinci ispat dual çözümü hesaplar.

## Dual problem

::: definition def:lpsx-dual (Bir doğrusal programın duali)
@eq:lpsx-standard probleminin duali şudur:
$$ \text{maksimize edin: } \ \langle b, y \rangle \quad \text{kısıtlar:} \quad A^{\mathsf T} y \le c , \qquad y \in \mathbb{R}^m . $$ {#eq:lpsx-dual}
@eq:lpsx-standard problemine bu durumda primal problem denir. Değeri $p^*$'dır, dualin değeri ise $d^*$'dır. Dualin olurlu noktası yoksa $d^* = -\infty$ olur.
:::

::: lean def:lpsx-dual
:::

Dualde primalin her denklemi için bir değişken, primalin her değişkeni için bir kısıt vardır. Eşitsizlikli bir problem için de aynı eşleme geçerlidir. Primal ve dual
$$ \begin{gathered} \text{minimize edin: } \langle c, x \rangle \ \text{ kısıtlar: } \ Ax \ge b , \ x \ge 0 \\ \text{ve} \qquad \text{maksimize edin: } \langle b, y \rangle \ \text{ kısıtlar: } \ A^{\mathsf T} y \le c , \ y \ge 0 \end{gathered} $$ {#eq:lpsx-dual-inequality}
bir çifttir, çünkü $Ax - s = b$ denkleminin artık değişkenleri matrise $-e_i$ sütunlarını ekler ve bunların $-y_i \le 0$ kısıtları $y \ge 0$ koşulunu verir. Genel olarak kurallar, minimize eden bir primal problem için şöyledir.

| Primal | Dual |
|---|---|
| kısıt $\langle a_i, x \rangle = b_i$ | değişken $y_i$ serbest |
| kısıt $\langle a_i, x \rangle \ge b_i$ | değişken $y_i \ge 0$ |
| kısıt $\langle a_i, x \rangle \le b_i$ | değişken $y_i \le 0$ |
| değişken $x_j \ge 0$ | kısıt $\langle A_j, y \rangle \le c_j$ |
| değişken $x_j$ serbest | kısıt $\langle A_j, y \rangle = c_j$ |
| değişken $x_j \le 0$ | kısıt $\langle A_j, y \rangle \ge c_j$ |

Burada $a_i$, $A$'nın $i$. satırı, $A_j$ ise $j$. sütunudur. Her kural, @sec:lpsx-programs kısmındaki dönüşümlerden sonra @def:lpsx-dual tanımından çıkar. Dualin duali primaldır: @eq:lpsx-dual problemini “$\langle -b, y \rangle$ ifadesini minimize edin; kısıtlar: $-A^{\mathsf T} y \ge -c$, $y$ serbest” biçiminde yazın; tablo “$\langle -c, x \rangle$ ifadesini maksimize edin; kısıtlar: $-Ax = -b$, $x \ge 0$” problemini verir.

::: proposition prop:lpsx-weak-duality (Zayıf dualite)
$x$, @eq:lpsx-standard için olurlu ve $y$, @eq:lpsx-dual için olurlu ise şu eşitlik ve eşitsizlik geçerlidir:
$$ \langle c, x \rangle - \langle b, y \rangle = \sum_{j=1}^n x_j \, (c - A^{\mathsf T} y)_j \ge 0 . $$ {#eq:lpsx-gap}
Dolayısıyla $d^* \le p^*$.
:::

::: proof
$Ax = b$ olduğundan $\langle b, y \rangle = \langle Ax, y \rangle = \langle x, A^{\mathsf T} y \rangle$ olur ve bu eşitliği verir. Her terim, $\ge 0$ olan iki sayının çarpımıdır.
:::

::: lean prop:lpsx-weak-duality
:::

Bu, @thm:ldual-weak teoreminin tek satırlık bir ispatla elde edilen özel bir durumudur. @eq:lpsx-gap sayısı, $x, y$ çiftinin dualite boşluğudur.

## Dualite teoremi

::: theorem thm:lpsx-duality (Doğrusal programlamanın dualite teoremi) {lean="none: Mathlib has no duality theorem for linear programs and no proof that a finitely generated cone is closed"}
@eq:lpsx-standard primal probleminin $p^*$ optimal değeri sonluysa @eq:lpsx-dual dualinin bir optimal çözümü vardır ve $d^* = p^*$ olur. İki optimal değere de ulaşılır.
:::

Bu teoreme **doğrusal programlamanın dualite teoremi** (duality theorem of linear programming) denir. Slater türünden bir koşul gerektirmez. J. von Neumann bunu 1947'de Dantzig'e anlattı. Yayımlanmış ilk ispat D. Gale, H. Kuhn ve A. Tucker'a aittir [@gale1951].

::: proof
*Farkas lemmasından.* Zayıf dualite gereğince $A^{\mathsf T} y \le c$ ve $\langle b, y \rangle \ge p^*$ koşullarını sağlayan bir $y$ bulmak yeterlidir. Böyle bir $y$ olmadığını varsayın. O zaman
$$ M = \begin{pmatrix} A^{\mathsf T} \\ -b^{\mathsf T} \end{pmatrix} , \qquad h = \begin{pmatrix} c \\ -p^* \end{pmatrix} $$
için $M y \le h$ sisteminin çözümü yoktur ve @cor:cvxs-farkas-inequalities gereğince $x \ge 0$, $t \ge 0$, $Ax - tb = 0$ ve $\langle c, x \rangle - t p^* < 0$ koşullarını sağlayan $x \in \mathbb{R}^n$ ve $t \in \mathbb{R}$ vardır. $t > 0$ ise $x / t$ primal için olurludur ve maliyeti $\langle c, x \rangle / t < p^*$ olur. Bu mümkün değildir. $t = 0$ ise $Ax = 0$, $x \ge 0$ ve $\langle c, x \rangle < 0$ olur. $p^*$ sonlu olduğundan primalin bir olurlu noktası $x_0$ vardır ve $x_0 + \lambda x$ her $\lambda \ge 0$ için olurludur ve maliyeti $-\infty$'a ıraksar. Bu da mümkün değildir. Demek ki $y$ vardır, dual için optimaldir ve $\langle b, y \rangle = p^*$ olur. Primal, @thm:lpsx-fundamental gereğince $p^*$ değerine ulaşır.

*Simpleks yönteminden.* İki aşamalı yöntemi Bland kuralıyla çalıştırın. $p^*$ sonlu olduğundan @cor:lpsx-three-outcomes, yöntemin gereksiz satırları atılmış problem için bir optimal $B$ tabanıyla bittiğini söyler. $y = A_B^{-\mathsf T} c_B$, $B$'nin çarpanları olsun. Burada $A_B$, $A$'nın özgün satırlarından alınır. Atılan her $i$ satırı için $y_i = 0$ alın. İndirgenmiş maliyetler $c - A^{\mathsf T} y$, @alg:lpsx-tableau algoritmasının 1. adımında $\ge 0$'dır, dolayısıyla $y$ dual için olurludur. Değeri, @prop:lpsx-cost-identity ispatındaki gibi $\langle b, y \rangle = \langle c_B, x_B \rangle = p^*$'dır. Zayıf dualite gereğince $y$ optimaldir.
:::

İkinci ispat daha fazlasını söyler: optimal dual çözüm son tablodan okunabilir. @eq:lpsx-diet-standard içinde $s_i$ artık değişkeninin sütunu $-e_i$'dir ve maliyeti $0$'dır, dolayısıyla indirgenmiş maliyeti $\bar c_{s_i} = 0 - \langle y, -e_i \rangle = y_i$ olur. @fig:lpsx-tableau içindeki son satırda $s_1$, $s_2$ ve $s_3$ altında $1$, $1$ ve $0$ vardır, yani $y = (1, 1, 0)$ olur. Bunlar, bölümün girişindeki ve Bölüm 4'teki çarpanlardır.

## Tamamlayıcı gevşeklik ve dört durum

::: proposition prop:lpsx-complementary-slackness (Tamamlayıcı gevşeklik) {lean="none: the direction from optimality needs the duality theorem, which Mathlib does not have"}
$x$, @eq:lpsx-standard için ve $y$, @eq:lpsx-dual için olurlu olsun. O zaman $x$ ile $y$ ancak ve ancak şu koşul sağlanıyorsa ikisi de optimaldir:
$$ x_j \, (c - A^{\mathsf T} y)_j = 0 \quad \text{şu değerlerin her biri için: } j . $$ {#eq:lpsx-complementary}
@eq:lpsx-dual-inequality çifti için koşul, tüm $j$ için $x_j (c - A^{\mathsf T} y)_j = 0$ ve tüm $i$ için $y_i (Ax - b)_i = 0$ olmasıdır.
:::

::: proof
İkisi de optimal ise @thm:lpsx-duality gereğince $\langle c, x \rangle = p^* = d^* = \langle b, y \rangle$ olur, dolayısıyla @eq:lpsx-gap toplamı $0$'dır. Terimleri $\ge 0$ olduğundan her biri $0$'dır. Tersine, her terim $0$ ise $\langle c, x \rangle = \langle b, y \rangle$ olur. Zayıf dualite gereğince hiçbir olurlu $x'$ noktasının maliyeti $\langle b, y \rangle$'dan küçük değildir ve hiçbir olurlu $y'$ noktası $\langle c, x \rangle$'tan büyük değer vermez. Eşitsizlikli çift için bunu, $s = Ax - b$ artık değişkenli standart biçime uygulayın. Bu biçimin indirgenmiş maliyetleri $y_i$'dir.
:::

Bu, Bölüm 3'teki [[complementary-slackness|tamamlayıcı gevşeklik]] koşulunun doğrusal programlar için yazılmış hâlidir. Sözle: pozitif olan bir primal değişkenin dual kısıtı sıkıdır ve gevşekliği olan bir dual kısıtın primal değişkeni $0$'dır. Diyet için $x = (1, 2)$, üçüncü gereksinimi gevşek bırakır, $x_1 + 3x_2 = 7 > 6$, ve gerçekten $y_3 = 0$'dır. Hem $x_1$ hem $x_2$ pozitiftir ve iki dual kısıt da sıkıdır: $2 + 1 + 0 = 3$ ve $1 + 1 + 0 = 2$. Tamamlayıcı gevşekliği kontrol etmek, tahmin edilen bir çifti doğrulamanın en hızlı yoludur. @fig:lpsx-duality, iki olurlu kümesiyle birlikte küçük bir problem çiftini gösteriyor.

::: figure fig:lpsx-duality {fig=c4-lpsx-duality width=0.95}
Bir dual problem çifti. (a) Primal problem: $x_1 + x_2 \ge 2$, $x_1 + 3x_2 \ge 3$ ve $x \ge 0$ kısıtlarıyla $2x_1 + 3x_2$ minimize edilsin. Olurlu kümesi sınırsızdır ve $\frac92$ maliyetli kesikli doğru ona $(\frac32, \frac12)$ noktasında değer. (b) Dual problem: $y_1 + y_2 \le 2$, $y_1 + 3y_2 \le 3$ ve $y \ge 0$ kısıtlarıyla $2y_1 + 3y_2$ maksimize edilsin. $\frac92$ değerli kesikli doğru onun olurlu kümesine $(\frac32, \frac12)$ noktasında değer. İki değer de $\frac92$'dir ve tamamlayıcı gevşekliğin dört koşulu sağlanır.
:::

::: proposition prop:lpsx-four-cases (Dört durum) {lean="none: the proof needs the duality theorem, which Mathlib does not have"}
Bir primal problem @eq:lpsx-standard ve duali @eq:lpsx-dual için aşağıdakilerden tek biri geçerlidir.

1. İkisinin de optimal çözümü vardır ve $p^* = d^*$.
2. Primal sınırsızdır, $p^* = -\infty$ ve dualin olurlu noktası yoktur.
3. Dual sınırsızdır, $d^* = +\infty$ ve primalin olurlu noktası yoktur.
4. İkisinin de olurlu noktası yoktur.
:::

::: proof
$p^*$ sonlu ise durum 1, @thm:lpsx-duality gereğince geçerlidir. $p^* = -\infty$ ise dual için hiçbir $y$ olurlu değildir, çünkü her olurlu $y$, $\langle b, y \rangle \le p^*$ sınırını verirdi. Bu, durum 2'dir. Primalin olurlu noktası yoksa ve dualin varsa $d^*$ sonlu değildir. Aksi hâlde, dualin duali primal olduğundan, duale uygulanan @thm:lpsx-duality bir primal optimal çözüm verirdi. Demek ki $d^* = +\infty$ olur, durum 3. Geriye kalan durum 4'tür.
:::

Dört durum da ortaya çıkar. Diyet problemi durum 1'dir. Durum 2 için “$-x_1$ ifadesini minimize edin; kısıtlar: $x_1 - x_2 = 0$, $x \ge 0$” problemini alın: $(t, t)$ noktalarının maliyeti $-t$'dir ve $y \le -1$ ile $-y \le 0$ dual kısıtları birbiriyle çelişir. Durum 3, rollerin değiştirildiği durum 2'dir. Durum 4 için $x_1 - x_2 = 1$ ve $-x_1 + x_2 = 1$ kısıtlarını ve $c = (-1, -1)$ maliyetini alın. İki denklem toplanınca $0 = 2$ olur. $y_1 - y_2 \le -1$ ve $-y_1 + y_2 \le -1$ dual kısıtları toplanınca $0 \le -2$ olur.

## Gölge fiyatlar

Dual çözüm, optimal maliyetin $b$'ye nasıl bağlı olduğunu ölçer. $p^*(b)$, @eq:lpsx-standard probleminin optimal değeri olsun ve sağ taraf $b$'nin fonksiyonu olarak düşünülsün.

::: proposition prop:lpsx-shadow-prices (Gölge fiyatlar) {lean="none: the proof needs the duality theorem and the stability of an optimal basis, which Mathlib does not have"}
1. $B$, $x_B = A_B^{-1} b > 0$ olan $b$ sağ tarafı için bir optimal taban olsun ve $y = A_B^{-\mathsf T} c_B$ olsun. O zaman $b$'ye yakın tüm $b'$ için $B$ optimal kalır ve $p^*(b') = \langle b', y \rangle$ olur. Özellikle $\partial p^* / \partial b_i = y_i$'dir.
2. Dual olurlu küme boş değilse, bu kümede $y^1, \dots, y^k$ gibi sonlu sayıda nokta vardır öyle ki $p^*(b)$ sonlu olan her $b$ için $p^*(b) = \max_l \langle b, y^l \rangle$ olur. Dolayısıyla $p^*$ orada dışbükeydir ve parçalı doğrusaldır.
:::

::: proof
1. $A_B^{-1} b'$ noktası $b'$'ye sürekli bağlıdır, dolayısıyla $b$'ye yakın $b'$ için $> 0$ kalır ve $B$, $b'$ için olurlu bir tabandır. İndirgenmiş maliyetleri $b'$'ye bağlı değildir, dolayısıyla $\ge 0$ kalır ve $B$ optimaldir. Maliyeti $\langle c_B, A_B^{-1} b' \rangle = \langle y, b' \rangle$'dır.
2. @thm:lpsx-minkowski-weyl gereğince dual olurlu küme $\operatorname{conv} \{ y^1, \dots, y^k \} + \operatorname{cone} \{ z^1, \dots, z^l \}$ kümesidir. $p^*(b)$ sonluysa @thm:lpsx-duality gereğince $\langle b, y \rangle$'nin bu küme üzerindeki maksimumuna eşittir. Bu maksimum sonludur, dolayısıyla her $j$ için $\langle b, z^j \rangle \le 0$ olur ve maksimum $\max_l \langle b, y^l \rangle$'ye eşittir. Sonlu sayıda doğrusal fonksiyonun maksimumu dışbükeydir ve parçalı doğrusaldır.
:::

$y_i$ sayılarına kısıtların **gölge fiyatlar**ı (shadow prices) denir: $y_i$, $b_i$ arttığında optimal maliyetin artış hızıdır. Bu, doğrusal programlar için @thm:ldual-sensitivity teoremidir ve burada hız bütün bir komşulukta geçerlidir. Diyet için birinci gereksinimi $4$ yerine $t$ alın. Optimal maliyet şudur:
$$ p^*(t) = \max \Big\{ 6 , \ t + 3 , \ \frac{7t + 6}{5} , \ \frac{3t}{2} \Big\} , $$
bu, dual olurlu kümenin dört noktası $(0, 2, 0)$, $(1, 1, 0)$, $(\frac75, 0, \frac15)$ ve $(\frac32, 0, 0)$ üzerindeki maksimumdur. Birinci gereksinimin gölge fiyatı, gereksinim gevşek olduğu için $t < 3$ aralığında $0$'dır. $(3, \frac92)$ aralığında $1$, $(\frac92, 12)$ aralığında $\frac75$ ve $t > 12$ için $\frac32$'dir. Grafiğin her köşesinde optimal taban değişir. @fig:lpsx-shadow grafiği gösteriyor ve @exr:ldual-diet-range alıştırması aynı fonksiyonu Bölüm 4'te bulmuştu.

::: figure fig:lpsx-shadow {fig=c4-lpsx-shadow width=0.75}
Diyetin optimal maliyeti, birinci gereksinim $t$'nin fonksiyonu olarak. $t = 3$'e kadar $6$'dır, sonra $1$, $\frac75$ ve $\frac32$ eğimleriyle artar. Köşeler $t = 3$, $\frac92$ ve $12$'dedir. $t = 4$'te maliyet $7$'dir ve eğimi $1$ olan vurgulu parça, $y_1 = 1$ gölge fiyatıdır.
:::

Fonksiyon, madde 2'nin söylediği gibi dışbükeydir: gereksinim büyüdükçe fiyatlar artar, çünkü her yeni birim daha pahalı bir yiyecek karışımından gelmelidir.

Tablo ayrıca ikinci bir yöntem verir. Dual simpleks yöntemi, indirgenmiş maliyetleri $\ge 0$ olan tabanlarla çalışır, böylece $y$ dual olurludur, ama bazı $x_{B(i)}$ negatiftir. Negatif elemanları yok etmek için pivot yapar ve $x_B \ge 0$ olduğunda durur. Aynı tablo üzerinde duale uygulanan simpleks yöntemidir. $b$ değiştikten sonra ya da yeni bir kısıt eklendikten sonra tercih edilen yöntemdir, çünkü eski optimal taban dual olurlu kalır. C7 bunu tamsayılı programlar için bu biçimde kullanır.

F4, Farkas lemmasını Fourier ve Motzkin yok etmesiyle ispatlar ve notları, lemmanın bu ciltte doğrusal programların dualitesini vereceğini vaat eder. @thm:lpsx-duality teoreminin ilk ispatı bu sözü tutar.

::: check chk:lpsx-duality
Tamamlayıcı gevşekliği kullanarak $x = (1, 2)$ ve $y = (1, 1, 0)$ noktalarının @eq:lpsx-dual-inequality biçimindeki diyet problemi için optimal olduğunu gösterin. Sonra $y_2 = 1$ gölge fiyatını kullanarak ikinci gereksinim $3$ yerine $3.1$ olduğunda optimal maliyeti kestirin.
:::

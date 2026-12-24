---
title: Çözümler
source: content/N20-geometric-measure-theory/02-lipschitz-functions/solutions.md
source_hash: "5db2a793"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lipf-opening
1. Sıfır dönüşümü, çünkü $(1, 0)$ ve $(0, 1)$ yönlerinde eğim $0$'dır. $(1, 1)$ noktası bunun türev olmadığını gösterir: $g(t, t) = \frac t2$.
2. $[-1, 1]$ üzerinde değildir: $0$ ve $h > 0$ için oran $h^{-1/2}$'dir. $[1, \infty)$ üzerinde $\frac12$ sabitine sahiptir; bu, türevinin en büyük değeridir.
3. Bütün işaretler $-1$'dir, bu yüzden $f'(x) = -\sum_j 2^{-j} = -1$.
:::

::: answer chk:lipf-extension
1. $A = \varnothing$ için @eq:lipf-mcshane içindeki infimum $+\infty$'dur. İspat, infimumun bir gerçek sayı olduğunu göstermek için bir $a_0 \in A$ noktası alır.
2. $x \in [0, 1]$ için; orada $F^+(x) = F^-(x) = x$. $x > 1$ için $F^+(x) = \min(x, x) = x$ ve $F^-(x) = \max(-x, 2 - x) = 2 - x < x$ olur. $x < 0$ için $F^+(x) = |x|$ ve $F^-(x) = x$ olur.
3. Ortak merkez $y_i$'nin kendisi, çünkü bütün yarıçaplar en az $0$'dır.
:::

::: answer chk:lipf-rademacher
1. Yalnızca $0$'da. $F = \{0\}$ alınırsa bu, $d$ fonksiyonudur. Her $x \ne 0$ için en yakın nokta yalnızca $0$'dır ve $0$'da eğimler bütün yönlerde $1$'dir.
2. Morrey eşitsizliği. $r$'nin kuvvetleri $p = n$ için de uyar, ama @ex:lipf-poles gereğince $p = n \ge 2$ için böyle bir eşitsizlik yoktur.
3. Hayır. @thm:lipf-rademacher gereğince türevin normu en çok $1$'dir. Bu matris $\frac{1}{\sqrt2}(1, 1)$ birim vektörünü $(\sqrt2, 0)$'a gönderir, bu yüzden normu $\sqrt2$'dir.
:::

::: answer chk:lipf-stepanov
1. $S = \varnothing$. Her noktanın yakınında $f$ her iki değeri de alır, bu yüzden $x$'e istediğimiz kadar yakın $y$ noktaları için $|f(y) - f(x)| = 1$ olur.
2. $\sqrt{|x|}$ için $|y|^{-1/2}$ oranı sınırsızdır, bu yüzden $0 \notin S$. $x \sin \frac1x$ için oranlar en çok $1$'dir, bu yüzden $0 \in S$. Her iki durumda da $f$, $0$'da türevlenebilir değildir: ikinci durumda $\sin \frac1y$ oranının limiti yoktur. Demek ki $S$'nin bir noktası kötü olabilir.
3. Her $(B, k)$ ikilisi için bir $Z_{B,k}$ sıfır ölçülü kümesi vardır. Sayılamaz çoklukta sıfır ölçülü kümenin birleşimi sıfır ölçülü bir küme olmak zorunda değildir.
:::

::: answer chk:lipf-whitney
1. $j \in \mathbb{Z}$ olmak üzere $[2^j, 2^{j+1}]$ aralıkları. Böyle bir aralığın uzunluğu $2^j$, $0$'a uzaklığı da $2^j$'dir, bu yüzden @eq:lipf-whitney-size eşitlikle sağlanır. Bir sonraki daha büyük dyadik aralık olan $[0, 2^{j+1}]$, $0$'ı içerir. Bu aralıklar $(0, \infty)$'u örter.
2. Adım 2 ve Adım 3'te: $\varphi_Q(x) \ne 0$ ya da $\nabla \varphi_Q(x) \ne 0$ ise $x \in Q^*$ olur ve @lem:lipf-whitney-cubes, madde 3, $|x - p_Q| \le 6 \, d(x, F)$ verir. Terim sayısı için verilen sınır da buna ihtiyaç duyar.
3. Bütün veriler. $t$, $F$'nin iki noktası arasındaki en küçük uzaklıktan küçükse hiçbir ikili yoktur ve $\rho_K(t) = 0$ olur.
:::

::: answer chk:lipf-lusin
1. $\mathbb{R}^n$'nin ölçüsü sonsuzdur; Egorov teoremi ve @lem:lipf-lusin-measure ise sonlu ölçü ister. $\mathbb{R}^n$'de hiçbir kompakt kümenin tümleyeni küçük ölçülü değildir.
2. Hayır. Boş ise her yerde $f = g$ olur ve $f$, $C^1$ sınıfındandır.
3. Her noktanın yakınında evet, çünkü $\nabla g$ her yuvar üzerinde sınırlıdır. Teorem, ifade edildiği biçimiyle, $\mathbb{R}^n$'nin tamamında $\nabla g$ için bir sınır vermez, bu yüzden $g$'nin $\mathbb{R}^n$ üzerinde Lipschitz olduğunu söylemez.
:::

::: answer chk:lipf-linearization
1. Pozitif rasyonel sayılar. $E_i$ üzerinde $|f'(x)|$ hızı $\frac1t T_i$ ile $t \, T_i$ arasındadır.
2. Pay bırakmak için $\frac1t + \delta < 1$ ve $1 < t - \delta$ gerekir: $S$'ye yakın rasyonel bir $T$ için $|Mv|$ ile $|Tv|$'nin oranı $1$'e yakındır ama genel olarak $1$'e eşit değildir. İki taraftan birinde pay olmasaydı, $S$'ye yakın rasyonel bir $T$ koşulu sağlamayabilirdi; $S$'nin kendisi de rasyonel olmak zorunda değildir.
3. $m > N$ için $N$ satırlı ve $m$ sütunlu hiçbir matris birebir değildir. Bu yüzden $E = \varnothing$ olur ve önerme boş kümelerle doğrudur, ama hiçbir şey söylemez.
:::

::: answer chk:lipf-null-sets
1. $I_k$ üzerindeki eğim $(-1)^k$'den en çok $2 \cdot \frac14 = \frac12$ kadar farklıdır, bu yüzden çift $k$ ve tek $k$ için eğimler birbirinden ayrı kalır. $\frac12$ alınırsa sınır $1$ olur ve bu, bütün $k$ için $0$ eğimine izin verir. O zaman ispat işlemez. $\frac12$'nin altındaki herhangi bir çarpan yeterlidir.
2. $h = 0$, bu yüzden $f = 0$. $f$'nin türevlenebilir olmamasının zorunlu olduğu hiçbir nokta yoktur.
3. Köşeli toplam için oranların rasyonel bir noktada, her yandan bir tane olmak üzere, iki farklı limiti vardır. @prop:lipf-null-line içindeki fonksiyon için oranların limiti yoktur: en az $\frac12$ olan ve en çok $-\frac12$ olan eğimler sırayla gelir.
:::

::: answer chk:lipf-computing
1. $F^+(x) = f(a) + L|x - a|$ ve $F^-(x) = f(a) - L|x - a|$; bunlar, tepesi veri noktasında olan iki konidir.
2. Oranın $2$ olduğu iki noktayı alın. Değeri daha büyük olan noktada $F^+$ verilen değerin altında, öbür noktada $F^-$ verilen değerin üstündedir. Bu yüzden sonuçlar genişleme değildir.
3. Veriler birlikte $L$ sabitine sahip değildir. Sahip olsalardı, yuvarlama hataları dışında, @lem:lipf-balls $\lambda \le 1$ verirdi.
:::

## Alıştırmalar

::: solution exr:lipf-constants
*Sinüs.* Ortalama değer teoremi gereğince sabit en çok $\sup |\cos| = 1$'dir. $h \to 0$ için $\frac{\sin h}{h}$ oranı $1$'e yakınsar. Bu yüzden $\operatorname{Lip}(f) = 1$.

*Kare.* Birim yuvar üzerinde $\big| |x|^2 - |y|^2 \big| = |(x + y) \cdot (x - y)| \le 2|x - y|$ olur. $x = e_1$ ve $y = (1 - t) e_1$ için oran $2 - t$'dir ve $t \to 0$ için $2$'ye yakınsar. Bu yüzden $\operatorname{Lip}(f) = 2$.

*Maksimum.* $x_k$, $x$'in en büyük koordinatı olsun. O zaman $f(x) - f(y) \le x_k - y_k \le |x - y|$ olur ve $x$ ile $y$'nin yerlerini değiştirebiliriz. $e_1$ ve $0$ noktalarının oranı $1$'dir. Bu yüzden $\operatorname{Lip}(f) = 1$.
:::

::: solution exr:lipf-opening-constant
@eq:lipf-slopes-gradient içinde $x = r \cos \theta$ ve $y = r \sin \theta$ koyun. O zaman $\partial_x g = 2 \cos \theta \sin^3 \theta$ ve $\partial_y g = \cos^2 \theta \, (\cos^2 \theta - \sin^2 \theta)$ olur. $u = \sin^2 \theta$ ile şunu buluruz:
$$ |\nabla g|^2 = 4(1 - u) u^3 + (1 - u)^2 (1 - 2u)^2 = \big( 4u^3 - 4u^4 \big) + \big( 1 - 6u + 13u^2 - 12u^3 + 4u^4 \big) = 1 - 6u + 13u^2 - 8u^3 . $$
Demek ki $1 - |\nabla g|^2 = u \, (6 - 13u + 8u^2)$. İkinci çarpanın diskriminantı $169 - 192 < 0$'dır, bu yüzden çarpan pozitiftir. Dolayısıyla $0$ dışında $|\nabla g| \le 1$ olur ve eşitlik yalnızca $u = 0$ için geçerlidir.

$p$'den $q$'ya giden doğru parçası $0$'ı içermiyorsa, ortalama değer teoremi gereğince $|g(p) - g(q)| \le |p - q|$ olur. Diğer ikililer böyle ikililerin limitleridir ve $g$ süreklidir. Bu yüzden $g$, $1$ sabitine sahiptir. Daha küçük bir sabiti yoktur, çünkü $\partial_y g(1, 0) = 1$. Bu yüzden $\operatorname{Lip}(g) = 1$.
:::

::: solution exr:lipf-tent
@eq:lipf-mcshane gereğince $F^+(x) = \min(|x|, |x - l|)$ ve $F^-(x) = -F^+(x)$ olur. $[0, l]$ üzerinde $F^+$'nın grafiği, $x = \frac l2$'de yüksekliği $\frac l2$ olan bir çadırdır. Her $F$ genişlemesi $F \le F^+$ eşitsizliğini sağlar, bu yüzden en büyük integral $F^+$'nın integralidir, yani bir üçgenin alanıdır: $\frac12 \cdot l \cdot \frac l2 = \frac{l^2}{4}$.
:::

::: solution exr:lipf-square
*Dolu kare.* İçte $d = 0$'dır ve $d$ türevlenebilirdir. Dıştaki bir noktanın dışbükey $Q$ kümesinde tek bir en yakın noktası vardır, bu yüzden @ex:lipf-distance gereğince $d$ orada türevlenebilirdir. $x \in \partial Q$ olsun, örneğin $x_1 = 1$ olsun. O zaman $t \ge 0$ için $d(x + te_1) = t$, $-2 \le t \le 0$ için $d(x + te_1) = 0$ olur. İki eğim $1$ ve $0$'dır. Bu yüzden kötü küme, köşeler de içinde olmak üzere, $\partial Q$'dur.

*Sınır.* $Q$'nun dışında hiçbir şey değişmez. $x \in \partial Q$'da $d \ge 0$ fonksiyonunun bir minimumu vardır, bu yüzden bir türev $0$ olurdu. Ama $x_1 = 1$ için $t \ge 0$ iken $d(x + te_1) = t$ olur, bu yüzden türev yoktur. İçteki $x$ için dört kenara uzaklıklar $1 - x_1$, $1 + x_1$, $1 - x_2$, $1 + x_2$'dir ve $d(x) = 1 - \max(|x_1|, |x_2|)$ olur. En yakın nokta, ancak ve ancak bu dört sayıdan yalnız biri en küçükse biriciktir. Bu, ancak ve ancak $|x_1| = |x_2|$ ise bozulur. Bu yüzden kötü küme $\partial Q$ ile iki köşegenden oluşur.
:::

::: solution exr:lipf-chain
*Kısım 1.* $Z$'yi büyütebiliriz, bu yüzden $Z$ bir Borel kümesi olsun. $n = 1$ olsun ve $E$, $u'(x)$'in var olduğu ve $0$ olmadığı $x \in u^{-1}(Z)$ noktalarının kümesi olsun. $k \in \mathbb{N}$ için $A_k$, $|y - x| < \frac1k$ olan bütün $y$ için $|u(y) - u(x)| \ge \frac1k |y - x|$ eşitsizliğini sağlayan $x \in E$ noktalarının kümesi olsun. O zaman $E = \bigcup_k A_k$ olur. $J$, uzunluğu $\frac1k$'den küçük bir aralık olsun. $A_k \cap J$ üzerinde $u$ fonksiyonu birebirdir ve tersi $k$ sabitine sahiptir. $u(A_k \cap J) \subseteq Z$ kümesinin ölçüsü $0$'dır. @thm:cvar-lipschitz-null gereğince bu kümenin ters fonksiyon altındaki görüntüsü $A_k \cap J$'nin ölçüsü $0$'dır. Sayılabilir çoklukta $J$ aralığı doğruyu örter, bu yüzden $|E| = 0$.

$n \ge 2$ için $E_i$, $u^{-1}(Z)$'nin $\partial_i u$'nun var olduğu ve $0$ olmadığı noktalarının kümesi olsun. @lem:lipf-borel içindeki gibi, bu bir Borel kümesidir. İlk durum gereğince $e_i$ yönündeki her doğruyla ölçüsü $0$ olan bir kümede kesişir. Tonelli teoremi gereğince $|E_i| = 0$. $Du$ hemen her yerde var olduğundan, $u^{-1}(Z)$'nin hemen her noktasında $Du = 0$ olur.

*Kısım 2.* $h \circ u$ fonksiyonu Lipschitz'dir. $Z$, $h$'nin türevlenebilir olmadığı sıfır ölçülü küme olsun. $u$, $x$'te türevlenebilir olsun. $u(x) \notin Z$ ise bu, zincir kuralıdır. $u(x) \in Z$ ise kısım 1 gereğince $Du(x) = 0$ olduğunu varsayabiliriz. $h$'nin bir $H$ sabitiyle
$$ |h(u(y)) - h(u(x))| \le H |u(y) - u(x)| , $$
ve sağ tarafın $|y - x|$'e bölümü $0$'a yakınsar. Bu yüzden $D(h \circ u)(x) = 0$.
:::

::: solution exr:lipf-limits
$|f_j(x) - f_j(y)| \le L|x - y|$ eşitsizliği limite geçer. Bu yüzden $f$, $L$ sabitine sahiptir.

$K$ kompakt ve $\varepsilon > 0$ olsun. Öyle $z_1, \dots, z_k$ noktaları vardır ki her $x \in K$'nin bunlardan birine uzaklığı en çok $\varepsilon$'dur. Büyük $j$ için bütün $i$'lerde $|f_j(z_i) - f(z_i)| \le \varepsilon$ olur. O zaman $x \in K$ ve yakın bir $z_i$ noktası için
$$ |f_j(x) - f(x)| \le |f_j(x) - f_j(z_i)| + |f_j(z_i) - f(z_i)| + |f(z_i) - f(x)| \le (2L + 1) \varepsilon . $$

Türevler yakınsamak zorunda değildir. Doğru üzerindeki $f_j(x) = \frac1j \sin(jx)$ fonksiyonları $1$ sabitine sahiptir ve $0$'a yakınsar. $f_j'(x) = \cos(jx)$ hemen her yerde $0$'a yakınsasaydı, @thm:mct-dominated gereğince $\int_0^{2\pi} \cos^2(jx) \, dx \to 0$ olurdu. Ama bu integral her $j$ için $\pi$'dir.
:::

::: solution exr:lipf-modulus
$F(x) = \inf_{a \in A} \big( f(a) + \omega(d(x, a)) \big)$ olsun. Bir $a_0 \in A$'yı sabit tutalım. $\omega$ azalmayan olduğundan $\omega(d(a, a_0)) \le \omega \big( d(a, x) + d(x, a_0) \big) \le \omega(d(a, x)) + \omega(d(x, a_0))$ olur. Bu yüzden
$$ f(a) + \omega(d(x, a)) \ge f(a_0) - \omega(d(a, a_0)) + \omega(d(x, a)) \ge f(a_0) - \omega(d(x, a_0)) , $$
ve $F(x)$ bir gerçek sayıdır.

$x \in A$ için $a = x$ seçimi $F(x) \le f(x)$ verir, çünkü $\omega(0) = 0$. $f$ üzerindeki varsayım $f(a) + \omega(d(x, a)) \ge f(x)$ verir, bu yüzden $F(x) = f(x)$. $x, y \in X$ için $\omega(d(x, a)) \le \omega(d(x, y)) + \omega(d(y, a))$ olur. $f(a)$'yı ekleyin ve infimumu alın: $F(x) \le F(y) + \omega(d(x, y))$. $x$ ile $y$'nin yerlerini değiştirin.

Şimdi $\omega(t) = t^2$, $A = \{0, 1\}$, $f(0) = 0$ ve $f(1) = 1$ olsun. Veriler eşitsizliği sağlar. Bir genişleme için $|F(\frac12) - 0| \le \frac14$ ve $|1 - F(\frac12)| \le \frac14$, dolayısıyla $1 \le \frac12$ olurdu. Bu yanlıştır.
:::

::: solution exr:lipf-maxnorm
$A$'nın iki farklı noktasının farkı, işaret farkıyla, $(2, -2)$, $(2, 0)$ ya da $(0, 2)$'dir. Maksimum normunda her birinin uzunluğu $2$'dir. Üçgenin $y_1, y_2, y_3$ köşelerinin de birbirine uzaklığı $2$'dir. Bu yüzden $f$ bütün uzaklıkları korur ve $1$ sabitine sahiptir.

$A$'nın her noktasının $0$'a uzaklığı $1$'dir. $c$ sabitine sahip bir genişleme için, bütün $i$'lerde $|y - y_i| \le c$ olan bir $y$ noktası gerekir. $s$ üçgenin merkezi olsun; $|y_i - s| = \frac{2}{\sqrt3}$ olur. $\sum_i (y_i - s) = 0$ olduğundan
$$ 3c^2 \ge \sum_{i=1}^{3} |y - y_i|^2 = 3|y - s|^2 + \sum_{i=1}^{3} |y_i - s|^2 \ge 3 \cdot \tfrac43 = 4 . $$
Bu yüzden $c \ge \frac{2}{\sqrt3} > 1$. $y = s$ ile $\frac{2}{\sqrt3} = 1.1547\ldots$ sabiti mümkündür, bu yüzden en küçük sabit budur.
:::

::: solution exr:lipf-level
$Z = \{f = c\}$ olsun; bu, kapalı bir kümedir. @thm:lipf-rademacher ve @thm:ldiff-density gereğince hemen her $x \in Z$, $Z$'nin $f$'nin türevlenebilir olduğu bir yoğunluk noktasıdır. $x$ böyle bir nokta olsun ve bir $v$ birim vektörü için $Df(x) v \ne 0$ olduğunu varsayalım. O zaman öyle bir $\eta > 0$ ve birim vektörlerin öyle bir açık $V$ kümesi vardır ki $v \in V$ olur ve her $w \in V$ için $|Df(x) w| \ge \eta$ sağlanır. Küçük $s > 0$ ve bütün $w \in V$ için
$$ |f(x + sw) - c| \ge s|Df(x) w| - \tfrac{\eta}{2} s \ge \tfrac{\eta}{2} s > 0 . $$
Bu yüzden küçük $r$ için, $0 < s < r$ ve $w \in V$ olan $x + sw$ noktaları $Z$'de değildir. Bu noktalar $B(x, r)$'nin sabit, pozitif bir oranını doldurur. Bu, yoğunlukla çelişir. Bu yüzden $Df(x) = 0$.

İki $f$ ve $g$ Lipschitz dönüşümü için bunu $f - g$'ye ve $c = 0$'a uygulayın: $\{f = g\}$'nin hemen her noktasında $Df = Dg$ olur.
:::

::: solution exr:lipf-monotone
$E$, yakınında $\frac{|f(y) - f(x)|}{|y - x|}$ oranlarının sınırlı olmadığı $x \in (a, b)$ noktalarının kümesi olsun ve $M > 0$ olsun. Her $x \in E$ için $|f(y) - f(x)| > M|y - x|$ olan bir $y \in (a, b)$, $y \ne x$ vardır. $I_x$, uçları $x$ ve $y$ olan açık aralık olsun. @thm:ldiff-vitali-lemma, madde 2 gereğince bunların arasında sayılabilir çoklukta öyle ayrık $I_1, I_2, \dots$ aralıkları vardır ki $5I_j$ aralıkları bütün $I_x$'lerin birleşimini örter. Her $x$ için $I_x$ aralığı $5I_j$'lerden birinin içindedir. Bu yüzden onun $x$ ucu $5I_j$'nin kapanışındadır.

$f$ fonksiyonu azalmayandır ve $I_j$ boyunca $M|I_j|$'den fazla artar. Sonlu çoklukta ayrık aralığın birlikte artışı en çok $f(b) - f(a)$'dır. Dolayısıyla
$$ |E| \le \sum_j 5|I_j| \le \frac5M \sum_j M |I_j| \le \frac5M \big( f(b) - f(a) \big) . $$
Bu, bütün $M > 0$ için geçerlidir, bu yüzden $|E| = 0$. $(a, b)$'nin hemen her noktası, $U = (a, b)$ için @eq:lipf-stepanov-set ile verilen $S$ kümesindedir. @thm:lipf-stepanov gereğince $f$ hemen her yerde türevlenebilirdir.
:::

::: solution exr:lipf-convex
*Sınırlı.* $a \in \mathbb{R}^n$ ve $R > 0$ olsun. $B(a, R)$ yuvarı, merkezi $a$ olan kapalı bir küpün içindedir. Küpün her noktası, küpün $2^n$ köşesinin bir dışbükey bileşimidir. Bu yüzden küp üzerinde $f \le m$ olur; burada $m$, $f$'nin köşelerde aldığı en büyük değerdir. $x \in B(a, R)$ için $2a - x$ noktası da yuvardadır ve $f(a) \le \frac12 f(x) + \frac12 f(2a - x)$ olur. Bu yüzden $f(x) \ge 2f(a) - m$.

*Lipschitz.* $B(a, 2r)$ üzerinde $|f| \le m'$ olsun. $x \ne y$, $B(a, r)$'nin noktaları olsun; $\delta = |y - x|$ ve $z = y + \frac{r}{\delta}(y - x)$ olsun. O zaman $z \in B(a, 2r)$ ve $y = \frac{r}{r + \delta} x + \frac{\delta}{r + \delta} z$ olur. Dışbükeylik gereğince
$$ f(y) - f(x) \le \frac{\delta}{r + \delta} \big( f(z) - f(x) \big) \le \frac{2m'}{r} |y - x| . $$
$x$ ile $y$'nin yerlerini değiştirin. Bu yüzden $f$, $B(a, r)$ üzerinde $\frac{2m'}{r}$ sabitine sahiptir.

*Türevlenebilir.* Demek ki $f$ kompakt kümeler üzerinde Lipschitz'dir ve @thm:lipf-rademacher, $U = \mathbb{R}^n$ ile uygulanır.
:::

::: solution exr:lipf-touching
$s$, $Q$'nun kenarı olsun. $Q' \ne Q$, $z \in Q \cap Q'$ ortak noktası olan bir Whitney küpü olsun. @lem:lipf-whitney-cubes, madde 2 gereğince $Q'$'nün kenarı en az $\frac s4$'tür. Bu yüzden $Q'$, kenarı $\frac s4$ olan dyadik küplerin bir birleşimidir ve bunlardan biri, $P$, $z$'yi içerir. $P$ ile $Q$'nun içleri ayrıktır, çünkü $Q'$ ile $Q$'nun içleri ayrıktır.

Demek ki $P$, kenarı $\frac s4$ olan ve $Q$'ya dışarıdan değen dyadik küplerden biridir. Bunlar, $Q$'daki bu kenara sahip $4^n$ küple birlikte, kenarı $\frac{6s}{4}$ olan ve $6^n$ küp içeren bir küpü doldurur. Bu yüzden sayıları $6^n - 4^n$'dir. İki farklı Whitney küpünün içleri ayrıktır, bu yüzden farklı $P$ küpleri içerirler. Bu, sınırı verir. Düzlemde sınır $36 - 16 = 20$'dir.
:::

::: solution exr:lipf-random
*Sınır.* $a \in A$ olsun. O zaman $F^+(x) \le f(a) + L|x - a|$ ve $F^-(x) \ge f(a) - L|x - a|$ olur. Bu yüzden bütün $a \in A$ için $F^+(x) - F^-(x) \le 2L|x - a|$ olur. Sonlu $A$ kümesi için en küçük $|x - a|$, $d(x, A)$'dır.

$f$ fonksiyonu $1$ sabitine sahiptir, çünkü bir uzaklıktır. Paketin testi, sabit bir rastgele nokta listesi kullanır. Noktadan sonra üç basamağa yuvarlanmış olarak şu sayıları verir.

| $k$ | verilerin sabiti | en büyük $F^+ - F^-$ | ortalamanın en büyük hatası |
| --- | --- | --- | --- |
| $10$ | $0.840$ | $0.732$ | $0.285$ |
| $40$ | $1.000$ | $0.429$ | $0.213$ |
| $160$ | $1.000$ | $0.192$ | $0.095$ |
| $640$ | $1.000$ | $0.120$ | $0.060$ |

@sec:lipf-computing kısmında gösterildiği gibi, hata hiçbir zaman açıklığın yarısından büyük değildir ve son üç satırda bu sınıra yakındır. İlk satırdan son satıra nokta sayısı $64$ katına çıkar, bu yüzden bir noktanın verilere tipik uzaklığı yaklaşık $8$'de birine iner. Açıklık $6.1$ çarpanıyla küçülür. İlk satır bir tehlikeyi gösterir. $L$ için verilerin sabiti olan $0.840$'ı alırsanız, $f$ fonksiyonunun kendisi bu sabite sahip bir genişleme değildir. Başka rastgele noktalar başka sayılar verir.
:::

::: solution exr:lipf-dense-poles
*Bir kutup.* $\varphi$ fonksiyonu $|x| \ge 1$ için $0$'dır ve $0$ dışında süreklidir; $\int |\varphi|^2$ de sonludur, çünkü $\varphi$, $\frac{1}{|x|}$'in her kuvvetinden daha yavaş büyür. $n = 2$ ile @eq:lipf-pole-energy gereğince $\int |\nabla \varphi|^2 = 2\pi$ olur. $\nabla \varphi$ fonksiyonu zayıf gradyandır. Bir $\psi$ test fonksiyonu için $\{\varepsilon < |x| < 1\}$ üzerinde kısmi integrasyon yapın. $|x| = 1$ üzerindeki sınır terimi $0$'dır, çünkü orada $\varphi = 0$. $|x| = \varepsilon$ üzerindeki terim en çok $2\pi\varepsilon \, \varphi(\varepsilon) \sup |\psi|$'dir ve bu $0$'a yakınsar. @ex:esb-loglog ile karşılaştırın. Bu yüzden $\varphi \in W^{1,2}(\mathbb{R}^2)$.

*Toplam.* Bütün $\varphi(\cdot - q_j)$ fonksiyonlarının $W^{1,2}(\mathbb{R}^2)$'deki normu aynı $c$ sayısıdır. $k < l$ için kısmi toplamlar $\lVert u_l - u_k \rVert \le \sum_{j > k} 2^{-j} c = 2^{-k} c$ eşitsizliğini sağlar. Uzay tamdır (@thm:esb-complete), bu yüzden $u_k$, $W^{1,2}(\mathbb{R}^2)$'de bir $u$ fonksiyonuna yakınsar.

*Sınırsız.* Bütün terimler en az $0$'dır. $u_k$'nin bir alt dizisi hemen her yerde $u$'ya yakınsar, bu yüzden her $j$ için hemen her yerde $u \ge 2^{-j} \varphi(\cdot - q_j)$ olur. Hemen her yerde $v = u$ olsun. $B$ bir açık yuvar ve $T > 0$ olsun. $B$, en az bir $q_j$ içerir. $x \to 0$ için $\varphi(x) \to \infty$ olduğundan, öyle bir $\delta > 0$ vardır ki $B(q_j, \delta) \subset B$ ve $0 < |x - q_j| < \delta$ için $2^{-j} \varphi(x - q_j) > T$ olur. Bu yüzden $B(q_j, \delta)$'nın hemen her noktasında $v > T$ olur. Dolayısıyla $v$, $B$ üzerinde sınırlı değildir.
:::

::: solution exr:lipf-sequence
*Kısım 1, gereklilik.* $g$ problemdeki gibiyse $c_j = g(a_j) \to g(0)$ olur. Ortalama değer teoremi gereğince $a_{j+1} < \xi_j < a_j$ olmak üzere $s_j = g'(\xi_j)$ olur. Bu yüzden $s_j \to g'(0)$.

*Kısım 1, yeterlilik.* $c_j \to c$ ve $s_j \to s$ olsun. $F = \{0\} \cup \{a_1, a_2, \dots\}$ olsun; bu, kompakt bir kümedir. $f(a_j) = c_j$, $f(0) = c$, $L(a_j) = s_j$ ve $L(0) = s$ alalım. $F$'nin tek yığılma noktası $0$'dır, bu yüzden $f$ ve $L$ süreklidir. $i < j$ için $f$'nin $a_i$ ile $a_j$ arasındaki eğimi, $s_i, \dots, s_{j-1}$ sayılarının $a_l - a_{l+1}$ ağırlıklarıyla bir ortalamasıdır. $j \to \infty$ için $a_i$ ile $0$ arasındaki eğim, böyle ortalamaların bir limitidir.

$\varepsilon > 0$ olsun. $j \ge k$ için $|s_j - s| \le \varepsilon$ olacak şekilde bir $k$ seçin. $F \cap [0, a_k]$'nin iki noktası için eğim $s$'den en çok $\varepsilon$ kadar farklıdır; $L$'nin değerleri için de aynısı geçerlidir. Bu yüzden böyle bir ikili için @eq:lipf-whitney-condition içindeki oran en çok $2\varepsilon$'dur. Bir ikilinin $i < k$ olan bir $a_i$ noktası varsa, uzaklığı en az $l < k$ olan $a_l - a_{l+1}$ sayılarının en küçüğü kadardır. Daha küçük $t$ için böyle ikili yoktur ve $\rho_F(t) \le 2\varepsilon$ olur. @thm:lipf-whitney gereğince $F$ üzerinde $g = f$ olan bir $g \in C^1(\mathbb{R})$ fonksiyonu vardır.

*Kısım 2.* Azalan sırada noktalar $a_{2i-1} = 2^{-i} + 8^{-i}$ ve $a_{2i} = 2^{-i}$'dir, çünkü $2^{-i-1} + 8^{-i-1} < 2^{-i}$. Çift $j$ için $\frac{c_j}{a_j} = 0$, $j = 2i - 1$ için ise $\frac{c_j}{a_j} \le \frac{8^{-i}}{2^{-i}} = 4^{-i}$ olur. Bu yüzden $\frac{c_j}{a_j} \to 0$ ve verilerin $0$ noktasındaki türevi $0$'dır. Ama $s_{2i-1} = \frac{8^{-i}}{8^{-i}} = 1$ ve $s_{2i} < 0$ olur, çünkü nokta $a_{2i}$'den $a_{2i+1}$'e inerken değer $0$'dan $8^{-i-1}$'e çıkar. Bu yüzden eğimler yakınsamaz ve böyle bir $g$ fonksiyonu yoktur.
:::

::: solution exr:lipf-mixed
*İç noktası olmayan kapalı bir küme.* Her $J$ açık aralığında, hiçbir aralık içermeyen pozitif ölçülü bir kompakt küme vardır. Uzunluğu $l > 0$ olan bir $J' \subset J$ kompakt aralığı alın ve her $j$ için $J'$'nden, $q_j$ rasyonel sayısı çevresinde uzunluğu $2^{-j-1} l$ olan bir açık aralık çıkarın. Çıkarılan kümenin ölçüsü en çok $\frac l2$'dir.

*Kümeler.* $I_1, I_2, \dots$, uçları rasyonel olan açık aralıklar olsun. Birbiri ardına $A_1, B_1, A_2, B_2, \dots$ kompakt kümelerini seçeriz; hepsi pozitif ölçülü, iç noktasız ve ayrıktır, ayrıca $A_j, B_j \subset I_j$ olur. Bu mümkündür. Daha önce seçilmiş sonlu çokluktaki kümenin birleşimi kapalıdır ve hiçbir aralık içermez. Bu yüzden $I_j$ içindeki tümleyeni açıktır ve boş değildir; bir açık aralık içerir ve bir sonraki kümeyi bu aralıkta buluruz.

*Fonksiyon.* $E = \bigcup_j A_j$ olsun; $E$ üzerinde $h = 1$, $\mathbb{R} \setminus E$ üzerinde $h = -1$ olsun ve $f(x) = \int_0^x h(s) \, ds$ olsun. O zaman $f$, $1$ sabitine sahiptir ve @thm:ldiff-ftc gereğince hemen her yerde $f' = h$ olur. Her açık aralık en az bir $I_j$ içerir. Bu yüzden $h = 1$ olan $A_j$'yi ve $h = -1$ olan $B_j$'yi içerir, çünkü $B_j$ bütün $A_i$ kümelerinden ayrıktır.
:::

::: solution exr:lipf-lean
İspat @thm:lipf-mcshane ispatını izler. İlk adım, `one` adı verilen $F(x) \le F(y) + L \, d(x, y)$ eşitsizliğidir. `IsGLB` sözcüğü iki bilgi verir: `(hF x).1`, `F x`'in bir alt sınır olduğunu, `(hF x).2` ise en büyük alt sınır olduğunu söyler.

```lean
import Mathlib.Topology.MetricSpace.Basic
import Mathlib.Tactic.Linarith

variable {X : Type*} [PseudoMetricSpace X]

/-- The largest extension, from a greatest lower bound. -/
theorem largest_extension {A : Set X} {f F : X → ℝ} {L : ℝ} (hL : 0 ≤ L)
    (hf : ∀ a ∈ A, ∀ b ∈ A, |f a - f b| ≤ L * dist a b)
    (hF : ∀ x, IsGLB ((fun a => f a + L * dist x a) '' A) (F x)) :
    (∀ a ∈ A, F a = f a) ∧ (∀ x y, |F x - F y| ≤ L * dist x y) ∧
      ∀ G : X → ℝ, (∀ a ∈ A, G a = f a) → (∀ x y, |G x - G y| ≤ L * dist x y) →
        ∀ x, G x ≤ F x := by
  have one : ∀ x y, F x ≤ F y + L * dist x y := by
    intro x y
    have h : F x - L * dist x y ≤ F y := by
      apply (hF y).2
      rintro _ ⟨a, ha, rfl⟩
      have h1 : F x ≤ f a + L * dist x a := (hF x).1 ⟨a, ha, rfl⟩
      have h2 := mul_le_mul_of_nonneg_left (dist_triangle x y a) hL
      rw [mul_add] at h2
      change F x - L * dist x y ≤ f a + L * dist y a
      linarith
    linarith
  refine ⟨?_, ?_, ?_⟩
  · intro a ha
    apply le_antisymm
    · have h : F a ≤ f a + L * dist a a := (hF a).1 ⟨a, ha, rfl⟩
      simpa using h
    · apply (hF a).2
      rintro _ ⟨b, hb, rfl⟩
      have h := (abs_le.1 (hf a ha b hb)).2
      change f a ≤ f b + L * dist a b
      linarith
  · intro x y
    have h1 := one x y
    have h2 := one y x
    rw [dist_comm y x] at h2
    exact abs_le.2 ⟨by linarith, by linarith⟩
  · intro G hG hGL x
    apply (hF x).2
    rintro _ ⟨a, ha, rfl⟩
    have h := (abs_le.1 (hGL x a)).2
    rw [hG a ha] at h
    change G x ≤ f a + L * dist x a
    linarith
```

`hF` varsayımı infimumun yerini tutar. Mathlib'de alt sınırı olmayan bir kümenin infimumu $0$'dır, bu yüzden `sInf` ile önce sayıların alttan sınırlı olduğunu ispatlamanız gerekirdi. Boş bir $A$ kümesi için hiçbir `F x` gerçek sayısı en büyük alt sınır değildir ve varsayım bu durumu dışarıda bırakır.
:::

::: solution exr:lipf-c11
*Fonksiyon.* Veriler için $\rho_K(t) \le Mt$ olur ve $L$ süreklidir. İlk eşitsizlik gereğince $f$ fonksiyonu da süreklidir. Bu yüzden @thm:lipf-whitney, $F$ üzerinde $g = f$ ve $\nabla g = L$ olan bir $g \in C^1(\mathbb{R}^n)$ verir. $F = \mathbb{R}^n$ ise $\nabla g = L$, $M$ sabitine sahiptir. Aksi hâlde @eq:lipf-whitney-extension içindeki fonksiyonu kullanırız. Aşağıda $C_1, C_2, \dots$ yalnızca $n$'ye bağlıdır.

*Polinomlar.* $b, c \in F$ için Adım 1'in formülü şunu verir:
$$ |P_b(x) - P_c(x)| \le M|b - c| \, \big( |b - c| + |x - b| \big) , \qquad |\nabla P_b - \nabla P_c| \le M|b - c| . $$
$x \in U$ olsun, $d = d(x, F)$ olsun ve $b$, $x$'in $F$'deki bir en yakın noktası olsun. $x \in Q^*$ ise $|x - p_Q| \le 6d$ ve $|p_Q - b| \le 7d$ olur. Bu yüzden
$$ |P_{p_Q}(x) - P_b(x)| \le 7Md \cdot 13d = 91 Md^2 , \qquad |L(p_Q) - L(b)| \le 7Md . $$

*$U$'da ikinci türevler.* $P_{p_Q} - P_b$ fonksiyonları afindir ve $\sum_Q \varphi_Q = 1$'in türevleri $0$'dır. Bu yüzden $x$'te şu geçerlidir:
$$ \partial_i \partial_k g = \sum_Q \Big( \partial_i \partial_k \varphi_Q \, (P_{p_Q} - P_b) + \partial_i \varphi_Q \, \partial_k (P_{p_Q} - P_b) + \partial_k \varphi_Q \, \partial_i (P_{p_Q} - P_b) \Big) $$
En çok $3 \cdot 2^n$ terim $0$'dan farklıdır. @eq:lipf-partition-bound gereğince toplam en çok $C_1 \big( d^{-2} \cdot Md^2 + d^{-1} \cdot Md \big) = 2C_1 M$'dir. Bu yüzden $U$'da $|D^2 g| \le C_2 M$ olur.

*$F$'nin noktaları.* @eq:lipf-whitney-gradient eşitliğinden, ilk toplamda $L(b)$ çıkarılarak, $|\nabla g(x) - L(b)| \le 7Md + C_3 \, d^{-1} \cdot Md^2 = C_4 Md$ elde edilir. $a \in F$ olsun. O zaman $d \le |x - a|$ ve $|b - a| \le |b - x| + |x - a| \le 2|x - a|$ olur. Bu yüzden
$$ |\nabla g(x) - \nabla g(a)| \le C_4 Md + M|b - a| \le (C_4 + 2) M|x - a| . $$
$x \in F$ için bu, varsayım gereğince geçerlidir.

*İki nokta.* $x, y \in \mathbb{R}^n$ olsun. $x$'ten $y$'ye giden doğru parçası $U$'nun içindeyse, ortalama değer teoremi gereğince $|\nabla g(x) - \nabla g(y)| \le C_2 M|x - y|$ olur. Aksi hâlde doğru parçası bir $a \in F$ noktası içerir ve
$$ |\nabla g(x) - \nabla g(y)| \le (C_4 + 2) M \big( |x - a| + |a - y| \big) = (C_4 + 2) M|x - y| . $$
Bu yüzden $\nabla g$, $C = \max(C_2, C_4 + 2)$ olmak üzere $CM$ sabitine sahiptir.

*Gereklilik.* $g \in C^1(\mathbb{R}^n)$ olsun ve $\nabla g$, $M'$ sabitine sahip olsun. $F$ üzerinde $f = g$ ve $L = \nabla g$ olsun. O zaman $|L(b) - L(a)| \le M'|b - a|$ olur ve
$$ |g(b) - g(a) - \nabla g(a) \cdot (b - a)| = \Big| \int_0^1 \big( \nabla g(a + t(b - a)) - \nabla g(a) \big) \cdot (b - a) \, dt \Big| \le M'|b - a|^2 \int_0^1 t \, dt = \tfrac{M'}{2} |b - a|^2 . $$
Bu yüzden @eq:lipf-c11, $M = M'$ ile geçerlidir.
:::

---
title: "Kuazi doğrusal denklemler"
source: content/N9-partial-differential-equations/02-transport-characteristics/03-pfo-quasilinear.md
source_hash: "dd0e1ad2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katsayılar bilinmeyen fonksiyona da bağlı olsun. $x \in \mathbb{R}^n$ olmak üzere $u(x)$ için birinci mertebeden kuazi doğrusal bir denklem (@def:pcl-order-linear) şudur:
$$ \sum_{i=1}^{n} a_i(x, u) \, u_{x_i} = c(x, u) . $$ {#eq:pfo-quasilinear}
Zaman burada özel değildir; $x_i$ değişkenlerinden biri olabilir. $a = (a_1, \dots, a_n)$ yazarız. $a$ ve $c$, bir $W \subseteq \mathbb{R}^n \times \mathbb{R}$ açık kümesi üzerinde $C^1$ sınıfından olsun.

$a(x, u)$ yönü, $u$ bilinmeden önce bilinmez. Bu yüzden noktayı ve değeri birlikte izleriz.

::: definition def:pfo-characteristic-system (Karakteristik sistem)
@eq:pfo-quasilinear denkleminin [karakteristik sistem]{.idx}i şu otonom sistemdir:
$$ x' = a(x, z) , \qquad z' = c(x, z) $$ {#eq:pfo-system}
burada $(x(s), z(s)) \in W$'dir.
:::

::: lean def:pfo-characteristic-system
:::

::: lemma lem:pfo-graph (Çözümler karakteristiklerden oluşur)
$u$, bir $N \subseteq \mathbb{R}^n$ açık kümesi üzerinde @eq:pfo-quasilinear denkleminin bir $C^1$ çözümü ve $x(s)$, $N$'de $x' = a(x, u(x))$'in bir çözümü olsun. O zaman $(x(s), u(x(s)))$ karakteristik sistemi çözer.
:::

::: proof
$z(s) = u(x(s))$ olsun. O zaman $x' = a(x, z)$ ve $z' = \sum_i u_{x_i}(x) \, a_i(x, u(x)) = c(x, u(x)) = c(x, z)$ olur.
:::

::: lean lem:pfo-graph
:::

Geometrik olarak, $\mathbb{R}^{n+1}$'deki $(a, c)$ vektörü, $u$'nun grafiğine her noktasında teğettir. Grafik, sistemin çözümlerinden dokunmuş bir yüzeydir. Onu kurmak için, @fig:pfo-characteristics-3d içindeki resimde olduğu gibi, bilinen noktalardan oluşan bir eğri alın ve sistemin onu taşımasını sağlayın.

::: figure fig:pfo-characteristics-3d {fig=n9-pfo-characteristics-3d width=0.8}
$0 \le t \le 1.2$ için, $u(x, 0) = \frac{1}{1 + x^2}$ ile $u_t + uu_x = 0$'ın çözümünün grafiği. Kalın eğri başlangıç eğrisidir. İnce doğrular karakteristiklerdir: her biri yüksekliğini korur ve yüksek olanlar $x$'te daha hızlı ilerler.
:::

## Bir yüzey üzerindeki veriler

$u$'nun değerleri $n - 1$ boyutlu bir yüzey üzerinde verilsin. Yüzeyi, bir $V \subseteq \mathbb{R}^{n-1}$ açık kümesi üzerinde bir $C^1$ $\gamma \colon V \to \mathbb{R}^n$ dönüşümüyle, değerleri ise bir $C^1$ $g \colon V \to \mathbb{R}$ fonksiyonuyla betimleriz; burada $(\gamma(y), g(y)) \in W$'dir. Şunu sağlayan bir $u$ arıyoruz:
$$ u(\gamma(y)) = g(y) . $$ {#eq:pfo-data}
$n = 2$ için bu, tek bir $y$ parametresi olan bir eğridir.

::: definition def:pfo-noncharacteristic (Karakteristik olmayan veriler)
@eq:pfo-quasilinear için $(\gamma, g)$ verilerine $y_0 \in V$'de **karakteristik olmayan** (noncharacteristic) veriler denmesinin koşulu, sütunları aşağıdakiler olan $n \times n$ matrisin
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; a\big( \gamma(y_0), g(y_0) \big) $$
tersinir olmasıdır.
:::

::: lean def:pfo-noncharacteristic
:::

Demek ki ilk $n - 1$ sütun yüzeyin teğet uzayını gerer ve $a$ yönü bu uzayın dışını gösterir. $g(y_0)$ değeri koşulun bir parçasıdır, çünkü $a$ ona bağlıdır. Birinci mertebeden doğrusal bir denklem için, @def:pcl-characteristic-surface anlamında karakteristik olan bir yüzey, teğet uzaylarının hepsi $a$'yı içeren bir yüzeydir.

@fig:pfo-noncharacteristic içindeki resim, çözümleri $\frac12$ eğimli doğrular üzerinde sabit olan $u_x + \frac12 u_y = 0$ için neyin bozulabileceğini gösteriyor. Bu doğruları kesen bir eğri, her birine bir değer verir. Bunlardan birini izleyen bir eğri ise bir doğruya birçok değer verir, ötekilere hiç değer vermez.

::: figure fig:pfo-noncharacteristic {fig=n9-pfo-noncharacteristic width=0.95}
$u_x + \frac12 u_y = 0$'ın karakteristik doğruları. (a) Kalın eğri, buluştuğu her doğruyu bir kez ve doğrununkinden farklı bir yönde keser. Demek ki değerleri $u$'yu bu doğrular üzerinde belirler. (b) Kalın eğri, doğrulardan biridir. Değerleri sabit olmak zorundadır ve öteki doğrular üzerindeki $u$ hakkında hiçbir şey söylemez.
:::

::: theorem thm:pfo-local (Yerel varlık ve teklik) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation"}
$n \ge 2$ olsun; $a$ ve $c$, $W \subseteq \mathbb{R}^n \times \mathbb{R}$ açık kümesi üzerinde $C^1$ sınıfından olsun; $\gamma \colon V \to \mathbb{R}^n$ ve $g \colon V \to \mathbb{R}$, $V \subseteq \mathbb{R}^{n-1}$ açık kümesi üzerinde $C^1$ sınıfından olsun ve $y \in V$ için $(\gamma(y), g(y)) \in W$ olsun. Veriler $y_0 \in V$'de karakteristik olmasın. O zaman, $y_0 \in V_0$ olan bir $V_0 \subseteq V$ açık kümesi ve $\gamma(V_0) \subseteq N$ olan bir $N \subseteq \mathbb{R}^n$ açık kümesi vardır ki tek bir $C^1$ $u \colon N \to \mathbb{R}$ fonksiyonu, $(x, u(x)) \in W$ olmak üzere $N$'de @eq:pfo-quasilinear denklemini ve bütün $y \in V_0$ için $u(\gamma(y)) = g(y)$'yi sağlar.
:::

::: proof
İspatın dört adımı vardır.

1. Karakteristik sistemi her veri noktasından başlayarak çözün.
2. Bu yolla ulaşılan $x$ noktalarının bir komşuluğu doldurduğunu ters fonksiyon teoremiyle gösterin.
3. $u$'yu orada tanımlayın ve denklemi kontrol edin.
4. İkinci bir çözümün karakteristiklerini izleyerek tekliği ispatlayın.

Adım 1. $y \in V$ için $s \mapsto (X(y, s), Z(y, s))$, @eq:pfo-system sisteminin $X(y, 0) = \gamma(y)$ ve $Z(y, 0) = g(y)$ olan maksimal çözümü olsun. $C^1$ sınıfından bir alanın akışı, açık tanım kümesinde $C^1$ sınıfındandır (@cor:dep-ck). $(\gamma(y), g(y))$ başlangıç noktası $y$'nin bir $C^1$ fonksiyonudur. Demek ki $X$ ve $Z$, $V \times \{0\}$'ı içeren bir açık küme üzerinde $C^1$ sınıfındandır.

Adım 2. $X(y, 0) = \gamma(y)$ ve $X_s = a(X, Z)$ olduğundan, $X$'in $(y_0, 0)$'daki türevi @def:pfo-noncharacteristic tanımındaki matristir ve bu matris tersinirdir. @thm:inverse-function gereğince $X$, $(y_0, 0)$ çevresindeki bir açık kümeyi, $C^1$ bir tersle, birebir olarak bir açık kümenin üzerine gönderir. Bu açık küme, $V_0$ $y_0$ çevresinde bir açık yuvar olmak üzere bir $B = V_0 \times (-\varepsilon, \varepsilon)$ çarpımını içerir. $N = X(B)$ olsun. Ters sürekli olduğundan $N$ açıktır ve $\gamma(V_0) = X(V_0 \times \{0\})$'ı içerir.

Adım 3. $x \in N$ için $(y, s) \in B$, $X(y, s) = x$ olan nokta ve $u(x) = Z(y, s)$ olsun. O zaman $u$, $C^1$ sınıfındandır, $(x, u(x)) \in W$'dir ve $y \in V_0$ için $u(\gamma(y)) = Z(y, 0) = g(y)$ olur. $u(X(y, s)) = Z(y, s)$'nin $s$'ye göre türevini alın:
$$ \sum_i u_{x_i}(X) \, a_i(X, Z) = c(X, Z) , \qquad Z = u(X) . $$
Bu, $X(y, s)$ noktasındaki @eq:pfo-quasilinear denklemidir ve $N$'nin her noktası bu biçimdedir.

Adım 4. $v$, teoremdeki özelliklere sahip ikinci bir çözüm olsun. $y \in V_0$ sabit olsun. $x \mapsto a(x, v(x))$ alanı $N$ üzerinde $C^1$ sınıfındandır. $x(s)$, $J$ aralığı üzerinde, $N$'de $x' = a(x, v(x))$'in $x(0) = \gamma(y)$ olan maksimal çözümü olsun. @lem:pfo-graph gereğince $(x(s), v(x(s)))$ karakteristik sistemi çözer ve $s = 0$'da $(\gamma(y), g(y))$'dir. Teklik gereğince (@lem:exu-uniqueness) şu elde edilir:
$$ x(s) = X(y, s) , \quad v(x(s)) = Z(y, s) \qquad \text{şunlar için: } s \in J \cap (-\varepsilon, \varepsilon) . $$ {#eq:pfo-second}
$J$'nin $0 < s_1 < \varepsilon$ olan bir $s_1$'de bittiğini varsayın. @eq:pfo-second gereğince $x(s)$, $0 \le s < s_1$ için, $N$'nin kompakt bir alt kümesi olan $X(\{y\} \times [0, s_1])$ kümesinde kalır. Bu, @thm:exu-blowup ile çelişir. Öteki uç için de durum aynıdır, dolayısıyla $J \supseteq (-\varepsilon, \varepsilon)$ olur. Buradan bütün $(y, s) \in B$ için $v(X(y, s)) = Z(y, s) = u(X(y, s))$, yani $N$ üzerinde $v = u$ çıkar.
:::

İspat aynı zamanda yöntemdir: sistemi çözün, $x = X(y, s)$'yi $(y, s)$ için çözün ve sonucu $Z$'de yerine koyun.

Teorem iki nedenle yereldir. Eğriler $W$'den çıkabilir ya da patlayabilir ve $X$ dönüşümü birebir olmaktan çıkabilir. @sec:pfo-breaking ikincisini inceler.

::: example ex:pfo-euler (Homojen fonksiyonlar)
$k$ bir gerçek sayı olsun ve orijini çıkarılmış düzlemde, $C^1$ sınıfından ve $2\pi$ periyotlu $g$ ile şunu ele alın:
$$ xu_x + yu_y = ku , \qquad u(\cos \theta, \sin \theta) = g(\theta) , $$
Karakteristik sistem $x' = x$, $y' = y$, $z' = kz$'dir ve çözümü şudur:
$$ (x, y) = e^s (\cos \theta, \sin \theta) , \qquad z = e^{ks} g(\theta) . $$
Veriler her $\theta$'da karakteristik olmayan verilerdir, çünkü $(x, y)$ yönü çembere diktir. Burada $r = e^s$'dir, dolayısıyla kutupsal koordinatlarda $u = r^k g(\theta)$ olur. Bunlar, $k$. dereceden [[homogeneous-function|homojen]] olan fonksiyonlardır. Demek ki denklem Euler özdeşliğidir (@prop:euler-homogeneous) ve karakteristikler orijinden çıkan ışınlardır. Yöntem, özdeşliği ve karşıtını bir seferde verir.
:::

::: example ex:pfo-implicit (Kapalı bir çözüm)
$n = 1$ olsun ve $a$ ile $g$, $\mathbb{R}$ üzerinde $C^1$ sınıfından olmak üzere $u(x, 0) = g(x)$ ile $u_t + a(u)u_x = 0$'ı ele alın. $(x, t)$ değişkenlerinde yön $(a(u), 1)$'dir ve veri eğrisi $\gamma(\xi) = (\xi, 0)$'dır. $\det \begin{pmatrix} 1 & a \\ 0 & 1 \end{pmatrix} = 1$ determinantı hiçbir zaman $0$ değildir, dolayısıyla veriler her noktada karakteristik olmayan verilerdir. $x' = a(z)$, $t' = 1$, $z' = 0$ sistemi şunu verir:
$$ x = \xi + a(g(\xi)) t , \qquad u = g(\xi) . $$ {#eq:pfo-lines}
$\xi = x - a(u)t$ olduğundan çözüm, $u = g(x - a(u)t)$ kapalı denklemini sağlar. $a(u) = u$ ve $g(x) = x$ için onu çözebiliriz: $u = x - ut$'dir, dolayısıyla $u = \frac{x}{1 + t}$ olur. $g(x) = -x$ için $u = -\frac{x}{1 - t}$ buluruz; bu, yalnızca $t < 1$ için bir çözümdür.
:::

Şimdi verilerin $y_0$'da karakteristik olduğunu, $\partial\gamma/\partial y_j(y_0)$ sütunlarının bağımsız olduğunu ve $\gamma(y_0)$ yakınında bir $C^1$ çözüm bulunduğunu varsayın. O zaman bazı $\lambda_j$ sayılarıyla $y_0$'da $a = \sum_j \lambda_j \, \partial\gamma/\partial y_j$'dir ve dolayısıyla şu elde edilir:
$$ c = \nabla u \cdot a = \sum_j \lambda_j \, \nabla u \cdot \frac{\partial \gamma}{\partial y_j} = \sum_j \lambda_j \frac{\partial g}{\partial y_j}(y_0) . $$
Bu, veriler üzerinde bir koşuldur. Koşul sağlanmıyorsa hiçbir $C^1$ çözüm yoktur. Veriler her noktada karakteristikse ve koşul sağlanıyorsa, sonsuz sayıda çözüm bulunabilir (@exr:pfo-characteristic-data).

::: check chk:pfo-quasilinear
1. $u_x + uu_y = -u$'nun karakteristik sistemini yazın ve onu çözün.
2. $yu_x + xu_y = 0$ için, veriler $y = 1$ doğrusunun hangi noktalarında karakteristik olmayan verilerdir? $y = x$ doğrusunun hangi noktalarında?
3. $u_x + u_y = u^2$'yi $u(x, 0) = 1$ ile çözün. Çözüm nerede vardır?
:::

---
title: Düzgün sınırlılık
source: content/N3-real-analysis/09-baire/06-baire-uniform-boundedness.md
source_hash: "be4e74df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli fonksiyonlardan oluşan bir aile her noktada sınırlı olup yine de bir noktanın yakınındaki her aralıkta sınırsız olabilir. Baire teoremi bunun ne ölçüde olabileceğini sınırlar: tam bir uzayda, her noktada sınırlı olan bir aile bir yuvar üzerinde düzgün sınırlıdır. Doğrusal dönüşümlerde tek bir yuvar bütün aileyi sınırlamaya yeter. Bu, Banach ve Steinhaus teoremidir ve bazı sürekli fonksiyonların Fourier serilerinin ıraksadığını gösterir.

## Her noktada sınırlı, bir yuvar üzerinde sınırlı

::: proposition prop:baire-osgood (Osgood teoremi)
$X$ boş olmayan tam bir metrik uzay olsun ve $\mathcal{F}$, her $x \in X$ için $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ koşulunu sağlayan bir $X \to \mathbb{R}$ sürekli fonksiyonlar ailesi olsun. O zaman boş olmayan bir $B$ açık yuvarı ve her $f \in \mathcal{F}$ ve her $y \in B$ için $|f(y)| \le n$ olacak biçimde bir $n$ sayısı vardır. Bu tür yuvarların birleşimi $X$ içinde yoğundur.
:::

::: proof
$n \ge 1$ için $A_n = \{ x \in X : |f(x)| \le n \text{ her } f \in \mathcal{F} \text{ için} \}$ olsun. Bu küme, $\{ x : |f(x)| \le n \}$ kapalı kümelerinin kesişimidir, dolayısıyla kapalıdır. Varsayım gereğince her $x$ bir $n$ için $A_n$ içindedir, yani $X = \bigcup_n A_n$ olur. @cor:baire-category sonucunun 3. maddesi gereğince $\bigcup_n \operatorname{int} A_n$ kümesi yoğundur. Bu kümenin her noktasının çevresinde bir $A_n$ içinde kalan bir yuvar vardır ve bu yuvar üzerinde bütün $|f|$ değerleri en çok $n$'dir.
:::

Önerme, onu 1897'de bir aralık üzerindeki sürekli fonksiyon dizileri için ispatlayan Osgood'a aittir [@osgood1897]. Baire teoreminde olduğu gibi tamlık gereklidir. Aşağıdaki @ex:baire-c00 örneğindeki aile tam olmayan bir uzayda tanımlıdır; her noktada sınırlıdır ama hiçbir yuvar üzerinde sınırlı değildir.

## Banach ve Steinhaus teoremi

Doğrusal dönüşümlerde, bir yuvar üzerindeki sınır doğrusallık sayesinde bütün uzaya yayılır. Bölüm 7'deki sınırlı doğrusal dönüşümleri ve operatör normunu kullanırız (@def:nsp-bounded-operator, @def:nsp-operator-norm).

::: theorem thm:baire-uniform-boundedness (Düzgün sınırlılık ilkesi)
$V$ bir Banach uzayı, $W$ bir normlu uzay ve $(T_i)_{i \in I}$, $V \to W$ sınırlı doğrusal dönüşümlerinden oluşan bir aile olsun.

1. Her $x \in V$ için $\sup_{i} \lVert T_i x \rVert < \infty$ ise $\sup_{i} \lVert T_i \rVert < \infty$ olur.
2. $\sup_{i} \lVert T_i \rVert = \infty$ ise $\sup_{i} \lVert T_i x \rVert = \infty$ olan $x \in V$ noktalarının kümesi $V$ içinde rezidüeldir ve özellikle yoğundur.
:::

::: proof
$n \ge 1$ için $A_n = \{ x \in V : \lVert T_i x \rVert \le n \text{ her } i \in I \text{ için} \}$ olsun. $\big| \lVert T_i x \rVert - \lVert T_i y \rVert \big| \le \lVert T_i \rVert \, \lVert x - y \rVert$ olduğundan her $x \mapsto \lVert T_i x \rVert$ fonksiyonu süreklidir. Dolayısıyla $A_n$ kapalıdır. Şunu gösterelim: bir $A_n$ kümesi $r > 0$ olmak üzere bir $B(x_0, r)$ yuvarını içeriyorsa, her $i$ için $\lVert T_i \rVert \le 2n/r$ olur.

$\lVert u \rVert \le 1$ ve $0 < s < r$ olsun. O zaman $x_0$ ve $x_0 + su$ noktaları $B(x_0, r)$ içindedir, dolayısıyla $T_i$'nin doğrusallığından şu elde edilir:
$$ s \lVert T_i u \rVert = \lVert T_i(x_0 + su) - T_i x_0 \rVert \le n + n = 2n . $$
Böylece $\lVert T_i u \rVert \le 2n/s$ olur ve $s \to r$ alınırsa $\lVert T_i u \rVert \le 2n/r$ bulunur. Bu, $\lVert T_i \rVert$ normunu sınırlar.

1. Varsayım altında $V = \bigcup_n A_n$ olur ve @cor:baire-category gereğince bir $A_n$ kümesinin içi boş değildir. Yani bir $A_n$ bir yuvar içerir ve $\sup_i \lVert T_i \rVert \le 2n/r$ olur.
2. Normlar sınırsızsa hiçbir $A_n$ bir yuvar içermez. Yani her $A_n$ kapalı kümesinin içi boştur ve $A_n$ hiçbir yerde yoğun olmayan bir kümedir. $\sup_i \lVert T_i x \rVert < \infty$ olan noktalar, birinci kategoriden $\bigcup_n A_n$ kümesini oluşturur. Bu kümenin tümleyeni rezidüeldir ve @cor:baire-category gereğince yoğundur.
:::

::: lean thm:baire-uniform-boundedness
:::

Banach ve Steinhaus 2. maddeye tekilliklerin yoğunlaşması ilkesi adını verdi [@banachsteinhaus1927]. Normlar sınırsızsa kötü noktalar seyrek değil, tipiktir.

::: corollary cor:baire-pointwise-limit (Sınırlı doğrusal dönüşümlerin noktasal limitleri)
$V$ bir Banach uzayı, $W$ bir normlu uzay ve $T_k \colon V \to W$, her $x \in V$ için $T x = \lim_k T_k x$ limiti var olacak biçimde sınırlı doğrusal dönüşümler olsun. O zaman $T$ sınırlı bir doğrusal dönüşümdür ve $\lVert T \rVert \le \sup_k \lVert T_k \rVert < \infty$ olur.
:::

::: proof
Limit toplamlara ve katlara uyduğundan $T$ doğrusaldır. Yakınsak bir dizi sınırlıdır, dolayısıyla her $x$ için $\sup_k \lVert T_k x \rVert < \infty$ olur ve @thm:baire-uniform-boundedness gereğince $C = \sup_k \lVert T_k \rVert$ sonludur. O zaman $\lVert T x \rVert = \lim_k \lVert T_k x \rVert \le C \lVert x \rVert$ olur.
:::

::: lean cor:baire-pointwise-limit
:::

$V$ uzayının tamlığı gereklidir.

::: example ex:baire-c00 (Tam olmayan bir uzayda her noktada sınırlı bir aile)
$c_{00}$, yalnızca sonlu tanesi sıfırdan farklı olan gerçek sayı dizilerinin sup normuyla donatılmış uzayı olsun. Bu uzay tam değildir. $T_n x = n x_n$ olsun; bu, $|T_n x| \le n \lVert x \rVert_\infty$ olan bir $c_{00} \to \mathbb{R}$ doğrusal dönüşümüdür. $n$'inci terimi $1$, öbür terimleri $0$ olan $e_n$ dizisi için $|T_n e_n| = n$ olur, dolayısıyla $\lVert T_n \rVert = n$ olur. Sabit bir $x \in c_{00}$ için yeterince büyük her $n$ için $x_n = 0$ olduğundan $\sup_n |T_n x| < \infty$ olur. Aile her noktada sınırlıdır ama normları sınırsızdır. Aile her $B(x_0, r)$ yuvarı üzerinde de sınırsızdır: büyük $n$ için $x_0 + \tfrac{r}{2} e_n$ yuvarın içindedir ve $T_n$ orada $\tfrac{nr}{2}$ değerini alır.
:::

## Fourier serisi ıraksayan sürekli bir fonksiyon

$[-\pi, \pi]$ üzerinde sürekli bir $f$ fonksiyonunun Fourier katsayıları şunlardır:
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \cos kt \, dt , \qquad b_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \sin kt \, dt , $$
$f$'nin Fourier serisi $\tfrac{a_0}{2} + \sum_{k \ge 1} (a_k \cos kx + b_k \sin kx)$ serisidir. Bu serinin $x = 0$ noktasındaki kısmi toplamı şudur:
$$ S_n f(0) = \frac{a_0}{2} + \sum_{k=1}^n a_k = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(t) D_n(t) \, dt , \qquad D_n(t) = 1 + 2 \sum_{k=1}^n \cos kt . $$ {#eq:baire-dirichlet-kernel}
$D_n$ fonksiyonu Dirichlet çekirdeğidir. $2 \cos kt \sin \tfrac{t}{2} = \sin (k + \tfrac12) t - \sin (k - \tfrac12) t$ özdeşliği toplamı teleskopik yapar ve $0 < |t| \le \pi$ için $D_n(t) = \sin((n + \tfrac12) t)/\sin \tfrac{t}{2}$ verir.

$V$, $[-\pi, \pi]$ üzerinde $f(-\pi) = f(\pi)$ koşulunu sağlayan sürekli $f$ fonksiyonlarının maksimum normuyla donatılmış uzayı olsun. Bu uzay $C[-\pi, \pi]$ içinde kapalı bir alt uzaydır, dolayısıyla bir Banach uzayıdır. Her $n$ için $\varphi_n(f) = S_n f(0)$ dönüşümü $V$ üzerinde doğrusaldır.

::: proposition prop:baire-lebesgue-constants (Bir noktadaki kısmi toplamlar)
$\varphi_n \colon V \to \mathbb{R}$ doğrusal dönüşümü sınırlıdır ve şu geçerlidir:
$$ \lVert \varphi_n \rVert = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n(t)| \, dt \ge \frac{4}{\pi^2} \log(n + 1) . $$ {#eq:baire-lebesgue-constants}
:::

::: proof
$L_n = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$ olsun. @eq:baire-dirichlet-kernel eşitliğinden $|\varphi_n(f)| \le L_n \lVert f \rVert_\infty$ olur, dolayısıyla $\lVert \varphi_n \rVert \le L_n$ olur. Ters eşitsizlik için: $D_n$ sonlu tane noktada, yani $[-\pi, \pi]$ içindeki $2n$ sıfırında işaret değiştirir. $g$, $D_n$'nin işareti olsun; ancak bu sıfırların çevresindeki $2\eta$ uzunluğundaki aralıklarda $g$, $-1$'den $1$'e ya da tersine doğrusal olarak geçen sürekli bir fonksiyona dönüştürülsün. $D_n$ çift olduğundan $g \in V$ olur ve $\lVert g \rVert_\infty \le 1$ olur. $|D_n| \le 2n + 1$ olduğundan $|\varphi_n(g) - L_n| \le \tfrac{1}{2\pi} \cdot 2n \cdot 2\eta \cdot 2(2n + 1)$ olur ve bu, $\eta \to 0$ iken $0$'a yakınsar. Böylece $\lVert \varphi_n \rVert \ge L_n$ olur.

Alt sınır için $t \in [0, \pi]$ için $\sin \tfrac{t}{2} \le \tfrac{t}{2}$ eşitsizliğini, $D_n$'nin çift olmasını ve $u = (n + \tfrac12) t$ değişken değiştirmesini kullanın:
$$ \int_{-\pi}^{\pi} |D_n| = 2 \int_0^\pi \frac{|\sin (n + \frac12) t|}{\sin \frac{t}{2}} \, dt \ge 4 \int_0^\pi \frac{|\sin (n + \frac12) t|}{t} \, dt = 4 \int_0^{(n + \frac12)\pi} \frac{|\sin u|}{u} \, du . $$
$[(k - 1)\pi, k\pi]$ üzerinde integrali alınan fonksiyon en az $|\sin u|/(k\pi)$'dir ve bunun integrali $2/(k\pi)$'dir. $k = 1, \dots, n$ üzerinden toplayın:
$$ \int_{-\pi}^{\pi} |D_n| \ge \frac{8}{\pi} \sum_{k=1}^n \frac1k \ge \frac{8}{\pi} \log(n + 1) , $$
Son eşitsizlik, toplamın $\int_1^{n+1} dx/x$ ile karşılaştırılmasından gelir. $2\pi$'ye bölün.
:::

$L_n$ sayıları Lebesgue sabitleridir. $\log n$ gibi büyürler, dolayısıyla $\sup_n \lVert \varphi_n \rVert = \infty$ olur ve @thm:baire-uniform-boundedness teoreminin 2. maddesi uygulanır.

::: corollary cor:baire-fourier-divergence (Iraksayan bir Fourier serisi)
$f(-\pi) = f(\pi)$ olan ve Fourier serisinin $0$ noktasındaki kısmi toplamları sınırsız olan sürekli $f$ fonksiyonları, $V$ içinde rezidüel bir küme oluşturur. Özellikle, Fourier serisi $0$ noktasında ıraksayan sürekli bir fonksiyon vardır.
:::

İspat böyle bir fonksiyon için bir formül vermez ama bu fonksiyonların tipik olduğunu gösterir. Fourier analizi üzerine sonraki bir cilt, Fourier serilerinin ne zaman yakınsadığını inceler ve bu tür fonksiyonları elle kurar.

::: check chk:baire-uniform-boundedness
1. $T_n \colon \mathbb{R} \to \mathbb{R}$, $T_n x = n x$ olsun. Aile her noktada sınırlı mıdır?
2. @thm:baire-uniform-boundedness teoreminin ispatında $x_0 + su$ neden $B(x_0, r)$ yuvarının içindedir?
3. $D_1(t)$ ifadesini ve $L_1 = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |1 + 2 \cos t| \, dt$ değerini hesaplayın.
:::

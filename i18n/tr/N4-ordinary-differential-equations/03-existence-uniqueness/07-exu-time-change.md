---
title: Zaman değişimi ve ilk integraller
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/07-exu-time-change.md
source_hash: "8de521ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yörünge $W$ içinde bir eğridir ve zaman onun üzerindeki bir parametredir. Bu kısım ikisini birbirinden ayırır. Alanı pozitif bir fonksiyonla çarpmak hızı değiştirir ve yörüngeleri korur. Çözümler boyunca sabit olan bir fonksiyon ise yörüngeleri zamana hiç başvurmadan tanımlar. Bu iki fikir birlikte, düzlemsel bir sistemin yörüngelerini çoğu zaman sistemi çözmeden bulur.

## Hızı değiştirmek

::: proposition prop:exu-time-change (Pozitif bir çarpan yörüngeleri korur)
$\mathbf{f} \colon W \to \mathbb{R}^n$ ve $g \colon W \to (0, \infty)$ yerel Lipschitz olsun ve $\varphi$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin akışı olsun. $\mathbf{y}$, $J_g$ aralığında şu problemin maksimal çözümü olsun:
$$ \mathbf{y}' = g(\mathbf{y}) \, \mathbf{f}(\mathbf{y}) , \qquad \mathbf{y}(0) = \boldsymbol{\xi} , $$ {#eq:exu-time-changed}
$s(t) = \int_0^t g(\mathbf{y}(r)) \, dr$ olsun. O zaman $s$, $J_g$ aralığından $J(\boldsymbol{\xi})$ aralığına giden artan, birebir ve örten bir dönüşümdür ve her $t \in J_g$ için $\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$ olur. Yani iki sistemin yörüngeleri aynıdır ve hareket yönü de aynıdır.
:::

::: proof
$g\mathbf{f}$ çarpımı yerel Lipschitz'tir, çünkü kompakt bir küme üzerinde iki çarpan da sınırlı ve Lipschitz'tir. Bu yüzden $\mathbf{y}$ maksimal çözümü vardır. $s$ fonksiyonu $C^1$ sınıfındadır ve $s' = g(\mathbf{y}) > 0$ olduğundan kesin artandır. $J_g$ aralığını, $0$'ı içeren açık bir $I$ aralığının üzerine gönderir. $\tau \colon I \to J_g$ onun tersi olsun; $\tau'(\sigma) = 1/g(\mathbf{y}(\tau(\sigma)))$ olur. $\mathbf{z}(\sigma) = \mathbf{y}(\tau(\sigma))$ dönüşümü için zincir kuralı şunu verir:
$$ \mathbf{z}'(\sigma) = \mathbf{y}'(\tau(\sigma)) \, \tau'(\sigma) = g(\mathbf{z}) \, \mathbf{f}(\mathbf{z}) \cdot \frac{1}{g(\mathbf{z})} = \mathbf{f}(\mathbf{z}(\sigma)) , $$
ayrıca $\mathbf{z}(0) = \boldsymbol{\xi}$ olur. @thm:exu-maximal gereğince $I \subseteq J(\boldsymbol{\xi})$ ve $\mathbf{z}(\sigma) = \varphi_\sigma(\boldsymbol{\xi})$ elde ederiz. $\sigma = s(t)$ alınırsa bu, $\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$ demektir.

Ters kapsama için $J(\boldsymbol{\xi})$ üzerinde $\sigma \mapsto \varphi_\sigma(\boldsymbol{\xi})$ çözümünden başlayalım ve zamanı $1/g$ çarpanıyla değiştirelim. Aynı hesap, $\boldsymbol{\xi}$ noktasından geçen ve $I'$ aralığında tanımlı olan @eq:exu-time-changed sisteminin bir çözümünü verir. Ayrıca $J(\boldsymbol{\xi})$ aralığından $I'$ aralığına giden artan, birebir ve örten bir $\sigma \mapsto t(\sigma)$ dönüşümü verir; bu çözümün $t(\sigma)$ anındaki değeri $\varphi_\sigma(\boldsymbol{\xi})$ olur. @thm:exu-maximal gereğince $I' \subseteq J_g$ ve çözüm orada $\mathbf{y}$'dir. O zaman $\frac{d}{d\sigma} s(t(\sigma)) = g(\varphi_\sigma(\boldsymbol{\xi})) \cdot 1/g(\varphi_\sigma(\boldsymbol{\xi})) = 1$ olur, dolayısıyla $s(t(\sigma)) = \sigma$ ve $\sigma \in I$ bulunur. Yani $I = J(\boldsymbol{\xi})$ olur.
:::

Yeni zaman $s$, çözümün eski sistemin yörüngesi boyunca ne kadar ilerlediğini ölçer. $g$ büyükken yeni sistem hızlı, $g$ küçükken yavaş işler. Maksimal aralıklar değişir ama yörüngeler değişmez.

::: example ex:exu-bounded-speed (Her yörünge global bir akışa aittir)
$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ yerel Lipschitz olsun ve $g = 1/(1 + \lVert \mathbf{f} \rVert)$ olsun. O zaman $g$ pozitif ve yerel Lipschitz'tir ve $\lVert g\mathbf{f} \rVert < 1$ olur. @prop:exu-linear-growth, $a = 1$ ve $b = 0$ ile uygulanınca $\mathbf{y}' = g(\mathbf{y})\mathbf{f}(\mathbf{y})$ sisteminin bütün çözümlerinin her $t \in \mathbb{R}$ için var olduğunu verir. Önermeye göre yörüngeler $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin yörüngeleridir. $x' = x^2$ için yeni alan $x^2/(1 + x^2)$ olur. $x(0) = 1$ noktasından başlayan çözümü her zaman için $(0, \infty)$ yörüngesi üzerinde ilerler; eski çözüm ise aynı yörüngeyi $t = 1$ anından önce tüketir.
:::

Bu yüzden bir yörüngenin kapalı olup olmadığı ya da nereye gittiği gibi yörüngelerle ilgili bir soru hıza bağlı değildir. Patlama zamanı ya da periyot gibi zamanla ilgili bir soru ise hıza bağlıdır. Bölüm 11 ve 12, alanın yörüngelerini incelemeden önce alanı sadeleştirmek için bu serbestliği kullanır.

## İlk integraller

::: definition def:exu-first-integral (İlk integral)
$C^1$ sınıfından bir $H \colon W \to \mathbb{R}$ fonksiyonu şu koşulu sağlıyorsa $H$'ye $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ için bir **ilk integral** (first integral) denir:
$$ \nabla H(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) = 0 \qquad \text{şu noktaların her biri için: } \mathbf{x} \in W . $$ {#eq:exu-first-integral}
:::

::: lean def:exu-first-integral
:::

Bir $\mathbf{x}$ çözümü için zincir kuralı $\frac{d}{dt} H(\mathbf{x}(t)) = \nabla H(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = 0$ verir. Yani $H$ her çözüm boyunca sabittir ve her yörünge $H$'nin bir düzey kümesinde yer alır. Sabit bir fonksiyon da ilk integraldir ve hiçbir şey söylemez. Yararlı ilk integraller, düzey kümeleri düzlemde eğri, $\mathbb{R}^n$ içinde hiperyüzey olanlardır. Bölüm 1 bu fikre @sec:foe-exact kısmında rastlamıştı: tam diferansiyel denklemin, düzey kümeleri çözümler olan bir potansiyeli vardır. Mekanikte ilk integral çoğu zaman enerjidir.

Tanım bir zaman değişimi altında değişmez: $H$, $\mathbf{f}$ için bir ilk integralse her $g$ fonksiyonu için $g\mathbf{f}$ için de bir ilk integraldir. Bu yüzden ilk integrali, alanı sadeleştiren bir zaman değişiminden sonra arayabiliriz.

::: example ex:exu-pendulum-energy (Sarkacın enerjisi)
@eq:exu-pendulum sarkacı için $H(x_1, x_2) = \tfrac12 x_2^2 - \cos x_1$ olsun; bu, kinetik enerji ile potansiyel enerjinin toplamıdır. O zaman $\nabla H \cdot \mathbf{f} = (\sin x_1) x_2 + x_2(-\sin x_1) = 0$ olur. $H = c$ düzey kümesi, $x_2 = \pm\sqrt{2(c + \cos x_1)}$ olan noktaların kümesidir. @fig:exu-orbits içindeki resim düzey kümelerinin üç türünü gösterir. $-1 < c < 1$ için düzey kümesi, $(2k\pi, 0)$ denge noktalarının çevresindeki kapalı eğrilerden oluşur: sarkaç ileri geri salınır. $c > 1$ için düzey kümesi, eksenin üstünde ve altında iki eğriden oluşur ve bu eğriler boyunca $x_1$ her zaman için artar ya da azalır: sarkaç tepenin üzerinden geçer. $c = 1$ düzeyi, tepedeki $(\pm\pi, 0)$ denge noktalarını ve bunları birleştiren $x_2 = \pm 2\cos(x_1/2)$ eğrilerini içerir.
:::

::: figure fig:exu-orbits {fig=n4-exu-orbits width=0.9}
$x_1' = x_2$, $x_2' = -\sin x_1$ sarkacının yörüngeleri, $H = \tfrac12 x_2^2 - \cos x_1$ fonksiyonunun düzey kümeleri olarak. $c = -0.8, -0.4, 0.2, 0.7$ düzeyleri için kapalı yörüngeler, $(0, 0)$ ve $(\pm 2\pi, 0)$ denge noktalarını (noktalar) çevreler. $c = 1$ düzeyi (vurgulu), $(\pm\pi, 0)$ denge noktalarını (boş daireler) birleştirir. $c = 1.6$ ve $c = 3$ düzeyleri, üstteki ve alttaki dönmelerdir. Oklar zamanın yönünü gösterir: üst yarı düzlemde sağa doğru.
:::

Bir düzey kümesindeki kapalı eğri henüz periyodik bir çözüm vermez. Yörünge eğrinin üzerinde yer alır ama eğriyi tam dolanmadan durabilir. Eğri hiçbir denge noktası içermiyorsa Bölüm 11 yörüngenin eğrinin tamamı olduğunu ispatlar. O zaman çözüm başlangıç noktasına geri döner ve @exr:exu-periodic geri dönen bir çözümün periyodik olduğunu gösterir.

::: example ex:exu-lotka-volterra-time-change (Bir zaman değişimi ilk integrali bulur)
$W = \{ x > 0, \, y > 0 \}$ açık kadranında $x' = x(1 - y)$, $y' = y(x - 1)$ sistemi bir $x$ avı ile bir $y$ avcısının modelidir; Bölüm 11 bunu inceler. Alanı $xy > 0$ ile bölelim; bu, $g = 1/(xy)$ ile yapılan bir zaman değişimidir:
$$ x' = \frac{1}{y} - 1 , \qquad y' = 1 - \frac{1}{x} . $$
Yeni alan $(-\partial H/\partial y, \, \partial H/\partial x)$ biçimindedir; burada $H$ şu fonksiyondur:
$$ H(x, y) = x - \log x + y - \log y , $$
dolayısıyla $\nabla H \cdot (g\mathbf{f}) = -H_x H_y + H_y H_x = 0$ olur. Yukarıdaki gözleme göre $H$, özgün sistemin de ilk integralidir. $u - \log u$ fonksiyonunun minimum değeri $u = 1$ noktasında $1$'dir ve $u \to 0$ iken de $u \to \infty$ iken de sonsuza ıraksar. Bu yüzden $c > 2$ için $H = c$ düzey kümeleri, $(1, 1)$ denge noktasının çevresindeki kapalı eğrilerdir. @fig:exu-time-change içindeki resim bir yörüngeyi iki hızla gösterir.
:::

::: figure fig:exu-time-change {fig=n4-exu-time-change panels=2 cols=2 width=1.0}
Avcı ve av sisteminde $(3, 1)$ noktasının yörüngesi. (a) $x' = x(1 - y)$, $y' = y(x - 1)$ sisteminin çözümü; her $0.25$ zaman biriminde bir nokta var: sağ üstte hızlı, eksenlerin yakınında yavaş ilerler. (b) Zamanı değiştirilmiş $x' = 1/y - 1$, $y' = 1 - 1/x$ sisteminin çözümü; kendi zamanının her $0.25$ biriminde bir nokta var: sağ üstte yavaş, eksenlerin yakınında hızlı ilerler. Yörünge aynı kapalı eğridir ve $H$'nin bir düzey kümesidir, ama noktalar başka biçimde aralıklanmıştır.
:::

Düzey kümeleri kompakt olan bir ilk integral, global varlığı hemen verir. $W$ içinde $H$'nin her düzey kümesi kompaktsa her noktanın yörüngesi kompakt bir kümede, yani o noktadan geçen düzey kümesinde kalır. $[t_0, T] \times \{ H = c \}$ kompakt kümelerine uygulanan @thm:exu-blowup gereğince her çözüm her zaman için vardır. $x'' = -x - x^3$ yayının $H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$ enerjisi buna bir örnektir (@exr:exu-hard-spring). $H$ çözümler boyunca sabit kalmak yerine azalıyorsa aynı argüman işler ve Bölüm 10 kararlılık teorisini bunun üzerine kurar.

::: check chk:exu-time-change
1. $H = x^2 + y^2$ fonksiyonunun $x' = -y(1 + x^2)$, $y' = x(1 + x^2)$ sisteminin bir ilk integrali olduğunu gösterin ve yörüngeleri tanımlayın.
2. $\mathbb{R}$ üzerinde $x' = 1$ ve $x' = e^{x}$ sistemlerinin yörüngeleri aynıdır. Hangisinin bütün çözümleri her zaman için tanımlıdır?
3. @ex:exu-lotka-volterra-time-change içindeki $H$ fonksiyonunun $H = 2$ düzey kümesinin yalnızca $(1, 1)$ noktasından oluştuğunu gösterin.
:::

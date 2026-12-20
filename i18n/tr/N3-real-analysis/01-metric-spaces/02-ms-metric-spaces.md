---
title: Metrik uzaylar
source: content/N3-real-analysis/01-metric-spaces/02-ms-metric-spaces.md
source_hash: "7db93c1d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım, @sec:ms-distances içindeki üç kuralı alır ve başka hiçbir şey istemez. Küme herhangi bir küme olabilir; noktaları sayılar, bir kürenin noktaları, diziler, fonksiyonlar ya da kelimeler olabilir.

::: definition def:ms-metric-space (Metrik uzay)
$X$ bir küme olsun. $X$ üzerinde bir **metrik** (metric), $X$ içindeki her $x$, $y$ ve $z$ için şu üç özelliği taşıyan bir $d \colon X \times X \to \mathbb{R}$ fonksiyonudur:

1. (pozitiflik) $d(x, y) \ge 0$ ve $d(x, y) = 0$ ancak ve ancak $x = y$ ise;
2. (simetri) $d(x, y) = d(y, x)$;
3. (üçgen eşitsizliği) $d(x, z) \le d(x, y) + d(y, z)$.

Bir **metrik uzay** (metric space), bir $X$ kümesi ile $X$ üzerindeki bir $d$ metriğinden oluşan $(X, d)$ ikilisidir. $d(x, y)$ sayısı, $x$ ile $y$ arasındaki uzaklıktır.
:::

::: lean def:ms-metric-space
:::

Bir metriğe **uzaklık fonksiyonu** (distance function) da denir. Metrik bağlamdan anlaşıldığında $(X, d)$ metrik uzayı için $X$ yazarız. Bir küme birçok metrik taşıyabilir ve o zaman metriğin adını söylemeliyiz: $d_1$ ile düzlem ve $d_2$ ile düzlem, aynı küme üzerinde iki farklı metrik uzaydır.

İlk örnekler @sec:ms-distances içindekilerdir. $d(x, y) = |x - y|$ ile $\mathbb{R}$ doğrusu bir metrik uzaydır ve $\mathbb{R}$'den metrik uzay olarak söz ettiğimizde bu metriği kastederiz. $d_1$, $d_2$ ya da $d_\infty$ ile $\mathbb{R}^n$ uzayı, @prop:ms-euclidean-triangle ve ondan önceki tartışma gereğince bir metrik uzaydır. Metrik belirtmeden $\mathbb{R}^n$'den metrik uzay olarak söz ettiğimizde $d_2$'yi kastederiz.

::: example ex:ms-metric-from-injection (Birebir fonksiyondan elde edilen metrik)
$f \colon X \to \mathbb{R}$, bir $X$ kümesi üzerinde birebir bir fonksiyon olsun (@def:injective) ve $d_f(x, y) = |f(x) - f(y)|$ olsun. Bu, $X$ üzerinde bir metriktir. Simetri ve üçgen eşitsizliği gerçek doğrudan gelir. Pozitiflik için birebirlik gerekir: $d_f(x, y) = 0$ demek $f(x) = f(y)$ demektir ve bu $x = y$ sonucunu zorunlu kılar.

Örneğin $d(x, y) = |\arctan x - \arctan y|$, $\mathbb{R}$ üzerinde bir metriktir. Bu metrikte her iki gerçek sayı arasındaki uzaklık $\pi$'den küçüktür ve $n$ ile $n + 1$ sayıları $n$ büyüdükçe birbirine gittikçe yaklaşır. Demek ki bir küme, “uzak” kavramları farklı olan iki metrik taşıyabilir. Birebirlik olmazsa ilk kural bozulur: $|x^2 - y^2|$, $x = 1$ ve $y = -1$ için 0'dır.
:::

## Ayrık metrik

Her küme üzerinde bütün yapıyı yok sayan bir metrik vardır.

::: example ex:ms-discrete-metric (Ayrık metrik)
$X$ herhangi bir küme olsun ve $x = y$ için $d(x, y) = 0$, $x \ne y$ için $d(x, y) = 1$ olsun. Bu, $X$ üzerinde **ayrık metrik**tir (discrete metric). Pozitiflik ve simetri tanımdan gelir. Üçgen eşitsizliği için $x \ne z$ olsun; böylece sol taraftaki $d(x, z)$ 1'e eşittir. O zaman $y$, $x$'ten ya da $z$'den farklıdır, dolayısıyla sağ taraftaki terimlerden en az biri 1'dir.
:::

Ayrık metrik bir test olarak yararlıdır. Bütün metrik uzaylar hakkındaki bir önerme onun için de geçerli olmalıdır ve aceleyle yapılan bir tahminin ilk bozulduğu yer çoğu zaman burasıdır. Onda birbirinden farklı her iki nokta 1 uzaklıktadır, bu yüzden farklı noktalardan oluşan hiçbir dizi bir noktaya yaklaşamaz.

## Alt uzaylar

Bir metrik uzayın bir parçası, aynı uzaklıklarla kendi başına bir metrik uzaydır.

::: definition def:ms-subspace-metric (Alt uzay)
$(X, d)$ bir metrik uzay ve $Y \subseteq X$ olsun. $d$'nin $Y \times Y$ üzerindeki kısıtlaması $Y$ üzerinde bir metriktir; bu metriğe **alt uzay metriği** (subspace metric) denir. Bu metrikle birlikte $Y$ kümesine $X$'in bir **metrik alt uzay**ı (metric subspace) ya da bir **alt uzay**ı denir.
:::

::: lean def:ms-subspace-metric
:::

Üç kural $X$'in bütün noktaları için geçerli olduğundan $Y$'nin noktaları için de geçerlidir. Böylece $\mathbb{Q}$ rasyonel sayıları, $[0, 1]$ aralığı ve $\mathbb{Z}$ tam sayıları, $\mathbb{R}$'nin alt uzaylarıdır. Birim çember $\{x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1\}$, düzlemin bir alt uzayıdır. Onun alt uzay metriği, çemberin iki noktası arasındaki yayı değil kirişi ölçer. Yay ise başka bir metrik verir; bunu küre üzerinde göreceğiz.

## Büyük çember uzaklığı

Birim küre $S^2$, $\mathbb{R}^3$ içindeki $u_1^2 + u_2^2 + u_3^2 = 1$ koşulunu sağlayan $u = (u_1, u_2, u_3)$ noktalarının kümesidir. Dünya'nın yüzeyinde ilerleyen bir gemi ya da uçak, Dünya'nın içinden geçen kirişi kullanmaz. En kısa yolu bir büyük çember boyunca uzanır; bu, merkezden geçen bir düzlemin küreden kestiği çemberdir.

$S^2$ içindeki $u$ ve $w$ için $u \cdot w = u_1 w_1 + u_2 w_2 + u_3 w_3$ yazalım. @lem:ms-cauchy-schwarz-sums gereğince $|u \cdot w| \le 1$ olduğundan şunu tanımlayabiliriz:
$$ d(u, w) = \arccos (u \cdot w) \in [0, \pi] . $$ {#eq:ms-great-circle}
Bu sayı, $u$ ve $w$ noktalarına giden yarıçaplar arasındaki açıdır. Birim kürede açısı $\theta$ olan bir büyük çember yayının uzunluğu $\theta$'dır. Yani $d(u, w)$, $u$ ve $w$ noktalarından geçen büyük çemberin kısa yayının uzunluğudur (@fig:ms-great-circle).

::: figure fig:ms-great-circle {fig=n3-ms-great-circle width=0.55}
Birim kürenin iki noktası $u$ ve $w$ ve bunlardan geçen büyük çember. Kalın yayın uzunluğu $d(u, w)$'dir; bu, $Ou$ ve $Ow$ yarıçapları arasındaki açıdır. Kesikli kirişin Öklid uzunluğu $\lVert u - w \rVert$'dir ve daha kısadır.
:::

::: proposition prop:ms-great-circle (Büyük çember uzaklığı)
@eq:ms-great-circle ile verilen $d$ fonksiyonu $S^2$ üzerinde bir metriktir.
:::

::: proof
Simetri, $u \cdot w = w \cdot u$ olduğundan geçerlidir. Pozitiflik için $d(u, w) \ge 0$ ve $d(u, w) = 0$ demek $u \cdot w = 1$ demektir. O zaman $u - w$ vektörünün koordinatlarının kareleri toplamı $1 - 2\, u \cdot w + 1 = 0$ olur, dolayısıyla $u = w$.

Üçgen eşitsizliği için $S^2$ içinde $u$, $v$ ve $w$ alalım ve $a = d(u, v)$, $b = d(v, w)$ diyelim. $d(u, w) \le a + b$ olduğunu göstermeliyiz. $a + b \ge \pi$ ise bu, $d(u, w) \le \pi$ olduğundan doğrudur. $a = 0$ ise $u = v$ olur ve iddia $d(v, w) \le b$ biçimini alır. O hâlde $0 < a$ ve $a + b < \pi$ olsun; bu durumda $\sin a > 0$. Şunu tanımlayalım:
$$ p = \frac{u - (\cos a)\, v}{\sin a} . $$
$u \cdot v = \cos a$ ve $u \cdot u = v \cdot v = 1$ olduğundan $p \cdot v = 0$ ve $p \cdot p = (1 - 2\cos^2 a + \cos^2 a)/\sin^2 a = 1$ buluruz. Yani $u = (\cos a)\, v + (\sin a)\, p$ olur ve $p$, $v$'ye ortogonal bir birim vektördür. Aynı biçimde $w = (\cos b)\, v + (\sin b)\, q$ olur ve $q$, $v$'ye ortogonal bir birim vektördür; $b = 0$ için $q = p$ alın. Çarpımı açarsak,
$$ u \cdot w = \cos a \cos b + \sin a \sin b \, (p \cdot q) \ge \cos a \cos b - \sin a \sin b = \cos(a + b) , $$
çünkü @lem:ms-cauchy-schwarz-sums gereğince $p \cdot q \ge -1$ ve $\sin a \sin b \ge 0$. Arkkosinüs $[-1, 1]$ üzerinde azalandır ve $a + b$, $[0, \pi]$ içindedir. Dolayısıyla $d(u, w) = \arccos(u \cdot w) \le a + b$.
:::

İspat, eşitliğin ne zaman geçerli olduğunu gösterir: $p \cdot q = -1$ olduğunda, yani $v$, $u$'dan $w$'ye giden kısa yay üzerinde bulunduğunda. Bu, @fig:ms-triangle içindeki (b) resminin küredeki benzeridir. Büyük çember uzaklığı ile kiriş birbirine yakındır; bunu @exr:ms-chord-arc gösterir.

## Yollar ve ağlar

Bir yol haritası başka türden bir metrik verir. Pozitif uzunluklu yollarla birbirine bağlı, her kasabadan diğer her kasabaya gidilebilen sonlu bir $X$ kasabalar kümesi alalım. $d(x, y)$, $x$'ten $y$'ye giden bir güzergâhın en küçük toplam uzunluğu olsun ve $d(x, x) = 0$ olsun. Geri yönde gidilen bir güzergâh geri dönüş güzergâhıdır, bu yüzden $d$ simetriktir ve iki farklı kasaba arasındaki bir güzergâhın uzunluğu pozitiftir. $x$'ten $y$'ye bir en kısa güzergâh ile onu izleyen $y$'den $z$'ye bir en kısa güzergâh, birlikte $x$'ten $z$'ye bir güzergâhtır; bu da üçgen eşitsizliğini verir. Bütün yolların uzunluğu 1 ise bu, D1'in incelediği, bir çizgedeki uzaklıktır.

Bir metrik uzaydaki üçgen eşitsizliği, öbür yönde de bir sınır verir.

::: proposition prop:ms-reverse-triangle (Ters üçgen eşitsizliği)
Bir $(X, d)$ metrik uzayında her $x$, $y$ ve $z$ için
$$ |d(x, z) - d(y, z)| \le d(x, y) . $$
:::

::: proof
Üçgen eşitsizliği $d(x, z) \le d(x, y) + d(y, z)$ verir, dolayısıyla $d(x, z) - d(y, z) \le d(x, y)$. $x$ ile $y$'yi değiştirip simetriyi kullanırsak $d(y, z) - d(x, z) \le d(x, y)$ olur. Bu iki eşitsizlik birlikte iddiayı verir.
:::

::: lean prop:ms-reverse-triangle
:::

Sözle: birbirine yakın iki nokta, üçüncü her noktaya neredeyse aynı uzaklıktadır. Bu, $x \mapsto d(x, z)$ fonksiyonunun sürekli olduğunun ilk işaretidir; @sec:ms-balls kısmında aynısı bir kümeye uzaklık için ispatlanır.

::: check chk:ms-metric-spaces
1. $d(x, y) = (x - y)^2$ fonksiyonunun $\mathbb{R}$ üzerinde bir metrik olup olmadığına karar verin. Üçgen eşitsizliğini $x = 0$, $y = 1$ ve $z = 2$ ile deneyin.
2. Kuzey kutbu $(0, 0, 1)$ ile ekvatorun $(1, 0, 0)$ noktası arasındaki büyük çember uzaklığını ve aralarındaki kirişin uzunluğunu hesaplayın.
3. $d$, bir $X$ kümesi üzerinde ayrık metrik ve $Y \subseteq X$ olsun. $Y$ üzerindeki alt uzay metriğini açıklayın.
:::

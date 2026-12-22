---
title: Salınım teoremi
source: content/N4-ordinary-differential-equations/08-sturm-liouville/05-strm-oscillation.md
source_hash: "7e63d8d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısmın açısı, $\lambda$ tüm $\mathbb{R}$ üzerinde değişirken $0$'dan sonsuza kadar artar. Her $\beta + (k - 1)\pi$ düzeyi yalnızca bir kez geçilir ve her geçiş bir özdeğerdir. Bu, özdeğerlerin varlığını, sıralarını ve her özfonksiyonun sıfır sayısını bir arada verir.

## Özdeğerler ve sıfırlar

::: theorem thm:strm-oscillation (Sturm salınım teoremi)
Düzgün bir Sturm-Liouville problemi sonsuz sayıda özdeğere sahiptir. Bunlar gerçek ve basittir ve şu diziyi oluşturur:
$$ \lambda_1 < \lambda_2 < \lambda_3 < \cdots , \qquad \lambda_k \to \infty . $$
$\lambda_k$ özdeğeri, $\theta(b, \lambda) = \beta + (k - 1)\pi$ denkleminin tek çözümüdür ve $\lambda_k$ için her özfonksiyon $(a, b)$ açık aralığında tam olarak $k - 1$ sıfıra sahiptir.
:::

::: proof
@eq:strm-eigen-angle gereğince $\lambda$, ancak ve ancak bir $j \ge 0$ tam sayısı için $\theta(b, \lambda) = \beta + j\pi$ ise bir özdeğerdir. @prop:strm-pruefer-monotone gereğince $\lambda \mapsto \theta(b, \lambda)$ fonksiyonu sürekli ve kesin artandır, limitleri $0$ ve $\infty$'dur. $k \ge 1$ için $\beta + (k - 1)\pi$ düzeyleri pozitiftir. Bu yüzden ara değer teoremine göre her biri tek bir $\lambda_k$ değerinde alınır ve düzeyler arttığı için $\lambda_1 < \lambda_2 < \cdots$ olur. $\theta(b, \cdot)$ her $\lambda$ için sonlu olduğundan $\lambda_k$ değerleri sınırlı değildir. Başka gerçek özdeğer yoktur ve @thm:strm-real-orthogonal gereğince karmaşık özdeğer de yoktur. Özdeğerler @prop:strm-simple gereğince basittir.

$y$, $\lambda_k$ için özfonksiyon ve $\theta = \theta(\cdot, \lambda_k)$ onun açısı olsun. $y$'nin $(a, b)$ içindeki sıfırları, bir $j$ tam sayısı için $\theta(t) = j\pi$ olan $t$ noktalarıdır. Açı $\alpha < \pi$ değerinden başlar, her $j\pi$ düzeyini en çok bir kez ve yalnızca yukarı doğru geçer ve $\theta(b) = \beta + (k - 1)\pi$ değerinde biter. $0 < \beta \le \pi$ olduğundan $(k - 1)\pi < \theta(b) \le k\pi$ olur. Böylece $\theta$, $(a, b)$ içinde $\pi, 2\pi, \dots, (k - 1)\pi$ düzeylerini geçer, başkalarını geçmez: $a$'dan sonra $0$'ı geçmez ve $k\pi$ düzeyine yalnızca $\beta = \pi$ ise, o zaman da $t = b$ noktasında ulaşır. $\lambda_k$ için her özfonksiyon $y$'nin bir katıdır ve aynı sıfırlara sahiptir.
:::

Teorem özdeğerleri özfonksiyonlarıyla adlandırır: birinci özfonksiyonun içeride sıfırı yoktur, ikincinin tek bir sıfırı vardır ve böyle devam eder. Birinci özfonksiyon işaret değiştirmez ve en düşük modun biçimidir. Bu sayım, Sturm'un 1836 tarihli makalesinin içeriğidir ve onu karşılaştırma teoremiyle bulmuştur. Buradaki açı üzerinden ispat ise Prüfer'indir.

@fig:strm-eigenfunctions içindeki resim teoremi halka biçimli bir davul için gösterir. $1$ ve $2$ yarıçaplı çemberler arasındaki, iki çemberde de sabitlenmiş bir zar, $(r y')' + \lambda r y = 0$ ve $y(1) = y(2) = 0$ koşullarını sağlayan $y(r)$ radyal modlarına sahiptir. $t = r - 1$ değişkeninde bu, şu problemdir:
$$ -\big( (1 + t) y' \big)' = \lambda (1 + t) y , \qquad y(0) = y(1) = 0 , $$
Burada $p = w = 1 + t$ ve $q = 0$'dır. Çözümler, Bölüm 6'daki $J_0(\sqrt{\lambda} r)$ ve $Y_0(\sqrt{\lambda} r)$ fonksiyonlarının birleşimleridir ve özdeğerler için bilinen bir formül yoktur. @alg:strm-pruefer-shoot algoritması şu değerleri verir: $\lambda_1 = 9.7533$, $\lambda_2 = 39.3560$, $\lambda_3 = 88.7026$ ve $\lambda_4 = 157.7894$.

::: figure fig:strm-eigenfunctions {fig=n4-strm-eigenfunctions width=1.0}
$[0, 1]$ üzerinde $y(0) = y(1) = 0$ ile $-((1 + t) y')' = \lambda (1 + t) y$ denkleminin ilk dört özfonksiyonu; $1$ ve $2$ yarıçapları arasındaki bir halkanın radyal modlarıdır. $k = 1$ (sürekli çizgi), $2$ (kesikli çizgi), $3$ (noktalı çizgi) ve $4$ (noktalı-kesikli çizgi). Ağırlıklı normları $1$'dir ve $k$-ıncı özfonksiyonun aralık içinde $k - 1$ sıfırı vardır. Özdeğerleri $9.7533$, $39.3560$, $88.7026$ ve $157.7894$'tür.
:::

Özdeğerler, telin özdeğerlerine yakındır: $(k\pi)^2 = 9.8696, 39.4784, 88.8264, 157.9137$. Farklar $-0.116$, $-0.122$, $-0.124$, $-0.124$'tür ve $-\frac18$ değerine yakınsar. Nedeni, @eq:frob-bessel-normal denklemini veren $u = \sqrt{1 + t} \, y$ dönüşümüdür. Bu dönüşüm denklemi şuna çevirir:
$$ -u'' - \frac{1}{4 (1 + t)^2} \, u = \lambda u , \qquad u(0) = u(1) = 0 . $$
Bu, küçük bir $q = -\frac{1}{4 (1 + t)^2}$ potansiyeli olan teldir. Büyük $k$ için özfonksiyon $\sqrt2 \sin k\pi t$ fonksiyonuna yakındır ve özdeğer potansiyelin ortalaması kadar, yaklaşık $-\frac14 \int_0^1 \frac{dt}{(1 + t)^2} = -\frac18$ kadar kayar.

## Özdeğerlerin büyümesi

Özdeğerler ne kadar hızlı büyür? $\ell$ uzunluğundaki tel için $\lambda_k = (k\pi / \ell)^2$ olur. Genel bir problemde uzunluk doğru biçimde ölçülmelidir. $s = \int_a^t \sqrt{w / p} \, d\tau$ yeni değişkeni ve $u = (p w)^{1/4} y$ yeni fonksiyonuyla denklem, şu uzunluktaki bir aralıkta $-u_{ss} + \tilde q \, u = \lambda u$ biçimini alır:
$$ \ell = \int_a^b \sqrt{\frac{w(t)}{p(t)}} \, dt , $$
Bunun için $p$ ve $w$ fonksiyonlarının $C^2$ sınıfından olması gerekir. Bu, @exr:strm-liouville alıştırmasındaki Liouville dönüşümüdür. Açının, $|\tilde q|$ fonksiyonunu sınırlayan bir $C$ için $u'' + (\lambda \pm C) u = 0$ sabit katsayılı denklemlerinin açılarıyla karşılaştırılması, $\sqrt{\lambda_k}$ ile $k \pi / \ell$ arasındaki farkın sınırlı olduğunu gösterir. Böylece şu bulunur:
$$ \lambda_k = \Big( \frac{k \pi}{\ell} \Big)^2 \big( 1 + O(1/k) \big) , \qquad k \to \infty . $$ {#eq:strm-weyl}
Bu, N9'da bir bölgenin Laplace operatörü için ispatlanan Weyl yasasının bir boyutlu hâlidir. @ex:strm-euler örneği için $\ell = \int_0^1 \frac{dt}{1 + t} = \ln 2$ olur ve kesin özdeğerler $(k\pi / \ln 2)^2 + \frac14$'tür. Halka için $\ell = 1$'dir.

@fig:strm-weyl içindeki resim yasayı, üç katsayının hepsini ve üçüncü türden bir koşulu içeren bir problemde sınar:
$$ -\big( (1 + t) y' \big)' + t \, y = \lambda y , \qquad y(0) = 0 , \quad y'(1) + y(1) = 0 . $$
Burada $\ell = \int_0^1 (1 + t)^{-1/2} \, dt = 2 (\sqrt2 - 1) = 0.8284$ olur ve $t = 1$ noktasındaki koşul, $\cot\beta = -2$ olmak üzere $\cos\beta \, y(1) - 2 \sin\beta \, y'(1) = 0$ biçimindedir. İlk özdeğerler $6.6374$, $35.7098$, $93.2728$, $179.5706$ ve $294.6239$'tür. Sağ panel yasanın bir sonraki terimini gösterir. $\ell \sqrt{\lambda_k} / \pi - k$ sapması $0$'a değil, $-\frac12$'ye yakınsar. Büyük $\lambda$ için $y'(1)$ türevi, $y$'nin $\sqrt{\lambda}$ katı büyüklüğündedir, bu yüzden koşuldaki $y(1)$ terimi gitgide daha az önem taşır. Koşul $y'(1) = 0$ gibi davranır ve $y(0) = 0$, $y'(\ell) = 0$ koşullu tel için özdeğerler $\big( (k - \frac12) \pi / \ell \big)^2$'dir.

::: figure fig:strm-weyl {fig=n4-strm-weyl width=1.0}
$[0, 1]$ üzerinde $y(0) = 0$ ve $y'(1) + y(1) = 0$ ile $-((1 + t) y')' + t y = \lambda y$ denkleminin özdeğerleri. Sol: $k = 1, \dots, 12$ için $\lambda_k$ (noktalar) ve @eq:strm-weyl yasasının $(k \pi / \ell)^2$ terimi (kesikli çizgi), $\ell = 2(\sqrt2 - 1)$. Sağ: $k = 1$ için $-0.32$ değerinden $-\frac12$ değerine (kesikli çizgi) doğru giden $\ell \sqrt{\lambda_k} / \pi - k$ sapması. $k = 12$ için $-0.490$'dır.
:::

## İki sonuç

Birinci özfonksiyonun $(a, b)$ içinde sıfırı yoktur, diğer her özfonksiyonun en az bir sıfırı vardır. Bu, en düşük özdeğer için bir test verir: $\lambda$ için $(a, b)$ içinde sıfırı olmayan bir özfonksiyon varsa $\lambda = \lambda_1$ olur. $q \ge 0$, $\alpha \in [0, \frac{\pi}{2}]$ ve $\beta \in [\frac{\pi}{2}, \pi]$ olan problemlerde, @exr:strm-lower-bound alıştırmasının gösterdiği gibi, bütün özdeğerler en az $0$'dır. Salınım teoremiyle birlikte bu, özdeğerlerin doğru üzerinde nerede olduğunu söyler.

Ardışık özfonksiyonların sıfırları iç içe geçer: $y_k$'nin iki ardışık sıfırı arasında $y_{k + 1}$'in bir sıfırı bulunur. Dirichlet koşullarında $a$ ve $b$ uçları burada sıfır sayılır. Bu, @thm:strm-comparison teoreminden çıkar, çünkü $y_{k+1}$ daha büyük $\lambda_{k+1} w - q$ katsayılı denklemi çözer. Ayrıntıları @exr:strm-interlace-modes ister ve örüntüyü @fig:strm-eigenfunctions içindeki resim gösterir.

::: check chk:strm-oscillation
1. Halka probleminin beşinci özfonksiyonunun $(0, 1)$ içinde kaç sıfırı vardır?
2. $[0, 1]$ üzerinde $y(0) = y(1) = 0$ ile $-y'' = \lambda (1 + t)^2 y$ için $\ell$ değerini hesaplayın ve @eq:strm-weyl ile $\lambda_{10}$ değerini tahmin edin.
3. Düzgün bir problemin $(a, b)$ içinde tam olarak iki sıfırı olan bir özfonksiyonu vardır. Bu özfonksiyon hangi özdeğere aittir?
:::

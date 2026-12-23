---
title: "Kompakt operatörler"
source: content/N7-functional-analysis/09-compact-fredholm/02-fred-compact.md
source_hash: "95b04ec0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, normlu uzaylar arasında kompakt bir $T \colon X \to Y$ operatörünü tanımladı: kapalı birim yuvarın görüntüsü göreli kompakttır (@def:asc-compact-operator). Buna denk olarak, $X$'teki her sınırlı $(x_n)$ dizisi için $(T x_n)$ dizisinin yakınsak bir alt dizisi vardır. N3 ayrıca, sürekli çekirdekli integral operatörlerinin $C[a, b]$ üzerinde kompakt olduğunu (@thm:asc-integral-operator) ve bir Banach uzayına giden kompakt operatörlerin operatör normundaki limitinin kompakt olduğunu (@prop:asc-compact-limit) ispatladı. Bu kısım kompakt operatörlerin cebirini ve başlıca örnekleri ve karşı örnekleri ekler.

## Sonlu rank

$\mathbb{R}^3$'te kapalı sınırlı kümeler kompakt olduğundan her doğrusal dönüşüm kompakttır. @fig:fred-ellipsoid içindeki resim, köşegen bir dönüşümün birim yuvara ne yaptığını gösteriyor. $\ell^2$ üzerindeki $D(x_1, x_2, x_3, \ldots) = (x_1, x_2/2, x_3/3, \ldots)$ köşegen operatörü, @ex:asc-compact-operators gereğince kompakttır ve sonsuz çoklukta eksen üzerinde aynı biçimde etki eder. Yuvarın bu operatör altındaki görüntüsü, sonraki eksenler boyunca gittikçe incelir.

::: figure fig:fred-ellipsoid {fig=n7-fred-ellipsoid width=0.95}
Solda: $\mathbb{R}^3$'ün birim yuvarı. Sağda: onun, elemanları $1$, $\frac12$ ve $\frac14$ olan köşegen dönüşüm altındaki görüntüsü; yarı eksenleri $1$, $\frac12$ ve $\frac14$ olan bir elipsoit. Sonsuz boyutlu bir uzay üzerindeki kompakt bir operatör yuvarı, yarı eksenleri ya da genişlikleri $0$'a yakınsayan bir kümeye gönderir.
:::

::: definition def:fred-finite-rank (Sonlu ranklı operatör)
$X$ ve $Y$ normlu uzaylar olsun. Sınırlı bir $F \in B(X, Y)$ operatörünün görüntü kümesi sonlu boyutlu ise $F$'ye **sonlu ranklı operatör** (finite rank operator) denir. Bu boyut $F$'nin rankıdır.
:::

::: lean def:fred-finite-rank
:::

Sonlu ranklı bir operatör kompakttır (@ex:asc-compact-operators). $y_1, \dots, y_m$, $F$'nin görüntü kümesinin bir tabanı olsun ve $F x = \sum_i f_i(x) \, y_i$ yazın. Sonlu boyutlu bir uzay üzerindeki bütün normlar denk olduğundan, bir vektörün tabandaki koordinatları görüntü kümesi üzerinde süreklidir. Demek ki her $f_i$ sınırlı bir fonksiyoneldir. Tersine, $f_i \in X^*$ ve $y_i \in Y$ olan her $x \mapsto \sum_i f_i(x) \, y_i$ dönüşümü sonlu ranklı bir operatördür. Kısım 9.1'in $A$ operatörü, rankı $1$ olan $f \mapsto \langle x, f \rangle \, x$ dönüşümüdür.

::: proposition prop:fred-ideal (Kompakt operatörler kapalı bir ideal oluşturur)
$X$, $Y$ ve $Z$ Banach uzayları olsun.

1. $X$'ten $Y$'ye kompakt operatörler $B(X, Y)$'nin kapalı bir alt uzayını oluşturur.
2. $T \in B(X, Y)$ kompakt ve, $W$ normlu bir uzay olmak üzere, $R \in B(W, X)$ ve $Q \in B(Y, Z)$ olsun. O zaman $T R$ ve $Q T$ kompakttır.

Özel olarak $X$ üzerindeki kompakt operatörler $B(X)$'in kapalı, iki yanlı bir idealini oluşturur.
:::

::: proof
1. $T_1$ ve $T_2$ kompakt, $c \in \mathbb{K}$ ve $(x_n)$ sınırlı olsun. $T_1 x_n$'nin boyunca yakınsadığı bir alt dizi, sonra da bunun, $T_2 x_n$'nin boyunca yakınsadığı bir alt dizisini alın. Bu alt dizi boyunca $(T_1 + c T_2) x_n$ yakınsar. Küme @prop:asc-compact-limit gereğince kapalıdır.
2. $(w_n)$, $W$'de sınırlı olsun. O zaman $(R w_n)$, $X$'te sınırlıdır, dolayısıyla $(T R w_n)$'nin yakınsak bir alt dizisi vardır. $(x_n)$, $X$'te sınırlı ve $T x_{n_k} \to y$ olsun. O zaman $Q$ sürekli olduğundan $Q T x_{n_k} \to Q y$ olur.
:::

::: lean prop:fred-ideal
:::

## L2 üzerinde integral operatörleri

::: example ex:fred-l2-kernels ($L^2$ içindeki çekirdekler kompakt operatörler verir)
$k \in L^2([0, 1]^2)$ ve $T_k$, onun $L^2[0, 1]$ üzerindeki integral operatörü olsun (@prop:bop-kernel-bound). $\mathbb{R}^2$'ye $0$ ile genişletilmiş $k$'ye uygulanan @thm:lsp-dense gereğince, $\lVert k - s \rVert_2$'nin istediğimiz kadar küçük olduğu $s$ basamak fonksiyonları vardır. Bir basamak fonksiyonu, $I_i \times J_i$ dikdörtgenleri üzerinden sonlu bir $s(x, y) = \sum_i c_i \mathbf{1}_{I_i}(x) \mathbf{1}_{J_i}(y)$ toplamıdır. Onun $T_s f = \sum_i c_i \big( \int_{J_i} f \big) \mathbf{1}_{I_i}$ operatörü sonlu ranklıdır. @prop:bop-kernel-bound gereğince $\lVert T_k - T_s \rVert \le \lVert k - s \rVert_2$ olur. Demek ki $T_k$, sonlu ranklı operatörlerin bir limitidir ve @prop:asc-compact-limit gereğince kompakttır.

$V$, $K$ ve $A$'nın çekirdekleri sınırlıdır, dolayısıyla $L^2([0, 1]^2)$ içindedir. Demek ki $V$, $K$ ve $A$, $L^2[0, 1]$ üzerinde kompakttır. $C[0, 1]$ üzerinde $K$ ve $A$ operatörleri @thm:asc-integral-operator gereğince, $V$ ise @exr:asc-volterra-compact gereğince kompakttır.
:::

## Zayıf yakınsama

Kompakt bir operatör dizilerin yakınsamasını iyileştirir. @fig:fred-weak-norm içindeki resim bunu $D$ ve birim vektörler için gösteriyor.

::: figure fig:fred-weak-norm {fig=n7-fred-weak-norm width=0.95}
Solda: $\ell^2$'nin $e_n$ birim vektörleri $0$'a zayıf yakınsar ve her $n$ için $\lVert e_n \rVert = 1$'dir. Sağda: bunların, elemanları $1/n$ olan $D$ köşegen operatörü altındaki $D e_n = e_n / n$ görüntüleri. $1/n$ normları $0$'a yakınsar.
:::

::: proposition prop:fred-weak-to-norm (Kompakt operatörler zayıf limitleri limitlere gönderir)
$X$ ve $Y$ normlu uzaylar ve $T \colon X \to Y$ kompakt olsun. $X$'te $x_n \rightharpoonup x$ ise $\lVert T x_n - T x \rVert \to 0$ olur.
:::

::: proof
$g \in Y^*$ için $g \circ T$ fonksiyoneli $X$ üzerinde sınırlıdır, dolayısıyla $g(T x_n) \to g(T x)$ olur. Böylece $T x_n \rightharpoonup T x$ olur. $\lVert T x_n - T x \rVert$'in $0$'a yakınsamadığını varsayın. O zaman bir $\varepsilon > 0$ ve her $k$ için $\lVert T x_{n_k} - T x \rVert \ge \varepsilon$ olan bir alt dizi vardır. $(x_n)$ dizisi @prop:wtop-bounded gereğince sınırlıdır, dolayısıyla bunun bir alt dizisi için normda $T x_{n_{k_j}} \to y$ olur. Normda bir limit aynı zamanda zayıf bir limittir ve zayıf limitler @cor:hahn-separates-points gereğince tektir. Demek ki $y = T x$'tir; bu, $\lVert T x_{n_k} - T x \rVert \ge \varepsilon$ ile çelişir.
:::

::: lean prop:fred-weak-to-norm
:::

$\ell^p$ üzerindeki $S$ sağa kaydırması kompakt değildir, çünkü $S e_n = e_{n+1}$ ve $n \ne m$ için $\lVert e_{n+1} - e_{m+1} \rVert_p = 2^{1/p}$'dir, dolayısıyla $(S e_n)$'nin yakınsak bir alt dizisi yoktur. $p = \infty$ için aynısı $1$ uzaklığıyla geçerlidir. $M$ çarpma operatörü de kompakt değildir ve bunu @prop:fred-weak-to-norm ispatlar. $u_n(x) = \sqrt2 \sin(n \pi x)$ fonksiyonları $L^2[0, 1]$ içinde ortonormal bir dizi oluşturur, dolayısıyla @prop:wtop-orthonormal gereğince $u_n \rightharpoonup 0$ olur. Kısmi integrasyon şunu verir:
$$ \lVert M u_n \rVert^2 = \int_0^1 x^2 \big( 1 - \cos(2 n \pi x) \big) \, dx = \frac13 - \frac{1}{2 n^2 \pi^2} , $$
bu değer $0$'a değil, $\frac13$'e yakınsar.

## Sonlu ranklı operatörlerin limitleri

Bir Hilbert uzayında her kompakt operatör sonlu ranklı operatörlerin bir limitidir. İspat, sonlu bir ağın germesi üzerine izdüşüm alır.

::: proposition prop:fred-finite-rank-limit (Hilbert uzayında sonlu ranklı yaklaşım)
$X$ normlu bir uzay, $H$ bir Hilbert uzayı ve $T \colon X \to H$ kompakt olsun. Her $\varepsilon > 0$ için, $\lVert T - F \rVert \le \varepsilon$ olan sonlu ranklı bir $F$ operatörü vardır.
:::

::: proof
$B$, $X$'in kapalı birim yuvarı olsun. $T(B)$ kümesi göreli kompakttır, dolayısıyla tümüyle sınırlıdır. $T(B)$'nin her noktasının bir $T x_i$'ye uzaklığı $\varepsilon$'dan küçük olacak biçimde $x_1, \dots, x_m \in B$ alın. $P$, $T x_1, \dots, T x_m$'nin $E$ germesi üzerine ortogonal izdüşüm olsun; $E$ sonlu boyutlu olduğundan kapalıdır. Sonlu ranklı $F = P T$ operatörünü alın. $x \in B$ için $P T x$ noktası, $E$'nin $T x$'e en yakın noktasıdır (@thm:lsp-projection). $\lVert T x - T x_i \rVert < \varepsilon$ olan bir $i$ seçin. $T x_i \in E$ olduğundan $\lVert T x - P T x \rVert \le \lVert T x - T x_i \rVert < \varepsilon$ olur. Demek ki $\lVert T - F \rVert \le \varepsilon$'dur.
:::

::: lean prop:fred-finite-rank-limit
:::

İspat yalnızca, $T(B)$ kompakt kümesinin yakınındaki sonlu boyutlu alt uzaylar üzerine normu $1$ olan izdüşümler gerektirir. $\ell^p$ ve $c_0$ gibi birçok Banach uzayında aynı işi koordinat izdüşümleri görür. Bu genel olarak doğru değildir. Enflo 1973'te, ayrılabilir bir $Y$ Banach uzayı ve $Y$'ye giden, sonlu ranklı operatörlerin limiti olmayan kompakt bir operatör kurdu [@enflo1973]. $Y$ uzayı, Kısım 1.6'nın yaklaşım özelliği olmayan uzayıdır.

$T(E) \subseteq E$ ise kapalı bir $E$ alt uzayı $T$ altında değişmezdir. Aronszajn ve Smith 1954'te, sonsuz boyutlu karmaşık bir Banach uzayı üzerindeki her kompakt operatörün, $\{0\}$'dan ve bütün uzaydan farklı, kapalı bir değişmez alt uzayı olduğunu ispatladı [@aronszajnsmith1954]. Böyle bir uzay üzerindeki her sınırlı operatörün böyle bir alt uzayı olup olmadığı sorusu, değişmez alt uzay problemidir. Lomonosov 1973'te, böyle bir uzay üzerindeki kompakt bir $T \ne 0$ operatörü için, $T$ ile değişmeli olan her sınırlı operatör altında birlikte değişmez kalan, bu türden kapalı bir alt uzay bulunduğunu ispatladı [@lomonosov1973]. Bu iki sonucu ispatsız veriyoruz.

::: check chk:fred-compact
1. $\ell^2$ üzerindeki $x \mapsto (x_1, x_1, 0, 0, \ldots)$ operatörü sonlu ranklı mıdır? Onu $\sum_i f_i(x) y_i$ biçiminde yazın.
2. $T$, $X$ üzerinde kompakt ve $Q \in B(X)$ tersinir olsun. $Q^{-1} T Q$ kompakt mıdır?
3. $\ell^2$ üzerinde $S^* S$ kompakt mıdır? $I - S S^*$ kompakt mıdır?
:::

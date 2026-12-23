---
title: "Spektrum"
source: content/N7-functional-analysis/08-spectrum/03-sptr-spectrum.md
source_hash: "bad5ed77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.1, $T$'nin özdeğeri olmadığı hâlde, $z - T$'nin sınırlı bir tersi olmayan $z$ sayıları buldu. Bu kısım böyle sayıların hepsini tek bir kümede toplar ve kümenin kompakt olduğunu gösterir. Bu kısımda $X \ne \{0\}$ karmaşık bir Banach uzayıdır ve $T \in B(X)$'tir.

## Rezolvent ve spektrum

::: definition def:sptr-spectrum (Rezolvent kümesi ve spektrum)
$z - T$, $X$'ten $X$ üzerine, sınırlı bir tersi olan birebir örten bir dönüşüm ise $z \in \mathbb{C}$ sayısı $T$'nin **rezolvent kümesi** (resolvent set) içindedir. O zaman şöyle yazarız:
$$ R(z) = (z - T)^{-1} . $$
Rezolvent kümesi üzerindeki $z \mapsto R(z)$ dönüşümüne, $T$ ile verilen **operatörün rezolventi** (resolvent of the operator) denir. Rezolvent kümesinde olmayan $z$ sayılarının $\sigma(T)$ kümesine, $T$ ile verilen **operatörün spektrumu** (spectrum of the operator) denir.
:::

::: lean def:sptr-spectrum
:::

Sınırlı ters teoremi (@thm:omap-bounded-inverse) gereğince, $X$'ten $X$ üzerine sınırlı ve birebir örten bir dönüşümün tersi her zaman sınırlıdır. Demek ki, ancak ve ancak $z - T$ birebir değilse ya da örten değilse $z \in \sigma(T)$ olur. Bir matris için $z - A$, ancak ve ancak birebir ise örtendir, dolayısıyla $\sigma(A)$ özdeğerlerin kümesidir.

::: theorem thm:sptr-closed-bounded (Spektrum kompakttır)
1. $|z| > \lVert T \rVert$ ise $z$ rezolvent kümesindedir ve şunlar geçerlidir:
$$ R(z) = \sum_{n=0}^{\infty} \frac{T^n}{z^{n+1}} , \qquad \lVert R(z) \rVert \le \frac{1}{|z| - \lVert T \rVert} . $$ {#eq:sptr-neumann}
2. $w$ rezolvent kümesinde ve $|z - w| < 1/\lVert R(w) \rVert$ olsun. O zaman $z$ rezolvent kümesindedir ve şu geçerlidir:
$$ R(z) = \sum_{n=0}^{\infty} (w - z)^n R(w)^{n+1} . $$ {#eq:sptr-local}
3. $\sigma(T)$ spektrumu kapalıdır ve $|z| \le \lVert T \rVert$ kapalı diskinin içindedir. Demek ki kompakttır. Rezolvent, rezolvent kümesi üzerinde süreklidir.
:::

::: proof
Madde 1 için, $\lVert T/z \rVert < 1$ ile $z - T = z (I - T/z)$ yazın. Karmaşık skalerler için aynı ispatla geçerli olan Neumann serisi (@prop:cmap-neumann) gereğince, $I - T/z$'nin sınırlı tersi $\sum_n T^n/z^n$'dir ve bunun normu en çok $1/(1 - \lVert T \rVert/|z|)$'dir. $z$ ile bölün.

Madde 2 için şöyle yazın:
$$ z - T = (w - T) - (w - z) = (w - T) \big( I - (w - z) R(w) \big) . $$
$(w - z) R(w)$'nin normu $1$'den küçüktür. Demek ki, yine @prop:cmap-neumann gereğince, ikinci çarpanın tersi $\sum_n (w - z)^n R(w)^n$'dir ve $z - T$'nin tersi $\sum_n (w - z)^n R(w)^n R(w)$'dir; bu, @eq:sptr-local eşitliğidir.

Madde 3 için, 2. madde rezolvent kümesinin açık olduğunu gösterir, dolayısıyla $\sigma(T)$ kapalıdır. Madde 1, onun diskin içinde olduğunu gösterir. $\mathbb{C}$'nin kapalı ve sınırlı bir kümesi kompakttır. $q = |z - w| \lVert R(w) \rVert < 1$ ile @eq:sptr-local, $\lVert R(z) - R(w) \rVert \le \sum_{n \ge 1} q^n \lVert R(w) \rVert = \lVert R(w) \rVert q/(1 - q)$ verir ve bu, $z \to w$ iken $0$'a yakınsar.
:::

::: lean thm:sptr-closed-bounded
:::

Madde 2 ayrıca rezolvent için bir alt sınır verir. $w$ merkezli ve $1/\lVert R(w) \rVert$ yarıçaplı disk $\sigma(T)$'nin hiçbir noktasını içermez, dolayısıyla şu geçerlidir:
$$ \lVert R(w) \rVert \ge \frac{1}{\operatorname{dist}(w, \sigma(T))} . $$ {#eq:sptr-distance}
@fig:sptr-matrix içindeki resmin bir matris için gösterdiği gibi, rezolventin normu spektrumun yakınında büyür.

## Spektrumun üç parçası

Bir matris için spektrumun her noktası bir özdeğerdir. Bir operatör için $z - T$'nin tersinirliği üç biçimde bozulabilir.

::: definition def:sptr-parts (Nokta spektrumu, sürekli spektrum ve artık spektrum)
1. $z - T$'nin birebir olmadığı $z \in \mathbb{C}$ sayılarının $\sigma_p(T)$ kümesine **nokta spektrumu** (point spectrum) denir. Bunlar $T$'nin özdeğerleridir.
2. $z - T$'nin birebir olduğu ve görüntü kümesinin yoğun olduğu, ama örten olmadığı $z$ sayılarının $\sigma_c(T)$ kümesine **sürekli spektrum** (continuous spectrum) denir.
3. $z - T$'nin birebir olduğu ve görüntü kümesinin yoğun olmadığı $z$ sayılarının $\sigma_r(T)$ kümesine **artık spektrum** (residual spectrum) denir.
:::

::: lean def:sptr-parts
:::

Üç küme ayrıktır ve $\sigma(T)$'nin içindedir. Onu örterler: $z - T$ birebir ve örten ise sınırlı ters teoremi gereğince sınırlı bir tersi vardır ve $z \notin \sigma(T)$ olur. Demek ki şu geçerlidir:
$$ \sigma(T) = \sigma_p(T) \cup \sigma_c(T) \cup \sigma_r(T) . $$

## Yaklaşık özdeğerler

::: definition def:sptr-approximate (Yaklaşık özdeğer)
$\lVert x_n \rVert = 1$ ve $\lVert (z - T) x_n \rVert \to 0$ olan $x_n \in X$ vektörleri varsa $z \in \mathbb{C}$ sayısına $T$'nin bir **yaklaşık özdeğer**i (approximate eigenvalue) denir. $x_n$ vektörlerine **yaklaşık özvektörler** (approximate eigenvectors) denir.
:::

::: lean def:sptr-approximate
:::

Bir $z$ yaklaşık özdeğeri $\sigma(T)$'nin içindedir. Aksi hâlde $1 = \lVert R(z) (z - T) x_n \rVert \le \lVert R(z) \rVert \lVert (z - T) x_n \rVert \to 0$ olurdu. Her özdeğer bir yaklaşık özdeğerdir; $x_n$ olarak normu $1$ olan sabit bir özvektör alınır. Sürekli spektrumun bir $z$ noktası da bir yaklaşık özdeğerdir. $z - T$'nin görüntü kümesi yoğundur ve $X$'in tamamı değildir, dolayısıyla kapalı değildir. @thm:bop-closed-range gereğince $z - T$ alttan sınırlı değildir ve bu, $x_n$'leri verir.

@fig:sptr-approximate içindeki resim, $M$ çarpma operatörünün $z = \frac12$ için yaklaşık özvektörlerini gösteriyor. $I_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$ ile $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ olsun. O zaman $\lVert f_n \rVert = 1$'dir ve $I_n$ üzerinde $|\frac12 - x| \le \frac{1}{2n}$ olur, dolayısıyla şu geçerlidir:
$$ \Big\lVert \Big( \frac12 - M \Big) f_n \Big\rVert^2 = n \int_{I_n} \Big| \frac12 - x \Big|^2 dx \le \frac{1}{4 n^2} . $$

::: figure fig:sptr-approximate {fig=n7-sptr-approximate width=0.8}
Solda: $n = 2$, $4$ ve $8$ için, merkezi $\frac12$ ve uzunluğu $1/n$ olan $I_n$ aralıkları üzerinde $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ fonksiyonları. Her birinin $L^2[0, 1]$ içindeki normu $1$'dir. Sağda: $(\frac12 - x) f_n(x)$ çarpımları, yani $f_n$'nin $\frac12 - M$ altındaki görüntüleri; $n$ büyüdükçe küçülürler.
:::

::: proposition prop:sptr-boundary (Spektrumun sınırı)
$\sigma(T)$'nin her sınır noktası $T$'nin bir yaklaşık özdeğeridir.
:::

::: lean prop:sptr-boundary
:::

İspatı, @eq:sptr-distance alt sınırıyla, @exr:sptr-boundary verir.

## Kaydırmalar ve çarpma operatörü

Kaydırmaların $\ell^2$ üzerindeki spektrumları $\overline{\mathbb{D}} = \{ z : |z| \le 1 \}$ kapalı birim diskini doldurur, ama parçaları farklıdır. @fig:sptr-shift-parts içindeki resim parçaları gösteriyor. Açık disk için $\mathbb{D} = \{ z : |z| < 1 \}$ yazın.

::: proposition prop:sptr-shift (Sağa kaydırmanın spektrumu)
$\ell^2$ üzerindeki $S$ sağa kaydırması için $\sigma(S) = \overline{\mathbb{D}}$'dir. Nokta spektrumu boştur, artık spektrum $\mathbb{D}$'dir ve sürekli spektrum birim çemberdir.
:::

::: proof
$\lVert S \rVert = 1$ olduğundan @thm:sptr-closed-bounded gereğince $\sigma(S)$, $\overline{\mathbb{D}}$'nin içindedir. @ex:sptr-shift-no-eigenvalue gereğince $S$'nin özdeğeri yoktur. $|z| \le 1$ olsun. @prop:sptr-kernel-range ve $(z - S)^* = \overline{z} - S^*$ gereğince $z - S$'nin görüntü kümesi, ancak ve ancak $S^* y = \overline{z} y$ denkleminin yalnızca $y = 0$ çözümü varsa yoğundur. Bu denklem $y_{k+1} = \overline{z} \, y_k$ demektir, dolayısıyla $y = y_1 (1, \overline{z}, \overline{z}^2, \ldots)$ olur.

$|z| < 1$ ise bu $y$ dizisi $\ell^2$ içindedir, dolayısıyla görüntü kümesi yoğun değildir ve $z \in \sigma_r(S)$ olur. $|z| = 1$ ise her $k$ için $|y_k| = |y_1|$'dir ve $y \in \ell^2$ olması $y = 0$'ı zorunlu kılar. Demek ki görüntü kümesi yoğundur. $\sigma(S)$ kapalı olduğundan ve $\mathbb{D}$'yi içerdiğinden çemberi de içerir ve çember sürekli spektrumdur.
:::

::: lean prop:sptr-shift
:::

::: proposition prop:sptr-left-shift (Sola kaydırmanın spektrumu)
$\ell^2$ üzerindeki $S^*$ sola kaydırması için $\sigma(S^*) = \overline{\mathbb{D}}$'dir. Nokta spektrumu, özvektörleri $(1, z, z^2, \ldots)$ olan $\mathbb{D}$'dir, sürekli spektrum birim çemberdir ve artık spektrum boştur.
:::

::: proof
$S^* x = z x$ denklemi $x_{k+1} = z x_k$ demektir, dolayısıyla $x = x_1 (1, z, z^2, \ldots)$ olur. Bu dizi, ancak ve ancak $|z| < 1$ ve $x_1 \ne 0$ ise $\ell^2$ içindedir ve $x \ne 0$'dır. Demek ki $\sigma_p(S^*) = \mathbb{D}$'dir. $\lVert S^* \rVert \le 1$ ve spektrum kapalı olduğundan $\sigma(S^*) = \overline{\mathbb{D}}$'dir. $|z| = 1$ olsun. O zaman $z - S^*$ birebirdir ve $\overline{z} - S$ birebir olduğundan, @prop:sptr-kernel-range gereğince görüntü kümesi yoğundur. Demek ki çember sürekli spektrumdur.
:::

::: lean prop:sptr-left-shift
:::

::: figure fig:sptr-shift-parts {fig=n7-sptr-shift-parts width=0.8}
$\ell^2$ üzerindeki iki kaydırmanın spektrumunun parçaları. Solda, $S$ sağa kaydırması: açık disk artık spektrum, çember sürekli spektrumdur. Sağda, $S^*$ sola kaydırması: açık disk nokta spektrumudur, çember ise yine sürekli spektrumdur.
:::

İki ispat eşleniği iki kez kullandı. Bu genel bir kuraldır. Bir $H$ Hilbert uzayında, $T^{**} = T$ olduğundan, @thm:sptr-adjoint teoreminin 5. maddesi, $z - T$'nin ancak ve ancak $(z - T)^* = \overline{z} - T^*$'ın sınırlı bir tersi varsa sınırlı bir tersi olduğunu gösterir. Demek ki şu geçerlidir:
$$ \sigma(T^*) = \{ \overline{z} : z \in \sigma(T) \} . $$
@prop:sptr-kernel-range gereğince $z \in \sigma_r(T)$ ise, iki kaydırmada olduğu gibi, $\overline{z} \in \sigma_p(T^*)$ olur.

::: proposition prop:sptr-multiplication ($M$ operatörünün spektrumu)
$L^2[0, 1]$ üzerindeki $M$ çarpma operatörü için $\sigma(M) = \sigma_c(M) = [0, 1]$'dir.
:::

::: proof
$z \notin [0, 1]$ olsun. $h(x) = 1/(z - x)$ fonksiyonu $[0, 1]$ üzerinde süreklidir ve $|h| \le 1/\operatorname{dist}(z, [0, 1])$ olur; $h$ ile çarpma $z - M$'nin sınırlı bir tersidir. Demek ki $\sigma(M) \subseteq [0, 1]$'dir. $z \in [0, 1]$ olsun. Uzunluğu $1/n$ olan ve $z$'yi içeren $I_n \subseteq [0, 1]$ aralıklarını alın. Yukarıda $z = \frac12$ için olduğu gibi, $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ fonksiyonu $\lVert (z - M) f_n \rVert \le 1/n$ verir. Demek ki $z$ bir yaklaşık özdeğerdir ve $z \in \sigma(M)$ olur. @ex:sptr-multiplication-no-eigenvalue gereğince $z - M$ birebirdir. $M^* = M$ olduğundan, @prop:sptr-kernel-range gereğince görüntü kümesi yoğundur. Demek ki $z \in \sigma_c(M)$ olur.
:::

::: lean prop:sptr-multiplication
:::

::: check chk:sptr-spectrum
1. $P$, bir Hilbert uzayının, ne $\{0\}$ ne de bütün uzay olan kapalı bir alt uzay üzerine ortogonal izdüşümü olsun. $\sigma(P)$ ve $R(z)$'yi bulun.
2. $\ell^2$ üzerinde $2 S$'nin spektrumunu ve onun üç parçasını bulun.
3. $T$'nin her $z$ yaklaşık özdeğerinin $|z| \le \lVert T \rVert$ koşulunu sağladığını doğrudan gösterin.
:::

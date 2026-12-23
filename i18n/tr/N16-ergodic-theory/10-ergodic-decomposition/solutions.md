---
title: "Çözümler"
source: content/N16-ergodic-theory/10-ergodic-decomposition/solutions.md
source_hash: "c875ce75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:edc-opening
1. İrrasyonel $x$ için limit, çember üzerindeki ortalama, yani $0$'dır. $x = 0$ için dönüşüm noktayı hareket ettirmez, dolayısıyla her ortalama $\cos 2\pi y$'dir.
2. $g$'dir, çünkü $g$ değişmezdir.
3. Hayır. Yörünge, ilk noktasının çemberinde kalır.
:::

::: answer chk:edc-factors
1. Bir noktalı çarpan ve, izomorfizma farkıyla, sistemin kendisi.
2. Hayır. Her $T^{-1}A$ kümesi, $x$ ile birlikte $x + \frac12$'yi de içerir. $[0, \frac12)$ kümesi, sıfır ölçülü bir küme farkıyla, böyle bir kümeyle aynı değildir.
3. İki taraf da $\frac12$'dir. $\cos^2 2\pi y$'nin çember üzerindeki ortalaması $\frac12$'dir ve $f(F(x, y)) = \cos^2 2\pi(y + x)$'in $y$'ye göre ortalaması aynıdır.
:::

::: answer chk:edc-disintegration
1. Birinci durumda bütün $x$'ler için $\mu_x = \mu$, ikincide $\mu_x = \delta_x$'tir.
2. @eq:edc-functional eşitlikleri, $f, g, p, q$'nun her seçimi için sıfır ölçülü bir kümenin dışında geçerlidir. Sayılamaz çoklukta seçim için sıfır ölçülü kümelerin birleşimi sıfır ölçülü bir küme olmayabilir.
3. $x > 0$ üzerindeki doğruya $\int_0^1 4xt \, dt = 2x$ yoğunluğu düşer. Demek ki $\mu_x$'in onun üzerindeki yoğunluğu $\frac{4xt}{2x} = 2t$'dir. Bu $x$'e bağlı değildir, dolayısıyla $x$ ve $y$ bağımsızdır.
:::

::: answer chk:edc-ergodic
1. $\frac25$'in $1$ modülünde katları $0, \frac15, \dots, \frac45$'tir. Demek ki $\mu_x$, beş $x + \frac k5$ noktası üzerindeki düzgün ölçüdür.
2. Bütün kümeler değişmez olduğundan $\mu_x = \delta_x$'tir.
3. Birinci parçada limit $\frac56 \cdot 0.9 + \frac16 \cdot 0.5 = \frac56$'dır. İkinci parçada $0$'dır.
:::

::: answer chk:edc-unique
1. $P = \frac12 (\delta_{\nu_{0.3}} + \delta_{\nu_{0.6}})$'dır. Entropi $0.8813$ ile $0.9710$'un ortalaması, yani $0.9261$ bittir.
2. @prop:edc-unique önermesinin 3. maddesi gereğince $\{\rho, \rho'\} = \{\nu, \nu'\}$'dür.
3. Hayır. Bir Bernoulli ölçüsü için iki tura olasılığı bir tura olasılığının karesidir ve $0.225 \ne 0.45^2$'dir.
:::

::: answer chk:edc-relative
1. İki bloğun her birinde dört nokta vardır, dolayısıyla sekiz tanedir. Bir noktanın ağırlığı $\frac12 \cdot \frac12 \cdot \frac12 = \frac18$'dir.
2. İntegral $\int \lvert \mathbb{E}[f \mid \mathcal{Y}] \rvert^2 \, d\mu$'dür. Demek ki ancak ve ancak hemen her yerde $\mathbb{E}[f \mid \mathcal{Y}] = 0$ ise $0$'dır.
3. $F^n(x, y)$'nin ikinci koordinatı $y + nx + \frac{n(n-1)}2 \alpha$'dır. Demek ki $g \cdot U^n f$, $x$'in mutlak değeri $1$ olan bir fonksiyonudur ve sol taraf $1$'dir. Sağ tarafta integrali alınan fonksiyon $e^{-2\pi i(y - y')} e^{2\pi i(y - y')} = 1$'dir.
:::

::: answer chk:edc-joinings
1. Evet. Dönmenin ayrık spektrumu vardır, ikiye katlama dönüşümü ise karıştırıcı, dolayısıyla zayıf karıştırıcıdır.
2. $2$ ve $3$ uzunlukları için çarpım dönüşümünün, uzunluğu $6$ olan bir tek döngüsü vardır. Biricik değişmez olasılık ölçüsü çarpımdır, dolayısıyla döngüler ayrışıktır. $2$ ve $4$ uzunlukları için çarpım dönüşümünün uzunluğu $4$ olan iki döngüsü vardır. Bunlardan biri üzerindeki düzgün ölçü de bir birleştirmedir, dolayısıyla ayrışık değildirler.
3. $Pf$ fonksiyonu sabit olmayan bir özfonksiyon olabilir. Köşegen üzerindeki birleştirme için $Pf = f$'dir.
:::

::: answer chk:edc-module
1. Birincisi $L^2(\mu)$ içindeki Cauchy-Schwarz eşitsizliğidir. İkincisi $\int H(x, x') f(x') \, d\mu(x')$ integral operatörüdür.
2. Burada $\mu_x = \delta_x$'tir, dolayısıyla $(H * f)(x) = H(x, x) f(x)$'tir.
3. İki ikinci koordinat da aynı $x$ kadar büyür, dolayısıyla $y - y'$ değişmez. $g = e^{2\pi i y}$ için $\int_0^1 e^{2\pi i (y - t)} e^{2\pi i t} \, dt = e^{2\pi i y}$ elde ederiz.
:::

::: answer chk:edc-computing
1. $0, 0, -1$ parçalarını ve $2$ büyüklüklerini.
2. $\sqrt{0.1 \cdot 0.9 / 10^4} = 0.003$.
3. Hangi noktaların aynı parçada olduğunu bilmeyiz, dolayısıyla şeritleri bilmeyiz. Noktaların uzun yörüngeleri bunu gösterirdi.
:::

## Çözümler

::: solution exr:edc-permutation
Değişmez bir ölçünün her döngü üzerindeki ağırlıkları eşittir. Demek ki, $\rho$, $\{1, 2\}$ üzerinde, $\rho'$ de $\{3, 4, 5\}$ üzerinde düzgün olmak üzere, $0 \le a \le 1$ ile $a \rho + (1 - a) \rho'$ biçimindedir. Düzgün ölçü $\frac25 \rho + \frac35 \rho'$'dür. Ergodik parçaları $\rho$ ve $\rho'$'dür.
:::

::: solution exr:edc-first-coordinate
$\mathbb{E}[f \mid \mathcal{Y}](x, y) = \int_0^1 (x + t)^2 \, dt = x^2 + x + \frac13$. Bu fonksiyon $\mathcal{Y}$-ölçülebilirdir ve Fubini teoremi gereğince her $C \times [0, 1]$ kümesi üzerindeki integrali $f$'ninkiyle aynıdır.
:::

::: solution exr:edc-partition
$x \in A_i$ için $\mu_x(B) = \frac{\mu(B \cap A_i)}{\mu(A_i)}$ olsun. Sınırlı ölçülebilir $f$ için $x \mapsto \int f \, d\mu_x$ fonksiyonu her $A_i$ üzerinde sabittir, dolayısıyla $\mathcal{Y}$-ölçülebilirdir. $A_i$ üzerindeki integrali $\mu(A_i) \cdot \frac{1}{\mu(A_i)} \int_{A_i} f \, d\mu = \int_{A_i} f \, d\mu$'dür. $\mathcal{Y}$'nin her kümesi $A_i$ kümelerinin bir birleşimidir, dolayısıyla fonksiyon $\mathbb{E}[f \mid \mathcal{Y}]$'dir.
:::

::: solution exr:edc-rational-rotation
$p$ ve $q$'nun ortak çarpanı olmadığından $\frac pq$'nun $1$ modülündeki katları, $0 \le k < q$ olmak üzere bütün $\frac kq$'lardır. Demek ki $x$'in yörüngesi $q$ tane $x + \frac kq$ noktasından oluşur ve $T$ bunların üzerinde bir döngüdür. Bir küme ancak ve ancak $x$ ile birlikte bütün bu noktaları içeriyorsa değişmezdir. Demek ki $\mathbb{E}[f \mid \mathcal{I}](x)$, $f$'nin bunlar üzerindeki ortalamasıdır: bu ortalama değişmez bir fonksiyondur ve $\frac kq$ kadar dönmeler $m$'yi koruduğundan, her değişmez küme üzerindeki integrali $f$'ninkiyle aynıdır. Demek ki $\mu_x$, $q$ nokta üzerindeki düzgün ölçüdür. $q$'ya bağlıdır, $p$'ye bağlı değildir.
:::

::: solution exr:edc-point-mass
Sıfır ölçülü kümeler farkıyla $\mathcal{Y} = \mathcal{B}$ olsun. @thm:edc-disintegration ispatındaki sayılabilir yoğun $D$ kümesindeki $f$ için, hemen hemen her $x$ için $\int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x) = f(x)$'tir. Bütün $f \in D$ için sıfır ölçülü bir tek küme yeter, dolayısıyla hemen hemen her $x$ için $\mu_x = \delta_x$'tir.

Tersine, hemen hemen her $\mu_x$ bir nokta kütlesi olsun ve $A \in \mathcal{B}$ olsun. O zaman hemen hemen her $x$ için $\mu_x(A)$, $0$ ya da $1$'dir. $C = \{ x : \mu_x(A) = 1 \}$ olsun. Bu küme $\mathcal{Y}$'ye aittir ve $\mathbb{E}[1_A \mid \mathcal{Y}] = 1_C$'dir. $C$ üzerinde ve tümleyeni üzerinde integral alın: $\mu(A \cap C) = \mu(C)$ ve $\mu(A \setminus C) = 0$'dır. Demek ki sıfır ölçülü bir küme farkıyla $A = C$'dir.
:::

::: solution exr:edc-double-skew
$x$'in çemberi üzerinde dönüşüm $2x$ kadar dönmedir ve $2x$ ancak ve ancak $x$ irrasyonel ise irrasyoneldir. Demek ki irrasyonel $x$ için her sürekli $f$'nin ortalamaları, @sec:edc-opening kısmındaki gibi, çember üzerindeki ortalamasına yakınsar. Bu, hemen her yerde $\mathbb{E}[f \mid \mathcal{I}](x, y) = \int_0^1 f(x, t) \, dt$ verir ve $\mu_x$, $x$'in çemberi üzerindeki Lebesgue ölçüsüdür. İrrasyonel dönme ergodik olduğundan bu ergodik bir ölçüdür. $x = \frac12$ çemberi üzerinde $1$ kadar dönme birim dönüşümdür ve oradaki parçalar noktalar olurdu. Ama bu çemberin ölçüsü $0$'dır ve koşullu ölçüler yalnızca sıfır ölçülü bir küme farkıyla belirlidir.
:::

::: solution exr:edc-commute
$A \in \mathcal{Y}$ olsun. $f = 1_A$ için varsayım $1_{T^{-1}A} = \mathbb{E}[1_A \mid \mathcal{Y}] \circ T = \mathbb{E}[1_{T^{-1}A} \mid \mathcal{Y}]$ verir. Demek ki $T^{-1}A$, sıfır ölçülü bir küme farkıyla, $\mathcal{Y}$'nin bir kümesiyle aynıdır.

Şimdi $A' = TA$ olsun; bu, sıfır ölçülü bir küme farkıyla ölçülebilir bir kümedir ve $T^{-1}A' = A$'dır. $f = 1_{A'}$ için $\mathbb{E}[1_{A'} \mid \mathcal{Y}] \circ T = \mathbb{E}[1_A \mid \mathcal{Y}] = 1_A = 1_{A'} \circ T$ elde ederiz. $T$ tersinir olduğundan ve $\mu$'yü koruduğundan bu, hemen her yerde $\mathbb{E}[1_{A'} \mid \mathcal{Y}] = 1_{A'}$ verir. Demek ki $A'$ bir $A'' \in \mathcal{Y}$ kümesiyle, $A = T^{-1}A'$ de $T^{-1}A''$ ile aynıdır. İki kapsama da geçerlidir, dolayısıyla sıfır ölçülü kümeler farkıyla $T^{-1}\mathcal{Y} = \mathcal{Y}$'dir.
:::

::: solution exr:edc-mixture
$\nu(A) \ne \nu'(A)$ olan bir $A$ kümesi vardır. $G$, $A_N 1_A(x)$'in $\nu(A)$'ya yakınsadığı $x$'lerin kümesi olsun. $G$ değişmezdir: $x$'teki ve $Tx$'teki ortalamalar en çok $\frac2N$ kadar farklıdır. @thm:bkh-birkhoff gereğince $\nu(G) = 1$'dir. $\nu'$'ye göre hemen hemen her $x$ için ortalamalar $\nu'(A)$'ya yakınsar, dolayısıyla $\nu'(G) = 0$'dır. Demek ki $G$'nin $a \nu + (1 - a) \nu'$ için ölçüsü $a$'dır ve $0 < a < 1$'dir.
:::

::: solution exr:edc-common-factor
$\pi : X \to Z$ ve $\pi' : X' \to Z$ çarpan dönüşümleri, $\lambda$ da $Z$ üzerindeki göreli bağımsız birleştirme olsun. Bu bir birleştirmedir: $A \in \mathcal{B}$ için $\lambda(A \times X') = \int \mu_z(A) \, d\zeta(z) = \mu(A)$'dır ve aynısı $X'$ için de geçerlidir. @thm:edc-disintegration teoreminin 4. maddesi gereğince $T \times T'$, hemen hemen her $z$ için $\mu_z \times \mu'_z$'yi $\mu_{Rz} \times \mu'_{Rz}$'ye götürür ve $R$, $\zeta$'yı korur. Demek ki $T \times T'$, $\lambda$'yı korur.

$C$, $Z$'nin ölçülebilir bir kümesi olsun. Hemen hemen her $z$ için $\mu_z$ ve $\mu'_z$ ölçüleri $z$'nin lifleri üzerinde yaşar. Demek ki
$$ \lambda(\pi^{-1}C \times \pi'^{-1}C) = \int 1_C(z) \, 1_C(z) \, d\zeta(z) = \zeta(C) . $$
Sistemler ayrışıktır, dolayısıyla $\lambda$ çarpımdır ve aynı sayı $\mu(\pi^{-1}C) \, \mu'(\pi'^{-1}C) = \zeta(C)^2$'dir. Demek ki $\zeta(C)$, $0$ ya da $1$'dir.
:::

::: solution exr:edc-everywhere
*Ölçüler.* Sabit tutulan bir $x$ için $C(K)$ üzerindeki $f \mapsto f^*(x)$ dönüşümü doğrusal ve pozitiftir ve $1^* = 1$'dir. @thm:rmk-riesz gereğince $f^*(x) = \int f \, d\mu_x$ olan bir $\mu_x$ olasılık ölçüsü vardır. Varsayım gereği bu, $x$'e göre süreklidir. $f \circ T$ ile $f$'nin $x$'teki ortalamaları en çok $\frac2N \max \lvert f \rvert$ kadar farklıdır, dolayısıyla $(f \circ T)^* = f^*$'dır ve $\mu_x$ değişmezdir. Aynı biçimde $f^*(Tx) = f^*(x)$'tir.

*Ergodiktirler.* $F$, $x$'in yörüngesinin kapanışı olsun. $f^*$ sürekli ve yörünge üzerinde sabit olduğundan $F$ üzerinde $f^* = f^*(x)$'tir. Üstelik $\mu_x(F) = 1$'dir: $f(z) = \min(1, d(z, F))$ fonksiyonu yörünge üzerinde $0$'dır, dolayısıyla $\int f \, d\mu_x = f^*(x) = 0$'dır. Demek ki her $f \in C(K)$ için, $\mu_x$'e göre hemen hemen her $z$ için $A_N f(z)$ ortalamaları $f^*(z) = f^*(x) = \int f \, d\mu_x$'e yakınsar. @thm:edc-ergodic-decomposition ispatının son adımı $\mu_x$'in ergodik olduğunu gösterir.

*Başkası yoktur.* $\nu$ ergodik olsun. @thm:bkh-birkhoff gereğince, sayılabilir yoğun bir kümedeki bütün $f$'ler için $A_N f(z) \to \int f \, d\nu$ olan bir $z$ vardır. Bu $f$'ler için $\int f \, d\mu_z = \int f \, d\nu$ elde ederiz, dolayısıyla $\nu = \mu_z$'dir.

*Açılış.* $f(x, y) = \cos 2\pi y$ için ortalamalar her noktada yakınsar, çünkü her yörünge kendi çemberinde yoğundur ya da sonludur. Ama irrasyonel $x$ için $f^*(x, y) = 0$ ve $f^*(0, y) = \cos 2\pi y$'dir. Demek ki $f^*$ sürekli değildir ve varsayım sağlanmaz.
:::

::: solution exr:edc-self
$(x, x)$'in $\lambda$ dağılımı, sistemin kendisiyle bir birleştirmesidir ve $\lambda(A \times B) = \mu(A \cap B)$'dir. Sistem kendisinden ayrışık ise $\lambda = \mu \times \mu$'dür ve $B = A$, $\mu(A) = \mu(A)^2$ verir. Demek ki $\mu(A)$, $0$ ya da $1$'dir.

Tersine, bütün ölçüler $0$ ya da $1$ olsun ve $\lambda$ bir birleştirme olsun. $\mu(A) = 0$ ya da $\mu(B) = 0$ ise $\lambda(A \times B) = 0 = \mu(A) \mu(B)$'dir. İkisi de $1$ ise $A \times B$'nin tümleyeni, ölçüsü $0$ olan $(A^c \times X) \cup (X \times B^c)$ tarafından kapsanır. Demek ki $\lambda(A \times B) = 1$'dir. Dolayısıyla $\lambda = \mu \times \mu$'dür.
:::

::: solution exr:edc-extremes
@eq:edc-relative-integral gereğince $\lambda(A \times B) = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu$'dür. $\mathcal{Y} = \{\emptyset, X\}$ için bu $\mu(A) \mu(B)$'dir, dolayısıyla $\lambda = \mu \times \mu$'dür. $\mathcal{Y} = \mathcal{B}$ için $\mu(A \cap B)$'dir, dolayısıyla $\lambda$, $(x, x)$'in dağılımıdır. Bu dağılım köşegen üzerinde yaşar; köşegen, çarpan dönüşümü olarak birim dönüşüm için $X \times_Y X$'tir. @exr:edc-self gereğince ikisi ancak ve ancak her ölçülebilir kümenin ölçüsü $0$ ya da $1$ ise eşittir. Standart bir uzayda $\mu$, o zaman @exr:edc-point-mass gereğince bir nokta kütlesidir, çünkü sıfır ölçülü kümeler farkıyla $\mathcal{B} = \{\emptyset, X\}$ ve $\mu_x = \mu$'dür.
:::

::: solution exr:edc-exchangeable
@prop:mconv-de-finetti gereğince $[0, 1]$ üzerinde öyle bir $\rho$ dağılımı vardır ki, içinde $k$ tane $1$ bulunan her $w = w_0 \dots w_{n-1}$ kelimesi için
$$ \mu(x_0 \dots x_{n-1} = w) = \int \theta^k (1 - \theta)^{n - k} \, d\rho(\theta) = \int \nu_\theta(x_0 \dots x_{n-1} = w) \, d\rho(\theta) . $$
Silindirler σ-cebiri üreten bir π-sistemi oluşturur, dolayısıyla bütün ölçülebilir $A$'lar için $\mu(A) = \int \nu_\theta(A) \, d\rho(\theta)$'dır. Kaydırma her $\nu_\theta$'yı korur, dolayısıyla $\mu$'yü de korur. Her $\nu_\theta$, @prop:mps-bernoulli-ergodic gereğince ergodiktir; bu, $\nu_\theta$'nın bir sabit noktadaki nokta kütlesi olduğu $\theta = 0$ ve $\theta = 1$ için de geçerlidir. $\rho$'nun $\theta \mapsto \nu_\theta$ altındaki $P$ görüntüsü, ergodik ölçüler üzerinde ortalaması $\mu$ olan bir ölçüdür. @prop:edc-unique gereğince bu, ergodik ayrışımdır. Demek ki ergodik parçalar $\nu_\theta$'lardır ve $\theta$, dizideki birlerin oranının limitidir.

Kaydırma $\mu$ için ergodik ise, teklik gereğince $P$, $\mu$'deki nokta kütlesidir, dolayısıyla bir $\theta$ için $\mu = \nu_\theta$'dır. Ergodik ölçülerin hepsi bu türden değildir. $0101\dots$ ve $1010\dots$ dizilerinden oluşan iki dizi üzerindeki düzgün ölçü ergodiktir. $01$ kelimesinin $0, 1$ yerlerindeki olasılığı $\frac12$'dir. $1$ ve $2$ yerlerinin yer değiştirmesi $x_0 x_2 = 01$'e aynı olasılığı verirdi, ama bu olasılık $0$'dır.
:::

::: solution exr:edc-adjoint
$H^*(x, x') = \overline{H(x', x)}$ olsun. Eşlenik operatör $g \mapsto H^* * g$'dir. $f, g \in L^2(\mu)$ olsun. $\lvert f(x') \, g(x) \rvert$ fonksiyonu, Cauchy-Schwarz eşitsizliği gereğince ve $\lambda$'nın iki izdüşümü de $\mu$ olduğundan, $\lambda$ için integrallenebilirdir. @prop:edc-relative önermesinin 2. maddesi, kırpma yoluyla, integrallenebilir fonksiyonlar için de geçerlidir. Demek ki
$$ \langle H * f, g \rangle = \int \int H(x, x') \, f(x') \, \overline{g(x)} \, d\mu_x(x') \, d\mu(x) = \int H(x, x') \, f(x') \, \overline{g(x)} \, d\lambda(x, x') . $$
@eq:edc-relative-integral gereğince $x$ ile $x'$'nün yerlerini değiştirdiğimizde $\lambda$ değişmez. Demek ki bu şudur:
$$ \int H(x', x) \, f(x) \, \overline{g(x')} \, d\lambda(x, x') = \int f(x) \, \overline{\int \overline{H(x', x)} \, g(x') \, d\mu_x(x')} \, d\mu(x) = \langle f, H^* * g \rangle . $$
:::

::: solution exr:edc-entropy
$\xi$, $k$ hücreli sonlu bir bölüntü olsun. @sec:kse-entropy kısmındaki gibi $\xi_m^n$, $m \le j \le n$ olmak üzere $T^{-j}\xi$'lerin ortak incelmesidir. $H(\xi_0^{n-1} \mid \mathcal{I})$ entropisi, $A \in \xi_0^{n-1}$ olmak üzere $t = \mathbb{E}[1_A \mid \mathcal{I}](x) = \mu_x(A)$ değerleri üzerinden $-t \log t$'lerin toplamının integralidir. Demek ki $H(\xi_0^{n-1} \mid \mathcal{I}) = \int H_{\mu_x}(\xi_0^{n-1}) \, d\mu(x)$'tir.

*İki sınır.* @thm:kse-entropy-rules teoreminin 4. maddesi gereğince $H(\xi_0^{n-1} \mid \mathcal{I}) \le H(\xi_0^{n-1})$'dir. Öbür sınır için $\mathcal{J}$, $A \in \xi_0^{n-1}$ olmak üzere $\mathbb{E}[1_A \mid \mathcal{I}]$ fonksiyonlarının ürettiği σ-cebir olsun. Kule kuralı $\mathbb{E}[1_A \mid \mathcal{J}] = \mathbb{E}[1_A \mid \mathcal{I}]$ verir, dolayısıyla $H(\xi_0^{n-1} \mid \mathcal{I}) = H(\xi_0^{n-1} \mid \mathcal{J})$'dir. @thm:bkh-birkhoff gereğince bu fonksiyonlar hemen her yerde, $N \to \infty$ iken $\frac1N \sum_{j=n}^{n+N-1} 1_A(T^j x)$'in limitleridir. $j \ge n$ olmak üzere $T^{-j}A$ kümeleri $\xi_n^\infty$'a aittir, dolayısıyla sıfır ölçülü kümeler farkıyla $\mathcal{J} \subseteq \xi_n^\infty$'dur. Şimdi kuralların 4. maddesini, @eq:kse-chain zincir kuralını $n$ kez, kuralların 6. maddesini ve @prop:kse-rate önermesinin 2. maddesini kullanın:
$$ H(\xi_0^{n-1} \mid \mathcal{J}) \ge H(\xi_0^{n-1} \mid \xi_n^\infty) = \sum_{j = 0}^{n-1} H(T^{-j}\xi \mid \xi_{j+1}^\infty) = n \, H(\xi \mid \xi_1^\infty) = n \, h_\mu(T, \xi) . $$

*Tek bir bölüntü.* $n$'ye bölün ve $n \to \infty$ alın. Sağdaki sınır $h_\mu(T, \xi)$'ye yakınsar, dolayısıyla $\frac1n \int H_{\mu_x}(\xi_0^{n-1}) \, d\mu(x)$ de ona yakınsar. Hemen hemen her $x$ için $\mu_x$ ölçüsü değişmezdir, dolayısıyla integrali alınan $\frac1n H_{\mu_x}(\xi_0^{n-1})$, $h_{\mu_x}(T, \xi)$'ye yakınsar. $0$ ile $\log k$ arasındadır. Baskın yakınsaklık gereğince $h_\mu(T, \xi) = \int h_{\mu_x}(T, \xi) \, d\mu(x)$'tir.

*Supremum.* $X$ kompakt bir metrik uzayın bir alt kümesi olduğundan $\mathcal{B}$ σ-cebiri sayılabilir çoklukta $B_1, B_2, \dots$ kümesiyle üretilir. $\xi_i$, $l \le i$ olmak üzere $\{B_l, B_l^c\}$ bölüntülerinin ortak incelmesi olsun. Her biri bir öncekini inceltir ve birlikte $\mathcal{B}$'yi üretirler. @thm:kse-kolmogorov-sinai teoreminin 3. maddesi gereğince $\xi_i$ için entropiler, $\mu$ için $h_\mu(T)$'ye, hemen hemen her $\mu_x$ için $h_{\mu_x}(T)$'ye artarak yakınsar. Demek ki $h_{\mu_x}(T)$, $x$'e göre ölçülebilirdir ve formülü monoton yakınsaklık verir.
:::

::: solution exr:edc-choquet
$T$, kompakt $K$ metrik uzayının sürekli bir dönüşümü ve $M = M(K, T)$ olsun. $M$, $C(K)$'nin, yerel dışbükey olan zayıf-yıldız topolojili dual uzayının bir alt kümesidir. @prop:uqe-set gereğince dışbükey ve kompakttır. $C(K)$ ayrılabilir olduğundan metriklenebilirdir. @thm:uqe-extreme gereğince uç noktaları ergodik ölçülerdir. $\mu \in M$ olsun. Kaynağından aldığımız Choquet teoremi, uç noktaların kümesi üzerinde, her sürekli doğrusal $\varphi$ fonksiyoneli için $\varphi(\mu) = \int \varphi \, dP$ olan bir $P$ olasılık ölçüsü verir.

$f \in C(K)$ için $\varphi(\nu) = \int f \, d\nu$ fonksiyoneli doğrusal ve süreklidir. Demek ki $\int f \, d\mu = \int \big( \int f \, d\nu \big) dP(\nu)$'dür. Buna, $A$ bir Borel kümesi olmak üzere $f = 1_A$ için ihtiyacımız var. Kapalı $A$ için $f_n = \max(0, 1 - n \, d(\cdot, A))$ fonksiyonları süreklidir ve azalarak $1_A$'ya yakınsar. İki kez kullanılan baskın yakınsaklık gereğince $\mu(A) = \int \nu(A) \, dP(\nu)$'dür ve $\nu \mapsto \nu(A)$ ölçülebilirdir. Bu iki özelliği taşıyan $A$ kümeleri bir Dynkin sistemi, kapalı kümeler ise bir π-sistemi oluşturur. Demek ki @thm:salg-pi-lambda gereğince formül bütün Borel kümeleri için geçerlidir. Dolayısıyla $\mu$, ergodik ölçüler üzerindeki bir ölçü olan $P$'nin ortalamasıdır.
:::

::: solution exr:edc-zero-entropy
$(X, \mu, T)$'nin entropisi $0$ olsun, $(Y, \nu, S)$ Bernoulli kaydırması ve $\lambda$ bir birleştirme olsun. $\xi$, $X$'in sonlu bir bölüntüsü, $\eta$ da $Y$'nin $y_0$ sembolüne göre bölüntüsü olsun. İkisini de $X \times Y$'nin bölüntüleri olarak görürüz. Bütün entropiler $\lambda$ ve $T \times S$ dönüşümü içindir. Bir tek çarpanın bölüntüleri için bunlar o çarpanın entropileridir.

*Bir alt sınır.* Semboller bağımsızdır, dolayısıyla $H(\eta_0^{n-1}) = n H(\eta)$'dır. Zincir kuralı şunu verir:
$$ H(\eta_0^{n-1} \mid \xi_0^{n-1}) = H(\xi_0^{n-1} \vee \eta_0^{n-1}) - H(\xi_0^{n-1}) \ge n H(\eta) - H(\xi_0^{n-1}) , $$
ve $\frac1n H(\xi_0^{n-1}) \to h_\mu(T, \xi) = 0$'dır.

*Bir üst sınır.* $k \ge 1$ sayısını sabitleyin ve $n = kr$ olsun. $\eta_0^{n-1}$ bölüntüsü, $0 \le i < r$ olmak üzere kaydırılmış $\eta_{ik}^{ik + k - 1}$ bölüntülerinin ortak incelmesidir. Zincir kuralı ve @thm:kse-entropy-rules teoreminin 4. maddesi gereğince bir ortak incelmenin entropisi en çok entropilerin toplamıdır ve $\xi_0^{n-1}$, $T^{-ik}\xi$'yi inceltir. Demek ki kuralların 6. maddesi gereğince
$$ H(\eta_0^{n-1} \mid \xi_0^{n-1}) \le \sum_{i=0}^{r-1} H(\eta_{ik}^{ik+k-1} \mid T^{-ik}\xi) = r \, H(\eta_0^{k-1} \mid \xi) . $$
$r$'ye bölün ve $r \to \infty$ alın. İki sınır $H(\eta_0^{k-1} \mid \xi) \ge k H(\eta) = H(\eta_0^{k-1})$ verir. Demek ki eşitlik geçerlidir. Kuralların 4. maddesindeki eşitlik durumu gereğince, aşikâr σ-cebirle, $\eta_0^{k-1}$ ve $\xi$, $\lambda$ için bağımsızdır.

*Bütün kümeler.* $A \in \mathcal{B}$ olsun ve $C$, $Y$'nin, $-l$'den $l$'ye kadar olan yerlere bağlı bir silindiri olsun. O zaman $S^{-l}C$, $0$'dan $2l$'ye kadar olan yerlere bağlıdır, dolayısıyla $\eta_0^{2l}$'nin hücrelerinin bir birleşimidir. Bağımsızlığı $\{T^{-l}A, (T^{-l}A)^c\}$ bölüntüsü için kullanın:
$$ \lambda(A \times C) = \lambda(T^{-l}A \times S^{-l}C) = \mu(T^{-l}A) \, \nu(S^{-l}C) = \mu(A) \, \nu(C) . $$
$A \times C$ kümeleri $X \times Y$'nin σ-cebirini üreten bir π-sistemi oluşturur. Demek ki $\lambda = \mu \times \nu$'dür.
:::

::: solution exr:edc-cat-grid
Sayımı `examples/N16/decomposition/` içindeki `CatGrid`, `Components` ve `Order` fonksiyonları yapar. Bazı değerler:

| $N$ | matrisin mertebesi | döngüler | tam uzunluktaki döngüler üzerindeki noktalar | oran |
| --- | --- | --- | --- | --- |
| $2$ | $3$ | $2$ | $3$ | $0.7500$ |
| $5$ | $10$ | $5$ | $20$ | $0.8000$ |
| $10$ | $30$ | $10$ | $60$ | $0.6000$ |
| $11$ | $5$ | $25$ | $120$ | $0.9917$ |
| $30$ | $60$ | $46$ | $480$ | $0.5333$ |
| $59$ | $29$ | $121$ | $3480$ | $0.9997$ |
| $60$ | $60$ | $138$ | $2400$ | $0.6667$ |

$2 \le N \le 60$ için en küçük oran $N = 30$'da $\frac{480}{900}$'dür. Biri dışında bütün noktalar, $N = 4$ için ve aralıktaki her $N \ne 5$ asalı için tam uzunluktaki döngüler üzerindedir, başka hiçbir $N \ge 2$ için değildir.

Bir $N \ne 5$ asalı için bunun bir nedeni vardır. $t^2 - 3t + 1$ polinomunun diskriminantı $5$'tir, dolayısıyla matrisin, $N$ modülündeki tam sayıları içeren bir cisimde iki farklı $a$ ve $a^{-1}$ özdeğeri vardır. Matrisin $k$. kuvveti $0$ olmayan bir noktayı sabit bırakıyorsa $a^k = 1$ ya da $a^{-k} = 1$'dir, dolayısıyla ikisi de $1$'dir. Matris köşegenleştirilebilir, dolayısıyla $k$. kuvveti birim matristir. Demek ki $0$ sabit noktası dışında her döngünün uzunluğu mertebedir.
:::

::: solution exr:edc-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

theorem preimage_ae_eq_of_inter {X : Type*} [MeasurableSpace X]
    {μ : Measure X} [IsFiniteMeasure μ] {T : X → X}
    (hT : MeasurePreserving T μ μ) {B : Set X} (hB : MeasurableSet B)
    (h : μ (B ∩ T ⁻¹' B) = μ B) : T ⁻¹' B =ᵐ[μ] B := by
  have hC : MeasurableSet (B ∩ T ⁻¹' B) := hB.inter (hT.measurable hB)
  have hTB : μ (T ⁻¹' B) = μ B := hT.measure_preimage hB.nullMeasurableSet
  have h1 : (B ∩ T ⁻¹' B : Set X) =ᵐ[μ] B :=
    ae_eq_of_subset_of_measure_ge Set.inter_subset_left h.ge
      hC.nullMeasurableSet (measure_ne_top μ B)
  have h2 : (B ∩ T ⁻¹' B : Set X) =ᵐ[μ] T ⁻¹' B :=
    ae_eq_of_subset_of_measure_ge Set.inter_subset_right (hTB.trans h.symm).le
      hC.nullMeasurableSet (measure_ne_top μ _)
  exact h2.symm.trans h1
```

$B \cap T^{-1}B$ kümesi $B$'nin ve $T^{-1}B$'nin alt kümesidir ve üçünün sonlu ölçüsü aynıdır. Demek ki sıfır ölçülü kümeler farkıyla aynıdırlar. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

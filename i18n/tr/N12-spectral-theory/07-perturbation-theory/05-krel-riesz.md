---
title: "Riesz izdüşümleri ve kararlılık"
source: content/N12-spectral-theory/07-perturbation-theory/05-krel-riesz.md
source_hash: "c3fd13e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$ kapalı olsun. @thm:ubd-resolvent-analytic gereğince $\rho(A)$ açıktır ve $R(z) = (z - A)^{-1}$ orada analitiktir; $R(z) - R(w) = (w - z) R(z) R(w)$ rezolvent özdeşliği geçerlidir ve değerleri birbiriyle değişmelidir. Operatör değerli sürekli fonksiyonların eğri integralleri, Riemann toplamlarının norm limitleridir ve $\langle x, (\oint F) y \rangle = \oint \langle x, F y \rangle$'dir, dolayısıyla Cauchy teoremi (@thm:cint-general) onlara uygulanır.

::: definition def:krel-riesz-projection (Riesz izdüşümü)
$\Gamma$, $\rho(A)$'da saat yönünün tersine yönlendirilmiş bir $|z - z_0| = r$ çemberi olsun. $A$'nın $\Gamma$ için **Riesz izdüşümü** (Riesz projection) şudur:
$$ P_\Gamma = \frac{1}{2\pi i} \oint_\Gamma R(z) \, dz . $$ {#eq:krel-riesz}
:::

Bir matris için $R(z)$'nin $(z - \lambda)^{-1}$ terimi, Cauchy integral formülündeki gibi, $\Gamma$'nın içindeki $\lambda$ özdeğerlerini seçer. @fig:krel-riesz yalıtılmış bir özdeğerin çevresindeki bir çemberi gösterir.

::: proposition prop:krel-riesz-projection (Riesz izdüşümünün özellikleri)
$\Gamma$ ve $P = P_\Gamma$, @def:krel-riesz-projection tanımındaki gibi olsun; $D$, $\Gamma$'nın içindeki açık disk olsun ve $\sigma_{in} = \sigma(A) \cap D$, $\sigma_{out} = \sigma(A) \setminus D$ olsun.

1. $P^2 = P$'dir ve $P$ her $R(w)$ ile değişmelidir. $P$, $D(A)$'yı $D(A)$'nın içine götürür, $A P x = P A x$'tir ve $\operatorname{ran} P \subset D(A)$'dır.
2. $\mathcal{H}_1 = \operatorname{ran} P$ ve $\mathcal{H}_2 = \ker P$ ile $A$, sınırlı $A_1 = A|_{\mathcal{H}_1}$ operatörü ile kapalı $A_2 = A|_{D(A) \cap \mathcal{H}_2}$ operatörünün doğrudan toplamıdır ve $\sigma(A_1) = \sigma_{in}$, $\sigma(A_2) = \sigma_{out}$'tur. $\sigma_{in} = \emptyset$ ise $P = 0$'dır.
3. $A$ öz-eşlenikse $P = E(D \cap \mathbb{R})$'dir ve bu, ortogonal bir izdüşümdür. $\sigma_{in} = \{ \lambda \}$ ise $P$, $\ker(A - \lambda)$ üzerine izdüşümdür.
:::

::: proof
$\Gamma$ kompakt, $\sigma(A)$ kapalıdır, dolayısıyla bir $r - \delta \le |z - z_0| \le r + \delta$ dairesel halkası $\rho(A)$'da yatar. Bu dairesel halkada Cauchy teoremi gereğince, yarıçapları $r - \delta$ ile $r + \delta$ arasında olan çemberlerin hepsi aynı $P$'yi verir.

*Madde 1.* $\Gamma'$, $r' = r + \delta$ yarıçaplı çember olsun. Rezolvent özdeşliği ve Fubini teoremi (@thm:fub-fubini) gereğince
$$ P^2 = \frac{1}{(2\pi i)^2} \oint_\Gamma \oint_{\Gamma'} \frac{R(z) - R(w)}{w - z} \, dw \, dz = \frac{1}{2\pi i} \oint_\Gamma R(z) \, dz - \frac{1}{2\pi i} \oint_{\Gamma'} R(w) \Big( \frac{1}{2\pi i} \oint_\Gamma \frac{dz}{w - z} \Big) dw , $$
çünkü $\Gamma'$'nün içindeki $z$ için $\frac{1}{2\pi i} \oint_{\Gamma'} \frac{dw}{w - z} = 1$'dir. $\Gamma'$ üzerindeki, yani $\Gamma$'nın dışındaki $w$ için içteki integral $0$'dır, dolayısıyla $P^2 = P$'dir. Her $R(z)$, $R(w)$ ile değişmelidir, dolayısıyla $P R(w) = R(w) P$'dir. $x \in D(A)$ ve $w \in \rho(A)$ için $x = R(w) y$ yazın; o zaman $P x = R(w) P y \in D(A)$ ve $(w - A) P x = P y = P (w - A) x$'tir, dolayısıyla $A P x = P A x$'tir. Son olarak, $A R(z) = z R(z) - I$, $z$'ye göre süreklidir. $A$ kapalı olduğundan integralin içine geçer ve $A P = \frac{1}{2\pi i} \oint_\Gamma z R(z) \, dz$ sınırlıdır, dolayısıyla $\operatorname{ran} P \subset D(A)$'dır.

*Madde 2.* 1. madde gereğince $\mathcal{H} = \mathcal{H}_1 \oplus \mathcal{H}_2$, kapalı alt uzayların bir doğrudan toplamıdır; ikisi de $A$ ve her $R(w)$ altında değişmezdir ve $A_1$ sınırlıdır. $w \notin \Gamma$ için şöyle tanımlayın:
$$ S(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{R(z)}{w - z} \, dz . $$
$(w - A) R(z) = (w - z) R(z) + I$ ve $\frac{1}{2\pi i} \oint_\Gamma \frac{dz}{w - z}$ integrali $\Gamma$'nın dışındaki $w$ için $0$, içindeki $w$ için $-1$ olduğundan, dışarıdaki $w$ için $(w - A) S(w) = P$ ve içerideki $w$ için $(w - A) S(w) = P - I$ buluruz; $S(w)$ de 1. maddedeki gibi $A$ ile değişmelidir. Demek ki $S(w)$'nin $\mathcal{H}_1$'e kısıtlaması, $\Gamma$'nın dışındaki $w$ için $w - A_1$'in tersidir ve $-S(w)$'nin $\mathcal{H}_2$'ye kısıtlaması, içerideki $w$ için $w - A_2$'nin tersidir. $\Gamma$'yı dairesel halkanın içinde hareket ettirmek $\Gamma$'nın noktalarını da kapsar. Demek ki $\sigma(A_1) \subset D$ ve $\sigma(A_2) \cap D = \emptyset$'dir. $w - A$, ancak ve ancak $w - A_1$ ile $w - A_2$ tersinirse tersinir olduğundan $\sigma(A) = \sigma(A_1) \cup \sigma(A_2)$'dir; bu da $\sigma(A_1) = \sigma_{in}$ ve $\sigma(A_2) = \sigma_{out}$ verir. $\sigma_{in} = \emptyset$ ise $R$, kapalı diskin bir komşuluğunda analitiktir ve Cauchy teoremi gereğince $P = 0$'dır.

*Madde 3.* @prop:spub-integral gereğince $\langle x, R(z) x \rangle = \int (z - t)^{-1} \, d\mu_x(t)$'dir; $z \in \Gamma$ ve $\mu_x$'in üzerinde taşındığı $\sigma(A)$'nın $t$ noktaları için $|z - t| \ge \operatorname{dist}(\Gamma, \sigma(A)) > 0$'dır. Fubini teoremi ve Cauchy integral formülü (@thm:cif-integral-formula) gereğince
$$ \langle x, P x \rangle = \int \frac{1}{2\pi i} \oint_\Gamma \frac{dz}{z - t} \, d\mu_x(t) = \int \chi_D(t) \, d\mu_x(t) = \langle x, E(D \cap \mathbb{R}) x \rangle . $$
Kutuplama gereğince $P = E(D \cap \mathbb{R})$'dir. $\sigma_{in} = \{ \lambda \}$ ise $E(D \cap \mathbb{R}) = E(\{ \lambda \})$'dir; bu, @prop:spub-spectrum-support gereğince $\ker(A - \lambda)$ üzerine izdüşümdür.
:::

::: figure fig:krel-riesz {fig=n12-krel-riesz width=0.95}
(a) Spektrumu $\{ -1 \} \cup [1, 3]$ olan öz-eşlenik bir operatör ve $-1$ yalıtılmış özdeğerinin çevresindeki $\frac12$ yarıçaplı $\Gamma$ çemberi. Burada $P_\Gamma$, $-1$'in özuzayı üzerine izdüşürür. (b) $A = \operatorname{diag}(-1, 1, 1.5, 2, 2.5, 3)$ ve bütün elemanları $\frac16$ olan, dolayısıyla $\lVert K \rVert = 1$'i sağlayan $6 \times 6$ simetrik $K$ matrisi için $A + \beta K$'nin özdeğerleri, $\beta$'ya göre. Boyalı bant, $\Gamma$'nın içindeki diskin gerçek kısmıdır. Her özdeğer en çok $\lVert \beta K \rVert = \beta$ kadar hareket eder, dolayısıyla $\beta < \frac12$ için bantta tek bir özdeğer vardır.
:::

## Yalıtılmış özdeğerlerin kararlılığı

$A$ kapalı ve $i \in \rho(A)$ olsun; $W(z) = I + (z - i) R(i)$ alın. $\mathcal{H}$ üzerinde $(z - A) R(i) = W(z)$ olduğundan ve $R(i)$, $W(z)$ ile değişmeli olduğundan, $z \in \rho(A)$ olmasının ancak ve ancak $W(z)$ tersinirse doğru olduğu görülür ve o zaman
$$ R(z) = R(i) \, W(z)^{-1} . $$ {#eq:krel-resolvent-at-i}

::: theorem thm:krel-stability (Yalıtılmış özdeğerlerin kararlılığı)
$A_n$ ve $A$, $\lVert (A_n - i)^{-1} - (A - i)^{-1} \rVert \to 0$ olan öz-eşlenik operatörler olsun. $\lambda$, $\sigma(A)$'nın, katlılığı $m < \infty$ olan bir özdeğer olan yalıtılmış bir noktası olsun ve $\varepsilon > 0$, $\sigma(A) \cap [\lambda - \varepsilon, \lambda + \varepsilon] = \{ \lambda \}$'yı sağlasın. O zaman bütün büyük $n$ için $\sigma(A_n) \cap (\lambda - \varepsilon, \lambda + \varepsilon)$, toplam katlılığı $m$ olan özdeğerlerden oluşur ve bu özdeğerler $\lambda$'ya yakınsar.
:::

::: proof
$\Gamma$, $\rho(A)$'da yatan $|z - \lambda| = \varepsilon$ çemberi olsun; $R_n$ ve $W_n$, $A_n$'ye ait olsun. Kompakt $\Gamma$ kümesi üzerinde $W(z)$ tersinir ve süreklidir, dolayısıyla $\lVert W(z)^{-1} \rVert \le M$'dir. $\Gamma$ üzerinde düzgün olarak $\lVert W_n(z) - W(z) \rVert \le |z - i| \lVert R_n(i) - R(i) \rVert \to 0$ olduğundan Neumann serisi, büyük $n$ için $W_n(z)$'nin tersinir olduğunu ve $\Gamma$ üzerinde düzgün olarak $W_n(z)^{-1} \to W(z)^{-1}$ olduğunu gösterir. @eq:krel-resolvent-at-i gereğince $\Gamma \subset \rho(A_n)$'dir ve $\Gamma$ üzerinde düzgün olarak $R_n(z) \to R(z)$'dir. Demek ki Riesz izdüşümleri $\lVert P_n - P \rVert \to 0$'ı sağlar.

$P_n$ ve $P$ izdüşümleri için $\lVert P_n - P \rVert < 1$ ise görüntülerinin boyutu aynıdır. Gerçekten de $\dim \operatorname{ran} P_n > \dim \operatorname{ran} P$ ise $P$'nin $\operatorname{ran} P_n$'ye kısıtlamasının sıfırdan farklı bir çekirdeği vardır ve bu çekirdekteki bir $x$ birim vektörü için $\lVert (P_n - P) x \rVert = \lVert x \rVert = 1$'dir; öteki durum, roller yer değiştirince aynıdır. @prop:krel-riesz-projection önermesinin 3. maddesi gereğince $\dim \operatorname{ran} P = m$'dir, dolayısıyla büyük $n$ için $\dim \operatorname{ran} P_n = m$'dir. 2. madde gereğince $\sigma(A_n) \cap (\lambda - \varepsilon, \lambda + \varepsilon)$, $A_n$'nin $m$ boyutlu $\operatorname{ran} P_n$ uzayı üzerindeki spektrumudur, dolayısıyla toplam katlılığı $m$ olan özdeğerlerden oluşur. Daha küçük $\varepsilon$'lar bunların $\lambda$'ya yakınsadığını gösterir.
:::

::: check chk:krel-riesz
1. $A = \operatorname{diag}(1, 2, 5)$ ve $\Gamma$, $|z - 1| = 2$ çemberi olsun. $P_\Gamma$'yı @eq:krel-riesz formülünden hesaplayın.
2. $K$ sınırlı ve simetrik olmak üzere $A_n = A + \frac1n K$ olsun. $\lVert (A_n - i)^{-1} - (A - i)^{-1} \rVert \le \frac1n \lVert K \rVert$ olduğunu gösterin.
:::

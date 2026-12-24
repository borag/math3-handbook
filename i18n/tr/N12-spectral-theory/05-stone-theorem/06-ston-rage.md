---
title: "Uzun zamanlar: Wiener ve RAGE"
source: content/N12-spectral-theory/05-stone-theorem/06-ston-rage.md
source_hash: "4696d05c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir vektörün spektral tipi, onun uzun zamanda nasıl hareket ettiğini belirler. $A$ öz-eşlenik olsun; @thm:spbd-spectral-subspaces teoreminin $\mathcal{H}_{pp}$, $\mathcal{H}_{ac}$ ve $\mathcal{H}_{sc}$ spektral alt uzayları sınırsız $A$ için kelimesi kelimesine geçerli kalır. $\mathcal{H}_c = \mathcal{H}_{ac} \oplus \mathcal{H}_{sc} = \mathcal{H}_{pp}^\perp$ sürekli alt uzay olsun; o zaman $x \in \mathcal{H}_c$, ancak ve ancak $\mu_x$'in atomu yoksa geçerlidir. Bu alt uzayların hepsi $A$'yı indirger, dolayısıyla $e^{-itA}$ her birini kendi içine götürür. $x$'in dönüş genliği şudur:
$$ \langle x, e^{-itA} x \rangle = \int e^{-it\lambda} \, d\mu_x(\lambda) , $$ {#eq:ston-return}
yani, @eq:spub-unbounded-norm ve kutuplama gereğince, $\mu_x$'in Fourier dönüşümüdür. Bir özvektör için modülü sabittir; @ex:ston-free-gaussian örneğinin normalleştirilmiş Gauss fonksiyonu için ise $|1 + 2\pi i t|^{-1/2} \to 0$'dır. Wiener teoremi zaman ortalamasını alır.

::: theorem thm:ston-wiener (Atomlar üzerine Wiener teoremi)
$A$ öz-eşlenik ve $x \in \mathcal{H}$ olsun. O zaman şu geçerlidir:
$$ \lim_{T \to \infty} \frac1T \int_0^T |\langle x, e^{-itA} x \rangle|^2 \, dt = \sum_{\lambda \in \mathbb{R}} \mu_x(\{ \lambda \})^2 . $$ {#eq:ston-wiener}
Özel olarak $x \in \mathcal{H}_c$, ancak ve ancak zaman ortalaması $0$'a yakınsıyorsa geçerlidir.
:::

Buna **atomlar üzerine Wiener teoremi** (Wiener's theorem on atoms) denir: Fourier dönüşümü atomları bulur.

::: proof
$\mu = \mu_x$ yazalım; bu sonlu bir ölçüdür. O zaman şu geçerlidir:
$$ |\langle x, e^{-itA} x \rangle|^2 = \int e^{-it\lambda} \, d\mu(\lambda) \int e^{it\lambda'} \, d\mu(\lambda') = \iint e^{-it(\lambda - \lambda')} \, d\mu(\lambda) \, d\mu(\lambda') . $$
İntegrali alınan fonksiyon sınırlı ve süreklidir, $\mu \times \mu$ ise sonludur; dolayısıyla $[0, T] \times \mathbb{R}^2$ üzerinde Fubini teoremi (@thm:fub-fubini) şunu verir:
$$ \frac1T \int_0^T |\langle x, e^{-itA} x \rangle|^2 \, dt = \iint k_T(\lambda - \lambda') \, d\mu(\lambda) \, d\mu(\lambda') , \qquad k_T(u) = \frac1T \int_0^T e^{-itu} \, dt . $$
Şimdi $|k_T| \le 1$, $k_T(0) = 1$ ve $u \ne 0$ için $k_T(u) = (1 - e^{-iTu})/(iTu)$'dur, dolayısıyla $|k_T(u)| \le 2/(T|u|) \to 0$ olur. Baskın yakınsaklık (@thm:mct-dominated) gereğince integral $(\mu \times \mu)(\Delta)$'ya yakınsar; burada $\Delta = \{ \lambda = \lambda' \}$ köşegendir. Tonelli teoremi (@thm:fub-tonelli) gereğince $(\mu \times \mu)(\Delta) = \int \mu(\{ \lambda' \}) \, d\mu(\lambda')$'dür. $\mu(\{ \lambda' \})$ fonksiyonu, sayılabilir olan atomlar kümesinin dışında $0$'dır, dolayısıyla integral $\sum_\lambda \mu(\{ \lambda \})^2$'dir. Bu toplam, ancak ve ancak $\mu_x$'in atomu yoksa $0$'dır.
:::

$\mathcal{H}_{ac}$ üzerinde daha fazlası doğrudur.

::: proposition prop:ston-ac-decay (Mutlak sürekli alt uzayda azalma)
$x \in \mathcal{H}_{ac}$ ve $y \in \mathcal{H}$ olsun. O zaman $|t| \to \infty$ iken $\langle y, e^{-itA} x \rangle \to 0$ olur.
:::

Radon-Nikodym teoremi (@thm:radn-radon-nikodym) ve Riemann-Lebesgue lemmasıyla (@thm:ftr-riemann-lebesgue) yapılan ispat @exr:ston-ac-decay alıştırmasıdır. $\mathcal{H}_{sc}$ üzerinde bu, Cantor ölçüsünde olduğu gibi, geçersiz olabilir.

::: example ex:ston-oscillator-returns (Salınıcı geri döner)
$\bar H$, özdeğerleri $2\pi(2n + 1)$ ve Hermite fonksiyonları $e_n$ olan, @prop:spub-oscillator önermesinin salınıcısı olsun ve $x = (e_0 + e_1)/\sqrt2$ olsun. O zaman $\mu_x = \frac12 \delta_{2\pi} + \frac12 \delta_{6\pi}$'dir ve şu geçerlidir:
$$ |\langle x, e^{-it\bar H} x \rangle|^2 = \frac14 |e^{-2\pi i t} + e^{-6\pi i t}|^2 = \frac14 |1 + e^{-4\pi i t}|^2 = \cos^2(2\pi t) . $$
Bunun zaman ortalaması $\frac14 + \frac14$'e yakınsar ve kendisi her $t \in \frac12 \mathbb{Z}$ için $1$'e geri döner. @fig:ston-wiener üç durumu karşılaştırır.
:::

::: figure fig:ston-wiener {fig=n12-ston-wiener width=0.95}
(a) @ex:ston-oscillator-returns örneğinin salınıcı vektörü için ve normalleştirilmiş Gauss fonksiyonu için, ikincisinde $-d^2/dx^2$ altında, $|\langle x, e^{-itA} x \rangle|^2$. (b) Bunların $\frac12$'ye ve $0$'a yakınsayan zaman ortalamaları ve $L^2(\mathbb{R}) \oplus L^2(\mathbb{R})$ üzerinde $\bar H \oplus (-d^2/dx^2)$ altında karma $\frac12(e_0 + e_1) \oplus 2^{-1/4} e^{-\pi x^2}$ vektörünün $\frac18$'e yakınsayan zaman ortalaması.
:::

## RAGE teoremi

Alışılmış Hamilton operatörleri için, $\chi_R$, $R$ yarıçaplı yuvarın gösterge fonksiyonu olmak üzere, $\chi_R (1 + H)^{-1}$ kompakttır. $D(H)$ üzerinde uygulanan ve yoğunlukla genişletilen RAGE teoremi o zaman, $\mathcal{H}_c$'deki bir durumun zaman ortalamasında her yuvarı terk ettiğini, $\mathcal{H}_{pp}$'deki bir durumun ise kompakt bir kümede kaldığını söyler.

::: theorem thm:ston-rage (RAGE teoremi)
$A$ öz-eşlenik ve $K$ kompakt olsun.

1. $x \in \mathcal{H}_c$ için şu geçerlidir:
$$ \lim_{T \to \infty} \frac1T \int_0^T \lVert K e^{-itA} x \rVert^2 \, dt = 0 . $$ {#eq:ston-rage}
2. $x \in \mathcal{H}_{pp}$ için $\{ e^{-itA} x : t \in \mathbb{R} \}$ yörüngesinin kapanışı kompakttır.
:::

Buradaki **RAGE teoremi** adı, Ruelle, Amrein, Georgescu ve Enss adlarından gelir.

::: proof
*Madde 1.* $U(t) = e^{-itA}$ ve $P_c$, $\mathcal{H}_c$ üzerine izdüşüm olsun. $y \in \mathcal{H}$ olsun. $U(t) x \in \mathcal{H}_c$ olduğundan, $w = P_c y$ ve $v = x$ ile $\langle w, B v \rangle = \frac14 \sum_{k = 0}^{3} i^k \langle v + i^k w, B (v + i^k w) \rangle$ kutuplama özdeşliği şunu verir:
$$ |\langle y, U(t) x \rangle|^2 \le \frac14 \sum_{k = 0}^3 |\langle v_k, U(t) v_k \rangle|^2 , \qquad v_k = x + i^k P_c y \in \mathcal{H}_c . $$
@thm:ston-wiener gereğince her terimin zaman ortalaması $0$'a yakınsar. Bu, rankı bir olan $K = \langle y, \cdot \rangle z$ için @eq:ston-rage eşitliğidir; $\lVert K v \rVert^2 \le m \sum_j |\langle y_j, v \rangle|^2 \lVert z_j \rVert^2$ olduğundan sonlu ranklı $K = \sum_{j=1}^m \langle y_j, \cdot \rangle z_j$ için de geçerlidir. Kompakt bir $K$ için @prop:fred-finite-rank-limit, $\lVert K - F \rVert \le \varepsilon$ olan sonlu ranklı bir $F$ verir ve $\lVert K v \rVert^2 \le 2 \lVert F v \rVert^2 + 2 \varepsilon^2 \lVert v \rVert^2$, üst limiti $2 \varepsilon^2 \lVert x \rVert^2$ ile sınırlar.

*Madde 2* @exr:ston-rage-pp alıştırmasıdır.
:::

$H = -d^2/dx^2$ için $\chi_R (1 + H)^{-1}$'in çekirdeği $\frac12 \chi_R(x) e^{-|x - y|}$'dir; bunun karesinin integrali $\frac R2$'dir, dolayısıyla operatör kompakttır (@prop:cst-hs-compact).

::: example ex:ston-sech-well (Bir tek bağlı durumu olan bir kuyu)
$H = -\frac{d^2}{dx^2}$ ve $V = -2 \operatorname{sech}^2 x$ ile, $L^2(\mathbb{R})$ üzerinde $H_V = H + V$ olsun. Potansiyel sınırlı ve gerçektir, dolayısıyla $H_V$, $H^2(\mathbb{R})$ üzerinde öz-eşleniktir: @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(H + V)^* = H^* + V = H + V$'dir. $\operatorname{sech}'' = \operatorname{sech} - 2 \operatorname{sech}^3$ olduğundan, normu $1$ olan $\psi = \operatorname{sech}(x)/\sqrt2$ fonksiyonu $H_V \psi = -\psi$ eşitliğini sağlar. $H$'ye $H_0$, $H_V$'ye $H$ denen Bölüm 12'den iki olgu alıyoruz: $\mathcal{H}_{pp}$, $\psi$ tarafından gerilir (@prop:scat-sech-bound-state) ve $\mathcal{H}_c = \mathcal{H}_{ac}$'dir (@thm:scat-agmon-kato-kuroda).

$e^{it} \psi$ yörüngesi $[-R, R]$ içinde $\tanh R$ kütlesini korur. $x \in \mathcal{H}_c$ için $\lVert \chi_R e^{-itH_V} x \rVert^2$ kütlesi zaman ortalamasında $0$'a yakınsar: $\chi_R (H_V + 3)^{-1} = \chi_R (H + 3)^{-1} (I - V (H_V + 3)^{-1})$ yukarıdaki gibi kompakttır ve yoğun bir küme olan $D(H_V) \cap \mathcal{H}_c$'deki $x$ için $\chi_R e^{-itH_V} x = \chi_R (H_V + 3)^{-1} e^{-itH_V} (H_V + 3) x$'tir, dolayısıyla @thm:ston-rage uygulanır. $\lVert \chi_R e^{-itH_V} (x - x') \rVert \le \lVert x - x' \rVert$ olduğundan, düzgün yaklaşım limiti her $x \in \mathcal{H}_c$'ye taşır. @fig:ston-rage içindeki resim iki tür durumu da gösteriyor.
:::

::: figure fig:ston-rage {fig=n12-ston-rage width=0.95}
(a) $\psi$ yönündeki bileşeni çıkarılmış ve normalleştirilmiş $e^{-x^2/2 + 2ix}$ paketinin $t = 0$, $2$ ve $4$ anlarındaki yoğunluğu ve potansiyelin dörtte biri (kesikli). (b) $\psi$ için ve paket için $[-5, 5]$ içindeki kütle, @sec:ston-computing kısmının bölünmüş adım yöntemiyle hesaplanmıştır.
:::

::: check chk:ston-rage
1. @ex:ston-oscillator-returns örneğinin salınıcısı için $x = \frac{1}{\sqrt3}(e_0 + e_1 + e_2)$ olsun. @eq:ston-wiener içindeki zaman ortalamasının limitini bulun.
2. @eq:ston-rage eşitliğinin $K = I$ ve her $x \ne 0$ için geçersiz olduğunu gösterin ve bunun neden @thm:ston-rage ile çelişmediğini açıklayın.
:::

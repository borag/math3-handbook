---
title: Tek tabaka
source: content/N24-integral-equations/05-boundary-integral-equations/04-layr-single.md
source_hash: "b252a3b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Green temsilindeki ikinci fonksiyonun çekirdeği $\Phi(x - y)$'dir ve türev içermez. $\psi \in C(\Gamma)$ için aşağıdaki fonksiyona **tek tabaka potansiyeli** (single layer potential) denir:
$$ S_0\psi(x) = \int_\Gamma \Phi(x - y) \, \psi(y) \, ds(y) = \frac{1}{2\pi} \int_\Gamma \log \frac{1}{|x - y|} \, \psi(y) \, ds(y) , \qquad x \in \mathbb{R}^2 . $$ {#eq:layr-single}
Bu, $\Gamma$ üzerinde, birim uzunluk başına yoğunluğu $\psi$ olan yüklerin potansiyelidir ve $\int_\Gamma \psi \, ds$ toplam yüktür. Logaritma integrallenebilir olduğundan $x \in \Gamma$ için integral mutlak yakınsar. Hem düzlemdeki fonksiyon hem de onun $\Gamma$'ya kısıtlaması için $S_0\psi$ yazarız.

Potansiyelin kendisi $\Gamma$'dan geçerken süreklidir. Normal türevi sıçrar. Normal türevin iki limitinin ortalaması şu operatörü içerir:
$$ (K'\psi)(x) = \int_\Gamma \frac{\partial \Phi(x - y)}{\partial n(x)} \, \psi(y) \, ds(y) = \int_\Gamma \frac{(y - x) \cdot n(x)}{2\pi |x - y|^2} \, \psi(y) \, ds(y) , \qquad x \in \Gamma . $$ {#eq:layr-adjoint}
Çekirdeği $k(y, x)$'tir, dolayısıyla $K'$, @def:fdet-weak içindeki $K^{\mathsf T}$ operatörüdür. $C(\Gamma)$ ve $L^2(\Gamma)$ üzerinde kompakttır ve @eq:fdet-transpose gereğince
$$ \int_\Gamma (K\varphi) \, \psi \, ds = \int_\Gamma \varphi \, (K'\psi) \, ds \qquad \text{şunlar için: } \varphi, \psi \in C(\Gamma) . $$ {#eq:layr-pairing}
Bu formülde karmaşık eşlenik yoktur. $\varphi = 1$ ve $K1 = -\frac12$ ile sık sık kullandığımız bir formül verir:
$$ \int_\Gamma K'\psi \, ds = - \frac12 \int_\Gamma \psi \, ds . $$ {#eq:layr-adjoint-charge}

::: theorem thm:layr-single-jump (Tek tabaka potansiyeli ve normal türevi) {lean="none: the library has no layer potentials and no jump relations"}
$\psi \in C(\Gamma)$ olsun.

1. $S_0\psi$ düzlemde sürekli, $\Omega$'da ve $\Omega'$'da harmoniktir. $C(\Gamma)$ üzerindeki $S_0$ operatörü kompakttır.
2. $|x| \to \infty$ iken
$$ S_0\psi(x) = - \frac{1}{2\pi} \Big( \int_\Gamma \psi \, ds \Big) \log |x| + O \Big( \frac{1}{|x|} \Big) , \qquad \nabla S_0\psi(x) = - \frac{1}{2\pi} \Big( \int_\Gamma \psi \, ds \Big) \frac{x}{|x|^2} + O \Big( \frac{1}{|x|^2} \Big) . $$ {#eq:layr-single-infinity}
3. $S_0\psi$'nin, @def:layr-normal-derivative anlamında, içeriden ve dışarıdan normal türevleri vardır ve
$$ \partial_n^{\mathrm{in}} S_0\psi = K'\psi + \tfrac12 \psi , \qquad \partial_n^{\mathrm{ex}} S_0\psi = K'\psi - \tfrac12 \psi . $$ {#eq:layr-single-jump}
:::

::: proof
*Madde 1.* $\delta > 0$ için $\Phi_\delta(x) = \frac{1}{2\pi} \log \frac{1}{\max(|x|, \delta)}$ olsun. Bu fonksiyon düzlemde süreklidir ve $x$'in fonksiyonu olarak $\int_\Gamma \Phi_\delta(x - y) \, \psi(y) \, ds(y)$ de öyledir. $\delta \to 0$ iken bunun $S_0\psi$'ye düzgün yakınsadığını gösterelim. $x_0$, $\Gamma$'nın $x$'e en yakın bir noktası olsun ve $t_0$ ile $\tau$, $x_0$ ile $y$'nin $|\tau - t_0| \le \pi$ olan parametreleri olsun. @eq:layr-near ve @lem:layr-tube içindeki madde 1 gereğince $|x - y| \ge \frac12 |x_0 - y| \ge \frac{|\tau - t_0|}{2C}$'dir. $\Phi$ ile $\Phi_\delta$'nın $x - y$'deki farkı yalnızca $|x - y| < \delta$ ise 0'dan farklıdır ve o zaman $|\tau - t_0| < 2C\delta$'dır. Demek ki
$$ \int_\Gamma |\Phi - \Phi_\delta|(x - y) \, ds(y) \le \frac{C}{2\pi} \int_{-2C\delta}^{2C\delta} \log \frac{2C\delta}{|\tau|} \, d\tau = \frac{2C^2 \delta}{\pi} , $$
ve bu 0'a yakınsar. Böylece integralin yakınsadığı ve $S_0\psi$'nin sürekli olduğu ispatlanmış olur. $\Gamma$ üzerinde olmayan noktalarda, $D\varphi$ ile aynı nedenle harmoniktir. $\Gamma$ üzerindeki $\Phi(x - y)$ çekirdeğinin zayıf bir tekilliği vardır, çünkü logaritma her negatif kuvvetten küçüktür. Demek ki @thm:fdet-weak-compact gereğince $S_0$, $C(\Gamma)$ üzerinde kompakttır.

*Madde 2.* Bütün $y \in \Gamma$ için $|y| \le \rho$ olsun ve $|x| \ge 2\rho$ olsun. O zaman $0 \le \sigma \le 1$ için $|x - \sigma y| \ge \frac12 |x|$'tir. Demek ki $\Phi(x - y) - \Phi(x) = - \int_0^1 y \cdot \nabla \Phi(x - \sigma y) \, d\sigma$'nın mutlak değeri en çok $\frac{\rho}{\pi |x|}$'tir. $\Phi$'nin $z$'deki ikinci türevleri her yön çiftinde en çok $\frac{1}{2\pi |z|^2}$'dir, dolayısıyla $|\nabla \Phi(x - y) - \nabla \Phi(x)| \le \frac{2\rho}{\pi |x|^2}$'dir. $\psi(y)$ ile çarpar ve integral alırız.

*Madde 3.* Fikir, normal türevi, limitlerini bildiğimiz, aynı yoğunluğun çift tabaka potansiyeliyle karşılaştırmaktır. $x_0 \in \Gamma$ ve $0 < |s| < \varepsilon_0$ ile $x = x_0 + s \, n(x_0)$ olsun. @lem:layr-tube içindeki madde 4 gereğince $x_0$, $\Gamma$'nın en yakın noktasıdır. $D\psi$'nin çekirdeği @eq:layr-dipole gereğince $- \nabla \Phi(x - y) \cdot n(y)$'dir. Demek ki
$$ n(x_0) \cdot \nabla S_0\psi(x) + D\psi(x) = \int_\Gamma \nabla \Phi(x - y) \cdot \big( n(x_0) - n(y) \big) \, \psi(y) \, ds(y) . $$ {#eq:layr-single-compare}
Sağdaki çekirdek sınırlıdır. Gerçekten de @eq:layr-near gereğince $|\nabla \Phi(x - y)| = \frac{1}{2\pi |x - y|} \le \frac{1}{\pi |x_0 - y|}$ ve $|n(x_0) - n(y)| \le C |x_0 - y|$'dir. $x = x_0$ için sağ taraf $(K'\psi)(x_0) + (K\psi)(x_0)$'dır. $s \to 0$ iken sağ tarafın, $x_0$'a göre düzgün olarak, bu değere yakınsadığını gösterelim. $|y - x_0| < \eta$ olan $y$ noktaları, hem $x$ hem $x_0$ için, en çok $\frac C\pi \max |\psi|$ çarpı $\Gamma$'nın bu parçasının uzunluğunu verir. Bu, küçük $\eta$ için küçüktür. $|y - x_0| \ge \eta$ için $|x - y| \ge \frac\eta2$'dir ve $x$'teki çekirdek, önceki ispatın 2. adımındaki gibi, $x_0$'daki çekirdeğe düzgün yakınsar.

@thm:layr-double-jump gereğince $D\psi(x)$, $x_0$'a göre düzgün olarak, $(K\psi \mp \frac12 \psi)(x_0)$'a yakınsar; işaret $s < 0$ için $-$, $s > 0$ için $+$'dır. Demek ki $n(x_0) \cdot \nabla S_0\psi(x)$, $K'\psi + K\psi - (K\psi \mp \frac12 \psi) = K'\psi \pm \frac12 \psi$'ye düzgün yakınsar; işaret içeriden $+$, dışarıdan $-$'dir.
:::

Dört limite birlikte **sıçrama bağıntıları** (jump relations) denir.

| | içeriden | dışarıdan | dışarıdan eksi içeriden |
| --- | --- | --- | --- |
| $D\varphi$ | $K\varphi - \frac12 \varphi$ | $K\varphi + \frac12 \varphi$ | $\varphi$ |
| $S_0\psi$ | $S_0\psi$ | $S_0\psi$ | $0$ |
| $\partial_n S_0\psi$ | $K'\psi + \frac12 \psi$ | $K'\psi - \frac12 \psi$ | $-\psi$ |

Son satırın sonundaki değer bir fizik yasasıdır: bir yük tabakasından geçen akı, yük kadar değişir. @fig:layr-single son iki satırı bir yoğunluk için gösteriyor.

::: figure fig:layr-single {fig=n24-layr-single width=0.98}
Yarı eksenleri 2 ve 1 olan elips üzerinde $\psi(x) = 1 + \frac14 x_1$ yoğunluğunun tek tabaka potansiyeli, $x_2 = 0$ doğrusu üzerinde. Solda: $S_0\psi$ süreklidir ve iki köşesi vardır. Sağda: $x_1$ yönündeki türevi. Türev $x_1 = -2$'de $\psi = \frac12$ kadar, $x_1 = 2$'de $\psi = \frac32$ kadar düşer.
:::

## Bir taraftan Green özdeşliği

$\psi$ yalnızca sürekliyse $S_0\psi$'nin gradyanı $\Gamma$'ya sürekli olarak genişlemeyebilir. @def:layr-normal-derivative anlamındaki normal türev sonraki özdeşlikler için yeterlidir, çünkü onları önce paralel eğriler üzerinde ispatlayabiliriz.

::: lemma lem:layr-parallel (Paralel eğriler üzerinde Green özdeşliği) {lean="none: the library has no Green formula for a region bounded by a closed curve"}
1. $v$, $\Omega$'da harmonik olsun ve $\partial_n^{\mathrm{in}} v$ normal türevi olsun. O zaman
$$ \int_\Omega |\nabla v|^2 \, dx = \int_\Gamma \bar v \; \partial_n^{\mathrm{in}} v \, ds , \qquad \int_\Gamma \partial_n^{\mathrm{in}} v \, ds = 0 . $$ {#eq:layr-energy-inside}
2. $v$, $\Omega'$'da harmonik olsun ve $\partial_n^{\mathrm{ex}} v$ normal türevi olsun; ayrıca büyük $|x|$ için $|v(x)| \le \frac{A}{|x|}$ ve $|\nabla v(x)| \le \frac{A}{|x|^2}$ olsun. O zaman
$$ \int_{\Omega'} |\nabla v|^2 \, dx = - \int_\Gamma \bar v \; \partial_n^{\mathrm{ex}} v \, ds , \qquad \int_\Gamma \partial_n^{\mathrm{ex}} v \, ds = 0 . $$ {#eq:layr-energy-outside}
:::

::: proof
*Madde 1.* İkinci formül @thm:layr-representation içindedir. Birincisi için $G = \bar v \, \nabla v$ alanını kullanırız. Diverjansı $\nabla \bar v \cdot \nabla v + \bar v \, \Delta v = |\nabla v|^2$'dir. $s < 0$ ile @eq:layr-flux gereğince
$$ \int_{\Omega_s} |\nabla v|^2 \, dx = \int_\Gamma \bar v(y + s \, n(y)) \; n(y) \cdot \nabla v(y + s \, n(y)) \, (1 + s\kappa(y)) \, ds(y) . $$
$s$ artarak 0'a gitsin. Bütün çarpanlar düzgün yakınsadığından sağ taraf lemmadaki integrale yakınsar. $\Omega_s$ kümeleri büyür ve birleşimleri $\Omega$'dır. @thm:mct-monotone gereğince sol taraf $\int_\Omega |\nabla v|^2 \, dx$'e yakınsar; demek ki bu integral sonludur.

*Madde 2.* $s > 0$ olsun ve $R$, $\Gamma$ ve $\Gamma_s$ eğrileri $|x| = R$ çemberinin içinde olacak kadar büyük olsun. $\Gamma_s$ ile çember arasında @prop:green-flux-form önermesini kullanırız. $\Gamma_s$ üzerindeki $n$ normali bu bölgenin içine bakar, dolayısıyla
$$ \int_{|x| < R , \, x \notin \Omega_s} |\nabla v|^2 \, dx = \int_{|x| = R} \bar v \, \nabla v \cdot \frac xR \, ds - \int_\Gamma \bar v(y + s \, n(y)) \; n(y) \cdot \nabla v(y + s \, n(y)) \, (1 + s\kappa(y)) \, ds(y) . $$
Çember üzerindeki integral en çok $2\pi R \cdot \frac{A}{R} \cdot \frac{A}{R^2}$'dir ve $R \to \infty$ iken 0'a yakınsar. Sonra $s$ azalarak 0'a gider. İkinci formül için, çemberden geçen akısı en çok $2\pi R \cdot \frac{A}{R^2}$ olan $\nabla v$ alanını alırız.
:::

İlk sonuç, $\Gamma$'dan akış olmayan fonksiyonlar üzerinedir. $\partial_n^{\mathrm{in}} v = 0$ ise $\Omega$'da $\nabla v = 0$'dır. $\Omega$ bağlantılı olduğundan $v$ orada sabittir. Madde 2'de $\partial_n^{\mathrm{ex}} v = 0$ ise $v$, bağlantılı $\Omega'$ kümesinde sabittir. Sabit 0'dır, çünkü $v$ sonsuzda 0'a yakınsar.

Şimdi $v = S_0\psi$ olsun. $\int_\Gamma \psi \, ds$ toplam yükü 0 ise, @eq:layr-single-infinity gereğince madde 2'nin varsayımını sağlar. @eq:layr-single-jump ile iki özdeşlik şunlardır:
$$ \int_\Omega |\nabla v|^2 \, dx = \int_\Gamma \bar v \, \big( K'\psi + \tfrac12 \psi \big) \, ds , \qquad \int_{\Omega'} |\nabla v|^2 \, dx = \int_\Gamma \bar v \, \big( \tfrac12 \psi - K'\psi \big) \, ds \quad \text{eğer } \int_\Gamma \psi \, ds = 0 . $$ {#eq:layr-energy-single}

::: example ex:layr-single-circle (Birim çember üzerinde bir yük)
$\Gamma$ birim çember ve $\psi(\theta) = \cos \theta$ olsun. $K'$'nin çekirdeği @ex:layr-disc-kernel gereğince $-\frac{1}{4\pi}$ sabitidir ve toplam yük 0'dır. Demek ki $K'\psi = 0$'dır ve iki normal türev $\frac12 \cos\theta$ ve $-\frac12 \cos\theta$'dır.

Kutupsal koordinatlarda $\frac12 r \cos \theta$ harmonik fonksiyonunun içeriden normal türevi aynıdır. Demek ki $r < 1$ için $S_0\psi - \frac12 r \cos\theta$ sabittir. $r = 0$'da değeri $-\frac{1}{2\pi} \int \log 1 \cdot \psi \, ds = 0$'dır. Dışarıda $\frac{\cos\theta}{2r}$'nin normal türevi doğrudur ve fonksiyon 0'a yakınsar. Demek ki
$$ S_0\psi = \tfrac12 \, r \cos \theta \quad (r \le 1) , \qquad S_0\psi = \frac{\cos \theta}{2r} \quad (r \ge 1) . $$
Çember üzerinde $S_0 \cos\theta = \frac12 \cos\theta$'dır. Enerji, @eq:layr-energy-single gereğince $\int_0^{2\pi} \frac12 \cos^2\theta \, d\theta = \frac\pi2$'dir; yarısı içeride, yarısı dışarıdadır.
:::

::: check chk:layr-single
1. $\Gamma$ birim çember ve $\psi = 1$ olsun. O zaman içeride $S_0\psi = 0$, dışarıda $S_0\psi = - \log|x|$'tir. Normal türev için iki formülü kontrol edin.
2. $v(x) = \log|x|$ fonksiyonu birim çemberin dışında harmoniktir ve çember üzerinde 0'dır. @eq:layr-energy-outside içindeki birinci formülün iki tarafını hesaplayın. Bu neden bir çelişki değildir?
3. İki farklı $\psi$ ve $\chi$ yoğunluğunun $S_0\psi$ ve $S_0\chi$ potansiyelleri $\Omega$'da ve $\Omega'$'da eşittir. Bu olanaklı mıdır?
:::

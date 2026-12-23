---
title: A-kararlılık ve L-kararlılık
source: content/C1-numerical-analysis/12-stiffness/04-stf-a-stability.md
source_hash: "a0b38fd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Katı bir problemin $\lambda$ özdeğerlerinin gerçek kısımları büyük ve negatiftir. Biz de $h$'yi yalnızca doğruluğa göre seçmek isteriz. O zaman $h \lambda$ sol yarı düzlemin herhangi bir yerinde olabilir ve yöntem orada kararlı olmalıdır. Dahlquist bu özelliği 1963'te adlandırdı [@dahlquist1963].

::: definition def:stf-a-stable (A-kararlı yöntem)
Mutlak kararlılık bölgesi kapalı sol yarı düzlemi içeren yönteme **A-kararlı** (A-stable) denir:
$$ \mathbb{C}^{-} = \{ z \in \mathbb{C} : \operatorname{Re} z \le 0 \} \subseteq \mathcal{S} . $$
:::

::: lean def:stf-a-stable
:::

@prop:stf-linear-system gereğince, $\operatorname{Re} \lambda_i \le 0$ olan özdeğerlere sahip, köşegenleştirilebilir bir $J$ için $y' = J y$ denklemine uygulanan A-kararlı bir Runge-Kutta yöntemi, her $h > 0$ için $\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$ verir. Kararlılıktan gelen hiçbir adım uzunluğu kısıtı yoktur.

## Kapalı Euler ve yamuk yöntemi

::: proposition prop:stf-trapezoid-a-stable (İki A-kararlı yöntem)
Kapalı Euler yöntemi ve yamuk yöntemi A-kararlıdır. Yamuk yönteminin bölgesi tam olarak $\mathbb{C}^{-}$'dir. Kapalı Euler yönteminin bölgesi ise $\lvert z - 1 \rvert < 1$ diskinin dışıdır.
:::

::: proof
Kapalı Euler için $\lvert R(z) \rvert = 1/\lvert 1 - z \rvert \le 1$ olması, $\lvert z - 1 \rvert \ge 1$ olmasına denktir. $\operatorname{Re} z \le 0$ olan her $z$ için $\lvert z - 1 \rvert \ge 1$ sağlanır. Yamuk yöntemi için
$$ \lvert R(z) \rvert = \frac{\lvert 2 + z \rvert}{\lvert 2 - z \rvert} = \frac{\lvert z - (-2) \rvert}{\lvert z - 2 \rvert} , $$
bu değer ancak ve ancak $z$ noktası $-2$'ye en az $2$'ye olduğu kadar yakınsa, yani $\operatorname{Re} z \le 0$ ise en çok 1'dir.
:::

::: lean prop:stf-trapezoid-a-stable
:::

Açık yöntemler bunu yapamaz. Nedeni basittir: kararlılık fonksiyonları polinomdur ve sabit olmayan bir polinom sınırsızdır.

::: theorem thm:stf-explicit-not-a-stable (Açık yöntemler A-kararlı değildir)
Tutarlı bir açık Runge-Kutta yönteminin ya da tutarlı ve sıfır kararlı bir açık doğrusal çok adımlı yöntemin mutlak kararlılık bölgesi sınırlıdır. Özellikle böyle yöntemlerin hiçbiri A-kararlı değildir.
:::

::: proof
Açık bir Runge-Kutta yöntemi için @thm:stf-stability-function gereğince $R$ bir polinomdur. Yöntemin mertebesi en az 1 olduğundan $R(z) = 1 + z + O(z^{2})$ olur. Yani $R$ sabit değildir ve $\lvert z \rvert \to \infty$ iken $\lvert R(z) \rvert \to \infty$ olur. O zaman bir diskin dışında $\lvert R(z) \rvert > 1$ olur ve $\mathcal{S}$ bu diskin içinde kalır.

Açık bir çok adımlı yöntem için $\beta_k = 0$ ve $\alpha_k = 1$ olduğundan, $\rho - z \sigma$ her $z$ için $k$ dereceli ve baş katsayısı 1 olan bir polinomdur. Tutarlılık $\sigma(1) = \rho'(1)$ verir. Sıfır kararlılık da $\rho$'nun 1 kökünü basit yapar, bu yüzden $\sigma(1) \ne 0$ olur. $\beta_m \ne 0$, $\sigma$'nın sıfırdan farklı katsayılarından en büyük indisli olan $m$ indisli katsayı olsun. O zaman $m < k$ olur. $\rho - z \sigma$ içinde $\zeta^{m}$'nin katsayısı $\alpha_m - z \beta_m$'dir. Vieta formüllerine göre bu katsayı, işaret farkıyla, $k$ kökün $k - m$ tanesinin çarpımlarının toplamına eşittir. Bütün kökler kapalı birim diskte olsaydı bu toplamın büyüklüğü en çok $\binom{k}{m}$ olurdu. Ama $\lvert z \rvert \to \infty$ iken $\lvert \alpha_m - z \beta_m \rvert \to \infty$ olur. Dolayısıyla büyük $\lvert z \rvert$ için en az bir kök diskin dışında kalır ve $z \notin \mathcal{S}$ olur.
:::

::: lean thm:stf-explicit-not-a-stable
:::

## Maksimum ilkesi testi

Rasyonel bir $R$ için A-kararlılığı kontrol etmek üzere yarı düzlemin her noktasını denemek gerekmez. Sınır yeterlidir.

::: proposition prop:stf-maximum-principle (Sanal eksen üzerinde test) {lean="none: the proof needs the maximum modulus principle for a rational function on the left half plane, and it is long"}
Kararlılık fonksiyonu $R$ olan bir Runge-Kutta yöntemi, ancak ve ancak $R$'nin $\mathbb{C}^{-}$ içinde kutbu yoksa ve tüm gerçek $y$ için $\lvert R(i y) \rvert \le 1$ ise A-kararlıdır.
:::

::: proof
Yöntem A-kararlıysa $\mathbb{C}^{-}$ üzerinde $\lvert R \rvert \le 1$ olur, dolayısıyla orada $R$'nin kutbu yoktur ve sanal eksen $\mathbb{C}^{-}$ içindedir. Tersine, iki koşul da sağlansın. O zaman $R$, $\mathbb{C}^{-}$'yi içeren bir açık küme üzerinde holomorftur. $R$ rasyonel olduğundan $R(\infty) = \lim_{\lvert z \rvert \to \infty} R(z)$ limiti $\mathbb{C} \cup \{ \infty \}$ içinde vardır ve $\lvert R(\infty) \rvert = \lim_{y \to \infty} \lvert R(i y) \rvert \le 1$ olur. $\varepsilon > 0$ alalım ve $r$'yi, $\lvert z \rvert \ge r$ için $\lvert R(z) \rvert \le 1 + \varepsilon$ olacak kadar büyük seçelim. $\{ \lvert z \rvert \le r , \ \operatorname{Re} z \le 0 \}$ kapalı yarım diski üzerinde maksimum modül ilkesi, $\lvert R \rvert$'yi sınırdaki maksimumuyla sınırlar. Bu maksimum en çok $1 + \varepsilon$'dur: sanal eksenin parçası üzerinde en çok 1, yay üzerinde en çok $1 + \varepsilon$'dur. $\varepsilon$ ve $r$ keyfî olduğundan $\mathbb{C}^{-}$ üzerinde $\lvert R(z) \rvert \le 1$ olur.
:::

@sec:stf-implicit-rk kısmındaki iki aşamalı Gauss yöntemi için $R(z) = (1 + z/2 + z^{2}/12)/(1 - z/2 + z^{2}/12)$ olur. Paydanın kökleri $3 \pm i \sqrt{3}$'tür ve sağ yarı düzlemdedir. Sanal eksende, payın $i y$ noktasındaki değeri paydanın $i y$ noktasındaki değerinin karmaşık eşleniğidir, bu yüzden $\lvert R(i y) \rvert = 1$ olur. @prop:stf-maximum-principle gereğince yöntem A-kararlıdır ve mertebesi 4'tür.

## L-kararlılık

A-kararlılık tek başına hızlı bileşenleri yok etmez. Yamuk yönteminde $z \to -\infty$ iken $R(z) \to -1$ olur. $h \lambda = -1000$ olan bir bileşende hatayı her adımda $R(-1000) = -0.996$ ile çarpar: hata her adımda işaret değiştirir ve yavaş söner. Kesin bileşen ise bir adımdan sonra yok olmuştur. Kapalı Euler'de $R(-1000) = 1/1001$ olur.

::: definition def:stf-l-stable (L-kararlı yöntem)
A-kararlı olan ve $\lim_{z \to \infty} R(z) = 0$ koşulunu sağlayan bir Runge-Kutta yöntemine **L-kararlı** (L-stable) denir.
:::

::: lean def:stf-l-stable
:::

Kapalı Euler L-kararlıdır. Yamuk yöntemi ve Gauss yöntemlerinin hiçbiri L-kararlı değildir. @fig:stf-l-stability içindeki resim, dört yöntem için $\lvert R(-x) \rvert$ ile $e^{-x}$'i karşılaştırır. $x \le 1$ için dördü de üstel fonksiyonla uyuşur. Büyük $x$ için ayrışırlar ve yalnızca L-kararlı yöntemler sönümler. L-kararlı bir yöntemin sönümlemesi orta büyüklükteki $x$ için zayıf olabilir: 5. mertebeden Radau IIA yönteminde $R(z) \approx -3/z$ olur. Bu değer $x > 15$ için kapalı Euler'in $1/(1 + x)$ değerinden büyüktür, ama 0'a yakınsar.

::: figure fig:stf-l-stability {fig=c1-stf-l-stability width=0.8}
Logaritmik ölçeklerde $0.1 \le x \le 10^{4}$ için $\lvert R(-x) \rvert$ ve $e^{-x}$ (gri). Kapalı Euler $1/(1 + x)$ verir, 5. mertebeden Radau IIA ise $3/x$ gibi söner. Yamuk yöntemi $x = 2$'de sıfırlanır, sonra 1'e yakınsar. 4. mertebeden Gauss yönteminin en küçük değeri $x = 3.46$'da $0.072$'dir, sonra 1'e yakınsar.
:::

## A($\alpha$)-kararlılık

Çok adımlı yöntemler için @sec:stf-second-barrier kısmındaki ikinci engel, 2. mertebenin üzerinde A-kararlılığı olanaksız kılar. O. Widlund daha zayıf bir özellik önerdi [@widlund1967]. Birçok katı problemin özdeğerleri negatif gerçek eksene yakındır, bu yüzden onun çevresindeki bir sektör çoğu zaman yeterlidir.

::: definition def:stf-a-alpha (A(α)-kararlı yöntem)
$0 < \alpha \le \pi/2$ olsun. Bölgesi $\{ z \ne 0 : \lvert \arg(-z) \rvert \le \alpha \}$ sektörünü içeren yönteme **A(α)-kararlı** (A(α)-stable) denir.
:::

::: lean def:stf-a-alpha
:::

A-kararlılık, A($\pi/2$)-kararlılıktır. @fig:stf-bdf-regions içindeki resimde kesikli ışınlar, BDF1'den BDF6'ya kadar bu türden en büyük sektörü gösterir. Açı, sınır eğrisinin sol yarı düzlemde yer alan $z$ noktaları üzerinde $\lvert \arg(-z) \rvert$ değerinin en küçüğüdür. BDF1 ve BDF2 A-kararlıdır. BDF3'ten BDF6'ya kadar $\alpha$ değerleri $86.03°$, $73.35°$, $51.84°$ ve $17.84°$'tür. Küçük bir $\alpha$ gerçek bir sınırdır: hafif sönümlü bir salınımda olduğu gibi $\arg(-\lambda)$ değeri $90°$'ye yakın olan bir özdeğer, orta büyüklükte bir adımla BDF6'da kararsız olabilir.

::: pitfall pit:stf-a-stable-not-enough (A-kararlı olmak iyi olmakla aynı şey değildir)
A-kararlı bir yöntem katı doğrusal problemlerde büyümez, ama yine de kötü cevaplar verebilir. Yamuk yöntemi büyük bir adımla kullanıldığında, @fig:stf-l-stability içindeki resimde görüldüğü gibi, hızlı bileşenler her adımda işaret değiştirir ve yavaş söner. Katı problemler için bir çözücü, sonsuzda güçlü sönümlemeye, yani L-kararlı bir yönteme ya da daha pürüzsüz bir başlangıca ihtiyaç duyar.
:::

::: check chk:stf-a-stability
1. Kapalı Euler için $\lvert R(i y) \rvert$ değerini bulun. Yöntem L-kararlı mıdır?
2. $y_{n + 1} = y_n + h ((1 - \theta) f_n + \theta f_{n + 1})$ $\theta$-yönteminin $R(z) = (1 + (1 - \theta) z)/(1 - \theta z)$ olduğunu gösterin ve $R(\infty)$ değerini bulun.
3. Bir sistemin özdeğerleri $-10^{4}$ ve $-1 \pm 100 i$. BDF5 bu sistemde her $h > 0$ için kararlı mıdır?
:::

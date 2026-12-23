---
title: "Çarpanlar ve değişmez σ-cebirler"
source: content/N16-ergodic-theory/10-ergodic-decomposition/02-edc-factors.md
source_hash: "35cd5a8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $\mathcal{Y}$, $\mathcal{Y} \subseteq \mathcal{B}$ olan bir σ-cebirdir. Böyle iki σ-cebir için, *sıfır ölçülü kümeler farkıyla* $\mathcal{Y} = \mathcal{Z}$ olması şu demektir: birinin her kümesi için ötekinin, simetrik farklarının ölçüsü $0$ olan bir kümesi vardır. O zaman her integrallenebilir $f$ için hemen her yerde $\mathbb{E}[f \mid \mathcal{Y}] = \mathbb{E}[f \mid \mathcal{Z}]$'dir.

$T^{-1}\mathcal{Y} = \{ T^{-1}A : A \in \mathcal{Y} \}$ olsun. Sıfır ölçülü kümeler farkıyla $T^{-1}\mathcal{Y} = \mathcal{Y}$ ise $\mathcal{Y}$'ye *değişmez* deriz. Bu, tek tek kümelerinin değil ailenin bir özelliğidir: $\mathcal{B}$ her tersinir sistem için değişmezdir.

$\pi : X \to Y$, bir $(Y, \mathcal{C}, \nu, S)$ sistemine bir [[factor-of-system|çarpan dönüşümü]] olsun. Bölümün tamamında $\pi$, $Y$, $\mathcal{C}$, $\nu$ ve $S$'nin anlamı budur. Çarpan, $\pi^{-1}\mathcal{C} = \{ \pi^{-1}C : C \in \mathcal{C} \}$ σ-cebirini verir. Simidin birinci koordinatı için $\pi^{-1}\mathcal{C}$, $C \times \mathbb{T}$ kümelerinden oluşur. Tersinir standart bir sistem için tersinir çarpanlar ile değişmez σ-cebirler, sıfır ölçülü kümeler farkıyla, aynı şeydir.

::: theorem thm:edc-factors (Çarpanlar ve değişmez σ-cebirler)
$(X, \mathcal{B}, \mu, T)$ sistemi tersinir olsun.

1. $\pi$ tersinir bir sisteme bir çarpan dönüşümü ise $\pi^{-1}\mathcal{C}$ değişmezdir.
2. Sistem standart olsun ve $\mathcal{Y}$ değişmez olsun. O zaman öyle bir $Y$ kompakt metrik uzayı, $Y$'nin öyle bir $S$ homeomorfizması, $S$'nin koruduğu öyle bir $\nu$ ölçüsü ve $(Y, \nu, S)$'ye öyle bir $\pi$ çarpan dönüşümü vardır ki sıfır ölçülü kümeler farkıyla $\pi^{-1}\mathcal{C} = \mathcal{Y}$'dir.
:::

::: proof
*1. madde.* $\pi$, tanım kümesi $X_0$'ın dışında sabit olsun. Sıfır ölçülü bir küme farkıyla $T^{-1}\pi^{-1}C = \pi^{-1}S^{-1}C$'dir, dolayısıyla sıfır ölçülü kümeler farkıyla $T^{-1}\pi^{-1}\mathcal{C} \subseteq \pi^{-1}\mathcal{C}$'dir. $S$ tersinir olduğundan her $C \in \mathcal{C}$, bir $C' \in \mathcal{C}$ için, sıfır ölçülü bir küme farkıyla $S^{-1}C'$'dir. Demek ki sıfır ölçülü bir küme farkıyla $\pi^{-1}C = T^{-1}\pi^{-1}C'$'dir.

*2. madde, dönüşüm.* $L^2(\mu)$ uzayı ayrılabilirdir: $X$, kompakt bir $K$ metrik uzayının bir alt kümesidir, $C(K)$ uzayı ayrılabilirdir (@cor:sw-separable) ve $L^2(\mu)$ içinde yoğundur (@thm:rmk-cc-dense). Ayrılabilir bir metrik uzayın bir alt kümesi ayrılabilirdir. Demek ki $\mathcal{Y}$ içinde öyle $A_1, A_2, \dots$ kümeleri vardır ki her $A \in \mathcal{Y}$ ve her $\varepsilon > 0$ için bir $i$ ile $\mu(A \mathbin{\triangle} A_i) < \varepsilon$ olur. $T$, $\mu(X_0) = 1$ olan $X_0$'ın kendisine birebir örten bir dönüşümü olsun ve tersi ölçülebilir olsun. $x \in X_0$ için şöyle tanımlayalım:
$$ \pi(x) = \big( 1_{A_i}(T^n x) \big)_{i \in \mathbb{N}, \, n \in \mathbb{Z}} \in Y = \{0, 1\}^{\mathbb{N} \times \mathbb{Z}} . $$ {#eq:edc-factor-map}
$Y$ uzayı kompakt metrik uzayların sayılabilir bir çarpımıdır, dolayısıyla kompakt ve metriktir. $(S\omega)_{i,n} = \omega_{i,n+1}$ olan $S$ dönüşümü $Y$'nin bir homeomorfizmasıdır. $\pi$'nin her koordinatı ölçülebilirdir, dolayısıyla $\pi$ ölçülebilirdir. Tanım gereği $X_0$ üzerinde $\pi T = S \pi$'dir ve $\nu = \pi_* \mu$, $S$ altında değişmezdir.

*2. madde, σ-cebir.* $Y$'nin Borel kümeleri $\{ \omega : \omega_{i,n} = 1 \}$ kümeleriyle üretilir. Bunların ters görüntüleri $T^{-n}A_i$ kümeleridir. Sıfır ölçülü kümeler farkıyla $T^{-1}\mathcal{Y} = \mathcal{Y}$'dir ve $T$ ile $T^{-1}$ sıfır ölçülü kümeleri sıfır ölçülü kümelere götürür. Demek ki $n \in \mathbb{Z}$ olmak üzere her $T^{-n}A_i$, $\mathcal{Y}$'nin bir kümesinden sıfır ölçülü bir küme kadar farklıdır. Bu özelliği taşıyan kümeler bir σ-cebir oluşturur, dolayısıyla sıfır ölçülü kümeler farkıyla $\pi^{-1}\mathcal{C} \subseteq \mathcal{Y}$'dir.

Öbür kapsama için $A \in \mathcal{Y}$ olsun. $\mu(A \mathbin{\triangle} A_{i_k}) < 2^{-k}$ olacak biçimde $i_k$ seçin. Borel ve Cantelli lemmasına göre hemen hemen her $x$ bu farkların yalnızca sonlu sayıdakindedir. Demek ki sıfır ölçülü bir küme farkıyla $A = \limsup_k A_{i_k}$'dir ve bu küme $\pi^{-1}\mathcal{C}$'ye aittir.
:::

::: proposition prop:edc-equivariance (Koşullu beklenen değer ve dönüşüm)
$(X, \mathcal{B}, \mu, T)$, tersinir olsun ya da olmasın, bir sistem ve $f$ integrallenebilir olsun. O zaman
$$ \mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid T^{-1}\mathcal{Y}] \quad \text{hemen her yerde.} $$ {#eq:edc-pull}
$\mathcal{Y}$ değişmez ise hemen her yerde $\mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid \mathcal{Y}]$'dir.
:::

::: proof
$g = \mathbb{E}[f \mid \mathcal{Y}]$ olsun. $g \circ T$ fonksiyonu $T^{-1}\mathcal{Y}$ için ölçülebilirdir. $A \in \mathcal{Y}$ için $g \circ T$'nin $T^{-1}A$ üzerindeki integrali $\int_A g \, d\mu = \int_A f \, d\mu$'dür ve bu, $f \circ T$'nin $T^{-1}A$ üzerindeki integralidir. Demek ki $g \circ T$, $\mathbb{E}[f \circ T \mid T^{-1}\mathcal{Y}]$'nin iki özelliğini taşır.
:::

$U = U_T$ [[koopman-operator|Koopman operatörü]] için ikinci iddia, $U$'nun, $L^2(\mu)$'nün $\mathcal{Y}$'nin fonksiyonları üzerine izdüşümüyle değişmeli olduğunu söyler. @fig:edc-expectation böyle bir izdüşümü gösterir.

::: figure fig:edc-expectation {fig=n16-edc-expectation width=0.95 panels=2}
Sol: birim kare üzerinde bir $f(x, y)$ fonksiyonu, beş düşey doğru boyunca. Sağ: birinci koordinatın $\mathcal{Y}$ σ-cebiri için koşullu beklenen değeri. Her doğru üzerinde yalnız bir değeri vardır: $f$'nin o doğru üzerindeki ortalaması.
:::

::: example ex:edc-one-side (Kapsama yetmez)
$T$, $\{0, 1\}^{\mathbb{Z}}$ üzerinde hilesiz para ölçüsüyle kaydırma olsun ve $\mathcal{Y}$, $x_0, x_1, x_2, \dots$ sembolleriyle üretilsin. O zaman $T^{-1}\mathcal{Y}$, $x_1, x_2, \dots$ ile üretilir; bu daha küçük bir σ-cebirdir. $\mathcal{Y}$'nin çarpanı, tersinir olmayan tek yönlü kaydırmadır. $f(x) = x_{-1}$ alın. Bu sembol $\mathcal{Y}$'den bağımsızdır, dolayısıyla $\mathbb{E}[f \mid \mathcal{Y}] \circ T = \frac12$'dir. Ama $f(Tx) = x_0$, $\mathcal{Y}$-ölçülebilirdir. Demek ki $\mathbb{E}[f \circ T \mid \mathcal{Y}] = x_0$'dır ve @prop:edc-equivariance önermesinin ikinci iddiası geçersizdir. Birinci iddia geçerlidir: $x_1, x_2, \dots$ verildiğinde $x_0$'ın ortalaması $\frac12$'dir.
:::

::: check chk:edc-factors
1. Tersinir standart bir sistemin hangi çarpanı $\mathcal{Y} = \{\emptyset, X\}$'e, hangisi $\mathcal{Y} = \mathcal{B}$'ye aittir?
2. İkiye katlama dönüşümü için $\mathcal{B}$, bu kısmın anlamında değişmez midir?
3. $\mathcal{Y}$, $F(x, y) = (x + \alpha, y + x)$ için birinci koordinatın σ-cebiri olsun. $f(x, y) = \cos^2 2\pi y$ için $\mathbb{E}[f \mid \mathcal{Y}] \circ F = \mathbb{E}[f \circ F \mid \mathcal{Y}]$ eşitliğinin iki tarafını hesaplayın.
:::

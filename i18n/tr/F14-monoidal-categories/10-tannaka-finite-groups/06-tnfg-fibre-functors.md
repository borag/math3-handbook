---
title: Başka lif funktörleri
source: content/F14-monoidal-categories/10-tannaka-finite-groups/06-tnfg-fibre-functors.md
source_hash: "73dcc399"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi yalnızca $\operatorname{Rep}_K(G)$ kategorisini tensör çarpımıyla birlikte biliyoruz ve uzayları kendimiz seçmeliyiz. Bunun tek bir yolu mu vardır?

::: definition def:tnfg-fibre-functor (Lif funktörü)
$K$ üzerindeki bir $\mathcal{C}$ [[tensor-category|tensör kategorisi]] üzerinde bir **lif funktörü** (fibre functor), $K$-doğrusal, iki yandan tam, güçlü monoidal bir $\omega' \colon \mathcal{C} \to \mathsf{Vect}_K$ funktörüdür. $\mathcal{C}$ simetrik ise ve $\omega'$, @eq:tnfg-symmetric eşitliğini sağlıyorsa $\omega'$ *simetrik*tir. Lif funktörlerinin bir izomorfizması, monoidal bir doğal izomorfizmadır.
:::

@cor:rgpv-faithful gereğince bir lif funktörü sadıktır ve değerlerinin boyutu sonludur. Ad topolojiden gelir: bir uzayın noktaları üzerindeki bir vektör uzayları sisteminin her noktada bir lifi vardır.

## Cebirsel kapalı bir cisim üzerinde

@prop:tnfg-points gereğince $\operatorname{Rep}_K(G)$ üzerindeki bir $\omega'$ lif funktörü, ancak ve ancak $\omega'(K^G)$ cebirinin $K$'ye bir homomorfizması varsa $\omega$'ya izomorftur.

::: theorem thm:tnfg-unique (Simetrik lif funktörünün biricikliği)
$K$ herhangi bir karakteristikte cebirsel kapalı bir cisim ve $G$ sonlu bir grup olsun. $\operatorname{Rep}_K(G)$ üzerindeki her simetrik lif funktörü unutkan funktöre izomorftur.
:::

::: proof
$\omega'$ simetrik bir lif funktörü ve $B = \omega'(K^G)$ olsun. Bu cebirin boyutu sonludur ve @cor:rgpv-faithful gereğince $B \neq 0$'dır. $K^G$'nin $m$ çarpımı değişmelidir, dolayısıyla $\sigma$ takası için $m \circ \sigma = m$ olur. @eq:tnfg-symmetric gereğince $\omega'(m) \circ \varphi \circ \tau = \omega'(m) \circ \omega'(\sigma) \circ \varphi = \omega'(m) \circ \varphi$ elde ederiz, dolayısıyla $B$ değişmelidir. $J$, $B$'nin bir maksimal ideali olsun. O zaman $B / J$, $K$'nin sonlu bir cisim genişlemesidir, dolayısıyla $K$'dir. $B \to B/J = K$ dönüşümü bir cebir homomorfizmasıdır ve @prop:tnfg-points, $\omega' \cong \omega$ izomorfizmasını verir.
:::

Demek ki böyle bir cisim üzerinde $\operatorname{Rep}_K(G)$ kategorisi, $K$-doğrusal yapısı, tensör çarpımı ve simetrisiyle birlikte, $G$ grubunu izomorfizma farkıyla belirler (@exr:tnfg-determines). $D_4$ ve $Q_8$ için @cor:rphf-d4-q8 ile karşılaştırın. Simetri gereklidir: izomorf olmayan ve $\mathbb{C}$ üzerindeki temsillerinin monoidal kategorileri denk olan gruplar vardır [@etingofgelaki2001]. Ayrıca @exr:tnfg-quaternions içinde, simetrik olmayan ve, karakteristiği 2'den farklı her cisim üzerinde, $\omega$'ya izomorf olmayan bir lif funktörü vardır.

## Rasyonel sayılar üzerinde

Şimdi $K$, karakteristiği 2'den farklı herhangi bir cisim olsun. @sec:tnfg-opening kısmındaki gibi, $\mathbb{Z}/2$'nin bir temsili için $V = V_+ \oplus V_-$ yazın ve $L$, $g = -1$ olan doğru olsun. $d \in K^\times$ için $\omega_d$, $\varphi_0 = 1$ ve aşağıdaki $\varphi$ ile unutkan funktör olsun:
$$ \varphi(v \otimes w) = \begin{cases} d \, v \otimes w & \text{eğer } v \in V_- \text{ ve } w \in W_- , \\ v \otimes w & \text{eğer } v \in V_+ \text{ ya da } w \in W_+ . \end{cases} $$ {#eq:tnfg-twisted}
$\omega_d$'ye *burulmuş lif funktörü* deriz. $d = 1$ için bu $\omega$'dır.

::: proposition prop:tnfg-twisted (Mertebesi 2 olan grup için burulmuş lif funktörleri)
$K$, karakteristiği 2'den farklı bir cisim olsun.

1. Her $d \in K^\times$ için $\omega_d$ funktörü $\operatorname{Rep}_K(\mathbb{Z}/2)$ üzerinde simetrik bir lif funktörüdür.
2. Ancak ve ancak bir $c \in K^\times$ için $d = c^2 d'$ ise $\omega_d \cong \omega_{d'}$ olur.
3. Cebir olarak $\omega_d(K^{\mathbb{Z}/2}) \cong K[y]/(y^2 - d)$ olur.
:::

::: proof
*Madde 1.* @eq:tnfg-twisted içindeki çarpan $1$ ya da $d$'dir. $v \otimes w \otimes w'$ üzerinde @eq:mnct-lax-assoc eşitliğinin her iki yanı, üç vektörden en az ikisi eksi parçalardaysa $d$, en çok biri oradaysa $1$ verir. Birim için çarpan $1$'dir. Kural $v$ ve $w$'ye göre simetriktir. Demek ki $\omega_d$ simetrik bir lif funktörüdür.

*Madde 2.* $\mu \colon L \otimes L \to K$, $1 \otimes 1 \mapsto 1$ olan izomorfizma olsun. $\eta \colon \omega_d \Rightarrow \omega_{d'}$ bir monoidal izomorfizma ve $\eta_L = c$ olsun. $\mu$ için doğallık ve $\eta_K = 1$ gereğince $\eta_{L \otimes L} = 1$ olur. Demek ki $L \otimes L$ üzerinde @eq:mnct-transformation, $d = d' c^2$ olduğunu söyler. Tersine $d = c^2 d'$ olsun. O zaman $V_+$ üzerinde $\eta_V = 1$ ve $V_-$ üzerinde $\eta_V = c$ bir monoidal izomorfizmadır.

*Madde 3.* $1$ fonksiyonu ile $y(0) = 1$ ve $y(1) = -1$ eşitliklerini sağlayan $y$ fonksiyonu, birlikte $K^{\mathbb{Z}/2}$'nin bir tabanıdır ve $y$ eksi parçadadır. $K^{\mathbb{Z}/2}$ içinde $y^2 = 1$'dir, dolayısıyla $\omega_d(K^{\mathbb{Z}/2})$ içinde $y^2 = d$ olur.
:::

$\operatorname{Rep}_K(\mathbb{Z}/2)$ üzerinde, izomorfizma farkıyla, başka lif funktörü yoktur (@exr:tnfg-all-fibre).

::: example ex:tnfg-sqrt-two (Rasyonel sayılar üzerinde $d = 2$ durumu)
$K = \mathbb{Q}$ olsun. $\omega_2(\mathbb{Q}^{\mathbb{Z}/2})$ cebiri $\mathbb{Q}[y]/(y^2 - 2) = \mathbb{Q}(\sqrt{2})$'dir. Bu cismin $\mathbb{Q}$'ya bir homomorfizması yoktur, dolayısıyla $\omega_2 \not\cong \omega$ olur (@fig:tnfg-twist). $\mathbb{R}$ üzerinde $c = \sqrt{2}$ alabiliriz ve iki funktör izomorf olur. Kareler modülünde $\mathbb{Q}^\times$'ın sınıflarını $\pm 1, \pm 2, \pm 3, \pm 5, \dots$ karesiz tam sayıları verir, dolayısıyla $\mathbb{Q}$ üzerinde sonsuz sayıda lif funktörü vardır.
:::

::: figure fig:tnfg-twist {fig=f14-tnfg-twist width=0.95}
$\mathbb{Q}$ üzerinde $\mathbb{Z}/2$ için iki lif funktörü. Solda: $\omega$ için fonksiyonlar cebirinde $y^2 = 1$'dir ve iki rasyonel nokta vardır. Sağda: $\omega_2$ için bu cebirde $y^2 = 2$'dir ve $\pm \sqrt{2}$ noktaları rasyonel değildir.
:::

::: check chk:tnfg-fibre-functors
1. $\mathbb{R}$ üzerinde hangi $d \in \mathbb{R}^\times$ için $\omega_d \cong \omega$ olur? $\operatorname{Rep}_{\mathbb{R}}(\mathbb{Z}/2)$'nin izomorfizma farkıyla kaç lif funktörü vardır?
2. @thm:tnfg-unique ispatı, $\omega'$'nün simetrik olmasını nerede kullanır?
:::

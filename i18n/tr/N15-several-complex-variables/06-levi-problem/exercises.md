---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/06-levi-problem/exercises.md
source_hash: "39864c98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lvpb-five {level=1}
$\mathbb{C}^2$'nin şu alt kümelerinden hangileri holomorfluk bölgesidir? Burada $B$ birim yuvardır.

1. $B \setminus \{ z = 0 \}$
2. $B \setminus \{ (0, 0) \}$
3. $\{ \lvert w \rvert < \lvert e^z \rvert \}$
4. $\{ 1 < \lvert z \rvert^2 + \lvert w \rvert^2 < 4 \}$
5. $\{ \lvert z \rvert < 1 \text{ ya da } \lvert w \rvert < 1 \}$
:::

::: exercise exr:lvpb-ball-point {level=1}
$K$, $\mathbb{C}^n$'deki kapalı birim yuvar ve $\lvert a \rvert > 1$ olsun. Her $\varepsilon > 0$ için, $F(a) = 1$ olan ve $K$ üzerinde $\lvert F \rvert \le \varepsilon$'u sağlayan bir $F$ polinomu bulun. $\lvert a \rvert = 2$ ve $\varepsilon = 0.001$ için sizin $F$'nizin derecesi kaçtır?
:::

::: exercise exr:lvpb-integer-poles {level=1}
“$\mathbb{C}$ üzerinde, her $n \in \mathbb{Z}$'deki esas kısmı $\frac{1}{z - n}$ olan bir fonksiyon bulun” görevini, bir açık örtüyle, bir birinci Cousin problemi olarak yazın. Bir çözüm, sonra da bütün çözümleri verin.
:::

::: exercise exr:lvpb-plane-pairs {level=1}
Bunların hangileri $\mathbb{C}$'de Runge bölge çiftidir?

1. $\{ \lvert z \rvert < 1 \}$ ve $\{ \lvert z \rvert < 2 \}$
2. $\{ 1 < \lvert z \rvert < 2 \}$ ve $\mathbb{C} \setminus \{ 0 \}$
3. $\{ 1 < \lvert z \rvert < 2 \}$ ve $\{ \lvert z \rvert < 2 \}$
:::

::: exercise exr:lvpb-convex-hull {level=2}
$\Omega \subseteq \mathbb{C}^n$ dışbükey ve açık, $K \subset \Omega$ kompakt olsun ve boş olmasın. $\hat K_\Omega$'nın, $\hat K$ polinom örtüsüne eşit olduğunu gösterin. Demek ki $\hat K_\Omega$, $\Omega$'ya bağlı değildir.
:::

::: exercise exr:lvpb-two-functions {level=2}
$\Omega$ sözde dışbükey olsun ve $f_1, f_2 \in \mathcal{O}(\Omega)$'nın ortak sıfırı olmasın. $a_1 f_1 + a_2 f_2 = 1$ olan $a_1, a_2 \in \mathcal{O}(\Omega)$ bulun. İpucu: $\phi_j = \bar f_j / (\lvert f_1 \rvert^2 + \lvert f_2 \rvert^2)$ alın ve $a_1 = \phi_1 - u f_2$ ile $a_2 = \phi_2 + u f_1$ biçiminde arayın.
:::

::: exercise exr:lvpb-two-sets {level=2}
$\Omega$ sözde dışbükey olsun. $Z$, $f_1, \ldots, f_k \in \mathcal{O}(\Omega)$'nın ortak sıfırlarının kümesi, $Z'$ de $g_1, \ldots, g_l \in \mathcal{O}(\Omega)$'nın ortak sıfırlarının kümesi olsun ve $Z \cap Z' = \emptyset$ olsun. $Z$ üzerinde $F = 0$ ve $Z'$ üzerinde $F = 1$ olan bir $F \in \mathcal{O}(\Omega)$ bulun. @exr:lvpb-more-functions alıştırmasını kullanabilirsiniz.
:::

::: exercise exr:lvpb-two-balls {level=2}
$K_1, K_2 \subset \mathbb{C}^n$ ayrık, kompakt ve dışbükey kümeler, örneğin iki kapalı yuvar olsun. $K_1 \cup K_2$'nin polinomlara göre dışbükey olduğunu gösterin. İpucu: $\ell(K_1)$ ile $\ell(K_2)$ ayrık olacak biçimde karmaşık doğrusal bir $\ell$ fonksiyonu bulun ve @cor:lvpb-runge-plane sonucunu $\ell$'nin düzleminde kullanın.
:::

::: exercise exr:lvpb-cousin-ball {level=2}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey ve $\mathbb{R}^{2n}$'ye homeomorf, örneğin bir yuvar olsun. $\Omega$ üzerindeki her ikinci Cousin probleminin bir çözümü olduğunu gösterin.

1. $\mathbb{R}^{2n}$ üzerinde, bir $(U_i)$ açık örtüsüyle ve sıfırı olmayan sürekli $g_{ij}$'lerle çalışın; $U_i \cap U_j \cap U_k$ üzerinde $g_{ij} \, g_{jk} = g_{ik}$ olsun. Bir $U_k$'nin içinde olan kapalı bir kutu üzerinde @eq:lvpb-two koşulunun sürekli çözümleri olduğunu gösterin.
2. Bir kutu bir hiperdüzlemle iki kutuya kesilsin ve iki parçanın üzerinde de çözümler olsun. Bunlardan birini, ortak yüz üzerinde uyuşacakları biçimde değiştirin. Her $[-m, m]^{2n}$ küpü üzerinde bir çözüm olduğu sonucunu çıkarın.
3. Küplerden $\mathbb{R}^{2n}$'ye geçin.
:::

::: exercise exr:lvpb-logarithm {level=2}
$\Omega \subseteq \mathbb{C}^n$ bağlantılı ve açık olsun ve $\Omega$'daki her kapalı eğri, uç noktaları sabit kalarak, sabit bir eğriye homotop olsun. $f \in \mathcal{O}(\Omega)$'nın sıfırı olmasın. $h \in \mathcal{O}(\Omega)$ ile $f = e^h$ olduğunu gösterin. $\Omega$'nın sözde dışbükey olmasına ihtiyacınız var mı?
:::

::: exercise exr:lvpb-arc {level=2 compute=true}
@ex:lvpb-arc içindeki $E_m(\alpha)$ sayıları için bir program yazın.

1. $E_m(\alpha)$'nın, derecesi en çok $m$ olan bütün $P$'ler üzerinden $\max_{K_\alpha} \lvert 1 - z P(z) \rvert$'nin en küçük değeri olduğunu gösterin. $w \ge 0$, $K_\alpha$ üzerinde integrali 1 olan bir ağırlık olsun. $E_m(\alpha)^2$'nin en az, $\int_{K_\alpha} \lvert 1 - z P(z) \rvert^2 w$'nin en küçük değeri kadar olduğunu gösterin.
2. Bir ızgara üzerinde sabit olan $w$ ile başlayın. Her adımda en küçük kareler problemini çözün, $w$'yi hatanın büyüklüğüyle çarpın ve toplama bölün. En büyük hatayı 1. maddedeki alt sınırla karşılaştırın.
:::

::: exercise exr:lvpb-more-functions {level=3}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun ve $f_1, \ldots, f_m \in \mathcal{O}(\Omega)$'nın ortak sıfırı olmasın. Her $f \in \mathcal{O}(\Omega)$'nın, $h_j \in \mathcal{O}(\Omega)$ ile, $\sum_j h_j f_j$ olduğunu gösterin.

$L_{p,q}$, $p$ elemanlı $J \subseteq \{ 1, \ldots, m \}$'ler üzerinden bütün $g = \sum_J e_J \, g_J$ toplamlarının kümesi olsun. Burada $e_1, \ldots, e_m$, $\mathbb{C}^m$'nin standart tabanıdır, $e_J \in \Lambda^p \mathbb{C}^m$, $j \in J$ olan $e_j$'lerin çarpımıdır ve $g_J$'ler, katsayıları $L^2_{\mathrm{loc}}(\Omega)$'da olan $(0, q)$-formlardır. $\iota \colon L_{p+1,q} \to L_{p,q}$ dönüşümü formlar üzerinde doğrusaldır ve $\iota(e_{j_0} \wedge \cdots \wedge e_{j_p}) = \sum_s (-1)^s f_{j_s} \, e_{j_0} \wedge \cdots \wedge e_{j_{s-1}} \wedge e_{j_{s+1}} \wedge \cdots \wedge e_{j_p}$'dir. $\bar\partial$ operatörü $g_J$'lere uygulanır.

1. $\phi_j = \bar f_j / \sum_k \lvert f_k \rvert^2$ ile $\phi = \sum_j \phi_j e_j$ olsun. $\iota g = 0$ ise $\iota(\phi \wedge g) = g$ olduğunu gösterin.
2. $q = n + 1$'den $q = 0$'a inen tümevarımla şunu gösterin: $g \in L_{p,q}$, $\bar\partial g = 0$ ve $\iota g = 0$ ise $\bar\partial h = 0$ ve $\iota h = g$ olan bir $h \in L_{p+1,q}$ vardır.
3. $p = q = 0$ alın.
:::

::: exercise exr:lvpb-peak {level=3}
$\Omega \subset \mathbb{C}^n$ güçlü sözde dışbükey bir bölge ve $p \in \partial\Omega$ olsun. $\overline\Omega$'nın bir komşuluğunda holomorf olan, $F(p) = 1$'i ve $\overline\Omega \setminus \{ p \}$ üzerinde $\lvert F \rvert < 1$'i sağlayan bir $F$ fonksiyonu olduğunu gösterin.

1. $p$'nin bir $U$ komşuluğunu ve $h(p) = 0$ olan ve $\overline\Omega \cap U \setminus \{ p \}$ üzerinde $\operatorname{Re} h < 0$'ı sağlayan bir $h \in \mathcal{O}(U)$ bulun.
2. $\overline\Omega$'nın her komşuluğunun, $\overline\Omega$'nın sözde dışbükey bir komşuluğunu içerdiğini gösterin.
3. $\chi / h$'yi, $\overline\Omega \setminus \{ p \}$ yakınında holomorf olan ve $\operatorname{Re} G \le M$'yi sağlayan bir $G$ fonksiyonuna düzeltin. Sonra $\exp \frac{1}{G - M - 1}$'i kullanın.
:::

::: exercise exr:lvpb-converse-n {level=3}
$\Omega \subseteq \mathbb{C}^n$ açık, $n \ge 2$ olsun. $1 \le q \le n - 1$ için, $\Omega$ üzerinde $\bar\partial f = 0$ olan her pürüzsüz $f$ $(0, q)$-formu, pürüzsüz bir $u$ ile $\bar\partial u$ olsun. $\Omega$'nın bir holomorfluk bölgesi olduğunu gösterin.

1. $n \ge 3$ olsun ve $\omega$, $\Omega$'nın dilimi olsun. $0 \le q \le n - 2$ olmak üzere $(0, q)$ tipinden kapalı bir formu, @thm:lvpb-hyperplane teoremindeki gibi, $\omega$'dan $\Omega$ üzerinde kapalı bir forma genişletin. $\omega \subseteq \mathbb{C}^{n-1}$'in varsayımı, $n$ yerine $n - 1$ ile sağladığı sonucunu çıkarın.
2. Her karmaşık $L$ doğrusu için, $\Omega \cap L$ üzerindeki her holomorf fonksiyonun $\Omega$'ya genişlediğini gösterin.
3. @prop:lvpb-converse önermesindeki gibi bitirin.
:::

::: exercise exr:lvpb-cousin-domain {level=3}
$\Omega \subseteq \mathbb{C}^2$, üzerindeki her birinci Cousin probleminin bir çözümü olan bir açık küme olsun. $\Omega$'nın bir holomorfluk bölgesi olduğunu gösterin. İpucu: $w = 0$ dilimi üzerindeki $f$ için $f(z)/w$ ve 0 verilerine bakın.
:::

::: exercise exr:lvpb-division {level=3}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun, $g_1, g_2 \in \mathcal{O}(\Omega)$'nın ortak sıfırı olmasın ve $\lvert g \rvert^2 = \lvert g_1 \rvert^2 + \lvert g_2 \rvert^2$ olsun. $\alpha > 1$ olsun ve $\psi \in C^\infty(\Omega)$ çoklu alt harmonik olsun. Sağ tarafı sonlu olan her $f \in \mathcal{O}(\Omega)$ için, $f = h_1 g_1 + h_2 g_2$'yi ve $q = 1$ olmak üzere @eq:lvpb-skoda sınırını sağlayan $h_1, h_2 \in \mathcal{O}(\Omega)$ bulunduğunu gösterin.

1. $\eta = g_2 \, \partial g_1 - g_1 \, \partial g_2$ olsun. $\log \lvert g \rvert^2$'nin Levi formunun $\lvert \eta(w) \rvert^2 / \lvert g \rvert^4$ olduğunu ve $\theta = \bar\eta / \lvert g \rvert^4$'ün @exr:lvpb-two-functions alıştırmasındaki form olduğunu gösterin.
2. $\bar\partial u = f \theta$'yı @cor:dbar-degenerate sonucuyla ve $\psi + (\alpha - 1) \log \lvert g \rvert^2$ ağırlığıyla çözün.
3. $h = f \bar g / \lvert g \rvert^2 + u \, (-g_2, g_1)$'in $\lvert h \rvert^2 = \lvert f \rvert^2 \lvert g \rvert^{-2} + \lvert u \rvert^2 \lvert g \rvert^2$'yi sağladığını gösterin ve integralleri toplayın.
:::

::: exercise exr:lvpb-three {level=4}
$\Omega = \mathbb{C}^3 \setminus \{ (0, 0, 0) \}$ ve $j = 1, 2, 3$ için $U_j = \{ z \in \mathbb{C}^3 : z_j \ne 0 \}$ olsun. $\Omega$ üzerindeki her birinci Cousin probleminin bir çözümü olduğu ve $\Omega$ (D) koşulunu sağladığı hâlde, $\Omega$'nın bir holomorfluk bölgesi olmadığını gösterin.

1. $i \ne j$ için $g_{ij} \in \mathcal{O}(U_i \cap U_j)$, $g_{ij} = - g_{ji}$ ve $U_1 \cap U_2 \cap U_3$ üzerinde $g_{12} + g_{23} + g_{31} = 0$ olsun. $g_{12}$'nin Laurent serisinde hangi $\nu \in \mathbb{Z}^3$ üsleri ortaya çıkabilir? En çok bir $\nu_j$'nin negatif olduğunu gösterin.
2. $a_i - a_j = g_{ij}$ olan $a_j \in \mathcal{O}(U_j)$ bulun. Serilerinizin yakınsadığını gösterin.
3. Verilen bir birinci Cousin problemini her $U_j$ üzerinde çözün ve 2. maddeyi kullanın. Aynısını $\bar\partial u = f$ için yapın.
:::

::: exercise exr:lvpb-lean {level=2 lean=true}
Bir delikte kutbu olan bir fonksiyona polinomlarla yaklaşılamayacağını Lean'de ispatlayın. $U$ kümesi $K$'nin bir deliğidir: açık ve sınırlıdır ve sınırı $K$'nin içindedir. `Complex.norm_le_of_forall_mem_frontier_norm_le` teoremi maksimum ilkesidir. Onu $1 - (z - a) P(z)$'ye uygulayın.

```lean
import Mathlib.Analysis.Complex.AbsMax
import Mathlib.Analysis.Calculus.Deriv.Polynomial

open Polynomial

theorem pole_in_hole {K U : Set ℂ} (hK : IsCompact K) (hU : IsOpen U)
    (hb : Bornology.IsBounded U) (hUK : frontier U ⊆ K) {a : ℂ} (ha : a ∈ U) :
    ∃ ε > 0, ∀ P : ℂ[X], ∃ z ∈ K, ε ≤ ‖(z - a)⁻¹ - P.eval z‖ := by
  sorry
```
:::

## Konuşalım

- Bu bölümün hangi ispatlarında ağırlık serbesttir, hangilerinde ana araçtır? Ağırlık her durumda ne yapar?
- Bir arkadaşınız şöyle diyor: “İkinci Cousin problemi, logaritmalar için birinci problemdir; demek ki sözde dışbükey her bölge üzerinde bir çözümü vardır.” Hata nerededir?
- $\bar\partial u = f$'nin $u$ çözümü tek türlü belirli değildir. Bu bize nerede yardım eder, nerede güçlük çıkarır?

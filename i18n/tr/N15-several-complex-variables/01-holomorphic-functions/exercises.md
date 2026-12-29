---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/01-holomorphic-functions/exercises.md
source_hash: "a22db7ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hsev-square {level=1}
$\mathbb{C}^n$ üzerinde $f(z) = \lvert z \rvert^2$ olsun. $\bar\partial f$ ve $\partial\bar\partial f$'yi hesaplayın. $f$ hangi noktalarda karmaşık türevlenebilirdir?
:::

::: exercise exr:hsev-ellipsoid {level=1}
$a, b > 0$ olsun. $\{ (z, w) : \lvert z \rvert^2 / a^2 + \lvert w \rvert^2 / b^2 < 1 \}$ kümesinin hacmini iki yolla bulun: @eq:hsev-volume ile ve bir doğrusal dönüşüm ile @eq:hsev-jacobian kullanarak.
:::

::: exercise exr:hsev-product-series {level=1}
$\frac{1}{(1 - z)(1 - w)}$'nin orijindeki kuvvet serisini ve bu serinin $\mathbb{C}^2$'de mutlak yakınsadığı bütün noktaları bulun.
:::

::: exercise exr:hsev-closed-forms {level=1}
$\mathbb{C}^2$ üzerindeki $\bar w \, d\bar z + \bar z \, d\bar w$, $\bar w \, d\bar z - \bar z \, d\bar w$ ve $e^z w \bar z \, d\bar z$ formlarından hangileri $\bar\partial$-kapalıdır? Kapalı olanlar için $\bar\partial u = f$'yi çözün.
:::

::: exercise exr:hsev-cusp {level=1}
$M = \{ (z, w) : z^2 = w^3 \}$ olsun. $t \mapsto (t^3, t^2)$'nin $\mathbb{C}$'den $M$ üzerine birebir örten olduğunu ve orijini çıkarılmış $M$'nin bir karmaşık altmanifold olduğunu gösterin. Orijin yakınında $M$'nin, $g$ holomorf olmak üzere, bir $w = g(z)$ ya da $z = g(w)$ grafiği olmadığını gösterin.
:::

::: exercise exr:hsev-modulus-only {level=2}
$\Omega \subseteq \mathbb{C}^n$ açık ve $f \in \mathcal{O}(\Omega)$ olsun. $\lvert z_1 \rvert = \lvert w_1 \rvert$ ve $j \ge 2$ için $z_j = w_j$ ise $f(z) = f(w)$ olduğunu varsayın. $\Omega$ üzerinde $\partial_1 f = 0$ olduğunu gösterin.
:::

::: exercise exr:hsev-growth {level=2}
$f \in \mathcal{O}(\mathbb{C}^2)$ olsun ve gerçek $\alpha, \beta \ge 0$ ile $\lvert f(z, w) \rvert \le C (1 + \lvert z \rvert)^\alpha (1 + \lvert w \rvert)^\beta$ olsun. $f$'nin, $z$'ye göre derecesi en çok $\alpha$ ve $w$'ye göre derecesi en çok $\beta$ olan bir polinom olduğunu gösterin.
:::

::: exercise exr:hsev-ball-automorphisms {level=2}
Üniter bir matrisin $B_n$'nin bir otomorfizmasını verdiğini gösterin. Sonra $B_n$'nin her otomorfizmasının, $U$ üniter ve $a \in B_n$ olmak üzere, $U \circ \varphi_a$ olduğunu ve $U$ ile $a$'nın tek türlü belirli olduğunu gösterin.
:::

::: exercise exr:hsev-torus-maximum {level=2}
$f$, $\overline{P}(a, r)$ üzerinde sürekli ve $P(a, r)$ üzerinde holomorf olsun. $\lvert f \rvert$'nin $\overline{P}(a, r)$ üzerindeki maksimumunu $\mathbb{T}(a, r)$ simidi üzerinde aldığını gösterin.

Yuvar için bütün sınır gerekir: $S \subset \partial B_n$, $S \ne \partial B_n$ olsun. $\overline{B_n}$ üzerinde sürekli ve $B_n$ üzerinde holomorf olan öyle bir $f$ fonksiyonu bulun ki $\lvert f \rvert$, $\overline{B_n}$ üzerindeki maksimumunu $S$'nin hiçbir noktasında almasın.
:::

::: exercise exr:hsev-schwarz-ball {level=2}
$F \colon B_n \to B_m$, $F(0) = 0$ ile holomorf olsun. $B_n$ üzerinde $\lvert F(z) \rvert \le \lvert z \rvert$ olduğunu ve bütün $v$'ler için $\lvert F'(0) v \rvert \le \lvert v \rvert$ olduğunu gösterin.
:::

::: exercise exr:hsev-hurwitz {level=2}
1. $\Omega \subseteq \mathbb{C}^n$ bir bölge olsun; $f_k \in \mathcal{O}(\Omega)$'ların sıfırı olmasın ve $f_k$'ler $f$'ye yerel düzgün yakınsasın. $f = 0$ olduğunu ya da $f$'nin sıfırı olmadığını gösterin.
2. $n \ge 2$ olsun, $f$, $a$ yakınında holomorf ve $f(a) = 0$ olsun. $a$'nın her komşuluğunun, $f$'nin $a$'dan başka bir sıfırını içerdiğini gösterin.
:::

::: exercise exr:hsev-fold {level=2}
$F(z, w) = (z, zw)$ olsun. $F(\Delta^2)$'yi bulun ve açık olmadığını gösterin. $F$'nin $\{ (z, w) \in \Delta^2 : z \ne 0 \}$'dan görüntüsü üzerine biholomorf olduğunu gösterin ve $F(\Delta^2)$'nin hacmini hesaplayın.
:::

::: exercise exr:hsev-lines {level=2}
$f(z, w) = \frac{z \lvert w \rvert^2}{\lvert z \rvert^2 + \lvert w \rvert^2}$ ve $f(0, 0) = 0$ olsun. $f$'nin $\mathbb{C}^2$ üzerinde sürekli olduğunu ve 0'dan geçen her karmaşık doğru üzerinde holomorf olduğunu gösterin. $f$'nin 0 yakınında holomorf olmadığını gösterin. $f$, 0'da gerçek anlamda türevlenebilir midir?
:::

::: exercise exr:hsev-torus {level=2 compute=true}
$T_N f(z)$, @eq:hsev-grid toplamı olsun ve $R > r$ olsun. Her $j$ için $f$ fonksiyonunun şu kümeyi içeren bir açık küme üzerinde holomorf olduğunu varsayın:
$$ E_j = \{ \zeta : \lvert \zeta_j \rvert \le R_j , \ \lvert \zeta_i \rvert \le r_i \text{ şunlar için: } i \ne j \} , \qquad \text{ve } \lvert f \rvert \le M \text{, şu küme üzerinde: } E_j . $$

1. $z \in P(0, r)$ olsun ve $q$, bütün $\lvert z_j \rvert / r_j$ ve $r_j / R_j$ sayılarının en büyüğü olsun. Şunu gösterin:
$$ \lvert T_N f(z) - f(z) \rvert \le \frac{3 n M q^N}{(1 - q)^n (1 - q^N)} . $$
2. Birim simit üzerinde $f = \frac{1}{3 - z - w}$ için $z = 0$'daki hatayı $N = 4, 8, 16, 32$ ile hesaplayın. Serinin hangi katsayısı onu belirler ve hata nasıl azalır?
:::

::: exercise exr:hsev-cartan-fails {level=3}
1. $\mathbb{C}^2$ üzerinde $F(z, w) = (z, w + z^2)$ olsun. $F^m$'yi hesaplayın ve bunun @thm:hsev-cartan ispatıyla neden çelişmediğini söyleyin.
2. Ne $\mathbb{C}^2$'nin ne de $\Delta \times \mathbb{C}$'nin sınırlı bir bölgeye biholomorf olduğunu gösterin.
:::

::: exercise exr:hsev-polydisc-automorphisms {level=3}
$\Delta^n$'nin her otomorfizmasının, bir $\sigma$ permütasyonu ve $\Delta$'nın $g_j$ otomorfizmalarıyla, $z \mapsto (g_1(z_{\sigma(1)}), \ldots, g_n(z_{\sigma(n)}))$ biçiminde olduğunu gösterin.
:::

::: exercise exr:hsev-shears {level=4 source=forstnerickutzschebauch2022}
$G$, $\mathbb{C}^2$'nin $F(0) = 0$ ve $F'(0) = I$ olan bütün $F$ otomorfizmalarının grubu olsun. 0'ı içeren sınırlı bir bölge için aynı grup, @thm:hsev-cartan gereğince, aşikârdır.

1. $h(0) = h'(0) = 0$ olan $h \in \mathcal{O}(\mathbb{C})$ için $S_h(z, w) = (z, w + h(z))$ olsun. $h \mapsto S_h$'nin $G$'ye giden birebir bir homomorfizma olduğunu gösterin. Demek ki $G$, her $N$ için $\mathbb{C}^N$ toplamsal grubunun bir kopyasını içerir.
2. $G$'nin değişmeli olmadığını gösterin.
3. $k \ge 2$ olsun; $p, q$, $z, w$'nin $\partial_1 p + \partial_2 q = 0$ olan, $k$. dereceden homojen polinomları olsun. $p = \partial_2 H$ ve $q = -\partial_1 H$ olan, $k + 1$. dereceden homojen bir $H$ bulun.
4. $(\alpha z + \beta w)^{k+1}$ kuvvetlerinin, $k + 1$. dereceden homojen polinomları gerdiğini kullanın. $F(z, w) = (z, w) + (p, q) + O(\lvert (z, w) \rvert^{k+1})$ olan bir $F \in G$ bulun.
:::

::: exercise exr:hsev-lean {level=2 lean=true}
Bir bidisk üzerinde özdeşlik teoremini Lean'de ispatlayın: bidisk üzerinde karmaşık türevlenebilir olan ve orijin yakınında 0 olan iki değişkenli bir fonksiyon 0'dır. Aşağıdaki ilk teoremi dilimler için kullanın.

```lean
import Mathlib.Analysis.Complex.CauchyIntegral

open Metric Topology

theorem eq_zero_on_disc {g : ℂ → ℂ} {r : ℝ}
    (hg : DifferentiableOn ℂ g (ball 0 r)) (h0 : ∀ᶠ z in 𝓝 0, g z = 0) :
    ∀ z ∈ ball (0 : ℂ) r, g z = 0 := by
  sorry

theorem eq_zero_on_bidisc {f : ℂ × ℂ → ℂ} {r s : ℝ}
    (hf : DifferentiableOn ℂ f (ball 0 r ×ˢ ball 0 s))
    (h0 : ∀ᶠ p in 𝓝 ((0 : ℂ), (0 : ℂ)), f p = 0) :
    ∀ p ∈ ball (0 : ℂ) r ×ˢ ball (0 : ℂ) s, f p = 0 := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** $\lvert z \rvert$ ve $\lvert w \rvert$ resmiyle, dikdörtgenin köşesindeki değerlerin fonksiyonu içeride neden belirlediğini açıklayın.
- **Tartışın.** Bilinmeyen fonksiyondan çok denklemi olan bir diferansiyel denklem bir koşul ister. Yalnızca veriler birbirine uyarsa çözümü olan bir sistemle başka nerede karşılaştınız?
- **Proje.** Seçtiğiniz bir fonksiyonun bir simit üzerindeki Cauchy integralini hesaplayın. Simit bir kutba yaklaşınca altı doğru basamak için kaç nokta gerekir?

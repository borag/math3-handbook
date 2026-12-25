---
title: Alıştırmalar
source: content/F14-monoidal-categories/01-monoidal-categories/exercises.md
source_hash: "3b61d3ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mnct-pentagon-sets {level=1}
$X$, $Y$, $Z$ ve $T$ birer küme olsun. Kümelerin çarpımı için $(((x, y), z), t)$ elemanını beşgenin her iki yolu boyunca izleyin. Sonra $((x, \ast), y)$ elemanını üçgenin her iki tarafı boyunca izleyin.
:::

::: exercise exr:mnct-rho-unit {level=1}
Bir monoidal kategorinin her $A$ nesnesi için $\rho_{A \otimes I} = \rho_A \otimes 1_I$ ve $\lambda_{I \otimes A} = 1_I \otimes \lambda_A$ olduğunu gösterin. Hangi aksiyoma ihtiyacınız var?
:::

::: exercise exr:mnct-end-unit {level=1}
$\operatorname{End}(I)$'yı $X \times Y$ çarpımıyla kümeler için, ayrık birleşimle kümeler için, $K$-uzayları için ve $G$-dereceli uzaylar için bulun. $K$'nin $q$ elemanı varsa her durumda kaç elemanı vardır?
:::

::: exercise exr:mnct-power-set {level=1}
$P(X)$, $X$'in alt kümelerinin kümesi olsun; @ex:mnct-functors örneğindeki gibi $\varphi(S, T) = S \times T$ ve $\varphi_0(\ast) = \{\ast\}$ alalım.

1. @eq:mnct-lax-assoc ve @eq:mnct-lax-unit eşitliklerini elemanlar üzerinde kontrol edin.
2. Hiçbir $\varphi$ ve $\varphi_0$ seçiminin $P$'yi güçlü monoidal funktör yapmadığını gösterin.
3. $M \subseteq X \times Y$ için $\psi(M) = (p(M), q(M))$ olsun; burada $p$ ve $q$, $X$ ve $Y$ üzerine izdüşümlerdir. $\psi(\varphi(S, T))$'yi hesaplayın. Boş kümeye dikkat edin.
:::

::: exercise exr:mnct-topological-group {level=2}
G1 cildini okuyanlar için. $G$, etkisiz elemanı $e$ olan bir topolojik grup olsun. $\pi_1(G, e)$ temel grubunun çarpımı $[f] \cdot [g] = [f * g]$ ile verilir: önce $f$ ilmeği, sonra $g$ ilmeği. $[f] \star [g]$, $t \mapsto f(t) g(t)$ ilmeğinin sınıfı olsun.

1. $\star$ çarpımının iyi tanımlı olduğunu ve her iki çarpımın biriminin sabit ilmeğin sınıfı olduğunu gösterin.
2. @thm:mnct-eckmann-hilton yardımıyla $\pi_1(G, e)$'nin değişmeli olduğu ve $f * g$'nin $t \mapsto f(t) g(t)$ ilmeğine homotop olduğu sonucunu çıkarın.
3. $G$'nin çarpımı için bir grubun hangi özelliklerini kullandınız?
:::

::: exercise exr:mnct-invariants {level=2}
$G$'nin bir $V$ temsili için $V^G$, her $g \in G$ için $gv = v$ olan $v$ vektörlerinin uzayı olsun. $V \mapsto V^G$'nin $\operatorname{Rep}_K(G)$'den $\mathsf{Vect}_K$'ye bir gevşek monoidal funktör olduğunu ve her $\varphi_{V, W} \colon V^G \otimes W^G \to (V \otimes W)^G$ dönüşümünün birebir olduğunu gösterin. $V$ ve $W$, $\chi, \psi \colon G \to K^\times$ homomorfizmalarıyla $1$ boyutlu olsun. $\varphi_{V, W}$ ne zaman bir izomorfizmadır?
:::

::: exercise exr:mnct-graded-characters {level=2}
$\mathsf{Vect}_K(G)$'nin birim funktörünü, monoidal yapısı birim dönüşümler olacak şekilde alın. Bu funktörden kendisine giden monoidal doğal dönüşümlerin $\chi \colon G \to K^\times$ homomorfizmalarına karşılık geldiğini gösterin. $G = \mathbb{Z}/2$ için bunlardan kaç tane vardır?
:::

::: exercise exr:mnct-one-object {level=2}
Bir $M$ monoidi, tek bir $\ast$ nesnesi olan, morfizmaları $M$'nin elemanları ve bileşkesi $M$'nin çarpımı olan bir kategori verir.

1. Bu kategorinin ancak ve ancak $M$ değişmeli ise bir monoidal yapısı olduğunu gösterin.
2. $M$ değişmeli olsun ve $\otimes$, morfizmalar üzerinde $M$'nin çarpımı olsun. $\alpha = 1$ ve $\lambda = \rho$ olduğunu ve $M$'nin her tersinir elemanının bu $\lambda$ olabileceğini gösterin.
:::

::: exercise exr:mnct-equivalence-compose {level=2}
İki monoidal denkliğin bileşkesinin bir monoidal denklik olduğunu gösterin. Bundan, “monoidal olarak denk” olmanın monoidal kategoriler üzerinde bir denklik bağıntısı olduğu sonucunu çıkarın.
:::

::: exercise exr:mnct-identity-endomorphisms {level=3}
1. $\mathsf{Mod}_R$'nin birim funktöründen kendisine giden doğal dönüşümleri $R = \mathbb{Z}$ için, $M_n(K)$ halkası için ve $K[S_3]$ grup cebiri için bulun.
2. Sonlu değişmeli gruplar kategorisi için bunların, $c_n \in \mathbb{Z}/n$ olan ve $n$'nin her $m$ böleni için $c_n$'nin $\mathbb{Z}/n \to \mathbb{Z}/m$ altında $c_m$'ye gittiği $(c_n)_{n \ge 1}$ ailelerine karşılık geldiğini gösterin. Bir tam sayıyla çarpma olmayan bir tane bulun.
:::

::: exercise exr:mnct-normalize {level=3}
$\omega \colon G^3 \to K^\times$ bir 3-koçevrim olsun.

1. Her kosınırın bir 3-koçevrim olduğunu gösterin.
2. $\omega(1, 1, 1) = 1$ olduğunu gösterin.
3. $\omega \cdot \partial \beta$ normalleştirilmiş olacak şekilde bir $\beta \colon G^2 \to K^\times$ dönüşümü bulun. İpucu: $\omega(a, 1, b) = \omega(a, 1, 1) \, \omega(1, 1, b)$.
:::

::: exercise exr:mnct-z3 {level=3}
$n \ge 2$ olsun. $0 \le b, c < n$ için, $b + c \ge n$ ise $\kappa(b, c) = 1$, değilse $0$ olsun. Bu, $b$ ile $c$'yi $n$ modülüne göre toplarken ortaya çıkan eldedir. $\zeta^n = 1$ olan $\zeta \in K$ için şunu tanımlayalım:
$$ \omega_\zeta(a, b, c) = \zeta^{a \kappa(b, c)} \qquad (0 \le a, b, c < n) . $$ {#eq:mnct-cyclic}

1. $\omega_\zeta$'nın $\mathbb{Z}/n$'nin normalleştirilmiş bir 3-koçevrimi olduğunu gösterin. İpucu: $\kappa(b, c) = (b + c - [b + c])/n$; burada $[x]$, $x$'in $n$ modülüne göre kalanıdır.
2. $\mathbb{Z}/n$'nin bir $\omega$ 3-koçevrimi için $N(\omega) = \prod_{j = 0}^{n - 1} \omega(1, j, 1)$ olsun. Her $\beta$ için $N(\partial \beta) = 1$ olduğunu ve $N(\omega_\zeta) = \zeta$ olduğunu gösterin.
3. $n = 3$, $K = \mathbb{C}$ ve $\zeta, \xi \in \{1, e^{2 \pi i/3}, e^{4 \pi i/3}\}$ olsun. Birim funktörün yalnız $\zeta = \xi$ için bir $\mathsf{Vect}_{\mathbb{C}}(\mathbb{Z}/3, \omega_\zeta) \to \mathsf{Vect}_{\mathbb{C}}(\mathbb{Z}/3, \omega_\xi)$ güçlü monoidal funktörüne genişlediğini gösterin.
:::

::: exercise exr:mnct-cyclic-classes {level=4 source=etingof2015}
Bölümleri bir kosınır olan iki 3-koçevrim aynı sınıftadır. $n \ge 2$ için $\mathbb{Z}/n$ devirli grubunun, değerleri $\mathbb{C}^\times$ içinde olan 3-koçevrimlerinin tam olarak $n$ sınıfı olduğunu gösterin. İpucu: bir $\omega$ koçevrimi için $F(a) = \prod_{j} \omega(a, j, 1)$ olsun ve $(a, b, j, 1)$ için @eq:mnct-cocycle denklemlerini bütün $j$'ler üzerinden çarpın.
:::

::: exercise exr:mnct-compute-z4 {level=2 compute=true}
$G = \mathbb{Z}/4$ için `cocycle` paketini kullanın. `Carry(4, k)` fonksiyonu, $\zeta = i^k$ için @eq:mnct-cyclic ile verilen koçevrimdir; `Invariant` ise $N(\omega)$'nın üssünü hesaplar.

1. $k = 0, 1, 2, 3$ için beşgeni kontrol edin ve `Invariant` değerini hesaplayın. Her kontrolde $256$ denklem vardır.
2. `Carry(4, 1)` koçevriminin $(1, 1, 1)$ noktasındaki değerini $i$ ile çarparak değiştirin. Şimdi $256$ denklemden kaçı sağlanmaz?
:::

::: exercise exr:mnct-lean-units {level=2 lean=true}
Mathlib'de `λ_ X` ve `ρ_ X`, `X` nesnesinin birim izomorfizmalarıdır, `𝟙_ C` birim nesnedir, `f ▷ X` ve `X ◁ f` ise $f \otimes 1_X$ ve $1_X \otimes f$ dönüşümleridir. @eq:mnct-kelly-unit eşitliğini Lean'de `unitors_equal` lemmasını kullanmadan ispatlayın.

```lean
import Mathlib.CategoryTheory.Monoidal.Category
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] :
    (λ_ (𝟙_ C)).hom = (ρ_ (𝟙_ C)).hom := by
  sorry
```
:::

## Konuşalım

- *Öğretin.* Beşgenin neden üç değil de dört çarpan gerektirdiğini bir arkadaşınıza açıklayın. Vektör uzayları üzerinde $-\alpha$ dönüşümünü kullanın ve işaretleri arkadaşınıza saydırın.
- Bir kitap, kümeler için “alışılmış özdeşleştirme farkıyla” $(A \times B) \times C = A \times (B \times C)$ yazıyor. Bütün izomorfizmaları eşitlik olarak okursanız bu bölümün hangi önermeleri kaybolur?
- Proje: mertebesi $4$ ya da $6$ olan bir grup seçin ve değerleri $\pm 1$ olan normalleştirilmiş 3-koçevrimlerini listeleyen bir program yazın. Bunlardan hangilerinin birbirinden bir kosınır kadar farklı olduğunu bulun.

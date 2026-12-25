---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/02-maschke/exercises.md
source_hash: "1e613d00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:msk-swap-average {level=1}
$C_2 = \{1, s\}$, $\mathbb{R}^2$ üzerinde $s(x, y) = (y, x)$ yer değiştirmesiyle etki etsin ve $W$, $(1, 1)$'in gerdiği doğru olsun.

1. $(1, 2)$'nin gerdiği doğru boyunca $W$ üzerine $\pi$ izdüşümünü bulun.
2. $\bar{\pi} = \frac{1}{2}(\pi + s\pi s)$'yi hesaplayın ve çekirdeğinin $(1, -1)$'in gerdiği doğru olduğunu kontrol edin.
:::

::: exercise exr:msk-nilpotent-f3 {level=1}
$C_3 = \{1, g, g^2\}$ olmak üzere $\mathbb{F}_3[C_3]$'te $N = 1 + g + g^2$ olsun. $N^2 = 0$ ve $gN = N$ olduğunu gösterin. Düzenli temsilde $N$'nin gerdiği doğrunun değişmez tümleyeni olmadığını sonuçlandırın.
:::

::: exercise exr:msk-regular-invariants {level=1}
$G$, $k[G]$ üzerinde soldan çarpma ile etki etsin. Her karakteristikte değişmez vektörlerin $N = \sum_g g$'nin katları olduğunu gösterin. $\operatorname{char} k \nmid |G|$ iken $\rho(e)$'nin $1$'e uygulanmasını bulun.
:::

::: exercise exr:msk-square-vertices {level=1}
$D_4$, bir karenin $4$ köşesi üzerinde etki etsin. $8$ elemanın her birinin sabit bıraktığı köşeleri sayın. Bunları kullanarak köşeler üzerindeki ve sıralı köşe ikilileri üzerindeki yörüngelerin sayısını bulun. $\mathbb{C}^4$'ün, hiçbir ikisi denk olmayan üç indirgenemez temsilin toplamı olduğunu sonuçlandırın.
:::

::: exercise exr:msk-converse-augmentation {level=2}
$\operatorname{char} k = p$, $|G|$'yi bölsün. $I = \ker\varepsilon$ genişletme ideali, $\varepsilon(\sum_g a_g g) = \sum_g a_g$'nin çekirdeğidir. $I$'nın $k[G]$'de değişmez tümleyeni olmadığını göstererek @prop:msk-converse önermesinin ikinci bir ispatını verin. İpucu: bir tümleyen, her $g \in G$'nin üzerinde birim dönüşüm olarak etki ettiği bir doğrudur.
:::

::: exercise exr:msk-invariants-dim {level=2}
@prop:msk-invariants-dim önermesinin çevresindeki iki adımı tamamlayın.

1. $P$, sonlu boyutlu bir uzayın bir izdüşümü olsun. $V = \operatorname{im} P \oplus \ker P$ olduğunu ve $k$'de $\operatorname{tr} P = \operatorname{rank} P$ olduğunu gösterin.
2. $\mathbb{C}$ üzerinde $\dim\operatorname{Hom}_G(V, W) = \dim\operatorname{Hom}_G(W, V)$ olduğunu göstermek için @eq:msk-hom-dim eşitliğini ve @prop:msk-diagonalizable önermesini kullanın.
:::

::: exercise exr:msk-diagonalizable {level=2}
@prop:msk-diagonalizable önermesinin ikinci bir ispatını verin: $\rho$'yu üniter biçime getirin ve A2, Bölüm 9'daki, normal operatörler için spektral teoremi kullanın. Sonra ifadenin $\mathbb{F}_2$ üzerindeki kayma için ve $\mathbb{R}$ üzerinde $120^\circ$'lik dönme için geçerli olmadığını gösterin.
:::

::: exercise exr:msk-unitary-subgroup {level=2}
$G$, $GL_n(\mathbb{C})$'nin sonlu bir alt grubu olsun. $U(n)$ üniter matrislerin grubu olmak üzere, $PGP^{-1} \subseteq U(n)$ olan tersinir bir $P$'nin var olduğunu gösterin. Aynı olguyu $GL_n(\mathbb{R})$'nin sonlu bir alt grubu ve $O(n)$ ortogonal grubu için ifade edin ve ispatlayın.
:::

::: exercise exr:msk-integers {level=2}
$\mathbb{Z}$, $\mathbb{C}^2$ üzerinde $\rho(n) = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$ ile etki etsin.

1. $\rho$'nun bir temsil olduğunu kontrol edin ve bütün değişmez doğruları bulun.
2. $\rho$'nun tam indirgenebilir olmadığını ve değişmez bir iç çarpım bulunmadığını gösterin.
3. @thm:msk-maschke teoreminin ispatının hangi adımı işlemez?
:::

::: exercise exr:msk-c2-reps {level=2}
$\operatorname{char} k \neq 2$ ve $C_2 = \{1, g\}$ olsun. $e_{\pm} = \frac{1}{2}(1 \pm g)$ alın.

1. $e_+ + e_- = 1$, $e_+e_- = 0$ ve $e_{\pm}^2 = e_{\pm}$ olduğunu gösterin.
2. Her $V$ temsilinin $V_+ \oplus V_-$ olduğunu gösterin; burada $g$, $V_{\pm}$ üzerinde $\pm 1$ olarak etki eder.
3. Cebirler olarak $k[C_2] \cong k \times k$ olduğunu gösterin.
:::

::: exercise exr:msk-s4-complement {level=2 compute=true}
$S_4$'ün $\mathbb{Q}^4$ üzerindeki $24$ permütasyon matrisini kuran bir program yazın. $\pi(x) = x_4(1, 1, 1, 1)$, $e_1, e_2, e_3$'ün gerdiği uzay boyunca $(1, 1, 1, 1)$'in gerdiği doğru üzerine izdüşüm olsun. @alg:msk-complement ile $\pi$'nin $S_4$ üzerinden ortalamasını alın, $\bar{\pi}$'yi yazdırın ve çekirdeğinin, toplamı $0$ olan vektörlerin $V_0$ uzayı olduğunu kontrol edin.
:::

::: exercise exr:msk-lean {level=2 lean=true}
Mathlib, Maschke teoremini `MonoidAlgebra k G` grup cebiri üzerinde bir `V` modülü için ifade eder. `NeZero (Nat.card G : k)` hipotezi, $k$'de $|G| \neq 0$ olduğunu söyler. İfadeyi `MonoidAlgebra.Submodule.exists_isCompl` ile ispatlayın.

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  sorry
```
:::

::: lean exr:msk-lean
:::

::: exercise exr:msk-regular-wedderburn {level=3}
A6, @thm:artw-sum-of-squares teoreminden yola çıkarak @thm:msk-regular teoreminin ikinci bir ispatını verin. $M_n(\mathbb{C})$'nin, kendi üzerinde bir sol modül olarak, $\mathbb{C}^n$ sütun uzayının $n$ kopyasının toplamı olduğunu gösterin. $r$ çarpanın sütun uzaylarının indirgenemez olduğunu, hiçbir ikisinin denk olmadığını ve her indirgenemez temsilin bunlardan biri olduğunu gösterin.
:::

::: exercise exr:msk-maschke-hom {level=3}
Maschke teoremini, @sec:msk-averaging kısmının dilinde, A6, @exr:ssm-maschke1899 alıştırmasının yoluyla ispatlayın. $W \subseteq V$ olsun ve $q : V \to W$, $q|_W = \mathrm{id}_W$ olan bir doğrusal dönüşüm olsun.

1. $\operatorname{Hom}(V, W) \to \operatorname{End}(W)$ kısıtlamasının örten bir örgüleyen dönüşüm olduğunu gösterin.
2. $\operatorname{Hom}(V, W)$'nin ortalama alma operatörünü $q$'ya uygulayın. Sonucun, $W$ üzerinde birim dönüşüm olan bir örgüleyen dönüşüm olduğunu ve @eq:msk-average-projection eşitliğindeki $\bar{\pi}$'ye eşit olduğunu gösterin.
:::

::: exercise exr:msk-multiplicity {level=3}
$V$ ve $V'$, $\mathbb{C}$ üzerinde temsiller, $m_i$ ve $m'_i$ de indirgenemez $W_i$'nin bunlardaki katlılıkları olsun.

1. $\dim\operatorname{Hom}_G(V, V') = \sum_i m_im'_i$ olduğunu gösterin.
2. $V \cong V'$'nün ancak ve ancak bütün $i$ için $\dim\operatorname{Hom}_G(W_i, V) = \dim\operatorname{Hom}_G(W_i, V')$ ise doğru olduğunu gösterin.
3. $\dim\operatorname{End}_G(\mathbb{C}[G])$'yi dereceler cinsinden bulun.
:::

::: exercise exr:msk-quadrics {level=3}
$S_3$, derecesi $2$ olan homojen polinomların $6$ boyutlu uzayında $x_1, x_2, x_3$'ü permüte etsin. İzleri, aşikâr temsilin, işaret temsilinin ve düzlem temsilinin katlılıklarını ve her izotipik bileşenin bir tabanını bulun.
:::

::: exercise exr:msk-maschke1899 {level=4 source=maschke1899}
Maschke, teoremini, katsayıları sıfır olan bir bloğu bulunan matrisler için ifade etti. $\rho(g) = \begin{pmatrix} A(g) & B(g) \\ 0 & D(g) \end{pmatrix}$, $\mathbb{C}$ üzerinde bir matris temsili olsun.

1. $A$ ve $D$'nin temsil olduğunu ve $B(gh) = A(g)B(h) + B(g)D(h)$ olduğunu gösterin.
2. $X = \frac{1}{|G|}\sum_h B(h)D(h)^{-1}$ alın. $A(g)X - XD(g) = -B(g)$ olduğunu gösterin.
3. $P = \begin{pmatrix} I & -X \\ 0 & I \end{pmatrix}$'in her $P\rho(g)P^{-1}$'i blok köşegen yaptığını sonuçlandırın.
:::

::: exercise exr:msk-weyl-compact {level=4 source=weyl1925}
$T$, mutlak değeri $1$ olan karmaşık sayıların çember grubu ve $\rho : T \to GL_n(\mathbb{C})$ sürekli olsun. $T$ üzerinde sürekli bir $f$ için $\int f = \frac{1}{2\pi}\int_0^{2\pi} f(e^{i\theta})\,d\theta$ alın.

1. Her $w \in T$ için $\int f(zw)\,dz = \int f(z)\,dz$ olduğunu gösterin.
2. Bir iç çarpımın ortalamasını $\int$ ile alın ve $\rho$'nun tam indirgenebilir olduğunu sonuçlandırın.
3. $T$'nin her indirgenemez sürekli temsilinin derecesinin $1$ olduğunu gösterin.
4. Aynı yöntemin @exr:msk-integers alıştırmasındaki $\mathbb{Z}$ için neden işlemediğini açıklayın.
:::

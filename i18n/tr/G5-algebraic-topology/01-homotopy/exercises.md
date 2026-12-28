---
title: Alıştırmalar
source: content/G5-algebraic-topology/01-homotopy/exercises.md
source_hash: "9bb61a20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:htpy-letters-word {level=1}
@fig:htpy-letters içindeki tırnaksız büyük harflerle yazılmış TOPOLOGY sözcüğünün harflerini homotopi tiplerine göre ayırın. Sözcüğün, aynı homotopi tipine sahip ama homeomorf olmayan iki harfini bulun ve bu iki harfin homeomorf olmadığını ispatlayın.
:::

::: exercise exr:htpy-rn-contract {level=1}
$\mathbb{R}^n$'nin birim dönüşümünden bir $c$ noktasındaki sabit dönüşüme bir homotopi yazın. Bu homotopinin sürekli olduğunu ve her anda $c$'yi sabit tuttuğunu kontrol edin.
:::

::: exercise exr:htpy-retract-closed {level=1}
@prop:htpy-retract-closed önermesini ispatlayın: Hausdorff bir $X$ uzayının bir $A$ retraktı kapalıdır. ($A = \{ x : r(x) = x \}$ olduğunu ve tümleyeninin açık olduğunu gösterin.) Hausdorff olmayan bir uzayın kapalı olmayan bir retraktına örnek verin.
:::

::: exercise exr:htpy-mobius-minus-core {level=1}
$M$, @ex:htpy-mobius örneğindeki Möbius şeridi ve $C$ onun orta çemberi olsun. $M \setminus C$'nin $S^1$'in homotopi tipine sahip olduğunu gösterin. Her noktayı orta çemberden uzaklaştırarak şeridin kenarına itin.
:::

::: exercise exr:htpy-lean-contractible {level=1 lean=true}
Lean'de $\mathbb{R}^n$'nin büzülebilir olduğunu ispatlayın. Mathlib'de `EuclideanSpace ℝ (Fin n)` uzayı $\mathbb{R}^n$'dir ve `ContractibleSpace X` ifadesi $X$'in bir noktanın homotopi tipine sahip olduğunu söyler.

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  sorry
```
:::

::: lean exr:htpy-lean-contractible
:::

::: exercise exr:htpy-punctured-explicit {level=2}
$p \in \mathbb{R}^n$ ve $\rho > 0$ olsun. $\mathbb{R}^n \setminus \{ p \}$ uzayının $|x - p| = \rho$ küresi üzerine bir deformasyon retraksiyonunu formülüyle açıkça yazın ve @def:htpy-deformation-retraction tanımındaki üç koşulu kontrol edin.
:::

::: exercise exr:htpy-into-contractible {level=2}
$Y$ büzülebilir olsun. Her $f \colon X \to Y$ dönüşümünün sıfıra homotop olduğunu ve herhangi iki $X \to Y$ dönüşümünün homotop olduğunu gösterin. Büzülebilir bir uzaydan giden her dönüşüm sıfıra homotop mudur?
:::

::: exercise exr:htpy-contractible-id {level=2}
Bir $X$ uzayının, ancak ve ancak $X$ boş değilse ve $\mathrm{id}_X$ sıfıra homotop ise büzülebilir olduğunu gösterin. Sonra büzülebilir bir uzayın yol bağlantılı olduğunu gösterin.
:::

::: exercise exr:htpy-solid-torus {level=2}
$S^1 \times D^2$ dolu simidinin $S^1 \times \{ 0 \}$ çemberi üzerine bir deformasyon retraksiyonu olduğunu gösterin. Sonra $(x - 2)^2 + z^2 \le 1$, $y = 0$ diskinin $z$ ekseni etrafında döndürülmesiyle elde edilen, $\mathbb{R}^3$ içindeki dolu simidin $S^1 \times D^2$'ye homeomorf olduğunu gösterin.
:::

::: exercise exr:htpy-projective-minus-point {level=2}
$\mathbb{R}P^2$ projektif düzlemi, her $x \in S^1$ için $x$ ile $-x$ noktaları yapıştırılmış $D^2$ diskidir. $\mathbb{R}P^2$'den merkezin sınıfı çıkarılınca kalan uzayın $S^1$'in görüntüsü üzerine deformasyon retrakte olduğunu ve bu görüntünün bir çember olduğunu gösterin.
:::

::: exercise exr:htpy-cone-cylinder {level=2}
$X$'ten bir noktaya giden dönüşümün dönüşüm silindirinin $C X$ konisine, $\mathrm{id}_X$'in dönüşüm silindirinin de $X \times I$'ya homeomorf olduğunu gösterin. İki yönde de bölüm uzayının evrensel özelliğini kullanın.
:::

::: exercise exr:htpy-core-compute {level=2 compute=true}
`finitespace` Go paketinin `Core` fonksiyonunu on kompleksin yüz uzayları üzerinde kullanın. İlk beşi bir nokta, bir ayrıt, üç köşeli bir yol, üçgenin sınırı ve üçgendir. Sonraki üçü karenin sınırı, bir ayrıtı ortak iki üçgen ve bir köşesi ortak iki üçgen sınırıdır. Son ikisi, her ayrıtı ikiye bölünmüş teta çizgesi ve dörtyüzlünün sınırıdır. Her yüz uzayının ve onun çekirdeğinin nokta sayısını listeleyin. Çekirdeklerden hangileri tek noktadır ve büzülebilir olan kompleksler neden tam da bunlardır?
:::

::: exercise exr:htpy-mapping-cylinder-proof {level=3}
@thm:htpy-mapping-cylinder teoremini ispatlayın. $H$ formülünün $[x, 1] = f(x)$ yapıştırmasına uyduğunu ve @lem:htpy-quotient-product gereğince $H$'nin $M_f \times I$ üzerinde sürekli olduğunu gösterin. $H$'nin $Y$ üzerine bir deformasyon retraksiyonu olduğunu kontrol edin.
:::

::: exercise exr:htpy-disc-hep-proof {level=3}
@thm:htpy-disc-hep teoreminin ispatını tamamlayın. $r$ için verilen iki formülün $|x| = 1 - t/2$ olan yerlerde uyuştuğunu, $r$'nin $D^n \times I$'yı $D^n \times \{ 0 \} \cup S^{n-1} \times I$ kümesinin içine gönderdiğini ve $r$'nin bu kümenin noktalarını sabit bıraktığını gösterin. Ayrıca $r(x, t)$ noktasının $(0, 2)$ ve $(x, t)$ noktalarından geçen doğru üzerinde olduğunu gösterin.
:::

::: exercise exr:htpy-comb {level=3}
$P$ tarak uzayı olsun. $P$'nin, tabanının her $(x, 0)$ noktası üzerine bir deformasyon retraksiyonu olduğunu gösterin. Sonra $0 < y \le 1$ için, @prop:htpy-comb-no-retraction önermesindeki gibi, $P$'nin $(0, y)$ noktası üzerine deformasyon retraksiyonu olmadığını gösterin.
:::

::: exercise exr:htpy-triangle-boundary-core {level=3}
$X$, köşeleri $0$, $1$ ve $2$ olan üçgenin sınırının yüz uzayı olsun. Hasse diyagramını çizin. $X$'in vuruş noktası olmadığını, dolayısıyla kendi çekirdeği olduğunu ve $6$ noktalı olduğunu gösterin. $X$'in dört noktalı çembere homeomorf olmadığını gösterin ve iki uzayın homotopi tiplerinin farklı olduğu sonucunu çıkarın. Sonra minimal sonlu uzay olan ve karenin sınırının bir modeli olan $8$ noktalı bir sonlu uzay bulun.
:::

::: exercise exr:htpy-stong {level=4 source=stong1966}
Birden fazla noktası olan bağlantılı bir minimal sonlu uzayın en az dört noktası olduğunu gösterin. Sonra tam dört noktası olan bağlantılı bir minimal sonlu uzayın dört noktalı çembere homeomorf olduğunu gösterin. (Minimal bir $x$ noktasından başlayın ve $\hat{F}_x$ kümesinin minimal elemanlarına bakın.)
:::

::: exercise exr:htpy-mccord {level=4 source=mccord1966}
$S$, $a, b < c, d$ olan dört noktalı çember olsun. Onun $\{ a, c \}$, $\{ a, d \}$, $\{ b, c \}$ ve $\{ b, d \}$ zincirleri, köşeleri bu sırayla $a$, $c$, $b$ ve $d$ olan bir $Q$ karesinin ayrıtlarıdır. $\mu \colon Q \to S$ dönüşümünü bir köşede $\mu(v) = v$ ile tanımlayın ve bir ayrıtın içindeki bir $z$ noktası için $\mu(z)$ o ayrıtın küçük uç noktası olsun. $\mu$'nün sürekli olduğunu ve $S$'nin her $v$ noktası için $\mu^{-1}(U_v)$'nin büzülebilir olduğunu gösterin. McCord, bu özelliğe sahip bir dönüşümün bütün homotopi gruplarında izomorfizmalar verdiğini ve aynı yapının her sonlu $T_0$ uzayı için işe yaradığını ispatladı.
:::

---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/07-bezout-theorem/exercises.md
source_hash: "be8e8feb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:bzt-parabola-circle {level=1}
$yz = x^2$ ve $x^2 + y^2 = z^2$ koniklerinin bütün ortak noktalarını, kesişim sayılarıyla birlikte, her karakteristikte bulun.
:::

::: exercise exr:bzt-contact {level=1}
$1 \le m < n$ olsun. $i_0(y, y - x^n)$ ve $i_0(y - x^m, y - x^n)$'yi hesaplayın.
:::

::: exercise exr:bzt-quartics {level=1}
İki kuartiğin ortak bileşeni yoktur. En az ve en çok kaç farklı ortak noktaları olabilir? Tam $4$ ortak nokta olan bir örnek verin.
:::

::: exercise exr:bzt-veronese {level=1}
$V \subset \mathbb{P}^5$, $\mathbb{P}^2$'nin, derecesi $2$ olan tek terimliler altındaki görüntüsü olan Veronese yüzeyi olsun. $P_V(m) = (2m + 1)(m + 1)$ olduğunu gösterin ve $\deg V$'yi bulun.
:::

::: exercise exr:bzt-two-cusps {level=2}
$i_0(y^2 - x^3, y^3 - x^2)$'yi hesaplayın. Sonra iki projektif kübiğin öteki bütün ortak noktalarını, sayılarıyla birlikte, her karakteristikte bulun.
:::

::: exercise exr:bzt-one-double-point {level=2}
$\operatorname{char} k \ne 2$ olsun ve $F$, derecesi $d \ge 3$ olan ve tek bir $p$ tekil noktası bulunan bir eğri olsun.

1. $p$ bir düğüm ya da bir sivri noktaysa $F$'nin indirgenemez olduğunu ispatlayın.
2. Bunun $d = 2$ için ve $d = 3$ olan bir değme düğümü için yanlış olduğunu örneklerle gösterin.
:::

::: exercise exr:bzt-quartic-three {level=2}
1. İndirgenemez bir kuartiğin en çok üç tekil noktası olduğunu @prop:bzt-singular-bound olmadan gösterin. Beş noktadan geçen bir konik kullanın.
2. $\operatorname{char} k \ne 2$ olsun. $x^2y^2 + y^2z^2 + z^2x^2$'nin indirgenemez olduğunu gösterin ve tekil noktalarını bulun.
:::

::: exercise exr:bzt-tangent-conic {level=2}
1. $\operatorname{char} k \ne 2, 3$ olsun. $yz = x^2$ koniği ile $y^3 + z^3 = 2x^3$ kübiğinin, her birinin sayısı $2$ olan üç noktada kesiştiğini gösterin.
2. $F$ herhangi bir karakteristikte pürüzsüz bir kübik olsun ve $Q$ koniği $F$ ile, her birinin sayısı $2$ olan üç farklı $p_1, p_2, p_3$ noktasında kesişsin. $F$'nin $p_i$'deki teğet doğrusu $F$ ile $p_i$'de ve bir $r_i$ noktasında daha kesişir; bir büküm noktası için $r_i = p_i$'dir. $F$ ile, katlılıklarıyla sayıldığında, tam $r_1, r_2, r_3$'te kesişen bir doğru bulunduğunu ispatlayın.
:::

::: exercise exr:bzt-reducible-bound {level=2}
$F$, derecesi $d$ olan ve katlı çarpanı olmayan bir eğri ve $c$, bileşenlerinin sayısı olsun. Şunu ispatlayın:
$$ \sum_{p} \tfrac{1}{2}m_p(m_p - 1) \le \tfrac{1}{2}(d - 1)(d - 2) + c - 1 , \qquad m_p = m_p(F) . $$
Hangi eğriler için sol taraf $\frac{1}{2}d(d - 1)$'e eşittir?
:::

::: exercise exr:bzt-multiplicities {level=3}
Bu alıştırma @prop:bzt-multiplicities önermesini ispatlar. $f, g \in P = k[x, y]$'nin orijindeki katlılıkları $m, n \ge 1$, en düşük dereceli kısımları $f_m$ ve $g_n$ olsun. $M = (x, y) \subset P$ ve $I = (f, g)$ olsun.

1. Şu dizinin tam olduğunu ve son uzayın boyutunun en az $mn$ olduğunu gösterin:
$$ P/M^n \times P/M^m \xrightarrow{\ (a, b) \,\mapsto\, af + bg\ } P/M^{m + n} \longrightarrow P/(I + M^{m + n}) \longrightarrow 0 . $$
2. Birinci dönüşümün ancak ve ancak $f_m$ ve $g_n$'nin ortak çarpanı yoksa birebir olduğunu gösterin. Ortak bir teğet varsa $i_0(f, g) > mn$ olduğunu çıkarın.
3. Ortak teğet olmasın. Derecesi $t \ge m + n - 1$ olan her formun, $a, b$ formlar ya da $0$ olmak üzere, $af_m + bg_n$ olduğunu gösterin. Orijindeki $\mathcal{O}$ yerel halkası için $M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$ ve $i_0(f, g) = mn$ olduğunu çıkarın.
:::

::: exercise exr:bzt-residual {level=3}
Derecesi $n$ olan iki $F$ ve $G$ eğrisi $n^2$ farklı noktada kesişir. Bunların tam $mn$ tanesi, $1 \le m < n$ olmak üzere, derecesi $m$ olan indirgenemez bir $E$ eğrisi üzerindedir. Öteki $n(n - m)$ noktanın, derecesi $n - m$ olan bir eğri üzerinde olduğunu ispatlayın.
:::

::: exercise exr:bzt-segre {level=3}
$\Sigma_{a, b} \subset \mathbb{P}^{(a + 1)(b + 1) - 1}$, $\mathbb{P}^a \times \mathbb{P}^b$'nin görüntüsü olan Segre varyetesi olsun. Hilbert polinomunu bulun ve $\deg \Sigma_{1, n} = n + 1$ olduğunu gösterin. $\deg \Sigma_{a, b}$ nedir?
:::

::: exercise exr:bzt-flex-line {level=3}
$p$ ve $q$, herhangi bir karakteristikte, pürüzsüz bir $F$ kübiğinin iki farklı büküm noktası olsun. $p$ ve $q$'dan geçen doğrunun $F$ ile, $p$ ve $q$'dan farklı üçüncü bir noktada kesiştiğini ve bunun da bir büküm noktası olduğunu ispatlayın.
:::

::: exercise exr:bzt-dual-degree {level=3}
$\operatorname{char} k = 0$ ve $F$, derecesi $d \ge 2$ olan pürüzsüz bir eğri olsun. Dual eğrisinin derecesinin $d(d - 1)$ olduğunu ispatlayın. *İpucu:* $a \in \mathbb{P}^2$ için $a$'dan geçen teğet doğrular $F_a = a_0F_x + a_1F_y + a_2F_z$'nin sıfırlarına aittir. İki noktada teğet olan doğruları dışlamak için @exr:tspc-biduality alıştırmasını kullanın.
:::

::: exercise exr:bzt-plucker {level=4 source=brieskornknorrer1986}
$\operatorname{char} k = 0$ ve $F$, derecesi $d \ge 2$ olan indirgenemez bir eğri olsun. Tekil noktaları $\delta$ düğüm ve $\kappa$ sivri noktadır. Bunlar Plücker formülleridir.

1. Dual eğrinin derecesinin $d(d - 1) - 2\delta - 3\kappa$ olduğunu ispatlayın.
2. Bir $p$ düğümündeki her teğet doğrunun $F$ ile $p$'deki sayısının $3$ olduğunu varsayın. @cor:bzt-flexes sonucundaki gibi sayılan büküm noktalarının sayısının $3d(d - 2) - 6\delta - 8\kappa$ olduğunu ispatlayın.
3. $C$, hiçbir doğrunun değme mertebesi $4$ olmayan pürüzsüz bir kuartik olsun. $C^*$'ın tekil noktalarının, iki noktada teğet olan her doğru için tek bir düğüm ve her büküm noktasının teğet doğrusu için tek bir sivri nokta olduğunu kullanabilirsiniz. İki noktada teğet olan tam $28$ doğru bulunduğunu ispatlayın.
:::

::: exercise exr:bzt-cayley-bacharach {level=4 source=eisenbudgreenharris1996}
Dereceleri $d, e$ olan $F$ ve $G$ eğrileri, tam $de$ farklı noktadan oluşan bir $\Gamma$ kümesinde kesişsin ve $s = d + e - 3 \ge 0$ olsun.

1. $\Gamma$'nın biri dışında bütün noktalarında sıfır olan, derecesi $s$ olan her formun sonuncuda da sıfır olduğunu ispatlayın.
2. Ayrık kümelerle $\Gamma = \Gamma' \cup \Gamma''$ ve $0 \le h \le s$ olsun. İki sayının eşit olduğunu ispatlayın. Birincisi, $\Gamma'$ üzerinde sıfır olan, derecesi $h$ olan formların uzayının, $\Gamma$ üzerinde sıfır olanlar modülünde boyutudur. İkincisi, $|\Gamma''|$ eksi $\Gamma''$'nün, derecesi $s - h$ olan formlara getirdiği bağımsız koşulların sayısıdır.
3. @thm:bzt-cayley-bacharach teoremini çıkarın.
:::

::: exercise exr:bzt-compute {level=2 compute=true}
$c$, $x^3$'ün katsayısı sıfırdan farklı olan, derecesi $3$ olan bir form olmak üzere, $\mathbb{F}_{101}$ üzerinde birçok rastgele $y^2z + c(x, y)$ kübiği çifti alın. Bu eğrilerin hepsinin $[0 : 0 : 1]$'de, teğeti $y = 0$ olan bir sivri noktası vardır. Oradaki kesişim sayılarını @alg:bzt-number ile hesaplayın. Hangi değerler ortaya çıkar ve en sık olanı hangisidir? Gördüğünüzü ispatlayın.
:::

::: exercise exr:bzt-lean {level=2 lean=true}
Bir cisim üzerindeki iki polinomun resültantının ancak ve ancak derecesi pozitif olan ortak bir çarpanları varsa $0$ olduğunu Lean'de ispatlayın. Bunlardan biri $0$'dan farklı olmalıdır.

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  sorry
```
:::

## Konuşalım

- İki çemberin neden hiçbir zaman dört gerçek noktada kesişmediğini ve öteki iki noktanın nerede olduğunu bir arkadaşınıza açıklayın.
- Grubunuzla tartışın: @sec:bzt-opening kısmındaki dört düzeltmeden hangisinden ilk vazgeçerdiniz ve o zaman teorem ne derdi?
- Ana fikri kendi sözcüklerinizle öğretin: tek bir dereceli halka, bütün kesişim sayılarının toplamını nasıl bilir?
- Proje: iki rastgele kübiği ve onların ortak noktalarının sekizinden geçen üçüncü bir kübiği çizen bir program yazın. Dokuzuncu noktayı izleyin.

---
title: "Alıştırmalar"
source: content/A9-lie-algebras/09-dynkin-classification/exercises.md
source_hash: "baea1051"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıştırma başka türlü söylemedikçe $\Phi$, $E$ Öklid uzayında, tabanı $\alpha_1, \dots, \alpha_n$ ve Cartan matrisi $C$ olan bir kök sistemidir. Köşelerin numaraları @fig:dynk-opening içindekilerdir.

::: exercise exr:dynk-b3-c3 {level=1}
$B_3$ ve $C_3$'ün Cartan matrislerini @prop:rsys-classical önermesindeki tabanlardan yazın. Her birinin ötekinin devriği olduğunu kontrol edin ve bunu dual kök sistemiyle açıklayın.
:::

::: exercise exr:dynk-det-an {level=1}
$n = 1, 2, 3, 4$ için $A_n$'nin Cartan matrisinin determinantını, @prop:dynk-det içindeki indirgeme bağıntısı olmadan, satır işlemleriyle ya da açılımlarla hesaplayın. $n + 1$ ile karşılaştırın.
:::

::: exercise exr:dynk-rank-two-dim {level=1}
$\mathbb{C}$ üzerinde, rankı $2$ olan basit Lie cebirlerinin boyutlarının $8$, $10$ ve $14$ olduğunu gösterin. Rankı $2$ olan ve basit olmayan yarı basit cebirin boyutu nedir?
:::

::: exercise exr:dynk-delete {level=1}
$E_8$ diyagramının her köşesi için, köşeyi ve ayrıtlarını silin. Geriye kalan bileşenlerin tiplerini yazın.
:::

::: exercise exr:dynk-connected {level=2}
@prop:dynk-connected önermesinin birinci iddiası için, @prop:rsys-irreducible-base kullanmadan ikinci bir ispat verin.

1. Diyagram bağlantılı olsun. $\alpha_1 + \dots + \alpha_n$'nin bir kök olduğunu gösterin.
2. $\Phi$'nin indirgenemez olduğu sonucunu çıkarın.
3. Diyagram, aralarında ayrıt olmayan, boş olmayan iki parçanın birleşimi olsun. $\Phi$'nin indirgenebilir olduğunu gösterin.
:::

::: exercise exr:dynk-rules {level=2}
@lem:dynk-admissible-rules içindeki 3. ve 4. kuralı tek vektör yöntemiyle yeniden ispatlayın ve bütün bir zincir için bir kural bulun. $U$ kabul edilebilir bir küme olsun.

1. Bir döngünün köşelerinin $x$ toplamının $(x, x) \leq 0$ sağlayacağını gösterin. Bu, 3. kuralı verir.
2. $v_1, \dots, v_k$ tekli ayrıtlardan oluşan bir zincir ve $u_1, \dots, u_l$, zincirin dışında olup onunla birleştirilmiş köşeler olsun; $u_j$, $m_j$ ayrıtla birleştirilmiştir. $x = 2\sum_i v_i + \sum_j \sqrt{m_j}\,u_j$ için $(x, x)$'i hesaplayın ve $m_1 + \dots + m_l \leq 3$ olduğu sonucunu çıkarın.
3. 2\. maddenin neden 4. kuralı içerdiğini ve @thm:dynk-diagrams teoreminin ispatında 5. kuralın yerini nasıl aldığını açıklayın.
:::

::: exercise exr:dynk-highest-g2 {level=2}
$\alpha_1$ kısa olmak üzere, $G_2$'nin en yüksek kökünün $3\alpha_1 + 2\alpha_2$ olduğunu gösterin. Yalnızca Cartan matrisini ve @prop:dynk-highest önermesini kullanın. Kısa köklerin en yükseği hangisidir?
:::

::: exercise exr:dynk-so6 {level=2}
$V = \mathbb{C}^4$ olsun ve $\mathfrak{sl}_4$, $\Lambda^2V$ [[exterior-power|dış karesi]] (@def:wedge-exterior-power) üzerinde $x(v \wedge w) = xv \wedge w + v \wedge xw$ ile etki etsin.

1. $\omega \wedge \omega' = B(\omega, \omega')\,e_1 \wedge e_2 \wedge e_3 \wedge e_4$ eşitliğinin $\Lambda^2V$ üzerinde simetrik bir çift doğrusal $B$ formu tanımladığını ve $B$'nin dejenere olmadığını gösterin.
2. Her $x \in \mathfrak{sl}_4$ için $B(x\omega, \omega') + B(\omega, x\omega') = 0$ olduğunu gösterin.
3. $\mathfrak{sl}_4 \cong \mathfrak{so}_6$ sonucunu çıkarın.
:::

::: exercise exr:dynk-serre-sl3 {level=2}
$e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$, $f_2 = E_{32}$ ve $h_i = [e_i, f_i]$'nin $\mathfrak{sl}_3$ içinde $A_2$'nin Serre bağıntılarını sağladığını ve $\mathfrak{sl}_3$'ü ürettiğini gösterin.
:::

::: exercise exr:dynk-serre-so5 {level=2}
$e_1, e_2$, $\mathfrak{so}_5$'in, $B_2$'nin $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2$ basit köklerine ait kök vektörleri olsun. Aşağıdaki elemanlardan hangilerinin $0$ olduğuna köklerle ve matris kullanmadan karar verin: $[e_1, [e_1, e_2]]$, $[e_2, [e_2, e_1]]$, $[e_2, [e_2, [e_2, e_1]]]$. $[h_1, e_2]/e_2$ ve $[h_2, e_1]/e_1$ sayılarını bulun ve @ex:dynk-serre-sp4 ile karşılaştırın.
:::

::: exercise exr:dynk-diagrams {level=3}
@thm:dynk-diagrams teoremini ikinci bir yolla, @eq:dynk-arm-angle açılarını kullanmadan ispatlayın. $U$, çizgesi bağlantılı olan kabul edilebilir bir küme olsun.

1. @exr:dynk-rules alıştırmasının 2. maddesini kullanarak çizgenin en çok bir çift katlı ayrıtı olan bir zincir, üç katlı ayrıtı olan bir çift ya da bir $T_{p,q,r}$ ağacı olduğunu gösterin.
2. $T_{3,3,3}$, $T_{4,4,2}$ ve $T_{6,3,2}$ ağaçlarının her biri için, köşelerin pozitif katsayılı ve uzunluğu $0$ olan bir bileşimini bulun.
3. Aynısını, çift katlı ayrıtı üçüncü ile dördüncü köşe arasında olan beş köşeli zincir için yapın.
4. Geriye yalnızca dokuz tipin çizgelerinin kaldığı sonucunu çıkarın ve okları bulun.
:::

::: exercise exr:dynk-cartan-determines {level=3}
@thm:dynk-cartan-determines teoremini ikinci bir yolla, yansımalarla ispatlayın. $f$, $f(\alpha_i) = \alpha'_i$ olan doğrusal dönüşüm ve $s_i$ ile $s'_i$, $\alpha_i$ ile $\alpha'_i$'nün yansımaları olsun. Önce $f \circ s_i = s'_i \circ f$ olduğunu, sonra @prop:rsys-add-simple önermesinin 3. maddesiyle $f(\Phi) = \Phi'$ olduğunu, sonra da $f$'nin bütün eşleme sayılarını koruduğunu gösterin.
:::

::: exercise exr:dynk-f4 {level=3}
$\Phi_l$, @prop:dynk-exceptional-roots önermesinin 1. maddesindeki $24$ uzun vektörün, $\Phi_s$ de $24$ kısa vektörün kümesi olsun. $T$, $\mathbb{R}^4$'ün $T(x) = \tfrac12(x_1 + x_2, x_1 - x_2, x_3 + x_4, x_3 - x_4)$ olan doğrusal dönüşümü olsun.

1. $T$'nin bütün uzunlukları $1/\sqrt2$ ile çarptığını, $T(\Phi_l) = \Phi_s$ ve $2T(\Phi_s) = \Phi_l$ olduğunu gösterin.
2. $\Phi_l \cup \Phi_s$'nin bir kök sistemi olduğunu $T$ ile gösterin. Yalnızca uzun köklerin yansımalarını elle kontrol etmeniz gerekir.
3. İndirgenemez olduğunu gösterin ve tipini sayarak bulun.
:::

::: exercise exr:dynk-e8 {level=3}
$\mathbb{R}^9$ içinde $E$, koordinatlarının toplamı $0$ olan vektörlerin uzayı olsun, $h = \tfrac13(1, \dots, 1)$ olsun ve şu kümeyi alalım:
$$ \Psi = \{\varepsilon_i - \varepsilon_j : i \neq j\} \cup \{\pm(h - \varepsilon_i - \varepsilon_j - \varepsilon_k) : i < j < k\} . $$

1. $\Psi$'nin $240$ elemanı olduğunu ve bir kök sistemi olduğunu gösterin. Onu, toplama altında kapalı bir kümedeki, uzunluğu $\sqrt2$ olan bütün vektörlerin kümesi olarak betimleyin.
2. $1 \leq i \leq 7$ için $\varepsilon_i - \varepsilon_{i+1}$ ile $h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$'ün, diyagramı $E_8$ olan bir taban oluşturduğunu gösterin.
3. $\Psi$'nin, @prop:dynk-exceptional-roots önermesinin 2. maddesindeki $240$ vektörün kümesine izomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:dynk-octonions {level=4 source=baez2002}
$\mathbb{O}$, $a, b \in \mathbb{C}$ ve $u, w \in \mathbb{C}^3$ olan $(a, b, u, w)$ dörtlülerinin şu çarpımla verilen uzayı olsun:
$$ (a, b, u, w)(a', b', u', w') = (aa' + u \cdot w', \ bb' + w \cdot u', \ au' + b'u - w \times w', \ a'w + bw' + u \times u') . $$
Bunlar $\mathbb{C}$ üzerindeki oktonyonlardır. $p = (1, 0, 0, 0)$ ve $m = (0, 1, 0, 0)$ olsun; o zaman $p + m$ birim elemandır.

1. $A \in \mathfrak{sl}_3$ ve $x, y \in \mathbb{C}^3$ için şu dönüşümlerin türetme olduğunu gösterin: $D_A(a, b, u, w) = (0, 0, Au, -A^\mathsf{T}w)$, $D_x(a, b, u, w) = (-x \cdot w, x \cdot w, (a - b)x, x \times u)$ ve $D^y(a, b, u, w) = (-y \cdot u, y \cdot u, y \times w, (a - b)y)$.
2. $\mathbb{O}$'nun her türetmesinin bir $D_A + D_x + D^y$ toplamı olduğunu gösterin. Demek ki $\operatorname{Der}(\mathbb{O})$'nun boyutu $14$'tür.
3. $\operatorname{Der}(\mathbb{O})$'nun basit ve $G_2$ tipinde olduğunu gösterin.
:::

::: exercise exr:dynk-gabriel {level=4 source=gabriel1972}
$f \colon V_1 \to V_2$ ve $g \colon V_2 \to V_3$, $1 \to 2 \to 3$ sadağının bir $k$ cismi üzerinde, uzayları sonlu boyutlu olan bir temsili olsun.

1. Bunun, @ex:dynk-quiver-a3 örneğindeki altı temsilin kopyalarının bir direkt toplamı olduğunu gösterin.
2. Bu altı temsilin ayrışmaz olduğunu ve boyut vektörlerinin $A_3$'ün pozitif kökleri olduğunu gösterin.
3. Aynısını $1 \to 2 \leftarrow 3$ sadağı için yapın.
:::

::: exercise exr:dynk-compute {level=2 compute=true}
Rankı en çok $4$ olan, köşegen dışındaki elemanları $0$, $-1$, $-2$ ya da $-3$ olan, sonlu tipteki bütün bağlantılı matrisleri listeleyen bir program yazın (@alg:dynk-posdef). Bunların $1$, $5$, $15$ ve $88$ tane, yeniden sıralanış farkıyla ise $1$, $3$, $3$ ve $5$ tane olduğunu kontrol edin. Her tip için matrislerinin sayısını, $n!$'in diyagramın simetrilerinin sayısına bölümüyle karşılaştırın.
:::

::: exercise exr:dynk-lean {level=2 lean=true}
Mathlib'de `RootPairing.EmbeddedG2` sınıfı, kristalografik ve indirgenmiş bir kök eşlemesinin, eşleme sayısı $-3$ olan iki kök içerdiğini söyler. Bu özelliği olan indirgenemez bir kök eşlemesinin on iki kökü olduğunu Lean'de ispatlayın. `RootPairing.EmbeddedG2.card_index_eq_twelve` kullanın.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 := by
  sorry
```
:::

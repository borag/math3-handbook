---
title: Değişmez çarpanlar ve benzerlik
source: content/A2-advanced-linear-algebra/07-rational-form/04-rcf-invariant-factors.md
source_hash: "977338d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Smith biçimini, bir $A$ kare matrisinin $xI - A$ karakteristik matrisine uygulayın. Bu matrisin determinantı $\chi_A$'dır ve $0$ değildir, bu yüzden Smith biçiminin köşegeninde sıfır yoktur.

::: definition def:rcf-invariant-factors (Değişmez çarpanlar)
$A$, $F$ üzerinde $n \times n$ bir matris olsun ve $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$, $xI - A$ matrisinin Smith biçimi olsun; burada $\deg d_i \geq 1$. $d_1 \mid d_2 \mid \dots \mid d_s$ polinomlarına $A$'nın **değişmez çarpanlar**ı (invariant factors) denir. Bir $T$ operatörünün değişmez çarpanları, operatörün herhangi bir tabandaki matrisinin değişmez çarpanlarıdır.
:::

::: lean def:rcf-invariant-factors
:::

Son cümle için bir sonraki önermeye ihtiyaç var: taban değişimi değişmez çarpanları değiştirmez. $P(xI - A)Q$ içindeki $\det P$ ve $\det Q$ sıfırdan farklı sabitler olduğundan ve $d_i$ polinomları monik olduğundan şunları elde ederiz:
$$ d_1 d_2 \cdots d_s = \det(xI - A) = \chi_A, \qquad \deg d_1 + \dots + \deg d_s = n . $$ {#eq:rcf-product}

::: proposition prop:rcf-similar-same (Benzer matrislerin değişmez çarpanları aynıdır)
$S$, $F$ üzerinde tersinir olmak üzere $B = SAS^{-1}$ ise $xI - B \approx xI - A$ olur. Yani $A$ ile $B$'nin değişmez çarpanları aynıdır.
:::

::: proof
$xI - B = S(xI - A)S^{-1}$. A1'deki @thm:invertible-elementary gereğince $F$ üzerinde tersinir olan $S$ matrisi, $F$ üzerindeki elemanter matrislerin çarpımıdır; $S^{-1}$ de öyledir. Bunlar $F[x]$ üzerinde de elemanter matrislerdir. Böylece $xI - B$, $xI - A$ matrisinden elemanter işlemlerle elde edilir ve @thm:rcf-smith-form içindeki teklik aynı Smith biçimini verir.
:::

::: lean prop:rcf-similar-same
:::

Bunun karşıtı, bir sonraki kısmın ana teoremidir. Ondan önce, teoremin kullandığı blokların değişmez çarpanlarını bulalım.

::: lemma lem:rcf-companion-smith (Bir eşlik matrisinin Smith biçimi) {lean="none: Mathlib has no companion matrix of a polynomial"}
$d$ dereceli monik bir $p$ için $xI - C(p) \approx \operatorname{diag}(1, \dots, 1, p)$ olur. Yani $C(p)$'nin tek bir değişmez çarpanı vardır: $p$.
:::

::: proof
$xI - C(p)$ matrisinin $1$. satırını ve $d$. sütununu silin. Geriye kalan matrisin köşegeninde $-1$ vardır ve altında sıfırlar vardır, bu yüzden bu $(d - 1) \times (d - 1)$ minör $(-1)^{d-1}$'dir. Böylece $D_{d-1} = 1$ olur ve her $j < d$ için $D_j = 1$ çıkar. Gerçekten de $D_j$, $D_{j+1}$'i böler, çünkü $j + 1$ boyutlu bir minör bir satır boyunca açıldığında $j$ boyutlu minörlerin bir bileşimidir. @thm:rcf-cyclic-companion gereğince $D_d = \det(xI - C(p)) = p$. @thm:rcf-smith-form, $d_1 = \dots = d_{d-1} = 1$ ve $d_d = p$ verir.
:::

Bir blok köşegen matrisin karakteristik matrisi de blok köşegendir ve bir blok üzerindeki işlemler diğerlerine dokunmaz. Bir sonraki önerme bunu kullanır.

::: proposition prop:rcf-block-companion (Bir blok eşlik matrisinin değişmez çarpanları) {lean="none: Mathlib has no companion matrix of a polynomial"}
$d_1 \mid d_2 \mid \dots \mid d_s$ en az $1$ dereceli monik polinomlarsa, $C(d_1) \oplus \dots \oplus C(d_s)$ matrisinin değişmez çarpanları $d_1, \dots, d_s$'dir.
:::

::: proof
$xI - (C(d_1) \oplus \dots \oplus C(d_s))$ matrisinin her bloğunu @lem:rcf-companion-smith ile indirgeyin. Sonuç, elemanları $d_1, \dots, d_s$ ve birler olan bir köşegen matristir. Birleri öne taşımak için satırların ve aynı numaralı sütunların yerini değiştirin. $d_1 \mid \dots \mid d_s$ olduğundan $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ matrisi Smith biçimindedir.
:::

Bölünebilirlik önemlidir. $p = x$ ve $q = x + 1$ için $C(x) \oplus C(x + 1) = \operatorname{diag}(0, -1)$ matrisinin karakteristik matrisi $\operatorname{diag}(x, x + 1)$'dir. Bunun Smith biçimi, @chk:rcf-smith gereğince $\operatorname{diag}(1, x(x + 1))$'dir, $\operatorname{diag}(x, x + 1)$ değil. Yani tek değişmez çarpanı $x^2 + x$'tir ve matris $C(x^2 + x)$'e benzerdir.

::: example ex:rcf-invariant-jordan (Bir Smith biçiminden değişmez çarpanlar)
@ex:rcf-smith-jordan gereğince $J = J_2(2) \oplus J_1(2)$ matrisinin değişmez çarpanları $x - 2$ ve $(x - 2)^2$'dir. @eq:rcf-product eşitliğinin söylediği gibi, çarpımları $(x - 2)^3 = \chi_J$'dir. Sonuncusu $m_J = (x - 2)^2$'dir. @fig:rcf-divisibility-ladder içindeki resim daha büyük bir matrisin değişmez çarpanlarını çizer.
:::

::: figure fig:rcf-divisibility-ladder {fig=a2-rcf-divisibility-ladder width=0.85}
$\mathbb{Q}$ üzerinde $8 \times 8$ bir matrisin $d_1 = x - 1$, $d_2 = (x - 1)(x^2 + 1)$ ve $d_3 = (x - 1)^2 (x^2 + 1)$ değişmez çarpanları. Merdivende yukarı doğru her adım bir polinomla çarpmadır, bu yüzden her $d_i$ bir sonrakini böler. En üstteki $m_A$'dır ve üçünün çarpımı $\chi_A$'dır.
:::

Değişmez çarpanlar $m_A$ ve $\chi_A$'yı hemen verir. Sonuncusu $m_A$'dır: bu, bir sonraki kısımdaki rasyonel kanonik biçimden çıkar (@thm:rcf-rational-form). Çarpım ise @eq:rcf-product gereğince $\chi_A$'dır. Bu iki polinomdan daha fazlasını verirler: bölümün başındaki $A$ ve $B$ matrislerinin $\chi$'leri aynıdır ve $x^2 + 1, x^2 + 1$ ile $(x^2 + 1)^2$ değişmez çarpanları onları birbirinden ayırır.

::: check chk:rcf-invariant-factors
$7 \times 7$ bir $A$ matrisinin üç değişmez çarpanı var. İlk ikisi $x - 3$ ve $(x - 3)(x^2 + 1)$, ayrıca $\chi_A = (x - 3)^3 (x^2 + 1)^2$. Üçüncüsünü ve $m_A$'yı bulun.
:::

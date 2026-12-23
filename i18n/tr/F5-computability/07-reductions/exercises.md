---
title: Alıştırmalar
source: content/F5-computability/07-reductions/exercises.md
source_hash: "1e6b9e4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rice-index-sets {level=1}
Şu kümelerden hangileri indis kümesidir: $\{ e : \varphi_e(3) = 5 \}$, $\{ e : P_e \text{ programının } 10 \text{ komutu vardır} \}$, $\{ e : W_e \text{ sonludur} \}$? Bunlardan hangileri karar verilebilir kümedir?
:::

::: exercise exr:rice-pcp-small {level=1}
$\frac{1}{111}, \frac{10111}{10}, \frac{10}{0}$ için bir eşleşme bulun. $\frac{ab}{aba}, \frac{ba}{b}$ için eşleşme olmadığını gösterin.
:::

::: exercise exr:rice-decidable-reduces {level=1}
$A$ karar verilebilir olsun ve $\emptyset \ne B \ne \mathbb{N}$ olsun. $A \le_m B$ olduğunu gösterin. Buradan $A \le_m K$ sonucunu çıkarın.
:::

::: exercise exr:rice-one-matrix {level=2}
Tek bir $3 \times 3$ $A$ matrisinin ölümlülüğünün karar verilebilir olduğunu gösterin: ancak ve ancak $A^3 = 0$ ise bir $k$ için $A^k = 0$ olur.
:::

::: exercise exr:rice-constant {level=2}
$\{ e : \varphi_e \text{ tam ve sabittir} \}$ kümesinin karar verilebilir olmadığını iki kez ispatlayın: bir kez @sec:rice-programs içindeki $g$ fonksiyonuyla, bir kez de @thm:rice-rice ile.
:::

::: exercise exr:rice-pcp-bound {level=2}
Şu özelliğe sahip tam bir hesaplanabilir $b$ olmadığını gösterin: eşleşmesi olan ve $n$ harfle yazılmış her Post eşleme problemi örneğinin, en çok $b(n)$ domino içeren bir eşleşmesi vardır.
:::

::: exercise exr:rice-semi-thue {level=2}
Bir yarı Thue sistemi için “$x \Rightarrow^* y$ mi?” sorusunun karar verilebilir olmadığını Post'un argümanını kullanmadan gösterin.
:::

::: exercise exr:rice-satisfiable {level=2}
Birinci mertebeden bir cümlenin modeli olup olmadığına karar veren bir program bulunmadığını ve modeli olan cümleleri listeleyen bir program bulunmadığını gösterin. @thm:rice-church ve @prop:henk-listable sonuçlarını kullanın.
:::

::: exercise exr:rice-k-complete {level=3}
Bir $a$ için $A = W_a$ olsun. $A \le_1 K$ olduğunu gösterin. @prop:rice-k-k0 içindeki gibi s-m-n teoremini kullanın.
:::

::: exercise exr:rice-rice1953 {level=4 source=rice1953}
Rice, teoremini $\mathcal{C}$ küme sınıfları için şöyle ifade etti: $\{ e : W_e \in \mathcal{C} \}$ kümesi karar verilebilirse $\emptyset$ ya da $\mathbb{N}$'dir. Bunu @thm:rice-rice sonucundan çıkarın. Sonra ispatın $K \le_1 \mathbb{N} \setminus \{ e : W_e \in \mathcal{C} \}$ verdiği bir $\mathcal{C}$ sınıfı gösterin.
:::

::: exercise exr:rice-post1946 {level=4 source=post1946}
Post, teoremini iki harf üzerindeki dominolar için ispatladı. Bunu @thm:rice-pcp sonucundan çıkarın: $c_1, \dots, c_m$ harflerini $0 1^i$ kelimeleri olarak kodlayın ve kodlanmış örneğin ancak ve ancak eski örneğin bir eşleşmesi varsa bir eşleşmesi olduğunu gösterin.
:::

::: exercise exr:rice-compute {level=2 compute=true}
`examples/F5/reduce` paketini kullanın.

1. `Search` fonksiyonunu @fig:rice-pcp içindeki örnekte ve onun ilk üç dominosunda $30$ sınırıyla çalıştırın.
2. İki durumlu meşgul kunduz için boş şerit üzerinde `FromTM` ile örneği kurun. $18$ domino olduğunu ve ilk domino sabitlendiğinde `Search` fonksiyonunun $35$ dominoluk bir eşleşme bulduğunu kontrol edin. Eşleşmenin kelimesini $\#$ harflerinde kesin ve blokları çalışmanın izi ile karşılaştırın.
3. `ToPCP` uygulayın ve yeniden arayın. Eşleşmede kaç domino ve kaç harf var?
4. `Derive` fonksiyonunu `ThueFromTM` üzerinde $[A]$ kelimesinden çalıştırın ve adımları sayın.
:::

::: exercise exr:rice-lean {level=2 lean=true}
“Kod, $0$ girdisinde $0$ döndürür” özelliğinin hesaplanabilir olmadığını Lean'de ispatlayın: `¬ComputablePred fun c : Nat.Partrec.Code => (0 : ℕ) ∈ c.eval 0`. `Code.zero` ve `Code.succ` kodlarıyla `ComputablePred.rice₂` kullanın.
:::

::: lean exr:rice-lean
:::

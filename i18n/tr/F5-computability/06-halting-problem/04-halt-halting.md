---
title: Durma problemi
source: content/F5-computability/06-halting-problem/04-halt-halting.md
source_hash: "26a1155d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Evrensel program $P_e$ programını $x$ girdisi üzerinde çalıştırır ve bekler. Çalışma durursa, bunu sonlu sayıda adımdan sonra öğrenir. Çalışma sonsuza kadar sürerse, beklemek hiçbir şey söylemez. **Durma problemi** (halting problem) daha fazlasını ister: $e$ ve $x$ verildiğinde her zaman cevap veren bir algoritma. $P_e$ programı $x$ üzerinde duruyorsa “evet”, durmuyorsa “hayır” demelidir. Bu kısımda böyle bir algoritmanın olmadığını ispatlayacağız.

::: definition def:halt-halting-set (Durma kümeleri)
$K = \{ e \in \mathbb{N} : \varphi_e(e) \downarrow \}$ kümesine **durma kümesi** (halting set) denir. Bu, kendi numarası üzerinde duran programların kümesidir. İkililer için durma kümesi şudur:
$$ K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}. $$
:::

::: lean def:halt-halting-set
:::

$K_0$, yukarıda ifade edilen durma problemidir ve bir sayı kümesi olarak kodlanmıştır. $K$ ise onun köşegenidir: girdi, programın kendi numarasıdır. @sec:halt-indices içindeki örneklerden $2 \in K$ ve $56 \in K$ olduğunu, $22 \notin K$ ve $3566 \notin K$ olduğunu biliyoruz.

::: theorem thm:halt-halting (Durma probleminin çözülemezliği)
$K$ kümesine karar verilemez.
:::

::: proof
$K$ kümesine karar verilebildiğini varsayalım. O zaman gösterge fonksiyonu $\chi_K$ hesaplanabilirdir (@def:rgm-decidable). $D$, $e$ girdisi üzerinde $\chi_K(e)$ değerini hesaplayan ve sonra şunu yapan program olsun:

- $\chi_K(e) = 1$ ise, hiç durmayan Loop programını çalıştırır;
- $\chi_K(e) = 0$ ise, $0$ çıktısıyla durur.

$D$ bir programdır, dolayısıyla bir $d$ için $D = P_d$ olur. $P_d$, $e$ üzerinde ancak ve ancak $e \notin K$ ise durur. $e = d$ alalım: $P_d$, $d$ üzerinde ancak ve ancak $d \notin K$ ise, yani $P_d$ programı $d$ üzerinde durmuyorsa durur. Bu bir çelişkidir, dolayısıyla $K$ kümesine karar verilemez.
:::

::: lean thm:halt-halting
:::

@fig:halt-diagonal içindeki resim $D$ programını ve onun kendi numarası üzerindeki çalışmasını gösterir. İspat, @thm:rgm-uncomputable-exists içindeki köşegen yönteminin @fig:halt-opening içindeki tablo üzerinde uygulanmasıdır. $D$, tablonun köşegenini kendi satırına çevirir ve her hücreyi değiştirir, bu yüzden satırı tabloda yoktur. Yeni olan şudur: $K$ kümesine karar verilebilseydi, $D$ bir program olurdu. Bu yüzden çelişki $D$ programına değil, karar vericiye düşer.

::: figure fig:halt-diagonal {fig=f5-halt-diagonal width=1.0}
İspattaki $D$ programı. Varsayılan karar vericiye $P_e$ programının $e$ üzerinde durup durmadığını sorar ve tersini yapar: “evet” cevabında döngüye girer, “hayır” cevabında durur. Kendi numarası $d$ verildiğinde, karar vericinin her iki cevabı da yanlıştır.
:::

::: proposition prop:halt-pairs (İkililer için durma problemi)
$K_0$ kümesine karar verilemez. Yani $P_e$ programının $x$ üzerinde durup durmadığına bütün $e$ ve $x$ değerleri için karar veren bir program yoktur.
:::

::: proof
Ancak ve ancak $\pi(e, e) \in K_0$ ise $e \in K$ olur. $\chi_{K_0}$ hesaplanabilir olsaydı, @thm:rgm-pairing-computable ve bileşke gereğince $\chi_K(e) = \chi_{K_0}(\pi(e, e))$ de hesaplanabilir olurdu. Bu, @thm:halt-halting ile çelişir.
:::

::: lean prop:halt-pairs
:::

Bu, cildin ilk indirgemesidir: hesaplanabilir bir dönüşüm, $K$ hakkındaki bir soruyu $K_0$ hakkındaki bir soruya çevirir. Bölüm 7 bunu indirgemeler teorisine dönüştürür.

@thm:turm-equivalence ve Church-Turing tezi gereğince, bir Turing makinesinin verilen bir şerit üzerinde durup durmadığına karar veren hiçbir algoritma yoktur. Sabit bir $e$ için $W_e$ kümesi pekâlâ karar verilebilir olabilir. Örneğin $P_e$ programında geriye atlama yoksa böyledir. Teorem, bütün $e$ değerleri için çalışan bir yöntemi dışarıda bırakır, oysa her bir çalışma ya durur ya durmaz.

Mathlib, kodlar ve sabit $n$ girdisi için olan biçimi ispatlar: `ComputablePred.halting_problem n`, “$c$ kodu $n$ üzerinde durur” yükleminin hesaplanabilir olmadığını söyler.

::: check chk:halt-halting
1. $0 \in K$ mıdır? $22 \in K$ midir? $\pi(56, 0) \in K_0$ mıdır?
2. @thm:halt-halting ispatında, $D$ her iki durumda da $1 - \chi_K(e)$ çıktısıyla dursaydı ne ters giderdi?
3. $K_0$ kümesine karar verilebiliyorsa $\{ e : P_e \text{ programı } 0 \text{ üzerinde durur} \}$ kümesine de karar verilebildiğini gösterin.
:::

---
title: "Ayrık gerçekleşme"
source: content/D4-probabilistic-method/08-correlation-inequalities/06-corr-bk.md
source_hash: "907dd23f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki artan olayın birlikte gerçekleşmesi, en az ayrı ayrı olasılıklarının çarpımı kadar olasıdır. Bunun yerine, ayrık nokta kümeleri üzerinde gerçekleşmelerini isteyin. O zaman olasılık çarpımın altına iner.

## İki olayın ayrık gerçekleşmesi

::: definition def:corr-disjoint-occurrence (Ayrık gerçekleşme)
$n \ge 0$ olsun ve $\mathcal{A}, \mathcal{B}$, $[n]$'nin alt kümelerinden oluşan aileler olsun. $T \cap K = S \cap K$ olan her $T$, $\mathcal{A}$'da ve $T \cap L = S \cap L$ olan her $T$, $\mathcal{B}$'de olacak biçimde ayrık $K, L \subseteq [n]$ kümeleri varsa bir $S \subseteq [n]$ kümesi $\mathcal{A} \square \mathcal{B}$'dedir. $\mathcal{A} \square \mathcal{B}$ ailesi, $\mathcal{A}$ ile $\mathcal{B}$'nin *ayrık gerçekleşmesidir*.
:::

::: lean def:corr-disjoint-occurrence
:::

$K$'nin noktaları, öteki noktalar ne yaparsa yapsın $S$'nin $\mathcal{A}$'da olduğuna, $L$'nin noktaları da $\mathcal{B}$'de olduğuna sertifika olur. Her zaman $\mathcal{A} \square \mathcal{B} \subseteq \mathcal{A} \cap \mathcal{B}$'dir; $T = S$ alın. $\mathcal{A} = \mathcal{P}([n])$ ise $K = \emptyset$ işe yarar ve $\mathcal{A} \square \mathcal{B} = \mathcal{B}$ olur.

Yukarı kümeler için $S \in \mathcal{A} \square \mathcal{B}$ ancak ve ancak $S$, ayrık $K \in \mathcal{A}$ ve $L \in \mathcal{B}$ kümelerini içeriyorsa sağlanır. Gerçekten, $K$, $\mathcal{A}$ için sertifika ise $T = S \cap K$, $S \cap K \in \mathcal{A}$ olduğunu gösterir. Tersine, $K \subseteq S$ $\mathcal{A}$'daysa $T \cap K = K$ olan her $T$, $K$'yi içerir ve $\mathcal{A}$'dadır. Paket bu biçimi kullanır ve $S$'nin $K$ ile $S \setminus K$'ye her ayrılışını test eder.

::: example ex:corr-box-sizes (Dört noktadan iki çift)
$n = 4$ ve $\mathcal{A}$, en az $2$ elemanı olan kümelerin yukarı kümesi olsun. Bir küme, büyüklüğü $2$ olan iki ayrık kümeyi içerdiğinde $\mathcal{A} \square \mathcal{A}$'dadır, dolayısıyla $\mathcal{A} \square \mathcal{A} = \{[4]\}$. Düzgün ölçü altında $\mu(\mathcal{A}) = 11/16$ ve $\mu(\mathcal{A} \square \mathcal{A}) = 1/16 \le (11/16)^2$'dir, buna karşılık $\mu(\mathcal{A} \cap \mathcal{A}) = 11/16$'dır.
:::

## Van den Berg ve Kesten eşitsizliği

::: theorem thm:corr-bk (Van den Berg ve Kesten eşitsizliği) {lean="none: the van den Berg-Kesten inequality is not in Mathlib; the proof is long"}
$n \ge 0$, her $p_i$, $[0, 1]$'de olmak üzere $p = (p_1, \dots, p_n)$ olsun ve $\mathcal{A}, \mathcal{B}$, $[n]$'nin alt kümelerinden oluşan yukarı kümeler olsun. O zaman
$$ \mu_p(\mathcal{A} \square \mathcal{B}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) . $$ {#eq:corr-bk}
:::

J. van den Berg ve H. Kesten teoremi 1985'te ispatladı [@vandenbergkesten1985]. Burada ispatlamıyoruz. Paketin testi @eq:corr-bk eşitsizliğini, $n \le 7$ için, rastgele çarpım ölçüleriyle $300$ rastgele yukarı küme çiftinde kontrol eder.

İki yazar, @eq:corr-bk eşitsizliğinin yalnızca yukarı kümeler için değil, bütün aileler için geçerli olup olmadığını sordu. D. Reimer bunu 2000'de ispatladı [@reimer2000], dolayısıyla eşitsizlik bir çarpım ölçüsünün herhangi iki olayı için geçerlidir. Bu kitap onun ispatını vermez. Bir yukarı küme ve bir aşağı küme için $\mathcal{A} \square \mathcal{B} = \mathcal{A} \cap \mathcal{B}$'dir (@chk:corr-bk), dolayısıyla Reimer'ın teoremi, @prop:corr-decreasing önermesini aileler için içerir.

## Bir kutunun geçilmesi

P3, $L \times L$ noktalık bir ızgaranın her ayrıtını $p$ olasılıkla açtı ve açık bir yolun sol kenardan sağ kenara geçip geçmediğini sordu (@ex:indep-percolation). Tohum $8$ ve $400$ örnekle, $p = 1/2$ ve $L = 10$ için geçiş oranını $0.527$ buldu.

$H$, açık bir geçiş bulunması olayı olsun. Bu olay, açık ayrıtların kümesine göre artandır ve $H \square H$, ortak ayrıtı olmayan iki geçiş bulunması olayıdır. @thm:corr-bk gereğince, ayrıt ayrık iki açık geçiş en çok $\mathbb{P}(H)^2$ olasılıkla vardır. @fig:corr-bk için bir program, ayrıt ayrık açık geçişlerin en büyük sayısını, her açık ayrıtta kapasitesi $1$ olan artırıcı yollarla, bir en büyük akış olarak bulur.

::: figure fig:corr-bk {fig=d4-corr-bk width=1}
$p = 1/2$ ile $10 \times 10$ noktalık ızgarada ayrıt perkolasyonunun bir örneği (tohum 13); açık ayrıtlar gridir. Sol kenardan sağ kenara iki açık geçişin, iki ayrı renkte, ortak ayrıtı yoktur. $1000$ örneğin (tohum 5) $541$'inde açık bir geçiş, $111$'inde ayrıt ayrık iki açık geçiş vardır ve @thm:corr-bk teoreminin dediği gibi $0.111 \le 0.541^2 \approx 0.293$'tür.
:::

$0.541$ kestirimi, P3'ün $0.527$ kestirimiyle örnekleme hatası içinde uyuşur; standart hatalar yaklaşık $0.016$ ve $0.025$'tir. $0.293$ sınırı $0.111$'den uzaktır. Kutuların geçilmesi, H. Kesten'in 1980'de verdiği, $\mathbb{Z}^2$ üzerindeki ayrıt perkolasyonunun kritik olasılığının $1/2$ olduğu ispatının ana aracıdır [@kesten1980].

::: check chk:corr-bk
1. $\mathcal{A}$ bir yukarı küme ve $\mathcal{D}$ bir aşağı küme olsun. $\mathcal{A} \square \mathcal{D} = \mathcal{A} \cap \mathcal{D}$ olduğunu gösterin. İpucu: $S \in \mathcal{A} \cap \mathcal{D}$ için $K = S$ ve $L = [n] \setminus S$ alın.
2. $n = 3$, $\mathcal{A} = \{S : 1 \in S\}$ ve $\mathcal{B} = \{S : 2 \in S\}$ olsun. $\mathcal{A} \square \mathcal{B}$'yi bulun ve $\mu_p(\mathcal{A} \square \mathcal{B})$'yi $\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$ ile karşılaştırın.
3. Hangi $\mathcal{A}$ yukarı kümeleri için $\mathcal{A} \square \mathcal{A} = \mathcal{A}$'dır?
:::

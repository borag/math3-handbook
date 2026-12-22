---
title: "Rastgele sıralar"
source: content/D4-probabilistic-method/01-first-moment/04-fmm-set-pairs.md
source_hash: "64af9722"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele nesnenin bir boyama olması gerekmez. Sonlu bir kümenin düzgün dağılımlı rastgele bir sırasının, yani rastgele bir [[permutation|permütasyonun]], basit bir özelliği vardır: sabit bir alt küme üzerinde verdiği sıra da düzgün dağılımlıdır. Bu kısım bunu iki kez kullanır: küme ikilileri üzerine bir teorem için ve bir çizgedeki bir [[independent-set|bağımsız küme]] için.

## Küme ikilileri

Sonlu kümelerden oluşan $(A_1, B_1), \dots, (A_h, B_h)$ ikililerini alalım; her $i$ için $A_i \cap B_i = \emptyset$ ve bütün $i \ne j$ için $A_i \cap B_j \ne \emptyset$ olsun. Her $i$ için $|A_i| = a$ ve $|B_i| = b$ ise en çok kaç ikili olabilir? $\{1, \dots, a + b\}$ kümesinin $a$ elemanlı herhangi bir $A$ alt kümesini ve onun tümleyeni $B$'yi alın. Bu $\binom{a+b}{a}$ ikili koşulu sağlar, çünkü $A_i \cap B_j = \emptyset$ demek $A_i \subseteq A_j$ demektir ve bu, aynı büyüklükteki kümeler için $i = j$ anlamına gelir. Bollobás hiçbir ailenin daha iyisini yapamadığını ispatladı [@bollobas1965].

::: theorem thm:fmm-set-pairs (Bollobás) {lean="none: the random-permutation proof is long, and Mathlib does not have the theorem"}
$(A_1, B_1), \dots, (A_h, B_h)$, her $i$ için $|A_i| = a$ ve $|B_i| = b$ olan sonlu küme ikilileri olsun. $A_i \cap B_j = \emptyset$ ancak ve ancak $i = j$ ise sağlanıyorsa,
$$
h \le \binom{a + b}{a}.
$$
:::

::: proof
$V$, bütün $A_i$ ve $B_i$ kümelerinin birleşimi olsun ve $V$'nin düzgün dağılımlı rastgele bir sırasını seçin. $E_i$, bu sırada $A_i$'nin her elemanının $B_i$'nin her elemanından önce gelmesi olayı olsun.

Sıra, $A_i \cup B_i$'nin $a + b$ elemanı üzerinde düzgün dağılımlı bir sıra verir; $A_i \cap B_i = \emptyset$ olduğundan bu elemanlar birbirinden farklıdır. Bu elemanların $(a + b)!$ sırasından $a! \, b!$ tanesi $A_i$'yi öne koyar. Demek ki
$$
\mathbb{P}(E_i) = \frac{a! \, b!}{(a + b)!} = \binom{a + b}{a}^{-1}.
$$
Şimdi, $E_i$ olayları ayrıktır. $i \ne j$ olsun ve $x \in A_i \cap B_j$ ile $y \in A_j \cap B_i$ seçin. $E_i$ gerçekleşirse $x \in A_i$, $y \in B_i$'den önce gelir. $E_j$ gerçekleşirse $y \in A_j$, $x \in B_j$'den önce gelir. İkisi birden gerçekleşemez.

$X$, gerçekleşen $E_i$ olaylarının sayısı olsun. O zaman her sonuçta $X \le 1$'dir, dolayısıyla $\mathbb{E} X \le 1$. @eq:fmm-mean-count gereğince
$$
\frac{h}{\binom{a+b}{a}} = \sum_{i=1}^{h} \mathbb{P}(E_i) = \mathbb{E} X \le 1.
$$
:::

Burada yöntem öbür yönde işler. Sayının her yerde en çok 1 olduğunu biliriz ve beklenen değer bu kez olayların sayısını sınırlar. @fig:fmm-set-pairs, $a = 2$ ve $b = 1$ olan keskin örneği gösteriyor.

::: figure fig:fmm-set-pairs {fig=d4-fmm-set-pairs width=0.9}
$i = 1, 2, 3$ için $A_i = \{1, 2, 3\} \setminus \{i\}$ ve $B_i = \{i\}$ ikilileri ve $\{1, 2, 3\}$'ün altı sırası. Her sırada, $A_i$'nin tamamının $B_i$'nin tamamından önce gelmesi olayı $E_i$, tek bir $i$ için, yani son eleman için gerçekleşir. Her $E_i$ 6 sıranın 2'sinde gerçekleşir, dolayısıyla $\mathbb{P}(E_i) = 1/3 = \binom{3}{2}^{-1}$.
:::

İspat, bütün $A_i$'lerin aynı büyüklükte olduğunu hiç kullanmadı. $|A_i| = a_i$ ve $|B_i| = b_i$ ise aynı argüman şunu verir:
$$
\sum_{i=1}^{h} \binom{a_i + b_i}{a_i}^{-1} \le 1.
$$ {#eq:fmm-lym}
D7 bundan küme aileleri için sonuçlar çıkarır; LYM eşitsizliği ve Sperner teoremi bunların arasındadır.

## Rastgele bir sırayla bağımsız kümeler

Caro ve Wei'nin sınırı (@thm:tur-caro-wei) bir $G$ çizgesinin en az
$$
\sum_{v \in V(G)} \frac{1}{\deg v + 1}
$$
köşeli bir bağımsız kümesi olduğunu söyler; bu toplam [[caro-wei-bound|Caro-Wei sınırıdır]]. Bu sınırın, köşelerin rastgele bir sırasıyla yapılan bir ispatı vardır.

$V(G)$'nin düzgün dağılımlı rastgele bir sırasını seçin ve $I$, bütün komşularından önce gelen köşelerin kümesi olsun. Komşu iki köşenin ikisi birden ötekinden önce gelemez, bu yüzden $I$ bağımsızdır. Bir $v$ köşesi, kapalı komşuluğunun $\deg v + 1$ köşesi arasında ilk sırada geldiğinde $I$'dadır. Bu köşeler üzerindeki sıra düzgün dağılımlıdır, dolayısıyla $\mathbb{P}(v \in I) = 1/(\deg v + 1)$. @eq:fmm-mean-count gereğince
$$
\mathbb{E}|I| = \sum_{v} \frac{1}{\deg v + 1},
$$
olur ve @prop:dp-first-moment gereğince en az bu büyüklükte bir bağımsız küme veren bir sıra vardır.

::: check chk:fmm-set-pairs
1. $\{1, \dots, 6\}$'nın rastgele bir sırasında $1$ ve $2$'nin ikisinin de $3$, $4$ ve $5$'ten önce gelmesi olasılığı kaçtır?
2. @thm:fmm-set-pairs teoreminin koşulunu @fig:fmm-set-pairs içindeki üç ikili için kontrol edin.
3. $C_5$ döngüsü için Caro-Wei sınırı kaçtır ve $\alpha(C_5)$ kaçtır?
:::

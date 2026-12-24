---
title: Dışbükey uzaklık
source: content/P8-high-dimensional-probability/04-convex-distance/02-tcd-distance.md
source_hash: "bf8ac7ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çarpım uzayında $x$, bir $A$ kümesinden ne kadar uzaktadır? Hamming uzaklığı, $x$'ten $A$'ya gitmek için değiştirmemiz gereken koordinatları sayar. Her değişikliğin fiyatı $1$'dir. Şimdi fiyatları bir rakip belirlesin: $\alpha_1, \ldots, \alpha_n \ge 0$. Rakip $x$'i ve $A$'yı görür ve yürüyüşü pahalı yapmak ister. Sonra biz $A$'nın en ucuz $y$ noktasını seçeriz. Fiyatların sınırlı kalması için $\sum \alpha_i^2 = 1$ olmasını isteriz.

::: definition def:tcd-convex-distance (Çarpım uzayında dışbükey uzaklık) {lean="none: a new definition of the handbook, not in Mathlib"}
$x \in S$ olsun ve $A \subseteq S$ boş olmasın. $x$'ten $A$'ya **çarpım uzayında dışbükey uzaklık** (convex distance on a product space) şudur:
$$ d_T(x, A) = \sup \Big\{ \min_{y \in A} \sum_{i=1}^n \alpha_i \mathbf{1}_{x_i \ne y_i} : \alpha \in \mathbb{R}^n, \ \alpha_i \ge 0, \ \lvert \alpha \rvert = 1 \Big\} . $$ {#eq:tcd-convex-distance}
:::

Minimum vardır, çünkü sabit bir $\alpha$ için toplam yalnızca sonlu sayıda değer alır. Tanım, $S_i$ içinde $x_i$ ile $y_i$ arasındaki uzaklığı kullanmaz. Yalnızca bunların eşit olup olmadığını sorar.

Bütün $i$'ler için $\alpha_i = 1/\sqrt n$ alın. O zaman minimum $d_H(x, A)/\sqrt n$ olur. Bir üst sınır için $d_H(x, y) = d_H(x, A)$ olan bir $y \in A$ alın. Cauchy-Schwarz eşitsizliği gereğince bu noktanın toplamı her $\alpha$ için en çok $\sqrt{d_H(x, y)}$ olur. Buna göre şu elde edilir:
$$ \frac{d_H(x, A)}{\sqrt n} \le d_T(x, A) \le \sqrt{d_H(x, A)} . $$ {#eq:tcd-compare}
Tanımdan iki olgu daha çıkar. Uzaklık ancak ve ancak $x \in A$ ise $0$'dır ve daha büyük bir kümenin uzaklığı daha küçüktür: $A \subseteq B$ ise $d_T(x, B) \le d_T(x, A)$ olur.

::: example ex:tcd-one-point (Tek noktalı bir küme)
$A = \{y\}$ ve $y \ne x$ olsun. En iyi fiyatlar, $x$ ile $y$'nin farklı olduğu koordinatlarda birbirine eşit, diğer yerlerde $0$'dır. Bunlar @eq:tcd-compare içindeki üst sınıra ulaşır, bu yüzden $d_T(x, \{y\})^2 = d_H(x, y)$ olur, yani farkların sayısıdır. $y = x$ için her iki taraf da $0$'dır.
:::

## Orijine en yakın nokta

Tanımdaki supremumu hesaplamak zor görünür. İkinci bir betimleme onu bir minimuma dönüştürür. *Fark örüntüsü* $h(x, y) \in \{0, 1\}^n$, koordinatları $\mathbf{1}_{x_i \ne y_i}$ olan vektördür. Ayrıca şunları tanımlarız:
$$ U(x, A) = \{ h(x, y) : y \in A \} , \qquad V(x, A) = \Big\{ \sum_j \lambda_j u_j : u_j \in U(x, A), \ \lambda_j \ge 0, \ \sum_j \lambda_j = 1 \Big\} . $$ {#eq:tcd-patterns}
$U(x, A)$ kümesinin en çok $2^n$ noktası vardır ve $V(x, A)$ onun dışbükey örtüsüdür, yani onu içeren en küçük dışbükey kümedir. @fig:tcd-hull iki örnek gösteriyor.

::: figure fig:tcd-hull {fig=p8-tcd-hull width=1.0 panels=2}
Örüntüler (noktalar), bunların dışbükey örtüsü $V$ (boyalı ya da kalın) ve $0$'dan $V$'ye en kısa vektör (ok). İnce çizgiler birim karenin kenarları ve birim küpün ayrıtlarıdır. Solda: $n = 2$ ve örüntüler $(1, 0)$, $(0, 1)$ ve $(1, 1)$. En yakın nokta $(\frac12, \frac12)$, dışbükey uzaklık ise $0.707$'dir. Sağda: $n = 3$ ve örüntüler $(1, 1, 0)$ ve $(0, 0, 1)$. En yakın nokta $(\frac13, \frac13, \frac23)$, dışbükey uzaklık ise $0.816$'dır.
:::

::: proposition prop:tcd-hull (Örtünün en yakın noktası) {lean="none: a new tie, planned for this chapter"}
$x \in S$ ve boş olmayan bir $A \subseteq S$ için şu geçerlidir:
$$ d_T(x, A) = \min \{ \lvert v \rvert : v \in V(x, A) \} . $$ {#eq:tcd-hull}
$v$, $0$'a en yakın nokta ise ve $v \ne 0$ ise $\alpha = v/\lvert v \rvert$, @eq:tcd-convex-distance içindeki supremuma ulaşır.
:::

$A$ üzerindeki minimum, $\langle \alpha, u \rangle$ ifadesinin $U(x, A)$ üzerindeki ya da $V(x, A)$ üzerindeki minimumuyla aynıdır. Cauchy-Schwarz eşitsizliği bir yönü verir. Diğer yön için şunu kullanırız: örtü, $v$'den geçen ve $v$'ye ortogonal olan hiperdüzlemin uzak tarafındadır. Adımlar @exr:tcd-hull alıştırmasındadır.

::: example ex:tcd-two-points (Bir nokta ve iki noktalı bir küme)
$x = (1, 1, 1)$ ve $A = \{(0, 0, 1), (1, 1, 0)\}$ olsun. Örüntüler $(1, 1, 0)$ ve $(0, 0, 1)$'dir, bu yüzden $d_H(x, A) = 1$ olur. Örtünün bir noktası $v = (\lambda, \lambda, 1 - \lambda)$ biçimindedir ve $\lvert v \rvert^2 = 2\lambda^2 + (1 - \lambda)^2$ en küçük değerini $\lambda = \frac13$ için alır. Buna göre $d_T(x, A) = \sqrt{\frac23} = 0.816$ olur ve buna $\alpha = \frac1{\sqrt6} (1, 1, 2)$ ile ulaşılır.
:::

::: example ex:tcd-levels (Küpün düzeyleri)
$S = \{0, 1\}^n$ ve $0 \le m < j \le n$ olsun. $A$, en çok $m$ tane biri olan noktaların kümesi olsun. $x$'in $j$ tane biri olsun. Şunu gösteririz:
$$ d_T(x, A) = \frac{j - m}{\sqrt j} . $$ {#eq:tcd-levels}
$x$'in birlerinin bulunduğu yerlerde $\alpha_i = 1/\sqrt j$, diğer yerlerde $0$ alın. Her $y \in A$ noktasının bu yerlerde en az $j - m$ sıfırı vardır, bu yüzden $d_T(x, A)$ en az sağ taraf kadardır. Diğer yön için $x$'in birlerinden $j - m$ tanesini $0$ yapın. Örüntülerin bütün seçimler üzerinden ortalaması, $x$'in birlerinin bulunduğu yerlerde $\frac{j-m}j$ olan vektördür ve uzunluğu sağ taraftır. $m = \frac n2$ için bu, $x$'ten @eq:tcd-hull-distance içindeki dışbükey $K$ kümesine olan uzaklıktır.
:::

::: check chk:tcd-distance
1. $\{0, 1\}^2$ içinde $x = (0, 0)$ olsun. $d_T(x, A)$ uzaklığını $A = \{(1, 0)\}$ için, $A = \{(1, 1)\}$ için ve $A = \{(1, 0), (0, 1)\}$ için bulun.
2. $A = \{ y : y_1 = 0 \} \subseteq \{0, 1\}^n$ ve $x_1 = 1$ olsun. $d_T(x, A)$ uzaklığını ve en iyi fiyatları bulun.
:::

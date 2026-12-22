---
title: Spektrumdan boyama ve bağımsızlık
source: content/D3-graph-theory/10-graphs-and-matrices/06-gmx-bounds.md
source_hash: "a0efd451"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kromatik sayı ve bağımsızlık sayısını hesaplamak zordur, ama özdeğerleri hesaplamak kolaydır ve özdeğerler ikisini de sınırlar. Bu kısım, Turán teoreminin spektral bir biçimiyle biter.

## Kromatik sayı için bir üst sınır

Açgözlü algoritma her çizgeyi $\Delta + 1$ renkle boyar. H. S. Wilf, $\Delta$ yerine hiçbir zaman daha büyük olmayan $\lambda_1$'i koydu [@wilf1967].

::: theorem thm:gmx-wilf (Wilf sınırı) {lean="none: needs the Rayleigh quotient for the largest eigenvalue and critical subgraphs; the proof is long"}
Her $G$ çizgesi için $\chi(G) \le 1 + \lambda_1(G)$ olur.
:::

::: proof
Szekeres ve Wilf teoremine (@thm:vcol-szekeres-wilf) göre, $G$'nin üretilmiş alt çizgeleri $H$ üzerinden $\chi(G) \le 1 + \max_H \delta(H)$ olur. Böyle her $H$ için en küçük derece ortalama dereceden büyük olamaz. Ortalama derece de @thm:gmx-degree-bounds gereğince en çok $\lambda_1(H)$'tir. @thm:gmx-interlacing ile $i = 1$ alınırsa $\lambda_1(H) \le \lambda_1(G)$ bulunur.
:::

$K_n$ için ve uzunluğu tek sayı olan döngüler için sınır kesindir: $\lambda_1 = n - 1$ ve $\lambda_1 = 2$. $K_{1,n-1}$ yıldızı için sınır $1 + \sqrt{n - 1}$ verir. Bu, $\Delta + 1 = n$ değerinden çok daha iyidir, ama yine de $\chi = 2$ değerinden uzaktır.

## Alt sınırlar

$k$ renkle yapılan bir boyama $V$'yi $k$ bağımsız kümeye ayırır. A. J. Hoffman, özdeğerlerin bunun ne kadar iyi yapılabileceğini sınırladığını gösterdi [@hoffman1970].

::: theorem thm:gmx-hoffman (Hoffman sınırı) {lean="none: rests on the interlacing of eigenvalues, which is not in Mathlib"}
En az bir ayrıtı olan her $G$ çizgesi şu eşitsizliği sağlar:
$$ \chi(G) \ge 1 - \frac{\lambda_1}{\lambda_n} . $$
:::

::: proof
$\operatorname{tr} A = 0$ ve $A \ne 0$ olduğundan $\lambda_n < 0$ olur. @eq:gmx-perron-chain gereğince $\lambda_1$'in, her $v$ için $x_v \ge 0$ olan bir $\mathbf{x}$ birim özvektörü vardır. $V_1, \dots, V_k$, $k = \chi(G)$ renkli bir boyamanın renk sınıfları olsun. $S$, $j$. sütunu $V_j$ üzerinde $\mathbf{x}$, başka yerlerde 0 olan $n \times k$ matris olsun. Sıfır sütunları atın; $k' \le k$ sütun kalır. Bu sütunların destekleri ayrıktır, bu yüzden $S^{\mathsf T}S$, köşegen elemanları pozitif olan bir $E$ köşegen matrisidir. $Q = SE^{-1/2}$ matrisinin sütunları ortonormaldir ve $C = Q^{\mathsf T}AQ$, $k'$ boyutlu simetrik bir matristir.

Her $V_j$ bağımsız olduğundan $C$'nin köşegen elemanları 0'dır ve $\operatorname{tr} C = 0$ olur. $\mathbf{w} = E^{1/2}\mathbf{1}$ olsun. O zaman $Q\mathbf{w} = S\mathbf{1} = \mathbf{x}$ olur, dolayısıyla $C\mathbf{w} = Q^{\mathsf T}A\mathbf{x} = \lambda_1 Q^{\mathsf T}Q\mathbf{w} = \lambda_1\mathbf{w}$ bulunur. Yani $\lambda_1$, $C$'nin bir özdeğeridir. Bir $\mathbf{y}$ birim vektörü için $Q\mathbf{y}$ de birim vektördür ve @thm:rayleigh gereğince $\mathbf{y}^{\mathsf T}C\mathbf{y} = (Q\mathbf{y})^{\mathsf T}A(Q\mathbf{y}) \ge \lambda_n$ olur. Bu yüzden $C$'nin öbür $k' - 1$ özdeğeri en az $\lambda_n$'dir ve şu eşitsizlik elde edilir:
$$ 0 = \operatorname{tr} C \ge \lambda_1 + (k' - 1)\lambda_n . $$
$-\lambda_n > 0$ ile bölün: $k \ge k' \ge 1 - \lambda_1/\lambda_n$.
:::

İki parçalı bir çizge için $\lambda_n = -\lambda_1$ olur ve sınır 2'dir. Petersen çizgesi için sınır $1 + 3/2$ olur, yani $\chi \ge 3$. Brooks teoremi (@thm:vcol-brooks) $\chi \le 3$ verir, dolayısıyla $\chi = 3$.

Düzenli bir çizge için kısa bir argüman bağımsızlık sayısını sınırlar. Bu, yine Hoffman'a ait olan **oran sınırı**dır (ratio bound).

::: theorem thm:gmx-ratio-bound (Oran sınırı) {lean="none: needs the Rayleigh quotient on the sorted eigenvalues of a graph; the proof is long"}
$G$, $n$ köşeli ve $k$-düzenli bir çizge olsun ve en az bir ayrıtı olsun. O zaman
$$ \alpha(G) \le \frac{n\,(-\lambda_n)}{k - \lambda_n} . $$ {#eq:gmx-ratio-bound}
:::

::: proof
$S$, $s$ köşeli bir bağımsız küme olsun ve $\mathbf{x} = \mathbf{1}_S - \frac{s}{n}\mathbf{1}$ olsun; burada $\mathbf{1}_S$, $S$ üzerinde 1, başka yerlerde 0'dır. $S$ bağımsız olduğundan $\mathbf{1}_S^{\mathsf T}A\mathbf{1}_S = 0$ olur. $G$ çizgesi $k$-düzenli olduğundan $A\mathbf{1} = k\mathbf{1}$ olur. Böylece şunlar bulunur:
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = 0 - 2\frac{s}{n} \cdot ks + \frac{s^2}{n^2} \cdot kn = -\frac{ks^2}{n} , \qquad \mathbf{x}^{\mathsf T}\mathbf{x} = s - \frac{s^2}{n} = \frac{s(n - s)}{n} . $$
@thm:rayleigh gereğince $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x}$ olur. Bu yüzden $-ks \ge \lambda_n(n - s)$, yani $s(k - \lambda_n) \le -\lambda_n n$ olur.
:::

Petersen çizgesinde $n = 10$, $k = 3$ ve $\lambda_n = -2$'dir. Oran sınırı $\alpha \le 20/5 = 4$ verir ve $\alpha = 4$'tür. $C_7$ için $\lambda_7 = 2\cos(6\pi/7) \approx -1.80$ olur ve $3.32$ sınırı $\alpha \le 3$ verir; bu kesindir. $\chi \ge n/\alpha$ olduğundan, oran sınırı düzenli bir çizge için $\chi \ge 1 - k/\lambda_n$ verir; bu, bir kez daha Hoffman sınırıdır.

## Spektral bir Turán teoremi

Turán teoremi (@thm:tur-turan), $K_{r+1}$ içermeyen bir çizgenin ayrıt sayısını sınırlar. Wilf, $\omega$ klik sayısı olmak üzere $\lambda_1 \le n\left(1 - \frac1\omega\right)$ sınırını Motzkin-Straus teoremiyle (@thm:tur-motzkin-straus) ispatladı [@wilf1986]. V. Nikiforov daha güçlü olan $\lambda_1^2 \le 2m\left(1 - \frac1\omega\right)$ sınırını ispatladı [@nikiforov2002]. İkisini de ispatsız veriyoruz. $\lambda_1 \ge 2m/n$ olduğundan, her biri $m \le \left(1 - \frac1\omega\right)\frac{n^2}{2}$ sınırını verir; bu, Turán teoreminin sınırıdır.

::: check chk:gmx-bounds
1. $\lambda_8 = -3$ olan $Q_3$ küpü için oran sınırını hesaplayın. Sınır kesin mi?
2. $K_{p,q}$ için Hoffman sınırı 2'dir. Wilf sınırı ne verir?
3. $K_n$ için Wilf sınırı ile Hoffman sınırının aynı olduğunu gösterin.
:::

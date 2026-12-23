---
title: "Uzunlukları neredeyse koruyan matrisler"
source: content/C6-signal-processing/10-compressed-sensing/03-cpsr-isometry.md
source_hash: "d9cbc161"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki farklı $k$-seyrek $x$ ve $z$ vektörünün verilerinin neredeyse aynı olduğunu varsayın. O zaman gürültü olduğunda hiçbir yöntem onları ayırt edemez. Farkları $2k$-seyrektir. Demek ki iyi bir matris seyrek bir vektörü çok kısaltmamalıdır; kolaylık için onu çok uzatmamasını da isteriz.

::: definition def:cpsr-isometry (Kısıtlı izometri sabiti)
$A$ bir $m \times N$ matris ve $1 \le k \le N$ olsun. $A$'nın $\delta_k$ **kısıtlı izometri sabiti** (restricted isometry constant), şu koşulu sağlayan en küçük $\delta \ge 0$ sayısıdır:
$$ (1 - \delta) \lVert x \rVert^2 \le \lVert Ax \rVert^2 \le (1 + \delta) \lVert x \rVert^2 \quad \text{şu vektörlerin her biri için: } k\text{-seyrek } x \in \mathbb{K}^N . $$ {#eq:cpsr-isometry}
$\delta_k$, bağlamın verdiği bir sınırdan küçük olduğunda $A$'nın $k$ mertebeli **kısıtlı izometri özelliği** (restricted isometry property) vardır deriz.
:::

::: lean def:cpsr-isometry
:::

@eq:cpsr-isometry koşulunu bütün $x$'ler için $\delta = 0$ ile sağlayan bir doğrusal dönüşüm bir izometridir. Sıfır uzayı $\{0\}$'dır, dolayısıyla bu $m < N$ için olanaksızdır. Koşul yalnızca seyrek $x$ içindir; *kısıtlı* sözcüğü bundan gelir. Mertebe büyüdüğünde sabitler düşmez: $\delta_1 \le \delta_2 \le \dots \le \delta_N$. Birincisi olan $\delta_1$, sütunların normlarının karelerini $1$ ile karşılaştırır. $\delta_{2k} < 1$ ise iki farklı $k$-seyrek vektörün verileri hiçbir zaman aynı değildir (@exr:cpsr-injective).

$k$ indislik bir $S$ kümesi için $A_S$, indisleri $S$'de olan sütunları içersin. Desteği $S$ içinde olan, sıfırdan farklı $x$ vektörleri için $\frac{\lVert A x \rVert^2}{\lVert x \rVert^2}$ oranı, $A_S^* A_S$ matrisinin Rayleigh bölümüdür. Demek ki bu oran, o matrisin en küçük özdeğerinden en büyük özdeğerine kadar değişir (gerçek matrisler için @thm:rayleigh, karmaşık olanlar için @eq:man-rayleigh-average). Dolayısıyla $\delta_k$, $|S| = k$ olan $A_S^* A_S$ matrislerinin bir özdeğerinin $1$'e en büyük uzaklığıdır.

::: example ex:cpsr-tetrahedron (3 satırlı ve 4 sütunlu bir matris)
Şu matrisi alın:
$$ A = \frac{1}{\sqrt3} \begin{pmatrix} 1 & 1 & -1 & -1 \\ 1 & -1 & 1 & -1 \\ 1 & -1 & -1 & 1 \end{pmatrix} . $$
Sütunlar, düzgün bir dörtyüzlünün merkezinden köşelerine giden birim vektörlerdir. İki farklı sütunun çarpımı $-\frac13$'tür, dolayısıyla $\delta_1 = 0$ ve $\mu = \frac13$'tür. $s$ sütunluk bir $S$ kümesi için, bütün elemanları $1$ olan $J$ ile, $A_S^{\mathsf T} A_S = \frac43 I - \frac13 J$'dir. Özdeğerleri, $(1, \dots, 1)$ vektörü için $\frac43 - \frac s3$ ve ona ortogonal olan vektörler için $\frac43$'tür.

$s = 2$ için bunlar $\frac23$ ve $\frac43$'tür, dolayısıyla $\delta_2 = \frac13$'tür. $s = 3$ için $\frac13$ ve $\frac43$'tür, dolayısıyla $\delta_3 = \frac23$'tür. $s = 4$ için $0$ özdeğeri ortaya çıkar ve $\delta_4 = 1$'dir. Satırları sütunlarından az olan her matriste $s = N$'de $0$ özdeğeri ortaya çıkar, dolayısıyla $\delta_N \ge 1$'dir.
:::

Örnekte $\delta_k = (k - 1)\mu$'dür. Genel olarak bu sayı bir üst sınırdır.

::: proposition prop:cpsr-coherence (İzometri sabitleri ve eşevrelilik) {lean="none: the bound on the isometry constant needs the Gershgorin bound for the Gram matrix of the columns on a support, which Mathlib does not give in this form"}
$A$'nın sütunlarının normu $1$ olsun ve $\mu$, $i \ne j$ için en büyük $|\langle a_i, a_j \rangle|$ olsun. O zaman $\delta_k \le (k - 1) \mu$'dür.
:::

Fikir, $\lVert Ax \rVert^2 = \sum_{i,j} \overline{x_i} x_j \langle a_i, a_j \rangle$'yi açmaktır. $i = j$ olan terimler $\lVert x \rVert^2$'yi verir, ötekilerin büyüklüğü en çok $\mu |x_i| |x_j|$'dir. @exr:cpsr-coherence ispatı ister.

Welch sınırı (@prop:sprs-welch) gereğince $N \ge 2m$ olduğunda eşevrelilik en az $\frac{1}{\sqrt m}$ mertebesindedir. Demek ki önerme $\delta_{2k} < \frac13$'ü yalnızca $\sqrt m$ mertebesine kadar olan $k$'ler için ispatlayabilir. Rastgele matrisler çok daha iyidir, ama bu başka bir yolla ispatlanır.

## Neredeyse ortogonal görüntüler

Bir izometri uzunluklar kadar iç çarpımları da korur. İzometri sabiti küçük olan bir matris seyrek vektörlerin çarpımlarını neredeyse korur.

::: lemma lem:cpsr-disjoint (Seyrek vektörlerin çarpımları) {lean="none: the bound for products of sparse vectors needs the polarization identity with the isometry constant on the union of the supports, which has no short proof from Mathlib"}
$u, v \in \mathbb{K}^N$ olsun ve $\operatorname{supp} u \cup \operatorname{supp} v$'nin en çok $t$ elemanı olduğunu varsayalım. O zaman şu geçerlidir:
$$ |\langle Au, Av \rangle - \langle u, v \rangle| \le \delta_t \lVert u \rVert \lVert v \rVert . $$ {#eq:cpsr-products}
Özel olarak, $u$ ve $v$'nin destekleri ayrıksa ve $r$ ve $s$ elemanlıysa $|\langle Au, Av \rangle| \le \delta_{r+s} \lVert u \rVert \lVert v \rVert$'dir.
:::

İspat, iki vektörün çarpımını toplamlarının ve farklarının normlarının kareleri cinsinden yazar ve ikisine de @eq:cpsr-isometry koşulunu uygular (@exr:cpsr-disjoint).

## Deneyler ne söyler

$256$ sütunlu bir matris için $\delta_8$'i tanımdan hesaplayamayız, çünkü $\binom{256}{8} \approx 4.1 \cdot 10^{14}$ tane $S$ kümesi vardır. Rastgele bir arama alt sınırlar verir. @fig:cpsr-isometry, $1000$ rastgele $S$ kümesi için $A_S^{\mathsf T} A_S$'nin en uç özdeğerlerini gösterir. $64$ satırlı matris @ex:cpsr-vector örneğindekiyle aynı türdendir, ama rastgele elemanları başkadır. Bazı $8$-seyrek vektörleri, normun karesinde $2.09$ çarpanıyla uzatır. Demek ki bu matris için $\delta_8 \ge 1.09$'dur. $128$ satırla arama $\delta_8 \ge 0.77$ verir.

::: figure fig:cpsr-isometry {fig=c6-cpsr-isometry width=0.85}
$8$ sütunlu $1000$ rastgele $S$ kümesi için $A_S^{\mathsf T} A_S$'nin en büyük ve en küçük özdeğeri, her biri büyüklüğe göre sıralanmış olarak. Matrislerin $256$ sütunu ve varyansı $\frac1m$ olan bağımsız normal elemanlardan oluşan $m$ satırı vardır.
:::

@ex:cpsr-vector örneğinin matrisi için böyle bir arama $\delta_8 \ge 1.1$ verir; buna karşın taban takibi süregelen vektörü $64$ ölçümünden buldu. Özellik tek bir iyi vektörden fazlasını ister: en kötü $S$ kümesi için sağlanmalıdır. Onun, ispatlayabileceğimiz yeterli bir koşul olduğunu ve deneylerin o sağlanmadan çok önce başarılı olduğunu göreceğiz.

::: check chk:cpsr-isometry
1. $A$'nın sütunlarının normları $1$, $1$ ve $\frac12$ ise $\delta_1$ nedir?
2. $c > 0$ olsun. $A$'nın yerine $cA$ koyduğumuzda $A_S^* A_S$'nin özdeğerleri nasıl değişir? Sıfır uzayı özelliği değişir mi?
3. $A$ matrisi için $\delta_{2k} = 0.1$'dir; $x$ ve $z$, $\lVert Ax - Az \rVert \le 0.01$ olan $k$-seyrek vektörlerdir. $\lVert x - z \rVert$ ne kadar büyük olabilir?
:::

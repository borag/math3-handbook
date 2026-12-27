---
title: "Poisson nokta süreçleri"
source: content/P4-stochastic-processes/05-poisson-processes/03-ppp-poisson.md
source_hash: "f6ab9f8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılış iki özellik düşündürür: her bölgede Poisson dağılımlı bir sayı ve ayrık bölgelerde bağımsız sayılar. Bunları tanım olarak alırız. $\operatorname{Poisson}(0)$ dağılımı $0$'daki nokta kütlesi, $\operatorname{Poisson}(\infty)$ ise $\infty$'daki nokta kütlesidir.

::: definition def:ppp-poisson (Poisson nokta süreci)
$\Lambda$, bir $S$ Polonya uzayının Borel kümeleri üzerinde σ-sonlu bir ölçü olsun. $S$ üzerindeki bir $N$ nokta süreci şunları sağlıyorsa yoğunluğu $\Lambda$ olan bir **Poisson nokta süreci**dir (Poisson point process):

1. her $A \in \mathcal{B}(S)$ için $N(A) \sim \operatorname{Poisson}(\Lambda(A))$'dır;
2. bütün ayrık $A_1, \ldots, A_k \in \mathcal{B}(S)$ için $N(A_1), \ldots, N(A_k)$ bağımsızdır.
:::

::: lean def:ppp-poisson
:::

$\operatorname{Poisson}(m)$'nin ortalaması $m$'dir, dolayısıyla $\Lambda$, $N$'nin yoğunluk ölçüsüdür. $\mathbb{R}^d$ üzerinde $\Lambda = \lambda \cdot \text{Lebesgue ölçüsü}$ olan süreç, hızı $\lambda$ olan homojen Poisson sürecidir.

::: lemma lem:ppp-poisson-sum (Bağımsız Poisson değişkenlerinin toplamları) {lean="none: this library has only finite sums, not countable sums and infinite means"}
$Z_1, Z_2, \ldots$ bağımsız olsun ve $m_j \in [0, \infty]$ olmak üzere $Z_j \sim \operatorname{Poisson}(m_j)$ olsun. O zaman $\sum_j Z_j \sim \operatorname{Poisson}\big(\sum_j m_j\big)$'dir.
:::

::: proof
Bir $m_j = \infty$ ise iki taraf da sonsuzdur. Demek ki bütün $m_j$'ler sonlu olsun ve $T_n = Z_1 + \cdots + Z_n$ ile $M_n = m_1 + \cdots + m_n$ koyun. @prop:chf-sum ve @prop:chf-table gereğince $T_n$'nin karakteristik fonksiyonu $\prod_{j \le n} \exp(m_j(e^{it} - 1)) = \exp(M_n(e^{it} - 1))$'dir. Bu, $\operatorname{Poisson}(M_n)$'ninkidir, dolayısıyla @thm:chf-uniqueness gereğince $T_n \sim \operatorname{Poisson}(M_n)$'dir. $\{T_n \le k\}$ olayları $\{\sum_j Z_j \le k\}$'ye azalır, dolayısıyla $\mathbb{P}(\sum_j Z_j \le k) = \lim_n \sum_{i=0}^{k} e^{-M_n} M_n^i / i!$'dir. $M = \lim M_n$ olsun. $M < \infty$ ise limit, $M_n$ yerine $M$ konan toplamdır. $M = \infty$ ise her $k$ için $0$'dır, dolayısıyla hemen hemen kesin olarak $\sum_j Z_j = \infty$'dur.
:::

## Varlık ve teklik

::: theorem thm:ppp-existence (Poisson nokta süreçlerinin varlığı) {lean="none: the construction as a sum of independent mixed binomial processes is long and is not in Lean yet"}
$\Lambda$, boş olmayan bir $S$ Polonya uzayının Borel kümeleri üzerinde σ-sonlu bir ölçü olsun.

1. Yoğunluğu $\Lambda$ olan bir Poisson nokta süreci vardır.
2. Yoğunluğu $\Lambda$ olan bütün Poisson nokta süreçleri aynı dağılımlıdır.
3. Her $x \in S$ için $\Lambda(\{x\}) = 0$ ise, hemen hemen kesin olarak, sürecin hiçbir iki noktası çakışmaz.
:::

::: proof
*Adım 1: kütlesi sonlu olan tek bir parça.* $B$, $0 < \Lambda(B) < \infty$ olan bir Borel kümesi ve $\mu = \Lambda(\cdot \cap B) / \Lambda(B)$ olsun. $\kappa \sim \operatorname{Poisson}(\Lambda(B))$ olsun, $X_1, X_2, \ldots$'nin dağılımı $\mu$ olsun ve hepsi bağımsız olsun. Bunlar @cor:kext-existence sonucunun 1. maddesi gereğince vardır. $N_B(A)$, $X_i \in A$ olan $i \le \kappa$'ları saysın. $A_1, \ldots, A_k$ ayrık ve birleşimleri $B$ olsun ve $n = n_1 + \cdots + n_k$ olsun. @eq:ppp-multinomial gereğince
$$ \begin{aligned} \mathbb{P}(N_B(A_1) = n_1, \ldots, N_B(A_k) = n_k) &= e^{-\Lambda(B)} \frac{\Lambda(B)^n}{n!} \cdot \frac{n!}{n_1! \cdots n_k!} \prod_{j=1}^{k} \Big(\frac{\Lambda(A_j)}{\Lambda(B)}\Big)^{n_j} \\ &= \prod_{j=1}^{k} e^{-\Lambda(A_j)} \frac{\Lambda(A_j)^{n_j}}{n_j!} . \end{aligned} $$ {#eq:ppp-split}
$\Lambda(B)^n$ ve $n!$ çarpanları sadeleşir ve $\Lambda(B) = \sum_j \Lambda(A_j)$'dir. Demek ki $N_B(A_j)$ sayıları bağımsızdır ve dağılımları $\operatorname{Poisson}(\Lambda(A_j))$'dir. $B$'yi doldurmayan ayrık kümelerin bir listesi, $B$'nin geri kalanını eklediğimizde dolduran bir liste olur. Dolayısıyla $N_B$, yoğunluğu $\Lambda(\cdot \cap B)$ olan bir Poisson nokta sürecidir.

*Adım 2: bütün parçalar birlikte.* $\Lambda$ σ-sonlu olduğundan $S$, kütlesi sonlu olan ayrık $B_1, B_2, \ldots$ Borel kümelerinin birleşimidir. $\Lambda(B_j) > 0$ olan her $j$ için $N_{B_j}$'yi, bütün $j$'ler için bütün değişkenler bağımsız olmak üzere, Adım 1'deki gibi kurun. Bu yine, sayılabilir bir indis kümesi için, @cor:kext-existence sonucudur. $\Lambda(B_j) = 0$ ise $N_{B_j} = 0$ olsun. $N = \sum_j N_{B_j}$ koyun. Noktaları, bütün parçaların noktalarıdır. Bir $j$ parçası ile, parçanın sayısına kadar olan bir $i$ sayısından oluşan ikililer sayılabilirdir, dolayısıyla noktaları tek bir dizide listeleyebiliriz. Ayrıca hemen hemen kesin olarak $N(B_1 \cup \cdots \cup B_n) < \infty$'dur. Demek ki $N$ bir nokta sürecidir.

@lem:ppp-poisson-sum gereğince $N(A) = \sum_j N_{B_j}(A)$'nın dağılımı $\operatorname{Poisson}(\sum_j \Lambda(A \cap B_j)) = \operatorname{Poisson}(\Lambda(A))$'dır. Ayrık $A_1, \ldots, A_k$ için bütün $N_{B_j}(A_i)$ değişkenleri bağımsızdır: $j$ üzerinden kuruluş gereğince, $i$ üzerinden Adım 1 gereğince. Demek ki $i = 1, \ldots, k$ için $j$ üzerinden toplamlar @thm:indep-grouping gereğince bağımsızdır. Bu, 1. maddeyi ispatlar.

*Adım 3: teklik.* Tanım, ayrık kümelerdeki sayıların ortak dağılımını verir. Demek ki 2. madde @prop:ppp-law önermesinden çıkar.

*Adım 4: farklı noktalar.* $\Lambda(C) < \infty$ ve $\varepsilon > 0$ olsun. Her $x$ için $D(x, r)$ yuvarları, $r \to 0$ iken $\Lambda(C \cap D(x, r)) \to \Lambda(C \cap \{x\}) = 0$ sağlar. Demek ki her $x$, $\Lambda(C \cap D) < \varepsilon$ olan bir $D$ yuvarının merkezidir. Uzay ayrılabilirdir, dolayısıyla bu yuvarların sayılabilir çoklukta bir kısmı $S$'yi örter. Bunları ayrık $D_1, D_2, \ldots$ Borel kümelerine bölün ve $m_j = \Lambda(C \cap D_j) < \varepsilon$ olsun. $N$'nin $C$'deki iki noktası çakışıyorsa bir $C \cap D_j$ en az iki nokta içerir. $Z \sim \operatorname{Poisson}(m)$ için $\mathbb{P}(Z \ge 2) = 1 - e^{-m}(1 + m) \le 1 - (1 - m)(1 + m) = m^2$'dir. Dolayısıyla $C$'de bir çakışma olasılığı en çok $\sum_j m_j^2 \le \varepsilon \sum_j m_j = \varepsilon \, \Lambda(C)$'dir. $\varepsilon \to 0$ alın, sonra $C$, $n = 1, 2, \ldots$ için $B_1 \cup \cdots \cup B_n$ kümelerini dolaşsın.
:::

Adım 1 aynı zamanda bir algoritmadır. `PoissonNumber` fonksiyonu Poisson dağılımından ters alma yöntemiyle çeker.

::: algorithm alg:ppp-sample (Kütlesi sonlu olan bir Poisson nokta sürecinden örnek almak) {lean="none: the proof that the method is correct rests on the existence of Poisson point processes, which is not in Lean yet"}
```go file=examples/P4/pointproc/pointproc.go region=sample
// Sample returns the points of a Poisson point process with an intensity
// measure of finite total mass m: a Poisson number of independent points,
// each drawn from the normalized intensity.
func Sample[P any](rng *rand.Rand, m float64, draw func(*rand.Rand) P) []P {
    pts := make([]P, PoissonNumber(rng, m))
    for i := range pts {
        pts[i] = draw(rng)
    }
    return pts
}
```
:::

::: figure fig:ppp-plane {fig=p4-ppp-plane width=1.0 panels=2}
Birim kare üzerinde, hızı $50$ olan bir Poisson sürecinin, numpy tohumu $5$ ile bir simülasyonu. (a) Noktalar. (b) Bir ızgaranın $25$ hücresindeki sayılar; bunlar bağımsızdır ve dağılımları $\operatorname{Poisson}(2)$'dir.
:::

::: example ex:ppp-nearest (En yakın isabet)
Londra'daki isabetleri, düzlemde, hızı her kilometrekare için $\lambda = 537/144 = 3.729$ olan homojen bir Poisson süreci olarak modelleyin. Bir evi sabitleyin ve $R$, ondan en yakın isabete uzaklık olsun. $R > r$ olayı, alanı $\pi r^2$ olan bir dairenin hiç nokta içermediğini söyler, dolayısıyla $\mathbb{P}(R > r) = e^{-\lambda \pi r^2}$'dir. $r = 0.5$ km için bu $e^{-2.929} = 0.0535$'tir. Ortalama uzaklık $\int_0^\infty e^{-\lambda \pi r^2} \, dr = 1/(2 \sqrt{\lambda}) = 0.259$ km'dir.
:::

## Noktaların sayısı verildiğinde

::: proposition prop:ppp-conditional (Sayıları verildiğinde noktalar) {lean="none: the law of the points given their number needs the existence construction, which is not in Lean yet"}
$N$, yoğunluğu $\Lambda$ olan bir Poisson nokta süreci olsun ve $0 < \Lambda(B) < \infty$, $n \ge 1$ olsun. $N(B) = n$ verildiğinde $A \mapsto N(A \cap B)$ kısıtlamasının dağılımı, $\Lambda(\cdot \cap B) / \Lambda(B)$ dağılımlı $n$ bağımsız noktanın sürecininkidir.
:::

::: proof
$A_1, \ldots, A_k$, birleşimleri $B$ olan ayrık kümeler ve $n_1 + \cdots + n_k = n$ olsun. Sayılar bağımsız ve Poisson dağılımlı olduğundan, @eq:ppp-split eşitliğinin sağ tarafı $\mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k)$'dir. Bu olay $\{N(B) = n\}$'nin bir parçasıdır. Demek ki koşullu olasılığı, sağ tarafın $e^{-\Lambda(B)} \Lambda(B)^n / n!$'e bölünmüşüdür. Yine @eq:ppp-split gereğince bu oran, $\mu = \Lambda(\cdot \cap B) / \Lambda(B)$ için @eq:ppp-multinomial multinom olasılığıdır. Herhangi ayrık kümeler, onları $B$ ile kesiştirip $B$'nin geri kalanını eklediğimizde böyle bir liste olur. Demek ki iddia, $\mathbb{P}(\cdot \mid N(B) = n)$ olasılığı altında kullanılan @prop:ppp-law önermesinden çıkar.
:::

$S = [0, \infty)$ üzerinde $B = [0, t]$ ve $\Lambda = \lambda \, dx$ ile bu, @prop:mkv-order-statistics önermesidir.

::: example ex:ppp-line (Doğru üzerindeki Poisson süreci)
$N$, $[0, \infty)$ üzerinde, hızı $\lambda$ olan homojen bir Poisson süreci ve $N_t = N([0, t])$ olsun. $t \mapsto N_t$ yolu artandır, sağdan süreklidir, sonludur ve hemen hemen kesin olarak $N_0 = 0$'dır. Sıçramalarının büyüklüğü, @thm:ppp-existence teoreminin 3. maddesi gereğince, hemen hemen kesin olarak $1$'dir. $N_t - N_s = N((s, t])$ artımları ayrık aralıklar için bağımsızdır ve dağılımları $\operatorname{Poisson}(\lambda(t - s))$'dir. Demek ki $(N_t)$, sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra, @def:mkv-poisson-process anlamında bir Poisson sürecidir.

Tersine, $(N_t)$, P3'teki gibi, hızı $\lambda$ olan ve sıçrama anları $T_1 < T_2 < \cdots$ olan bir Poisson süreci olsun. $\{T_n \le t\} = \{N_t \ge n\}$ olduğundan $(N_t)$'nin dağılımı $(T_n)$'nin dağılımını ve dolayısıyla noktaları $T_n$ olan nokta sürecinin dağılımını belirler. Demek ki sıçrama anları homojen bir Poisson süreci oluşturur ve $\#\{n : T_n \in A\}$, yalnızca aralıklar için değil, her $A$ Borel kümesi için Poisson dağılımlıdır.
:::

## Laplace fonksiyoneli

Sonraki formül, Poisson süreçleri hakkındaki ifadeleri kısa hesaplara çevirir.

::: proposition prop:ppp-laplace (Bir Poisson sürecinin Laplace fonksiyoneli) {lean="none: the Laplace functional needs the existence construction and monotone limits, which are not in Lean yet"}
Bir $N$ nokta süreci ancak ve ancak, her ölçülebilir $f \colon S \to [0, \infty]$ için şu sağlanıyorsa, yoğunluğu σ-sonlu $\Lambda$ olan bir Poisson nokta sürecidir:
$$ \mathbb{E}\Big[\exp\Big(-\int f \, dN\Big)\Big] = \exp\Big(-\int (1 - e^{-f}) \, d\Lambda\Big) . $$ {#eq:ppp-laplace}
:::

::: proof
$Z \sim \operatorname{Poisson}(m)$ ve $a > 0$ için $\mathbb{E}[e^{-aZ}] = \sum_k e^{-m} (m e^{-a})^k / k! = \exp(-m(1 - e^{-a}))$'dır. Bu, iki tarafı $0$ olmak üzere, $m = \infty$ için de geçerlidir. $N$ Poisson olsun ve $f = \sum_j a_j \mathbf{1}_{A_j}$, $A_j$'leri ayrık ve $a_j \in (0, \infty)$ olan basit bir fonksiyon olsun. $N(A_j)$ sayıları bağımsızdır, dolayısıyla
$$ \mathbb{E}\Big[\exp\Big(-\sum_j a_j N(A_j)\Big)\Big] = \prod_j \exp(-\Lambda(A_j)(1 - e^{-a_j})) = \exp\Big(-\int (1 - e^{-f}) \, d\Lambda\Big) . $$
Genel bir $f$ için $f_n \uparrow f$ olan basit fonksiyonlar alın. O zaman monoton yakınsaklık gereğince $\int f_n \, dN \uparrow \int f \, dN$ ve $\int (1 - e^{-f_n}) \, d\Lambda \uparrow \int (1 - e^{-f}) \, d\Lambda$'dır. Sol taraflar baskın yakınsaklık gereğince yakınsar, çünkü integrandlar en çok $1$'dir. Bu, @eq:ppp-laplace eşitliğini ispatlar.

Tersine, $N$, @eq:ppp-laplace eşitliğini sağlasın. Yoğunluğu $\Lambda$ olan bir Poisson nokta süreci vardır ve Laplace fonksiyoneli aynıdır. Demek ki @prop:ppp-law gereğince $N$'nin dağılımı onunkidir.
:::

::: check chk:ppp-poisson
1. $N$, $\mathbb{R}^2$ üzerinde hızı $2$ olan homojen bir Poisson süreci olsun. Birim dairenin boş olması ve $[2, 3]^2$ karesinin yalnız bir nokta içermesi olasılığını bulun.
2. Birim karenin bu sürecin üç noktasını içerdiği verildiğinde, üçünün de $[0, \frac12] \times [0, 1]$ içinde olması olasılığı nedir?
3. $\mathbb{R}$ üzerinde $\Lambda = 3 \delta_0$ olsun. Yoğunluğu $\Lambda$ olan Poisson nokta sürecini betimleyin. @thm:ppp-existence teoreminin hangi maddesi başarısız olur?
:::

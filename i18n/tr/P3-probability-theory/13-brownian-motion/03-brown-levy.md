---
title: Lévy inşası
source: content/P3-probability-theory/13-brownian-motion/03-brown-levy.md
source_hash: "d192f488"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir normal değişken $Z$ ile başlayın ve $B(0) = 0$, $B(1) = Z$ alın. İki noktayı bir doğruyla birleştirin. Şimdi $t = \frac12$ noktasına bir nokta koyun: iki ucun ortalaması artı normal bir düzeltme. Sonra aynısını $\frac14$ ve $\frac34$ noktalarında yapın ve böyle sürdürün. Düzeltmeler her düzeyde $\sqrt{2}$ çarpanıyla küçülür. @fig:brown-levy, numpy tohumu $3$ ile altı düzey çalıştırır.

::: figure fig:brown-levy {fig=p3-brown-levy width=1.0 panels=6 cols=3}
Numpy tohumu $3$ ile Lévy inşası. $n$ numaralı panel, $n$ düzeyindeki çokgeni renkli çizer; $1$ numaralı panelden itibaren bu çokgenin altında $n - 1$ düzeyindeki çokgen kesikli gri çizgiyle görünür. Her düzey eski noktaları korur ve her orta noktaya bir nokta ekler: iki komşunun ortalaması artı varyansı $2^{-(n+1)}$ olan bağımsız bir normal düzeltme.
:::

Orta noktadaki kural bir kovaryans hesabından gelir. $B$ bir Brown hareketi ise
$$ \operatorname{Cov}\big(B_{1/2} - \tfrac12 B_1, B_1\big) = \tfrac12 - \tfrac12 = 0 , \qquad \operatorname{Var}\big(B_{1/2} - \tfrac12 B_1\big) = \tfrac12 - \tfrac12 + \tfrac14 = \tfrac14 . $$
Demek ki $B_{1/2} = \frac12 B_1 + Y$ olur; burada $Y \sim N(0, \frac14)$, $B_1$'den bağımsızdır. Lévy bunu tersine çevirdi: önce $B_1$'i, sonra $Y$'yi çekin ve her orta noktada böyle sürdürün [@levy1948].

## Schauder fonksiyonları

$D_n = \{k 2^{-n} : 0 \le k \le 2^n\}$, $[0, 1]$ içindeki $n$ düzeyindeki dyadik noktalar olsun.

::: definition def:brown-schauder (Schauder fonksiyonları)
$[0, 1]$ üzerindeki **Schauder fonksiyonları** (Schauder functions) $s_0(t) = t$ ve $n \ge 1$, $1 \le k < 2^n$, $k$ tek sayı olmak üzere $s_{n,k}$ çadırlarıdır. $s_{n,k}$ çadırı, $\big[(k-1) 2^{-n}, (k+1) 2^{-n}\big]$ aralığının dışında $0$'dır, bu aralığın her yarısında doğrusaldır ve $k 2^{-n}$ merkezinde $2^{-(n+1)/2}$ değerini alır.
:::

@fig:brown-schauder ilk üç düzeyi çizer. $n$ düzeyindeki çadırların iç kısımları ayrıktır ve her birinin tepesi $D_n \setminus D_{n-1}$ kümesinin bir noktasındadır.

::: figure fig:brown-schauder {fig=p3-brown-schauder width=1.0 panels=3}
İlk düzeylerin Schauder fonksiyonları. (a) $s_0(t) = t$ ve yüksekliği $2^{-1}$ olan $s_{1,1}$ çadırı. (b) Yüksekliği $2^{-3/2}$ olan $s_{2,1}$ ve $s_{2,3}$ çadırları. (c) $3$ düzeyindeki, yüksekliği $2^{-2}$ olan dört çadır.
:::

$Z_0$ ve $Z_{n,k}$ bağımsız $N(0, 1)$ değişkenleri olsun ve şunları tanımlayalım:
$$ F_0(t) = Z_0 \, s_0(t) , \qquad F_n(t) = \sum_{k \text{ tek}} Z_{n,k} \, s_{n,k}(t) \quad (n \ge 1) . $$ {#eq:brown-levy-series}
$P_N = F_0 + \cdots + F_N$ kısmi toplamı, @fig:brown-levy içindeki $N$ düzeyindeki çokgendir. Gerçekten de $F_n$, $D_{n-1}$ üzerinde sıfırdır ve $D_n$ noktaları arasında doğrusaldır. $k$ tek sayı olmak üzere $d = k 2^{-n}$ noktasında, iki komşunun ortalamasına $2^{-(n+1)/2} Z_{n,k}$ ekler. Her $P_N$ bağımsız Gauss terimlerinin toplamıdır, bu yüzden $\operatorname{Cov}\big(P_N(s), P_N(t)\big) = \sum_e e(s) \, e(t)$ olur; toplam $N$ düzeyine kadarki Schauder fonksiyonları $e$ üzerindendir. @fig:brown-schauder için kullanılan program, $14$ düzeyine kadar bu toplamın iki zaman çiftinde $\min(s, t)$'den en çok $10^{-3}$ farklı olduğunu kontrol eder.

::: algorithm alg:brown-levy (Dyadik ızgarada Lévy inşası)
```go file=examples/P3/brownian/brownian.go region=levy
// LevyPath runs Lévy's construction on [0, 1] up to the given level. The
// result holds B(k 2^-level) for k = 0, ..., 2^level. Level 0 sets B(0) = 0
// and B(1) = Z. Passing from level n to n + 1 puts at each new midpoint the
// mean of the two neighbours plus an independent N(0, 2^-(n+2)) correction.
func LevyPath(rng *rand.Rand, level int) []float64 {
    m := 1 << level
    b := make([]float64, m+1)
    b[m] = rng.NormFloat64()
    for n, gap := 0, m; n < level; n, gap = n+1, gap/2 {
        sd := math.Sqrt(math.Ldexp(1, -(n + 2)))
        for l := 0; l < m; l += gap {
            mid := l + gap/2
            b[mid] = (b[l]+b[l+gap])/2 + sd*rng.NormFloat64()
        }
    }
    return b
}

```
:::

Algoritma, $L$ düzeyindeki ızgara için $2^L$ normal çekim ve $O(2^L)$ adım ister. Her yeni düzey, bir önceki düzeyin çizdiği yolu ayrıntılandırır ve eski değerler değişmez.

## Serinin yakınsaklığı

::: proposition prop:brown-gaussian-tail (Gauss kuyruk sınırı)
$Z \sim N(0, 1)$ ve $\varphi(x) = e^{-x^2/2} / \sqrt{2\pi}$ olsun. $x > 0$ için
$$ \mathbb{P}(Z \ge x) \le \frac{\varphi(x)}{x} . $$
:::

::: proof
$u \ge x$ için $u/x \ge 1$ olduğundan $\mathbb{P}(Z \ge x) = \int_x^\infty \varphi(u) \, du \le \int_x^\infty \frac{u}{x} \varphi(u) \, du = \frac{\varphi(x)}{x}$ olur.
:::

::: theorem thm:brown-levy-construction (Lévy inşası)
Hemen hemen kesin olarak, @eq:brown-levy-series içindeki $\sum_{n \ge 0} F_n(t)$ serisi $[0, 1]$ üzerinde düzgün yakınsar. Toplamı $B(t)$, $[0, 1]$ üzerinde bir Brown hareketidir: $B$, $[0, 1]$ üzerinde ortalaması $0$ ve kovaryansı $\min(s, t)$ olan bir Gauss sürecidir ve her yolu süreklidir.
:::

::: proof
Adım 1: dyadik değerler. $P_n$'nin $n$ düzeyindeki $2^n$ aralık üzerindeki artımlarının bağımsız ve $N(0, 2^{-n})$ dağılımlı olduğunu $n$ üzerinden tümevarımla gösteririz. $n = 0$ için tek artım $Z_0$'dır. $n \ge 1$ olsun, $k$ tek sayı olmak üzere $d = k 2^{-n}$ ve $d_\pm = d \pm 2^{-n}$ alalım. $X = \frac12\big(P_n(d_+) - P_n(d_-)\big)$, yani $n - 1$ düzeyindeki bir artımın yarısı ve $Y = 2^{-(n+1)/2} Z_{n,k}$ olsun. O zaman $X$ ve $Y$ bağımsızdır ve ikisinin de dağılımı $N(0, 2^{-(n+1)})$'dir. İki yeni artım şudur:
$$ P_n(d) - P_n(d_-) = X + Y , \qquad P_n(d_+) - P_n(d) = X - Y . $$
$n$ düzeyindeki bütün artımlar, $n$ düzeyine kadarki bağımsız normal değişkenlerin doğrusal birleşimidir, bu yüzden bir Gauss vektörü oluştururlar. Her birinin varyansı $2 \cdot 2^{-(n+1)} = 2^{-n}$'dir. Aynı $d$'den gelen iki artımın kovaryansı $\operatorname{Var} X - \operatorname{Var} Y = 0$'dır ve farklı $d$'lerden gelen artımlar bağımsız $(X, Y)$ çiftleri kullanır. @prop:lind-uncorrelated-independent gereğince bunlar bağımsızdır. $m > n$ için $D_n$ üzerinde $F_m = 0$ olduğundan $D_n$ üzerindeki değerler bir daha değişmez. Böylece @prop:brown-increments gereğince, dyadik noktalar üzerindeki $B$ limiti, bir Brown hareketinin sonlu boyutlu dağılımlarına sahiptir.

Adım 2: düzgün yakınsama. $n$ düzeyindeki çadırların iç kısımları ayrık olduğundan $\sup_t \lvert F_n(t) \rvert = 2^{-(n+1)/2} M_n$ olur; burada $M_n = \max_k \lvert Z_{n,k} \rvert$, $2^{n-1}$ değişkenin maksimumudur. $x = 2\sqrt{n}$ ile @prop:brown-gaussian-tail gereğince
$$ \mathbb{P}\big(M_n > 2\sqrt{n}\big) \le 2^{n-1} \cdot 2 \, \frac{\varphi(2\sqrt{n})}{2\sqrt{n}} = \frac{(2 e^{-2})^n}{2\sqrt{2\pi n}} . $$
$2e^{-2} < 1$ olduğundan bu sayıların toplamı sonludur. Borel ve Cantelli'nin birinci lemmasıyla (P1, @thm:borel-cantelli-first), hemen hemen kesin olarak yeterince büyük her $n$ için $M_n \le 2\sqrt{n}$ olur. O zaman yeterince büyük $n$ için $\sup_t \lvert F_n(t) \rvert \le 2\sqrt{n} \, 2^{-(n+1)/2}$ olur ve bu sınırların toplamı sonludur. Weierstrass M-testiyle (N3, @prop:nsp-m-test) seri düzgün yakınsar ve sürekli fonksiyonların toplamı süreklidir. Bunun bozulduğu sıfır ölçülü kümede $B = 0$ alın.

Adım 3: bütün zamanlar. $0 \le t_1 < \cdots < t_m \le 1$ olsun ve $j \to \infty$ iken $t_i^{(j)} \to t_i$ olacak şekilde dyadik noktalar seçin. Adım 1 gereğince $V_j = \big(B(t_i^{(j)})\big)_i$ vektörünün karakteristik fonksiyonu $\exp\big(-\frac12 \sum_{i,l} u_i u_l \min(t_i^{(j)}, t_l^{(j)})\big)$'dir. Yolların sürekliliği nedeniyle hemen hemen kesin olarak $V_j \to V = \big(B(t_i)\big)_i$ olur. Dolayısıyla $e^{i \langle u, V_j \rangle} \to e^{i \langle u, V \rangle}$ olur ve bu değişkenler $1$ ile sınırlıdır. Baskın yakınsaklık teoremi (N6, @thm:mct-dominated) $\mathbb{E} e^{i \langle u, V \rangle} = \exp\big(-\frac12 \sum_{i,l} u_i u_l \min(t_i, t_l)\big)$ eşitliğini verir. Yani $V \sim N(0, \Sigma)$ ve $\Sigma_{il} = \min(t_i, t_l)$'dir.
:::

$[0, \infty)$ aralığının tamamını elde etmek için $[0, 1]$ üzerinde bağımsız $B^{(0)}, B^{(1)}, \ldots$ kopyalarını alın ve $k$ bir tam sayı, $0 \le r < 1$ olmak üzere $t = k + r$ için şunu tanımlayın:
$$ B_t = B^{(0)}(1) + \cdots + B^{(k-1)}(1) + B^{(k)}(r) . $$
Yol süreklidir, çünkü her $k$ tam sayısında $B^{(k)}$ kopyası $0$'dan başlar. Herhangi bir bölüntünün parçaları üzerindeki artımlar bağımsız kopyaların artımlarının toplamıdır, bu yüzden @prop:brown-increments gereğince $B$ bir Brown hareketidir. Demek ki Brown hareketi vardır.

## Wiener ölçüsü

$C = C[0, \infty)$, $w : [0, \infty) \to \mathbb{R}$ sürekli fonksiyonlarının kümesi olsun ve $\mathcal{C}$, $w \mapsto w(t)$ koordinatlarının ürettiği σ-cebir olsun.

::: definition def:brown-wiener-measure (Wiener ölçüsü)
$(C, \mathcal{C})$ üzerinde, altında $X_t(w) = w(t)$ koordinat sürecinin bir Brown hareketi olduğu $\mathbb{W}$ olasılığına **Wiener ölçüsü** (Wiener measure) denir.
:::

Wiener ölçüsü vardır: her yolu sürekli olan bir $B$ Brown hareketi, $C$ içine bir $\omega \mapsto B(\omega)$ dönüşümü tanımlar. Her $B_t$ koordinatı bir rastgele değişken olduğundan dönüşüm ölçülebilirdir. Görüntü dağılımı bir Wiener ölçüsüdür. Wiener ölçüsü tektir de: $A$ Borel kümeleri olmak üzere $\{w : (w(t_1), \ldots, w(t_m)) \in A\}$ silindir kümeleri, $\mathcal{C}$'yi üreten bir π-sistemi oluşturur. İki Wiener ölçüsü silindirler üzerinde çakışır, dolayısıyla N6, @thm:salg-uniqueness gereğince $\mathcal{C}$ üzerinde de çakışır. $\mathcal{C}$ σ-cebiri, kompakt kümeler üzerinde düzgün yakınsaklık metriğinin Borel σ-cebiridir [@billingsley1999]. Bölüm 12'deki kanonik zincirde olduğu gibi $\Omega = C$ ve $B_t(w) = w(t)$ alabiliriz. Wiener bu ölçüyü 1923'te, ölçü teorisinin henüz bir olasılık diline sahip olmadığı bir dönemde kurdu [@wiener1923].

::: check chk:brown-levy
1. $P_1(t)$'yi $t = \frac12$ ve $t = \frac14$ noktalarında $Z_0$ ve $Z_{1,1}$ cinsinden yazın.
2. $\operatorname{Var} P_1(\frac14)$ değerini bulun ve $\frac14$ ile karşılaştırın. Eksik varyansı hangi düzey verir?
3. İspatın 2. adımı neden yalnızca her $Z_{n,k}$ için bir sınıra değil, $M_n$ maksimumu için bir sınıra ihtiyaç duyar?
:::

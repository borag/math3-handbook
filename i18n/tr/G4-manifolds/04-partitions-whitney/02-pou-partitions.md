---
title: Pürüzsüz birimin ayrışımları
source: content/G4-manifolds/04-partitions-whitney/02-pou-partitions.md
source_hash: "c8c538c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G1, birimin ayrışımlarını sürekli fonksiyonlardan kurdu: önce normal bir uzayın sonlu örtüleri için (@thm:ury-partition), sonra parakompakt uzaylar için (@thm:metz-partition). Pürüzsüz bir manifoldda fonksiyonların pürüzsüz olmasını isteriz. Böylece pürüzsüz nesnelerle çarpıldıklarında onları pürüzsüz tutarlar. Bu kısım, her pürüzsüz manifoldda ve her açık örtü için pürüzsüz birimin ayrışımlarının var olduğunu ispatlar.

## Tanım

$(U_\alpha)_{\alpha \in A}$, pürüzsüz bir $M$ manifoldunun açık örtüsü olsun. $A$ indis kümesi sonsuz, hatta sayılamaz olabilir. $M$'nin alt kümelerinden oluşan bir aile, $M$'nin her noktasının ailenin yalnızca sonlu sayıda üyesiyle kesişen bir komşuluğu olduğunda yerel sonludur (@def:metz-locally-finite).

::: definition def:pou-partition (Pürüzsüz birimin ayrışımı)
$(U_\alpha)_{\alpha \in A}$, pürüzsüz bir $M$ manifoldunun açık örtüsü olsun. $(U_\alpha)$ örtüsüne bağlı bir **pürüzsüz birimin ayrışımı** (smooth partition of unity), şu koşulları sağlayan pürüzsüz $\psi_\alpha \colon M \to [0, 1]$ fonksiyonlarının $(\psi_\alpha)_{\alpha \in A}$ ailesidir:

1. her $\alpha$ için $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$;
2. $(\operatorname{supp} \psi_\alpha)$ destekler ailesi yerel sonludur;
3. her $p \in M$ için $\sum_{\alpha \in A} \psi_\alpha(p) = 1$.
:::

::: lean def:pou-partition
:::

İkinci koşul gereğince her $p$ noktasının, sonlu sayıda $\psi_\alpha$ dışındaki hepsinin sıfır olduğu bir $W$ komşuluğu vardır. Bu yüzden üçüncü koşuldaki toplam $W$ üzerinde sonlu bir toplamdır ve yakınsaklık sorusu doğurmaz. Daha genel olarak, $U_\alpha$ üzerinde tanımlı herhangi pürüzsüz $f_\alpha$ fonksiyonları için, her terimin $U_\alpha$ dışında $0$ alındığı $\sum_\alpha \psi_\alpha f_\alpha$ toplamı, $W$ üzerinde pürüzsüz fonksiyonların sonlu bir toplamıdır. Dolayısıyla $M$ üzerinde pürüzsüzdür. Birimin ayrışımları parçaları bu yolla yapıştırır.

Birinci koşul, kapalı olan desteğin $U_\alpha$ içinde kalmasını ister. $\psi_\alpha$'nın $U_\alpha$ dışında $0$ olması gibi daha zayıf bir koşul yetmezdi. $\psi_\alpha f_\alpha$ fonksiyonu $U_\alpha$'nın kenarı yakınında pürüzsüz olmalıdır ve orada $f_\alpha$ sınırsız büyüyebilir.

## Kompakt bir tüketim

Varlık ispatı, $M$'yi sayılabilir çoklukta kompakt parçaya bölmenin bir yolunu gerektirir. @def:smf-smooth-manifold içindeki koşullar, yani Hausdorff olma ve ikinci sayılabilirlik, burada devreye girer.

::: lemma lem:pou-compact-exhaustion (Kompakt tüketim)
Her topolojik $M$ manifoldunun, her $j$ için $K_j \subseteq \operatorname{int} K_{j+1}$ olan ve $\bigcup_j K_j = M$ eşitliğini sağlayan $K_1, K_2, \dots$ kompakt kümeleri vardır.
:::

::: proof
Her $p$ noktasının bir $(U, \varphi)$ haritası ve $\varphi(p)$ çevresinde $\bar{B} \subseteq \varphi(U)$ olan bir $B$ yuvarı vardır. $\varphi^{-1}(\bar{B})$ kümesi kompakttır ve $M$ Hausdorff olduğundan kapalıdır. Dolayısıyla kapanışı kompakt olan açık kümeler topolojinin bir tabanını oluşturur. Sayılabilir bir tabanın her açık kümesi bu tür kümelerin birleşimidir. Bu yüzden ikinci sayılabilirlik sayesinde, kapanışları kompakt olan ve $M$'yi örten sayılabilir çoklukta $V_1, V_2, \dots$ açık kümesi seçebiliriz (sayılabilir tabanın, böyle bir kümenin içinde kalan her üyesi $V_i$'lerden biridir).

$K_1 = \bar{V}_1$ olsun. $K_j$ kurulmuş olsun. Bu küme kompakttır ve $V_i$'lerle örtülür, dolayısıyla bir $m$ için $K_j \subseteq V_1 \cup \dots \cup V_m$ olur ve $m \ge j + 1$ alabiliriz. $K_{j+1} = \bar{V}_1 \cup \dots \cup \bar{V}_m$ olsun. Bu küme kompakttır, içi $V_1 \cup \dots \cup V_m \supseteq K_j$ kümesini içerir ve $V_{j+1}$'i de içerir. Böylece $K_j$'lerin birleşimi her $V_i$'yi içerir ve $M$'ye eşittir.
:::

::: lean lem:pou-compact-exhaustion
:::

$\mathbb{R}^n$ üzerinde $K_j = \bar{B}_j$ kapalı yuvarları kompakt bir tüketimdir. Kompakt bir manifoldda tüm $j$ için $K_j = M$ alabiliriz. G1'in uzun doğrusunun (@prop:metz-long-line) kompakt tüketimi yoktur, çünkü onun her kompakt kümesi sayılabilir bir başlangıç parçasında kalır.

## Varlık

::: theorem thm:pou-partition-exists (Pürüzsüz birimin ayrışımlarının varlığı)
$M$ pürüzsüz bir manifold ve $(U_\alpha)_{\alpha \in A}$, $M$'nin bir açık örtüsü olsun. O zaman $(U_\alpha)$ örtüsüne bağlı bir $(\psi_\alpha)_{\alpha \in A}$ pürüzsüz birimin ayrışımı vardır.
:::

::: proof
@lem:pou-compact-exhaustion ile bir $(K_j)$ kompakt tüketimi alın ve $K_0 = K_{-1} = \varnothing$ koyun. $j \ge 0$ için şu kümeleri tanımlayın:
$$ A_j = K_{j+1} \setminus \operatorname{int} K_j , \qquad W_j = \operatorname{int} K_{j+2} \setminus K_{j-1} . $$
$A_j$ halkası, $K_{j+1}$'in kapalı bir alt kümesi olarak kompakttır ve $W_j$ açık kümesinde yer alır. Halkalar $M$'yi örter: $p \in M$ için $p \in K_{j+1}$ olan en küçük $j$'yi alın. O zaman $p \notin K_j$, yani $p \in A_j$.

$j$'yi sabitleyin. Her $p \in A_j$ için $p \in U_{\alpha(p)}$ olacak şekilde bir $\alpha(p)$ indisi seçin. @lem:tgt-bump gereğince, $p$'nin bir $V_p$ açık komşuluğunda $1$ olan ve desteği $U_{\alpha(p)} \cap W_j$ kümesinin kompakt bir alt kümesinde bulunan pürüzsüz bir $\beta_p \colon M \to [0, 1]$ vardır. $V_p$ kümeleri kompakt $A_j$ kümesini örter, dolayısıyla sonlu sayıda tanesi örter. Bütün $j$ değerleri için karşılık gelen fonksiyonları bir araya getirin ve $\beta_1, \beta_2, \dots$ diye numaralandırın. $\beta_k$ fonksiyonunun indisi $\alpha(k)$ olsun.

$\beta_k$'lerin destekleri yerel sonludur. Bir $p$ noktası bir $i$ için $\operatorname{int} K_{i+1}$ açık kümesinde yer alır. $j$. aşamadan bir fonksiyonun desteği $W_j \subseteq M \setminus K_{j-1}$ içindedir ve bu küme, $j - 1 \ge i + 1$ olduğunda $\operatorname{int} K_{i+1}$ ile kesişmez. Dolayısıyla $p$'nin bu komşuluğuyla yalnızca $j \le i + 1$ aşamaları kesişir ve her aşamada sonlu sayıda fonksiyon vardır.

Böylece $\beta = \sum_k \beta_k$, $M$ üzerinde pürüzsüz bir fonksiyondur. Her yerde pozitiftir: her $p$ bir $A_j$ halkasında, dolayısıyla $\beta_q = 1$ olan bir $V_q$ kümesinde yer alır. Şunu tanımlayın:
$$ \psi_\alpha = \frac{1}{\beta} \sum_{k \, : \, \alpha(k) = \alpha} \beta_k , $$
burada $\alpha(k) = \alpha$ olan hiçbir $k$ yoksa bu fonksiyon $0$'dır. Her $\psi_\alpha$ pürüzsüzdür, değerleri $[0, 1]$ içindedir ve $\sum_\alpha \psi_\alpha = \beta/\beta = 1$ olur. Yerel sonlu bir kapalı küme ailesinin birleşimi kapalıdır. Bu yüzden $\psi_\alpha$'nın desteği, $\alpha(k) = \alpha$ olan $\beta_k$'lerin desteklerinin birleşiminde yer alır ve bu birleşim $U_\alpha$ içindedir. Son olarak, $\beta_k$'lerin yalnızca sonlu sayıda desteğiyle kesişen bir $p$ komşuluğu, $\psi_\alpha$'ların da yalnızca sonlu sayıda desteğiyle kesişir.
:::

::: lean thm:pou-partition-exists
:::

Son adım, $k$ ile indislenen sayılabilir bir aileyi, örtü ile indislenen bir aileye yeniden gruplar. $\beta_k$'lerin destekleri kompakttır ama $\psi_\alpha$'ların destekleri kompakt olmak zorunda değildir. Kompakt bir manifoldun sonlu bir örtüsü için ispat sonlu sayıda fonksiyon verir.

Teorem ayrıca pürüzsüz bir manifoldun parakompakt olduğunu da gösterir: bir açık örtü verildiğinde $\{ \psi_\alpha > 0 \}$ açık kümeleri yerel sonlu bir açık inceltme oluşturur. Bu, Bölüm 1'deki, sayılabilir tabanlı bir manifoldun parakompakt olduğu ifadesidir; ardından @thm:metz-partition sürekli birimin ayrışımlarını verir. Yukarıdaki ispat @thm:metz-partition teoremini kullanmaz, çünkü pürüzsüz fonksiyonlara ihtiyaç duyar ve onları doğrudan kurar.

## Çember ve küre üzerinde birimin ayrışımları

$S^1$ üzerinde noktaları $\theta$ açılarıyla yazarız. $\theta$ ve $c$ açılı noktalar arasındaki açıya $d(\theta, c) \in [0, \pi]$ deriz. $k = 1, 2, 3$ için $c_k = 2\pi (k - 1)/3$ olsun ve $U_k$, $d(\theta, c_k) < 1.4$ olan noktaların açık yayı olsun. $1.4 > \pi/3$ olduğundan üç yay, @fig:pou-opening içindeki gibi çemberi örter. Resimdeki birimin ayrışımının hesabı, her yay için bir tümsekle, yukarıdaki ispatı izler.

::: algorithm alg:pou-partition (Çemberde bir birimin ayrışımı)
Girdi: üç yayın $c_1, c_2, c_3$ merkezleri, $r > \pi/3$ ve $w < \pi$ olmak üzere $0 < r < R < w$ yarıçapları ve test noktalarının sayısı $m$.

1. $k = 1, 2, 3$ için $\beta_k(\theta) = h\big( (R^2 - d(\theta, c_k)^2)/(R^2 - r^2) \big)$ olsun. Burada $h$, @eq:pou-step ile verilen basamaktır.
2. $\beta = \beta_1 + \beta_2 + \beta_3$ ve $\psi_k = \beta_k/\beta$ olsun.
3. $\theta_i = 2\pi i/m$, $i = 0, \dots, m - 1$ açılarında $\max_i \lvert \psi_1 + \psi_2 + \psi_3 - 1 \rvert$ hatasını hesaplayın ve $d(\theta_i, c_k) \ge R$ olduğunda her zaman $\psi_k(\theta_i) = 0$ olduğunu kontrol edin.

Çıktı: üç $\psi_k$ fonksiyonu, toplamın en büyük hatası ve desteklerin kontrol sonucu.
:::

$\beta_k$ fonksiyonu pürüzsüzdür: $d(\theta, c_k)^2 = (\theta - c_k)^2$, uygun bir $\theta$ seçimiyle $d < R$ olan açıların yakınında pürüzsüzdür. $d \ge R$ olan açıların yakınında, $c_k$'nin karşısındaki, $d$'nin pürüzsüz olmadığı nokta dâhil, $\beta_k = 0$ olur. Ayrıca $d(\theta, c_k) \le r$ olan yerde $\beta_k = 1$ olur ve $r > \pi/3$ olduğundan bu üç kapalı yay çemberi örter. Dolayısıyla $\beta \ge 1$ olur ve 2. adım hiçbir zaman $0$'a bölmez. $\psi_k$'nin desteği $d(\theta, c_k) \le R$ kapalı yayıdır ve $R < 1.4$ olduğunda $U_k$ içindedir. `examples/G4/whitney` paketi algoritmayı $r = 1.1$, $R = 1.3$ ve $w = 1.4$ ile çalıştırır.

```go file=examples/G4/whitney/partition.go region=partition
// Flat is the function g(t) = exp(-1/t) for t > 0 and 0 for t <= 0, smooth with all derivatives 0 at 0.
func Flat(t float64) float64 {
    if t <= 0 {
        return 0
    }
    return math.Exp(-1 / t)
}

// Step is the smooth step h(t) = g(t)/(g(t) + g(1 - t)): 0 for t <= 0, 1 for t >= 1, increasing in between.
func Step(t float64) float64 {
    a, b := Flat(t), Flat(1-t)
    return a / (a + b)
}

// AngleDist returns the angle in [0, pi] between the points of the circle with the angles s and t.
func AngleDist(s, t float64) float64 {
    d := math.Mod(math.Abs(s-t), 2*math.Pi)
    if d > math.Pi {
        d = 2*math.Pi - d
    }
    return d
}

// Arcs is a cover of the circle by open arcs of half-width W about the angles C, with bumps that are 1 within the
// angle R1 of their centre and 0 beyond the angle R2, where R1 < R2 < W.
type Arcs struct {
    C         []float64
    R1, R2, W float64
}

// Bump returns the bump beta_k(t) = h((R2^2 - d^2)/(R2^2 - R1^2)) of the arc k, with d the angle to its centre.
func (a Arcs) Bump(k int, t float64) float64 {
    d := AngleDist(t, a.C[k])
    return Step((a.R2*a.R2 - d*d) / (a.R2*a.R2 - a.R1*a.R1))
}

// Partition returns the values psi_k(t) = beta_k(t) / sum_j beta_j(t) of the partition of unity at the angle t.
func (a Arcs) Partition(t float64) []float64 {
    psi := make([]float64, len(a.C))
    sum := 0.0
    for k := range a.C {
        psi[k] = a.Bump(k, t)
        sum += psi[k]
    }
    for k := range psi {
        psi[k] /= sum
    }
    return psi
}

// Check evaluates the partition at m equally spaced angles. It returns the largest error |sum_k psi_k - 1| and
// whether each psi_k vanishes at the test angles at least R2 away from its centre, so outside its arc.
func (a Arcs) Check(m int) (maxErr float64, supportsOK bool) {
    supportsOK = true
    for i := 0; i < m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        psi := a.Partition(t)
        sum := 0.0
        for k, p := range psi {
            sum += p
            if AngleDist(t, a.C[k]) >= a.R2 && p != 0 {
                supportsOK = false
            }
        }
        maxErr = math.Max(maxErr, math.Abs(sum-1))
    }
    return maxErr, supportsOK
}

// ThreeArcs is the cover of the chapter: centres 0, 2pi/3, 4pi/3, with R1 = 1.1, R2 = 1.3 and W = 1.4.
func ThreeArcs() Arcs {
    return Arcs{C: []float64{0, 2 * math.Pi / 3, 4 * math.Pi / 3}, R1: 1.1, R2: 1.3, W: 1.4}
}
```

$S^1$ üzerinde toplamın hatası, kayan noktalı sayıların yuvarlama hatasıdır ve yaklaşık $10^{-16}$'dır: $\sum \psi_k = 1$ özdeşliği, 2. adımın cebirinde tam olarak geçerlidir.

$S^2$ üzerinde, Bölüm 1'in $\varphi_N$ ve $\varphi_S$ stereografik haritalarının tanım kümeleri $U_N = S^2 \setminus \{ N \}$ ve $U_S = S^2 \setminus \{ S \}$'dir. Şu fonksiyonları tanımlayın:
$$ \psi_S(x, y, z) = h(2z + 1) , \qquad \psi_N(x, y, z) = h(-2z) . $$ {#eq:pou-sphere-partition}
@lem:pou-step gereğince $\psi_S + \psi_N = h(2z + 1) + h\big( 1 - (2z + 1) \big) = 1$ olur. $\psi_S$ fonksiyonu $z \le -1/2$ olan yerde $0$'dır, dolayısıyla desteği $U_S$ içindedir. $\psi_N$ fonksiyonu $z \ge 0$ olan yerde $0$'dır, dolayısıyla desteği $U_N$ içindedir. Böylece $(\psi_N, \psi_S)$, $(U_N, U_S)$ örtüsüne bağlı pürüzsüz bir birimin ayrışımıdır. @fig:pou-sphere-partition iki fonksiyonu gölgelendirir.

::: figure fig:pou-sphere-partition {fig=g4-pou-sphere-partition width=1.0}
$S^2$ üzerinde @eq:pou-sphere-partition birimin ayrışımı. (a) $\psi_S(x, y, z) = h(2z + 1)$ fonksiyonu; $1$ olduğu yerde tam renkli, $0$ olduğu yerde soluk gösterilir. Güney kutbu $S$ çevresindeki $z \le -1/2$ başlığında sıfırdır. (b) $\psi_N = 1 - \psi_S$ fonksiyonu; üst yarım kürede sıfırdır. Her destek bir kutbu dışarıda bırakır, dolayısıyla bir stereografik haritanın tanım kümesinde yer alır.
:::

$S^2$ üzerindeki bir $f$ fonksiyonu artık $\psi_N f$ ile $\psi_S f$ toplamıdır. Birincisi, desteğinin tamamını gören $\varphi_N$ haritasında, ikincisi $\varphi_S$ haritasında yaşar. Manifoldlar üzerindeki birçok ispat bu ayrımla başlar: bir önermeyi desteği tek bir haritada olan fonksiyonlar için ispatlayın ve toplayın.

::: check chk:pou-partitions
1. $\mathbb{R}$ üzerinde $U_1 = (-\infty, 1)$ ve $U_2 = (-1, \infty)$ örtüsü için, $h$ basamağıyla bu örtüye bağlı bir pürüzsüz birimin ayrışımı yazın.
2. $\mathbb{R}^2$ içindeki $\{ \lVert \mathbf{x} \rVert < 1 \}$ açık diski için bir kompakt tüketim verin.
3. $S^1$ üzerinde, $S^1 \setminus \{ (1, 0) \}$ yayı ile $\{ (1, 0) \}$ kümesinden oluşan örtüye bağlı bir pürüzsüz birimin ayrışımı neden bulunamaz?
:::

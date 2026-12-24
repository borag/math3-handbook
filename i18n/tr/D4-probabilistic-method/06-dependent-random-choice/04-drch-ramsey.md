---
title: "Seyrek iki parçalı çizgelerin Ramsey sayıları"
source: content/D4-probabilistic-method/06-dependent-random-choice/04-drch-ramsey.md
source_hash: "2cad0e89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D1 Bölüm 14, $R(s, t)$ [[ramsey-number|Ramsey sayısını]] tam çizgeler için tanımladı (@def:ramsey-number). Aynı soru her $H$ çizgesi için anlamlıdır. $K_N$ [[complete-graph|tam çizgesinin]] ayrıtlarının her [[edge-coloring|2-boyamasında]] $H$'nin tek renkte bir kopyası bulunması için $N$ ne kadar büyük olmalıdır?

::: definition def:drch-graph-ramsey (Bir çizgenin Ramsey sayısı)
$H$ bir çizge olsun. $K_N$'nin ayrıtlarının kırmızı ve maviyle her boyamasında $H$'nin [[monochromatic|tek renkli]] bir kopyası bulunmasını sağlayan en küçük pozitif $N$ tam sayısına, $H$ için **çizgenin Ramsey sayısı** (Ramsey number of a graph) denir ve bu sayı $r(H)$ ile gösterilir. Tek renkli bir kopya, $K_N$'nin, $H$ ile izomorf olan ve bütün ayrıtları aynı renkte olan bir [[subgraph|alt çizgesidir]].
:::

::: lean def:drch-graph-ramsey
:::

$H$'nin $k$ köşesi olsun. O zaman $H$, $K_k$'nin bir alt çizgesidir, bu yüzden $r(H) \le R(k, k)$ olur ve $r(H)$, @thm:ramsey-finite gereğince vardır. Ayrıca $K_{k-1}$'in köşeleri çok az olduğundan $r(H) \ge k$'dir. Tam çizge için $r(K_k) = R(k, k)$'dir ve @thm:erdos-lower-bound gereğince $R(k, k) > 2^{k/2}$'dir. Demek ki $r(H)$, $H$'nin köşe sayısına göre üstel olabilir.

Seyrek çizgeler için durum farklıdır. Burr ve Erdős [@burrerdos1975], $n$ köşeli ve en büyük derecesi $\Delta$ olan her $H$ çizgesi için $r(H) \le c(\Delta) \, n$ olduğu sanısını ortaya koydu; burada $c(\Delta)$ yalnızca $\Delta$'ya bağlıdır. Chvátal, Rödl, Szemerédi ve Trotter bunu ispatladı ve bir $c > 0$ sabiti için bazı iki parçalı çizgeler $c(\Delta) \ge 2^{c \Delta}$ olmasını gerektirir [@foxsudakov2011, Kısım 6]. İki parçalı çizgeler için bağımlı rastgele seçim $2^{c \Delta} n$ biçiminde bir sınır verir.

::: theorem thm:drch-ramsey-bipartite (Sınırlı dereceli iki parçalı çizgeler) {lean="none: rests on dependent random choice for colorings and an embedding; the proof is long"}
$H$, $n$ köşeli ve en büyük derecesi $\Delta \ge 1$ olan iki parçalı bir çizge olsun. O zaman
$$ r(H) \le \Delta \, 2^{\Delta + 3} \, n \le 2^{2 \Delta + 3} \, n . $$
:::

İspat Fox ve Sudakov'a aittir [@foxsudakov2009]; burada [@foxsudakov2011, Teorem 6.1 ve Sonuç 6.2] içindeki biçimiyle verilir. Yoğun çizgeler üzerine bir önermeyi ispatlar ve ayrıtı daha çok olan renk teoremi verir.

::: proof
$d = \Delta$ yazın. $H$'nin bir ayrıtı olduğundan $n \ge 2$'dir. Aşağıdaki iddiayı ispatlıyoruz. $0 < \varepsilon \le 1$ olsun ve $G$, $N \ge 8d \, \varepsilon^{-d} n$ köşeli ve en az $\varepsilon \binom{N}{2}$ ayrıtlı bir çizge olsun. O zaman $G$, $H$'yi içerir.

$K_N$'nin, $N \ge d \, 2^{d+3} n$ olan bir boyamasında bir rengin en az $\frac{1}{2} \binom{N}{2}$ ayrıtı vardır. $\varepsilon = 1/2$ ile iddia $N \ge 8d \, 2^d n = d \, 2^{d+3} n$ olmasını gerektirir, dolayısıyla bu renk $H$'yi içerir. Ayrıca $d \le 2^d$'dir ve bu, ikinci sınırı verir.

*Adım 1: az sayıda kötü kümesi olan bir küme.* $\varepsilon_1 = (1 - 1/N) \, \varepsilon$ olsun. $G$'nin ortalama derecesi en az $\varepsilon (N - 1) = \varepsilon_1 N$'dir. $N \ge 16 d$ olduğundan $(1 - 1/N)^d \ge 1 - d/N > 1/2$, dolayısıyla $\varepsilon_1^d N > \varepsilon^d N / 2 \ge 4dn$ olur.

$G$'nin $d$ köşesini düzgün dağılımla rastgele, bağımsız olarak ve tekrarla seçin ve $A$, bunların ortak komşuluğu olsun. @thm:drch-lemma teoreminin ispatındaki gibi $\mathbb{E} \lvert A \rvert \ge \varepsilon_1^d N$ olur. $d$ köşeli bir $S$ kümesine, $\lvert N(S) \rvert < n$ ise *kötü* deyin ve $Z$, $A$'nın içindeki kötü kümelerin sayısı olsun. @eq:drch-subset gereğince
$$ \mathbb{E}[Z] \le \binom{N}{d} \left( \frac{n}{N} \right)^d \le \frac{n^d}{d!} . $$
$\mu = (\mathbb{E} \lvert A \rvert)^d$ olsun. Önce $\mathbb{E}[Z] > 0$ olduğunu varsayalım. $z \mapsto \max(z, 0)^d$ fonksiyonu dışbükeydir, bu yüzden Jensen eşitsizliği $\mathbb{E} \lvert A \rvert^d \ge \mu$ verir. Demek ki
$$ \mathbb{E} \left[ \lvert A \rvert^d - \frac{\mu \, Z}{2 \, \mathbb{E}[Z]} - \frac{\mu}{2} \right] \ge \mu - \frac{\mu}{2} - \frac{\mu}{2} = 0 . $$
Değeri en az 0 olan bir seçimi sabitleyin. O zaman $\lvert A \rvert^d \ge \mu / 2$ ve $Z \le 2 \lvert A \rvert^d \, \mathbb{E}[Z] / \mu$ olur. $\mathbb{E}[Z] = 0$ ise her zaman $Z = 0$'dır ve $\lvert A \rvert \ge \mathbb{E} \lvert A \rvert$ olan bir seçimi sabitleriz.

Her iki durumda da $\lvert A \rvert \ge 2^{-1/d} \, \mathbb{E} \lvert A \rvert \ge \varepsilon_1^d N / 2 > 2dn$ olur. Ayrıca $\mu \ge (\varepsilon_1^d N)^d$ ve $n / (\varepsilon_1^d N) < 1/(4d)$ ile
$$ Z \le \frac{2 \lvert A \rvert^d n^d}{d! \, (\varepsilon_1^d N)^d} < \frac{2 \lvert A \rvert^d}{d! \, (4d)^d} . $$
$u = \lvert A \rvert$ olsun. $u > 2(d - 1)$ olduğundan $1 \le i \le d - 1$ olan her $u - i$ çarpanı $u/2$'den büyüktür. Demek ki $u^d \le 2^{d-1} d! \binom{u}{d}$ ve $Z < (2d)^{-d} \binom{u}{d}$ olur.

Demek ki $G$'nin, $u > 2dn \ge 4d$ köşeli ve $d$ köşeli kümelerinden $(2d)^{-d} \binom{u}{d}$'den azı kötü olan bir $U = A$ kümesi vardır.

*Adım 2: iyi kümeler.* $\lvert S \rvert = j \le d$ olan $S \subseteq U$ için $\beta(S)$, $U$'daki, $S$'yi içeren kötü $d$-kümelerin sayısı olsun. Şu sağlanıyorsa $S$'ye *iyi* deyin:
$$ \beta(S) < (2d)^{j - d} \binom{u}{d - j} . $$
Boş küme, Adım 1 gereğince iyidir. $d$ köşeli iyi bir küme için $\beta(S) < 1$'dir, bu yüzden küme kötü değildir ve en az $n$ ortak komşusu vardır.

$S$ iyi ve $j < d$ olsun; $k = d - j$ olsun. $U$'daki, $S$'yi içeren $d$-kümelerin sayısı $\binom{u - j}{k}$'dir. $u > 3d - 1$ olduğundan
$$ \frac{\binom{u - j}{k}}{\binom{u}{k}} = \prod_{i = 0}^{k - 1} \left( 1 - \frac{j}{u - i} \right) $$
içindeki her çarpan $1/2$'den büyüktür. Demek ki $\binom{u-j}{k} > 2^{-k} \binom{u}{k} \ge (2d)^{-k} \binom{u}{k} > \beta(S)$ olur. $S$'yi içeren ve kötü olmayan bir $d$-küme vardır ve $N(S)$, onun ortak komşuluğunu içerir. Demek ki her iyi kümenin en az $n$ ortak komşusu vardır.

Yine $S$ iyi, $j < d$ ve $k = d - j$ olsun. $B_S$, $S \cup \{v\}$'nin iyi olmadığı $v \in U \setminus S$'lerin kümesi olsun. $S$'yi içeren her kötü $d$-kümenin $S$'nin dışında $k$ köşesi vardır, bu yüzden $\sum_{v \in U \setminus S} \beta(S \cup \{v\}) = k \, \beta(S)$ olur. Her $v \in B_S$ toplama en az $(2d)^{1 - k} \binom{u}{k - 1}$ ekler. $\binom{u}{k} / \binom{u}{k-1} = (u - k + 1)/k$ ile
$$ \lvert B_S \rvert < \frac{k \, (2d)^{-k} \binom{u}{k}}{(2d)^{1 - k} \binom{u}{k - 1}} = \frac{u - k + 1}{2d} \le \frac{u}{2d} . $$

*Adım 3: gömme.* $V_1$ ve $V_2$, $H$'nin parçaları olsun ve $V_1$'i $w_1, \dots, w_p$ olarak sıralayın. $w_1, \dots, w_p$'yi, birebir bir $f$ dönüşümüyle, birer birer $U$'nun içine gönderiyoruz. Şu kuralı koruyoruz: her $w \in V_2$ için, $w$'nin şimdiye kadar gömülen komşularının $f(N(w) \cap \{w_1, \dots, w_i\})$ görüntüsü iyidir. Başlangıçta her görüntü $\emptyset$'dir ve $\emptyset$ iyidir.

$i$ adımında $w \in V_2$, $w_i$'nin bir komşusu olsun. Onun $S_w = f(N(w) \cap \{w_1, \dots, w_{i-1}\})$ kümesi iyidir ve $d$'den az köşesi vardır, çünkü $w_i$, $w$'nin bu listenin dışındaki bir komşusudur. $f(w_i)$'yi $U$'da, kullanılmış $i - 1$ köşenin dışında ve böyle her $w$ için $B_{S_w}$'nin dışında seçiyoruz. $w_i$'nin en çok $d$ komşusu olduğundan $u/2 + i$'den az köşe dışlanır. Ayrıca $u/2 > dn \ge n > i$'dir, bu yüzden $u$'dan az köşe dışlanır ve bir seçim vardır. O zaman her yeni $S_w \cup \{f(w_i)\}$ görüntüsü iyidir ve öteki görüntüler değişmez.

$p$ adımından sonra, her $w \in V_2$ için $f(N(w))$ kümesi iyidir, dolayısıyla en az $n$ ortak komşusu vardır. $w$'nin komşusu yoksa $f(N(w)) = \emptyset$ ve $N(\emptyset) = V(G)$'dir. $V_2$'nin köşelerini birer birer alın ve her $w$'yi $N(f(N(w)))$'nin kullanılmamış bir köşesine gönderin. Her seferinde $n$'den az köşe kullanılmıştır, bu yüzden bu mümkündür. $H$'nin her ayrıtı $V_1$'i $V_2$'ye bağlar ve $G$'nin bir ayrıtına gider. Demek ki $G$, $H$'yi içerir.
:::

Adım 1, @thm:drch-lemma ile aynı rastgele $A$ kümesini seçer, ama kötü kümelerin sayısı $U$'nun köşelerinin sayısını aşabilir, bu yüzden hepsi yok edilemez. Adım 3, gömmeyi onların çevresinden dolaştırır.

@fig:drch-ramsey bu ifadeyi, 8 köşeli ve en büyük derecesi 3 olan iki parçalı bir çizge olan $Q_3$ küpü için gösterir.

::: figure fig:drch-ramsey {fig=d4-drch-ramsey width=1}
(a) $K_{10}$'un 45 ayrıtının rastgele bir boyaması (tohum 1); 23 ayrıt düz, 22 ayrıt kesiklidir. (b) Kesikli renkte, 10 köşenin 8'i üzerinde, bir aramayla bulunan tek renkli bir $Q_3$. Bir boyama $r(Q_3) \le 10$ olduğunu ispatlamaz ve teorem tek renkli bir $Q_3$'ü yalnızca $N \ge 1536$ için garanti eder.
:::

## Küplerin Ramsey sayıları

$Q_d$ [[hypercube-graph|hiperküpünün]] köşeleri, uzunluğu $d$ olan $2^d$ ikili kelimedir. İki kelime, tam olarak bir yerde farklı olduklarında komşudur (@def:graph-hypercube). Her köşenin derecesi $d$'dir. 1'lerinin sayısı çift sayı olan kelimeler bir parçayı, ötekiler ikinci parçayı oluşturur, dolayısıyla $Q_d$ iki parçalıdır. @fig:drch-cube, $Q_3$ ve $Q_4$'ü gösterir.

::: figure fig:drch-cube {fig=d4-drch-cube width=1}
$Q_3$ ve $Q_4$ küpleri; ağırlığı çift sayı olan kelimeler vurgu renginde, ağırlığı tek sayı olan kelimeler mürekkep rengindedir. (a) $Q_3$'ün 4'erli parçalarda 8 köşesi ve 12 ayrıtı vardır. (b) $Q_4$'ün 8'erli parçalarda 16 köşesi ve 32 ayrıtı vardır.
:::

::: corollary cor:drch-cube (Küplerin Ramsey sayıları) {lean="none: rests on thm:drch-ramsey-bipartite"}
Her $d \ge 1$ için
$$ r(Q_d) \le d \, 2^{2d + 3} . $$
:::

::: proof
$Q_d$ küpü, $n = 2^d$ köşeli ve en büyük derecesi $d$ olan iki parçalı bir çizgedir. @thm:drch-ramsey-bipartite gereğince $r(Q_d) \le d \, 2^{d+3} \, 2^d = d \, 2^{2d + 3}$ olur.
:::

$Q_3$ için sınır $3 \cdot 2^9 = 1536$, $Q_4$ için $4 \cdot 2^{11} = 8192$'dir. Temel lemma, $t = 3d/2$ rastgele köşeyle $r(Q_d) \le 2^{3d}$ verir [@foxsudakov2011, Teorem 3.4] ve bu, @exr:drch-cube-basic alıştırmasıdır.

$Q_d$'nin köşe sayısı $2^d$'dir, dolayısıyla $r(Q_d) \ge 2^d$ olur. Burr ve Erdős, bir $c$ sabiti için $r(Q_d) \le c \, 2^d$ olduğu sanısını ortaya koydu. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı, bir ispat verdiğini öne sürüyor [@openai2026z]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Sonuç $r(Q_d) \le 2^{2d + 3 + \log_2 d}$ verir, dolayısıyla üs, sanıdaki üssün yaklaşık iki katıdır.

::: check chk:drch-ramsey
1. $r(H) \ge \lvert V(H) \rvert$ neden her $H$ çizgesi için geçerlidir?
2. İspatın Adım 3'ünde, $w_i$, $w$'nin bir komşusu olduğunda her $S_w$ kümesinin neden $d$'den az köşesi vardır?
3. $2^{3d}$ sınırı hangi $d$'ler için $d \, 2^{2d+3}$'ten daha iyidir ve $Q_{10}$ için hangisi daha iyidir?
:::

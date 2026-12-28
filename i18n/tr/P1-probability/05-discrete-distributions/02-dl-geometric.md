---
title: Geometrik ve negatif binom
source: content/P1-probability/05-discrete-distributions/02-dl-geometric.md
source_hash: "92a095c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir masa oyununda ancak bir altı attıktan sonra başlayabilirsiniz. Altı kez zar attınız ve hiç altı gelmedi. Şimdi altı gelmesi gerekir mi? Birçok oyuncu öyle hisseder. Bu kısım, hissin kesin bir anlamda yanlış olduğunu gösterir: kalan bekleyişin dağılımı, baştan başlayan bekleyişin dağılımıyla aynıdır. Bekleyişin dağılımı geometriktir ve belleksizlik onun belirleyici özelliğidir.

## İlk başarı

Başarı olasılığı $p$ olan bağımsız denemeler yapın, $0 < p \le 1$ olsun ve $T$ ilk başarının geldiği denemenin sırası olsun. $\{T = n\}$ olayı, $1, \ldots, n - 1$ denemelerinde başarısızlık ve $n$'inci denemede başarı ister. Bağımsızlık gereği olasılığı $(1 - p)^{n-1} p$ olur. Bölüm 2, $T$'nin 1 olasılıkla sonlu olduğunu gösterdi (@sec:cp-first-head).

::: definition def:geometric (Geometrik dağılım)
$0 < p \le 1$ olsun. $T$ rastgele değişkeni şu eşitliği sağlasın:
$$ \mathbb{P}(T = n) = (1 - p)^{n - 1} p , \qquad n = 1, 2, 3, \ldots $$
O zaman $T$ rastgele değişkeni $p$ parametreli **geometrik dağılım**a (geometric distribution) sahiptir deriz. Bunu $T \sim \operatorname{Geom}(p)$ diye yazarız.
:::

::: lean def:geometric
:::

Olasılıklar, oranı $1 - p$ olan bir geometrik dizi oluşturur, adı da buradan gelir. Toplamları, @eq:ser-geometric geometrik serisine göre $p / (1 - (1 - p)) = 1$ olur. Kuyruğun da basit bir biçimi vardır: $T > n$, ilk $n$ denemenin hepsinin başarısız olması demektir, bu yüzden şu eşitlik geçerlidir:
$$ \mathbb{P}(T > n) = (1 - p)^n , \qquad n = 0, 1, 2, \ldots $$ {#eq:dl-geometric-tail}

::: proposition prop:dl-geometric-mean-variance (Geometrik dağılımın ortalaması ve varyansı)
$T \sim \operatorname{Geom}(p)$ ise $\mathbb{E}[T] = \dfrac{1}{p}$ ve $\operatorname{Var}(T) = \dfrac{1 - p}{p^2}$ olur.
:::

::: proof
$q = 1 - p$ olsun. Kuyruk formülüne (@prop:tail-formula) ve @eq:dl-geometric-tail denklemine göre şu bulunur:
$$ \mathbb{E}[T] = \sum_{n \ge 1} \mathbb{P}(T \ge n) = \sum_{n \ge 1} q^{n-1} = \frac{1}{1 - q} = \frac1p . $$
Varyans için $\sum_{n \ge 0} x^n = (1 - x)^{-1}$ kuvvet serisinin $(-1, 1)$ üzerinde terim terim iki kez türevini alın (@thm:power-series-differentiable): $\sum_{n \ge 2} n(n-1) x^{n-2} = 2 (1 - x)^{-3}$. $x = q$ alınırsa şu bulunur:
$$ \mathbb{E}[T(T-1)] = \sum_{n \ge 2} n(n-1) q^{n-1} p = pq \cdot \frac{2}{p^3} = \frac{2q}{p^2} . $$
Böylece $\operatorname{Var}(T) = \mathbb{E}[T(T-1)] + \mathbb{E}[T] - \mathbb{E}[T]^2 = \frac{2q}{p^2} + \frac{p}{p^2} - \frac{1}{p^2} = \frac{q}{p^2}$ olur, çünkü $2q + p - 1 = q$. $p = 1$ için iddianın iki tarafı da 1 ve 0'dır.
:::

::: lean prop:dl-geometric-mean-variance
:::

Hilesiz bir zar ilk altı için ortalama 6 atış ister ve bekleyişin standart sapması $\sqrt{30} \approx 5.5$ atıştır. Yayılım büyüktür: @eq:dl-geometric-tail denklemine göre 12 atışta hiç altı gelmeme şansı $(\frac56)^{12} \approx 0.11$'dir.

## Bellek yok

Şimdi masa oyununa dönelim. İlk $m$ atışta altı gelmediği bilindiğinde, sonraki $n$ atışta da gelmeme şansı nedir?

::: definition def:memoryless (Belleksiz)
$\{1, 2, 3, \ldots\}$ kümesinden değer alan bir $T$ rastgele değişkeni, $\mathbb{P}(T > m) > 0$ olan bütün $m, n \ge 0$ tam sayıları için şu eşitliği sağlasın:
$$ \mathbb{P}(T > m + n \mid T > m) = \mathbb{P}(T > n) $$
O zaman $T$'ye **belleksiz** (memoryless) denir.
:::

::: lean def:memoryless
:::

::: theorem thm:geometric-memoryless (Geometrik dağılımın belleği yoktur)
$0 < p < 1$ olmak üzere $T \sim \operatorname{Geom}(p)$ ise $T$ belleksizdir. Üstelik $m \ge 0$ için, $T > m$ verildiğinde $T - m$'nin koşullu dağılımı yine $\operatorname{Geom}(p)$'dir.
:::

::: proof
$q = 1 - p$ olsun. $\{T > m + n\}$ olayı $\{T > m\}$ içinde yer alır, bu yüzden @eq:dl-geometric-tail denklemine göre şu bulunur:
$$ \mathbb{P}(T > m + n \mid T > m) = \frac{\mathbb{P}(T > m + n)}{\mathbb{P}(T > m)} = \frac{q^{m+n}}{q^m} = q^n = \mathbb{P}(T > n) . $$
İkinci iddia için $k \ge 1$ alın. O zaman $\mathbb{P}(T - m = k \mid T > m) = \mathbb{P}(T = m + k) / \mathbb{P}(T > m) = q^{m+k-1} p / q^m = q^{k-1} p$ olur.
:::

::: lean thm:geometric-memoryless
:::

Yani altı atışta hiç altı gelmediyse, sonraki altı atışta da altı gelmeme şansı $(\frac56)^6 \approx 0.33$'tür, başlangıçtakiyle aynı. Zarın belleği yoktur ve bekleyiş her başarısızlıktan sonra yeniden başlar. @fig:dl-geometric bunu bir resim olarak gösterir: ilk $m$ çubuğu kesin, kalanları $m$ yer sola kaydırın ve $1 / \mathbb{P}(T > m)$ çarpanıyla uzatın. Sonuç özgün dağılımdır. $\{1, 2, 3, \ldots\}$ üzerindeki dağılımlar arasında bu özelliğe yalnızca geometrik dağılımlar sahiptir (@exr:dl-memoryless-characterization).

::: figure fig:dl-geometric {fig=p1-geometric width=1}
$p = 0.3$ ile geometrik dağılım. (a) $\mathbb{P}(T = n) = 0.7^{n-1} \cdot 0.3$ olasılıkları; $n > 3$ için çubuklar daha koyudur. (b) Koyu çubuklar 3 yer sola kaydırılıp $\mathbb{P}(T > 3) = 0.343$'e bölünmüştür: $T > 3$ verildiğinde $T - 3$'ün dağılımını verirler ve (a) panelindeki çubuklarla çakışırlar.
:::

Örnek olmayan bir durum: bir araba lastiğinin yıl cinsinden ömrü. Beş yıldır kullanılan bir lastik yıpranmıştır ve gelecek yıl bozulma olasılığı yeni bir lastiğinkinden yüksektir. Ömrünün belleği vardır. Geometrik dağılım ve onun sürekli akrabası olan Bölüm 6'daki üstel dağılım, yaşlanmayan olayların bekleme sürelerine uyar. Örnekler: zarda bir altı, yıpranmayan bir makineden gelen kusur ve bir atomun bozunması.

## r'inci başarı

$r \ge 1$ bir tam sayı olsun ve $N_r$, $r$'inci başarının geldiği denemenin sırası olsun. Yani $N_1 = T$. $n \ge r$ için $\{N_r = n\}$ olayı, ilk $n - 1$ denemede tam olarak $r - 1$ başarı ve $n$'inci denemede bir başarı ister. Bu iki olay farklı denemelere bağlıdır, bu yüzden bağımsızdırlar ve şu bulunur:
$$ \mathbb{P}(N_r = n) = \binom{n-1}{r-1} p^{r-1} (1 - p)^{n - r} \cdot p . $$

::: definition def:negative-binomial (Negatif binom dağılımı)
$r \ge 1$ bir tam sayı ve $0 < p \le 1$ olsun. $N$ rastgele değişkeni şu eşitliği sağlasın:
$$ \mathbb{P}(N = n) = \binom{n - 1}{r - 1} p^r (1 - p)^{n - r} , \qquad n = r, r + 1, r + 2, \ldots $$
O zaman $N$ rastgele değişkeni $r$ ve $p$ parametreli **negatif binom dağılımı**na (negative binomial distribution) sahiptir deriz. Bunu $N \sim \operatorname{NegBin}(r, p)$ diye yazarız.
:::

::: lean def:negative-binomial
:::

Bu sayılar neden toplamda 1 eder? $n \ge r$ için $\{N_r = n\}$ olayları ayrıktır ve birleşimleri en az $r$ başarının gerçekleşmesi olayıdır. $H_1, H_2, \ldots$ başarıları bağımsızdır ve $\sum_n \mathbb{P}(H_n) = \infty$ olur. Bu yüzden Borel ve Cantelli'nin ikinci lemması (@thm:borel-cantelli-second) gereğince 1 olasılıkla sonsuz sayıda başarı gerçekleşir ve birleşimin olasılığı 1'dir. Ad, bir seriden gelir: $\sum_{n \ge r} \binom{n-1}{r-1} q^{n-r} = (1 - q)^{-r}$ özdeşliği, @thm:binomial-series teoremindeki binom serisinin $-r$ negatif üsle yazılmış hâlidir.

::: proposition prop:dl-negative-binomial-sum (r'inci başarı, r bekleyişin toplamıdır) {lean="none: this library takes the law Geom(p) of each wait as a hypothesis, and proves only the sum and its mean"}
$G_1 = N_1$ ve $j \ge 2$ için $G_j = N_j - N_{j-1}$, ardışık başarılar arasındaki bekleyişler olsun. Her $G_j$ için dağılım $\operatorname{Geom}(p)$'dir. Böylece $N_r = G_1 + \cdots + G_r$ ve $\mathbb{E}[N_r] = r / p$ olur.
:::

::: proof
$j \ge 2$, $m \ge 1$ ve $k \ge 1$ olsun. $\{N_{j-1} = m\}$ olayı $1, \ldots, m$ denemelerine bağlıdır. Bu olay verildiğinde $G_j = k$, $m + 1, \ldots, m + k - 1$ denemelerinde başarısızlık ve $m + k$ denemesinde başarı demektir; bu olay başka denemelere bağlıdır. Bağımsızlık gereği $q = 1 - p$ ile $\mathbb{P}(N_{j-1} = m, \, G_j = k) = \mathbb{P}(N_{j-1} = m) \, q^{k-1} p$ olur. $m$ üzerinden toplayın; $\{N_{j-1} = m\}$ olaylarının toplam olasılığı 1'dir, bu yüzden $\mathbb{P}(G_j = k) = q^{k-1} p$ olur. $N_r = G_1 + \cdots + G_r$ toplamı teleskopiktir ve doğrusallık ile @prop:dl-geometric-mean-variance birlikte $\mathbb{E}[N_r] = r/p$ verir.
:::

Aynı gerekçe, $G_1, \ldots, G_r$ bekleyişlerinin bağımsız rastgele değişkenler olduğunu da gösterir. Bölüm 7 bunu kesinleştirir ve bağımsız değişkenlerin varyanslarının toplandığını gösterir. O zaman $\operatorname{Var}(N_r) = r (1 - p) / p^2$ olur. @fig:dl-negative-binomial dağılımı üç $r$ değeri için gösterir. $r$ büyüdükçe $r$ bekleyişin toplamı yayılır ve binom dağılımında olduğu gibi çan biçimini alır.

::: figure fig:dl-negative-binomial {fig=p1-negative-binomial width=1}
$r$'inci başarının geldiği denemenin negatif binom dağılımı $\operatorname{NegBin}(r, 0.4)$, (a) $r = 1$, (b) $r = 3$ ve (c) $r = 6$ için. Kesikli çizgi $r / 0.4$ ortalamasını gösterir. $r = 1$ için dağılım geometriktir.
:::

::: example ex:dl-third-six (Çözümlü bir örnek: üçüncü altı)
Hilesiz bir zar üçüncü altıya kadar atılıyor. Bunun tam olarak 10 atış sürme şansı şudur:
$$ \mathbb{P}(N_3 = 10) = \binom{9}{2} \Big(\frac16\Big)^3 \Big(\frac56\Big)^7 = 36 \cdot \frac{5^7}{6^{10}} \approx 0.047 . $$
Ortalama atış sayısı $3 \cdot 6 = 18$ ve standart sapma $\sqrt{3 \cdot \frac56 \cdot 36} = \sqrt{90} \approx 9.5$'tir.
:::

::: pitfall pit:dl-geometric-conventions (İki farklı tanım)
Bazı kitaplar ilk başarıdan önceki başarısızlıkları, yani $T - 1$'i sayar; değerleri $0, 1, 2, \ldots$ ve olasılıkları $q^k p$ olur. Ortalaması $\frac1p$ değil, $\frac{q}{p}$'dir. Mathlib'in `geometricMeasure` bu tanımı kullanır. Aynı şekilde negatif binom dağılımı bazen $r$'inci başarıdan önceki başarısızlıkları sayar. Bir formülü kullanmadan önce hangi değişkeni anlattığına bakın.
:::

::: check chk:dl-geometric
1. Bir basketbolcu her serbest atışı birbirinden bağımsız olarak 0.8 olasılıkla sayı yapıyor. İlk kaçırmanın beşinci atışta gelme olasılığını ve ilk kaçırmaya kadar ortalama atış sayısını bulun.
2. $T \sim \operatorname{Geom}(p)$ olsun. $\mathbb{P}(T > 10 \mid T > 4)$ ve $\mathbb{P}(T \text{ çifttir})$ değerlerini bulun.
3. $\operatorname{NegBin}(1, p)$ dağılımının $\operatorname{Geom}(p)$ olduğunu gösterin.
:::

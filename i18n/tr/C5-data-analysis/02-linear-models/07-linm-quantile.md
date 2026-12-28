---
title: "Kantil regresyonu"
source: content/C5-data-analysis/02-linear-models/07-linm-quantile.md
source_hash: "38ad7727"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük kareler, her $x$'te $y$'nin ortalamasını uydurur. Kötü bir otomobilden çekinen bir alıcı ise belli bir ağırlıktaki otomobillerin $\%90$'ının ulaştığı yakıt ekonomisini, yani her $x$'te $y$'nin bir kantilini ister. Bu kısım onu, minimum noktası bir kantil olan bir kayıpla ve C4 Bölüm 5'in doğrusal programlarıyla uydurur.

## Kontrol kaybı

Ortanca, $\sum_i \lvert y_i - q \rvert$ toplamını minimize eder (@prop:desc-median-minimizes). Öteki kantillere ulaşmak için mutlak değeri eğeriz.

::: definition def:linm-check-loss (Kontrol kaybı)
$0 < \tau < 1$ olsun. $\tau$ düzeyindeki **kontrol kaybı** (check loss) şudur:
$$ \rho_\tau(u) = u \bigl( \tau - \mathbf{1}[u < 0] \bigr) = \begin{cases} \tau u , & u \ge 0 , \\ (\tau - 1) u , & u < 0 . \end{cases} $$ {#eq:linm-check}
Buna pinball kaybı da denir.
:::

::: lean def:linm-check-loss
:::

$\tau = 1/2$ için bu $\lvert u \rvert / 2$'dir. $u^+ = \max(u, 0)$ ve $u^- = \max(-u, 0)$ ile $\rho_\tau(u) = \tau u^+ + (1 - \tau) u^-$ olur: uyumun üstündeki bir nokta birim başına $\tau$'ya, altındaki bir nokta $1 - \tau$'ya mal olur.

::: theorem thm:linm-quantile-minimizer (Kantiller kontrol kaybını minimize eder)
$y_1, \ldots, y_n$ gerçek sayılar, $y_{(1)} \le \cdots \le y_{(n)}$ bunların sıra istatistikleri olsun, $0 < \tau < 1$ olsun ve $f(q) = \sum_i \rho_\tau(y_i - q)$ olsun.

1. Bir $q$ sayısı ancak ve ancak $\#\{i : y_i < q\} \le n\tau \le \#\{i : y_i \le q\}$ ise $f$'yi minimize eder.
2. $y_{(\lceil n\tau \rceil)}$ [[sample-quantile|örneklem kantili]] (@def:desc-sample-quantile) $f$'yi minimize eder. $n\tau$ tam sayı değilse tek minimum noktası odur. $n\tau = k$ bir tam sayıysa minimum noktaları $[y_{(k)}, y_{(k+1)}]$ aralığıdır.
:::

::: proof
1. Her $q \mapsto \rho_\tau(y_i - q)$ terimi dışbükey ve parçalı doğrusaldır; eğimi $q < y_i$ için $-\tau$, $q > y_i$ için $1 - \tau$'dur. Dolayısıyla $f$ dışbükeydir ve her yerde tek yönlü türevleri vardır. $q$ sağa doğru hareket edince $y_i \le q$ olan terimler $1 - \tau$ hızıyla büyür, $y_i > q$ olan terimler $\tau$ hızıyla düşer. Böylece
$$ f'_+(q) = (1 - \tau)\, \#\{y_i \le q\} - \tau\, \#\{y_i > q\} = \#\{y_i \le q\} - n\tau , $$
olur ve aynı biçimde $f'_-(q) = \#\{y_i < q\} - n\tau$ bulunur. Tek değişkenli dışbükey bir fonksiyonun $q$'da ancak ve ancak $f'_-(q) \le 0 \le f'_+(q)$ ise bir minimumu vardır; bu, 1. maddenin koşuludur. C4 Bölüm 2'nin diliyle $0$, $f$'nin $q$'daki bir [[subgradient|alt gradyanıdır]].
2. $k = \lceil n\tau \rceil$ ve $q = y_{(k)}$ olsun. En çok $k - 1 < n\tau$ değer $q$'nun altındadır ve en az $k \ge n\tau$ değer en çok $q$'dur, dolayısıyla 1. madde sağlanır. İki $q < q'$ noktası minimize ediyorsa $f$, $[q, q']$ üzerinde sabittir; bu yüzden aralarındaki bir $r$ için $f'_+(r) = 0$ olur ve $n\tau = \#\{y_i \le r\}$ bir tam sayıdır. $n\tau = k$ ise 1. madde tam olarak, altında en çok $k$ değer bulunan ve en az $k$ değerin en çok $q$ olduğu $q$'lar için sağlanır; bunlar $[y_{(k)}, y_{(k+1)}]$ aralığıdır.
:::

::: lean thm:linm-quantile-minimizer
:::

392 otomobil için yakıt ekonomisinin 0.1, 0.5 ve 0.9 düzeylerindeki örneklem kantilleri galon başına 14.0, 22.5 ve 34.2 mildir. $\tau = 1/2$ için $n\tau = 196$'dır, dolayısıyla $y_{(196)} = 22.5$'ten $y_{(197)} = 23.0$'a kadar her $q$ minimize eder.

## Regresyon kantilleri

$q$ sabitinin yerine doğrusal bir $x_i^{\mathsf T} \beta$ fonksiyonu koyun. Şu fonksiyonun
$$ F_\tau(\beta) = \sum_{i=1}^{n} \rho_\tau(y_i - x_i^{\mathsf T} \beta) $$ {#eq:linm-quantile-objective}
minimum noktası $\tau$ düzeyindeki regresyon kantilidir ve onu uydurmaya **kantil regresyonu** (quantile regression) denir [@koenker1978]. $\tau = 1/2$ için bu, en küçük mutlak sapmalardır. Amaç fonksiyonu dışbükey ve parçalı doğrusaldır; bu, onu bir doğrusal programa dönüştürür.

::: theorem thm:linm-quantile-lp (Kantil regresyonu bir doğrusal programdır)
$X$, rankı $p$ olan $n \times p$ boyutlu bir matris olsun, $y \in \mathbb{R}^n$ ve $0 < \tau < 1$ olsun.

1. $F_\tau$'nun minimumu şu [[linear-program|doğrusal programın]] minimumuna eşittir:
$$ \min_{\beta, u, v}\ \tau\, \mathbf{1}^{\mathsf T} u + (1 - \tau)\, \mathbf{1}^{\mathsf T} v \quad \text{kısıtlar:} \quad X\beta + u - v = y ,\ u \ge 0 ,\ v \ge 0 , $$ {#eq:linm-quantile-lp}
burada $\beta$ serbesttir. Bir $\beta$ vektörü ancak ve ancak $(\beta, r^+, r^-)$, @eq:linm-quantile-lp programını çözüyorsa $F_\tau$'yu minimize eder; burada $r = y - X\beta$'dır ve pozitif ve negatif kısımlar eleman eleman alınır.
2. $F_\tau$'nun öyle bir $\beta$ minimum noktası vardır ki $x_i$ satırları doğrusal bağımsız olan $p$ tane $i$ indisi için $y_i = x_i^{\mathsf T} \beta$ olur.
:::

::: proof
1. $(\beta, u, v)$ olurlu olsun ve $r = y - X\beta$ olsun. O zaman $u = r + v \ge r$ ve $u \ge 0$, dolayısıyla $u \ge r^+$ olur. Aynı biçimde $v \ge r^-$ olur. Demek ki amaç fonksiyonu en az $\tau \mathbf{1}^{\mathsf T} r^+ + (1 - \tau) \mathbf{1}^{\mathsf T} r^- = F_\tau(\beta)$'dır ve eşitlik, olurlu olan $u = r^+$ ve $v = r^-$ için sağlanır. Bu yüzden programın optimal değeri $\min_\beta F_\tau(\beta)$'dır ve çözümleri, $\beta$ $F_\tau$'nun bir minimum noktası olmak üzere, $(\beta, r^+, r^-)$ üçlüleridir.
2. Bir minimum noktası vardır: $m = \min(\tau, 1 - \tau)$ ile $F_\tau(\beta) \ge m (\lVert X\beta \rVert_1 - \lVert y \rVert_1)$ olur ve $X$'in rankı $p$ olduğundan bu, $\lVert \beta \rVert$ ile birlikte $\infty$'a ıraksar.

$\beta$ bir minimum noktası, $r = y - X\beta$ ve $Z = \{i : r_i = 0\}$ olsun. $i \in Z$ olan $x_i$ satırlarının $\mathbb{R}^p$'yi germediğini varsayın. Hepsine ortogonal bir $\delta \ne 0$ alın. $X\delta \ne 0$ olduğundan bir $i \notin Z$ için $x_i^{\mathsf T} \delta \ne 0$ olur. $\beta + t\delta$ boyunca artıklar $r_i - t\, x_i^{\mathsf T} \delta$'dır. $Z$ içindekiler 0 kalır, ötekiler ise biri 0'a ulaşana kadar işaretlerini korur; bu ilk kez, büyüklüğü en küçük olan $t^*$'da olur. $t^*$'ın küçük bir negatif katı ile $t^*$ arasında $F_\tau(\beta + t\delta)$, $t$'ye göre afindir ve iç nokta olan 0'da bir minimumu vardır, dolayısıyla sabittir. Demek ki $\beta + t^*\delta$ da bir minimum noktasıdır ve sıfır olan bir artığı daha vardır; bu artığın satırı eskilerin gerdiği uzayın dışındadır. En çok $p$ tane böyle adımdan sonra $Z$ içindeki satırlar $\mathbb{R}^p$'yi gerer.
:::

::: lean thm:linm-quantile-lp
:::

Bir doğru için, iki noktadan geçen $\binom{n}{2}$ doğrunun biri optimaldir; bu, yavaş ama kesin bir kontroldür. @def:lpsx-standard-form standart biçiminde temel olurlu çözümler, dejenerelik dışında, bu uyumlardır ve @thm:lpsx-fundamental bunlardan birinin optimal olduğunu söyler.

$X$'in birlerden oluşan bir sütunu varsa optimal bir $\beta$'nın sabit terimini yukarı ve aşağı oynatın. @thm:linm-quantile-minimizer ispatındaki gibi, $\#\{r_i \le 0\} - n\tau \ge 0$ ve $\#\{r_i < 0\} - n\tau \le 0$ tek yönlü türevleri şunu verir:
$$ \#\{i : y_i < x_i^{\mathsf T} \beta\} \ \le\ n\tau\ \le\ \#\{i : y_i \le x_i^{\mathsf T} \beta\} . $$ {#eq:linm-quantile-count}

[[lp-duality-theorem|Dualite teoremi]] gereğince (@thm:lpsx-duality) @eq:linm-quantile-lp programının, optimal değeri aynı olan bir duali vardır; @exr:linm-quantile-dual onu @def:lpsx-dual tanımından türetir:
$$ \max_{d}\ y^{\mathsf T} d \quad \text{kısıtlar:} \quad X^{\mathsf T} d = 0 ,\quad \tau - 1 \le d_i \le \tau . $$ {#eq:linm-quantile-dual}
$a = d + (1 - \tau) \mathbf{1}$ ile kısıtlar $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$ ve $0 \le a_i \le 1$ olarak okunur. Tamamlayıcı gevşeklik gereğince (@prop:lpsx-complementary-slackness) $a_i$, uyumun üstündeki bir nokta için 1, altındaki bir nokta için 0'dır. $\tau$'nun fonksiyonları olarak bunlar regresyon rank skorlarıdır ve $X = \mathbf{1}$ için $y_i$'lerin ranklarını taşırlar.

::: algorithm alg:linm-quantile (Simpleks yöntemiyle kantil regresyonu)
**Girdi:** rankı $p$ olan $X$, $y$ ve $(0, 1)$ içinde bir $\tau$ düzeyi.

1. $\beta^\pm \ge 0$ olmak üzere $\beta = \beta^+ - \beta^-$ yazın. O zaman @eq:linm-quantile-lp; $(\beta^+, \beta^-, u, v) \ge 0$ değişkenleri, $n \times (2p + 2n)$ boyutlu $A = [X, -X, I, -I]$ matrisi, $y$ sağ tarafı ve $(0, 0, \tau \mathbf{1}, (1 - \tau) \mathbf{1})$ maliyetiyle standart biçimdedir.
2. En küçük kareler uyumunu bulun ve artıklarını kendi $\tau$-kantilleri kadar kaydırın. Satırları, kaydırılmış artıkların artan büyüklüğü sırasıyla alın. Bir satırı, o ana kadar tutulan satırlara ortogonal parçası uzunluğunun $0.1$'inden büyükse tutun; $p$ satır tutulana kadar sürdürün.
3. $\beta$, tutulan satırlardan geçen uyum olsun. İlk tabanda, her $j$ için, $\beta_j$'nin işaretine göre $\beta_j^+$ ya da $\beta_j^-$ sütunu ve öteki her satır için, $y_i - x_i^{\mathsf T} \beta$'nın işaretine göre $u_i$ ya da $v_i$ sütunu bulunur. Bu taban olurludur ve tutulan satırlar bağımsız olduğundan matrisi tersinirdir.
4. Bu tabandan başlayarak gözden geçirilmiş simpleks yöntemini (@alg:lpsx-revised) Dantzig kuralıyla çalıştırın.

**Çıktı:** $\beta = \beta^+ - \beta^-$, uyumun üzerindeki satırlar, $a = d + (1 - \tau) \mathbf{1}$ dual çözümü ve pivot sayısı.
:::

Go kodu 1. adımın programını kurar, sonra `examples/C4/simplex` paketinden `simplex.Revised` fonksiyonunu çağırır.

```go file=examples/C5/linmodel/linmodel.go region=quantile-lp
A := make([][]float64, n) // [X  -X  I  -I]
for i := range A {
    A[i] = make([]float64, 2*p+2*n)
    for j := 0; j < p; j++ {
        A[i][j], A[i][p+j] = X.At(i, j), -X.At(i, j)
    }
    A[i][2*p+i], A[i][2*p+n+i] = 1, -1
}
cost := make([]float64, 2*p+2*n)
for i := 0; i < n; i++ {
    cost[2*p+i], cost[2*p+n+i] = tau, 1-tau
}
```

## Otomobiller

1000 libre cinsinden ağırlığa göre yakıt ekonomisi için üç düzey, @fig:linm-quantile içinde çizilen şu uyumları verir.

| $\tau$ | doğru | $F_\tau$ | pivot | doğrunun üzerindeki otomobiller | altında |
| --- | --- | --- | --- | --- | --- |
| 0.1 | $35.951 - 5.825\, x$ | 244.273 | 26 | Ford Pinto (sw), Plymouth Volare Premier V8 | 38 |
| 0.5 | $44.103 - 7.105\, x$ | 636.552 | 23 | Plymouth Fury Gran Sedan, Subaru DL | 195 |
| 0.9 | $55.456 - 8.858\, x$ | 328.227 | 19 | Ford Country, Peugeot 504 | 352 |

Otomobillerin 76 636 çiftinin hepsi üzerinde yapılan arama aynı üç doğruyu bulur ve her biri tek optimal çifttir. Sayımlar @eq:linm-quantile-count eşitsizliğini sağlar: $38 \le 39.2 \le 40$, $195 \le 196 \le 197$ ve $352 \le 352.8 \le 354$.

::: figure fig:linm-quantile {fig=c5-linm-quantile width=0.85}
Yakıt ekonomisinin ağırlığa göre $\tau = 0.1$, $0.5$ ve $0.9$ için regresyon kantili doğruları; 392 otomobilden 38'i, 195'i ve 352'si bunların altındadır. Doğrular solda birbirinden açılır, sağda yaklaşır. En üstteki doğru en alttakinin, 2000 librede galon başına 13.4 mil, 5000 librede 4.3 mil üstündedir.
:::

Doğrular paralel değildir. Bu, @sec:linm-diagnostics kısmındaki büyüyen yayılımın, varyans için bir model olmadan görülen hâlidir: hafif otomobiller yakıt ekonomisi bakımından ağır olanlardan çok daha fazla farklılık gösterir.

Ortanca doğrusu $46.217 - 7.647\, x$ en küçük kareler doğrusundan daha az diktir: 2000 librede galon başına 29.89 mil verir; en küçük kareler doğrusu ise 30.92 verir. Artıkları büyük ve pozitif olan hafif otomobiller ortalamayı yukarı çeker ve 209 otomobil en küçük kareler doğrusunun altındadır.

Bu bölüm, Bölüm 5'in lojistik modeli gibi genelleştirilmiş doğrusal modelleri ve düzleştirme spline'larını dışarıda bıraktı.

::: check chk:linm-quantile
1. $\rho_{0.9}(2)$ ve $\rho_{0.9}(-2)$'yi hesaplayın.
2. 1, 2, 3, 4, 5 verisi ve $\tau = 0.3$ için $\sum_i \rho_\tau(y_i - q)$ toplamının bütün minimum noktalarını bulun.
3. $\tau = 0.25$ olan, 100 noktaya uydurulmuş bir kantil doğrusunun üzerinde 3 nokta vardır. Altında kaç nokta bulunabilir?
:::

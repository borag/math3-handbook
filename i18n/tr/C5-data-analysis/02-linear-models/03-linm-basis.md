---
title: "Taban açılımları"
source: content/C5-data-analysis/02-linear-models/03-linm-basis.md
source_hash: "17fff7df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yakıt ekonomisi beygir gücüyle birlikte küçük motorlarda hızlı, büyük motorlarda yavaş düşer. Bir doğru bunu izleyemez, ama birçok eğri bir doğrusal modeldir.

::: definition def:linm-basis-expansion (Taban açılımı)
$h_1, \ldots, h_M$, öngörücülerin sabit fonksiyonları olsun. Yanıtı $f(x) = \sum_{j=1}^{M} \beta_j h_j(x)$ olarak modelleyen yönteme **taban açılımı** (basis expansion) denir. Tasarım matrisinin $i$. satır ve $j$. sütundaki elemanı $h_j(x_i)$'dir ve model, $\beta$'ya göre doğrusal bir regresyon modelidir.
:::

::: lean def:linm-basis-expansion
:::

## Polinomlar

En basit taban $1, x, x^2, \ldots, x^d$'dir. Tasarımı, C1'in $n$ satırlı ve $d + 1$ sütunlu [[vandermonde-matrix|Vandermonde matrisidir]] (@def:itp-vandermonde). @fig:linm-polynomial, yakıt ekonomisine beygir gücüne göre 1, 2, 5 ve 10. dereceden polinomlar uydurur.

::: figure fig:linm-polynomial {fig=c5-linm-polynomial width=0.85}
Yakıt ekonomisinin beygir gücüne göre 1, 2, 5 ve 10. dereceden polinom uyumları. Doğru bükülmeyi kaçırır: iki uçta otomobillerin altında, ortada üstündedir. Öteki üç eğri, 80 ile 180 beygir gücü arasında birbirinden galon başına en çok 1.5 mil ayrılır. Otomobillerin az olduğu uçlarda ise açılırlar: 46 beygir gücünde galon başına 38.1, 35.0 ve 32.7 mil verirler.
:::

Tablo, her tasarımın uyumunu ve koşul sayısını verir. Ham sütunu, 46'dan 230'a kadar değişen beygir gücünü kullanır. Taşınmış sütunu ise $[46, 230]$ aralığını $[-1, 1]$ üzerine taşıyan ve aynı uyum değerlerini veren $t = (2\,\text{hp} - 276)/184$ değişkenini kullanır.

| derece | RSS | $R^2$ | $\kappa_2$, ham | $\kappa_2$, taşınmış |
| --- | --- | --- | --- | --- |
| 1 | 9385.9 | 0.6059 | $3.22 \cdot 10^{2}$ | 2.77 |
| 2 | 7442.0 | 0.6876 | $1.29 \cdot 10^{5}$ | 5.60 |
| 3 | 7426.4 | 0.6882 | $5.53 \cdot 10^{7}$ | 10.9 |
| 4 | 7399.5 | 0.6893 | $2.73 \cdot 10^{10}$ | 27.4 |
| 5 | 7223.4 | 0.6967 | $1.32 \cdot 10^{13}$ | 56.7 |
| 6 | 7150.3 | 0.6998 | $6.86 \cdot 10^{15}$ | 140 |
| 7 | 7086.6 | 0.7025 | $3.88 \cdot 10^{18}$ | 311 |
| 8 | 7081.9 | 0.7027 | $2.30 \cdot 10^{21}$ | 783 |
| 9 | 7066.6 | 0.7033 | $1.26 \cdot 10^{24}$ | 1660 |
| 10 | 7059.7 | 0.7036 | $7.01 \cdot 10^{26}$ | 4098 |

Dereceyi 2'ye çıkarmak artık kareler toplamının beşte birini giderir; sonraki adımlar çok azını giderir. $1/u$'dan sonra hesaplanan en küçük tekil değer gürültüdür, bu yüzden ham koşul sayıları rasyonel aritmetikteki kesin Gram matrisinden gelir (@fig:linm-condition).

::: figure fig:linm-condition {fig=c5-linm-condition width=0.85}
Polinom tasarımının koşul sayısı, $d$ derecesine karşı, onun kuvvetleri ölçeğinde. Beygir gücünün ham kuvvetleri, $d = 1$'de 322'den $d = 10$'da $7.0 \cdot 10^{26}$'ya kadar düz bir doğru boyunca yükselir ve $1/u = 2^{53} \approx 9.0 \cdot 10^{15}$ değerini (kesikli) $d = 6$ ile $d = 7$ arasında geçer. Beygir gücü $[-1, 1]$ üzerine taşındığında koşul sayısı yavaş yükselir, 2.77'den yaklaşık 4100'e.
:::

::: proposition prop:linm-vandermonde (Bir Vandermonde tasarımının koşul sayısı) {lean="none: Mathlib has the Vandermonde determinant, but not the singular values or the condition number kappa_2 of a rectangular matrix"}
$V \in \mathbb{R}^{n \times (d + 1)}$ matrisinin elemanları, $n \ge d + 1$ farklı $x_i$ noktasında, $j = 0, \ldots, d$ için $v_{ij} = x_i^{\,j}$ olsun.

1. Her $i$ için $\lvert x_i \rvert \ge m \ge 1$ ise $\kappa_2(V) \ge m^d$ olur.
2. Her $i$ için $x_i \in [-1, 1]$ ve $d \ge 1$ ise $\kappa_2(V) \ge 2^{d - 1}$ olur.
:::

::: proof
$V$ matrisinin rankı $d + 1$'dir ve her $z \ne 0$ için $\sigma_{\min} \le \lVert Vz \rVert/\lVert z \rVert \le \sigma_{\max}$ olur.

1. Son sütun $V e_d$'nin elemanları $x_i^{\,d}$'dir, dolayısıyla $\sigma_{\max} \ge \lVert V e_d \rVert \ge \sqrt{n}\, m^d$ olur. İlk sütun $\mathbf{1}$'dir, dolayısıyla $\sigma_{\min} \le \lVert V e_0 \rVert = \sqrt{n}$ olur. Bölün.
2. $z$, $T_d(t) = \sum_j z_j t^j$ [[chebyshev-polynomial|Chebyshev polinomunun]] katsayılarını tutsun. Baş katsayısı $z_d = 2^{d - 1}$'dir, dolayısıyla $\lVert z \rVert \ge 2^{d - 1}$ olur; ayrıca $[-1, 1]$ üzerinde $\lvert T_d(t) \rvert \le 1$'dir. $Vz$ vektörünün elemanları $T_d(x_i)$'dir, dolayısıyla $\lVert V z \rVert \le \sqrt{n}$ olur. Demek ki $\sigma_{\min} \le \sqrt{n}/2^{d - 1}$ ve $\sigma_{\max} \ge \lVert V e_0 \rVert = \sqrt{n}$ olur. Bölün.
:::

Otomobiller için $\kappa_2 \ge 46^d$'dir; bu, $d = 10$'da $4.2 \cdot 10^{16}$'dır. $[-1, 1]$ üzerine taşımak, @thm:linm-centring teoreminin önerdiği gibi merkezler ve ölçekler, ama 2. madde tek terimlilerin yine de $2^{d - 1}$ gibi kötüleştiğini söyler.

Bir polinom ayrıca bütün aralık üzerinde tek bir formüldür, bu yüzden bir uçtaki bir otomobil öteki uçtaki eğriyi değiştirir. Yalnızca 20 otomobilin beygir gücü 60 ya da daha azdır ve orada @fig:linm-polynomial içindeki eğriler birbirinden galon başına 5.4 mile varan farklarla ayrılır.

## Spline'lar

Daha iyi bir taban yereldir. Her $\xi_j$ düğümünde bükülen parçalı doğrusal bir uyum, $1$ ve $x$ fonksiyonlarını ve $(x - \xi_j)_+$ menteşe fonksiyonlarını kullanır; burada $(t)_+ = \max(t, 0)$'dır. Polinom parçaları spline'ları verir.

::: definition def:linm-regression-spline (Regresyon spline'ı)
$a < \xi_1 < \cdots < \xi_K < b$ düğümler olsun, $\xi_0 = a$ ve $\xi_{K+1} = b$ alın ve $k \ge 1$ olsun. Bu düğümlere sahip $k$. dereceden bir spline, $[a, b]$ üzerinde tanımlı, her $[\xi_j, \xi_{j+1}]$ aralığında derecesi en çok $k$ olan bir polinom olan ve her düğümde $k - 1$ sürekli türevi bulunan bir fonksiyondur. Düğümleri önceden sabitlenmiş, veriye en küçük karelerle uydurulan bir spline'a **regresyon spline'ı** (regression spline) denir.
:::

::: lean def:linm-regression-spline
:::

$k = 3$ için bunlar C1'in, her veri noktasına bir düğüm koyan [[cubic-spline|kübik spline'larıdır]] (@def:itp-spline). Bir regresyon spline'ının düğümleri azdır.

::: proposition prop:linm-spline-dimension (Bir spline uzayının boyutu) {lean="none: Mathlib has no splines, the piecewise polynomials with k - 1 continuous derivatives at the knots, and no truncated power basis"}
Düğümleri $(a, b)$ içindeki $\xi_1 < \cdots < \xi_K$ olan $k$. dereceden spline'lar, boyutu $k + 1 + K$ olan bir vektör uzayı oluşturur. Şu fonksiyonlar
$$ 1, \ x, \ \ldots, \ x^k, \ (x - \xi_1)_+^k, \ \ldots, \ (x - \xi_K)_+^k $$ {#eq:linm-truncated-power}
bir tabandır; buna kesik kuvvet tabanı denir.
:::

::: proof
@eq:linm-truncated-power içindeki her fonksiyon bir spline'dır: $(x - \xi_j)_+^k$'nin iki parçasının da $\xi_j$'deki $0, \ldots, k - 1$ mertebeli türevleri $0$'dır.

$s$ bir spline olsun ve $p_j$, onun $[\xi_j, \xi_{j+1}]$ üzerindeki polinomu olsun. $q = p_j - p_{j-1}$ polinomunun derecesi en çok $k$'dir ve $q$ ile ilk $k - 1$ türevi $\xi_j$'de sıfırdır. $\xi_j$'deki Taylor formülünden, $c_j = q^{(k)}(\xi_j)/k!$ olmak üzere, $q = c_j (x - \xi_j)^k$ bulunur. $[\xi_j, \xi_{j+1}]$ üzerinde $p_0 + \sum_{l=1}^{K} c_l (x - \xi_l)_+^k$ fonksiyonu $p_0 + \sum_{l \le j} (p_l - p_{l-1}) = p_j$'ye eşittir. Demek ki $s$ gerilen uzaydadır.

$[a, b]$ üzerinde $\sum_{i=0}^{k} a_i x^i + \sum_{j=1}^{K} c_j (x - \xi_j)_+^k = 0$ ise, $[a, \xi_1]$ üzerinde bütün $a_i$'ler $0$ olur, $[\xi_1, \xi_2]$ üzerinde ayrıca $c_1 = 0$ olur ve düğümden düğüme böyle devam eder.
:::

Ama kesik kuvvet tabanı tek terimliler kadar kötü koşulludur.

## B-spline tabanı

Aynı uzayı yerel, negatif olmayan ve iyi koşullu fonksiyonlarla geren tabana **B-spline tabanı** (B-spline basis) denir. Her ucu $k + 1$ kez yineleyerek şu düğüm dizisini elde edin:
$$ t_0 = \cdots = t_k = a < t_{k+1} = \xi_1 < \cdots < t_{k+K} = \xi_K < b = t_{k+K+1} = \cdots = t_{2k+K+1} . $$
Derecesi 0 olan B-spline'lar göstergelerdir: $t_j \le x < t_{j+1}$ için $B_{j,0}(x) = 1$, aksi hâlde $0$. Sonra $d = 1, \ldots, k$ için
$$ B_{j,d}(x) = \frac{x - t_j}{t_{j+d} - t_j}\, B_{j,d-1}(x) + \frac{t_{j+d+1} - x}{t_{j+d+1} - t_{j+1}}\, B_{j+1,d-1}(x) , $$ {#eq:linm-cox-de-boor}
alınır; burada paydası sıfır olan bir terim atlanır. Cox ve de Boor'un bu indirgeme bağıntısı, şu özelliklere sahip $K + k + 1$ tane $B_{0,k}, \ldots, B_{K+k,k}$ fonksiyonu verir [@deboor1978]:

- her $B_{j,k}$, düğümleri $\xi_1, \ldots, \xi_K$ olan $k$. dereceden bir spline'dır;
- $B_{j,k} \ge 0$'dır ve $B_{j,k}$, $[t_j, t_{j+k+1}]$ dışında, yani düğümler arasındaki en çok $k + 1$ aralığın dışında sıfırdır;
- $[a, b]$ içindeki her $x$ için $\sum_j B_{j,k}(x) = 1$'dir.

Demek ki bunlar @prop:linm-spline-dimension önermesindeki, boyutu bu fonksiyonların sayısına eşit olan uzaydadır ve @exr:linm-bases-same bir taban olduklarını gösterir. @fig:linm-spline-basis, otomobiller için kübik B-spline'ları gösterir.

::: figure fig:linm-spline-basis {fig=c5-linm-spline-basis width=0.85}
$[46, 230]$ üzerinde, iç düğümleri beygir gücünün örneklem çeyrekleri olan 75, 93 ve 125 olan yedi kübik B-spline. Kesikli çizgiler beş farklı düğümü işaretler. İlk fonksiyon sol uçta 1, sonuncusu sağ uçta 1'dir. Ötekilerin her biri 0'dan yükselir ve düğümler arasındaki en çok dört aralık üzerinde yeniden 0'a düşer. Her noktada yedi değerin toplamı 1'dir.
:::

::: algorithm alg:linm-bspline (Cox ve de Boor yinelemesiyle B-spline'lar)
**Girdi:** $k$ derecesi, her ucu $k + 1$ kez yinelenen bir $t_0 \le \cdots \le t_N$ düğüm dizisi ve $[t_0, t_N]$ içinde bir $x$ noktası.

1. Her $j < N$ için, $t_j \le x < t_{j+1}$ ise $B_j = 1$, değilse $B_j = 0$ alın. $x = t_N$ ise bunun yerine, uzunluğu pozitif olan son aralık için $B_j = 1$ alın.
2. $d = 1, \ldots, k$ ve $j = 0, \ldots, N - d - 1$ için $B_j$'nin yerine @eq:linm-cox-de-boor eşitliğinin sağ tarafını koyun.
3. $B_0, \ldots, B_{N-k-1}$ değerlerini döndürün.

**Çıktı:** $N - k$ B-spline'ın $B_{j,k}(x)$ değerleri. Maliyet $O(Nk)$'dir.
:::

```go file=examples/C5/linmodel/linmodel.go region=bspline
for d := 1; d <= k; d++ { // B_(j,d) = w_(j,d) B_(j,d-1) + (1 - w_(j+1,d)) B_(j+1,d-1)
    for j := 0; j < nb-d; j++ {
        v := 0.0
        if t[j+d] > t[j] {
            v += (x - t[j]) / (t[j+d] - t[j]) * B[j]
        }
        if t[j+d+1] > t[j+1] {
            v += (t[j+d+1] - x) / (t[j+d+1] - t[j+1]) * B[j+1]
        }
        B[j] = v
    }
}
```

## Otomobiller için bir spline

İç düğümleri beygir gücünün örneklem çeyrekleri olan 75, 93 ve 125'e koyun (@def:desc-sample-quantile); $a = 46$ ve $b = 230$ olsun. Yedi kübik B-spline'ın tasarımı için $\kappa_2 = 9.16$'dır; kesik kuvvet tabanı için ise bu değer $1.0 \cdot 10^{9}$'dur. Go programında iki uyum $3.5 \cdot 10^{-13}$ farkla aynıdır. @fig:linm-spline-fit uyumu gösterir.

::: figure fig:linm-spline-fit {fig=c5-linm-spline-fit width=0.85}
Yakıt ekonomisinin beygir gücüne göre, düğümleri 75, 93 ve 125 (kesikli) olan kübik regresyon spline'ı. 55 beygir gücü yakınında galon başına 35.2 millik bir tepesi vardır ve 100'de 21.8'e hızla düşer. Sonra yavaşça düşerek 198 yakınında 12.3'lük bir dibe iner ve 230'da 14.4'te biter. Kesikli doğru, 80 ile 165 beygir gücü arasında eğrinin üstünde, 47 ile 80 ve 165 ile 230 arasında altındadır.
:::

Spline için $\mathrm{RSS} = 7096.9$ ve $R^2 = 0.702$'dir; katsayı sayısı aynı olan 6. dereceden polinom için ise artık kareler toplamı 7150.3'tür. P2'nin F testi (@thm:nlm-f-test) spline'ı doğruyla karşılaştırır:
$$ F = \frac{(9385.9 - 7096.9)/5}{7096.9/385} = 24.8 $$
Serbestlik dereceleri $(5, 385)$'tir ve bu değer, $\%5$ noktası olan 2.24'ün çok üstündedir. İkinci dereceden polinoma karşı $(4, 385)$ serbestlik derecesiyle $F = 4.68$'dir; $\%5$ noktası ise 2.40'tır. Demek ki veri bir parabolden fazlasını ister. Ama 198 beygir gücünden sonraki yükseliş 11 otomobile dayanır.

::: check chk:linm-basis
1. 4 iç düğümü olan bir kübik regresyon spline'ının kaç katsayısı vardır?
2. Eğrisi bir doğru olmadığı hâlde bir regresyon spline'ı neden bir doğrusal modeldir?
3. $t_5 < x < t_6$ olan bir $x$ noktasında 3. dereceden hangi B-spline'lar sıfırdan farklı olabilir?
:::

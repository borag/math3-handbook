---
title: "Ayrıtların ve köşelerin açığa çıkarılması"
source: content/D4-probabilistic-method/07-exposure-martingales/02-expo-exposure.md
source_hash: "eccaf03a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G(n, p)$'nin bir fonksiyonu, her köşe ikilisi için bir tane olmak üzere $N = \binom{n}{2}$ bağımsız göstergenin bir fonksiyonudur. Bu göstergeleri sabit bir sırayla açığa çıkarır ve fonksiyonun koşullu beklenen değerini izleriz. Bu, beklenen değerde başlayan ve fonksiyonun değerinde biten bir martingal verir.

## Açığa çıkarma martingalleri

Bu kısım boyunca $[n]$'nin ikilileri
$$ \{1, 2\}, \ \{1, 3\}, \ \{2, 3\}, \ \{1, 4\}, \ \{2, 4\}, \ \{3, 4\}, \ \{1, 5\}, \ \dots , $$
sırasıyla gelir: önce büyük köşeye, sonra küçük köşeye göre. Bunlara $e_1, \dots, e_N$ diyelim. İlk $\binom{i}{2}$ ikili, $[i]$'nin içindeki ikililerdir. $[n]$ üzerindeki bir $G$ çizgesi için, $e_j$ $G$'nin bir ayrıtı ise $I_j(G)$ 1, değilse 0 olsun.

::: definition def:expo-exposure (Açığa çıkarma martingalleri) {lean="none: the exposure filtrations of `G(n, p)` need the coordinates of `binomialRandom`, not in Mathlib"}
$f$, köşe kümesi $[n]$ olan çizgeler üzerinde gerçek değerli bir fonksiyon ve $G = G(n, p)$ olsun.

1. $0 \le i \le N$ için $\mathcal{F}_i = \sigma(I_1(G), \dots, I_i(G))$ ve $X_i = \mathbb{E}[f(G) \mid \mathcal{F}_i]$ olsun. $X_0, \dots, X_N$ dizisine $f$'nin **ayrıt açığa çıkarma martingali** (edge exposure martingale) denir.
2. $1 \le i \le n$ için $\mathcal{F}'_i = \mathcal{F}_{\binom{i}{2}}$, yani $[i]$'nin içindeki ikililerin $\sigma$-cebiri, ve $Y_i = \mathbb{E}[f(G) \mid \mathcal{F}'_i]$ olsun. $Y_1, \dots, Y_n$ dizisine $f$'nin **köşe açığa çıkarma martingali** (vertex exposure martingale) denir.
:::

Bunların her birine $f$'nin bir **açığa çıkarma martingali** (exposure martingale) denir. Uzay sonludur, bu yüzden koşullu beklenen değerler ortalamalardır (P1, @def:conditional-expectation). $a \in \{0, 1\}^i$ için $g_i(a)$, $j \le i$ için $I_j(G) = a_j$ verildiğinde $f$'nin $G(n, p)$ üzerindeki beklenen değeri olsun:
$$ g_i(a) = \sum_{b \in \{0, 1\}^{N - i}} f(G_{a b}) \, p^{|b|} (1 - p)^{N - i - |b|} , $$ {#eq:expo-average}
burada $G_{ab}$, göstergeleri $a_1, \dots, a_i, b_1, \dots, b_{N - i}$ olan çizge, $|b|$ ise $b$'deki birlerin sayısıdır. O zaman $X_i = g_i(I_1(G), \dots, I_i(G))$ ve $Y_i = X_{\binom{i}{2}}$ olur.

::: proposition prop:expo-doob-exposure (Açığa çıkarma martingalleri Doob martingalleridir) {lean="none: rests on def:expo-exposure"}
$f$ ve $G$, @def:expo-exposure tanımındaki gibi olsun.

1. $(X_i)$, $(\mathcal{F}_i)$ filtrasyonu için bir martingaldir; $X_0 = \mathbb{E}[f(G)]$ ve $X_N = f(G)$'dir.
2. $(Y_i)$, $(\mathcal{F}'_i)$ için bir martingaldir; $Y_1 = \mathbb{E}[f(G)]$ ve $Y_n = f(G)$'dir.
3. $H$ ile $H'$ tam olarak bir ikilide farklı olduğunda hep $|f(H) - f(H')| \le 1$ ise $1 \le i \le N$ için $|X_i - X_{i-1}| \le 1$ olur. $H$ ile $H'$ yalnızca ortak bir köşeyi içeren ikililerde farklı olduğunda hep $|f(H) - f(H')| \le 1$ ise $2 \le i \le n$ için $|Y_i - Y_{i-1}| \le 1$ olur.
:::

::: proof
1. $\mathcal{F}_i$ $\sigma$-cebirleri artar, dolayısıyla bir filtrasyon oluşturur (P3, @def:mart-filtration). $X_i$, sınırlı $f(G)$ değişkeninin $\mathcal{F}_i$ verildiğindeki koşullu beklenen değeridir, dolayısıyla $(X_i)$, P3, @prop:mart-examples önermesinin 4. maddesindeki Doob martingalidir. $\mathcal{F}_0$ $\sigma$-cebiri aşikârdır, bu yüzden $X_0 = \mathbb{E}[f(G)]$. Bütün ikililerin göstergeleri $G$'yi belirler, bu yüzden $X_N = f(G)$.

2. $(\mathcal{F}'_i)$, $(\mathcal{F}_i)$'nin bir alt dizisidir, dolayısıyla aynı argüman geçerlidir. $[1]$'in içinde ikili yoktur, bu yüzden $\mathcal{F}'_1$ aşikârdır.

3. @eq:expo-average ve göstergelerin bağımsızlığı gereğince $g_{i-1}(a) = (1 - p) \, g_i(a, 0) + p \, g_i(a, 1)$. Her $G_{a0b}$ çizgesi $G_{a1b}$'den yalnızca $e_i$ ikilisinde farklıdır, dolayısıyla $|g_i(a, 1) - g_i(a, 0)| \le 1$. Demek ki $X_i - X_{i-1}$ ya $p (g_i(a, 0) - g_i(a, 1))$'e ya da $(1 - p)(g_i(a, 1) - g_i(a, 0))$'a eşittir ve mutlak değeri en çok 1'dir. Köşelerin açığa çıkarılması için $k = \binom{i - 1}{2}$ ve $r = i - 1$ olsun; $r$, $j < i$ olan $\{j, i\}$ ikililerinin sayısıdır. Aynı yolla $g_k(a)$, $c \in \{0, 1\}^r$ üzerinden $g_{k + r}(a, c)$ değerlerinin ağırlıklı bir ortalamasıdır. Çizgeler yalnızca $i$ köşesindeki ikililerde farklı olduğundan böyle herhangi iki değerin farkı en çok 1'dir. Demek ki $Y_i = g_{k + r}(a, c)$'nin bu değerlerin ortalaması olan $Y_{i-1}$'e uzaklığı en çok 1'dir.
:::

::: example ex:expo-clique-four (Dört köşede klik sayısı)
$\omega(G)$, $G$'nin klik sayısı, yani bir kliğin en büyük büyüklüğü olsun ve $G = G(4, 1/2)$ olsun. $[4]$ üzerindeki 64 çizgenin 1'inde $\omega = 1$, 40'ında $\omega = 2$, 22'sinde $\omega = 3$ ve 1'inde $\omega = 4$'tür. Dolayısıyla $X_0 = \mathbb{E}[\omega(G)] = 151/64 \approx 2.36$. $\{1, 2\}$ bir ayrıtsa 32 çizge kalır ve $X_1 = 81/32$ olur. Bir ayrıt eklemek ya da silmek $\omega$'yı en çok 1 değiştirir, bu yüzden her adımın büyüklüğü en çok 1'dir. @fig:expo-exposure koşullu beklenen değerlerin ağacının tamamını gösteriyor.
:::

::: figure fig:expo-exposure {fig=d4-expo-exposure width=1}
$G(4, 1/2)$'nin klik sayısının ayrıt açığa çıkarma martingali. Her koşullu beklenen değer, iki çocuğunun ortalamasıdır. İşaretli yol, ayrıtları $\{1, 2\}, \{1, 3\}, \{1, 4\}, \{3, 4\}$ olan çizgeyi izler (tohum 7): $151/64, 81/32, 11/4, 19/8, 11/4, 5/2, 3$.
:::

@eq:expo-average eşitliğindeki ortalamalar küçük çizgeler için bir algoritma verir.

::: algorithm alg:expo-exposure-path (Bir açığa çıkarma martingalinin yolu)
1. her $x \in \{0, 1\}^N$ için $a[x] = f(G_x)$ olsun; burada $x_j = 1$ olduğunda $G_x$'te $e_j$ ayrıtı vardır
2. $X_N = a[x^*]$ olsun; burada $x^*$, verilen çizgenin göstergelerini içerir
3. $k = N, N - 1, \dots, 1$ için: $x$'i ilk $k - 1$ göstergesiyle indislenen her $a[x]$'in yerine $(1 - p) \, a[x, 0] + p \, a[x, 1]$ koyun ve $X_{k-1}$, $x^*$'ın ilk $k - 1$ göstergesindeki değer olsun
4. $X_0, \dots, X_N$'yi döndürün
:::

Programa $2^N$ değer gerekir, bu yüzden $N = 21$ olan $n = 7$'de durur.

```go file=examples/D4/martingale/martingale.go region=exposure
// ExposurePath gives the edge exposure martingale X_0, ..., X_m of f for G(n, p) along the graph g, where n = g.N,
// m = C(n, 2) and the edges come in the order of Edges: X_i is the mean of f over G(n, p) given that the first i
// edges agree with g. The vertex exposure martingale at vertex i is X_{C(i, 2)}. It needs n <= MaxExposure and 0 <= p <= 1.
func ExposurePath(g Graph, p float64, f func(Graph) float64) ([]float64, error) {
    if g.N < 0 || g.N > MaxExposure {
        return nil, ErrSize
    }
    if !(p >= 0 && p <= 1) {
        return nil, ErrProb
    }
    edges := Edges(g.N)
    m := len(edges)
    // a[x] is f of the graph in which edge j is present when bit j of x is set.
    a := make([]float64, 1<<uint(m))
    h, _ := NewGraph(g.N)
    for x := range a {
        for v := range h.Adj {
            h.Adj[v] = 0
        }
        for j, e := range edges {
            if x>>uint(j)&1 == 1 {
                h.Toggle(e[0], e[1])
            }
        }
        a[x] = f(h)
    }
    // own holds the edges of g as a bit set in the same order.
    own := 0
    for j, e := range edges {
        if g.HasEdge(e[0], e[1]) {
            own |= 1 << uint(j)
        }
    }
    path := make([]float64, m+1)
    path[m] = a[own]
    for k := m - 1; k >= 0; k-- {
        // Average out edge k: then a[x] for x < 2^k is the mean given the edges 0, ..., k-1 of x.
        half := 1 << uint(k)
        for x := 0; x < half; x++ {
            a[x] = (1-p)*a[x] + p*a[x+half]
        }
        path[k] = a[own&(half-1)]
    }
    return path, nil
}
```

`TestExposurePath` testi bunu $G(4, 1/2)$ üzerindeki klik sayısı için çalıştırır. Yolun beklenen değerde başladığını, $\omega$'da bittiğini ve her adımda en çok 1 değiştiğini kontrol eder. @fig:expo-exposure içindeki kesin yolu da kontrol eder.

## Çizgelerin Lipschitz fonksiyonları

@prop:expo-doob-exposure önermesinin 3. maddesi, iki koşul için birer ad önerir.

::: definition def:expo-lipschitz (Ayrıt ve köşe Lipschitz fonksiyonları)
$f$, köşe kümesi $[n]$ olan çizgeler üzerinde gerçek değerli bir fonksiyon olsun.

1. Tam olarak bir ikilide farklı olan bütün $H$ ve $H'$ çizgeleri için $|f(H) - f(H')| \le 1$ ise $f$'ye **ayrıt Lipschitz fonksiyonu** (edge Lipschitz function) denir.
2. $v \in [n]$ köşesi ne olursa olsun, $v$'yi içermeyen her ikilide aynı olan bütün $H$ ve $H'$ çizgeleri için $|f(H) - f(H')| \le 1$ ise $f$'ye **köşe Lipschitz fonksiyonu** (vertex Lipschitz function) denir.
:::

::: lean def:expo-lipschitz
:::

Bir ikili bir köşe içerdiğinden köşe Lipschitz fonksiyonu ayrıt Lipschitz'dir. Ayrıt sayısı ayrıt Lipschitz'dir, ama $n \ge 3$ için köşe Lipschitz değildir. Kromatik sayı köşe Lipschitz'dir: $H$ ile $H'$, $v$ köşesi dışında aynıysa $H' - v$'yi $H - v$ gibi boyayın ve $v$'ye yeni bir renk verin; dolayısıyla $\chi(H') \le \chi(H - v) + 1 \le \chi(H) + 1$. Aynı argüman klik sayısı ve bağımsızlık sayısı için de geçerlidir. Bunlar, iki çizgenin farklı olduğu ikilileri ya da köşeleri sayan uzaklık için sabiti 1 olan [[lipschitz-map|Lipschitz dönüşümleridir]] (N3, @def:mcont-lipschitz).

## Sınırlı farklar eşitsizliği

Sonraki teorem bölümün ana aracıdır.

::: theorem thm:expo-bounded-differences (Sınırlı farklar eşitsizliği) {lean="none: McDiarmid's inequality is not in Mathlib; the martingale proof is long"}
$\xi_1, \dots, \xi_N$ bağımsız rastgele değişkenler olsun; burada $\xi_k$, değerlerini sonlu bir $\Omega_k$ kümesinde alır. $f \colon \Omega_1 \times \cdots \times \Omega_N \to \mathbb{R}$ olsun ve $c_1, \dots, c_N \ge 0$, $x$ ile $x'$ yalnızca $k$ koordinatında farklı olduğunda hep $|f(x) - f(x')| \le c_k$ koşulunu sağlasın. $C = \sum_{k=1}^N c_k^2 > 0$ ve $Z = f(\xi_1, \dots, \xi_N)$ olsun. O zaman her $t > 0$ için
$$ \mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-2t^2/C} \qquad \text{ve} \qquad \mathbb{P}(Z - \mathbb{E}Z \le -t) \le e^{-2t^2/C} . $$ {#eq:expo-bounded-differences}
:::

::: proof
$0 \le k \le N$ ve $x_j \in \Omega_j$ için $g_k(x_1, \dots, x_k) = \mathbb{E}[f(x_1, \dots, x_k, \xi_{k+1}, \dots, \xi_N)]$ olsun; bu sonlu bir toplamdır. $M_k = g_k(\xi_1, \dots, \xi_k)$ olsun. O zaman $M_0 = \mathbb{E}Z$ ve $M_N = Z$'dir ve $(M_k)$, $Z$'nin $\sigma(\xi_1, \dots, \xi_k)$ için Doob martingalidir.

$k \ge 1$ ve $y = (x_1, \dots, x_{k-1})$ sabitleyin. $\xi_k$'nin öteki değişkenlerden bağımsızlığı gereğince $g_{k-1}(y) = \mathbb{E}[g_k(y, \xi_k)]$. $\omega \in \Omega_k$ için $h(\omega) = g_k(y, \omega) - g_{k-1}(y)$ olsun. O zaman $\mathbb{E}[h(\xi_k)] = 0$. $\omega, \omega' \in \Omega_k$ için $g_k(y, \omega) - g_k(y, \omega')$ farkı, $f$'nin yalnızca $k$ koordinatında farklı olan noktalardaki farklarının bir ortalamasıdır, dolayısıyla $|h(\omega) - h(\omega')| \le c_k$. Demek ki $h(\xi_k)$, $a = \min h$ ile $[a, a + c_k]$ aralığındadır ve Hoeffding lemması (P1, @lem:lln-hoeffding-lemma) şunu verir:
$$ \mathbb{E}\big[ e^{s h(\xi_k)} \big] \le e^{s^2 c_k^2/8} \qquad \text{şu değerler için: } s \in \mathbb{R} . $$
$(\xi_1, \dots, \xi_{k-1}) = y$ verildiğinde $M_k - M_{k-1}$ adımı $h(\xi_k)$'ye eşittir ve $\xi_k$ dağılımını korur. $y$ üzerinden toplayınca
$$ \mathbb{E}\big[ e^{s (M_k - M_0)} \big] = \sum_y \mathbb{P}\big( (\xi_1, \dots, \xi_{k-1}) = y \big) \, e^{s (g_{k-1}(y) - M_0)} \, \mathbb{E}\big[ e^{s h(\xi_k)} \big] \le e^{s^2 c_k^2/8} \, \mathbb{E}\big[ e^{s (M_{k-1} - M_0)} \big] . $$
$k$ üzerinde tümevarımla $\mathbb{E}[e^{s(Z - \mathbb{E}Z)}] \le e^{s^2 C/8}$. $s > 0$ için Markov eşitsizliği (P1, @thm:markov-inequality) $\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-st + s^2 C/8}$ verir. $s = 4t/C$ seçimi $e^{-2t^2/C}$ verir. Alt kuyruk için bunu, aynı sabitleri olan $-f$'ye uygulayın.
:::

Sonlu sayıda değer alan $\xi_k \in [a_k, b_k]$ bağımsız değişkenlerinin bir toplamı için teorem, $c_k = b_k - a_k$ ile Hoeffding eşitsizliğini (P1, @thm:hoeffding) verir. P3, @prop:mart-azuma önermesinin 2. maddesi, bunun dörtte biri olan $-t^2/(2C)$ üssünü verir, çünkü her adımı uzunluğu $c_k$ olan bir aralıkla değil, $|D_k| \le c_k$ ile sınırlar. P3, @exr:mart-mcdiarmid aynı iyileştirmeyi ana hatlarıyla verir. Teorem, keyfî ölçülebilir uzaylardaki değişkenler için de geçerlidir [@mcdiarmid1989].

$G(n, p)$'nin bir fonksiyonu için koordinatların iki doğal seçimi vardır.

::: corollary cor:expo-graph-lipschitz (Rastgele çizgelerin Lipschitz fonksiyonları) {lean="none: rests on thm:expo-bounded-differences"}
$n \ge 2$ ile $G = G(n, p)$, $N = \binom{n}{2}$ ve $\lambda > 0$ olsun.

1. $f$ ayrıt Lipschitz ise $\mathbb{P}\big( f(G) - \mathbb{E}f(G) \ge \lambda \sqrt{N} \big) \le e^{-2\lambda^2}$.
2. $f$ köşe Lipschitz ise $\mathbb{P}\big( f(G) - \mathbb{E}f(G) \ge \lambda \sqrt{n - 1} \big) \le e^{-2\lambda^2}$.

Aynı sınırlar $\mathbb{P}(f(G) - \mathbb{E}f(G) \le -\lambda \sqrt{N})$ ve $\mathbb{P}(f(G) - \mathbb{E}f(G) \le -\lambda \sqrt{n - 1})$ için de geçerlidir.
:::

::: proof
1. $\Omega_j = \{0, 1\}$ ve $c_j = 1$ ile, değişkenler olarak $N$ tane $I_j(G)$ göstergesini alın. O zaman $C = N$'dir ve @thm:expo-bounded-differences, $t = \lambda \sqrt{N}$ ile sınırı verir.
2. $k = 2, \dots, n$ için $\xi_k$, $j < k$ olan $\{j, k\}$ ikililerinin göstergelerinin vektörü olsun; değerlerini $\Omega_k = \{0, 1\}^{k - 1}$ kümesinde alır. Bu $n - 1$ vektör, ayrık ikili kümeleri kullandığından bağımsızdır ve birlikte $G$'yi belirler. $\xi_k$'nin değişmesi yalnızca $k$ köşesindeki ikilileri değiştirir, dolayısıyla $c_k = 1$, $C = n - 1$ olur ve $t = \lambda \sqrt{n - 1}$ sınırı verir.
:::

İki ispatın martingalleri, $f$'nin ayrıt ve köşe açığa çıkarma martingalleridir. Köşeli biçim, $n$ yerine $\sqrt{n}$ büyüklüğünde bir pencere verir, ama daha güçlü olan koşulu gerektirir.

::: example ex:expo-triangles (Üçgenlerin sayısı)
$T$, $G(30, 1/2)$'nin üçgenlerinin sayısı olsun. O zaman $\mathbb{E}T = \binom{30}{3}/8 = 507.5$'tir ve bir ikili 28 üçgende bulunur, dolayısıyla bir ikilinin değişmesi $T$'yi en çok 28 değiştirir. Demek ki $T/28$ ayrıt Lipschitz'dir ve @cor:expo-graph-lipschitz sonucunun 1. maddesi, iki kuyrukla birlikte, şunu verir:
$$ \mathbb{P}(|T - 507.5| \ge 28 s) \le 2 e^{-2 s^2/435} \qquad \text{şu değerler için: } s > 0 . $$
Sınır yalnızca $s > 12.2$ için 1'in altında, yalnızca $s > 28.3$ için 0.05'in altındadır. $T$'nin varyansı $5582.5$'tir, dolayısıyla standart sapması yaklaşık $74.7$, 28'lik birimlerle $2.67$'dir. @fig:expo-bounded sınırı örneklerle karşılaştırıyor.
:::

::: figure fig:expo-bounded {fig=d4-expo-bounded width=1}
$G(30, 1/2)$'nin üçgenlerinin sayısı $T$: 2000 örnek (tohum 8) arasında $|T - 507.5| \ge 28 s$ olanların oranı ve karşısında @ex:expo-triangles örneğinin $\min(1, 2e^{-2s^2/435})$ sınırı. Gözlenen oran $s = 2$'de 0.4585, $s = 4$'te 0.1285'tir.
:::

Sınırın Gauss biçimi doğrudur, ama ölçeği yanlıştır, çünkü teorem en kötü ikilinin bedelini öder.

::: check chk:expo-exposure
1. @ex:expo-clique-four örneğinde $\{1, 2\}$ bir ayrıt olmadığında $X_1$'i bulun.
2. Bir çizgenin yalıtılmış köşelerinin sayısı ayrıt Lipschitz midir? Köşe Lipschitz midir?
3. Hilesiz bir paranın 100 atışındaki turaların sayısı için @thm:expo-bounded-differences, $t = 15$ ile ne verir?
:::

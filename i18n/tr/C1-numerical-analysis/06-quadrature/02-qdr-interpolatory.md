---
title: İnterpolasyona dayalı kurallar
source: content/C1-numerical-analysis/06-quadrature/02-qdr-interpolatory.md
source_hash: "5073933e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, $f$ değerlerinden geçen bir doğrunun ve bir parabolün integralini alarak yamuk kuralını ve Simpson kuralını buldu. Bu fikir istenen sayıda noktaya genişler: $f$ yerine onun interpolasyon polinomunu alın ve bunun integralini kesin olarak hesaplayın.

## Kuadratür kuralları ve dereceleri

$I(f) = \int_a^b f(x) \, dx$ olsun. $n$ düğümlü bir kuadratür kuralı şu formüldür:
$$ Q_n(f) = \sum_{j = 1}^{n} w_j \, f(x_j) $$ {#eq:qdr-rule}
Burada düğümler $x_j \in [a, b]$ farklı noktalardır ve ağırlıklar $w_j$ gerçek sayılardır. Kuralın hatası $E(f) = I(f) - Q_n(f)$ ile verilir. $I$ ve $Q_n$, $f$'ye göre doğrusaldır, bu yüzden $E$ de doğrusaldır.

::: definition def:qdr-degree-exactness (Kesinlik derecesi)
$Q_n(f) = I(f)$ ise $Q_n$ kuralı $f$ için kesindir. $Q_n$ kuralının **kesinlik derecesi** (degree of exactness), $Q_n$'in derecesi en çok $d$ olan her polinom için kesin olduğu en büyük $d$ sayısıdır.
:::

::: lean def:qdr-degree-exactness
:::

Doğrusallık nedeniyle, derece ancak ve ancak $Q_n$ kuralı $1, x, \dots, x^{d}$ için kesinse en az $d$'dir. $\frac{b - a}{2}(f(a) + f(b))$ yamuk kuralı $1$ ve $x$ için kesindir ama $x^{2}$ için kesin değildir, bu yüzden derecesi 1'dir. Simpson kuralının derecesi, N1'in gösterdiği gibi 3'tür (@eq:num-simpson-panel). Bir karşı örnek: $[0, 1]$ üzerinde $f(0) + f(1)$ kuralı $f = 1$ için $2$ verir, bu yüzden kesinlik derecesi yoktur.

Düğümler verildiğinde, dereceyi olabildiğince büyük yapan ağırlıklar interpolasyondan gelir. $\ell_j$, düğümlerin Lagrange tabanı polinomları olsun ve $\ell_j(x_i) = \delta_{ij}$ sağlansın. $p = \sum_j f(x_j) \ell_j$ de derecesi en çok $n - 1$ olan interpolasyon polinomu olsun. O zaman
$$ \int_a^b p(x) \, dx = \sum_{j = 1}^{n} f(x_j) \int_a^b \ell_j(x) \, dx . $$
$w_j = \int_a^b \ell_j$ ağırlıklı kurala bu düğümlerin interpolasyona dayalı kuralı denir.

::: proposition prop:qdr-interpolatory (İnterpolasyona dayalı kurallar)
$n$ farklı düğümlü bir kuralın kesinlik derecesi ancak ve ancak ağırlıkları $w_j = \int_a^b \ell_j(x) \, dx$ ise en az $n - 1$'dir.
:::

::: proof
Derece en az $n - 1$ ise kuralı derecesi $n - 1$ olan $\ell_j$'ye uygulayın: $\int_a^b \ell_j = Q_n(\ell_j) = \sum_i w_i \ell_j(x_i) = w_j$. Tersine, $w_j = \int \ell_j$ olsun ve $q$ polinomunun derecesi en çok $n - 1$ olsun. İki taraf da $q$'yu $n$ düğümde interpole ettiği için $q = \sum_j q(x_j) \ell_j$ olur, dolayısıyla $Q_n(q) = \sum_j q(x_j) \int \ell_j = \int q$.
:::

::: lean prop:qdr-interpolatory
:::

İnterpolasyona dayalı bir kuralın hatası, interpolasyon hatasından, yani @thm:itp-error ile verilen sonuçtan çıkar: $f \in C^{n}[a, b]$ ve $\lvert f^{(n)} \rvert \le M_n$ ise şu sınır geçerlidir:
$$ \lvert E(f) \rvert = \Bigl\lvert \int_a^b (f - p) \Bigr\rvert \le \frac{M_n}{n!} \int_a^b \lvert \ell(x) \rvert \, dx , $$ {#eq:qdr-interpolatory-error}
Burada $\ell(x) = \prod_j (x - x_j)$, @def:itp-node-polynomial içindeki düğüm polinomudur. @sec:qdr-peano daha keskin sabitler verir.

## Newton-Cotes formülleri

::: definition def:qdr-newton-cotes (Newton-Cotes formülleri)
$n \ge 1$ ve $h = (b - a)/n$ olsun. $n + 1$ düğümlü kapalı **Newton-Cotes formülü** (Newton-Cotes formula), $a + jh$, $j = 0, \dots, n$ eşit aralıklı düğümlerinin interpolasyona dayalı kuralıdır. $n - 1$ düğümlü açık Newton-Cotes formülü ise $a + jh$, $j = 1, \dots, n - 1$ iç düğümlerinin interpolasyona dayalı kuralıdır.
:::

::: lean def:qdr-newton-cotes
:::

$x = a + th$ değişken değiştirmesiyle kapalı kuralın ağırlıklarının $h \alpha_j$ olduğu görülür. Buradaki $\alpha_j$ sayıları yalnızca $n$'ye bağlıdır. Bunlar $k = 0, \dots, n$ için $\sum_{j = 0}^{n} \alpha_j \, j^{k} = n^{k + 1}/(k + 1)$ moment denklemlerini sağlar. Aşağıdaki Go fonksiyonu bu denklemleri `math/big` ile kesin rasyonel aritmetikte kurar ve yok etme ile çözer, böylece ağırlıklar kesir olarak çıkar:

```go file=examples/C1/quad/quad.go region=newton-cotes
m := n + 1
A := make([][]*big.Rat, m) // the rows k = 0, ..., n of the system, with the right side in column m
for k := range A {
    A[k] = make([]*big.Rat, m+1)
    for j := 0; j < m; j++ {
        A[k][j] = new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(k)), nil))
    }
    nk := new(big.Int).Exp(big.NewInt(int64(n)), big.NewInt(int64(k+1)), nil)
    A[k][m] = new(big.Rat).SetFrac(nk, big.NewInt(int64(k+1)))
}
```

İlk kurallar şunlardır:

| $n$ | $\alpha_0, \dots, \alpha_n$ | ad | derece |
| --- | --- | --- | --- |
| 1 | $\frac{1}{2}, \frac{1}{2}$ | yamuk | 1 |
| 2 | $\frac{1}{3}, \frac{4}{3}, \frac{1}{3}$ | Simpson | 3 |
| 3 | $\frac{3}{8}, \frac{9}{8}, \frac{9}{8}, \frac{3}{8}$ | Simpson'ın $\frac{3}{8}$ kuralı | 3 |
| 4 | $\frac{14}{45}, \frac{64}{45}, \frac{8}{15}, \frac{64}{45}, \frac{14}{45}$ | Boole | 5 |

Derece tek $n$ için $n$, çift $n$ için $n + 1$'dir. Kural, $[a, b]$ aralığının orta noktası $c$'ye göre simetriktir. Bu yüzden çift $n$ için, integralin yaptığı gibi, tek fonksiyon $(x - c)^{n + 1}$ için 0 verir. Üç düğümlü Simpson kuralının derecesi dört düğümlü $\frac{3}{8}$ kuralının derecesiyle aynıdır, bu yüzden çift kurallar kullanılır. En basit açık kural, $n = 2$ için orta nokta kuralıdır: $(b - a) f(\frac{a + b}{2})$.

## Negatif ağırlıklar

@fig:qdr-newton-cotes-weights, $n = 2, \dots, 12$ için ağırlıkları gösterir. $n = 7$'ye kadar ağırlıklar pozitiftir. $n = 8$ için üç ağırlık negatiftir: $\alpha_2 = \alpha_6 = -\frac{3712}{14\,175}$ ve $\alpha_4 = -\frac{3632}{2835}$. $n = 10$'dan itibaren ağırlıkların işaretleri sırayla değişir ve ağırlıklar büyür.

::: figure fig:qdr-newton-cotes-weights {fig=c1-qdr-newton-cotes-weights width=0.95}
$[0, 1]$ üzerinde $n = 2$ ile $12$ arasındaki kapalı Newton-Cotes kurallarının $\alpha_j/n$ ağırlıkları, $j/n$ düğümlerinde çubuklarla çizilmiştir; her satırda toplamları 1'dir. Negatif ağırlıklar vurgu renginde gösterilmiştir. İlk olarak $n = 8$ için görünürler ve $n = 12$ için en büyük ağırlıklar yaklaşık $\pm 1.4$'tür, öyle ki büyüklüklerinin toplamı $7.5$ olur.
:::

Negatif ağırlıklar neden zarar verir? Her $f(x_j)$ değerinin yuvarlamadan ya da ölçümden gelen bir $\varepsilon_j$ hatası varsa ve $\lvert \varepsilon_j \rvert \le \varepsilon$ ise kural $\sum_j w_j \varepsilon_j$ kadar değişir. Bu değişim $\varepsilon \sum_j \lvert w_j \rvert$ kadar büyük olabilir. Pozitif ağırlıklarda $\sum_j \lvert w_j \rvert = \sum_j w_j = b - a$ olur ve bu en küçük olası değerdir. $n = 12$ için çarpan $7.5 (b - a)$'dır ve $n$ ile üstel olarak büyür [@davis1984]. Aynı toplam, pürüzsüz bir $f$ için hatada da görünür: $q$, derecesi en çok kuralın derecesi $d$ olan herhangi bir polinom ise şu eşitsizlik geçerlidir:
$$ \lvert E(f) \rvert = \lvert E(f - q) \rvert \le \Bigl( b - a + \sum_j \lvert w_j \rvert \Bigr) \max_{[a, b]} \lvert f - q \rvert . $$ {#eq:qdr-lebesgue-bound}
Ağırlıklar büyük olduğunda iyi bir polinom yaklaşımı küçük bir hatayı garanti etmez. $[-1, 1]$ üzerinde Runge fonksiyonu $1/(1 + 25 x^{2})$ için, $n = 2, 4, 8, 12, 16, 20$ olan kapalı Newton-Cotes kurallarının $Q - I$ farkları $0.81$, $-0.075$, $-0.25$, $-0.61$, $-1.8$ ve $-5.9$'dur. Kurallar, Bölüm 3'teki eşit aralıklı interpolasyon polinomları gibi ıraksar.

Çare, dereceyi düşük tutmak ve çok sayıda panel kullanmaktır. N1'in bileşik kuralları, yani yamuk kuralı $T_n$ ve Simpson kuralı $S_n$, sabit dereceli bir kuralı $n$ küçük panelin her birine uygular. Ağırlıkları pozitiftir ve hataları $h^{2}$ ve $h^{4}$ gibi azalır. @sec:qdr-euler-maclaurin, yamuk kuralının mertebesini yeni ağırlıklar kullanmadan nasıl yükselteceğinizi gösterir. @sec:qdr-gauss ise düğümleri kaydırarak tek bir kuralın derecesini, tüm ağırlıkları pozitif tutarak nasıl yükselteceğinizi gösterir.

::: pitfall pit:qdr-high-order-newton-cotes
$n = 10$ için bir Newton-Cotes ağırlık tablosu, derecesi 11 olduğu için Simpson kuralına göre bir ilerleme gibi görünür. Uygulamada bu kural yuvarlama hatalarını ve veri hatalarını büyütür ve Runge fonksiyonu gibi fonksiyonlar için yakınsamaz. Düşük dereceli bileşik kurallar ya da ağırlıklarının hepsi pozitif olan Gauss veya Clenshaw-Curtis kuralları kullanın.
:::

::: check chk:qdr-interpolatory
1. Moment denklemlerini kullanarak $n = 3$ olan kapalı kuralın $\alpha_0, \alpha_1, \alpha_2, \alpha_3$ ağırlıklarını bulun.
2. Derecesi en az 0 olan her kural için $\sum_j w_j = b - a$ olduğunu gösterin.
3. $f$ değerleri en çok $10^{-10}$ hata taşısın. $[0, 1]$ üzerinde $n = 12$ olan kapalı kuralın ve Simpson kuralının sonuçtaki hatasını sınırlayın.
:::

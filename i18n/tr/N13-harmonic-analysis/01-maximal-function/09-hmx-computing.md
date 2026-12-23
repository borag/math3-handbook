---
title: "Hesaplama"
source: content/N13-harmonic-analysis/01-maximal-function/09-hmx-computing.md
source_hash: "b8b61801"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a_j \ge 0$ sayılarının bir $a_0, \dots, a_{N-1}$ tablosu, $[j, j + 1)$ üzerinde değeri $a_j$ ve $[0, N)$'nin dışında $0$ olan $f$ basamak fonksiyonu demektir. $M_d f$'yi ve $\{M_+ f > \alpha\}$ kümesini kesin formüllerden, $N$ ile orantılı bir sürede hesaplarız.

## Dyadik maksimal fonksiyon

$N = 2^m$ olsun. $[0, N)$ içindeki, uzunluğu en az $1$ olan dyadik aralıklar $2N - 1$ düğümlü bir ikili ağaç oluşturur: kök $[0, N)$'dir, yapraklar ise $N$ basamaktır. Tanım her yaprakta, yaprak ve onun üstündeki $m$ düğüm üzerindeki ortalamaların maksimumunu ister. İki yaprağın düğümlerinin çoğu ortaktır. Bu yüzden ağaçta ortalamalar için bir kez yukarı, maksimumlar için bir kez aşağı gideriz.

::: algorithm alg:hmx-dyadic (Bir tablonun dyadik maksimal fonksiyonu)
1. girdi: $N = 2^m$ ile $a_0, \dots, a_{N-1} \ge 0$ sayıları
2. $j = 0, \dots, N - 1$ için $t_{N + j} = a_j$ olsun
3. $i = N - 1, \dots, 1$ için $t_i = \frac12 (t_{2i} + t_{2i+1})$ olsun
4. $i = 2, \dots, 2N - 1$ için $t_i = \max(t_i, t_{\lfloor i/2 \rfloor})$ olsun
5. $M_d f$'nin basamaklar üzerindeki değerleri olan $t_N, \dots, t_{2N-1}$'i döndürün
:::

$i$ düğümünün çocukları $2i$ ve $2i + 1$, öncülü $\lfloor i/2 \rfloor$'dir. 3. adımdan sonra $t_i$, $i$ düğümü üzerindeki ortalamadır. 4. adımdan sonra bu düğüm ve onun üstündeki bütün düğümler üzerindeki en büyük ortalamadır, çünkü öncül, çocuklarından önce gelir. $[0, N)$'den büyük aralıkların ortalaması daha büyük değildir ve $1$'den kısa aralıkların ortalaması kendi basamaklarınınkidir, dolayısıyla hiçbir şeyi değiştirmezler.

```go file=examples/N13/maximal/maximal.go region=dyadic
n := len(a)
t := make([]float64, 2*n)
copy(t[n:], a)
for i := n - 1; i >= 1; i-- {
    t[i] = (t[2*i] + t[2*i+1]) / 2
}
for i := 2; i < 2*n; i++ {
    t[i] = math.Max(t[i], t[i/2])
}
return t[n:]
```

$0, 0, 1, 4, 0, 0, 3, 0$ tablosu için ortalamalar, çiftler üzerinde $0, \frac52, 0, \frac32$, yarılar üzerinde $\frac54$ ve $\frac34$, bütünün üzerinde $1$'dir. Sonuç $\frac54, \frac54, \frac52, 4, 1, 1, 3, \frac32$'dir. $2$ yüksekliğinde $\{M_d f > 2\}$ kümesi, uzunluğu $3$ olan $[2, 4) \cup [6, 7)$'dir ve onun üzerinde $\int f = 8$'dir. Zayıf sınır $2 \cdot 3 \le 8$ olduğunu söyler.

## Gölgedeki küme

$\{M_+ f > \alpha\}$ için @lem:hmx-rising-sun lemmasının $F(x) = \int_0^x f \, dy - \alpha x$ fonksiyonunu kullanırız. Bu fonksiyon her basamak üzerinde $a_j - \alpha$ eğimiyle doğrusaldır. Sağdan sola gideriz ve $F$'nin, geçtiğimiz parça üzerindeki en büyük $T$ değerini tutarız. $[j, j + 1)$'in bir noktası, bu basamağın daha sonraki bir noktası daha yüksekteyse ya da $F(x) < T$ ise gölgededir.

::: algorithm alg:hmx-rising-sun (Bir tablonun $\{M_+ f > \alpha\}$ kümesi)
1. girdi: $a_0, \dots, a_{N-1} \ge 0$ sayıları ve $\alpha > 0$
2. $F_0 = 0$ ve $j = 0, \dots, N - 1$ için $F_{j+1} = F_j + a_j - \alpha$ olsun ve $T = F_N$ olsun
3. $j = N - 1, \dots, 0$ için: $a_j > \alpha$ ya da $F_j < T$ ise $s = 0$, değilse $s = \min\big( 1, \frac{F_j - T}{\alpha - a_j} \big)$ olsun. Kümenin bu basamaktaki parçası, $j$ noktası farkıyla, $(j + s, j + 1)$'dir. Sonra $T$'nin yerine $\max(T, F_j)$ koyun
4. kümenin $0$'ın solundaki parçası $(-\frac{T}{\alpha}, 0)$'dır
:::

3\. adımda $a_j - \alpha \le 0$ eğimi, $F$'nin basamak üzerinde $F_j$'den başlayarak düştüğü anlamına gelir ve $F$, $\frac{F_j - T}{\alpha - a_j}$ uzunluğundan sonra $T$'nin altındadır. $F_j = T$ ve $a_j = \alpha$ için oran $1$ olarak okunur, çünkü o zaman $F$ basamak üzerinde sabittir. $N$'nin sağında $F$ fonksiyonu düşer, dolayısıyla orada hiçbir nokta gölgede değildir. $0$'ın solunda $F(x) = -\alpha x$'tir ve bu, $x > -\frac{T}{\alpha}$ için $T$'nin altındadır.

Aynı tablo ve $\alpha = 2$ için paketin `RisingSun` fonksiyonu, @fig:hmx-rising-sun içindeki iki gölgeyi bulur. Testler @eq:hmx-rising-sun eşitliğini rastgele tablolar için $12$ basamağa kadar kontrol eder. $M_-$ için küme, ters sıradaki tablodan gelir. @eq:hmx-uncentred-line gereğince iki kümenin birleşimi $\{\widetilde{M}f > \alpha\}$'dır.

Merkezli fonksiyonun böyle bir eşitliği yoktur ve değerlerini nokta nokta hesaplarız. $(x - r, x + r)$ üzerindeki ortalama, $x - r$ ya da $x + r$'nin bir tam sayı olduğu iki yarıçap arasında $r$'ye göre monotondur. Demek ki $Mf(x)$, en çok $N + 2$ ortalamanın en büyüğüdür. @exr:hmx-compute bunu kullanır.

::: check chk:hmx-computing
1. @alg:hmx-dyadic algoritmasını $2, 0, 0, 6$ tablosuna uygulayın.
2. @alg:hmx-rising-sun algoritmasını $N = 1$ ve $\alpha = 1$ ile $3$ tablosuna uygulayın. Eşitliği kontrol edin.
3. @alg:hmx-dyadic, $N = 2^m$ için kaç toplama ve karşılaştırma kullanır?
:::

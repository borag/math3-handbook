---
title: Çok değişkenli integrallerin hesaplanması
source: content/N2-multivariable-calculus/10-multiple-integrals/07-mult-cubature.md
source_hash: "2304a81b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fubini teoremi bir çift katlı integrali tek değişkenli iki integrale çevirir, ama iç integralin çoğu zaman bir formülü yoktur ve bölge de elverişsiz olabilir. O zaman hesaplama yaparız. Tek değişkenli bir kurala kuadratür kuralı dendiği gibi, bir katlı integrali $f$ değerlerinin ağırlıklı bir toplamıyla yaklaşık olarak veren kurala **kübatür kuralı** (cubature rule) denir. Bu kısım iki tür kural verir: bir ızgara kullanan çarpım kuralları ve rastgele noktalar kullanan Monte Carlo yöntemi.

## Çarpım kuralları

$[0, 1]$ üzerinde $t_1, \dots, t_m$ düğümlerine ve $w_1, \dots, w_m$ ağırlıklarına sahip bir kural alın. Yani $\int_0^1 g \approx \sum_j w_j g(t_j)$ olsun. $k$ parçalı bileşik orta nokta kuralında $t_j = (j - \frac12)/k$ ve $w_j = 1/k$ olur. N1'deki bileşik Simpson kuralında (@def:simpson-rule), parça sayısı $k$ çiftse $j = 0, \dots, k$ için $t_j = j/k$ olur ve ağırlıklar $1, 4, 2, 4, \dots, 2, 4, 1$ sayılarının $1/(3k)$ ile çarpımıdır. Fubini teoreminin izin verdiği gibi, kuralı her değişkene sırayla uygulayın. Birim karede şu elde edilir:
$$ \iint_{[0,1]^2} f \, dA = \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx \approx \sum_{i=1}^m w_i \sum_{j=1}^m w_j f(t_i, t_j) . $$
Köşeleri $\mathbf{a}$ ve $\mathbf{b}$ olan bir kutuda önce $[0, 1]^n$ kümesini kutunun üzerine taşırız.

::: algorithm alg:cubature (Kutuda çarpım kuralı)
1. girdi: $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ kutusu üzerinde bir $f$ ve $[0, 1]$ üzerinde düğümleri $t_1, \dots, t_m$, ağırlıkları $w_1, \dots, w_m$ olan bir kural
2. $s = 0$ olsun
3. $1 \le j_i \le m$ olan her $(j_1, \dots, j_n)$ indis listesi için:
4. | $i = 1, \dots, n$ için $x_i = a_i + t_{j_i} (b_i - a_i)$ olsun
5. | $w_{j_1} \cdots w_{j_n} f(\mathbf{x})$ değerini $s$'ye ekleyin
6. $v(Q) \, s$ değerini döndürün
:::

Çarpım orta nokta kuralı, alt kutuların merkezlerini nokta olarak alan bir Riemann toplamıdır. Bu yüzden @eq:mult-riemann-sum-error gereğince her sürekli fonksiyonun integraline yakınsar. Pürüzsüz fonksiyonlar için, noktaları keyfî seçilmiş bir Riemann toplamından çok daha iyidir.

::: proposition prop:mult-midpoint-error (Orta nokta kuralının hatası) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
$f$, $Q$ kutusunu içeren bir açık küme üzerinde $C^2$ sınıfından olsun. Hesse matrisi (@def:hessian), $Q$ içindeki her $\mathbf{x}$ ve her $\mathbf{v}$ için $|\mathbf{v} \cdot H_f(\mathbf{x}) \mathbf{v}| \le M \lVert \mathbf{v} \rVert^2$ koşulunu sağlasın. $P$, $Q$ kutusunun çapı en çok $d$ olan alt kutulara bir bölüntüsü ve $\mathbf{c}_R$ de merkezleri olsun. O zaman şu eşitsizlik geçerlidir:
$$ \Big| \int_Q f - \sum_R f(\mathbf{c}_R) \, v(R) \Big| \le \frac{M d^2}{8} \, v(Q) . $$
:::

::: proof
Merkezi $\mathbf{c}$ olan bir $R$ alt kutusunu ve $R$ içinde bir $\mathbf{x}$ noktasını sabitleyin. $\varphi(t) = f(\mathbf{c} + t(\mathbf{x} - \mathbf{c}))$ olsun. İki kez uygulanan zincir kuralına (@thm:chain-rule-rn) göre $\varphi'(0) = \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c})$ ve $\varphi''(t) = (\mathbf{x} - \mathbf{c}) \cdot H_f(\mathbf{c} + t(\mathbf{x} - \mathbf{c})) (\mathbf{x} - \mathbf{c})$ olur. Tek değişkenli Taylor teoremi (@thm:taylor-lagrange) şunu verir:
$$ f(\mathbf{x}) = f(\mathbf{c}) + \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c}) + r(\mathbf{x}) , \qquad |r(\mathbf{x})| \le \tfrac12 M \lVert \mathbf{x} - \mathbf{c} \rVert^2 \le \tfrac18 M d^2 , $$
çünkü $\lVert \mathbf{x} - \mathbf{c} \rVert \le d/2$ olur. $R$ kutusu $\mathbf{c}$ etrafında simetriktir, bu yüzden her $i$ için $\int_R (x_i - c_i) \, d\mathbf{x} = 0$ olur ve doğrusal terimin integrali 0'dır. Dolayısıyla $|\int_R f - f(\mathbf{c}) v(R)| \le \frac18 M d^2 v(R)$ olur. Bunu $R$ üzerinden toplayın ve @thm:mult-integral-properties teoreminin 5. maddesini kullanın.
:::

$[0, 1]^n$ birim küpünün her kenarını $k$ parçaya bölün. O zaman $d = \sqrt{n}/k$ olur ve kural $N = k^n$ nokta kullanır, yani hatası en çok $\frac{nM}{8} N^{-2/n}$ kadardır. Düzlemde bu $N^{-1}$'dir, ama 10 boyutta $N^{-1/5}$ olur: hatayı yarıya indirmek için 32 katı kadar nokta gerekir. $C^4$ sınıfından fonksiyonlar için çarpım Simpson kuralının hatası $k^{-4} = N^{-4/n}$ mertebesindedir ve yüksek boyutta aynı duvara takılır. Buna boyut laneti denir.

`examples/N2/cubature` içindeki `Product` fonksiyonu @alg:cubature algoritmasını izler. İndis listelerini bir sayacın basamakları gibi dolaşır.

```go file=examples/N2/cubature/cubature.go region=product
n, m := len(a), len(t)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
j := make([]int, n) // the index of the node in each coordinate
x := make([]float64, n)
s := 0.0
for {
    wt := 1.0
    for i := range n {
        x[i] = a[i] + t[j[i]]*(b[i]-a[i])
        wt *= w[j[i]]
    }
    s += wt * f(x)
    i := 0 // step to the next index, like a counter with n digits
    for i < n && j[i] == m-1 {
        j[i] = 0
        i++
    }
    if i == n {
        return vol * s
    }
    j[i]++
}
```

$\iint_{[0,1]^2} e^{x+y} \, dA = (e - 1)^2$ için test, önce $k$ değerini, sonra orta nokta kuralının nokta sayısını ve hatasını, sonra Simpson kuralının nokta sayısını ve hatasını yazdırır:

```text
k=2      4  -6.1e-02     9  2.0e-03
k=4     16  -1.5e-02    25  1.3e-04
k=8     64  -3.8e-03    81  8.0e-06
k=16   256  -9.6e-04   289  5.0e-07
k=32  1024  -2.4e-04  1089  3.1e-08
```

Her satırda orta nokta hatası 4'e, Simpson hatası 16'ya bölünür; $k^{-2}$ ve $k^{-4}$ mertebeleri de bunu öngörür.

## Monte Carlo yöntemi

P1, tek değişkenli bir integrali fonksiyonun rastgele noktalardaki ortalamasıyla tahmin eder (@alg:monte-carlo). Aynı fikir her boyuttaki bir kutuda işler. $\mathbf{X}$, $Q$ içinde düzgün rastgele seçilmiş bir nokta olsun. Yani bir $R$ alt kutusuna düşme olasılığı $v(R)/v(Q)$'dir. O zaman $f(\mathbf{X})$ değerinin beklenen değeri, $f$ fonksiyonunun $Q$ üzerindeki ortalama değeri olan $\frac{1}{v(Q)} \int_Q f$ olur. Bağımsız $N$ tane böyle nokta seçin. Zayıf büyük sayılar yasasına (@thm:weak-law) göre, $N$ değerin ortalamasının $v(Q)$ katı $\int_Q f$ değerine yakınsar. Bu tahminin standart sapması $v(Q) \, \sigma / \sqrt{N}$'dir. Burada $\sigma^2$, $f(\mathbf{X})$ değerinin varyansıdır (@def:variance). $\sigma$ değerini aynı değerlerden tahmin ederiz.

::: algorithm alg:monte-carlo-integral (Kutuda Monte Carlo integrali)
1. girdi: bir $Q$ kutusu üzerinde bir $f$ ve bir $N \ge 2$ nokta sayısı
2. $\bar y = 0$ ve $q = 0$ olsun
3. $k = 1, \dots, N$ için:
4. | $Q$ içinde düzgün bir $\mathbf{x}$ çekin: her koordinat $x_i = a_i + u_i (b_i - a_i)$, burada $u_i$, $[0, 1]$ içinde düzgün
5. | $y = f(\mathbf{x})$, $\delta = y - \bar y$, $\bar y = \bar y + \delta / k$ ve $q = q + \delta (y - \bar y)$ olsun
6. $s = \sqrt{q / (N - 1)}$ olsun
7. $v(Q) \, \bar y$ tahminini ve $v(Q) \, s / \sqrt{N}$ standart hatasını döndürün
:::

Algoritmanın 5. adımı ortalamayı ve sapmaların kareleri toplamı olan $q$ değerini, büyük toplamlar tutmadan her seferinde bir değerle günceller. Hata her boyutta yaklaşık $N^{-1/2}$'dir. Orta nokta kuralının $N^{-1}$ verdiği düzlemde bu yavaştır, ama yüksek boyutta her çarpım kuralını geride bırakır. Go fonksiyonu algoritmayı izler.

```go file=examples/N2/cubature/cubature.go region=montecarlo
n := len(a)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
x := make([]float64, n)
mean, m2 := 0.0, 0.0 // the mean of the values so far, and N-1 times their variance
for k := 1; k <= N; k++ {
    for i := range n {
        x[i] = a[i] + r.Float64()*(b[i]-a[i])
    }
    y := f(x)
    d := y - mean
    mean += d / float64(k)
    m2 += d * (y - mean)
}
s := math.Sqrt(m2 / float64(N-1)) // the sample standard deviation
return vol * mean, vol * s / math.Sqrt(float64(N))
```

Test, birim diskin alanı $\pi$ sayısını, $[-1, 1]^2$ üzerinde disk içinde 1, başka yerde 0 olan fonksiyonun integrali olarak hesaplar. $N = k^2$ nokta için $N$ değerini, orta nokta değerini ve hatasını, sonra Monte Carlo tahminini, standart hatasını ve hatasını yazdırır:

```text
N=100      3.20000  +0.05841  2.92000  0.17848  -0.22159
N=900      3.18222  +0.04063  3.13333  0.05496  -0.00826
N=10000    3.14400  +0.00241  3.11520  0.01660  -0.02639
N=90000    3.14169  +0.00010  3.15160  0.00545  +0.01001
N=1000000  3.14182  +0.00023  3.13829  0.00164  -0.00330
```

Monte Carlo hataları yaklaşık iki standart hata içinde kalır ve $N$ 10 katına çıktığında standart hata $\sqrt{10}$ kat azalır; $N^{-1/2}$ de bunu öngörür. Orta nokta kuralı burada daha iyidir, ama hataları düzensiz azalır. Fonksiyon çember üzerinde sıçrar, bu yüzden @prop:mult-midpoint-error uygulanamaz ve hata, çemberin kestiği küçük karelerden gelir.

::: check chk:mult-cubature
1. $\iint_{[0,1]^2} (x^2 + y^2) \, dA$ integraline çarpım orta nokta kuralını $k = 1$ ve $k = 2$ ile uygulayın ve kesin değer $\frac23$ ile karşılaştırın.
2. 20 boyutta, $k = 2$ olan çarpım orta nokta kuralı kaç nokta kullanır? $\sigma = 1$ ve $v(Q) = 1$ iken $0.01$ standart hata için Monte Carlo kaç noktaya ihtiyaç duyar?
:::

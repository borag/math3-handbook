---
title: Karesel değişim ve pürüzlü yollar
source: content/P3-probability-theory/13-brownian-motion/05-brown-paths.md
source_hash: "04d52950"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde Lévy inşasıyla $16$ düzeyinde üretilen bir yol alın (Go, tohum $5$). $2^{-j}$ incelikli dyadik bölüntü boyunca artımların karelerini ve mutlak değerlerini toplayın.

| incelik | $2^{-4}$ | $2^{-8}$ | $2^{-12}$ | $2^{-16}$ |
| --- | --- | --- | --- | --- |
| $\sum (\Delta B)^2$ | $1.2740$ | $0.9553$ | $1.0112$ | $0.9957$ |
| $\sum \lvert \Delta B \rvert$ | $3.36$ | $12.52$ | $51.06$ | $204.11$ |
| $\sqrt{2/\pi} \, 2^{j/2}$ | $3.19$ | $12.77$ | $51.06$ | $204.26$ |

Karelerin toplamları aralığın uzunluğu olan $1$ değerinde dengelenir. Mutlak değerlerin toplamları, incelik her $4$ kat azaldığında iki katına çıkar ve $\sqrt{2/\pi} \, 2^{j/2}$ değerini izler. Pürüzsüz bir fonksiyon bunun tersi gibi davranır. @fig:brown-quadratic-variation üç yol gösterir.

::: figure fig:brown-quadratic-variation {fig=p3-brown-quadratic-variation width=1.0 panels=2}
Lévy inşasıyla $16$ düzeyinde, numpy tohumu $5$ ile üretilen üç yol. (a) $j = 0, \ldots, 16$ için $2^{-j}$ incelikli dyadik bölüntü boyunca artımların karelerinin toplamı. Toplamlar $1$ değerinde dengelenir. (b) Mutlak artımların toplamının $2$ tabanında logaritması ve kesikli çizgi $\log_2\big(\sqrt{2/\pi} \, 2^{j/2}\big)$.
:::

::: definition def:brown-quadratic-variation (Karesel değişim)
$f : [0, t] \to \mathbb{R}$ olsun ve $\pi$, $0 = t_0 < t_1 < \cdots < t_m = t$ bölüntüsü olsun. Bölüntünün inceliği $\lvert \pi \rvert = \max_k (t_k - t_{k-1})$ olsun. Şunu tanımlayın:
$$ Q(f, \pi) = \sum_{k=1}^{m} \big(f(t_k) - f(t_{k-1})\big)^2 . $$
$\lvert \pi_n \rvert \to 0$ olan bir bölüntü dizisi boyunca $Q(f, \pi_n) \to q$ ise, $f$ fonksiyonunun $(\pi_n)$ boyunca $[0, t]$ üzerinde **karesel değişim**i (quadratic variation) $q$'dur.
:::

Sürekli türevi olan bir fonksiyonun karesel değişimi $0$'dır: ortalama değer teoremi gereğince $Q(f, \pi) \le \max \lvert f' \rvert^2 \sum_k (t_k - t_{k-1})^2 \le \max \lvert f' \rvert^2 \, \lvert \pi \rvert \, t$.

::: theorem thm:brown-quadratic-variation (Brown hareketinin karesel değişimi)
$B$ bir Brown hareketi, $t > 0$ ve $(\pi_n)$, $\lvert \pi_n \rvert \to 0$ olan $[0, t]$ bölüntüleri olsun. Bu durumda
$$ \mathbb{E}\big[(Q(B, \pi_n) - t)^2\big] = 2 \sum_k (t_k - t_{k-1})^2 \le 2 \lvert \pi_n \rvert \, t \to 0 . $$
$\sum_n \lvert \pi_n \rvert < \infty$ ise, örneğin dyadik bölüntüler için, hemen hemen kesin olarak $Q(B, \pi_n) \to t$ olur.
:::

::: proof
$\Delta_k = B_{t_k} - B_{t_{k-1}}$ ve $h_k = t_k - t_{k-1}$ yazalım. O zaman $Q(B, \pi) - t = \sum_k (\Delta_k^2 - h_k)$ olur. Terimler bağımsızdır ve ortalamaları $0$'dır. $\mathbb{E} \Delta_k^4 = 3 h_k^2$ olduğundan her birinin varyansı $3h_k^2 - h_k^2 = 2h_k^2$'dir. Toplamın varyansı $2 \sum_k h_k^2 \le 2 \lvert \pi \rvert \sum_k h_k = 2 \lvert \pi \rvert \, t$ olur. İkinci iddia için Chebyshev eşitsizliği $\mathbb{P}\big(\lvert Q(B, \pi_n) - t \rvert > \varepsilon\big) \le 2 \lvert \pi_n \rvert t / \varepsilon^2$ verir. Bu sınırların toplamı sonludur ve Borel ve Cantelli'nin birinci lemması (P1, @thm:borel-cantelli-first) hemen hemen kesin limiti verir.
:::

Go testi varyansı kontrol eder. $[0, 1]$ aralığının $64$ parçalı düzgün bölüntüsü için varyans $2 \cdot 64 \cdot 64^{-2} = 0.03125$ olur. $6$ tohumuyla üretilen $20\,000$ yol üzerinde $Q$'nun ortalaması $0.9984$, örneklem varyansı $0.03171$'dir.

::: algorithm alg:brown-quadratic-variation (Dyadik bölüntüler boyunca karesel değişim)
```go file=examples/P3/brownian/brownian.go region=qv
// QuadVar returns the sums of squared increments of a path given at the
// times k 2^-L, k = 0, ..., 2^L, along the dyadic partitions of mesh 2^-j
// for j = 0, ..., L. Entry j uses every 2^(L-j)-th point.
func QuadVar(b []float64) []float64 {
    m := len(b) - 1
    var out []float64
    for step := m; step >= 1; step /= 2 {
        q := 0.0
        for k := step; k <= m; k += step {
            d := b[k] - b[k-step]
            q += d * d
        }
        out = append(out, q)
    }
    return out
}

```
:::

::: proposition prop:brown-unbounded-variation (Sınırsız değişim)
Hemen hemen kesin olarak, $s < t$ olan her $[s, t]$ aralığında $B$'nin toplam değişimi sonsuzdur.
:::

::: proof
Rasyonel $s < t$ seçin ve $\pi_n$, $[s, t]$ aralığının dyadik bölüntüleri olsun. $V(B, \pi) = \sum_k \lvert \Delta_k \rvert$ olsun. O zaman
$$ Q(B, \pi_n) \le \max_k \lvert \Delta_k \rvert \cdot V(B, \pi_n) . $$
@thm:brown-quadratic-variation teoreminin, @thm:brown-invariance ile kaydırılmış harekete uygulanmasıyla, hemen hemen kesin olarak $Q(B, \pi_n) \to t - s > 0$ olur. Yol $[s, t]$ üzerinde düzgün süreklidir, bu yüzden $\max_k \lvert \Delta_k \rvert \to 0$ olur. Dolayısıyla $V(B, \pi_n) \to \infty$ olur. Rasyonel $s < t$ çiftleri sayılabilirdir ve her aralık böyle bir $[s, t]$ aralığı içerir.
:::

Tablodaki ortalama değişim, $h = 2^{-j}$ uzunluklu $2^j$ parça üzerinde toplanan $\mathbb{E} \lvert \Delta_k \rvert = \sqrt{2 h / \pi}$ değeridir ve $\sqrt{2/\pi} \, 2^{j/2}$ sonucunu verir. Bu yüzden $\int f \, dB$ Stieltjes integrali, $f = B$ gibi genel sürekli integrandlar için yol yol tanımlanamaz. P4'teki Itô integrali bunun yerine @thm:brown-quadratic-variation teoremini, $(dB_t)^2 = dt$ kuralı aracılığıyla kullanır.

## Hiçbir yerde türev yok

@fig:brown-zoom bir yolu üç pencerede gösterir. Zaman ekseninde her seferinde $16$ kat olmak üzere iki kez yakınlaştırır. Yakınlaştırma, türevlenebilir bir fonksiyonda olacağı gibi daha düz bir eğri göstermez.

::: figure fig:brown-zoom {fig=p3-brown-zoom width=1.0 panels=3}
Lévy inşasıyla $18$ düzeyinde, numpy tohumu $6$ ile üretilen bir yol; $t = 0.4$ çevresinde genişliği $1$, $\frac1{16}$ ve $\frac1{256}$ olan pencerelerde, her biri $1024$ adımla. İlk iki panelin her birindeki kutu bir sonraki pencereyi işaretler. Genişliği $h$ olan bir penceredeki açıklık $\sqrt{h}$ mertebesindedir, bu yüzden dikey ölçek her yakınlaştırmada $4$ kat küçülür.
:::

::: theorem thm:brown-nowhere-differentiable (Hiçbir yerde türevlenemezlik)
Hemen hemen kesin olarak, $t \mapsto B_t$ yolunun $[0, \infty)$ aralığının hiçbir noktasında sonlu bir türevi yoktur.
:::

::: proof
@thm:brown-invariance teoremindeki kaydırma sayesinde $t \in [0, 1)$ noktalarını ele almak yeterlidir. $B$'nin $t$ noktasında bir türevi olduğunu varsayalım. O zaman $s \in [t, t + 4/m]$ olan her $s$ için $\lvert B_s - B_t \rvert \le M (s - t)$ olacak şekilde $M$ ve $m$ vardır. Verilen $M$ ve $m$ için böyle bir $t$ noktası olan yolların kümesine $A_{M,m}$ diyelim. $A_{M,m}$ kümesinin, olasılığı istenildiği kadar küçük olaylar içinde kaldığını göstereceğiz.

$n \ge m$ olsun ve $k$, $(k - 1)/n \le t < k/n$ olan tam sayı olsun; o zaman $1 \le k \le n$ olur. $j = k + 1, k + 2, k + 3$ için hem $j/n$ hem $(j - 1)/n$ sayısı $[t, t + 4/n]$ aralığındadır. Bu yüzden
$$ \lvert B_{j/n} - B_{(j-1)/n} \rvert \le \lvert B_{j/n} - B_t \rvert + \lvert B_t - B_{(j-1)/n} \rvert \le \frac{8M}{n} . $$
Böylece $A_{M,m}$ şu olayın içinde kalır:
$$ \Omega_{M,n} = \bigcup_{k=1}^{n} \bigcap_{j=k+1}^{k+3} \Big\{ \lvert B_{j/n} - B_{(j-1)/n} \rvert \le \frac{8M}{n} \Big\} . $$
Üç artım bağımsızdır ve dağılımları $N(0, 1/n)$'dir; $N(0, 1)$ yoğunluğu en çok $1/\sqrt{2\pi}$ değerini alır. Dolayısıyla
$$ \mathbb{P}(\Omega_{M,n}) \le n \, \mathbb{P}\Big( \lvert Z \rvert \le \frac{8M}{\sqrt{n}} \Big)^3 \le n \Big( \frac{16 M}{\sqrt{2\pi n}} \Big)^3 \to 0 . $$
Yani $A_{M,m}$, olasılığı $0$ olan bir olayın içinde kalır. Sayılabilir çoklukta $A_{M,m}$ kümesinin birleşimi, $[0, 1)$ aralığının bir yerinde türevi olan her yolu içerir.
:::

İspat Dvoretzky, Erdős ve Kakutani'ye aittir [@dvoretzky1961]. Üç artım gerekir: iki artımla sınır $n \cdot (16M)^2 / (2\pi n)$ olur ve bu $0$'a yakınsamaz. İspat, hiçbir noktada $\limsup_{s \downarrow t} \lvert B_s - B_t \rvert / (s - t) < \infty$ olmadığını bile gösterir. Teoremi ilk kez 1933'te Paley, Wiener ve Zygmund ispatladı [@paley1933b].

Bunu N3, Bölüm 9 ile karşılaştırın. Weierstrass fonksiyonu (N3, @def:baire-weierstrass-function) hiçbir yerde türevi olmayan, açıkça verilmiş bir sürekli fonksiyondur (N3, @prop:baire-weierstrass-function). Baire teoremi, bu tür fonksiyonların $C[0, 1]$ içinde bir rezidüel küme oluşturduğunu gösterir (N3, @thm:baire-nowhere-differentiable). @thm:brown-nowhere-differentiable ise bunların tam Wiener ölçüsüne sahip olduğunu söyler. “Tipik” kavramının iki anlamı burada örtüşür.

::: check chk:brown-paths
1. $f(s) = s$ ve $[0, 1]$ aralığının $n$ parçalı düzgün bölüntüsü için $Q(f, \pi)$ değerini bulun. Limiti nedir?
2. $[0, 1]$ aralığının $0 < \frac14 < 1$ bölüntüsü için $\mathbb{E}\, Q(B, \pi)$ ve $\operatorname{Var} Q(B, \pi)$ değerlerini bulun.
3. $B_t / t$ dağılımını bulun. $t \downarrow 0$ iken $\mathbb{P}(\lvert B_t / t \rvert > 1)$ olasılığı $0$'a yakınsar mı? Bu, $B$'nin $0$ noktasındaki bir türevi hakkında ne söyler?
:::

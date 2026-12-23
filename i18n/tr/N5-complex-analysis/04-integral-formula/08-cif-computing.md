---
title: Formülle hesaplama
source: content/N5-complex-analysis/04-integral-formula/08-cif-computing.md
source_hash: "48a0062c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:cif-coefficients formülü türevleri integrallere dönüştürür. Türevleri değerlerden hesaplamak zordur, çünkü bir fark bölümü küçük bir farkı küçük bir adıma böler. Bir çember üzerindeki integral ise değerlerin ortalamasını alır ve basamak kaybına bu biçimde yol açmaz. Bu kısım, Taylor katsayılarını $f$'nin bir çember üzerindeki değerlerinden hesaplar ve hatayı bulur.

## Ayrık formül

@eq:cif-coefficients içinde $\zeta = a + r e^{it}$ koyun. O zaman $d\zeta = i r e^{it} \, dt$ olur ve şu eşitlik elde edilir:
$$ a_n = \frac{1}{2\pi r^n} \int_0^{2\pi} f(a + r e^{it}) \, e^{-int} \, dt . $$
İntegrand periyodiktir ve Bölüm 3, @eq:cint-trapezoid yamuk kuralının bu tür integraller için doğal kural olduğunu gösterdi. $N$ eşit adım ve $\omega = e^{2\pi i/N}$ ile bu kural şunu verir:
$$ \tilde a_n = \frac{1}{N r^n} \sum_{k = 0}^{N - 1} f(a + r \omega^k) \, \omega^{-kn} \quad (0 \le n < N) . $$ {#eq:cif-discrete}
Toplam, $f(a + r\omega^k)$ biçimindeki $N$ değerin ayrık bir Fourier dönüşümüdür. $N$ katsayının hepsini bir anda verir.

::: algorithm alg:cif-coefficients (Bir çember üzerindeki değerlerden Taylor katsayıları)
Girdi: bir $f$ fonksiyonu, bir $a$ merkezi, bir $r > 0$ yarıçapı, $N$ nokta sayısı ve bir $m < N$ indisi.

1. $k = 0, \dots, N - 1$ için $v_k = f(a + r \omega^k)$ hesaplayın.
2. $n = 0, \dots, m$ için $\tilde a_n = \frac{1}{N r^n} \sum_k v_k \omega^{-kn}$ hesaplayın.
3. $\tilde a_0, \dots, \tilde a_m$ değerlerini döndürün. $f^{(n)}(a)$ türevi yaklaşık olarak $n! \, \tilde a_n$ olur.
:::

Aşağıdaki Go fonksiyonu 1. ve 2. adımı yapar. $\omega^{-jk}$ değerini hesaplamadan önce $jk$ üssünü $N$ modunda indirger, böylece açılar küçük kalır.

```go file=examples/N5/cauchy/cauchy.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(c + complex(r, 0)*cmplx.Rect(1, 2*math.Pi*float64(k)/float64(n)))
}
a := make([]complex128, m+1)
for j := 0; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        s += vals[k] * cmplx.Rect(1, -2*math.Pi*float64(j*k%n)/float64(n))
    }
    a[j] = s / complex(float64(n)*math.Pow(r, float64(j)), 0)
}
```

Doğrudan toplamlar yaklaşık $N (m + 1)$ işlem ister. Hızlı Fourier dönüşümü $N$ katsayının hepsi için yaklaşık $N \log N$ işlem ister, ama küçük $N$ için doğrudan toplamlar yeterlidir.

## Örtüşme hatası

@eq:cif-discrete formülünün hatası için kesin bir ifade vardır. $a_n$ katsayısı, $N$ örnek noktasını $a_{n + N}, a_{n + 2N}, \dots$ katsayılarıyla paylaşır ve toplam bunları birbirinden ayıramaz. Buna [örtüşme]{.idx} denir.

::: proposition prop:cif-trapezoid-error (Ayrık formülün hatası) {lean="none: needs the exchange of a power series with the sums over the roots of unity; the proof is long"}
$f$, $D(a, R)$ üzerinde holomorf olsun, $0 < r < \rho < R$ olsun ve $M = \max_{C(a, \rho)} |f|$ olsun. $f(z) = \sum_m a_m (z - a)^m$ olsun. O zaman $0 \le n < N$ için
$$ \tilde a_n = \sum_{j = 0}^{\infty} a_{n + jN} \, r^{jN}, \qquad |\tilde a_n - a_n| \le \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N}, \quad q = \frac{r}{\rho} . $$ {#eq:cif-aliasing}
:::

::: proof
@thm:cif-analytic gereğince $f(a + r\omega^k) = \sum_m a_m r^m \omega^{km}$ olur ve seri mutlak yakınsaktır. Bunu @eq:cif-discrete içine koyun ve sonlu toplamla serinin sırasını değiştirin:
$$ \tilde a_n = \frac{1}{r^n} \sum_{m = 0}^{\infty} a_m r^m \cdot \frac{1}{N} \sum_{k = 0}^{N - 1} \omega^{k(m - n)} . $$
$N$, $m - n$'yi bölüyorsa iç ortalamanın her terimi $1$'dir, bu yüzden ortalama $1$ olur. Aksi hâlde $w = \omega^{m - n} \ne 1$ ve $w^N = 1$ olur, dolayısıyla $\sum_k w^k = (w^N - 1)/(w - 1)$ geometrik toplamı $0$'dır. $m \ge 0$ ve $0 \le n < N$ iken $N \mid m - n$ koşulunu sağlayan $m$ sayıları, $j \ge 0$ için $m = n + jN$ sayılarıdır. Bu, ilk formülü verir. @thm:cif-estimates gereğince $|a_{n + jN}| \le M \rho^{-n - jN}$ olur, dolayısıyla
$$ |\tilde a_n - a_n| \le \sum_{j = 1}^{\infty} M \rho^{-n} \Big( \frac{r}{\rho} \Big)^{jN} = \frac{M}{\rho^n} \, \frac{q^N}{1 - q^N} . $$
:::

Demek ki hata, $N$ arttıkça $q = r/\rho$ oranıyla geometrik olarak azalır. Burada $\rho$, yakınsaklık yarıçapının altındaki herhangi bir yarıçap olabilir. $f(z) = 1/(1 - z)$ ve $a = 0$ için her $a_m$ değeri $1$'dir ve @eq:cif-aliasing formülünün ilk eşitliği $\tilde a_n = 1/(1 - r^N)$ değerini kesin olarak verir. $r = 0.5$ ve $N = 16$ ile hata yaklaşık $1.5 \cdot 10^{-5}$ olur.

::: example ex:cif-trapezoid (İki kutbu olan bir fonksiyon)
$f(z) = e^z/(1 + z^2)$ olsun. Fonksiyon birim disk üzerinde holomorftur ve $\pm i$ noktalarında kutupları vardır, bu yüzden $0$ noktasındaki yakınsaklık yarıçapı $1$'dir. Katsayılar, $(1 + z^2) f(z) = e^z$ eşitliğinden gelen $a_n + a_{n-2} = 1/n!$ bağıntısını sağlar ve şöyle başlar:
$$ 1, \quad 1, \quad -\tfrac12, \quad -\tfrac56, \quad \tfrac{13}{24}, \quad \tfrac{101}{120}, \quad -\tfrac{389}{720} . $$
$r = 0.5$ ile Go programı $a_2$ için $N = 8$ iken $2.1 \cdot 10^{-3}$, $N = 16$ iken $8.2 \cdot 10^{-6}$ ve $N = 32$ iken $1.3 \cdot 10^{-10}$ hata verir. $N$'nin her ikiye katlanışı $q^N$ çarpanının karesini alır; @eq:cif-aliasing, $q$ değeri $r$'ye yakın olduğunda bunu öngörür. $r = 0.8$ ile $N = 64$ için hata hâlâ $3.4 \cdot 10^{-7}$'dir. @fig:cif-trapezoid-error iki durumu gösteriyor.
:::

::: figure fig:cif-trapezoid-error {fig=n5-cif-trapezoid-error width=0.7}
$e^z/(1 + z^2)$ fonksiyonunun $a_2$ katsayısının, $|z| = r$ çemberi üzerindeki $N$ değerden hesaplanan $e_N$ hatası; $r = 0.5$ ve $r = 0.8$ için. Kesikli doğruların eğimi $\log_{10} r$'dir; bu, @eq:cif-aliasing formülünde $\rho$ değeri $1$'e yakınken $r^N$'nin hızıdır. $r = 0.5$ için hata, yuvarlama hatasının büyüklüğü olan $10^{-16}$ civarında durur.
:::

## Yuvarlama hatası

Ayrık formülün ikinci bir hatası da vardır. Her $f(a + r\omega^k)$ değerinin yaklaşık $\varepsilon \max_{C(a, r)} |f|$ kadar bir yuvarlama hatası vardır; çift duyarlıkta $\varepsilon \approx 1.1 \cdot 10^{-16}$'dır. @eq:cif-discrete içindeki toplam bir ortalamadır, bu yüzden bu hatayı büyütmez, ama $1/r^n$ çarpanı büyütür. Böylece $\tilde a_n$ içindeki yuvarlama hatası yaklaşık olarak şudur:
$$ \frac{\varepsilon}{r^n} \max_{C(a, r)} |f| . $$ {#eq:cif-rounding}
Bu, $1$ yerine $\varepsilon$ konmuş Cauchy kestirimi @eq:cif-estimates ifadesidir. Küçük bir yarıçap örtüşme hatasını küçültür ama yuvarlama hatasını büyütür; büyük bir yarıçap ise bunun tersini yapar.

::: example ex:cif-best-radius ($e^z$ için en iyi yarıçap)
$f = \exp$, $a = 0$, $n = 20$ ve $N = 64$ olsun; bu durumda $a_{20} = 1/20! \approx 4.1 \cdot 10^{-19}$ olur. @eq:cif-rounding formülünden bağıl yuvarlama hatası $\varepsilon \, e^r \, 20!/r^{20}$'dir. Logaritması $r - 20 \ln r$ olan bu ifadenin minimumu $r = 20$ noktasındadır; orada Stirling formülü $e^{20} \, 20!/20^{20} \approx \sqrt{40\pi} \approx 11$ verir. Go programı şu bağıl hataları bulur:

| $r$ | $0.1$ | $1$ | $5$ | $10$ | $20$ | $40$ |
|---|---|---|---|---|---|---|
| hata | $7.8 \cdot 10^{21}$ | $1.5 \cdot 10^{2}$ | $9.1 \cdot 10^{-11}$ | $4.3 \cdot 10^{-14}$ | $2.5 \cdot 10^{-15}$ | $2.5 \cdot 10^{-6}$ |

$r = 0.1$ için sonuç saf gürültüdür. $r = 20$ yakınında hata $11 \varepsilon$'a yakındır. $r = 40$ için @eq:cif-aliasing içindeki $a_{84} r^{64}$ örtüşme terimi geri döner ve $40^{64} \, 20!/84! \approx 2.5 \cdot 10^{-6}$ olur.
:::

Demek ki $n$. katsayı için en iyi yarıçap, çember üzerinde $|f|$ ile $r^n$'nin aynı hızla büyüdüğü yarıçapın yakınındadır. Bir tam fonksiyon için bu yarıçap $n$ ile birlikte büyür. Sonlu bir $R$ yakınsaklık yarıçapı olan bir fonksiyon için, $r$ değeri $R$'ye yakınken hata $\varepsilon \max |f| / r^n$ dolayında kalır ve $R < 1$ ise yüksek katsayılar basamak kaybeder. Yeniden ölçeklenmiş bir $z = R w$ değişkeni, problemi birim diske taşır.

::: pitfall
Cauchy formülü sayısal türev almayı zahmetsiz kılmaz. Yarıçap, $f$'nin holomorf olduğu diskin içinde kalmalıdır ve $N$, istediğiniz en yüksek katsayıdan büyük olmalıdır. Go fonksiyonu $m \ge N$ için bir hata döndürür, çünkü @eq:cif-discrete toplamı yalnızca $N$ farklı katsayı verir.
:::

::: check chk:cif-computing
1. $f(z) = z^2$, $a = 0$, $r = 1$ ve $N = 2$ için @eq:cif-discrete formülünden $\tilde a_0$ ve $\tilde a_1$ değerlerini hesaplayın. $a_2$ hangi katsayıyla örtüşür?
2. $f(z) = 1/(2 - z)$, $a = 0$ ve $r = 1$ için $a_0$ içindeki hatanın $10^{-10}$'un altında olması için $N$ ne kadar büyük olmalıdır?
3. @eq:cif-aliasing çok küçük bir örtüşme hatası verdiği hâlde, $e^z$ fonksiyonunun $a_{20}$ katsayısı için $r = 0.1$ yarıçapı neden kötü bir seçimdir?
:::

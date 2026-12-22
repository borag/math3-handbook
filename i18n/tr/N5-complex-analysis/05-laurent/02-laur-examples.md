---
title: Laurent serilerini hesaplamak
source: content/N5-complex-analysis/05-laurent/02-laur-examples.md
source_hash: "ffc08498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:laur-coefficients içindeki integraller, bir Laurent serisini bulmak için nadiren en iyi yoldur. @prop:laur-uniqueness gereğince, dairesel halka üzerinde $f$'ye yakınsayan her seri Laurent serisidir. Bu yüzden seriyi geometrik serilerden, üstel seriden ve bilinen serilerin çarpımlarından ve bölümlerinden kurabiliriz.

## Bir fonksiyon, üç dairesel halka

::: example ex:laur-three-annuli (Bir fonksiyon için üç seri)
Basit kesirlere ayırma $f(z) = \frac{1}{z(z - 1)} = \frac{1}{z - 1} - \frac{1}{z}$ verir. Fonksiyon $\mathbb{C} \setminus \{0, 1\}$ üzerinde holomorftur.

1. $0 < |z| < 1$ üzerinde $\frac{1}{z - 1} = -\sum_{n \ge 0} z^n$ olur, dolayısıyla
$$ f(z) = -\frac{1}{z} - 1 - z - z^2 - \cdots . $$
2. $|z| > 1$ üzerinde $\frac{1}{z - 1} = \frac{1}{z} \cdot \frac{1}{1 - 1/z} = \sum_{n \ge 1} z^{-n}$ olur. $z^{-1}$ terimi sadeleşir ve
$$ f(z) = \frac{1}{z^2} + \frac{1}{z^3} + \frac{1}{z^4} + \cdots . $$
3. $0 < |z - 1| < 1$ üzerinde $u = z - 1$ alın. O zaman $\frac{1}{z} = \frac{1}{1 + u} = \sum_{n \ge 0} (-1)^n u^n$ olur ve
$$ f(z) = \frac{1}{z - 1} - 1 + (z - 1) - (z - 1)^2 + \cdots . $$
:::

Bu üç seri, $f$'nin @fig:laur-opening içindeki resimde gösterilen üç halka üzerindeki Laurent serileridir. Birincisinde tek bir negatif kuvvet vardır, ikincisinde yalnızca negatif kuvvetler vardır, üçüncüsünde yine tek bir negatif kuvvet vardır. Negatif kuvvetler, iç çemberin içinde kalan noktalarda olanı kaydeder: birincide $0$ noktası, ikincide $0$ ve $1$ noktalarının ikisi, üçüncüde $1$ noktası.

## Üstel fonksiyondan seriler

::: example ex:laur-exp-inverse ($e^{1/z}$ fonksiyonu)
Üstel seride $w = 1/z$ alın. Her $z \ne 0$ için
$$ e^{1/z} = \sum_{n = 0}^{\infty} \frac{1}{n! \, z^n} = 1 + \frac{1}{z} + \frac{1}{2 z^2} + \frac{1}{6 z^3} + \cdots . $$
Bu, $A(0; 0, \infty)$ dairesel halkası üzerindeki Laurent serisidir. Sonsuz sayıda negatif kuvveti vardır. @sec:laur-essential, bunun sonucunda $e^{1/z}$ fonksiyonunun $0$ yakınında ne kadar tuhaf davrandığını gösterir.
:::

::: example ex:laur-product (Serilerin çarpımı)
$0 < |z| < \infty$ üzerinde $e^z$ serisini $z^3$'e bölmek şunu verir:
$$ \frac{e^z}{z^3} = \frac{1}{z^3} + \frac{1}{z^2} + \frac{1}{2z} + \frac16 + \frac{z}{24} + \cdots . $$
$c_{-1} = 1/2$ katsayısı, $n = -1$ için @eq:laur-coefficients gereğince $\frac{1}{2\pi i} \oint_{C(0, 1)} e^z z^{-3} \, dz$ integralidir de. Yani seri bu integrali parametrizasyon kullanmadan hesaplar. Bölüm 6 bu fikir üzerine bir yöntem kurar.
:::

## Bernoulli sayıları

$g(z) = (e^z - 1)/z$ fonksiyonu, $z \ne 0$ için $\sum_{n \ge 0} z^n/(n + 1)!$ serisinin toplamıdır. Ona serinin $0$'daki değeri olan $g(0) = 1$ değerini veririz, böylece $g$ tam fonksiyon olur. Sıfırları, $e^z - 1$ fonksiyonunun $0$ dışındaki sıfırlarıdır: $k \ne 0$ için $2\pi i k$ noktaları (@thm:cps-exp-periodic). Bu yüzden $1/g(z) = z/(e^z - 1)$, $D(0, 2\pi)$ diski üzerinde holomorftur ve @thm:cif-analytic orada onun Taylor serisini verir. Katsayılar Bernoulli sayıları olan $B_n$ sayılarıdır:
$$ \frac{z}{e^z - 1} = \sum_{n = 0}^{\infty} \frac{B_n}{n!} \, z^n \quad (|z| < 2\pi) . $$ {#eq:laur-bernoulli}

::: proposition prop:laur-bernoulli (Bernoulli sayıları)
1. @eq:laur-bernoulli serisinin yakınsaklık yarıçapı $2\pi$'dir.
2. $B_0 = 1$ ve her $n \ge 1$ için $\sum_{k = 0}^{n} \binom{n + 1}{k} B_k = 0$.
3. $B_1 = -\frac12$ ve tek sayı olan her $n \ge 3$ için $B_n = 0$.
4. $0 < |z| < \pi$ için, $\cot z = \cos z / \sin z$ olmak üzere,
$$ \cot z = \sum_{k = 0}^{\infty} \frac{(-4)^k B_{2k}}{(2k)!} \, z^{2k - 1} = \frac{1}{z} - \frac{z}{3} - \frac{z^3}{45} - \cdots . $$ {#eq:laur-cot}
:::

::: proof
1. Yarıçap en az $2\pi$'dir. Daha büyük olsaydı toplam $2\pi i$'de sürekli, dolayısıyla çevresinde sınırlı olurdu. Oysa $z \to 2\pi i$ iken $|z/(e^z - 1)| \to \infty$.

2. @eq:laur-bernoulli ile $g(z)$'yi çarpın. İki serinin çarpımı, N1'in Cauchy çarpımı (@thm:cauchy-product) gereğince $1$'dir. $n \ge 1$ için $z^n$ katsayısı şunu verir:
$$ \sum_{k = 0}^{n} \frac{B_k}{k!} \cdot \frac{1}{(n + 1 - k)!} = 0 . $$
$(n + 1)!$ ile çarpın. Sabit terim $B_0 = 1$ verir.

3. Madde 2'de $n = 1$ için $B_0 + 2B_1 = 0$ olur, yani $B_1 = -\frac12$. Sonra
$$ \frac{z}{e^z - 1} + \frac{z}{2} = \frac{z}{2} \cdot \frac{e^z + 1}{e^z - 1} . $$
$z$ yerine $-z$ yazın ve kesrin payını ve paydasını $-e^z$ ile çarpın. Sağ taraf değişmez, yani çift bir fonksiyondur. Serisinde üssü tek sayı olan kuvvet yoktur ve katsayıları, $n = 1$ dışında, @eq:laur-bernoulli katsayılarıdır. Bu yüzden tek sayı olan her $n \ge 3$ için $B_n = 0$.

4. Madde 3'teki çift fonksiyonda $z = 2iw$ alın. $e^{2iw} + 1 = 2 e^{iw} \cos w$ ve $e^{2iw} - 1 = 2i e^{iw} \sin w$ olduğundan (@eq:cps-sin-cos-exp), fonksiyon $iw \cos w / (i \sin w) = w \cot w$ olur. Serisi, $|2iw| < 2\pi$, yani $|w| < \pi$ için $\sum_k B_{2k} (2iw)^{2k}/(2k)!$ olur. $w$'ye bölün.
:::

::: lean prop:laur-bernoulli
:::

Madde 2 sayıları birer birer hesaplar. $n = 2$ için $1 - \frac32 + 3B_2 = 0$ verir, yani $B_2 = \frac16$. $n = 4$ için $B_4 = -\frac{1}{30}$, sonra $B_6 = \frac{1}{42}$ bulunur. Böylece $\cot z$ fonksiyonunun $0 < |z| < \pi$ delinmiş diski üzerindeki Laurent serisi @eq:laur-cot elde edilir. Sayı teorisinde aynı sayılar $1^m + 2^m + \dots + N^m$ toplamlarını verir ve Bölüm 12 bunlardan $\sum 1/n^{2k}$ toplamlarını bulur.

## Bir çember üzerindeki değerlerden katsayılar

@eq:laur-coefficients içindeki integraller sayısal olarak da hesaplanabilir. $\zeta = a + \rho e^{it}$ alın, böylece
$$ c_n = \frac{1}{2\pi \rho^n} \int_0^{2\pi} f(a + \rho e^{it}) \, e^{-int} \, dt . $$
Bu, Bölüm 4'teki Taylor katsayıları formülüdür, şimdi her $n \in \mathbb{Z}$ için. $N$ noktalı ve $\omega = e^{2\pi i/N}$ olan yamuk kuralı, bunu sonlu bir toplamla değiştirir.

::: algorithm alg:laur-coefficients (Bir çember üzerindeki değerlerden Laurent katsayıları)
Girdi: $A(a; r, R)$ üzerinde holomorf bir $f$ fonksiyonu, $r < \rho < R$ olan bir $\rho$ yarıçapı, nokta sayısı $N$ ve $2m < N$ olan bir $m$ sınırı.

1. $k = 0, \dots, N - 1$ için $v_k = f(a + \rho \omega^k)$ hesaplayın.
2. $n = -m, \dots, m$ için $\tilde c_n = \frac{1}{N \rho^n} \sum_k v_k \omega^{-kn}$ hesaplayın.
3. $\tilde c_{-m}, \dots, \tilde c_m$ değerlerini döndürün.
:::

Aşağıdaki Go fonksiyonu 1. ve 2. adımı yapar. $\omega$'nın kuvvetini hesaplamadan önce $-jk$ üssünü $N$ modunda indirger.

```go file=examples/N5/laurent/laurent.go region=coefficients
vals := make([]complex128, n)
for k := 0; k < n; k++ {
    vals[k] = f(a + cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n)))
}
c := make([]complex128, 2*m+1)
for j := -m; j <= m; j++ {
    var s complex128
    for k := 0; k < n; k++ {
        e := ((-j*k)%n + n) % n // the exponent -jk reduced modulo N
        s += vals[k] * cmplx.Rect(1, 2*math.Pi*float64(e)/float64(n))
    }
    c[j+m] = s / complex(float64(n)*math.Pow(rho, float64(j)), 0)
}
```

Hatanın biçimi Bölüm 4'tekiyle aynıdır (@prop:cif-trapezoid-error). Laurent serisini toplamın içine koyun. $\omega^{kj}$ kuvvetlerinin toplamı, $N$ sayısı $j$'yi bölüyorsa $N$, bölmüyorsa $0$ olur. Böylece
$$ \tilde c_n = \sum_{l \in \mathbb{Z}} c_{n + lN} \, \rho^{lN} = c_n + c_{n + N} \rho^N + c_{n - N} \rho^{-N} + \cdots . $$ {#eq:laur-aliasing}
Dairesel halkada $\rho_1 < \rho < \rho_2$ seçin. @eq:laur-estimate gereğince $l \ge 1$ için $|c_{n + lN} \rho^{lN}| \le M(\rho_2) \rho_2^{-n} (\rho/\rho_2)^{lN}$ olur ve $l \le -1$ için $\rho_1/\rho$ ile benzer bir sınır geçerlidir. Bu yüzden hata $N$ arttıkça geometrik olarak azalır ve en iyi çember, yarıçap oranlarıyla ölçüldüğünde dairesel halkanın ortasına yakın durur.

::: example ex:laur-coefficients-numeric (Algoritmanın bir testi)
$f(z) = 1/(z(z - 1))$ için program, $N = 64$ ile $|z| = 0.5$ çemberi üzerinde $\tilde c_{-1} = \tilde c_0 = \tilde c_1 = -1$ ve $\tilde c_{-2} = 0$ katsayılarını, $10^{-15}$'ten küçük hatalarla verir. $|z| = 2$ çemberi üzerinde $\tilde c_{-2} = \tilde c_{-3} = 1$ ve $\tilde c_{-1} = \tilde c_0 = 0$ verir. $|z - 1| = 0.5$ üzerinde $\tilde c_{-1} = 1$, $\tilde c_0 = -1$ ve $\tilde c_1 = 1$ verir. Bunlar @ex:laur-three-annuli örneğindeki katsayılardır. @eq:laur-aliasing içindeki örtüşme hataları $2^{-64}$ civarındadır, bu yüzden yuvarlama hataları daha büyüktür.
:::

::: check chk:laur-examples
1. $1/(z(z - 1))$ fonksiyonunun $|z - 1| > 1$ üzerindeki Laurent serisini bulun.
2. $\sin z$ serisinden yararlanarak $1/\sin^2 z$ fonksiyonunun $0 < |z| < \pi$ üzerindeki Laurent serisinin ilk üç terimini bulun.
3. @ex:laur-exp-inverse örneğini kullanarak $\frac{1}{2\pi i} \oint_{C(0, 1)} z^2 e^{1/z} \, dz$ değerini bulun.
:::

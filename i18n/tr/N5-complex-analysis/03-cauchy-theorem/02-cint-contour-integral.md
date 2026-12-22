---
title: Kontur integralleri
source: content/N5-complex-analysis/03-cauchy-theorem/02-cint-contour-integral.md
source_hash: "a13285d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonun bir eğri boyunca integrali, her $f(z)$ değerini eğri üzerindeki küçük bir $dz$ adımıyla çarpar ve toplar. Bu kısım integrali tanımlar, onu N2'deki eğrisel integrallerle ilişkilendirir ve bölümdeki ispatların çoğunda kullanılan kestirimi ispatlar.

## Tanım

::: definition def:cint-contour-integral (Kontur integrali)
$\gamma \colon [a, b] \to \mathbb{C}$ parçalı pürüzsüz bir eğri olsun ve $f$, izi $\gamma^*$ üzerinde sürekli bir karmaşık fonksiyon olsun. $f$ fonksiyonunun $\gamma$ boyunca **kontur integrali** (contour integral) şudur:
$$ \int_\gamma f(z) \, dz = \int_a^b f(\gamma(t)) \, \gamma'(t) \, dt . $$ {#eq:cint-contour-integral}
$g = g_1 + i g_2$ karmaşık fonksiyonunun $[a, b]$ üzerindeki integrali $\int_a^b g = \int_a^b g_1 + i \int_a^b g_2$ olarak tanımlanır. $\gamma$ yalnızca $[t_{j-1}, t_j]$ parçalarında pürüzsüzse sağ taraf, parçalar üzerindeki integrallerin toplamıdır. $\gamma$ kapalı olduğunda $\oint_\gamma f(z) \, dz$ de yazarız.
:::

::: lean def:cint-contour-integral
:::

İntegrand her parçada süreklidir, bu yüzden integral vardır. Analizin temel teoremi, bir aralık üzerindeki karmaşık fonksiyonlar için gerçek ve sanal kısımlara ayrı ayrı uygulanarak geçerlidir.

$f = u + iv$ ve $\gamma = x + iy$ yazın. O zaman $f(\gamma) \gamma' = (u x' - v y') + i (v x' + u y')$ olur ve böylece şunu buluruz:
$$ \int_\gamma f(z) \, dz = \int_\gamma (u \, dx - v \, dy) + i \int_\gamma (v \, dx + u \, dy) . $$ {#eq:cint-real-parts}
Sağdaki iki integral, $(u, -v)$ ve $(v, u)$ vektör alanlarının eğrisel integralleridir (@def:line-integral-vector). $dz = dx + i \, dy$ kuralı bu formülü hatırlamanın bir yoludur.

::: proposition prop:cint-reparametrization (Kontur integralinin kuralları)
$\gamma$, $\gamma_1$ ve $\gamma_2$ parçalı pürüzsüz eğriler olsun ve $f$ ile $g$, bu eğrilerin izleri üzerinde sürekli olsun.

1. İntegral doğrusaldır: $\alpha, \beta \in \mathbb{C}$ için $\int_\gamma (\alpha f + \beta g) \, dz = \alpha \int_\gamma f \, dz + \beta \int_\gamma g \, dz$.
2. Yeniden parametrizasyon integrali değiştirmez.
3. Ters eğri integralin işaretini değiştirir: $\int_{-\gamma} f \, dz = -\int_\gamma f \, dz$.
4. $\gamma_1$, $\gamma_2$'nin başladığı yerde bitiyorsa $\int_{\gamma_1 + \gamma_2} f \, dz = \int_{\gamma_1} f \, dz + \int_{\gamma_2} f \, dz$ olur.
:::

::: proof
Madde 1, $[a, b]$ üzerindeki integral doğrusal olduğu için geçerlidir. Madde 2 ve 3, @eq:cint-real-parts ve @thm:line-integral-reparametrization sonuçlarından, ya da doğrudan $t = \varphi(s)$ değişken değiştirmesinden çıkar; madde 3 için $\varphi(s) = a + b - s$ alınır. Madde 4 geçerlidir, çünkü birleştirilmiş eğri bir aralıkta $\gamma_1$, sonraki aralıkta $\gamma_2$'nin kaydırılmış hâlidir.
:::

::: lean prop:cint-reparametrization
:::

## Çemberler üzerinde kuvvetler

::: proposition prop:cint-circle-powers (Kuvvetlerin çemberler üzerindeki integralleri)
$c \in \mathbb{C}$, $r > 0$ ve $n \in \mathbb{Z}$ olsun. O zaman
$$ \oint_{C(c, r)} (z - c)^n \, dz = \begin{cases} 2\pi i , & n = -1 , \\ 0 , & n \ne -1 . \end{cases} $$ {#eq:cint-circle-powers}
:::

::: proof
Çember üzerinde $z = c + r e^{it}$ olur, yani $(z - c)^n = r^n e^{int}$ ve $dz = i r e^{it} \, dt$ olur. İntegral şudur:
$$ i r^{n+1} \int_0^{2\pi} e^{i(n+1)t} \, dt = i r^{n+1} \int_0^{2\pi} \big( \cos (n+1)t + i \sin (n+1)t \big) \, dt . $$
$n = -1$ için integrand $1$'dir ve integral $2\pi i$ olur. $n \ne -1$ için $(n+1)t$'nin kosinüsü ve sinüsü $|n+1|$ tam periyot dolaşır ve her iki integral de $0$ olur.
:::

::: lean prop:cint-circle-powers
:::

Değer yarıçapa bağlı değildir. @fig:cint-circle-powers sonucu ve ayrıca $c + r$ noktasından $c + r e^{it}$ noktasına olan yay boyunca integrali, $t$ ile hareket eden bir nokta olarak gösterir.

::: figure fig:cint-circle-powers {fig=n5-cint-circle-powers width=0.85}
(a) $n = -3, \dots, 3$ için $z^n$ fonksiyonunun birim çember üzerindeki integralleri. Her gerçek kısım $0$'dır ve sanal kısım $n = -1$ için $2\pi \approx 6.283$, diğer durumlarda $0$'dır. (b) $t$, $0$'dan $2\pi$'ye giderken $z^n$ fonksiyonunun birim çemberin $1$'den $e^{it}$'ye olan yayı boyunca integrali. $n = 0, 1, 2$ için bu integral $(e^{i(n+1)t} - 1)/(n + 1)$'dir; yarıçapı $1/(n+1)$ olan bir çemberin etrafında $n + 1$ kez döner ve $0$'da biter. $n = -1$ için integral $it$'dir ve $2\pi i$'de biter.
:::

::: example ex:cint-path-dependence (İntegrali sıfırdan farklı olan kapalı bir eğri)
$f(z) = \bar z$ olsun. Birim çember üzerinde $\bar z = e^{-it}$ olur, yani $\oint_{C(0,1)} \bar z \, dz = \int_0^{2\pi} e^{-it} \, i e^{it} \, dt = 2\pi i$. $\bar z$ her yerde sürekli olduğu hâlde bu kapalı eğri sıfırdan farklı bir integral verir.
:::

$\bar z$ fonksiyonunun karmaşık türevi yoktur (@prop:hol-conjugate-nowhere) ve bu bölümün teoremleri bunun nedeninin bu olduğunu gösterir.

## Uzunluk kestirimi

::: lemma lem:cint-modulus-integral (Bir integralin modülü)
$g \colon [a, b] \to \mathbb{C}$ parçalı sürekli olsun. O zaman $\big| \int_a^b g(t) \, dt \big| \le \int_a^b |g(t)| \, dt$ olur.
:::

::: proof
$I = \int_a^b g$ olsun. $I = 0$ ise ispatlanacak bir şey yoktur. Aksi hâlde $w = |I| / I$ olsun; bu, $|w| = 1$ olan bir sayıdır. O zaman
$$ |I| = w I = \int_a^b w g(t) \, dt = \int_a^b \operatorname{Re} \big( w g(t) \big) \, dt \le \int_a^b |w g(t)| \, dt = \int_a^b |g(t)| \, dt . $$
Üçüncü adım geçerlidir, çünkü $wI$ gerçektir, dolayısıyla integralin sanal kısmı $0$'dır.
:::

::: lean lem:cint-modulus-integral
:::

::: theorem thm:cint-estimate (Uzunluk kestirimi)
$\gamma$ parçalı pürüzsüz bir eğri olsun ve $f$, $\gamma^*$ üzerinde sürekli olsun; her $z \in \gamma^*$ için $|f(z)| \le M$ olsun. O zaman
$$ \Big| \int_\gamma f(z) \, dz \Big| \le M \, L(\gamma) . $$ {#eq:cint-estimate}
:::

::: proof
Her parçada @lem:cint-modulus-integral kullanılarak şunu buluruz:
$$ \Big| \int_\gamma f(z) \, dz \Big| \le \int_a^b |f(\gamma(t))| \, |\gamma'(t)| \, dt \le M \int_a^b |\gamma'(t)| \, dt = M \, L(\gamma) . $$
:::

::: lean thm:cint-estimate
:::

@eq:cint-estimate eşitsizliğine **uzunluk kestirimi** (length estimate) deriz. $M$ için en iyi seçim, kompakt $\gamma^*$ kümesi üzerinde $|f|$ fonksiyonunun maksimumudur; bu maksimum @thm:mcont-extreme-value gereğince vardır.

::: example ex:cint-estimate (Büyük bir çember)
$R > 1$ olsun. $|z| = R$ çemberi üzerinde $|z^2 + 1| \ge |z|^2 - 1 = R^2 - 1$ olur. Böylece şunu buluruz:
$$ \Big| \oint_{C(0, R)} \frac{dz}{z^2 + 1} \Big| \le \frac{2\pi R}{R^2 - 1} \to 0 \qquad (R \to \infty) . $$
@sec:cint-homotopy içindeki deformasyon teoremi, bu integralin her $R > 1$ için aynı olduğunu gösterir. $0$'a yakınsayan bir sabit $0$'dır, bu yüzden integral her $R > 1$ için $0$'dır.
:::

## İntegral içinde limitler

::: proposition prop:cint-uniform-limit (Düzgün limitler)
$\gamma$ parçalı pürüzsüz bir eğri olsun ve $f_n$, $\gamma^*$ üzerinde $f$ fonksiyonuna düzgün yakınsayan sürekli fonksiyonlar olsun. O zaman $\int_\gamma f_n \, dz \to \int_\gamma f \, dz$ olur. Sürekli fonksiyonların $\sum_n g_n$ serisi $\gamma^*$ üzerinde düzgün yakınsıyorsa $\int_\gamma \sum_n g_n \, dz = \sum_n \int_\gamma g_n \, dz$ olur.
:::

::: proof
$f$ limiti, @thm:nsp-uniform-limit gereğince süreklidir. $M_n = \max_{\gamma^*} |f_n - f|$ olsun; bu $0$'a yakınsar. Uzunluk kestirimine göre $|\int_\gamma f_n \, dz - \int_\gamma f \, dz| \le M_n L(\gamma) \to 0$ olur. Seri için bunu kısmi toplamlara uygulayın.
:::

::: lean prop:cint-uniform-limit
:::

::: example ex:cint-coefficients (Bir kuvvet serisinin katsayıları)
$f(z) = \sum_{n \ge 0} a_n z^n$ serisinin yakınsaklık yarıçapı $R$ olsun ve $0 < r < R$ alın. Seri $|z| = r$ çemberi üzerinde düzgün yakınsar (@thm:cps-cauchy-hadamard). $k \ge 0$ için $f(z)/z^{k+1} = \sum_n a_n z^{n - k - 1}$ serisi de orada düzgün yakınsar. @prop:cint-uniform-limit ve @prop:cint-circle-powers sonuçlarına göre yalnızca $n = k$ terimi kalır:
$$ a_k = \frac{1}{2\pi i} \oint_{C(0, r)} \frac{f(z)}{z^{k+1}} \, dz . $$ {#eq:cint-coefficients}
:::

Demek ki bir kuvvet serisinin tek bir çember üzerindeki değerleri bütün katsayılarını belirler. Bölüm 4 bu formülü kuvvet serilerinden bütün holomorf fonksiyonlara genişletir.

## Çemberler üzerinde integral hesaplamak

$C(c, r)$ çemberi üzerinde, $\omega = e^{2\pi i/N}$ ve $k = 0, \dots, N - 1$ olmak üzere $z_k = c + r \omega^k$ biçiminde eşit aralıklı $N$ nokta alın. $[0, 2\pi]$ üzerindeki periyodik $f(c + re^{it}) \, i r e^{it}$ integrandına uygulanan yamuk kuralı şunu verir:
$$ T_N = \frac{2\pi i}{N} \sum_{k=0}^{N-1} f(z_k) (z_k - c) . $$ {#eq:cint-trapezoid}

::: algorithm alg:cint-trapezoid (Çemberler üzerinde yamuk kuralıyla kontur integralleri)
1. girdi: $f$, merkez $c$, yarıçap $r$ ve nokta sayısı $N$
2. $s = 0$ olsun
3. $k = 0, 1, \dots, N - 1$ için:
4. | $w = r e^{2\pi i k/N}$ olsun ve $f(c + w) \, w$ değerini $s$'ye ekleyin
5. $T_N = 2\pi i s / N$ değerini döndürün
:::

Program adımları satır satır izler.

```go file=examples/N5/contour/contour.go region=circle
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    s += f(c+w) * w
}
return s * complex(0, 2*math.Pi/float64(n))
```

$f(z) = (z - c)^m$ için @eq:cint-trapezoid toplamı $\frac{2\pi i}{N} r^{m+1} \sum_k \omega^{k(m+1)}$ olur. $\omega^{m+1}$ kuvvetlerinin toplamı, $N$ sayısı $m + 1$'i bölüyorsa $N$, aksi hâlde $0$'dır; Bölüm 1'deki birim kökler için olduğu gibi. $f(z) = \sum_{m \ge 0} a_m (z - c)^m$ olsun ve bu seri $\rho > r$ yarıçaplı bir disk üzerinde geçerli olsun. İntegralin kesin değeri $0$'dır ve kural şunu verir:
$$ T_N = 2\pi i \sum_{j \ge 1} a_{jN - 1} \, r^{jN} . $$ {#eq:cint-trapezoid-error}
Her $m$ için $|a_m| \le K / \rho^m$ ise hata en çok $2\pi K \rho \, q^N / (1 - q^N)$ olur; burada $q = r/\rho < 1$'dir. Hata $N$ ile geometrik olarak azalır.

Birim çember üzerinde $f(z) = 1/(z - 2)$ için $a_m = -2^{-m-1}$ olur ve @eq:cint-trapezoid-error ifadesi $T_N = -2\pi i / (2^N - 1)$ verir. $N = 10$, $20$ ve $40$ için hatalar yaklaşık $6.1 \cdot 10^{-3}$, $6.0 \cdot 10^{-6}$ ve $5.7 \cdot 10^{-12}$'dir. @exr:cint-trapezoid-compute bu tür çalıştırmaları ister.

::: check chk:cint-contour-integral
1. $\int_{[0, 1 + i]} z^2 \, dz$ integralini tanımdan hesaplayın.
2. $|e^{w}| = e^{\operatorname{Re} w}$ bilgisini kullanarak $\big| \int_{[0, 1 + i]} e^{z^2} \, dz \big|$ değerini uzunluk kestirimiyle sınırlayın.
3. $\oint_{C(1, 2)} \frac{dz}{(z - 1)^3}$ ve $\oint_{C(1, 2)} \frac{3}{z - 1} \, dz$ integrallerini hesaplayın.
:::

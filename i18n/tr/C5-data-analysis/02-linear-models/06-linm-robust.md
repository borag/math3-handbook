---
title: "Dayanıklı regresyon"
source: content/C5-data-analysis/02-linear-models/06-linm-robust.md
source_hash: "e3fc6516"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük karelerde her otomobil doğruyu artığıyla orantılı olarak çeker, bu yüzden galon başına 18 mili 180'e çeviren bir yazım hatası doğruyu çok kaydırır.

## Çöküş

::: definition def:linm-breakdown-point (Çöküş noktası)
$T$, $n$ noktalı bir $Z$ veri kümesini $\mathbb{R}^p$ içindeki bir $T(Z)$ vektörüne götürsün. $1 \le m \le n$ için $Z_m$, $Z$'nin $m$ noktasının yerine keyfî noktalar konarak elde edilen herhangi bir veri kümesi olsun. $T$'nin $Z$'deki **çöküş noktası** (breakdown point) şudur:
$$ \varepsilon^*(T, Z) = \min \Bigl\{ \frac{m}{n} : \sup_{Z_m} \lVert T(Z_m) - T(Z) \rVert = \infty \Bigr\} . $$
Bazı $Z_m$ için $T(Z_m)$ tanımlı değilse supremum $\infty$ kabul edilir.
:::

::: lean def:linm-breakdown-point
:::

Bir regresyon için bir nokta, bir $(x_i, y_i)$ ikilisidir.

::: theorem thm:linm-breakdown (En küçük karelerin ve ortancanın çöküşü) {lean="none: this library has the breakdown point of least squares, but not that of the median"}
1. $X$'in rankı $p$ olsun ve birlerden oluşan bir sütunu bulunsun. En küçük kareler kestiricisi için her veri kümesinde $\varepsilon^* = 1/n$'dir. $y_i$'nin yerine $y_i + t$ konursa $\hat\beta$, $t\,(X^{\mathsf T} X)^{-1} x_i$ kadar değişir.
2. $n$ sayının örneklem ortancası için her veri kümesinde $\varepsilon^* = \lceil n/2 \rceil / n$'dir.
:::

::: proof
1. $\hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y$ kestiricisi $y$'ye göre doğrusaldır ve $y + t e_i$, $X^{\mathsf T} y$'ye $t x_i$ ekler. $x_i$ satırında sabit terimin 1 elemanı bulunur, bu yüzden $t (X^{\mathsf T} X)^{-1} x_i$ değişimi, sıfırdan farklı sabit bir vektörün $t$ katıdır. Değiştirilen tek bir nokta yeter.
2. @exr:linm-breakdown-median ispatı ister; ispat, ortancanın her iki yanındaki noktaların sayılmasıdır.
:::

Otomobiller için, ilk otomobil olan bir Chevrolet Chevelle Malibu'nun yakıt ekonomisindeki 162'lik bir yazım hatası, @eq:linm-line doğrusunun eğimini 0.30 değiştirir. Ortancaya daha yakın olan, ama ortalamanın etkinliğinin çoğunu koruyan bir uyum istiyoruz.

## Huber kaybı

P. J. Huber 1964'te, küçük artıklar için kuadratik, büyük artıklar için doğrusal olan bir kayıp önerdi [@huber1964].

::: definition def:linm-huber (Huber kaybı)
$c > 0$ olsun. Eşiği $c$ olan **Huber kaybı** (Huber loss) şudur:
$$ \rho_c(r) = \begin{cases} \frac12 r^2 , & \lvert r \rvert \le c , \\ c \lvert r \rvert - \frac12 c^2 , & \lvert r \rvert > c . \end{cases} $$ {#eq:linm-huber}
Türevi $\psi_c(r) = \max(-c, \min(c, r))$'dir.
:::

::: lean def:linm-huber
:::

@fig:linm-huber onu karesel kayıpla ve mutlak kayıpla karşılaştırır.

::: figure fig:linm-huber {fig=c5-linm-huber width=0.85}
Bir $r$ artığının üç kaybı: $r^2/2$ karesel kaybı, $\lvert r \rvert$ mutlak kaybı (kesikli) ve $c = 1$ ile $\rho_1$ Huber kaybı. Huber kaybı, $\pm 1$'deki kesikli çizgiler arasında parabolü izler; bunların dışında mutlak kayba paralel ve onun yarım birim altında olan bir doğrudur.
:::

::: proposition prop:linm-huber-convex (Huber kaybı dışbükeydir)
$\rho_c$ fonksiyonu [[convex-function|dışbükeydir]] ve sürekli türevlenebilirdir; türevi, azalmayan ve $c$ ile sınırlı olan $\psi_c$'dir. Her $X$ ve $y$ için $F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$ fonksiyonu dışbükeydir ve $\beta$ ancak ve ancak şu eşitlik sağlanıyorsa $F$'yi minimize eder:
$$ \sum_{i=1}^{n} \psi_c(y_i - x_i^{\mathsf T} \beta)\, x_i = 0 . $$ {#eq:linm-huber-equations}
:::

::: lean prop:linm-huber-convex
:::

@exr:linm-huber-convex ispatı ister.

::: definition def:linm-m-estimator (M-kestirici)
$\rho : \mathbb{R} \to [0, \infty)$ çift fonksiyon olsun, $\rho(0) = 0$ olsun ve $\rho$, $[0, \infty)$ üzerinde azalmasın; $s > 0$ bir ölçek olsun. $\sum_i \rho\bigl( (y_i - x_i^{\mathsf T} \beta)/s \bigr)$ ifadesini minimize eden bir değere $\beta$'nın bir **M-kestirici**si (M-estimator) denir.
:::

::: lean def:linm-m-estimator
:::

$r^2/2$ kaybı en küçük kareleri, $\lvert r \rvert$ en küçük mutlak sapmaları, $\rho_k$ ise Huber kestiricisini verir. M harfi en çok olabilirlik (maximum likelihood) türünü anlatır, çünkü $\rho = -\log f$, $f$ hata yoğunluğu için en çok olabilirlik kestiricisini verir.

$s$ ölçeğinin kendisi aykırı değerler tarafından çekilmemelidir, bu yüzden en küçük kareler artıkları için $s = 1.4826 \cdot \operatorname{MAD}$ alırız (@def:desc-mad). $\rho_k(r/s) = \rho_{ks}(r)/s^2$ olduğundan, olağan $k = 1.345$ değeriyle, $\rho_c$ ve $c = ks$ ile çalışırız. Normal hatalar ve bir konum parametresi için Huber kestiricisinin ortalamaya karşı [[asymptotic-relative-efficiency|asimptotik göreli etkinliği]] şudur:
$$ \frac{(2\Phi(k) - 1)^2}{2\Phi(k) - 1 - 2k\varphi(k) + 2k^2 (1 - \Phi(k))} , $$
bu, standart normal bir $Z$ için $(E\, \psi_k'(Z))^2 / E\, \psi_k(Z)^2$'dir. $k = 1.345$ için değeri 0.950'dir.

## Yinelemeli yeniden ağırlıklandırılmış en küçük kareler

$w(0) = 1$ olmak üzere $w(r) = \psi_c(r)/r = \min(1, c/\lvert r \rvert)$ yazın. O zaman @eq:linm-huber-equations, $\sum_i w(r_i)\, r_i\, x_i = 0$ olarak okunur; bunlar, ağırlıkları $\beta$'ya bağlı olan [[weighted-least-squares|ağırlıklı en küçük karelerin]] normal denklemleridir.

::: definition def:linm-irls (Yinelemeli yeniden ağırlıklandırılmış en küçük kareler)
$\rho$, türevi $\psi$ olan bir kayıp olsun ve $r = 0$'a süreklilikle genişletilen $w(r) = \psi(r)/r$ pozitif olsun. Bir $\beta^0$'dan, örneğin en küçük kareler uyumundan başlayın. Kısaca IRLS denen **yinelemeli yeniden ağırlıklandırılmış en küçük kareler** (iteratively reweighted least squares), $t = 0, 1, \ldots$ için şunu yineler: $r_i^t = y_i - x_i^{\mathsf T} \beta^t$ artıkları ve $w_i = w(r_i^t)$ ağırlıkları hesaplanır ve $\beta^{t+1}$, $\sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$ ifadesini minimize edecek biçimde seçilir.
:::

::: lean def:linm-irls
:::

Bir sabit nokta $\sum_i \psi(r_i)\, x_i = 0$ eşitliğini sağlar, dolayısıyla Huber kaybı için @prop:linm-huber-convex gereğince $F$'yi minimize eder.

::: theorem thm:linm-irls-descent (IRLS, Huber amaç fonksiyonunu düşürür)
$X$'in rankı $p$ olsun, $F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$ olsun ve $\beta^{t+1}$, $w(r) = \min(1, c/\lvert r \rvert)$ ile $\beta^t$'den yapılan bir IRLS adımı olsun. O zaman $F(\beta^{t+1}) \le F(\beta^t)$ olur ve eşitlik yalnızca $\beta^{t+1} = \beta^t$ ise geçerlidir.
:::

::: proof
$u \ge 0$ için $g(u) = \rho_c(\sqrt{u})$ olsun. Türevi $[0, c^2]$ üzerinde $1/2$, $(c^2, \infty)$ üzerinde $c/(2\sqrt{u})$'dur; bu türev sürekli ve artmayandır, dolayısıyla $g$ içbükeydir ve teğet doğrularının altındadır: $g(u) \le g(u_0) + g'(u_0)(u - u_0)$. $u = r^2$, $u_0 = r_0^2$ ve $g'(r_0^2) = \frac12 w(r_0)$ ile bu şöyle okunur:
$$ \rho_c(r) \le \rho_c(r_0) + \tfrac12 w(r_0) (r^2 - r_0^2) \qquad \text{şu değerlerin her biri için: } r , $$ {#eq:linm-majorizer}
ve $r = r_0$'da eşitlik vardır.

$r_0 = r_i^t$ ve $r = y_i - x_i^{\mathsf T} \beta$ alın ve $i$ üzerinden toplayın. Sağ tarafların toplamı, her yerde $F \le G$ ve $F(\beta^t) = G(\beta^t)$ olan bir $G(\beta)$ fonksiyonudur. Bir sabit farkıyla $G(\beta)$, $\frac12 \sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$'dir, dolayısıyla $\beta^{t+1}$, $G$'yi minimize eder. O zaman
$$ F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t) . $$
Bütün $w_i > 0$'dır ve $X$'in rankı $p$'dir, dolayısıyla $G$ kesin dışbükeydir ve tek minimum noktası $\beta^{t+1}$'dir. $F(\beta^{t+1}) = F(\beta^t)$ ise $G(\beta^t) = G(\beta^{t+1})$ olur, dolayısıyla $\beta^t$ de $G$'yi minimize eder ve $\beta^t = \beta^{t+1}$ olur.
:::

::: lean thm:linm-irls-descent
:::

$G$ fonksiyonu $F$'nin kuadratik bir majorantıdır ve @exr:linm-irls-general, ispatı içbükey bir $g$'si olan her kayba genişletir.

::: algorithm alg:linm-irls (IRLS ile Huber regresyonu)
**Girdi:** rankı $p$ olan $X$, $y$, $k$ eşiği (varsayılan değeri 1.345), bir tolerans ve en büyük adım sayısı.

1. $\beta$'yı en küçük karelerle uydurun (@alg:linm-qr-fit) ve $s$, artıklarının MAD değerinin $1.4826$ katı olsun. $c = ks$ alın.
2. $r_i = y_i - x_i^{\mathsf T} \beta$ ve $w_i = \min(1, c/\lvert r_i \rvert)$ değerlerini hesaplayın.
3. $X$'in $i$. satırını ve $y_i$'yi $\sqrt{w_i}$ ile ölçekleyin ve $\beta$'yı ölçeklenmiş veri üzerinde @alg:linm-qr-fit ile uydurun.
4. $F(\beta)$'daki düşüş, tolerans ile $F(\beta)$'nın değerinin çarpımından azsa durun. Aksi hâlde 2. adıma gidin.

**Çıktı:** $\beta$, ağırlıklar ve $F$'nin değerleri. Her adımın maliyeti bir QR ayrışımıdır.
:::

```go file=examples/C5/linmodel/linmodel.go region=irls-step
f := X.MulVec(beta)
Xw, yw := mat.New(n, p), make([]float64, n)
for i := 0; i < n; i++ {
    w := 1.0
    if r := math.Abs(y[i] - f[i]); r > c {
        w = c / r // the weight psi(r)/r of the quadratic majorizer
    }
    sw := math.Sqrt(w)
    for j := 0; j < p; j++ {
        Xw.Set(i, j, sw*X.At(i, j))
    }
    yw[i] = sw * y[i]
}
beta = FitQR(Xw, yw).Beta
```

## İki örnek

@fig:linm-robust içindeki ilk veri, sabit 2026 tohumlu bir doğrusal kongrüans üreteciyle simüle edilmiştir. Bunlar, $x$ $[0, 10]$ üzerinde düzgün dağılmış ve hatalar standart sapması 0.5 olan normal hatalar olmak üzere $y = 2 + 0.5x$ doğrusunun yakınındaki 35 nokta ve $x = 7.5, 8, 8.5, 9, 9.5$'te $y = 0$ yakınındaki beş aykırı değerdir.

::: figure fig:linm-robust {fig=c5-linm-robust width=0.85}
Simüle veri: $y = 2 + 0.5x$ doğrusunun yakınındaki 35 nokta (gri) ve $y = 0$ yakınındaki beş aykırı değer (içi boş). $2.43 + 0.283\, x$ en küçük kareler doğrusu (kesikli) aykırı değerlere doğru aşağı çekilir ve sağda gri noktaların çoğunun altında kalır. $1.90 + 0.470\, x$ Huber doğrusu (vurgulu) gri noktalarla birlikte kalır.
:::

En küçük kareler artıkları $s = 1.051$ ve $c = 1.413$ verir. IRLS, Huber doğrusuna 7 adımda ulaşır ve amaç fonksiyonu ilk üç adımda 51.622'den 43.303'e, 42.985'e ve 42.983'e düşer. Beş aykırı değerin son ağırlıkları 0.21 ile 0.25 arasındadır ve 35 iyi noktanın hepsi 1 ağırlığını korur.

Otomobillerin ağırlığa göre yakıt ekonomisi için $c = 4.908$'dir ve IRLS 9 adımda $45.016 - 7.354\, x$ verir; en küçük kareler ise $46.217 - 7.647\, x$ verir. Değişim, Cook uzaklıklarının öngördüğü gibi küçüktür. $w_i$ IRLS ağırlığı 1'in altında olan 88 otomobilden 12'sinin ağırlığı 0.5'in altındadır; en düşük ağırlıklar 0.287 ile Mazda GLC'nin ve 0.316 ile VW Dasher dizelindir.

## En küçük kırpılmış kareler

Huber kestiricisi, ötekilerden uzak bir $x_i$ satırının çekme gücünü sınırlamaz, bu yüzden regresyonda çöküş noktası hâlâ $1/n$'dir. En küçük kırpılmış kareler [@rousseeuw1984], $h$ sayısı $n/2$'ye yakın olmak üzere, artıkların karelerinin en küçük $h$ tanesinin toplamını minimize eder ve verinin yarısına direnir. Amaç fonksiyonu dışbükey değildir.

::: check chk:linm-robust
1. $\rho_2(1)$, $\rho_2(5)$ ve $\psi_2(5)$'i hesaplayın.
2. $s$ ölçeği neden en küçük kareler artıklarının standart sapmasından değil de MAD değerinden gelmelidir?
3. Huber kaybı için IRLS'de hangi noktalar 1 ağırlığını alır?
:::

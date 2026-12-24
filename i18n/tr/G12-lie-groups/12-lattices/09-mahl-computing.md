---
title: "Düzlem kafesleriyle hesaplama"
source: content/G12-lie-groups/12-lattices/09-mahl-computing.md
source_hash: "34663f6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümün iki sonucunu programa dönüştürür: bir tabanın indirgenmesi ve rastgele bir kafesin seçilmesi. $n = 2$ için indirgemeyi yapmak kolaydır. Sayıların yerinde vektörler olmak üzere, Öklid algoritmasına benzer.

::: algorithm alg:mahl-reduce (Lagrange indirgemesi)
**Girdi:** düzlemdeki bir kafesin bir $v, w$ tabanı. **Çıktı:** $|v| \le |w|$ ve $|\langle v, w \rangle| \le \frac12|v|^2$ olan bir $v, w$ tabanı.

1. $|w| < |v|$ ise $v$ ile $w$'nin yerini değiştirin.
2. $m$, $\langle v, w \rangle/|v|^2$'ye en yakın bir tam sayı olsun ve $u = w - mv$ olsun.
3. $|u| \ge |w|$ ise durun. Değilse $w$'nin yerine $u$ koyun ve 1. adıma gidin.
:::

Algoritma durur, çünkü her yeni tur $|v|^2 + |w|^2$ sayısını küçültür ve bir kafesin, uzunluğu sınırlı olan yalnızca sonlu sayıda vektörü vardır. Sonunda 2. adımda $m = 0$ olanaklı bir seçimdir, dolayısıyla çıktı söz verildiği gibidir. O zaman birinci vektör, @eq:mahl-form-bound içindeki hesap gereğince, en kısa vektörlerden biridir.

::: example ex:mahl-reduce (İki indirgeme)
$v = (7, 1)$ ve $w = (5, 1)$ olsun; demek ki eş hacim $2$'dir. Yerlerini değiştirin ve bir kez çıkarın: taban $(5, 1)$, $(2, 0)$'dır. Yine yer değiştirin. Şimdi $\langle v, w \rangle/|v|^2 = \frac{10}{4}$'tür ve $2$ ile $3$'ün ikisi de en yakın tam sayıdır. $m = 2$ ile taban $(2, 0)$, $(1, 1)$'dir. Bir kez daha yer değiştirdikten sonra $(2, 0)$'dan $(1, 1)$'i çıkarırız ve şunu elde ederiz:
$$ v = (1, 1) , \qquad w = (1, -1) . $$ {#eq:mahl-reduced}
İki vektör ortogonaldir. Demek ki bu, eş hacmi $2$ olan bir kare kafestir ve biçimi $\tau = i$'dir.
:::

Go'daki döngü algoritmayı satır satır izler. Eşitlik durumunda, yani $|u| = |w|$ olduğunda da durur.

```go file=examples/G12/lattices/reduce.go region=reduce
func Reduce(v, w Vec) (Vec, Vec) {
    for {
        if Dot(w, w) < Dot(v, v) {
            v, w = w, v
        }
        m := math.Round(Dot(v, w) / Dot(v, v))
        if m == 0 {
            return v, w
        }
        u := Vec{w[0] - m*v[0], w[1] - m*v[1]}
        if Dot(u, u) >= Dot(w, w) { // a tie, |<v, w>| = <v, v>/2
            return v, w
        }
        w = u
    }
}
```

Şimdi rastgele bir kafes seçiyoruz. Kısım 12.3 gereğince biçimin $\mathcal{F}$ üzerindeki yoğunluğu $\frac3\pi \, dx \, dy/y^2$'dir ve yön düzgün dağılımlıdır. Önce $x$'i, sonra $y$'yi seçiyoruz. @eq:mahl-area hesabı, $x$'in yoğunluğunun $\frac3\pi(1 - x^2)^{-1/2}$ olduğunu gösterir. Demek ki $s$, $[-\frac\pi6, \frac\pi6]$'da düzgün dağılımlı olmak üzere $x = \sin s$'dir. Sabit tutulan bir $x$ için $y$'nin $c \ge \sqrt{1 - x^2}$'den büyük olma olasılığı $\sqrt{1 - x^2}/c$'dir. Demek ki $\sqrt{1 - x^2}/y$, $(0, 1]$'de düzgün dağılımlıdır.

::: algorithm alg:mahl-sample (Düzlemin rastgele bir kafesi)
**Girdi:** bağımsız ve düzgün dağılımlı rastgele sayılar. **Çıktı:** $X_2$ üzerinde dağılımı $\lambda_1$ olan rastgele bir kafesin indirgenmiş bir tabanı.

1. $[-\frac\pi6, \frac\pi6]$'da $s$'yi ve $(0, 1]$'de $u$'yu seçin. $x = \sin s$ ve $y = \sqrt{1 - x^2}/u$ olsun.
2. $[0, 2\pi)$'de $\theta$'yı seçin ve $v = y^{-1/2}(\cos\theta, \sin\theta)$ olsun.
3. Karmaşık sayıların çarpımı olarak $w = (x + iy)v$ olsun. $v, w$'yi döndürün.
:::

```go file=examples/G12/lattices/sample.go region=random
func Random(r *rand.Rand) (Vec, Vec) {
    x := math.Sin((r.Float64() - 0.5) * math.Pi / 3)
    y := math.Sqrt(1-x*x) / (1 - r.Float64())
    sin, cos := math.Sincos(2 * math.Pi * r.Float64())
    a := 1 / math.Sqrt(y)
    return Vec{a * cos, a * sin}, Vec{a * (x*cos - y*sin), a * (x*sin + y*cos)}
}
```

Paketin testleri $100\,000$ kafeslik bir örneklemi Kısım 12.6'nın teoremleriyle karşılaştırır. Alanı $5$ olan bir diskteki ve alanı $5$ olan bir yarım diskteki ilkel noktaların ortalama sayısı $30/\pi^2 = 3.0396$'ya yakın olmalıdır. Kafeslerin $\ell < \frac12$ olan kısmı $0.2387$'ye yakın olmalıdır. Bütün durumlarda fark dört standart hatadan küçük olmalıdır.

Üçüncü görev, $g_t$'nin bir yörüngesini izlemektir. Her $t$ için $g_t(1, 0)$, $g_t(\alpha, 1)$ tabanını indirger ve birinci vektörün uzunluğunu alırız. @fig:mahl-dani böyle yapıldı. $e^t(1, 0)$, $(e^t\alpha, e^{-t})$ tabanının vektörleri büyük $t$ için uzun ve neredeyse paraleldir ve o zaman çıkarma basamak kaybeder. $e^t\alpha$'nın yuvarlama hatası, büyüklüğü yaklaşık $e^t$ olan bir katsayıyla çarpılır. Demek ki alışılmış $16$ basamakla ve $1$'e yakın $\alpha$ ile uzunluğun hatası yaklaşık $e^{2t} \cdot 10^{-16}$'dır. $t \le 10$ için bu $10^{-7}$'nin altındadır, ama $t = 14$ için yaklaşık $10^{-4}$'tür.

::: example ex:mahl-orbit-table ($\frac27$'nin yörüngesi)
$\alpha = \frac27$ ve $t = 0, 1, 2, 3, 4$ için program $1$, $0.8594$, $0.9473$, $0.3485$ ve $0.1282$ uzunluklarını verir. Son üç sayı $7e^{-2}$, $7e^{-3}$ ve $7e^{-4}$'tür. $t = 2$'den başlayarak en kısa vektör, $\Lambda_\alpha$'nın $(0, 7)$ vektörüdür.
:::

::: check chk:mahl-computing
1. $(4, 1)$, $(7, 2)$ tabanını indirgeyin.
2. @alg:mahl-sample algoritmasının sonucu için $\ell(\Lambda) = y^{-1/2}$ olduğunu gösterin ve bunun alabileceği en büyük değeri bulun.
3. Eş hacmi $5$ olan rastgele bir kafes nasıl elde edilebilir?
:::

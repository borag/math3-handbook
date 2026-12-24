---
title: "Çember üzerinde ısı denklemi"
source: content/N8-fourier-analysis/04-series-at-work/05-fwrk-heat.md
source_hash: "d04b7c3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N2, bir cismin $T$ sıcaklığı için $\kappa T_t = k \Delta T$ [[heat-equation|ısı denklemini]] (@eq:sg-heat) çıkardı. Yarıçapı $1$ olan ince bir halkada sıcaklık yalnızca $\theta$ açısına ve $t$ zamanına bağlıdır ve Laplace operatörü, $\theta$'ya göre ikinci türeve dönüşür. Zaman biriminin uygun seçimi $k/\kappa = 1$ yapar. Demek ki $u(\theta, t)$ sıcaklığı @eq:fser-heat denklemine, yani $u_t = u_{\theta\theta}$'ya uyar ve $\theta$'ya göre periyodu $2\pi$'dir. Fourier'nin yola çıktığı problem budur [@fourier1822].

## Değişkenlere ayırma

Fourier $u = a(t) b(\theta)$ biçiminde çözümler aradı. O zaman $a' b = a b''$, dolayısıyla ikisinin de sıfır olmadığı her yerde $a'/a = b''/b$ olur. Sol taraf yalnızca $t$'ye, sağ taraf yalnızca $\theta$'ya bağlıdır, dolayısıyla ikisi de bir $-\lambda$ sabitine eşittir. $b'' = -\lambda b$ denkleminin $2\pi$ periyotlu bir çözümü yalnızca $n$ bir tam sayı olmak üzere $\lambda = n^2$ için vardır ve o zaman çözümleri $b = e^{in\theta}$ ve $e^{-in\theta}$ gerer. O zaman $a = e^{-n^2 t}$ olur. Bunlar, $-\frac{d^2}{d\theta^2}$'nin Kısım 4.2'deki $n^2$ özdeğerleridir. Çözümlerin toplamı bir çözümdür ve $u(\theta, 0) = f(\theta)$ başlangıç değerleri $\hat f(n)$ katsayılarını gerektirir. Bu, @eq:fwrk-heat-series serisini verir.

Sıradaki teorem, bu tahminin bir çözüm ve tek çözüm olduğunu ispatlar.

::: theorem thm:fwrk-heat (Çember üzerinde ısı denklemi) {lean="none: Mathlib has no heat equation on the circle"}
$f$, $\mathbb{T}$ üzerinde sürekli ve $\sum_n |\hat f(n)| < \infty$ olsun. $u$'yu $t > 0$ için @eq:fwrk-heat-series ile tanımlayın ve $u(\theta, 0) = f(\theta)$ koyun.

1. $u$ fonksiyonunun $\mathbb{T} \times (0, \infty)$ üzerinde, terim terim elde edilen her mertebeden kısmi türevleri vardır ve orada $u_t = u_{\theta\theta}$ olur.
2. $t \to 0$ iken $u(\cdot, t) \to f$ düzgün yakınsar ve $u$, $\mathbb{T} \times [0, \infty)$ üzerinde süreklidir.
3. $f$ gerçek ise $\min f \le u \le \max f$ olur.
4. $v$, $\mathbb{T} \times [0, \infty)$ üzerinde sürekli ve $v(\cdot, 0) = f$ olsun; $v_t$, $v_\theta$ ve $v_{\theta\theta}$, $\mathbb{T} \times (0, \infty)$ üzerinde sürekli ve $v_t = v_{\theta\theta}$ olsun. O zaman $v = u$'dur.
:::

::: proof
Madde 1. $t_0 > 0$ ve $j, l \ge 0$ tam sayıları sabit olsun. $\hat f(n) e^{-n^2 t} e^{in\theta}$ teriminin $t$'ye göre $j$ kez ve $\theta$'ya göre $l$ kez türevini almak $\hat f(n) (-n^2)^j (in)^l e^{-n^2 t} e^{in\theta}$ verir. @eq:fser-coefficient-bound gereğince bunun mutlak değeri $t \ge t_0$ için en çok $\lVert f \rVert_1 |n|^{2j + l} e^{-n^2 t_0}$'dır ve bu sınırların toplamı sonludur. M-testi (@thm:weierstrass-m-test) gereğince, türevi alınmış her seri $\mathbb{T} \times [t_0, \infty)$ üzerinde düzgün yakınsar. @thm:uniform-limit-derivative her seferinde bir değişkene uygulanınca, $u$'nun, türevi alınmış serilerle verilen bu kısmi türevleri vardır ve bunlar süreklidir. İki taraf da $-n^2$ çarpanını verdiğinden her terim denklemi çözer, dolayısıyla $u$ da çözer.

Madde 2. @thm:fser-absolute-convergence gereğince her $\theta$ için $f(\theta) = \sum_n \hat f(n) e^{in\theta}$ olur. Demek ki
$$ |u(\theta, t) - f(\theta)| \le \sum_n |\hat f(n)| \big( 1 - e^{-n^2 t} \big) . $$
$\varepsilon > 0$ olsun ve $\sum_{|n| > K} |\hat f(n)| < \varepsilon$ olan bir $K$ seçin. $|n| \le K$ olan terimlerin toplamı en çok $(1 - e^{-K^2 t}) \sum_n |\hat f(n)|$'dir ve bu, küçük $t$ için $\varepsilon$'dan küçüktür. Demek ki küçük $t$ için $|u(\cdot, t) - f| < 2\varepsilon$ olur. Bir $(\theta_0, 0)$ noktasındaki süreklilik $|u(\theta, t) - f(\theta_0)| \le \sup |u(\cdot, t) - f| + |f(\theta) - f(\theta_0)|$ eşitsizliğinden çıkar, $t > 0$ için sürekliliği ise 1. madde verir.

Madde 3. $f$ gerçek olduğundan $\hat f(-n) = \overline{\hat f(n)}$, dolayısıyla $u$ gerçektir. $M = \max f$ ve $\varepsilon, T > 0$ olsun. $v = u - \varepsilon t$ fonksiyonu kompakt $\mathbb{T} \times [0, T]$ kümesi üzerinde süreklidir, dolayısıyla bir $(\theta_1, t_1)$ noktasında alınan bir en büyük değeri vardır. $t_1 > 0$ olduğunu varsayalım. $\theta$'nın fonksiyonu olarak $v(\cdot, t_1)$ maksimumunu $\theta_1$'de alır, dolayısıyla $v_{\theta\theta}(\theta_1, t_1) \le 0$ olur. $(0, T]$ üzerinde $t$'nin fonksiyonu olarak $v(\theta_1, \cdot)$ maksimumunu $t_1$'de alır, dolayısıyla soldan fark bölümleri en az $0$'dır ve $v_t(\theta_1, t_1) \ge 0$ olur. O zaman bu noktada $0 \le v_t - v_{\theta\theta} = u_t - u_{\theta\theta} - \varepsilon = -\varepsilon$ olur; bu bir çelişkidir. Demek ki $t_1 = 0$'dır ve $\mathbb{T} \times [0, T]$ üzerinde $u - \varepsilon t \le M$ olur. $\varepsilon \to 0$ almak $u \le M$ verir ve $-f$ için aynı akıl yürütme $u \ge \min f$ verir.

Madde 4. $n$ sabit ve $a(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v(\theta, t) e^{-in\theta} \, d\theta$ olsun. Kapanışı $(0, \infty)$ içinde olan sınırlı bir açık $J$ aralığındaki $t$'ler için, süreklilik gereğince $v_t$, $\mathbb{T} \times J$ üzerinde sınırlıdır. Demek ki @thm:mct-parameter-derivative integralin içinde türev almamıza izin verir. O zaman, $C^2$ sınıfından $v(\cdot, t)$ fonksiyonu için iki kez kullanılan @prop:fser-derivative şunu verir:
$$ a'(t) = \frac{1}{2\pi} \int_{-\pi}^{\pi} v_{\theta\theta}(\theta, t) e^{-in\theta} \, d\theta = -n^2 a(t) . $$
Demek ki $e^{n^2 t} a(t)$, $(0, \infty)$ üzerinde sabittir ve $0 < \tau \le t$ için $a(t) = e^{-n^2 (t - \tau)} a(\tau)$ olur. $v$ fonksiyonu $\mathbb{T} \times [0, 1]$ üzerinde düzgün süreklidir, dolayısıyla $\tau \to 0$ iken $a(\tau) \to \hat f(n)$ olur. Böylece $a(t) = e^{-n^2 t} \hat f(n)$ olur ve bu, 1. madde gereğince $u(\cdot, t)$'nin katsayısıdır. @thm:fser-uniqueness gereğince $v(\cdot, t) = u(\cdot, t)$ olur.
:::

Madde 3 maksimum ilkesidir: sıcaklık hiçbir zaman başlangıçtaki en sıcak noktanın üzerine çıkmaz. Kısım 4.6 teoremi her sürekli $f$'ye genişletir ve @exr:fwrk-energy alıştırması $L^2$'deki azalmayı ölçer.

## Kare dalga

Bölüm 2'deki $w$ kare dalgasının katsayıları, tek sayı olan $n$'ler için $\frac{2}{\pi i n}$, çift sayı olan $n$'ler için $0$'dır. Bunların mutlak değerlerinin toplamı sonsuzdur, dolayısıyla @thm:fwrk-heat ifade edildiği biçimde uygulanamaz. Madde 1 ise uygulanabilir, çünkü ispatı yalnızca katsayılar üzerine bir sınır kullandı. Demek ki $w$ olarak başlayan sıcaklık her $t > 0$ için pürüzsüzdür:
$$ u(\theta, t) = \frac{4}{\pi} \sum_{k \text{ tek}, \, k > 0} \frac{e^{-k^2 t}}{k} \sin k\theta . $$ {#eq:fwrk-heat-square}
@fig:fwrk-heat bunu çizer. Sıçramalar bir anda yok olur, profil düzleşir ve büyük $t$ için yalnızca ilk dalga olan $\frac{4}{\pi} e^{-t} \sin\theta$ kalır.

::: figure fig:fwrk-heat {fig=n8-fwrk-heat panels=1 width=0.8}
$w$ kare dalgası (ince çizgi) olarak başlayan @eq:fwrk-heat-square sıcaklığı, $t = 0.01$, $0.1$ ve $1$ anlarında. $\theta = \frac{\pi}{2}$'deki değerler $1.00000$, $0.99911$ ve $0.46835$'tir. Her eğri $-1$ ile $1$ arasında kalır.
:::

## Program

Program, serinin yerine örneklenmiş değerler üzerinden sonlu bir toplam koyar. $M$ çift sayı ve $\theta_j = 2\pi j/M$ olsun. $f(\theta_j)$ örneklerinin ayrık Fourier dönüşümü $|n| < M/2$ için $\hat f(n)$'ye yaklaşır ve $e^{-n^2 t}$ çarpanları ihmal edilen terimleri çok küçük yapar.

::: algorithm alg:fwrk-heat (Ayrık Fourier dönüşümüyle ısı denklemi)
1. girdi: $M$ çift sayı olmak üzere $j = 0, \dots, M - 1$ için $f_j = f(\theta_j)$ örnekleri ve bir $t > 0$ zamanı
2. $-M/2 < n \le M/2$ için: $c_n \leftarrow \frac1M \sum_{j} f_j e^{-in\theta_j}$
3. $j = 0, \dots, M - 1$ için: $u_j \leftarrow \sum_{-M/2 < n \le M/2} e^{-n^2 t} c_n e^{in\theta_j}$
4. $u_0, \dots, u_{M-1}$ değerlerini döndürün
:::

```go file=examples/N8/heat/heat.go region=heat
c := dft(f)
for k := range c {
    n := k
    if k > m/2 {
        n = k - m
    }
    c[k] *= complex(math.Exp(-float64(n*n)*t), 0)
}
u := idft(c)
```

Kare dalga, sıçramalarında $0$ değeriyle örneklenir. $M = 1024$ için paketin testleri, @fig:fwrk-heat içindeki $\theta = \frac{\pi}{2}$ değerlerini $10^{-5}$'ten küçük bir hatayla bulur.

::: check chk:fwrk-heat
1. Çember üzerinde ısı denklemini $f(\theta) = 2 + \sin\theta$ ile çözün. $t \to \infty$ iken limit nedir?
2. İspatın 3. maddesinde neden $u$ yerine $u - \varepsilon t$ fonksiyonu kullanılır?
:::

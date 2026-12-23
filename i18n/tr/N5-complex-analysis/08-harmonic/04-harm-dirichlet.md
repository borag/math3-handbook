---
title: Disk içinde Dirichlet problemi
source: content/N5-complex-analysis/08-harmonic/04-harm-dirichlet.md
source_hash: "604a0845"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çember üzerinde sürekli bir fonksiyonun Poisson integrali diskte harmoniktir. Bu kısım, onun çember üzerinde verilen değerleri aldığını gösterir. Böylece Dirichlet problemini çözmüş olur.

## Diskte varlık

::: theorem thm:harm-dirichlet-disc (Diskte Dirichlet probleminin çözümü) {lean="none: Mathlib does not have the limit of the Poisson integral at the boundary; the proof is long"}
$g$, $\mathbb{R}$ üzerinde sürekli ve periyodu $2\pi$ olan bir fonksiyon olsun. $\mathbb{D}$ üzerinde $u = P[g]$ ve çember üzerinde $u(e^{i\theta}) = g(\theta)$ alın. O zaman $u$, $\mathbb{D}$ üzerinde harmonik ve $\bar{\mathbb{D}}$ üzerinde süreklidir. $u$, bu sınır değerleriyle $\mathbb{D}$ için Dirichlet probleminin tek çözümüdür.
:::

::: proof
@eq:harm-herglotz, $u$'nun $\mathbb{D}$ üzerinde harmonik olduğunu gösterir. Teklik @cor:harm-uniqueness ile verilir. Geriye, $z$ diskin içinden $e^{i\theta_0}$'a yaklaşırken $u(z) \to g(\theta_0)$ olduğunu göstermek kalır.

$\varepsilon > 0$ olsun ve $M = \max |g|$ alın. $g$ düzgün süreklidir, bu yüzden $|t - \theta_0| < 2\delta$ için $|g(t) - g(\theta_0)| < \varepsilon$ olacak biçimde bir $\delta \in (0, \pi/2)$ vardır. $z = re^{i\theta}$ ve $|\theta - \theta_0| < \delta$ olsun. @prop:harm-kernel-properties önermesinin 2. maddesi gereğince,
$$ u(z) - g(\theta_0) = \frac{1}{2\pi} \int_{\theta - \pi}^{\theta + \pi} P_r(\theta - t) \big( g(t) - g(\theta_0) \big) \, dt . $$
İntegrali bölün. $|t - \theta| < \delta$ olan yerde $|t - \theta_0| < 2\delta$ olur. $P_r > 0$ ve ortalaması $1$ olduğu için bu kısmın mutlak değeri en çok $\varepsilon$'dur. Geri kalan yerde $|g(t) - g(\theta_0)| \le 2M$ olur ve bu kısım en çok $2M \max_{\delta \le |s| \le \pi} P_r(s)$ kadardır. @prop:harm-kernel-properties önermesinin 3. maddesi gereğince, $r$, $1$'e yakınken bu değer $\varepsilon$'dan küçüktür. Böylece diskte $e^{i\theta_0}$'a yakın her $z$ için $|u(z) - g(\theta_0)| < 2\varepsilon$ olur. $g$'nin çember üzerindeki sürekliliğiyle birlikte bu, $u$'nun $e^{i\theta_0}$'da sürekli olduğunu gösterir.
:::

İspat, çekirdeğin yalnızca bu üç özelliğini kullanır. Ortalaması $1$ olan ve kütlesini $0$ civarında toplayan pozitif fonksiyonlardan oluşan bir aileye yaklaşık birim denir. N8, Fourier serileri teorisinde başka yaklaşık birimlerle karşılaşır.

## Sıçramalı sınır değerleri

$g$ yalnızca parçalı sürekli olsa da $P[g]$ integrali anlamlıdır ve diskte hâlâ harmoniktir. $(0, \pi)$ üzerinde $g = 1$ ve $(\pi, 2\pi)$ üzerinde $g = 0$ olsun. Bir hesap (@exr:harm-step) şunu verir:
$$ P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{2r \sin\theta}{1 - r^2} . $$ {#eq:harm-step}
@fig:harm-radius bu fonksiyonu üç çember üzerinde gösterir. $g$'nin her süreklilik noktasında fonksiyon $g$'ye yakınsar. İki sıçrama noktasında ise iki tek yönlü değerin ortalaması olan $1/2$'de kalır.

::: figure fig:harm-radius {fig=n5-harm-radius width=0.6}
Çemberin üst yarısında $1$, alt yarısında $0$ olan sınır değerlerinin Poisson integrali $u(re^{i\theta})$, $\theta \in [-\pi, \pi]$ fonksiyonu olarak, $r = 0.5$, $0.9$ ve $0.99$ için. $r \to 1$ iken eğriler basamağa yaklaşır. $\theta = 0$ ve $\theta = \pm\pi$ noktalarında hepsi $1/2$'den geçer.
:::

## Fourier serisi resmi

$g$, $g(t) = \sum_{|n| \le N} c_n e^{int}$ biçiminde bir trigonometrik polinom olsun. @eq:harm-poisson-series gereğince Poisson integrali $\sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$ olur. $n \ge 0$ için $r^n e^{in\theta}$ terimi $z^n$'dir, $n < 0$ için ise $\bar z^{|n|}$'dir. Dolayısıyla sınır değerleri $g$ olan Dirichlet probleminin çözümü, $x$ ve $y$'de bir polinomdur. $e^{int}$ yerine $z^n$, $e^{-int}$ yerine $\bar z^n$ yazınca çözümü $g$'den buluruz.

Bu, @thm:harm-dirichlet-disc teoreminin ikinci bir ispatını verir. @cor:sw-trigonometric gereğince, $g_k \to g$ düzgün olacak biçimde gerçek trigonometrik polinomlar $g_k$ vardır. $u_k$, çember üzerinde $u_k = g_k$ olan harmonik polinomlar olsun. Maksimum ilkesi gereğince $\max_{\bar{\mathbb{D}}} |u_k - u_l| = \max |g_k - g_l|$ olur. Böylece $u_k$ dizisi $\bar{\mathbb{D}}$ üzerinde düzgün Cauchy dizisidir. Limit $\bar{\mathbb{D}}$ üzerinde süreklidir ve çember üzerinde $g$'ye eşittir. Diskin içinde $u_k = P[g_k] \to P[g]$ olur, yani limit $P[g]$'dir.

## Gerçek kısmından holomorf fonksiyon

@eq:harm-herglotz içindeki $H[g]$ fonksiyonu holomorftur ve gerçek kısmı $P[g]$'dir. Bu, holomorf bir fonksiyonu gerçek kısmının çember üzerindeki değerlerinden geri bulmayı sağlar.

::: proposition prop:harm-schwarz-formula (Schwarz formülü)
$f$, $\bar{\mathbb{D}}$'yi içeren bir açık kümede holomorf olsun ve $u = \operatorname{Re} f$ alın. O zaman $z \in \mathbb{D}$ için
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, u(e^{it}) \, dt + i \operatorname{Im} f(0) . $$
:::

::: proof
İki taraf da $\mathbb{D}$ üzerinde holomorftur. @thm:harm-poisson-formula ve @eq:harm-herglotz gereğince aynı $u$ gerçek kısmına sahiptirler. Farklarının gerçek kısmı $0$'dır, bu yüzden @prop:hol-modulus-constant gereğince fark sanal bir sabittir. $z = 0$ noktasında integral $u$'nun ortalamasıdır, bu da $\operatorname{Re} f(0)$'dır. Böylece fark $z = 0$'da $0$'dır.
:::

::: lean prop:harm-schwarz-formula
:::

Örneğin $u(e^{it}) = \cos t$ olsun. $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ açılımını yazın ve $\cos t$ ile terim terim integral alın. Yalnızca $n = 1$ terimi kalır ve integral $z$ olur. Demek ki çember üzerinde gerçek kısmı $\cos t$ olan holomorf fonksiyonlar, $c$ gerçek olmak üzere $z + ic$ biçimindedir.

## Poisson integralini hesaplamak

Poisson integralinin integrandı $t$ bakımından $2\pi$ periyotludur. Bölüm 4'te olduğu gibi (@prop:cif-trapezoid-error), eşit aralıklı $N$ noktada yamuk kuralı doğru araçtır.

::: algorithm alg:harm-poisson (Yamuk kuralıyla Poisson integrali)
Girdi: $g$ sınır değerleri, $r < 1$ olan bir $z = re^{i\theta}$ noktası ve $N$ düğüm sayısı.

1. $k = 0, \dots, N - 1$ için $t_k = 2\pi k/N$ alın.
2. $\frac{1}{N} \sum_{k = 0}^{N - 1} P_r(\theta - t_k) \, g(t_k)$ değerini döndürün.
:::

Aşağıdaki Go fonksiyonu bunu yapar.

```go file=examples/N5/poisson/poisson.go region=poisson
var s float64
for k := 0; k < n; k++ {
    t := 2 * math.Pi * float64(k) / float64(n)
    s += Kernel(r, phi-t) * g(t)
}
return s / float64(n), nil
```

$t \mapsto P_r(\theta - t)$ fonksiyonunun Fourier katsayıları $r^{|n|} e^{-in\theta}$'dir. Bu yüzden derecesi $d$ olan bir trigonometrik polinom $g$ için hata en çok $r^{N - d}$'nin bir sabitle çarpımı kadardır ve $r$, $1$'e yakın değilse hızla azalır. Testler $u = x$, $x^2 - y^2$ ve $1 + 3x^2 y - y^3$ fonksiyonlarını üç noktada $N = 64$ ile kontrol eder. Hatalar $10^{-11}$'in altındadır.

Sıçrama varsa doğruluğu çekirdek belirler. $r = 1$ yakınında çekirdeğin tepesinin genişliği $1 - r$'dir ve düğümler bu tepeyi ayırt edecek kadar sık olmalıdır. @eq:harm-step içindeki basamak için $z = ir$ noktasında, $N = 64$ ile $r = 0.9$ için hata $2 \cdot 10^{-3}$ olur. Ama $r = 0.99$ için değer $0.997$ yerine $3.2$ çıkar. $N = 256$ ile $r = 0.99$ için hata hâlâ $0.17$'dir. $N$'nin $1/(1 - r)$'ye göre büyük olması gerekir.

## Izgarada gevşetme

İkinci bir yöntem hiçbir formül kullanmaz ve her bölgede çalışır. Diski $h$ adımlı kare bir ızgarayla örtün. @prop:hder-five-point gereğince, bir düğümde harmonik bir fonksiyon, dört komşudaki değerlerin ortalamasına yakındır. Gevşetme bunu adım adım tam eşitliğe getirir.

::: algorithm alg:harm-relax (Jacobi gevşetmesi)
Girdi: $g$ sınır değerleri, $[-1, 1]^2$ karesi üzerinde $h = 2/m$ adımlı bir ızgara ve bir tolerans.

1. Açık diskin dışındaki her düğümde, çemberin en yakın noktasındaki $g$ değerini sabitleyin. İçerideki her düğümde $0$ ile başlayın.
2. İçerideki her düğümdeki değeri, dört komşusunun eski değerlerinin ortalamasıyla değiştirin.
3. En büyük değişim toleransın altına inene kadar 2. adımı yineleyin.
:::

```go file=examples/N5/poisson/poisson.go region=relax
var change float64
for i := 1; i < m; i++ {
    for j := 1; j < m; j++ {
        if !g.Inside[i][j] {
            continue
        }
        v := (g.U[i-1][j] + g.U[i+1][j] + g.U[i][j-1] + g.U[i][j+1]) / 4
        change = math.Max(change, math.Abs(v-g.U[i][j]))
        next[i][j] = v
    }
}
g.U, next = next, g.U
```

$g(t) = \cos 2t$ için çözüm $x^2 - y^2$'dir. $m = 20$, $40$ ve $80$ ile ve $10^{-10}$ toleransıyla gevşetme $309$, $1141$ ve $4171$ tarama ister. Düğümlerdeki en büyük hatalar $0.057$, $0.040$ ve $0.020$'dir. Hata $h$ mertebesindedir. Hata, çembere yakın düğümlerden gelir. Bu düğümler, en çok $h$ uzaklıktaki bir noktanın sınır değerini alır. Tarama sayısı $m^2$ gibi artar. Disk için Poisson integrali daha hızlı ve daha doğrudur. Başka bölgeler için gevşetme yine de işe yarar.

::: check chk:harm-dirichlet
1. Sınır değerleri $\sin^2 \theta$ olan Dirichlet problemini diskte çözün.
2. Çember üzerinde $\operatorname{Re} f = \cos 2\theta + \sin \theta$ ve $f(0) = 0$ olan, $\mathbb{D}$ üzerinde holomorf bir $f$ bulun.
3. @eq:harm-step ile $u(0)$ değerini ve $r \to 1$ iken $u(ir)$'nin limitini bulun.
:::

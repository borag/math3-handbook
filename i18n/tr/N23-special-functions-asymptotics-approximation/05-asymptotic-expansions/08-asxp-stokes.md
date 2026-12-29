---
title: En iyi terim ve bir sıçrama
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/08-asxp-stokes.md
source_hash: "aeeedb46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Nerede durmalı

$S(x)$'e ve ilk $N$ teriminin toplamı olan $s_N(x)$'lere dönüyoruz. $R_N(x) = S(x) - s_N(x)$ hata olsun. @eq:asxp-euler-remainder formülü onun işaretini, bir üst sınır ve bir alt sınır verir.

::: proposition prop:asxp-euler-error (Euler serisinin hatası) {lean="none: Mathlib has the gamma integral but not this integral"}
$x > 0$ ve $N \ge 0$ olsun. O zaman $R_N(x)$'in işareti, atlanan ilk terimin işareti olan $(-1)^N$'dir ve
$$ \frac{N! \, x^N}{1 + (N + 1) x} \le |R_N(x)| < N! \, x^N . $$ {#eq:asxp-two-bounds}
$0 < x \le 1$ ve $N = \lfloor \frac1x \rfloor$ ise
$$ |R_N(x)| < \frac{e}{\sqrt x} \, e^{-1/x} . $$ {#eq:asxp-best}
:::

$N = \lfloor \frac1x \rfloor$ sayısı, $N! \, x^N$ sınırındaki en iyi seçimdir. Bu sınırın $N$ ve $N - 1$ için değerlerinin oranı $Nx$'tir. Demek ki sınır $N \le \frac1x$ olduğu sürece azalır, sonra artar.

::: proof
@eq:asxp-euler-remainder gereğince $(-1)^N R_N(x) = x^N \int_0^\infty \frac{t^N e^{-t}}{1 + xt} \, dt$'dir. İntegral pozitiftir ve $\int_0^\infty t^N e^{-t} \, dt = N!$'den küçüktür. Bu, işareti ve üst sınırı verir.

Alt sınır için $m = N + 1$ olsun. $t \mapsto \frac{1}{1 + xt}$ fonksiyonu dışbükeydir, dolayısıyla $m$'deki teğetinin üstündedir:
$$ \frac{1}{1 + xt} \ge \frac{1}{1 + xm} - \frac{x (t - m)}{(1 + xm)^2} . $$
$t^N e^{-t}$ ile çarpar ve integral alırız. $\int_0^\infty t^{N+1} e^{-t} \, dt = (N + 1)! = m \, N!$ olduğundan $t - m$'li terim 0 verir ve birinci terim $\frac{N!}{1 + xm}$ verir.

Şimdi $N = \lfloor \frac1x \rfloor \ge 1$ ve $y = \frac1x$ olsun, dolayısıyla $N \le y \le N + 1$'dir. $N! \, y^{-N} \le e \sqrt y \, e^{-y}$ olduğunu göstermeliyiz, yani
$$ N! \, e^{\psi(y)} \le e \qquad \text{burada} \qquad \psi(y) = y - \big( N + \tfrac12 \big) \ln y . $$
$\psi$ fonksiyonu dışbükeydir, dolayısıyla $[N, N+1]$ üzerinde en büyük değerini bir uç noktada alır. $d_N = N! \, e^N N^{-N - 1/2}$ olsun. $y = N$'de sol taraf $d_N$'dir. $y = N + 1$'de $N! \, e^{N+1} (N + 1)^{-N - 1/2} = d_{N+1}$'dir. $d_1 = e$ olduğundan $d_1 \ge d_2 \ge \cdots$ olması yeterlidir. Şu geçerlidir:
$$ \ln \frac{d_N}{d_{N+1}} = \big( N + \tfrac12 \big) \ln \Big( 1 + \frac1N \Big) - 1 , \qquad \ln \Big( 1 + \frac1N \Big) = \int_N^{N+1} \frac{dt}{t} \ge \frac{1}{N + \frac12} . $$
Son adım, dışbükey $\frac1t$ fonksiyonu orta noktadaki teğetinin üstünde olduğu için doğrudur. Demek ki $\ln \frac{d_N}{d_{N+1}} \ge 0$'dır.
:::

Iraksak bir açılımı en küçük teriminden önce kesmeye **en uygun kesme** (optimal truncation) denir. $S$ için bu, $N = \lfloor \frac1x \rfloor$ ile son terimin numarasının $n = N - 1$ olması demektir. O zaman @eq:asxp-two-bounds gereğince hata, atlanan ilk terimin $\frac{1}{2 + x}$ katı ile 1 katı arasındadır. Demek ki @eq:asxp-best sınırı bundan çok daha iyi olamaz.

| $x$ | $N$ | Hata $\lvert R_N(x) \rvert$ | Atlanan ilk terim | Sınır @eq:asxp-best |
| --- | --- | --- | --- | --- |
| $0.2$ | $5$ | $1.83 \cdot 10^{-2}$ | $3.84 \cdot 10^{-2}$ | $4.10 \cdot 10^{-2}$ |
| $0.1$ | $10$ | $1.77 \cdot 10^{-4}$ | $3.63 \cdot 10^{-4}$ | $3.90 \cdot 10^{-4}$ |
| $0.05$ | $20$ | $1.15 \cdot 10^{-8}$ | $2.32 \cdot 10^{-8}$ | $2.51 \cdot 10^{-8}$ |

Kural, terimler için bir formül gerektirmez. `examples/N23/asymptotics` Go paketindeki şu fonksiyon, ardılından küçük olan ilk terimde durur.

```go file=examples/N23/asymptotics/asymptotics.go region=best
func SumBest(term func(n int) float64) (sum float64, n int, omitted float64) {
    t := term(0)
    for t != 0 {
        next := term(n + 1)
        if math.Abs(next) > math.Abs(t) {
            break
        }
        sum += t
        t = next
        n++
    }
    return sum, n, math.Abs(t)
}
```

Sabit sayıda terimle hata $x$'in bir kuvvetidir. En uygun kesmeyle hata, $e^{-1/x}$ gibi, üstel olarak küçüktür. @sec:asxp-definition kısmında $e^{-1/x}$ fonksiyonu $x$'in kuvvetleri için görünmezdi. En iyi kısmi toplam bu büyüklüğe ulaşır, ama daha öteye gitmez.

## 0 noktasının çevresinde

$S(x)$ karmaşık $x$ için ne yapar? İntegrandın $t = -\frac1x$ noktasında bir kutbu vardır. Yarıklı düzlemdeki $x$ için bu kutup $[0, \infty)$ yolunun üzerinde değildir. $x$ negatif eksene yaklaşırsa kutup yola yaklaşır ve yolu ondan uzağa döndürmemiz gerekir. @fig:asxp-jump iki tarafı gösteriyor.

::: figure fig:asxp-jump {fig=n23-asxp-jump width=1}
Solda: $(-\infty, 0]$ kesimiyle $x$ düzlemi. $-y$ noktasına yukarıdan, $S_+(-y)$ limitiyle, ve aşağıdan, $S_-(-y)$ limitiyle, ulaşılabilir. Sağda: $t$ düzlemi. $S_+$'nın yolu integrandın $t = \frac1y$ kutbunun altından, $S_-$'nin yolu ise üstünden geçer. Fark, kutbun çevresinde bir integraldir.
:::

::: proposition prop:asxp-euler-jump (Sıçrama ve daha büyük sektör) {lean="none: Mathlib has the residue theorem only in special cases"}
1. @eq:asxp-integral integrali yarıklı düzlemdeki her $x$ için yakınsar ve $S$ orada holomorftur. $y > 0$ için $S_\pm(-y) = \lim_{\varepsilon \to 0+} S(-y \pm i\varepsilon)$ limitleri vardır ve
$$ S_+(-y) - S_-(-y) = - \frac{2\pi i}{y} \, e^{-1/y} . $$ {#eq:asxp-jump}
2. $S$'nin, logaritmanın yüzeyi üzerinde $r > 0$ ve $|\theta| < \frac{3\pi}2$ olan $x = r e^{i\theta}$ noktalarına bir $\tilde S$ devamı vardır. $0 < \delta < \pi$, $|\theta| \le \frac{3\pi}2 - \delta$ ve her $N \ge 0$ için
$$ \Big| \tilde S(x) - \sum_{n=0}^{N-1} (-1)^n n! \, x^n \Big| \le \frac{N! \, |x|^N}{(\sin \frac\delta2)^{N+2}} . $$ {#eq:asxp-large-sector}
3. $\pi < \theta < \frac{3\pi}2$ için $\tilde S(x) = S(x) + \frac{2\pi i}{x} \, e^{1/x}$'tir. Burada sağdaki $S(x)$, yarıklı düzlemdeki değerdir.
:::

::: proof
*Döndürülmüş yollar.* $|\varphi| < \frac\pi2$ için şöyle olsun:
$$ S^{[\varphi]}(x) = \int_{\arg t = \varphi} \frac{e^{-t}}{1 + xt} \, dt . $$
Yol üzerinde $|e^{-t}| = e^{-|t| \cos \varphi}$'dir ve $\theta + \varphi$, $\pi$'nin tek sayı olan bir katı değilse $1 + xt \ne 0$'dır. $-\pi < \theta + \varphi < \pi$ için integral yakınsar ve @lem:gmfn-parameter gereğince $x$'e göre holomorftur. $\varphi = 0$ için bu, yarıklı düzlem üzerinde $S$'dir.

$\varphi_1 < \varphi_2$'nin ikisi de $-\pi < \theta + \varphi_j < \pi$'yi sağlasın. O zaman iki yol arasındaki kapalı sektörde $1 + xt \ne 0$'dır. Bu sektördeki $|t| = \rho$ yayı üzerindeki integral $\rho \to \infty$ iken 0'a yakınsar, çünkü $e^{-t}$ orada üstel olarak küçüktür. Demek ki @thm:cint-simply-connected gereğince $S^{[\varphi_1]}(x) = S^{[\varphi_2]}(x)$'tir. Böylece $S^{[\varphi]}$ fonksiyonları birbirine uyar. $|\theta| < \frac{3\pi}2$ olan her $\theta$ için izin verilen bir $\varphi$ açısı vardır. Bu, $\tilde S$'yi tanımlar.

*Sınır.* $\theta + \varphi \in (-\pi, \pi)$ için $u = xt$ ile @eq:asxp-geometric özdeşliği, ışın üzerindeki integral için şunu verir:
$$ S^{[\varphi]}(x) - s_N(x) = (-x)^N \int_{\arg t = \varphi} \frac{t^N e^{-t}}{1 + xt} \, dt , $$
Çünkü yolun aynı döndürülmesiyle $\int_{\arg t = \varphi} t^n e^{-t} \, dt = n!$'dir. $0 \le \theta \le \frac{3\pi}2 - \delta$ olsun. $\theta \le \pi - \frac\delta2$ ise $\varphi = 0$, değilse $\varphi = -\frac\pi2 + \frac\delta2$ alırız. İki durumda da $|\theta + \varphi| \le \pi - \frac\delta2$'dir. $|\arg w| \le \pi - \frac\delta2$ olan bir $w$ noktasının $-1$'e uzaklığı en az $\sin \frac\delta2$'dir, dolayısıyla $|1 + xt| \ge \sin \frac\delta2$'dir. Ayrıca $\cos \varphi \ge \sin \frac\delta2$'dir, dolayısıyla $\int_0^\infty s^N e^{-s \cos \varphi} \, ds = \frac{N!}{(\cos \varphi)^{N+1}} \le \frac{N!}{(\sin \frac\delta2)^{N+1}}$'dir. Çarpım @eq:asxp-large-sector sınırını verir. $\theta < 0$ için eşlenikleri alın.

*Sıçrama.* $\varphi_0 \in (0, \frac\pi2)$ sabit olsun. $x = -y + i\varepsilon$ için $\theta$ açısı $\pi$'den biraz küçüktür ve $\pi$ yakınındaki bütün $\theta$'lar için $\varphi = -\varphi_0$'a izin vardır. Demek ki limit $S_+(-y) = S^{[-\varphi_0]}(-y)$'dir. Aynı yolla $S_-(-y) = S^{[\varphi_0]}(-y)$'dir. Fark, $\frac{e^{-t}}{1 - yt}$'nin, sonsuzdan $\arg t = \varphi_0$ üzerinde gelen ve $\arg t = -\varphi_0$ üzerinde sonsuza giden yol üzerindeki integralidir. Yolu, sağda $-\varphi_0$'dan $\varphi_0$'a giden $|t| = \rho$ yayıyla kapatırız. Bu kapalı eğri $t = \frac1y$'nin çevresinde saat yönünün tersine bir kez dolanır. Oradaki rezidü $-\frac1y e^{-1/y}$'dir ve yayın katkısı limitte 0'dır. Rezidü teoremi (@thm:res-residue-theorem) @eq:asxp-jump eşitliğini verir.

*Kesimin ötesi.* $\pi - \varphi_0 < \theta < \frac{3\pi}2$ için $D(x) = \tilde S(x) - \frac{2\pi i}{x} e^{1/x}$'i ve $\tilde S(x e^{-2\pi i})$ fonksiyonunu ele alalım. İkisi de holomorftur. $\theta = \pi$ ışını üzerinde $x = -y$ ve $\frac{2\pi i}{x} e^{1/x} = -\frac{2\pi i}{y} e^{-1/y}$'dir, dolayısıyla @eq:asxp-jump gereğince ikisi de $S_-(-y)$'ye eşittir. Özdeşlik teoremi (@thm:cif-identity) gereğince her yerde uyuşurlar. $\pi < \theta < \frac{3\pi}2$ için ikinci fonksiyon, yarıklı düzlemdeki $S(x)$'tir.
:::

::: example ex:asxp-jump (-0.1 noktasındaki değer)
$x = -0.1$ noktasında serinin bütün terimleri pozitiftir. On terimin toplamı $1.13159$, on bir terimin toplamı $1.13195$'tir. İki limit şudur:
$$ S_\pm(-0.1) = 1.1314702 \mp 0.0014263 \, i . $$
Bütün kısmi toplamlar gerçektir, ama fonksiyonun değerleri gerçek değildir. Sanal kısım, sıçramanın yarısı olan $\mp 10\pi \, e^{-10}$'dur. Hiçbir kısmi toplam onu gösteremez. $x$'in her kuvvetinden küçüktür, ama $x = -0.1$ yakınında gerçek kısmın hatasından büyüktür; bu hata on terim için $1.2 \cdot 10^{-4}$'tür.
:::

## Stokes olayı

$\tilde S(x)$'i küçük bir $|x| = r$ çemberi üzerinde, $\theta = 0$'dan yukarı doğru izleyin. @eq:asxp-large-sector gereğince, $\theta$, $\frac{3\pi}2$'ye yaklaşıncaya kadar aynı $1 - x + 2! \, x^2 - \cdots$ açılımı geçerlidir. Ama $\theta = \pi$'de, bu açılımın gösteremeyeceği bir şey olur. $\theta < \pi$ için fonksiyon $S(x)$'tir. $\theta > \pi$ için ise şudur:
$$ \tilde S(x) = S(x) + \frac{2\pi i}{x} \, e^{1/x} . $$ {#eq:asxp-connection}

$\theta = \pi$'de yeni terim olabildiğince küçüktür, çünkü $\frac1x = -\frac1r$'dir. Bütün mertebelerin ötesindedir, dolayısıyla sabit sayıda terim için, $r$ küçükken, kısmi toplamın hatasının arkasında gizlidir. Büyüklüğü $\frac{2\pi}r e^{\cos \theta / r}$'dir ve $\theta$, $\pi$'den $2\pi$'ye büyürken o da büyür. $\theta = \frac{3\pi}2$'de $\frac{2\pi}r$'dir ve artık küçük değildir. $\frac{3\pi}2 < \theta < \frac{5\pi}2$ için üstel olarak büyüktür. @eq:asxp-connection eşitliğinin sağ tarafı orada da $\tilde S$'nin devamıdır, ama seri onun bir açılımı değildir. Demek ki @prop:asxp-euler-jump içindeki $\frac{3\pi}2$ açısı olabileceklerin en iyisidir.

Bu, **Stokes olayı**dır (Stokes phenomenon). Tek bir holomorf fonksiyon, farklı sektörlerde ıraksak bir açılımın ve bir üstel fonksiyonun farklı birleşimlerini gerektirir. Üstel fonksiyonun katsayısı, üstel fonksiyonun en küçük olduğu bir ışın üzerinde değişir ve orada $x$'in kuvvetleri için görünmezdir. Aynı ışın üzerinde ıraksak serinin bütün terimlerinin işareti ya da argümanı aynıdır. Bu ışına *Stokes doğrusu* deriz. Bu değişim fonksiyonu süreksiz değil, sürekli yapar. $S$ integralinin sıçraması ile yeni terim birbirini götürür.

Stokes bunu Airy denklemi olan $w'' = xw$'nin çözümleri için buldu. Bir değişken değiştirmesi bu denkleme @thm:asxp-irregular içindeki biçimi verir (@exr:asxp-liouville). $x \to +\infty$ iken bir çözüm azalarak 0'a yakınsar. Onu sonsuzun çevresinde izlerseniz, öteki çözümün bir katı, @eq:asxp-connection içindeki terim gibi ortaya çıkar. Denklem doğrusaldır, dolayısıyla bu kat bir sabittir. Ona *Stokes çarpanı* denir. $S$ için çarpan $2\pi i$'dir. Bölüm 6, Airy fonksiyonlarının açılımlarını 0'ın iki yanında da hesaplar.

::: pitfall pit:asxp-hidden (Küçük terimler büyüyebilir)
Bir yönde bütün mertebelerin ötesinde olan bir üstel fonksiyon, başka bir yönde en büyük terim olabilir. Bir sektörde $f \sim \sum a_n z^n$ olduğunu biliyorsanız, sektörün dışında $f$ hakkında hiçbir şey bilmezsiniz. Açılımın yanına her zaman sektörü yazın.
:::

::: check chk:asxp-stokes
1. $S(0.04)$'ün en iyi yaklaşımı için serinin kaç terimi gerekir ve @eq:asxp-best hangi hatayı garanti eder?
2. $S_+(-0.2)$'nin sanal kısmını hesaplayın.
3. $0 \le \theta < 3\pi$ olan hangi $\theta$'lar için $\frac{2\pi i}{x} e^{1/x}$ terimi $x = re^{i\theta} \to 0$ iken 0'a yakınsar?
:::

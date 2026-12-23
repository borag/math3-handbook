---
title: "Periyodikleştirme"
source: content/N8-fourier-analysis/07-poisson-summation/02-psum-periodization.md
source_hash: "a784d3b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğruyu çemberin çevresine sarın. Aralarında tam sayıda tur bulunan noktalar aynı noktaya düşer ve değerleri toplanır.

Bu bölüm, uzunluğu $1$ olan $\mathbb{R}/\mathbb{Z}$ çemberini $x$ değişkeniyle kullanır, çünkü o zaman önemli olan noktalar tam sayılardır. Bölüm 1-4, $\theta = 2\pi x$ açısını kullandı. $1$ periyotlu bir $F$ fonksiyonu, $2\pi$ periyotlu $\theta \mapsto F(\frac{\theta}{2\pi})$ fonksiyonudur ve $e^{in\theta}$, $e^{2\pi i n x}$ olur. @def:fser-fourier-coefficient gereğince $k$-inci katsayı şudur:
$$ c_k(F) = \int_0^1 F(x) e^{-2\pi i k x} \, dx , $$ {#eq:psum-coefficient}
çember üzerindeki ortalama da $\int_0^1 F$'dir. Bu değişken değişikliğiyle Bölüm 1-4'ün her teoremi $1$ periyotlu fonksiyonlara uygulanır. Kısım 7.2-7.6'da $\hat f$ gösterimi yalnızca doğru üzerindeki dönüşüm içindir.

::: definition def:psum-periodization (Periyodikleştirme)
$f \in L^1(\mathbb{R})$ olsun. Şu $1$ periyotlu fonksiyona $f$ için **periyodikleştirme** (periodization) denir:
$$ f_{\mathrm{per}}(x) = \sum_{n \in \mathbb{Z}} f(x + n) , $$ {#eq:psum-periodization}
bu fonksiyon, serinin mutlak yakınsadığı her $x$'te tanımlıdır.
:::

::: lean def:psum-periodization
:::

$f = \mathbf{1}_{[0, 1)}$ kutusu için her yerde $f_{\mathrm{per}} = 1$'dir: her $x$ için $x + n \in [0, 1)$ olan tek bir $n$ vardır. $\Lambda(x) = \max(1 - |x|, 0)$ üçgeni için de $\Lambda_{\mathrm{per}} = 1$'dir, çünkü $0 \le x < 1$ için sıfırdan farklı iki terim $1 - x$ ve $x$'tir. Demek ki farklı fonksiyonların periyodikleştirmeleri aynı olabilir.

@fig:psum-periodization içindeki resim, integrali $1$ olan iki Gauss fonksiyonunu gösteriyor. Geniş olanda biçimden neredeyse hiçbir şey kalmaz. Sonraki önerme neyin kaldığını söyler: $\hat f$'nin tam sayılardaki değerleri.

::: figure fig:psum-periodization {fig=n8-psum-periodization width=0.95}
$f(x) = \frac1\sigma e^{-\pi x^2/\sigma^2}$ Gauss fonksiyonu (kesikli çizgi) ve periyodikleştirmesi (düz çizgi). (a) $\sigma = 0.2$: ötelenmiş kopyalar neredeyse hiç örtüşmez ve $f_{\mathrm{per}}$, yüksekliği $5$ olan ayrı tümseklerin bir sırasıdır. (b) $\sigma = 1$: kopyalar örtüşür ve $f_{\mathrm{per}}$, $0.9136$ ile $1.0864$ arasında kalır.
:::

::: proposition prop:psum-periodization-coefficients (Bir periyodikleştirmenin katsayıları) {lean="none: Mathlib has Poisson summation for Schwartz functions but no periodization of an L1 function"}
$f \in L^1(\mathbb{R})$ olsun.

1. @eq:psum-periodization serisi hemen her $x$ için mutlak yakınsar ve $\int_0^1 |f_{\mathrm{per}}| \le \lVert f \rVert_1$ olur.
2. Her $k \in \mathbb{Z}$ için $c_k(f_{\mathrm{per}}) = \hat f(k)$ olur.
3. $f$'nin sürekli olduğunu ve bazı $C, \delta > 0$ sayıları ve bütün $x$'ler için $|f(x)| \le C (1 + |x|)^{-1-\delta}$ olduğunu varsayın. O zaman seri her $x$'te mutlak ve $[0, 1]$ üzerinde düzgün yakınsar ve $f_{\mathrm{per}}$ süreklidir.
:::

::: proof
Madde 1. Tonelli teoremi (@thm:fub-tonelli) gereğince şu geçerlidir:
$$ \int_0^1 \sum_{n \in \mathbb{Z}} |f(x + n)| \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} |f(y)| \, dy = \lVert f \rVert_1 < \infty . $$
Demek ki mutlak değerlerin toplamı hemen her $x$ için sonludur ve $|f_{\mathrm{per}}|$'yi sınırlar.

Madde 2. $\sum_n |f(x + n)|$ fonksiyonu $[0, 1]$ üzerinde integrallenebilirdir ve bütün kısmi toplamları sınırlar. Baskın yakınsaklık (@thm:mct-dominated) gereğince toplam ile integral yer değiştirir. $e^{-2\pi i k x} = e^{-2\pi i k (x + n)}$ olduğundan şu geçerlidir:
$$ c_k(f_{\mathrm{per}}) = \sum_{n \in \mathbb{Z}} \int_0^1 f(x + n) e^{-2\pi i k (x + n)} \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} f(y) e^{-2\pi i k y} \, dy = \hat f(k) . $$

Madde 3. $0 \le x \le 1$ için $|x + n| \ge |n| - 1$, dolayısıyla $n \ne 0$ için $|f(x + n)| \le C |n|^{-1-\delta}$ olur. Bu sınırların toplamı sonludur. Seri $[0, 1]$ üzerinde düzgün yakınsar ve sürekli fonksiyonların düzgün limiti süreklidir. $x$'i bir tam sayı kadar kaydırmak yalnızca terimleri yeniden numaralandırır, dolayısıyla aynısı her sınırlı aralıkta geçerlidir.
:::

2\. maddenin ispatı, $e^{-2\pi i k x}$'in $x$ ve $x + n$'de aynı değeri almasını gerektirir, dolayısıyla yalnızca tam sayı frekanslar için işler. $\hat f$'nin tam sayılar arasındaki değerleri kaybolur: $\mathbf{1}_{[-1/2, 1/2]}$ kutusu ile $\Lambda$ üçgeninin dönüşümleri farklıdır, $\frac{\sin \pi\xi}{\pi\xi}$ ve onun karesidir, ama her tam sayıda çakışırlar.

## Isı çekirdeği pozitiftir

Kısım 4.6, [[heat-kernel-circle|çember üzerinde ısı çekirdeğini]] $H_t(\theta) = \sum_n e^{-n^2 t} e^{in\theta}$ Fourier serisiyle tanımladı. Seri $H_t > 0$ olduğunu göstermez ve oradaki ispat ısı denkleminden geçti. Periyodikleştirme bunu hemen gösterir.

::: proposition prop:psum-heat-positive (Gauss fonksiyonlarının toplamı olarak ısı çekirdeği) {lean="none: Mathlib has no heat kernel on the circle"}
$t > 0$ ve her gerçek $\theta$ için şu geçerlidir:
$$ H_t(\theta) = \sqrt{\frac{\pi}{t}} \, \sum_{k \in \mathbb{Z}} e^{-(\theta - 2\pi k)^2/(4t)} . $$ {#eq:psum-heat}
Özel olarak $H_t(\theta) > 0$'dır.
:::

::: proof
$g(x) = \sqrt{\pi/t} \; e^{-\pi^2 x^2/t}$ olsun. Bu, $\delta = \frac{\pi}{t}$ ile $\sqrt{\pi/t} \; e^{-\pi\delta x^2}$'dir, dolayısıyla @thm:ftr-gaussian gereğince $\hat g(\xi) = \sqrt{\pi/t} \, \sqrt{t/\pi} \; e^{-t\xi^2} = e^{-t\xi^2}$ olur. @prop:psum-periodization-coefficients gereğince $g_{\mathrm{per}}$ süreklidir ve katsayıları $e^{-k^2 t}$'dir. Bunların toplamı sonludur, dolayısıyla @thm:fser-absolute-convergence gereğince $g_{\mathrm{per}}$'in Fourier serisi her noktada ona yakınsar ve $g_{\mathrm{per}}(x) = \sum_k e^{-k^2 t} e^{2\pi i k x} = H_t(2\pi x)$ olur. $x = \frac{\theta}{2\pi}$ koyun. O zaman $\frac{\pi^2 (x + n)^2}{t} = \frac{(\theta + 2\pi n)^2}{4t}$'dir ve $n = -k$, @eq:psum-heat eşitliğini verir. Her terim pozitiftir.
:::

$\frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$ Gauss fonksiyonu doğrunun ısı çekirdeğidir (@exr:ftr-heat). Çember üzerinde, @fig:psum-heat içindeki resmin gösterdiği gibi, çevreyi $k$ kez dolaşmış ısı da toplama eklenir. Çarpanın $2\pi$ katına çıkmasının nedeni, $H_t$'nin çember üzerindeki integralinin değil, ortalamasının $1$ olmasıdır.

::: figure fig:psum-heat {fig=n8-psum-heat width=0.85}
$[-\pi, \pi]$ üzerinde $H_1$ ısı çekirdeği (düz çizgi), $k = -1, 0, 1$ için $\sqrt\pi \, e^{-(\theta - 2\pi k)^2/4}$ Gauss fonksiyonlarının (kesikli çizgi) toplamı olarak. $\theta = 0$'da ortadaki Gauss fonksiyonu $H_1(0) = 1.77264$'ün $1.77245$'ini verir. $\theta = \pi$'de iki Gauss fonksiyonunun her biri $0.15031$, ikisi birlikte $H_1(\pi) = 0.30063$ verir.
:::

Büyük $t$ için Fourier serisi, küçük $t$ için Gauss fonksiyonlarının toplamı az terim gerektirir. $t = 0.1$ ve $\theta = \pi$'de Fourier serisinin terimlerinin büyüklükleri $1$'e kadar çıkar ve bunlar birbirini götürerek $10^{-10}$ büyüklüğünde bir değer bırakır. Gauss fonksiyonlarının toplamı bu değeri iki terimden verir (@exr:psum-heat-small).

## Poisson çekirdeği

Aynı adım Cauchy yoğunluğuna uygulanınca diskin [[poisson-kernel|Poisson çekirdeğini]] verir. $y > 0$ için $q_y(x) = \frac{y}{\pi(x^2 + y^2)}$, üst yarı düzlemin $y$ yüksekliğindeki Poisson çekirdeği olsun. Bu, $C$ Cauchy yoğunluğuyla $\frac1y C(\frac xy)$'dir, dolayısıyla @ex:ftr-four ve @prop:ftr-rules gereğince $\hat q_y(\xi) = e^{-2\pi y|\xi|}$ olur. $r = e^{-2\pi y}$ ile periyodikleştirmenin katsayıları $r^{|k|}$, yani $P_r$'ninkilerdir (@prop:fejr-poisson-good). Demek ki her $x$'te şu geçerlidir:
$$ \sum_{n \in \mathbb{Z}} \frac{y}{\pi \big( (x + n)^2 + y^2 \big)} = \sum_{k \in \mathbb{Z}} r^{|k|} e^{2\pi i k x} = \frac{1 - r^2}{1 - 2r \cos 2\pi x + r^2} . $$ {#eq:psum-poisson-kernel}
$z \mapsto e^{2\pi i z}$ dönüşümü yarı düzlemi, merkezi çıkarılmış diskin üzerine sarar ve $y$ yüksekliğini $r$ yarıçapına götürür.

::: check chk:psum-periodization
1. $f = \mathbf{1}_{[0, 5/2)}$ olsun. $[0, 1)$ üzerinde $f_{\mathrm{per}}$'i bulun ve $c_0(f_{\mathrm{per}}) = \hat f(0)$ olduğunu kontrol edin.
2. $f \in L^1(\mathbb{R})$ ve $g(x) = f(x - h)$ olsun. $c_k(g_{\mathrm{per}})$'i $\hat f(k)$ ile ifade edin.
3. @eq:psum-poisson-kernel eşitliğinde $x = \frac12$ koyun ve $y \to \infty$ alın. Limit nedir ve neden?
:::

---
title: Kullanımlar
source: content/N6-measure/07-fubini-tonelli/06-fub-uses.md
source_hash: "430d3c16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayıyı integral olarak yazıp sonra sırayı değiştirdiğimizde pek çok hesap kolaylaşır. Bu kısım bunlardan üçünü veriyor.

## Katmanlı pasta formülü

@fig:fub-layer-cake, $[0, 2]$ üzerinde $f(x) = |\sin \pi x|$ grafiğinin altındaki bölgeyi gösteriyor. Bölgeyi düşey doğrularla keserseniz $x$ noktasındaki kesitin uzunluğu $f(x)$ olur. Yatay doğrularla keserseniz $t$ yüksekliğindeki kesit $\{f > t\}$ kümesidir. Bu küme iki aralıktan oluşur ve $0 \le t \le 1$ için toplam uzunluğu $\lambda(t) = 2 - \frac{4}{\pi} \arcsin t$ olur. İki yol da $\frac{4}{\pi}$ alanını verir: $\int_0^2 |\sin \pi x| \, dx = \frac{4}{\pi}$ ve $\int_0^1 \lambda(t) \, dt = 2 - \frac{4}{\pi}\big(\frac{\pi}{2} - 1\big) = \frac{4}{\pi}$.

::: figure fig:fub-layer-cake {fig=n6-fub-layer-cake width=0.95}
Solda: $[0, 2]$ üzerinde $f(x) = |\sin \pi x|$ grafiğinin altındaki bölge. $x = 0.3$ noktasındaki düşey kesitin uzunluğu $f(0.3)$'tür. $t = 0.6$ yüksekliğindeki yatay kesit, $x$ ekseni üzerindeki iki aralıktan oluşan $\{f > 0.6\}$ kümesidir. Sağda: $\lambda(t) = m\{f > t\} = 2 - \frac{4}{\pi} \arcsin t$ fonksiyonu. Altındaki alan yine $\frac{4}{\pi}$'dir.
:::

::: proposition prop:fub-layer-cake (Katmanlı pasta formülü)
$\mu$ σ-sonlu olsun ve $f : X \to [0, \infty]$ ölçülebilir olsun. O zaman
$$ \int_X f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt . $$ {#eq:fub-layer-cake}
:::

::: proof
Her $x$ için $f(x) = \int_0^\infty \mathbf{1}_{\{t < f(x)\}} \, dt$ olur. $\{(x, t) : f(x) > t\}$ kümesi $\mathcal{A} \otimes \mathcal{B}([0, \infty))$ içindedir. Çünkü $f < \infty$ olan yerde $(x, t) \mapsto f(x) - t$ ölçülebilirdir ve $\{f = \infty\} \times [0, \infty)$ bir dikdörtgendir. $\mu \otimes m$ için Tonelli teoremi sırayı değiştirir:
$$ \int_X f \, d\mu = \int_X \int_0^\infty \mathbf{1}_{\{f(x) > t\}} \, dt \, d\mu(x) = \int_0^\infty \mu\{f > t\} \, dt . $$
:::

@eq:fub-layer-cake ile verilen bağıntıya **katmanlı pasta formülü** (layer-cake formula) diyoruz: $f$ grafiğinin altındaki bölge bir katman yığınıdır ve $t$ yüksekliğindeki katmanın alanı $\mu\{f > t\} \, dt$ olur.

$f$ yerine $|f|$ alırsak sağ taraf $\int_0^\infty \lambda_f(t) \, dt$ olur. Burada $\lambda_f$, @prop:mfn-distribution-function önermesindeki fonksiyondur. Yani $|f|$'nin integrali yalnızca uzayın ne kadarının her düzeyin üstünde kaldığına bağlıdır.

## Evrişim

::: definition def:fub-convolution (Evrişim)
$f$ ve $g$, $\mathbb{R}^n$ üzerinde integrallenebilir olsun. İntegralin mutlak yakınsadığı her $x$ noktasında
$$ (f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy $$
ile tanımlanan fonksiyona, integrallenebilir $f$ ve $g$ fonksiyonlarının **evrişim**i (convolution of integrable functions) denir.
:::

Örneğin $\mathbb{R}$ üzerinde $f = g = \mathbf{1}_{[0, 1]}$ olsun. O zaman $(f * g)(x) = m([0, 1] \cap [x - 1, x])$ olur. Bu, $x = 0$ noktasındaki $0$ değerinden $x = 1$ noktasındaki $1$ değerine çıkan ve $x = 2$ noktasında yine $0$'a inen çadır fonksiyonudur. İntegrali $1 = \int f \int g$ eder. P1'de aynı formül, iki bağımsız değişkenin toplamının yoğunluğunu verir (@thm:convolution-density).

::: proposition prop:fub-convolution-l1
$f$ ve $g$, $\mathbb{R}^n$ üzerinde integrallenebilir olsun. O zaman hemen her $x$ için $(f * g)(x)$ mutlak yakınsar, $f * g$ integrallenebilirdir ve
$$ \int |f * g| \le \int |f| \int |g|, \qquad \int f * g = \int f \int g . $$ {#eq:fub-convolution}
:::

::: proof
$|f| = \infty$ olan yerde $f = 0$ alın, $g$ için de aynısını yapın. Sonra $f$ ve $g$'yi sıfır ölçülü kümeler üzerinde değiştirerek Borel ölçülebilir yapın; @prop:mfn-borel-version önermesinin ispatı $\mathbb{R}$'de olduğu gibi $\mathbb{R}^n$'de de işler. Bu, $f * g$'yi hiçbir noktada değiştirmez. $(x, y) \mapsto x - y$ dönüşümü süreklidir, bu yüzden $(x, y) \mapsto f(x - y) g(y)$, $\mathbb{R}^{2n}$ üzerinde Borel ölçülebilirdir ve bu yüzden @prop:fub-borel-plane gereğince çarpım için de ölçülebilirdir. Tonelli teoremi ve öteleme altında değişmezlik (@prop:lint-translation) ile şu bulunur:
$$ \int \int |f(x - y)| \, |g(y)| \, dx \, dy = \int |g(y)| \Big( \int |f(x - y)| \, dx \Big) dy = \int |f| \int |g| < \infty . $$
Demek ki fonksiyon $\mathbb{R}^{2n}$ üzerinde integrallenebilirdir. Gerisini Fubini teoremi verir: $y$ üzerindeki iç integral hemen her $x$ için mutlak yakınsar ve integrali öbür sırayla alınca $\int f * g = \int f \int g$ bulunur. Eşitsizlik, $|f * g(x)| \le \int |f(x - y)| \, |g(y)| \, dy$ eşitsizliğinden çıkar.
:::

## $e^{-x^2}$ integrali

::: example ex:fub-gaussian
$I = \int_0^\infty e^{-x^2} \, dx$ olsun. O zaman
$$ I^2 = \int_0^\infty \int_0^\infty e^{-x^2 - y^2} \, dy \, dx . $$
Sabit bir $x > 0$ için iç integralde $y = xs$ koyun; $dy = x \, ds$ olur:
$$ I^2 = \int_0^\infty \int_0^\infty x e^{-x^2 (1 + s^2)} \, ds \, dx . $$
İntegrant pozitiftir, bu yüzden Tonelli teoremi sırayı değiştirir. $x$ üzerindeki iç integral artık temel fonksiyonlarla hesaplanır:
$$ I^2 = \int_0^\infty \Big[ -\frac{e^{-x^2 (1 + s^2)}}{2(1 + s^2)} \Big]_{x=0}^{\infty} ds = \int_0^\infty \frac{ds}{2(1 + s^2)} = \frac{\pi}{4} . $$
Böylece $I = \frac{\sqrt{\pi}}{2}$ ve $\int_{-\infty}^\infty e^{-x^2} \, dx = \sqrt{\pi}$ olur. Yalnızca doğru üzerindeki değişken değiştirmeleri kullandık. Kutupsal koordinatlarla yapılan olağan ispatı Bölüm 11 verir.
:::

::: check chk:fub-uses
1. $m\{x \in [0, 1] : x^2 > t\}$ değerinden yola çıkarak @eq:fub-layer-cake ile $\int_0^1 x^2 \, dx$ değerini bulun.
2. $\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]}$ fonksiyonunu bulun ve @eq:fub-convolution bağıntısını kontrol edin.
3. @ex:fub-gaussian örneğinde integrantın pozitif olması nerede kullanılıyor?
:::

---
title: "Gürültüyü bir eşikle gidermek"
source: content/C6-signal-processing/09-sparse-representations/03-sprs-denoising.md
source_hash: "0101178c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yumuşatıcı bir filtre gürültüyü giderir, ama sıçramaları da bulanıklaştırır. Şimdi, sinyalin az sayıda büyük katsayısının olduğu bir taban kullanıyoruz. Gürültü ise bütün katsayılara eşit olarak yayılır.

$y = f + \sigma z$ olsun; burada $f \in \mathbb{R}^N$ sinyaldir, $\sigma > 0$'dır ve $z_1, \dots, z_N$ bağımsız standart normal değişkenlerdir. Bu, beyaz gürültüdür (@def:ltis-white-noise). $g_1, \dots, g_N$, $\mathbb{R}^N$'nin bir ortonormal tabanı ve $\theta_i = \langle g_i, f \rangle$ olsun. $y$'nin katsayıları, $w_i = \langle g_i, z \rangle$ olmak üzere $c_i = \theta_i + \sigma w_i$'dir. Her $w_i$, varyansı $\sum_n g_i(n)^2 = 1$ olan, bağımsız normal değişkenlerin bir toplamıdır, dolayısıyla o da standart normaldir (@ex:jd-normal-sum).

Gürültünün nadiren aştığı bir düzey bilirsek bunun altında kalanın yerine $0$ koyabiliriz.

::: proposition prop:sprs-largest-noise (N normal değişkenin en büyüğü) {lean="none: the bound for the largest of N normal variables needs the Mills ratio bound for the Gaussian tail, which Mathlib does not have"}
$N \ge 2$ olsun ve $w_1, \dots, w_N$ standart normal değişkenler olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\Big( \max_i |w_i| > \sqrt{2 \log N} \Big) \le \frac{1}{\sqrt{\pi \log N}} . $$ {#eq:sprs-largest-noise}
:::

İspat tek bir normal değişkenin kuyruğunu sınırlar ve bu sınırların $N$ tanesini toplar (@exr:sprs-largest-noise). Bağımsızlık gerektirmez. $N = 1024$ için düzey $3.7233$, sınır $0.2143$'tür. Bağımsız değişkenler için olasılık $0.1824$'tür.

$\lambda = \sigma \sqrt{2 \log N}$ olsun. **Dalgacık eşikleme** (wavelet thresholding), bir dalgacık tabanının katsayılarına $\lambda$ düzeyinde [[soft-thresholding|yumuşak eşikleme]] (@def:prox-soft-thresholding) uygular:
$$ \hat f = \sum_i S_\lambda(c_i) \, g_i , \qquad S_\lambda(c) = \operatorname{sign}(c) \max(|c| - \lambda, 0) . $$ {#eq:sprs-threshold}
@prop:prox-soft-thresholding gereğince bu kural, $u$ üzerinden $\frac12 \lVert u - c \rVert^2 + \lambda \lVert u \rVert_1$'i minimize eder.

## Bir kâhinle karşılaştırma

Böyle bir kural ne kadar iyi olabilir? Bir *kâhinin* bize hangi $\theta_i$'ler için $|\theta_i| > \sigma$ olduğunu söylediğini varsayalım. Bu indisler için $c_i$'yi tutarız; her birinin ortalama karesel hatası $\sigma^2$'dir. Ötekilerin yerine $0$ koyarız; hatası $\theta_i^2$'dir. Toplam $\sum_i \min(\theta_i^2, \sigma^2)$'dir. İndislerin, verileri görmeden önce yapılan hiçbir seçimi daha küçük bir beklenen değer vermez. Eşikleme, $\sigma^2 \log N$ mertebesinde ek bir terim dışında, bundan yalnızca yaklaşık $2 \log N$ çarpanıyla daha kötüdür.

::: theorem thm:sprs-oracle (Donoho ve Johnstone) {lean="none: Donoho and Johnstone's oracle bound needs the risk of soft thresholding for a normal variable with Gaussian integrals, which Mathlib does not give as a short proof"}
$N \ge 2$ olsun, $w_1, \dots, w_N$ standart normal değişkenler olmak üzere $c_i = \theta_i + \sigma w_i$ ve $\lambda = \sigma \sqrt{2 \log N}$ olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \sum_{i=1}^{N} \big( S_\lambda(c_i) - \theta_i \big)^2 \le (2 \log N + 1) \Big( \sigma^2 + \sum_{i=1}^{N} \min(\theta_i^2, \sigma^2) \Big) . $$ {#eq:sprs-oracle}
:::

::: proof
$c$, $\theta$ ve $\lambda$'yı $\sigma$'ya bölerek $\sigma = 1$ ve $\lambda = \sqrt{2 \log N}$ olduğunu varsayabiliriz. $w$ standart normal bir değişken, $\theta \in \mathbb{R}$ ve $R(\theta) = \mathbb{E}(S_\lambda(\theta + w) - \theta)^2$ olsun. İki sınır ispatlıyoruz.

Birincisi, $R(\theta) \le 1 + \lambda^2$. $S_\lambda(\theta + w) = \theta + w - b(w)$ yazın. Burada $b(w)$, $\pm \lambda$'da kesilmiş $\theta + w$'dir, dolayısıyla $|b| \le \lambda$'dır ve $b$ artan bir fonksiyondur. Demek ki $w \, (b(w) - b(0)) \ge 0$'dır ve $\mathbb{E} w = 0$ ile $\mathbb{E}\, w b(w) \ge 0$ elde ederiz. Buradan şu çıkar:
$$ R(\theta) = \mathbb{E}(w - b(w))^2 = 1 - 2 \, \mathbb{E} \, w b(w) + \mathbb{E} \, b(w)^2 \le 1 + \lambda^2 . $$ {#eq:sprs-risk-large}

İkincisi, $R(\theta) \le \frac1N + \theta^2$. Bunun için şunu gösteriyoruz:
$$ (S_\lambda(\theta + w) - \theta)^2 \le \max\big( S_\lambda(w)^2, \theta^2 \big) . $$ {#eq:sprs-risk-cases}
$S_\lambda(\theta + w) = 0$ ise sol taraf $\theta^2$'dir. $\theta + w > \lambda$ ise sol taraf $(w - \lambda)^2$'dir. $w \ge \lambda$ için bu $S_\lambda(w)^2$'dir; $w < \lambda$ için ise $0 < \lambda - w < \theta$'dır, dolayısıyla $\theta^2$'den küçüktür. $\theta + w < -\lambda$ durumu simetriktir. Geriye $\mathbb{E} S_\lambda(w)^2$'yi sınırlamak kalır. $\varphi$ standart normal yoğunluk olsun. $u \ge 0$ için $\varphi(\lambda + u) = e^{-\lambda^2/2} e^{-\lambda u} \varphi(u) \le \frac1N \varphi(u)$'dur, dolayısıyla şu geçerlidir:
$$ \mathbb{E} S_\lambda(w)^2 = 2 \int_0^\infty u^2 \varphi(\lambda + u) \, du \le \frac2N \int_0^\infty u^2 \varphi(u) \, du = \frac1N . $$ {#eq:sprs-risk-zero}

Birlikte $R(\theta) \le (1 + \lambda^2) \big( \frac1N + \min(\theta^2, 1) \big)$ olur: $|\theta| > 1$ için birinci sınırı, $|\theta| \le 1$ için ikincisini kullanın. $1 + \lambda^2 = 2 \log N + 1$ olduğundan $i$ üzerinden toplam, iddianın kendisidir.
:::

Örneğin $N = 1024$, $\sigma = 1$ olsun; $20$ katsayı $8$, ötekiler $0$ olsun. Ham verilerin ortalama karesel hatası $1024$'tür. Eşiklemenin hatası $1004 \cdot 0.000021 + 20 \cdot 14.8629 = 297.3$'tür ve teorem $14.863 \cdot 21 = 312.1$ verir. Kâhinin hatası $20$'dir. Demek ki hatanın neredeyse tamamı büyük katsayılardan gelir: yumuşak eşikleme bunların her birini $0$'a doğru $\lambda$ kadar kaydırır.

## Program

Uygulamada $\sigma$ bilinmez. En ince düzey katsayıların yarısını içerir ve az sayıda sıçraması olan bir sinyal için bunların neredeyse hepsi hemen hemen saf gürültüdür. Beklenen değeri $0$ ve standart sapması $\sigma$ olan bir normal değişkenin büyüklüğünün ortancası $0.6745\,\sigma$'dır. Demek ki bu düzeydeki büyüklüklerin [[median|ortancasının]] $0.6745$'e bölümü $\sigma$'nın bir tahminidir.

::: algorithm alg:sprs-denoise (Tahmin edilmiş bir düzeyle dalgacık eşikleme)
`Haar`, $2$'nin bir $n$ kuvveti için $\mathbb{R}^n$'nin Haar tabanındaki katsayıları döndürür. Önce, değiştirilmeyen, sabit vektörün katsayısı gelir; en ince düzey ikinci yarıyı doldurur.

```go file=examples/C6/sparse/sparse.go region=denoise
n := len(y)
c := Haar(y)
sigma = Median(c[n/2:]) / 0.6745
level = sigma * math.Sqrt(2*math.Log(float64(n)))
for i := 1; i < n; i++ {
    c[i] = Soft(c[i], level)
}
return InverseHaar(c), sigma, level
```
:::

::: example ex:sprs-block (Elle sekiz değer)
$y = (3, 5, 4, 8, 13, 11, 7, 5)$ olsun ve $2$ düzeyini alın. Katsayılar, sabit için $\frac{56}{\sqrt8} = 19.80$, sonra $\frac{20 - 36}{\sqrt8} = -5.66$, sonra $\frac{8 - 12}{2} = -2$ ve $\frac{24 - 12}{2} = 6$'dır. En ince düzeyde $\frac{1}{\sqrt2}(-2, -4, 2, 2) = (-1.41, -2.83, 1.41, 1.41)$'dir.

Eşikleme $-3.66$, sonra $0$ ve $4$, sonra $(0, -0.83, 0, 0)$ verir. Ters dönüşüm şudur:
$$ \hat f = (5.71, 5.71, 5.12, 6.29, 10.29, 10.29, 6.29, 6.29) . $$
$7$ ortalaması korunur, küçük farklar ise kaybolmuştur.
:::

@fig:sprs-threshold programı daha uzun bir kayıt üzerinde çalışırken gösterir.

::: figure fig:sprs-threshold {fig=c6-sprs-threshold width=0.95}
Solda: @fig:sprs-coefficients içindeki sinyal, $1024$ noktada, $\sigma = 0.5$ olan gürültüyle. Ortada: Haar katsayıları ve $\pm 1.85$ düzeyi. Sabitin katsayısı ve büyüklüğü $8$'in üstünde olan yedi başka katsayı çizilmemiştir. Sağda: sonuç; sinyal gridir.
:::

Program $\sigma$'yı $0.4966$ olarak tahmin eder. Test ettiği $1023$ katsayının $21$'ini tutar. Hatanın karesi $253.7$'den $73.5$'e düşer. @eq:sprs-oracle kâhin sınırı, gerçek $\sigma$ ile, bunun beklenen değeri için $128.4$ verir. Sonuç, sinyalin bir rampa olduğu yerde bir merdivendir.

::: check chk:sprs-denoising
1. Birincisi dışında bütün katsayılar düzeyin altındaysa yöntem ne döndürür?
2. Yumuşak eşikleme, $\lambda$'dan çok daha büyük bir katsayıyı ne kadar değiştirir?
3. @fig:sprs-threshold içindeki kayıt için $\lambda = 1.85$'tir. Kaydı $10$ ile çarparsak $\lambda$ ne olur?
4. En ince katsayıların standart sapması neden $\sigma$'nın ortancadan daha kötü bir tahmini olurdu?
:::

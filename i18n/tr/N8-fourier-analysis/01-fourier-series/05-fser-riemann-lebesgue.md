---
title: "Riemann-Lebesgue lemması"
source: content/N8-fourier-analysis/01-fourier-series/05-fser-riemann-lebesgue.md
source_hash: "80ea20a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüzlük belirli bir hızda azalma verir. Hiç pürüzsüzlük olmadığında da katsayılar $0$'a yakınsar, ama belirli bir hızla değil. Buna **Riemann-Lebesgue lemması** (Riemann-Lebesgue lemma) denir. Riemann bunu 1854'te kendi integrali için [@riemann1867], Lebesgue da kendininki için [@lebesgue1906] ispatladı.

::: theorem thm:fser-riemann-lebesgue (Riemann-Lebesgue lemması)
Her $f \in L^1(\mathbb{T})$ için şu geçerlidir:
$$ \hat f(n) \to 0 \qquad \text{şu durumda: } |n| \to \infty . $$
:::

::: proof
Önce $[-\pi, \pi]$ üzerinde $-\pi \le a < b \le \pi$ ile $f = \mathbf{1}_{[a, b]}$ olsun. $n \ne 0$ için şu geçerlidir:
$$ \hat f(n) = \frac{1}{2\pi} \int_a^b e^{-i n \theta} \, d\theta = \frac{e^{-i n a} - e^{-i n b}}{2\pi i n} , \qquad |\hat f(n)| \le \frac{1}{\pi |n|} . $$
Demek ki doğrusallık gereğince $[-\pi, \pi]$ üzerindeki her $s = \sum_i c_i \mathbf{1}_{[a_i, b_i]}$ basamak fonksiyonu için $\hat s(n) \to 0$ olur.

Şimdi $f \in L^1(\mathbb{T})$ ve $\varepsilon > 0$ olsun. $f|_{[-\pi, \pi]}$'yi dışarıda $0$ alarak $L^1(\mathbb{R})$'nin bir fonksiyonuna genişletin. @thm:lsp-dense gereğince $\mathbb{R}$ üzerinde $\int_{\mathbb{R}} |f - s| < \varepsilon$ olan bir $s$ basamak fonksiyonu vardır. Onun $[-\pi, \pi]$'ye kısıtlaması orada bir basamak fonksiyonudur ve $L^1(\mathbb{T})$'de $\lVert f - s \rVert_1 < \varepsilon / 2\pi$ olur. @eq:fser-coefficient-bound gereğince şu elde edilir:
$$ |\hat f(n)| \le |\widehat{(f - s)}(n)| + |\hat s(n)| \le \lVert f - s \rVert_1 + |\hat s(n)| < \varepsilon $$
ve bu, yeterince büyük her $|n|$ için geçerlidir.
:::

::: lean thm:fser-riemann-lebesgue
:::

N1 aynı ifadeyi, Riemann integrallenebilir bir $f$'nin $\int_a^b f(x) \sin \lambda x \, dx$ integrali için, $\lambda \to \infty$ limiti gerçek sayılar üzerinden alınarak ispatladı (@exr:ftc-riemann-lebesgue). @exr:fser-riemann-lebesgue-translation, ötelemenin sürekliliğinden ikinci bir ispat verir.

@fig:fser-riemann-lebesgue içindeki resim mekanizmayı gösteriyor. Gerçek bir $f$ için $f(\theta) \cos n\theta$'nın ortalaması, $\hat f(n)$'nin gerçek kısmıdır. $n$ büyüdükçe $f$, $\cos n\theta$'nın bir periyodu boyunca az değişir ve pozitif loblarla negatif loblar birbirini götürür.

::: figure fig:fser-riemann-lebesgue {fig=n8-fser-riemann-lebesgue width=0.95}
$n = 1$, $5$ ve $20$ için $(-\pi, \pi)$ üzerinde $e^{\theta/2} \cos n\theta$ fonksiyonu, kesikli çizilmiş $\pm e^{\theta/2}$ zarfları arasında. Ortalamalar $-0.2930$, $-0.01451$ ve $0.000915$'tir; bunlar $(-1)^n \sinh(\pi/2) / (2\pi (\frac14 + n^2))$'nin değerleridir.
:::

## Fourier katsayıları dönüşümü

@eq:fser-coefficient-bound ve lemma gereğince $f \mapsto \hat f$ dönüşümü,
$$ L^1(\mathbb{T}) \to c_0(\mathbb{Z}) , \qquad \sup_n |\hat f(n)| \le \lVert f \rVert_1 , $$
biçiminde, $\mathbb{Z}$ üzerinde iki uçta da $0$'a yakınsayan dizilerin sup normlu uzayına giden sınırlı bir doğrusal dönüşümdür. N7 bu dönüşümü gerçek biçimde, $a_k$ ve $b_k$ katsayılarıyla inceledi (@prop:omap-fourier-not-onto). Orada dönüşümün $c_0$ içine gittiğini yukarıdaki akıl yürütmeyle, birebir olduğunu ve sınırlı ters teoremiyle örten olmadığını ispatladı. Kısım 1.7, birebir olduğunun ikinci bir ispatını verir.

## Azalma için belirli bir hız yok

::: example ex:fser-slow-decay (İstediğimiz kadar yavaş azalan katsayılar)
$\varepsilon_n > 0$ ve $\varepsilon_n \to 0$ olsun. $\varepsilon_{n_k} \le 2^{-k}$ olacak biçimde $n_1 < n_2 < \dots$ seçin ve şunu alın:
$$ f(\theta) = \sum_{k = 1}^{\infty} 2^{-k} e^{i n_k \theta} . $$
M-testi, $2^{-k}$ sınırlarıyla serinin düzgün yakınsadığını gösterir, dolayısıyla $f$, $\mathbb{T}$ üzerinde süreklidir. @prop:fser-poisson-coefficients önermesindeki gibi terim terim integral almak, her $k$ için $\hat f(n_k) = 2^{-k} \ge \varepsilon_{n_k}$ verir. Demek ki sonsuz sayıda $n$ için $|\hat f(n)| \ge \varepsilon_n$ olur: $0$'a yakınsayan hiçbir dizi, bütün sürekli fonksiyonların katsayılarını sınırlamaz.
:::

::: check chk:fser-riemann-lebesgue
1. $\mathbf{1}_{[0, \pi/2]}$'nin katsayılarını bulun ve $0$'a yakınsadıklarını kontrol edin.
2. $|\theta|^{-1/2}$, $L^1(\mathbb{T})$ içinde midir? Lemma onun katsayıları hakkında ne söyler?
3. Her $n$ için $\hat f(n) = 1$ olan bir $f \in L^1(\mathbb{T})$ var mıdır?
:::

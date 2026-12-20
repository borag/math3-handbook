---
title: Özet
source: content/N6-measure/04-measurable-functions/summary.md
source_hash: "0186ebe1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ölçülebilir dönüşüm, ölçülebilir kümelerin ters görüntülerini ölçülebilir kümeler yapar (@def:mfn-measurable). Gerçek değerli bir fonksiyon için $\{f > t\}$ kümelerini test etmek yeterlidir (@prop:mfn-test-sets). Sürekli ve monoton fonksiyonlar Borel ölçülebilirdir (@prop:mfn-continuous-borel) ve ölçülebilir dönüşümlerin bileşkesi ölçülebilirdir (@prop:mfn-composition).
- Genişletilmiş gerçek sayı doğrusu $\overline{\mathbb{R}}$ üzerinde (@def:mfn-extended-reals), ölçülebilir fonksiyonların toplamı, çarpımı, maksimumu ve bölümü ölçülebilirdir (@thm:mfn-operations). Bir dizinin supremumu, infimumu, lim sup'ı, lim inf'i ve noktasal limiti de ölçülebilirdir (@thm:mfn-limits).
- Basit bir fonksiyonun, farklı değerler ve ayrık kümelerle yazılan $\sum a_i \mathbf{1}_{A_i}$ biçiminde bir standart biçimi vardır (@def:mfn-simple). Ölçülebilir her $f \ge 0$, $\varphi_n = s_n \circ f$ basamak fonksiyonlarının artan limitidir. $f$'nin sınırlı olduğu yerde bu yakınsaklık düzgündür (@thm:mfn-simple-approx, @alg:mfn-staircase).
- Tam bir ölçü için, sıfır ölçülü bir küme üzerinde yapılan bir değişiklik ve hemen her yerde alınan bir limit, bir fonksiyonun ölçülebilirliğini korur (@prop:mfn-ae-change). Lebesgue ölçülebilir her fonksiyon, hemen her yerde bir Borel ölçülebilir fonksiyona eşittir (@prop:mfn-borel-version).
- Sonlu ölçülü bir uzayda, hemen her yerde yakınsama hemen hemen düzgün yakınsamadır (@thm:mfn-egorov, @alg:mfn-egorov). Kayan tümsek örneği, ölçünün sonlu olmasının gerektiğini gösterir.
- $\mathbb{R}$ üzerinde Lebesgue ölçülebilir bir fonksiyon, tümleyeninin ölçüsü küçük olan kapalı bir küme üzerinde süreklidir ve orada $\mathbb{R}$ üzerinde sürekli bir fonksiyonla çakışır (@thm:mfn-lusin).
- Ölçülebilir bir $T$ dönüşümü, bir $\mu$ ölçüsünü $T_*\mu(B) = \mu(T^{-1}(B))$ görüntü ölçüsüne taşır (@def:mfn-image, @prop:mfn-image-measure). Kare dönüşümü, $[0, 1]$ üzerindeki Lebesgue ölçüsünü yoğunluğu $\frac{1}{2\sqrt y}$ olan bir ölçüye taşır. Kantil dönüşümü ise onu $\mathbb{R}$ üzerindeki herhangi bir dağılıma taşır. $\lambda_f(t) = \mu\{|f| > t\}$ dağılım fonksiyonu azalandır ve sağdan süreklidir (@prop:mfn-distribution-function).
- Rastgele değişken ölçülebilir bir fonksiyondur ve dağılımı onun görüntü ölçüsüdür (@sec:mfn-link-p1).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{\mathbb{R}}$ | genişletilmiş gerçek sayı doğrusu $[-\infty, \infty]$ | @sec:mfn-operations |
| $T_*\mu$ | $\mu$ ölçüsünün ölçülebilir bir $T$ dönüşümü altındaki görüntü ölçüsü | @sec:mfn-image |

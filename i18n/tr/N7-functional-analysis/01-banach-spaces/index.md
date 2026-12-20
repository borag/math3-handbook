---
title: "Normlu uzaylar ve Banach uzayları"
source: content/N7-functional-analysis/01-banach-spaces/index.md
source_hash: "11ca0f04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ aralığında $f(x) = x^2$ ve $g(x) = x$ fonksiyonları birbirinden ne kadar uzaktır? En büyük fark $x = \frac12$ noktasında $\frac14$'tir. Grafikler arasındaki alan $\int_0^1 (x - x^2) \, dx = \frac16$'dir. Karesel ortalama fark $\big( \int_0^1 (x - x^2)^2 \, dx \big)^{1/2} = \sqrt{1/30} \approx 0.183$'tür. Bu sayıların her biri $f - g$ için bir norm değeridir ve her norm farklı bir fonksiyon uzayı verir. @fig:bsp-opening içindeki resim ilk normu gösteriyor: $f$, $g$ etrafındaki yarı genişliği $\frac14$ olan bandın içinde kalır ve bandın kenarına $x = \frac12$ noktasında değer.

::: figure fig:bsp-opening {fig=n7-bsp-opening width=0.7}
$[0, 1]$ aralığında $g(x) = x$ doğrusu ve $f(x) = x^2$ parabolü, $g$ etrafında yarı genişliği $\varepsilon = \frac14$ olan bantla birlikte. Parabol bandın içinde kalır ve $x = \frac12$ noktasındaki düşey doğru parçası en büyük farkı gösterir: $\lVert f - g \rVert_\infty = \frac14$.
:::

Bu bölümde kitabın geri kalanında kullanılan normlu uzayları bir araya getiriyoruz ve bunlardan hangilerinin tam olduğunu soruyoruz. Sonra N3'ün vermediği dört araç ekliyoruz: bölüm uzayları, birim yuvarın biçimi, tabanlar ve izomorfizmalar. Sonlu boyutta bu dördü basittir. Sonsuz boyutta her biri ya bir teorem gerektirir ya da bir karşı örneği vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\ell^p$, $c_0$, $C[0, 1]$ ve $L^p$ uzaylarında norm hesaplamak ve bu uzayları kapsama ilişkisiyle karşılaştırmak;
- $\ell^p$ uzayının tam olduğunu ispatlamak ve bir normlu uzayın tamlamasını kurmak;
- bir bölüm normunu hesaplamak ve eş boyutu sonlu olan kapalı bir alt uzay üzerine sınırlı bir izdüşüm bulmak;
- bir uzayın kesin dışbükey ya da düzgün dışbükey olup olmadığına karar vermek ve kapalı dışbükey bir kümenin en yakın noktasını bulmak;
- bir uzayın ayrılabilir olup olmadığına karar vermek ve sürekli bir fonksiyonu Faber-Schauder tabanında açmak;
- iki normlu uzay arasında bir izomorfizma kurmak ve bir birim yuvarın uç noktalarını kullanarak iki uzayın izometrik olmadığını göstermek.

## Ön koşullar

N3'ten normlu uzayları ve Banach uzaylarını (@def:nsp-normed-space, @def:nsp-banach-space), mutlak yakınsak serilerle yapılan testi (@thm:nsp-absolute-series) ve sınırlı doğrusal dönüşümleri (@thm:nsp-bounded-continuous) bilmeniz gerekir. Sonlu boyuta ilişkin sonuçları (@cor:nsp-finite-dim, @thm:nsp-riesz-lemma), ayrılabilir uzayları (@def:mtop-separable) ve bir metrik uzayın tamlamasını (@thm:cmpl-completion-exists) de bilmeniz gerekir. N6'dan Hölder ve Minkowski eşitsizlikleriyle birlikte $L^p$ uzaylarını ve Riesz-Fischer teoremini (@thm:lsp-riesz-fischer) bilmeniz gerekir. A2'den $V/W$ bölüm uzayını (@def:quo-quotient-space) bilmeniz gerekir.

Bu bölümdeki bütün uzayların skalerleri, N3 ve N6'daki gibi gerçeldir. Tanımların ve teoremlerin çoğu küçük değişikliklerle karmaşık skalerler için de geçerlidir.

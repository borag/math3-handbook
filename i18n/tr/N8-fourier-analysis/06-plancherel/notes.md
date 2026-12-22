---
title: "Notlar"
source: content/N8-fourier-analysis/06-plancherel/notes.md
source_hash: "0a234a2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Plancherel teoremini 1910'da ispatladı [@plancherel1910]. Karesi integrallenebilir bir fonksiyonun dönüşümünü bir integralin türevi olarak, @exr:plch-plancherel-1910 alıştırmasındaki biçimde tanımladı ve kesilmiş integrallerin ortalamada yakınsadığını ispatladı. Wiener, 1933 tarihli kitabında $L^2(\mathbb{R})$ üzerindeki dönüşümü, @exr:plch-wiener alıştırmasındaki gibi, Hermite fonksiyonlarından kurdu [@wiener1933]. Titchmarsh'ın 1937 tarihli kitabı, doğru üzerindeki Fourier integralleri teorisini, $L^p$ üzerindeki dönüşüm ve Hilbert dönüşümüyle birlikte bir araya getirir [@titchmarsh1937].

$\frac{1}{\pi x}$ çekirdeği ve çember üzerindeki biçimi Hilbert'in integral denklemler üzerine çalışmalarında görülür ve dönüşüm onun adını taşır. M. Riesz 1928'de, eşlenik fonksiyonun $1 < p < \infty$ için $L^p$ üzerinde sınırlı olduğunu ispatladı [@riesz1928]. W. H. Young, Fourier katsayılarını ve çift sayı olan $p'$'leri, toplanabilirlik üzerine bir sonuç biçiminde ele aldı [@young1912]. Hausdorff, Kısım 6.7'nin eşitsizliğini Fourier katsayıları ve bütün $p'$'ler için ispatladı [@hausdorff1923].

## Buradan nereye

Bölüm 7, Gauss fonksiyonunun dönüşümünü teta fonksiyonlarına uygular. Bölüm 8, dönüşümü, $p > 2$ için $L^p$'yi de içeren ılımlı distribüsyonlara genişletir ve $\frac1x$'in esas değerinin dönüşümünü hesaplar; bu, Hilbert dönüşümünün çarpanını verir. Bölüm 10, Plancherel teoremini yerel kompakt değişmeli gruplar üzerinde ispatlar, Bölüm 11 ise belirsizlik ilkesini ve benzerlerini ispatlar. N13 cildi, Hausdorff-Young eşitsizliğini interpolasyonla, Riesz teoremini de Calderón ve Zygmund'un tekil integralleriyle ispatlar.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 5], Plancherel teoremini $\mathcal{S}(\mathbb{R})$ üzerinde ispatlar, aynı kitabın 6. bölümü ise $\mathbb{R}^d$'yi ele alır. [@folland1999, Bölüm 8] onu yine yoğunlukla ispatlar ve $1 < p < 2$ için $L^p$ üzerindeki dönüşümü $L^1 + L^2$ yoluyla tanımlar. [@katznelson2004, Bölüm VI] doğru üzerindeki dönüşümü ele alır, III. bölümü ise eşlenik fonksiyon için Riesz teoremini ispatlar.

Mathlib'de $L^2$ üzerindeki dönüşüm, doğrusal izometrik denklik olan `MeasureTheory.Lp.fourierTransformₗᵢ`'dir; `MeasureTheory.Lp.norm_fourier_eq` ve `MeasureTheory.Lp.inner_fourier_eq`, @thm:plch-plancherel teoreminin 1. maddesini verir [@mathlib2026]. Schwartz fonksiyonları üzerinde `SchwartzMap.integral_norm_sq_fourier`, @thm:plch-schwartz teoremidir; `SchwartzMap.toLp_fourier_eq` ise iki dönüşümün çakıştığını söyler. Hermite polinomları, $e^{-x^2/2}$ ölçeğinde `Polynomial.hermite`'tir; Rodrigues formülü `Polynomial.deriv_gaussian_eq_hermite_mul_gaussian`'dır. Mathlib'de ne Hermite fonksiyonları ne Hilbert dönüşümü ne de Hausdorff-Young eşitsizliği vardır.

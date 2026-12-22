---
title: "Notlar"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/notes.md
source_hash: "96961723"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

D'Alembert, telin çözümünü iki dalga olarak 1747'de buldu [@dalembert1747]. Fourier'nin kitabı ısı denklemini bir halka üzerinde serilerle, doğru üzerinde ise integrallerle çözdü [@fourier1822]. @exr:fpde-fourier-line onun formüllerinden biridir. Poisson aynı integraller ve toplama formülü üzerine çalıştı [@poisson1823]. Kirchhoff formülünü, keskin cephenin Huygens ilkesi olduğu bir ışık teorisinde ispatladı [@kirchhoff1883]. Poisson, uzaydaki problemi verilmiş başlangıç değerleri için çok daha önce çözmüştü.

Tychonoff 1935'te, $C e^{a x^2}$ sınırı altında tekliği ispatladı ve tekliğin olmadığı bir örnek verdi [@tychonoff1935b]. Schrödinger zamanı içeren denklemi 1926 tarihli çalışmasının dördüncü bölümünde yazdı [@schrodinger1926].

## Buradan nereye

Bu, cildin son bölümüdür. Diferansiyel denklemler için sırada N9 vardır. Burada yalnızca ifade ettiklerimizi ispatlar: Tychonoff örneğini, Kirchhoff formülünü ve her boyutta sonlu hızı. $\mathbb{R}^n$ üzerindeki dönüşümün doğrudan uygulanmadığı, sınırı olan bölgeleri de ele alır. N11 katsayıları değişken olan eliptik denklemleri inceler. N12, $\Delta$ ve $i\Delta$'yı sınırsız operatörler olarak ele alır. N13, $p \ne 2$ için hangi çarpanların $L^p$ üzerinde etki ettiğini sorar. N23 Bessel fonksiyonları gibi özel fonksiyonları ele alır, N24 ise @ex:fpde-integral-equation örneğindeki gibi integral denklemleri inceler. Bölüm 7'nin teta fonksiyonu ve sonlu gruplar üzerindeki dönüşüm T3'te sayı teorisine götürür, C6 ise aynı çarpanları sinyallerin filtreleri olarak kullanır.

## Başka kitaplar

[@evans2010, Bölüm 2] ısı ve dalga denklemlerini çekirdekleriyle, Kısım 4.3 ise dönüşümle ele alır. [@folland1999, Bölüm 8] dönüşümü aynı denklemlere uygular. [@steinshakarchi2003a, Bölüm 5 ve 6] bunu, üç boyuttaki dalgalarla birlikte, ılımlı azalan fonksiyonlar için yapar. [@hormander1983] ılımlı distribüsyonların dönüşümünü ve diferansiyel denklemler için kullanımını ele alır.

Mathlib'de @def:fpde-multiplier tanımının operatörleri `SchwartzMap.fourierMultiplierCLM` ve `TemperedDistribution.fourierMultiplierCLM` olarak vardır [@mathlib2026]. @prop:fpde-laplacian-multiplier önermesinin birinci maddesi `TemperedDistribution.laplacian_eq_fourierMultiplierCLM`'dir. `TemperedDistribution.MemSobolev` yüklemi ve `TemperedDistribution.besselPotential` operatörü @thm:fpde-elliptic teoreminin uzaylarını verir. Orada ısı, dalga ya da Schrödinger denklemi üzerine bir teorem bulmadık.

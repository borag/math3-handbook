---
title: "Notlar"
source: content/N13-harmonic-analysis/01-maximal-function/notes.md
source_hash: "5065b806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hardy ve Littlewood, doğru üzerinde maksimal fonksiyonu 1930'da, bir noktada biten aralıklar üzerindeki ortalamalarla tanıttılar. Onu, fonksiyonu azalan sırada yeniden düzenleyerek sınırladılar ve analitik fonksiyonların sınır değerlerine uyguladılar [@hardylittlewood1930]. 1932'de F. Riesz, bugün doğan güneş lemması denen lemmayla kısa bir ispat buldu [@rieszf1932]. Wiener 1939'da, ergodik teorem üzerine bir makalede, bir örtme lemmasıyla $\mathbb{R}^n$'deki yuvarlara geçti [@wiener1939].

Jessen, Marcinkiewicz ve Zygmund 1935'te dikdörtgenleri ele aldılar ve $n - 1$ logaritmalı sınıfı buldular [@jessen1935]. Besicovitch örtü teoremini 1945'te ispatladı ve onu bir ölçünün başka bir ölçüye göre türevini almak için kullandı [@besicovitch1945]. @thm:hmx-llogl teoreminin karşıt yarısı, Stein'ın 1969'dan bir notudur [@stein1969]. Ağırlıklı sınır, Fefferman ve Stein'ın 1971 tarihli makalesindedir; orada fonksiyon dizileri için bir sınıra giden bir adımdır [@feffermanstein1971]. 2003'te Melas, doğru üzerinde merkezli maksimal fonksiyonun zayıf sınırındaki en iyi sabiti buldu [@melas2003].

## Buradan nereye

Bölüm 2 zayıf sınırları güçlü sınırlara çevirir ve Bölüm 4 tekil integralleri durma küpleriyle sınırlar. Bölüm 7, John ve Nirenberg eşitsizliğini ispatlamak için durmayı her küpün içinde yineler. Bölüm 9 ağırlıkları, Bölüm 10 küreler üzerindeki ortalamaları, Bölüm 12 ise bütün yönlerdeki dikdörtgenleri ele alır.

## Başka kitaplar

N6'nın Bölüm 10'unda, Vitali lemmasıyla ilk teori vardır. [@stein1970, Bölüm I] klasik anlatımdır; $u(x, t)$ fonksiyonu kitabın Bölüm III'ündedir. [@duoandikoetxea2001, Bölüm 2] evrişimlerden başlar ve dyadik maksimal fonksiyonu ve @prop:hmx-compare önermesindeki karşılaştırmayı ele alır. [@grafakos2014, Bölüm 1] zayıf $L^p$'yi içerir ve kitabın Bölüm 2'sinde maksimal fonksiyonlar üzerine birçok alıştırma vardır. [@stein1993, Bölüm I ve II] yuvarların yerine genel küme ailelerini koyar ve Fefferman ve Stein eşitsizliğini içerir. [@mattila1995] Besicovitch teoremini ve Radon ölçülerinin türevini ispatlar.

Mathlib'de örtü teoremi, uzaya bağlı bir sabitle, `Besicovitch.exist_disjoint_covering_families` olarak, @cor:hmx-differentiation sonucunun 2. maddesi ise `Besicovitch.ae_tendsto_rnDeriv` olarak vardır. @eq:hmx-layer-cake katmanlı pasta formülü `MeasureTheory.lintegral_rpow_eq_lintegral_meas_lt_mul`'dür [@mathlib2026]. Maksimal fonksiyon, zayıf $L^p$ ve $\mathbb{R}^n$'deki dyadik küpler yazım sırasında kütüphanede yoktur.

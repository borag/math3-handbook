---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/notes.md
source_hash: "dc5b9f31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler gama fonksiyonunu 1729 ve 1730'da buldu. Onu Christian Goldbach'a yazdığı mektuplarda, önce bir sonsuz çarpım, sonra bir integral olarak anlattı. Philip Davis bu hikâyeyi anlatır [@davis1959].

Carl Friedrich Gauss, hipergeometrik seri üzerine incelemesinde @eq:gz-gauss limit formülünü tanım olarak aldı [@gauss1813b]. Çarpma formülü ve digama fonksiyonunun rasyonel noktalardaki değerleri aynı eserdedir. @cor:gmfn-gauss-bounds sonucundaki sınırlar @thm:gmfn-bohr-mollerup teoreminin ispatından gelir.

Joseph Ludwig Raabe, $\ln \Gamma$'nın uzunluğu 1 olan bir aralık üzerindeki integralini [@raabe1843], Ernst Eduard Kummer ise @exr:gmfn-kummer alıştırmasındaki Fourier serisini buldu [@kummer1847b]. Hermann Hankel, @sec:gmfn-hankel kısmındaki, bugün onun adını taşıyan konturu ortaya koydu [@olver2026, Kısım 5.9(i)].

Otto Hölder 1886'da $\Gamma$'nın, katsayıları rasyonel fonksiyonlar olan hiçbir cebirsel diferansiyel denklemi sağlamadığını ispatladı [@holder1886]. Demek ki $\Gamma$, üstel fonksiyonun veya Bessel fonksiyonlarının denklemleri gibi bir denklemin çözümü değildir. Onu belirleyen başka özelliklerin aranmasının bir nedeni budur. Harald Bohr ve Johannes Mollerup teoremlerini 1922'de Danca bir analiz ders kitabında yayımladı. Emil Artin onu kısa bir kitabın merkezine koydu [@artin1931]. Helmut Wielandt teoremini 1939'da buldu. Teorem az bilinen bir sonuç olarak kaldı ve Reinhold Remmert onun hakkında, çeşitli kullanımlarını da içeren bir makale yazdı [@remmert1996].

## Buradan nereye

Bölüm 2, $\Gamma$'nın bütün yarıklı düzlemdeki büyüklüğünü bulur. Hata için sınırlarla birlikte Stirling formülünü verir ve @sec:gmfn-computing kısmındaki yamuk kuralının neden bu kadar doğru sonuç verdiğini açıklar. Bölüm 7, Pochhammer sembolünü hipergeometrik seri için kullanır; bu serinin 1'deki değeri dört gama fonksiyonunun bir oranıdır. Hankel konturu, Bölüm 9'da Bessel fonksiyonları için ve Bölüm 10'da ters Laplace dönüşümü için geri gelir. Bölüm 11'de $\Gamma$, $e^{-x}$'in Mellin dönüşümüdür ve kutupları $e^{-x}$'in kuvvet serisini verir.

## Başka kitaplar

[@andrewsaskeyroy1999, Bölüm 1] bu bölümün teoremlerinin neredeyse hepsini ve çok daha fazla integral içerir. Bundan sonra okunacak en iyi kitap odur. [@artin1931] gerçek eksendeki temel olguları birkaç sayfada dışbükeylikten ispatlar. [@olver2026, Bölüm 5, 7 ve 8] formüller için başvuru kaynağıdır ve grafikler, tablolar ve program listeleri içerir. [@schmelzertrefethen2007] $1/\Gamma$ için konturları ve rasyonel yaklaşımları karşılaştırır.

Mathlib'de [@mathlib2026] fonksiyonlar `Real.Gamma`, `Complex.Gamma` ve `Complex.betaIntegral`'dir. $\ln \Gamma$'nın dışbükeyliği `Real.convexOn_log_Gamma`, Bohr ve Mollerup teoremi `Real.eq_Gamma_of_log_convex`'tir. Digama fonksiyonu `Complex.digamma`'dır; kuralı `Complex.digamma_apply_add_one`, yansıma formülü `Complex.digamma_one_sub` ve değeri `Complex.digamma_one_half` olarak vardır. @cor:gmfn-p-balls sonucundaki hacimler $p \ge 1$ için `MeasureTheory.volume_sum_rpow_le`'dir. Alt tam olmayan fonksiyon `Complex.partialGamma`'dır. Mathlib'de Wielandt teoremi, ikiden çok çarpan için çarpma formülü, $\psi(\frac pq)$ üzerine Gauss teoremi, Dirichlet integrali ve $1/\Gamma$ için kontur integrali yoktur.

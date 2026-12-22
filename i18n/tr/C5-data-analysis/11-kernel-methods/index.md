---
title: "Çekirdek yöntemleri"
source: content/C5-data-analysis/11-kernel-methods/index.md
source_hash: "ceaa49c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:krn-opening içindeki resim iki simüle edilmiş halkayı, okuduysanız Bölüm 7'nin halkalarını gösterir: 1 yarıçaplı bir çember üzerinde 150 nokta ve 3 yarıçaplı bir çember üzerinde 150 nokta. Bu kez her noktanın bir etiketi vardır: iç ya da dış. Düzlemdeki hiçbir doğru iki etiketi ayırmaz. Başlangıç noktasına uzaklığın karesini üçüncü bir koordinat olarak ekleyin; o zaman bir düzlem onları ayırır.

::: figure fig:krn-opening {fig=c5-krn-opening width=0.95}
Etiketleriyle simüle edilmiş halkalar (tohum 20261223). (a) Düzlemde iç halka dolu noktalarla, dış halka içi boş noktalarla. Hiçbir doğru onları ayırmaz, ama 2 yarıçaplı kesikli çember ayırır. (b) $(x_1, x_2) \mapsto (x_1, x_2, x_1^2 + x_2^2)$ dönüşümü noktaları, yüksekliği 1/3 ile ölçeklenerek çizilmiş bir paraboloidin üzerine kaldırır. İç halka 1.75 yüksekliğinin altında, dış halka 7.31 yüksekliğinin üstündedir, dolayısıyla 4 yüksekliğindeki düzlem onları ayırır. Düzlem paraboloidi 2 yarıçaplı çemberde keser.
:::

Yeni koordinatlar üzerinde doğrusal bir yöntem, eski koordinatlar üzerinde doğrusal olmayan bir yöntemdir. Yöntem veriyi yalnızca iç çarpımlar aracılığıyla kullanıyorsa her iç çarpımın yerine bir $k(x, y)$ çekirdeği koyabilir ve sonsuz sayıda olabilen yeni koordinatları hiç kurmayabiliriz.

Teori, pozitif tanımlı çekirdekleri, uydurulan fonksiyonların içinde yaşadığı yeniden üreten çekirdekli Hilbert uzaylarını ve bir uyumu $n$ sayıya indirgeyen temsilci teoremini verir. Bunlarla yakıt ekonomisini beygir gücüne göre modeller, halkaları ve Bölüm 5'in tümörlerini sınıflandırır ve halkaları, etiketleri olmadan, çekirdek temel bileşenleriyle buluruz. Son kısım, kesin çekirdeğin yerine büyük veriye ölçeklenen rastgele öznitelikleri koyar.

Programlar `examples/C5/kernel/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun pozitif tanımlı bir çekirdek olup olmadığına karar vermek ve Gauss çekirdeğinin böyle olduğunu ispatlamak;
- bir çekirdeğin yeniden üreten çekirdekli Hilbert uzayını kurmak ve bir fonksiyonu normuyla sınırlamak;
- temsilci teoremini ispatlamak ve çekirdek ridge regresyonunu kapalı biçimde çözmek;
- çekirdekli destek vektör makinesini ve dualini C4'ten türetmek ve duali ardışık minimal optimizasyonla çözmek;
- çekirdek temel bileşenlerini merkezlenmiş Gram matrisinden hesaplamak;
- Gauss çekirdeğine rastgele Fourier öznitelikleriyle yaklaşmak ve hatayı Hoeffding eşitsizliğiyle sınırlamak.

## Ön koşullar

A1'den [[inner-product-space|iç çarpım uzayı]] (@def:inner-product-space), Cauchy-Schwarz eşitsizliği (@thm:orth-cauchy-schwarz), Pisagor teoremi (@prop:orth-pythagoras), [[orthogonal-projection|ortogonal izdüşümler]] (@def:orthogonal-projection, @prop:orth-projection-formula, @thm:best-approximation), [[positive-semidefinite|pozitif yarı tanımlı]] matrisler (@def:positive-semidefinite) ve spektral teorem (@thm:spectral-real) gerekir. N3'ten bir metrik uzayın [[completion|tamlaması]] (@def:cmpl-completion, @thm:cmpl-completion-exists) gerekir. C4'ten, yumuşak marjini ve dualiyle birlikte [[support-vector-machine|destek vektör makinesi]] (@eq:ldual-soft-margin, @prop:ldual-svm-dual), [[strong-duality|güçlü dualite]] (@thm:ldual-strong-duality), dışbükey programlar için KKT teoremi (@thm:kkt-convex-slater) ve @alg:ldual-svm-coordinate çiftler yöntemi gerekir. P1'den Hoeffding eşitsizliği (@thm:hoeffding) gerekir. Bu ciltten Bölüm 1'in Gram matrisi (@def:dmx-gram), Bölüm 2'nin regresyon spline'ları (@def:linm-regression-spline) ve Bölüm 3'ün temel bileşenleri (@alg:eym-pca, @prop:eym-gram-trick) gerekir.

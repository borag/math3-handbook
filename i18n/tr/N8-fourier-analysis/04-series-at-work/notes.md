---
title: "Notlar"
source: content/N8-fourier-analysis/04-series-at-work/notes.md
source_hash: "185a7e8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fourier'nin 1822 tarihli kitabı ısı denklemini trigonometrik serilerle çözer ve halka, kitabın ilk örneklerinden biridir [@fourier1822].

Hurwitz 1902'de Fourier serileriyle iki ispat verdi: biri dışbükey eğriler için destek fonksiyonuyla, öbürü ise Kısım 4.3'teki ispat olup uzunluğu sonlu olan bütün kapalı eğriler içindir [@hurwitz1902]. Makalesi Kısım 4.2'deki eşitsizliği de içerir. Eşitsizlik Wirtinger'in adını taşır; onun ispatını Blaschke, çember ve küre üzerine 1916 tarihli kitabında yayımladı [@blaschke1916].

Bohl, Sierpiński ve Weyl, irrasyonel bir sayının katlarının $1$ modülünde düzgün dağılımlı olduğunu 1909 ve 1910'da birbirinden bağımsız olarak ispatladı [@bohl1909; @sierpinski1910; @weyl1910]. Weyl'in 1916 tarihli makalesi $1$ modülünde düzgün dağılımı genel olarak tanımladı, ölçütü üstel toplamlarla ispatladı ve polinomları @exr:fwrk-weyl-differencing alıştırmasındaki fark alma yöntemiyle inceledi [@weyl1916]. Van der Corput'un 1931 tarihli fark teoremi, derecesi $d$ olan polinomlardan derecesi $d + 1$ olanlara geçiş adımını genel bir ilke hâline getirdi [@kuipers1974, Bölüm 1].

Newcomb 1881'de, logaritma tablolarının ilk sayfalarının son sayfalarından daha çok yıprandığını fark etti ve $\log_{10}(1 + \frac1d)$ yasasını ifade etti [@newcomb1881]. Benford onu 1938'de yeniden buldu.

Weierstrass fonksiyonunu 1872'de Berlin Akademisi'ne sundu ve du Bois-Reymond onu 1875'te yayımladı [@duboisreymond1875]. Kısım 4.7'deki gecikmeli ortalamalar, onları trigonometrik polinomlarla en iyi yaklaşım teorisinde kullanan de la Vallée Poussin'in adını taşır.

## Buradan nereye

Bölüm 7, Poisson toplama formülünü ve ondan $\sum_n e^{-n^2 t} e^{in\theta} = \sqrt{\pi/t} \sum_k e^{-(\theta - 2\pi k)^2/4t}$ özdeşliğini ispatlar; bu özdeşlik $H_t > 0$ olduğunu gösterir. Bölüm 12, ısı denklemini çekirdeğin Gauss fonksiyonu olduğu $\mathbb{R}^n$ üzerinde çözer ve N9 onu genel bölgelerde inceler.

Kısım 4.8'deki sapma, yarı Monte Carlo yöntemlerinde sayısal integrasyon için kullanılan nokta kümelerinin niteliğini ölçer.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 4], aynı dört uygulamayı bu bölümün düzeyinde inceler. [@korner1988, Kesim I], Weyl'in eşit dağılım teoremini kısa bir bölümde tarihçesiyle birlikte ispatlar. [@kuipers1974, Bölüm 1 ve 2], van der Corput teoremi, sapma ve Erdős ve Turán eşitsizliğiyle birlikte, $1$ modülünde düzgün dağılım üzerine başvuru kaynağıdır.

Mathlib'de bir türevin bir aralık üzerindeki katsayısı, @exr:fwrk-lean alıştırmasında kullanılan `fourierCoeffOn_of_hasDerivAt`, `AddCircle T` üzerinde Parseval özdeşliği ise `tsum_sq_fourierCoeff` olarak bulunur [@mathlib2026]. Çemberin $a$ kadar dönmesi, ancak ve ancak $a$'nın mertebesi sonsuz ise ergodiktir: `AddCircle.ergodic_add_left`. Çember üzerinde ısı çekirdeği, $z = \theta/2\pi$ ve $\tau = it/\pi$'deki `jacobiTheta₂` Jacobi teta fonksiyonudur. Poisson toplama formülünün Gauss durumu `Real.tsum_exp_neg_mul_int_sq`'dir. Mathlib'de ne Weyl ölçütü ne Wirtinger eşitsizliği ne de izoperimetrik eşitsizlik vardır.

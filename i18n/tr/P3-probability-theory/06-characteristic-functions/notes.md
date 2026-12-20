---
title: Notlar
source: content/P3-probability-theory/06-characteristic-functions/notes.md
source_hash: "18de820e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pierre-Simon Laplace, 1812 tarihli analitik olasılık teorisinde, çok sayıda hatanın toplamının dağılımını normal dağılımla yaklaşık olarak göstermek için $e^{itX}$ ifadesinin beklenen değerini kullandı [@laplace1812]. Aleksandr Lyapunov, 1901'de $2 + \delta$ mertebesinden momenti olan bağımsız terimler için merkezî limit teoremini karakteristik fonksiyonlarla ispatladı [@lyapunov1901]. Onun ispatı, genel dağılımlar için ilk tam ispattı.

Paul Lévy, 1925 tarihli kitabında karakteristik fonksiyonları genel bir araç hâline getirdi [@levy1925]. Bu kitap @thm:chf-inversion içindeki ters çevirme formülünü ve süreklilik teoreminin ilk biçimini içerir. Salomon Bochner, 1932'de karakteristik fonksiyonların tam olarak sürekli pozitif tanımlı fonksiyonlar olduğunu gösterdi [@bochner1932]. Harald Cramér ile Herman Wold, 1936'da $\mathbb{R}^d$ üzerindeki dağılımları doğru üzerindeki dağılımlara indirgedi [@cramerwold1936]. George Pólya, basit yeter koşulunu, yani @exr:chf-polya-general içindeki koşulu, 1949'da verdi [@polya1949].

## Buradan nereye

Bölüm 7, farklı dağılımlı bağımsız terimler için Lindeberg merkezî limit teoremini @cor:chf-second-order içindeki sınırla ispatlar ve Gauss vektörlerini $e^{i \langle t, m \rangle - \langle t, C t \rangle / 2}$ karakteristik fonksiyonları üzerinden inceler. Ayrıca, karakteristik fonksiyonlar için bir düzleştirme eşitsizliği gerektiren Berry-Esseen sınırını ispatlar. N8 cildindeki Fourier dönüşümü, $t$'nin işaretine ve $2\pi$ çarpanına kadar, bir yoğunluğun karakteristik fonksiyonudur ve @prop:chf-density onun ters çevirme teoremidir. N5 cildi, bu bölümün yalnızca sanal eksen üzerinde ihtiyaç duyduğu karmaşık değişkenli üstel fonksiyonu işler.

## Başka kitaplar

Rick Durrett (2019), ters çevirme formülünü, süreklilik teoremini ve Pólya ölçütünü birçok alıştırmayla verir [@durrett2019, Kısım 3.3]. Patrick Billingsley (1995), aynı sonuçları aynı kuyruk sınırıyla ispatlar [@billingsley1995, Kısım 26]. William Feller'in ikinci cildi Bochner teoremini ispatlar ve kararlı ile sonsuz bölünebilir dağılımları işler [@feller1971].

## Lean

Mathlib'de `MeasureTheory.charFun μ t`, gerçek bir iç çarpım uzayı üzerindeki bir $\mu$ ölçüsü için $\int e^{i \langle x, t \rangle} \, d\mu(x)$ integralidir ve `charFun_apply_real` bunu $\mathbb{R}$ üzerinde yazar. Temel olgular `charFun_zero`, `charFun_neg` ve `norm_charFun_le_one` ifadeleridir ve @exr:chf-lean bunları kullanır. Teklik, yani @thm:chf-uniqueness, `Measure.ext_of_charFun` ifadesidir. Toplamlar `IndepFun.charFun_map_add_eq_mul` ve `charFun_conv` ile verilir, normal dağılım ise `charFun_gaussianReal` ile verilir.

Lévy süreklilik teoremi, `LevyConvergence.lean` dosyasındaki `MeasureTheory.ProbabilityMeasure.tendsto_iff_tendsto_charFun` ifadesidir ve onun sıkılık adımı `isTightMeasureSet_of_tendsto_charFun` ifadesidir. Merkezî limit teoremi `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub` ifadesidir ve Cramér-Wold yöntemi `CramerWold.lean` dosyasındaki `tendstoInDistribution_iff_tendstoInDistribution_inner` ifadesidir. Bochner teoremi ve Pólya ölçütü Mathlib'de bulunamadı.

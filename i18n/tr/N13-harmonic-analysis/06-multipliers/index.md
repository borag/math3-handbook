---
title: "Fourier çarpanları ve Mikhlin teoremi"
source: content/N13-harmonic-analysis/06-multipliers/index.md
source_hash: "6e9fea3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$'nin Fourier dönüşümünü sınırlı bir $m$ fonksiyonuyla çarpın ve geri dönüştürün. $f$, $L^2$'de olduğunda sonuç olan $T_m f$ de $L^2$'de bir fonksiyondur ve $\lVert T_m f \rVert_2 \le \sup |m| \, \lVert f \rVert_2$'dir. $p = 2$ için yalnızca $m$'nin büyüklüğü önemlidir. @fig:hml-opening modülü en çok $1$ olan üç $m$ fonksiyonunu gösteriyor: $\xi$'nin işareti, $e^{i\xi^2}$ dalgası ve bir diskin gösterge fonksiyonu.

::: figure fig:hml-opening {fig=n13-hml-opening width=0.95}
Modülü en çok $1$ olan üç sembol. Solda: doğru üzerinde $\operatorname{sgn} \xi$. Ortada: $e^{i\xi^2}$'nin gerçek kısmı ve sanal kısmı (kesikli). Sağda: düzlemdeki birim diskin gösterge fonksiyonu.
:::

$1 < p < \infty$ ve $p \ne 2$ alın. Birinci sembol $L^p$ üzerinde sınırlı bir operatör verir, çünkü Hilbert dönüşümünün sembolünün $i$ katıdır. İkincisi, pürüzsüz ve modülü $1$ olduğu hâlde, vermez. $f$'nin frekansları $\xi$'ye yakın olan parçasını $|\xi|$ ile büyüyen bir uzaklığa taşır ve böylece dar bir fonksiyonu uzun bir aralığa yayar. Üçüncüsü zararsız görünür, ama bu bölümün her aracını boşa çıkarır: onun operatörü de sınırsızdır ve ispat Bölüm 12'nin kümelerini gerektirir.

Demek ki soru, $T_m$'nin $L^p$ üzerinde sınırlı olup olmadığını $m$'nin hangi özelliklerinin belirlediğidir. Bu bölümün cevabı $m$'yi $2^j \le |\xi| < 2^{j+1}$ oktavları üzerinde karşılaştırır. $m$'nin her oktav üzerindeki değişimi ortak bir sabitle sınırlıysa $T_m$ sınırlıdır. Laplace denkleminden gelen sembollerde bu özellik vardır, ısı denklemininkilerde ise her değişkende ayrı ayrı vardır. Böylece çözümlerin türevleri için $L^p$'de sınırlar elde ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $L^p$ çarpanlarının cebiriyle hesap yapmak ve basit çarpanların normlarını bulmak;
- yarı doğruları, aralıkları ve çokgenleri, büyüklüklerine bağlı olmayan sınırlarla, Hilbert dönüşümüyle yazmak;
- her oktav üzerinde sınırlı değişimli semboller için Marcinkiewicz teoremini ispatlamak;
- Mikhlin ve Hörmander teoremini ispatlamak ve kaç türev gerektirdiğini söylemek;
- $L^p$'de $k$ türevin, ölçek farkıyla, $(I - \Delta)^{k/2} u \in L^p$ ile aynı şey olduğunu göstermek;
- ısı operatörününki gibi, her değişkende farklı biçimde ölçeklenen sembolleri ele almak;
- gerçek sayı doğrusundan Fourier serilerine geçmek ve kareler üzerindeki kısmi toplamları sınırlamak;
- bir çarpanın normu için alt sınırlar hesaplamak.

## Ön koşullar

N8'den $L^2$ üzerindeki çarpanlar (@def:fpde-multiplier), Plancherel teoremi (@thm:plch-plancherel) ve ılımlı distribüsyonlar (@def:tdis-tempered) gerekir. Bölüm 2'den @thm:hip-riesz-thorin ve @lem:hip-converse, Bölüm 3'ten $L^p$ üzerindeki Hilbert dönüşümü (@thm:hht-riesz) gerekir. @sec:hml-mikhlin, @thm:hcz-weak teoremini ve @eq:hlp-telescope ile verilen pürüzsüz parçaları kullanır. @sec:hml-marcinkiewicz ve @sec:hml-product, @thm:hlp-sharp teoreminin keskin parçalarını ve Khinchin eşitsizliğini (@thm:hlp-khinchin) kullanır.

Fonksiyonlar karmaşık değerlidir. $m$'ye $T_m$'nin sembolü deriz. $N_p$ sayısı Hilbert dönüşümünün $L^p(\mathbb{R})$ üzerindeki normudur ve $M_b f(x) = e^{2\pi i b \cdot x} f(x)$'tir. Simit $\mathbb{T}^n = \mathbb{R}^n / \mathbb{Z}^n$'dir ve $k \in \mathbb{Z}^n$ için $e_k(x) = e^{2\pi i k \cdot x}$'tir. Bir $C$ sabiti satırdan satıra değişebilir.

---
title: "Čech kohomolojisi"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/index.md
source_hash: "3d6371cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$ ve $y$'ye göre bir $f$ polinomunun $x$'in bir kuvvetine bölümü ile bir $g$ polinomunun $y$'nin bir kuvvetine bölümü için
$$ \frac{1}{xy} = \frac{f(x, y)}{x^a} - \frac{g(x, y)}{y^b} \ ? $$
eşitliği sağlanabilir mi? Hayır. Birinci kesirde bütün tek terimlilerde $y$'nin üssü, ikincisinde ise bütün tek terimlilerde $x$'in üssü negatif değildir. $x^{-1}y^{-1}$ tek terimlisi için bunların ikisi de doğru değildir. @fig:cech-punctured üsleri gösterir: iki kesir kafesin dörtte üçüne ulaşır, dördüncü çeyrek ise eksiktir.

::: figure fig:cech-punctured {fig=g14-cech-punctured width=0.85}
Her biri kendi $(a, b)$ yerinde olmak üzere $x^ay^b$ tek terimlileri. Düzlemin $x \neq 0$ parçası üzerindeki fonksiyonlar $b \geq 0$ olan yerleri kullanır. $y \neq 0$ parçası üzerindeki fonksiyonlar $a \geq 0$ olan yerleri kullanır. Kesişim üzerinde bütün yerlere izin vardır. İlk iki türün hiçbir toplamında $a \leq -1$ ve $b \leq -1$ olan bir tek terimli yoktur. $a + b = -d$ doğrusu üzerinde böyle $d - 1$ yer vardır.
:::

Düzlemin $x \neq 0$ ve $y \neq 0$ parçaları, orijini çıkarılmış düzlemi örter. Kesişim üzerinde, parçalar üzerindeki fonksiyonların bir farkı olmayan bir kesir, Bölüm 1'deki gibi bir engeldir. Demek ki eksik tek terimliler, orijini çıkarılmış düzlemin $H^1$ grubu olmalıdır. Bu doğrudur ve yalnızca polinomlarla yapılan bir hesaptır. İçinde hiçbir injektif ya da gevşek demet görünmez.

Bunun nedeni bir teoremdir: bir afin şema üzerinde bir kuazi koherent demetin yüksek kohomolojisi yoktur. Demek ki afin açık kümelerden oluşan bir açık örtü hiçbir gizli bilgi taşımaz ve parçalar ile bunların kesişimleri üzerindeki kesitler bütün $H^i$ gruplarını belirler. Bu bölümde teoremi her halka için ispatlıyoruz. Sonra hesap yapıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir açık örtünün Čech kompleksini yazmak ve kohomolojisini tek terimlilerle hesaplamak;
- bir afin şema üzerindeki kuazi koherent demetlerin yüksek kohomolojisi olmadığını ispatlamak ve bunu ayrılmış bir şemanın her afin örtüsü için kullanmak;
- bir şemanın afin olup olmadığına bir kohomoloji grubuyla karar vermek;
- yüksek direkt görüntüleri afin açık kümeler üzerinde hesaplamak ve bir düz taban değişiminden geçirmek;
- sınıfları kup çarpımıyla çarpmak ve bir cisim üzerindeki iki şemanın çarpımının kohomolojisini bulmak.

## Ön koşullar

Bölüm 1'den modüllerin kohomolojisi (@thm:shfc-compare), Godement'ın funktör olan gevşek çözülümü (@prop:shfc-godement), nilpotent fonksiyonlar (@prop:shfc-thickening) ve yüksek direkt görüntüler (@prop:shfc-direct-image, @cor:shfc-leray) gerekir.

A10'dan kompleksler, homotopiler ve çift kompleksler (Bölüm 1, @cor:chcx-rows-qis), uzun tam diziler (Bölüm 2), sınıfların geri çekilmesi ve Mayer-Vietoris dizisi (@prop:drvf-pullback, @thm:drvf-mayer-vietoris) gerekir. Kompleksler için Künneth teoremi (@thm:exto-kunneth) ve [[cech-complex-cover|Čech kompleksi]] ile onun [[cech-to-derived-spectral-sequence|spektral dizisi]] (@thm:grss-cech) de gerekir.

G13'ten kuazi koherent demetler (@thm:qcoh-affine, @cor:qcoh-sections-exact, @prop:qcoh-operations, @thm:qcoh-closed, @thm:qcoh-direct-image), kuazi kompakt ve kuazi ayrılmış şemalar (@def:schm-qcqs), @thm:schm-affine-criterion ölçütü, orijini çıkarılmış düzlem (@prop:aff-punctured), ayrılmış şemalar (@prop:vlc-affine-intersection, @prop:vlc-separated-rules), lif çarpımları (@lem:fpr-affine, @lem:fpr-open) ve düz morfizmalar (@prop:flm-affine) gerekir. A7'den yerelleştirme, düz modüller ve sadık düzlük (@def:flt-faithfully-flat) gerekir. Bir alıştırma, normal bir bölgenin yüksekliği bir olan asal ideallerini kullanır (@eq:lbd-intersection).

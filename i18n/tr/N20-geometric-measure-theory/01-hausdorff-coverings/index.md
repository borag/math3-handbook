---
title: "Hausdorff ölçüsü ve örtü teoremleri"
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/index.md
source_hash: "96a5be86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâğıt tabakasını herhangi biçimde küçük parçalara kesin. Her parçanın çapını, yani iki noktası arasındaki en büyük uzaklığı ölçün ve bu sayıların karelerini toplayın. Toplam, parçaların biçimine bağlıdır. Hangi biçim onu küçük yapar?

::: figure fig:hcov-opening {fig=n20-hcov-opening width=0.95}
Alanı $1$ olan, üç yolla örtülmüş bir disk. Kareler küçüldükçe çapların kareleri toplamı kareler için $2$'ye, düzgün altıgenler için $1.540$'a yakınsar. Sağdaki diskler boşluklar bırakır. Gittikçe küçülen diskler boşlukları bir sıfır kümesi farkıyla doldurursa toplam $1.273$ olur.
:::

Hausdorff ölçüsünün ardındaki soru budur: bu ölçü, bir kümeyi küçük kümelerle yapılan en ucuz örtüleriyle ölçer. Hacimle ilişkisi nedir? N6 bu boşluğu bırakmıştı. Çapı verilen bir kümenin en büyük hacmi üzerine bir teorem bu boşluğu kapatır.

Bölümün ikinci yarısı ölçüleri karşılaştırır. $r$ yarıçaplı küçük yuvarların kütlesi yaklaşık $c \, r^s$ ise bu, ölçünün üzerinde yaşadığı küme hakkında ne söyler? Araç, bir yuvarı hiçbir zaman büyütmeyen bir örtü teoremidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Hausdorff ölçüsünü uzunluğa, alana ve hacme çeviren sabitle hesap yapmak;
- bir kümeyi simetrileştirmek ve bununla izodiyametrik eşitsizliği ispatlamak;
- bir açık kümeyi, Lebesgue ölçüsü için ve herhangi bir Radon ölçüsü için, ayrık yuvarlarla doldurmak;
- bir Radon ölçüsünün bir başkasına göre türevini bulmak ve tekil kısmı ayırmak;
- bir ölçüyü yoğunlukları aracılığıyla Hausdorff ölçüsüyle karşılaştırmak;
- vektör ölçülerinin zayıf yıldız limitini almak ve nelerin kaybolabileceğini söylemek.

## Ön koşullar

N6'dan: dış ölçüler ve Borel kümeleri (@thm:haus-metric-borel), Hausdorff ölçüsü (@def:haus-measure, @thm:haus-properties) ve Vitali örtü lemması (@thm:ldiff-vitali-lemma). Ayrıca Radon ölçüleri (@def:rmk-radon, @thm:rmk-regular), temsil teoremi (@thm:rmk-riesz) ve Radon ile Nikodym'in (@thm:radn-radon-nikodym) ve Lebesgue'in (@thm:radn-lebesgue-decomposition) teoremleri. N7'den: zayıf yıldız yakınsama (@def:wtop-weak-star, @prop:wtop-sequential).

$B(x, r)$, $\mathbb{R}^n$ içinde yarıçapı $r > 0$ olan açık yuvar, $\overline{B}(x, r)$ ise kapalı yuvardır. Bütün örtüler sayılabilirdir; sonlu ya da sonsuz olabilirler. $|A|$, $A \subset \mathbb{R}^n$ kümesinin Lebesgue ölçüsüdür; $A$ ölçülebilir değilse dış ölçüsüdür. Bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde *Radon ölçüsü*, kompakt kümeler üzerinde sonlu olan bir Borel ölçüsüdür. @thm:rmk-regular gereğince böyle bir ölçü düzenlidir. Herhangi bir $A \subset \Omega$ kümesi için $\mu(A)$ ile, $A \subset U \subset \Omega$ koşulunu sağlayan $U$ açık kümeleri üzerinden $\mu(U)$ değerlerinin infimumunu gösteririz. Bu bir dış ölçüdür. Borel kümeleri üzerinde eski değerlerini alır ve her $A$ kümesi ve her $B$ Borel kümesi için $\mu(A) = \mu(A \cap B) + \mu(A \setminus B)$ olur.

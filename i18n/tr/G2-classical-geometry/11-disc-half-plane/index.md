---
title: Poincaré diski ve yarı düzlem
source: content/G2-classical-geometry/11-disc-half-plane/index.md
source_hash: "e62dc23e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'daki hiperboloit hiperbolik düzlemi taşır, ama üç boyutlu bir uzayda yaşar ve onun kâğıt üzerindeki bir çizimi açılarını bozar. Hiperboloidi $(0, 0, -1)$ noktasından $x_3 = 0$ düzlemine izdüşürün. Görüntü açık birim disktir ve orada açılar doğru kalır. Doğrular, sınırı dik açıyla kesen çember yaylarına dönüşür ve @fig:pdh-opening içindeki resmin bütün karoları eştir.

::: figure fig:pdh-opening {fig=g2-pdh-opening width=0.62}
Poincaré diskinin $\{7, 3\}$ düzgün döşemesi: her köşede üç tane olmak üzere, merkezdeki karodan beş yansıma uzağa kadar eş yedigenler. Her kenar, birim çemberi dik açıyla kesen bir çember üzerindedir. Karolar kenara yakın yerlerde daha küçük görünür, ama her birinin alanı $\pi / 3$'tür.
:::

Diskte bir doğruya göre yansıma, bir çembere göre evirtimdir. Bu yüzden, düzlemin çemberleri çemberlere götüren ve açıları koruyan bir dönüşümü olan evirtimle başlıyoruz. Evirtimlerin çarpımları $z \mapsto (az + b)/(cz + d)$ dönüşümleri ve bunların eşlenikleridir; bu dönüşümler diski ikinci bir modele, üst yarı düzleme taşır. Orada izometriler, determinantı $1$ olan gerçek matrislerdir.

İki modelle uzunlukları ve alanları ölçebiliriz. Bir doğru parçasının uçları arasındaki en kısa eğri olduğunu ve, Bölüm 10'un haber verdiği gibi, bir üçgenin alanının eksikliğine eşit olduğunu ispatlarız. Sonra Öklid geometrisinde benzeri olmayan eğrilerle, yani horosikllerle ve eşuzaklık eğrileriyle, ayrıca $\{p, q\}$ düzgün döşemeleriyle tanışırız. Bir Go programı @fig:pdh-opening içindeki döşemeyi yansımalarla çizer ve karolarını sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- noktaları, doğruları ve çemberleri bir çembere göre evirmek ve her evirtimi karmaşık bir değişkenle bir formül olarak yazmak;
- evirtimlerin ve yansımaların her çarpımını $z \mapsto (az + b)/(cz + d)$ ya da $z \mapsto (a\overline{z} + b)/(c\overline{z} + d)$ olarak yazmak;
- noktaları, doğruları ve uzaklıkları hiperboloit, Poincaré diski ve yarı düzlem arasında taşımak;
- diskin ve yarı düzlemin izometrilerini bulmak ve her ikisinde uzaklıkları hesaplamak;
- uzunlukları ve alanları hesaplamak ve bir üçgenin alanının onun eksikliği olduğunu ispatlamak;
- horosiklleri, eşuzaklık eğrilerini ve $\{p, q\}$ düzgün döşemelerini betimlemek ve bilgisayarla bir döşeme kurmak.

## Ön koşullar

S23'ten karmaşık düzlem (@def:plane-complex-plane), modül (@def:plane-modulus), eşlenik (@def:cx-conjugate, @prop:cx-conj-rules) ve $|z - c| = r$ biçiminde çemberler (@prop:plane-circle) gerekir. S16'dan teğetler (@thm:cir-tangent-radius) ve bir noktanın kuvveti (@def:cir-power, @prop:cir-power) gerekir. N1'den $\cosh$ ve $\sinh$ (@def:cosh, @def:sinh) ile has olmayan integraller (@def:improper-integral) gerekir. A3'ten üretilen alt gruplar (@def:cos-generated) gerekir. Bölüm 2'den karmaşık biçimde benzerlik dönüşümleri (@prop:ipl-complex-form), Bölüm 7'den stereografik izdüşüm (@def:sph-stereographic), Bölüm 9'dan da çapraz oran (@def:pmap-cross-ratio) gerekir. Bölüm 10 bütün bu bölümün temelidir: hiperboloit modeli (@def:hyb-hyperboloid), doğruları (@def:hyb-line), açıları (@def:hyb-angle), izometrileri (@thm:hyb-isometries), ideal noktaları (@def:hyb-ideal-point) ve eksikliği (@def:hyb-defect).

---
title: "Sabit eğrilikli uzaylar"
source: content/G8-riemannian-geometry/10-space-forms/index.md
source_hash: "373e9413"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İçi dolu bir onikiyüzlü alın ve her yüzünü karşıt yüze yapıştırın. Karşıt beşgen öbür yönü gösterir, dolayısıyla bir dönme gereklidir ve en küçüğü tam turun $\frac{1}{10}$'udur (@fig:scc-opening). Yapıştırma her yerde üç ayrıtı bir araya getirir. Ama bir onikiyüzlünün dihedral açısı $116.565°$'dir ve bunların üçü $349.7°$ yapar. Demek ki köşeler kapanmaz ve küçük bir boşluk açık kalır.

::: figure fig:scc-opening {fig=g8-scc-opening width=1.0}
(a) Düzgün bir onikiyüzlü. Alt yüz, üst yüze oturacak biçimde eksen boyunca yukarı taşınmış ve $36°$ döndürülmüştür. $1$ köşesi $1'$ köşesine gider. (b) Üç onikiyüzlünün, $\mathbb{R}^3$'teki $116.565°$ açılarıyla, bir ayrıttaki kesiti. $10.3°$'lik bir boşluk bırakırlar. $S^3$'te açıları $120°$ olan bir onikiyüzlü vardır ve boşluk kapanır.
:::

Bir küre üzerinde açılar daha büyüktür. $S^3$'te açıları tam olarak $120°$ olan düzgün bir onikiyüzlü vardır. Yüzlerini yapıştırırsak sonuç, her noktasının $S^3$'ün bir yuvarına izometrik bir komşuluğu olan, boyutu $3$ olan kapalı bir manifolddur. Eğriliği $1$ sabitidir, ama küre değildir. $R$'nin işareti bütün kitaptakidir, $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, dolayısıyla kürelerin eğriliği pozitiftir.

Bu bölümün sorusu şudur: hangi tam manifoldların eğriliği sabittir? Kısım 10.2 bunu gruplar üzerine bir soruya çevirir. Böyle her manifold bir kürenin, $\mathbb{R}^n$'nin ya da $\mathbb{H}^n$'nin bir izometri grubuna göre bölüm uzayıdır. Kısım 10.3 bu üç modelin geometrisini toplar. Kısım 10.4 ve 10.5 küreler üzerindeki, Kısım 10.6 ve 10.7 $\mathbb{R}^n$ üzerindeki grupları arar. $\mathbb{H}^n$ için bir liste yoktur. Kısım 10.8 çokgenlerden ve çokyüzlülerden örnekler kurar ve Kısım 10.9 bunlardan birinin kapalı jeodeziklerini hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sabit eğrilikli tam bir manifoldu bir bölüm uzayı olarak yazmak ve iki bölüm uzayının ne zaman izometrik olduğuna karar vermek;
- üç geometride üçgenleri aynı formülle çözmek;
- bir küre üzerinde serbest olarak ve izometrilerle etki edemeyen sonlu grupları dışlamak;
- hangi mercek uzaylarının izometrik olduğuna karar vermek;
- kompakt bir düz manifoldun sonlu bir örtüsünün düz bir simit olduğunu ispatlamak;
- kompakt düz yüzeyleri listelemek ve üst yarı düzlemin, bir düz simide ait olan noktasını bulmak;
- çokgenlerin ya da çokyüzlülerin bir yapıştırmasının sabit eğrilikli bir manifold verdiğini kontrol etmek;
- hiperbolik bir yüzeyin kapalı jeodeziklerinin uzunluklarını kesin tam sayılarla hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 1'i: modeller, gruplara göre bölüm uzayları ve düz simitler. Bölüm 3 ve 5: izometrilerin rijitliği, sabit nokta kümeleri, Jacobi alanları ve sabit eğrilik için yerel izometriler. Bölüm 6: tam manifoldlardan çıkan yerel izometriler örtüdür. Bölüm 7: karşılaştırma için Synge teoremi. Bölüm 8: izometrilerin eksenleri. G4'ten: $SU(2) \to SO(3)$ çift örtüsü. G5'ten: örtüler, güverte dönüşümleri, yüzeylerin sınıflandırılması ve kapalı manifoldların homolojisi.

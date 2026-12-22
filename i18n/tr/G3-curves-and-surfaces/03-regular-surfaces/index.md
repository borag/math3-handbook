---
title: "Regüler yüzeyler: haritalar, teğet düzlemler ve yönlendirme"
source: content/G3-curves-and-surfaces/03-regular-surfaces/index.md
source_hash: "c72aab3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küre ve simit birer yüzeydir, ama hiçbiri, N2'deki anlamda birebir ve tersi sürekli olan tek bir yamanın görüntüsü değildir. İkisi de kompakttır, düzlemin bir açık kümesi ise kompakt değildir. Bu bölüm regüler yüzeyi, bu tür yamalarla örtülen bir küme olarak tanımlar; yamaların her biri kümeye bir noktanın yakınında uyar. @fig:rsf-opening içindeki resim bir simit üzerinde böyle bir haritayı gösterir. Bu tanımla küre, her grafik ve regüler bir değerin her seviye kümesi regüler yüzeydir; koni ise tepe noktasında regüler değildir.

::: figure fig:rsf-opening {fig=g3-rsf-opening width=1.0}
Simidin bir koordinat haritası. Parametrelerin $U$ dikdörtgeni (solda), simidin açık bir parçası olan $\mathbf{x}(U)$ üzerine (sağda) eşlenir. $U$'nun ızgara çizgileri koordinat eğrilerine dönüşür.
:::

Tanım, bir yüzey üzerinde hesap yapmayı mümkün kılar. İki harita birbirinden pürüzsüz bir parametre değişimiyle farklıdır, bu yüzden bir yüzey üzerindeki fonksiyon, her noktanın çevresinde tek bir haritada pürüzsüzse pürüzsüzdür. Her noktanın bir teğet düzlemi vardır: noktadan geçen eğrilerin hız vektörleri. Pürüzsüz bir dönüşümün teğet düzlemler arasında bir diferansiyeli vardır. Yönlendirme, birim normalin sürekli bir seçimidir ve Möbius şeridinde böyle bir seçim yoktur. Bölüm; dönel yüzeylerden, regle yüzeylerden ve tüplerden oluşan bir galeriyle ve bilgisayarla ağlar ve normaller üzerine bir kısımla biter. Sonraki bölümler uzunlukları, alanları ve eğriliği burada tanımlanan yüzeyler üzerinde ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- regüler yüzey tanımını söylemek ve onu küre, simit ve Möbius şeridi için haritalarla kontrol etmek;
- pürüzsüz fonksiyonların grafiklerinin ve regüler değerlerin seviye kümelerinin regüler yüzey olduğunu, her regüler yüzeyin yerel olarak bir grafik olduğunu ispatlamak;
- bir parametre değişiminin difeomorfizma olduğunu ispatlamak, yüzeyler üzerinde pürüzsüz fonksiyonları ve pürüzsüz dönüşümleri tanımlamak;
- teğet düzlemi üç biçimde anlatmak, grafikler, seviye kümeleri ve haritalar için hesaplamak ve pürüzsüz bir dönüşümün diferansiyelini hesaplamak;
- bir yüzeyin ancak ve ancak Jacobi determinantları pozitif olan bir atlası varsa yönlendirilebilir olduğunu ve seviye kümelerinin yönlendirilebilir olduğunu ispatlamak;
- dönel yüzeyleri, regle yüzeyleri ve tüpleri regüler yüzey olarak yazmak ve regüler olmadıkları yerleri bulmak;
- bir haritanın normallerini ve ağlarını hesaplamak, regülerliği bir ızgarada test etmek ve alanları tahmin etmek, bu testlerin neyi ispatlamadığını söylemek.

## Ön koşullar

N2'den [[open-set|açık küme]], [[compact-set|kompakt küme]] ve [[path-connected|yol bağlantılı]] kümelere (@prop:path-connected-ivt), $\mathbb{R}^n$'nin alt kümeleri üzerinde dönüşümlerin sürekliliğine (@def:continuous-rn) ve [[jacobian-matrix|Jacobi matrisine]] ihtiyacınız var. Ters fonksiyon teoremine (@thm:inverse-function) ve [[implicit-function|kapalı fonksiyon teoremine]] (@thm:implicit-function), bu teoremle birlikte [[regular-value|regüler değerlere]] ve seviye kümelerinin [[tangent-space-level-set|teğet uzaylarına]] ihtiyacınız var. Ayrıca [[diffeomorphism|difeomorfizmalar]], [[regular-surface-patch|regüler yüzey yamaları]], [[torus|simit]], [[surface-of-revolution|dönel yüzeyler]], [[mobius-band|Möbius şeridi]] ve yüzeylerin [[surface-orientation|yönlendirmeleri]] (@def:orientation-surface) gerekir. Tüpler için N2'den ve Bölüm 1'den bir eğrinin [[frenet-frame|Frenet çatısına]] ve denklemlerine (@eq:cur-frenet) ihtiyacınız var. A1'den [[cross-product|vektörel çarpım]] ve determinantlar gerekir.

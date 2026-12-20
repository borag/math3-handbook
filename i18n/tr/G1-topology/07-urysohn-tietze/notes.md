---
title: Notlar
source: content/G1-topology/07-urysohn-tietze/notes.md
source_hash: "cfd865e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pavel Urysohn lemmasını, bağlantılı kümelerin gücü üzerine yazdığı uzun bir makalede ispatladı [@urysohn1925]. Ağustos 1924'te, 26 yaşındayken Bretagne kıyısında yüzerken boğuldu ve makale 1925'te, ölümünden sonra yayımlandı. Lemmayı, @exr:ury-urysohn-paper alıştırmasındaki gibi, iki noktası olan bağlantılı normal bir uzayın en az $\mathfrak{c}$ noktası olduğunu göstermek için kullandı. Ayrıca Hausdorff özelliğinin normalliğin yerini tutamayacağını göstermek için sayılabilir bağlantılı bir Hausdorff uzayı verdi. Lemma, Bölüm 10'daki metriklenebilirlik teoremini de taşır.

Heinrich Tietze, metrik uzayların kapalı kümeleri için genişleme teoremini 1915'te ispatladı [@tietze1915]. Brouwer ve Lebesgue özel durumları Öklid uzayında ispatlamıştı. Urysohn lemması ispatın normal uzaylarda da işlemesini sağladı ve @exr:ury-tietze-normal alıştırması teoremin normalliğe ihtiyaç duyduğunu gösterir. Andrey Tychonoff, tam regüler uzaylara 1930'da bu adı verdi ve onları aralıkların çarpımlarına gömdü [@tychonoff1930]. Bu, @thm:ury-cube-embedding teoreminin içeriğidir. Edwin Hewitt, 1946'da Urysohn'un sorularından birini, üzerindeki her sürekli gerçek fonksiyonun sabit olduğu regüler bir uzayla yanıtladı [@hewitt1946] ve böylece regüler uzayların tam regüler olması gerekmediğini gösterdi.

## Buradan nereye

Bölüm 9, $[0, 1]^J$ küpünün kompakt olduğunu ispatlar. Böylece tam regüler uzaylar, kompakt Hausdorff uzaylarının alt uzaylarıdır. Bölüm 9 ayrıca Stone-Čech kompaktlaştırmasını @thm:ury-cube-embedding teoremindeki $e$ dönüşümünden kurar. Bölüm 10, regüler ve ikinci sayılabilir bir uzayı Hilbert küpüne gömer ve böylece Urysohn metriklenebilirlik teoremini ispatlar. Ayrıca birimin ayrışımlarını parakompakt uzaylarda sonsuz örtülere genişletir. G4'te birimin ayrışımları, manifoldlar üzerinde metrikler ve integraller gibi yerel nesneleri birbirine yapıştırır ve @thm:ury-manifold-embedding teoremindeki gömme, Whitney gömme teoremi olur. N6'da, yerel kompakt bir Hausdorff uzayı üzerindeki Urysohn lemması, Riesz temsil teoreminin pozitif bir doğrusal fonksiyonelden bir ölçü kurmak için ihtiyaç duyduğu fonksiyonları verir.

## Başka kitaplar

[@munkres2000, Bölüm 4] Urysohn lemmasını, Tietze teoremini, birimin ayrışımlarını ve kompakt manifoldların gömülmesini işler. Bölüm 5 ise tam regüler uzayları işler. [@engelking1989, Bölüm 1 ve 2] lemmayı, teoremi ve Tychonoff uzaylarını, küplere gömülmeleriyle birlikte verir. [@steen1978] Hewitt'in uzayını ve tam regüler olmayan pek çok başka regüler uzayı içerir. Mathlib'de Urysohn lemması `exists_continuous_zero_one_of_isClosed`, Tietze teoremi `TietzeExtension` sınıfıyla birlikte `ContinuousMap.exists_restrict_eq`, tam regüler uzaylar ise `CompletelyRegularSpace` ve $T_1$ ile birlikte `T35Space` olarak geçer [@mathlib2026]. Bir fonksiyonun desteği `tsupport`, sonlu ve yerel sonlu birimin ayrışımları `PartitionOfUnity`, normal parakompakt bir uzayın kapalı bir kümesinin örtüsü için bunların varlığı ise `PartitionOfUnity.exists_isSubordinate` adını taşır. Mathlib manifoldları `ChartedSpace` üzerine kurar ve @thm:ury-manifold-embedding teoreminin pürüzsüz biçimi `exists_embedding_euclidean_of_compact` olarak geçer.

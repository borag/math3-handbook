---
title: "Notlar"
source: content/N7-functional-analysis/04-hahn-banach/notes.md
source_hash: "77f6de95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hans Hahn, aynı normlu genişleme teoremini 1927'de gerçek normlu uzaylar için ispatladı [@hahn1927]. Sorusu, @exr:hahn-moments-1927 alıştırmasındaki gibi, bir $f(x_i) = c_i$ doğrusal denklem sisteminin ne zaman, normu üzerinde bir sınır olan bir $f$ çözümü bulunduğuydu. Hahn genişletmeyi @prop:hahn-one-step önermesindeki gibi adım adım yaptı ve bütün uzay için sonlu ötesi tümevarım kullandı.

Stefan Banach teoremi 1929'da yeniden buldu ve normun yerine alt doğrusal bir fonksiyonel koydu [@banach1929]. Bu, @thm:hahn-dominated teoremidir. Dizinin ikinci makalesi, Banach uzaylarının dualleri ve doğrusal denklemler için sonuçları çıkardı [@banach1929b]. Banach'ın 1932 tarihli kitabı, teoremi teorinin temeline koydu ve Kısım 4.7'deki Banach limitlerini kurdu [@banach1932]. Banach aynı türden bir akıl yürütmeyi, @exr:hahn-invariant-mean-1923 alıştırmasındaki gibi, doğru üzerinde değişmez bir ölçü için daha 1923'te kullanmıştı [@banach1923].

Stanisław Mazur 1933'te geometrik biçimi verdi [@mazur1933]. Kısım 4.5 ve 4.6'daki gibi, Minkowski fonksiyonelinin yardımıyla, bir iç noktası olan dışbükey bir kümeyi dışındaki bir noktadan kapalı bir hiperdüzlemle ayırdı. H. F. Bohnenblust ve A. Sobczyk 1938'de, gerçek kısımdan @thm:hahn-complex teoreminin fonksiyoneline geçen adımla, karmaşık biçimi ispatladı [@bohnenblustsobczyk1938].

## Buradan nereye

Bölüm 5, zayıf sınırlı bir kümenin sınırlı olduğunu göstermek için @thm:hahn-norming teoreminin normlayan fonksiyonellerini kullanır. Bölüm 6, $L^p$ uzaylarının duallerini bulur. Bir Banach limitinden kurulan bir fonksiyonelle, $L^\infty[0, 1]$'in dualinin $L^1[0, 1]$'den daha büyük olduğunu gösterir ve $J$ kanonik gömmesinin örten olduğu refleksif uzayları inceler. Bölüm 7, Kısım 7.3'te, @cor:hahn-closed-convex ile, kapalı dışbükey kümelerin zayıf kapalı olduğunu gösterir. Kısım 7.7, Krein-Milman teoremini @thm:hahn-separation-strict ile ispatlar.

## Başka kitaplar

[@folland1999, Kısım 5.2] Hahn-Banach teoremini analitik biçimiyle, karmaşık biçimi ve Kısım 4.3'teki sonuçları ispatlar. [@brezis2011, Bölüm 1] analitik biçimi, dışbükey bir kümenin ölçeriyle Kısım 4.6'daki iki geometrik biçimi ve ikinci duale gömmeyi ispatlar.

Mathlib'de [@mathlib2026] @thm:hahn-dominated `exists_extension_of_le_sublinear`, @thm:hahn-norming teoremindeki aynı normlu genişleme ise `exists_extension_norm_eq`'dir. Normlayan fonksiyonel, @exr:hahn-lean alıştırmasındaki gibi `exists_dual_vector`'dür. Bir normlu uzayın duali `StrongDual 𝕜 E`'dir. Bir kümenin Minkowski fonksiyoneli `gauge`'dir. Ayırma teoremleri `geometric_hahn_banach_open` (@thm:hahn-separation-open), `geometric_hahn_banach_closed_compact` (@thm:hahn-separation-strict) ve `geometric_hahn_banach_point_closed`'dur (@cor:hahn-closed-convex). İkinci duale kanonik gömme, @prop:hahn-bidual-isometry ile birlikte, `NormedSpace.inclusionInDoubleDualLi`'dir.

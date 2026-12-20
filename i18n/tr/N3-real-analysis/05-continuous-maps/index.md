---
title: Metrik uzaylar arasındaki sürekli dönüşümler
source: content/N3-real-analysis/05-continuous-maps/index.md
source_hash: "0b99a557"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de, gerçek sayılardan oluşan bir küme üzerinde tanımlı bir $f$ fonksiyonu, $x$'e yakın her $x'$ için $f(x')$, $f(x)$'e yakın olduğunda $x$ noktasında süreklidir. “Yakın” sözcüğü yalnızca bir uzaklık gerektirir, bu yüzden aynı tanım herhangi iki metrik uzay arasındaki bir dönüşüm için de işe yarar. Bu bölüm bu adımı atar. @fig:mcont-opening içindeki resimde görüldüğü gibi, $f(x)$ çevresindeki her yuvar, $x$ çevresindeki bir yuvarın görüntüsünü içeriyorsa dönüşüm $x$ noktasında süreklidir.

::: figure fig:mcont-opening {fig=n3-mcont-opening width=1}
$X$ metrik uzayından $Y$ metrik uzayına giden ve $x$ noktasında sürekli olan bir $f$ dönüşümü. Kesikli çember, $f(x)$ çevresindeki $\varepsilon$ yarıçaplı yuvarı sınırlar. Soldaki taralı daire $x$ çevresindeki $\delta$ yarıçaplı yuvardır ve onun görüntüsü olan sağdaki taralı oval, $f(x)$ çevresindeki yuvarın içinde kalır.
:::

Yeni örnekler fonksiyon uzayları üzerindeki dönüşümlerdir. Bir noktada değerlendirme ve integral, $C[a, b]$ uzayından $\mathbb{R}$'ye giden dönüşümlerdir ve bunların sürekli olup olmadığı $C[a, b]$ üzerindeki metriğe bağlıdır. Sonra bölüm, sürekliliğin yalnızca açık kümelere bağlı olduğunu gösterir. Bu, iki uzayın açık kümelerini eşleştiren dönüşümlere, yani homeomorfizmalara ve bunların koruduğu özelliklere götürür.

Kompakt uzaylarda sürekli dönüşümler, N1'deki $[a, b]$ kapalı aralığındaki gibi davranır. Kompakt kümeleri kompakt kümelere gönderirler, gerçek fonksiyonlar bir en büyük ve bir en küçük değer alır ve süreklilik düzgündür. Bölüm düzgün sürekliliği süreklilik modülüyle ölçer ve süreklilik modülünün adımın bir kuvveti olduğu Lipschitz ve Hölder dönüşümlerini ele alır. Bölüm, bir kapalı kümede $0$, bir başkasında $1$ olan bir fonksiyonla biter. Bu fonksiyon, iki kümeye olan uzaklıklardan kurulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- metrik uzaylar arasındaki bir dönüşümün sürekli olduğunu yuvarlarla, dizilerle ya da açık kümelerin ters görüntüleriyle ispatlamak;
- basit durumlarda iki metrik uzayın homeomorf olup olmadığına karar vermek ve topolojik özellikleri diğerlerinden ayırmak;
- sürekli bir dönüşümün kompakt kümeleri kompakt kümelere gönderdiğini ispatlamak ve bunu maksimumlar, minimumlar ve ters dönüşümler için kullanmak;
- kompakt bir metrik uzayda Heine-Cantor teoremini ispatlamak ve bir dönüşümün Lipschitz ya da Hölder sürekli olup olmadığına karar vermek;
- bir fonksiyonun süreklilik modülünü elle ya da örneklerden hesaplamak;
- ayrık iki kapalı kümeyi ayıran sürekli bir fonksiyon kurmak.

## Ön koşullar

Bölüm 1'den metrik uzaylara, yuvarlara, bir kümeye uzaklığa, iki metriği olan $C[a, b]$ uzayına ve çarpım metriklerine ihtiyacınız var (@def:ms-metric-space, @def:ms-ball, @def:ms-distance-to-set, @prop:ms-distance-to-set-lipschitz, @prop:ms-l1-distance, @def:ms-product-metric). Bölüm 2'den açık ve kapalı kümelere, limitlere, kapanışa, denk metriklere ve alt uzaylara ihtiyacınız var (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-limit, @thm:mtop-closed-sequential, @def:mtop-closure, @def:mtop-equivalent-metrics, @prop:mtop-relatively-open). Bölüm 4'ten kompakt kümelere, dizisel kompaktlığa ve Lebesgue sayısına ihtiyacınız var (@def:cpt-compact, @thm:cpt-sequential-equivalence, @prop:cpt-closed-bounded, @prop:cpt-closed-subset, @thm:cpt-lebesgue-number). N1'den gerçek fonksiyonların sürekliliğine ve düzgün sürekliliğine, uç değer teoremine ve ara değer teoremine ihtiyacınız var (@def:continuous-at, @def:uniformly-continuous, @thm:extreme-value, @thm:heine-cantor, @thm:intermediate-value).

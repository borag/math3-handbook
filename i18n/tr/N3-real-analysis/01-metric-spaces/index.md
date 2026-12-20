---
title: "Uzaklıklar: örneklerden metrik uzaylara"
source: content/N3-real-analysis/01-metric-spaces/index.md
source_hash: "7db235b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare bloklardan oluşan bir şehirde bir teslimat robotu sokaklardan gider. Robot için bir köşeden diğerine uzaklık, iki köşe arasındaki doğru parçasının uzunluğu değil, robotun gitmesi gereken blok sayısıdır. Bir yazım denetleyicisi “metric” sözcüğünü “matrix” sözcüğüyle karşılaştırır ve kaç harfi değiştirmesi gerektiğini sorar. Bir sayılar kuramcısı, farkları 2'nin yüksek bir kuvvetine bölünen iki tam sayıya yakın der. Bunların her biri, iki şeyin birbirinden ne kadar uzak olduğunu ölçmenin bir yoludur. Hepsi birkaç kural üzerinde anlaşır ve bu kurallar, limitleri, sürekliliği ve N1'deki analizin büyük kısmını tanımlamaya yeter.

::: figure fig:ms-opening {fig=n3-ms-opening width=0.75}
$(x, y)$ noktasının $(0, 0)$ noktasına uzaklığını ölçmenin üç yolu için, düzlemde orijine uzaklığı en çok 1 olan noktalar. Bu yollar $|x| + |y|$ toplamı (köşesi üstte duran kare, $d_1$), $\sqrt{x^2 + y^2}$ uzunluğu (daire, $d_2$) ve $\max(|x|, |y|)$ maksimumudur (kare, $d_\infty$). $q = (0.6, 0.6)$ noktası, ikinci ve üçüncü yolda orijine en çok 1 uzaklıktadır, birinci yolda değildir.
:::

Yani “hangi noktalar bu noktaya yakındır?” sorusunun tek bir cevabı yoktur. Cevap seçtiğimiz uzaklığa bağlıdır ve @fig:ms-opening düzlem için üç cevap gösterir. N1'de iki gerçek sayı arasındaki uzaklık $|x - y|$ idi ve limitin her tanımı onu kullanıyordu. Bu bölüm, düzlemin noktaları, bir kürenin noktaları, diziler, fonksiyonlar, kelimeler ve rasyonel sayılar arasındaki başka birçok uzaklığı bir araya getirir. Sonra hepsinin uyduğu üç kuralı ayıklar. Bu kurallara uyan bir fonksiyonla birlikte verilen bir küme bir metrik uzaydır ve cildin geri kalanı metrik uzaylarda analiz yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir fonksiyon için metriğin üç kuralını kontrol etmek ve üçgen eşitsizliğini Cauchy-Schwarz eşitsizliğiyle ya da kısa bir durum incelemesiyle ispatlamak;
- düzlemde taksi, Öklid ve maksimum uzaklıklarını, $\ell^1$, $\ell^2$ ve $\ell^\infty$ dizi uzaylarında uzaklıkları ve fonksiyonlar arasında düzgün ve $L^1$ uzaklığını hesaplamak;
- Hamming uzaklıklarını, bir tabloyla düzenleme uzaklıklarını ve rasyonel sayıların $p$-adik mutlak değerlerini hesaplamak;
- ultrametrik eşitsizliği kullanmak ve bir ultrametrik uzayın iki yuvarının iç içe ya da ayrık olduğunu ispatlamak;
- birkaç metrikte yuvarlar çizmek, çapları ve bir noktanın bir kümeye uzaklığını hesaplamak;
- izometrileri tanımak ve $X \times Y$ üzerindeki çarpım metriklerini karşılaştırmak.

## Ön koşullar

N1'den mutlak değer ve üçgen eşitsizliği (@def:reals-absolute-value, @thm:reals-triangle, @prop:reals-abs-rules), supremum ve infimum (@def:reals-supremum, @def:reals-infimum), sayıların sınırlı kümeleri (@def:reals-bounded) ve dizilerin limitleri (@def:sequence-limit) gerekir. Ayrıca terimleri negatif olmayan seriler ve karşılaştırma testi (@def:series-converges, @thm:comparison-test), sınırlı bir fonksiyonun düzgün normu (@def:uniform-norm, @prop:fs-norm-rules) ve sürekli bir fonksiyonun integrali ile kuralları (@thm:continuous-integrable, @thm:integral-properties, @prop:ri-positive-integral) gerekir. F1'den fonksiyonlar ve bire bir dönüşümler (@def:function, @def:injective), Kartezyen çarpım (@def:cartesian-product) ile asal sayılar ve aritmetiğin temel teoremi (@def:prime, @thm:fundamental-theorem-arithmetic) gerekir.

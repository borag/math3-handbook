---
title: Kapalı, rijit ve pivotal kategoriler
source: content/F14-monoidal-categories/06-rigid-categories/index.md
source_hash: "8bcce483"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ip diyagramının bir ipini alın, onu aşağı ve yeniden yukarı bükün ve uçlarını çekin. İp sonlu boyutlu bir vektör uzayı ise düzleşir. Bu tek hamle $v = \sum_i e^i(v) \, e_i$ formülünü, bir matrisin devriğini, izi ve bir kuantum durumunun taşınmasını içerir. Bir monoidal kategorinin hangi nesneleri için bir ip bükülebilir?

::: figure fig:rgpv-zigzag {fig=f14-rgpv-zigzag width=0.95}
Bir $X$ nesnesi ve onun sol duali $X^*$ için iki zikzak denklemi. Üstteki bir dönüş $\operatorname{coev} \colon I \to X \otimes X^*$, alttaki bir dönüş $\operatorname{ev} \colon X^* \otimes X \to I$'dır. Solda: $X$'in ipi çekilip düzleştirilir. Sağda: aynısı $X^*$'ın ipi için.
:::

Böyle bir dönüş çifti olan bir nesnenin bir *duali* vardır. Vektör uzaylarında bunlar sonlu boyutlu uzaylar, modüllerde sonlu üreteçli projektif modüller, funktörlerde ise eşleniklerdir. Her nesnenin dualleri varsa kategori *rijit*tir ve tensör çarpımı her değişkende iki yandan tamdır.

Kapalı bir ilmek bir seçim daha gerektirir. Aynı yönde iki kez dönen bir ip $X^{**}$ çift dualini taşır ve onu kapatmak için $X^{**}$'ı $X$ ile özdeşleştirmeliyiz. Böyle bir seçim izleri ve boyutları verir. Son kısımda yalnızca bükülmüş ipler kalır. Bunlar bir cebir oluşturur ve bu cebir örgü gruplarının temsillerini içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir nesnenin dualini bulmak ya da duali olmadığını ispatlamak;
- bir hesapta ipleri bükmek ve düzleştirmek ve bir morfizmanın eşini hesaplamak;
- bir monoidal doğal dönüşümün, duali olan her nesne üzerinde tersinir olduğunu göstermek;
- tensör çarpımının iki yandan tam olduğunu ve birimin basit olduğunu ispatlamak;
- projektif üreteci olan bir Abel kategorisini bir modül kategorisi olarak tanımak;
- bir kuantum durumunun ışınlanmasını bir zikzak denklemiyle açıklamak;
- izleri ve boyutları, işaretlerle ve karakterlerle hesaplamak;
- düzlemsel eşlemeleri normal sözcükler olarak yazmak ve onlar için örgü bağıntısını kontrol etmek.

## Ön koşullar

İp diyagramlarına (@thm:strd-value), monoidal funktörlere ve onların dönüşümlerine (@def:mnct-monoidal-transformation) ve Bölüm 5'teki örgülere (@eq:brcr-hexagons) ihtiyacınız var. F6'dan [[adjunction|eşleniklikleri]] (@thm:adj-unit-counit), [[closed-monoidal-category|kapalı monoidal kategorileri]] (@def:mcc-closed) ve [[abelian-category|Abel kategorilerini]] (@def:abc-abelian) kullanırız. A6'dan [[projective-module|projektif modülleri]] (@thm:proj-equivalent) kullanırız. Son kısım Catalan sayılarıyla (@def:catalan-number) sayar.

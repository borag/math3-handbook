---
title: "Varyasyon ilkeleri"
source: content/C8-classical-mechanics/03-variational-principles/index.md
source_hash: "3b675ec1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir boncuk, bir tel üzerinde sürtünmesiz kayar; orijinde durgun hâlden başlar ve daha aşağıda, yana doğru bir noktaya gider. Telin hangi biçimi en kısa süreyi verir? @fig:varp-opening içindeki resim, $(0, 0)$'dan $(\pi, 2)$'ye giden üç tel gösterir; $y$ aşağıya doğru ölçülür. Düz tel en kısa olandır, ama boncuğa bu telde $1.18904$ s gerekir. Bir sikloit yayı üzerinde ise $1.00303$ s gerekir. Bu bölüm, başka hiçbir grafiğin bu kadar hızlı olmadığını ispatlar.

::: figure fig:varp-opening {fig=c8-varp-opening width=0.75}
Orijinden $(\pi, 2)$'ye üç tel, metre cinsinden, $g = 9.81$ m/s$^2$ ile: doğru parçası, düşey olarak başlayan çember yayı ve $x = \theta - \sin\theta$, $y = 1 - \cos\theta$ sikloidi. Noktalar, boncuğu her telde $0.4$ s ve $0.8$ s sonra gösterir.
:::

Bütün bir eğriye bağlı olan bir süre, bir uzunluk ya da bir alan bir fonksiyoneldir. En küçük değerini bulmak için, analizin bir fonksiyon için yaptığını yaparız: eğriyi biraz oynatırız ve ilk değişimin sıfır olmasını isteriz. Bu koşul, eğri için bir diferansiyel denklemdir. Lagranjiyenin integrali için bu, Bölüm 2'deki Lagrange denklemidir. Demek ki mekaniğin hareketleri bu türden bir problemin çözümleridir ve problemin ifadesine hiçbir harita girmez. Aynı fikir, potansiyelsiz hareketlerin jeodezik olduğunu ve enerjisi aynı olan hareketlerin başka bir metriğin jeodezikleri olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonelin birinci varyasyonunu hesaplamak ve hangi eğrilerin onun için durağan olduğunu söylemek;
- Euler-Lagrange denklemini türetmek ve ilk integralini kullanmak;
- brakistokron problemini ve iki halka arasındaki zincir eğrisi problemini çözmek;
- Hamilton ilkesini ifade edip ispatlamak ve osilatörün bir hareketinin etkiyi ne zaman en küçük yaptığına karar vermek;
- bir fonksiyonelin, bir integral kısıtı altındaki durağan eğrilerini bir çarpanla bulmak;
- serbest hareketi jeodezik hareket olarak, enerjisi aynı olan hareketleri de Jacobi metriğinin jeodezikleri olarak betimlemek;
- Hamilton ilkesini Maupertuis ve Fermat ilkeleriyle karşılaştırmak;
- ayrık bir etkinin durağan bir eğrisini Newton yöntemiyle hesaplamak.

## Ön koşullar

Bölüm 2'den [[tangent-bundle|teğet demet]] üzerindeki Lagranjiyenler, Lagrange denklemleri, doğal sistemler ve enerji gerekir. Bölüm 1'den enerjinin korunumu (@thm:nwtn-energy) ve Kepler yörüngeleri (@thm:nwtn-kepler-orbit) gerekir. N2'den integral altında türev alma (@lem:li-differentiate-under) ve kapalı fonksiyon teoremi (@thm:implicit-function-two-variables) gerekir. N4'ten Picard-Lindelöf teoremi (@thm:exu-picard-lindelof) gerekir. G4'ten [[riemannian-metric|Riemann metrikleri]] ve bir eğrinin uzunluğu (@def:tlie-riemannian-metric, @def:tlie-length) gerekir.

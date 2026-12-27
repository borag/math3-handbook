---
title: Süreklilik fonksiyonu üzerine Easton teoremi
source: content/F9-forcing/08-easton/index.md
source_hash: "3a09fd84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'da $2^{\aleph_0}$'ı büyük yaptık. Bölüm 7'de $2^{\aleph_0} = \aleph_1$ eşitliğini koruduk ve $2^{\aleph_1}$'i büyük yaptık. Ama bir modelde sonsuz sayıda kardinal vardır ve hepsini denetlemek istiyoruz. $2^{\aleph_0} = \aleph_3$, $2^{\aleph_1} = \aleph_5$ ve $2^{\aleph_2} = \aleph_{\omega + 1}$ aynı anda doğru olabilir mi? $2^\kappa$ değerleri için hangi planlar mümkündür?

ZFC iki yasa ispatlar. Değerler azalmaz ve $2^\kappa$'nın kofinalitesi $\kappa$'dan büyüktür. William Easton, tezinde düzenli $\kappa$ kardinalleri için yalnızca bu yasaların bulunduğunu ispatladı. Her ikisine de uyan her plan, bir modelde doğrudur. Tekil kardinaller için cevap farklıdır ve ZFC orada çok daha fazlasını ispatlar.

@fig:east-opening üç modeldeki ilk değerleri gösteriyor.

::: figure fig:east-opening {fig=f9-east-opening width=0.92}
Üç modelde $n \le 5$ için $2^{\aleph_n}$ değeri. Daireler ve düz çizgi: GCH. Kareler ve kesikli çizgi: $2^{\aleph_0} = \aleph_3$ ve $2^{\aleph_1} = \aleph_5$. Üçgenler ve noktalı çizgi: her $n \le 5$ için $2^{\aleph_n} = \aleph_{\omega + 1}$. $\aleph_{\omega + 1}$ satırı bir boşluğun üstünde durur.
:::

Kısım 8.1 iki yasayı ifade eder. Kısım 8.2 bir düzenli kardinaldeki değeri değiştirir. Kısım 8.3 iki değeri iki adımda değiştirir ve yanlış sıra kardinalleri yok eder. Kısım 8.4 sırayı zararsız kılan lemmayı ispatlar. Kısım 8.5 ve 8.6 bütün bir plan için bir kısmi sıralı küme kurar ve Easton teoremini ispatlar. Kısım 8.7 kardinallerin bir öz sınıfı için bir taslaktır. Kısım 8.8 tekil kardinalleri ve Silver teoremini ele alır. Kısım 8.9'da bir program, bu bölümün modellerinde $\aleph_\alpha^{\aleph_\beta}$ değerini hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- süreklilik fonksiyonu için bir planı iki yasaya göre test etmek;
- bir GCH modeli üzerinde $\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$ ile zorlamadan sonra $2^\mu$'nün bütün değerlerini bulmak;
- yanlış sırada zorlarsanız hangi kardinallerin kaybolduğunu söylemek;
- Easton lemmasını ispatlamak ve onu bir çarpımın küçük bir parçasında yeni alt kümeleri bulmak için kullanmak;
- verilen bir plan için Easton çarpımını kurmak ve onu bir düzenli kardinalde ayırmak;
- bu modellerde tekil bir $\kappa$ için $2^\kappa$'yı hesaplamak;
- Silver teoremini hemen hemen ayrık fonksiyonlar ve Fodor lemması ile ispatlamak.

## Ön koşullar

Bölüm 4-7'ye ihtiyacınız var. Bölüm 5'ten zorlama teoremini (@thm:fnam-truth, @thm:fnam-definability), güzel adları (@def:fnam-nice-name) ve tutarlılık üzerine teoremi (@thm:fnam-consistency) kullanırız. Bölüm 7'den $\theta$-zincir koşulunu (@def:pcar-cc), kapalı kısmi sıralı kümeleri (@def:pcar-closed), bir kardinalin yeni alt kümeleri üzerine teoremi (@thm:pcar-add-subsets) ve çarpım teoremini (@thm:pcar-product) kullanırız. F3'ten kofinaliteyi (@def:cof-cofinality), König teoreminin sonucunu (@cor:cof-cof-power), GCH altında kuvvetleri (@prop:cof-gch-powers), durağan kümeleri (@def:club-stationary) ve Fodor lemmasını (@thm:club-fodor) kullanırız.

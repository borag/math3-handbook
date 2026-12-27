---
title: "Gödel: L'de AC ve GCH doğrudur"
source: content/F9-forcing/03-choice-gch-in-l/index.md
source_hash: "2d7caffb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaç tane gerçek sayı vardır? Cantor, cevabın en küçük sayılamaz kardinal $\aleph_1$ olup olmadığını sordu. Altmış yıl boyunca hiç kimse onun süreklilik hipotezinin çürütülüp çürütülemeyeceğini bilmedi. 1938'de Gödel, kümeler teorisinin aksiyomları tutarlıysa bu hipotezin çürütülemeyeceğini gösterdi. Onun ispatı doğum günleri hakkında bir hikâyedir. @fig:gchl-opening bu hikâyenin son sahnesini gösteriyor.

::: figure fig:gchl-opening {fig=f9-gchl-opening width=0.95}
$\mathbf{L}$'nin $\omega_1$'e kadar ve ötesindeki aşamaları. Her sayılabilir aşama $L_\alpha$ sayılabilirdir, bu yüzden en az bir gerçek sayıyı kaçırır ve yeni gerçek sayılar (noktalar) daha sonraki sayılabilir aşamalarda gelir. Bu bölüm, $\mathbf{V} = \mathbf{L}$ ise $\omega_1$'de ya da daha sonra hiçbir yeni gerçek sayının gelmediğini gösterir. Demek ki tam olarak $\aleph_1$ tane gerçek sayı vardır.
:::

Bölüm 2, inşa edilebilir evren $\mathbf{L}$'yi kurdu ve ZF'nin onda doğru olduğunu gösterdi. Bu bölümde onun inşasının ince sırasına bakıyoruz. Bu sıra, aksiyomların açık bıraktığı soruları cevaplar: seçim aksiyomu, genelleştirilmiş süreklilik hipotezi ve Suslin'in gerçek doğru üzerine bir problemi.

Kısım 3.1, bir gerçek sayının ne zaman ortaya çıktığını sorar. Kısım 3.2, $\mathbf{L}$'nin bütün kümelerini bir listeye koyar ve bu, orada seçim aksiyomunu ispatlar. Kısım 3.3'te ana araç, yani yoğunlaşma lemması vardır: bir aşamanın küçük bir parçası, küçük bir aşamanın bir kopyasıdır. Kısım 3.4, $\mathbf{L}$'de GCH'yi ispatlar ve Kısım 3.5, aksiyomlardan yapılan ispatlar için bundan ne çıktığını söyler. Kısım 3.6, $\omega_1$'in her alt kümesi için işe yarayan, sayılabilir tahminlerden oluşan bir liste bulur. Kısım 3.7, bu listeyi kullanarak gerçek doğruya benzeyen ve ayrılabilir olmayan bir doğru kurar. Kısım 3.8, $\mathbf{L}$'ye $\omega_1$'in bir alt kümesini ekler. Kısım 3.9'da bir program ilk 65 536 kümeyi sıralar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki inşa edilebilir kümeyi aşamaya, formüle ve parametrelere göre karşılaştırmak;
- $\mathbf{V} = \mathbf{L}$ altında seçim aksiyomunu ve GCH'yi ispatlamak;
- $L_{\omega_2}$'nin sayılabilir bir alt modelini çökertmek ve $\omega_1$'in ve alt kümelerinin görüntülerini bulmak;
- Gödel'in teoreminin ZFC'deki ispatlar hakkında ne söylediğini ve ne söylemediğini açıklamak;
- elmas ilkesini ifade etmek ve onu $\omega_1$ uzunluğunda bir inşada kullanmak;
- ZFC'de bir Aronszajn ağacı ve $\Diamond$'dan bir Suslin ağacı kurmak, bir Suslin doğrusunu bir Suslin ağacına, bir Suslin ağacını da bir Suslin doğrusuna dönüştürmek.

## Ön koşullar

Bölüm 2'ye, her şeyden önce @thm:cstr-recognition içindeki $\sigma$ cümlesine, Bölüm 1'den de çöküşe (@lem:absm-collapse) ve sayılabilir elemanter alt modellere (@sec:absm-elementary-submodels) ihtiyacınız vardır. F2'den Löwenheim ve Skolem'in aşağı doğru teoremine (@thm:lsk-downward) ihtiyacınız vardır. F3'ten kardinallere, kofinaliteye, club kümelere ve durağan kümelere (@def:club-stationary) ihtiyacınız vardır.

---
title: Bir telefon hattı
source: content/P5-information-theory/10-gaussian-channel/01-gchn-opening.md
source_hash: "4a4f85a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir telefon hattı 3100 Hz genişliğindeki bir bandın frekanslarını geçirir, başka hiçbir şeyi geçirmez. Yolda gürültü eklenir. Sinyalin gücü gürültünün gücünün 1000 katıdır. Hat bir saniyede kaç bit taşıyabilir?

@sec:gchn-parallel kısmında, 3100 Hz'lik bir bandın göndericiyi her saniyede 6200 gerçek sayı seçmekte serbest bıraktığını göreceğiz. Demek ki soru ikiye ayrılır. Bir gerçek sayı gürültünün içinden kaç bit taşıyabilir? Ve neden 6200 sayı?

Birinci soruya kaba bir cevap şöyledir. Bütün sayıları gürültünün tipik büyüklüğü biriminde ölçün. Gürültünün gücü 1'dir, demek ki karesinin ortalaması 1'dir. Sinyalin gücü 1000'dir, demek ki sayılarının tipik büyüklüğü $\sqrt{1000} = 31.6$'dır. Alıcı, birbirine 1'den çok daha yakın olan iki değeri ayıramaz. Demek ki bir sayı yaklaşık 32 değer arasındaki seçimi taşır ve bu yaklaşık $\log 31.6 = 4.98$ bittir.

Doğru olamayacak kadar kaba görünür, ama neredeyse kesin değeri verir. Bu bölüm en büyük oranın her sayı için şu kadar bit olduğunu ispatlar:
$$ C = \frac12 \log \Big( 1 + \frac PN \Big) $$
burada $P$ sinyalin gücü, $N$ gürültünün gücüdür. $\frac PN = 1000$ için bu 4.984 bittir. Hat bir saniyede $6200 \cdot \frac12 \log 1001 = 30\,898$ bit taşır ve ne kadar uzun olursa olsun hiçbir kod daha iyisini yapamaz.

Bu hattın gürültüsü zayıftır. @fig:gchn-channel içinde gürültü çok daha güçlüdür: orada sinyalin gücü gürültünün gücünün yalnızca dört katıdır.

Planın dört parçası vardır.

1. *Bir gerçek sayının entropisi nedir?* @sec:gchn-entropy toplamın yerine bir integral koyar. Elde edilen $h(X)$ bitleri saymaz, ama böyle iki değerin farkı sayar.
2. *En belirsiz dağılım hangisidir?* Verilen bir güç için bu normal dağılımdır (@sec:gchn-maximum). Bu, $C$'nin formülünü verir (@sec:gchn-channel).
3. *$C$ gerçek bir sınır mıdır?* @sec:gchn-coding, $C$'nin altındaki her oranın olanaklı olduğunu, @sec:gchn-converse ise $C$'nin üstündeki hiçbir oranın olanaklı olmadığını ispatlar.
4. *Zamana bağlı sinyaller için durum nedir?* @sec:gchn-parallel bir gücü birkaç kanal arasında paylaştırır ve bandı bir saniyede 6200 sayıya dönüştürür.

::: check chk:gchn-opening
1. Sinyalin gücü gürültünün gücünün 15 katıdır. Formül her sayı için kaç bit verir?
2. Gürültü olmadan bir gerçek sayı istenen miktarda veri taşıyabilir. Bir milyon biti $[0, 1]$ aralığındaki bir sayıya nasıl yerleştirirdiniz?
3. Biri şöyle diyor: “İki kat güçle hat iki kat bit taşır.” Telefon hattı için gerçek kazancı hesaplayın.
:::

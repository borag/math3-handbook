---
title: Ekstremal ilke
source: content/D11-olympiad-combinatorics/04-extremal/index.md
source_hash: "08591f44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:xtr-opening içindeki yedi nokta dokuz doğru belirler. Doğruların altısı noktalardan üçünü, üçü ise yalnızca ikisini taşır. 1893'te J. J. Sylvester şunu sordu: Sonlu sayıda nokta aynı doğru üzerinde değilse, bu noktalardan tam olarak ikisinden geçen bir doğru her zaman var mıdır? Cevap evettir. En kısa ispat bu doğruyu arama yapmadan bulur. Bir noktadan ve başka iki noktadan geçen bir doğrudan oluşan bütün ikililer arasında uzaklığı en küçük olan ikiliyi alın. Bu doğru noktalardan tam olarak ikisini taşır.

::: figure fig:xtr-opening {fig=d11-xtr-opening}
Bir üçgenin köşeleri, kenarlarının orta noktaları ve ağırlık merkezi $P$. Düz çizilen altı doğru noktalardan üçer tanesini, kesikli çizilen üç doğru ikişer tanesini taşır. Bir noktadan ve onu içermeyen bir doğrudan oluşan bütün ikililer arasında $P$ ile kalın çizilen $\ell$ doğrusu birbirine en yakın olanlardır ve $\ell$ noktalardan tam olarak ikisini taşır.
:::

Bu bölümün yöntemi budur. Bir nesnenin var olduğunu ya da bir konfigürasyonun imkânsız olduğunu ispatlamak için, bir niceliği olabildiğince büyük ya da olabildiğince küçük yapan bir nesne seçin ve bu seçimin ne verdiğine bakın. Nicelik sonlu sayıda değer alıyorsa ya da doğal sayılarda değer alıyorsa seçim mümkündür. Sonra küçük bir argüman, ekstremal nesnenin istediğimiz özelliğe sahip olduğunu gösterir, çünkü aksi hâlde daha iyi bir nesne bulunurdu.

Kısım 1 yöntemi ifade eder ve sayılar üzerinde dener. Kısım 2 bir çizgede en uzun bir yolu alır ve uzun döngüler bulur. Kısım 3 en yakın bir nokta çiftini alır ve Sylvester ile Gallai teoremini ispatlar. Kısım 4 en küçük bir karşı örneği alır ve onu 1988 olimpiyatının 6. problemiyle sonsuz bir inişe dönüştürür. Kısım 5 toplamı en küçük yapan düzeni alır ve kırmızı ile mavi noktaları kesişmeyen doğru parçalarıyla birleştirir. Son ispat bir süreç de verir ve Bölüm 3'teki monovaryant geri döner.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problem için ekstremal bir nesne seçmek ve onun neden var olduğunu söylemek;
- ispatlarda en uzun bir yolu, derecesi en büyük bir köşeyi ve en yakın bir nokta çiftini kullanmak;
- Sylvester-Gallai teoremini Kelly'nin argümanıyla ispatlamak;
- doğal sayılarla ilgili bir önermeyi en küçük bir karşı örnekle ya da IMO 1988, Problem 6'nın inişi dâhil, sonsuz bir inişle ispatlamak;
- bir düzeni yerel bir değişiklikle iyileştirmek ve Putnam 1979, Problem A4'teki gibi, en iyi düzende kusur olmadığı sonucuna varmak.

## Ön koşullar

F1 Bölüm 7'den [[well-ordering-principle|iyi sıralama ilkesini]] ve doğal sayılar kümesinin [[least-element|en küçük elemanını]], F1 Bölüm 3'ten [[proof-by-contradiction|çelişkiyle ispatı]] ve [[irrational-number|irrasyonel sayıları]] bilmeniz gerekir. D1'den, Bölüm 9 ve 10'dan, [[graph-path|yolları]], [[graph-cycle|döngüleri]] ve bir köşenin [[vertex-degree|derecesini]] bilmeniz gerekir. Kısım 5 için bu kitabın Bölüm 3'ünden [[monovariant|monovaryantı]] bilmeniz gerekir.

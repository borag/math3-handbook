---
title: ω'nın yeni bir alt kümesi
source: content/F9-forcing/04-forcing-posets/01-fpos-opening.md
source_hash: "eed61ec3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri size $\omega$'nın alt kümelerinden oluşan bir $a_0, a_1, a_2, \dots$ listesi veriyor. Siz listede olmayan bir $b \subseteq \omega$ kümesi istiyorsunuz.

## Beş küme ve bir altıncısı

Liste şöyle başlasın:
$$ a_0 = \emptyset, \quad a_1 = \omega, \quad a_2 = \{0, 2, 4, \dots\}, \quad a_3 = \{2, 3, 5, 7, \dots\}, \quad a_4 = \{0, 1, 4, 9, \dots\} . $$
$b$'yi sonlu parçalardan kurarız. Bir *parça*, “$k$, $b$'dedir” ya da “$k$, $b$'de değildir” biçimindeki kararların sonlu bir kümesidir. Onu, değerleri 0 ve 1 olan sonlu bir $p$ fonksiyonu olarak yazarız. $p(k) = 1$ değeri $k \in b$ olduğunu, $p(k) = 0$ değeri ise $k \notin b$ olduğunu söyler. $p$'nin $k$'de bir değeri yoksa $k$ hakkında hiçbir karar verilmemiştir.

Boş parçayla, $p_0 = \emptyset$ ile başlarız. Şimdi listeyi baştan sona izleriz ve her seferinde olabildiğince az karar veririz.

- $b \ne a_0$. $0 \in b$ kararını veririz. Parça $p_1 = \{(0, 1)\}$ olur.
- $b \ne a_1$. $1 \notin b$ kararını veririz. Parça $p_2 = \{(0, 1), (1, 0)\}$ olur.
- $b \ne a_2$. Çift sayılar kümesi, parçamız gibi, 0'ı içerir ve 1'i içermez. Bu yüzden yeni bir karara ihtiyacımız vardır ve $2 \notin b$ kararını alırız. Parça $p_3 = \{(0, 1), (1, 0), (2, 0)\}$ olur.
- $b \ne a_3$. 0 sayısı $b$'dedir ve asal değildir. Yapılacak bir şey yoktur.
- $b \ne a_4$. 1 sayısı bir karedir ve $b$'de değildir. Yine yapılacak bir şey yoktur.

Bunlar @fig:fpos-opening içindeki satırlardır. Beş adımdan sonra $b$'nin üç değerini biliriz. Daha sonra $3, 4, 5, \dots$ hakkında ne karar verirsek verelim, $b$ kümesi listenin ilk beş kümesinden farklıdır. Bu şekilde devam edersek “$b \ne a_n$” talebini her $n$ için karşılarız. Parçalar büyür ve hepsi birlikte, listede olmayan bir $b$ kümesi verir. (Bir $k$ hakkında hiçbir zaman karar verilmezse onu $b$'nin dışında bırakırız.)

Bu, Cantor'un köşegen yönteminin daha fazla özgürlük tanıyan hâlidir: her talep için boşta olan herhangi bir sayıyı kullanırız.

## Talep nedir?

Yöntem başka talepler için de işe yarar. Örneğin:

- $b$'nin 1000'den büyük bir elemanı vardır;
- $b$ art arda 100 sayı içerir;
- en az bir $m \ge 1000$ için, $m$'den küçük sayıların %90'ından fazlası $b$'dedir.

Bunların her biri sonlu bir parçayla karşılanabilir ve *elimizde zaten bulunan her parçadan yola çıkarak karşılanabilir*. Üçüncü talebi ve yalnızca $k$'den küçük sayılar hakkında karar veren bir parçayı alalım. $k$'nin altındaki karar verilmemiş sayıları $b$'nin dışında bırakırız, sonra $n = k, k + 1, \dots, m - 1$ için $n \in b$ kararını veririz. $m$'den küçük sayılar arasında $b$'nin elemanlarının payı en az $(m - k)/m$ olur. $m = 10 k + 1000$ için bu pay $9/10$'dan büyüktür.

Bunu “$0 \in b$” isteğiyle karşılaştırın. Bu istek bir parçayla karşılanabilir ama her parçadan yola çıkarak karşılanamaz: $0 \notin b$ kararından sonra artık kaybedilmiştir. “$b$ sonludur” isteği ise hiçbir zaman bir parçayla karşılanmaz, çünkü her parça daha da büyüyebilir. Bu iki isteğe talep demeyiz. Demek ki bir talep, parçalardan oluşan ve şu özelliği taşıyan bir $D$ kümesiyle verilir: her $p$ parçasının $q \in D$ olan bir $q \supseteq p$ genişlemesi vardır. Kararlarının hepsi $b$ için doğru olan bir parça $D$'de bulunuyorsa, $b$ kümesi $D$ talebini karşılar.

## Kaç talep?

Talepler bir $D_0, D_1, D_2, \dots$ listesi oluşturuyorsa, bir $b$ kümesi hepsini birden karşılar. $n$ numaralı adım $D_n$ ile ilgilenir.

Hiçbir küme taleplerin *hepsini* karşılayamaz. $b$ herhangi bir küme olsun ve $D_b$, $b$ ile en az bir yerde uyuşmayan parçaların kümesi olsun. Her $p$ parçasının $D_b$'de bir genişlemesi vardır: $p$'nin hakkında karar vermediği bir $k$ sayısı alın ve onun hakkında $b$'ye aykırı karar verin. Demek ki $D_b$ bir taleptir ve $b$ onu karşılamaz. Her küme, kendisinden farklı olma talebinde başarısız olur.

Şimdi $M$, Kısım 1.7'deki anlamıyla ZFC'nin sayılabilir geçişken bir modeli olsun. $M$'nin elemanı olan taleplerin sayısı sayılabilirdir, çünkü $M$ sayılabilirdir. Bu yüzden $M$'nin her talebini karşılayan bir $b$ kümesi vardır. $a \in M$ ve $a \subseteq \omega$ koşullarını sağlayan her $a$ için $D_a$ talebi $M$'dedir, çünkü $M$ onu $a$'dan tanımlayabilir. Demek ki $b \ne a$ olur ve $b$, $M$'de olmayan bir doğal sayılar kümesidir.

$b$ neye benzer? $b$'nin bir elemanını bile söyleyemeyiz, çünkü kuruluş $M$'nin bütün taleplerinin bir listesine bağlıdır. Ama onun hakkında çok şey biliriz. $b$ kümesi art arda 100 sayı, ayrıca art arda bir milyon sayı içerir, çünkü bunlar $M$'nin talepleridir. Aynı nedenle art arda bir milyon sayıyı da dışarıda bırakır. Sonsuz sayıda $m$ için, $m$'den küçük sayıların %99'undan fazlası $b$'dedir. Sonsuz sayıda başka $m$ için, bunların %1'inden azı $b$'dedir. Demek ki $b$, payın yarıya yakın kalmasını beklediğiniz yazı tura atışlarının sonucuna benzemez. $M$'nin bir taleple betimleyebildiği her özellik $b$'nin bir özelliğidir. Bu anlamda $b$'nin hiçbir ayırt edici yanı yoktur.

::: check chk:fpos-opening
1. Listenin sonraki kümesi $a_5 = \{0, 5, 10, \dots\}$ olsun. $p_3$ parçası $b \ne a_5$ talebini karşılar mı? Karşılamıyorsa, karşılayan bir genişleme verin.
2. Bu isteklerden hangileri taleptir: “$5 \notin b$”; “5'in en az bir katı $b$'de değildir”; “en az bir $m \ge 1$ için, $b$'nin $m$'den küçük elemanları arasında çift sayılar tek sayılardan fazladır”?
3. $b$, $M$'nin elemanı olan her talebi karşılasın. $b$'nin sonsuz sayıda asal sayı içerdiğini gösterin.
:::

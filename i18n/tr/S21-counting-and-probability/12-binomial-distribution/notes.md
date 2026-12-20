---
title: Notlar
source: content/S21-counting-and-probability/12-binomial-distribution/notes.md
source_hash: "c8c96030"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Jacob Bernoulli, başarı olasılığı sabit olan tekrarlı denemeleri, ölümünden sekiz yıl sonra 1713'te basılan *Ars conjectandi* adlı kitabında inceledi [@bernoulli1713]. Başarı sayısının dağılımı bu kitaba dayanır ve bu denemeler bugün onun adını taşır [@miller2026b]. Bernoulli, kitabın dördüncü kısmında deneme sayısı büyük olduğunda başarı oranının, 1'e yakın bir olasılıkla başarı olasılığına yaklaştığını ispatladı. Bu, ilk büyük sayılar yasasıdır [@bernoulli1713]. @fig:bdi-grow ve @exr:bdi-how-many arkasındaki gerçek budur.

Abraham de Moivre, deneme sayısı büyük olduğunda binom dağılımının sütunlarının çan biçimli bir eğriyi izlediğini buldu. Bunu 1733'te Latince, 1738'de kitabının ikinci baskısında İngilizce olarak bastırdı [@demoivre1738]. Bu eğri, S22'deki normal eğridir.

Adlar daha sonra geldi. Jeff Miller, “Bernoullian trials” adını J. V. Uspensky'nin 1937 tarihli bir kitabında buluyor. Dağılımın eski adı “binom yasası” idi. Karl Pearson “binom dağılımı” adını 1895 tarihli bir makalesinde, Ronald Fisher ise 1925 tarihli kitabında kullandı [@miller2026b].

@ex:bdi-arbuthnot örneğindeki akıl yürütme, John Arbuthnot'un 1710'da Kraliyet Cemiyeti'ne sunduğu kısa bir makaleden alınmıştır [@arbuthnot1710]. Arbuthnot, Londra'da 82 yıl boyunca doğan erkek ve kız çocuklarını karşılaştırdı. Makalesi, olasılığın toplumsal istatistikte belki de ilk kullanımıdır ve ilk biçimsel anlamlılık testidir [@oconnor2005ar]. @ex:bdi-pepys örneğindeki soru, Isaac Newton'a günlük yazarı Samuel Pepys'ten geldi [@mosteller1965].

## Buradan nereye

S22 İstatistik, @sec:bdi-decide kısmını önceden belirlenmiş kurallara sahip anlamlılık testlerine dönüştürür. Ayrıca $n$ büyük olduğunda normal eğriyi binom dağılımına bir yaklaşım olarak kullanır. P1 Olasılık cildi, büyük sayılar yasasını varyansı sonlu olan bütün rastgele değişkenler için ispatlar. Ayrıca $n$ büyürken ve $np$ sabit kalırken $\operatorname{Bin}(n, p)$ dağılımının limitini inceler. Bu limit Poisson dağılımını verir.

## Başka kitaplar

Grinstead ve Snell [@grinstead1997, Bölüm 3 ve 5], Bernoulli denemelerini ve binom dağılımını yazı tura simülasyonlarıyla ele alır ve kitap ücretsizdir. Blitzstein ve Hwang [@blitzstein2019], binom dağılımını hikâyeler ve gösterge değişkenleriyle çıkarır. Feller [@feller1968, Bölüm VI], binom dağılımının ve biçiminin klasik anlatımıdır. Mosteller [@mosteller1965], Pepys'in sorusunu ve tekrarlı denemelere dair başka kısa problemleri içerir.

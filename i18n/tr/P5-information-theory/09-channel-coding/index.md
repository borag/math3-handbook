---
title: Shannon'ın kanal kodlama teoremi ve kaynak-kanal ayrımı
source: content/P5-information-theory/09-channel-coding/index.md
source_hash: "9550b774"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dünya'ya bir resim gönderen bir uzay sondası düşünün. Sinyal o kadar zayıftır ki her on bitten biri yanlış ulaşır. Mühendisler her biti birçok kez tekrarlayabilir. O zaman resim neredeyse doğru ulaşır, ama bu haftalar sürer. Ya da hatalarla dolu bir resmi kabul edebilirler. Bu türden bir ödünleşme bir doğa yasası gibi görünür. @fig:ccth-repetition içindeki noktalar bunu gösteriyor: daha çok kopya hatayı düşürür, ama oranı da düşürür.

Claude Shannon 1948'de daha iyi bir yol olduğunu ispatladı. Her kanalın bir $C$ sayısı, yani kapasitesi vardır. $C$'nin altında hatalar, oran düşürülmeden, istediğimiz kadar küçük yapılabilir. Yalnızca daha uzun kod kelimelerine ihtiyacımız vardır. Bölüm 8, $C$'nin üstünde bunun olanaksız olduğunu gösterdi. Bu bölüm iyi haberi ispatlar.

::: figure fig:ccth-repetition {fig=p5-ccth-repetition width=1.0}
0.1 gürültüsü için, logaritmik ölçekte, orana göre bir bitin hatası. Noktalar 1, 3, 5, 7, 9 ve 11 kopyalı tekrarlardır. Boyalı bant, 0.531 kapasitesinin altındaki bütün oranları içerir. Teorem gereğince bu oranlardaki kodların hataları istediğiniz kadar küçük olabilir.
:::

Shannon'ın ispatı şaşırtıcıdır. Kodu para atışlarıyla seçer ve ortalama kodun iyi olduğunu gösterir. Demek ki iyi kodlar çok sayıda vardır, ama ispat size bir makinenin çözebileceği bir kod vermez. Bu yüzden iki yönde ilerliyoruz. Hatanın ne kadar hızlı düştüğünü ve kelimelerin ne kadar uzun olması gerektiğini soruyoruz. Bir yandan da kodları basitleştiriyoruz; sonunda silinti kanalı için hızlı bir kodlayıcısı ve hızlı bir çözücüsü olan bir kod elde ediyoruz.

Son kısım kitabın iki yarısını birleştirir. Bir kaynak Bölüm 5'teki gibi sıkıştırılır, sonuç bu bölümdeki gibi korunur ve uzun kelimeler için başka hiçbir plan daha iyisini yapamaz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki kelimenin ortak tipik olup olmadığına karar vermek ve iki bağımsız kelimenin ortak tipik olması olasılığını sınırlamak;
- kapasitenin altındaki her oranın ulaşılabilir olduğunu ispatlamak ve küçük bir ortalama hatadan küçük bir en büyük hataya geçmek;
- uzunluğu verilen en iyi kodun hatası için bir sınır hesaplamak ve kısa kelimeler için orandaki kaybı tahmin etmek;
- Gallager sınırını türetmek ve ondan hatanın ne kadar hızlı düştüğünü okumak;
- ikili simetrik kanal için doğrusal kodların neden yeterince iyi olduğunu açıklamak;
- silinti kanalı için bir kutupsal kod kurmak, çözücüsünü çalıştırmak ve kapasiteye ulaştığını ispatlamak;
- bir kaynağın bir kanaldan ne zaman gönderilebileceğini ve sıkıştırma ile korumanın neden ayrı ayrı planlanabileceğini söylemek.

## Ön koşullar

Bölüm 1: @thm:entr-chain-rule, @thm:entr-conditioning. Bölüm 2: @def:mutu-information, @prop:mutu-forms, @thm:mutu-concave-convex, @def:mutu-markov-triple, @thm:mutu-data-processing. Bölüm 4: @def:aepr-varentropy, @eq:aepr-chebyshev, @def:aepr-typical, @thm:aepr-rate-exists, @thm:aepr-markov-aep, @thm:aepr-markov-rate, @thm:aepr-smb. Alıştırmalar ayrıca @cor:aepr-ball ve @lem:aepr-type-class sonuçlarını kullanır. Bölüm 7: @def:cpty-dmc, @def:cpty-capacity, @thm:cpty-exists, @prop:cpty-examples, @thm:cpty-n-letters. Bölüm 8: @def:cnvs-code, @def:cnvs-achievable, @thm:cnvs-fano, @prop:cnvs-ml, @thm:cnvs-weak-converse, @prop:cnvs-bit-error, @thm:cnvs-strong-converse. P1: @thm:union-bound, @thm:markov-inequality, @thm:chebyshev-inequality, @thm:hoeffding, @thm:clt-mgf. N1: @prop:jensen-finite. Bir alıştırma N3'teki @thm:ms-packing-bound sonucunu kullanır.

Bütün alfabeler sonludur ve boş değildir, $\log$'un tabanı 2'dir ve $\ln$ doğal logaritmadır. $h$ fonksiyonu ikili entropidir; $I(p, W)$, girdi dağılımı $p$ olan $W$ kanalının karşılıklı bilgisidir. Bitlerle yazılan formüllerde, metnin belirttiği yerlerde toplamlar 2 modülünde alınır.

Programlar `examples/P5/coding2/` içindedir.

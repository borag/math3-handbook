---
title: Ayçiçekleri
source: content/D7-extremal-combinatorics/07-sunflowers/index.md
source_hash: "2ddf690d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Noktalar arasına istediğiniz kadar ayrıt çizin, ama bir kurala uyun. Hiçbir üç ayrıt bir noktayı paylaşamaz ve hiçbir üç ayrıt ikişer ikişer ayrık olamaz. Kaç ayrıt çizebilirsiniz? @fig:sunf-opening altı ayrıtlı bir resim gösteriyor.

::: figure fig:sunf-opening {fig=d7-sunf-opening width=1}
(a) Ortak noktası olmayan iki üçgen. Altı ayrıtın hiçbir üçü bir noktayı paylaşmaz ve hiçbir üçü ikişer ikişer ayrık değildir. (b) Her birinde dört nokta olan üç küme. Bunların herhangi ikisinin ortak noktası yalnızca işaretli noktadır, bu yüzden üç taç yapraklı bir ayçiçeği oluştururlar.
:::

Nokta sayısı ne olursa olsun, yedinci bir ayrıt mümkün değildir. Sonraki kısım bunu birkaç satırda ispatlar. Yasak resimler, yani bir noktadaki üç ayrıt ile üç ayrık ayrıt, ayrıtların oluşturabileceği üç taç yapraklı ayçiçeklerinin iki türüdür. Bir ayçiçeğinde herhangi iki kümenin kesişimi aynıdır.

$w$ noktalı kümeler için soru eski ve zordur. Erdős ve Rado 1960'ta, büyük bir $w$-küme ailesinin her zaman bir ayçiçeği içerdiğini ispatladı. Onların sınırı $w!$ gibi büyür ve $C^w$ biçiminde bir sınır olup olmadığını sordular. Bu bölüm bu biçime yakın bir sınır ispatlar ve ayçiçekleriyle neler yapılabileceğini gösterir.

Bölümün son parçası, küme aileleri üzerine başka bir eski soru hakkındadır. Boş olmayan en az bir elemanı olan sonlu bir aile, herhangi iki kümesinin birleşimini içeriyor. Kümelerin yarısında bulunan bir nokta olmak zorunda mıdır? Soru 1979'dan beri çözülmemiştir. Rastgele kümelerin entropisiyle daha zayıf bir sınır, yüzde 38'den fazlasını, ispatlıyoruz. Bu türden ilk sınır 2022 tarihlidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ayçiçeği içermeyen en büyük ikili ailelerini bulmak ve küçük $w$-küme ailelerinden büyük aileler kurmak;
- büyük bir aileden yayılmış bir linke geçmek ve rastgele bir bölüntüyle onun içinde bir ayçiçeği bulmak;
- iki sınırı kesin sayılarla karşılaştırmak ve her birinin hangi $w$ için daha iyi olduğunu söylemek;
- bir ailenin yerine ayçiçeklerinin çekirdeklerini koymak ve herhangi iki kümesi $t$ nokta paylaşan aileleri sınırlamak;
- entropi için dört kuralı kullanmak ve birleşime kapalı sonlu bir ailede en az bir noktanın, kümelerin en az $\frac{3 - \sqrt 5}{2}$ oranındaki kısmında bulunduğunu ispatlamak;
- büyük bir ailede hızlı bir programla bir ayçiçeği bulmak.

## Ön koşullar

D4 Bölüm 12'den [[sunflower]] tanımına (@def:kkc-sunflower) ve Erdős ile Rado'nun sınırına (@thm:kkc-erdos-rado) ihtiyacınız var. @sec:sunf-spread kısmı, aynı bölümden yayılmış aileleri (@def:kkc-spread) ve eşikler için sınırı (@cor:kkc-fknp) kullanır. Her ikisini de orada hatırlatıyoruz. Bölüm 6'dan $[n]$, $\mathcal{P}([n])$ ve $\binom{[n]}{k}$ gösterimlerine, bir karşılaştırma için de @thm:sset-ahlswede-khachatrian teoremine ihtiyacınız var. Entropi @sec:sunf-entropy kısmında açıklanır.

Bir ailenin üyesi olan bütün kümeler, @pit:sunf-infinite içindekiler dışında, sonludur. Bir ailede tekrarlanan üye yoktur. $\log$ fonksiyonu doğal logaritmadır, $\log_2$ ise 2 tabanında logaritmadır.

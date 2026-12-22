---
title: "Bézout teoremi"
source: content/G7-algebraic-varieties/07-bezout-theorem/index.md
source_hash: "449a2523"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:bzt-opening içinde bir parabol ile bir çember beş kez çizilmiştir. Dört, üç, iki ya da yalnızca bir ortak noktaları vardır. Ama bir sayma yolu her resimde $4$ verir. Dereceleri $d$ ve $e$ olan eğrilerin her zaman $de$ ortak noktası olması için ortak noktaları nasıl saymalıyız?

::: figure fig:bzt-opening {fig=g7-bzt-opening width=0.98}
$y = x^2$ parabolü ve beş çember. Bir ortak noktadaki sayı, çemberin denkleminde $(t, t^2)$ yerine konduktan sonra $t$ sıfırının mertebesidir. Her resimde sayıların toplamı $4$'tür.
:::

Parabolün noktaları $(t, t^2)$'dir. Bunları bir çemberin denkleminde yerine koyarsak $t$'nin derecesi $4$ olan bir polinomunu elde ederiz. Katlı kökleri sayar ve karmaşık köklere izin verirsek bunun dört kökü vardır. Son resimde polinom $t^4$'tür.

Eğrilerin çoğunun böyle bir parametrizasyonu yoktur. Bu yüzden önce her ortak nokta için, küçük bir halkanın boyutu olarak bir sayı tanımlarız. Yedi kural bu sayıyı hesaplar. Sonra, ortak bileşeni olmayan her eğri çifti için sayıların toplamının $de$ olduğunu ispatlarız.

Teorem bir eğrinin tekil noktalarının sayısını sınırlar ve büküm noktalarını sayar. Daha kesin bir biçimi, iki eğrinin bütün ortak noktalarından hangi eğrilerin geçtiğini söyler ve Pascal'ın altıgenlerle ilgili teoremi bunun özel bir durumudur. En sonda, herhangi bir boyuttaki bir projektif varyetenin derecesini tanımlar ve sayımı ona genişletiriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki eğrinin bir noktadaki kesişim sayısını kurallarla ya da tek terimlilerden oluşan bir tabanla hesaplamak;
- Bézout teoremini ifade edip ispatlamak ve bütün ortak noktaları bir resültantla bulmak;
- bir eğrinin tekil noktalarının sayısını sınırlamak ve büküm noktalarını saymak;
- bir formun ne zaman $AF + BG$ olduğuna Noether teoremiyle karar vermek;
- bir projektif varyetenin boyutunu ve derecesini Hilbert polinomundan bulmak;
- bir varyetenin bir hiperyüzeyle kesişimini katlılıklarla saymak.

## Ön koşullar

Bu kitaptan projektif Nullstellensatz (Bölüm 2), noktaların yerel halkaları ile Segre ve Veronese gömmeleri (Bölüm 3), hiperyüzey kesitlerinin boyutu (Bölüm 4) ve teğet uzaylar (Bölüm 5) gerekir. Ayrıca katlılıklar, mertebeler ve Hesse determinantı (Bölüm 6) gerekir.

Cebirden [[resultant|resültant]] ve Smith normal biçimi, A7'den [[local-ring|yerel halkalar]], [[artinian-ring|Artin halkaları]] ve dereceli bir modülün [[hilbert-polynomial|Hilbert polinomu]] (Bölüm 9) gerekir.

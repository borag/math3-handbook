---
title: Öklid'in postulatları
source: content/G2-classical-geometry/01-hilbert-axioms/01-hax-euclid.md
source_hash: "76bf2c36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[Öklid'in Elemanlar]{.idx} adlı eserinin I. Kitabı 23 tanım, 5 postulat ve 5 ortak kavramla başlar [@heath1908]. Tanımlar nesneleri betimler: nokta “parçası olmayan şeydir”, doğru da “genişliksiz uzunluktur”. Bu cümleler hiçbir ispatta kullanılmaz. İspatların kullandığı önermeler postulatlar ve ortak kavramlardır. Heath çevirisinde postulatlar şunların mümkün olmasını ister:

1. herhangi bir noktadan herhangi bir noktaya bir doğru çizmek;
2. sonlu bir doğruyu doğrultusunda kesintisiz uzatmak;
3. herhangi bir merkez ve uzaklıkla bir çember çizmek;
4. bütün dik açıların birbirine eşit olması;
5. iki doğrunun üzerine düşen bir doğru aynı taraftaki iç açıları iki dik açıdan küçük yapıyorsa, bu iki doğrunun sınırsız uzatıldığında açıların iki dik açıdan küçük olduğu tarafta kesişmesi.

Ortak kavramlar büyüklükler hakkında genel kurallardır. Birincisi, aynı şeye eşit olan şeylerin birbirine de eşit olduğunu söyler. Sonuncusu, bütünün parçadan büyük olduğunu söyler.

Öklid sonra I. Kitap'ta 48 önerme ispatlar ve her ispat postulatlara, ortak kavramlara ve önceki önermelere dayanır. Kısa bir ilk önermeler listesinden ve bunlardan çıkan bir ispat zincirinden oluşan bu biçim aksiyomatik yöntemdir. Yöntemin vaadi şudur: her teorem ilk önermelerden mantıkla çıkar, bu yüzden şekle hiç ihtiyaç duyulmaz.

## İlk ispattaki boşluk

I.1 önermesi, verilen bir $AB$ doğru parçası üzerine eşkenar üçgen kurar (@fig:hax-opening). 3. postulat, merkezi $A$ olan ve $B$'den geçen çemberi ve merkezi $B$ olan ve $A$'dan geçen çemberi verir. $C$, bu çemberlerin kesiştiği bir nokta olsun. O zaman $AC = AB$ olur, çünkü ikisi de birinci çemberin yarıçaplarıdır; ikinci çember için de $BC = AB$ olur. Birinci ortak kavram gereğince $AC = BC$ olur, böylece $ABC$ üçgeninin üç kenarı eşittir.

Listedeki hiçbir şey çemberlerin kesiştiğini söylemez. Bunun bir beğeni meselesi değil, gerçek bir boşluk olduğunu görmek için, beş postulatın da geçerli olduğu ve çemberlerin kesişmediği bir dünyaya ihtiyacımız var.

::: example ex:hax-rational-plane (Rasyonel düzlem)
Noktalar, rasyonel sayıların $(x, y)$ ikilileri olsun. Bir doğru, $a$, $b$, $c$ rasyonel ve $(a, b) \ne (0, 0)$ olmak üzere bir $ax + by = c$ denkleminin rasyonel çözümlerinin kümesi olsun. Bir çember, rasyonel bir merkezden belirli bir uzaklıkta bulunan rasyonel noktaların kümesi olsun. Uzunluklar ve açılar $\mathbb{R}^2$'deki gibi ölçülür.

Postulatlar bu dünyada geçerlidir. İki rasyonel nokta, rasyonel katsayılı bir doğru üzerinde yer alır, dolayısıyla 1. postulat geçerlidir. Bir doğrunun istediğimiz kadar uzakta rasyonel noktaları vardır, dolayısıyla 2. postulat geçerlidir. 3. postulat geçerlidir, çünkü herhangi bir rasyonel merkez ve çember üzerindeki herhangi bir rasyonel nokta alabiliriz. 4. postulat geçerlidir, çünkü açılar $\mathbb{R}^2$'deki gibi ölçülür. 5. postulat için, paralel olmayan rasyonel katsayılı iki doğru, rasyonel katsayılı iki doğrusal denklemin çözümünde kesişir ve Cramer kuralına göre bu çözüm rasyoneldir.

Şimdi $A = (0, 0)$ ve $B = (1, 0)$ olsun. İki çemberin ortak bir $(x, y)$ noktası $x^2 + y^2 = 1$ ve $(x - 1)^2 + y^2 = 1$ denklemlerini sağlar. Denklemleri çıkarırsak $2x - 1 = 0$ bulunur, yani $x = 1/2$ ve $y^2 = 3/4$ olur. $\sqrt{3}$ irrasyonel olduğu için hiçbir rasyonel $y$ için $y^2 = 3/4$ değildir. Dolayısıyla çemberlerin ortak noktası yoktur ve I.1 önermesi geçersiz olur.
:::

Öklid'in şekilleri başka boşlukları da gizler. Pek çok ispat bir noktanın bir üçgenin “içinde” olduğunu ya da bir doğrunun “aynı tarafında” bulunduğunu söyler ve hiçbir postulat bu sözcüklere anlam vermez. KAK eşlik kuralı olan I.4 önermesinin ispatı bir üçgeni başka bir üçgenin üzerine taşır ve hiçbir postulat bir şeklin biçimi değişmeden taşınabileceğini söylemez. Hilbert'in sonraki kısımlardaki cevabı, “arasında”, “içinde” ve “taraf” sözcükleri için sıralama aksiyomları ekler ve KAK'ın kendisini bir aksiyom olarak alır.

## Playfair aksiyomu

İki doğrunun ortak noktası yoksa bu doğrular paraleldir. Beşinci postulat açılardan söz eder, ama çağdaş kitapların çoğu yalnızca doğrulardan söz eden bir biçim kullanır. John Playfair bu biçimi 1795 tarihli Öklid baskısına koymuştur [@playfair1795].

::: definition def:hax-playfair (Playfair aksiyomu)
Şu önermeye **Playfair aksiyomu** (Playfair's axiom) denir: her $\ell$ doğrusu ve $\ell$ üzerinde olmayan her $P$ noktası için, $P$'den geçen ve $\ell$'ye paralel olan en çok bir doğru vardır.
:::

::: lean def:hax-playfair
:::

Aksiyom en çok bir paralel ister. Öklid, I.31 önermesinde, beşinci postulatı kullanmadan, en az bir paralelin var olduğunu ispatlar. Biz bunu Hilbert'in aksiyomlarından @prop:hax-alternate-angles önermesinde ispatlıyoruz. Dolayısıyla Öklid düzleminde $P$'den geçen tek bir paralel vardır. @sec:hax-neutral kısmında, diğer aksiyomlar geçerliyken Playfair aksiyomunun, her üçgenin açı toplamının $180^\circ$ olduğu önermesine denk olduğunu ispatlıyoruz. Beşinci postulat da aynı ortamda Playfair aksiyomuna denktir [@hartshorne2000, Bölüm 2].

::: check chk:hax-euclid
1. @ex:hax-rational-plane içindeki rasyonel düzlemde, $y = x$ doğrusu merkezi $(0, 0)$ olan ve $(1, 0)$ noktasından geçen çemberle kesişir mi?
2. Playfair aksiyomunun değillemesini “Bir $\ell$ doğrusu vardır” ile başlayan bir önerme olarak yazın.
3. I.1 önermesinin ispatı hangi ortak kavramı, nerede kullanır?
:::

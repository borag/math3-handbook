---
title: Dörtgenler
source: content/S7-shapes-area-and-volume/03-family-of-shapes/04-shp-quadrilaterals.md
source_hash: "3943e9ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lan'ın uçurtmasının, bir kitap sayfasının ve uzun bir tepsiden kesilmiş bir dilim kekin dört kenarı vardır. Bu kısımda dört kenarlı şekillere ad vereceksiniz. Onları paralel kenarlarına ve eşit kenarlarına göre ayıracaksınız.

## Dört kenar

**Dörtgen**, dört kenarı olan bir çokgendir. Dört köşesi ve dört açısı vardır ve dört açısının toplamı $360^\circ$ eder (@prop:prot-four-sides). Bir köşede buluşan iki kenar yan yanadır. Buluşmayan iki kenar karşılıklı kenarlardır.

İki dörtgeni zaten biliyorsunuz. [[rectangle|Dikdörtgen]], dört dik açısı olan bir dörtgendir. [[square|Kare]], dört dik açısı ve dört eşit kenarı olan bir dörtgendir.

İki kenarın [[parallel|paralel]] olduğunu göstermek için ikisine de aynı küçük ok ucunu çizeriz. İkinci bir paralel kenar çiftine iki ok ucu çizilir. Eşit kenarlar, Kısım 1'deki gibi eşit işaretler alır. @fig:shp-quads her iki işaret türünü de kullanıyor.

::: figure fig:shp-quads {fig=s7-shp-quads width=0.8}
İşaretleriyle dört dörtgen. Ok uçları paralel kenarları, çizgiler eşit kenarları gösterir.
:::

## Yamuklar ve paralelkenarlar

- **Yamuk**, en az bir çift paralel kenarı olan bir dörtgendir.
- **Paralelkenar**, iki çift paralel kenarı olan bir dörtgendir.

Yamuğun paralel kenarları çoğu zaman @fig:shp-quads içindeki (a) resminde olduğu gibi üstte ve altta çizilir, ama yamuk yan yatmış da olabilir.

::: pitfall pit:shp-trapezoid-meaning (Yamuğun iki anlamı)
Bazı kitaplar yamuğun tam olarak bir çift paralel kenarı olduğunu söyler. Bu kitapta yamuğun en az bir çifti vardır. Bu yüzden iki çift paralel kenarı olan paralelkenar da bir yamuktur. Her iki anlam da kullanılıyor, bu yüzden başka bir kitapta yamukları okurken hangi anlamın kullanıldığını kontrol edin. “En az bir” diyoruz, çünkü bu, Kısım 5'te göreceğiniz gibi, her ailenin içinde daha küçük aileleri tutmasını sağlar.
:::

Bir paralelkenarın kenarlarını ve açılarını ölçün. Karşılıklı kenarlar eşit çıkar, karşılıklı açılar da eşit çıkar. Nedeni şudur.

::: proposition prop:shp-para-opposite (Paralelkenarın karşılıklı kenarları ve açıları)
ABCD paralelkenarında karşılıklı kenarlar eşittir: AB, CD'ye eşittir ve BC, DA'ya eşittir. Karşılıklı açılar da eşittir: A köşesindeki açı C köşesindeki açıya eşittir ve B köşesindeki açı D köşesindeki açıya eşittir.
:::

::: proof (Neden işe yarar)
AC doğru parçasını çizin. Paralelkenarı ABC ve CDA üçgenlerine böler. AB ve DC kenarları paraleldir ve AC onları keser, bu yüzden Bölüm 2'deki Z kuralı BAC açısının DCA açısına eşit olduğunu söyler. Aynı biçimde AD ve BC paraleldir, bu yüzden DAC açısı BCA açısına eşittir. Böylece iki üçgenin AC kenarı ortaktır ve bu kenarın uçlarındaki açılar aynıdır. Onları kesip birini bir yarım dönüş kadar döndürün: öbürünün üzerine oturur. Demek ki AB, CD'ye eşittir, BC, DA'ya eşittir ve B köşesindeki açı D köşesindeki açıya eşittir. A köşesindeki açı BAC ve CAD açılarından oluşur, C köşesindeki açı da bunlara eşit iki açıdan oluşur. Bu yüzden bu ikisi de eşittir.
:::

## Eşkenar dörtgenler ve deltoitler

- **Eşkenar dörtgen**, dört kenarı eşit olan bir dörtgendir.
- **Deltoit**, iki çift eşit kenarı olan ve her çiftin iki kenarının yan yana olduğu bir dörtgendir.

Lan'ın @fig:shp-opening içindeki uçurtmasının üstte yan yana iki kısa kenarı, altta yan yana iki uzun kenarı vardır. Bu yüzden bir deltoittir. İngilizcede deltoidin adı “kite”, yani uçurtmadır: oyuncak adını bu şekilden alır. Eşkenar dörtgen, yana doğru itilmiş bir kareye benzer.

::: example ex:shp-name-the-shape (Şekle ad verin)
Bir karonun dört kenarı 3 cm'dir ve açılarından hiçbiri dik açı değildir. Dört kenarı da eşit olduğu için karo bir eşkenar dörtgendir. Kare değildir, çünkü kare için dik açılar gerekir.
:::

## Kareli kâğıda çizin

Kareli kâğıt bu şekilleri çizmenize yardım eder. Her köşeyi karelerin bir köşesine koyun ve bir köşeden sonrakine gitmek için kareleri sayın. İki kenarın her birini çizmek için yana doğru aynı sayıda kare ve yukarı doğru aynı sayıda kare gidiyorsanız bu iki kenar paraleldir. Kenarların sayımları aynı iki sayıyı kullanıyorsa bu iki kenar eşittir. Örneğin bir kenar için 1 kare yana ve 2 kare yukarı, öbürü için 2 kare yana ve 1 kare aşağı. @fig:shp-grid-draw üç şekli gösteriyor.

::: figure fig:shp-grid-draw {fig=s7-shp-grid-draw width=0.8}
Kareli kâğıt üzerinde bir yamuk, bir paralelkenar ve bir deltoit. Her köşe karelerin bir köşesine oturur.
:::

Paralelkenarda yatay iki kenar 3 kare yana gider, eğik iki kenar da 1 kare yana ve 2 kare yukarı gider. Deltoitte alttaki iki kenar 1 kare yana ve 2 kare yukarı ya da aşağı gider, üstteki iki kenar ise 1 kare yana ve 1 kare yukarı ya da aşağı gider.

::: check chk:shp-quads
1. Bir dörtgenin tam olarak bir çift paralel kenarı var. Yamuk mudur? Paralelkenar mıdır?
2. ABCD paralelkenarında AB 7 cm ve BC 4 cm'dir. CD ve DA kaç santimetredir?
3. Bir dörtgenin kenarları çevresinde sırayla 4 cm, 6 cm, 4 cm ve 6 cm'dir. Deltoit midir? Nedenini söyleyin.
:::

---
title: Notlar
source: content/D11-olympiad-combinatorics/08-colouring-tiling/notes.md
source_hash: "3d9649ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

@ex:tile-mutilated içindeki kesilmiş satranç tahtası, renklerle yapılan çözümünden daha eskidir. Filozof M. Black bu problemi 1946'da akıl yürütme üzerine bir kitapta sordu, M. Gardner ve S. W. Golomb de onu daha sonra geniş çevrelere tanıttı. R. E. Gomory, @thm:tile-gomory ispatını tek bir kapalı yolla buldu. R. Honsberger bunu 1973'te, genel okuyucu için yazılmış kısa ispatlar kitabında yayımladı [@honsberger1973].

Golomb, poliomino adını 1954'te, küçük poliominoların hangi tahtaları döşediğine boyamalarla karar veren bir makalede verdi [@golomb1954]. @thm:tile-tromino içindeki çeyrekler üzerinden tümevarım bu makaleden gelir. Daha sonraki kitabı, poliominolar üzerine kırk yıllık sonuçları bir araya toplar [@golomb1994]. D. W. Walkup 1965'te, T-tetrominoların $m \times n$ tahtayı ancak ve ancak 4 hem $m$'yi hem $n$'yi bölüyorsa döşediğini ispatladı [@walkup1965]. @prop:tile-t-tetromino içindeki koşul, onun teoreminin boyama yarısıdır.

N. G. de Bruijn 1969'da hangi tuğlaların bir kutuyu doldurduğunu inceledi ve bu amaçla @sec:tile-weights içindeki karmaşık boyamayı getirdi [@debruijn1969]. @thm:tile-integer-side içindeki tam sayı kenar teoremi, 1987'de on dört ispatını bir araya getiren S. Wagon sayesinde ünlendi [@wagon1987]. Yarım birimlerle yapılan ispat ve @exr:tile-integer-side-complex içindeki integralle yapılan ispat bunlardan ikisidir.

Bölümdeki iki olimpiyat problemi iki Uluslararası Matematik Olimpiyatı'ndan gelir. 1993'te İstanbul'da yapılan 34. olimpiyatın 3. problemi, @prop:tile-solitaire içindeki solitaire problemidir [@imo1993]. 2004'te Atina'da yapılan 45. olimpiyatın 3. problemi, @exr:tile-hooks içindeki kancalar problemidir [@imo2004]. Her iki problemde de gerekli koşulu bir boyama verir ve işin büyük kısmı yapıya gider.

At turları, tahtalar hakkındaki en eski problemler arasındadır ve Euler bunlar üzerine 1759'da yazdı. A. J. Schwenk 1991'de, hangi dikdörtgen tahtaların kapalı bir at turuna sahip olduğunu tam olarak buldu [@schwenk1991]. Satır sayısı sütun sayısından fazla olmayan bir tahtanın kapalı bir at turu vardır, ancak şu durumlar hariç: iki kenarı da tek sayıdır, satır sayısı 1, 2 ya da 4'tür ya da tahta $3 \times 4$, $3 \times 6$ ve $3 \times 8$ tahtalarından biridir. Dört satırlı durum @prop:tile-knight içindedir.

P. W. Kasteleyn [@kasteleyn1961] ve ondan bağımsız olarak H. N. V. Temperley ile M. E. Fisher [@temperley1961], 1961'de @eq:tile-kasteleyn formülünü buldu. Bir kristal yüzeyine iki atomlu molekülleri, yani dimerleri yerleştirmenin yollarının sayısını istiyorlardı. Kasteleyn, düzlemsel bir çizgenin mükemmel eşlemelerinin sayısını bir Pfaffian olarak, yani bir determinantın karekökü olarak yazdı ve bu yöntem bugün hâlâ çoğu bölgenin döşemelerini sayar.

## Buradan nereye

Bir tahtanın domino döşemesi, ızgara çizgesinin bir [[perfect-matching|mükemmel eşlemesidir]]. D1 Bölüm 12, iki parçalı bir çizgenin ne zaman mükemmel eşlemesi olduğuna karar veren Hall teoremini ispatlar ve @prop:tile-balance içindeki boyama koşulu, Hall koşulunun en basit durumudur. D3 Bölüm 2, bütün çizgelerdeki eşlemeler için Tutte teoremini ispatlar. D3 Bölüm 10, çizge sayımlarını determinantlar olarak yazar. @eq:tile-kasteleyn arkasındaki yöntem budur.

@sec:tile-counting içindeki program, D2 Bölüm 6'daki transfer matrisi yönteminin bir örneğidir. Profiller tablosu bir sütundan sonrakine sabit bir matrisle geçer. Bu yüzden sabit bir $m$ için $T(m, n)$ sayıları $n$ üzerinden bir doğrusal indirgeme bağıntısı sağlar ve üreteç fonksiyonları rasyoneldir. Bu bölümdeki iki, üç ve dört satır için indirgeme bağıntıları bu olgunun üç durumudur.

Sayılardan fazlasını kullanan boyamalar, J. H. Conway ve J. C. Lagarias'ın döşeme gruplarına ve W. P. Thurston'ın yükseklik fonksiyonlarına götürür. Bunlar, hiçbir boyamanın çözemediği bazı döşeme sorularına karar verir. Büyük bölgelerin domino döşemelerinin de kendine ait bir teorisi vardır. Elmas biçimli bir tahtada rastgele seçilen döşemeler köşelerin yakınında sabittir ve bir çemberin içinde rastgeledir. Bu olgu 1990'larda bulundu.

## Başka kitaplar

[@engel1998], birçok olimpiyat problemi içeren bir boyama ispatları bölümü ve oyunlar ile değişmezler üzerine bir bölüm içerir. [@golomb1994], küçük bulmacalardan her şeklin hangi tahtaları döşediğine dair teoremlere kadar poliominolar üzerine standart kitaptır. [@honsberger1973], Gomory ispatını ve bu bölümün tarzında tahtalar hakkında birkaç başka kısa ispatı verir. [@wagon1987], kısa ve okunaklı bir derlemedir ve on dört ispatı, tek bir problemin kaç farklı boyamaya izin verdiğini gösterir.

---
title: Notlar
source: content/F7-type-theory/03-curry-howard/notes.md
source_hash: "cb36ac03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Brouwer'in sezgiciliği, bir varlık önermesinin ispatının nesneyi bulmanın bir yolunu vermesini istedi. Heyting 1930'da sezgici mantığın kurallarını yazdı. Kolmogorov formülleri problemler, ispatlarını da çözümler olarak okudu [@kolmogorov1932]. @def:cuho-bhk tanımının maddeleri bu iki okumayı birleştirir. Gentzen doğal çıkarımı 1935'te ortaya koydu: sezgici sistem NJ ve klasik sistem NK [@gentzen1935]. Her bağlacın kurallarının çiftler hâlinde geldiğini, yani giriş ve eleme kurallarının bulunduğunu gördü. Bir giriş kuralından sonra gelen bir eleme kuralının kaldırılabileceğini de fark etti. Ama normal biçim teoremini yalnızca kendi sekuent hesabı için yayımladı. Prawitz 1965'te doğal çıkarım için normalleşmeyi ispatladı. Bunu $\vee$ ve $\exists$ için sıra değiştirme dönüşümleriyle ve alt formül özelliğiyle birlikte yaptı [@prawitz1965].

Curry 1934'te kombinatörlerin tiplerinin, koşullu önerme mantığının aksiyomları olduğunu gördü [@curry1934]. Curry ve Feys, fonksiyonellik teorisi ile koşullu önerme mantığı arasındaki eşlemeyi 1958 tarihli kitaplarında ortaya koydular [@curry1958]. Howard'ın 1969 tarihli, 1980'de yayımlanan notu bunu bütün bağlaçlarla doğal çıkarıma genişletti. İspatların normalleşmesini terimlerin indirgenmesiyle eşleştirdi. Aritmetiğin niceleyicilerini de tipleri terimlere bağlı olan terimlerle ele aldı [@howard1980]. Kripke sezgici mantığın modellerini 1965'te verdi [@kripke1965]. Statman 1979'da sezgici önerme mantığının PSPACE-tam olduğunu ispatladı [@statman1979]. Griffin 1990'da programlama dillerindeki kontrol operatörlerinin klasik yasaların tiplerine sahip olduğunu buldu [@griffin1990]. Lambek, çarpımlı tipli λ-hesabının Kartezyen kapalı kategorilerin iç dili olduğunu gösterdi. Scott ile birlikte yazdığı kitap ayrıntıları verir [@lambek1986].

## Buradan nereye

Bölüm 4, sezgici mantığın bir sekuent hesabı için kesme elemesi teoremini ispatlar. Alt formül özelliğini başka bir yoldan verir. Ayrıca ispatları sonuçtan yukarı doğru arayan bir karar yöntemi sunar. Bölüm 5 tipler üzerinde niceleyiciler ekler. Eşleme altında bu bölümün F sistemi, ikinci mertebeden önerme mantığıdır. Bu mantıkta $\wedge$, $\vee$ ve $\bot$, $\to$ ve $\forall$ ile tanımlanabilir. Bölüm 6 onun normalleşmesini ispatlar. Bölüm 7 bağımlı tipler $\Pi$ ve $\Sigma$'yı ekler. Bunlar eşlemeyi birinci mertebeden mantığın niceleyicilerine genişletir. @exr:cuho-howard1980 alıştırması bunu yapmaya başlar. Bölüm 8 tümevarımsal tipleri ekler ve bunların eleyicileri tümevarımla ispatlardır. Bölüm 12 Lean'e döner. Lean'in çekirdeği, bu türden ispat terimlerini, @sec:cuho-classical kısmındaki klasik aksiyomlar sabit olarak alınarak denetler. F6, Kartezyen kapalı kategoriler bölümünde, koşullu önerme ve tümel evetleme parçasının ispat terimlerinin morfizma olduğu kategorileri verir.

## Başka kitaplar

[@sorensen2006] bu bölümü ve daha fazlasını kapsar: sezgici mantık, doğal çıkarım ve normalleşmesi, Kripke modelleri, doluluk probleminin karmaşıklığı, kontrol operatörlü klasik mantık, F sistemi ve bağımlı tipler için eşleme. [@girard1989, Bölüm 3] eşlemeyi birkaç sayfada verir, Bölüm 4 normalleşmeyi derecelerle ispatlar, Bölüm 10 toplamları ve sıra değiştirme dönüşümlerini ele alır. [@vandalen2013] bir mantık ders kitabıdır. Sezgici mantık ve Kripke semantiği ile bunların tamlığı hakkında bir bölümü, doğal çıkarımın normalleşmesi hakkında da bir bölümü vardır. [@lambek1986] kategorik yönü geliştirir. Bu bölümün son kısmı ona kısa bir bakış sunar.

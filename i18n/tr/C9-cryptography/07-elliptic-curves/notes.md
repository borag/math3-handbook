---
title: Notlar
source: content/C9-cryptography/07-elliptic-curves/notes.md
source_hash: "6bcc9ebe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Miller ve Koblitz, eliptik eğrilerin nokta gruplarını kriptografi için birbirinden bağımsız olarak önerdi. Miller'ın makalesi, 1986'da yayımlanan CRYPTO '85 bildiri kitabındadır [@miller1986]; Koblitz'in makalesi 1987'de yayımlandı [@koblitz1987]. Küçük mertebeli noktalarla yapılan saldırılar daha sonra geldi. Lim ve Lee onları 1997'de $p$ modülündeki sayı grupları için betimledi [@limlee1997]; Biehl, Meyer ve Müller 2000'de geçersiz eğri saldırılarına dikkat çekti [@biehl2000]. 2006'da Bernstein, birinci koordinat üzerindeki merdivenle Curve25519'u verdi [@bernstein2006]; 2007'de Bernstein ve Lange, $d$ kare olmayan bir eleman olduğunda Edwards biçiminin tam bir toplama işlemi olduğunu gösterdi [@bernsteinlange2007]. Gallant, Lambert ve Vanstone, bir katın bir endomorfizmayla ikiye ayrılmasını 2001'de verdi [@gallant2001].

Bir logaritmanın sonlu bir cisme ilk aktarımı, Menezes, Okamoto ve Vanstone'un 1993 tarihli, Weil eşleşmesiyle yapılan aktarımıdır [@mov1993]. Anormal eğriler için Semaev, mertebesi $p$ olan noktalara yönelik bir yöntemi 1998'de [@semaev1998], Smart ise yükseltmeli yöntemi 1999'da yayımladı [@smart1999]. Eşleşme için Miller algoritması bir dergide 2004'te yayımlandı [@miller2004].

Eşleşmeler daha sonra bir araca dönüştü. Joux üç taraf arasında tek turda değişimi verdi [@joux2004]; Boneh ve Franklin, Shamir'in 1984 tarihli sorusunu cevaplayan kimlik tabanlı şifrelemeyi verdi [@bonehfranklin2003, Kısım 1]. Eşleşmeler için eğriler aileler hâlinde geldi ve IETF'nin belirtimi BLS12-381'i, beklenen 126 bitlik düzeyiyle verir [@sakemi2026, Kısım 4.2.1].

Charles, Goren ve Lauter süpertekil eğrilerin çizgesi üzerindeki özet fonksiyonunu [@charlesgorenlauter2009], Jao ve De Feo SIDH değişimini önerdi; De Feo'nun 2017 tarihli derlemesi ikisini de ele alır [@defeo2017, Kısım 13 ve 14]. CSIDH 2018'de ortaya çıktı [@castryck2018]. 2022'de Castryck ve Decru, SIDH'nin sırlarını burulma noktalarının görüntülerinden buldu [@castryckdecru2023] ve ardından NIST SIKE'ı dördüncü turundan eledi [@nistir8545, Kısım 3.4]. NIST Mayıs 2026'da SQIsign'ı ek imzalar sürecinin üçüncü turu için seçti [@nistir8610].

## Buradan nereye

Bölüm 8 eğrilerle imza atar. EdDSA, @sec:eccp-edwards kısmındaki Edwards biçimini, Boneh, Lynn ve Shacham'ın kısa imzaları ise @sec:eccp-pairings kısmındaki bir eşleşmeyi kullanır. Bölüm 9 taahhütleri ve ispatları asal mertebeli gruplar üzerine kurar ve bu bölümün grupları orada işe yarar. Bölüm 10 kafeslere ve logaritmalara dayanmayan şemalara döner. Bölüm 11, “Kuantum sonrası standartlar”, büyük kuantum bilgisayarların olduğu bir dünya için NIST'in standart yaptığı şemaları ele alır; o dünyada bu bölümün şemaları, belki izojenilere dayananlar dışında, güvenli değildir.

## Başka kitaplar

[@bonehshoup2023, Bölüm 15] eğrileri ve eşleşmeleri kesin avantajlarla, ayrıca kimlik tabanlı şifrelemeyi ele alır. [@washington2008, Bölüm 5 ve 6] @sec:eccp-anomalous ve @sec:eccp-mov kısımlarının saldırılarını matematiğiyle birlikte eksiksiz verir; sonraki bölümleri de Weil eşleşmesinin özelliklerini ispatlar. [@silverman2009, Bölüm XI], bu bölümün saldırıları dâhil, algoritmik yanı ele alır. [@defeo2017], kriptografi için izojenilere özenli bir giriştir.

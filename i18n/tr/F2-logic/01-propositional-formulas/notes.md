---
title: Notlar
source: content/F2-logic/01-propositional-formulas/notes.md
source_hash: "0a464d81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gottlob Frege'nin 1879 tarihli *Begriffsschrift* adlı eseri, mantık için yazılmış ilk biçimsel dildi [@frege1879]. Kesin bir sözdizimi vardı. Bağlaç olarak koşullu önerme ile değilleme, ayrıca niceleyiciler ve yalnızca formüllerin biçimine bakan ispat kuralları bulunuyordu. İki boyutlu gösterimi (@exr:plf-frege) kalmadı ama fikri kaldı: formül, yazıp kontrol edebileceğimiz bir nesnedir. İngilizce çevirisi van Heijenoort'un kaynak kitabındadır [@vanheijenoort1967].

Emil Post'un 1921 tarihli makalesi [@post1921], doğruluk tablosunu matematiğin bir yöntemi yaptı. *Principia Mathematica*'nın önermeler kısmının tam olarak totolojileri türettiğini ispatladı: her teoremin tablosunun her satırında değer 1'dir ve bu özelliği taşıyan her formül bir teoremdir (@exr:plf-post). Aynı makale, hangi bağlaç kümelerinin bütün doğruluk fonksiyonlarını ifade ettiğini de inceledi. Bu, Bölüm 2'nin konusudur.

@sec:plf-unique-readability kısmındaki parantezsiz gösterim Jan Łukasiewicz'e aittir ve bu gösterime onun ülkesinden dolayı Polonya gösterimi denir. Bazı hesap makineleri ve programlama dilleri bunun ayna görüntüsünü kullanır: bağlaç, parçalarından sonra gelir. Bunun nedeni, bir makinenin bu tür dizgileri bir yığınla değerlendirebilmesidir.

## Buradan nereye

Bölüm 2, $2^{2^n}$ doğruluk fonksiyonunu normal biçimler ve Boole cebirleri altında toplar ve doğruluk tablolarının maliyetine DPLL algoritmasıyla karşı koyar. Bölüm 3, kurallarla kurulan formül ağaçları olan türetimleri tanımlar; Bölüm 4 ise bir formülün $\Gamma$'dan ancak ve ancak $\Gamma \models \varphi$ ise türetilebildiğini ispatlar. Bölüm 5 bu bölümün işini birinci mertebeden mantık için yineler: terimler ve niceleyicili formüller, tek türlü okunabilirlik, formüller üzerinde tümevarım ve özyineleme, ayrıca doğruluğun özyinelemeyle tanımı. Bölüm 11 formülleri sayılarla kodlar. Böylece aritmetik kendi formülleri hakkında konuşabilir. Nesne dili ile üst dil arasındaki ayrım, bu argümanın dayandığı şeydir.

F4'te formüller Lean'in bir tümevarımsal tipidir ve formüller üzerindeki özyineleme, makinenin denetlediği yapısal özyinelemedir. F5, dizgilerle ilgili hangi soruları bir programın karara bağlayabileceğini inceler.

## Başka kitaplar

H. Enderton'ın *A Mathematical Introduction to Logic* kitabı [@enderton2001, Bölüm 1], bu bölümün konusunu aynı tek türlü okunabilirlik ispatıyla, yani parantezleri sayarak ve formülün tanımı olarak kuruluş dizileriyle ele alır. D. van Dalen'in *Logic and Structure* kitabı [@vandalen2013, Bölüm 2], formülleri en küçük kapalı küme olarak tanımlar ve doğal çıkarımdan önce aynı tümevarım ve özyineleme ilkelerini ispatlar.

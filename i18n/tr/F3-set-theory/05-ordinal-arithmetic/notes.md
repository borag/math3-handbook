---
title: Notlar
source: content/F3-set-theory/05-ordinal-arithmetic/notes.md
source_hash: "a57c2605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georg Cantor, sonlu ötesi sayılarının toplamını ve çarpımını 1883'te, bu sayıları ilk kez ortaya koyduğu makalede tanımladı [@cantor1883]. Bu makalede çarpanı solda yazdı. Sonraki anlatımlarında bunu tersine çevirdi. 1895 tarihli *Beiträge* eserinin birinci kısmı, sıra tiplerinin toplamını ve çarpımını, bu bölümdeki gibi çarpılanı solda, çarpanı sağda yazarak tanımlar [@cantor1895]. 1897 tarihli ikinci kısım, bunları iyi sıralı kümelerin ordinal sayılarına uygular [@cantor1897]. İkinci sayı sınıfına, yani sayılabilir ordinallere ayrılan kısımları $\gamma^\alpha$ kuvvetlerini, @thm:oar-cantor-normal-form ile verilen $\omega$ tabanındaki normal biçimi ve epsilon sayılarını ele alır. Cantor orada $\varepsilon_0$'ı en küçük epsilon sayısı olarak ayırır.

Gerhard Gentzen 1936'da doğal sayıların aritmetiğinin tutarlı olduğunu ispatladı [@gentzen1936]. İspatı $\varepsilon_0$'a kadar sonlu ötesi tümevarımı kullanır. Bu, $\varepsilon_0$'dan küçük ordinallere mantıkta bir yer kazandırdı. Reuben Goodstein'ın 1944 tarihli makalesi Gentzen'in çalışmasından doğdu ve ilk başlığı “A note on Gentzen's theorem” idi [@rathjen2015]. Makalenin hakemi Paul Bernays'ti ve makale “On the restricted ordinal theorem” adıyla yayımlandı [@goodstein1944]. Kısıtlı ordinal teoremi, $\varepsilon_0$'dan küçük ordinallerin her kesin azalan dizisinin sonlu olduğunu söyler. Goodstein bunun doğal sayılar hakkında bir önermeye denk olduğunu ispatladı. Bu önerme bugün @thm:oar-goodstein olarak okunur.

Laurie Kirby ve Jeff Paris 1982'de Peano aritmetiğinin Goodstein teoremini ispatlayamadığını gösterdi [@kirby1982]. İspatları aritmetiğin standart olmayan modellerini kullanır. Aynı makale, bu türden ikinci bir önerme olan hidra oyununu da ortaya koyar. Rathjen tarihçeyi ve daha yeni bir ispatı verir [@rathjen2015]. 4 ile başlayan dizide $0$'a eşit ilk terim, indeksi $3 \cdot 2^{402653211} - 3$ olan terimdir [@oeisa056193].

## Buradan nereye

Bölüm 6 kardinallerin toplamını, çarpımını ve kuvvetini tanımlar. Bunlar bu bölümün işlemlerinden farklıdır: kardinal olarak $1 + \aleph_0 = \aleph_0 + 1$ iken ordinal olarak $1 + \omega \ne \omega + 1$ olur. Bölüm 8, `examples/F3/cnf` paketiyle $\varepsilon_0$'dan küçük ordinallerin kofinalitesini normal biçimlerinden hesaplar. Bölüm 10 her kümeye bir rank, yani bir ordinal verir ve kümeleri kendi aşamalarına yerleştirmek için bu bölümün aritmetiğini kullanır.

F2, Peano aritmetiğini birinci mertebeden bir teori olarak ve modelleriyle ele alır. Goodstein teoremi, bu bölümün ispatına göre doğru olan ve Peano aritmetiğinin ispatlayamadığı, doğal sayılar hakkında bir önermedir.

## Başka kitaplar

T. Jech'in *Set Theory* kitabı [@jech2003, Bölüm 2] ordinal aritmetiği ve normal biçimi birkaç sayfada ele alır. K. Kunen'in *Set Theory* kitabı [@kunen2011] ve H. Enderton'ın *Elements of Set Theory* kitabı [@enderton1977] da ordinal aritmetiği ele alır.

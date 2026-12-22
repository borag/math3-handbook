---
title: Notlar
source: content/N10-dynamical-systems/01-orbits/notes.md
source_hash: "150beba1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré, diferansiyel denklemlerle tanımlanan eğrilere ilişkin makalesinin üçüncü kısmında, simit üzerindeki bir vektör alanının integral eğrilerini inceledi [@poincare1885]. Simidi, integral eğrilerinin kestiği kapalı bir eğri boyunca kesti ve eğrinin her noktasını bir sonraki kesişim noktasına kadar izledi. Bu sonraki noktaya *conséquent* adını verdi. Bu dönüş dönüşümü, @thm:orb-poincare-map ile verilen dönüşümdür. Dönüşümün noktaların dairesel sırasını koruduğunu gösterdi ve ortalama dönmesini ölçtü. Bu sayıya Bölüm 6 dönme sayısı der. Sayı rasyonel olduğunda kapalı integral eğrileri vardır, irrasyonel olduğunda yoktur. Böylece bir akış çemberin bir dönüşümü oldu ve periyodik çözümler sorusu periyodik noktalar sorusuna dönüştü.

George Birkhoff bu bakış açısını bir bilim dalı yaptı. 1927 tarihli *Dynamical Systems* adlı kitabı [@birkhoff1927], bir sistemin hareketlerini genel olarak inceler. Kitapta tekrarlayan hareketler, minimal kümeler, gezgin noktalar ve gezgin olmayan noktalar yer alır. Kitap, bir kesit yüzeyinin kendi içine dönüşümüyle, yani akışın kesikli biçimiyle çalışır. Kitabın adı bu bilim dalının adı oldu.

Lojistik dönüşüm, Robert May'in 1976 tarihli derlemesiyle [@may1976] geniş bir ilgi gördü. May, kuşakları ayrı olan bir böcek nüfusunun modeli $x_{t+1} = a x_t (1 - x_t)$ denkleminin, $a$ büyüdükçe sabit noktalara, $2^n$ periyotlu çevrimlere ve hiçbir düzeni olmayan yörüngelere sahip olduğunu gösterdi. Basit bir kuralın karmaşık davranışlar verebildiği için bunun erken öğretilmesini istedi. Örümcek ağı diyagramı ilk derslerin standart grafik aracıdır [@strogatz2018, Bölüm 10]. Biri ötekinin iki katı hızla giden iki işaretçiyle bir çevrimi bulma yöntemi Floyd'a aittir [@knuth1997, Kısım 3.1].

Robert Devaney'nin ders kitabı [@devaney2003] ilk kez 1986'da yayımlandı. Doğrunun ve çemberin dönüşümlerinin dinamiğini lisans öğrencileri için bir konu hâline getirdi. Örnek olarak ikiye katlama dönüşümünü, ikinci dereceden aileyi, sembolik dinamiği ve Newton yöntemini kullandı. Kitabın geçişlilik, yoğun periyodik noktalar ve hassas bağımlılık üzerinden verdiği kaos tanımı, Bölüm 10'un konusudur.

## Buradan nereye

Bölüm 2, bir dönüşümü sabit bir noktada doğrusallaştırır. Modülü $1$ olan özdeğeri bulunmayan bir sabit noktaya hiperbolik denir ve bu noktanın yakınında dönüşüm, doğrusal kısmına eşleniktir. Bölüm 3, böyle bir noktanın kararlı ve kararsız manifoldlarını verir. Bölüm 4, hangi dönüşümlerin pertürbasyon altında eşleniklik sınıfını koruduğunu sorar. @ex:orb-logistic-two-cycle örneğindeki $4 + 2\mu - \mu^2$ çarpanı $\mu = 1 + \sqrt6$ değerinde $-1$'i geçer ve Bölüm 7, orada doğan $2^n$ periyotlu çevrimleri izler. @sec:orb-circle kısmındaki yükseltmeler ve derece, Bölüm 6'nın dönme sayısına götürür. İkiye katlama dönüşümünün ikili basamakları Bölüm 8'in sembolik dinamiğine, yoğun yörüngesi ve yoğun periyodik noktaları ise Bölüm 10'daki kaosa götürür.

## Başka kitaplar

[@strogatz2018, Bölüm 10], doğrunun dönüşümlerini bu bölümün düzeyinde ele alır. Sabit noktaları, örümcek ağlarını ve lojistik dönüşümü işler. Kitabın Bölüm 8'inde Poincaré dönüşümleri vardır. [@devaney2003, Bölüm 1], yörüngeleri, grafik çözümlemeyi, hiperbolikliği, ikinci dereceden aileyi ve çemberin dönüşümlerini daha ayrıntılı ve çok sayıda alıştırmayla ele alır. [@hirsch2013, Bölüm 15], akışlardan sonra kesikli dinamik sistemleri çatallanmalar, lojistik dönüşüm ve kaosla birlikte işler.

Mathlib bir dönüşümün periyodik noktalarını içerir: `Function.IsPeriodicPt f n x`, $f^n(x) = x$ olduğunu söyler. `Function.minimalPeriod` asal periyottur ve periyodik olmayan bir nokta için değeri $0$'dır [@mathlib2026]. Periyodik noktaların kümesi `Function.periodicPts` ile verilir. `Function.Semiconj f ga gb`, $f \circ g_a = g_b \circ f$ olduğunu söyler. `Function.Semiconj.iterate_right` bunu, @thm:orb-conjugacy-keeps ispatındaki gibi yinelemelere aktarır. `isFixedPt_of_tendsto_iterate`, sürekli bir dönüşümün bir yörüngesinin limitinin sabit olduğunu söyler. `CircleDeg1Lift`, derecesi $1$ olan çember dönüşümlerinin yükseltmelerinin tipidir ve Bölüm 6'nın öteleme sayısını içerir. @exr:orb-lean, `Function.minimalPeriod_eq_prime` kullanır.

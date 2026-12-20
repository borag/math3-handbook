---
title: Paralel doğrular ve iç açılar toplamı, bu kez ispatıyla
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/index.md
source_hash: "dd49bc0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1820'li yıllarda Carl Friedrich Gauss, Hannover Krallığı'nın haritalama çalışmasına önderlik etti. Çalışmanın üçgenlerinden biri üç dağ tepesini birleştiriyordu: Brocken, Hohenhagen ve Inselsberg (@fig:pll-opening). Kenarlarının uzunlukları 60 km ile 110 km arasındadır. Gauss üçgenin üç açısını büyük bir titizlikle ölçtü. Dünya'nın eğriliği hesaba katıldıktan sonra açıların toplamı, aletlerinin hata payı içinde $180^\circ$ çıktı [@scholz2004]. Ünlü bir hikâyeye göre bunu, gerçek bir üçgenin iç açıları toplamının tam $180^\circ$ olup olmadığını sınamak için yaptı.

::: figure fig:pll-opening {fig=s16-pll-opening width=0.49}
Hannover haritalama çalışmasının üç dağ tepesinden oluşan üçgeni. Yaylar üç açısını işaretler.
:::

Bir matematikçi, her okul kitabının ispatladığı bir olguyu neden sınamak istesin? S12, Bölüm 2'deki ispata bakın. Bu ispat bir köşeden karşı kenara paralel bir doğru çizer ve paralel doğruların üçüncü bir doğruyla eşit iç ters açılar oluşturduğu olgusunu kullanır. S12 bu olguyu resimlerden aldı. Bu bölümde bu olgunun aksiyomlarımızdan hangilerine ihtiyaç duyduğunu soruyoruz. Cevap şaşırtıcıdır: Bölüm 1 ve 2'deki ilk beş aksiyom onu ispatlayamaz. Bir aksiyoma daha ihtiyacımız var: paralel doğrularla ilgili aksiyom. Onunla birlikte her üçgenin açılarının toplamı tam $180^\circ$ olur ve Gauss'un ölçümü ispatın değil, aksiyomun bir sınamasıdır.

Bölümün iki yarısı vardır. Kısım 1 ve 2, ilk beş aksiyomun kendi başına neler verdiğini ispatlar. Bir üçgenin dış açısı, öbür iki köşedeki iç açıların her birinden büyüktür ve eşit iç ters açılar paralel doğrular verir. Kısım 3 yeni aksiyomu, yani Aksiyom 6'yı ekler. Kısım 4, 5 ve 6 ise üçgenin iç açıları toplamını, çokgenin iç açıları toplamını ve eş üçgenler için son kural olan AAK kuralını ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. dış açı eşitsizliğini ispatlamak ve bunu kullanarak bir üçgenin dar olmayan en çok bir açısı olduğunu göstermek;
2. eşit iç ters açılardan, eşit yöndeş açılardan ya da toplamı $180^\circ$ olan karşı durumlu açılardan iki doğrunun paralel olduğunu ispatlamak;
3. Aksiyom 6'yı ifade etmek ve onu kullanarak paralel doğruların eşit iç ters açılar yaptığını ispatlamak;
4. bir üçgenin açılarının toplamının $180^\circ$ olduğunu ve bir dış açının komşu olmayan iki iç açının toplamına eşit olduğunu ispatlamak;
5. dışbükey bir çokgenin iç açıları toplamını ve düzgün bir çokgenin her açısının ölçüsünü bulmak;
6. iki üçgenin AAK ile eş olduğunu ispatlamak ve KKA'nın neden bir kural olmadığını açıklamak;
7. bu bölümdeki hangi teoremlerin Aksiyom 6'ya ihtiyaç duyduğunu, hangilerinin duymadığını söylemek.

## Başlamadan önce

Bu kitaptan Bölüm 1'in aksiyomlarına (@def:prf-axiom-incidence, @def:prf-axiom-ruler, @def:prf-axiom-plane ve @def:prf-axiom-protractor), ters açılar teoremine (@thm:prf-vertical-angles), Bölüm 2'nin KAK aksiyomuna (@def:cgr-axiom-sas) ve AKA kuralına (@thm:cgr-asa) ihtiyacınız var. S12, Bölüm 1 ve 2'den, iki doğru ve bir kesenin oluşturduğu açıların adlarını ve iç açılar toplamını bir olgu olarak bilmeniz gerekir. Bu bölüm o olguyu ispatlar.

::: note {for=teachers}
Bölüm, paralellik aksiyomuna ihtiyaç duyan teoremleri duymayanlardan ayırır. Dış açı eşitsizliği (@thm:pll-exterior-inequality) ve paralellik ölçütü (@thm:pll-alternate-parallel) ilk beş aksiyomla geçerlidir. Ölçütün karşıtı olan @thm:pll-parallel-alternate ise Aksiyom 6'ya ihtiyaç duyar. S12'de “paralel doğrular eşit açılar yapar” diye öğrenen öğrenciler çoğu zaman iki yönü tek bir olgu gibi kullanır ve @pit:pll-converse-direction buna değinir. İkinci yaygın hata kısır döngüdür: iç açılar toplamını, kendisi iç açılar toplamından çıkan dış açı teoremiyle ispatlamak (@pit:pll-circular ve @exr:pll-find-error). Kısım 1 ve 3 en çok zamanı ister. Kısım 6 kısadır; AAK burada yer alır, çünkü ispatı iç açılar toplamını kullanır. Dört yıldızlı alıştırmalar, ilk beş aksiyomun geometrisi olan tarafsız geometriye girer ve bir matematik kulübüne uygundur.
:::

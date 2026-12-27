---
title: "Fonksiyon nedir? Kurallar, tablolar ve grafikler"
source: content/S14-linear-functions/01-rules-tables-graphs/index.md
source_hash: "ca7dcfc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parkın yanındaki bir dükkân bisiklet kiralıyor. Bir tur, kask ve kilit için başlangıçta 6 lira, sonra her saat için 4 lira tutuyor. Mai 7 saat bisiklete biniyor. Ne kadar öder? Leo'nun harcayacak 30 lirası var. Kaç saat binebilir? @fig:fn-opening kuralı arka arkaya iki makine olarak gösteriyor. Saat sayısı girer, birinci makine onu 4 ile çarpar, ikinci makine 6 ekler.

::: figure fig:fn-opening {fig=s14-fn-opening width=0.8}
Bisiklet kiralama kuralı, iki makine olarak. $h$ saat girer, $4h + 6$ ücreti çıkar. Okların altında, renkli olarak, 7 saatlik durum var: $4 \times 7 = 28$ ve $28 + 6 = 34$.
:::

Mai için makineler $4 \times 7 + 6 = 34$ verir. Leo için makineleri tersine çalıştırmalıyız: 30'dan 6 çıkarın ve 4'e bölün. Bu 6 saat eder. İki soruda da ücret süreye bağlıdır. Saat sayısını bildiğinizde ücreti de bilirsiniz.

Bu bölüm bu türden kurallar hakkındadır. Bir kural bir sayıyı, yani girdiyi alır ve bir sayı, yani çıktıyı geri verir. Bir kuralı sözcüklerle, formülle, tabloyla ya da grafikle yazabiliriz. Bu dört görünümü inceleriz ve her birinden diğerlerine geçeriz. Bu kitaptaki kuralların çoğunun özel bir özelliği vardır: girdideki eşit adımlar çıktıda eşit adımlar verir. Böyle bir kural bir doğrusal fonksiyondur ve grafiği, sabit bir oranla yükselen ya da alçalan bir nokta dizisidir. Bölüm 2, bu noktaların tek bir doğru üzerinde olduğunu ispatlar.

::: note {for=teachers}
Bölüm, fonksiyon fikrini bir niceliğin başka bir niceliğe bağlılığı olarak kurar. Girdiler ve çıktılar sayıdır. Tanım kümesi ve değer kümesiyle kümeler üzerinden verilen tanımı vermez. Bu tanım S17'yi bekler. Temel ölçüt, her girdinin tam olarak bir çıktısı olmasıdır ve bölüm bunu ok şemalarıyla gösterir. $y = mx + b$ doğrusal fonksiyonu burada tanımlanır ve ilk özelliği cebirle ispatlanır: girdideki $h$ kadar bir artış çıktıyı $m \times h$ kadar değiştirir. Bölüm, doğrusal bir fonksiyonun noktalarının eşit adımlı bir merdiven oluşturduğunu gösterir ama noktaların tek bir doğru üzerinde olduğunun ispatı, Bölüm 2'deki benzer üçgenleri bekler. Sık yapılan hatalar, iki girdinin aynı çıktıyı paylaşamayacağını sanmak ve girdiler 1'er artmadığında bir tablonun adımlarını okumaktır. Öğrenciler ayrıca yalnızca doğal sayıların anlamlı olduğu durumda bir grafiğin noktalarını birleştirir ve bir grafiği yanlış eksenden okurlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- günlük hayattan bir kuralda hangi niceliğin girdi, hangisinin çıktı olduğunu söylemek;
- bir kuralın dört görünümü, yani sözcükler, formül, tablo ve grafik arasında geçiş yapmak;
- bir tablodan ya da ok şemasından her girdinin tam olarak bir çıktısı olup olmadığına karar vermek;
- doğrusal bir fonksiyonu formülünden ya da tablosunun eşit adımlarından tanımak ve formülü tablodan bulmak;
- bir kuralın grafiğini tablodan çizmek ve noktaların birleştirilip birleştirilmeyeceğine karar vermek;
- verilen bir girdi için çıktıyı, verilen bir çıktı için girdiyi grafikten okumak;
- $y = mx + b$ formülüne bakarak grafiğin soldan sağa doğru yükseldiğini ya da alçaldığını söylemek.

## Başlamadan önce

S11, Bölüm 1'den [[variable|sayıların yerine geçen harfleri]] ve [[table-of-values|değer tablolarını]], S11, Bölüm 3'ten $3x + 1$ gibi [[linear-expression|birinci dereceden ifadeleri]] bilmeniz gerekir. S11, Bölüm 6 ve 7'deki gibi birinci dereceden denklemleri çözebilmelisiniz. S10, Bölüm 11'den dört bölgesiyle [[coordinate-plane|koordinat düzlemini]] bilmeniz gerekir. S9'dan [[rate|birimli oranları]] ve $y = kx$ biçimindeki [[proportional-relationship|doğru orantıları]], orijinden geçen grafikleriyle birlikte bilmeniz gerekir.

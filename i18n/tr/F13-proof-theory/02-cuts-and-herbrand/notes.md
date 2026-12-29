---
title: Notlar
source: content/F13-proof-theory/02-cuts-and-herbrand/notes.md
source_hash: "b2982f87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gentzen, sekuent hesabını ve kesmelerin gidebileceğini söyleyen *Hauptsatz* teoremini 1935'te yayımladı [@gentzen1935; @gentzen1935b]. Makalenin ikinci bölümü, prenex formüller için keskinleştirilmiş biçimi, yani @thm:focl-midsequent teoremini içerir. Onun sekuentleri iki yanlı listelerdir. Tait, sonsuz türetimler üzerine 1968 tarihli bir makalede tek yanlı kümelerle ve işlem olarak değillemeyle çalıştı [@tait1968]. Bizim hesabımız ve @lem:focl-reduction lemmasının $a + b$ sınırı bu biçimi izler.

Herbrand teoremi Hauptsatz'dan eskidir. Herbrand'ın 1930 tarihli tezindedir [@herbrand1930] ve tez, prenex olmayanlar dâhil her biçimdeki formülü ele alır. İspattaki bir lemma yanlıştır. Dreben, Andrews ve Aanderaa 1963'te bir karşı örnek yayımladı [@drebenandrewsaanderaa1963]. İspat onarılabildi ve teorem doğrudur. Birçok kitap Herbrand adı altında yalnızca @thm:focl-herbrand durumunu ifade eder. Buss 1995'te biçimleri karşılaştırdı ve genel olanın bir ispatını verdi [@buss1995].

Niceleyiciler için fonksiyon sembolleri kullanmak, bunları modellerde kullanan Löwenheim ve Skolem'e dayanır. Hilbert'in, niceleyicileri ispatlardan çıkarmak için başka bir yolu vardı. Onun epsilon hesabında $\varepsilon x \, A$ terimi, varsa, $A$ özelliğini taşıyan bir nesneyi adlandırır ve $\exists x \, A$, $A[\varepsilon x \, A/x]$ olarak yazılır. Hilbert ve Bernays'ın 1939 tarihli ikinci cildi bu teoriyi, Herbrand teoreminin bu yöntemle bir ispatıyla birlikte içerir [@hilbertbernays1939].

Craig, interpolasyon teoremini 1957'de [@craig1957], Herbrand teoreminin bir biçiminden ispatladı. Beth, tanımlar üzerine teoremini 1953'te ispatlamıştı [@beth1953] ve @exr:focl-beth onu interpolasyondan elde eder. Lyndon işaretli biçimi 1959'da buldu [@lyndon1959]. @sec:focl-interpolation kısmındaki, bir türetimin her sekuentini ayırma yöntemi, Maehara'nın 1961 tarihli bir makalesindendir [@maehara1961]. F8, Craig ve Beth teoremlerini tıkızlıktan ispatlar (@thm:cpct-craig ve @thm:cpct-beth). O ispat ara formülü bulmak için bir yöntem vermez.

Kulelerden kaçınılamayacağını, 1979 tarihli makalelerde Statman [@statman1979b] ve Orevkov birbirinden bağımsız olarak ispatladı. Orevkov'un makalesi 1982'de İngilizce yayımlandı [@orevkov1982]. @sec:focl-lower-bound kısmındaki sekuentler Orevkov'un tarzındadır ve alt sınırın bir yapı üzerinden yapılan ispatı, sekuentlerde yalnızca $\exists$ niceleyicisi bulunduğu için kısadır.

## Buradan nereye

Bölüm 4 bu hesabı, sayılar için sonsuz sayıda öncülü olan yeni bir kuralla kullanır. O zaman yükseklikler ordinallerdir ve aynı indirgeme lemması onları ordinal toplamlarıyla sınırlar. Orada tümevarım bir aksiyom değildir, bu yüzden kesmeler yine gidebilir. Sonlu türetimli aritmetikte hepsi gidemez: Bölüm 8, küçük bir formül sınıfı üzerindeki kesmeleri tutar ve sınırları geriye kalandan okur.

Planlanan F22 cildi, analizdeki ispatlardan terimler ve sınırlar çıkarır. İlk aracı @sec:focl-herbrand kısmının yöntemidir. @sec:focl-computing kısmındaki arama, otomatik ispatın başlangıcıdır. Bunun için yazılan programlar, terimleri terimler arasındaki eşitlikleri çözerek bulan rezolüsyonu kullanır. Planlanan D24 Devre ve İspat Karmaşıklığı cildi, önermeler mantığındaki ispatların ne kadar uzun olmak zorunda olduğunu sorar.

## Başka kitaplar

- Troelstra ve Schwichtenberg [@troelstra2000], Bölüm 3-5'te birçok sekuent hesabını yan yana ele alır. Listelerle, çoklu kümelerle ve kümelerle yazılan kuralları karşılaştırır ve sınırları eksiksiz ispatlarıyla verir.
- Schwichtenberg [@schwichtenberg1977] tek bir makalede tek yanlı hesabı, yükseklik ve rankla kesme elemesini ve sonsuz türetimlere geçişi verir. Bölüm 4'e hazırlar.
- Takeuti [@takeuti1987], Bölüm 1'de Gentzen'in hesabına ve ispatına bağlı kalır. Orta sekuent teoremi ve interpolasyon da vardır.
- Buss [@buss1998], Bölüm 1, ispatlı bir derlemedir. Türetimlerin boyutunu ölçer ve Herbrand'ı, interpolasyonu ve rezolüsyonu ele alır.
- Avigad [@avigad2022], Bölüm 6 ve 7, bu bölümün düzeyinde yeni bir metindir. Kısım 7.5, klasik teorilerde Skolemleştirme üzerinedir.

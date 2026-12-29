---
title: Notlar
source: content/F13-proof-theory/08-fragments/notes.md
source_hash: "8bfdfe65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

C. Ryll-Nardzewski 1952'de Peano aritmetiğinin sonlu bir aksiyom listesi olmadığını ispatladı [@ryllnardzewski1952]. Onun ispatı modeller, @sec:frag-consistency kısmındaki ispat ise tutarlılık kullanır. D. Leivant daha sonra, $\Pi_n$ için tümevarımın yerine, birlikte alınan bütün doğru $\Pi_{n + 1}$ cümlelerinin bile konamayacağını gösterdi [@leivant1983].

C. Parsons 1968'deki bir konuşmada koleksiyonu ve tümevarımı karşılaştırdı [@parsons1970]. 1972 tarihli makale, verilen sayıda niceleyicisi olan tümevarım aksiyomları ve kuralları hakkındadır [@parsons1972]. G. Mints, @sec:frag-parsons kısmının teoremini bağımsız olarak buldu ve ispatlardan programlar okudu [@mints1972]. G. Takeuti onu kitabında Gentzen'in ordinalleriyle ispatlar [@takeuti1987]. Parsons, Gödel'in Bölüm 7'deki yorumunu kullandı: $\Sigma_1$ tümevarımı için terimler yalnızca $R_\mathbb{N}$ özyineleyicisini gerektirir. W. Sieg, aritmetiğin parçalarını sekuentler için bir tek yöntemle inceledi [@sieg1985]. Buradaki ispat, tanık fonksiyonlarını önce sınırlı niceleyicili aritmetik için kullanan S. R. Buss'ı izler.

J. Paris ve L. Kirby koleksiyonu modellerle inceledi [@pariskirby1978]. H. Lessan aynı yılki tezinde, bağımsız olarak, $\mathsf{I}\Sigma_n$'nin $\Sigma_{n + 1}$ için koleksiyonu ispatlamadığını ispatladı. Parsons daha önce $\mathsf{B}\Sigma_{n + 1}$'in $\mathsf{I}\Sigma_{n + 1}$'den daha zayıf olduğunu göstermişti. @thm:frag-paris-friedman teoremini ilk ispatlayan kimdi? Birçok metin J. Paris ve H. Friedman'ın adını verir ve biz bu adı koruyoruz. Buss'ın derleme makalesi teoremi 1970'te Parsons'a mal eder ve Paris ile Kirby'nin daha sonraki bir ispatını anar. Friedman'ın basılı bir ispatını görmedik.

*Ne okuduk.* Buss'ın derleme makalesini [@buss1998fragments] özgün hâliyle, yazarın sayfasındaki kopyasından, Leivant'ın makalesinin de özetini okuduk. Bu kısmın öbür bütün çalışmalarının kaynakça bilgilerini 28 Aralık 2026'da kontrol ettik, ama onları açamadık. Haklarında söylediklerimiz Buss'ın derleme makalesine, Ryll-Nardzewski ve Sieg için ise genel bilgiye dayanır. İki sonuç ispatsız verilmiştir: @thm:frag-paris-friedman ve @thm:frag-strict teoreminin birinci yarısı. İkisinin ifadesi de derleme makalesiyle uyuşur. Birincisi yalnızca @thm:frag-strict teoreminin ikinci yarısı için, bir kontrol sorusunda ve bir alıştırmada kullanılır.

## Başka gelenekler

Bazı kitaplar bizim $\mathsf{I}\Sigma_0$'ımız için $\mathsf{I}\Delta_0$ yazar. Bazıları $\Sigma_n$'ye, söz konusu teoride bizim biçimimizdeki bir formüle denk olan bütün formülleri de katar. Bizim sınıflarımız biçime göredir, dolayısıyla bir program onlara karar verebilir. Çoğu kitap daha güçlü bir temel aksiyom listesiyle, örneğin sıralamanın yasalarıyla başlar. Bu bir fark yaratmaz, çünkü $\mathsf{I}\Sigma_0$ onları ispatlar.

$\mathsf{PRA}$ adı niceleyicisiz bir teori için de kullanılır. Herbrand teoremi gereğince o, bizimkiyle aynı niceleyicisiz formülleri ispatlar.

## Buradan nereye

Bölüm 9, $\mathsf{I}\Sigma_1$'in altına, yalnızca sınırlı formüller için tümevarıma iner. Orada $2^x$ artık tam değildir ve tanık yöntemi polinom zamanda çalışan programlar verir. Bölüm 10 sayı kümelerini ekler. Onun $\mathsf{RCA}_0$ teorisi $\mathsf{I}\Sigma_1$ ile aynı aritmetik cümlelerini ispatlar, dolayısıyla @sec:frag-outlook kısmının kısmi sonucu analizin büyük bir parçasını da kapsar.

## Başka kitaplar

Buss'ın derleme makalesi [@buss1998fragments] bu bölümün ana teoremlerini az sayfada ispatlar. P. Hájek ve P. Pudlák'ın kitabı [@hajekpudlak1993], hem ispatlarla hem modellerle, aritmetiğin parçaları üzerine standart yapıttır. R. Kaye [@kaye1991] koleksiyonu ve doğruluk formüllerini modeller yönünden ele alır. W. W. Tait [@tait1981], sonlucu matematiğin $\mathsf{PRA}$'nın matematiği olduğu tezini savunur.

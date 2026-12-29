---
title: Notlar
source: content/F13-proof-theory/09-bounded-arithmetic/notes.md
source_hash: "a490b484"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. Parikh 1971'de, var olan şey yazılamayacak kadar büyükse bir varlık ispatının ne söylediğini sordu ve @thm:barm-parikh teoremini ispatladı [@parikh1971]. A. Cobham, polinom zamanlı fonksiyonları basamaklar üzerinde özyinelemeyle daha 1965'te betimlemişti [@cobham1965]. S. Cook ikisini birleştirdi: 1975 tarihli teorisinde böyle fonksiyonlar arasında eşitlikler ve basamaklar üzerinde bir tümevarım vardır ve Cook onu önermeler mantığındaki ispatlara bağladı [@cook1975]. J. Paris ve A. Wilkie, $\mathsf{I}\Delta_0$'ı ve genişlemelerini modellerle inceledi. Sorulardan biri, sonsuz sayıda asal olup olmadığıydı [@pariswilkiewoods1988].

S. Buss, $\mathsf{S}^i_2$ ve $\mathsf{T}^i_2$ teorilerini, 1986'da basılan 1985 tarihli tezinde tanımladı [@buss1985; @buss1986]. Orada tanık teoremini bütün $i \ge 1$'ler için ispatladı. $\mathsf{S}^{i + 1}_2$ ve $\mathsf{T}^i_2$'nin aynı $\Sigma^b_{i + 1}$ önermelerini ispatladığı 1990'dan gelir [@buss1990]. J. Krajíček, P. Pudlák ve G. Takeuti, hiyerarşinin çöküşüyle bağlantıyı buldu [@krajicek1991], $\mathsf{S}^i_2$ ve $\mathsf{T}^i_2$ için olanı da Krajíček buldu [@krajicek1993].

*Ne okuduk.* Buss'ın derleme makalesini [@buss1998fragments], çöküş üzerine makalesini [@buss1995a] ve Krajíček'in 1993 tarihli makalesini özgün metinlerinden okuduk. Krajíček, Pudlák ve Takeuti'nin makalesinin özetini okuduk, makalenin kendisini okumadık. @thm:barm-collapse teoreminin 1. maddesinin ifadesi bu özetten, derleme makalesinin Kısım 3.3.2'sinden ve öbür iki makaleden gelir. Cook'un genişletilmiş çözümleme kullandığı ve bunun genişletilmiş Frege'ye denk olduğu, Krajíček'in bir derleme makalesinden gelir [@krajicek2019]. Bu kısmın öbür çalışmaları için 28 Aralık 2026'da kaynakça bilgilerini kontrol ettik ve onlar hakkında söylediklerimiz Buss'ın derleme makalesini ve çöküş üzerine makalesini izler. @thm:barm-higher ve @thm:barm-collapse ispatsız ifade edilmiştir.

## Başka gelenekler

Bizim teorilerimizde $\mathsf{FP}$'deki her fonksiyon için bir sembol vardır, Buss'ta ise az sayıda sembol vardır (@rem:barm-buss-language). S. Cook, bütün bu fonksiyonlar için sembolleri olan bir teori için $\mathsf{PV}$ yazar, bazı kitaplar da bizim $\mathsf{S}^1_2$'miz gibi bir teori için $\mathsf{S}^1_2(\mathsf{PV})$ yazar. $\mathsf{BFP}$'deki aksiyomlarımızın Buss'ın teorilerinde ispatlanabilir olduğunu yalnızca ifade ettik, ispatları yazmadık.

Cobham'ın sınırlı özyinelemesinde sınır bir koşuldur, bizimki ise değeri kırpar. Birçok kitap $\Sigma^b_i$'de, herhangi bir yerde $|t|$ sınırlı niceleyicilere ve bir türden yan yana birkaç niceleyiciye de izin verir. $i \ge 1$ için bu yeni küme vermez. $\Sigma^b_i$ ve $\Sigma^p_i$ adları benzerdir, ama birincisi bir formül sınıfı, ikincisi bir küme sınıfıdır.

## Buradan nereye

D14'te polinom hiyerarşisi ve onun çöküşü hakkında bilinenler vardır. Planlanan D24 cildi önermeler mantığındaki ispatların uzunluklarıyla ilgilidir ve bu bölümün teorileri orada yeniden karşınıza çıkar. Bu cildin Bölüm 10'u öbür yöne gider. Sayı kümelerini ekler ve analizin teoremlerinin hangi aksiyomları gerektirdiğini sorar.

## Başka kitaplar

Buss'ın derleme makalesi [@buss1998fragments], yalnızca ifade ettiğimiz neredeyse her şeyin kısa ispatlarıyla, en iyi sonraki adımdır. Kitabında [@buss1986] özgün teoriler için bütün ayrıntılar vardır. J. Krajíček [@krajicek1995] teorileri önermeler mantığındaki ispatlarla ve devrelerle birlikte ele alır. P. Hájek ve P. Pudlák [@hajekpudlak1993] sınırlı aritmetiği Bölüm 8'in daha güçlü parçalarının yanına koyar. S. Cook ve P. Nguyen [@cooknguyen2010] iki tür nesnesi, sayıları ve dizgileri olan teoriler kullanır ve P'nin altındaki birçok sınıfı aynı biçimde ele alır.

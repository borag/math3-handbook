---
title: Notlar
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/notes.md
source_hash: "e445b7a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. Beltrami ve C. Jordan, tekil değer ayrışımını 1873 ve 1874 yıllarında buldu [@beltrami1873; @jordan1874]. C. Eckart ve G. Young, matrisler için yaklaşım teoremini 1936'da ispatladı [@eckart1936]. L. Mirsky bu teoremi 1960'ta bütün üniter değişmez normlara genişletti [@mirsky1960]. G. Stewart ilk dönemin hikâyesini anlatır [@stewart1993].

G. Golub ve W. Kahan, 1965'te bir matrisi iki köşegenli biçime indirgedi [@golub1965]. G. Golub ve C. Reinsch, iki köşegenli matris üzerindeki kapalı QR adımını 1970'te yayımladı [@golub1970]. T. Chan, 1982'de uzun matrislerde önce QR ayrışımının yapılmasını önerdi [@chan1982]. J. Demmel ve W. Kahan, 1990'da iki köşegenli matrisin tekil değerlerinin bağıl doğruluğunu ispatladı ve sıfır kaydırmalı adımı verdi [@demmel1990]. P.-Å. Wedin, tekil alt uzayların değişimini sınırladı [@wedin1972].

A. Tikhonov düzenlileştirmesini 1963'te ortaya koydu [@tikhonov1963]. A. Hoerl ve R. Kennard aynı yöntemi sırt regresyonu adıyla istatistiğe kazandırdı [@hoerl1970]. P. C. Hansen, ayrık Picard koşulunu adlandırdı [@hansen1990] ve L-eğrisinin köşesini önerdi [@hansen1992]. K. Pearson, 1901'de doğruları dik uzaklıklarla uydurdu [@pearson1901]. G. Golub ve C. Van Loan, 1980'de toplam en küçük kareleri tekil değer ayrışımıyla inceledi [@golubvanloan1980]. N. Halko, P.-G. Martinsson ve J. Tropp, rastgele tekil değer ayrışımını inceledi [@halko2011].

## Buradan nereye

Bölüm 6, Mirsky teoreminin Frobenius durumunu Hoffman-Wielandt teoreminden türetir. Bölüm 7, Golub-Reinsch adımının bir çeşidi olduğu QR algoritmasını geliştirir. Bölüm 12, büyük en küçük kareler problemleri için yinelemeli bir yöntem olan LSQR'yi, $b$'den başlatılan Golub-Kahan iki köşegenleştirmesi üzerine kurar. Kötü konulmuş problemlerde adım sayısı, buradaki $\lambda$ gibi bir düzenlileştirme parametresi işlevi görür. C26 Rastgele Sayısal Doğrusal Cebir, rastgele tekil değer ayrışımını çok daha ileri götürür.

## Başka kitaplar

G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 8], Golub-Kahan indirgemesini, Golub-Reinsch algoritmasını ve Jacobi tekil değer ayrışımını verir. P. C. Hansen [@hansen2010], kötü konulmuş problemleri ve düzenlileştirmeyi pek çok örnekle ele alır. S. Van Huffel ve J. Vandewalle [@vanhuffel1991], toplam en küçük kareleri kapsar.

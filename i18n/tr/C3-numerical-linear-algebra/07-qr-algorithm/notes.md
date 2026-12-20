---
title: Notlar
source: content/C3-numerical-linear-algebra/07-qr-algorithm/notes.md
source_hash: "6186be1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Rutishauser'in 1958 tarihli LR algoritması $A_{k - 1} = L_k R_k$ ayrışımını yapar ve $A_k = R_k L_k$ alır [@rutishauser1958]. Algoritma onun qd (bölüm-fark) algoritmasından doğdu ve pivotlama olmadan çökebiliyordu. Francis, üçgensel $L_k$ yerine ortogonal bir $Q_k$ kullandı [@francis1961]. İkinci makale kapalı çift kaydırmayı ve pratik algoritmayı verdi [@francis1962]. Kublanovskaya, QR algoritmasını Sovyetler Birliği'nde bağımsız olarak buldu [@kublanovskaya1962].

Wilkinson, kitabında bütün sürecin yuvarlama hatalarını inceledi [@wilkinson1965] ve simetrik üç köşegenli matrisler için Wilkinson kaydırmasının global yakınsadığını ispatladı [@wilkinson1968]. Handbook for Automatic Computation ve EISPACK'in Fortran kodları algoritmayı uygulamaya taşıdı. @eq:qra-exceptional içindeki istisnai kaydırmalar bu kodlardan gelir.

Cuppen, böl ve fethet yöntemini 1981'de önerdi [@cuppen1981]. Yöntem, Gu ve Eisenstat kararlı özvektörleri bulduğunda güvenilir hâle geldi [@gu1995]. Braman, Byers ve Mathias agresif erken deflasyonu ortaya koydu [@bramanbyersmathias2002]. Dhillon ve Parlett, çoklu bağıl sağlam gösterimler yöntemini getirdi [@dhillon2004].

## Buradan nereye

Bölüm 10, Arnoldi sürecini küçük Hessenberg matrisi üzerinde QR adımlarıyla yeniden başlatır (@thm:arn-implicit-restart). Bölüm 5'teki Golub-Reinsch tekil değer ayrışımı algoritması (@alg:svdc-golub-reinsch), $B^{\mathsf T} B$ matrisine onu oluşturmadan uygulanan kapalı simetrik QR adımıdır. $A x = \lambda B x$ genelleştirilmiş problemi QZ algoritmasıyla çözülür. QZ, aynı anda iki matris üzerinde çalışan bir QR algoritmasıdır.

## Başka kitaplar

Watkins, QR algoritmasını tam ispatlarla, tümsek kovalama yöntemlerinden oluşan bir aile olarak ele alır [@watkins2007]. Golub ve Van Loan algoritmaları ayrıntılı biçimde verir [@golubvanloan2013, Bölüm 7 ve 8]. Parlett, simetrik durum üzerine klasik kitaptır [@parlett1998]. Wilkinson'ın kitabı, yuvarlama hatalarının hâlâ en derin anlatımıdır [@wilkinson1965]. Trefethen ve Bau kısa bir giriş sunar [@trefethenbau1997, Ders 28 ile 30 arası].

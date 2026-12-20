---
title: Notlar
source: content/A2-advanced-linear-algebra/09-spectral/notes.md
source_hash: "680987f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Issai Schur üçgen biçimini 1909'da ispatladı [@schur1909] ve onu, @exr:spec-schur-inequality alıştırmasındaki gibi, özdeğerlerin kareleri toplamını sınırlamak için kullandı. Otto Toeplitz [@toeplitz1918] 1918'de normal çift doğrusal formları tanımladı ve bunların, özvektörlerden oluşan bir ortonormal tabana sahip olanlar olduğunu gösterdi. Léon Autonne [@autonne1902] 1902'de tersinir bir gerçek matrisi, bir ortogonal matris ile pozitif bir simetrik matrisin çarpımı olarak yazdı. Karmaşık durum sonraki on yıllarda geldi. Francis Murnaghan ve Aurel Wintner [@murnaghan1931] 1931'de Schur teoreminin gerçek biçimini ispatladılar ve bu biçim @cor:spec-real-normal-form sonucunu içerir.

John von Neumann [@vonneumann1932], kuantum mekaniği üzerine kitabında spektral teoremi sonsuz boyutlu uzaylardaki operatörlere taşıdı. Orada öz-eşlenik operatörler gözlenebilirlerdir ve izi 1 olan pozitif operatörler durumlardır. Nicholas Higham [@higham1986], kutupsal çarpan için Newton yinelemesini 1986'da standart bir yöntem haline getirdi. Bunu, yinelemenin yavaş başlangıcını ortadan kaldıran bir ölçekleme ile yaptı.

## Buradan nereye

Bölüm 10, iç çarpımın pozitifliğini bırakır ve simetrik çift doğrusal formları inceler. Sylvester'ın eylemsizlik yasası bunların pozitif ve negatif yönlerini sayar, spektral teorem ise bunları bulmanın bir yolunu verir. P1'de bir kovaryans matrisinin karekökü, bağımsız standart normal örneklemleri ilişkili örneklemlere dönüştürür. C4'te bir kritik noktadaki Hesse matrisi bir öz-eşlenik operatördür ve özdeğerleri noktanın türünü belirler. N7'de spektral teorem, Hilbert uzayındaki kompakt öz-eşlenik operatörler için geçerlidir. Bu operatörlerin özdeğerleri 0'a yakınsayan bir dizi oluşturur.

## Başka kitaplar

Axler [@axler2024] spektral teoremleri burada olduğu gibi Schur teoremiyle ispatlar ve bir operatörün kutupsal ayrışımını ve tekil değer ayrışımını da ele alır. Halmos [@halmos1958] koordinatsız bakış açısını verir. Horn ve Johnson [@hornjohnson2013] matris bilgilerini bir araya toplar ve normal matrisler için birçok test sunar. Golub ve Van Loan [@golubvanloan2013] ile Higham [@higham2002], QR algoritmasını, Jacobi yöntemini ve kutupsal ayrışımın hesaplanmasını ele alır.

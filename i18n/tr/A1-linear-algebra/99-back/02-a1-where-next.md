---
title: Sonraki adım
source: content/A1-linear-algebra/99-back/02-a1-where-next.md
source_hash: "ec1d7a09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir doğrusal sistemi yok etmeyle çözebilir ve ne zaman tek bir çözümü olduğunu, ne zaman çözümü olmadığını, ne zaman sonsuz çoklukta çözümü olduğunu söyleyebilirsiniz. Bir alt uzayın bir tabanını ve boyutunu bulabilir, bir doğrusal dönüşümün matrisini yazabilir ve bir determinantı yok etmeyle hesaplayabilirsiniz. Bir matrisin özdeğerlerini ve özvektörlerini bulabilir, mümkün olduğunda onu köşegenleştirebilir, kuvvetlerini ve üstelini kullanabilirsiniz. Bir alt uzaya izdüşüm alabilir, en küçük karelerle bir doğru uydurabilir ve bir matrisi $QR$ olarak, $LU$ olarak, spektral teoremle ve tekil değer ayrışımıyla çarpanlara ayırabilirsiniz. Bu beceriler birkaç yol açar. Aşağıda adı geçen bütün kitaplar yazılmıştır.

## A2 İleri Doğrusal Cebir

A1, bir matrisin ne zaman köşegenleştirilebilir olduğunu sordu ve bazılarının köşegenleştirilemediğini buldu. A2 tam cevabı verir. Karmaşık sayılar üzerinde iki matris, ancak ve ancak aynı Jordan biçimine sahipse benzerdir; herhangi bir cisim üzerinde ise ancak ve ancak aynı rasyonel kanonik biçime sahipse benzerdir. A2, Kısım 4.7'deki Hamming kodunun iki elemanlı cismi gibi, herhangi bir cisim üzerindeki vektör uzaylarıyla çalışır ve bir tabanı yalnızca işe yaradığında kullanır. Bölüm uzaylarını ve dual uzayları, tam biçimiyle spektral teoremle birlikte karmaşık iç çarpımları, çift doğrusal formları, tensör çarpımlarını ve dış kuvvetleri ekler. Bölüm 13'ü matrislere döner: normlar, Gershgorin diskleri ve bu kitabın Bölüm 9'unun Markov zincirleri için ispatsız kullandığı Perron-Frobenius teoremi. Bölüm 14'ü hesaplamaya ilk bakıştır: yuvarlama, kararlılık, QR algoritması ve Krylov yöntemleri. A2 bu kitabın tamamını ve F1 İspatlar'ı gerektirir, Bölüm 13'ü ise N1 Analiz'in dizilerini ve serilerini kullanır. Doğrusal cebir kullanan sonraki kitapların birçoğu A2'den başlar.

## N2 Çok Değişkenli Analiz

$\mathbb{R}^n$'den $\mathbb{R}^m$'ye bir fonksiyonun türevi bir doğrusal dönüşümdür, bu yüzden N2 bu kitabı hemen her sayfada kullanır. N2'nin ilk bölümü, Bölüm 1'in $\mathbb{R}^n$ uzayında, Kısım 13.4'ün spektral normuyla çalışır. N2'nin zincir kuralı, Kısım 6.4'te olduğu gibi, bir bileşkenin matrisinin matrislerin çarpımı olduğunu söyler. Bir minimum için ikinci türev testi, Kısım 12.3 ve 12.4'ün kuadratik formlarını ve pozitif tanımlı matrislerini kullanır. Ters fonksiyon teoremi tersinir bir matris gerektirir, Lagrange çarpanları ise Kısım 10.3'ün ortogonal tümleyenini kullanır. Katlı bir integralde değişken değiştirme, Kısım 7.8'de olduğu gibi, determinantı hacim olarak kullanır. N2, bu kitabın yanında N1 Analiz'i de gerektirir.

## A3 Gruplar

Boyutu $n$ olan tersinir matrisler çarpma işlemiyle bir grup oluşturur; ortogonal matrisler ve permütasyonlar da öyle. A3 bir karenin sekiz simetrisinden başlar, alt gruplara, bölüm gruplarına, grup etkilerine ve Sylow teoremlerine geçer. Son bölümü, en çok 15 elemanlı bütün grupları listeler ve listenin eksiksiz olduğunu ispatlar. Bu kitabın Bölüm 2 ile 4 arası, 6, 7 ve 10'u gerekir: matrisler ve çarpımları, alt uzaylar, çekirdekler ve görüntüler, determinantlar, bir permütasyonun işareti ve ortogonal matrisler. A3, F1 İspatlar'ı da gerektirir.

## D2 Kombinatorik ve D3 Çizge Teorisi

İki kitap da bu kitabın yanında D1 Ayrık Matematik'i gerektirir. D2, bir yapısı olan nesne ailelerini sayar. Bölüm 2'sindeki Lindström-Gessel-Viennot lemması, kesişmeyen yolları bir determinantla sayar. Bölüm 6'sındaki transfer matrisi yöntemi, Kısım 3.8'in bir çizgedeki yürüyüşleri saydığı gibi, yürüyüşleri ve döşemeleri bir matrisin kuvvetleriyle sayar. Bu kitaptan Bölüm 3, 4, 7 ve 8'i kullanır: matrisler ve kuvvetleri, vektör uzayları, bir permütasyonun işaretiyle determinantlar ve özdeğerler.

D3, çizgeler hakkındaki ana teoremleri ispatlar. Bölüm 10'u, bir çizgenin kapsayan ağaçlarını Kısım 9.3'teki Laplace matrisinin bir determinantıyla sayar ve bir çizgenin kromatik sayısını özdeğerleriyle sınırlar. Bölüm 11'i, dostluk teoremini ispatlamak için simetrik bir matrisin özdeğerlerini kullanır. Bu kitaptan Bölüm 3, 7, 8 ve 12'yi ve Kısım 9.3'ü kullanır: matrisler ve yürüyüşler, determinantlar, özdeğerler, simetrik matrisler için spektral teorem ve bir çizgenin Laplace matrisi.

## F4 Biçimsel Matematik

Bu kitabın “Lean'de” kutuları, bir ifadenin ispat asistanı Lean'de nasıl göründüğünü gösterir. F4 size böyle ispatları Lean 4'te, Mathlib kütüphanesiyle, kendiniz yazmayı öğretir. Kesim III'ü tek bir bölümdür: bu kitabın Bölüm 6'sını, tanımlardan Kısım 6.3'teki rank-sıfırlık teoremine ve sonuçlarına kadar, Lean'de biçimselleştiren Bölüm 9. Bu bölüm vektör uzaylarını, tabanları ve boyutu Mathlib'den alır, dolayısıyla bu kitabın Bölüm 4 ile 6 arasını kullanır. F4, F1 İspatlar'ı da gerektirir.

## A2 ve N2'den sonraki kitaplar

Kısım 2.7, 11.6 ve 13.4, bir bilgisayarın doğrusal bir sistemi çözerken basamak kaybedebileceğini gösterdi. C1 Sayısal Analiz, hesaplama yöntemlerinin hatalarını inceler. Dönüm noktası, diferansiyel denklemleri adım adım çözen yöntemler üzerine Dahlquist'in iki teoremidir. C1, N2'yi ve A2'yi gerektirir. C3 Sayısal Doğrusal Cebir, bu kitabın Bölüm 2, 3 ve 10-13'ü sürdürür. $LU$ ve $QR$ ayrışımlarının ve tekil değer ayrışımının ne zaman kararlı olduğunu ispatlar, büyük matrislerin özdeğerlerini bulur ve büyük sistemleri eşlenik gradyanlarla çözer. C3, C1'den başlar.

P2 İstatistik, bu kitabın Bölüm 10 ile 12 arasını kullanır: izdüşümler, en küçük kareler, spektral teorem ve pozitif tanımlı matrisler. Regresyon ve normal doğrusal model üzerine bölümleri, Bölüm 11'in uydurduğu doğrulara hatalarının bir ölçüsünü verir. N4 Adi Diferansiyel Denklemler, Bölüm 9'un matris üstelinden ve A2'nin Jordan biçiminden başlar. C4 Optimizasyon, en küçük kareler problemlerini çözer, pozitif tanımlı matrisleri ve tekil değer ayrışımını kullanır. P2; P1 Olasılık, N2 ve A2'yi gerektirir. N4, A2'nin yanında N2'yi ve N3 Gerçek Analiz'i de gerektirir; C4 de öyle.

## Başka kitaplar

Bu kitabın düzeyindeki üç ders kitabı, Strang'ın Introduction to Linear Algebra, Axler'ın Linear Algebra Done Right ve okuması ücretsiz olan Hefferon'un Linear Algebra kitaplarıdır. Strang vektörlerden ve matrislerden başlar ve bu kitabın yaptığı gibi sayılarla çalışır. Axler doğrusal dönüşümlerden başlar ve determinantları sonlara bırakır. Halmos'un Finite-Dimensional Vector Spaces kitabı, A2'nin tarzında daha eski bir kitaptır. Hesaplama için Trefethen ve Bau'nun, Golub ve Van Loan'ın ve Higham'ın kitapları Bölüm 11 ve 13'ten daha ileri gider. Horn ve Johnson'ın Matrix Analysis kitabı, özdeğerlerin ve normların eşitsizliklerini bir araya getirir. Grcar'ın makalesi yok etmenin Gauss'un adını nasıl aldığını, Hawkins ise spektral teoremin tarihinde Cauchy'nin payını anlatır. Her bölümün notları bu ve başka kitapların ve makalelerin adını verir.

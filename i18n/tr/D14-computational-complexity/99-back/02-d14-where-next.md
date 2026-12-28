---
title: Sonraki adım
source: content/D14-computational-complexity/99-back/02-d14-where-next.md
source_hash: "b5a108a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık zamanı, belleği, paraları, devreleri, sayımları ve ispatları karşılaştırabilir ve bu karşılaştırmalardan hangilerinin teorem olduğunu, hangilerine ise yalnızca inanıldığını söyleyebilirsiniz. Elinizde PCP teoreminin bir ispatı da var. Bu beceriler birkaç yolu açar.

## D16 Sözderastgelelik

Kısım 6.3, iyi bir üretecin BPP içindeki her algoritmadan paraları kaldırdığını ispatlar. Üstel zamandaki bir fonksiyon devreler için zorsa böyle bir üretecin var olduğunu ifade eder. D16, Nisan ve Wigderson'ın üretecini kurar ve fonksiyon girdilerin çoğunda zorsa üretecin işlediğini ispatlar. Genişleticilere de geri döner. Onda zikzak çarpımı, bir testi az parayla tekrarlayan genişletici üzerindeki yürüyüş ve zayıf bir rastgele kaynağı iyi bir kaynağa dönüştüren çıkarıcılar vardır. Dönüm noktası Reingold teoremidir (2008): Kısım 5.6'daki yönsüz yol problemi L içindedir. D16 için D5 Kodlama Teorisi de gerekir.

## D25 Olasılıksal Olarak Denetlenebilir İspatlar

D25, Bölüm 11 ve 12'nin bittiği yerde başlar. Bu kitabın yalnızca ifade ettiği sonuçları ispatlar: Raz'ın paralel tekrar teoremini, Håstad'ın, bir doğrulayıcının üç bitini okuduğu ispatlar üzerine teoremini ve 2'ye 2 oyunlar üzerine teoremi. Sonuncusu onun dönüm noktasıdır. Bu, tek çözümlü oyunlar sanısı yönünde şimdiye kadar hakem incelemesinden geçmiş en güçlü sonuçtur. D25 için D9 ve D16 gerekir.

## D24 Devre ve İspat Karmaşıklığı

Bölüm 6 devreleri sayar ve Bölüm 9 daha ileri gitmenin neden zor olduğunu söyler. D24, kısıtlamalı devreler için daha ileri gider. Paritenin sabit derinlikli büyük devreler gerektirdiğini ve hiçbir kapı bir değilleme değilse kliklerin büyük devreler gerektirdiğini ispatlar. Önermeler mantığındaki ispatların uzunluğunu da ele alır. Dönüm noktası, Kısım 9.8'in ifade ettiği Williams teoremidir (2011): NEXP'in $\mathrm{ACC}^0$ sınıfından polinom büyüklükte devreleri yoktur. D24 için D9 da gerekir.

## D26 İnce Taneli Karmaşıklık

Bu kitapta her polinom başka her polinom kadar iyidir. D26 üssü sorar. Onda, P içindeki bir problem için daha hızlı bir algoritmanın başka birçoğu için de daha hızlı bir algoritma vereceğini gösteren indirgemeler vardır. Dönüm noktası, Vassilevska Williams ve Williams'ın bir teoremidir. Bu teorem bütün köşe çiftleri arasındaki en kısa yolları, negatif bir üçgenin aranmasını ve başka bazı problemleri birbirine bağlar. Ya hepsinin üssü 3'ten küçük algoritmaları vardır ya da hiçbirinin yoktur. D26 için D15 de gerekir.

## C38 Kuantum Hesaplama

Bölüm 8'de tek tür devre ve birkaç algoritma vardır. C38'de teorinin tamamı vardır: kuantum Fourier dönüşümü, Shor'un sayıları çarpanlarına ayıran algoritması ve Grover'ın her uzunlukta liste için algoritması. NP'nin kuantum biçimi olan QMA sınıfı da oradadır. Gerçek bir kuantum bilgisayar hata yapar. C38'in dönüm noktası, birçok hatayı düzelten ve az kübit harcayan bir kod ailesidir. C38 için C14 Kuantum Mekaniği ve D5 de gerekir.

## A22 Kısıt Sağlama

Bölüm 11 ve 12, bir problemin ne kadarının sağlanabildiğini ölçmek için kısıtları kullanır. A22, bütün kısıtların ne zaman birlikte sağlanabildiğini sorar. Dönüm noktası, Bulatov'un ve Zhuk'un ikilik teoremidir (2017): sonlu sayıda değer üzerinde izin verilen kısıtların sonlu bir listesi için problem ya P içindedir ya da NP-tamdır. Demek ki bu problemler için, Kısım 2.4'teki Ladner teoreminin tersine, P ile NP-tam arasında hiçbir şey yoktur. A22 için A14 de gerekir.

## A28 Tensör Rankı

Kısım 7.4, bir permanenta eşit olan bir determinantın ne kadar büyük olması gerektiğini sorar. A28 bu soruyu cebirsel geometriyle inceler ve aynı türden soruyu iki matrisin çarpımı için sorar. Onda hızlı matris çarpımı için bilinen en iyi yöntemler vardır ve bunlardan bazılarının neden 2 üssüne ulaşamadığını ispatlar. A28 için A9 ve G7 de gerekir.

## D9 Boole Fonksiyonları

Bölüm 11, bir fonksiyonun doğrusal olup olmadığını sınamak için karakterleri kullanır. D9 bu fikirden tam bir teori kurar. Hangi fonksiyonların az sayıda değişkene bağlı olduğunu, bir fonksiyonun gürültüye nasıl tepki verdiğini ve hiçbir değişkenin etkisinin çok olmadığı fonksiyonlar arasında çoğunluğun neden en kararlı olduğunu bulur. Kısım 12.9'daki tek çözümlü oyunlar sanısı üzerine teorem bu olguyu gerektirir. D9 için D4 gerekir, bu kitap gerekmez.

## D15 Rastgele Algoritmalar

Kısım 7.9, negatif elemanı olmayan bir matrisin permanentının bir yaklaşım şeması olduğunu ifade eder. D15 bunu, eşlemeler üzerinde bir Markov zinciriyle ispatlar. Saklanamayacak kadar büyük veriler için de algoritmaları vardır. D15 için D4, D12 ve P4 Stokastik Süreçler gerekir, bu kitap gerekmez.

## C9 Kriptografi ve C7 Kombinatoryal Optimizasyon

Kriptografi, yalnızca bazı girdilerde değil, girdilerin çoğunda zor olan bir probleme ihtiyaç duyar. C9'da, Bölüm 9'un kullandığı tek yönlü fonksiyonlar ve sözde rastgele fonksiyonlar ile bir olguyu gösteren ve başka hiçbir şey göstermeyen ispatlar vardır. C7'de, Goemans ve Williamson'ınki gibi oranı güvenceli algoritmalar, arkalarındaki doğrusal ve yarı tanımlı programlarla birlikte bulunur. İkisi için de bu kitap gerekmez.

## Başka kitaplar

Beş kitap bu kitabın konularının büyük bir bölümünü kapsar, her biri kendi sırası ve beğenisiyle.

- S. Arora ve B. Barak, *Computational Complexity: A Modern Approach*, bu kitaba en yakın olanıdır ve devrelerde, kuantum bilgisayarlarda ve PCP'de daha ileri gider.
- M. Sipser, *Introduction to the Theory of Computation*, kolay okunan bir ilk derstir; Bölüm 1'in makineleri ve alan için iyidir.
- C. Papadimitriou, *Computational Complexity*, 1980'lerin ve 1990'ların sınıflarını, birçok tam problemle birlikte ayrıntılı olarak içerir.
- O. Goldreich, *Computational Complexity: A Conceptual Perspective*, her tanımın ne işe yaradığını açıklar ve paralar ile etkileşimli ispatlar konusunda güçlüdür.
- M. Nielsen ve I. Chuang, *Quantum Computation and Quantum Information*, Bölüm 8'in konusu için standart kitaptır.

Kendi notlarınızı aklınızda tek bir soruyla yeniden okuyun. Her teorem için, ispat makinenin içine mi bakar, yoksa onu yalnızca çalıştırır mı? Bunu cevaplayabilen bir okur, hangi teoremlerin her kâhinle doğru olduğunu ve hangilerinin, P ≠ NP ispatının kullanabileceği bir fikir taşıdığını bilir.

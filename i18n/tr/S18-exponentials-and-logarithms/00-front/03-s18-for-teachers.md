---
title: Aileler ve öğretmenler için bir not
source: content/S18-exponentials-and-logarithms/00-front/03-s18-for-teachers.md
source_hash: "59ea3292"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, 10 ve 11. sınıflardaki, yaklaşık 15-17 yaşındaki öğrenciler içindir. S17'nin devamıdır, bu yüzden öğrenciler fonksiyonları, grafiklerini ve ters fonksiyonlarını bilir. S15'ten doğal sayı ve negatif üsler için üs kurallarını ve karekökleri bilirler.

## Kitap ne öğretiyor

Kitap, $x \mapsto b^x$ fonksiyonunu üç adımda kurar ve sonra onu tersine çalıştırır. Bölüm 1 doğal sayı üsleri ve sabit bir çarpanla büyümeyi kullanır. Bölüm 2 rasyonel üslere bir anlam verir: üs kuralları $2^{1/2} = \sqrt{2}$ olmasını zorunlu kılar. Bölüm 3 rasyonel üsler arasındaki boşlukları sıkıştırma yoluyla doldurur, böylece $2^{\sqrt{2}}$ tek bir değer alır. Bölüm 4 sonucu bir fonksiyon olarak çizer. Bölüm 5 ve 6 bunu bileşik faiz için kullanır. Faiz daha sık eklendikçe büyümenin yaklaştığı değer olarak $e$ sayısı ortaya çıkar.

Logaritma, $x \mapsto b^x$ fonksiyonunun tersi olarak sonra gelir (Bölüm 7). Bölüm 8'deki logaritmanın her özelliği, tersine okunmuş bir üs kuralıdır ve ispatlar bunu söyler. Bölüm 9-11 denklemleri çözer ve logaritmayı yarı ömürler, ikiye katlanma süreleri ve logaritmik ölçekler için kullanır.

## Bu düzeyde ispatlar

İki yer dışında her önermenin eksiksiz bir ispatı vardır. Bölüm 3'teki sıkıştırma gerçek sayıların tamlığını gerektirir ve Bölüm 6'daki $e$ sayısı bir dizinin limitini gerektirir. Kitap, sıkıştırmayı çalıştıran eşitsizlikleri ispatlar ve neyi kabul ettiğini söyler. Limitlerin, $e$ sayısının ve $e^x$ fonksiyonunun tam işlenişi N1 Analiz kitabındadır.

## Üç sık güçlük

### $\log(a + b) = \log a + \log b$ yazmak

Çarpım kuralı $\log(ab) = \log a + \log b$ der. Yıllardır dağılma özelliğini kullanan öğrenciler bunu bir toplama da taşır. Onlardan her kuralı iki sayıyla denemelerini isteyin: $\log(1 + 1) = \log 2$ ama $\log 1 + \log 1 = 0$. Bölüm 8 bu denemeyi, aynı türden üç hatayla birlikte bir “Dikkat” kutusunda verir.

### Negatif sayıların köklerini kesirli kuvvet olarak yazmak

$-8$'in küpkökü $-2$'dir. Ama kitap $(-8)^{1/3}$ yazmaz, çünkü negatif bir tabanda üs kuralları bozulur: $\frac{1}{3} = \frac{2}{6}$ iken $\sqrt[6]{(-8)^2} = 2$ olur. Bölüm 2 bu örneği gösterir ve kesirli üsleri pozitif tabanlara ayırır. Birçok hesap makinesi $(-8)^{1/3}$ için hata ya da karmaşık sayı verir ve bu, sınıf tartışması için iyi bir konudur.

### Üstel büyüme ve $x^2$ gibi büyüme

$2^x$ de $x^2$ de büyür ve küçük $x$ değerlerinde kare bazen daha büyüktür. Öğrenciler çoğu zaman ikisinin “aynı biçimde” büyüdüğünü düşünür. Bölüm 1 sabit bir miktar eklemeyi sabit bir çarpanla çarpmayla karşılaştırır ve Bölüm 4, $n \ge 5$ olan her doğal sayı için $2^n > n^2$ olduğunu ispatlar. Geniş bir pencerede tablolar ve grafikler yardımcı olur, ama ispatı da isteyin.

## Hesap makineleri ve veriler

Bölüm 3'ten itibaren bilimsel bir hesap makinesi gerekir. Bölüm 10 ve 11'deki veriler gerçekçidir ama yuvarlanmıştır. Bölüm 5'teki tutarlar ve faiz oranları, hesap kolay olsun diye küçük seçilmiştir. Sınıfta veri toplamak için “Konuşalım” projelerini kullanın: bir fincan çayın soğuması ya da okuldaki ses düzeyleri, bir telefonla ölçülerek.

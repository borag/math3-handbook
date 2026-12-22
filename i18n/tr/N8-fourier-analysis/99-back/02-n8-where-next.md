---
title: "Sonraki adım"
source: content/N8-fourier-analysis/99-back/02-n8-where-next.md
source_hash: "da822613"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık Fourier katsayılarını ve Fourier dönüşümlerini hesaplayabilir, bir Fourier serisinin ne zaman ve hangi anlamda yakınsadığına karar verebilirsiniz. Bir seriyi Fejér ve Poisson çekirdekleriyle toplayabilir, Parseval özdeşliğini ve Plancherel teoremini kullanabilirsiniz. Poisson toplama formülünü ispatlayabilir ve bir ılımlı distribüsyonun dönüşümünü hesaplayabilirsiniz. Hızlı Fourier dönüşümüyle birlikte sonlu değişmeli gruplar üzerindeki dönüşümle, Pontryagin dualitesiyle, belirsizlik ilkeleriyle ve dönüşümün diferansiyel denklemlerdeki ilk kullanımlarıyla tanıştınız. Bu beceriler birkaç yol açar.

## N9 Kısmi Diferansiyel Denklemler ve N11 Eliptik Denklemler

Bölüm 12 ısı, dalga ve Laplace denklemlerini $\mathbb{R}^n$ üzerinde ve bir yarı düzlemde çözdü; orada dönüşüm her türevi bir çarpmaya çevirir. N9 bu üç model denklemi sınırı olan bölgelerde de çözer. Dönüm noktası, bir yuvarda Dirichlet problemini Poisson formülüyle, ısı denklemini ısı çekirdeğiyle ve $\mathbb{R}^3$'te dalga denklemini Kirchhoff formülüyle çözer. Bu kitabın yanında N4 Adi Diferansiyel Denklemler de gerekir. N11, N9'dan başlar ve eliptik denklemlerin, Kısım 8.7'deki $H^s$ uzayları gibi Sobolev uzaylarındaki zayıf çözümlerini inceler. Dönüm noktası De Giorgi, Nash ve Moser teoremidir: katsayılar yalnızca sınırlı ve ölçülebilir olduğunda bile böyle bir çözüm Hölder süreklidir.

## N12 Spektral Teori

Bölüm 12'nin çarpanları, dönüşüm aracılığıyla okunan, $-\Delta$'nın fonksiyonlarıdır. Isı denklemi $e^{t\Delta}$'yı, Schrödinger denklemi $e^{it\Delta}$'yı uygular. N12, bir operatörün böyle fonksiyonlarını, sınırlı olsun olmasın her öz-eşlenik operatör için kesin bir anlama kavuşturur. Dönüm noktası, üniter gruplar üzerine Stone teoremiyle birlikte, sınırsız öz-eşlenik operatörler için spektral teoremdir. N12, özfonksiyonları Kısım 6.4'teki Hermite fonksiyonları olan, Kısım 11.3'teki harmonik osilatöre döner.

## N13 Harmonik Analiz

Kısım 6.6 Hilbert dönüşümüyle, Kısım 6.7 $L^p$ üzerindeki dönüşümle tanıştırdı. Bölüm 2, bir Fourier serisinin ortalamaları için N6'daki maksimal fonksiyonu kullandı. N13 bu araçların arkasındaki sınırları ispatlar: maksimal eşitsizliği, Riesz-Thorin ve Marcinkiewicz interpolasyon teoremlerini ve Hausdorff-Young eşitsizliğini. Dönüm noktası Calderón ve Zygmund teoremidir; bu teorem, Hilbert dönüşümünün ve benzerlerinin $1 < p < \infty$ için $L^p(\mathbb{R}^n)$ üzerinde sınırlı olduğunu söyler. N13 ayrıca, bu kitabın ispatsız ifade ettiği Carleson teoremini de ele alır.

## N23 Özel Fonksiyonlar, Asimptotik ve Yaklaşım

Bölüm 7 teta fonksiyonunu topladı, Kısım 6.4 de Hermite fonksiyonlarıyla tanıştırdı. N23 gama fonksiyonunu, Bessel fonksiyonlarını ve ortogonal polinomları, bir parametre büyürken bir toplamın ya da bir integralin büyüklüğünü bulan yöntemlerle inceler. Dönüm noktası, $L^1(\mathbb{R})$'nin Fourier dönüşümüne dayanan ve asal sayı teoremini veren, Wiener'in Tauber türü teoremidir. N4 de gerekir.

## N24 İntegral Denklemleri

Bölüm 12, evrişim türünden bir denklemi bütün doğru üzerinde, dönüşümleri bölerek çözdü. Bir yarı doğru üzerinde aynı denklem bir Wiener-Hopf denklemidir ve çember üzerindeki matrisi bir Toeplitz matrisidir. N24 bu denklemleri çözer. Dönüm noktası Gohberg ve Krein'in indeks teoremidir: sürekli sembolü çember üzerinde hiç sıfır olmayan bir Toeplitz operatörü Fredholm'dür ve indeksi, sembolün dolanım sayısının eksi işaretlisidir.

## C6 Sinyal İşleme

Kısım 7.6 örnekleme teoremini ispatladı, Bölüm 9 hızlı Fourier dönüşümünü kurdu, Kısım 11.7 de bir sinyali zamanda ve frekansta aynı anda ölçtü. C6 bu araçları ses ve görüntüler üzerinde kullanır. Filtreler tasarlar, ayrık dönüşümü uygulamada inceler, dalgacıklara ve sıkıştırılmış algılamaya geçer. C3 Sayısal Doğrusal Cebir, P1 Olasılık ve C4 Optimizasyon da gerekir.

## D8 Toplamsal Kombinatorik

Bölüm 9 sonlu bir değişmeli grubun Fourier dönüşümünü kurdu, Kısım 11.6 da bir fonksiyonun ve dönüşümünün ikisinin birden küçük destekli olamayacağını gösterdi. D8 dönüşümü $\mathbb{Z}/N\mathbb{Z}$ ve $\mathbb{F}_2^n$ gibi büyük gruplar üzerinde, tam sayıların yoğun kümelerinde aritmetik diziler bulmak için kullanır. Roth teoremini ispatlar; dönüm noktası 2023 tarihli polinom Freiman-Ruzsa teoremidir. D7 Ekstremal Kombinatorik, N16 Ergodik Teori, A3 Gruplar ve P5 Bilgi Teorisi de gerekir.

## Bu kitabın yanında

Kapanışın dışındaki beş kitap, Bağlantı kısımlarında bu kitapla buluşur. N4 Adi Diferansiyel Denklemler, Kısım 2.9'un bağlandığı sınır değer problemlerinin çözümlerini sinüsler cinsinden açar ve Kısım 12.7'deki denklemlerin değişkenlerini ayırır. N10 Dinamik Sistemler, Kısım 4.4'teki Weyl teoremini ergodik teoriyle yeniden ispatlar; Kısım 4.8 buna bağlanır. P3 Olasılık Teorisi, bir yoğunluğun dönüşümünü onun karakteristik fonksiyonu olarak kullanır; Kısım 5.8 buna bağlanır. P3 ayrıca Bochner teoremini ifade eder; Kısım 10.8 de buna bağlanır. C1 Sayısal Analiz, Kısım 7.7'deki trigonometrik interpolantı hesaplar ve örtüşmesini inceler. A8 Sonlu Grupların Temsilleri, Bölüm 9'daki dönüşümü değişmeli olmayan gruplara taşır; Kısım 9.8 buna bağlanır.

## Kitaplar

Stein ve Shakarchi, Fourier Analysis: An Introduction, Fourier serilerini, $\mathbb{R}$ ve $\mathbb{R}^n$ üzerindeki dönüşümü ve sonlu değişmeli grupları bu kitabın düzeyinde işler. Aritmetik dizilerdeki asallar üzerine Dirichlet teoremiyle biter. Katznelson, An Introduction to Harmonic Analysis, çember üzerindeki serileri daha ayrıntılı ele alır. Doğru üzerindeki dönüşüme, Banach cebirlerine ve yerel kompakt değişmeli gruplara geçer. Körner, Fourier Analysis, tarihi ve olasılıkta, diferansiyel denklemlerde ve sayılar teorisinde kullanımları içeren birçok kısa bölümden oluşur.

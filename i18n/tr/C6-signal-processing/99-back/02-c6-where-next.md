---
title: "Sonraki adım"
source: content/C6-signal-processing/99-back/02-c6-where-next.md
source_hash: "fa0ddafa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir doğrusal sistemi darbe yanıtıyla ve frekans yanıtıyla betimleyebilir ve kararlı olup olmadığına karar verebilirsiniz. Bir sinyali örnekleyebilir ve kaybolanı sınırlayabilir, hesaplanmış bir spektrumu okuyabilir ve verilen bir amaç için bir filtre tasarlayabilirsiniz. Bir sesi parçalara kesebilir, bir filtreden bir dalgacık tabanı kurabilir ve bir resmi onarabilir ya da sıkıştırabilirsiniz. Matris kısıtlı izometri özelliğini taşıdığında $\ell^1$ minimizasyonunun az sayıda ölçümden seyrek bir vektörü bulduğunu ve yeterince satırı olan rastgele matrislerin bu özelliği yüksek olasılıkla taşıdığını ispatladınız. Bu beceriler birkaç yol açar.

## C5 Veri Analizi

Kısım 10.9 dönüm noktasının iki komşusunu adlandırdı. Johnson-Lindenstrauss lemması birçok noktayı az boyutlu bir uzaya gönderir ve uzaklıklarını, Kısım 10.6'dakiyle aynı türden bir kuyruk sınırıyla, neredeyse korur. Matris tamamlama, düşük ranklı bir tablonun boşluklarını, 1-normu yerine nükleer normla doldurur. C5 Veri Analizi, verideki yapıyı bulan birçok başka yöntemin arasında, lemmayı Bölüm 10'unda ispatlar ve matris tamamlamayı Bölüm 12'sinde inceler. C3 ve C4'ün yanı sıra P2 İstatistik ve D3 Çizge Teorisi gerekir.

## D5 Kodlama Teorisi

Bir kod da, az sayıda eleman yanlış olduğunda, bir iletiyi doğrusal ölçümlerden geri kazanır. Alınan bir sözcüğün sendromu yalnızca hatalara bağlıdır ve kod çözücü, sendromu bu olan en seyrek hatayı arar. D5 Kodlama Teorisi aynı soruyu, hiçbir normun yardım etmediği ve işi cebirin yaptığı sonlu cisimler üzerinde inceler. D2 Kombinatorik ve A5 Galois Teorisi gerekir.

## N13 Harmonik Analiz

Bölüm 7 dalgacıkların $L^2(\mathbb{R})$'nin bir tabanını oluşturduğunu gösterdi, Bölüm 6 da aynı uzay üzerinde Hilbert dönüşümünü kullandı. N13, dizinin, $L^p$ uzayları üzerinde Hilbert dönüşümü gibi operatörler hakkındaki cildidir. Yalnızca N8'i ve kapanışını gerektirir. Henüz yazılmamıştır.

## N24 İntegral Denklemleri

Kısım 3.6 sonlu Toeplitz sistemlerini çözdü. N24, integral denklemleri üzerine olan cilttir ve planı, operatörler olarak sonsuz Toeplitz matrislerini içerir. Yalnızca N8'i ve kapanışını gerektirir. Henüz yazılmamıştır.

## C24 Kontrol Teorisi

Bölüm 1, 4 ve 5 bir sistemi verilmiş olarak aldı ve çıktısını bir filtreyle biçimlendirdi. Kontrol teorisi, sistemi yönlendirmek için çıktıyı girdiye geri besler. C24, dizinin bu konudaki cildidir. N10, C4 ve P4 gerekir. Henüz yazılmamıştır ve bu kitap onun ne içereceği konusunda hiçbir iddiada bulunmaz.

## Bir yol seçmek

Filtreleri ve yuvarlama hatalarını sevdiyseniz C3'e dönün ve iteratif yöntemler üzerine bölümlerini, aklınızda Toeplitz matrisleriyle, yeniden okuyun. Bölüm 10'daki rastgele matrisleri sevdiyseniz C5'i okuyun. En seyrek gösterimin biricikliğini sevdiyseniz D5'i okuyun. Bölüm 6 ve 7'nin ispatlarını sevdiyseniz N7 Fonksiyonel Analiz'in bu kitabın kullandığı bölümlerinin ötesiyle, daha sonra da, yazıldığında, N13 ile devam edin.

## Kitaplar

Oppenheim ve Schafer [@oppenheimschafer2010], mühendisler için sistemler, filtreler ve ayrık dönüşüm üzerine, birçok problem içeren standart kitaptır. Mallat [@mallat2009], zaman-frekans analizinden dalgacıklara ve seyrek gösterimlere kadar, Kesim III ve IV'ün çoğunu kapsar. Daubechies [@daubechies1992], tabanlarının kuruluşuyla birlikte, çatılar ve dalgacıklar üzerine on ders verir. Gröchenig [@grochenig2001] zaman-frekans analizini tam ispatlarla ele alır ve Bölüm 6'nın çok ötesine geçer. Foucart ve Rauhut [@foucartrauhut2013] sıkıştırılmış algılamanın teoremlerini, sıfır uzayı özelliğinden Fourier matrisinin rastgele satırlarına kadar, özenle ispatlar.

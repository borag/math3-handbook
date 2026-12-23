---
title: Sonraki adım
source: content/N7-functional-analysis/99-back/02-n7-where-next.md
source_hash: "4b0705c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık fonksiyonların ve operatörlerin normlarını hesaplayabilir, bir normlu uzayın tam ya da refleksif olup olmadığına karar verebilirsiniz. Hahn-Banach teoremini, düzgün sınırlılık ilkesini ve açık dönüşüm teoremini kullanabilir, zayıf ve zayıf-yıldız topolojilerini biliyorsunuz. Bir operatörün spektrumunu hesaplayabilir, Fredholm alternatifini ve kompakt öz-eşlenik operatörler için spektral teoremi ispatlayabilirsiniz. Gelfand dönüşümüyle birlikte Banach cebirleriyle ve distribüsyonlarla tanıştınız. Bu beceriler birkaç yol açar.

## N8 Fourier Analizi

Bölüm 2 bir fonksiyonu ortonormal tabanda açtı, Bölüm 12 ise distribüsyonları kurdu. N8 ikisini de daha ileri götürür. Fourier dönüşümünün $L^2(\mathbb{R}^n)$ uzayında üniter bir dönüşüm olduğunu söyleyen Plancherel teoremini ispatlar. Dönüşümü, Bölüm 12'deki distribüsyonlardan daha küçük bir sınıf olan ılımlı distribüsyonlara genişletir. Ayrıca, Bölüm 11'deki $\ell^1(\mathbb{Z})$ için Gelfand dönüşümünün başlattığı, yerel kompakt değişmeli grupların Pontryagin dualitesini kurar. Bu kitabın yanında N5 Karmaşık Analiz de gerekir.

## N12 Spektral Teori

Bölüm 10 kompakt öz-eşlenik operatörler için spektral teoremi ispatladı. Fiziğin operatörlerinin çoğu kompakt değildir ve $L^2(\mathbb{R})$ üzerindeki $-d^2/dx^2$ gibi birçoğu sınırlı bile değildir. N12 önce sınırlı, sonra sınırsız öz-eşlenik operatörler için spektral teoremi, üniter gruplar üzerindeki Stone teoremiyle birlikte ispatlar. Kısım 10.3'teki min-max ilkesini ve Kısım 10.7'deki Weyl yasasını genişletir. N8'den başlar.

## N9 Kısmi Diferansiyel Denklemler ve N11 Eliptik Denklemler

Bölüm 12 düzlemde Laplace operatörünün temel çözümünü buldu. N9 üç model denklemi, yani Laplace, ısı ve dalga denklemlerini çözer, N11 ise eliptik denklemlerin Sobolev uzaylarındaki zayıf çözümlerini inceler. N11, Kısım 2.7'deki Lax-Milgram teoremini ve Bölüm 9'daki kompakt operatörleri kullanır. N9, N8 ve N4 Adi Diferansiyel Denklemler'den, N11 ise N9'dan başlar.

## N15 Çok Değişkenli Karmaşık Analiz

Kısım 12.8, $\mathbb{C}$'nin bir açık kümesi üzerindeki holomorf fonksiyonların bir Fréchet uzayı oluşturduğunu gösterdi. N15 çok değişkenli holomorf fonksiyonları inceler. Dönüm noktası, Bölüm 2 ve 8'deki Hilbert uzayları ve eşlenik operatörlerle $\bar\partial$-denklemini çözen Hörmander teoremidir. N5 ve G4 Manifoldlar da gerekir.

## N16 Ergodik Teori

Kısım 7.5 kompakt bir metrik uzayın her sürekli dönüşümü için değişmez bir olasılık ölçüsü buldu, Kısım 4.7 ise Banach limitlerini kurdu. N16 bir ölçüyü koruyan sistemleri inceler. Bir Hilbert uzayında ortalama ergodik teoremi ve noktasal ergodik teoremi ispatlar. Dönüm noktası, aritmetik dizilere ilişkin Szemerédi teoremidir. N10 Dinamik Sistemler ve P3 Olasılık Teorisi da gerekir.

## N20 Geometrik Ölçü Teorisi

Bölüm 7, bir dual uzayın birim yuvarının zayıf-yıldız kompakt olduğunu ispatladı; $C(K)$ uzayının duali ise bir ölçüler uzayıdır. N20 bu kompaktlığı ölçülere ve diferansiyel formların duali olan akımlara uygular. Federer ve Fleming'in kompaktlık teoremini ve en küçük alanlı yüzeylerin düzenliliğini ispatlar. N11 Eliptik Denklemler ve G4 de gerekir.

## Olasılık: P6 ve P8

Sonlu varyanslı rastgele değişkenler, bir olasılık uzayının $L^2$ Hilbert uzayını oluşturur. P6 Stokastik Kalkülüs, Itô integralini bu uzaya bir izometri olarak kurar. $K$ operatörünün $\min(x, y) - xy$ çekirdeği, Brown köprüsünün kovaryansıdır. Bu yüzden $K$'nin $\sqrt{2}\sin(n\pi x)$ özfonksiyonları, Brown köprüsünü varyansı $1/(n^2\pi^2)$ olan bağımsız Gauss katsayılarıyla açar. Bu, Karhunen-Loève açılımıdır ve Kısım 10.6'daki Mercer teoremi onun ana adımıdır. P8 Yüksek Boyutlu Olasılık, birim küre üzerindeki nokta ağlarıyla rastgele matrislerin operatör normlarını sınırlar. P6 için P4 Stokastik Süreçler, P8 için P3 de gerekir.

## C17 Dışbükey Analiz

Bölüm 4 dışbükey kümeleri kapalı hiperdüzlemlerle ayırdı, Kısım 7.7 ise Krein-Milman teoremini ispatladı. C17 sonsuz boyuttaki ayırmadan başlar ve dışbükey eşlenikleri, alt diferansiyelleri ve Fenchel ile Rockafellar dualitesini kurar. Optimizasyonun iç nokta yöntemleriyle biter. C4 Optimizasyon da gerekir.

## F22 İspat Madenciliği ve X6 Yoğunlaşmış Matematik

Bu kitaptaki birçok ispat bir limitin var olduğunu söyler ve bir yakınsama hızı vermez. F22 İspat Madenciliği, mantık yoluyla bu ispatlardan sınırlar çıkarır. Bunu metrik, normlu ve Hilbert uzaylarında yapar ve işlenmiş örnek olarak ortalama ergodik teoremi alır. F13 İspat Teorisi de gerekir. Bölüm 12'deki topolojik vektör uzayları bir değişmeli kategori oluşturmaz, bu yüzden cebirin bazı araçları onlarda işlemez. X6 Yoğunlaşmış Matematik onları, bir değişmeli kategori oluşturan yoğunlaşmış vektör uzaylarıyla değiştirir ve sıvı vektör uzaylarının ana teoremini ispatlar. A10 Homolojik Cebir ve G13 Şemalar da gerekir.

## Bu kitabın yanında

Kapanışın dışındaki üç kitap, Bağlantı kısımlarında bu kitapla buluşur. N4 Adi Diferansiyel Denklemler, Kısım 10.8'in spektral teoremin altına yerleştirdiği Sturm-Liouville problemlerini çözer. N5 Karmaşık Analiz, Kısım 8.7'deki Hardy uzayını, Kısım 11.7'deki asal sayı teoremini ve Kısım 12.8'deki holomorf fonksiyonları verir. C4 Optimizasyon, Kısım 4.8'in bağlandığı dışbükey kümelerin ayrılmasını kullanır.

## Kitaplar

Brezis, Functional Analysis, Sobolev Spaces and Partial Differential Equations, Bölüm 1-10'un çoğunu aynı düzeyde işler ve Sobolev uzaylarına ve eliptik denklemlere devam eder. Rudin, Functional Analysis, topolojik vektör uzaylarından başlar ve distribüsyonları, Fourier dönüşümünü, Banach cebirlerini ve bir Hilbert uzayındaki operatörlerin spektral teorisini işler. Lax, Functional Analysis, bu kitapla aynı alanı ve çok daha fazlasını kapsar, analizde ve diferansiyel denklemlerde birçok kullanım gösterir.

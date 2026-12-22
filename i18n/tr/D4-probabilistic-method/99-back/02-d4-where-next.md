---
title: "Bundan sonra nereye"
source: content/D4-probabilistic-method/99-back/02-d4-where-next.md
source_hash: "b222e9b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir nesnenin var olduğunu, onu rastgele seçerek, birinci ve ikinci momentlerle, silmeyle, yerel lemmayla ve bağımlı rastgele seçimle ispatlayabilirsiniz. $G(n, p)$ içinde küçük alt çizgelerin ve bağlantılılığın eşiklerini ve dev bileşenin büyüklüğünü bulabilirsiniz. Çok sayıda bağımsız seçimin bir fonksiyonunun beklenen değerine yakın olduğunu gösterebilir, bir ailenin hiçbir olayının gerçekleşmemesi olasılığını Harris ve Janson eşitsizlikleriyle sınırlayabilirsiniz. Bir küme ailesini düşük diskrepansla boyayabilir ve rastgele bir ispatı deterministik bir algoritmaya dönüştürebilirsiniz. Park ve Pham'ın eşikler üzerine teoreminin ispatını okudunuz. Bu beceriler birkaç yol açar.

## D7 Ekstremal Kombinatorik

Bölüm 6, iki parçalı çizgelerin Turán sayılarını sınırladı ve Kısım 12.6 ayçiçekleriyle tanıştı. D7, verilen bir örüntüden kaçınan bir çizgenin ya da bir küme ailesinin ne kadar büyük olabileceğini sorar. Turán teoremi için kararlılığı ve Erdős, Stone ve Simonovits teoremini ispatlar ve iki parçalı Turán problemini sürdürür. Szemerédi'nin düzenlilik lemmasını ve çıkarma lemmasını ispatlar. Küme sistemleri için Sperner'in, Erdős, Ko ve Rado'nun ve Kruskal ve Katona'nın teoremlerini ispatlar ve ayçiçeklerine tam bir bölüm ayırır. Bunlara doğrusal cebir yöntemini, cap set problemiyle birlikte polinom yöntemini, bayrak cebirlerini ve çizge limitlerini ekler. Dönüm noktası, Balogh, Morris ve Samotij ile Saxton ve Thomason'ın hiperçizge kap teoremidir.

## D9 Boole Fonksiyonları

Bölüm 12, keskin eşikleri ve Friedgut teoremini andı. D9, $\{-1, 1\}^n$ küpünden $\{-1, 1\}$'e giden fonksiyonları Fourier açılımlarıyla inceler. Bir koordinatın etkisini tanımlar, Kahn, Kalai ve Linial teoremini ve Friedgut'un junta teoremini ispatlar; Russo ve Margulis'in ve Friedgut ve Kalai'nin keskin eşik teoremlerini de ispatlar. Araçları hiperkontraktiflik ve değişmezlik ilkesidir. Dönüm noktası, Mossel, O'Donnell ve Oleszkiewicz'in, çoğunluğun en kararlı olduğunu söyleyen teoremidir.

## D14 Hesaplama Karmaşıklığı ve D15 Rastgele Algoritmalar

Bölüm 5 ve 11 rastgele ispatları algoritmalara dönüştürdü. D14, rastgeleliğin hesaplamaya ne kattığını sorar. P ve NP'nin yanında BPP, RP ve ZPP rastgele sınıflarını tanımlar; dönüm noktası, Dinur'un boşluk büyütmesiyle ispatlanan PCP teoremidir. F5 Hesaplanabilirlik ve D12 Algoritmalar da gerekir. D15 rastgele algoritmalar kurar: daraltmayla en küçük kesimler, kutulara atılan toplar, özetleme, polinom özdeşliği testi, rastgele yürüyüşler ve veri akışları. Onun Bölüm 8'i, Kısım 5.6'daki Moser ve Tardos algoritmasına döner. Markov zinciri Monte Carlo yöntemiyle ve permanentin Jerrum, Sinclair ve Vigoda'nın bulduğu yaklaşımıyla biter. D12 ve P4 Stokastik Süreçler de gerekir.

## D18 Rastgele Çizgeler

Bölüm 4, $G(n, p)$'nin ilk eşiklerini, Bölüm 9 da onun kromatik sayısını birinci mertebede buldu. D18 çok daha ileri gider. Küçük alt çizgeleri ve Poisson yaklaşımını, dallanma süreçleriyle dev bileşeni, bağlantılılığı ve mükemmel eşlemeleri ele alır. Hamilton döngülerini Pósa'nın döndürmeleriyle, kapsayan yapıları da Bölüm 12'nin beklenen değer eşiğinde bulur. $G(n, 1/2)$'nin kromatik sayısının yoğunlaşmasını, rastgele düzenli çizgeleri, rastgele k-SAT'ı ve kavite yöntemini inceler. Dönüm noktası, stokastik blok modeli için Kesten-Stigum eşiğidir. D7 ve P4 de gerekir.

## P8 Yüksek Boyutlu Olasılık

Bölüm 7, çok sayıda bağımsız seçimin bir fonksiyonunun beklenen değerine yakın olduğunu göstermek için martingalleri ve Talagrand eşitsizliğini kullandı. P8 yoğunlaşmayı bir teori hâline getirir. Alt Gauss değişkenleri, küre üzerinde ve Gauss uzayında yoğunlaşmayı ve Talagrand'ın dışbükey uzaklık eşitsizliğini ele alır. Bunlara log-Sobolev eşitsizliklerini, rastgele matrisleri ve matris yoğunlaşmasını, VC boyutunu ve zincirlemeyi ekler. Dönüm noktası, Talagrand'ın majorant ölçü teoremidir. Bu kitap değil, P3 ve N7 Fonksiyonel Analiz gerekir.

## Bu kitapla birlikte

D2 Kombinatorik, kısmi sıralı kümeleri, antizincirleri ve kafesleri ele alır; Bölüm 8 dağılmalı kafesleri sözle andı. F2 Mantık, tümceleri ve konjonktif normal biçimi tanımlar; bunlar Bölüm 5 ve 11'deki k-SAT formüllerine biçimsel bir zemin verir. D12 Algoritmalar, Bölüm 5, 10 ve 11'in algoritmalarını ölçtüğü çalışma sürelerini verir. P5 Bilgi Teorisi entropiyi ele alır; entropi, Bölüm 10'daki kısmi boyama lemmasının başka bir ispatını verir. P4 Stokastik Süreçler, Bölüm 4'ün dev bileşende karşılaştığı dallanma süreçlerini ve Markov zincirlerini ele alır.

## Kitaplar

Alon ve Spencer'ın The Probabilistic Method kitabı bu kitabın büyük bölümünü aynı düzeyde işler ve buradaki örneklerin birçoğu oradan gelir [@alon2016]. Molloy ve Reed'in Graph Colouring and the Probabilistic Method kitabı, Bölüm 5 ve 7'nin yerel lemmasını ve yoğunlaşmasını çizge boyamaya taşır ve Kahn'ın liste ayrıt boyaması üzerine teoremini de içerir [@molloy2002]. Janson, Łuczak ve Ruciński'nin Random Graphs kitabı, Bölüm 4 ve 9'daki eşikleri, Poisson yaklaşımını ve Janson eşitsizliklerini tam olarak ele alır ve D18'e götürür [@jansonluczakrucinski2000].

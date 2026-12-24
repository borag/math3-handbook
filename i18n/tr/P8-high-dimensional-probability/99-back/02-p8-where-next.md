---
title: Buradan nereye
source: content/P8-high-dimensional-probability/99-back/02-p8-where-next.md
source_hash: "865d25d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir toplamın, çok değişkenli bir fonksiyonun ve bir supremumun kuyruğunu sınırlayabilirsiniz. Bir supremuma giden dört yol biliyorsunuz: bir ağ, bir karşılaştırma, örüntülerin sayımı ve bir zincir. Sonuncusunun Gauss süreçleri için, bir sabit farkıyla, gerçek değeri verdiğini de biliyorsunuz. Bu beceriler birkaç yol açar.

## P9 Rastgele Matrisler

Bölüm 6-8, rastgele bir matrisin en büyük ve en küçük tekil değerini her boyut için sınırladı. P9 bütün özdeğerlerin birlikte limitini sorar. Yarım daire yasasını ve kenardaki en büyük özdeğerin yasasını ispatlar, son bölümleri de elemanları Gauss olmak zorunda olmayan matrisleri ele alır. Bunun için N5 Karmaşık Analiz de gerekir.

## P15 Yüksek Boyutlu İstatistik

Bölüm 11 az sayıda ölçümden seyrek bir vektör buldu. P15, bilinmeyenlerin gözlemlerden çok olduğu gürültülü verilerden yapılan kestirimi inceler. Hiçbir kestirimin yapamayacağı şeyleri de gösterir. Bunun için P7 Matematiksel İstatistik de gerekir.

## C12 Makine Öğrenmesinin Matematiği

Bir makine, yeni verilerdeki hatası örneklemdeki hatasına yakın olduğunda öğrenir. Bölüm 9 bu farkı, VC boyutu sonlu olan sınıflar için sınırladı. C12 öğrenme teorisini bu noktadan başlayarak marjlar, çekirdekler ve sinir ağlarıyla kurar. Bunun için C5 Veri Analizi de gerekir.

## C26 Rastgeleleştirilmiş Sayısal Doğrusal Cebir

Büyük bir matrisin yerine onun küçük, rastgele bir taslağı konabilir. Bölüm 6 ve 7'deki sınırlar taslağın ne kadar küçük olabileceğini söyler. C26 bunu en küçük kareler, tekil değerler ve düşük ranklı yaklaşım için kullanır. Bunun için C3 Sayısal Doğrusal Cebir de gerekir.

## N46 ve G42: yüksek boyutta dışbükey cisimler

Uygun bir doğrusal dönüşümden sonra, yüksek boyutlu bir dışbükey cismin düşük boyutlu rastgele bir kesiti neredeyse bir yuvardır. Bu, Dvoretzky teoremidir ve ispatı Bölüm 3'teki yoğunlaşmayı ya da Bölüm 8'deki Gordon eşitsizliğini kullanır. N46 sonlu boyutlu normlu uzaylar hakkındadır, G42 ise hacim hakkındadır. G42'nin kilometre taşı, Bourgain'in dilimleme probleminin 2024'te Klartag ve Lehec tarafından çözülmesidir.

## P4 Stokastik Süreçler

Bu kitap bir Gauss sürecinin supremumunu sınırlar. P4 böyle süreçleri kurar, yollarını ve durağan yasalarını inceler ve onları model olarak kullanır. Bunun için P3 gerekir, bu kitap gerekmez; bu yüzden onu şimdi okuyabilirsiniz.

## P14 ve N21

Bölüm 5'teki logaritmik Sobolev eşitsizliği, bir Markov zincirinin başlangıcını ne kadar hızlı unuttuğunu da söyler. P14 bu kullanım hakkındadır. Kısım 5.8'deki, bir yasanın bir başkasına taşınmasının kendine ait bir geometrisi vardır ve N21 bu konunun cildidir.

## Başka kitaplar

Beş kitap, her biri kendi sırası ve zevkiyle, bu kitabın konularının büyük bölümünü kapsar.

- R. Vershynin, *High-Dimensional Probability*, bizim Bölüm 1-3 ve 6-11'imize ve Bölüm 12'deki matris sapma eşitsizliğine yakındır. Veri biliminde birçok kullanım içerir.
- S. Boucheron, G. Lugosi ve P. Massart, *Concentration Inequalities*, Bölüm 5'teki entropi yönteminde ve Bölüm 4'teki eşitsizliklerde daha derine iner.
- M. Ledoux, *The Concentration of Measure Phenomenon*, aynı olguyu geometride, Markov zincirlerinde ve çarpım uzaylarında gösterir.
- M. J. Wainwright, *High-Dimensional Statistics*, araçları keskin hızlarla kestirime uygular.
- M. Talagrand, *Upper and Lower Bounds for Stochastic Processes*, Bölüm 12'yi Gauss olmayan süreçlere doğru sürdürür.

Kendi notlarınızı aklınızda bir soruyla yeniden okuyun. Her teorem için, sonsuz kümenin yerinde hangi sonlu küme durur ve onun her noktası neye mal olur? Bir ağ her nokta için aynı bedeli öder. Bir zincir her ölçekte öder. Bölüm 12'de bedel noktaya bağlıdır. Her ispatın sonlu kümesini ve bedelini söyleyebilen bir okur, ispatı yeniden bulabilir.

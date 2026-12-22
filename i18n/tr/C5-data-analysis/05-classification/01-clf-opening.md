---
title: "İyi huylu mu, kötü huylu mu"
source: content/C5-data-analysis/05-classification/01-clf-opening.md
source_hash: "f7b10664"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Street, Wolberg ve Mangasarian'ın Wisconsin tanı verisi, 212'si kötü huylu ve 357'si iyi huylu 569 meme tümörünü anlatır [@street1993]. İnce bir iğneyle her tümörden hücreler alınmış ve bir program bir görüntüdeki hücre çekirdeklerini ölçmüştür. Yarıçap, doku, alan ve dış hattın içbükey parçalarının sayısının bir ölçüsü olan içbükey noktalar gibi 10 nicelik vardır. Veri, her biri için çekirdekler üzerinden ortalamayı, standart hatayı ve en büyük üç değerin ortalamasını verir. Dolayısıyla her tümörün 30 ölçümü vardır. Bölümün çoğu 10 ortalamayı kullanır; @sec:clf-logistic ve @sec:clf-irls 30 ölçümün hepsini de kullanır.

## Sınıflandırıcılar ve test hataları

Sınıflar $1, \dots, K$ olsun. Sınıflandırıcı, $\mathbb{R}^p$'den $\{1, \dots, K\}$'ye giden bir $g$ fonksiyonudur: $x$ ölçümlerine $g(x)$ sınıfını atar. Tümörler için $K = 2$'dir ve sınıfları, kötü huylu için 1, iyi huylu için 0 olarak yazarız. Bir yöntem $g$'yi $(x_1, y_1), \dots, (x_n, y_n)$ eğitim verisinden kurar; burada $y_i$, $x_i$'nin sınıfıdır.

$g$'nin kendi eğitim verisi üzerindeki hatası iyimserdir. En yakın eğitim noktasının sınıfını kopyalayan kural eğitim verisinde hiç hata yapmaz, ama yeni tümörlerde 14 hata yapar (@sec:clf-knn). Bu yüzden bir test kümesi ayırırız. 569 tümörü Fisher ve Yates'in yöntemiyle, Bölüm 7'nin üreteciyle ve 20261111 tohumuyla karıştırırız. İlk 169 tümör, 59'u kötü huylu olmak üzere, test kümesini oluşturur; öteki 400 tümör, 153'ü kötü huylu olmak üzere, eğitim kümesini oluşturur. Bu, Bölüm 11'in ayırmasıdır. Her ölçüm, 400 eğitim tümörünün ortalaması ve standart sapmasıyla standartlaştırılır (@def:dmx-standardized). Bir sınıflandırıcının test hatası, yanlış sınıfa atadığı test tümörlerinin sayısıdır; test hata oranı ise bu sayının 169'a bölümüdür.

## Tek ölçümlü bir kural

En basit kural, bir ölçümü bir eşikle karşılaştırır. 10 ortalama arasında eğitim tümörlerini en iyi ayıran, ortalama içbükey noktalardır. “Ortalama içbükey noktalar 0.04846'yı aşıyorsa kötü huylu” kuralı 400 eğitim tümöründe 37 hata yapar. 10 ortalamanın herhangi biri üzerindeki başka hiçbir eşik daha az hata yapmaz. @fig:clf-opening içindeki resim eşiği kesikli bir çizgi olarak çizer.

169 test tümöründe kural 13 hata yapar. Bunlar iki türdendir. Her sınıfın test noktalarını kuralın atadığı sınıfa göre sayan tabloya, kuralın **karışıklık matrisi** (confusion matrix) denir. Bu kural için matris şudur:

| gerçek sınıf | kötü huylu denen | iyi huylu denen | toplam |
| --- | --- | --- | --- |
| kötü huylu | 56 | 3 | 59 |
| iyi huylu | 10 | 100 | 110 |

Kötü huylu denen 10 iyi huylu tümör [[false-positive|yanlış pozitif]], iyi huylu denen 3 kötü huylu tümör ise yanlış negatiftir. Yanlış pozitif yeni testlere yol açar; yanlış negatif bir kanseri tedavisiz bırakır. Demek ki iki hata türünün maliyetleri farklıdır ve @sec:clf-bayes eşiği bunlar için kaydırır. @sec:clf-roc, eşik hareket ederken iki hata türünü izler.

Bölümün geri kalanı 10 ortalamanın hepsini birden kullanır. Aynı test kümesinde ulaştığı hatalar doğrusal diskriminant analizi için 9, kuadratik diskriminant analizi için 10, lojistik model için 12 ve 15 en yakın komşu için 10'dur. 30 ölçümün hepsiyle ve küçük bir cezayla lojistik model 2 hata yapar (@sec:clf-irls).

::: check chk:clf-opening
1. Kesikli çizginin kuralı eğitim tümörlerinin ne kadarını doğru sınıflandırır? Test tümörlerinin ne kadarını?
2. Test kümesinde 169 tümörün 59'u kötü huyludur. “Her zaman iyi huylu” kuralı onda kaç hata yapar?
3. Eşik neden test kümesinde en az hatayı yapacak biçimde seçilemez?
:::

---
title: "Etiketsiz gruplar"
source: content/C5-data-analysis/07-k-means/01-kmc-opening.md
source_hash: "49fb7adf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'in penguenleri üç türden gelir: Adelie, Chinstrap ve Gentoo; bunlardan 151, 68 ve 123 kuş vardır. Bir biyoloğun elinde her kuşun dört ölçümünün bulunduğunu, ama türün kaybolduğunu düşünün. Kuşlar gruplara ayrılır mı ve kaç gruba ayrılır? Etiketsiz verilerde gruplar bulmak, kümelemenin görevidir.

## Bölüntüler ve etiketler

Veri, bir veri matrisinin satırları olan $x_1, \dots, x_n \in \mathbb{R}^p$ noktaları olsun. $k$ kümeye bir kümeleme, $\{1, \dots, n\}$ indislerinin boş olmayan $k$ alt kümeye bir $\mathcal{C} = \{C_1, \dots, C_k\}$ bölüntüsüdür; bu alt kümelere küme deriz. Bir program onu, $i \in C_{\ell_i}$ olmak üzere $\ell_1, \dots, \ell_n \in \{1, \dots, k\}$ etiketleri olarak saklar. Etiketler yalnızca $1, \dots, k$'nin bir permütasyonu farkıyla bellidir. $(1, 1, 2, 2)$ ve $(2, 2, 1, 1)$ etiketleri aynı bölüntüyü verir.

$n$ noktanın boş olmayan $k$ kümeye bölüntülerinin sayısı, @def:stirling-second içindeki $S(n, k)$ Stirling sayısıdır. $k = 3$ için bu $(3^n - 3 \cdot 2^n + 3)/6$'dır, dolayısıyla penguenlerin üç kümeye yaklaşık $2.5 \cdot 10^{162}$ bölüntüsü vardır. Hiçbir program bunların hepsini deneyemez.

## Doğru cevap yoktur

Bir küme, birbirine yakın ve öteki noktalardan uzak duran bir nokta grubu olmalıdır. Aynı noktalar kaba bir ölçekte iki grup, ince bir ölçekte altı grup gösterebilir. Bir değişkenin birimlerinin değişmesi bütün uzaklıkları ve onlarla birlikte grupları değiştirir. Bir program kesin bir amaç ister ve farklı amaçlar farklı kümeler verir. @sec:kmc-limits bunu Kleinberg'in bir teoremiyle kesinleştirir.

Her yöntemden önce iki seçim gelir. Birincisi uzaklıktır. @def:dmx-standardized tanımının standartlaştırılmış verisi üzerinde Öklid uzaklığını kullanırız, böylece her ölçümün varyansı 1 olur. Ham veride gram cinsinden vücut kütlesinin varyansı $6.43 \cdot 10^5$'tir, öteki sütunlarınki ise en çok 198'dir; bu yüzden kümeleri neredeyse tek başına vücut kütlesi belirler (@exr:kmc-raw-penguins). İkinci seçim kümelerin $k$ sayısıdır. Yöntemlerin çoğu $k$'yi verilmiş kabul eder ve @sec:kmc-validity onun nasıl seçileceğini sorar.

## Kontrol olarak türler

@fig:kmc-opening içindeki resmin sağ paneli, @sec:kmc-problem kısmından @sec:kmc-plusplus kısmına kadar anlatılan yöntem olan k-ortalamaların $k = 3$ ile kümelerini gösterir. Tablo her kümenin kuşlarını türe göre sayar.

| küme | Adelie | Chinstrap | Gentoo | büyüklük |
| --- | --- | --- | --- | --- |
| 1 | 127 | 5 | 0 | 132 |
| 2 | 24 | 63 | 0 | 87 |
| 3 | 0 | 0 | 123 | 123 |

Küme 3, bütün Gentoo kuşlarını içerir ve başka kuş içermez. Küme 1 ve küme 2, Adelie ve Chinstrap kuşlarını ayırır; 29 kuş yanlış taraftadır. Onları saymak için her kümeyi farklı bir türle, olabildiğince çok kuşun türü kendi kümesiyle uyuşacak biçimde eşleştiririz. Öteki kuşlar yanlış yerleştirilmiştir. Burada en iyi eşleştirme küme 1'i Adelie ile, küme 2'yi Chinstrap ile eşler ve $24 + 5 = 29$ kuş yanlış yerleştirilmiştir.

Kümelerin özgün birimlerdeki ortalamaları programın ne bulduğunu gösterir. Küme 1'in ortalama gaga uzunluğu 38.2 mm, gaga derinliği 18.1 mm, yüzgeç uzunluğu 188.4 mm ve vücut kütlesi 3584.7 g'dır. Küme 2'ninkiler 47.5 mm, 18.8 mm, 196.9 mm ve 3902.0 g, küme 3'ünküler 47.5 mm, 15.0 mm, 217.2 mm ve 5076.0 g'dır. Demek ki Gentoo kuşları büyüktür, yüzgeçleri uzun, gagalarının derinliği azdır. Chinstrap kuşlarının gagaları Gentoo kuşlarınınki gibi uzun, gaga derinlikleri ise Adelie kuşlarınınki gibidir.

$k = 2$ ile aynı yöntem 151 Adelie kuşunun ve 68 Chinstrap kuşunun hepsini bir kümeye, 123 Gentoo kuşunu öteki kümeye koyar.

::: check chk:kmc-opening
1. Dört noktanın boş olmayan iki kümeye bölüntülerinin sayısını bulun ve onları $a, b, c, d$ noktaları için listeleyin.
2. $(1, 1, 2, 2, 3)$ ve $(3, 3, 1, 1, 2)$ etiketleri beş noktanın aynı bölüntüsünü mü verir?
3. $k = 2$ ile kümelerden birinde 151 Adelie ve 68 Chinstrap kuşu, ötekinde 123 Gentoo kuşu vardır. Üç türe göre kaç kuş yanlış yerleştirilmiştir?
:::

---
title: Özet
source: content/D2-combinatorics/06-transfer-matrix/summary.md
source_hash: "e0b3a1bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Paydasının kökleri yalnızca birim kökler olan $P(x)/Q(x)$ üreteç fonksiyonunun katsayıları bir yarı polinomdur: $n$'nin kalan sınıfına bağlı, $n$'nin bir polinomu. $n$ tutarını madenî paralarla ödeme yolları ve en çok üç parçalı bölüntüler bunun örnekleridir.
- Bir kare $A$ matrisi için $\sum_n A^n x^n = (I - xA)^{-1}$ olur ve her eleman, ortak paydası $Q(x) = \det(I - xA) = x^m p_A(1/x)$ olan iki determinantın oranıdır.
- Başlangıcı işaretli kapalı yürüyüşlerin üreteç fonksiyonu $-xQ'(x)/Q(x)$ olur. Bu, $A$'nın kuvvetlerinin izlerinden oluşan seridir. Newton özdeşlikleri $Q$'nun katsayılarını izlerden verir ve Faddeev ile Le Verrier'in indirgeme bağıntısı bu katsayıları hesaplar.
- Transfer matrisi yöntemi, adım adım kurulan nesneleri, durumların ağırlıklı bir çizgesinde yürüyüşler olarak sayar. Yan yana iki 1 içermeyen kelimeler, bir yolun ve bir döngünün boyamaları ve öbeklerinin uzunluğu tek sayı olan kelimeler bunun örnekleridir.
- $m \times n$ bir tahtanın domino döşemeleri, $2^m$ kesim durumundan oluşan bir çizgede boş durumdaki kapalı yürüyüşlerdir. $m = 3$ için üreteç fonksiyon $(1 - x^2)/(1 - 4x^2 + x^4)$ olur.
- Kasteleyn, Temperley ve Fisher, her tahtanın döşeme sayısı için kosinüslerin bir çarpımını verdi. Satranç tahtası için sonuç 12 988 816'dır.
- Sonlu bir otomatın kabul ettiği kelimelerin kümesi olan düzenli dil, paydası $\det(I - xA)$ olan rasyonel bir üreteç fonksiyona sahiptir.
- Bir örüntünün otomatında Knuth, Morris ve Pratt'ın başarısızlık bağlantıları bulunur. $k$ uzunluğundaki bir $w$ örüntüsünden kaçınan kelimelerin üreteç fonksiyonu $c_w(x)/(x^k + (1 - qx) c_w(x))$ olur. Burada $c_w$ korelasyon polinomudur.
- Bir örüntü için ortalama bekleme süresi $q^k c_w(1/q)$ olur. Conway kuralı, uzunluğu 3 olan her örüntünün daha iyi bir yanıtının bulunduğu Penney oyununda bahis oranlarını verir.
- Negatif olmayan bir matrisin bir kuvveti pozitifse en büyük özdeğeri $\rho$ basit ve baskındır ve yürüyüş sayıları $\rho^n$ gibi büyür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c_{w}(x)$ | bir $w$ kelimesinin korelasyon polinomu $c_w(x)$: $w$'nin kendisiyle uyuştuğu $i$ kaydırmaları üzerinden $x^i$ terimlerinin toplamı | @sec:tfm-automata |

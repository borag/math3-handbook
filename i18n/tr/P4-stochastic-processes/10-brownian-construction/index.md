---
title: "Brown hareketinin kurulması"
source: content/P4-stochastic-processes/10-brownian-construction/index.md
source_hash: "93347d88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir Brown yolunu sonlu sayıda anda çizer ve noktaları birleştirir. @fig:bmc-opening içindeki resim, simüle edilmiş tek bir yolu $16$, $256$ ve $65\,536$ adımda gösterir. Izgara ne kadar ince olursa o kadar çok ayrıntı görünür ve adımlar küçülür. Resimler limitte sürekli bir eğri düşündürür.

::: figure fig:bmc-opening {fig=p4-bmc-opening width=1.0 panels=3}
Simüle edilmiş tek bir Brown yolu üç ızgara üzerinde, numpy tohumu $2$ ile. Yol, (a) $n = 4$, (b) $n = 8$ ve (c) $n = 16$ için $k 2^{-n}$ anlarında çizilmiştir. Kaba anlardaki değerler üç panelde aynıdır.
:::

Bir ızgara üzerindeki resim ispat değildir. Sonlu sayıda andaki değerlerin dağılımları, yolların sürekli olup olmadığını belirlemez. Bölüm 1 bizi orada bıraktı: oradaki sürecin dağılımları doğrudur, ama yolları hakkında hiçbir şey bilmiyoruz.

Bu bölüm bu boşluğu kapatır. Başlıca araç, Kolmogorov ve Chentsov'un bir teoremidir: bir sürecin artımları ortalamada yeterince küçükse, süreç sıfır ölçülü kümeler üzerinde, yolları sürekli olacak biçimde değiştirilebilir. Bölüm 1 ile birlikte bu, Brown hareketini verir ve yolların ne kadar pürüzlü olabileceğini söyler. Sinüslerden oluşan rastgele bir seri Brown hareketini bir kez daha verir. Aynı yöntem birden çok boyutta, rastgele yüzeyler ve başka Gauss süreçleri için işler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki sürecin ne zaman birbirinin modifikasyonu olduğunu, ne zaman ayırt edilemez olduğunu söylemek ve birincisinden ikincisine geçmek için sürekli yolları kullanmak;
- Kolmogorov-Chentsov teoreminin moment koşulunu kontrol etmek ve yolların Hölder mertebelerini okumak;
- Brown hareketini sonlu boyutlu dağılımlarından ve rastgele bir sinüs serisinden kurmak;
- yolların $\frac12$'nin altındaki her mertebeden Hölder sürekli olduğunu ve hiçbir aralıkta $\frac12$'nin üstündeki bir mertebeden Hölder sürekli olmadığını göstermek;
- $\mathbb{R}^d$'deki Brown hareketiyle ve sürekli yollar uzayının Borel kümeleriyle çalışmak;
- Brown örtüsü gibi Gauss alanlarının sürekli modifikasyonlarını bulmak.

## Ön koşullar

P1'den birinci Borel-Cantelli lemması (Bölüm 2) gerekir. P3'ten Brown hareketi, Lévy inşası ve karesel değişim (Bölüm 13) ile Gauss vektörleri (Bölüm 7) gerekir. Bu cildin Bölüm 1'inden genişleme teoremi ve çarpım σ-cebirinin sınırları gerekir. N3'ten düzgün yakınsaklık, düzgün sürekli dönüşümlerin genişletilmesi ve trigonometrik polinomların yoğunluğu gerekir. @exr:bmc-chentsov1956, sıkılığı ve Prokhorov teoremini (P3, Bölüm 5) kullanır.

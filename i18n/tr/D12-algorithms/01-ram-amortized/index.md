---
title: RAM modeli, değişmezler ve amortize analiz
source: content/D12-algorithms/01-ram-amortized/index.md
source_hash: "c6a792b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, bir sayı listesini bir bellek bloğunda tutar. Blok dolduğunda ve yeni bir sayı geldiğinde program iki katı büyüklükte bir blok ister ve bütün sayıları bu bloğa kopyalar. @fig:amz-opening, böyle bir listeye yapılan 64 eklemenin maliyetini gösteriyor. Eklemelerin çoğu bir adım tutar, ama 2, 3, 5, 9, 17 ve 33. eklemeler bütün listeyi kopyalar ve bunların sonuncusu 33 adım tutar. Buna rağmen ilk $i$ eklemenin ortalama maliyeti hiçbir zaman 3'e ulaşmaz.

::: figure fig:amz-opening {fig=d12-amz-opening width=0.95}
Bloğu dolduğunda iki katına çıkaran bir diziye yapılan 64 eklemenin her birinin maliyeti (üstte) ve ilk $i$ eklemenin ortalama maliyeti (altta). Bloğu dolu bulan bir ekleme bütün öğeleri kopyalar. Ortalama, 3'teki kesikli çizginin altında kalır.
:::

Burada tek bir ekleme için bir sınır işe yaramaz: en kötü durumda bir ekleme bütün listeyi kopyalar. Programın ihtiyacı olan şey, bir ekleme dizisi için bir sınırdır ve bu sınır her ekleme için bir sabittir. Bu bölüm böyle ifadeleri kesin hâle getirir. Önce hesaplama modelini belirler: bir adımın kesin bir anlamı olduğu kelime RAM modelini. Algoritmaların doğruluğunu değişmezlerle, durduklarını da varyantlarla ispatlar. Sonra maliyetleri dört biçimde ölçer: en kötü durumda, rastgele girdiler üzerinden ortalamada, rastgele seçimler üzerinden beklenen değerde ve bir işlem dizisi üzerinden amortize olarak.

Bu dört maliyet türü, bütün kitabın araçlarıdır. Bu bölümdeki amortize sınırlar Bölüm 4'te yığınlar ve özet tabloları için, Bölüm 5'te birleştir-bul yapısı için yeniden karşımıza çıkar; beklenen maliyetler ise Bölüm 2'de hızlı sıralama için yeniden çıkar. Go paketi `amortized`, bölümün algoritmalarını içerir ve her biri adımlarını sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kelime RAM modelini ifade etmek ve bir algoritmanın bu modeldeki adımlarını saymak;
- bir döngünün doğruluğunu bir değişmezle, durduğunu da bir varyantla ispatlamak;
- bir algoritmanın en kötü durum ve ortalama durum maliyetini vermek ve toplamları integrallerle sınırlamak;
- amortize sınırları toplu analizle, muhasebe yöntemiyle ve potansiyel yöntemiyle ispatlamak;
- büyüyen ve küçülen bir dinamik diziyi, bir ikili sayacı ve iki yığıttan yapılmış bir kuyruğu çözümlemek;
- beklenen maliyetleri, rastgele bir permütasyonun rekorlarında olduğu gibi, gösterge değişkenleriyle hesaplamak.

## Ön koşullar

D1'in Bölüm 16'sından [[running-time|çalışma süresi]], [[loop-invariant|döngü değişmezleri]] ve ikili arama (@alg:binary-search), [[big-o-notation|büyük O]], [[big-omega-notation|büyük Omega]] ve [[big-theta-notation|büyük Teta]] ile harmonik sayılar (@prop:harmonic-log) gerekir. @sec:amz-expected, P1'in Bölüm 4 ve 5'inde olduğu gibi, D1'in Bölüm 15'indeki [[indicator-variable|gösterge değişkenlerini]] ve [[expectation-finite|beklenen değeri]] kullanır. @sec:amz-invariants, F1'in Bölüm 7 ve 8'indeki [[strong-induction|güçlü tümevarımı]] ve [[euclidean-algorithm|Öklid algoritmasını]] kullanır.

---
title: Monovaryantlar
source: content/D11-olympiad-combinatorics/03-monovariants/index.md
source_hash: "74417ea8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş tam sayı bir beşgenin köşelerinde duruyor ve toplamları pozitif. Bunlardan biri, diyelim $y$, negatif olduğu sürece $y$'yi iki komşusuna ekleyebilir ve $y$'nin yerine $-y$ yazabiliriz. Bu, 1986 Uluslararası Matematik Olimpiyatı'nın 3. problemidir ve tek bir soru sorar: süreç mutlaka durur mu? @fig:mono-opening içinde dört adımlık bir koşu gösteriliyor ve bu koşu hiç negatif sayı kalmadan bitiyor.

::: figure fig:mono-opening {fig=d11-mono-opening}
$2, -3, 4, -1, 1$ ile başlayan IMO 1986, 3. problemin beşgen süreci. Her adım, gölgeli negatif sayıda işler. Her beşgenin altında, her adımda azalan bir $f$ niceliğinin değeri yazılıdır: 42, 24, 18, 12 ve 6.
:::

Birkaç başlangıcı denemek hiçbir şeyi ispatlamaz, çünkü hepsini deneyemeyiz. Beşgenlerin altındaki sayılar bir ispata işaret ediyor. Bu sayılar, bir tam sayı olan, hiçbir zaman negatif olmayan ve her adımda azalan bir $f$ niceliğinden gelir. Her adımda azalan bir tam sayı sonsuza kadar azalamaz, bu yüzden süreç durur. Yalnızca tek yönde değişen bir nicelik bir monovaryanttır ve bu bölüm monovaryantlar hakkındadır.

Bölüm 2'deki bir değişmez, bir sürecin nereye gidemeyeceğini söyler. Bir monovaryant ise bir sürecin sonsuza kadar sürmeyeceğini söyler. Ayrıca sürecin ne kadar sürdüğünü ve nerede bittiğini de söyleyebilir. Kısım 1 tanımı ve ilk örneği verir: işaretlerini değiştirdiğimiz bir sayı tablosu. Kısım 2, azalan bir tam sayının durması gerektiğini ispatlar ve beşgen problemini çözer. Kısım 3, bir asker ordusunu durdurmak için bir tahtanın karelerinde altın orandan kurulmuş bir ağırlık kullanır. Kısım 4, monovaryantın bir sayı listesi olmasına izin verir ve listeleri bir sözlükteki gibi karşılaştırır. Kısım 5 ve 6, 2019 ve 2022 yıllarından madenî paralarla ilgili iki olimpiyat problemiyle, bir sürecin kaç adım sürdüğünü ve nerede bittiğini sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir monovaryantı tanımak ve onu bir değişmezden ayırmak;
- değerleri doğal sayı olan bir monovaryantla bir sürecin durduğunu ispatlamak;
- Conway'in askerlerinde olduğu gibi, bir oyunun konumları üzerinde hiçbir hamlenin artıramayacağı bir ağırlık kurmak;
- sayı listelerini sözlük sırasında karşılaştırmak ve bir listeyi monovaryant olarak kullanmak;
- bir sürecin adım sayısını bir monovaryantın değer aralığıyla sınırlamak ve IMO 2019'daki madenî para probleminde ortalama adım sayısını bulmak;
- IMO 2022'deki madenî para probleminde olduğu gibi, bir sürecin bittiği durumları bulmak.

## Ön koşullar

F1 Bölüm 7'den [[well-ordering-principle|iyi sıralama ilkesini]] ve [[proof-by-induction|tümevarımla ispatı]], F1 Bölüm 6'dan [[total-order|tam sıralamaları]] bilmeniz gerekir. D1'den Bölüm 6'daki [[golden-ratio|altın oranı]] ve bir alıştırma için Bölüm 7'deki [[integer-partition|tam sayı bölüntülerini]] bilmeniz gerekir. Bu kitabın Bölüm 2'sinden bir sürecin [[state-graph|durum çizgesini]] ve değişmez testi @prop:ivt-unreachable ile birlikte [[process-invariant|sürecin değişmezlerini]] bilmeniz gerekir.

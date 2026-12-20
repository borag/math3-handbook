---
title: Hangisi daha iyi alışveriş?
source: content/S9-ratio-and-rate/03-unit-rates/03-better-buy.md
source_hash: "5729c759"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki dükkâna dönelim. 6 kaplık yoğurt paketi 54, 8 kaplık paket 64 tutuyor. Leo her kap için daha az ödemek istiyor. Küçük paket daha az para tutuyor ama daha az kap da veriyor. Paketleri adil biçimde karşılaştırmak için Leo'nun aynı sayıda kabı karşılaştırması gerekir. @fig:urt-common-amount iki paketi de 24 kaba getiriyor.

::: figure fig:urt-common-amount {fig=s9-urt-common-amount width=1}
Aynı kap sayısına getirilmiş iki paket. 6 kaplık dört paket 24 kap eder ve 216 tutar. 8 kaplık üç paket 24 kap eder ve 192 tutar.
:::

24 kap için küçük paketler 216, büyük paketler 192 tutuyor. Büyük paket daha iyi alışveriştir. Bu yol işe yarar ama önce ortak bir kap sayısı bulmanız gerekir. Daha kısa bir yol var: 1 kabın fiyatını karşılaştırın.

## Birim fiyat

::: definition def:urt-unit-price (Birim fiyat) {lean="none: school language for the price of one unit of a thing that is sold"}
Satılan bir şeyin **birim fiyat**ı, onun 1 biriminin fiyatıdır: 1 kabın, 1 kg'ın, 1 litrenin ya da 1 metrenin fiyatı.
:::

Birim fiyat bir birim orandır: miktarın 1 birimi başına düşen fiyattır. Bu yüzden onu bölmeyle bulursunuz: fiyat bölü miktar. Paketler için her kap $54 \div 6 = 9$ ve her kap $64 \div 8 = 8$ eder. Büyük paketin birim fiyatı daha düşüktür, bu yüzden daha iyi alışveriştir. Bu, @fig:urt-common-amount içindeki resimle uyuşuyor.

Dükkânlar raf etiketinde, paketin fiyatının altında çoğu zaman bir birim fiyat verir. Kütleyle satılan şeylerde etikette sık sık kg başına ya da 100 g başına fiyat yazar. İçeceklerde litre başına fiyat yazar.

## Birim fiyat neden belirleyicidir

Birim fiyatı da miktarı da aynı olan iki paketin fiyatları aynıdır. Birim fiyatlar farklıysa, birim fiyatı düşük olan paket her miktar için daha düşük fiyat verir.

::: proposition prop:urt-lower-unit-price (Düşük birim fiyat daha iyi alışveriştir)
A paketinin birim fiyatı $a$, B paketinin birim fiyatı $b$ olsun ve $a < b$ olsun. O zaman her $n$ miktarı için $n$ birim, A paketinin birim fiyatıyla B paketininkinden daha az tutar.
:::

::: proof
@prop:urt-times-amount gereğince, $n$ birim A paketinin birim fiyatıyla $n \times a$, B paketininkiyle $n \times b$ tutar. $n$ birimin her biri birinci durumda $a$, ikinci durumda $b$ eder ve $a$, $b$'den küçüktür. Bu yüzden $a$'lık $n$ grup, $b$'lik $n$ gruptan azdır ve $n \times a < n \times b$.
:::

Açılışta $n = 24$ için $24 \times 9 = 216$ ve $24 \times 8 = 192$ buluruz. Bunlar @fig:urt-common-amount içindeki sayılardır.

::: example ex:urt-cheap-not-best (Daha ucuz ama daha iyi alışveriş olmayan paket)
6 kaplık paket 54, 8 kaplık paket 64 tutuyor. 6 kaplık paket daha az para tutar: 54, 64'ten küçüktür. Ama daha iyi alışveriş değildir, çünkü onda her kap 9 eder, öbür pakette ise yalnızca 8. Bir paketin fiyatının düşük olması, her kabın fiyatının düşük olduğu anlamına gelmez. Daha iyi alışverişi bulmak için paketlerin fiyatlarını değil, her zaman birim fiyatları karşılaştırın.
:::

## Kütlelerden gelen ondalık sayılar

Bu kitapta fiyatlar doğal sayıdır. Ama bir kütle çoğu zaman 2.5 kg gibi bir ondalık sayıdır ve o zaman birim fiyat da ondalık olabilir. @fig:urt-rice üç pirinç torbasını gösteriyor.

::: figure fig:urt-rice {fig=s9-urt-rice width=1}
Üç pirinç torbası: 1 kg 18, 2.5 kg 40 ve 4 kg 60. Her sütunun yüksekliği 1 kg'ın fiyatıdır: 18, 16 ve 15.
:::

::: example ex:urt-rice (Üç pirinç torbası)
@fig:urt-rice içindeki her pirinç torbasının birim fiyatını bulun.

Adım 1. 1 kg'lık torba 18 tutar, yani birim fiyat kg başına 18'dir.

Adım 2. 2.5 kg'lık torba 40 tutar. Bölün: $40 \div 2.5$. İki sayıyı da 10 ile çarpın, bu bölümü değiştirmez: $400 \div 25 = 16$. Birim fiyat kg başına 16'dır.

Adım 3. 4 kg'lık torba 60 tutar. Bölün: $60 \div 4 = 15$. Birim fiyat kg başına 15'tir.

Adım 4. Karşılaştırın: $15 < 16 < 18$. 4 kg'lık torbanın birim fiyatı en düşüktür, bu yüzden daha iyi alışveriştir.
:::

Bölüm de bir ondalık sayı olabilir. Un, 2 kg'lık torbada 25, 5 kg'lık torbada 60 tutuyor. Birim fiyatlar kg başına $25 \div 2 = 12.5$ ve $60 \div 5 = 12$'dir. Hiçbir madenî para 12.5 etmez ama birim fiyat, ödediğiniz bir fiyat değil, karşılaştırılacak bir sayıdır. 5 kg'lık torba, her kilogramda 0.5 farkla daha iyi alışveriştir.

## 100 g başına fiyatlar

Küçük paketlerde kg başına birim fiyat büyük bir sayı olabilir, 1 g başına fiyat ise çok sıfırlı küçük bir ondalık sayıdır. Bu yüzden raf etiketleri çoğu zaman 100 g başına fiyat verir. @fig:urt-per-100g, 100 g'lık parçalara bölünmüş iki bal kavanozunu gösteriyor.

::: figure fig:urt-per-100g {fig=s9-urt-per-100g width=1}
İki bal kavanozu: A kavanozu 250 g için 30, B kavanozu 400 g için 44 tutuyor. A kavanozunun her 100 g'ı 12, son 50 g'ı 6 eder. B kavanozunun her 100 g'ı 11 eder.
:::

A kavanozunda 250 g var, bu da 100 g'lık 2.5 parçadır. Yani 100 g, $30 \div 2.5 = 12$ eder. B kavanozunda 400 g var, bu da 100 g'lık 4 parçadır. Yani 100 g, $44 \div 4 = 11$ eder. B kavanozunun 100 g başına fiyatı daha düşüktür, bu yüzden daha iyi alışveriştir. 100 g başına fiyatları da kg başına fiyatları da karşılaştırabilirsiniz: ikisi de aynı cevaba götürür, çünkü her kavanoz için kg başına fiyat, 100 g başına fiyatın 10 katıdır.

## Bir fiyat birimi başına ne kadar

Her fiyatta ikinci bir birim oran vardır: 1 fiyat birimine aldığınız miktar. Yoğurtta 54'e 6 kap, 1'e $\tfrac{6}{54} = \tfrac{1}{9}$ kap verir. 64'e 8 kap, 1'e $\tfrac{8}{64} = \tfrac{1}{8}$ kap verir. Şimdi büyük sayı daha iyi alışveriştir, çünkü bir kabın $\tfrac{1}{8}$'i, bir kabın $\tfrac{1}{9}$'inden fazladır.

::: example ex:urt-juice (Bir fiyat birimine meyve suyu)
1.5 L'lik bir şişe meyve suyu 30, 2 L'lik şişe 36 tutuyor. Hangisi daha iyi alışveriştir?

Adım 1. 1 fiyat birimine düşen miktarı bulun. Küçük şişe için $1.5 \div 30 = 0.05$ L, yani 50 mL. Büyük şişe için $2 \div 36 = \tfrac{1}{18}$ L, yani yaklaşık 56 mL.

Adım 2. Karşılaştırın: yaklaşık 56 mL, 50 mL'den fazladır. Büyük şişe her fiyat birimine daha çok meyve suyu verir.

Adım 3. Birim fiyatlarla kontrol edin: litre başına $30 \div 1.5 = 20$ ve $36 \div 2 = 18$. Büyük şişenin birim fiyatı daha düşüktür. İki yol da aynı sonucu verir.
:::

Demek ki iki kural var. Birim başına fiyatta küçük sayı kazanır. Fiyat birimi başına miktarda büyük sayı kazanır. Karşılaştırmadan önce hangi birim orana sahip olduğunuzu sözle söyleyin.

## Birim fiyattan fazlası

Birim fiyat, hangi paketin her birim için daha az tuttuğunu söyler. Her şeyi söylemez. Hepsini kullanamıyorsanız büyük paket iyi bir alışveriş değildir.

::: pitfall pit:urt-waste (Düşük birim fiyat ve israf)
2 L'lik bir süt şişesi 30, 1 L'lik şişe 16 tutuyor. Birim fiyatlar litre başına 15 ve 16'dır, bu yüzden büyük şişe daha iyi görünür. Ama Mai, süt bozulmadan önceki günlerde yalnızca 1 L süt kullanıyor. 1 L'yi atarsa kullandığı 1 L için 30 öder. O zaman aynı litre için 16 tutan küçük şişe onun için daha iyi alışveriştir. Birim fiyat, tamamını kullanacağınız ve aynı kalitedeki şeyleri karşılaştırır.
:::

Kalite de aynı türden bir sorudur. Birim fiyatları farklı iki elma torbasında farklı boyda ya da farklı tazelikte elmalar olabilir. Matematik sayıları karşılaştırır. Şeylerin aynı olup olmadığına siz karar verirsiniz.

::: check chk:urt-better-buy
1. A paketinde 20'ye 4 sabun, B paketinde 24'e 6 sabun var. İki birim fiyatı ve daha iyi alışverişi bulun.
2. 1.5 kg'lık bir şeker torbası 24 tutuyor. Kg başına birim fiyatı bulun.
3. 300 g'lık bir çay kutusu 45, 500 g'lık kutu 70 tutuyor. Her kutunun 100 g başına fiyatını bulun.
4. Fiyatı daha yüksek bir paket daha iyi alışveriş olabilir mi? Bu kısımdan bir örnek verin.
:::

---
title: Notlar
source: content/P5-information-theory/02-divergence-information/notes.md
source_hash: "f6a9d3a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Solomon Kullback ve Richard Leibler ıraksamayı 1951'de, bir örneklemde iki hipotezi birbirinden ayırt etmeye yarayan ortalama bilgi olarak tanıttı [@kullback1951]. Bir yıl sonra Herman Chernoff, iki hatadan büyük olanının üssünü buldu [@chernoff1952]. @sec:mutu-testing kısmındaki lemma Charles Stein'ın adını taşır.

Edwin Jaynes 1957'de, yalnızca bazı ortalamalar bilindiğinde entropisi en büyük olan dağılımı seçmeyi önerdi ve fiziğin Gibbs dağılımlarını bu yolla elde etti [@jaynes1957]. Imre Csiszár 1975'te dışbükey bir kümedeki en yakın dağılımı inceledi ve @eq:mutu-pythagoras eşitsizliğine yerini kazandırdı [@csiszar1975].

Rudolf Ahlswede ve Peter Gács 1976'da bir kanalın ıraksamaları hangi çarpanla daralttığını inceledi [@ahlswedegacs1976]. William Evans ve Leonard Schulman 1999'da bu tür çarpanları gürültülü parçaları olan devreler için kullandı [@evansschulman1999].

## Buradan nereye

Bölüm 3, zincir kurallarını kombinatorikteki eşitsizlikler için kullanır. Bölüm 7, $I(p, W)$ değerinin $p$ üzerinden maksimumunu alır; bu, bir kanalın kapasitesidir. Bölüm 8, kanallar için alt sınırları veri işleme ile ispatlar. Bölüm 11, verinin sınırlı sayıda hata içeren bir kopyası için, $I(p, W)$ değerinin $W$ üzerinden en küçük değerini alır. P3'te Sanov teoremi (Bölüm 8), bir örneklemin göreli sayılarının bir dağılımlar kümesine düşme olasılığını verir ve bu olasılığın üssü en küçük ıraksamadır.

## Başka kitaplar

Thomas Cover ve Joy Thomas, daralma dışında bu bölümün bütün konularını ele alır [@coverthomas2006, Bölüm 2, 11 ve 12]. Yury Polyanskiy ve Yihong Wu birçok ıraksamayı aynı anda ele alır ve kitaplarında güçlü veri işleme üzerine bir bölüm vardır [@polyanskiywu2025, Bölüm 2, 3, 7 ve 33]. Imre Csiszár ve János Körner sonlu kümeler için keskin biçimler verir [@csiszarkorner2011, Bölüm 1 ve 3].

## Lean

Mathlib'de iki sonlu ölçünün ıraksaması `InformationTheory.klDiv` adıyla, nat cinsinden ve $[0, \infty]$ içinde değerlerle vardır [@mathlib2026]. Mathlib eşitlik durumunu, bir zincir kuralını ve dönüşümler ile çekirdekler için veri işlemeyi ispatlar. Karşılıklı bilgi, gürültüyle daralma, Stein lemması ve maksimum entropi dağılımları orada bulunamadı.

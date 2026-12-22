---
title: Olimpiyat düzeyinde güvercin yuvası argümanları
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/index.md
source_hash: "d04bfecd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

12, 23, 31, 38, 45, 57, 64, 71, 86 ve 99 sayılarını alın. Bu sayıların $2^{10} - 1 = 1023$ boş olmayan alt kümesi var ve @fig:php-opening bu alt kümeleri toplamlarına göre sıralıyor. Toplamlar 12 ile 526 arasındadır. Yani 1023 alt küme en çok 515 değeri paylaşır ve birçok değer birden fazla kez alınır. Her biri iki basamaklı olan herhangi on sayının alt küme toplamları en çok $90 + 91 + \dots + 99 = 945$ olur. Bu yüzden farklı iki alt kümenin toplamı her zaman aynı olur. Bu, 1972 olimpiyatının 1. problemiydi ve sayım ispatın tamamıdır.

::: figure fig:php-opening {fig=d11-php-opening}
12, 23, 31, 38, 45, 57, 64, 71, 86, 99 sayılarının 1023 boş olmayan alt kümesi, toplamlarına göre sayılmış. Her çubuk bir toplamın üzerinde durur ve yüksekliği o toplamı veren alt küme sayısıdır. Yalnızca 354 farklı toplam oluşur, hepsi en çok 526'dır ve bunların 249'u iki ya da daha fazla alt kümeye aittir.
:::

İlkenin kendisi D1 Bölüm 4'teki ilkedir. Kutulardan daha çok nesne kutulara konursa bir kutuya iki nesne düşer. Olimpiyat düzeyinde ilke değişmez. Değişen, nesnelerin ve kutuların seçimidir. İyi bir seçim çoğu zaman gizlidir: kutular kalanlar, bir karenin parçaları ya da bir çizgenin ayrıtlarının renkleridir. Bazen hiç kutu olmaz, yalnızca bir ortalama vardır.

Kısım 1 ilkeyi hatırlatır ve alt kümeler problemini, ispatı çalıştıran bir programla çözer. Kısım 2 ortalamaları ele alır: bir çemberin çevresinde, bir tahta üzerindeki bir yol boyunca ve 21 kız ile 21 erkeğin bulunduğu bir tabloda. Kısım 3 düzlemi karelere böler ve koordinatları tam sayı olan noktalar hakkındaki Blichfeldt lemmasını ve Minkowski teoremini ispatlar. Kısım 4 kalanları kullanır ve küçük $n$ için Erdős, Ginzburg ve Ziv teoremini ispatlar. Kısım 5, IMO 1978'in dernek problemi için sayıları ve ayrıtları boyar. Kısım 6 dizilerde ve düzlemin noktalarında monoton örüntüler bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir güvercin yuvası argümanının nesnelerini ve kutularını adlandırmak ve ikisini de saymak;
- IMO 1972, Problem 1'i çözmek ve aynı sayımın dokuz sayı için neden işe yaramadığını söylemek;
- IMO 2001, Problem 3'teki gibi, bir çemberin çevresinde, bir yol boyunca ve bir tablonun satırları ile sütunları üzerinde ortalamaları kullanmak;
- düzlemi birim karelere bölerek Blichfeldt lemmasını ve Minkowski teoremini ispatlamak;
- Erdős-Ginzburg-Ziv teoremini $n = 2, 3, 4$ için ispatlamak ve aynı eşleştirmeyi IMO 1985, Problem 4 için kullanmak;
- IMO 1978, Problem 6'yı bir tam çizgenin ayrıtlarını boyayarak çözmek;
- düzlemdeki noktalar arasında kaseleri ve başlıkları bulmak ve genel konumdaki beş noktanın bir dışbükey dörtgen içerdiğini ispatlamak.

## Ön koşullar

F1 Bölüm 10'daki [[pigeonhole-principle|güvercin yuvası ilkesi]] ile D1 Bölüm 4'teki [[general-pigeonhole|genelleştirilmiş güvercin yuvası ilkesi]] ve [[erdos-szekeres-theorem|Erdős-Szekeres teoremi]] gerekir. Kısım 4, F1 Bölüm 9'daki [[congruence|denklikleri]] ve $n$ modülündeki [[residue-class|kalan sınıflarını]] kullanır. Kısım 5, D1 Bölüm 9, 13 ve 14'teki [[complete-graph|tam çizgeyi]], [[edge-coloring|ayrıt boyamalarını]], [[ramsey-number|Ramsey sayılarını]] ve [[sum-free-set|toplamsız kümeleri]] kullanır. Kısım 3, düzlemdeki bir bölgenin alanını kullanır.

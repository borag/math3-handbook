---
title: Boyama ve döşeme argümanları
source: content/D11-olympiad-combinatorics/08-colouring-tiling/index.md
source_hash: "87bf189b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir satranç tahtasının karşılıklı iki köşesini @fig:tile-opening içindeki gibi çıkarın. Her biri iki kare büyüklüğünde olan 31 domino, geriye kalan 62 kareyi örtebilir mi? Elle yapılan bir arama hiçbir örtme bulamaz, ama bir arama örtmenin olmadığını kolayca ispatlayamaz. Tahtanın renkleri soruyu iki satırda çözer. Her domino bir koyu ve bir açık kareyi örter, bu yüzden 31 domino her renkten 31 kareyi örter. Çıkarılan iki köşe de koyudur, bu yüzden tahtada 30 koyu ve 32 açık kare vardır. Hiçbir örtme yoktur.

::: figure fig:tile-opening {fig=d11-tile-opening}
Karşılıklı iki köşesi çıkarılmış satranç tahtası. İki köşe de koyudur, bu yüzden 30 koyu ve 32 açık kare kalır. Her domino her renkten bir kareyi örter, bu yüzden hiçbir domino kümesi bu tahtayı örtemez.
:::

Bölümün örüntüsü budur. Bir boyama, tahtanın her karesine bir etiket verir. Her karo etiketleri belirli bir biçimde örter, bu yüzden tahtadaki etiketler bir koşulu sağlamalıdır ve koşulu sağlamayan bir tahta döşenemez. Koşul sağlandığında genellikle bir de yapı gerekir. Aynı yöntem tahta üzerinde hareket eden taşlar için de işe yarar, çünkü her hamlenin bilinen bir biçimde değiştirdiği bir boyama, Bölüm 2'deki bir değişmezdir.

Kısım 1, Gomory'nin kapalı yoluyla, satranç tahtasından iki kare çıkarıldığında boyamanın işin tamamı olduğunu ispatlar. Kısım 2, $k$ uzunluğundaki çubuklar ve tuğlalar için daha fazla renk kullanır. Kısım 3 poliominolarla döşer: kenarı $2^n$ olan bir tahtada L-trominolar, ayrıca T-tetrominolar. Kısım 4 renkleri, karmaşık sayılar da dahil, sayılarla değiştirir ve bir kenarı tam sayı olan dikdörtgenlere bölünmüş bir dikdörtgenin bir kenarının tam sayı olduğunu ispatlar. Kısım 5 hareketli taşlara döner: IMO 1993 solitaire oyunu ve dört satırlı bir tahtada at. Kısım 6 iki ve üç satırlı tahtaların domino döşemelerini sayar ve her tahta için bir program verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tahtanın sahip olduğu renkleri her karonun örttüğü renklerle karşılaştırarak bir tahtanın döşenemeyeceğini ispatlamak;
- verilen bir karo için bir boyama seçmek: iki renkle, köşegenler boyunca $k$ renkle ya da her karoda toplamı 0 olan sayılarla;
- boyama izin verdiğinde bir tahtayı bir yapıyla döşemek; Gomory'nin yolunun dominolar için, çeyrekler üzerindeki tümevarımın L-trominolar için yaptığı gibi;
- bir boyamayı bir oyunun değişmezi olarak kullanmak; IMO 1993, Problem 3 solitaire oyunu ve dört satırlı bir tahtadaki at turlarında olduğu gibi;
- iki ve üç satırlı tahtaların domino döşemelerini indirgeme bağıntılarıyla, herhangi bir tahtanınkini ise sütun sütun çalışan bir programla saymak.

## Ön koşullar

Bölüm 2'deki [[process-invariant|değişmezleri]] ve F1'deki [[proof-by-induction|tümevarımla ispatları]] bilmeniz gerekir. Kısım 1, dominolarla bir döşemeyi bir [[bipartite-graph|iki parçalı çizgenin]] bir [[perfect-matching|mükemmel eşlemesi]] olarak okur ve D1 Bölüm 10 ile 12'den bir [[hamiltonian-cycle|Hamilton döngüsü]] kullanır. Kısım 2 ve 5, F1 Bölüm 9'daki [[congruence|denklikleri]] kullanır. Kısım 4 okul cebirindeki birim kökleri, Kısım 6 ise D1 Bölüm 6'daki [[linear-recurrence|doğrusal indirgeme bağıntılarını]] ve [[fibonacci-number|Fibonacci sayılarını]] kullanır.

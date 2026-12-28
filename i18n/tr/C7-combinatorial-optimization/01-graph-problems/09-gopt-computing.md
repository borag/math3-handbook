---
title: Hesaplama
source: content/C7-combinatorial-optimization/01-graph-problems/09-gopt-computing.md
source_hash: "00231b1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eksiksiz arama

Eksiksiz arama yavaştır, ama yine de yararlıdır. Hiçbir teori gerektirmez, bu yüzden her hızlı algoritma için bir hakemdir: ikisini de binlerce küçük örnek üzerinde çalıştırın ve karşılaştırın. `examples/C7/bruteforce` paketi bunu bütün bölüm için yapar.

::: algorithm alg:gopt-brute-force (Eksiksiz arama)
Girdi: bir örneğin olurlu kümelerini, her birini en az bir kez olmak üzere listeleyen bir yordam ve $c$ maliyetleri.

1. $B$ “henüz hiçbir şey” olsun
2. listedeki her olurlu $F$ kümesi için: $c(F)$'yi hesaplayın; $B$ “henüz hiçbir şey” ise ya da $c(F) < c(B)$ ise $B = F$ olsun
3. $B$'yi döndürün
:::

Liste sonludur, dolayısıyla arama durur. Döngünün her geçişinden sonra $B$, listenin o ana kadar verdiği kümeler arasında en ucuz bir kümedir. Demek ki sonunda $B$ optimal bir çözümdür ya da aile boşsa “henüz hiçbir şey”dir. Listede $N$ küme ve her birinde en çok $k$ eleman varken arama, listenin süresine ek olarak en çok $kN$ toplama ve $N$ maliyet karşılaştırması yapar. Go dilinde bir küme listesi bir yineleyicidir ve döngü beş satırdır.

```go file=examples/C7/bruteforce/search.go region=brute-force
for F := range family {
    if cost := Cost(c, F); !ok || cost < value {
        best, value, ok = append([]int(nil), F...), cost, true
    }
}
```

Beş soru yalnızca yineleyicide farklıdır. Rotalar ve ağlar, yolların $2^{12} = 4096$ alt kümesinin hepsinden geçer ve her birini test eder. Eşleştirmeler, turlar ve bölmeler doğrudan listelenir. Tabloda sekiz kasabanın sonuçları vardır.

| Soru | Olurlu kümeler | Optimal değer | Optimal kümeler |
| --- | --- | --- | --- |
| A'dan G'ye rota | 18 | 15 | 1 |
| ağ | 814 | 31 | 12 |
| çiftler | 105 | 18 | 2 |
| tur | 2520 | 38 | 3 |
| bölme | 128 | 48 | 1 |

Son sütun, “en iyi çözüm” sözü hakkında bir uyarıdır: program 12 ağdan birini bulur ve başka bir program bir başkasını bulabilir. Bir test değerleri karşılaştırmalı ve kümenin olurlu olduğunu kontrol etmelidir.

## Bunun üzerine değer yordamı

@alg:gopt-self-reduction algoritmasının programı, değer için bir yordam alır ve aileyi hiç görmez. Ona yordam olarak eksiksiz aramayı verir ve aramanın bulduğu kümeyi unuturuz. Çiftler için bu, 105 eşleştirme üzerinden 29 çalışma yapar ve sonuç $\{AH, BE, CF, DG\}$'dir. Testler onu, küçük bir kümenin alt kümelerinden oluşan 2000 rastgele aile üzerinde, negatif maliyetlerle, eşit değerlerle ve birbirini içeren kümelerle çalıştırır. Her çalışmada sonuç, değeri optimal olan bir olurlu kümedir. Bir test başka aileler hakkında hiçbir şey ispatlamaz, ama alışılmış hataları bulur.

## Süre nasıl büyür

Sıradaki tablo, $n$ kasaba için kaç tur ve kaç bölme olduğunu programdan sayar. Tur aramasının toplamalarını da sayar; bunlar her tur için $n$ tanedir. Son sütunda Held ve Karp'ın D12'deki algoritmasının (@alg:dyp-held-karp) toplamaları vardır. Bu algoritma en kısa turu, kasabaların alt kümeleri üzerinde bir tabloyla bulur.

| $n$ | Turlar | Toplamalar, bütün turlar | Bölmeler | Toplamalar, Held ve Karp |
| --- | --- | --- | --- | --- |
| 6 | 60 | 360 | 32 | 165 |
| 7 | 360 | 2520 | 64 | 486 |
| 8 | 2520 | 20 160 | 128 | 1351 |
| 9 | 20 160 | 181 440 | 256 | 3592 |
| 10 | 181 440 | 1 814 400 | 512 | 9225 |
| 11 | 1 814 400 | 19 958 400 | 1024 | 23 050 |

10 kasabadan 11 kasabaya geçince tur araması 11 katına çıkar ve sonraki kasaba onu 12 ile çarpar. Held ve Karp için çarpan 2.5'tir ve 2'ye yakınsar. Bölmelerin sayısı her kasabayla iki katına çıkar. Demek ki 40 kasaba birinci yöntemin erişimi dışındadır, ikincisi için de zordur, çünkü tablo $2^{39}$ alt küme için bellek gerektirir. Saniyeleri değil sayıları yazarız, çünkü saniyeler her bilgisayarda farklıdır. Çarpanlar farklı değildir: 1000 kat hızlı bir bilgisayarla, aynı sürede, turlar üzerinde eksiksiz arama iki ya da üç kasaba, Held ve Karp ise yaklaşık dokuz kasaba kazanır.

Bölüm 12 tur sorusunun daha büyük örneklerini çözer. Turları listelemez. @sec:gopt-ratio kısmındaki gibi gevşetmeler kullanır ve ailenin, alt sınırı zaten fazla yüksek olan büyük parçalarını bir seferde kesip atar.

::: check chk:gopt-computing
1. Yolların 4096 alt kümesi üzerinde eksiksiz arama en ucuz ağı bulur. 30 yol için kaç alt küme vardır?
2. İki program aynı maliyetler için farklı eşleştirmeler döndürüyor. İkisinden biri yanlış mıdır?
3. Tabloda 8 ile 9 satırları arasındaki çarpanı, turlar için ve Held ve Karp için hesaplayın.
:::

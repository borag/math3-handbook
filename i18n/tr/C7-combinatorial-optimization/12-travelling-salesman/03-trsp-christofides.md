---
title: Christofides ve Serdyukov algoritması
source: content/C7-combinatorial-optimization/12-travelling-salesman/03-trsp-christofides.md
source_hash: "69092040"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yalnızca bozuk olanı onarın

Ağacı neden iki kat aldık? Bir Euler devresi her köşenin derecesinin çift sayı olmasını gerektirir. Ama haritanın ağacına bakın. A'dan H'ye dereceler 1, 4, 2, 2, 2, 1, 1, 1'dir. B, C, D ve E kasabaları zaten düzgündür. Yalnızca A, F, G ve H'nin derecesi tek sayıdır. Yedi yolun hepsini iki kat almak 31 km'ye mal olur. Oysa yalnızca bu dört kasabanın her birine bir ayrıt daha vermemiz gerekir.

Hangi ayrıtlar en ucuzdur? Okumaya devam etmeden önce bunu Kısım 12.1'in tablosuyla deneyin. Dört kasaba üç biçimde eşleştirilebilir:
$$ AF + GH = 11 + 12 = 23, \qquad AG + FH = 15 + 14 = 29, \qquad AH + FG = 5 + 6 = 11 . $$
Demek ki AH ve FG'yi ekleriz. Ağacın ve iki çiftin uzunluğu $31 + 11 = 42$'dir ve artık her derece çift sayıdır. A'dan bir Euler devresi A, B, E, D, G, F, C, B, H, A'dır. Kestirmeler B'nin ikinci ziyaretini atlar ve tur A, B, E, D, G, F, C, H olur.

::: algorithm alg:trsp-christofides (Christofides ve Serdyukov) {lean="none: the statement is about an algorithm; checked by the Go tests"}
Girdi: $n \ge 3$ köşeli bir $V$ kümesi ve üçgen eşitsizliğini sağlayan $c \ge 0$ maliyetleri.

1. Bir en ucuz $T$ kapsayan ağacı bulun.
2. $S$, $T$'de derecesi tek sayı olan köşelerin kümesi olsun. $S$ üzerindeki tam çizgenin bir en ucuz $M$ [[perfect-matching|mükemmel eşlemesini]] bulun.
3. $T$'nin ve $M$'nin ayrıtlarını bir araya koyun. İkisinde de olan bir ayrıt iki kez sayılır. Bu çoklu çizgenin bir $W$ Euler devresini bulun.
4. Köşeleri $W$'deki ilk ziyaretlerinin sırasıyla döndürün.
:::

Bu algoritmaya **Christofides-Serdyukov algoritması** (Christofides-Serdyukov algorithm) denir. Derecesi tek sayı olan köşelerin sayısı her çizgede çift sayıdır, çünkü bütün derecelerin toplamı ayrıt sayısının iki katıdır. Demek ki $S$ üzerinde bir mükemmel eşleme vardır. $S$ boş da değildir, çünkü ayrıtı olan bir ağacın yaprakları vardır. @fig:trsp-christofides dört adımı gösterir.

::: figure fig:trsp-christofides {fig=c7-trsp-christofides width=0.98}
Sekiz kasaba üzerinde algoritma. (a) En ucuz kapsayan ağaç. Kareler, derecesi tek sayı olan dört kasabadır. (b) Bu kasabalar üzerinde en ucuz mükemmel eşleme, AH ve FG, kesikli çizgilerle. (c) 42 km'lik Euler devresi. Sayılar sırasını verir. (d) Tur. C'den H'ye kestirme, B kasabasını atlar.
:::

## Bir turun yarısı

Çözümlemedeki tek yeni şey eşlemenin maliyetidir. En çok bir en iyi turun yarısıdır. Nedenini görüyor musunuz? Bir en iyi tur alın ve @fig:trsp-matching-half içindeki gibi yalnızca $S$'nin kasabalarına bakın.

::: theorem thm:trsp-christofides (Christofides 1976, Serdyukov 1978) {lean="none: Mathlib has no minimum spanning trees or matchings with costs; checked by the Go tests"}
@alg:trsp-christofides, maliyeti en çok şu olan bir tur döndürür:
$$ \Bigl( \frac32 - \frac1n \Bigr) \operatorname{opt} . $$
Demek ki metrik gezgin satıcı problemi için oranı $\frac32$'dir. $O(n^4)$ adım gerektirir.
:::

::: proof
*Cevap bir turdur.* 3 numaralı adımın çoklu çizgesi bağlantılıdır, çünkü $T$'yi içerir. $S$'nin bir köşesinin $T$'deki derecesi tek sayıdır ve köşe $M$'den bir ayrıt alır. Öbür köşelerin $T$'deki derecesi çift sayıdır ve hiç ayrıt almazlar. Demek ki bütün dereceler çift sayıdır ve @thm:euler-trail gereğince bir $W$ Euler devresi vardır. Bütün köşeleri ziyaret eder. @lem:trsp-shortcut gereğince ilk ziyaretler, maliyeti en çok $c(W) = c(T) + c(M)$ olan bir tur oluşturur.

*Ağaç.* En pahalı ayrıtı çıkarılmış bir en iyi tur bir kapsayan ağaçtır, dolayısıyla $c(T) \le (1 - \frac1n) \operatorname{opt}$'tur.

*Eşleme.* $C$ bir en iyi tur olsun. $S$'nin köşelerini $C$ üzerindeki sıralarıyla listeleyin: $s_1, s_2, \dots, s_{2q}$. @lem:trsp-shortcut gereğince bu liste boyunca kapalı yürüyüş en çok $c(C) = \operatorname{opt}$'a mal olur. Adımları, dönüşümlü olarak iki kümeye ayrılır:
$$ M_1 = \{s_1 s_2, \ s_3 s_4, \ \dots, \ s_{2q-1} s_{2q}\}, \qquad M_2 = \{s_2 s_3, \ s_4 s_5, \ \dots, \ s_{2q} s_1\} . $$
İkisi de $S$ üzerinde mükemmel eşlemedir. $q = 1$ için ikisi aynı ayrıttır ve yürüyüş onu iki kez kullanır. $c(M_1) + c(M_2) \le \operatorname{opt}$'tur, dolayısıyla ikisinden biri en çok $\frac12 \operatorname{opt}$'a mal olur. $M$ bir en ucuz eşlemedir, dolayısıyla $c(M) \le \frac12 \operatorname{opt}$'tur. Toplam en çok $(1 - \frac1n + \frac12) \operatorname{opt}$'tur.

*Süre.* Ağaç $O(n^2)$ adım gerektirir. Eşleme @thm:wmat-edmonds-weighted gereğince $O(n^4)$ adım gerektirir, çünkü $S$ üzerindeki tam çizgenin en çok $n^2/2$ ayrıtı vardır. Çoklu çizgenin en çok $n - 1 + n/2$ ayrıtı vardır ve kalanı bu sayıya göre doğrusaldır.
:::

::: figure fig:trsp-matching-half {fig=c7-trsp-matching-half width=0.9}
Çember olarak çizilmiş 38 km'lik bir en iyi tur ve kareler olarak $S$'nin A, F, G, H dört kasabası. A, F, G, H kapalı yürüyüşü kestirmeler kullanır ve $11 + 6 + 12 + 5 = 34$ km'dir. Adımları iki mükemmel eşlemeye ayrılır: 23 km'lik AF, GH düz çizgileri ve 11 km'lik FG, HA kesikli çizgileri.
:::

Haritada ağaç için sınır $31 \le \frac78 \cdot 38 = 33.25$, eşleme için sınır $11 \le 19$'dur. Tur 42 km'dir ve teorem en çok $\frac{11}{8} \cdot 38 = 52.25$ vaat eder.

## Üçgen eşitsizliği nerede kullanılır

İspat eşitsizliği iki yerde kullanır ve her biri @lem:trsp-shortcut lemmasının bir kullanımıdır. Birinci yer, Euler devresinin bir tura dönüştüğü, algoritmanın sonudur. İkinci yer, en iyi turun $S$ üzerinde bir kapalı yürüyüşe dönüştüğü, eşleme hakkındaki ispattır. Algoritmanın kendisi bu ikinci yürüyüşü hiçbir zaman görmez.

Maliyetler eksik yolları olan bir çizgeden geliyorsa $M$'nin ne yaptığını söylemenin ikinci bir yolu vardır. AH ve FG çiftleri en kısa yolların yerini tutar ve bu yolların ayrıtları $S$ kümesi için bir en ucuz $T$-birleşimi oluşturur (@thm:wmat-t-join). Buna Kısım 12.5'te geri döneceğiz. Orada bir eşleme bir doğrusal programla karşılaştırılır ve bunu $T$-birleşimleri mümkün kılar.

::: pitfall pit:trsp-matching-all (Eşleme bütün kasabalar için değildir)
Sekiz kasabanın hepsi üzerinde bir en ucuz mükemmel eşlemenin yolları AH, BE, CF ve DG'dir, toplam 18 km. Bu işe yaramaz. Ağaçla birlikte 2, 5, 3, 3, 3, 2, 2, 2 derecelerini verir ve hiçbir Euler devresi yoktur. Yalnızca derecesi tek sayı olan kasabalar bir ayrıt alır ve bunların sayısı $n$ tek sayı olduğunda da çift sayıdır.
:::

## Program

`examples/C7/tour` paketi adımları bir araya getirir. Ağaç Bölüm 3'ten, eşleme Kısım 5.9'dan gelir.

```go file=examples/C7/tour/christofides.go region=christofides
n := len(d)
s := Steps{Tree: tree}
s.Odd = Odd(n, s.Tree)
s.Match = CheapestMatching(d, s.Odd)
s.Walk = Euler(n, slices.Concat(s.Tree, s.Match), 0)
s.Tour = Shortcut(s.Walk)
return s
```

`Euler` fonksiyonu, Hierholzer algoritmasındaki gibi (@alg:hierholzer), bütün ayrıtlar kullanılana kadar kapalı yürüyüşleri birleştirir. Hangi Euler devresini bulduğunu ayrıtların sırası belirler ve farklı devreler farklı turlar verebilir. Haritada programın devresi 42 km'lik ABEDGFCH'yi, A, B, C, F, G, D, E, B, H, A devresi ise 38 km'lik ABCFGDEH'yi verir. Daha çok devre denenebilir ve en iyi tur saklanabilir. Teorem bunların her biri için geçerlidir.

Turu iyileştirmek kolaydır. A, B, E, D, G, F, C, H turunu alın ve E, D, G, F, C parçasını ters çevirin. O zaman BE ve CH'nin yerine BC ve EH geçer ve uzunluk $4 + 9 - 5 - 4 = 4$ km azalır. Sonuç olan ABCFGDEH 38 km'dir. Düzlemde böyle bir değişiklik iki çizginin bir kesişmesini ortadan kaldırır (@exr:trsp-crossing). Ama teorem bu adımdan daha iyi bir sayı elde etmez.

::: check chk:trsp-christofides
1. Bir en ucuz kapsayan ağaç $n \ge 3$ köşeli bir yoldur. Algoritma ne döndürür?
2. Bir en ucuz kapsayan ağaç $n - 1$ yapraklı bir yıldızdır ve $n$ çift sayıdır. $M$'nin kaç ayrıtı vardır?
3. Bazı maliyetler üçgen eşitsizliğini bozarsa ispat nerede başarısız olur?
4. Algoritma, 100 kasabalı bir harita için 150 km'lik bir tur döndürüyor. Bir en iyi turun olanaklı en küçük uzunluğu nedir?
:::

---
title: Çözümler
source: content/D1-discrete-mathematics/13-colorings-planar/solutions.md
source_hash: "81bbd4b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:col-colorings
1. $\chi(C_6) = 2$. Döngü boyunca $1, 2, 1, 2, 1, 2$ renkleri bir 2-boyama verir ve döngünün bir ayrıtı vardır, bu yüzden tek bir renk yetmez.
2. $\omega(K_{3,4}) = 2$, çünkü çizgenin ayrıtları var ama üçgeni yok. $\alpha(K_{3,4}) = 4$: bir parçanın her köşesi öbür parçanın her köşesine bağlıdır, bu yüzden bir bağımsız küme tek bir parçanın içinde kalır ve büyük parçanın 4 köşesi vardır.
3. $\chi(G) \ge 10/3$ verir, yani $\chi(G) \ge 4$.
:::

::: answer chk:col-greedy
1. $1, 4, 2, 3$ sırasında 1 ve 4 köşeleri 1 rengini alır, 2 köşesi 2 rengini alır, 3 köşesi 2 ve 1 renklerini görür ve 3 rengini alır. Yani açgözlü boyama 3 renk kullanır. $1, 2, 3, 4$ sırası $1, 2, 1, 2$ renklerini verir.
2. $\chi \le 3 + 1 = 4$ verir.
3. Terimler $\min(7, 1) = 1$, $\min(7, 2) = 2$ ve $i \ge 3$ için $\min(3, i) = 3$'tür. Sınır 3'tür.
:::

::: answer chk:col-bipartite
1. 100 çift olduğu için $C_{100}$ 2-boyanabilir. $C_{101}$ ise uzunluğu tek sayı olan bir döngü olduğu için 2-boyanabilir değildir.
2. İki köşegeniyle birlikte bir kare $K_4$'tür, bu yüzden kromatik sayısı 4'tür.
3. Merkezin uzaklığı 0'dır ve 1 rengini alır, dış döngünün beş köşesinin hepsinin uzaklığı 1'dir ve bu köşeler 2 rengini alır. Dış döngünün her ayrıtı 2 renkli iki köşeyi birleştirir ve merkezle birlikte bir üçgen kapatır.
:::

::: answer chk:col-brooks
1. Çizge bağlantılıdır, tam değildir ve bir döngü değildir, bu yüzden $\chi \le \Delta = 4$ olur.
2. $C_5$'in her köşesinin derecesi $2 = \Delta$'dır, bu yüzden daha küçük dereceli bir $r$ köşesi yoktur. Gerçekten de $\chi(C_5) = 3 > \Delta$.
3. $K_4$ tam çizgesi.
:::

::: answer chk:col-plane
1. $f = 2 - 10 + 15 = 7$.
2. Uzunluklar toplamı $16 = 2e$ eder, yani $e = 8$.
3. Hayır. 5 köşeli ve 4 ayrıtlı bağlantılı bir çizge bir ağaçtır ve @thm:euler-formula $f = 2 - 5 + 4 = 1$ verir.
:::

::: answer chk:col-nonplanar
1. $K_6$ bağlantılıdır ve $v = 6$, $e = 15$'tir, ama $3v - 6 = 12 < 15$ olur.
2. En çok $2 \cdot 10 - 4 = 16$ ayrıt.
3. Evet. Bir parçanın dört köşesini yatay bir doğru üzerine koyun, öbür parçanın bir köşesini onun üstüne, bir köşesini altına koyun ve bu ikisinin her birini dört köşeye doğru parçalarıyla bağlayın.
:::

::: answer chk:col-five-colors
1. Komşular 1, 2, 3 ve 4 renklerini kullanır, bu yüzden $v$ 5 rengini alır.
2. $v_1$ ve $v_3$ köşeleri $v$ çevresinde yan yana değildir. Bu yüzden $v$, $v_1$ ve $v_3$ üzerinden geçen bir döngünün bir yanında $v_2$, öbür yanında $v_4$ ve $v_5$ bulunur.
3. Derecesi 5 olan bir köşenin beş farklı renkli beş komşusu olabilir ve o zaman beş rengin hiçbiri boş kalmaz. İspat, her zaman bir rengin artması için altı renge ihtiyaç duyar.
:::

::: answer chk:col-edge
1. $\chi'(K_6) = 5$. $m = 5$ ve $\infty = 5$ ile 0 numaralı tur $\{0, 5\}$ ikilisinden ve $i + j \equiv 0 \pmod 5$ olan ikililerden oluşur: $\{1, 4\}$ ve $\{2, 3\}$.
2. @prop:col-round-robin ile $\chi'(C_7) = 3$ ve $\chi'(K_7) = 7$.
3. @eq:col-index-lower ile kromatik indeksi en az 5'tir. @thm:col-vizing ile $\Delta$ ya da $\Delta + 1$'dir ve burada $\Delta \ge 5$.
:::

## Alıştırmalar

::: solution exr:col-small-graphs
1. $\chi(K_{2,3}) = 2$: bir parçayı 1, öbürünü 2 ile boyayın. Çizgenin bir ayrıtı vardır.
2. $\chi(W_6) = 3$: dış döngüyü $1, 2, 1, 2, 1, 2$ ile, merkezi 3 ile boyayın. Merkez ve dış döngünün bir ayrıtı bir üçgen oluşturur.
3. $\chi = 3$. Dış köşeler $0, \dots, 4$ için $1, 2, 1, 2, 3$ renkleri ve iç köşeler $5, \dots, 9$ için $2, 1, 3, 3, 2$ renkleri bir 3-boyama verir: beş dış ayrıtı, beş iç ayrıtı ve beş kolu kontrol edin. Dış döngü bir 5-döngüsüdür, bu yüzden iki renk yetmez.
4. $C_5$'in tümleyeninde her $i$ köşesi 5 modülünde $i + 2$ ve $i + 3$ köşelerine bağlıdır. Yani tümleyen $0, 2, 4, 1, 3$ döngüsüdür, bir $C_5$'tir ve kromatik sayısı 3'tür.
:::

::: solution exr:col-greedy-run
1. $1, \dots, 6$ sırasında renkler $1, 2, 3, 1, 2, 3$'tür: üç renk. $5, 6, 4, 1, 2, 3$ sırasında 5 köşesi 1 alır, sonra 6 köşesi 2, 4 köşesi 3, 1 köşesi 1 ve 2 köşesi 2 alır. 3 köşesi 1, 2 ve 4 köşelerinde 1, 2 ve 3 renklerini görür, bu yüzden 4 alır: dört renk.
2. $\chi(G) = 3$. $1, 2, 3$ üçgeni üç renk ister ve ilk sıra bir 3-boyama verir.
3. Dereceler $2, 2, 3, 3, 2, 2$'dir, bu yüzden sıra $3, 4, 1, 2, 5, 6$'dır. @eq:col-welsh-powell içindeki terimler $1, 2, 3, 3, 3, 3$'tür ve sınır 3'tür.
:::

::: solution exr:col-euler-check
1. Yüzlerin uzunlukları toplamı $3f = 2e$ eder ve $v = 8$ ile $v - e + f = 2$ olur. Yani $8 - e + \frac{2e}{3} = 2$, buradan $e = 18$ ve $f = 12$ bulunur.
2. $v = 2 + e - f = 2 + 12 - 5 = 9$.
3. Bir cevap: $1, 2, 3, 4$ karesi ve $13$ köşegeni, bir de dışarıda 1 ve 2'ye bağlı bir 5 köşesi. Yüzler $1, 2, 3$, $1, 3, 4$ ve $1, 2, 5$ üçgenleri ile sınırı $1, 5, 2, 3, 4$ olan dış yüzdür. Uzunluklar $3 + 3 + 3 + 5 = 14 = 2 \cdot 7$ eder ve $5 - 7 + 4 = 2$.
:::

::: solution exr:col-edge-small
1. Yolda $\Delta = 2$'dir ve beş ayrıtına sırayla verilen $1, 2, 1, 2, 1$ renkleri bir ayrıt boyaması verir. Yani $\chi' = 2$.
2. $\chi'(K_4) = 3$: $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$ mükemmel eşlemeleri renk sınıflarıdır. @prop:col-round-robin ile $\chi'(K_5) = 5$.
3. $\chi'(K_{2,3}) = 3$. Küçük parçanın $a, b$ köşelerinin derecesi 3'tür, bu yüzden $\chi' \ge 3$. Öbür parça $\{0, 1, 2\}$ ile $aj$ ayrıtına $j + 1$ rengini, $bj$ ayrıtına $(j + 1 \bmod 3) + 1$ rengini verin.
4. Merkezin derecesi 4'tür, bu yüzden $\chi'(W_4) \ge 4$. Dış döngünün köşelerine sırayla $r_1, \dots, r_4$ deyin. $r_i$ köşesine giden kola $i$ rengini, $r_1 r_2$, $r_2 r_3$, $r_3 r_4$, $r_4 r_1$ dış döngü ayrıtlarına $3, 4, 1, 2$ renklerini verin. Bu bir ayrıt boyamasıdır, yani $\chi'(W_4) = 4$.
:::

::: solution exr:col-euler-components
1. $e$ üzerinden tümevarım kullanırız. $e = 0$ ise çizge $v$ noktadır, $k = v$ ve $f = 1$ olur, ve $v - 0 + 1 = 1 + k$. $e \ge 1$ olsun. $G$'nin bir döngüsü varsa, @thm:euler-formula ispatındaki gibi bir döngünün bir ayrıtını silin: $e$ ve $f$ 1 azalır, $k$ aynı kalır, çünkü uçlar hâlâ bağlıdır. $G$'nin döngüsü yoksa, bir bileşen ayrıtı olan bir ağaçtır ve bir $x$ yaprağı vardır. $x$'teki ayrıtı silin ama $x$'i köşe olarak tutun. Teoremin ispatındaki akıl yürütmeyle yüzler değişmez ve $x$ kendi başına bir bileşen olur. Yani $e$ 1 azalır ve $k$ 1 artar, ve $v - (e - 1) + f = 1 + (k + 1)$ ifadesi $v - e + f = 1 + k$ verir. Bağlantılı durumdan fark şudur: yaprak ayrıtını silmek artık bir bileşen ekler, daha önce ise yaprağın kendisini siliyorduk.
2. Bileşenler $H_1, \dots, H_k$ olsun, $v_i$ köşeli ve $e_i$ ayrıtlı. Her biri düzlemseldir. $v_i \ge 3$ ise @prop:planar-edge-bound ile $e_i \le 3v_i - 6 \le 3v_i$. $v_i \le 2$ ise $e_i \le 1$ ve yine $e_i \le 3v_i$. Bir $H_i$ için $v_i \ge 3$ ise toplayın: $e \le (3v_i - 6) + \sum_{j \ne i} 3v_j = 3v - 6$. Bütün bileşenlerin en çok 2 köşesi varsa $e \le v/2$ olur ve $v \ge 3$ için $v/2 \le 3v - 6$.
:::

::: solution exr:col-petersen-nonplanar
1. $G$'yi çizin ve $f$ yüzü olsun. $G$ bağlantılı olduğu ve bir döngüsü bulunduğu için her yüzün sınırı bir döngü içerir, bu yüzden her yüzün uzunluğu en az $g$'dir. Uzunluklar toplamı $2e$ eder, yani $gf \le 2e$. @thm:euler-formula içindeki $f = 2 - v + e$ ile $g(2 - v + e) \le 2e$ buluruz, yani $(g - 2)e \le g(v - 2)$, bu da istenen sonuçtur.
2. $g = 3$ için sınır $3(v - 2) = 3v - 6$'dır. $g = 4$ için $2(v - 2) = 2v - 4$'tür ve bir döngüsü olan, üçgensiz bir çizgenin çevresi en az 4'tür.
3. Petersen çizgesi düzlemsel olsaydı madde 1 $15 \le \frac{5}{3} \cdot 8 = \frac{40}{3} < 14$ verirdi. Bu yanlıştır, bu yüzden düzlemsel değildir.
:::

::: solution exr:col-random-orders
Her biri tohumlu bir üreteçten gelen 10 000 rastgele sırayla yapılan bir çalıştırma aşağıdaki sayıları verdi; sizin sayılarınız biraz farklı olacaktır.

1. $a_1, \dots, a_m, b_1, \dots, b_m$ biçiminde numaralanmış köşelere sahip taç çizgesi için, bütün dereceler eşit olduğundan Welsh-Powell sırası bu numaralamadır ve hemen 2 renk verir. Rastgele bir sıra $m = 4, 8, 16$ için denemelerin yaklaşık $\%75$, $\%87$ ve $\%94$'ünde 2 renk verdi. Yani 100 rastgele sıra 2 rengi bulur.
2. Rastgele bir sıra Petersen çizgesinde denemelerin yaklaşık $\%87$'sinde 3 renk, Grötzsch çizgesinde yaklaşık $\%98$'inde 4 renk verdi.
3. 50 köşeli üç rastgele çizge denedik. Orada $\Delta + 1$ değerleri 32, 32 ve 30'du ve @eq:col-welsh-powell sınırı her seferinde 25'ti. Welsh-Powell sırası 12, 12 ve 11 renk kullandı, 100 rastgele sıranın en iyisi 11 kullandı. Derecelerden gelen sınırlar, açgözlü boyamanın bulduğunun çok üzerindedir.
:::

::: solution exr:col-lean-cycle
1. Teoremi `n = 7` ile uygulayın; `2 ≤ 7` ve `Odd 7` yan koşulları hesaplamayla karara bağlanır:

```lean
example : (SimpleGraph.cycleGraph 7).chromaticNumber = 3 := by
  apply SimpleGraph.chromaticNumber_cycleGraph_of_odd <;> decide
```

2. `Fin 5` üzerindeki tam çizge, `Fin 5`'in 5 elemanı olduğu için `SimpleGraph.colorable_of_fintype` ile 5-boyanabilirdir ve bir alt çizge boyamayı miras alır:

```lean
example (G : SimpleGraph (Fin 5)) (h : G ≤ SimpleGraph.completeGraph (Fin 5)) :
    G.Colorable 5 := by
  simpa using (SimpleGraph.colorable_of_fintype (SimpleGraph.completeGraph (Fin 5))).mono_left h
```

3. Açıklama, $G$'nin bir boyamasının her $H$ alt çizgesine kısıtlandığında bir boyama verdiğini, yani $\chi(H) \le \chi(G)$ olduğunu söyler. Madde 2, $G = K_5$ ve $\chi(K_5) \le 5$ için bu olgudur.
:::

::: hint exr:col-lean-bipartite
Madde 2 için `0 → 1 → 2 → 0` yürüyüşünü `SimpleGraph.Walk.cons` ve `SimpleGraph.Walk.nil` ile kurun, her komşuluğu `decide` ile ispatlayın ve uzunluğu 3'ün tek sayı olduğunu `⟨1, rfl⟩` ile ispatlayın. Madde 3 için uzunluk üzerinden güçlü tümevarım kullanın: kapalı bir yürüyüş uçları dışında bir köşeyi tekrarlıyorsa iki daha kısa kapalı yürüyüşe ayrılır ve bunlardan birinin uzunluğu tek sayıdır.
:::

::: hint exr:col-degeneracy
Madde 1 için $u_n$, $G$'de en küçük dereceli bir köşe olsun, $u_{n-1}$, $G - u_n$'de böyle bir köşe olsun ve böyle devam edin. Köşeleri $u_1, \dots, u_n$ sırasıyla açgözlü boyayın: $u_i$ boyanırken boyanmış komşuları $u_1, \dots, u_{i-1}$ arasındadır ve bunlar ile $u_i$ üzerindeki çizgede derecesi en çok $d$'dir. Madde 2 için düzlemsel bir çizgenin her alt çizgesi düzlemseldir, bu yüzden @cor:col-degree-five ona uygulanır.
:::

::: hint exr:col-five-color
Madde 3 için $C$'nin $v$ dışındaki köşeleri 1 ve 3 renklidir, $v_2$ ve $v_4$ ise 2 ve 4 renklidir. Madde 5 için tümevarımın her adımı derecesi en çok 5 olan bir köşe bulur ve bir zincir için en çok bir arama yapar; arama $n + m$'nin sabit bir katı kadar sürer.
:::

::: hint exr:col-platonic
Madde 3 için $p, q \ge 3$ iken $\frac1p + \frac1q > \frac12$ eşitsizliği $\min(p, q) = 3$ ve $\max(p, q) \le 5$ olmasını zorunlu kılar. Madde 4 için futbol topunun $a$ beşgeni ve $b$ altıgeni olsun. O zaman $f = a + b$, $2e = 5a + 6b$ ve $3v = 2e$ olur; bunları Euler formülüne koyun.
:::

::: hint exr:col-konig-edge
Madde 1 için bir taraftaki köşelerden oluşan bir $S$ kümesi komşularına $d\lvert S \rvert$ ayrıt gönderir ve her komşu bunlardan en çok $d$ tanesini alır, bu yüzden $S$'nin en az $\lvert S \rvert$ komşusu vardır. İki tarafın da $e/d$ köşesi olduğu için büyüklükleri eşittir. Madde 2 için bir mükemmel eşlemeyi silmek $(d - 1)$-düzenli bir iki parçalı çizge bırakır.
:::

::: hint exr:col-mycielski
Madde 2 için bir üçgen $z$ ile bir $x_j$ köşesini birlikte içeremez, çünkü $z$'nin yalnızca $y_i$ komşuları vardır ve hiçbir iki $y_i$ bağlı değildir. Bir $y_i x_j x_k$ üçgeni $G$'de $x_i x_j x_k$ üçgenini verirdi. Madde 4 için $y_i$, $G$'de $x_i$'nin bütün $x_j$ komşularına bağlıdır, bu yüzden rengi onlardan farklıdır. Ayrıca $y_i$ köşesi $z$'ye bağlı olduğundan hiçbir $y_i$ $k$ rengini almaz.
:::

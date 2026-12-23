---
title: Çözümler
source: content/D1-discrete-mathematics/08-partitions-stirling/solutions.md
source_hash: "1b895774"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ptn-set-partitions
1. $S(8, 3) = 3 \, S(7, 3) + S(7, 2) = 3 \cdot 301 + 63 = 966$.
2. @fig:ptn-stirling-triangle içindeki 4. satır $1, 7, 6, 1$ olduğu için $x^4 = x^{\underline{1}} + 7 x^{\underline{2}} + 6 x^{\underline{3}} + x^{\underline{4}}$ olur.
3. İki grup, 5 kişinin iki bloğa bölüntüsünü oluşturur, bu yüzden $S(5, 2) = 15$ yol vardır.
:::

::: answer chk:ptn-bell
1. Satır 7, satır 6'nın son elemanı olan 877 ile başlar ve sonraki her eleman, solundaki elemana o elemanın üstündeki elemanı ekler. Satır $877, 1080, 1335, 1657, 2066, 2589, 3263, 4140$ olur. Yani $B_7 = 877$ ve $B_8 = 4140$.
2. Denklik bağıntıları bölüntülere karşılık gelir, bu yüzden $B_5 = 52$ tane vardır.
3. 1 ile 4'ü tek bir elemanda birleştirin. $[4]$'ün 1 ve 4'ün aynı blokta olduğu bölüntüleri, 3 elemanlı bir kümenin bölüntülerine karşılık gelir, bu yüzden $B_3 = 5$ tane vardır.
:::

::: answer chk:ptn-cycles
1. 1'den 3'e, sonra 2'ye gideriz ve 1'e geri döneriz. 4 ile 5 yer değiştirir. Yani permütasyon $(1\,3\,2)(4\,5)$ olur.
2. $c(5, 2) = 4 \, c(4, 2) + c(4, 1) = 4 \cdot 11 + 6 = 50$.
3. $x^{\overline{4}} = x (x + 1)(x + 2)(x + 3) = x^4 + 6x^3 + 11x^2 + 6x$. $x, x^2, x^3, x^4$ katsayıları olan $6, 11, 6, 1$, @prop:ptn-rising-expansion önermesinin söylediği gibi tablonun 4. satırıdır.
:::

::: answer chk:ptn-parts
1. $4 + 2 + 1$ bölüntüsünün diyagramındaki sütunlar $3, 2, 1, 1$ hücre içerir, bu yüzden eşleniği $3 + 2 + 1 + 1$ olur.
2. $p_3(11) = p_2(10) + p_3(8) = 5 + 5 = 10$.
3. Eşlenik alma yoluyla bunlar, 6'nın 2 parçalı bölüntüleri kadardır, yani $p_2(6) = 3$ tanedir. Bunlar $2 + 2 + 2$, $2 + 2 + 1 + 1$ ve $2 + 1 + 1 + 1 + 1$'dir.
:::

::: answer chk:ptn-table
1. En çok iki kutuyla $S(5, 1) + S(5, 2) = 1 + 15 = 16$ yerleştirme elde ederiz. Bu, $2^5 / 2$'dir. Burada iki kutuya hiçbir zaman aynı kitap kümesi düşmez, bu yüzden her yerleştirme, kitaplardan etiketli iki kutuya giden $2^5$ fonksiyonun tam olarak 2'sinden gelir.
2. $p_3(7) = 4$ tane vardır: $5 + 1 + 1$, $4 + 2 + 1$, $3 + 3 + 1$ ve $3 + 2 + 2$.
3. 4'ün her bölüntüsünün en çok 4 parçası vardır, bu yüzden $p(4) = 5$ yerleştirme vardır.
:::

## Alıştırmalar

::: solution exr:ptn-small-stirling
1. İki bloklu: $1 \mid 234$, $134 \mid 2$, $124 \mid 3$, $123 \mid 4$, $12 \mid 34$, $13 \mid 24$ ve $14 \mid 23$. Üç bloklu: $12 \mid 3 \mid 4$, $13 \mid 2 \mid 4$, $14 \mid 2 \mid 3$, $1 \mid 23 \mid 4$, $1 \mid 24 \mid 3$ ve $1 \mid 2 \mid 34$. Üç bloklu her bölüntünün iki elemanlı tek bir bloğu vardır ve onu $\binom{4}{2} = 6$ yolla seçeriz.
2. 7\. satır $1, 63, 301, 350, 140, 21, 1$ olduğuna göre @eq:ptn-second-rule şunları verir: $S(8, 2) = 2 \cdot 63 + 1 = 127$, $S(8, 3) = 3 \cdot 301 + 63 = 966$, $S(8, 4) = 4 \cdot 350 + 301 = 1701$, $S(8, 5) = 5 \cdot 140 + 350 = 1050$, $S(8, 6) = 6 \cdot 21 + 140 = 266$, $S(8, 7) = 7 + 21 = 28$ ve $S(8, 1) = S(8, 8) = 1$. Toplam $1 + 127 + 966 + 1701 + 1050 + 266 + 28 + 1 = 4140$'tır.
:::

::: solution exr:ptn-small-bell
1. Bu, @chk:ptn-bell içindeki madde 1'dir: satır $877$, $1080$, $1335$, $1657$, $2066$, $2589$, $3263$, $4140$ olur ve $B_7 = 877$, $B_8 = 4140$'tır.
2. $B_6 = \sum_{i=0}^{5} \binom{5}{i} B_i = 1 \cdot 1 + 5 \cdot 1 + 10 \cdot 2 + 10 \cdot 5 + 5 \cdot 15 + 1 \cdot 52 = 203$.
3. Bir kafiye düzeni, beş dizenin bir bölüntüsüdür, bu yüzden $B_5 = 52$ tane vardır. Tam olarak iki kafiyeli olanlar $S(5, 2) = 15$ tanedir.
:::

::: solution exr:ptn-cycle-notation
1. $2\,3\,1\,5\,4 = (1\,2\,3)(4\,5)$ ve $6\,5\,4\,3\,2\,1 = (1\,6)(2\,5)(3\,4)$.
2. Permütasyon 1'i 5'e, 2'yi 1'e, 3'ü 6'ya, 4'ü 4'e, 5'i 2'ye ve 6'yı 3'e götürür, bu yüzden kelime $5\,1\,6\,4\,2\,3$ olur.
3. Ters, her devri geriye doğru izler: $\sigma^{-1} = (1\,3\,4)(2\,7)(5\,8)(6)$, bu da $3\,7\,4\,1\,8\,6\,2\,5$ kelimesidir. Kare, her devir boyunca iki adım ilerler. Uzunluğu 2 olan bir devirde bu birim fonksiyondur, bu yüzden $\sigma^2 = (1\,3\,4)$ olur ve bu $3\,2\,4\,1\,5\,6\,7\,8$ kelimesidir.
:::

::: solution exr:ptn-conjugates
1. $6 + 4 + 1$ bölüntüsünün sütunları $3, 2, 2, 2, 1, 1$ hücre içerir, bu yüzden eşleniği $3 + 2 + 2 + 2 + 1 + 1$ olur. $3 + 3 + 3$ diyagramı bir karedir, $5 + 1 + 1 + 1 + 1$ diyagramı ise kolları eşit uzunlukta bir kancadır. İkisi de kendine eşleniktir.
2. 6 için tek örnek $3 + 2 + 1$'dir. 9 için iki tane vardır: $5 + 1 + 1 + 1 + 1$ ve $3 + 3 + 3$. Onları bulmak için, simetrik bir diyagramın ilk satırının ve ilk sütununun aynı $a$ uzunluğunda olduğuna ve $2a - 1$ hücre içerdiğine dikkat edin. Sonra her $a$ değerini deneyin.
:::

::: solution exr:ptn-falling-powers
1. @fig:ptn-stirling-triangle içindeki 4. satıra göre $x^4 = x^{\underline{1}} + 7 x^{\underline{2}} + 6 x^{\underline{3}} + x^{\underline{4}}$.
2. @thm:hockey-stick gereğince $\sum_{j=0}^{m-1} \binom{j}{k} = \binom{m}{k+1}$. $k!$ ile çarpın: $\sum_{j=0}^{m-1} j^{\underline{k}} = \frac{m^{\underline{k+1}}}{k + 1}$. Böylece
$$ \sum_{j=0}^{m-1} j^4 = \frac{m^{\underline{2}}}{2} + \frac{7 m^{\underline{3}}}{3} + \frac{6 m^{\underline{4}}}{4} + \frac{m^{\underline{5}}}{5} . $$
$m = 4$ için terimler $6 + 56 + 36 + 0 = 98$ eder ve $0 + 1 + 16 + 81 = 98$'dir.
3. Önce $x \cdot x^{\underline{k}} = (x - k) x^{\underline{k}} + k x^{\underline{k}} = x^{\underline{k+1}} + k x^{\underline{k}}$. $n = 0$ için @eq:ptn-powers eşitliğinin iki tarafı da 1'dir. Özdeşlik $n - 1$ için doğruysa,
$$ x^n = \sum_k S(n - 1, k) \, x \cdot x^{\underline{k}} = \sum_k S(n - 1, k) \bigl( x^{\underline{k+1}} + k \, x^{\underline{k}} \bigr) . $$
$x^{\underline{k}}$'nin katsayısı $S(n - 1, k - 1) + k \, S(n - 1, k)$'dir ve bu, @eq:ptn-second-rule gereğince $S(n, k)$'dir.
:::

::: solution exr:ptn-one-cycle
1. @eq:ptn-first-rule gereğince $c(n, 1) = (n - 1) \, c(n - 1, 1) + c(n - 1, 0)$ ve $n \ge 2$ için $c(n - 1, 0) = 0$. $c(1, 1) = 1$ ile tümevarım $c(n, 1) = (n - 1)!$ verir. Doğrudan saymak için tek devri standart biçimde $(1 \; a_2 \; \cdots \; a_n)$ yazın. $a_2, \dots, a_n$ elemanları $2, \dots, n$'nin herhangi bir sıralamasıdır, bu yüzden $(n - 1)!$ devir vardır.
2. $n - 1$ devirli bir permütasyonun uzunluğu 2 olan tek bir devri ve $n - 2$ sabit noktası vardır. Permütasyon, 2-devrinin iki elemanıyla belirlenir, bu yüzden $\binom{n}{2}$ tane vardır. Aynı biçimde $n - 1$ bloklu bir bölüntünün iki elemanlı tek bir bloğu ve bir elemanlı $n - 2$ bloğu vardır, bu yüzden $S(n, n - 1) = \binom{n}{2}$.
3. $n - 2$ devirli bir permütasyonun devir uzunlukları toplamı $n$ eder, bu yüzden bir 3-devri ya da iki 2-devri vardır ve başka yerlerde sabit noktalar bulunur. Bir 3-devri: 3 elemanını ve $2! = 2$ devirli sıradan birini seçin, bu $2\binom{n}{3}$ verir. İki 2-devri: 4 eleman ve onları ikişerli eşleştirmenin 3 yolundan birini seçin, bu $3\binom{n}{4}$ verir.
:::

::: solution exr:ptn-second-column
1. $S(1, 2) = 0 = 2^0 - 1$. $S(n, 2) = 2^{n-1} - 1$ ise $S(n + 1, 2) = 2 \, S(n, 2) + S(n, 1) = 2^n - 2 + 1 = 2^n - 1$.
2. $H_m = 1 + \frac12 + \dots + \frac1m$ yazın. @eq:ptn-first-rule ve @exr:ptn-one-cycle alıştırmasının madde 1'i gereğince $c(n + 1, 2) = n \, c(n, 2) + (n - 1)!$. $n!$'e bölün:
$$ \frac{c(n + 1, 2)}{n!} = \frac{c(n, 2)}{(n - 1)!} + \frac{1}{n} . $$
$c(2, 2) = 1 = 1! \, H_1$ olduğundan tümevarım $c(n, 2) = (n - 1)! \, H_{n-1}$ verir.
3. $S(5, 2) = 2^4 - 1 = 15$ ve $c(5, 2) = 24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 24 \cdot \frac{25}{12} = 50$. İkisi de tablolarla uyuşur.
:::

::: solution exr:ptn-parts-small
1. $n$'nin $n - 1$ parçalı bir bölüntüsünde parçaların toplamı eksi $n - 1$, 1'e eşittir, bu yüzden bir parça 2, diğerleri 1'dir. $n - 2$ parça için fazlalık 2'dir, bu yüzden bölüntü $3 + 1 + \dots + 1$ ya da $2 + 2 + 1 + \dots + 1$ olur. İkincisi için $n - 2 \ge 2$ gerekir.
2. $n$'nin $n - m$ parçalı bir bölüntüsünün diyagramından ilk sütunu çıkarın. Geriye kalan, $m$'nin en çok $n - m$ parçalı bir bölüntüsüdür. $m$'nin her bölüntüsünün en çok $m$ parçası vardır ve $m \le n - m$ olduğundan $m$'nin her bölüntüsü ortaya çıkar. Ters fonksiyonu elde etmek için sütunu geri ekleyin. Böylece $p_{n-m}(n) = p(m)$.
3. $p_3(n) = p_2(n - 1) + p_3(n - 3)$ ve $p_2(n) = \lfloor n/2 \rfloor$ ile $n = 0, \dots, 12$ için değerler $0, 0, 0, 1, 1, 2, 3, 4, 5, 7, 8, 10, 12$ olur. $n^2/12$ sayıları $0, 0.08, 0.33, 0.75, 1.33, 2.08, 3, 4.08, 5.33, 6.75, 8.33, 10.08, 12$'dir. Her durumda $p_3(n)$, $n^2/12$'ye en yakın tam sayıdır.
:::

::: solution exr:ptn-no-singletons
1. $N_0 = 1$ ve $N_1 = 0$. $n = 2, 3$ için tek bölüntü tek bloktur, bu yüzden $N_2 = N_3 = 1$. $n = 4$ için blok büyüklükleri $4$ ya da $2 + 2$'dir, bu da $1 + 3 = 4$ verir. $n = 5$ için $5$ ya da $3 + 2$'dir, bu da $1 + \binom{5}{3} = 11$ verir. Yani şiirin 11 kafiye düzeni vardır.
2. $[n]$'nin bir bölüntüsünde, bloğunda tek eleman bulunan elemanların kümesine $J$ deyin ve $|J| = j$ olsun. Diğer $n - j$ eleman, tek elemanlı bloğu olmayan bir bölüntü oluşturur. $J$'yi $\binom{n}{j}$ yolla, geri kalanı $N_{n-j}$ yolla seçin. $j$ üzerinden toplama ilkesi $B_n$'yi verir. $n = 5$ için: $11 + 5 \cdot 4 + 10 \cdot 1 + 10 \cdot 1 + 5 \cdot 0 + 1 = 52$.
:::

::: solution exr:ptn-compute
`examples/D1/stirling` içindeki `Second(10)` ve `First(10)` üçgenleri verir. `TestRowSums` testi, satır toplamlarını $n = 100$'e kadar `BellSum` ve $n!$ ile karşılaştırır. $S$'nin 10. satırı $1, 511, 9330, 34105, 42525, 22827, 5880, 750, 45, 1$ olup toplamı $B_{10} = 115975$'tir. $c$'nin 10. satırının toplamı $10! = 3628800$'dür.

1. Yukarıya bakın.
2. $B_{25} = 4638590332229999353 < 2^{64}$ ve $B_{26} = 49631246523618756274 > 2^{64}$, bu yüzden en küçük $n$ 26'dır. Bu, `ExampleBellTriangle` örneğinin çıktısıdır. $c(n, 2)$ için en küçük $n$ 22'dir.
3. 2 modülünde dizi $1, 1, 0, 1, 1, 0, \dots$ biçimindedir ve periyodu 3'tür. 3 modülünde $1, 1, 2, 2, 0, 1, 2, 1, 0, 0, 1, 0, 1$ ile başlar ve periyodu 13'tür.
:::

::: solution exr:ptn-lean
1. `σ.cycleType`, uzunluğu en az 2 olan devir uzunluklarını listeler. Sabit nokta sayısı `Fintype.card α - σ.cycleType.sum` ile bulunur. Bu bölümdeki devir tipini elde etmek için `σ.cycleType` listesine bu kadar 1 parçası ekleyin ve sıralayın. @fig:ptn-cycles içindeki $\sigma$ için `σ.cycleType`, toplamı 7 olan $\{3, 2, 2\}$ çoklu kümesidir. Yani $\sigma$'nın $8 - 7 = 1$ sabit noktası vardır ve devir tipi $3 + 2 + 2 + 1$'dir.
2. Birim permütasyonun yalnızca sabit noktaları vardır, bu yüzden uzunluğu en az 2 olan hiçbir devri yoktur:
```lean
example : (1 : Equiv.Perm (Fin 5)).cycleType = 0 :=
  Equiv.Perm.cycleType_one
```
3. İndirgeme bağıntısı tanım gereğince geçerlidir, bu yüzden lemma Mathlib'de `rfl` ile ispatlanır:
```lean
example (n k : ℕ) :
    Nat.stirlingSecond (n + 1) (k + 1) =
      (k + 1) * Nat.stirlingSecond n (k + 1) + Nat.stirlingSecond n k :=
  Nat.stirlingSecond_succ_succ n k

example : Nat.stirlingSecond 6 3 = 90 := by decide

example : Nat.stirlingFirst 5 2 = 50 := by decide
```
4. $b_i = \pi(a_i)$ olsun. O zaman $\tau(b_i) = \pi \sigma \pi^{-1} \pi(a_i) = \pi(\sigma(a_i)) = \pi(a_{i+1})= b_{i+1}$ ve $a_{\ell+1} = a_1$. $\pi$ birebir olduğu için $b_i$'ler farklıdır. Böylece $(b_1 \; \cdots \; b_\ell)$, $\tau$'nun uzunluğu $\ell$ olan bir devridir. $\pi$, $\sigma$'nın devirlerini bu şekilde $\tau$'nun devirlerine taşıdığı için $\sigma$ ile $\tau$'nun devir tipi aynıdır.
:::

::: hint exr:ptn-stirling-binomial
1. $[n]$'nin, $n + 1$'in bloğunda olmayan elemanlarının sayısına $j$ deyin. Onları $\binom{n}{j}$ yolla seçin ve diğer $k$ bloğa $S(j, k)$ yolla bölün.
2. $[n]$'nin, $n + 1$'in devrinde olmayan elemanlarının sayısına $j$ deyin. Bunlar $c(j, k)$ yolla $k$ devir oluşturur. $n + 1$'in devri $n - j + 1$ eleman içerir ve $(n - j)!$ devirli sıralaması vardır.
3. Sol tarafın $k$ üzerinden toplamı $B_{n+1}$'dir, sağ tarafın toplamı ise $\sum_j \binom{n}{j} B_j$'dir. Bu, @eq:ptn-bell-rule eşitliğidir.
:::

::: hint exr:ptn-at-most
1. Diyagramın ilk sütununu çıkarın. Tersi $k$ hücrelik bir sütun ekler ve $k$'den az parça varsa 0 parçalarını doldurur.
2. Eşlenik alma yoluyla, $n - k$'nin en çok $k$ parçalı bölüntüleri, parçaları en çok $k$ olanlar kadardır. Sonra @eq:gf-partitions-at-most eşitliğini $x^k$ ile çarpın.
3. $k$ farklı parçalı bir bölüntünün parçalarından, en büyük parçadan başlayarak aşağıya doğru $k - 1, k - 2, \dots, 1, 0$ çıkarın.
:::

::: hint exr:ptn-self-conjugate
Simetrik bir diyagramda $(i, i)$ kancası $2(\lambda_i - i) + 1$ hücre içerir, bu bir tek sayıdır ve bu sayılar $i$ arttıkça kesin azalır. Tersine, $h_1 > h_2 > \dots$ tek sayılarını birbirinin içinde simetrik kancalar olarak yerleştirin. $n = 8$ için iki taraf $\{4 + 2 + 1 + 1, \; 3 + 3 + 2\}$ ve $\{7 + 1, \; 5 + 3\}$'tür. $n = 12$ için $\{6 + 2 + 1 + 1 + 1 + 1, \; 5 + 3 + 2 + 1 + 1, \; 4 + 4 + 2 + 2\}$ ve $\{11 + 1, \; 9 + 3, \; 7 + 5\}$'tir.
:::

::: hint exr:ptn-cycle-types
1. Uzunluğu $i$ olan $m_i$ parantez çiftli bir örüntü sabitleyin ve $n!$ kelimenin her birini yerleştirin. Tipin her permütasyonu $\prod_i i^{m_i} m_i!$ kez ortaya çıkar: uzunluğu $i$ olan her devrin $i$ döndürmesi vardır ve uzunluğu $i$ olan $m_i$ devir $m_i!$ yolla yer değiştirebilir.
2. $1 + 1 + 1 + 1$, $2 + 1 + 1$, $2 + 2$, $3 + 1$ ve $4$ tipleri $1, 6, 3, 8, 6$ verir ve toplam 24'tür.
3. $m_1 = 0$ olan tipler $2 + 2$ ve $4$'tür, bu yüzden $D_4 = 3 + 6 = 9$.
:::

::: hint exr:ptn-dobinski
1. $m \ge k$ için $\frac{m^{\underline{k}}}{m!} = \frac{1}{(m - k)!}$ ve $m < k$ için terim 0'dır.
2. Her $m$ için $\frac{m^n}{m!} = \sum_{k=0}^{n} S(n, k) \frac{m^{\underline{k}}}{m!}$ sonlu bir toplamdır. $m$ üzerinden $n + 1$ yakınsak seriyi terim terim toplayın ve madde 1'i kullanın.
3. $\frac1e \sum_{m=0}^{29} \frac{m^5}{m!}$ toplamı, birçok ondalık basamağa kadar $B_5 = 52$ ile uyuşur.
4. Poisson dağılımı $m$'ye $e^{-1}/m!$ olasılığını verir. 1. ve 2. mertebeden momentler $B_1 = 1$ ve $B_2 = 2$'dir, bu yüzden varyans $2 - 1^2 = 1$'dir.
:::

---
title: Çözümler
source: content/C3-numerical-linear-algebra/08-sparse-direct/solutions.md
source_hash: "8c51ebc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spm-opening
1. $n = 10^{6}$ ve $\operatorname{nnz}(A) = k^{2} + 4k(k - 1) = 10^{6} + 3\,996\,000 = 4\,996\,000$.
2. $8 \cdot (2 \cdot 4\,996\,000 + 10^{6} + 1) = 87\,936\,008$ bayt; yoğun depolamada ise $8 \cdot 10^{12}$ bayt gerekir.
3. Köşegen dışındaki sıfır olmayan elemanlar $(i, j)$, $(j, i)$ çiftleri hâlinde gelir ve köşegen sıfır değildir. Bu yüzden alt üçgende $(\operatorname{nnz}(A) + n)/2$ tane sıfır olmayan eleman vardır.
:::

::: answer chk:spm-storage
1. `Val` $= (1, 2, 3)$, `Col` $= (0, 1, 2)$, `RowPtr` $= (0, 1, 2, 3)$.
2. $8 \cdot (2 \cdot 7 \cdot 10^{6} + 10^{6} + 1) = 120\,000\,008$ bayt.
3. CSC, 5. sütunu doğrudan verir. Üçlü biçim ise yeni bir elemanı dizilerinin sonuna ekler.
:::

::: answer chk:spm-graph
1. Çizge $1, \dots, 5$ yoludur. $j - i \ge 2$ olan $i < j$ arasındaki bir yol $i + 1 > i$ köşesinden geçer. Bu yüzden dolgu yolları yalnızca ayrıtlardır ve dolgu yoktur.
2. $8, 1, 2, 3$ yolunun iç köşeleri 1 ve 2'dir ve ikisi de 3'ün altındadır.
3. Hayır. 6'nın komşuları olan 5 ve 7, 4'ten büyüktür, bu yüzden $l_{64} = 0$.
:::

::: answer chk:spm-etree
1. $L$ köşegendir, bu yüzden ağaç ayrıtsız $n$ kökten oluşan bir ormandır.
2. $A$'nın 8. satırında köşegenin solunda 3, 6 ve 7. sütunlarda sıfır olmayan elemanlar vardır. $3, 7, 8$ ve $6, 7, 8$ yolları $L$'nin 8. satırına 3, 6, 7 ve 8. sütunları verir.
3. En az 12, çünkü bir yapraktan köke giden yoldaki sütunlar birbiri ardına yapılmalıdır.
:::

::: answer chk:spm-rcm
1. $i \ge 2$ için $f_i = i - 1$ olur ve zarf alt köşegendir; $n - 1$ elemanı vardır.
2. İlk durumda $f_i = 1$ olur ve zarfta $n(n - 1)/2$ eleman vardır. Son durumda zarf, son satırın $n - 1$ elemanıdır.
3. $i$ ve $j$'yi $n + 1 - i$ ve $n + 1 - j$'ye eşler; fark aynı kalır.
:::

::: answer chk:spm-min-degree
1. Izgaranın köşesindeki, derecesi 2 olan 1 noktası; dolgu ayrıtı $\{2, 4\}$ olur.
2. Adım yalnızca $a_{sj} \ne 0$, $a_{it} \ne 0$, $s \ne i$ ve $t \ne j$ olan $(s, t)$ elemanlarını değiştirir. Böyle en çok $c_j - 1$ satır ve $r_i - 1$ sütun vardır.
3. @fig:spm-elimination içindeki $\{2, 5\}$, $\{2, 8\}$ ve $\{5, 8\}$ dolgu ayrıtları.
:::

::: answer chk:spm-nested-dissection
1. $LL^{\mathsf T}$'nin $(1, 1)$ bloğu $A_{11} = L_{11} L_{11}^{\mathsf T}$ verir ve Cholesky çarpanı tektir. $L_{21} = 0$ olduğu için aynısı $A_{22}$ için de geçerlidir.
2. Önce orta sütun, yani 2, 5 ve 8 noktaları. Sonra iki yan sütun, orta noktaları 4 ve 6 ile kesilir.
3. $20 \cdot 21/2 + 20 \cdot 30 = 810$ sayı ve 50 satır indisinden oluşan bir liste.
:::

## Alıştırmalar

::: solution exr:spm-csr-4x4
1. `Val` $= (5, 1, 2, 3, 4, 7, 6, 8)$, `Col` $= (0, 2, 1, 0, 2, 3, 1, 3)$, `RowPtr` $= (0, 2, 3, 6, 8)$.
2. $y = (6, 2, 14, 14)$, yani $A$'nın satır toplamları.
:::

::: solution exr:spm-five-point-count
1. $(k - 2)^{2}$ iç noktanın 4 komşusu, diğer $4(k - 2)$ kenar noktasının 3, köşelerin 2 komşusu vardır. Toplam $4k(k - 1)$ eder ve köşegen $k^{2}$ ekler.
2. @chk:spm-opening gereğince alt üçgende $(2k^{2} + 4k(k - 1))/2 = 3k^{2} - 2k$ tane sıfır olmayan eleman vardır.
3. $(5k^{2} - 4k)/k^{4}$ oranı $k$ ile azalır. $k = 21$ için yaklaşık $\%1.09$, $k = 22$ için $\%0.995$ olur, bu yüzden $k \ge 22$.
:::

::: solution exr:spm-arrow-orders
1. Verilen sırada ilk adım 2, 3 ve 4'ü ikişer ikişer birleştirir: $L$ doludur, 10 sıfır olmayan elemanı ve 3 dolgu elemanı vardır. $2, 3, 4, 1$ sırasında dolgu yoktur ve $L$'nin 7 sıfır olmayan elemanı vardır.
2. $l_{11} = l_{22} = l_{33} = 2$, $l_{41} = l_{42} = l_{43} = 1/2$ ve $l_{44} = \sqrt{4 - 3/4} = \sqrt{13}/2$.
:::

::: solution exr:spm-etree-tridiagonal
1. Çizge bir yoldur ve @chk:spm-graph gereğince dolgu yoktur. Bu yüzden $\operatorname{parent}(j) = j + 1$.
2. Tek numaralı noktaları yok etmek çift numaralı komşularını birleştirir; eski adlarla $\{2, 4\}$ ve $\{4, 6\}$ dolgusu oluşur. Böylece $L$'nin $7 + 6 + 2 = 15$ sıfır olmayan elemanı olur. 1 ve 3'ün ebeveyni 2, 5 ve 2'nin ebeveyni 4, 7 ve 4'ün ebeveyni 6'dır. Ağacın 4 düzeyi vardır.
3. Tek numaralı sütunlar bağımsızdır, bu yüzden 7 yerine 4 paralel adım yeter. Çift noktalarda yinelenirse bu, devirli indirgemedir: $n = 2^{p} - 1$ için ağacın $p$ düzeyi vardır.
:::

::: solution exr:spm-etree-arrow-star
1. Her $j < n$ için tek komşu $n$'dir, bu yüzden dolgu yoktur ve $\operatorname{parent}(j) = n$.
2. İlk adım $L$'yi doldurur, bu yüzden $\operatorname{parent}(j) = j + 1$.
3. Son sıra: $j, n$ ayrıtları $n$. satırı kapsar. İlk sıra: 1'den $n$'ye çıkan yol onu kapsar.
:::

::: solution exr:spm-half-bandwidth
1. $v$ numaralı noktanın komşularının numaraları $v \pm 1$ ve $v \pm k$'dir ve $v + k$ ortaya çıkar.
2. 1 ve $k^{2}$ numaralı noktaları en çok $2k - 2$ ayrıtlı bir yol birleştirir. Her ayrıt numarayı en çok $\beta$ kadar değiştirir. Bu yüzden $k^{2} - 1 \le (2k - 2)\beta$ ve $\beta \ge (k + 1)/2$.
3. $s$ köşegenindeki bir noktanın komşusu $s \pm 1$ köşegenindedir. Numaraların en büyük farkı $\min(s, 2k + 1 - s) \le k$ olur, yani $\beta = k$. $k = 10$ için bu sıra 805 sıfır olmayan eleman verir; diğeri 1009'dur.
:::

::: solution exr:spm-rcm-hand
1. Arama 2'den başlar. Düzeyler $\{2\}$, $\{3, 1\}$, $\{4, 8, 5\}$ ve $\{7, 6\}$'dır ve sıra $2, 3, 1, 4, 8, 5, 7, 6$'dır.
2. Ters sıra $6, 7, 5, 8, 4, 1, 3, 2$'nin yarı bant genişliği 3, zarfı 14 ve $\operatorname{nnz}(L) = 22$'dir.
3. Doğal sıranın yarı bant genişliği 7, zarfı 16 ve sıfır olmayan eleman sayısı 24'tür. İki sırada da $\operatorname{nnz}(L) = \lvert \operatorname{Env}(A) \rvert + 8$: $L$ zarfını doldurur.
:::

::: solution exr:spm-min-degree-grid
1. Önce ızgaranın köşelerindeki 1, 3, 7, 9 noktaları gelir; dolgu $\{2, 4\}$, $\{2, 6\}$, $\{4, 8\}$, $\{6, 8\}$ olur. Sonra 2, $\{4, 6\}$'yı ekler ve gerisi dolgu eklemez. Sıra $1, 3, 7, 9, 2, 4, 5, 6, 8$'dir.
2. $21 + 5 = 26$ sıfır olmayan eleman; doğal sırada 29, iç içe bölmede 26'dır.
:::

::: solution exr:spm-transpose
1. Her sütunun eleman sayısını sayın ve `ColPtr`'yi kümülatif toplamlara eşitleyin. Sonra satırları artan sırayla gezin ve her elemanı sütununun bir sonraki boş yerine koyun. Geçişlerin maliyeti $O(n + \operatorname{nnz}(A))$'dır ve satırlar artan sırada çıkar.
2. `ColPtr` $= (0, 2, 4, 6, 8)$, `Row` $= (0, 2, 1, 3, 0, 2, 2, 3)$, `Val` $= (5, 3, 2, 6, 1, 4, 7, 8)$.
:::

::: solution exr:spm-tree-order
1. $v$ yok edildiğinde çocukları gitmiştir, bu yüzden $v$'nin en çok bir komşusu, yani ebeveyni kalmıştır. Bu yüzden dolgu yoktur ve $\operatorname{parent}(v)$, $T$ içindeki ebeveyndir.
2. Yalnızca döngü bir üçgense. Önce ağaç kısımlarını yok edin. Döngü daha uzunsa, yok edilen ilk $v$ köşesinin sonra gelen ve birleşik olmayan iki döngü komşusu vardır. $v$ üzerinden geçen yol bir dolgu yoludur.
:::

::: solution exr:spm-prove-fill-path
$j$ üzerinden tümevarım. $l_{ij} \ne 0$ olsun. O zaman $a_{ij} \ne 0$ ya da bir $t < j$ için $l_{it} l_{jt} \ne 0$ olur. İkinci durumda tümevarım varsayımı, $i$ ve $j$'den $t$'ye iç köşeleri $t$'nin altında olan dolgu yolları verir. Bunlar $i$'den $j$'ye iç köşeleri $j$'nin altında olan bir yol içerir.

Tersine, $i, v_1, \dots, v_r, j$ yolunda tüm $v_s < j$ ve $r \ge 1$ olsun. $t$, en büyük $v_s$ olsun. Yolun $t$'deki iki parçası tümevarım varsayımıyla $l_{it} \ne 0$ ve $l_{jt} \ne 0$ verir. Sadeleşme yoksa $l_{ij} \ne 0$ olur.
:::

::: solution exr:spm-prove-etree-rows
1. Bu, @thm:spm-etree-rows teoremidir.
2. $j$'den $k$'ye giden yol $S \cup \{k\}$ içindedir. @cor:spm-etree-ancestor gereğince $i$, $j$'nin bir atasıdır ve $i < k$. $j$'nin ataları tek bir zincir oluşturur, bu yüzden $i$ bu yoldadır.
3. Bir tırmanış işaretli bir köşede durur, bu yüzden $S$'nin her köşesi bir kez işaretlenir. $A$'nın $k$. satırındaki her sıfır olmayan eleman bir test daha ekler ve bunların sayısı en çok $\lvert S \rvert$'dir.
:::

::: solution exr:spm-prove-envelope
İleri yerine koyma $x_r = (a_r - \sum_{s < r} l_{rs} x_s)/l_{rr}$ verir. $r < f_i$ için $a_r = 0$ olur ve tümevarımla $x_r = 0$. $r = f_i$ için toplam yok olur ve $x_{f_i} = a_{i f_i}/l_{f_i f_i} \ne 0$.
:::

::: solution exr:spm-prove-nd-grid
1. Kenarları $a \le b \le c$ olan bir kutu, $ab \le m^{2}$ noktalı bir düzlemle kesilir. Sınırı en çok yüzey alanı kadardır: $2(ab + bc + ca) \le 6m^{2}$.
2. Kenarı $m$ olan bir küp, 8 küçük küp ortaya çıkmadan önce üç kez kesilir. $s$ noktalı ve $b$ sınırlı bir ayırıcı en çok $s(s + b)$ sıfır olmayan eleman ve $s(s + b)^{2}$ flop verir. Böylece bir küp en çok $21m^{4}$ sıfır olmayan eleman ve $147m^{6}$ flop verir. Düzeyler üzerinden toplayınca şunlar bulunur:
$$\operatorname{nnz}(L) < 42 (k + 1)^{4}, \qquad W < 168 (k + 1)^{6},$$
ve bunlar $O(n^{4/3})$ ve $O(n^{2})$'dir.
3. İlk ayırıcının herhangi iki noktası, küpün, noktaları daha önce gelen bir yarısı üzerinden birleşir. Bu yüzden $L$'nin son bloğu doludur, mertebesi $k^{2}$'dir ve yaklaşık $k^{6}/3 = n^{2}/3$ flop tutar.
:::

::: solution exr:spm-compute-orders
1. Paket şu sayıları verir.

| $k$ | doğal | ters Cuthill-McKee | en küçük derece | iç içe bölme |
| --- | --- | --- | --- | --- |
| 10, nnz | 1009 | 805 | 656 | 778 |
| 10, iş | 10 687 | 7075 | 5152 | 7146 |
| 30, nnz | 27 029 | 19 315 | 10 351 | 13 699 |
| 30, iş | 828 067 | 459 825 | 198 771 | 316 301 |
| 50, nnz | 125 049 | 87 025 | 38 269 | 48 619 |
| 50, iş | 6 333 447 | 3 377 375 | 1 272 379 | 1 688 887 |
| 100, nnz | 1 000 099 | 681 550 | 221 032 | 258 661 |
| 100, iş | 100 666 897 | 52 009 750 | 15 328 720 | 15 561 079 |

2. $k = 50$'den $100$'e üsler $\alpha = 3.00$, $2.97$, $2.53$ ve $2.41$'dir. Bant sıralamaları $k^{3}$'ü izler. $k^{2} \log k$ için 50 ile 100 arasındaki üs yaklaşık 2.24'tür, yani iç içe bölme hâlâ limit değerinin üstündedir.
3. En küçük derece dört $k$ değerinin hepsinde en iyisidir. Ama işin üsleri $3.99$, $3.94$, $3.59$ ve $3.20$'dir, bu yüzden iç içe bölme daha büyük ızgaralarda öne geçer.
:::

::: solution exr:spm-lean-count
İki önerme de sonlu sayıda elemanla ilgilidir, bu yüzden `decide` onları kontrol eder:

```lean
/-- The 5-point matrix of the 3 by 3 grid, points numbered row by row from 0. -/
def gridA : Matrix (Fin 9) (Fin 9) ℤ := fun i j =>
  if i = j then 4
  else if (i.val / 3 = j.val / 3 ∧ (i.val + 1 = j.val ∨ j.val + 1 = i.val))
      ∨ i.val + 3 = j.val ∨ j.val + 3 = i.val then -1
  else 0

example : (Finset.univ.filter (fun p : Fin 9 × Fin 9 => gridA p.1 p.2 ≠ 0)).card = 33 := by
  decide

example : gridA.IsSymm := by
  have h : ∀ p ∈ (Finset.univ : Finset (Fin 9 × Fin 9)), gridA p.2 p.1 = gridA p.1 p.2 := by
    decide
  exact Matrix.IsSymm.ext fun i j => h (i, j) (Finset.mem_univ _)
```

Simetri için `decide`, $a_{ji} = a_{ij}$ biçimindeki 81 denklemi sonlu bir küme üzerinde bir önerme olarak kontrol eder ve `Matrix.IsSymm.ext` bunları `gridA.IsSymm` hâline getirir.
:::

::: hint exr:spm-half-bandwidth
2\. madde için 1 ve $n$ numaralarını en kısa bir yol boyunca karşılaştırın.
:::

::: hint exr:spm-prove-fill-path
Yolun en büyük iç köşesini alın.
:::

::: hint exr:spm-hmr
Yok edilen kümenin yanında kalan noktalar, dolgu yollarıyla ikişer ikişer birleşir.
:::

::: hint exr:spm-planar
Orta kısmın içindeki düzeyleri tek bir köşeye büzün, üçgenleyin ve ağaç dışı bir ayrıt ile iki ağaç yolundan oluşan bir döngü kullanın.
:::

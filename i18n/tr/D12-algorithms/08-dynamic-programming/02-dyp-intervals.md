---
title: Ağırlıklı aralık çizelgeleme
source: content/D12-algorithms/08-dynamic-programming/02-dyp-intervals.md
source_hash: "fb7ff7c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İstekler üzerindeki değerler

Bölüm 7, en erken bitiş zamanına göre ayrık aralıklardan oluşan en büyük bir kümeyi seçti (@alg:grd-interval-scheduling). Şimdi her $j$ isteğinin, ödediği kira gibi bir $v_j > 0$ değeri var ve salon en büyük toplam değeri istiyor. Girdi, değerleri $v_j$ olan $n$ yarı açık $[s_j, f_j)$ aralığıdır. Amaç, ikişer ikişer ayrık olan ve değerlerinin toplamı en büyük olan bir aralık kümesi bulmaktır.

Çalıştığı bilinen bir açgözlü kural yok. @fig:dyp-weighted-intervals sekiz isteği gösteriyor. En erken bitiş zamanı kuralı 1, 4 ve 6 numaralı istekleri alır, değer $7 + 6 + 3 = 16$ olur. En büyük değer önce kuralı 2'yi, sonra 8'i alır ve yine 16 bulur. En iyi küme $\{1, 4, 8\}$ olup değeri 20'dir. Başta iyi görünen bir seçim, yüksek değerli sonraki bir isteği engelleyebilir. Kararı yalnızca iki durumun karşılaştırılması verir.

::: figure fig:dyp-weighted-intervals {fig=d12-dyp-weighted-intervals width=0.95}
Bitiş zamanına göre numaralandırılmış sekiz istek ve $v_j$ değerleri. Kesikli bir çizgi, $j$ isteğinin başlangıcını $p(j)$ isteğinin sonuna bağlar. $p(j)$, $s_j$ anına kadar biten son istektir. Sütunlar $v_j$, $p(j)$ ve $\mathrm{OPT}(j)$ değerlerini verir. Vurgu renginde gösterilen en iyi küme $\{1, 4, 8\}$'in değeri 20'dir.
:::

## İndirgeme bağıntısı

İstekleri $f_1 \le f_2 \le \dots \le f_n$ olacak şekilde numaralandırın. Her $j$ için $p(j)$, $f_i \le s_j$ olan en büyük $i < j$ olsun. Böyle bir $i$ yoksa $p(j) = 0$ olsun. Bitiş zamanları arttığı için $1, \dots, p(j)$ istekleri, $j$'den önce olan ve $j$'nin başlangıcına kadar biten isteklerin tam kendisidir. $\mathrm{OPT}(j)$, $1, \dots, j$ arasından seçilen ayrık isteklerin en büyük değeri olsun ve $\mathrm{OPT}(0) = 0$ alın. Alt problemler $n + 1$ önektir.

::: proposition prop:dyp-weighted-intervals (Ağırlıklı aralıklar için indirgeme bağıntısı)
$j = 1, \dots, n$ için
$$
\mathrm{OPT}(j) = \max\bigl(\mathrm{OPT}(j - 1),\ v_j + \mathrm{OPT}(p(j))\bigr).
$$
:::

::: proof
İki terim de $1, \dots, j$ arasındaki kümelerin değerleridir. $\mathrm{OPT}(j - 1)$ için bir küme bunlardan biridir. $1, \dots, p(j)$ arasındaki en iyi bir küme, $j$ ile birlikte bir diğeridir, çünkü bütün istekleri $s_j$ anına kadar biter. Bu yüzden $\mathrm{OPT}(j)$ en az bu iki değerin en büyüğü kadardır.

Öbür yön için $O$, $1, \dots, j$ arasındaki en iyi bir küme olsun. $j \notin O$ ise $O$, $1, \dots, j - 1$ içinde yer alır ve değeri en çok $\mathrm{OPT}(j - 1)$ olur. $j \in O$ ise $O$'daki başka herhangi bir $i$ isteğini alın. O zaman $i < j$ olduğundan $f_i \le f_j$ olur. İkisi ayrıktır, bu yüzden $f_i \le s_j$ ya da $f_j \le s_i$ olur. İkincisi $f_j \le s_i < f_i \le f_j$ verir ve bu yanlıştır. Demek ki $f_i \le s_j$ ve $i \le p(j)$ olur. Böylece $O \setminus \{j\}$, $1, \dots, p(j)$ arasında bir kümedir, değeri en çok $\mathrm{OPT}(p(j))$ olur ve $O$'nun değeri en çok $v_j + \mathrm{OPT}(p(j))$ olur.
:::

::: lean prop:dyp-weighted-intervals
:::

İspat, bu bölümdeki bütün ispatların biçimindedir. Son istek ya en iyi bir çözümdedir ya da değildir. Her durumda çözümün geri kalanı bir alt problemin çözümüdür ve bu çözüm optimal olmalıdır, yoksa daha iyi bir çözüm onun yerine geçebilirdi.

::: algorithm alg:dyp-weighted-intervals (Ağırlıklı aralık çizelgeleme)
Girdi: $v_j > 0$ değerli $[s_j, f_j)$ istekleri.

1. istekleri $f_1 \le \dots \le f_n$ olacak şekilde sıralayın
2. $j = 1, \dots, n$ için: $p(j)$'yi, $s_j$ değerini $f_1, \dots, f_{j-1}$ arasında ikili arama ile arayarak bulun
3. $M[0] = 0$ olsun ve $j = 1, \dots, n$ için $M[j] = \max(M[j-1], v_j + M[p(j)])$ olsun
4. $j = n$ ve $A = \emptyset$ olsun; $j > 0$ olduğu sürece:
5. $\quad$ eğer $v_j + M[p(j)] \ge M[j - 1]$ ise: $j$'yi $A$'ya ekleyin ve $j = p(j)$ olsun
6. $\quad$ değilse $j = j - 1$ olsun
7. $M[n]$ ve $A$'yı döndürün
:::

Sıralama ve $n$ ikili arama $O(n \log n)$ adım alır. Tablo ve geri yürüyüş $O(n)$ adım alır, çünkü her eleman daha önceki iki elemanı kullanır. @fig:dyp-weighted-intervals içinde tablo $7, 9, 9, 13, 13, 16, 18, 20$'dir. Geri yürüyüş $j = 8$ ile başlar: $v_8 + M[4] = 7 + 13 = 20 \ge 18$, yani 8 numaralı istek kümededir ve $j = p(8) = 4$ olur. Sonra $6 + M[1] = 13 \ge 9$, yani 4 kümededir ve $j = 1$ olur. Son olarak $7 + 0 \ge 0$ olduğundan 1 de kümeye girer. Küme $\{1, 4, 8\}$'dir.

Go dilindeki `WeightedIntervals` fonksiyonu, indisleri bitiş zamanına göre sıralar ve $p(j)$'yi `sort.Search` ile bulur. Aşağıdaki kod tabloyu ve geri yürüyüşü gösterir.

```go file=examples/D12/dynprog/intervals.go region=weighted-intervals
opt := make([]int, n+1) // opt[j] is the best value of the first j jobs
for j := 1; j <= n; j++ {
    opt[j] = max(opt[j-1], jobs[idx[j-1]].V+opt[p[j]])
}
var chosen []int
for j := n; j > 0; { // walk back through the table
    if jobs[idx[j-1]].V+opt[p[j]] >= opt[j-1] { // job j is in an optimal set
        chosen = append(chosen, idx[j-1])
        j = p[j]
    } else {
        j--
    }
}
```

Geri yürüyüş, @prop:dyp-weighted-intervals önermesinin ispatı sayesinde doğrudur. $v_j + M[p(j)] \ge M[j-1]$ ise $1, \dots, j$ arasındaki en iyi kümelerden biri $j$'yi içerir ve onun geri kalanı $1, \dots, p(j)$ arasındaki en iyi bir kümedir. Değilse hiçbir en iyi küme $j$'yi içermez. Bu yüzden seçimlerin ikinci bir tablosuna gerek yoktur: yürüyüş aynı iki sayıyı yeniden karşılaştırır.

## Parçalı en küçük kareler

Aynı alt problemler bir uydurma problemini de çözer. $x_1 < \dots < x_n$ olan $(x_1, y_1), \dots, (x_n, y_n)$ noktalarına, doğru parçalarından oluşan bir eğri uydurulacaktır. Her parça, ardışık noktalardan oluşan bir diziye en küçük kareler yöntemiyle uydurulur ve maliyete $c > 0$ cezasını ekler. $e(i, j)$, $i, \dots, j$ noktalarına uydurulan tek bir doğrunun en küçük kareler hatası olsun. İlk $j$ noktanın en iyi maliyeti şu bağıntıyı sağlar:
$$
\mathrm{OPT}(j) = \min_{1 \le i \le j} \bigl(e(i, j) + c + \mathrm{OPT}(i - 1)\bigr), \qquad \mathrm{OPT}(0) = 0,
$$
çünkü son parça bir $i$ için $i, \dots, j$ noktalarını kapsar. Burada her alt problem iki değil, $j$ seçeneğe bakar. $n(n+1)/2$ tane $e(i, j)$ hatası bilindikten sonra tablo, @prop:dyp-memo-cost gereğince $O(n^2)$ adım alır.

::: check chk:dyp-intervals
1. $[0, 3)$, $[2, 5)$, $[4, 7)$, $[6, 9)$ isteklerinin değerleri $2, 5, 3, 5$'tir. $p(j)$ değerlerini, tabloyu ve en iyi bir kümeyi bulun.
2. @alg:dyp-weighted-intervals algoritması neden başlangıç zamanına göre değil, bitiş zamanına göre sıralar?
3. Bütün değerler $v_j = 1$ olduğunda geri yürüyüş, @alg:grd-interval-scheduling algoritmasıyla aynı kümeyi verir mi?
:::

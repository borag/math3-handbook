---
title: İstediğiniz kadar yakın
source: content/C7-combinatorial-optimization/01-graph-problems/08-gopt-knapsack.md
source_hash: "ffda3bb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Beş öğe ve bir sınır

15 kilogram taşıyabilirsiniz ve beş öğe vardır.

| Öğe | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| değer | 36 | 23 | 29 | 14 | 41 |
| ağırlık | 7 | 4 | 6 | 3 | 8 |

Hangi öğeler en büyük değeri verir? Bu, küçük bir [[knapsack-problem|sırt çantası problemi]]dir (@def:dyp-knapsack). 32 alt kümenin 19'u sığar. 1 ve 5 numaralı öğelerin toplam ağırlığı 15, toplam değeri 77'dir. 2, 4 ve 5 numaralı öğelerin toplam ağırlığı aynı, toplam değeri 78'dir ve en iyisi budur.

Problem NP-zordur (@cor:ckl-knapsack-partition). D12 onu, $0, 1, \dots, W$ ağırlıkları üzerinde bir tabloyla $O(nW)$ adımda çözer (@thm:dyp-knapsack). Bu, yalnızca $W$ sınırı küçük bir sayıysa hızlıdır. Burada tabloyu çeviririz. Tabloda *değerleri* dolaştırır, sonra değerleri küçültürüz.

## Değerler üzerinde bir tablo

Öğelerin ağırlıkları $w_i \ge 0$, tam sayı değerleri $v_i \ge 0$ olsun ve $s = v_1 + \dots + v_n$ olsun. $0 \le i \le n$ ve $0 \le p \le s$ için $L(i, p)$, ilk $i$ öğeden oluşan ve değeri tam olarak $p$ olan bir kümenin en küçük ağırlığı olsun. Böyle bir küme yoksa $L(i, p) = \infty$ olsun. O zaman $L(0, 0) = 0$, $p > 0$ için $L(0, p) = \infty$ ve $i \ge 1$ için
$$
L(i, p) = \min \bigl( L(i - 1, p),\ w_i + L(i - 1, p - v_i) \bigr) ,
$$ {#eq:gopt-value-table}
olur; burada ikinci terim yalnızca $p \ge v_i$ ise sayılır. Nedeni, [[dynamic-programming|dinamik programlama]]nın bilinen nedenidir. İlk $i$ öğeden oluşan ve değeri $p$ olan bir küme ya $i$ öğesini dışarıda bırakır ya da $i$ öğesinden ve ilk $i - 1$ öğeden oluşan, değeri $p - v_i$ olan bir kümeden oluşur. $W$ sınırı için en iyi değer, $L(n, p) \le W$ olan en büyük $p$'dir. Tabloda geriye doğru bir yürüyüş öğeleri bulur: $L(i, p) \ne L(i - 1, p)$ ise $i$ öğesi kümededir ve o zaman $p$, $v_i$ kadar azalır.

```go file=examples/C7/bruteforce/knapsack.go region=value-table
least := make([][]int, n+1) // least[i][p]: the least weight of value p from the first i things
for i := range least {
    least[i] = make([]int, sum+1)
    for p := range least[i] {
        least[i][p] = None
    }
    least[i][0] = 0
}
for i, t := range things {
    for p := range least[i] {
        least[i+1][p] = least[i][p]
        if p >= t.Value {
            least[i+1][p] = min(least[i][p], least[i][p-t.Value]+t.Weight)
        }
    }
}
best := sum
for least[n][best] > limit {
    best--
}
```

Tablonun $(n + 1)(s + 1)$ elemanı vardır ve her biri en çok bir toplama ve bir karşılaştırma gerektirir. Demek ki $O(n(s + 1))$ adım alır. Bütün değerler küçük tam sayılarsa bu kısadır ve ağırlıkların büyüklüğünün önemi yoktur.

## Değerleri yuvarlamak

Beş değerin toplamı 143'tür, dolayısıyla tablonun 144 sütunu vardır. Şimdi her değeri 4.1'e bölün ve aşağı yuvarlayın. Toplamı 33 olan 8, 5, 7, 3 ve 10'u elde ederiz ve 34 sütun yeterlidir. Yuvarlanmış değerler gerçeğin tamamını söylemez. Onlara göre 1 ve 5 numaralı öğelerin toplam değeri 18'dir; 2, 4 ve 5 numaralı öğelerinki de 18'dir. Tablo iki kümeden birini bulur. Gerçek değerlerde bunun bedeli, 78'in en çok 1'idir.

4.1 nereden gelir? $K$ birimiyle yuvarlama, her öğe için $K$'den azını, dolayısıyla toplamda $nK$'den azını kaybeder. En çok $\varepsilon \operatorname{opt}$ kaybetmek istiyoruz. Sığan en değerli öğe tek başına bir olurlu kümedir, dolayısıyla değeri $v_{\max}$ en çok $\operatorname{opt}$'tur. Demek ki $nK = \varepsilon v_{\max}$ iyi bir seçimdir. $\varepsilon = \frac12$ için bu, $K = \frac12 \cdot \frac{41}{5} = 4.1$ verir.

::: algorithm alg:gopt-knapsack-scheme (Yuvarlanmış değerlerle sırt çantası)
Girdi: rasyonel $v_i \ge 0$ değerli ve $w_i \ge 0$ ağırlıklı $n$ öğe, bir $W \ge 0$ sınırı ve $0 < \varepsilon \le 1$ olan rasyonel bir $\varepsilon$.

1. $w_i > W$ olan her öğeyi silin; hiç öğe kalmadıysa ya da bütün değerler 0 ise boş kümeyi döndürün
2. $n$ kalan öğelerin sayısı, $v_{\max}$ bunların en büyük değeri ve $K = \varepsilon v_{\max} / n$ olsun
3. her öğe için $v'_i = \lfloor v_i / K \rfloor$'yı hesaplayın
4. @eq:gopt-value-table tablosunu $v'_i$ değerleri ve gerçek ağırlıklar için doldurun
5. ağırlığı en çok $W$ olan kümeler arasında yuvarlanmış değeri en büyük olan bir $S$ kümesini döndürün
:::

::: definition def:gopt-fptas (Tam polinom zamanlı yaklaşım şeması) {lean="none: Mathlib has no approximation algorithms"}
Maliyetleri negatif olmayan bir en büyükleme problemi düşünün. Olurlu kümesi olan bir örnek ve $0 < \varepsilon \le 1$ olan rasyonel bir $\varepsilon$ sayısı alan ve aşağıdaki özellikleri olan bir algoritmaya **tam polinom zamanlı yaklaşım şeması** (fully polynomial time approximation scheme) denir. Algoritma, maliyeti en az $(1 - \varepsilon) \operatorname{opt}$ olan bir olurlu küme döndürür ve adım sayısı en çok, girdinin, yani örnek ile $\varepsilon$'un büyüklüğünün ve $1 / \varepsilon$'un bir polinomudur. Bir en küçükleme probleminde maliyet en çok $(1 + \varepsilon) \operatorname{opt}$'tur.
:::

Demek ki yüzdeyi siz seçer, bedelini zamanla ödersiniz. $n^{1/\varepsilon}$ adımlı bir şema her sabit $\varepsilon$ için polinom zamanlıdır, ama *tam* polinom zamanlı değildir.

::: theorem thm:gopt-knapsack-fptas (Sırt çantası problemi için bir şema) {lean="none: Mathlib has no knapsack problem and no approximation schemes"}
@alg:gopt-knapsack-scheme, ağırlığı en çok $W$ ve değeri en az $(1 - \varepsilon) \operatorname{opt}$ olan bir $S$ kümesi döndürür. $O(n^3 / \varepsilon)$ aritmetik adım alır. Demek ki sırt çantası probleminin tam polinom zamanlı bir yaklaşım şeması vardır.
:::

::: proof
*Madde 1: değer.* $w_i > W$ olan bir öğe hiçbir olurlu kümede değildir, dolayısıyla 1. adım problemi değiştirmez. Hiç öğe kalmadıysa ya da bütün değerler 0 ise $\operatorname{opt} = 0$'dır ve boş küme optimaldir. Aksi hâlde $v_{\max} > 0$ ve $K > 0$'dır. $v'_i$'lerin seçimi gereğince şu geçerlidir:
$$
K v'_i \le v_i < K v'_i + K .
$$
$O$ optimal bir küme olsun. $S$ kümesi, bütün olurlu kümeler arasında yuvarlanmış değeri en büyük olandır ve $O$ bunlardan biridir. Demek ki şu geçerlidir:
$$
v(S) \ge K v'(S) \ge K v'(O) \ge v(O) - \lvert O \rvert K \ge \operatorname{opt} - nK = \operatorname{opt} - \varepsilon v_{\max} .
$$
Burada $v(S)$, $S$'deki öğelerin değerlerinin toplamı, $v'(S)$ ise yuvarlanmış değerlerin toplamıdır. En değerli öğe sığar, dolayısıyla $v_{\max} \le \operatorname{opt}$'tur. Demek ki $v(S) \ge (1 - \varepsilon) \operatorname{opt}$.

*Madde 2: adımlar.* Her yuvarlanmış değer en çok $v_{\max} / K = n / \varepsilon$'dur. Dolayısıyla yuvarlanmış değerlerin $s$ toplamı en çok $n^2 / \varepsilon$'dur ve tablo $O(n (s + 1)) = O(n^3 / \varepsilon)$ adım alır. En iyi sütunun aranması ve geriye doğru yürüyüş $O(s + n)$ adım daha alır. İkili arama, 0 ile $n / \varepsilon$ arasındaki $v'_i$ tam sayısını, $v_i$'yi $K$'nin katlarıyla $O(\log(n / \varepsilon) + 1)$ kez karşılaştırarak bulur. Bütün öğeler için birlikte bu, sabit bir çarpan farkıyla, tablonun süresinden azdır.

Tablodaki sayılar ağırlıkların toplamlarıdır, dolayısıyla kısadır. $K$ ve $v'_i$ sayıları da kısadır. Demek ki çalışma süresi, girdinin büyüklüğünün ve $1 / \varepsilon$'un bir polinomudur.
:::

@fig:gopt-knapsack örneği gösterir. Teorem en iyi değerin en az yarısını, dolayısıyla en az 39'u vaat eder, oysa tablonun döndürebileceği iki küme de en iyi değerin $\%98$'inden fazlasını alır. Sınır, beş öğenin her biri için neredeyse $K$'lik bir kayıp sayar, en iyi kümelerde ise yalnızca iki ya da üç öğe vardır. $\varepsilon = \frac{1}{100}$ için birim $K = 0.082$'dir ve yuvarlanmış değerler gerçek değerlerden büyüktür. O zaman gerçek değerleri kullanmalısınız.

::: figure fig:gopt-knapsack {fig=c7-gopt-knapsack width=0.95}
Sol: beş öğenin değerleri (içi boş çubuklar) ve yuvarlanmış değerlerinin $K = 4.1$ katı (dolu çubuklar). Fark her öğe için 4.1'den azdır. Sağ: ortaya çıkan her yuvarlanmış değer için en küçük ağırlık, tablonun son satırından. Kesikli çizgi 15 sınırıdır. Noktası çizgiyi aşmayan en büyük yuvarlanmış değer, bir kareyle işaretlenmiş olan 18'dir.
:::

Neden ağırlıkları değil de değerleri yuvarlarız? Yuvarlanmış bir ağırlık, fazla ağır bir kümeyi sığıyor gibi görünen bir kümeye çevirebilir. Yuvarlanmış bir değer ise yalnızca biraz daha kötü olan bir olurlu küme seçebilir.

Sırt çantası problemi için bu türden ilk algoritma Ibarra ile Kim'e aittir [@ibarrakim1975]. P ile NP eşit değilse bazı NP-zor problemlerin böyle bir şeması yoktur. @exr:gopt-small-values alıştırmasında şunu gösterirsiniz: bir problemin optimal değerleri küçük tam sayılarsa, tam polinom zamanlı bir şema onu kesin olarak çözerdi. En büyük bağımsız küme problemi bu türdendir.

::: check chk:gopt-knapsack
1. Beş öğenin yuvarlanmış değerlerini $\varepsilon = 1$ için hesaplayın. Tablonun kaç sütunu vardır?
2. Altıncı bir öğenin değeri 1000, ağırlığı 16 olsun. @alg:gopt-knapsack-scheme algoritmasının 1. adımı onu silmezse ne ters gider?
3. Tablo tam sayı değerlere ihtiyaç duyarken ağırlıklar neden keyfî rasyonel sayılar olabilir?
:::

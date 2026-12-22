---
title: Cayley formülü yeniden
source: content/D2-combinatorics/12-lagrange-inversion/04-lgi-cayley.md
source_hash: "1acc5078"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, $[n]$ üzerinde $n^{n-2}$ ağaç olduğunu Prüfer kodu adlı bir eşlemeyle ispatladı. Bölüm 8, köklü ağaçlar için $T = x \, e^T$ denklemini küme yapısından buldu ama bunların sayısını D1'den aldı. Bu kısım ağaçları, kökleri verilmiş ormanları ve verilen derecelere sahip ağaçları, $[n]^{n-2}$ kümesine giden bir eşleme kullanmadan, Lagrange formülünden ve devir lemmasından sayar.

## Köklü etiketli ağaçlar ve ormanlar

Köşe kümesi $[n]$ olan ve bir köşesi kök olarak işaretlenmiş bir ağaca $[n]$ üzerinde bir **köklü etiketli ağaç** (rooted labelled tree) denir. @thm:lbl-tree-equation gereğince bunların $T(x) = \sum_n t_n x^n/n!$ üstel üreteç fonksiyonu $T = x \, e^T$ denklemini sağlar, yani $\phi(w) = e^w$ olur. Bölüm 8'deki denklemin ispatı yalnızca küme yapısını kullandı.

::: theorem thm:lgi-rooted-labelled (Köklü etiketli ağaçlar) {lean="none: rests on Lagrange inversion"}
$n \ge 1$ için $[n]$ üzerinde $n^{n-1}$ köklü etiketli ağaç vardır.
:::

::: proof
$\phi(w) = e^w$ ile @thm:lgi-lagrange-inversion gereğince şu bulunur:
$$ \frac{t_n}{n!} = [x^n] \, T = \frac{1}{n} [w^{n-1}] \, e^{nw} = \frac{1}{n} \cdot \frac{n^{n-1}}{(n - 1)!} = \frac{n^{n-1}}{n!} . $$
:::

::: theorem thm:lgi-cayley (Cayley formülü) {lean="none: Mathlib has no Cayley formula; rests on the rooted count"}
$n \ge 1$ için $[n]$ üzerinde $n^{n-2}$ ağaç vardır.
:::

::: proof
$[n]$ üzerindeki her ağacın kök için $n$ seçeneği vardır ve her seçim farklı bir köklü ağaç verir. Bu yüzden ağaçların sayısı $n^{n-1}/n = n^{n-2}$ olur.
:::

$[n]$ üzerinde köklü bir orman, köşe kümeleri $[n]$ kümesinin bir bölüntüsünü oluşturan köklü etiketli ağaçlardan oluşan bir kümedir. Kökleri, ağaçlarının kökleridir.

::: theorem thm:lgi-forests (Verilen köklere sahip ormanlar) {lean="none: rests on Lagrange inversion"}
$1 \le k \le n$ olsun. $[n]$ üzerinde $k$ ağaçlı köklü ormanların sayısı $\binom{n}{k} \, k \, n^{n-k-1}$ olur. Kökleri $1, 2, \dots, k$ olan, $[n]$ üzerindeki köklü ormanların sayısı $k \, n^{n-k-1}$ olur.
:::

::: proof
$k$ ağaçlı bir orman, $k$ köklü ağaçtan oluşan bir kümedir. Bu yüzden Bölüm 8'deki küme yapısı tam olarak $k$ terimle uygulanınca ormanların serisi $T^k/k!$ olur. @thm:lgi-lagrange-powers gereğince şu bulunur:
$$ n! \, [x^n] \frac{T^k}{k!} = \frac{n!}{k!} \cdot \frac{k}{n} [w^{n-k}] \, e^{nw} = \frac{n!}{k!} \cdot \frac{k}{n} \cdot \frac{n^{n-k}}{(n - k)!} = \binom{n}{k} \, k \, n^{n-k-1} . $$
$k$ kökten oluşan bir kümeyi başka bir kümeye gönderen bir $[n]$ permütasyonu, birinci kök kümesine sahip ormanları ikinci kök kümesine sahip ormanlara gönderir. Bu yüzden $\binom{n}{k}$ kök kümesinin her birinin orman sayısı aynıdır: $k \, n^{n-k-1}$.
:::

$k = 1$ için kökü 1 olan ormanlar $[n]$ üzerindeki ağaçlardır ve teorem Cayley formülünü bir kez daha verir. $k = n$ için teorem, $n$ tane tek köşeden oluşan tek ormanı verir. @fig:lgi-forests içindeki resim, $n = 4$ ve $k = 2$ durumunu gösterir. İlk sayımın $k$ üzerinden toplamı $(n + 1)^{n-1}$'dir; bu, Bölüm 8'deki köklü ormanların sayısıdır.

::: figure fig:lgi-forests {fig=d2-lgi-forests width=1.0}
Kökleri 1 ve 2 olan, $\{1, 2, 3, 4\}$ üzerindeki $2 \cdot 4^{1} = 8$ köklü orman; kökler kareyle çizilmiştir. İlk satırdaki dört ormanda 3 ve 4'ün ikisi de köklerin çocuğudur. İkinci satırda biri ötekinin altında asılıdır. Her orman, kök olmayan her köşeye bir ebeveyn verir ve $3 \cdot 3 - 1 = 8$ ebeveyn seçimi döngü oluşturmaz.
:::

## Verilen derecelere sahip ağaçlar

Bir ağaçta bir köşenin derecesi, onun bütün komşularını sayar. $[n]$ üzerindeki bir ağacın $n - 1$ ayrıtı vardır, bu yüzden $d_1, \dots, d_n$ derecelerinin toplamı $2n - 2$ olur ve $n \ge 2$ için her $d_i \ge 1$ olur.

::: theorem thm:lgi-labelled-degrees (Verilen derecelere sahip ağaçlar) {lean="none: needs Prüfer codes, long"}
$n \ge 2$ olsun ve $d_1, \dots, d_n \ge 1$, toplamı $2n - 2$ olan tam sayılar olsun. Her $i$ için $i$ köşesinin derecesinin $d_i$ olduğu, $[n]$ üzerindeki ağaçların sayısı şudur:
$$ \frac{(n - 2)!}{(d_1 - 1)! \, (d_2 - 1)! \cdots (d_n - 1)!} = \binom{n - 2}{d_1 - 1, \dots, d_n - 1} . $$ {#eq:lgi-labelled-degrees}
:::

::: proof
$n$'yi kök yapın, $k = d_n$ ve $i < n$ için $c_i = d_i - 1$ alın. Köklü ağaçta $i < n$ köşesinin $c_i$ çocuğu, $n$'nin $k$ çocuğu vardır. $n$'yi çıkarın. Geriye, $[n - 1]$ üzerinde $k$ ağaçlı ve her $i$'nin $c_i$ çocuğu olduğu köklü bir orman kalır. Tersine, böyle bir orman ve köklerine bağlanan yeni bir $n$ köşesi, $d_i$ derecelerine sahip bir ağaç verir. Yani bu ormanları sayarız.

Her köşenin çocuklarına ve $k$ ağaca bir sıra verin. Her orman, düğümleri $1, \dots, n - 1$ etiketlerini taşıyan $k$ düzlem ağacından oluşan $k! \, c_1! \cdots c_{n-1}!$ diziyi verir. Böyle etiketli bir düzlem ormanı, etiketlerinin önsıradaki $\sigma$ listesiyle belirlenir, çünkü o zaman @prop:lgi-lukasiewicz gereğince $c_{\sigma_1} \cdots c_{\sigma_{n-1}}$ kelimesi biçimi verir. Bir $\sigma$ listesi, ancak ve ancak bu kelime bir orman kelimesi olduğunda bir ormanın önsırasıdır.

$c_i - 1$ harflerinin toplamı $(n - 1 - k) - (n - 1) = -k$ olur. Bu yüzden @prop:lgi-lukasiewicz gereğince, $(n - 1)!$ tane $\sigma$ listesinin her biri için, $n - 1$ döndürmesinden tam olarak $k$ tanesi ormanların önsırasıdır. Bir listenin döndürmeleri farklı listelerdir, bu yüzden @thm:lgi-plane-trees-degrees ispatındaki ikililerin sayımı $k \, (n - 1)!/(n - 1) = k \, (n - 2)!$ önsıra verir. $k! \, c_1! \cdots c_{n-1}!$ ile bölün ve $(k - 1)! = (d_n - 1)!$ eşitliğini kullanın.
:::

Formül, D1'deki multinom katsayısıdır; yani verilen derecelere sahip ağaçlar, $i$ harfinden $d_i - 1$ tane içeren kelimeler kadardır. Bu türden bir kelime, D1'deki @exr:tree-degree-sequence alıştırmasının gösterdiği gibi ağacın Prüfer kodudur. Bütün dereceler üzerinden toplayınca multinom teoremi şunu verir:
$$ \sum_{T} x_1^{\deg 1} \cdots x_n^{\deg n} = x_1 x_2 \cdots x_n \, (x_1 + \dots + x_n)^{n-2} , $$
burada $T$, $[n]$ üzerindeki ağaçlar boyunca değişir ve $x_i = 1$ yine $n^{n-2}$ verir. Go fonksiyonu `LabelledDegrees`, @eq:lgi-labelled-degrees değerini hesaplar. Testi, $n \le 7$ için bütün $n^{n-2}$ Prüfer kodunu `examples/D1/pruefer` ile çözer, her derece dizisinin ağaçlarını sayar ve sayıları formülle karşılaştırır.

```go file=examples/D2/lagrange/lagrange.go region=degrees
a := new(big.Int).MulRange(1, int64(n-2)) // (n-2)!
for _, x := range d {
    a.Quo(a, new(big.Int).MulRange(1, int64(x-1)))
}
```

::: check chk:lgi-cayley
1. $[5]$ üzerinde kaç köklü etiketli ağaç vardır, kaç ağaç vardır?
2. $[5]$ üzerinde kökleri 1 ve 2 olan kaç köklü orman vardır? Kaç tanesinin tam olarak iki ağacı vardır?
3. $[6]$ üzerinde dereceleri $3, 3, 1, 1, 1, 1$ olan kaç ağaç vardır?
:::

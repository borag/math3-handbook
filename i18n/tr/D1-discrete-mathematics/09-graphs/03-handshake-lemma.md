---
title: El sıkışma lemması
source: content/D1-discrete-mathematics/09-graphs/03-handshake-lemma.md
source_hash: "1ad71d5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, bir toplantıdaki el sıkışmaları saydı ve sayıların toplamının çift olduğunu buldu. Çizge dilinde kişiler köşelerdir, el sıkışmalar ayrıtlardır ve sayımlar derecelerdir. Bu kısım sonucu çizgeler için ifade eder, sonuçlarını çıkarır, sonra karşıt soruyu sorar: hangi sayı listeleri bir çizgenin dereceleridir?

## Derece toplamı

::: theorem thm:handshake (El sıkışma lemması)
Her $G = (V, E)$ çizgesinde şu eşitlik geçerlidir:
$$ \sum_{v \in V} \deg(v) = 2 \lvert E \rvert . $$ {#eq:graph-handshake}
:::

::: proof
@fig:handshake içindeki gibi, $v \in V$, $e \in E$ ve $v \in e$ olan $(v, e)$ ikililerini sayın. Sabit bir $v$ köşesi için böyle $\deg(v)$ ayrıt vardır, bu yüzden ikili sayısı derecelerin toplamıdır. Sabit bir $e$ ayrıtı için böyle 2 köşe, yani onun iki ucu vardır, bu yüzden ikili sayısı $2 \lvert E \rvert$ olur. İki sayım [[double-counting|iki yoldan sayma]] ile uyuşur. Bu, @prop:handshake-count ispatının başka sözcüklerle yazılmasıdır.
:::

::: lean thm:handshake
:::

::: figure fig:handshake {fig=d1-handshake width=0.6}
Her ayrıtın iki ucu vardır ve uçlar kısa kalın parçalarla işaretlenmiştir. $d$ dereceli bir köşe $d$ uç taşır ve her köşenin yanındaki sayı onun derecesidir. Derecelerin toplamı $2 + 3 + 2 + 2 + 4 + 1 = 14$, yani ayrıt sayısı olan 7'nin iki katıdır. Derecesi tek sayı olan iki köşe içi boştur.
:::

::: theorem thm:odd-degree-even (Tek sayı olan dereceler çiftler hâlinde gelir)
Her çizgede derecesi tek sayı olan köşelerin sayısı çift sayıdır.
:::

::: proof
@eq:graph-handshake toplamını, derecesi çift sayı olan köşeler ve derecesi tek sayı olan köşeler diye ikiye ayırın. Toplam çifttir ve çift derecelerin toplamı da çifttir, bu yüzden tek derecelerin toplamı çifttir. Tek sayıların toplamı ancak terim sayısı çift olduğunda çifttir.
:::

::: lean thm:odd-degree-even
:::

Bu iki sonuç, bir çizgenin var olmadığını gösteren hızlı sınamalar verir. Dereceleri $3, 3, 3, 3, 3, 3, 3$ olan bir çizgenin $21/2$ ayrıtı olurdu, bu yüzden 7 köşeli 3-düzenli çizge yoktur. Genel olarak, $n$ köşeli $k$-düzenli bir çizgenin $nk/2$ ayrıtı vardır, bu yüzden $nk$ çift olmalıdır.

::: corollary cor:graph-average-degree (Ortalama derece)
$n \ge 1$ köşeli ve $m$ ayrıtlı bir çizgenin ortalama derecesi $2m/n$'dir ve $\delta(G) \le 2m/n \le \Delta(G)$ olur.
:::

::: proof
$n$ derecenin ortalaması toplamlarının $n$'ye bölümüdür, bu da @thm:handshake gereğince $2m/n$ eder. Bir ortalama, sayıların en küçüğü ile en büyüğü arasında yer alır.
:::

::: lean cor:graph-average-degree
:::

::: example ex:graph-polyhedron-faces (Bir cismin köşeleri)
Bir cismin 12 köşesi vardır ve her köşede 5 ayrıt buluşur. Köşelerinin ve ayrıtlarının çizgesi 12 köşeli 5-düzenli bir çizgedir, bu yüzden $12 \cdot 5 / 2 = 30$ ayrıtı vardır. Bu, ikosahedrondur. Yukarıdaki sayıma göre, 7 köşeli ve her köşesinde 3 ayrıt bulunan bir cisim yoktur.
:::

## Derece dizileri

$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ olmak üzere tam sayılardan oluşan bir $(d_1, d_2, \dots, d_n)$ listesine, bir çizgenin derece dizisi olduğunda [çizgesel]{.idx} denir. El sıkışma lemması bir koşul verir: toplam çift olmalıdır. İkinci bir koşul $d_1 \le n - 1$'dir, çünkü bir köşenin en çok $n - 1$ komşusu vardır. Bu iki koşul yetmez. $(3, 3, 1, 1)$ listesinin toplamı çifttir ve hiçbir terimi 3'ten büyük değildir, ama çizgesel değildir. Derecesi 3 olan iki köşe öbür köşelerin hepsine komşudur, bu yüzden son iki köşenin her birinin en az 2 komşusu vardır, 1 değil.

Havel 1955'te ve Hakimi 1962'de her zaman işe yarayan bir sınama buldu [@havel1955; @hakimi1962]. Fikir, derecesi en büyük olan bir köşeyi çıkarmak ve öbür derecelerin ne olması gerektiğine bakmaktır.

::: theorem thm:graph-havel-hakimi (Havel-Hakimi)
$n \ge 2$ ve $d_1 \le n - 1$ olmak üzere $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ olsun. $d'$, $(d_2, \dots, d_n)$ listesinin ilk $d_1$ terimi olan $d_2, \dots, d_{d_1 + 1}$'in her birinden 1 çıkardığımızda elde ettiğimiz $n - 1$ sayılık liste olsun. O zaman ancak ve ancak $d'$ çizgesel ise $d$ çizgeseldir.
:::

::: proof
$d'$ çizgesel olsun, yani $v_2, \dots, v_n$ köşeli bir $H$ çizgesinin derece dizisi olsun. Burada $2 \le i \le d_1 + 1$ için $v_i$'nin derecesi $d_i - 1$, $i > d_1 + 1$ için $d_i$'dir. Yeni bir $v_1$ köşesi ekleyin ve onu $v_2, \dots, v_{d_1 + 1}$ köşelerine bağlayın. Yeni çizgenin dereceleri $d_1, d_2, \dots, d_n$ olur.

Tersine, $d$ çizgesel olsun. Her $i$ için $\deg(v_i) = d_i$ olan, $v_1, \dots, v_n$ köşeli bütün çizgeler arasından, $v_1$'in $S = \{v_2, \dots, v_{d_1 + 1}\}$ kümesinde mümkün olduğunca çok komşusu bulunan bir $G$ seçin. $N(v_1) = S$ olduğunu gösteririz. Değilse, $\lvert N(v_1) \rvert = d_1 = \lvert S \rvert$ olduğu için, $v_1$'in komşusu olmayan bir $v_i \in S$ köşesi ve $S$ dışında olup $v_1$'in komşusu olan bir $v_j$, $j \ge 2$, köşesi vardır. $i < j$ olduğundan $d_i \ge d_j$ olur.

$A = N(v_i) \setminus \{v_j\}$ ve $B = N(v_j) \setminus \{v_i\}$ olsun. $v_i v_j$ bir ayrıt ise iki kümenin her biri bir eleman kaybeder, değilse hiçbiri kaybetmez. Her iki durumda da $\lvert A \rvert - \lvert B \rvert = d_i - d_j \ge 0$ olur. $v_1$, $B$ içindedir ve $A$ içinde değildir. $B$'nin $A$ dışında bir elemanı varken, en az $B$ kadar elemanı olan bir $A$ kümesi $B$'nin alt kümesi olamaz. Bu yüzden bir $w \in A \setminus B$ köşesi vardır: $v_i$'ye komşudur, $v_j$'ye komşu değildir ve $v_1$'den ve $v_j$'den farklıdır.

Şimdi $v_1 v_j$ ve $v_i w$ ayrıtlarını kaldırın, $v_1 v_i$ ve $v_j w$ ayrıtlarını ekleyin. İki yeni ayrıt önceden ayrıt değildi, bu yüzden sonuç bir çizgedir. $v_1, v_i, v_j, w$ köşelerinin her biri bir ayrıt kaybeder ve bir ayrıt kazanır, bu yüzden bütün dereceler aynı kalır. Ama $v_1$'in artık $S$ içinde bir komşusu daha vardır. Bu, $G$'nin seçimiyle çelişir. Demek ki $N(v_1) = S$ olur ve $v_1$ ile ayrıtları atılarak elde edilen $G - v_1$ çizgesinin derece dizisi, sıralandıktan sonra $d'$ olur.
:::

::: lean thm:graph-havel-hakimi
:::

Teorem bir algoritmaya dönüşür. Listeyi sıralayın, ilk terimi, yani $k$'yi atın, sonraki $k$ terimin her birinden 1 çıkarın ve tekrarlayın. Sıfırlardan oluşan bir listeye ulaşırsak liste çizgeseldir. Bir terim negatif olursa ya da $k$ kalan terim sayısından büyük olursa çizgesel değildir.

::: algorithm alg:havel-hakimi (Bir liste çizgesel midir?)
1. tekrarlayın:
2. $\quad$ listeyi büyükten küçüğe sıralayın
3. $\quad$ liste boşsa ya da ilk terimi 0 ise durun: liste çizgeseldir
4. $\quad$ ilk terimi, yani $k$'yi atın; $k$'den az terim kaldıysa durun: çizgesel değil
5. $\quad$ ilk $k$ terimin her birinden 1 çıkarın; biri negatif olursa durun: çizgesel değil
:::

::: lean alg:havel-hakimi
:::

```go file=examples/D1/havelhakimi/havelhakimi.go region=havel-hakimi
for {
    sort.Sort(sort.Reverse(sort.IntSlice(d))) // the largest degree first
    if len(d) == 0 || d[0] == 0 {
        return true // no degree is left: the graph with no edges
    }
    k := d[0]
    d = d[1:] // take away a vertex of the largest degree k
    if k > len(d) {
        return false // too few other vertices
    }
    for i := 0; i < k; i++ {
        d[i]-- // join it to the k vertices of the next largest degrees
        if d[i] < 0 {
            return false
        }
    }
}
```

::: example ex:graph-hh-run (İki çalıştırma)
$(3, 3, 2, 2, 2)$ listesini alın. 3'ü atın ve sonraki üç terimin her birinden 1 çıkarın: $(2, 1, 1, 2)$, sıralanmış hâli $(2, 2, 1, 1)$. 2'yi atın: $(1, 0, 1)$, sıralanmış hâli $(1, 1, 0)$. 1'i atın: $(0, 0)$. Hepsi sıfır, yani liste çizgeseldir. Şimdi $(4, 4, 4, 1, 1)$ listesini alın. 4'ü atın: $(3, 3, 0, 0)$. 3'ü atın: üç terim 1 kaybetmelidir ve bunlardan ikisi 0'dır, bu yüzden bu ikisi $-1$ olur. Liste çizgesel değildir.
:::

`examples/D1/havelhakimi` içindeki `Realize` fonksiyonu aynı adımları izler ama köşelerin adlarını tutar. Her adım, çıkarılan köşeyi 1 kaybeden $k$ köşeye bağlayan ayrıtları ekler, bu yüzden ispatın ilk parçası çizgeyi kurar. Testler cevabı $n \le 6$ için bütün çizgelerin bir listesiyle, $n \le 9$ için de @exr:graph-erdos-gallai alıştırmasındaki Erdős-Gallai sınamasıyla karşılaştırır.

::: pitfall pit:graph-sort-each-step (Her adımda sıralayın)
Teorem, derecesi en büyük olan bir köşeyi atar ve ondan sonraki en büyük dereceleri düşürür. Bir adımdan sonra liste, yukarıdaki $(2, 1, 1, 2)$ gibi, sıradan çıkmış olabilir ve yeniden sıralanmalıdır. Yanlış terimleri düşürmek, çizgesel bir listeyi çizgesel olmayan bir listeye çevirebilir.
:::

::: check chk:graph-handshake
1. Bir çizgenin dereceleri $4, 3, 3, 2, 2, 2$'dir. Kaç ayrıtı vardır?
2. 3 dereceli 5 köşesi ve 2 dereceli birkaç köşesi olan bir çizge var mıdır?
3. @alg:havel-hakimi algoritmasını $(3, 3, 3, 3)$ ve $(3, 3, 1, 1)$ üzerinde çalıştırın.
:::

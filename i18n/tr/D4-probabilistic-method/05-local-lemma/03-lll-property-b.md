---
title: "Hiperçizgeler ve k-SAT"
source: content/D4-probabilistic-method/05-local-lemma/03-lll-property-b.md
source_hash: "73b70df8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, ayrıt sayısı $2^{k - 1}$'den küçük olan $k$-düzgün bir hiperçizgenin [[property-b|B özelliği]] olduğunu gösterdi (@thm:fmm-property-b-lower). Yerel lemma ayrıtların sayısına hiçbir sınır koymaz. Yalnızca her ayrıtın az sayıda başka ayrıtla kesişmesini ister.

## B özelliği

::: theorem thm:lll-property-b (Az kesişmeden B özelliği) {lean="none: rests on cor:lll-symmetric"}
$k \ge 2$ olsun ve $H$, her ayrıtı en çok $d$ başka ayrıtla kesişen sonlu bir $k$-düzgün hiperçizge olsun. Şu eşitsizlik geçerliyse:
$$ e (d + 1) \le 2^{k - 1} , $$ {#eq:lll-property-b}
$H$'nin B özelliği vardır.
:::

::: proof
Her köşeyi iki renkten birine, bağımsız olarak ve düzgün dağılımla boyayın. Bir $E$ ayrıtı için $A_E$, $E$'nin [[monochromatic|tek renkli]] olması olayı olsun. O zaman $\mathbb{P}(A_E) = 2 \cdot 2^{-k} = 2^{1 - k}$ olur. $A_E$ olayını $E$'nin köşelerinin renkleri belirler. @lem:lll-variables gereğince, ayrıtları kesişen iki olayı birleştiren çizge olayların bir bağımlılık çizgesidir ve dereceleri en çok $d$'dir. Şimdi @eq:lll-property-b, $p = 2^{1 - k}$ ile @eq:lll-symmetric koşuludur ve @cor:lll-symmetric, hiçbir ayrıtın tek renkli olmadığı bir boyama verir.
:::

$k = 10$ için koşul $d \le 2^9/e - 1 \approx 187.4$ değerlerine izin verir; demek ki ayrıtların sayısı ne olursa olsun her ayrıt 187 başka ayrıtla kesişebilir. Her köşe en çok $\Delta$ ayrıttaysa bir ayrıt en çok $k(\Delta - 1)$ başka ayrıtla kesişir ve teorem, $\Delta$ yaklaşık $2^{k - 1}/(ek)$ olduğunda uygulanır (@exr:lll-property-b-degree).

Küçük $k$ için, iyi bir boyama var olduğu hâlde koşul sağlanmayabilir. @ex:lll-ring örneğinin halkasında $k = 4$ ve $d = 2$'dir ve $3e \approx 8.15 > 8$ olur. Genel lemma, @ex:lll-ring-weights örneğindeki ağırlıklarla halkayı kapsar. @prop:fmm-m3 önermesindeki Fano düzleminde $k = 3$ ve $d = 6$'dır ve $7e \approx 19.0 > 4$ olur; bu düzlemin B özelliği yoktur, dolayısıyla lemmanın hiçbir biçimi ona uygulanamaz.

İspat, boyamayı bulmanın bir yolunu vermez. Aşağıdaki arama, kötü ayrıt kalmayana kadar, kötü bir ayrıttaki renkleri yeniden çeker. @thm:lll-moser-tardos, @eq:lll-property-b altında aramanın durduğunu ve $m$ ayrıtlı ve $d \ge 1$ olan bir hiperçizge için yeniden örneklemelerin beklenen sayısının en çok $m/d$ olduğunu gösterir.

::: algorithm alg:lll-hypergraph-coloring (Bir hiperçizgeyi yeniden örneklemeyle boyama)
1. her köşeyi 0'a ya da 1'e, bağımsız olarak ve düzgün dağılımla boyayın
2. tek renkli bir ayrıt olduğu sürece, sabit bir sırada böyle ilk ayrıtı alın ve onun $k$ köşesini bağımsız olarak ve düzgün dağılımla yeniden boyayın
3. boyamayı döndürün
:::

`ColorHypergraph` programı her ayrıt için bir olay oluşturur ve listeyi, @alg:lll-resample algoritmasının genel döngüsü olan `Resample` fonksiyonuna geçirir. Her olayın kapanışı (closure) kendi `f` ayrıtını tutar.

```go file=examples/D4/locallemma/locallemma.go region=hypergraph
events := make([]Event, len(edges))
for i, f := range edges {
    events[i] = Event{Vars: f, Holds: func(x []int) bool { return Monochromatic(f, x) }}
}
return Resample(n, 2, events, maxSteps, rng)
```

## Formülleri sağlamak

Bir $k$-SAT formülünde $x_1, \dots, x_n$ Boole değişkenleri ve bir tümceler listesi vardır. Her tümce, $k$ farklı değişken üzerindeki $k$ literalin “veya”sıdır; burada bir literal, bir $x_j$ değişkeni ya da onun $\neg x_j$ değillemesidir. Değişkenlere 0 ve 1 değerlerinin bir ataması, her tümcenin doğru bir literali olduğunda formülü sağlar. Bir tümceyi, değişkenlerinin $2^k$ atamasından tek bir tanesi ihlal eder.

::: theorem thm:lll-ksat (Sağlanabilir formüller) {lean="none: rests on cor:lll-symmetric"}
$k \ge 2$ olsun. Bir $k$-SAT formülünün her tümcesinin en çok $d$ başka tümceyle ortak değişkeni varsa ve
$$ e (d + 1) \le 2^{k} , $$ {#eq:lll-ksat}
ise formül sağlanabilirdir.
:::

::: proof
Her değişkene 0 ya da 1 değerini, bağımsız olarak ve düzgün dağılımla verin. Bir $C$ tümcesi için $A_C$, $C$'nin ihlal edilmesi olayı olsun. $C$'nin $k$ değişkeninin yalnızca bir ataması onu ihlal eder, bu yüzden $\mathbb{P}(A_C) = 2^{-k}$ olur. $A_C$ olayını $C$'nin değişkenleri belirler. @lem:lll-variables gereğince, tümceleri ortak bir değişken içeren iki olayı birleştiren çizge, olayların bir bağımlılık çizgesidir. Bu çizgenin dereceleri en çok $d$'dir ve @eq:lll-ksat, $p = 2^{-k}$ ile @eq:lll-symmetric koşuludur. @cor:lll-symmetric gereğince hiçbir tümceyi ihlal etmeyen bir atama vardır.
:::

$m < 2^k$ tümceli bir formül birleşim sınırı gereğince sağlanabilirdir, çünkü ihlal edilen tümcelerin beklenen sayısı $m 2^{-k} < 1$'dir. @thm:lll-ksat herhangi bir sayıda tümceye izin verir. Onun koşulu, her değişken en çok $2^k/(ek)$ tümcede bulunduğunda sağlanır (@exr:lll-ksat-variable-degree).

::: example ex:lll-ksat-small (Bir 4-SAT formülü)
@fig:lll-ksat içindeki formülün 10 değişkeni ve 4'er literalli 6 tümcesi vardır. Her tümcenin en çok $d = 4$ başka tümceyle ortak değişkeni vardır ve $e \cdot 5 = 13.6 \le 16$'dır, bu yüzden @thm:lll-ksat uygulanır. $x_C = 1/5$ ağırlıklarıyla @eq:lll-general sağlanır, çünkü $2^{-4} = 0.0625 \le \frac{1}{5} (4/5)^4 \approx 0.082$'dir. Demek ki @eq:lll-product gereğince 1024 atamanın en az $0.8^6 \approx 0.262$'si, yani en az 269'u formülü sağlar. Bütün atamaların sayımı 664 verir.
:::

::: figure fig:lll-ksat {fig=d4-lll-ksat width=1}
Değişkenleri $x_1, \dots, x_{10}$ ve 6 tümcesi $C_1, \dots, C_6$ olan bir 4-SAT formülü, iki parçalı bir çizge olarak çizilmiş. Her tümce 4 değişkeninin her birine, $x_j$ literali için düz çizgiyle, $\neg x_j$ için kesikli çizgiyle bağlanmıştır. Her tümcenin en çok $d = 4$ başka tümceyle ortak değişkeni vardır ve $e \cdot 2^{-4} (d + 1) \approx 0.85 \le 1$'dir. $2^{10} = 1024$ atamadan 664'ü formülü sağlar.
:::

@alg:lll-hypergraph-coloring araması formüller için de işler.

::: algorithm alg:lll-ksat (Bir formülü yeniden örneklemeyle sağlama)
1. her değişkene 0 ya da 1 değerini, bağımsız olarak ve düzgün dağılımla verin
2. ihlal edilen bir tümce olduğu sürece, böyle ilk tümceyi alın ve onun $k$ değişkenine bağımsız olarak ve düzgün dağılımla yeni değerler verin
3. atamayı döndürün
:::

Programda bir `Literal`, işaretli bir değişkendir ve `Violated`, bir tümcenin bütün literallerinin yanlış olup olmadığını test eder.

```go file=examples/D4/locallemma/locallemma.go region=ksat
events := make([]Event, len(clauses))
for i, c := range clauses {
    vars := make([]int, len(c))
    for j, l := range c {
        vars[j] = l.Var
    }
    events[i] = Event{Vars: vars, Holds: func(x []int) bool { return Violated(c, x) }}
}
return Resample(n, 2, events, maxSteps, rng)
```

## Mantıkta sağlanabilirlik {#sec:lll-link-f2 link=F2}

F2, bir formülü [[conjunctive-normal-form|konjonktif normal biçimde]], her biri [[literal|literallerin]] “veya”sı olan [[clause|tümcelerin]] “ve”si olarak yazar. Formülü doğru yapan bir [[truth-assignment|doğruluk ataması]] varsa formül [[satisfiable-formula|sağlanabilirdir]]. @thm:lll-ksat, yalnızca tümcelerin nasıl örtüştüğüne bakan bir sağlanabilirlik testidir. Literallerin işaretlerine bakmaz.

## Zor ve kolay formüller {#sec:lll-link-d12 link=D12}

D12, [[cnf-sat|CNF-SAT]] ve [[three-sat|3-SAT]] problemlerinin NP-tam olduğunu ispatlar, dolayısıyla bütün formüller için hızlı bir algoritma bilinmemektedir. @alg:lll-ksat, @thm:lll-ksat teoreminin formülleri üzerinde hızlıdır: $m$ tümce ve $d \ge 1$ için yeniden örneklemelerin beklenen sayısı en çok $m/d$'dir. $k = 3$ için teorem $d \le 1$ olmasını ister ve böyle formüller zaten kolaydır (@exr:lll-3sat-dependencies).

::: check chk:lll-property-b
1. $k = 6$ için @thm:lll-property-b teoreminin izin verdiği en büyük $d$ kaçtır?
2. Farklı değişkenler üzerinde $k$ literali olan bir tümcenin ihlal edilme olasılığı neden tam olarak $2^{-k}$'dir? Bir tümce hem $x_1$'i hem de $\neg x_1$'i içeriyorsa ne değişir?
3. $5$-düzgün bir hiperçizgenin 1000 ayrıtı vardır ve her ayrıt en çok 4 başka ayrıtla kesişir. @thm:fmm-property-b-lower ve @thm:lll-property-b teoremlerinden hangisi onun B özelliği olduğunu gösterir?
:::

---
title: Üç renkle boyama
source: content/D12-algorithms/12-cook-levin/05-ckl-colouring.md
source_hash: "bba2bff6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Problem

Sabit bir $k$ için $k$ renkli **boyama problemi** (colouring problem), yani $k$-COLOURING, bir çizgenin $k$ renkle bir [[coloring|boyaması]] olup olmadığını sorar (@def:coloring). $k = 2$ için problem P içindedir: bir çizgenin iki renkle boyaması ancak ve ancak çizge iki parçalı ise vardır (@def:bipartite-graph) ve genişlik öncelikli arama bunu D1'in gösterdiği gibi $O(n + m)$ adımda test eder. $k = 3$ için problem NP-tamdır. 3-SAT'tan indirgeme, üç tür düzenekten bir çizge kurar.

1. Palet, köşeleri $T$, $F$ ve $B$ olan bir üçgendir. Üç köşe üç farklı renk alır ve renkleri bu köşelerin adıyla anarız: doğru, yanlış ve taban.
2. Her $x_i$ değişkeninin iki köşesi vardır: $x_i$ ve $\neg x_i$. Bu köşeler birbirine ve $B$'ye bağlıdır. Böylece biri $T$'nin rengini, öbürü $F$'nin rengini alır.
3. “Veya” düzeneği $a$ ve $b$ köşelerini alır. Bir $p$, $q$, $r$ üçgeni ile $ap$ ve $bq$ ayrıtlarını ekler ve çıktısı $r$'dir. Her $(\ell_1 \vee \ell_2 \vee \ell_3)$ tümcesi arka arkaya iki “veya” düzeneği alır: ilki $\ell_1$ ve $\ell_2$ üzerinde, ikincisi ilkinin çıktısı ve $\ell_3$ üzerindedir. Son çıktı $F$'ye ve $B$'ye bağlanır.

@fig:ckl-colouring içindeki resim bir tümce için düzenekleri gösterir. $n$ değişkenli ve $m$ tümceli çizgenin $3 + 2n + 6m$ köşesi vardır.

::: figure fig:ckl-colouring {fig=d12-ckl-colouring width=0.95}
$C_1 = (x_1 \vee \neg x_2 \vee x_3)$ tümcesi için çizge. Palet üçgeni en üsttedir ve her değişkenin $B$'ye bağlı bir köşe çifti vardır. Literallerin altındaki iki “veya” üçgeni çıktıya götürür. Kesikli ayrıtlar çıktıyı $F$'ye ve $B$'ye bağlar, bu yüzden çıktı $T$'nin rengini almak zorundadır. Renkler $x_1 = x_2 = 1$ ve $x_3 = 0$ atamasından gelir.
:::

::: lemma lem:ckl-or-gadget (“Veya” düzeneği)
$T$, $F$ ve $B$'nin üç rengiyle bir boyama alın.

1. $a$ ile $b$'nin ikisi de $F$'nin rengindeyse $r$ de $F$'nin rengindedir.
2. $a$ ve $b$'nin renkleri $\{T, F\}$ içinde olsun ve en az biri $T$'nin rengini taşısın. O zaman $a$ ve $b$'nin renkleri, $r$'nin $T$'nin rengini aldığı bir düzenek boyamasına genişler.
:::

::: proof
1. $p$ ve $q$ köşeleri $a$ ve $b$'ye bağlıdır, bu yüzden hiçbiri $F$'nin rengini almaz. İkisi birbirinden farklıdır, dolayısıyla $T$ ve $B$'nin renklerini alırlar ve $r$ üçüncü rengi, yani $F$'nin rengini alır.
2. $a$ $T$'nin rengindeyse $p$'ye $F$'nin rengini, $q$'ya $B$'nin rengini ve $r$'ye $T$'nin rengini verin. $b$, $B$ renginde olmadığı için $bq$ ayrıtı sorun çıkarmaz. $b$ $T$'nin rengindeyse $p$ ile $q$'nun rollerini değiştirin.
:::

::: lean lem:ckl-or-gadget
:::

## İndirgeme

::: theorem thm:ckl-colouring (Üç renkle boyama NP-tamdır) {lean="none: the proof needs the NP-completeness of 3-SAT, which this library has not stated yet"}
3-COLOURING NP-tamdır ve her $k \ge 3$ için $k$-COLOURING de NP-tamdır.
:::

::: proof
Bir boyama, doğrulayıcının ayrıt ayrıt kontrol ettiği bir sertifikadır, bu yüzden $k$-COLOURING NP içindedir. $G$, 3-SAT'ın bir $\varphi$ formülü için yukarıdaki çizge olsun. Çizge $O(n + m)$ zamanda kurulur.

Bir atama $\varphi$'yi sağlasın. Paleti boyayın, her doğru literale $T$'nin rengini, her yanlış literale $F$'nin rengini verin. Çiftlerin ayrıtları ve $B$'ye giden ayrıtlar sorunsuzdur. Bir tümce alın. $\ell_1$ ya da $\ell_2$ doğruysa @lem:ckl-or-gadget lemmasının 2. maddesi gereğince ilk düzeneğin çıktısı $T$ renklidir ve yine 2. madde gereğince ikincisinin çıktısı da öyledir. $\ell_1$ ve $\ell_2$ yanlışsa ilk düzenekte $p$ ve $q$'nun renkleri 1. maddedeki gibi zorunludur ve çıktısı $F$'nin rengindedir. O zaman $\ell_3$ doğrudur ve 2. madde gereğince ikinci düzeneğin çıktısı $T$ renklidir. Çıktı $T$ renkli olduğundan $F$'ye ve $B$'ye giden ayrıtları sorunsuzdur.

Tersine, $G$'nin üç renkle bir boyamasını alın ve renkleri paletin köşelerinin adıyla anın. Her literal köşesi $B$'ye bağlıdır, bu yüzden $T$ ya da $F$'nin rengindedir ve bir değişkenin iki köşesi birbirinden farklıdır. $x_i$ köşesi $T$'nin rengindeyse $x_i$'yi doğru yapın. Bir tümcenin üç yanlış literali olduğunu varsayın. @lem:ckl-or-gadget lemmasının 1. maddesi ilk çıktıya $F$'nin rengini verir, sonra ikinci çıktıya da verir. Ama son çıktı $F$'ye bağlıdır. Bu çelişki, her tümcenin doğru bir literali olduğunu gösterir, yani $\varphi$ sağlanabilirdir.

$k > 3$ için, birbirine ve bir $H$ çizgesinin bütün köşelerine bağlı $k - 3$ yeni köşe ekleyin. Yeni çizgenin $k$ renkle boyaması ancak ve ancak $H$'nin üç renkle boyaması varsa vardır, çünkü yeni köşeler, $H$'nin hiçbir köşesinin kullanamayacağı $k - 3$ rengi kullanır.
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-colouring
const T, F, B = 0, 1, 2 // the palette triangle: true, false, base
n, m := f.N, len(f.Clauses)
g := np.NewGraph(3+2*n+6*m, nil)
join := func(u, v int) { g[u][v], g[v][u] = true, true }
lit := func(l int) int { return 3 + l } // the vertex of the literal l
join(T, F)
join(T, B)
join(F, B)
for i := range n {
    join(lit(Pos(i)), lit(Neg(i)))
    join(lit(Pos(i)), B)
    join(lit(Neg(i)), B)
}
// or joins a and b to two corners of a new triangle and returns its third corner
next := 3 + 2*n
or := func(a, b int) int {
    p, q, r := next, next+1, next+2
    next += 3
    join(p, q)
    join(p, r)
    join(q, r)
    join(a, p)
    join(b, q)
    return r
}
for _, c := range f.Clauses {
    out := or(or(lit(c[0]), lit(c[1])), lit(c[2]))
    join(out, F)
    join(out, B) // so out must have the colour of T
}
return g
```

Testler, çizge üzerinde geri izleme ile yapılan bir arama olan `Colourable` ile formül üzerindeki `DPLL`'yi, 3 ya da 4 değişkenli 400 rastgele 3-SAT formülü için karşılaştırır. Karp'ın makalesi 3-SAT'ı, $n$ değişken için $n + 1$ renkli kromatik sayıya indirgedi, yani renk sayısı formülle birlikte büyüyordu [@karp1972]. L. Stockmeyer 1973'te üç rengin düzlemsel çizgeler için bile zaten zor olduğunu ispatladı [@stockmeyer1973] ve @exr:ckl-planar, kesişmeler için bir düzeneğin bu sonucu nasıl verdiğini gösterir. M. R. Garey, D. S. Johnson ve L. Stockmeyer 1976'da bu türden başka indirgemeler verdi [@garey1976]. Yukarıdaki düzenekler, ispatın ders kitaplarında yaygın olan biçimidir [@kleinberg2006]. Düzlemsel çizgeler için dört renk her zaman yeter, bu yüzden orada 4-COLOURING aşikârdır, 3-COLOURING ise zordur.

Demek ki kromatik sayıyı (@def:chromatic-number) hesaplamak zordur: “$\chi(G) \le 3$ mü?” sorusu NP-tamdır. İki renkten üç renge geçiş, 2-SAT'tan 3-SAT'a geçişi tekrarlar.

::: check chk:ckl-colouring
1. Literal köşeleri neden $B$'ye bağlıdır?
2. “Veya” düzeneğinde $a$, $B$'nin rengini, $b$ de $F$'nin rengini alsın. $r$ hangi renkleri alabilir?
3. Çalışılan örnek (@ex:ckl-running) için çizgenin köşe sayısını bulun.
:::

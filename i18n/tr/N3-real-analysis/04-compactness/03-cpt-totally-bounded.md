---
title: Tümüyle sınırlı kümeler
source: content/N3-real-analysis/04-compactness/03-cpt-totally-bounded.md
source_hash: "fd7cf589"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınırlı bir küme bir yuvarın içinde yer alır. $\mathbb{R}^m$ içinde sınırlı bir küme, her $\varepsilon > 0$ için yarıçapı $\varepsilon$ olan sonlu sayıda yuvarın da içinde yer alır, çünkü bir küp küçük küplere bölünebilir. $\ell^2$ uzayının birim yuvarında bu doğru değildir. $\mathbb{R}^m$ içinde geçerli olan bu daha güçlü özellik bu kısmın konusudur.

::: definition def:cpt-epsilon-net (ε-ağı)
$A$, bir $X$ metrik uzayının alt kümesi olsun ve $\varepsilon > 0$ olsun. $A$'nın her noktası $S$ kümesinin bir noktasına $\varepsilon$'dan küçük uzaklıkta ise $S \subseteq X$ kümesine $A$'nın bir **ε-ağı** (ε-net) denir. Başka bir deyişle, $A \subseteq \bigcup_{s \in S} B(s, \varepsilon)$ olur.
:::

::: lean def:cpt-epsilon-net
:::

::: definition def:cpt-totally-bounded (Tümüyle sınırlı küme)
Bir metrik uzayın bir $A$ alt kümesinin her $\varepsilon > 0$ için sonlu bir $\varepsilon$-ağı varsa $A$'ya **tümüyle sınırlı** (totally bounded) denir.
:::

::: lean def:cpt-totally-bounded
:::

Bir $\varepsilon$-ağının noktaları $A$'nın dışında da olabilir. Bu sayede, tümüyle sınırlı bir kümenin alt kümesinin de tümüyle sınırlı olduğu açıkça görülür, çünkü daha büyük kümenin bir $\varepsilon$-ağı daha küçük kümenin de bir $\varepsilon$-ağıdır. Aşağıdaki ispatlarda çoğu zaman noktaların $A$'nın içinde olmasını isteriz. Sonraki önerme, bunun bize yalnızca 2 çarpanına mal olduğunu gösterir.

::: proposition prop:cpt-net-inside (Kümenin noktalarından oluşan ağlar)
$A$'nın $n$ noktalı sonlu bir $\varepsilon$-ağı varsa $A$'nın en çok $n$ noktalı ve bütün noktaları $A$'ya ait olan bir $2\varepsilon$-ağı vardır. Dolayısıyla bir $A$ kümesi, ancak ve ancak her $\varepsilon > 0$ için $A$'nın noktalarından oluşan sonlu bir $\varepsilon$-ağı varsa tümüyle sınırlıdır.
:::

::: proof
$S$, $A$'nın $n$ noktalı bir $\varepsilon$-ağı olsun. $B(s, \varepsilon)$ yuvarı $A$ ile kesişen her $s \in S$ için bir $a_s \in A \cap B(s, \varepsilon)$ noktası seçin. Her $x \in A$ bir $B(s, \varepsilon)$ içinde yer alır ve o zaman $d(x, a_s) \le d(x, s) + d(s, a_s) < 2\varepsilon$ olur. Böylece $a_s$ noktaları $A$'nın bir $2\varepsilon$-ağını oluşturur.
:::

::: lean prop:cpt-net-inside
:::

Bir $A$ kümesi ve $\varepsilon > 0$ için, $A$'nın noktalarından oluşan bir $\varepsilon$-ağının en az nokta sayısına [örtü sayısı]{.idx} $N(A, \varepsilon)$ denir. Bu sayı, ancak ve ancak $A$ tümüyle sınırlı ise her $\varepsilon$ için sonludur ve $\varepsilon$ küçüldükçe büyür. $[0, 1]$ aralığında, noktalar iyi seçildiğinde, $n$ noktanın çevresindeki $2\varepsilon$ uzunluklu açık aralıklar ancak ve ancak $2\varepsilon n > 1$ ise $[0, 1]$ aralığını örter. Dolayısıyla $N([0, 1], \varepsilon) = \lfloor 1/(2\varepsilon) \rfloor + 1$ olur. @fig:cpt-epsilon-net içindeki ağ, @prop:cpt-net-inside önermesinin izin verdiği gibi, kümenin kendi noktalarından oluşur.

::: figure fig:cpt-epsilon-net {fig=n3-cpt-epsilon-net width=0.7}
Düzlemde bir $K$ hilali ve onun bir $\varepsilon$-ağı. $\varepsilon$ yarıçapı solda işaretlenmiştir. Ağın noktaları $K$ içindedir ve bu noktaların çevresindeki $\varepsilon$ yarıçaplı açık diskler $K$'yi örter. Ağın herhangi iki noktası en az $\varepsilon$ uzaklıktadır, çünkü onları @alg:cpt-greedy-net algoritmasının açgözlü yöntemi seçmiştir.
:::

## Sınırlı ve tümüyle sınırlı

Tümüyle sınırlı bir $A$ kümesi sınırlıdır. $A$'nın sonlu bir $\{ s_1, \dots, s_n \}$ $1$-ağını alın. $A$'nın her noktasının bir $s_i$ noktasına uzaklığı $1$'den küçüktür, dolayısıyla $A$, $s_1$ çevresindeki $1 + \max_i d(s_1, s_i)$ yarıçaplı yuvarın içinde yer alır. $\mathbb{R}^m$ içinde bunun karşıtı da doğrudur.

::: proposition prop:cpt-rm-totally-bounded ($\mathbb{R}^m$ içindeki sınırlı kümeler)
$\mathbb{R}^m$ içindeki her sınırlı alt küme, $d_1$, $d_2$ ve $d_\infty$ metriklerinden herhangi biriyle, tümüyle sınırlıdır.
:::

::: proof
$A$ sınırlı olsun, yani $A$ bir $[-R, R]^m$ küpünün içinde yer alsın. $\varepsilon > 0$ alın, $h = \varepsilon / m$ olsun ve $G$, koordinatları $[-R - h, R + h]$ içinde $h$'nin tam sayı katları olan noktaların kümesi olsun. Bu küme sonludur. Her koordinatı $h$'nin en yakın katına yuvarlayarak, her $x \in A$ için, her $j$ için $|x_j - g_j| \le h/2$ olan bir $g \in G$ noktası bulunur. O zaman $d_\infty(x, g) \le d_2(x, g) \le d_1(x, g) \le mh/2 < \varepsilon$ olur. Böylece $G$, üç metriğin her biri için $A$'nın sonlu bir $\varepsilon$-ağıdır.
:::

::: lean prop:cpt-rm-totally-bounded
:::

Sonsuz boyutta sınırlı kümelerin tümüyle sınırlı olması gerekmez.

::: example ex:cpt-l2-ball-not-tb ($\ell^2$ uzayının birim yuvarı)
$\ell^2$ uzayının kapalı birim yuvarı $e^{(n)}$ birim vektörlerini içerir ve $m \ne n$ için $d_2(e^{(m)}, e^{(n)}) = \sqrt 2$ olur (@fig:cpt-l2-unit-vectors). Bir $B(s, \sqrt 2 / 2)$ yuvarı bunlardan en çok birini içerir, çünkü yuvarın iki noktası arasındaki uzaklık $\sqrt 2$'den küçüktür. Bu yüzden sonlu sayıda böyle yuvar, $e^{(n)}$ vektörlerinden yalnızca sonlu sayıda tanesini içerir ve birim yuvarı örtmez. $\ell^2$ uzayının kapalı birim yuvarı sınırlıdır ama tümüyle sınırlı değildir. Ayrık sonsuz bir uzay başka bir örnektir: sınırlıdır ve yarıçapı $\tfrac12$ olan yuvarlar tek noktalardır.
:::

::: figure fig:cpt-l2-unit-vectors {fig=n3-cpt-l2-unit-vectors width=0.6}
$\ell^2$ uzayının ilk üç birim vektörü $e^{(1)}$, $e^{(2)}$ ve $e^{(3)}$, üç boyutta çizilmiştir. Her birinin uzunluğu $1$'dir ve herhangi ikisi arasındaki uzaklık $\sqrt 2$'dir. Aynısı sonsuz sayıdaki bütün birim vektörler için geçerlidir, bu yüzden yarıçapı $\sqrt 2/2$ olan yuvarlardan oluşan hiçbir sonlu aile onları örtmez.
:::

## Açgözlü bir ağ

Sonlu bir nokta kümesinin her zaman bir $\varepsilon$-ağı vardır: kendisi. Küçük bir ağ bulmak için bir bilgisayar noktaları bir kez gözden geçirebilir ve bir noktayı yalnızca o âna kadar tutulan noktalardan uzaksa tutabilir.

::: algorithm alg:cpt-greedy-net (Açgözlü bir ε-ağı)
1. girdi: bir metrik uzayın $p_1, \dots, p_n$ noktaları ve bir $\varepsilon > 0$ sayısı
2. $S = \emptyset$ olsun
3. $i = 1, 2, \dots, n$ için:
4. | her $s \in S$ için $d(p_i, s) \ge \varepsilon$ ise $p_i$'yi $S$'ye ekleyin
5. $S$'yi döndürün
:::

::: proposition prop:cpt-greedy-net (Açgözlü ağ en küçüğe yakındır)
$A = \{ p_1, \dots, p_n \}$ olsun ve $S$, @alg:cpt-greedy-net algoritmasının çıktısı olsun. O zaman $S$, $A$'nın noktalarından oluşan bir $\varepsilon$-ağıdır, $S$'nin herhangi iki noktası en az $\varepsilon$ uzaklıktadır ve
$$ N(A, \varepsilon) \le |S| \le N(A, \varepsilon/2) . $$ {#eq:cpt-greedy-bound}
:::

::: proof
Her $p_i$ noktası ya $S$'ye eklenir ya da $S$'de zaten bulunan bir $s$ için $d(p_i, s) < \varepsilon$ olduğundan eklenmez. Her iki durumda da $S$'nin bir noktasına $\varepsilon$'dan küçük uzaklıktadır. Bir nokta eklendiğinde, $S$'nin önceki her noktasından en az $\varepsilon$ uzaktadır. Bu, ilk iki iddiayı ispatlar. @eq:cpt-greedy-bound içindeki sol eşitsizlik de $N(A, \varepsilon)$ tanımından çıkar.

Sağ eşitsizlik için, $T \subseteq A$, $A$'nın $N(A, \varepsilon/2)$ noktalı bir $(\varepsilon/2)$-ağı olsun. Her $s \in S$ noktası, bir $t \in T$ için bir $B(t, \varepsilon/2)$ yuvarında yer alır. $S$'nin iki farklı noktası aynı yuvarda yer alamaz, çünkü aralarındaki uzaklık $\varepsilon$'dan küçük olurdu. Bu yüzden her $s$ için böyle bir $t$ seçmek $S$'den $T$'ye birebir bir dönüşüm verir ve $|S| \le |T|$ olur.
:::

Bu bölümün Go paketi, herhangi bir uzaklık fonksiyonuyla herhangi bir türdeki noktalar için çalışır. Bir noktanın tutulup tutulmayacağına karar veren döngü gövdesi şudur:

```go file=examples/N3/cover/cover.go region=greedy
far := true
for _, j := range net {
    if d(x, pts[j]) < eps {
        far = false // x is covered by the ball about pts[j]
        break
    }
}
if far {
    net = append(net, i) // x starts a new ball
}
```

Testler yöntemi $[0, 1]$ aralığındaki eşit aralıklı 1001 nokta üzerinde çalıştırır. $\varepsilon = \tfrac12$ için $0$, $\tfrac12$ ve $1$ olmak üzere üç noktayı tutar. Oysa $\tfrac14$ ve $\tfrac34$ noktaları zaten bir $\tfrac12$-ağı oluşturur, yani $N([0, 1], \tfrac12) = 2$ olur. $\varepsilon = 0.1$ için birbirinden yaklaşık $0.1$ uzaklıkta on nokta tutar, oysa $N([0, 1], 0.1) = 6$'dır. Yani açgözlü ağ en küçük ağın iki katına yakın olabilir ve @eq:cpt-greedy-bound eşitsizliğindeki çarpan gerçekten ortaya çıkar. $\mathbb{R}^{50}$ içindeki 50 birim vektör üzerinde $\varepsilon = 1.4$ ile yöntem, @ex:cpt-l2-ball-not-tb örneğinin öngördüğü gibi, 50 noktanın hepsini tutar. $\varepsilon = 1.5$ ile ise bir nokta tutar.

Aynı açgözlü seçim, sonlu $\varepsilon$-ağı olmayan sonsuz bir $A$ kümesi için de işe yarar. Herhangi bir $x_1 \in A$ seçin. $x_1, \dots, x_n$ verildiğinde bu noktalar $A$'nın bir $\varepsilon$-ağı değildir, dolayısıyla her $i \le n$ için $d(x_{n+1}, x_i) \ge \varepsilon$ olan bir $x_{n+1} \in A$ vardır. Sonuç, terimlerinin ikişer ikişer uzaklıkları en az $\varepsilon$ olan, $A$ içinde bir dizidir. @sec:cpt-equivalence bu diziyi kullanır.

::: check chk:cpt-totally-bounded
1. $d_\infty$ ve $\varepsilon = \tfrac14$ için $N([0, 1]^2, \varepsilon)$ sayısını bulun.
2. Tümüyle sınırlı bir kümenin kapanışının tümüyle sınırlı olduğunu gösterin.
3. $\mathbb{Z}$, $d(m, n) = |2^{-m} - 2^{-n}|$ metriğiyle tümüyle sınırlı mıdır? Sınırlı mıdır?
:::

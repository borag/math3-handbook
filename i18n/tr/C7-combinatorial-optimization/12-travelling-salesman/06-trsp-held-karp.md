---
title: 1-ağaçlar ve fiyatlar
source: content/C7-combinatorial-optimization/12-travelling-salesman/06-trsp-held-karp.md
source_hash: "7474e1f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesimleri olan bir doğrusal program ağır bir araçtır. Yalnızca kapsayan ağaçlar gerektiren bir sınır var mıdır? Bir ayrıtı eksik bir tur bir kapsayan ağaçtır, dolayısıyla 31 harita için bir sınırdır. Bu, bir ayrıtı boşa harcar. Bir ayrıtı daha olan bir ağaçla daha iyisini yapabiliriz.

## Bir ayrıtı daha olan bir ağaç

Bir kasabayı, diyelim A'yı, çıkarın. Öbür yedi kasaba turun bir yolu üzerindedir ve bu yol, en az bu kasabalar üzerindeki bir en ucuz kapsayan ağaç kadara mal olur. Haritada bu ağacın yolları BE, BH, DE, DG, BC ve CF'dir, toplam 26 km. A kasabası iki ayrıt gerektirir ve en ucuz ikisi AB ve AH'dir, toplam 10 km. Demek ki her tur en az 36 km'dir. Bu, hendeksiz diskler kadar iyidir.

::: definition def:trsp-one-tree (1-ağaç) {lean="none: Mathlib has no one-trees"}
$V$, $n \ge 3$ köşeli bir küme ve $s \in V$ seçilmiş bir köşe, yani *özel köşe* olsun. $V$'nin, $V \setminus \{s\}$ üzerindeki bir kapsayan ağacın ayrıtlarından ve $s$'deki iki ayrıttan oluşan $n$ çiftlik bir kümesine **1-ağaç** (one-tree) denir.
:::

Bir en ucuz 1-ağaç, $V \setminus \{s\}$ üzerindeki bir en ucuz kapsayan ağaç ile $s$'deki en ucuz iki ayrıttır. Bu $O(n^2)$ adım sürer. Bir tur, $s$'nin her seçimi için, her köşedeki derecesi 2 olan bir 1-ağaçtır. Demek ki bir en ucuz 1-ağacın maliyeti en çok $\operatorname{opt}$'tur. Haritada A'dan H'ye özel kasabalar 36, 35, 37, 37, 36, 37, 37 ve 35 sınırlarını verir.

## Kasabaların fiyatları

A için olan 1-ağaçta A'dan H'ye kasabaların dereceleri 2, 4, 2, 2, 2, 1, 1, 2'dir. B kasabası fazla gözde, F ile G ise yeterince gözde değildir. B'yi daha pahalı, F ile G'yi daha ucuz yapalım. Her $v$ köşesine işareti serbest olan bir $p_v$ fiyatı verin ve şu yeni maliyetleri kullanın:
$$ c^p(uv) = c(uv) + p_u + p_v . $$
Bir tura ne olur? Her köşede iki ayrıtı vardır, dolayısıyla maliyeti $2 \sum_v p_v$ kadar büyür. Bu, her tur için aynı sayıdır. *En iyi turlar en iyi turlar olarak kalır.* Ama $v$'deki derecesi $\deg(v)$ olan bir 1-ağaç $\sum_v p_v \deg(v)$ kadar değişir ve dolayısıyla başka bir 1-ağaç en ucuz olabilir. Maliyeti, turlara eklediğimiz kadar azaltıldığında, yeni bir sınırdır:
$$ L(p) = \min_{B} \Bigl( c(B) + \sum_{v} p_v \bigl( \deg_B(v) - 2 \bigr) \Bigr) \ \le \ \operatorname{opt} \qquad \text{bütün fiyatlar için: } p \in \mathbb{R}^V . $$ {#eq:trsp-one-tree-bound}
Burada $B$, özel köşesi $s$ olan bütün 1-ağaçları dolaşır. Eşitsizlik geçerlidir, çünkü her tur $B$'lerden biridir ve onun için bütün $\deg_B(v) - 2$ parantezleri 0'dır.

::: example ex:trsp-six-towns (Altı kasaba için üç yineleme)
Yalnızca C, D, E, F, G, H kasabalarını, Kısım 12.1'deki uzaklıklarıyla ve G özel kasabasıyla alın. İlk ve son yineleme @fig:trsp-one-tree içindedir.

*Yineleme 1.* Bütün fiyatlar 0'dır. C, D, E, F, H üzerindeki en ucuz ağacın ayrıtları DE, EH, CD, CF'dir, toplam $4 + 4 + 5 + 5 = 18$. G'deki en ucuz ayrıtlar GD ve GF'dir, toplam $4 + 6 = 10$. Sınır 28'dir. C'den H'ye dereceler 2, 3, 2, 2, 2, 1'dir.

*Yineleme 2.* D kasabası 1, H ise $-1$ fiyatını alır. Şimdi DE 5'e, CD 6'ya, GD 5'e ve EH 3'e mal olur. Aynı 1-ağaç bir en ucuz 1-ağaçtır ve $5 + 3 + 6 + 5 + 5 + 6 = 30$'a mal olur. Fiyatların toplamı 0'dır, dolayısıyla sınır 30'dur.

*Yineleme 3.* Dereceler aynıdır, dolayısıyla D 2, H ise $-2$ fiyatını alır. Şimdi CD $5 + 2 = 7$'ye mal olur, CH de $9 - 2 = 7$'ye mal olur. İki en ucuz 1-ağaç vardır ve ikisi de 32'ye mal olur. Birinin ayrıtları EH, CF, DE, CH, GD, GF'dir. Bu, C, F, G, D, E, H turudur. Uzunluğu $5 + 6 + 4 + 4 + 4 + 9 = 32$'dir ve sınıra eşittir. Demek ki o bir en iyi turdur.
:::

::: figure fig:trsp-one-tree {fig=c7-trsp-one-tree width=0.95}
G özel kasabasıyla altı kasaba. Bir kasabadaki sayı onun fiyatıdır. (a) Fiyatlar olmadan en ucuz 1-ağaç 28 km'dir. D kasabasının üç, H'nin bir ayrıtı vardır. (b) D'de 2 ve H'de $-2$ fiyatıyla CH ayrıtı CD kadara mal olur. Bir en ucuz 1-ağaç artık 32 km'lik bir turdur.
:::

## En iyi fiyatlar

Sınır ne kadar iyi olabilir? $L$'nin en büyük değerine **Held-Karp sınırı** (Held-Karp bound) denir. Held ve Karp'ın adları, kesin çözüm için bir tabloda da vardır (@thm:dyp-held-karp). Bunlar iki farklı şeydir. Tablo, alt kümeler üzerinde dinamik programlamadır ve üstel zaman gerektirir. Buradaki sınır ise kapsayan ağaçlar ve fiyatlar gerektirir. Tablo 1962'dendir [@held1962], sınır ise 1970 ve 1971 tarihli iki makaledendir [@heldkarp1970; @heldkarp1971].

::: theorem thm:trsp-held-karp (Held ve Karp) {lean="none: needs the spanning tree polytope and the duality theorem for the integer hull"}
$n \ge 3$ olsun, $s$ herhangi bir özel köşe ve $c$ herhangi maliyetler olsun. O zaman
$$ \max_{p \in \mathbb{R}^V} L(p) = \operatorname{sub} . $$
Demek ki Held-Karp sınırı alt tur eleme gevşetmesinin değerine eşittir ve $s$'ye bağlı değildir.
:::

::: proof
*Bir politopun tam sayılı noktaları olarak 1-ağaçlar.* $Q$, şunları sağlayan bütün $x \in \mathbb{R}^E$'lerin kümesi olsun:

- $x(\delta(s)) = 2$ ve $s$'deki her $e$ ayrıtı için $0 \le x_e \le 1$;
- $x$'in $V \setminus \{s\}$'nin çiftlerindeki elemanları, $V \setminus \{s\}$ üzerindeki tam çizgenin kapsayan ağaç politopunun bir noktasını oluşturur.

İki koşul farklı elemanlardan söz eder, dolayısıyla $x$ ancak ve ancak iki parçanın ikisi de köşeyse $Q$'nun bir köşesidir. @thm:spst-tree-polytope gereğince ikinci parçanın köşelerinin elemanları 0 ve 1'dir. Birinci parçada bir elemanın tam sayı olmadığını varsayın. Toplam 2'dir, dolayısıyla kesin olarak 0 ile 1 arasında iki eleman vardır. Aynı küçük sayıyla birini yükseltip öbürünü alçaltın ve bunun tersini de yapın. O zaman nokta iki başka noktanın ortasıdır ve köşe değildir. Demek ki $Q$'nun bütün köşeleri tam sayılıdır ve sınırlı çokyüzlü $Q$ tam sayılıdır. Tam sayılı noktalarının elemanları 0 ve 1'dir. İkinci parçada böyle bir nokta ağaçların bir karışımıdır; sıfırlardan ve birlerden oluşan bir vektör de ancak hepsi ona eşitse böyle vektörlerin bir karışımıdır. Demek ki $Q$'nun tam sayılı noktaları tam olarak 1-ağaçlardır.

*Öbür dereceler için fiyatlar.* @thm:tuni-geoffrion teoremini, $-cx$'in maksimumuyla, bu $Q$ ile ve $v \neq s$ için $x(\delta(v)) = 2$ denklemleriyle uygularız. Bir tur hepsini sağlar, dolayısıyla teoremin varsayımı geçerlidir ve değerler sonludur. Kısıtlar denklemdir, dolayısıyla fiyatların işareti serbesttir. Teoremin fonksiyonu şudur:
$$ \max_{B} \Bigl( - c(B) + \sum_{v \neq s} p_v \bigl( 2 - \deg_B(v) \bigr) \Bigr) = - L(p) . $$
$s$'nin fiyatı orada yoktur ve $L$'de de bir rolü yoktur, çünkü her 1-ağaç için $\deg_B(s) = 2$'dir. Teorem, $-L$'nin en küçük değerine ulaşıldığını söyler. $Q$ tam sayılı olduğundan bu değer doğrusal programın değerine eşittir. Karşıt işaretle:
$$ \max_p L(p) = \min \{cx : x \in Q, \ x(\delta(v)) = 2 \text{ her köşe için: } v \in V\} . $$ {#eq:trsp-held-karp-program}

*Aynı politop.* Geriye, @eq:trsp-held-karp-program eşitliğinin sağ yanındaki $R$ kümesinin alt tur politopu olduğunu göstermek kalır. İki küme de bütün derece denklemlerini sağlar, dolayısıyla @eq:trsp-inside ikisinde de geçerlidir: $2 x(E[U]) + x(\delta(U)) = 2 \lvert U \rvert$.

$x$ alt tur politopunda olsun. $\emptyset \neq U \subsetneq V$ için $x(\delta(U)) \ge 2$'den $x(E[U]) \le \lvert U \rvert - 1$ elde ederiz. $U = \{u, v\}$ için bu, $s$'de gereken $x_{uv} \le 1$'dir. Boş olmayan bütün $U \subseteq V \setminus \{s\}$ için bunlar, $V \setminus \{s\}$ üzerindeki kapsayan ağaç politopunun eşitsizlikleridir. $U = V \setminus \{s\}$ için $x(\delta(U)) = x(\delta(s)) = 2$'dir, dolayısıyla bize gereken $x(E[U]) = \lvert U \rvert - 1$ geçerlidir. Demek ki $x \in R$'dir.

$x \in R$ olsun. O zaman $x \ge 0$'dır. $\emptyset \neq U \subsetneq V$ olsun. $U$ ile $V \setminus U$ kümelerinin kesimi aynıdır, dolayısıyla $s \notin U$ varsayabiliriz. O zaman $x(E[U]) \le \lvert U \rvert - 1$ ve dolayısıyla $x(\delta(U)) = 2 \lvert U \rvert - 2 x(E[U]) \ge 2$'dir. Demek ki $x$ alt tur politopundadır.
:::

Teorem, fiyatlı kapsayan ağaçların doğrusal programdan daha fazlasını yapamayacağını da söyler. Bu, Kısım 7.8'in genel kuralıdır: fiyatlar ancak kolay problemin kesirli köşeleri varsa doğrusal bir programdan fazlasını verir. Teorem diskleri de açıklar. Bu kısımdaki bir $p_v$ fiyatı, karşıt işaretli bir yarıçaptır. Gözde bir kasaba daha küçük bir disk alır.

## Kapsayan ağaçlarla tırmanış

@eq:trsp-one-tree-bound eşitsizliğinin bir sonucuna daha bakın. $B$, $p$ fiyatları için bir en ucuz 1-ağaç olsun. Başka herhangi $q$ fiyatları için
$$ L(q) \ \le \ c(B) + \sum_v q_v \bigl( \deg_B(v) - 2 \bigr) = L(p) + \sum_v (q_v - p_v) \bigl( \deg_B(v) - 2 \bigr) . $$ {#eq:trsp-ascent-direction}
Demek ki $\deg_B - 2$ vektörü $L$'nin büyüyebileceği bir yöndür. Bütün dereceler 2 ise toplam bütün $q$ için 0'dır ve $p$ optimaldir. Bu, içbükey $L$ fonksiyonu için [[subgradient-method|alt gradyan yöntemidir]] ve elle yaptığımızı yapar: fazla ayrıt bir kasabayı daha pahalı yapar.

::: algorithm alg:trsp-ascent (1-ağaçlarla tırmanış) {lean="none: the statement is about an algorithm; checked by the Go tests"}
Girdi: $n \ge 3$ köşe için $c$ maliyetleri, bir $s$ özel köşesi, yinelemelerin $N$ sayısı ve $\alpha_1, \dots, \alpha_N > 0$ adım uzunlukları.

1. $p = 0$ ve $\ell = -\infty$ koyun
2. $j = 1, \dots, N$ için:
3. | $c^p$ maliyetleri için bir en ucuz $B$ 1-ağacı bulun ve $\ell = \max \bigl( \ell, \ c^p(B) - 2 \sum_v p_v \bigr)$ koyun
4. | $B$'deki bütün dereceler 2 ise $\ell$'yi ve $B$ turunu döndürün
5. | her $v$ köşesi için $p_v$'ye $\alpha_j (\deg_B(v) - 2)$ ekleyin
6. $\ell$'yi döndürün
:::

::: proposition prop:trsp-ascent (Tırmanış doğrudur) {lean="none: Mathlib has no spanning trees with costs, so the one-tree bound has no Lean form"}
1. Bütün adım uzunlukları için döndürülen $\ell$, $\ell \le \operatorname{sub} \le \operatorname{opt}$ koşulunu sağlar. Algoritma 4 numaralı adımda bir tur döndürürse bu tur bir en iyi turdur ve $\ell = \operatorname{opt}$'tur.
2. Algoritma her yineleme için $O(n^2)$ adım gerektirir.
3. $p^*$, $L(p^*) = \operatorname{sub}$ olan fiyatlar olsun. O zaman
$$ \operatorname{sub} - \ell \ \le \ \frac{\lVert p^* \rVert^2 + 4 n^2 \sum_{j \le N} \alpha_j^2}{2 \sum_{j \le N} \alpha_j} . $$
Demek ki adımlar 0'a gider ve toplamları sonsuz olursa, örneğin $\alpha_j = 1/j$ için, $\ell$ $\operatorname{sub}$'a yaklaşır.
:::

::: proof
*Madde 1.* 3 numaralı adımdaki her sayı bir $L(p)$ değeridir ve @thm:trsp-held-karp gereğince $L(p) \le \operatorname{sub}$'dur. $B$ bir tur ise @eq:trsp-one-tree-bound gereğince $L(p) = c(B)$'dir, dolayısıyla $\operatorname{opt} \le c(B) = L(p) \le \operatorname{opt}$'tur.

*Madde 2.* Prim algoritması ağacı $O(n^2)$ adımda bulur, kalanı $O(n)$ gerektirir.

*Madde 3.* $-L$ fonksiyonu sonlu sayıda afin fonksiyonun maksimumudur, dolayısıyla dışbükeydir. @eq:trsp-ascent-direction gereğince $g_v = 2 - \deg_B(v)$ olan $g$ vektörü $-L$'nin $p$'deki bir alt gradyanıdır ve 5 numaralı adım $p$'nin yerine $p - \alpha_j g$ koyar. $g$ için bir sınıra ihtiyacımız var. Dereceler en az 1'dir ve toplamları $2n$'dir, dolayısıyla $g$'nin pozitif elemanları 1'dir ve sayıları $n$'den küçüktür. Bütün elemanların toplamı 0'dır. Demek ki $\sum_v \lvert g_v \rvert \le 2n$'dir ve $g$'nin uzunluğu en çok $2n$'dir. $p^*$ fiyatları @thm:trsp-held-karp gereğince vardır.

Algoritma 4 numaralı adımda durursa $\ell = \operatorname{opt} = \operatorname{sub}$'dur. Aksi hâlde C4'teki @thm:prox-subgradient-rate için olduğu gibi ilerleriz. $p_j$, $j$ yinelemesindeki fiyatlar ve $g_j$ oradaki alt gradyan olsun. $q = p^*$ ile @eq:trsp-ascent-direction gereğince $g_j \cdot (p_j - p^*) \ge \operatorname{sub} - L(p_j) \ge \operatorname{sub} - \ell$'dir, dolayısıyla
$$ \lVert p_{j+1} - p^* \rVert^2 = \lVert p_j - p^* \rVert^2 - 2 \alpha_j \, g_j \cdot (p_j - p^*) + \alpha_j^2 \lVert g_j \rVert^2 \le \lVert p_j - p^* \rVert^2 - 2 \alpha_j (\operatorname{sub} - \ell) + 4 n^2 \alpha_j^2 . $$
Bunu $j = 1, \dots, N$ için toplayın. Başlangıç, $\lVert p_1 - p^* \rVert^2 = \lVert p^* \rVert^2$ olan $p_1 = 0$'dır ve son kare en az 0'dır. Bu, sınırı verir.

Toplamı sonsuz olmak üzere $\alpha_j \to 0$ olsun. $\sum \alpha_j^2 / \sum \alpha_j$ oranı, $\alpha_j$'lerin $\alpha_j$ ağırlıklarıyla bir ortalamasıdır ve toplam ağırlık sonsuza gider. Demek ki $\alpha_j$'lerle birlikte 0'a gider.
:::

```go file=examples/C7/tour/onetree.go region=ascent
p := Zero(len(d))
for k := 1; k <= rounds; k++ {
    t := FindOneTree(d, p, s)
    log = append(log, AscentRound{p, t})
    if best == nil || t.Bound.Cmp(best) > 0 {
        best = t.Bound // each bound is true, so the largest one stays
    }
    a, q, done := step(k, t), make([]*big.Rat, len(p)), true
    for v := range p {
        q[v] = new(big.Rat).Mul(a, big.NewRat(int64(t.Degree[v]-2), 1))
        q[v].Add(q[v], p[v])
        done = done && t.Degree[v] == 2
    }
    if done {
        break
    }
    p = q
}
return log, best
```

Fiyatlar kesirdir, dolayısıyla her sınır kesindir. İyi adımlar bulmak bir sanattır. Testler 16'lık adımlarla başlar ve her on yinelemeden sonra onları $\frac45$ çarpanıyla küçültür. Bu adımların toplamı sonludur, dolayısıyla üçüncü madde hiçbir şey vaat etmez, ama sonuçlar iyidir. Kısım 12.9'un 40 rastgele kasabası için 150 yinelemeden sonra 5075.14 elde ederiz ve $\operatorname{sub} = 5075.5$'tir.

::: check chk:trsp-held-karp
1. G özel kasabasıyla sekiz kasabanın bir en ucuz 1-ağacını bulun. Maliyeti nedir?
2. Bütün fiyatlara 10 ekleyin. $L(p)$ nasıl değişir?
3. @ex:trsp-six-towns içindeki 2 numaralı yinelemede adım uzunluğu 1 yerine 3 olsaydı ne elde edilirdi? Sınır 28'den iyi mi, kötü müdür?
4. $L(p)$ negatif olabilir mi?
:::

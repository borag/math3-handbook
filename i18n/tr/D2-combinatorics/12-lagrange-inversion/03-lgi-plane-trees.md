---
title: Düzlem ağaçları
source: content/D2-combinatorics/12-lagrange-inversion/03-lgi-plane-trees.md
source_hash: "7dab18d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:lgi-equations kısmındaki $t_3 = \phi_0 \phi_1^2 + \phi_0^2 \phi_2$ katsayısında, üç düğümlü her düzlem ağacı için bir çarpım vardır. Bu kısım, bunun bütün $n$ için geçerli olduğunu ispatlar ve verilen çocuk sayılarına sahip düzlem ağaçlarını Bölüm 1'deki devir lemması ile sayar. Lagrange formülü bundan sonra multinom teoreminden çıkar. Bu, Raney'in ispatıdır ve $1/n$ çarpanını açıklar: bir kelimenin $n$ döndürmesinden tek biri bir ağaçtır.

## Łukasiewicz kelimeleri

Bir düzlem ağacında her düğümün çocukları arasında bir sıra vardır. Ağacın [önsıra]{.idx}sı önce kökü, sonra çocukların alt ağaçlarını soldan sağa, her birini kendi önsırasıyla listeler.

::: definition def:lgi-lukasiewicz-word (Łukasiewicz kelimesi)
Bir düzlem ağacının **Łukasiewicz kelimesi** (Łukasiewicz word), düğümlerinin çocuk sayılarının önsırayla yazılmış dizisidir. Bir düzlem ağaçları dizisinin, yani bir [düzlem ormanı]{.idx}nın kelimesi, ağaçlarının kelimelerinin art arda yazılmasıdır.
:::

::: lean def:lgi-lukasiewicz-word
:::

$n$ düğümlü bir ağacın $n - 1$ ayrıtı vardır ve her ayrıt bir düğümü ebeveynine bağlar. Bu yüzden kelimesinin harflerinin toplamı $n - 1$'dir. @fig:lgi-lukasiewicz içindeki resim, dokuz düğümlü bir ağacı ve $3\,0\,2\,0\,1\,0\,1\,1\,0$ kelimesini gösterir. Kelimeyi soldan okuyun ve $j$ harften sonra okunması gereken alt ağaçların sayısını $p_j$ ile tutun. Başlangıçta $p_0 = 1$ olur, bu bütün ağaçtır. Bir $c$ harfi bir düğümü okur ve onun $c$ alt ağacını açar, bu yüzden $p_j = p_{j-1} + c_j - 1$ olur.

::: figure fig:lgi-lukasiewicz {fig=d2-lgi-lukasiewicz width=1.0}
Önsırayla numaralanmış dokuz düğümlü bir düzlem ağacı ve Łukasiewicz kelimesi $3\,0\,2\,0\,1\,0\,1\,1\,0$. Sağda, hâlâ okunması gereken alt ağaç sayılarının $p_0 = 1$'den $p_9 = 0$'a giden yolu görülür. Bir düğümün ve adımının rengi çocuk sayısını gösterir ve yol son adıma kadar 1 ya da daha yüksekte kalır.
:::

::: proposition prop:lgi-lukasiewicz (Ormanların kelimeleri) {lean="none: part 2 is the cycle lemma, long"}
$c_1, \dots, c_N$, $c_i \ge 0$ olan tam sayılar, $k \ge 1$ ve $p_j = k + (c_1 - 1) + \dots + (c_j - 1)$ olsun.

1. $c_1 \cdots c_N$ kelimesi, ancak ve ancak $j < N$ için $p_j > 0$ ve $p_N = 0$ ise $k$ düzlem ağacından oluşan bir dizinin Łukasiewicz kelimesidir. O zaman ağaç dizisi tektir.
2. $(c_1 - 1) + \dots + (c_N - 1) = -k$ ise, $c_1 \cdots c_N$ kelimesinin $N$ döndürmesinden tam olarak $k$ tanesi $k$ düzlem ağacından oluşan bir dizinin kelimesidir.
:::

::: proof
1. Ormanı önsırayla okuyun ve ağaçlar için açık yerlerin bir listesini tutun. Liste, $k$ kök için $k$ yerle başlar. $c_i$ çocuklu bir düğüm ilk açık yeri doldurur ve çocukları için $c_i$ yeni yeri listenin başına koyar. Böylece $p_j$, $j$ düğümden sonra listenin uzunluğudur. Düğümler kaldığı sürece pozitiftir ve sonda 0'dır. Tersine, bu özelliği olan bir kelime verildiğinde aynı adımları uygulayın: $j < N$ için $p_j > 0$ olduğundan doldurulacak bir açık yer her zaman vardır ve sonda hiç açık yer kalmaz. Her adım zorunludur, bu yüzden bu kelimeyi veren orman tektir.

2. Devir lemmasını (@thm:invol-cycle-lemma) $x_j = 1 - c_{N + 1 - j}$ adımlarıyla tersine çevrilmiş kelimeye uygulayın. Her adım en çok 1'dir ve adımların toplamı $k$'dır. $s_j = x_1 + \dots + x_j$ kısmi toplamı, son $j$ tane $1 - c_i$ değerinin toplamıdır ve bu $p_{N - j}$'ye eşittir. Böylece tersine çevrilmiş kelime, ancak ve ancak $p_0, \dots, p_{N-1}$ pozitifse, yani $c_1 \cdots c_N$ bir orman kelimesiyse iyidir. $c_1 \cdots c_N$ kelimesinin bir döndürmesi, tersine çevrilince $x$'in bir döndürmesi olur ve devir lemması $x$'in tam olarak $k$ iyi döndürmesini verir.
:::

@fig:lgi-cycle-lemma-proof içindeki resim, 2. maddeyi yedi harfli bir kelime ve $k = 1$ için gösterir.

::: figure fig:lgi-cycle-lemma-proof {fig=d2-lgi-cycle-lemma-proof width=1.0}
Harflerinin toplamı 6 olan $0\,0\,2\,0\,1\,3\,0$ kelimesinin yedi döndürmesi. Her döndürme, 1 yüksekliğinden 0 yüksekliğine giden $p_0, \dots, p_7$ yoluyla çizilmiştir. Yalnızca renkli $2\,0\,1\,3\,0\,0\,0$ döndürmesi son adımdan önce 0'ın üstünde kalır ve ağacı yanında çizilmiştir.
:::

## Verilen çocuk sayılarına sahip ağaçlar

::: theorem thm:lgi-plane-trees-degrees (Verilen derecelere sahip düzlem ağaçları) {lean="none: rests on the cycle lemma"}
$n_0, n_1, n_2, \dots$, $n_i \ge 0$ olan tam sayılar olsun ve bunların yalnızca sonlu sayıda tanesi sıfırdan farklı olsun. $N = \sum_i n_i$ ve $\sum_i (1 - i) \, n_i = k \ge 1$ olsun. Her $i$ için $i$ çocuklu $n_i$ düğüm içeren $k$ düzlem ağacından oluşan dizilerin sayısı şudur:
$$ \frac{k}{N} \binom{N}{n_0, n_1, n_2, \dots} = \frac{k}{N} \cdot \frac{N!}{n_0! \, n_1! \, n_2! \cdots} . $$ {#eq:lgi-degrees}
$k = 1$ için bu sayı, $N$ düğümlü ve $i$ çocuklu $n_i$ düğüm içeren düzlem ağaçlarını sayar.
:::

::: proof
$W$, her $i$ için $n_i$ tane $i$ harfi içeren kelimelerin kümesi olsun. D1'e göre $\lvert W \rvert$ multinom katsayısıdır. $w \in W$, $0 \le r < N$ olan ve $w$'nin $r$ kadar döndürmesi bir orman kelimesi olan $(w, r)$ ikililerini sayın. @prop:lgi-lukasiewicz gereğince her kelimenin tam olarak $k$ tane böyle $r$ değeri vardır, yani $k \lvert W \rvert$ ikili vardır. Her orman kelimesi $g$, $N$ tane $r$ değerinin her biri için tek bir kelimenin $r$ kadar döndürmesidir: bu kelime, $g$'nin $N - r$ kadar döndürmesidir. Böylece $k \lvert W \rvert / N$ orman kelimesi vardır ve @prop:lgi-lukasiewicz gereğince bu kadar da orman vardır.
:::

@fig:lgi-degrees içindeki resim, harfleri $2, 1, 0, 0$ olan kelimelerin durumunu gösterir. Dörder döndürmelik üç sınıfta $4!/(1! \, 1! \, 2!) = 12$ kelime vardır ve her sınıfta bir ağaç bulunur.

::: figure fig:lgi-degrees {fig=d2-lgi-degrees width=1.0}
Harfleri $2, 1, 0, 0$ olan 12 kelime, dörder döndürmelik üç satırda. Her satırda renkli kelime, sağda çizilen bir ağacın Łukasiewicz kelimesidir. Böylece iki çocuklu bir düğümü, bir çocuklu bir düğümü ve iki yaprağı olan $\frac{1}{4} \cdot 12 = 3$ düzlem ağacı vardır.
:::

## Ağaçlarla ispat

::: proof
@thm:lgi-lagrange-powers teoremini yeniden ispatlarız. Bir düzlem ağacı $t$'ye $\omega(t) = \prod_v \phi_{c(v)}$ ağırlığını verin. Burada $v$, $t$'nin düğümlerini dolaşır ve $c(v)$, $v$'nin çocuk sayısıdır. $n$ düğümlü düzlem ağaçları sonlu sayıdadır, bu yüzden şu seri bir formal kuvvet serisidir:
$$ S(x) = \sum_t \omega(t) \, x^{\lvert t \rvert} $$
Burada $\lvert t \rvert$ düğüm sayısıdır. Bir ağaç, $c$ çocuklu bir kök ile $c$ ağaçtan oluşan bir diziden oluşur ve ağırlığı, $\phi_c$ ile bu $c$ ağacın ağırlıklarının çarpımıdır. Böylece $S = x \sum_c \phi_c S^c = x \, \phi(S)$ olur ve @thm:lgi-unique-solution gereğince $S = T$ olur.

Şimdi $T^k$, $k$ düzlem ağacından oluşan dizilerin üzerinden $\omega(t_1) \cdots \omega(t_k) \, x^{\lvert t_1 \rvert + \dots + \lvert t_k \rvert}$ ifadelerinin toplamıdır. $n$ düğümlü ormanları, $i$ çocuklu düğümlerin $n_i$ sayılarına göre gruplayın. Bu sayılar $\sum n_i = n$ ve $\sum i \, n_i = n - k$ koşullarını sağlar ve grubun her ormanının ağırlığı $\prod_i \phi_i^{n_i}$'dir. @thm:lgi-plane-trees-degrees gereğince şu bulunur:
$$ [x^n] \, T^k = \sum_{(n_i)} \frac{k}{n} \binom{n}{n_0, n_1, \dots} \prod_i \phi_i^{n_i} . $$
Öbür tarafta $\phi(w)^n$, $n$ çarpanın çarpımıdır. $[w^{n-k}] \, \phi(w)^n$ ifadesinin bir terimi, $n_i$ çarpanda $\phi_i w^i$ terimini seçer ve $\sum n_i = n$, $\sum i \, n_i = n - k$ olur. D1'deki multinom teoremine (@thm:sel-multinomial-theorem) göre $[w^{n-k}] \, \phi(w)^n$, $k/n$ çarpanı olmayan aynı toplamdır.
:::

İspat her $\phi_i$ sayıları için, hatta belirsizler için de geçerlidir. Böylece @eq:lgi-powers, $\phi_0, \phi_1, \dots$ değişkenlerindeki polinomlar için bir özdeşliktir ve iki ispat da katsayılarının, $n$'ye bölünmüş negatif olmayan tam sayılar olduğunu gösterir.

## Fuss-Catalan sayıları

$m \ge 1$ için bir [m-li ağaç]{.idx}, her düğümün 0 ya da $m$ çocuğa sahip olduğu bir düzlem ağacıdır. $m$ çocuklu düğümler iç düğümdür, diğerleri yapraktır. $m = 2$ durumu, her düğümün 0 ya da 2 çocuğu olduğu ağaçları, $m = 3$ durumu üçlü ağaçları verir.

::: definition def:lgi-fuss-catalan (Fuss-Catalan sayıları)
$m \ge 1$ ve $n \ge 0$ için **Fuss-Catalan sayısı** (Fuss-Catalan number) şudur:
$$ C^{(m)}_n = \frac{1}{(m - 1) n + 1} \binom{mn}{n} . $$
:::

::: lean def:lgi-fuss-catalan
:::

$m = 2$ için bunlar Catalan sayıları $C_n$'dir. $m = 3$ için $1, 1, 3, 12, 55, 273, \dots$ olurlar.

::: theorem thm:lgi-fuss-catalan (m-li ağaçların sayımı) {lean="none: rests on the plane tree count"}
$n$ iç düğümlü $m$-li ağaçların sayısı $C^{(m)}_n$'dir.
:::

::: proof
$n$ iç düğümlü bir $m$-li ağacın $mn$ ayrıtı vardır, bu yüzden $mn + 1$ düğümü ve $(m - 1) n + 1$ yaprağı vardır. $n_m = n$ ve $n_0 = (m - 1) n + 1$ ile @thm:lgi-plane-trees-degrees gereğince ağaçların sayısı şudur:
$$ \frac{1}{mn + 1} \cdot \frac{(mn + 1)!}{n! \, \bigl((m - 1) n + 1\bigr)!} = \frac{(mn)!}{n! \, \bigl((m - 1) n + 1\bigr)!} = \frac{1}{(m - 1) n + 1} \binom{mn}{n} . $$
:::

Lagrange formülü aynı sayıyı seriden verir. $m$-li ağaçları iç düğümlerine göre sayın. Bir ağaç bir yaprak ya da $m$ alt ağaçlı bir iç düğümdür, bu yüzden serisi $B = 1 + x B^m$ eşitliğini sağlar. $T = B - 1$ serisi $T = x \, (1 + T)^m$ eşitliğini sağlar ve @eq:lgi-lagrange şunu verir:
$$ [x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w)^{mn} = \frac{1}{n} \binom{mn}{n - 1} = C^{(m)}_n . $$
@fig:lgi-fuss-catalan içindeki resim, üç iç düğümlü 12 üçlü ağacı gösterir.

::: figure fig:lgi-fuss-catalan {fig=d2-lgi-fuss-catalan width=1.0}
Üç iç düğümlü $C^{(3)}_3 = 12$ üçlü ağaç. İç düğümler dolu, her ağacın 7 yaprağı ise içi boş çizilmiştir. Ağaçlar, kökün diğer iki iç düğümü içeren alt ağaçlarına göre gruplanmıştır. İlk üç grupta ikisi de sırasıyla sol, orta ya da sağ alt ağaçtadır, son grupta ise iki farklı alt ağaçtadırlar. Her grubun kendi rengi vardır.
:::

## Düzgün rastgele bir düzlem ağacı

@prop:lgi-lukasiewicz ayrıca $n$ düğümlü bir düzlem ağacını, bütün $C_{n-1}$ ağaç eşit olasılıklı olacak biçimde rastgele seçmenin bir yolunu verir. $c_i \ge 0$ ve toplamı $n - 1$ olan $c_1 \cdots c_n$ kelimeleri, $n - 1$ yıldız ve $n - 1$ çubuğun sıralamalarıdır. Burada $c_1$ ilk çubuktan önceki yıldız sayısı, $c_i$ $(i-1)$. ile $i$. çubuk arasındaki yıldız sayısı ve $c_n$ son çubuktan sonraki yıldız sayısıdır. Bu tür $\binom{2n-2}{n-1}$ kelime vardır ve bunların bütün döndürmeleri aynı türden kelimelerdir. Toplam $n - 1$ ile uzunluk $n$ aralarında asal olduğu için bir kelimenin $n$ döndürmesi birbirinden farklı kelimelerdir. Böylece her döndürme sınıfında $n$ kelime ve tek bir ağaç vardır ve düzgün seçilmiş bir kelime düzgün bir ağaç verir.

::: algorithm alg:lgi-random-tree (Düzgün rastgele bir düzlem ağacı)
1. girdi: düğüm sayısı $n \ge 1$
2. $2n - 2$ yerden $n - 1$ tanesini yıldızlar için düzgün rastgele seçin ve diğerlerine çubuk koyun
3. $i = 1, \dots, n$ için $c_i \leftarrow$ $(i-1)$. ile $i$. çubuk arasındaki yıldız sayısı; burada 0. çubuk başlangıç, $n$. çubuk sondur
4. $j = 1, \dots, n$ için $x_j \leftarrow 1 - c_{n + 1 - j}$
5. $r \leftarrow$ @alg:invol-cycle-lemma ile bulunan, $x$'in iyi döndürmesi
6. $x$'i $r$ kadar döndürün, tersine çevirin ve $1 - x_j$ harflerinden oluşan kelimeyi döndürün
:::

Algoritma $O(n)$ rastgele seçim ve $O(n)$ ek adım kullanır. Go fonksiyonu `RandomPlaneTree` onu, `examples/D2/involution` içindeki `GoodShifts` ile izler. Testi beş düğümlü $200\,000$ ağaç çeker ve 14 ağacın her birinin sıklığının $1/14$'ten farkının en çok $0.004$ olduğunu kontrol eder.

```go file=examples/D2/lagrange/lagrange.go region=random-tree
star := make([]bool, 2*n-2)
for _, p := range r.Perm(2*n - 2)[:n-1] {
    star[p] = true
}
d := make([]int, n)
i := 0
for _, s := range star {
    if s {
        d[i]++
    } else {
        i++
    }
}
x := make([]int, n) // the steps 1 - d, read backwards
for j := range x {
    x[j] = 1 - d[n-1-j]
}
g := involution.GoodShifts(x)[0] // exactly one good rotation, as the sum is 1
w := make([]int, n)
for j := range w { // rotate x by g, then read it backwards again
    w[n-1-j] = 1 - x[(g+j)%n]
}
```

::: check chk:lgi-plane-trees
1. Kökünün iki çocuğu olan, birinci çocuğu yaprak, ikinci çocuğunun çocukları üç yaprak olan düzlem ağacının Łukasiewicz kelimesini yazın.
2. $0\,1\,0\,0\,3$ kelimesinin hangi döndürmesi bir ağaç kelimesidir?
3. 7 düğümlü, bunlardan birinin üç, birinin iki, birinin bir çocuğu olan ve geri kalanı yaprak olan kaç düzlem ağacı vardır?
:::

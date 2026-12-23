---
title: Güçlü bileşenler
source: content/D12-algorithms/06-graph-algorithms/04-gra-strong.md
source_hash: "5130039e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:gra-dfs kısmının süregelen örneğinde $a, b, c$ köşeleri birbirine ulaşır, $d, e, f$ ile $g, h$ köşeleri de öyle. Ama $d$, $a$'ya ulaşmaz. Bu üç grup çizgenin güçlü bileşenleridir. Bir grubun içinde her köşe öbür köşelerin hepsine ulaşır, gruplar arasında ise yaylar yalnızca tek yöne gider.

::: definition def:gra-strong-component (Güçlü bileşenler)
Yönlü bir çizgenin $u$ ve $v$ köşeleri için $u$, $v$'ye ve $v$, $u$'ya ulaşıyorsa bu köşelere karşılıklı ulaşılabilir denir ve $u \leftrightarrow v$ yazılır. Çizgenin güçlü bileşenleri, $\leftrightarrow$ bağıntısının sınıflarıdır. Çizgenin yalnızca bir güçlü bileşeni varsa çizgeye güçlü bağlantılı denir.
:::

::: lean def:gra-strong-component
:::

$\leftrightarrow$ bağıntısı bir [[equivalence-relation|denklik bağıntısı]]dır (@def:equivalence-relation), bu yüzden sınıfları köşe kümesini parçalara ayırır. Bağıntı yansıyandır, çünkü uzunluğu 0 olan yürüyüş $u$'dan $u$'ya gider. Tanımı gereği simetriktir. Geçişkendir, çünkü $u$'dan $v$'ye bir yürüyüşün ardından $v$'den $w$'ye bir yürüyüş, $u$'dan $w$'ye bir yürüyüştür ve geri dönüş yolu için de aynısı geçerlidir. @sec:gra-lean bu ispatı Lean'de kontrol eder. $u \leftrightarrow v$ iken, $u$'dan $v$'ye giden bir yürüyüş üzerindeki her köşe $u$'nun sınıfındadır: o köşe $v$'ye ve dolayısıyla $u$'ya ulaşır, $u$ da ona ulaşır.

::: proposition prop:gra-component-graph (Bileşen çizgesi)
$G$ yönlü bir çizge olsun. Bileşen çizgesinin $G$'nin her güçlü bileşeni için bir köşesi vardır. $C \ne C'$ ise ve $G$'nin bir yayı $C$'den $C'$'ye gidiyorsa bileşen çizgesinde bir $(C, C')$ yayı vardır. Bu çizge döngüsüzdür. $G$ üzerinde yapılan bir derinlik öncelikli aramada $f(C)$, $C$'nin köşelerinin en büyük bitiş zamanı olsun. O zaman bileşen çizgesinin her $(C, C')$ yayı için $f(C) > f(C')$ olur.
:::

::: proof
Bileşen çizgesinde bir $C_1, \dots, C_k, C_1$ döngüsü olsaydı, $C_1$'in her köşesinden $C_2$'nin her köşesine ve geri yürüyüşler verirdi. O zaman $C_1$ ve $C_2$ tek bir sınıf olurdu, bu ise yanlıştır. Demek ki bileşen çizgesi döngüsüzdür.

$(x, y)$, $G$'nin $x \in C$ ve $y \in C'$ olan bir yayı olsun. $z$, $C \cup C'$ içinde aramanın ilk keşfettiği köşe olsun. $z \in C$ ise $d(z)$ anında $C$ ve $C'$'nin bütün köşeleri beyazdır. Bunların her birine $z$'den, $C$ içindeki bir yolla ulaşılır; bu yolu belki $(x, y)$ yayı ve $C'$ içindeki bir yol izler. @thm:gra-white-path gereğince hepsi $z$'nin torunlarıdır, bu yüzden $f(z) = f(C)$, $C'$ içindeki her bitiş zamanından büyüktür. $z \in C'$ ise aynı argümanla $C'$'nin bütün köşeleri $z$'nin torunlarıdır ve $f(z) = f(C')$ olur. $C$'nin hiçbir köşesine $z$'den ulaşılamaz, çünkü ulaşılabilseydi $C'$ de $C$'ye ulaşırdı ve ikisi tek sınıf olurdu. Yani $C$'nin köşeleri $z$'nin torunları değildir ve $d(z)$ anında beyazdır. @lem:gra-parenthesis gereğince aralıkları $f(z)$'den sonra başlar, dolayısıyla $f(C) > f(z) = f(C')$ olur.
:::

::: lean prop:gra-component-graph
:::

## Kosaraju ve Sharir algoritması

Bitiş zamanı en büyük olan köşe, başka hiçbir bileşenden kendisine yay girmeyen bir $C$ bileşenindedir. Ters çizge $G^R$ içinde $C$'den hiçbir yay çıkmaz. Bu yüzden $G^R$ içinde bu köşeden başlayan bir arama tam olarak $C$'yi bulur. **Kosaraju-Sharir algoritması** (Kosaraju-Sharir algorithm) bu adımı yineler.

::: algorithm alg:gra-kosaraju (Kosaraju-Sharir algoritması)
Girdi: çıkış komşu listeleriyle verilmiş yönlü bir $G$ çizgesi.

1. $G$ üzerinde @alg:gra-dfs-times algoritmasını çalıştırın ve köşeleri bitiş zamanlarına göre azalan sırayla listeleyin
2. ters çizge $G^R$'yi kurun ve $k = 0$ yapın
3. bu listede henüz bileşeni olmayan her $u$ köşesi için:
4. $\quad$ $G^R$ içinde $u$'dan başlayarak, henüz bileşeni olmayan köşeler üzerinden arama yapın
5. $\quad$ bulunan her köşeye $k$ bileşen numarasını verin ve $k = k + 1$ yapın
:::

```go file=examples/D12/graphs/scc.go region=kosaraju
func (g *Digraph) Kosaraju() (comp []int, k int) {
    order := g.DFS().Order // the first pass: decreasing finish times
    r := g.Reverse()
    comp = make([]int, g.N())
    for v := range comp {
        comp[v] = -1
    }
    var visit func(u int)
    visit = func(u int) {
        comp[u] = k
        for _, a := range r.Out[u] {
            if comp[a.To] < 0 {
                visit(a.To)
            }
        }
    }
    for _, u := range order { // the second pass, on the reverse digraph
        if comp[u] < 0 {
            visit(u)
            k++
        }
    }
    return comp, k
}
```

::: theorem thm:gra-kosaraju-sharir (Kosaraju ve Sharir) {lean="none: the proof needs the finish times of a depth-first search, which this library has not stated yet"}
Satır 4'teki aramalar tam olarak $G$'nin güçlü bileşenlerini bulur. Satır 5'in verdiği $0, 1, \dots, k - 1$ numaraları bileşen çizgesinin bir topolojik sırasıdır: $G$'nin iki bileşen arasındaki her yayı daha büyük bir numaraya gider. Algoritma $O(n + m)$ adım sürer.
:::

::: proof
$G$ ve $G^R$ çizgelerinin güçlü bileşenleri aynıdır, çünkü bir yürüyüşü tersine çevirmek $u$'dan $v$'ye bir yürüyüşü $v$'den $u$'ya bir yürüyüşe dönüştürür. Satır 4'ün $j$. aramasının tek bir $C_j$ bileşenini bulduğunu ve $f(C_1) > f(C_2) > \dots$ olduğunu $j$ üzerinden tümevarımla gösteriyoruz.

İlk $j - 1$ arama $C_1, \dots, C_{j-1}$ bileşenlerini bulmuş olsun. Sıradaki başlangıç köşesi $u$, kalan köşeler arasında bitiş zamanı en büyük olan köşedir. $C$ onun bileşeni olsun; yani $f(u) = f(C)$ ve $f(C)$ kalan bileşenler arasında en büyüğüdür. $G^R$ içinde $u$'dan başlayan arama $C$'nin tamamını bulur, çünkü $C$, $G^R$ içinde güçlü bağlantılıdır ve köşelerinin hiçbirinin henüz numarası yoktur. Arama $C$'den $G^R$'nin $x \in C$ ve $y \in C' \ne C$ olan bir $(x, y)$ yayı boyunca çıksın. O zaman $(y, x)$, $G$'nin bir yayıdır ve @prop:gra-component-graph gereğince $f(C') > f(C)$ olur. Dolayısıyla $C'$ kalan bir bileşen değildir, $C_1, \dots, C_{j-1}$ bileşenlerinden biridir. Arama onun köşelerine girmez. Yani arama tam olarak $C_j = C$'yi bulur.

$G$'nin $C_i$'den $C_j$'ye giden ve $i \ne j$ olan bir yayı için @prop:gra-component-graph, $f(C_i) > f(C_j)$ verir, dolayısıyla $i < j$ olur. İki arama da $G^R$'nin kurulması da $O(n + m)$ adım sürer.
:::

Süregelen örnekte ilk arama, azalan bitiş zamanlarının $g, h, a, b, d, e, f, c$ sırasını verir. $G^R$ içinde $g$'den başlayan arama $\{g, h\}$'yi, $a$'dan başlayan sonraki arama $\{a, b, c\}$'yi, $d$'den başlayan son arama $\{d, e, f\}$'yi bulur. @fig:gra-strong-components bileşenleri ve bileşen çizgesini gösteriyor.

::: figure fig:gra-strong-components {fig=d12-gra-strong-components width=0.9}
Solda: üç güçlü bileşeni gölgeli olan süregelen örnek. Bileşenler, Kosaraju-Sharir algoritmasının bulduğu sırayla 0, 1, 2 diye numaralanmıştır. Sağda: $\{g, h\} \to \{d, e, f\}$ ve $\{a, b, c\} \to \{d, e, f\}$ yaylarına sahip bileşen çizgesi. Çizge döngüsüzdür ve yayları daha büyük numaralara gider.
:::

## Tarjan algoritması

Tarjan algoritması [@tarjan1972] bileşenleri tek bir aramayla bulur. Aramanın bir $C$ bileşeninde keşfettiği ilk köşe, o bileşenin köküdür. @thm:gra-white-path gereğince $C$'nin tamamı arama ormanında kökün altında yer alır. Algoritma, bileşeni henüz bilinmeyen köşelerin bir yığıtını tutar. Köşeleri keşif sırasına göre $1, 2, \dots$ diye numaralar ve her $u$ köşesi için bir düşük bağ $\mathrm{low}(u)$ hesaplar.

::: algorithm alg:gra-tarjan-scc (Tarjan algoritması)
Girdi: çıkış komşu listeleriyle verilmiş yönlü bir çizge.

1. numarası olmayan her $u$ köşesi için $\mathrm{visit}(u)$ çağrısını yapın; burada $\mathrm{visit}(u)$ şunu yapar:
2. $\quad$ $u$'ya sıradaki $\mathrm{index}(u)$ numarasını verin, $\mathrm{low}(u) = \mathrm{index}(u)$ yapın ve $u$'yu yığıta koyun
3. $\quad$ $u$'nun her $v$ çıkış komşusu için:
4. $\quad\quad$ $v$'nin numarası yoksa: $\mathrm{visit}(v)$ çağrısını yapın ve $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{low}(v))$ yapın
5. $\quad\quad$ değilse, $v$ yığıttaysa: $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{index}(v))$ yapın
6. $\quad$ $\mathrm{low}(u) = \mathrm{index}(u)$ ise: yığıttan $u$'ya kadar olan köşeleri çıkarın; bu köşeler yeni bir bileşen oluşturur
:::

Algoritma bir değişmeze dayanır. $\mathrm{visit}(u)$ bittiğinde, hâlâ yığıtta olan ve $u$'nun alt ağacının ağaç yaylarıyla ve ardından başka bir yayla ulaştığı köşeleri düşünün. O zaman $\mathrm{low}(u)$, böyle bir köşenin en küçük numarasıdır; $\mathrm{index}(u)$ bundan küçükse $\mathrm{low}(u) = \mathrm{index}(u)$ olur. Buradan, ancak ve ancak $u$ kendi bileşeninin kökü ise $\mathrm{low}(u) = \mathrm{index}(u)$ olduğu ve o zaman yığıtta $u$'nun üstündeki köşelerin onun bileşenini oluşturduğu çıkar. İspatı @exr:gra-tarjan-correct alıştırması istiyor. Algoritma $O(n + m)$ adım sürer. Bir bileşeni, ancak ulaştığı bütün bileşenleri bulduktan sonra bulur, bu yüzden bileşenleri bir topolojik sıranın tersi yönünde numaralar. Süregelen örnekte önce $\{d, e, f\}$'yi, sonra $\{a, b, c\}$'yi, sonra $\{g, h\}$'yi bulur. Go paketinin testi rastgele çizgeler üzerinde `Kosaraju` ile `TarjanSCC`'nin aynı sınıfları verdiğini ve bunların karşılıklı ulaşılabilirlik sınıfları olduğunu kontrol eder.

## Her tümcede iki literal

Bir 2-sağlanabilirlik formülü, $(a \lor b)$ biçimindeki tümcelerin tümel evetlemesidir; burada her $a$ ve $b$, bir $x_i$ değişkeni ya da onun $\lnot x_i$ değillemesidir. Soru, değişkenlere doğru ve yanlış değerlerini veren ve her tümceyi doğru yapan bir atamanın olup olmadığıdır. $(a \lor b)$ tümcesi şunu söyler: $a$ yanlışsa $b$ doğrudur ve $b$ yanlışsa $a$ doğrudur. Çıkarım çizgesinin köşeleri $2n$ literaldir ve her tümce için $(\lnot a, b)$ ile $(\lnot b, a)$ olmak üzere iki yay vardır. $a$'dan $b$'ye bir yol, $a$'nın doğru olmasının $b$'yi doğru olmaya zorladığı anlamına gelir.

Formülün ancak ve ancak hiçbir $x_i$ değişkeni $\lnot x_i$ ile aynı güçlü bileşende değilse sağlayan bir ataması vardır. Bu doğruysa bileşenleri bir topolojik sıraya göre numaralayın ve $x_i$'nin bileşeni $\lnot x_i$'nin bileşeninden sonra geliyorsa $x_i$'yi doğru yapın. Bu atama formülü sağlar [@aspvall1979]. İspatı @exr:gra-two-sat alıştırması istiyor. Go paketinin `TwoSAT` fonksiyonu bunu `Kosaraju` ile yapar ve $m$ tümce için $O(n + m)$ adım sürer. Testi, yanıtı $2^n$ atamanın hepsini tarayan bir aramayla karşılaştırır. Bir tümcede üç literal olursa problem NP-tamdır, bunu Bölüm 12 gösterir.

::: check chk:gra-strong
1. Yayları $(1, 2), (2, 3), (3, 1), (3, 4), (4, 5), (5, 4)$ olan çizgenin güçlü bileşenlerini bulun ve bileşen çizgesini çizin.
2. $(5, 1)$ yayını ekleyin. Kaç bileşen kalır?
3. $(x_1 \lor x_2) \land (\lnot x_1 \lor x_2)$ formülünün çıkarım çizgesini yazın. $x_2$ doğru olmak zorunda mı?
:::

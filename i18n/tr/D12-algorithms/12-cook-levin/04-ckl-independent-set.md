---
title: Bağımsız kümeler, klikler ve örtüler
source: content/D12-algorithms/12-cook-levin/04-ckl-independent-set.md
source_hash: "8682b034"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Düzenekler

3-SAT'tan bir çizge problemine giden indirgeme iki tür seçimi ifade etmelidir. Her değişken iki değerden birini alır ve her tümce, onu doğru yapan bir literal seçer. Bu bölümdeki indirgemeler, hedef örneğin küçük bir parçasını her değişken için ve her tümce için kurar ve parçaları, seçimleri uyuşacak biçimde birleştirir. Böyle bir parçaya **düzenek** (gadget) denir. İndirgemenin sanatı düzeneklerdedir ve indirgemenin işe yaradığının ispatı onları tek tek kontrol eder.

İlk indirgeme yalnızca bir düzeneğe ihtiyaç duyar: her tümce için bir üçgen.

## 3-SAT'tan bağımsız kümeye

$\varphi$, $C_1, \dots, C_m$ tümcelerinden oluşan bir 3-SAT formülü olsun. $G_\varphi$ çizgesinin her tümcenin her literali için bir köşesi vardır, yani $3m$ köşesi vardır. İki tür ayrıtı vardır:

1. her tümcenin üç köşesi bir üçgen oluşturur;
2. iki köşe, literalleri farklı tümcelerde ve zıt olduğunda, yani $x_i$ ve $\neg x_i$ olduğunda birleştirilir.

İndirgeme $\varphi$'yi $(G_\varphi, m)$ ikilisine götürür. @fig:ckl-independent-set içindeki resim, çalışılan örneğin (@ex:ckl-running) çizgesini gösterir.

::: figure fig:ckl-independent-set {fig=d12-ckl-independent-set width=0.85}
Çalışılan örneğin $G_\varphi$ çizgesi. Her tümce bir üçgendir ve zıt literaller birleştirilmiştir. $C_1$ içindeki $x_1$, $C_2$ içindeki $x_2$ ve $C_3$ içindeki $\neg x_3$ olmak üzere üç dolu köşe bir bağımsız küme oluşturur ve bunlar $x_1 = x_2 = 1$, $x_3 = 0$ atamasından gelir.
:::

::: proposition prop:ckl-independent-set (Bağımsız küme NP-tamdır) {lean="none: this library has only the equivalence with satisfiability, not that the problem is NP-complete"}
$\varphi$ ancak ve ancak $G_\varphi$'nin $m$ köşeli bir [[independent-set|bağımsız kümesi]] varsa sağlanabilirdir. Dolayısıyla INDEPENDENT-SET NP-tamdır.
:::

::: proof
Bir atama $\varphi$'yi sağlasın. Her tümcede, atamanın doğru yaptığı bir literal seçin ve $I$, seçilen $m$ köşenin kümesi olsun. Bunlardan herhangi ikisi farklı üçgenlerdedir. İkisi de doğru olduğu için zıt değillerdir. Yani $I$ bağımsızdır.

Tersine, $I$, $m$ köşeli bir bağımsız küme olsun. Bir üçgen $I$'nın en çok bir köşesini içerir, bu yüzden her üçgen tek bir köşe içerir. $I$'nın literalleri zıt bir çift içermez. Bu yüzden $I$'nın her literalini doğru yapan atama iyi tanımlıdır. Öbür değişkenlere herhangi bir değer verin. Bu atama her tümcenin bir literalini doğru yapar, dolayısıyla $\varphi$'yi sağlar. Çizgenin $3m$ köşesi ve $O(m^2)$ ayrıtı vardır ve polinom zamanda kurulur. INDEPENDENT-SET, Bölüm 11'e göre NP içindedir, bu yüzden @thm:npc-complete-in-p gereğince NP-tamdır.
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-independent-set
m := len(f.Clauses)
g := np.NewGraph(3*m, nil) // the vertex 3j+t is the literal t of the clause j
join := func(u, v int) { g[u][v], g[v][u] = true, true }
for j := range m {
    join(3*j, 3*j+1)
    join(3*j, 3*j+2)
    join(3*j+1, 3*j+2)
}
for u := range 3 * m {
    for v := range 3 * m {
        if f.Clauses[u/3][u%3] == f.Clauses[v/3][v%3]^1 {
            join(u, v) // opposite literals
        }
    }
}
return g, m
```

Düzenek iki işi aynı anda görür. Üçgen her tümceden bir köşeye izin verir, zıt literaller arasındaki ayrıtlar ise seçimlerin uyuşmasını zorlar. Bu kuruluş R. M. Karp'ın 1972 tarihli makalesinden gelir [@karp1972]. Orada sağlanabilirlik, bu çizgenin tümleyeniyle CLIQUE'e indirgenir.

::: corollary cor:ckl-clique-cover (Klik ve köşe örtüsü) {lean="none: the proof needs the NP-completeness of 3-SAT, which this library has not stated yet"}
CLIQUE ve VERTEX-COVER NP-tamdır.
:::

::: proof
İkisi de NP içindedir. INDEPENDENT-SET, @prop:npc-independent-clique ile CLIQUE'e ve @prop:npc-cover-independent ile VERTEX-COVER'a indirgenir. @thm:npc-complete-in-p teoreminin 2. maddesi ispatı tamamlar.
:::

Bu üç problem, yaklaşık çözüm istendiğinde birbirinden ayrılır. En küçük büyüklüğün en çok iki katı olan bir köşe örtüsü, bir maksimal eşlemeden yola çıkılarak polinom zamanda bulunur. Klikler için, $\mathrm{P} = \mathrm{NP}$ olmadıkça hiçbir sabit çarpan mümkün değildir ve bunun nedenini D25 Olasılıksal Olarak Denetlenebilir İspatlar açıklar. Bir karar probleminin NP-tam olması, optimizasyon biçiminin ne kadar iyi yaklaşıklanabileceğini belirlemez.

::: check chk:ckl-independent-set
1. Çalışılan örnek için $G_\varphi$'nin kaç köşesi ve kaç ayrıtı vardır?
2. @fig:ckl-independent-set içindeki resimde üç köşeli başka bir bağımsız küme bulun ve atamayı okuyun.
3. $m$ köşeli bir bağımsız kümenin her üçgenden neden tek bir köşe içermesi gerekir?
:::

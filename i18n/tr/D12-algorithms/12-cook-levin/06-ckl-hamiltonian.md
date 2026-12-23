---
title: Hamilton döngüleri
source: content/D12-algorithms/12-cook-levin/06-ckl-hamiltonian.md
source_hash: "f51cd9c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Değişkenler için satırlar

Bir [[hamiltonian-cycle|Hamilton döngüsü]] (@def:hamiltonian-cycle) her köşeden bir kez geçer. Yönlü bir çizgede yayları izlemelidir. DIR-HAM-CYCLE, yönlü bir çizgenin Hamilton döngüsü olup olmadığını sorar. HAM-CYCLE aynı soruyu bir çizge için sorar. 3-SAT'tan indirgeme önce yönlü bir $D_\varphi$ çizgesi kurar. $\varphi$ formülünün değişkenleri $x_1, \dots, x_n$, tümceleri $C_1, \dots, C_m$ olsun.

1. $x_i$ değişkeninin $3m + 3$ düğümden oluşan bir satırı vardır. Düğümler $0, \dots, 3m + 2$ ile numaralanır ve komşu düğümler arasında iki yönde yaylar bulunur. Her satırın $3j - 1$ ve $3j$ düğümleri $C_j$ tümcesine aittir. Diğer düğümler tamponlardır. $0$ ve $3m + 2$ düğümleri satırın uçlarıdır.
2. Bir $s$ başlangıç düğümünden 1. satırın her iki ucuna yay gider. $i$. satırın her iki ucundan $i + 1$. satırın her iki ucuna yay gider. $n$. satırın her iki ucundan bir $t$ bitiş düğümüne yay gider. $t$'den $s$'ye bir yay vardır.
3. Her $C_j$ tümcesinin bir $c_j$ düğümü vardır. $x_i$, $C_j$'nin bir literali ise $i$. satırın $3j - 1$ düğümünden $c_j$'ye ve $c_j$'den $3j$ düğümüne yaylar vardır. $\neg x_i$, $C_j$'nin bir literali ise yaylar $3j$ düğümünden $c_j$'ye ve $c_j$'den $3j - 1$ düğümüne gider.

Soldan sağa geçilen bir satır $x_i = 1$, sağdan sola geçilen bir satır $x_i = 0$ demektir. Bir tümce düğümüne, literalini doğru yapan yönde, satırdan bir sapmayla uğranabilir. @fig:ckl-hamiltonian içindeki resim, tek bir tümce için çizgeyi gösterir.

::: figure fig:ckl-hamiltonian {fig=d12-ckl-hamiltonian width=0.95}
$C_1 = (x_1 \vee \neg x_2 \vee x_3)$ tek tümcesi için yönlü çizge. Her değişkenin altı düğümlü bir satırı vardır. Vurgulanan döngü $x_1$ ve $x_3$ satırlarında sağa, $x_2$ satırında sola gider ve $c_1$'e $x_1$ satırından bir sapmayla uğrar.
:::

::: lemma lem:ckl-detour (Sapmalar geri döner) {lean="none: the proof follows a Hamiltonian cycle through the graph of the gadgets, and it is long"}
$D_\varphi$'nin bir $H$ Hamilton döngüsü $c_j$'ye $i$. satırın bir $a$ düğümünden giriyorsa, $c_j$'den $i$. satırın, $C_j$ tümcesinin $a$ ile eşlediği $b$ düğümüne çıkar.
:::

::: proof
$H$'nin $c_j$'den, $b$ olmayan bir düğüme çıktığını varsayalım. $b$'ye giren yaylar $a$'dan, $c_j$'den ve $b$'nin öbür yanındaki $d$ tamponundan gelir. $H$ içinde $a$'dan çıkan yay $c_j$'ye gider ve $c_j$'den çıkan yay $b$'ye gitmez. Yani $H$, $b$'ye $d$'den girer. $H$'nin ikiden çok düğümü olduğu için $d$'ye geri dönemez, bu yüzden $b$'den $a$'ya gider. Şimdi $e$, $a$'nın öbür yanındaki tampon olsun. Onun yalnızca iki komşusu vardır: $a$ ve bir başka satır düğümü olan $e'$. $a$'ya zaten $b$'den girilmiş ve $a$'dan $c_j$'ye çıkılmıştır. Bu yüzden $H$, $e$'ye $e'$'den girmeli ve $e'$'ye çıkmalıdır. Bütün düğümlerden geçen bir döngü bunu yapamaz.
:::

## İndirgeme

::: theorem thm:ckl-hamiltonian (Hamilton döngüleri NP-tamdır) {lean="none: the proof needs the lemma on detours, which this library has not stated yet"}
$\varphi$ ancak ve ancak $D_\varphi$'nin bir Hamilton döngüsü varsa sağlanabilirdir. Dolayısıyla DIR-HAM-CYCLE NP-tamdır.
:::

::: proof
DIR-HAM-CYCLE, Bölüm 11'e göre NP içindedir. Çizgenin $n(3m + 3) + m + 2$ düğümü vardır ve polinom zamanda kurulur.

Bir atama $\varphi$'yi sağlasın. $s$'den başlayın ve satırlardan sırayla, her birinden uçtan uca geçin: $x_i = 1$ ise soldan sağa, $x_i = 0$ ise sağdan sola. Sonra $t$'ye ve oradan $s$'ye gidin. Her $C_j$ tümcesi için doğru bir literal seçin. Bu literal $x_i$ ise $i$. satırdan sağa gidilir ve satır $3j - 1$ düğümünden $3j$ düğümüne geçer. Bu yayı $c_j$ üzerinden bir sapmayla değiştirin. Literal $\neg x_i$ ise $i$. satırdan sola gidilir ve satır $3j$ düğümünden $3j - 1$ düğümüne geçer. Sapma aynı yöndedir. Sonuç bir Hamilton döngüsüdür.

Tersine, $H$ bir Hamilton döngüsü olsun. @lem:ckl-detour gereğince $c_j$ üzerinden geçen her sapma, ayrıldığı satıra geri döner. Her sapmayı, satırın bu sapmanın iki ucu arasındaki yayıyla değiştirin. Sonuç olan $H'$, tümce düğümleri olmayan çizgenin bir Hamilton döngüsüdür. Bu çizgede bir satırın iç düğümlerinin yayları yalnızca satırdaki iki komşusuna gider. Bu yüzden $H'$ her satırdan tek parça hâlinde, bir uçtan öbür uca geçer. Bir satırdan çıkan yaylar o satırın uçlarından sonraki satırın uçlarına, $n$. satırdan ise $t$'ye gittiği için $H'$, $s$'den başlayarak $1, 2, \dots, n$ satırlarından sırayla geçer. $i$. satırdan sağa doğru geçiliyorsa $x_i = 1$ olsun. $c_j$ düğümüne bir $i$ satırından sapmayla uğranır. Literali $x_i$ ise sapma $3j - 1$ düğümünden $3j$ düğümüne, satırın yönünde gider, yani $x_i = 1$ olur. Literali $\neg x_i$ ise $x_i = 0$ olur. Her iki durumda da $C_j$ sağlanır.
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-hamiltonian
n, m := f.N, len(f.Clauses)
L := 3*m + 3 // the row: an end, a buffer, then per clause two nodes and a buffer, an end
row := func(i, k int) int { return i*L + k }
s, t := n*L, n*L+1 // the start and the end of the chain of rows
clause := func(j int) int { return n*L + 2 + j }
g := graphs.New(n*L + 2 + m)
arc := func(u, v int) { g.AddArc(u, v, 0) }
for i := range n {
    for k := 0; k+1 < L; k++ {
        arc(row(i, k), row(i, k+1)) // to the right: x_i is true
        arc(row(i, k+1), row(i, k)) // to the left: x_i is false
    }
    ends := []int{row(i, 0), row(i, L-1)}
    for _, e := range ends {
        if i == 0 {
            arc(s, e)
        }
        if i+1 < n {
            arc(e, row(i+1, 0))
            arc(e, row(i+1, L-1))
        } else {
            arc(e, t)
        }
    }
}
arc(t, s)
for j, c := range f.Clauses {
    for _, l := range c {
        a, b := row(l>>1, 3*j+2), row(l>>1, 3*j+3)
        if l&1 == 1 {
            a, b = b, a // a negated literal is visited while going left
        }
        arc(a, clause(j))
        arc(clause(j), b)
    }
}
return g
```

Tamponlar önemlidir. Bir satırın ucu ile ilk düğüm çifti arasında tampon olmazsa @lem:ckl-detour lemmasının ispatı o uçta bozulur, çünkü bir ucun başka satırlara da yayları vardır. Testler, geri izleme ile arama yapan `HasDirectedHamiltonianCycle` fonksiyonunu 400 rastgele formülün ve üç değişkenli, sekiz tümceli 12 formülün çizgeleri üzerinde çalıştırır. Bu formüllerin bazıları sağlanamaz. Sonuçlar `BruteSAT` ile karşılaştırılır.

## Yönlüden yönsüze

::: proposition prop:ckl-undirected (Yönler kaldırılabilir) {lean="none: the proof replaces each vertex by a path of three vertices, and it is long"}
$D$, en az iki düğümlü yönlü bir çizge olsun. Her $v$ düğümünü $v_{\mathrm{in}}$, $v_{\mathrm{mid}}$, $v_{\mathrm{out}}$ yoluyla, her $(u, v)$ yayını da $u_{\mathrm{out}} v_{\mathrm{in}}$ ayrıtıyla değiştirin. Ortaya çıkan $G$ çizgesinin ancak ve ancak $D$'nin bir Hamilton döngüsü varsa bir Hamilton döngüsü vardır. Dolayısıyla HAM-CYCLE NP-tamdır.
:::

::: proof
$D$'nin bir $v_1, \dots, v_k$ Hamilton döngüsü, her $v_i$'nin üç köşesinden sırayla geçen ve $(v_i)_{\mathrm{out}} (v_{i+1})_{\mathrm{in}}$ ayrıtlarını kullanan bir döngü verir. Tersine, $H$, $G$'nin bir Hamilton döngüsü olsun. Her $v_{\mathrm{mid}}$'in derecesi 2'dir, bu yüzden $H$, $v_{\mathrm{in}}, v_{\mathrm{mid}}, v_{\mathrm{out}}$ yolunu içerir. $H$'yi, böyle bir yolu $v_{\mathrm{in}}$'den $v_{\mathrm{out}}$'a doğru geçtiği yönde izleyin. $v_{\mathrm{out}}$'tan sonra bir $w_{\mathrm{in}}$ köşesine giden bir ayrıt alır, çünkü $v_{\mathrm{out}}$'un öbür bütün komşuları $w_{\mathrm{in}}$ biçimindeki köşelerdir. Sonra $w_{\mathrm{mid}}$ ve $w_{\mathrm{out}}$ ile devam etmelidir. Böylece $H$ her yolu in köşesinden out köşesine doğru geçer ve yolların sırası, $D$'nin yayları boyunca bir Hamilton döngüsüdür. $G$'nin $3n$ köşesi vardır ve HAM-CYCLE NP içindedir.
:::

```go file=examples/D12/sat/reduce.go region=directed-to-undirected
n := g.N()
h := np.NewGraph(3*n, nil) // in(v) = 3v, mid(v) = 3v+1, out(v) = 3v+2
join := func(u, v int) { h[u][v], h[v][u] = true, true }
for v := range n {
    join(3*v, 3*v+1)
    join(3*v+1, 3*v+2)
    for _, a := range g.Out[v] {
        if a.To != v {
            join(3*v+2, 3*a.To)
        }
    }
}
return h
```

::: corollary cor:ckl-tsp (Gezgin satıcı problemi NP-zordur) {lean="none: the proof needs the NP-completeness of Hamiltonian cycles, which this library has not stated yet"}
[[travelling-salesman-problem|Gezgin satıcı probleminin]] karar biçimi, yani “uzunluğu en çok $L$ olan bir tur var mı?” sorusu, NP-tamdır.
:::

::: proof
Problem NP içindedir: tur sertifikadır. $n$ köşeli bir $G$ çizgesi verilsin. Uzaklık komşular arasında 1, diğer köşeler arasında 2 olsun ve $L = n$ alalım. Uzunluğu $n$ olan bir tur yalnızca $G$'nin ayrıtlarını kullanır, yani $G$'nin bir Hamilton döngüsüdür. Her Hamilton döngüsü de böyle bir turdur.
:::

Yani @thm:dyp-held-karp teoremindeki $O(2^n n^2)$ süresi bir rastlantı değildir. Gezgin satıcı problemi için polinom zamanlı bir yöntem, NP'deki her problem için de böyle bir yöntem verirdi. Hamilton yolu problemi HAM-PATH de NP-tamdır (@exr:ckl-ham-path) ve Bölüm 11 ile birlikte Hamilton yolu ve Hamilton döngüsü problemlerinin her birinin diğerine indirgendiği sonucu çıkar.

::: check chk:ckl-hamiltonian
1. Çalışılan örnek (@ex:ckl-running) için $D_\varphi$'nin düğümlerini sayın.
2. @fig:ckl-hamiltonian içindeki resimde hangi atamalar bir Hamilton döngüsü verir?
3. Yönlü çizgeden yönsüz çizgeye indirgeme için neden ortadaki $v_{\mathrm{mid}}$ köşesine ihtiyaç vardır?
:::

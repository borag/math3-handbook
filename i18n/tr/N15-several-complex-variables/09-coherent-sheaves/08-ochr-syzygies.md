---
title: "Çözülümler"
source: content/N15-several-complex-variables/09-coherent-sheaves/08-ochr-syzygies.md
source_hash: "3b00bd99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_n$ üzerinde sonlu üreteçli bir $M$ modülünün üreteçleri, üreteçlerin de bağıntıları vardır ve bağıntılar yine sonlu üreteçli bir modüldür. Devam edebiliriz ve bu bir tam dizi verir:

$$ \cdots \longrightarrow F_2 \xrightarrow{\ d_2\ } F_1 \xrightarrow{\ d_1\ } F_0 \longrightarrow M \longrightarrow 0 , \qquad F_i = \mathcal{O}_n^{p_i} , $$ {#eq:ochr-free-resolution}

Buna $M$'nin bir *serbest çözülümü* denir. Her üreteç listesi olabildiğince kısaysa bunun $n$ adımdan sonra durduğunu gösteririz. Bunun nedeni, $p_i$ sayılarını, $M$ yerine $\mathbb{C}$'nin bir çözülümüyle hesaplamanın ikinci bir yoludur.

*$\mathbb{C}$'nin çözülümü.* $\mathbb{C} = \mathcal{O}_n/\mathfrak{m}_n$'ye bir modül olarak bakarız. $\mathcal{O}_n/(z_1, \dots, z_i) \cong \mathcal{O}_{n - i}$ halkasının sıfır böleni yoktur ve $z_{i + 1}$ bu halkada $0$ değildir. Demek ki $i = 0, \dots, n - 1$ için $z_{i + 1}$ ile çarpma onun üzerinde birebirdir: koordinatlar bir *düzenli dizi* oluşturur. @thm:exto-koszul-regular gereğince $K(z_1, \dots, z_n)$ [[koszul-complex|Koszul kompleksi]] $\mathbb{C}$'nin bir serbest çözülümüdür. $i$ derecesindeki modülünün rankı $\binom{n}{i}$'dir, dolayısıyla uzunluğu $n$'dir. $n = 2$ için şudur:

$$ 0 \longrightarrow \mathcal{O}_2 \xrightarrow{\ \binom{-w}{z}\ } \mathcal{O}_2^2 \xrightarrow{\ (z, \, w)\ } \mathcal{O}_2 \longrightarrow \mathbb{C} \longrightarrow 0 . $$ {#eq:ochr-koszul-two}

@fig:ochr-koszul tek terimlileri sayar. $m \ge 1$ derecesinde sağdaki modülün $m + 1$ tek terimlisi vardır; $z$ ve $w$ elemanları dereceyi bir artırdığından ortadakinin $2m$, soldakinin $m - 1$ tek terimlisi vardır. İşaretli toplam, bir tam dizide olması gerektiği gibi, $(m - 1) - 2m + (m + 1) = 0$'dır.

::: figure fig:ochr-koszul {fig=n15-ochr-koszul width=1.0 panels=2}
$n = 2$ için Koszul kompleksi. Solda: $z^iw^j$ tek terimlileri. $z$'nin katları ile $w$'nin katları $zw$'nin katlarında kesişir. Sağda: $m = 3$ için, üç modülde $m$. dereceden tek terimlilerin sayıları.
:::

::: theorem thm:ochr-syzygies (Filizler için Hilbert syzygy teoremi) {lean="none: rests on thm:exto-tor-balance and thm:exto-koszul-regular"}
$M$, $\mathcal{O}_n$ üzerinde sonlu üreteçli bir modül olsun. O zaman $M$'nin, uzunluğu en çok $n$ olan ve $p_i = \dim_{\mathbb{C}} \operatorname{Tor}_i(M, \mathbb{C})$'yi sağlayan
$$ 0 \longrightarrow \mathcal{O}_n^{p_n} \longrightarrow \dots \longrightarrow \mathcal{O}_n^{p_1} \longrightarrow \mathcal{O}_n^{p_0} \longrightarrow M \longrightarrow 0 $$ {#eq:ochr-short-resolution}
serbest çözülümü vardır. $M = \mathbb{C}$ için hiçbir çözülüm $n$'den kısa değildir.
:::

::: proof
*Kısa listeli bir çözülüm.* $p_0 = \dim M/\mathfrak{m}_nM$ olsun. @cor:jrad-lift-generators gereğince $F_0 = \mathcal{O}_n^{p_0}$'dan $M$ üzerine, $\mathfrak{m}_n$ modülünde bir izomorfizma olan bir homomorfizma vardır. Demek ki bunun $M_1$ çekirdeği $\mathfrak{m}_nF_0$'ın içindedir. Halka Noether halkasıdır, dolayısıyla @prop:noeth-fg-module gereğince $M_1$ sonlu üreteçlidir. $M$ yerine $M_1$ ile devam eder ve bunu yineleriz. Bu, bütün $i \ge 1$'ler için $d_i(F_i) \subseteq \mathfrak{m}_nF_{i - 1}$ olan @eq:ochr-free-resolution dizisini verir.

*Tor'u hesaplamanın birinci yolu.* Modülleri $\mathbb{C}^{p_i}$ olan $F_\bullet \otimes \mathbb{C}$ kompleksinde bütün diferansiyeller $0$'dır. Demek ki $\operatorname{Tor}_i(M, \mathbb{C}) \cong \mathbb{C}^{p_i}$'dir.

*İkinci yol.* @thm:exto-tor-balance gereğince $\mathbb{C}$'nin bir serbest çözülümünü kullanabiliriz. $K$ Koszul kompleksiyle $\operatorname{Tor}_i(M, \mathbb{C}) \cong H_i(M \otimes K)$ elde ederiz. $K$'nin uzunluğu $n$ olduğundan bu, $i > n$ için $0$'dır. Buna göre $i > n$ için $p_i = 0$'dır.

*$\mathbb{C}$ modülü.* $K$'nin diferansiyellerinin elemanları $0$ ve $\pm z_j$'dir. Demek ki $\operatorname{Tor}_n(\mathbb{C}, \mathbb{C}) \cong \mathbb{C}^{\binom{n}{n}} = \mathbb{C}$'dir. $\mathbb{C}$'nin, uzunluğu $n$'den küçük bir serbest çözülümünden $\operatorname{Tor}_n(\mathbb{C}, \mathbb{C}) = 0$ elde ederdik.
:::

Koherent demetler için, bir noktadaki çözülüm o noktanın yakınında da bir çözülümdür.

::: corollary cor:ochr-resolution (Koherent demetlerin çözülümleri) {lean="none: rests on thm:ochr-syzygies and cor:ochr-calculus"}
$\mathcal{F}$, $n$ boyutlu bir karmaşık manifold üzerinde koherent bir demet olsun. Her $a$ noktasının, şu tam dizinin var olduğu bir $U$ komşuluğu vardır:
$$ 0 \longrightarrow \mathcal{O}_U^{p_n} \longrightarrow \dots \longrightarrow \mathcal{O}_U^{p_1} \longrightarrow \mathcal{O}_U^{p_0} \longrightarrow \mathcal{F}|_U \longrightarrow 0 . $$ {#eq:ochr-sheaf-resolution}
:::

::: proof
$M = \mathcal{F}_a$ için @eq:ochr-short-resolution dizisini alırız. Sonlu sayıdaki matrisinin elemanları $a$ yakınında holomorftur ve $\mathcal{F}_a$'nın üreteçleri $a$ yakınında kesitlerdir. Demek ki $a$'nın bir komşuluğu üzerinde demet homomorfizmalarımız vardır. Ardışık iki homomorfizmanın bileşkeleri $a$'da $0$'dır, dolayısıyla $a$ yakınında $0$'dır. Dizinin her yerinde, çekirdeğin görüntüye göre bölüm demeti @cor:ochr-calculus gereğince koherenttir. Bunun $a$'daki sapı $0$'dır. @lem:ochr-near lemmasının 2. maddesi gereğince $a$ yakınında $0$'dır.
:::

::: example ex:ochr-resolution (Üç tek terimlinin ideali)
$I = (z^2, zw, w^2) \subseteq \mathcal{O}_2$ olsun. @eq:ochr-triple gereğince üreteçlerin bağıntıları $(w, -z, 0)$ ve $(0, w, -z)$ ile üretilir. Bu ikisi arasında, $0$'dan başka, bağıntı yoktur: $g \cdot (w, -z, 0) + h \cdot (0, w, -z) = 0$'dan $g = 0$ ve $h = 0$ elde ederiz. Demek ki
$$ 0 \longrightarrow \mathcal{O}_2^2 \xrightarrow{\ \begin{pmatrix} w & 0 \\ -z & w \\ 0 & -z \end{pmatrix}\ } \mathcal{O}_2^3 \xrightarrow{\ (z^2, \, zw, \, w^2)\ } \mathcal{O}_2 \longrightarrow \mathcal{O}_2/I \longrightarrow 0 $$ {#eq:ochr-three-monomials}
rankları $1, 3, 2$ olan bir çözülümdür. Matrisin 2 boyutlu üç minörü $w^2$, $-zw$ ve $z^2$'dir; işaret farkıyla yine üreteçlerdir. Bütün matrislerin elemanları $\mathfrak{m}_2$'dedir. Demek ki $\operatorname{Tor}_i(\mathcal{O}_2/I, \mathbb{C})$'nin boyutu $i = 0, 1, 2$ için $1$, $3$, $2$'dir.

*Sayılar bir kez daha.* Program, her derecedeki bağıntıları doğrusal cebirle sayar. Üreteçlerin 1. dereceden 2 tek terimliyle çarpımları, 3. dereceden 4 tek terimliye göre $3 \cdot 2 = 6$ vektördür. Rank 4'tür, dolayısıyla $6 - 4 = 2$ doğrusal bağıntı vardır. Program, 6'ya kadar olan derecelerde yeni bağıntı bulmaz.
:::

Programda derecesi $e$ olan bir bağıntı, homojen polinomların bir vektörüdür. Sıradaki fonksiyon, derecesi daha küçük olan bağıntıların bileşimi olmayan bağıntıları sayar.

```go file=examples/N15/syzygies/syzygies.go region=betti
// Syzygies finds generators of the relations between the vectors g[i] of
// degree deg[i], in n variables and in all degrees up to max.
func Syzygies(n int, g []Vec, deg []int, max int) (rel []Vec, rdeg []int) {
    for d := 0; d <= max; d++ {
        old := &Space{} // the multiples of the relations of smaller degree
        for i, r := range rel {
            for _, m := range Monomials(n, d-rdeg[i]) {
                old.Add(r.Times(m), Vec{})
            }
        }
        all, _ := Kernel(n, g, deg, d)
        for _, r := range all {
            if old.Add(r, Vec{}) {
                rel, rdeg = append(rel, r), append(rdeg, d)
            }
        }
    }
    return rel, rdeg
}
```

Yukarıdaki üreteçlerle $\mathcal{O}/\mathcal{I}$ demeti orijinin dışında $0$'dır ve ranklar $1 - 3 + 2 = 0$'ı sağlar. Genel olarak $p_0 - p_1 + p_2 - \dots$ toplamı, $\mathcal{F}$'nin yerel serbest olduğu noktalardaki rankıdır.

::: check chk:ochr-syzygies
1. $f \in \mathcal{O}_n$, $f \ne 0$ ve $f(0) = 0$ olsun. $\mathcal{O}_n/(f)$'nin çözülümünü ve $p_i$ sayılarını bulun.
2. $n = 1$ için teorem, $\mathcal{O}_1$'deki sonlu sayıda filizin bağıntılarının serbest bir modül oluşturduğunu söyler. Bu, teorem olmadan neden doğrudur?
:::

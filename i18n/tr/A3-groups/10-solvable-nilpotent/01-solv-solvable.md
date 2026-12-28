---
title: Çözülebilir gruplar
source: content/A3-groups/10-solvable-nilpotent/01-solv-solvable.md
source_hash: "48883412"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_4$ grubu değişmeli değildir ama değişmeli katmanlara ayrılır. Komütatör alt grubu $A_4$'tür (@sec:hom-abelianization) ve $S_4/A_4$ bölüm grubunun mertebesi 2'dir. $A_4$'ün komütatör alt grubu $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ Klein grubudur ve $A_4/V$'nin mertebesi 3'tür. $V$ değişmelidir, bu yüzden komütatör alt grubu $\{e\}$'dir. Bu, mertebeleri $24, 12, 4, 1$ olan
$$ S_4 \supseteq A_4 \supseteq V \supseteq \{e\} $$
zincirini verir ve $\mathbb{Z}/2$, $\mathbb{Z}/3$, $V$ bölüm grupları değişmelidir. $S_5$ grubu farklı davranır. Komütatör alt grubu $A_5$'tir, $A_5$'in komütatör alt grubu yine $A_5$'tir ve zincir mertebesi 60 olan bir grupta durur. Bu kısım bu zincirlere bir ad verir ve hangi grupların bu zincirlere sahip olduğunu bulur.

## Değişmeli çarpanlı seriler

::: definition def:solv-solvable (Çözülebilir grup)
Bir $G$ grubunun
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
biçiminde bir alt normal serisi varsa ve $G_i/G_{i+1}$ çarpanlarının hepsi değişmeliyse $G$ grubuna **çözülebilir** (solvable) denir.
:::

::: lean def:solv-solvable
:::

Her değişmeli grup, $G \supseteq \{e\}$ serisiyle çözülebilirdir. $S_3$ grubu, $S_3 \supseteq A_3 \supseteq \{e\}$ serisi ve $\mathbb{Z}/2$ ile $\mathbb{Z}/3$ çarpanlarıyla çözülebilirdir. Dihedral grup $D_n$ her $n$ için çözülebilirdir: dönmeler $\langle r \rangle$ indeksi 2 olan bir alt grup oluşturur ve bu alt grup normaldir (@prop:hom-index-two). Ayrıca
$$ D_n \supseteq \langle r \rangle \supseteq \{e\} $$
serisinin çarpanları $\mathbb{Z}/2$ ve $\langle r \rangle \cong \mathbb{Z}/n$'dir. $p$ asal olmak üzere mertebesi $p^n$ olan bir grup çözülebilirdir, çünkü @prop:jh-p-group-series içindeki serinin çarpanları $\mathbb{Z}/p$'dir.

Bir grubun çözülebilir olup olmadığını test etmek için bütün serilerini taramanız gerekmez. Tek bir seriye bakmak yeter.

::: definition def:solv-derived-series (Türetilmiş seri)
$G$ bir grup olsun. $G^{(0)} = G$ ve $G^{(i+1)} = (G^{(i)})'$ alın; burada $(G^{(i)})'$, $G^{(i)}$ grubunun komütatör alt grubudur (@def:hom-commutator-subgroup).
$$ G = G^{(0)} \supseteq G^{(1)} \supseteq G^{(2)} \supseteq \dots $$
zincirine $G$ grubunun **türetilmiş seri**si (derived series) denir.
:::

::: lean def:solv-derived-series
:::

Yani $G^{(1)} = G'$ ve $G^{(2)} = G''$ olur. $S_4$ için türetilmiş seri, @fig:solv-derived-s4 içindeki gibi $S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$'dir. Türetilmiş serinin her terimi yalnızca kendinden önceki terimde değil, $G$ içinde de normaldir.

::: figure fig:solv-derived-s4 {fig=a3-solv-derived-s4 width=0.85}
$S_4$ grubunun türetilmiş serisi. Çubukların yükseklikleri $S_4$, $A_4$, $V$ ve $\{e\}$ gruplarının $24, 12, 4, 1$ mertebeleridir ve her ok, bir terimin bir sonrakine göre değişmeli bölüm grubunu taşır.
:::

::: lemma lem:solv-derived-normal (Türetilmiş seri normaldir)
$G$ bir grup ve $\varphi$, $G$'nin bir otomorfizması olsun. O zaman her $i$ için $\varphi(G^{(i)}) = G^{(i)}$ olur. Özellikle her $G^{(i)}$, $G$'nin bir normal alt grubudur.
:::

::: proof
Bir homomorfizma bir komütatörü bir komütatöre götürür: $\varphi([a, b]) = \varphi(a)\varphi(b)\varphi(a)^{-1}\varphi(b)^{-1} = [\varphi(a), \varphi(b)]$. $\varphi(G^{(i)}) \subseteq G^{(i)}$ olduğunu $i$ üzerinden tümevarımla gösteririz. $i = 0$ için ispatlanacak bir şey yoktur. $\varphi(G^{(i)}) \subseteq G^{(i)}$ ise $\varphi$, $a, b \in G^{(i)}$ için her $[a, b]$ komütatörünü $G^{(i)}$ içindeki iki elemanın komütatörüne götürür. Bu komütatörler $G^{(i+1)}$'i üretir, bu yüzden $\varphi(G^{(i+1)}) \subseteq G^{(i+1)}$ olur. Aynısı $\varphi^{-1}$ için de geçerlidir ve bu $G^{(i)} \subseteq \varphi(G^{(i)})$ verir. $g \in G$ için $x \mapsto gxg^{-1}$ eşlemesi bir otomorfizmadır, bu yüzden $gG^{(i)}g^{-1} = G^{(i)}$ olur.
:::

::: lean lem:solv-derived-normal
:::

::: proposition prop:solv-derived-criterion (Türetilmiş seri karar verir)
Bir $G$ grubu, ancak ve ancak bir $n$ için $G^{(n)} = \{e\}$ ise çözülebilirdir. Daha kesin olarak, $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$ değişmeli çarpanlı bir alt normal seri ise her $i$ için $G^{(i)} \subseteq G_i$ olur.
:::

::: proof
$G^{(n)} = \{e\}$ olsun. @prop:hom-abelianization gereğince $G^{(i+1)}$, $G^{(i)}$ içinde normaldir ve $G^{(i)}/G^{(i+1)}$ bölüm grubu değişmelidir. Yani türetilmiş seri değişmeli çarpanlı bir alt normal seridir ve $G$ çözülebilirdir.

Tersine, $G_0 \supseteq \dots \supseteq G_n$ değişmeli çarpanlı bir alt normal seri olsun. $G^{(i)} \subseteq G_i$ olduğunu $i$ üzerinden tümevarımla gösteririz. $i = 0$ için iki taraf da $G$'dir. $G^{(i)} \subseteq G_i$ olsun. O zaman $G^{(i)}$ içindeki iki elemanın her komütatörü $G_i$ içindeki iki elemanın komütatörüdür, bu yüzden $G^{(i+1)} \subseteq G_i'$ olur. $G_i/G_{i+1}$ değişmelidir, bu yüzden @prop:hom-abelianization gereğince $G_i' \subseteq G_{i+1}$ olur. Dolayısıyla $G^{(i+1)} \subseteq G_{i+1}$ olur. $i = n$ için bu, $G^{(n)} \subseteq \{e\}$ verir.
:::

::: lean prop:solv-derived-criterion
:::

Türetilmiş seri aşağı inmenin en hızlı yoludur: değişmeli çarpanlı hiçbir seri $\{e\}$'ye daha az adımda ulaşamaz. Bunun için gereken adım sayısı $G$ grubunun türetilmiş uzunluğudur. $S_4$ grubunun türetilmiş uzunluğu 3'tür. $\{e\}$'den farklı bir değişmeli grubun türetilmiş uzunluğu 1'dir. $S_3$ ve $D_n$ değişmeli olmadıklarında türetilmiş uzunlukları 2'dir.

Sonlu bir grup için çözülebilirlik, Bölüm 9'daki bileşim çarpanlarından da okunabilir.

::: proposition prop:solv-composition (Çözülebilir gruplar ve bileşim çarpanları)
Sonlu bir $G$ grubu, ancak ve ancak bütün bileşim çarpanları asal mertebeli devirli gruplarsa çözülebilirdir.
:::

::: proof
Bütün bileşim çarpanları asal mertebeliyse bir bileşim serisi, değişmeli çarpanlı bir alt normal seridir. Tersine, $G$ çözülebilir olsun ve değişmeli çarpanlı bir alt normal seri alalım. Her $G_i/G_{i+1}$ çarpanı sonlu bir değişmeli gruptur ve bir bileşim serisi vardır. Karşılık teoremi (@thm:hom-correspondence) gereğince bu serinin terimleri, $G_{i+1} \subseteq H \subseteq G_i$ olan alt gruplar $H$ için $H/G_{i+1}$ biçimindedir. Üçüncü izomorfizma teoremi (@thm:hom-third-isomorphism) gereğince bu $H$ alt grupları, $G_i$'den $G_{i+1}$'e giden adımı basit ve değişmeli çarpanlarla doldurur. Değişmeli basit bir grup asal mertebeli devirlidir (@sec:alt-simplicity). Bunu her $i$ için yapmak, bütün çarpanları asal mertebeli olan bir bileşim serisi verir. Jordan-Hölder teoremi (@thm:jh-jordan-holder) gereğince $G$'nin her bileşim serisi aynı çarpanlara sahiptir.
:::

## Simetrik gruplar

$S_1$ ve $S_2$ grupları değişmelidir, $S_3$ ve $S_4$ grupları ise yukarıdaki serilerle çözülebilirdir. $n = 5$'ten itibaren $S_n$ grubunun türetilmiş serisi $A_n$'de durur; @fig:solv-s5-stuck bunu $n = 5$ için gösterir.

::: theorem thm:solv-sn (Çözülebilir simetrik gruplar)
$S_n$ simetrik grubu ancak ve ancak $n \leq 4$ ise çözülebilirdir. $n \geq 5$ için $S_n' = A_n$ ve $A_n' = A_n$ olur.
:::

::: proof
$n \leq 4$ için yukarıda değişmeli çarpanlı bir seri bulduk. $n \geq 5$ olsun. $S_n/A_n$ bölüm grubunun mertebesi 2'dir, bu yüzden değişmelidir ve @prop:hom-abelianization gereğince $S_n' \subseteq A_n$ olur. $S_n'$ alt grubu $S_n$ içinde normaldir ve $S_n$ değişmeli olmadığı için $\{e\}$ değildir. @cor:alt-normal-sn gereğince $S_n' = A_n$ olur. Sonra $A_n'$, $A_n$'nin normal bir alt grubudur ve $A_n$ basittir (@thm:alt-an-simple). Yani $A_n' = \{e\}$ ya da $A_n' = A_n$ olur. Birincisi $A_n$'yi değişmeli yapardı, ama $(1\ 2\ 3)$ ve $(1\ 2\ 4)$ birbiriyle değişmeli değildir. Dolayısıyla $A_n' = A_n$ olur. O zaman bütün $i \geq 1$ için $S_n^{(i)} = A_n \neq \{e\}$ olur ve @prop:solv-derived-criterion gereğince $S_n$ çözülebilir değildir.
:::

::: lean thm:solv-sn
:::

::: figure fig:solv-s5-stuck {fig=a3-solv-s5-stuck width=0.85}
$S_5$ grubunun türetilmiş serisi. İlk adım 120'den 60'a iner ve bölüm grubu $\mathbb{Z}/2$'dir. Ondan sonra $A_5$'in komütatör alt grubu yine $A_5$'tir ve seri hiçbir zaman $\{e\}$'ye ulaşmaz.
:::

## Türetilmiş serinin hesaplanması

Üreteçlerle verilen bir permütasyon grubu için türetilmiş seriyi, elemanları listelemeden hesaplarız. İki olgu bunu mümkün kılar. $G = \langle S \rangle$ olsun.

1. $G'$ komütatör alt grubu, $s, t \in S$ için $[s, t]$ komütatörlerini içeren, $G$'nin en küçük normal alt grubudur. Ona $N$ deyin. $G'$ normaldir ve bu komütatörleri içerir, bu yüzden $N \subseteq G'$ olur. $G/N$ içinde üreteçlerin görüntüleri ikişer ikişer birbiriyle değişmelidir, bu yüzden $G/N$ değişmelidir ve @prop:hom-abelianization gereğince $G' \subseteq N$ olur.
2. $H = \langle T \rangle$ alt grubu, her $s \in S$ ve $t \in T$ için $s t s^{-1} \in H$ ise $G$ içinde normaldir. O zaman her $s$ üreteci için $sHs^{-1} \subseteq H$ olur. Sonlu bir grupta $s^{-1}$, $s$'nin bir kuvvetidir, bu yüzden aynısı $s^{-1}$ için de geçerlidir ve dolayısıyla $G$'nin her elemanı için de geçerlidir.

::: algorithm alg:solv-derived-series (Türetilmiş seri)
Girdi: bir $G$ grubunu üreten $S$ permütasyon kümesi. Çıktı: $G$'nin türetilmiş serisinin terimlerinin mertebeleri.

1. $T$'yi, $s, t \in S$ için birim eleman olmayan $[s, t]$ komütatörlerine eşitleyin. $H = \langle T \rangle$ olsun.
2. Her $t \in T$ ve $s \in S$ için $s t s^{-1} \in H$ olup olmadığını test edin. Değilse $s t s^{-1}$'i $T$'ye ekleyin ve $H$'yi büyütün. Her test geçilene kadar tekrarlayın. O zaman $H = G'$ olur.
3. $|H|$'yi kaydedin. $|H| = 1$ ise durun: $G$ çözülebilirdir. $|H| = |G|$ ise durun: $G' = G$ olur ve $G$ çözülebilir değildir. Aksi hâlde $S$'yi $T$ ile, $G$'yi $H$ ile değiştirin ve 1. adıma gidin.
:::

Testler ve mertebeler, Schreier-Sims algoritmasıyla (@alg:alt-schreier-sims) kurulan bir sabitleyen zincirinden gelir. `solvable` paketi, 2. adımdaki normal kapanışı şöyle hesaplar.

```go file=examples/A3/solvable/solvable.go region=closure
var gens []perm.Perm
for _, x := range s {
    if !isIdentity(x) {
        gens = append(gens, x)
    }
}
h := New(g.N, gens)
for i := 0; i < len(h.Gens); i++ {
    for _, y := range g.Gens {
        c := perm.Mul(perm.Mul(y, h.Gens[i]), y.Inv())
        if !h.Chain.Contains(c) {
            h = New(g.N, append(h.Gens, c))
        }
    }
}
return h
```

Döngü, $H$'nin üreteçleri üzerinde çalışırken yeni üreteçler listenin sonuna eklenir. Bu yüzden döngü yalnızca $H$, $G$'nin her üreteciyle eşleme altında kapalı olduğunda durur. Türetilmiş seri bu adımı tekrarlar.

```go file=examples/A3/solvable/solvable.go region=derived
orders := []*big.Int{g.Order()}
for {
    h := Derived(g)
    if h.Order().Cmp(g.Order()) == 0 {
        return orders // G' = G: the series is stuck
    }
    orders = append(orders, h.Order())
    if h.Order().Cmp(big.NewInt(1)) == 0 {
        return orders // G is solvable
    }
    g = h
}
```

`examples/A3/solvable/` içindeki testler şu mertebeleri verir. Küp grubu, @sec:alt-puzzles kısmındaki Rubik küpünün grubudur ve altı yüz çevirmesiyle üretilir.

| Grup | Türetilmiş serinin mertebeleri |
|---|---|
| $S_4$ | $24, 12, 4, 1$ |
| $S_5$ | $120, 60$, sonra $A_5' = A_5$ |
| $S_6$ | $720, 360$, sonra $A_6' = A_6$ |
| $D_4$, $Q_8$ | $8, 2, 1$ |
| $D_6$ | $12, 3, 1$ |
| $D_8$ | $16, 4, 1$ |
| 3 modülünde Heisenberg grubu | $27, 3, 1$ |
| küp grubu | $43\,252\,003\,274\,489\,856\,000$, $21\,626\,001\,637\,244\,928\,000$, sonra $G'' = G'$ |

Küp grubunun komütatör alt grubunun indeksi 2'dir ve bu alt grup, kendisinin komütatör alt grubuna eşittir. Yani küp grubu çözülebilir değildir. İndeksin 2 olmasının küpün üzerinde görebileceğiniz bir nedeni var. Bir çeyrek tur, dört köşeyi bir 4-devir hâlinde hareket ettirir, bu yüzden sekiz köşenin permütasyonunun işareti, küp grubundan $\{\pm 1\}$ üzerine bir homomorfizmadır. Çekirdeğinin indeksi 2'dir ve @prop:hom-abelianization gereğince $G'$'yi içerir, dolayısıyla çekirdek $G'$'dir.

::: check chk:solv-solvable
1. $D_4$ grubunun ve $\mathbb{Z}/2 \times S_3$ grubunun türetilmiş serisini yazın.
2. $A_4 \times \mathbb{Z}/5$ çözülebilir mi? $A_5 \times \mathbb{Z}/2$ çözülebilir mi?
3. Değişmeli çarpanlı bir serinin her terimi, türetilmiş serinin karşılık gelen terimini neden içerir?
:::

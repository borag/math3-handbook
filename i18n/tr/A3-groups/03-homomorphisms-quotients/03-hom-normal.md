---
title: Normal alt gruplar
source: content/A3-groups/03-homomorphisms-quotients/03-hom-normal.md
source_hash: "a2cb96e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cos-cosets kısmında $S_3$ grubunda $\langle (1\ 2) \rangle$ alt grubunun sol ve sağ yan kümeleri birbirinden farklıdır (@fig:cos-left-right). $A_3 = \langle (1\ 2\ 3) \rangle$ dönmeleri için ise aynıdır: iki bölüntü de $A_3$ ve üç transpozisyonun kümesidir. Sol ve sağ yan kümeleri aynı olan alt gruplar, bölebileceğimiz alt gruplardır. Bunu @sec:hom-quotients kısmında göreceğiz.

## Tanım ve testler

::: definition def:hom-normal (Normal alt grup)
$G$ içindeki her $g$ için $gNg^{-1} = N$ ise $G$ grubunun $N$ alt grubuna bir **normal alt grup** (normal subgroup) denir. Burada $gNg^{-1} = \{gng^{-1} : n \in N\}$ kümesidir. Bunu $N \trianglelefteq G$ ile yazarız.
:::

::: lean def:hom-normal
:::

::: proposition prop:hom-normal-test (Normallik testleri)
$G$ grubunun bir $N$ alt grubu için aşağıdakiler denktir:

1. Her $g \in G$ ve $n \in N$ için $gng^{-1} \in N$;
2. Her $g \in G$ için $gNg^{-1} = N$, yani $N$ normaldir;
3. Her $g \in G$ için $gN = Ng$;
4. $N$'nin her sol yan kümesi, $N$'nin bir sağ yan kümesidir.
:::

::: proof
($1 \Rightarrow 2$) 1. madde her $g$ için $gNg^{-1} \subseteq N$ verir. Bunu $g^{-1}$ için uygularsak $g^{-1}Ng \subseteq N$ olur. Bunu $g$ ile eşlersek $N \subseteq gNg^{-1}$ bulunur.

($2 \Rightarrow 3$) $gNg^{-1} = N$ eşitliğini sağdan $g$ ile çarpın: $gN$ içindeki her $gn$ elemanı $(gng^{-1})g$ elemanına eşittir ve bu eleman $Ng$ içindedir. Aynı biçimde $Ng \subseteq gN$ olur.

($3 \Rightarrow 4$) $gN$ sol yan kümesi, $Ng$ sağ yan kümesidir.

($4 \Rightarrow 1$) Bir $g'$ için $gN = Ng'$ olsun. $gN$ yan kümesi $g$ elemanını içerir, $Ng$ sağ yan kümesi de $g$ elemanını içerir. Sağ yan kümeler bir bölüntü oluşturur, bu yüzden $Ng' = Ng$ ve $gN = Ng$ olur. O zaman $N$ içindeki bir $n$ için, $N$ içindeki bir $n'$ ile $gn = n'g$ yazılır ve $gng^{-1} = n' \in N$ olur.
:::

::: lean prop:hom-normal-test
:::

Uygulamada kullanılacak olan 1. testtir. Bu test, $N$'nin $G$'nin tüm elemanlarıyla eşleme altında kapalı olduğunu söyler: normal bir alt grup, tam eşlenik sınıflarının birleşimidir. @fig:hom-conjugation içindeki resimde altıgenin $s$ yansımasının bir eşleniği $r^2 s$'dir, dolayısıyla $\langle s \rangle$, $D_6$ içinde normal değildir.

::: proposition prop:hom-kernel-normal (Çekirdekler normaldir)
$\varphi : G \to H$ homomorfizmasının çekirdeği, $G$'nin normal bir alt grubudur.
:::

::: proof
$\varphi(n) = e$ ise $\varphi(gng^{-1}) = \varphi(g)\,e\,\varphi(g)^{-1} = e$ olur.
:::

::: lean prop:hom-kernel-normal
:::

::: proposition prop:hom-index-two (İndeks iki)
$G$ içinde indeksi 2 olan bir $N$ alt grubu normaldir.
:::

::: proof
İki sol yan küme vardır: $N$ ve onun tümleyeni $G \setminus N$. Aynı biçimde iki sağ yan küme vardır: $N$ ve $G \setminus N$. Bu yüzden $N$ içindeki $g$ için $gN = N = Ng$ olur. $N$ içinde olmayan $g$ için $gN = G \setminus N = Ng$ olur. @prop:hom-normal-test içindeki 3. test sağlanır.
:::

::: lean prop:hom-index-two
:::

::: example ex:hom-normal-examples (Normal alt gruplar)
1. Değişmeli bir grubun her alt grubu normaldir, çünkü $gng^{-1} = n$ olur. Her grubun $\{e\}$ ve $G$ alt grupları normaldir.
2. Merkez $Z(G)$ normaldir, çünkü onun elemanı $z$ için $gzg^{-1} = z$ olur.
3. $\mathrm{SL}_n(\mathbb{R})$, $\mathrm{GL}_n(\mathbb{R})$ içinde normaldir ve $A_n$, $S_n$ içinde normaldir. Bunlar sırasıyla $\det$ ve $\operatorname{sgn}$ homomorfizmalarının çekirdekleridir.
4. $\langle r \rangle$ dönmelerinin $D_n$ içindeki indeksi 2'dir, bu yüzden normal bir alt grup oluştururlar.
5. $\langle (1\ 2) \rangle$, $S_3$ içinde normal değildir: eşleniği $(1\ 3)(1\ 2)(1\ 3)^{-1} = (3\ 2)$ onun içinde değildir.
6. $S_4$ içinde $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ alt grubu normaldir. @ex:hom-conjugate-permutations örneğine göre ayrık iki transpozisyonun çarpımının eşleniği yine böyle bir çarpımdır ve $V$ bunların üçünü de içerir.
:::

## Normallik geçişken değildir

::: pitfall pit:hom-normal-not-transitive (Normal bir alt grubun normal alt grubu)
$K \trianglelefteq N$ ve $N \trianglelefteq G$ ise $K$'nin $G$ içinde normal olması gerekmez. $D_4$ içinde $N = \{e, r^2, s, r^2 s\}$ ve $K = \langle s \rangle = \{e, s\}$ olsun. O zaman $N$'nin $D_4$ içindeki indeksi 2'dir ve $K$'nin $N$ içindeki indeksi 2'dir. Bu yüzden @prop:hom-index-two gereğince ikisi de normaldir. Ama $rsr^{-1} = r^2 s$ elemanı $K$ içinde değildir, dolayısıyla $K$, $D_4$ içinde normal değildir.
:::

## Üreteçlerle bir test

Bir alt grubun normalliğini @prop:hom-normal-test önermesinin 1. maddesiyle test etmek için her $g$ ve her $n$ elemanını denememiz gerekmez.

::: algorithm alg:hom-normal-test (Normallik testi)
Girdi: $g_1, \dots, g_k$ üreteçlerine sahip sonlu bir $G$ grubu ve $n_1, \dots, n_l$ üreteçlerine sahip bir $N$ alt grubu. Çıktı: $N$'nin $G$ içinde normal olup olmadığı.

1. 1'den $k$'ye kadar her $i$ için ve 1'den $l$'ye kadar her $j$ için:
2. | $g_i n_j g_i^{-1}$ elemanı $N$ içinde değilse “normal değil” döndürün.
3. “Normal” döndürün.
:::

Test doğrudur. Her $g_i n_j g_i^{-1}$ elemanı $N$ içindeyse, $c_{g_i}$ homomorfizması $N$'nin bir üreteç kümesini $N$ içine gönderir. Bu yüzden onların her kelimesini $N$ içine gönderir ve $g_i N g_i^{-1} \subseteq N$ olur. $c_{gh} = c_g c_h$ olduğundan, $gNg^{-1} \subseteq N$ koşulunu sağlayan $g$ elemanlarının kümesi çarpım altında kapalıdır. Sonlu bir grupta $g$'nin tersi $g$'nin bir kuvvetidir, bu yüzden bu küme $\langle g_1, \dots, g_k \rangle = G$ grubunu içerir. `quotient` paketi bu döngüyü bir Cayley tablosu üzerinde çalıştırır. Burada `t[a][b]`, $ab$ çarpımıdır:

```go file=examples/A3/quotient/quotient.go region=normal
for _, g := range gGens {
    for _, x := range nGens {
        y := t[t[g][x]][inv[g]] // g x g^(-1)
        if !slices.Contains(n, y) {
            return false
        }
    }
}
```

Paketin testleri bu testi, dört grubun tüm alt gruplarında her $g$ ve $n$ için yapılan tam testle karşılaştırır. $S_3$'ün 6 alt grubundan 3'ü normaldir. $D_4$'ün 10 alt grubundan 6'sı normaldir. $A_4$'ün 10 alt grubundan 3'ü normaldir. $S_4$'ün 30 alt grubundan 4'ü normaldir: $\{e\}$, $V$, $A_4$ ve $S_4$.

::: check chk:hom-normal
1. $\langle r^2 \rangle$, $D_4$ içinde normal mi? $\langle s \rangle$ normal mi?
2. $\{1, -1, i, -i\}$ kümesinin $Q_8$ içinde normal olduğunu gösterin.
3. $N \le G$ olsun ve $N$, kendi mertebesindeki tek alt grup olsun. $N$ neden normaldir?
:::

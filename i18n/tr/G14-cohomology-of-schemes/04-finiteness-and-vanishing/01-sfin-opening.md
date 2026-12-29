---
title: "Derecesi 4 olan bir eğri"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/01-sfin-opening.md
source_hash: "46295eb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eksik bir tek terimli

$k$ bir cisim ve $C \subset \mathbb{P}^3_k$ aşağıdaki dönüşümün görüntüsü olsun:
$$ \mathbb{P}^1_k \to \mathbb{P}^3_k , \qquad (s : t) \mapsto (s^4 : s^3t : st^3 : t^4) . $$ {#eq:sfin-quartic}
@exr:cpsp-rational-quartic gereğince bu dönüşüm bir kapalı daldırmadır ve $\mathcal{O}_C(1)$, $\mathbb{P}^1$'in $\mathcal{O}(4)$ demetidir. Demek ki $H^0(C, \mathcal{O}_C(1))$, $s$ ve $t$'ye göre derecesi $4$ olan formların uzayıdır. Boyutu $5$'tir. $\mathbb{P}^3$ üzerindeki doğrusal formlar yalnızca @eq:sfin-quartic içindeki dört tek terimliyi verir. $s^2t^2$ kesiti hiçbir doğrusal formun kısıtlaması değildir (@fig:sfin-quartic).

::: figure fig:sfin-quartic {fig=g14-sfin-quartic width=0.95}
$H^0(C, \mathcal{O}_C(m))$'deki $s^{4m-e}t^e$ tek terimlilerinin $e$ üsleri. Dolu bir nokta, $\mathbb{P}^3$ üzerinde derecesi $m$ olan bir tek terimlinin kısıtlamasıdır. $m = 1$ için $2$ üssü eksiktir. $m = 2$ ve $m = 3$ için hiçbir üs eksik değildir.
:::

Boşluğu kohomoloji ölçer. $\mathcal{I}$, $C$'nin ideal demeti, $m \in \mathbb{Z}$ ve $S_m$, $\mathbb{P}^3$ üzerinde derecesi $m$ olan formların uzayı olsun. $H^1(\mathbb{P}^3, \mathcal{O}(m))$ grubu @thm:cpsp-cohomology gereğince $0$'dır. Demek ki $0 \to \mathcal{I}(m) \to \mathcal{O}(m) \to \mathcal{O}_C(m) \to 0$ dizisi şu tam diziyi verir:
$$ 0 \to H^0(\mathcal{I}(m)) \to S_m \to H^0(\mathcal{O}_C(m)) \to H^1(\mathcal{I}(m)) \to 0 . $$ {#eq:sfin-gap}
Demek ki $H^1(\mathbb{P}^3, \mathcal{I}(m))$, $\mathcal{O}_C(m)$'nin kesitlerinin, formların kısıtlamaları modülündeki uzayıdır. $h^1(\mathcal{I}(1)) = 1$ olduğunu bulduk.

## Boşluk kapanır

Daha büyük bir $m$ için hangi üsler geçer? $x_0, x_1, x_2, x_3$'e göre derecesi $m$ olan bir tek terimlinin kısıtlaması, $e$, $\{0, 1, 3, 4\}$'ten $m$ sayının bir toplamı olmak üzere, $s^{4m-e}t^e$'dir. İki sayı, $0$'dan $8$'e bütün toplamları verir:
$$ 0, \quad 1, \quad 2 = 1 + 1, \quad 3, \quad 4, \quad 5 = 1 + 4, \quad 6 = 3 + 3, \quad 7 = 3 + 4, \quad 8 = 4 + 4 . $$
$m \geq 2$ ise ve $m$ sayı $0$'dan $4m$'ye bütün toplamları veriyorsa, bir $0$ ya da $4$ sayısı daha eklemek $0$'dan $4m + 4$'e bütün toplamları verir. Demek ki bütün $m \geq 2$ için $h^1(\mathcal{I}(m)) = 0$'dır. $m \leq 0$ için de $0$'dır, çünkü $H^0(\mathcal{O}_C(m))$ ya $0$'dır ya da yalnızca sabitlerden oluşur. Toplamda, tek bir derecede, tek bir sınıf eksiktir.

Bu bir yasa mıdır, yoksa rastlantı mı? $d \geq 3$ ve aşağıdaki dönüşümün görüntüsü olan $C_d$ eğrisini alalım:
$$ (s : t) \mapsto (s^d : s^{d-1}t : st^{d-1} : t^d) . $$
Her $m \geq 0$ için $m$ sayının $j$ tanesini $\{d - 1, d\}$'den, öteki $m - j$ tanesini $\{0, 1\}$'den alın. Bunların toplamları $j(d - 1)$'den $jd + m - j$'ye bütün tam sayılardır. Bu bir $B_j$ bloğudur. $B_j$ ile $B_{j+1}$ arasındaki tam sayıların sayısı, pozitifse, şudur:
$$ (j + 1)(d - 1) - (jd + m - j) - 1 = d - 2 - m $$
Blokların arasında böyle $m$ aralık vardır. Dönüşüm, $d = 4$ için olan halkaların aynılarıyla, $\mathcal{O}_{C_d}(1) = \mathcal{O}(d)$ olan bir kapalı daldırmadır. Demek ki $\mathcal{I}_d$ ideal demeti için şu geçerlidir:
$$ h^1(\mathcal{I}_d(m)) = m(d - 2 - m) \quad \text{şu aralıkta: } 0 \leq m \leq d - 2 , \qquad h^1(\mathcal{I}_d(m)) = 0 \quad \text{öteki durumlarda.} $$ {#eq:sfin-gaps}

| $d$ | $m = 0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- |
| $3$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $0$ | $2$ | $2$ | $0$ | $0$ | $0$ |
| $6$ | $0$ | $3$ | $4$ | $3$ | $0$ | $0$ |
| $7$ | $0$ | $4$ | $6$ | $6$ | $4$ | $0$ |

`examples/G14/regularity` programı aynı sayıları, @eq:sfin-gap içindeki $S_m \to H^0(\mathcal{O}_{C_d}(m))$ dönüşümlerinin ranklarından bulur.

## İki soru

Her satırda boşluklar sona erer, ama bütün satırlar için geçerli bir sınır yoktur. *Böyle boşluklar neden sona ermek zorundadır ve nerede sona erer?*

Kısım 4.2 birinci soruyu, projektif bir şema üzerindeki her $\mathcal{F}$ koherent demeti için cevaplar: $H^i(\mathcal{F}(m))$ grupları sonludur ve $i > 0$ olanlar bütün büyük $m$'ler için $0$'dır. Kısım 4.7 ikinci soruyu cevaplar. $\mathcal{F}$'ye, sıfırların nerede başladığını söyleyen bir sayı bağlar ve $\mathcal{I}_d$ için bu sayı $d - 1$'dir.

::: check chk:sfin-opening

1. $C_5$ ve $m = 1, 2, 3$ için hangi üsler eksiktir?
2. $C$ üzerinde $s^2t^2$'nin dört koordinatın her biriyle çarpımı, $\mathbb{P}^3$ üzerinde derecesi $2$ olan bir formun kısıtlamasıdır. Bu formları bulun. Bu, $s^2t^2$'nin $H^1(\mathcal{I}(1))$'deki sınıfı hakkında ne söyler?
3. Burulmuş kübik $C_3$'tür. $\mathcal{O}_{C_3}(m)$'nin her kesitinin bir formun kısıtlaması olduğunu bloklarla gösterin.
:::

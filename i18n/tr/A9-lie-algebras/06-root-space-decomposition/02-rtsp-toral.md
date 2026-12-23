---
title: "Toral alt cebirler"
source: content/A9-lie-algebras/06-root-space-decomposition/02-rtsp-toral.md
source_hash: "9f67a003"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_3$'teki köşegen matrisler birbiriyle değişmelidir ve her biri $\mathfrak{sl}_3$ üzerinde köşegenleştirilebilir bir operatörle etki eder. Genel bir $L$'de bakılacak bir matris yoktur. Yalnızca ikinci özelliği isteriz; birincisi bundan çıkar.

## Yarı basit elemanlardan oluşan alt cebirler

::: definition def:rtsp-toral (Toral alt cebir)
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri olsun. $T$, $L$'nin bir alt cebiri olsun ve $T$'nin her elemanı $L$'nin bir [[semisimple-element-lie|yarı basit elemanı]] olsun. O zaman $T$'ye $L$'nin bir **toral alt cebir**i (toral subalgebra) denir. Maksimal toral alt cebir, daha büyük hiçbir toral alt cebirin içinde bulunmayan bir toral alt cebirdir.
:::

::: lean def:rtsp-toral
:::

Demek ki her $x \in T$ için $\operatorname{ad} x : L \to L$ köşegenleştirilebilirdir. Ad, tersinir köşegen matrislere tor denilen matris gruplarından gelir.

::: proposition prop:rtsp-toral-abelian (Toral alt cebirler değişmelidir) {lean="none: Mathlib has no toral subalgebras; it works with Cartan subalgebras instead"}
$T$, $\mathbb{C}$ üzerinde yarı basit bir $L$ Lie cebirinin bir toral alt cebiri olsun. O zaman her $x, y \in T$ için $[x, y] = 0$'dır.
:::

::: proof
$x \in T$ olsun. $\operatorname{ad} x$ operatörü $L$ üzerinde köşegenleştirilebilirdir ve $T$'yi $T$'nin içine götürür. Demek ki $T$'ye kısıtlaması köşegenleştirilebilirdir (@lem:inv-restriction-diagonalizable). Bu kısıtlamanın her özdeğerinin $0$ olduğunu gösteririz. O zaman $\operatorname{ad} x$, $T$ üzerinde $0$'dır; iddia da budur.

$y \in T$ sıfırdan farklı olsun ve bir $a \in \mathbb{C}$ için $[x, y] = ay$ olsun. O zaman $(\operatorname{ad} y)(x) = -ay$ ve $(\operatorname{ad} y)^2(x) = [y, -ay] = 0$'dır. $y \in T$ olduğundan $\operatorname{ad} y$ operatörü de köşegenleştirilebilirdir. Köşegenleştirilebilir bir $S$ operatörü için $\ker S^2 = \ker S$'dir. Demek ki $(\operatorname{ad} y)(x) = 0$, yani $ay = 0$'dır. $y \neq 0$ olduğundan $a = 0$'dır.
:::

::: example ex:rtsp-toral-sl2 ($\mathfrak{sl}_2$'deki doğrular)
@ex:ssla-sl2-types örneğine göre $\mathfrak{sl}_2(\mathbb{C})$'nin bir $x$ elemanı $\det x \neq 0$ olduğunda, ayrıca $x = 0$ olduğunda yarı basittir. Demek ki $\det x \neq 0$ olduğunda $\mathbb{C}x$ doğrusu toraldır. Örneğin $\mathbb{C}h$ ve $\mathbb{C}(e + f)$ toraldır. $\mathbb{C}e$ doğrusu toral değildir, çünkü $\operatorname{ad} e$ nilpotenttir ve $0$ değildir.

Daha büyük hiçbir $T$ toral alt cebiri yoktur. Böyle bir alt cebir bağımsız iki $x$ ve $y$ elemanı içerirdi ve bunlar birbiriyle değişmeli olurdu. Oysa $\mathfrak{sl}_2$'de $x \neq 0$ ile değişmeli olan elemanlar $x$'in katlarıdır. $a \neq 0$ olmak üzere $x = ae + bh + cf$ ve $y = pe + qh + rf$ için $[x, y] = 0$ denklemi $2(bp - aq) = 0$, $ar - cp = 0$ ve $2(cq - br) = 0$ der. Demek ki $q = bp/a$ ve $r = cp/a$, yani $y = (p/a)x$'tir. $b \neq 0$ ve $c \neq 0$ durumları benzerdir.
:::

::: pitfall pit:rtsp-toral-span (Yarı basit elemanlar bir alt uzay oluşturmaz)
Yarı basit elemanların germesi, yarı basit olmayan elemanlar içerebilir. $\mathfrak{sl}_2$'de $h$ ve $h + 2e$ elemanlarının determinantı $-1$'dir, dolayısıyla ikisi de yarı basittir. Farkları $-2e$'dir ve bu eleman ad-nilpotenttir. @def:rtsp-toral tanımındaki koşul $T$'nin her elemanı üzerinedir ve bir taban üzerinde yapılan bir test yetmez. Tabanın elemanları birbiriyle değişmeli olduğunda yeter (@prop:rtsp-commuting-toral).
:::

Birbiriyle değişmeli elemanlar üzerindeki test için ikiden çok operatörün ortak özvektör tabanı gerekir. İki operatör durumu @thm:inv-simultaneous-diagonal teoremidir.

::: lemma lem:rtsp-common-basis (Birbiriyle değişmeli birçok operatör) {lean="none: simultaneous diagonalization of a family of commuting operators in the book form; Mathlib states it differently"}
$S_1, \dots, S_r$, $\mathbb{C}$ üzerinde sonlu boyutlu bir $V$ uzayının köşegenleştirilebilir operatörleri olsun ve her $i, j$ için $S_iS_j = S_jS_i$ olsun. O zaman $V$'nin, vektörleri her $S_i$'nin özvektörü olan bir tabanı vardır.
:::

::: proof
$r$ üzerinden tümevarım kullanırız. $r = 1$ için bu, köşegenleştirilebilirin tanımıdır. $r > 1$ için $V = E_1 \oplus \dots \oplus E_s$, $S_r$'nin özuzaylarına ayrışım olsun. Her $E_j$, $S_1, \dots, S_{r-1}$ altında değişmezdir (@prop:inv-commuting-eigenspaces) ve bunların $E_j$'ye kısıtlamaları köşegenleştirilebilirdir (@lem:inv-restriction-diagonalizable). Tümevarımla her $E_j$'nin, $S_1, \dots, S_{r-1}$'in ortak özvektörlerinden oluşan bir tabanı vardır. Bunlar $E_j$'nin içinde olduklarından $S_r$'nin de özvektörleridir. $E_1, \dots, E_s$'nin tabanları birlikte $V$'nin bir tabanını oluşturur.
:::

::: proposition prop:rtsp-commuting-toral (Birbiriyle değişmeli yarı basit elemanlar) {lean="none: needs toral subalgebras, which Mathlib does not have"}
$x_1, \dots, x_r$, $L$'nin birbiriyle değişmeli yarı basit elemanları olsun. O zaman germeleri bir toral alt cebirdir. $T$ bir toral alt cebir ve $x \in L$, $[x, T] = 0$ olan yarı basit bir eleman ise $T + \mathbb{C}x$ bir toral alt cebirdir.
:::

::: proof
İçindeki bütün parantezler $0$ olduğundan germe bir alt cebirdir. $\operatorname{ad} x_i$ operatörleri köşegenleştirilebilirdir ve $[\operatorname{ad} x_i, \operatorname{ad} x_j] = \operatorname{ad}[x_i, x_j] = 0$ olduğundan birbiriyle değişmelidir. Ortak bir özvektör tabanında (@lem:rtsp-common-basis) her $\operatorname{ad}(c_1x_1 + \dots + c_rx_r)$ köşegendir. Demek ki germenin her elemanı yarı basittir. İkinci iddia için $T$'nin bir tabanını $x$ ile birlikte alın. Bu elemanlar @prop:rtsp-toral-abelian ve varsayım gereğince birbiriyle değişmelidir.
:::

## Sıfırdan farklı bir toral alt cebir vardır

$0$ alt cebiri toraldır, dolayısıyla toral alt cebirler vardır. Bize daha fazlası gerekir.

::: lemma lem:rtsp-toral-exists (Varlık) {lean="none: needs toral subalgebras and the abstract Jordan decomposition; Mathlib has neither"}
$\mathbb{C}$ üzerindeki her yarı basit $L$ Lie cebirinin sıfırdan farklı bir toral alt cebiri vardır. Demek ki maksimal toral alt cebirleri $0$ değildir.
:::

::: proof
Bir $x \in L$ için yarı basit parçanın $x_s \neq 0$ olduğunu varsayın. O zaman $\mathbb{C}x_s$ bir toral alt cebirdir ve $0$ değildir.

Şimdi her $x \in L$ için $x_s = 0$ olduğunu varsayın. O zaman $x = x_n$'dir, dolayısıyla her $x$ için $\operatorname{ad} x$ nilpotenttir. @thm:nsol-engel gereğince $L$ nilpotent bir Lie cebiridir. Demek ki $L$ çözülebilirdir (@prop:nsol-nilpotent-solvable) ve $\operatorname{Rad} L = L \neq 0$'dır. Bu, $L$'nin yarı basitliğiyle çelişir.

Son iddia için $T \neq 0$ toral olsun. $T$'yi içeren toral alt cebirler arasında boyutu en büyük olan biri maksimaldir ve $0$ değildir. $0$'a eşit bir maksimal toral alt cebir $T$'nin içinde olurdu ve maksimal olmazdı.
:::

::: example ex:rtsp-toral-sl3 ($\mathfrak{sl}_3$'ün iki toral alt cebiri)
$z = \operatorname{diag}(1, 1, -2)$'nin gerdiği doğru toraldır. Maksimal değildir, çünkü izi $0$ olan bütün köşegen matrislerin $H$ düzleminin içindedir. $\mathfrak{sl}_3$'ün $z$ ile değişmeli elemanları, $2 \times 2$ bir bloğu ve $1 \times 1$ bir bloğu olan matrislerdir. Bunlar, $E_{12}$'yi içeren $4$ boyutlu bir uzay oluşturur. Bütün $H$ ile değişmeli elemanlar, @eq:rtsp-diagonal eşitliğinden, köşegen olanlardır. Demek ki $H$'nin dışındaki hiçbir eleman $H$ ile değişmeli değildir ve @prop:rtsp-toral-abelian gereğince $H$ maksimal bir toral alt cebirdir.
:::

Her iki örnekte de maksimal toral alt cebir, kendisiyle değişmeli olan her elemanı içerir. Kısım 6.4 bunu bütün $L$'ler için ispatlar.

::: check chk:rtsp-toral
1. $\mathfrak{sl}_3(\mathbb{C})$'de $E_{12} + E_{21}$'in gerdiği doğru toral mıdır?
2. $\mathfrak{sl}_3(\mathbb{C})$'de $E_{12} + E_{33} - E_{11}$'in gerdiği doğru toral mıdır?
3. $L = L_1 \oplus L_2$, yarı basit iki idealin toplamı ve $T_1 \subseteq L_1$ ile $T_2 \subseteq L_2$ toral alt cebirler olsun. $T_1 \oplus T_2$ toral mıdır?
:::

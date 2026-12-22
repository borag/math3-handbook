---
title: Alıştırmalar
source: content/T4-elliptic-curves/05-two-descent/exercises.md
source_hash: "aa623340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tdsc-image-origin {level=1}
$y^2 = x^3 - x$ eğrisinde $e_1 = 0$, $e_2 = 1$, $e_3 = -1$ alın. $\delta(0, 0)$, $\delta(1, 0)$ ve $\delta(-1, 0)$ değerlerini hesaplayın ve üç ikilinin çarpımının $(1, 1)$ olduğunu kontrol edin.
:::

::: exercise exr:tdsc-divisors {level=1}
2'nin ve 6'nın karesiz bölenlerini, her iki işaretle de listeleyin. $d_1$ birinci listeyi, $d_2$ ikinci listeyi tararsa kaç aday vardır ve bunlardan kaçı $d_1d_2 > 0$ testini geçer?
:::

::: exercise exr:tdsc-real-conic {level=1}
$2x^2 = -y^2 + 1$ denkleminin $\mathbb{R}$ üzerinde çözümü var mı? $\mathbb{Q}$ üzerinde? $2x^2 = -y^2 - 1$ denklemi için ne söylenebilir?
:::

::: exercise exr:tdsc-covering-x3-x {level=1}
$e_1 = 0$, $e_2 = 1$, $e_3 = -1$ için $y^2 = x^3 - x$ eğrisinin $C_{1,2}$ örtüsünü yazın. Bu örtü üzerinde $v = 0$ olan bir rasyonel nokta bulun ve bu noktanın eğri üzerindeki görüntüsünü bulun.
:::

::: exercise exr:tdsc-lean-mod8 {level=1 lean=true}
Lean'de `decide` ile 3'ün 8 modülünde kare olmadığını, yani `∀ x : ZMod 8, x ^ 2 ≠ 3` önermesini ispatlayın. Ayrıca 8 modülünde her karenin 0, 1 ya da 4 olduğunu ve 2'nin 8 modülünde kare olmadığını ispatlayın. @sec:tdsc-local ve @sec:tdsc-examples kısımlarının hangi adımları bu olguları kullanır?
:::

::: exercise exr:tdsc-x3-4x-isogeny {level=2}
@prop:tdsc-n2-n3 önermesi $y^2 = x^3 - 4x$ eğrisinin rankını tam 2-iniş ile bulur. Bunu @sec:tdsc-isogeny kısmındaki gibi 2-izojeni ile yeniden bulun. $\alpha$'nın $\pm 1$, $\pm 2$ olmak üzere dört sınıfın hepsine ulaştığını ve $y^2 = x^3 + 16x$ üzerinde $\bar{\alpha}$'nın yalnızca 1'e ulaştığını gösterin.
:::

::: exercise exr:tdsc-x3-9x-isogeny {level=2}
$y^2 = x^3 - 9x$ eğrisinin rankını 2-izojeni ile bulun. Eş eğri $y^2 = x^3 + 36x$ eğrisidir; bu eğrinin 2, 3 ve 6 adaylarını 2'deki ve 3'teki testlerle eleyin.
:::

::: exercise exr:tdsc-grid-36 {level=2}
$y^2 = x^3 - 36x$ için @fig:tdsc-grid içindeki ızgarayı alın. (a) 64 hücrenin kaçı gerçek testi geçemez? (b) $(2, 3)$, $(3, 6)$ ve $(-2, -2)$ ikililerine karşılık gelen tam sayı koordinatlı noktalar bulun. (c) @prop:tdsc-n6 önermesinin ispatını kullanarak $(2, 1)$ ikilisine hiçbir noktanın karşılık gelmediğini gösterin.
:::

::: exercise exr:tdsc-x3-5x {level=2}
$y^2 = x^3 + 5x$ eğrisinin rankını 2-izojeni ile bulun. $\alpha$'nın görüntüsünün $\{1, 5\}$ olduğunu gösterin, eş eğri $y^2 = x^3 - 20x$ üzerinde $\bar{\alpha} = -1$ olan bir nokta bulun ve 2 sınıfını 5'teki bir testle eleyin.
:::

::: exercise exr:tdsc-n7 {level=2}
$(25, 120)$ noktasının $E_7 : y^2 = x^3 - 49x$ üzerinde olduğunu kontrol edin ve $\delta$ altındaki görüntüsünü hesaplayın. @thm:tors-nagell-lutz teoremini kullanarak noktanın mertebesinin sonsuz olduğunu gösterin. Bu, 7 sayısı hakkında ne söyler?
:::

::: exercise exr:tdsc-congruent-table {level=2 compute=true}
@alg:tdsc-rank algoritmasını, $B = 100$ arama sınırıyla, $n \leq 50$ olan her karesiz $n$ için $E_n : y^2 = x^3 - n^2x$ eğrisinde çalıştırın. Selmer rankı $s > 0$ olan $n$'leri ve $f < s$ olan $n$'leri listeleyin. Boşluklar için sınırı yükseltin ve hangi boşluğu hiçbir sınırın kapatamayacağını söyleyin.
:::

::: exercise exr:tdsc-torsion-index {level=2}
$E$, rankı $r$ olan $\mathbb{Q}$ üzerinde bir eliptik eğri olsun ve $t$, $E(\mathbb{Q})$ içinde $2P = O$ olan $P$ noktalarının sayısı olsun. $|E(\mathbb{Q})/2E(\mathbb{Q})| = t \cdot 2^r$ olduğunu gösterin. @sec:tdsc-isogeny kısmındaki, mertebesi 2 olan yalnızca bir rasyonel noktası bulunan eğriler için bu ne verir?
:::

::: exercise exr:tdsc-doubling {level=3}
$E$, @eq:tdsc-full-two eğrisi olsun ve $y \neq 0$ olmak üzere $P = (x, y)$ olsun. Şunu gösterin:
$$ x(2P) - e_1 = \frac{\bigl((x - e_1)^2 - (e_1 - e_2)(e_1 - e_3)\bigr)^2}{4y^2} , $$
böylece @thm:tdsc-descent-hom teoreminin öngördüğü gibi $\delta(2P)$'nin birinci bileşeni 1 olur. Formülü $y^2 = x^3 - 36x$ eğrisinde $P = (-3, 9)$ için kontrol edin.
:::

::: exercise exr:tdsc-rational-roots {level=3}
$E : y^2 = (x - e_1)(x - e_2)(x - e_3)$ eğrisinde $e_i$'ler birbirinden farklı rasyonel sayılar olsun ve hepsi tam sayı olmasın. Her $ce_i$ tam sayı olacak şekilde bir $c > 0$ tam sayısı seçin. $(x, y) \mapsto (c^2x, c^3y)$ dönüşümünün $E(\mathbb{Q})$ grubunu, kökleri $c^2e_i$ tam sayıları olan bir eğrinin noktaları üzerine gönderdiğini ve $\delta$'yı değiştirmediğini gösterin. Buradan @thm:tdsc-image-finite ve @thm:tdsc-rank-formula teoremlerinin $E$ için geçerli olduğunu çıkarın.
:::

::: exercise exr:tdsc-odd-classes {level=3}
$p$ tek sayı olan bir asal olsun ve $c$, $p$ modülünde kare olmayan bir tam sayı olsun. (a) @prop:tdsc-local-test önermesini kullanarak $\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$ grubunun tam olarak 1, $c$, $p$ ve $cp$ sayılarının dört sınıfından oluştuğunu gösterin. (b) 10, 15, $-1$, $1/5$ ve 6 sayılarından hangileri $\mathbb{Q}_5$ içinde karedir? (c) Ancak ve ancak $p \equiv 1 \pmod 4$ ise $-1$ sayısının $\mathbb{Q}_p$ içinde bir kare olduğunu gösterin.
:::

::: exercise exr:tdsc-alpha-first {level=3}
$E_n : y^2 = x^3 - n^2x$ eğrisinde $T_1 = (0, 0)$ noktası, $a = 0$ ve $b = -n^2$ ile @sec:tdsc-isogeny kısmındaki $T$'nin görevini görür. Her $P$ noktası için $\alpha(P)$'nin $\delta(P)$'nin birinci bileşeni olduğunu gösterin. Buradan $\alpha$'nın görüntüsünün, $\delta$'nın görüntüsünün birinci bileşenlerinden oluşan küme olduğunu çıkarın ve bunu $n = 6$ için kontrol edin.
:::

::: exercise exr:tdsc-selmer-cubic-local {level=4 source=selmer1951}
@prop:tdsc-selmer-cubic önermesindeki Selmer kübiği $3x^3 + 4y^3 + 5z^3 = 0$, [@selmer1951] kaynağında incelenir. $\mathbb{R}$ üzerinde bir nokta, ayrıca $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$ üzerinde noktalar bulun. $\mathbb{Q}_2$ için $x = y = 1$ alın, $\mathbb{Q}_5$ için $y = 1$ ve $z = 0$ alın, $\mathbb{Q}_3$ için ise $x = 0$, $z = 1$ alın ve 7'ye yakın bir $y$ arayın.
:::

::: exercise exr:tdsc-quartic-model {level=4 source=birch1963}
Birch ve Swinnerton-Dyer, iniş işlemlerini $w^2 = g(M, N)$ biçiminde dördüncü dereceden denklemlerle yazılmış örtülerle makineyle yürüttüler [@birch1963]. $y^2 = x^3 - 36x$ eğrisinin, denklemleri $v^2 - 3u^2 = 6t^2$ ve $u^2 + w^2 = 2t^2$ olan $C_{-3,-1}$ örtüsünü alın. (a) Birinci koniği, $(u, v, t) = (1, 3, 1)$ noktasından geçen doğrularla parametrelendirin. (b) İkinci denklemde yerine koyarak $w^2 = g(M, N)$ biçiminde dördüncü dereceden bir denklem elde edin. (c) Bu denklemin iki rasyonel noktasını ve bunların eğri üzerindeki görüntülerini bulun.
:::

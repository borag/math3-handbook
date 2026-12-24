---
title: r parçayla daha büyük dereceler
source: content/D7-extremal-combinatorics/01-turan-stability/03-tstb-majorization.md
source_hash: "88df7aab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zykov simetrileştirmesi, Turán teoremini bir çizgeyi adım adım değiştirerek ispatlar (@sec:tur-more-proofs). $K_{r+1}$ içermeyen bir çizgeden $r$-parçalı bir çizgeye geçmenin ikinci bir yolu vardır. Bu yolu Erdős buldu ve yol, köşeler üzerinden bir kez geçer. Köşe kümesini korur ve hiçbir derece küçülmez. @thm:tstb-furedi ve @thm:tstb-stability bundan elde edilir.

$G$ ve $H$ aynı $V$ köşe kümesi üzerinde çizgeler olsun. Her $v \in V$ için $d_H(v) \ge d_G(v)$ ise $H$, $G$'yi derecede majorize eder deriz ve **derece majorizasyonu**ndan (degree majorization) söz ederiz. Koşul, her köşenin iki çizgedeki derecesini karşılaştırır. $G$'nin bir ayrıtının $H$'nin bir ayrıtı olup olmadığı hakkında hiçbir şey söylemez.

## Kuruluş

$G$, $K_{r+1}$ içermeyen bir çizge olsun. Derecesi en büyük olan bir $x_1$ köşesi seçeriz. $x_1$'e komşu olmayan köşeler, $x_1$ ile birlikte, ilk parça olan $V_1$'i oluşturur. Sonra aynı biçimde $N(x_1)$ komşuluğunun içinde devam ederiz; burada yalnızca $N(x_1)$ içindeki ayrıtlar sayılır. @fig:tstb-majorization üç adımı gösteriyor.

::: figure fig:tstb-majorization {fig=d7-tstb-majorization width=1}
9 köşeli, 22 ayrıtlı ve $K_4$ içermeyen bir çizge üzerinde kuruluş. Her adımdaki büyük nokta, geriye kalan çizgede derecesi en büyük olan $x_i$ köşesidir. Boyalı küme yeni $V_i$ parçasıdır: $x_i$ köşesi ve bu çizgede ona komşu olmayan bütün köşeler. (a) $x_1$'in derecesi 6'dır, bu yüzden $V_1$'in 3 köşesi vardır. (b) $N(x_1)$ içinde $x_2$ köşesinin derecesi 3'tür. (c) Geriye kalanın hiç ayrıtı yoktur ve bu son parçadır. $V_1$ içinde ve $V_2$ içinde koyu çizilmiş birer ayrıt vardır.
:::

Formüllerle yazarsak, $U_0 = V$ olsun. $U_{i-1}$ boş değilse $x_i$, $G[U_{i-1}]$ üretilmiş alt çizgesinde derecesi en büyük olan bir köşe olsun ve şunları tanımlayalım:
$$ U_i = U_{i-1} \cap N(x_i) , \qquad V_i = U_{i-1} \setminus U_i . $$ {#eq:tstb-parts}
$U_i$ boş olduğunda dururuz. $x_i$ köşesi $V_i$ içindedir, bu yüzden süreç sona erer. $j > i$ olan her $x_j$, $U_i \subseteq N(x_i)$ içindedir, bu yüzden $x_1, x_2, \dots$ köşeleri ikişer ikişer komşudur. $G$, $K_{r+1}$ içermediğinden en çok $r$ parça vardır.

Her $v \in V_i$ köşesinin $U_{i-1}$ içinde en çok $\lvert U_i \rvert$ komşusu vardır, çünkü $x_i$'nin orada tam $\lvert U_i \rvert$ komşusu vardır ve oradaki en büyük derece onunkidir:
$$ \lvert N(v) \cap U_{i-1} \rvert \le \lvert U_i \rvert \qquad (v \in V_i) . $$ {#eq:tstb-greedy}
Sonraki ispatlarda ihtiyacımız olan tek şey bu eşitsizliktir.

::: theorem thm:tstb-degree-majorization (Derecelerin majorizasyonu, Erdős)
$r \ge 1$ olsun ve $G$, sonlu bir $V$ köşe kümesi üzerinde $K_{r+1}$ içermeyen bir çizge olsun. $H$, parçaları @eq:tstb-parts ile verilen $V_1, V_2, \dots$ olan tam çok parçalı çizge olsun. O zaman $H$ $r$-parçalıdır ve her $v \in V$ için $d_H(v) \ge d_G(v)$ olur. Bütün $v \in V$ için $d_H(v) = d_G(v)$ ise $H = G$ olur.
:::

::: proof
En çok $r$ parça vardır, bu yüzden $H$ $r$-parçalıdır. $v \in V_i$ ve $n = \lvert V \rvert$ olsun. $v$'nin $G$ içindeki komşuları $U_{i-1}$ içinde ya da $U_{i-1}$ dışındadır. @eq:tstb-greedy ile şunu elde ederiz:
$$ d_G(v) \le \lvert U_i \rvert + (n - \lvert U_{i-1} \rvert) = n - \lvert V_i \rvert = d_H(v) . $$ {#eq:tstb-majorize}
Bütün $v$'ler için eşitlik olduğunu varsayalım. O zaman her $v \in V_i$, $G$ içinde $U_{i-1}$ dışındaki her köşeye, yani $V_1, \dots, V_{i-1}$ parçalarının her köşesine komşudur. Bu her $i$ için geçerlidir, bu yüzden farklı parçalardaki herhangi iki köşe $G$ içinde komşudur. Demek ki $H$, $G$'nin bir alt çizgesidir. Dereceler aynıdır ve bu nedenle $H = G$ olur.
:::

## Yeniden Turán teoremi

Ayrıt sayısı, derecelerin toplamının yarısıdır. Bu yüzden teorem, @thm:tur-turan ve @thm:tur-turan-unique için aynı anda yeni bir ispat verir. $G$'nin $n$ köşesi olsun ve $G$, $K_{r+1}$ içermesin; $H$ de teoremdeki çizge olsun. El sıkışma lemması (@thm:handshake) gereğince
$$ e(G) = \frac{1}{2} \sum_v d_G(v) \le \frac{1}{2} \sum_v d_H(v) = e(H) \le t_r(n) . $$ {#eq:tstb-turan-again}
Son adım, @prop:tur-edge-count içindeki madde 3'tür: boş parçalara izin verildiğinde, $n$ köşeli tam $r$-parçalı çizgeler arasında en çok ayrıtı olan Turán çizgesidir. $e(G) = t_r(n)$ ise her iki eşitsizlik de eşitliktir. Birincisi bütün $v$'ler için $d_G(v) = d_H(v)$ verir, bu yüzden $G = H$ olur. İkincisi $H \cong T_r(n)$ verir, çünkü diğer her tam $r$-parçalı çizgenin ayrıtı daha azdır.

::: example ex:tstb-majorize-pentagon (Beşgen)
$G$, köşeleri sırasıyla $1, 2, 3, 4, 5$ olan 5-döngü olsun ve $r = 2$ olsun. Bütün dereceler 2'dir. $x_1 = 1$ ile $U_1 = \{2, 5\}$ ve $V_1 = \{1, 3, 4\}$ elde ederiz. $\{2, 5\}$ üzerindeki çizgenin hiç ayrıtı yoktur, bu yüzden $V_2 = \{2, 5\}$ olur. $H$ çizgesi $K_{3,2}$'dir ve $1, \dots, 5$ köşelerindeki dereceler sırasıyla $2, 3, 2, 2, 3$ olur. 6 ayrıtı vardır, bu $G$'ninkinden bir fazladır. $G$'nin $34$ ayrıtı $H$'nin bir ayrıtı değildir ve $H$'nin yeni $24$ ve $35$ ayrıtları vardır.
:::

::: pitfall pit:tstb-not-subgraph (Daha büyük dereceler, ama aynı yerlerde daha çok ayrıt değil)
Teorem, $G$'nin $H$'nin bir alt çizgesi olduğunu söylemez. @ex:tstb-majorize-pentagon içinde bu olanaksızdır, çünkü $H$ iki parçalıdır, $G$ ise değildir. $G$'nin parçaların içindeki ayrıtları $H$'de eksiktir. Sonraki kısım bunları sayar.
:::

::: check chk:tstb-majorization
1. Kuruluşu $r = 2$ ile, köşeleri bu sırayla $a, b, c, d$ olan yol üzerinde ve $x_1 = b$ alarak uygulayın. $H$ nedir?
2. @thm:tstb-degree-majorization, $r = 1$ için ne söyler?
3. $G$, $K_{r+1}$ içermesin ve en büyük derecesi $\Delta$ olsun. $V_1$'in kaç köşesi vardır? Buradan, $n$ köşeli ve üçgen içermeyen bir çizgenin en çok $\Delta(n - \Delta)$ ayrıtı olduğu sonucunu çıkarın.
:::

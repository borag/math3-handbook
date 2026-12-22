---
title: Mantel teoremi
source: content/D3-graph-theory/08-turan/01-tur-mantel.md
source_hash: "f90e15ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üçgeni olmayan bir çizge yine de çok sayıda ayrıta sahip olabilir: $K_{a,b}$ tam iki parçalı çizgesinde uzunluğu tek sayı olan hiçbir döngü yoktur ve $ab$ ayrıtı vardır. Bu kısım, üçgeni olmayan hiçbir çizgenin en iyi $K_{a,b}$'den daha iyisini yapamadığını gösterir.

## Ekstremal sayılar

::: definition def:tur-extremal-number (Ekstremal sayı)
$H$ bir çizge olsun. $G$ çizgesinin hiçbir alt çizgesi $H$'ye izomorf değilse $G$ çizgesine [$H$ içermeyen]{.idx} çizge denir. $n$ köşeli ve $H$ içermeyen bir çizgenin sahip olabileceği en büyük ayrıt sayısına **ekstremal sayı** (extremal number) denir ve $\operatorname{ex}(n, H)$ ile gösterilir. $n$ köşeli ve $\operatorname{ex}(n, H)$ ayrıtlı, $H$ içermeyen bir çizgeye $H$ için bir [ekstremal çizge]{.idx} denir.
:::

::: lean def:tur-extremal-number
:::

Burada “alt çizge”, üretilmiş alt çizge demek değildir. Bir çizgede $ab$, $bc$, $cd$, $da$ ayrıtlarına sahip dört köşe $a, b, c, d$ varsa, $ac$ ve $bd$ ayrıt olsun ya da olmasın, bu çizge $C_4$ içerir. $n$ köşeli her çizgenin en çok $\binom{n}{2}$ ayrıtı vardır, bu yüzden $\operatorname{ex}(n, H) \le \binom{n}{2}$ olur. $H$'nin $n$'den çok köşesi varsa eşitlik sağlanır.

## Üç ispat

::: theorem thm:tur-mantel (Mantel teoremi)
$n$ köşeli ve üçgeni olmayan bir çizgenin en çok $\lfloor n^2/4 \rfloor$ ayrıtı vardır. Üçgeni olmayan ve $\lfloor n^2/4 \rfloor$ ayrıtlı tek çizge $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$'dir. Yani $\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$.
:::

::: lean thm:tur-mantel
:::

İlk ispat, bir ayrıtın iki ucuna bakar. $uv$, üçgeni olmayan bir çizgenin ayrıtıysa, @fig:tur-mantel içinde görüldüğü gibi hiçbir köşe hem $u$'ya hem $v$'ye komşu değildir. Böylece $N(u)$ ve $N(v)$ komşulukları ayrıktır ve $\deg u + \deg v \le n$ olur.

::: figure fig:tur-mantel {fig=d3-tur-mantel width=0.62}
Üçgeni olmayan bir çizgede $uv$ ayrıtı. $u$ ve $v$'nin komşulukları ayrık köşe kümeleridir, bu yüzden $\deg u + \deg v \le n$. Burada $\deg u + \deg v = 4 + 5 = 9$ ve $n = 10$'dur.
:::

::: proof
**Birinci ispat, $n$ üzerinden tümevarımla.** $n \le 2$ için sınır geçerlidir. $n \ge 3$ olsun ve $G$'nin üçgeni olmasın. $G$'nin ayrıtı yoksa ispatlanacak bir şey yoktur. Aksi hâlde bir $uv$ ayrıtı alın. $G - u - v$ çizgesinin üçgeni yoktur ve $n - 2$ köşesi vardır, bu yüzden en çok $(n-2)^2/4$ ayrıtı vardır. $u$ ya da $v$ üzerindeki ayrıtların sayısı $\deg u + \deg v - 1 \le n - 1$'dir. Böylece
$$ e(G) \le \frac{(n-2)^2}{4} + n - 1 = \frac{n^2}{4} . $$
$e(G)$ bir tam sayı olduğundan $e(G) \le \lfloor n^2/4 \rfloor$ olur.

**İkinci ispat, en büyük bağımsız küme ile.** $A$, $G$'nin en büyük $\alpha$ boyutlu bir bağımsız kümesi olsun ve $B$ diğer $n - \alpha$ köşenin kümesi olsun. Her $v$ köşesi için $N(v)$ kümesi bağımsızdır, çünkü $N(v)$ içindeki bir ayrıt $v$ ile bir üçgen oluştururdu. Bu yüzden $\deg v \le \alpha$ olur. Hiçbir ayrıtın iki ucu da $A$ içinde değildir, yani her ayrıtın bir ucu $B$ içindedir ve
$$ e(G) \le \sum_{v \in B} \deg v \le (n - \alpha)\, \alpha \le \frac{n^2}{4} . $$ {#eq:tur-mantel-chain}
Son adım $(n - 2\alpha)^2 \ge 0$ eşitsizliğidir.

Şimdi $e(G) = \lfloor n^2/4 \rfloor$ olsun. O zaman $(n - \alpha) \alpha = \lfloor n^2/4 \rfloor$ olur, yani $\alpha$ sayısı $\lfloor n/2 \rfloor$ ya da $\lceil n/2 \rceil$'dir. @eq:tur-mantel-chain içindeki ilk eşitsizlik bir eşitliktir, bu yüzden hiçbir ayrıtın iki ucu da $B$ içinde değildir. İkincisi de bir eşitliktir, bu yüzden $B$'nin her köşesinin derecesi $\alpha$'dır ve bu köşe $A$'nın bütün köşelerine komşudur. Böylece $G$, tarafları $A$ ve $B$ olan tam iki parçalı çizgedir.
:::

Üçüncü ispat, her ayrıtın iki ucundaki dereceleri sayar. Her $v$ köşesi $\deg v$ ayrıtın bir ucudur, bu yüzden
$$ \sum_{uv \in E} (\deg u + \deg v) = \sum_{v} (\deg v)^2 . $$ {#eq:tur-square-sum}
$(\deg v)_v$ ve $(1, \dots, 1)$ vektörleri için Cauchy-Schwarz eşitsizliğiyle ve el sıkışma lemmasıyla (@thm:handshake),
$$ \sum_v (\deg v)^2 \ge \frac{1}{n} \Big( \sum_v \deg v \Big)^2 = \frac{4 e(G)^2}{n} . $$ {#eq:tur-cs-degrees}
Üçgeni olmayan bir çizgede @eq:tur-square-sum eşitliğinin solundaki her terim en çok $n$'dir, bu yüzden $4e(G)^2/n \le n \, e(G)$ ve $e(G) \le n^2/4$ olur. Çizgenin üçgenleri varsa aynı sayım daha fazlasını verir.

## Sınırın üstündeki üçgenler

::: proposition prop:tur-triangle-count (Çok ayrıt çok üçgen verir) {lean="none: a long counting argument over the edges"}
$n$ köşeli ve $m$ ayrıtlı bir $G$ çizgesinde en az $\dfrac{m (4m - n^2)}{3n}$ üçgen vardır.
:::

::: proof
Bir $uv$ ayrıtı için $N(u)$ ve $N(v)$ kümeleri $n$ köşeli bir kümenin içinde yer alır, bu yüzden en az $\deg u + \deg v - n$ köşeyi paylaşırlar. Her ortak komşu $w$, $uvw$ üçgenini verir. Ayrıtlar üzerinden toplayın. Her üçgen üç ayrıtının her biri için bir kez sayılır, bu yüzden @eq:tur-square-sum ve @eq:tur-cs-degrees gereğince üçgen sayısı $T$ şu eşitsizliği sağlar:
$$ 3T \ge \sum_{uv \in E} (\deg u + \deg v - n) = \sum_v (\deg v)^2 - mn \ge \frac{4m^2}{n} - mn . $$
:::

Çift $n$ ve $m = n^2/4 + 1$ için sınır $n/3$'ten çok üçgen verir. Yani Mantel sınırının bir ayrıt üstü bir üçgeni değil, çok sayıda üçgeni zorunlu kılar. Gerçek değer $n/2$'dir: Rademacher, $\lfloor n^2/4 \rfloor + 1$ ayrıtlı bir çizgenin en az $\lfloor n/2 \rfloor$ üçgeni olduğunu ispatladı ve bir ayrıtı daha eklenmiş $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ bu sınırın en iyi olduğunu gösterir (@exr:tur-triangle-count).

::: check chk:tur-mantel
1. $\operatorname{ex}(5, K_3)$ değerini ve ekstremal çizgeyi bulun.
2. İkinci ispat, $G$'nin üçgeni olmadığını nerede kullanır?
3. Bir çizgenin 6 köşesi ve 10 ayrıtı var. En az üç üçgeni olduğunu gösterin.
:::

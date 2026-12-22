---
title: Basit çizgeler
source: content/D1-discrete-mathematics/09-graphs/02-simple-graphs.md
source_hash: "5e2b12cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, cildin geri kalanında kullanılan çizge tanımını ve onunla birlikte gelen sözcükleri verir. En önemli sözcük, bir köşenin derecesidir: köşedeki ayrıtların sayısı.

## Köşeler ve ayrıtlar

::: definition def:simple-graph (Basit çizge)
Sonlu bir $V$ kümesi ile $V$'nin 2 elemanlı alt kümelerinden oluşan bir $E$ kümesinin oluşturduğu $G = (V, E)$ ikilisine **basit çizge** (simple graph) denir. $V$'nin elemanları $G$'nin **köşe**leridir (vertices), $E$'nin elemanları ise $G$'nin **ayrıt**larıdır (edges). Birden çok çizge söz konusu olduğunda iki küme için $V(G)$ ve $E(G)$ yazarız.
:::

::: lean def:simple-graph
:::

$\{u, v\}$ ayrıtı, birbirinden farklı iki köşeden oluşan bir kümedir, bu yüzden basit çizgede ilmek yoktur. Ayrıt, $E$ kümesinin bir elemanıdır, bu yüzden hiçbir ayrıt iki kez görünmez. Bundan sonra **çizge** sözü basit çizge anlamına gelir; çoklu çizgelere yalnızca bir kısım öyle söylediğinde döneriz. Genellikle $n = \lvert V \rvert$ ve $m = \lvert E \rvert$ yazarız ve $\{u, v\}$ ayrıtını kısaca $uv$ olarak yazarız. O zaman $uv$ ile $vu$ aynı ayrıttır.

::: definition def:graph-adjacent (Komşu, komşuluk)
$G = (V, E)$ bir çizge olsun. $uv \in E$ olduğunda $u$ ve $v$ köşeleri **komşu**dur (adjacent). O zaman $u$, $v$'nin bir [komşu]{.idx}sudur, $uv$ ayrıtı $u$ ile $v$'yi [birleştirir]{.idx} ve $u$ ile $v$ ayrıtın [uç]{.idx}larıdır. $v$'nin komşularından oluşan $N(v) = \{u \in V : uv \in E\}$ kümesine $v$'nin **komşuluk** (neighbourhood) kümesi denir.
:::

::: lean def:graph-adjacent
:::

Bir çizge, iki özelliği olan bir bağıntıyla aynı şeydir. $R$, $V$ üzerinde ancak ve ancak $uv \in E$ ise $u \mathrel{R} v$ olan [[relation|bağıntı]] olsun. O zaman $uv = vu$ olduğundan $R$, [[symmetric-relation|simetriktir]] ve ilmek olmadığından hiçbir köşe kendisiyle ilişkili değildir. Tersine, sonlu bir $V$ kümesi üzerinde hiçbir elemanın kendisiyle ilişkili olmadığı simetrik bir bağıntı bir çizge verir: $u \mathrel{R} v$ olan $\{u, v\}$ kümelerini ayrıt olarak alın. Yani iki bakış aynı bilgiyi taşır. Kümelerle bakış ayrıtları saymak için, bağıntılarla bakış komşuluk hakkındaki ispatlar için daha iyidir.

::: example ex:graph-small (Beş köşeli bir çizge)
$V = \{1, 2, 3, 4, 5\}$ ve $E = \{12, 13, 23, 34, 45\}$ olsun. Bu, bu bölümün son kısmındaki @fig:adjacency içinde solda görülen çizgedir: $1, 2, 3$ üçgeni ve $3, 4, 5$ kuyruğu. Burada $N(3) = \{1, 2, 4\}$ ve $N(5) = \{4\}$. 1 ve 4 köşeleri komşu değildir ve ortak komşuları 3'tür.
:::

$n$ köşeli bir çizgenin en çok $\binom{n}{2} = n(n-1)/2$ ayrıtı vardır, çünkü her ayrıt $V$'nin 2 elemanlı bir alt kümesidir ve bunlardan $\binom{n}{2}$ tane vardır. Bunların hepsini ayrıt olarak içeren çizge, @sec:special-graphs kısmındaki tam çizgedir.

## Derece

::: definition def:degree (Derece)
Bir $G$ çizgesinde $v$ köşesinin **derece**si (degree), komşularının sayısıdır: $\deg(v) = \lvert N(v) \rvert$. Aynı zamanda $v$'yi içeren ayrıtların sayısıdır. Çizgeyi belirtmemiz gerektiğinde $\deg_G(v)$ yazarız.
:::

::: lean def:degree
:::

Derecesi 0 olan köşe [yalıtılmış]{.idx}tır. $G$'nin en küçük derecesi $\delta(G)$, en büyüğü $\Delta(G)$'dir. $G$'nin **derece dizisi** (degree sequence), köşelerinin derecelerinin büyükten küçüğe yazılmış listesidir. @ex:graph-small çizgesinde $1, 2, 3, 4, 5$ köşelerinin dereceleri $2, 2, 3, 2, 1$'dir. Bu yüzden derece dizisi $(3, 2, 2, 2, 1)$, $\delta(G) = 1$ ve $\Delta(G) = 3$'tür.

::: definition def:graph-regular (Düzenli çizge)
Her köşesinin derecesi $k$ olan çizgeye $k$ dereceli **düzenli** (regular) çizge ya da $k$-düzenli çizge denir.
:::

::: lean def:graph-regular
:::

0-düzenli çizgenin ayrıtı yoktur. 1-düzenli çizge, bir dans pistindeki dansçı çiftleri gibi, ortak ucu olmayan ayrıtlardan oluşan bir kümedir. 2-düzenli çizge, Bölüm 10'un ispatladığı gibi, döngülerin birleşimidir. 3-düzenli çizgeye [kübik]{.idx} de denir. Adını küpten alır: küpün köşeleri ve ayrıtları 8 köşeli 3-düzenli bir çizge oluşturur.

Derece, her köşenin kendi başına bilebileceği bir sayıdır: bir partideki kişi kaç el sıktığını bilir. Çizgeler hakkındaki birçok soru derecelerle ilgilidir. 9 kişi 3'er el sıkabilir mi? Bir partide iki kişi aynı sayıda el sıkmış olmak zorunda mı? Sonraki kısım birinci soruyu bütün çizgeler için bir kerede yanıtlar, @exr:graph-same-degree ise ikinci soruyu yanıtlar.

::: pitfall pit:graph-n-and-m (n ve m harfleri)
Bu ciltte, metin başka türlü söylemedikçe $n$ köşe sayısı, $m$ ayrıt sayısıdır. Bazı kitaplar $p$ ve $q$ ya da $\lvert G \rvert$ ve $\lVert G \rVert$ kullanır. $n$ köşeli bir çizgede $m \le n(n-1)/2$ olur. $m \le n$ gibi bir sınır bazı çizge aileleri için, örneğin ağaçlar için geçerlidir, bazıları için ise geçerli değildir.
:::

::: check chk:graph-simple
1. @ex:graph-small çizgesinin beş köşesinin komşuluklarını listeleyin ve $\lvert N(v) \rvert$ değerlerinin $2, 2, 3, 2, 1$ derecelerini verdiğini kontrol edin.
2. Bir çizgenin köşe kümesi $\{a, b, c, d\}$'dir ve $ad$ dışındaki her çift bir ayrıttır. Derece dizisini, $\delta(G)$ ve $\Delta(G)$ değerlerini bulun.
3. “Komşusudur” bağıntısı bir denklik bağıntısı mıdır? Üç özellikten hangileri onda vardır?
:::

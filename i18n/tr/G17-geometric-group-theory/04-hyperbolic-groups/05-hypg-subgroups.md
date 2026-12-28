---
title: Hiperbolik bir grubun alt grupları
source: content/G17-geometric-group-theory/04-hyperbolic-groups/05-hypg-subgroups.md
source_hash: "6345868d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $G$, sonlu bir $S$ üreteç kümesi için $\delta$-hiperbolik bir gruptur ve kelime metriği $d(g, h) = |g^{-1}h|$ ile verilir.

## Sonlu alt gruplar

Düzlemin hareketlerinden oluşan sonlu bir grup, bir yörüngeyi çevreleyen en küçük diskin merkezini sabit bırakır. Hiperbolik bir uzayda böyle birçok merkez olabilir, ama bunlar birbirine yakındır.

::: lemma lem:hypg-quasi-centre (Kuazi merkez)
$X$ uzayı $\delta$-hiperbolik olsun ve $Y \subseteq X$ sınırlı olsun, boş olmasın. $r_Y$, bir $x \in X$ için $Y \subseteq B(x, r)$ olacak biçimdeki bütün $r$ sayılarının en büyük alt sınırı olsun. $\epsilon > 0$ için $C_\epsilon(Y) = \{ x \in X : Y \subseteq B(x, r_Y + \epsilon) \}$ kümesi boş değildir ve herhangi iki noktasının uzaklığı en çok $4\delta + 2\epsilon$ olur.
:::

::: proof
$x, x' \in C_\epsilon(Y)$ olsun ve $m$, $[x, x']$ jeodeziğinin orta noktası olsun. $y \in Y$ olsun. O zaman $m$'ye en çok $\delta$ uzaklıkta bir $u$ noktası vardır ve bu nokta $[x, y]$ ya da $[x', y]$ üzerindedir, diyelim ki $[x, y]$ üzerindedir. Böylece $d(x, u) \geq \frac12 d(x, x') - \delta$ ve
$$ d(m, y) \leq \delta + d(x, y) - d(x, u) \leq r_Y + \epsilon + 2\delta - \tfrac12 d(x, x') . $$
Bu, bütün $y$'ler için geçerlidir ve yarıçapı $r_Y$'den küçük olan hiçbir yuvar $Y$'yi içermez. Bu yüzden $\epsilon + 2\delta - \frac12 d(x, x') \geq 0$ olur.
:::

::: theorem thm:hypg-finite-subgroups (Sonlu alt gruplar)
$G$'nin her sonlu alt grubu, $B(4\delta + 1)$ yuvarının içindeki bir alt gruba eşleniktir. Bu yüzden $G$'de sonlu alt grupların yalnızca sonlu sayıda eşlenik sınıfı vardır.
:::

::: proof
$H$ sonlu bir alt grup olsun, $\epsilon > 0$ olsun ve $x$, Cayley çizgesinde $C_\epsilon(H)$ kümesinin bir noktası olsun. $h \in H$ için $hH = H$ olur, bu yüzden $hx \in C_\epsilon(H)$ de geçerlidir ve $d(x, hx) \leq 4\delta + 2\epsilon$ olur. $g$, $d(g, x) \leq \frac12$ koşulunu sağlayan bir köşe olsun. O zaman $|g^{-1}hg| = d(g, hg) \leq 4\delta + 2\epsilon + 1$ olur. Uzunluklar tam sayıdır, bu yüzden küçük $\epsilon$ için $|g^{-1}hg| \leq 4\delta + 1$ elde ederiz. Bu, bütün $h \in H$ için geçerlidir. Yuvar sonludur, bu yüzden yalnızca sonlu sayıda alt grup içerir.
:::

Serbest bir grup için $\delta = 0$ olur ve $B(1)$, $\{ 1 \}$ dışında hiçbir sonlu alt grup içermez. Bu yüzden serbest bir grupta burulma yoktur.

## Sonsuz mertebeli elemanlar

Uzun jeodezik parçalardan oluşan ve hiçbir zaman çok fazla geri dönmeyen bir yol, düzenli olarak ilerler.

::: lemma lem:hypg-broken (Kırık jeodezikler)
$X$, her taban noktasında $\eta$ ile @eq:hypg-four-points eşitsizliğini sağlayan bir metrik uzay olsun. $m \geq 0$ olsun ve $x_0, \dots, x_n \in X$ noktaları için $n \geq 1$ olsun; $1 \leq i \leq n$ olduğunda $d(x_{i-1}, x_i) > 2m + 2\eta$, $1 \leq i < n$ olduğunda da $(x_{i-1} \mid x_{i+1})_{x_i} \leq m$ olsun. O zaman şu geçerlidir:
$$ d(x_0, x_n) \geq \sum_{i=1}^n d(x_{i-1}, x_i) - 2(n - 1)(m + \eta) > 0 . $$
:::

::: proof
$(x_0 \mid x_{i+1})_{x_i} \leq m + \eta$ eşitsizliğini $1 \leq i < n$ için $i$ üzerinden tümevarımla gösteririz. $i = 1$ için bu verilmiştir. Eşitsizlik $i - 1$ için geçerli olsun. Bir üçgenin iki köşesindeki çarpımların toplamı, bu köşelerin arasındaki kenara eşit olduğundan
$$ (x_0 \mid x_{i-1})_{x_i} = d(x_{i-1}, x_i) - (x_0 \mid x_i)_{x_{i-1}} > m + \eta . $$
@eq:hypg-four-points gereğince $m \geq (x_{i-1} \mid x_{i+1})_{x_i} \geq \min\bigl( (x_{i-1} \mid x_0)_{x_i}, (x_0 \mid x_{i+1})_{x_i} \bigr) - \eta$ olur. İki sayıdan birincisi $m + \eta$'dan büyüktür, bu yüzden ikincisi en çok $m + \eta$ olur. Bu, $i$ için iddiadır. Bu iddia $d(x_0, x_{i+1}) \geq d(x_0, x_i) + d(x_i, x_{i+1}) - 2(m + \eta)$ olduğunu söyler. $i$ üzerinden toplam, sonucu verir.
:::

$|u| > 2(u \mid u^{-1})_1 + 6\delta$ ise $u \in G$ elemanına düz diyelim. $x_i = u^i$ noktaları için $(u^{i-1} \mid u^{i+1})_{u^i} = (u^{-1} \mid u)_1$ olur. @prop:hypg-four-points gereğince lemmada $\eta = 3\delta$ alabiliriz. Bu yüzden düz bir $u$ şunu sağlar:
$$ |u^n| \geq n \bigl( |u| - 2(u \mid u^{-1})_1 - 6\delta \bigr) \qquad \text{şu değerler için: } n \geq 1 , $$ {#eq:hypg-straight}
ve $u$'nun mertebesi sonsuzdur.

::: proposition prop:hypg-infinite-order (Sonsuz mertebeli elemanlar)
$G$ sonsuz ve $\delta$-hiperbolik olsun. O zaman $G$'nin düz bir elemanı, dolayısıyla sonsuz mertebeli bir elemanı vardır.
:::

::: proof
$\eta = 3\delta$ olsun ve $n \geq 1$, $n > 5\eta$ koşulunu sağlayan bir tam sayı olsun. $G$ sonsuz ve yuvarlar sonlu olduğundan, bir elemanın uzunluğu $2n$'dir. Bu elemanı jeodezik bir kelime olarak yazın; $g^{-1}$ ilk yarının değeri, $h$ ikinci yarının değeri olsun. O zaman $|g| = |h| = n$ ve $|g^{-1}h| = 2n$ olur, bu yüzden $(g \mid h)_1 = 0$ olur. Bu ispattaki bütün çarpımlar $1$ noktasındadır.

$g$ ve $h$'nin düz olmadığını varsayalım. O zaman $(g \mid g^{-1}) \geq \frac n2 - \eta > \eta$ olur ve aynısı $h$ için de geçerlidir. Şu eşitsizlikten
$$ 0 = (g \mid h) \geq \min\bigl( (g \mid g^{-1}), (g^{-1} \mid h) \bigr) - \eta $$
$(g^{-1} \mid h) \leq \eta$ ve aynı şekilde $(g \mid h^{-1}) \leq \eta$ elde ederiz. $v = gh$ elemanının düz olduğunu gösterelim. İlk olarak $|v| = d(g^{-1}, h) = 2n - 2(g^{-1} \mid h) \geq 2n - 2\eta$ olur. Sonra şunları buluruz:
$$ (v \mid g) = \tfrac12 \bigl( |v| + n - |h| \bigr) \geq n - \eta , \qquad (v^{-1} \mid h^{-1}) = \tfrac12 \bigl( |v| + n - |g| \bigr) \geq n - \eta . $$
$\eta \geq (g \mid h^{-1}) \geq \min( (g \mid v), (v \mid h^{-1}) ) - \eta$ ve $n - \eta > 2\eta$ eşitsizliklerinden $(v \mid h^{-1}) \leq 2\eta$ elde ederiz. $2\eta \geq (v \mid h^{-1}) \geq \min( (v \mid v^{-1}), (v^{-1} \mid h^{-1}) ) - \eta$ ve $n - \eta > 3\eta$ eşitsizliklerinden $(v \mid v^{-1}) \leq 3\eta$ elde ederiz. Böylece şu geçerlidir:
$$ |v| \geq 2n - 2\eta > 8\eta \geq 2(v \mid v^{-1}) + 2\eta . $$
:::

Bölüm 3, sonlu sayıda üreteci olan ve her elemanının mertebesi sonlu olan sonsuz bir grup kurar. Önerme gereğince böyle bir grup hiçbir zaman hiperbolik değildir.

## Merkezleyenler

Sonsuz mertebeli $g \in G$ için şu tanımı yapalım:
$$ E(g) = \{ x \in G : xg^mx^{-1} = g^n \text{ olacak biçimde tam sayılar vardır: } m, n \neq 0 \} . $$
Bu bir alt gruptur: $xg^mx^{-1} = g^n$ ve $yg^py^{-1} = g^q$ ise $xyg^{mp}(xy)^{-1} = xg^{mq}x^{-1} = g^{nq}$ olur. Bu alt grup $g$'nin merkezleyenini, yani $xgx^{-1} = g$ koşulunu sağlayan $x$ elemanlarını içerir.

::: theorem thm:hypg-centralizer (Hiperbolik gruplarda merkezleyenler)
$G$ hiperbolik bir grup ve $g \in G$ sonsuz mertebeli bir eleman olsun.

1. $n \mapsto g^n$ dönüşümü, $\mathbb{Z} \to G$ biçiminde bir kuazi izometrik gömmedir.
2. $\langle g \rangle$'nin $E(g)$ içindeki indeksi sonludur, dolayısıyla $g$'nin merkezleyeni içindeki indeksi de sonludur.
3. $x \in G$ ve $m, n \neq 0$ olmak üzere $xg^mx^{-1} = g^n$ ise $|m| = |n|$ olur.
:::

::: proof
1. $|g^n| \leq |n||g|$ olur. Bir $p \geq 1$ için $u = g^p$ düz ise @eq:hypg-straight, $|g^{pj}| \geq \epsilon_0 |j|$ koşulunu sağlayan bir $\epsilon_0 > 0$ sayısı verir. $0 \leq i < p$ olmak üzere $n = pj + i$ için, istediğimiz gibi, $|g^n| \geq \epsilon_0|j| - p|g|$ elde ederiz.

$p \geq 1$ olmak üzere hiçbir $g^p$'nin düz olmadığını varsayalım. $k$, $B(8\delta)$ yuvarının eleman sayısı olsun; $K$, $|g^0|, |g^1|, \dots, |g^k|$ sayılarının en büyüğü olsun ve $t$, $K + 2\delta < t \leq K + 2\delta + 1$ koşulunu sağlayan tam sayı olsun. $g$'nin kuvvetleri birbirinden farklıdır, bu yüzden $N \geq 1$ olmak üzere bir $\ell = |g^N|$ sayısı $4K + 14\delta + 2$'den büyüktür. $c \colon [0, \ell] \to \mathrm{Cay}(G, S)$, $1$'den $g^N$'ye giden bir jeodezik olsun.

*$g^N$ jeodeziği katlar.* $s \mapsto g^{-N}c(\ell - s)$ yolu, $1$'den $g^{-N}$'ye giden bir jeodeziktir. $g^N$ düz olmadığından $(g^N \mid g^{-N})_1 \geq \frac{\ell}{2} - 3\delta$ olur. @lem:hypg-product gereğince şu geçerlidir:
$$ d\bigl( g^Nc(s), c(\ell - s) \bigr) \leq 4\delta \qquad \text{şu değerler için: } 0 \leq s \leq \tfrac{\ell}{2} - 3\delta . $$

*$g^j$ onu yalnızca biraz kaydırır.* $0 \leq j \leq k$ olsun. $g^jc$ jeodeziği $g^j$'den $g^{N+j}$'ye gider. $1, g^N, g^{N+j}, g^j$ dörtgeninde $c(t)$ noktasının başka bir kenara uzaklığı en çok $2\delta$'dır. Bu kenar iki kısa kenardan biri değildir, çünkü kısa kenarların noktalarının $1$'e ya da $g^N$'ye uzaklığı en çok $|g^j| \leq K$ olur ve $K + 2\delta < t < \ell - K - 2\delta$ geçerlidir. Bu yüzden bir $t'$ için $d(c(t), g^jc(t')) \leq 2\delta$ olur ve $|t' - t| \leq K + 2\delta$ olur. Böylece $0 \leq t' \leq 2K + 4\delta + 1 \leq \frac{\ell}{2} - 3\delta$ olur. Şimdi $g^j$ ile değişmeli olan $g^N$'yi ve $t$ ile $t'$ için ilk adımı uygulayın. Bu şunu verir:
$$ d\bigl( c(\ell - t), g^jc(\ell - t') \bigr) \leq 4\delta + 2\delta + 4\delta = 10\delta . $$
$c(t)$'den $c(\ell - t)$'ye uzaklık $\ell - 2t$'dir, $g^jc(t')$'den $g^jc(\ell - t')$'ye uzaklık ise $\ell - 2t'$ olur. Bunların farkı en çok $12\delta$'dır, bu yüzden $|t - t'| \leq 6\delta$ ve $d(c(t), g^jc(t)) \leq 8\delta$ olur.

*Çelişki.* $t$ bir tam sayı olduğundan $c(t)$ bir $v \in G$ elemanıdır. $0 \leq j \leq k$ olmak üzere birbirinden farklı $k + 1$ tane $v^{-1}g^jv$ elemanının hepsi $B(8\delta)$ içindedir, oysa bu yuvarın yalnızca $k$ elemanı vardır.

2. Madde 1 gereğince $\mathbb{R}$ üzerindeki $s \mapsto g^{\lfloor s \rfloor}$ dönüşümü bir kuazi jeodeziktir. $R$, bu kuazi jeodezik için @thm:hypg-morse ile verilen sayı olsun. $m, n \neq 0$ olmak üzere $xg^mx^{-1} = g^n$ olsun. $0 \leq r < |m|$ olmak üzere $j = mi + r$ için $xg^{mi} = g^{ni}x$ olur. Bu yüzden $xg^j$'nin $g^{ni}$'ye uzaklığı en çok $T = |x| + |m||g|$ olur. $i \geq 1$ için $\sigma$, $xg^{-i}$'den $xg^i$'ye giden bir jeodezik olsun; $g^a$ ve $g^b$, $g$'nin $\sigma$'nın uçlarına uzaklığı en çok $T$ olan kuvvetleri olsun. Bir $u \in \sigma$ noktasının $x$'e uzaklığı en çok $R$'dir ve $u$'nun $xg^{-i}, xg^i, g^b, g^a$ dörtgeninin öbür üç kenarından birine uzaklığı en çok $2\delta$'dır. Büyük $i$ için $xg^{\pm i}$ noktaları $x$'ten o kadar uzaktır ki bu kenar $[g^a, g^b]$ olur. Bu kenarın her noktasının $g$'nin bir kuvvetine uzaklığı en çok $R$'dir. Böylece $d(x, \langle g \rangle) \leq 2R + 2\delta$ olur. Bu yüzden $E(g)$ içindeki her $\langle g \rangle x$ yan kümesi sonlu $B(2R + 2\delta)$ yuvarıyla kesişir ve sonlu sayıda yan küme vardır.

3. $E(g)$ grubu, içindeki $y\langle g \rangle$ yan kümelerinin sonlu kümesi üzerinde etki eder. Çekirdek, $\langle g \rangle$'nin içinde olan, sonlu indeksli bir normal alt gruptur. Bu yüzden çekirdek, bir $p \geq 1$ için $\langle g^p \rangle$ olur. $x \in E(g)$ için $xg^px^{-1}$ elemanı da çekirdeği üretir, bu yüzden bu eleman $g^p$ ya da $g^{-p}$'dir. Dolayısıyla $g^{np} = xg^{mp}x^{-1} = g^{\pm mp}$ ve $n = \pm m$ olur.
:::

::: corollary cor:hypg-no-plane (Düzlem yok)
Hiperbolik bir grubun $\mathbb{Z}^2$'ye izomorf bir alt grubu yoktur.
:::

::: proof
$g \neq 1$, $\mathbb{Z}^2$'ye izomorf bir alt grubun elemanı olsun. Bu alt grup $g$'nin merkezleyeninin içindedir ve $\langle g \rangle$'nin bu alt grup içindeki indeksi sonsuzdur. Bu, teoremin 2. maddesiyle çelişir.
:::

::: example ex:hypg-not-hyperbolic (Hiperbolik olmayan iki grup)
1. $H(\mathbb{Z})$ Heisenberg grubunda $x$ ve $z$ elemanları $\mathbb{Z}^2$'ye izomorf bir alt grup üretir. Bu yüzden $H(\mathbb{Z})$ hiperbolik değildir. İkinci bir neden, teoremin 1. maddesidir, çünkü $|z^k| \leq 4\sqrt{k} + 4$ olur (@prop:wmet-heisenberg-centre).
2. $BS(1, 2)$ içinde $tat^{-1} = a^2$ olur ve $a$'nın mertebesi sonsuzdur (@prop:wmet-bs-normal). Teoremin 3. maddesi gereğince $BS(1, 2)$, hiperbolik bir grubun alt grubu değildir. Ama $\mathbb{Z}^2$'ye izomorf bir alt grubu yoktur (@chk:hypg-subgroups).
:::

::: check chk:hypg-subgroups
1. Serbest bir grubun her $u \neq 1$ elemanının, bir taban ve $\delta = 0$ için düz olduğunu gösterin. İndirgenmiş kelimesini, $x$ olabildiğince uzun olacak biçimde $xvx^{-1}$ olarak yazın.
2. $F(a, b)$ içinde $g = a^2$ için $E(g)$'yi bulun.
3. $u \mapsto 2^ku + d$ ve $u \mapsto 2^lu + e$ biçimindeki iki dönüşüm ne zaman değişmelidir? $BS(1, 2)$'nin $\mathbb{Z}^2$'ye izomorf bir alt grubu olmadığını gösterin.
:::

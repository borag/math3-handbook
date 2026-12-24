---
title: Çözümler
source: content/G17-geometric-group-theory/04-hyperbolic-groups/solutions.md
source_hash: "82bdc083"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hypg-opening
1. Burada $\sin\theta = \frac45$ olduğundan $\sinh s = \frac{1 - 3/5}{4/5} = \frac12$ ve $s = \operatorname{arsinh} \frac12 = 0.4812$ olur.
2. Bir kenar öbür ikisinden en çok $0.05$ uzaklıktadır. Uzun kenarın ortasının uzaklığı budur. Her uzayda küçük bir üçgenin noktaları birbirine yakındır, çünkü çapı küçüktür. Üçgenler üzerine bir koşul, ancak aynı sınır bütün büyüklükler için geçerliyse bir şey söyler.
:::

::: answer chk:hypg-slim
1. $(n, 0)$ ve $(0, n)$ için uzaklık $2n$, çarpım $\frac12(n + n - 2n) = 0$ olur. $(n, n)$ ve $(n, 0)$ için uzaklık $n$, çarpım $\frac12(2n + n - n) = n$ olur.
2. Karşılıklı kenarların iki çiftinin her biri $n + n = 2n$ verir, köşegenler ise $2n + 2n = 4n$ verir. En büyük toplam ile ikinci en büyük toplamın farkı $2n$'dir, bu yüzden $\eta \geq n$ olur.
3. Uzunluğu $1$ olan bir çember sınırlıdır, bu yüzden hiperboliktir. Birleştirilmiş çemberler hiperbolik değildir. Uzunluğu $n$ olan çemberde karşılıklı noktalar arasında uzunluğu $\frac n2$ olan iki jeodezik vardır ve birinin ortasının öbürüne uzaklığı $\frac n4$'tür. Bu, bir kenarının uzunluğu $0$ olan bir üçgendir.
:::

::: answer chk:hypg-morse
1. $D \leq \frac12$ olduğunu söyler. Gerçekte $D = 0$'dır: bir ağaçta $p$'den $q$'ya giden bir yol $[p, q]$'nun her noktasından geçer. $\frac12$ sayısı @lem:hypg-exponential içindeki tümevarımın başlangıcından gelir.
2. $\delta = 0$ için her $k > 0$ kullanılabilir ve madde 3, $d(c(s), c(t)) = |s - t|$ verir. O hâlde bir ağaçta her noktanın yakınında jeodezik olan bir yol bir jeodeziktir.
3. Bu çember için $\frac14$'ten küçük hiçbir $\delta$ mümkün değildir, bu yüzden teorem $k > 2$ ister. Yol yalnızca $k \leq \frac12$ için bir $k$-yerel jeodeziktir. Sonuç bu yol için yanlıştır, çünkü yol kapalıdır.
:::

::: answer chk:hypg-dehn
1. Hayır. $w = a^2b^2a^{-2}b^{-2}$ kelimesi $\mathbb{Z}^2$ içinde $1$'dir. $R^{\pm}$ kelimelerinin $4$ harfi vardır, bu yüzden $u$'nun en az $3$ harfi olmalıdır. $w$'nin $3$ harflik her parçası $aa$, $bb$, $a^{-1}a^{-1}$ ya da $b^{-1}b^{-1}$ içerir ve $R^{\pm}$'nin hiçbir kelimesi bunları içermez.
2. Yalnızca $ss^{-1}$ ve $s^{-1}s$ parçalarını sildiğimizde boş hâle gelen kelimeler. @lem:hypg-surface-dehn gereğince $1$ olan ve boş olmayan indirgenmiş bir kelimenin en az $6$ harfi vardır.
3. Koşul, $G$ içinde $1$ olan bütün indirgenmiş kelimelerden söz eder. İspat bunların her birini $R^{\pm}$ kelimelerinin eşleniklerinin bir çarpımı olarak yazar. O hâlde $F(S) \to G$'nin çekirdeği $R$'nin normal kapanışıdır.
:::

::: answer chk:hypg-subgroups
1. Ortadaki indirgenmiş kelime $v$ olsun. Boş değildir ve ilk harfi son harfinin tersi değildir. O hâlde $u = xvx^{-1}$ ve $u^{-1} = xv^{-1}x^{-1}$ kelimelerinin ortak başlangıcı tam olarak $x$'tir. Dolayısıyla $(u \mid u^{-1})_1 = |x|$ ve $|u| = 2|x| + |v| > 2|x|$ olur.
2. $E(a^2) = \langle a \rangle$. $E(a^2)$ grubu $a$'yı içerir ve bir serbest grubun alt grubu olarak serbesttir. $\langle a^2 \rangle$'nin bu gruptaki indeksi sonlu olduğundan grubun rankı $1$'dir. O hâlde grup $\langle c \rangle$'dir ve $a = c^k$ olur. $F(a, b)$'nin komütatörlerine göre bölümü olan $\mathbb{Z}^2$ içinde $a$ başka bir elemanın katı değildir. O hâlde $k = \pm 1$ olur.
3. Dönüşümler ancak ve ancak $(2^k - 1)e = (2^l - 1)d$ ise değişmelidir. Bütün $k$'lerin $0$ olduğu bir $\mathbb{Z}^2$ alt grubu $\mathbb{Z}[\frac12]$ içinde kalırdı. Bu olanaksızdır, çünkü $\mathbb{Z}[\frac12]$'nin herhangi iki elemanının, biri $0$ olmadıkça, $0$'dan farklı bir ortak katı vardır. Bir dönüşüm için $k \neq 0$ ise bu dönüşümün tek bir $u_0$ sabit noktası vardır. Onunla değişmeli olan her dönüşüm de $u_0$'ı sabit bırakır, bu yüzden $l$ sayısıyla belirlenir. O hâlde alt grup $\mathbb{Z}$'nin bir alt grubuna izomorftur.
:::

::: answer chk:hypg-ping-pong
1. Hayır. $ab^{-1}a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$. Karesi $-1$, dördüncü kuvveti $1$'dir. Bir serbest grupta böyle bir eleman yoktur.
2. $\mathbb{Z}/2 * \mathbb{Z}/2 = \langle s, u \rangle$ içinde $su$ elemanı, indeksi $2$ olan bir $\mathbb{Z}$ alt grubu üretir. $\pi_1(M_2)$'nin komütatörlerine göre bölümü $\mathbb{Z}^4$'tür. Sonlu indeksli devirli bir alt grubu olan bir grubun $\mathbb{Z}^2$ bölümü yoktur. O hâlde üçüncü durum geçerlidir ve $\pi_1(M_2)$, rankı $2$ olan bir serbest grup içerir.
:::

::: answer chk:hypg-boundary
1. Sınırlı bir uzayda ışın yoktur, bu yüzden sınırı boştur. $\mathbb{Z} \times \mathbb{Z}/2$ bir doğruya kuazi izometriktir, bu yüzden sınırının iki noktası vardır.
2. $0$'dan çıkan iki farklı ışın birbirinden uzaklaşır, bu yüzden küme yönlerin çemberidir. Hiçbir jeodezik ışın sarmala sınırlı uzaklıkta kalmaz, çünkü sarmalın yönü hiçbir zaman durulmaz. Sonuç hiperbolik bir uzay ister ve düzlem böyle bir uzay değildir.
3. Ortak başlangıç $ab$'dir. O hâlde uzaklık $t \leq 2$ için $0$, $t \geq 2$ için $2(t - 2)$ olur.
:::

::: answer chk:hypg-common
1. $P_1(\mathbb{Z})$, $n$ ile $n + 1$ arasında bir ayrıt bulunan doğrudur. $P_r(\mathbb{Z})$'nin en büyük simpleksleri $\{ n, n + 1, \dots, n + r \}$ kümeleridir, bu yüzden boyut $r$'dir.
2. Model $3^5 = 243$ bağıntı sözcüğü seçer. Uzunluğu $10$ olan $4 \cdot 3^9 = 78\,732$ indirgenmiş kelime vardır.
:::

::: answer chk:hypg-computing
1. $\binom{65}{4} = 677\,040$.
2. Dördü de. Toplamlar $2$, $2$ ve $4$'tür ve farkın yarısı $1$'dir.
3. Aynı kelimeyi ve $0$ sayısını döndürür. Hiçbir parçanın $5$ harfi yoktur ve kelime indirgenmiştir. O hâlde $aca^{-1}c^{-1} \neq 1$ olur ve $a$ ile $c$ değişmeli değildir.
:::

## Alıştırmalar

::: solution exr:hypg-cycle
Çemberin iki noktası arasındaki uzaklık en çok $3$'tür. $p$, bir üçgenin $[x, y]$ kenarı üzerinde olsun. O zaman $d(p, x) + d(p, y) = d(x, y) \leq 3$ olur, bu yüzden $p$'nin $x$'e ya da $y$'ye uzaklığı en çok $\frac32$'dir. Bu iki nokta öbür kenarlar üzerindedir. O hâlde $\delta = \frac32$ yeterlidir.

Şimdi $x = 0$ ve $y = z = 3$ olsun. $[x, y]$ olarak çemberin bir yarısını, $[z, x]$ olarak öbür yarısını, $[y, z]$ olarak da $3$ noktasını alın. $[x, y]$'nin ortasının bu kenarın uçlarına uzaklığı $\frac32$'dir ve öbür yarının diğer bütün noktaları daha uzaktır. O hâlde daha küçük bir $\delta$ mümkün değildir.
:::

::: solution exr:hypg-three-words
$abba^{-1}$ ile $aba$'nın ortak başlangıcı $ab$'dir, bu yüzden $(g \mid h)_1 = 2$ olur. $k$ kelimesi $b$ ile başlar, bu yüzden $(h \mid k)_1 = (g \mid k)_1 = 0$ olur. $1$ ve $g$ köşelerindeki çarpımların toplamı $|g| = 4$'tür, bu yüzden $(1 \mid h)_g = 2$ olur.

Tanıma göre $g^{-1}h = ab^{-2}a^{-1}aba = ab^{-1}a$ elemanının uzunluğu $3$'tür. O hâlde $(g \mid h)_1 = \frac12(4 + 3 - 3) = 2$ ve $(1 \mid h)_g = \frac12(4 + 3 - 3) = 2$ olur.
:::

::: solution exr:hypg-two-words
İlk kelimenin $2$ ile $9$ arasındaki harfleri $b^{-1}cdc^{-1}d^{-1}aba^{-1}$'dir. Bu, $aba^{-1}b^{-1}cdc^{-1}d^{-1}$'in bir devirli eşleniğidir: onun dördüncü harfinden başlayın. Bunu siler ve $dd^{-1}$'i elde ederiz, o da boştur. O hâlde ilk kelime $1$'dir.

İkinci kelimede $1$ ile $7$ arasındaki harfler $aba^{-1}b^{-1}cdc^{-1}$'dir. Bağıntı sözcüğünün geri kalanı $d^{-1}$'dir, bu yüzden bu harfler $d$'ye eşittir. $d\,d\,c^{-1}d^{-1}$ elde ederiz. Bu kelime indirgenmiştir ve yalnızca $4$ harfi vardır, bu yüzden bir bağıntı sözcüğünün $6$ harfini içeren bir parçası yoktur. @lem:hypg-surface-dehn gereğince ikinci kelime $1$ değildir.
:::

::: solution exr:hypg-four-groups
$\mathbb{Z}$ serbesttir, bu yüzden hiperboliktir. $\mathbb{Z} \times \mathbb{Z}/2$'nin, indeksi $2$ olan $\mathbb{Z}$ alt grubu vardır. İçerme bir kuazi izometridir (@prop:qiso-first), bu yüzden bu grup @cor:hypg-invariant gereğince hiperboliktir. $\mathbb{Z}^2$, @ex:hypg-lattice gereğince hiperbolik değildir. $x$, $F_2$'nin bir tabanının bir elemanıysa ve $z$, $\mathbb{Z}$'yi üretiyorsa $\langle x, z \rangle \cong \mathbb{Z}^2$, $F_2 \times \mathbb{Z}$'nin bir alt grubudur. @cor:hypg-no-plane gereğince bu grup hiperbolik değildir.
:::

::: solution exr:hypg-tree-morse
$p$, $\gamma$'nın görüntüsündeyse gösterilecek bir şey yoktur. Değilse $T \setminus \{ p \}$ bağlantılı değildir ve $\gamma(a)$ ile $\gamma(b)$ farklı bileşenlerdedir, çünkü aralarındaki biricik jeodezik $p$'den geçer. $U$, $\gamma(a)$'nın bileşeni olsun ve $s$, $\gamma(t) \in U$ olan bütün $t$'lerin en küçük üst sınırı olsun. $\epsilon > 0$ olsun. O zaman $t' - t \leq \frac{\epsilon}{L}$, $\gamma(t) \in U$ ve $\gamma(t') \notin U$ olacak şekilde $t \leq s \leq t'$ vardır. $\gamma(s) \in U$ ise $t = s$ ve biraz daha büyük bir $t'$ alın. Değilse $t' = s$ ve biraz daha küçük bir $t$ alın. $\gamma(t)$'den $\gamma(t')$'ye giden jeodezik $p$'den geçer, bu yüzden şu elde edilir:
$$ d(\gamma(t), p) + d(p, \gamma(t')) = d(\gamma(t), \gamma(t')) \leq L(t' - t) + C \leq C + \epsilon . $$
Soldaki iki sayıdan biri en çok $\frac12(C + \epsilon)$'dur.

*Örnek.* $C > 0$ ve $T = \mathbb{R}$ olsun. $\gamma \colon [0, C] \to T$, $[0, \frac C2)$ üzerinde $0$ ve $[\frac C2, C]$ üzerinde $C$ olsun. $[0, C]$ içindeki ve görüntüdeki bütün uzaklıklar $0$ ile $C$ arasındadır, bu yüzden $\gamma$, sabitleri $(1, C)$ olan bir kuazi jeodeziktir. $p = \frac C2$ noktasının görüntüye uzaklığı $\frac C2$'dir.
:::

::: solution exr:hypg-finite-index
$H$ sonlu indeksli bir alt grup olsun. @prop:qiso-first gereğince $H$ sonlu üreteçlidir ve $H \to G$ içermesi bir kuazi izometridir. Bir Cayley çizgesi, kelime metriğiyle birlikte alınan grubuna kuazi izometriktir, bu yüzden $H$ ve $G$'nin Cayley çizgeleri kuazi izometrik jeodezik uzaylardır. @cor:hypg-invariant gereğince biri ancak ve ancak öbürü hiperbolik ise hiperboliktir. $G \to G/N$ izdüşümü de @prop:qiso-first gereğince bir kuazi izometridir ve aynı ispat geçerlidir.
:::

::: solution exr:hypg-bs
İki dönüşüm bağıntıyı sağlar, çünkü $\frac nm \bigl( \frac mn u + m \bigr) = u + n$ olur. O hâlde $BS(m, n)$, $\mathbb{R}$ üzerinde etki eder ve $a^k$, $u \mapsto u + k$ ile etki eder. O hâlde $a$'nın mertebesi sonsuzdur. $BS(m, n)$'nin hiperbolik bir grubun alt grubu olduğunu varsayalım.

$m \neq n$ ise $ta^mt^{-1} = a^n$, @thm:hypg-centralizer içindeki madde 3 ile çelişir.

$m = n$ ise $a^m$ ile $t$ değişmelidir. Ayrıca $a \mapsto (1, 0)$ ve $t \mapsto (0, 1)$ bağıntıya uyar, bu yüzden bir $BS(m, m) \to \mathbb{Z}^2$ homomorfizması tanımlar. Bu homomorfizma $a^{mi}t^j$'yi $(mi, j)$'ye götürür. O hâlde $a^{mi}t^j = 1$ yalnızca $i = j = 0$ için olur ve $\langle a^m, t \rangle \cong \mathbb{Z}^2$ elde edilir. Bu, @cor:hypg-no-plane ile çelişir.
:::

::: solution exr:hypg-index
Burada $a^n(x, y) = (x + 3ny, y)$ ve $b^n(x, y) = (x, y + 3nx)$ olur. $A$, $|x| > 1.4|y|$ olan küme, $B$ de $|y| > 1.4|x|$ olan küme olsun. Bunlar ayrıktır. $(x, y) \neq (0, 0)$, $A$'nın dışında olsun ve $n \neq 0$ olsun. O zaman $y \neq 0$ ve $|x + 3ny| \geq 3|y| - 1.4|y| > 1.4|y|$ olur, bu yüzden $a^n(x, y) \in A$ olur. Aynı şekilde $n \neq 0$ olan $b^n$, $B$'nin dışındaki $\neq 0$ olan her vektörü $B$'nin içine götürür. Özel olarak pinpon lemması uygulanır ve $a$ ile $b$ bir $F$ serbest grubunun bir tabanıdır.

İndeks sonsuzdur. $C$, $A \cup B$'nin dışındaki $\neq 0$ olan vektörlerin kümesi olsun. $w \neq 1$, $a$ ve $b$ ile yazılmış indirgenmiş bir kelime olsun. Son kuvveti $C$'yi $A$'nın ya da $B$'nin içine götürür ve daha önceki her kuvvet, o ana kadar ulaşılan kümeyi öbürünün içine götürür. O hâlde $w(C) \subseteq A \cup B$ olur ve $w(C)$, $C$'den ayrıktır. $n \geq 3$ için $v_n = (n, n + 1)$ vektörü $C$'dedir, çünkü $\frac{n+1}{n} \leq \frac43 < 1.4$ olur. O hâlde bütün $w \in F \setminus \{ 1 \}$ ve bütün $m, n \geq 3$ için $w(v_n) \neq v_m$ olur.

$g_n = \begin{pmatrix} n & -1 \\ n + 1 & -1 \end{pmatrix}$ matrisinin determinantı $1$'dir ve bu matris $(1, 0)$'ı $v_n$'ye götürür. İndeks sonlu olsaydı bu matrislerden ikisi aynı yan kümede olurdu, yani $w \in F$ ve $m \neq n$ ile $g_m = wg_n$ olurdu. O zaman $w(v_n) = v_m \neq v_n$, dolayısıyla $w \neq 1$ olur ve bu bir çelişkidir.
:::

::: solution exr:hypg-fixed-points
@thm:hypg-centralizer gereğince $s \mapsto g^{\lfloor s \rfloor}$ dönüşümü $\mathbb{R}$ üzerinde bir kuazi jeodeziktir. $R$, bunun için @thm:hypg-morse içindeki sayı olsun. @cor:hypg-rays gereğince $1$'den çıkan öyle $c_+$ ve $c_-$ ışınları vardır ki $c_{\pm}$'nin her noktası, $n \geq 0$ olan bir $g^{\pm n}$'ye en çok $R + 1$ uzaklıktadır ve tersine. $\xi_+$ ve $\xi_-$ bunların sınıfları olsun.

*Bunlar farklıdır.* $c_+$ ile $c_-$'nin denk olduğunu varsayalım. O zaman @lem:hypg-rays gereğince birbirlerine en çok $4\delta$ uzaklıktadırlar. O hâlde $n \geq 0$ olan her $g^n$, $k \geq 0$ olan bir $g^{-k}$'ye en çok $2R + 2 + 4\delta$ uzaklıktadır ve $|g^{n + k}|$ bütün $n$'ler için sınırlıdır. Bu, @thm:hypg-centralizer içindeki madde 1 ile çelişir.

*Bunlar sabittir.* $c_+$'nın her noktası bir $g^n$'ye en çok $R + 1$ uzaklıktadır. O hâlde $gc_+$'nın aynı noktası $g^{n+1}$'e en çok $R + 1$ uzaklıktadır ve $g^{n+1}$'in $g^n$'ye uzaklığı $|g|$'dir. O hâlde bütün $t$'ler için $d(gc_+(t), c_+(t)) \leq 2R + 2 + |g|$ olur. Aynısı $c_-$ için de geçerlidir.

*Üçüncüsü yoktur.* $\xi$, $\xi \neq \xi_{\pm}$ olan bir sabit nokta olsun ve $r$, $1$'den çıkan ve $\xi$ sınıfında olan bir ışın olsun. $s \geq 0$ ve $N \in \mathbb{Z}$ için $(r(s) \mid g^N)_1$ sayılarının sınırlı olduğunu iddia ediyoruz. Değilse bir işaretteki $N$'ler için, diyelim ki $N > 0$ için sınırsızdırlar. Her $t \geq 0$ için çarpım en az $t$ olacak şekilde $s$ ve $N$ seçin. @lem:hypg-product gereğince $r(t)$, $[1, g^N]$'nin bir noktasına en çok $4\delta$ uzaklıktadır. Bu nokta, $n \geq 0$ olan bir $g^n$ kuvvetine en çok $R$ uzaklıktadır ve bu kuvvet de $c_+$'nın bir noktasına en çok $R + 1$ uzaklıktadır. Sınır $t$'ye bağlı değildir. @lem:hypg-rays gereğince $r$ ile $c_+$ denktir, bu yüzden $\xi = \xi_+$ olur ve bu bir çelişkidir.

$m$ bu çarpımlar için bir sınır olsun, $\eta = 3\delta$ olsun ve $|g^N| > 2m + 2\eta$ olan bir $N$'yi sabit tutalım. $s > 2m + 2\eta$ olsun. @lem:hypg-broken lemmasını $r(s)$, $1$, $g^N$, $g^Nr(s)$ noktalarına uygularız. $1$'deki çarpım $(r(s) \mid g^N)_1 \leq m$'dir. $g^N$'deki çarpım $(1 \mid g^Nr(s))_{g^N} = (g^{-N} \mid r(s))_1 \leq m$'dir. O hâlde şu elde edilir:
$$ d(r(s), g^Nr(s)) \geq 2s + |g^N| - 4(m + \eta) . $$
Bu, $s \to \infty$ için $\infty$'a gider. Ama $g^N\xi = \xi$'dir, bu yüzden $r$ ve $g^Nr$ ışınları denktir ve bu uzaklık sınırlıdır. Bu bir çelişkidir.
:::

::: solution exr:hypg-free-product
$G = A * B$ olsun ve üreteç kümesi $S$, $A$ ile $B$'nin $\neq 1$ olan bütün elemanlarından oluşsun. İki komşu arasında bir ayrıt bulunan basit Cayley çizgesini (Kısım 1.3) kullanırız. Elemanlar arasındaki uzaklıklar aynıdır, bu yüzden bu çizge Cayley çizgesine kuazi izometriktir ve sınırı aynıdır. Her $g \in G$, $S$'nin sırayla $A$'da ve $B$'de bulunan elemanlarının bir $s_1s_2 \cdots s_n$ çarpımı olarak tek bir biçimde yazılır ve $|g| = n$ olur.

*$G$ hiperboliktir.* $g, h \in G$ için $p$, en uzun ortak başlangıçtaki çarpanların sayısı olsun. $g^{-1}h$ içinde bu çarpanlar sadeleşir. Sonraki iki çarpan ya farklı gruplardadır ya biri eksiktir ya da ikisi de aynı gruptadır ve $g^{-1}h$'nin bir çarpanını verir. O hâlde $|g^{-1}h|$ ya $|g| + |h| - 2p$ ya da $|g| + |h| - 2p - 1$ olur ve $(g \mid h)_1$ ya $p$ ya da $p + \frac12$ olur. $g, h$'nin $p$ çarpanlı bir ortak başlangıcı, $h, k$'nin de $q$ çarpanlı bir ortak başlangıcı varsa $g, k$'nin $\min(p, q)$ çarpanlı bir ortak başlangıcı vardır. O hâlde @eq:hypg-four-points, $G$'nin bütün elemanları için $1$'de $\eta = \frac12$ ile geçerlidir ve soldan çarpmayla her elemanda geçerlidir. Cayley çizgesinin her noktası bir elemana en çok $\frac12$ uzaklıktadır. Noktaları en çok $\frac12$ kaydırırsak her uzaklık en çok $1$, her çarpım en çok $\frac32$ değişir. O hâlde @eq:hypg-four-points Cayley çizgesinde $\eta = \frac12 + 3$ ile geçerlidir. @prop:hypg-four-points gereğince çizge hiperboliktir.

*Işınlar.* $1$'den çıkan bir $c$ ışını $|c(n)| = n$ olan $c(n)$ elemanlarından geçer. O hâlde $c$, $S$'de terimleri sırayla $A$'nın ve $B$'nin elemanları olan sonsuz bir $s_1, s_2, \dots$ dizisiyle aynı şeydir. İki dizi başlangıçta tam olarak $p$ terimde aynıysa $c(n)$ ile $c'(n)$ arasındaki uzaklık en az $2n - 2p - 1$'dir, bu yüzden ışınlar denk değildir. O hâlde $\pi \colon \mathcal{R}_1 \to \partial G$, kompakt bir uzaydan bir Hausdorff uzayına giden sürekli, birebir örten bir dönüşümdür ve bir homeomorfizmadır (@thm:tcpt-homeomorphism). $\mathcal{R}_1$'de diziler ancak ve ancak her terim bir süre sonra sabit kalıyor ise yakınsar.

*Cantor kümesi.* $q = (|A| - 1)(|B| - 1)$ olsun. Varsayım gereğince $q \geq 2$'dir. $A$'nın bir elemanıyla başlayan bir dizide terimleri ikişer ikişer alırız. $q$ olası ikili vardır ve ikililerin her dizisi ortaya çıkar. İkilileri $0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$ ile kodlayın. @ex:hypg-boundaries içindeki gibi bu, $\{ 0, 1 \}^{\mathbb{N}}$'ye bir homeomorfizma verir. Aynısı $B$'nin bir elemanıyla başlayan diziler için de geçerlidir. İki durum için başa bir $0$ ya da $1$ daha yazın. O hâlde $\partial G \cong \{ 0, 1 \}^{\mathbb{N}}$ olur ve bu bir Cantor kümesidir (@thm:tych-cantor-cube).
:::

::: solution exr:hypg-conjugacy
$x$, $u = x^{-1}vx$ olan en kısa elemanlardan biri olsun, $n = |x|$ olsun ve $M = \max(|u|, |v|)$ olsun. $t \mapsto x(t)$, $1$'den $x$'e bir jeodezik olsun. O zaman $t \mapsto vx(t)$, $v$'den $vx = xu$'ya bir jeodeziktir.

*İki jeodezik birbirine yakın kalır.* $0 \leq t \leq n$ için $d(x(t), vx(t)) \leq c$ olduğunu gösteririz. $1, x, xu, v$ dörtgeninde $x(t)$ noktası, başka bir kenar üzerindeki bir $w$ noktasına en çok $2\delta$ uzaklıktadır.

- $w = vx(t')$ olsun. $|x(t)| = t$ olduğundan ve $|vx(t')|$ ile $t'$ arasındaki fark en çok $|v|$ olduğundan $|t - t'| \leq |v| + 2\delta$ olur. O hâlde $d(x(t), vx(t)) \leq 2\delta + |v| + 2\delta \leq c$ olur.
- $w \in [1, v]$ olsun. O zaman $t \leq |v| + 2\delta$ ve $d(x(t), vx(t)) \leq t + |v| + t \leq 3|v| + 4\delta \leq c$ olur.
- $w \in [x, xu]$ olsun. O zaman $n - t \leq |u| + 2\delta$ olur ve aynı şekilde uzaklık en çok $2(n - t) + |u| \leq c$ olur.

*Sayma.* $t = 0, 1, \dots, n$ için $x(t)^{-1}vx(t)$ elemanları $B(c)$'dedir. $t < t'$ olmak üzere $y = x(t)$ ve $z = x(t')$ için bunlardan ikisinin eşit olduğunu varsayalım. O zaman $x' = yz^{-1}x$ şunu sağlar:
$$ x'^{-1}vx' = x^{-1}z(y^{-1}vy)z^{-1}x = x^{-1}z(z^{-1}vz)z^{-1}x = u , $$
ve $|x'| \leq t + (n - t') < n$ olur, bu bir çelişkidir. O hâlde $n + 1$ en çok $B(c)$'nin eleman sayısı kadardır.

*Algoritma.* Grup, $\delta$ ve bir Dehn sunumu sabittir. İki kelime verilmiş olsun ve $M$, harf sayılarının büyüğü olsun. $B(4\delta + 3M)$ yuvarının en çok $N = \sum_{i \leq 4\delta + 3M} (2|S|)^i$ elemanı vardır. En çok $N$ harfli her $x$ kelimesi için $x^{-1}vxu^{-1} = 1$ olup olmadığını @alg:hypg-dehn-algorithm ile test edin. Hiçbir $x$ testi geçmezse elemanlar eşlenik değildir. $u$ ve $v$ kendi elemanları için en kısa uzunlukta değilse sınır yine doğrudur, çünkü $M$ büyümüştür.
:::

::: solution exr:hypg-cone-types
1. $T(g)$, $|gh| < |g|$ olan bütün $h \in B(k)$ elemanlarının kümesi olsun ve $T(g) = T(g')$ olsun. $|h|$ üzerinden tümevarımla şunu gösteririz: $h$, $g$'nin koni tipindeyse $g'$'nün koni tipindedir. O zaman simetri gereğince koni tipleri eşittir. $h = 1$ için bu doğrudur. $|h_1| = |h| - 1$ ve $s \in S^{\pm1}$ olmak üzere $h = h_1s$ olsun. $|gh| = |g| + |h|$ eşitliğinden $|gh_1| = |g| + |h_1|$ elde ederiz. O hâlde tümevarımla $|g'h_1| = |g'| + |h_1|$ olur. $h$'nin $g'$'nün koni tipinde olmadığını varsayalım. O zaman $|g'h| \leq |g'| + |h| - 1$ ve $|g'h| \geq |g'h_1| - 1 \geq |g'| - 1$ olur.

$p$, $1$'den $g'h$'ye giden bir $\sigma$ jeodeziği üzerinde $|p| = |g'| - 1$ olan eleman olsun. ($g' = 1$ için bütün $h$'ler koni tipindedir.) O zaman $d(p, g'h) \leq |h|$ olur. $g'$ elemanı $1$'den $g'h_1$'e giden bir jeodezik üzerindedir. Bu, öbür kenarları $\sigma$ ve $g'h_1$'den $g'h$'ye giden bir ayrıt olan bir üçgenin kenarıdır. O hâlde $g'$, bir $q \in \sigma$ noktasına en çok $\delta + 1$ uzaklıktadır. O zaman $|q|$ ile $|g'|$ arasındaki fark en çok $\delta + 1$'dir, bu yüzden $d(q, p) \leq \delta + 2$ ve $d(g', p) \leq 2\delta + 3 \leq k$ olur. O hâlde $f = g'^{-1}p$, $T(g') = T(g)$ kümesindedir. Dolayısıyla $|gf| < |g|$ ve şu elde edilir:
$$ |gh| \leq |gf| + |f^{-1}h| < |g| + d(p, g'h) \leq |g| + |h| . $$
Bu, $|gh| = |g| + |h|$ ile çelişir. $B(k)$ yuvarı sonludur, bu yüzden sonlu sayıda $T(g)$ kümesi ve sonlu sayıda koni tipi vardır.

2. *Minimal kelimeler.* $S^{\pm1}$ harflerine, değeri $1$ olan bir $e$ harfi ekleyin. Harfleri $e$ ilk harf olacak şekilde sıralayın ve eşit uzunluktaki kelimeleri bir sözlükteki gibi sıralayın. Bütün harflerle yazılan kelimeler için $w'$, $e$ içermeyen kelimeler için $w$ yazın. Aynı uzunlukta ve aynı değerde hiçbir $w' < w$ yoksa $w$'ye minimal deyin. $w$ jeodezik değilse daha kısa bir kelimenin önüne birkaç $e$ harfi yazabiliriz ve $w$ minimal olmaz. O hâlde minimal kelimeler, kendi değerlerindeki bütün jeodezik kelimeler arasında ilk olan jeodezik kelimelerdir. Her $g$ elemanının tek bir minimal kelimesi vardır ve bu kelimenin uzunluğu $|g|$'dir. Minimal bir kelimenin her başlangıcı minimaldir, çünkü değilse başlangıcı değiştirebilirdik. O hâlde $s_n$, uzunluğu $n$ olan minimal kelimelerin sayısıdır.

*Durumlar.* $w$'nin ilk $i$ harfinin değeri için $w(i)$ yazın. $K \geq 4\delta + 6$ bir tam sayı olsun. Uzunluğu $n$ olan bir $w$ kelimesi için $E(w)$, şu özellikteki bütün $h \in B(K)$ elemanlarının kümesi olsun: uzunluğu $n$, değeri $w(n)h$ olan ve bütün $i \leq n$ için $d(w(i), w'(i)) \leq K$ sağlayan bir $w' < w$ kelimesi vardır. Boş kelime için bu küme boştur. $w's' < ws$ ancak ve ancak $w' < w$ ise ya da $w' = w$ ve $s' < s$ ise geçerlidir. O hâlde şu elde edilir:
$$ E(ws) = B(K) \cap \bigl( \{ s^{-1}hs' : h \in E(w), \; s' \text{ bir harf} \} \cup \{ s^{-1}s' : s' < s \} \bigr) . $$
O hâlde $E(ws)$ yalnızca $E(w)$'ye ve $s$'ye bağlıdır.

*İddia: $w$, uzunluğu $n$ olan minimal bir kelime ve $s \neq e$ bir harf olsun. O zaman $ws$ ancak ve ancak $1 \notin E(ws)$ ise minimaldir.* $1 \in E(ws)$ ise tanım gereğince $ws$ minimal değildir. $ws$ minimal olmasın ve $v$, değeri $ws$'nin değeri olan minimal kelime olsun. O zaman $n - 1 \leq \ell(v) \leq n + 1$ olur. Uzunluğu $n + 1$ olan bir $w'$ kelimesi elde etmek için $v$'nin önüne $j = n + 1 - \ell(v)$ tane $e$ harfi yazın. $w' < ws$ olur: $j > 0$ için $ws$'nin ilk harfi $e$ olmadığından, $j = 0$ için de $ws$ o zaman jeodezik ve $v$ ilk jeodezik kelime olduğundan. İki yolun birbirine en çok $K$ uzaklıkta kaldığını göstermeliyiz. $w$ ve $v$ kelimeleri jeodeziktir ve uçları arasındaki uzaklık $1$'dir. O hâlde $(w(n) \mid v(\ell(v)))_1 \geq \frac12(n + n - 1 - 1) = n - 1$ olur. @lem:hypg-product gereğince $d(w(i), v(i)) \leq 4\delta$, $i \leq n - 1$ için geçerlidir. $i = n$ ve $n + 1$ için her yol en çok iki adım daha atar ve $e$ harfleri zamanı en çok $2$ kaydırır. O hâlde bütün $i$'ler için $d((ws)(i), w'(i)) \leq 4\delta + 4 + 2 \leq K$ ve $1 \in E(ws)$ olur.

*Seri.* Makine $\emptyset$ durumuyla başlar. $E$ durumunda bir $s \neq e$ harfi okur ve formülle bir sonraki $E'$ kümesini hesaplar. $1 \in E'$ ise durur. İddia gereğince sonuna kadar okuduğu kelimeler tam olarak minimal kelimelerdir. Durumlar $B(K)$'nin alt kümeleridir, bu yüzden sonlu sayıdadırlar. $M$, $E$ ve $E'$ durumlarına karşılık gelen elemanı, $E$'den $E'$'ne götüren harflerin sayısı olan matris olsun. O zaman $s_n$, $M^n$'nin $\emptyset$ satırındaki elemanlarının toplamıdır. O hâlde $\sum_n s_nt^n$, $(1 - tM)^{-1}$'in bu satırdaki elemanlarının toplamıdır. Cramer kuralı gereğince her eleman, paydası $\det(1 - tM)$ olan bir rasyonel fonksiyondur ve bu payda $t = 0$ için $1$'dir.

$F_2$ ve bir taban için $n \geq 1$ olduğunda $s_n = 4 \cdot 3^{n-1}$ olur ve seri $\frac{1 + t}{1 - 3t}$'dir.
:::

::: solution exr:hypg-octagon-constant
Program, $9$ noktalı $B(1)$ için ve $65$ noktalı $B(2)$ için $0$ verir. O hâlde her dört nokta bunu verir. Bu yuvarların uzaklıkları bir ağacın uzaklıklarıdır: en çok $4$ harfli indirgenmiş bir kelime jeodeziktir, çünkü $8$'den az harfli indirgenmiş kelimelerden, boş kelime dışında hiçbiri $1$ değildir.

$B(3)$ için program $\eta = 2$ verir. Dört noktalı $\binom{457}{4} \approx 1.8 \cdot 10^9$ kümeyi birkaç dakikada denetler. Döşemenin bir köşesinin çevresindeki sekiz sekizgeni alın. Merkezleri Cayley çizgesinde uzunluğu $8$ olan bir döngü oluşturur. Bunları $0$ numarası $1$ elemanı olacak şekilde $-3, -2, \dots, 4$ ile numaralandırın. $-3, -1, 1, 3$ noktaları $B(3)$'tedir. Bunların arasında komşu olanların uzaklığı $2$, karşılıklı iki çiftin uzaklığı $4$'tür. Üç toplam $4$, $4$ ve $8$'dir, bu yüzden $\eta \geq 2$ olur.

Bütün $\Gamma$ grubu için bu sayılar yalnızca $\eta \geq 2$ alt sınırını verir. Hiçbir sonlu yuvar bir üst sınır vermez. Bir $\eta$'nın $\Gamma$'nın tamamı için işe yaradığı, @thm:qiso-octagon ve @cor:hypg-invariant ile elde edilir.
:::

::: solution exr:hypg-lean-sinh
Tanım gereğince $\sinh x = \frac12(e^x - e^{-x})$ olur. $x = \log(1 + \sqrt2)$ için bu $\frac12 \bigl( 1 + \sqrt2 - \frac{1}{1 + \sqrt2} \bigr)$ olur ve $\frac{1}{1 + \sqrt2} = \sqrt2 - 1$'dir.

```lean
import Mathlib

example : Real.sinh (Real.log (1 + √2)) = 1 := by
  have h : (0 : ℝ) < 1 + √2 := by positivity
  have h2 : √2 * √2 = (2 : ℝ) := Real.mul_self_sqrt (by norm_num)
  rw [Real.sinh_eq, Real.exp_neg, Real.exp_log h]
  field_simp
  linarith
```
:::

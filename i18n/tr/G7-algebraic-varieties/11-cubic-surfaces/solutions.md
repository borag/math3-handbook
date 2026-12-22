---
title: "Çözümler"
source: content/G7-algebraic-varieties/11-cubic-surfaces/solutions.md
source_hash: "06fbd4d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cubs-opening
1. Noktalar $[s : -s : t : -t]$, $[s : t : -s : -t]$ ve $[s : t : -t : -s]$'dir.
2. $\omega'^3 = 1$ olan $x + y = z + \omega'w = 0$ doğruları. Bunlar $x + y = 0$ düzlemindeki üç doğrudur. Başka bir eşlemenin bir doğrusu noktayı içermez: örneğin $x + \omega z = 0$ ve $y + \omega'w = 0$ orada doğru değildir.
3. Karakteristik $3$'te $x^3 + y^3 + z^3 + w^3 = (x + y + z + w)^3$'tür. Yüzey bir düzlemdir ve sonsuz çoklukta doğru içerir.
:::

::: answer chk:cubs-points
1. Hayır. $yz$, $xz$, $xy$ ve $-3w^2$ türevlerinin hepsi $p$'de $0$'dır. Yüzeyin $p$'den geçen doğruları $x = w = 0$ ve $y = w = 0$'dır. Gerçekten $[a : b : c : d] \ne p$, böyle bir doğrunun bir noktası olsun. O zaman bütün $s \in k$ için $ab(c + s) = d^3$'tür, dolayısıyla $ab = 0$ ve $d = 0$ olur.
2. Doğruların ikisinin ortak olduğu üç noktada. @prop:cubs-plane-sections gereğince bunlar kesitin tekil noktalarıdır: üç doğrunun yalnızca birinin üzerindeki bir nokta tekil değildir.
3. $H$ sonsuz çoklukta noktada teğet düzlem ise $F_H$'nin sonsuz çoklukta tekil noktası vardır. Ama $F_H$'nin katlı çarpanı yoktur, dolayısıyla yalnızca sonlu sayıda tekil noktası vardır (@prop:pcrv-finite-singular).
:::

::: answer chk:cubs-planes
1. $\lambda = 0$ ve $\mu = 0$ için. $l$'nin noktalarında, yani $s = 0$ olan yerde, artık koniğin denklemi $\lambda x^2 + \mu z^2 = 0$'dır. $\lambda\mu \ne 0$ için bunlar iki noktadır, dolayısıyla öteki iki doğru $l$'yi farklı noktalarda keser. $\mu = 0$ için iki doğru da $l$'yi $x = 0$ noktasında, $\lambda = 0$ için $z = 0$ noktasında keser.
2. Doğrudan geçen düzlemler, $y, z, s$ koordinatlarıyla, $x = \lambda s$, $w = \mu s$'dir. Kesit $s(\lambda yz - \mu^3s^2)$'dir. Demek ki $b = \lambda$, $f = -\mu^3$ ve $\Delta = -fb^2 = \lambda^2\mu^3$ olur. Yalnızca iki sıfır vardır, ikisi de katlıdır ve $x = 0$ ile $w = 0$ düzlemleri içindir. Demek ki @thm:cubs-five-planes bu tekil yüzey için doğru değildir.
3. Hayır. Kesitin katlı bir çarpanı olurdu; bu, @prop:cubs-plane-sections ile çelişir.
:::

::: answer chk:cubs-theorem
1. Birkaç yerde. $\Delta$'nın sıfırları basit olduğundan bir doğrudan geçen beş tane üç teğetli düzlem vardır. Hiçbir kesitin katlı çarpanı yoktur, dolayısıyla üç teğetli bir düzlemin üç farklı doğrusu vardır. Ayrıca $S$'nin bir noktadan geçen doğruları aynı düzlemdedir.
2. Bir doğru $S$ üzerindeyse karmaşık eşlenik doğru da öyledir. Demek ki gerçek olmayan doğrular çiftler hâlinde gelir ve sayıları çift sayıdır. $27$ tek sayı olduğundan gerçek doğruların sayısı tek sayıdır.
3. $l_3$, $l_1$ ile $l_2$'nin $H$ düzlemindeki üçüncü doğru olsun. $H$ dışındaki her doğru üç doğrunun tam olarak birini keser. Demek ki $l_1$'i de $l_2$'yi de kesmeyen doğrular, $H$ dışındaki, $l_3$'ü kesen $8$ doğrudur.
:::

::: answer chk:cubs-rational
1. Beş $n_1, \dots, n_5$ transversalini. $\varphi$ bir eğri üzerinde sabit ise eğrinin $l$ ve $m$ dışındaki noktaları, $l$ ve $m$'yi kesen aynı doğru üzerindedir. Demek ki eğri bu doğrudur. $l$ ve $m$ eğrileri büzülmez, çünkü $\varphi$'nin bir bileşeni onların üzerindeki koordinattır.
2. $q = ([x : y], [z : w])$ için bu, $l$'nin $[xR : yR : 0 : 0] = [x : y : 0 : 0]$ noktasıdır.
3. On doğru $l$'yi, on doğru $m$'yi, beş doğru ikisini de keser. Demek ki $15$ doğru bunların en az birini keser ve $27 - 2 - 15 = 10$ doğru ikisini de kesmez.
:::

::: answer chk:cubs-six-points
1. $C$ koniğinin kendisini. $W$'nin, $C$'nin bir noktasında daha $0$ olan bir kübik formu $C$ üzerinde $0$'dır. O zaman, teoremin 1. maddesinin ispatındaki gibi, $C$'nin bütün noktalarının görüntüsü aynıdır.
2. $u$ noktası, noktaların ikisinden geçen $15$ doğrunun hiçbirinin ve $6$ koniğin hiçbirinin üzerinde değildir.
3. Kübik, $p_2$ dışındaki bütün noktalardan geçen konik ile $p_1$ ve $p_2$'den geçen doğrunun birleşimidir. $p_1$'de çift katlı bir noktası vardır ve $a_1$ doğrusunun kesite ait olmasının nedeni budur.
:::

::: answer chk:cubs-configuration
1. $a_1$ ve $a_2$ aykırıdır, dolayısıyla beş doğru vardır: $b_3$, $b_4$, $b_5$, $b_6$ ve $c_{12}$.
2. İkisiyle de kesişen biricik doğru olan $c_{56}$'dır.
3. Grup $27$ doğrunun hepsini birbirine bağlar, dolayısıyla $51\,840/27 = 1920$ simetri $a_6$'yı sabit bırakır.
:::

::: answer chk:cubs-real
1. Birinci türden $15$ doğrunun. Ötekiler için $\rho = (-1 \pm \sqrt{5})/2$'dir. Böyle bir doğrunun rasyonel katsayılı denklemleri olsaydı bir $i$ için $x_i \ne 0$ olan rasyonel bir nokta içerirdi ve $\rho = (x_{i - 1} + x_{i + 1})/x_i$ rasyonel olurdu.
2. Altı. Noktaların iki yerdeki koordinatları $1$ ve $-\omega$, ötekiler $0$'dır ve $\omega = 1$ biricik gerçek seçimdir. Demek ki her koordinat çifti için bir tane vardır.
3. $x + y + z + w = 0$ düzleminde.
:::

::: answer chk:cubs-computing
1. $xy(x + y)$ formu $0$ değildir, ama $z = w = 0$ doğrusunun $\mathbb{F}_2$ üzerindeki üç noktasının hepsinde $0$'dır. $3$ dereceli bir formun bir doğru üzerinde üç sıfırı olabilir.
2. Formül $13^2 + 7 \cdot 13 + 1 = 261$ verir.
3. $\mathbb{F}_7$ üzerinde yüzeyin yalnızca $15$ doğrusu vardır, önerme ise $27$ doğrunun hepsini gerektirir.
:::

## Alıştırmalar

::: solution exr:cubs-triple-plane
Türevler $yz$, $xz$, $xy$ ve $-3w^2$'dir. Bunların hepsi ancak ve ancak $w = 0$ ve $x, y, z$'nin ikisi $0$ ise $0$'dır. Demek ki tekil noktalar $[1 : 0 : 0 : 0]$, $[0 : 1 : 0 : 0]$ ve $[0 : 0 : 1 : 0]$'dır.

$z = cw$ düzleminde $x, y, w$ koordinatları ve $cxyw - w^3 = w(cxy - w^2)$ kesiti vardır. $c \ne 0$ için konik indirgenemezdir ve katlı çarpan yoktur. $c = 0$ için kesit $-w^3$'tür.

$z = cx$ düzleminde kesit $cx^2y - w^3$'tür. $c \ne 0$ için indirgenemezdir, çünkü $y$'ye göre derecesi $1$'dir ve iki katsayısı $cx^2$ ile $-w^3$'ün ortak çarpanı yoktur. $c = 0$ için yine $-w^3$'tür. Demek ki yalnızca $z = 0$ düzlemi katlı bir çarpan verir. @prop:cubs-plane-sections gereğince pürüzsüz bir kübik yüzeyin böyle bir düzlemi yoktur.
:::

::: solution exr:cubs-clebsch-line
@prop:cubs-clebsch gereğince yüzey, $x_0 + x_1 = 0$ olan ve $x_2, x_3, x_4$'ün ikisinin toplamının $0$, üçüncüsünün de $0$ olduğu doğruları içerir. Bunlar şunlardır:
$$ x_0 + x_1 = x_2 + x_3 = x_4 = 0 , \quad x_0 + x_1 = x_2 + x_4 = x_3 = 0 , \quad x_0 + x_1 = x_3 + x_4 = x_2 = 0 . $$
Üçü de $[1 : -1 : 0 : 0 : 0]$ noktasını içerir. @prop:cubs-three-lines gereğince pürüzsüz bir kübik yüzeyin bir noktasından en çok üç doğrusu geçer, dolayısıyla başkası yoktur.
:::

::: solution exr:cubs-ten
$a_1$ ile kesişen doğrular $b_2, \dots, b_6$ ve $c_{12}, \dots, c_{16}$'dır. $b_j$ ve $c_{1j}$ doğruları kesişir, dolayısıyla beş düzlem $j = 2, \dots, 6$ için $a_1, b_j, c_{1j}$'yi içerir.

$c_{12}$ ile kesişen doğrular $a_1, a_2, b_1, b_2$ ve $i, j \in \{3, 4, 5, 6\}$ olan altı $c_{ij}$'dir. Düzlemler $c_{12}$'yi ve şu çiftlerden birini içerir:
$$ a_1, b_2 \qquad a_2, b_1 \qquad c_{34}, c_{56} \qquad c_{35}, c_{46} \qquad c_{36}, c_{45} . $$
:::

::: solution exr:cubs-fermat-tritangent
*Birinci tür.* $x_i$ ve $x_j$ dört koordinatın ikisi, $x_m, x_n$ öteki ikisi olsun. $\omega^3 = 1$ olsun. $x_i + \omega x_j = 0$ düzleminde $x_i^3 + x_j^3 = 0$'dır, dolayısıyla kesit, $\eta^3 = 1$ olmak üzere $x_m^3 + x_n^3 = \prod_\eta (x_m + \eta x_n)$'dir. Bunlar üç doğrudur ve hepsi $x_m = x_n = 0$ olan noktayı içerir. Böyle $6 \cdot 3 = 18$ düzlem vardır.

*İkinci tür.* Önce $x + y + z + w = 0$ düzlemini ele alın. $w = -(x + y + z)$ koyalım. O zaman
$$ x^3 + y^3 + z^3 - (x + y + z)^3 = -3(x + y)(y + z)(z + x) . $$
Doğrular $x + y = z + w = 0$, $y + z = x + w = 0$ ve $z + x = y + w = 0$'dır. Bir ortak nokta $x + y = y + z = z + x = 0$ eşitliklerini sağlar, dolayısıyla $x = z = -y$ ve $2x = 0$ olur. $\operatorname{char} k \ne 2$ olduğundan ortak nokta yoktur ve doğrular bir üçgen oluşturur.

$y$, $z$, $w$'nin $1$'in küpkökleriyle çarpımları yüzeyi kendisine gönderir. Demek ki $\omega_i^3 = 1$ olan $x + \omega_1y + \omega_2z + \omega_3w = 0$ düzlemleri de üç teğetli düzlemlerdir ve doğruları bir üçgen oluşturur. Böyle $3^3 = 27$ düzlem vardır.

*Başkası yoktur.* İki listedeki düzlemler farklıdır ve $18 + 27 = 45$'tir. @prop:cubs-numbers gereğince bunlar hepsidir. Demek ki üç doğru, ancak ve ancak birinci türden $18$ düzlemde aynı noktadan geçer.
:::

::: solution exr:cubs-triple-cover
*Madde 1.* $w^3 - f$'nin türevleri $3w^2$ ve $-f_x$, $-f_y$, $-f_z$'dir. Bunların ve $w^3 - f$'nin bir ortak sıfırında $w = 0$'dır, dolayısıyla $f$ ve türevleri $(x, y, z)$'de $0$'dır. $f$ pürüzsüz olduğundan $x = y = z = 0$ da olur. Demek ki tekil nokta yoktur.

*Madde 2.* Düzlemin koordinatlarını, $t$, $y = 0$ olacak ve $p$, $t$ üzerinde $x = 0$ olacak biçimde seçelim. $t$ üzerinde $f$ formunun derecesi $3$'tür ve $p$'de mertebesi $3$ olan bir sıfırı vardır, dolayısıyla $cx^3$'tür. $c \ne 0$'dır: aksi hâlde $y$, $f$'yi böler, oysa $3$ dereceli pürüzsüz bir form indirgenemezdir, çünkü iki çarpanın ortak noktaları tekildir. $t$'den ve $[0 : 0 : 0 : 1]$'den geçen düzlem $y = 0$, kesit ise $w^3 - cx^3$'tür. Bu, $x$ ve $w$'de, hepsi $p$'de $0$ olan üç farklı doğrusal formun çarpımıdır. Demek ki düzlem $p$'den geçen üç doğru içerir.

*Madde 3.* $L$ yüzey üzerinde bir doğru olsun. $e = [0 : 0 : 0 : 1]$ yüzey üzerinde olmadığından $L$, $e$ noktasını içermez. Demek ki $e$'den izdüşüm $L$'yi düzlemin bir $t$ doğrusuna gönderir ve $w$, $t$ üzerinde, $g^3 = f$ olan bir $g$ doğrusal formudur. $f$ indirgenemez olduğundan $g \ne 0$'dır. Demek ki $t$ üzerinde $f$'nin, $g$'nin sıfırında mertebesi $3$ olan bir sıfırı vardır ve $t$ bir büküm teğetidir. Tersine, 2. madde gereğince her büküm teğetinin üzerinde yüzeyin tam üç doğrusu, yani $t$ üzerinde $g^3 = f$'nin $g$ çözümleri vardır. @thm:cubs-27 gereğince $27/3 = 9$ büküm teğeti vardır.
:::

::: solution exr:cubs-third-line
$H$, $l$ ile $m$'nin gerdiği düzlem olsun. @prop:cubs-plane-sections gereğince $S \cap H$ kesiti üç farklı doğrudan oluşur ve bunların ikisi $l$ ve $m$'dir. Üçüncüsü $n$'dir. $l$ ve $m$'yi içeren üç teğetli bir düzlem $H$'dir, dolayısıyla $n$ biriciktir.

Üçüncü doğru öteki ikisiyle de kesişir. @prop:cubs-meeting gereğince $c_{12}$, $a_1$ ve $b_2$ ile kesişen biricik doğrudur. $a_1, c_{12}$ için üçüncü doğru $b_2$, $c_{14}, c_{26}$ için $c_{35}$'tir.

$m'$, $S$'nin $l$'yi de $m$'yi de kesmeyen bir doğrusu olsun. O zaman $m'$, $H$ içinde bulunmaz. $H$'yi $S \cap H = l \cup m \cup n$'nin bir noktasında keser. Bu nokta $l$ ya da $m$ üzerinde değildir, dolayısıyla $n$ üzerindedir.
:::

::: solution exr:cubs-skew-pairs
@prop:cubs-meeting gereğince aykırı çiftler şunlardır.

- $a_i, a_j$ ve $b_i, b_j$: $15 + 15 = 30$ çift.
- $a_i, b_i$: $6$ çift.
- $i \notin \{j, k\}$ olan $a_i, c_{jk}$: $6 \cdot 10 = 60$ çift ve $b_i, c_{jk}$ için aynı sayıda çift. Birlikte $120$.
- Üç farklı sayıyla $c_{ij}, c_{ik}$: bir $i$ sayısı ve geriye kalan beş sayıdan iki başka sayı $6 \cdot 10 = 60$ çift verir.

Toplam $30 + 6 + 120 + 60 = 216$'dır.

$c_{12}$ doğrusu, kendisiyle kesişen on doğru arasındaki aykırı çiftlerin bir transversalidir. Bu on doğru, @thm:cubs-five-planes gereğince, beş çift oluşturur ve farklı çiftlerin doğruları aykırıdır. Demek ki $\binom{10}{2} - 5 = 40$ aykırı çift vardır. Bu, bütün üzerinde bulunmaların bir sayımıyla uyuşur: $216 \cdot 5 = 1080 = 27 \cdot 40$.
:::

::: solution exr:cubs-forty-five
*Madde 1.* Üç teğetli bir düzlemin üç doğrusu birbiriyle kesişir. $a_i$ doğrularının herhangi ikisi aykırıdır, $b_j$'ler de öyledir. Demek ki bir düzlem her türden en çok birini içerir. $a_i$'yi içeriyorsa, @exr:cubs-ten gereğince, öteki ikisi $b_j$ ve $c_{ij}$'dir. Bunlar $i \ne j$ olan $6 \cdot 5 = 30$ düzlemdir ve bir $b_j$ doğrusu olan bütün düzlemleri içerirler. Öteki düzlemler, birbiriyle kesişen üç $c_{ij}, c_{kl}, c_{mn}$ doğrusu içerir. Demek ki $i, j, k, l, m, n$, bir sırada altı sayıdır ve bunları üç çifte ayırmanın $5 \cdot 3 = 15$ yolu vardır. Toplam $45$'tir.

*Madde 2.* $l$, $S$'nin $H$ içindeki bir doğrusu olsun. $H'$ içinde değildir: $S$'nin $H'$ içindeki doğruları üç tanedir ve bunların hiçbiri $H$ içinde değildir. @thm:cubs-27 teoreminin ispatında, $S$'nin $H'$ dışındaki bir doğrusunun, $S$'nin $H'$ içindeki üç doğrusunun tam olarak birini kestiğini gördük.
:::

::: solution exr:cubs-cayley-lines
$xyz + xyw + xzw + yzw = 0$ denklemi $xy(z + w) = -zw(x + y)$'dir. @ex:cubs-cayley örneğindeki dokuz doğru yüzeyin üzerindedir: $x = y = 0$ gibi bir ayrıt üzerinde her terim $0$'dır ve $x + y = z + w = 0$ üzerinde iki taraf da $0$'dır. Öteki doğrular koordinatların permütasyonlarından elde edilir.

$L$ yüzey üzerinde herhangi bir doğru olsun. Koordinatlar $L$ üzerinde iki değişkenli, doğrusal formların uzayını geren $x, y, z, w$ doğrusal formlarıdır.

*Birinci durum: bir koordinat $L$ üzerinde $0$'dır.* $x = 0$ olsun. O zaman $L$ üzerinde $yzw = 0$'dır, dolayısıyla bir koordinat daha $0$'dır ve $L$ bir ayrıttır.

*İkinci durum: hiçbir koordinat $L$ üzerinde $0$ değildir, ama $x + y = 0$'dır.* O zaman $xy(z + w) = 0$'dır, dolayısıyla $z + w = 0$ olur ve $L$ dokuz doğrudan biridir. Aynısı öteki çiftler için de geçerlidir.

*Üçüncü durum: hiçbir koordinat ve iki koordinatın hiçbir toplamı $L$ üzerinde $0$ değildir.* O zaman $xy(z + w) = -zw(x + y)$'nin iki tarafı da $0$ değildir ve doğrusal çarpanları sabit çarpanlar farkıyla karşılaştıralım. Önce $x$'in $z$ ile de $w$ ile de orantılı olmadığını varsayalım. O zaman $x$, $x + y$ ile orantılıdır, dolayısıyla $c$ bir sabit olmak üzere $y = cx$'tir. Denklem $cx^2(z + w) = -(1 + c)zwx$, dolayısıyla $cx(z + w) = -(1 + c)zw$ olur. O zaman $x$, $zw$'yi böler; bu bir çelişkidir. Demek ki her koordinat öteki tarafın bir koordinatıyla orantılıdır: $x$, $z$ ile ya da $w$ ile orantılıdır. İki tarafta $x, z$ ve $y, w$ çiftleriyle aynı akıl yürütme, $x$'in $y$ ile ya da $w$ ile orantılı olduğunu gösterir. $x, w$ ve $y, z$ çiftleriyle de $y$ ile ya da $z$ ile orantılıdır. Demek ki $x$, öteki üç koordinatın en az ikisiyle orantılıdır. Aynısı her koordinat için geçerlidir. Demek ki, $x$ ile birlikte, en az üç koordinat birbiriyle orantılıdır. Dördüncüsü ötekilerin ikisiyle, dolayısıyla hepsiyle orantılıdır. Bu, bunların $2$ boyutlu bir uzayı germesiyle çelişir.

Demek ki tam dokuz doğru vardır.
:::

::: solution exr:cubs-three-lines
$H = \mathbb{T}_pS$ olsun. Önermenin 1. maddesi gereğince $S$'nin $p$'den geçen bütün doğruları $H$ içindedir.

$S$'nin üç doğrusunun $p$'den geçtiğini varsayalım. O zaman bunların denklemleri $F_H$'nin üç farklı doğrusal çarpanıdır. $F_H \ne 0$'ın derecesi $3$ olduğundan, bir sabit çarpan farkıyla, bu üç formun çarpımıdır. Üçü de $p$'de $0$'dır, dolayısıyla $F_H$'nin $p$'deki katlılığı $3$'tür. $S \cap H$ kümesi üç doğrunun birleşimidir.

Tersine, $F_H$'nin $p$'deki katlılığı $3$ olsun. $H$'nin koordinatlarını $p = [0 : 0 : 1]$ olacak biçimde seçelim. O zaman $F_H(x, y, 1)$'in derecesi $3$'ten küçük terimi yoktur. Demek ki $F_H$ yalnızca $x$ ve $y$'de $3$ dereceli bir formdur. @prop:pvar-line-hypersurface gereğince $x$ ve $y$'de üç doğrusal formun çarpımıdır. @prop:cubs-plane-sections gereğince bunlar birbirleriyle orantılı değildir. $S$'nin $p$'den geçen üç farklı doğrusunu verirler.
:::

::: solution exr:cubs-multiple-root
*Madde 1.* Koordinatları, $l$, $z = w = 0$ ve $p = [0 : 0 : 1 : 0]$ olacak biçimde seçelim. $p \notin l$ olduğundan bu olanaklıdır. @eq:cubs-sorted gösteriminde $l$ ve $p$'den geçen düzlem, $[\lambda : \mu] = [1 : 0]$ olmak üzere, $w = 0$'dır. $3$ dereceli bir form ancak ve ancak $z^3$'lü ya da $z^2$'li terimi yoksa $p$'de tekildir. Demek ki $d$ ve $e$'nin $z^2$ terimi, $f$'nin de $z^3$ terimi ve $z^2w$ terimi yoktur. Yani
$$ w \mid d , \qquad w \mid e , \qquad w^2 \mid f . $$
Bu nedenle $\mu^2$, $\Delta$'nın beş teriminin, $4acf$, $bde$, $-ae^2$, $-cd^2$ ve $-fb^2$'nin her birini böler. Demek ki $\Delta = 0$'dır ya da $[1 : 0]$, katlılığı en az $2$ olan bir sıfırdır.

*Madde 2.* Denklemi $xy(z + w) + zw(x + y) = 0$ olarak yazalım ve $y$ ve $w$ yerine $u = x + y$ ve $v = z + w$ kullanalım. O zaman $xy = xu - x^2$ ve $zw = zv - z^2$ olur. $u = \lambda s$ ve $v = \mu s$ için denklem şudur:
$$ s \, \big( \mu(\lambda xs - x^2) + \lambda(\mu zs - z^2) \big) = 0 . $$
Demek ki artık konik için $a = -\mu$, $b = 0$, $c = -\lambda$, $d = \lambda\mu$, $e = \lambda\mu$ ve $f = 0$'dır. Bu şunu verir:
$$ \Delta = -ae^2 - cd^2 = \lambda^2\mu^3 + \lambda^3\mu^2 = \lambda^2\mu^2(\lambda + \mu) . $$
Çift katlı sıfırlar $\lambda = 0$, yani $x + y = 0$ düzlemi ve $z + w = 0$ düzlemidir. Bunların her biri dört tekil noktanın ikisini içerir. Basit sıfır, hiçbir tekil nokta içermeyen $x + y + z + w = 0$ düzlemidir.

*Madde 3.* $F = x^2z + w^3$ olsun. Yüzey, bir kübik eğri üzerinde, tepe noktası $[0 : 1 : 0 : 0]$ olan bir konidir ve $z = w = 0$ doğrusunu içerir. $[0 : 0 : 1 : 0]$ noktası tekildir ve doğrunun üzerinde değildir. @eq:cubs-sorted içinde $a = z$, $f = w^3$ ve $b = c = d = e = 0$'dır. Demek ki $\Delta$'nın her terimi $0$'dır. Gerçekten her $\lambda x^2 + \mu^3s^2$ formu $x$ ve $s$'de iki doğrusal formun çarpımıdır, dolayısıyla artık konik tepe noktasından geçen doğrulardan oluşur.
:::

::: solution exr:cubs-seventy-two
@prop:cubs-meeting gereğince şu kümeler altılıdır.

- $\{a_1, \dots, a_6\}$; altı $a_i$ doğrusu vardır.
- $\{b_1, \dots, b_6\}$; hiçbir $a_i$ doğrusu yoktur.
- İki $i \ne j$ sayısı için $\{a_i, b_i, c_{jm} : m \ne i, j\}$, örneğin $\{a_1, b_1, c_{23}, c_{24}, c_{25}, c_{26}\}$. Bunlar yalnız bir $a_i$ doğrusu olan $30$ altılıdır. Gerçekten $i \notin \{j, m\}$ olduğundan $a_i$ ve $b_i$, $c_{jm}$'ye aykırıdır. $c_{jm}$ doğrularının $j$ sayısı ortaktır.
- $\{i, j, m\}$ ve $\{n, p, q\}$, $\{1, \dots, 6\}$'nın iki parçası olmak üzere $\{a_i, a_j, a_m, c_{np}, c_{nq}, c_{pq}\}$. Bunlar üç $a_i$ doğrusu olan $20$ altılıdır.
- Aynı biçimde $\{b_i, b_j, b_m, c_{np}, c_{nq}, c_{pq}\}$. Bunlar $a_i$ doğrusu olmayan $20$ altılıdır.

Toplam $1 + 1 + 30 + 20 + 20 = 72$'dir. @thm:cubs-group gereğince bunlar hepsidir. Demek ki altılıların birinde altı $a_i$ doğrusu, $20$'sinde üç, $30$'unda yalnız bir $a_i$ doğrusu vardır, $21$'inde ise hiç yoktur.

Her altılı kendi çift altılısını belirler. Bunları @prop:cubs-meeting ile buluruz.

- $a_1, \dots, a_6$ ve $b_1, \dots, b_6$ satırları $1$ çift altılı verir.
- $i \ne j$ için $m, n, p, q$ öteki sayılar olsun. Şu satırlar
$$ \begin{array}{cccccc} a_i & b_i & c_{jm} & c_{jn} & c_{jp} & c_{jq} \\ a_j & b_j & c_{im} & c_{in} & c_{ip} & c_{iq} \end{array} $$
bir çift altılı oluşturur. $i$ ile $j$'nin yer değiştirmesi satırların yerlerini değiştirir, dolayısıyla bunlar $30/2 = 15$ tanedir.
- $20$ $\{i, j, m\}$ parçasının her biri için şu satırlar
$$ \begin{array}{cccccc} a_i & a_j & a_m & c_{np} & c_{nq} & c_{pq} \\ c_{jm} & c_{im} & c_{ij} & b_q & b_p & b_n \end{array} $$
bir çift altılı oluşturur.

Toplam $1 + 15 + 20 = 36$'dır.
:::

::: solution exr:cubs-four-parameters
*Madde 1.* $T(S) = S$ olan bir $T$ projektif dönüşümü $27$ doğruyu permüte eder. Yalnızca sonlu sayıda permütasyon vardır. Demek ki $T$, $27$ doğrunun her birini kendisine gönderiyorsa $T$'nin birim dönüşüm olduğunu göstermek yeter.

$l = b_2$ ve $m = b_1$, denklemleri $z = w = 0$ ve $x = y = 0$ olan aykırı doğrular olsun. @prop:cubs-transversals önermesinin ispatı gereğince $l$ ile $m$'nin beş transversali $l$'den geçen farklı üç teğetli düzlemlerdedir. Demek ki @thm:cubs-five-planes teoreminin 3. maddesi gereğince $l$'yi beş farklı noktada keserler. $T$ dönüşümü bu noktaları sabit bırakır, dolayısıyla $l$'nin bütün noktalarını sabit bırakır. Aynısı $m$ için de geçerlidir. Demek ki $T$, elemanları $\alpha, \alpha, \beta, \beta$ olan bir köşegen matrisle verilir.

$c_{12}$ doğrusu transversallerden biridir ve $c_{34}$ ile de kesişir. $c_{34}$ doğrusu $b_1$ ile de $b_2$ ile de kesişmez. Demek ki $c_{12}$ ile $c_{34}$'ün ortak noktası, $l$ üzerindeki bir $v \ne 0$ ve $m$ üzerindeki bir $v' \ne 0$ için bir $[v + v']$ noktasıdır. $T$ dönüşümü onu sabit bırakır, dolayısıyla $\alpha = \beta$ olur. Demek ki $T$ birim dönüşümdür.

*Madde 2.* Projektif dönüşümler, $\mathbb{P}^{15}$ içindeki $\det A \ne 0$ açık kümesinin $[A]$ noktalarıdır. Bu, boyutu $15$ olan indirgenemez bir varyetedir. $S = V(F)$ yüzeyi, denklemi $F(A^*v) = 0$ olan yüzeye gider; burada $A^*$ ek matristir, yani $A^{-1}$'in, elemanları polinom olan bir katıdır. Demek ki bu varyeteden $\mathbb{P}^{19}$'a bir morfizmamız vardır. $Y$ onun görüntüsünün kapanışı olsun. İndirgenemezdir. İki dönüşümün görüntüsü ancak ve ancak dönüşümler $S$'yi kendisine gönderen bir dönüşüm kadar farklı ise aynıdır. 1. madde gereğince her lif sonludur. Demek ki @thm:vdim-fibres, $\dim Y = 15$ verir.

*Madde 3.* Düzlemin altı noktası $6 \cdot 2 = 12$ parametreye bağlıdır. Düzlemin bir projektif dönüşümü $8$ parametreye bağlıdır. Böyle bir dönüşüm, yalnızca kübiklerin koordinatlarını değiştirdiğinden, yüzeyi $\mathbb{P}^3$'ün projektif dönüşümleri farkıyla değiştirmez. @prop:pvar-frames gereğince ilk dört noktayı $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$ ve $[1 : 1 : 1]$'e taşıyabiliriz. O zaman $p_5$ ve $p_6$'nın yalnızca $4 = 12 - 8$ koordinatı serbesttir. $\mathbb{P}^3$'ün projektif dönüşümleri farkıyla bir yüzey bu $p_5, p_6$ ikililerinin yalnızca sonlu sayıda olanından gelir. Gerçekten $51\,840$ sıralı altılı vardır ve her biri noktaları, düzlemin bir projektif dönüşümü farkıyla, verir. Demek ki parametreler gereksiz değildir ve sayı yine $4$'tür.
:::

::: solution exr:cubs-fermat-group
Dört koordinatın $1$'in küpkökleriyle çarpılması $x^3 + y^3 + z^3 + w^3$'ü değiştirmez, bir permütasyon da değiştirmez. $3^4$ çarpma vardır ve bunların ikisi ancak ve ancak aralarında yalnızca ortak bir çarpan farkı varsa aynı projektif dönüşümdür. Demek ki $27$ projektif dönüşüm verirler ve bunlar bir $D$ grubu oluşturur. Permütasyonlar $24$ dönüşüm verir. Her $\sigma$ permütasyonu $\sigma D\sigma^{-1} = D$'yi sağlar ve yalnızca birim dönüşüm hem bir permütasyondur hem $D$ içindedir. Demek ki çarpımlar $27 \cdot 24 = 648$ elemanlı bir grup oluşturur.

$x + \omega y = z + \omega'w = 0$ doğrusu, $x + y = z + w = 0$'dan $y$ ve $w$'nin $1$'in küpkökleriyle çarpılmasıyla elde edilir. Permütasyonlar koordinatların üç eşlemesini birbirine bağlar. Demek ki grup $27$ doğrunun hepsini birbirine bağlar.

Grup doğruların kümesi üzerinde etki eder ve bütün doğrular tek bir yörünge oluşturur. Demek ki verilen bir doğruyu sabit bırakan elemanlar $648/27 = 24$ elemanlı bir alt grup oluşturur.
:::

::: solution exr:cubs-real-lines
*Madde 1.* Gerçek olmayan doğrular çiftler oluşturur, dolayısıyla sayıları çift sayıdır. $27$ tek sayı olduğundan gerçek bir doğru vardır. Eşlenik doğrusuna eşit olan bir doğrunun gerçek denklemleri vardır.

*Madde 2.* Öteki iki doğrusu yer değiştirmeyen gerçek bir düzlem iki gerçek doğru daha içerir ve böyle $5 - 2t - n$ düzlem vardır. Öteki düzlemlerdeki, $l$ dışındaki iki doğru gerçek değildir. Demek ki $2(5 - 2t - n)$ gerçek doğru $l$'yi keser.

*Madde 3.* @thm:cubs-group gereğince simetriler bütün doğruları birbirine bağlar, dolayısıyla $l = a_6$ alabiliriz. $a_6$'dan geçen beş $H_j$ düzlemi, $j \le 5$ için $b_j$ ve $c_{j6}$ doğrularını içerir. $a_6$ ile kesişmeyen bir $m$ doğrusu için $J(m)$, $m$'nin $c_{j6}$ ile kesiştiği $j \le 5$ sayılarının kümesi olsun. Öteki $j$'ler için $m$, $b_j$ ile kesişir. @prop:cubs-meeting gereğince şunlar vardır:
$$ J(a_i) = \{i\} , \qquad J(c_{ij}) = \{1, \dots, 5\} \setminus \{i, j\} , \qquad J(b_6) = \{1, \dots, 5\} . $$
Demek ki $J(m)$ kümeleri, $\{1, \dots, 5\}$'in eleman sayısı tek sayı olan $5 + 10 + 1 = 16$ alt kümesidir ve her biri bir kez ortaya çıkar. Eleman sayısı tek sayı olan iki alt küme çift sayıda yerde farklıdır. Eleman sayısı tek sayı olan verilen bir alt kümeden çift sayıda yerde farklı olan bütün alt kümelerin eleman sayısı da tek sayıdır, dolayısıyla hepsi ortaya çıkar.

*Madde 4.* $H_i$ düzlemlerindeki öteki $l_i, l_i'$ doğrularını, $\tau$, $H_i$ ile $H_j$'nin yerlerini değiştiriyorsa $l_i$'yi $l_j$'ye ve $l_i'$'yü $l_j'$'ye gönderecek biçimde adlandıralım. $\tau^2 = 1$ olduğundan bu olanaklıdır. $l$ ile kesişmeyen bir $m$ doğrusu, $m$'nin $l_i'$ ile kesiştiği $i$'lerin kümesini verir. 3. madde gereğince $16$ kümenin hepsinin eleman sayısı çift sayıdır ya da hepsininki tek sayıdır. $\tau$ dönüşümü, doğrularının yerlerini değiştirdiği $n$ düzlemde seçimi değiştirir, bunun dışında düzlemleri yalnızca permüte eder. $16$ kümeyi birbirine gönderir, dolayısıyla $n$ çift sayıdır.

Bir $m$ doğrusu ancak ve ancak kümesi değişmiyorsa gerçektir. $n > 0$ ise bu hiçbir zaman olmaz. $n = 0$ olsun. O zaman gerçek bir doğrunun kümesi, yer değiştiren iki düzlemin ikisini de içerir ya da hiçbirini içermez ve $5 - 2t \ge 1$ gerçek düzlem üzerinde serbesttir. Bunlar $2^t \cdot 2^{5 - 2t} = 2^{5 - t}$ kümedir. En az bir düzlem serbest olduğundan bunların yarısının paritesi doğrudur. Demek ki gerçek doğruların sayısı şudur:
$$ 1 + 2(5 - 2t) + 2^{4 - t} \quad \text{şu durumda: } n = 0 , \qquad 1 + 2(5 - 2t - n) \quad \text{şu durumda: } n > 0 . $$
$n = 0$ ve $t = 0, 1, 2$ için bu, $27$, $15$, $7$'dir. $n = 2$ ve $t = 0, 1$ için $7$ ve $3$'tür. $n = 4$ ve $t = 0$ için $3$'tür. $2t + n \le 5$ ve $n$ çift sayı olduğundan başka değer olanaklı değildir.
:::

::: solution exr:cubs-monodromy
*Madde 1.* @thm:cubs-six-points teoreminin ispatı, iki aykırı doğrunun, bunların transversallerinden birinin ve öteki dördünün bir sırasının her seçimi için bir $S \to \mathbb{P}^2$ dönüşümü ve bir $(a_1, \dots, a_6)$ sıralı altılısı verir. Seçim altılıdan yeniden bulunabilir: iki aykırı doğru $b_2$ ve $b_1$, transversal $c_{12}$, öteki dördü ise $a_3, \dots, a_6$'dır. Demek ki $27 \cdot 16 \cdot 5 \cdot 24 = 51\,840$ seçim farklı sıralı altılılar verir. @thm:cubs-group gereğince yalnızca $51\,840$ sıralı altılı vardır, dolayısıyla her biri ortaya çıkar.

*Madde 2.* Altı noktadan geçen kübikler, on katsayı için altı doğrusal denklemin çözümleridir. $V$ içindeki noktalar için bu denklemlerin rankı @lem:cubs-dimension gereğince $6$'dır. $V'$, $V$'nin, boyutu $6$ olan verilen bir minörün ve her noktanın verilen bir koordinatının $0$ olmadığı açık alt kümesi olsun. Bu altı koordinatı $1$ yapalım. Burada Cramer kuralı çözümlerin bir tabanını verir. Minörle çarptıktan sonra bunun katsayıları, noktaların koordinatlarının polinomlarıdır. $\mathrm{GL}_4(k)$ içindeki matrisler bu tabanı uzayın bütün tabanlarına dönüştürür. Demek ki $V' \times \mathrm{GL}_4(k)$ içindeki ikililer, $V'$'nün noktalarından gelen bütün yüzeyleri, bütün koordinatlarda, sıralı altılılarıyla birlikte verir. 1. madde gereğince $V' \times \mathrm{GL}_4(k)$ kümelerinin görüntüleri $M$'yi örter. Her $V'$, $(\mathbb{P}^2)^6$'nın açık bir alt kümesidir, dolayısıyla indirgenemezdir ve $\mathbb{A}^{16}$'nın açık alt kümesi $\mathrm{GL}_4(k)$ ile çarpımı da indirgenemezdir. $V$ indirgenemez olduğundan boş olmayan herhangi iki $V'$ kümesinin bir ortak noktası vardır.

*Madde 3.* $U$, pürüzsüz karmaşık kübik yüzeylerin kümesi olsun. Önce $27$ doğrunun yüzeyle birlikte sürekli hareket ettiğini gösterelim.

Pürüzsüz $S_n$ yüzeyleri pürüzsüz bir $S$ yüzeyine yakınsasın. $\mathbb{P}^3$'ün doğruları, kompakt olan $\mathrm{Gr}(2, 4)$ projektif varyetesini oluşturur. Demek ki bir alt dizi üzerinde $S_n$'nin $27$ doğrusu yakınsar ve limitler $S$'nin doğrularıdır. Limitlerin birbirinden farklı olduğunu öne sürüyoruz. $S_n$'nin iki $l_n \ne l_n'$ doğrusunun limitinin aynı $l$ olduğunu varsayalım. $l_n$ ile $l_n'$'nün her zaman kesiştiği ya da her zaman aykırı olduğu bir alt diziye geçelim.

- *Kesişirler.* O zaman düzlemlerinin bir limiti $S$'yi, $l$'yi iki kez içeren bir kübikte keser; bu, @prop:cubs-plane-sections ile çelişir.
- *Aykırıdırlar.* @prop:cubs-transversals gereğince $S_n$'nin ikisini de kesen bir $m_n$ doğrusu vardır. Bir alt dizi üzerinde bunun bir $m$ limiti vardır ve birinci durum gereğince $m \ne l$'dir. $m_n$ ile $l_n$'nin düzlemi ve $m_n$ ile $l_n'$'nün düzlemi farklıdır ve ikisi de $m$ ile $l$'nin düzlemine yakınsar. Demek ki $S$'nin $m$ doğrusu için $\Delta$ formu $0$'dır ya da katlı bir sıfırı vardır; bu, @thm:cubs-five-planes ile çelişir.

Demek ki limitler $S$'nin $27$ doğrusunun hepsidir. Öyleyse doğrular yüzeyle birlikte sürekli hareket eder ve verilen bir yüzeyin yakınında çelişkisiz olarak adlandırılabilirler.

Demek ki $M \to U$, lifleri $51\,840$ sıralı altılının kümeleri olan bir örtüdür. $b_j$ ve $c_{ij}$ doğruları, @thm:cubs-six-points teoremindeki koniklerin ve doğruların iki noktasının görüntüleriyle gerilir. Demek ki noktalara ve tabana sürekli bağlıdırlar; $a_i$, $b_j$ ile $c_{ij}$'nin düzlemindeki üçüncü doğru olduğundan $a_i$ doğruları da öyledir. Bu nedenle 2. maddedeki $V' \times \mathrm{GL}_4(\mathbb{C}) \to M$ dönüşümleri süreklidir. Alıştırmadaki olgu gereğince $V' \times \mathrm{GL}_4(\mathbb{C})$ kümeleri bağlantılıdır, görüntüleri de öyledir. Görüntülerin herhangi ikisinin bir ortak noktası vardır, dolayısıyla $M$ bağlantılıdır. Bir projektif uzayın açık bir kümesinin bağlantılı bir örtüsü yol bağlantılıdır.

$\sigma$, $S$'nin doğrularının bir simetrisi olsun. $M$ içindeki bir yol $(S; a_1, \dots, a_6)$'yı $(S; \sigma(a_1), \dots, \sigma(a_6))$'ya birleştirir. $U$ içindeki görüntüsü kapalı bir yoldur. Kesişen doğrular yol boyunca kesişen doğrular olarak kalır, dolayısıyla yol bir simetri verir. Bu simetri ile $\sigma$, $a_1, \dots, a_6$ üzerinde çakışır. @thm:cubs-group teoreminin 2. maddesi gereğince eşittirler.
:::

::: solution exr:cubs-random
$F$'nin pürüzsüz olmadığını varsayalım. O zaman cebirsel kapanış üzerinde, dört türevin $0$ olduğu bir $p$ noktası vardır. Türevlerle bütün çarpımlar $p$'de $0$'dır. Ama bir $x_i^5$ kuvveti $p$'de $0$ değildir, dolayısıyla çarpımlar $5$ dereceli formları germez. Bu uzayın boyutu $\binom{8}{3} = 56$'dır. Dört türev ve $3$ dereceli $20$ tek terimli $80$ çarpım verir ve $\mathbb{F}_7$ üzerinde $80$ satırlı ve $56$ sütunlu bir matrisin rankını hesaplarız. Rank cebirsel kapanış üzerinde aynıdır. Macaulay'nin bir teoremi gereğince karşıtı da doğrudur, ama burada ona gereksinimimiz yoktur.

Program $20$ katsayıyı rastgele alır. Sabit bir tohumla yapılan bir çalıştırmada, $1000$ form testi geçmeden önce $221$ form testi geçemedi. Bu $1000$ yüzeyin doğru sayıları şöyleydi.

| Doğru | $0$ | $1$ | $2$ | $3$ | $5$ | $7$ | $9$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Yüzey | $447$ | $318$ | $109$ | $87$ | $35$ | $1$ | $3$ |

Ortalama değer $1006/1000 \approx 1$'dir. Beklenen de budur. $c \mapsto c^7$ dönüşümü $27$ doğrunun bir simetrisini verir ve sabit bıraktığı doğrular $\mathbb{F}_7$ üzerindeki doğrulardır. Bütün simetriler eşit sıklıkta ortaya çıkarsa sabit kalan doğruların ortalama sayısı $1$'dir, çünkü grup bütün doğruları birbirine bağlar (Burnside lemması). $15$ ve $27$ sayıları da ortaya çıkar, ama $51\,840$ simetrinin yalnızca birkaçı için: birim dönüşüm $27$ doğruyu, $s$ gibi $36$ simetri ise $15$ doğruyu sabit bırakır.
:::

::: solution exr:cubs-lean
```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Algebra.Field.Basic

example {K : Type*} [Field K] (ζ η y w : K) (h : ζ ^ 3 = 1) (h' : η ^ 3 = 1) :
    (-(ζ * y)) ^ 3 + y ^ 3 + (-(η * w)) ^ 3 + w ^ 3 = 0 := by
  linear_combination (-y ^ 3) * h + (-w ^ 3) * h'
```

Sol taraf $-y^3(\zeta^3 - 1) - w^3(\eta^3 - 1)$'dir ve son satırın söylediği de budur. İspat karakteristik üzerine hiçbir varsayım gerektirmez.
:::

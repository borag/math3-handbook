---
title: "Çözümler"
source: content/A7-commutative-algebra/12-flatness/solutions.md
source_hash: "e8510730"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flt-opening
1. $n \ge 2$ için değildir: $n$ ile çarpma $\mathbb{Z}$ üzerinde birebirdir, tensörledikten sonra ise $\mathbb{Z}/n \neq 0$ üzerinde $0$'dır. $n = 1$ için hedef sıfır halkasıdır; bu, sıfır modülüdür ve düzdür.
2. $x^2y^5 = (xy)^2y^3 = t^2y^3$ ve $3x^4y = 3t\,x^3$'tür, dolayısıyla eleman $t^2 \cdot y^3 + 3t \cdot x^3$'tür.
3. $k[x, u]/(x, xu - 1) = 0$'dır, çünkü $1 = xu - (xu - 1)$ idealin içindedir. Lif boştur.
:::

::: answer chk:flt-ideal-criterion
1. $I \cong A/(x) = k$'dir, dolayısıyla $I \otimes_A M \cong k \otimes_A k \cong k$, $0$ değildir. Ama $\mu_I(x \otimes m) = xm = 0$'dır. Demek ki $\mu_I$, sıfırdan farklı bir modül üzerinde sıfır dönüşümdür ve $M$ düz değildir.
2. $I = 0$ için $I \otimes_A M$ modülü $0$'dır. $I = A$ için $\mu_I$ dönüşümü $A \otimes_A M \cong M$ izomorfizmasıdır.
3. Hayır. $\mathfrak{m} = (2, x)$ olsun. $\mathfrak{m}/\mathfrak{m}^2$ uzayının $\mathbb{F}_2$ üzerinde bir tabanı $2, x$'tir. $f_2$ ve $f_x$, $f \in \mathfrak{m}$'nin sınıfının iki koordinatı olsun. $\mathbb{F}_2$'ye giden $(f, g) \mapsto f_2 g_x$ çift doğrusal dönüşümü, $\mathfrak{m} \otimes \mathfrak{m}$ üzerinde $2 \otimes x - x \otimes 2$'yi $1$'e gönderen bir dönüşüm verir. Demek ki bu eleman $0$ değildir ve $\mu_{\mathfrak{m}}$ onu $2x - x \cdot 2 = 0$'a gönderir.
:::

::: answer chk:flt-equational
1. Burada $a = (4, -6)$'dır ve $x$ sütununun elemanları $3, 2$'dir. $q = 1$, $B$ olarak elemanları $3, 2$ olan sütunu ve $y = 1$ alın. O zaman $x = By$ ve $aB = 12 - 12 = 0$ olur.
2. Aşikâr bir biçim, $k[x]$ içinde $x b_j = 0$ olmak üzere $\bar 1 = \sum_j b_j y_j$ olurdu. O zaman bütün $b_j$'ler $0$'dır, dolayısıyla $\bar 1 = 0$ olur; bu yanlıştır.
3. Hayır. $y_j \in (x, y)$ ve $y b_{1j} - x b_{2j} = 0$ olmak üzere $x = \sum_j b_{1j}y_j$ ve $y = \sum_j b_{2j}y_j$ olduğunu varsayın. $x$, $yb_{1j}$'yi böldüğünden $c_j \in k[x, y]$ olmak üzere $b_{1j} = x c_j$ ve $b_{2j} = y c_j$ olur. Demek ki $x = x\sum_j c_jy_j$'dir ve $1 = \sum_j c_j y_j$, $(x, y)$ içindedir. Bu yanlıştır.
:::

::: answer chk:flt-local
1. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$'tür, dolayısıyla $\mathbb{Z}/2$, rankı $1$ olan serbest modülün bir direkt toplam terimidir. Projektiftir ve düzdür. Serbest değildir, çünkü sıfırdan farklı sonlu bir serbest modülün en az $6$ elemanı vardır.
2. Sunum matrisinin, elemanları $1, 2$ olan tek bir sütunu vardır. Demek ki $2 \times 2$ minör olmadığından $\operatorname{Fitt}_0 = 0$ ve $\operatorname{Fitt}_1 = (1, 2) = \mathbb{Z}$ olur. @prop:flt-projective gereğince modül, rankı $1$ olan yerel serbest bir modüldür, dolayısıyla düzdür. Hatta, tabanı $(0, 1)$'in sınıfı olmak üzere, serbesttir.
3. Hayır. $A = k[x, y]$ olmak üzere $\mathfrak{m}_{\mathfrak{m}}$, $A_{\mathfrak{m}}$ üzerinde serbest olsun. $\mathfrak{m}/\mathfrak{m}^2$'nin boyutu $2$ olduğundan iki üretece ihtiyaç duyar, dolayısıyla rankı $2$'dir. $(0)$'da daha ileri yerelleştirmek, kendi üzerindeki boyutu $1$ olan $k(x, y)$ cismini verir; bu bir çelişkidir.
:::

::: answer chk:flt-faithful
1. Hayır. $\mathbb{Z}_{(2)}$'nin asalları $(0)$ ve $(2)$'dir. $2$'den farklı her $p$ asalı için $(p)$ görüntüde değildir ve $p\mathbb{Z}_{(2)} = \mathbb{Z}_{(2)}$'dir.
2. $\operatorname{Spec} A_f$'nin görüntüsü $D(f)$'dir. Bu, ancak ve ancak $f$ hiçbir asal idealin içinde değilse, yani $f$ tersinir ise $\operatorname{Spec} A$'nın tamamıdır.
3. $I = (2)$ için $I\mathbb{Q} = \mathbb{Q}$'dur ve bunun daraltılmışı $\mathbb{Z} \ne (2)$'dir.
:::

::: answer chk:flt-going-down
1. Tabanın boyutu $1$, $\mathbb{Z}_{(p)}[x]_{(p, x)}$'in boyutu $2$'dir. Lif halkası, boyutu $1$ olan $\mathbb{F}_p[x]_{(x)}$'tir ve $2 = 1 + 1$'dir.
2. $B/\mathfrak{m}B$, boyutu $0$ olan $B/\mathfrak{n}$ cismidir. Demek ki $\dim B = \dim A$ olur.
3. Hayır. $\mathbb{Z}/2$'nin $(0)$ asalı $(2)$'nin üstünde bulunur ve $(0) \subset (2)$'dir, ama $\mathbb{Z}/2$'nin hiçbir asalı $(0)$'ın üstünde bulunmaz.
:::

::: answer chk:flt-completion
1. $n \ge 1$ için $(2)^n = (2)$'dir, dolayısıyla $\hat{A} = A/(2) = \mathbb{F}_2$ olur. Bu, $\mathbb{Z}/6$'nın bir direkt toplam terimidir, dolayısıyla düzdür. $(3)$ maksimal ideali $I$'yı içermez ve $3\mathbb{F}_2 = \mathbb{F}_2$'dir. Demek ki, 2. maddenin söylediği gibi, $\hat{A}$ sadık düz değildir.
2. Hayır. $x - 1$, $k[[x, y]]$'nin tersinir bir elemanıdır, dolayısıyla $(x - 1, y)$ maksimal ideali birim ideali üretir. @prop:flt-completion önermesinin 2. maddesi açısından, $(x, y)$ her maksimal idealin içinde değildir.
3. Düzlük $\mathbb{Z}_p \otimes -$'den söz eder. $\mathbb{Z} \to \mathbb{Q}$ içermesi birebir $\mathbb{Z}_p \to \mathbb{Z}_p \otimes \mathbb{Q}$ dönüşümünü verir. Tamlama ise birebir olmayan $\mathbb{Z}_p \to \hat{\mathbb{Q}} = 0$'ı verir. $\mathbb{Q}$ sonlu üreteçli olmadığından iki funktor $\mathbb{Q}$ üzerinde farklıdır.
:::

::: answer chk:flt-families
1. Evet. $x^2 - ty$ polinomunun $t$'ye göre derecesi $1$'dir ve $x^2$ ile $-y$ katsayılarının ortak çarpanı yoktur. Demek ki indirgenemezdir ve halka bir tamlık bölgesidir. $k[t]$'nin sıfırdan farklı bir elemanı $x^2 - ty$'nin bir katı değildir, dolayısıyla $k[t]$ gömülür. O hâlde halka burulmasızdır ve @prop:flt-pid gereğince düzdür. $t = 0$ üzerindeki lif, indirgenmiş olmayan $k[x, y]/(x^2)$'dir. $t = c \neq 0$ için lif $k[x, y]/(x^2 - cy) \cong k[x]$'tir.
2. Halka $n \neq 0$ için $\mathbb{Z}[\frac1n]$, $n = 0$ için sıfır halkasıdır. İkisi de düzdür, dolayısıyla yanıt bütün $n$'lerdir. Yalnızca $n = \pm 1$ için sadık düzdür. $n$'nin her asal böleni tersinir olur ve sıfır halkası $\mathbb{Z}$ üzerinde sadık düz değildir.
3. Modül $\mathbb{Z}^{3 - 2} = \mathbb{Z}$'dir. Rankı $1$ olan serbest bir modüldür, dolayısıyla düzdür.
:::

## Alıştırmalar

::: solution exr:flt-rationals
$I = (n)$ olsun. $n = 0$ için gösterilecek bir şey yoktur. $n \neq 0$ için $I \otimes \mathbb{Q}$'nun her elemanı $n \otimes q$'dur, çünkü $na \otimes q' = n \otimes aq'$'dür. $\mu_I(n \otimes q) = nq = 0$ ise $q = 0$ olur. Demek ki $\mu_I$ her ideal için birebirdir ve $\mathbb{Q}$ düzdür.

$\mathbb{Z}/2$ için $I = (2) \cong \mathbb{Z}$ alın. O zaman $I \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$'nin sıfırdan farklı $2 \otimes \bar 1$ elemanı vardır ve $\mu_I(2 \otimes \bar 1) = \bar 2 = 0$'dır. Birebir $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$ dönüşümü, $\mathbb{Z}/2 \to \mathbb{Z}/2$ sıfır dönüşümü olur.
:::

::: solution exr:flt-summand
$M = M_1 \oplus M_2$ düz ve $N' \to N$ birebir olsun. Tensör çarpımı direkt toplamlarla uyumludur, dolayısıyla $N' \otimes_A M \to N \otimes_A M$, $N' \otimes_A M_i \to N \otimes_A M_i$ dönüşümlerinin ikisinin direkt toplamıdır. Dönüşümlerin bir direkt toplamı yalnızca her iki dönüşüm de birebir ise birebirdir. Demek ki $M_1$ düzdür.

Düz bir modülün bir alt modülü düz olmayabilir. @ex:flt-maximal-ideal örneğinde $k[x, y]$'nin $(x, y)$ ideali, serbest $k[x, y]$ modülünün bir alt modülüdür ve düz değildir.
:::

::: solution exr:flt-not-faithful
$\mathbb{Q}$, $\mathbb{Z}$'nin bir yerelleştirmesidir, dolayısıyla düzdür. $\mathbb{Z}/2 \neq 0$ ve $\mathbb{Z}/2 \otimes \mathbb{Q} = 0$ olduğundan sadık düz değildir. $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$ dizisi ikinci $\mathbb{Z}$'de tam değildir. Tensörledikten sonra, tam olan $\mathbb{Q} \xrightarrow{2} \mathbb{Q} \to 0$'dır.

$\mathbb{Z} \to S^{-1}\mathbb{Z}$ homomorfizması düzdür, dolayısıyla @thm:flt-faithful gereğince ancak ve ancak hiçbir $p$ asal sayısı için $pS^{-1}\mathbb{Z} = S^{-1}\mathbb{Z}$ değilse sadık düzdür. Bu eşitlik ancak ve ancak $p$, $S$'nin bir elemanını bölüyorsa geçerlidir. Demek ki koşul $S \subseteq \{1, -1\}$'dir ve o zaman $S^{-1}\mathbb{Z} = \mathbb{Z}$ olur.
:::

::: solution exr:flt-dedekind
1. $A$ bir tamlık bölgesi, $M$ düz ve $A$ içinde $a \ne 0$ olsun. $a : A \to A$ çarpması birebirdir, dolayısıyla tensörledikten sonra $a : M \to M$ birebirdir. O hâlde $am = 0$, $m = 0$ olmasını gerektirir.
2. $a/s \neq 0$ olmak üzere $M_{\mathfrak{m}}$ içinde $(a/s)(x/u) = 0$ olsun. $M$ içinde $vax = 0$ olan bir $v \notin \mathfrak{m}$ vardır. $va \neq 0$ ve $M$ burulmasız olduğundan $x = 0$ olur. Demek ki $M_{\mathfrak{m}}$ burulmasızdır. $A_{\mathfrak{m}}$ halkası bir cisim ya da bir ayrık değerleme halkasıdır (@prop:dede-local), iki durumda da bir esas ideal bölgesidir. A6, @thm:injf-flat-torsion-free gereğince $M_{\mathfrak{m}}$, $A_{\mathfrak{m}}$ üzerinde düzdür.
3. @prop:flt-local gereğince her maksimal idealde düz olan bir modül düzdür. Bu ve 1. madde önermeyi ispatlar. $\mathbb{Z}[\sqrt{-5}]/(3)$ modülü $0$ değildir ve $3$ onu sıfırlar. Burulması vardır, dolayısıyla düz değildir.
:::

::: solution exr:flt-xy-family
1. $t = xy$ olmak üzere $B \cong k[x, y]$'dir. Bu bir tamlık bölgesidir ve $(xy)^n$ kuvvetleri farklı tek terimliler olduğundan $k[t] \to k[x, y]$ birebirdir. Demek ki $B$'nin $k[t]$ esas ideal bölgesi üzerinde burulması yoktur ve $B$ düzdür.

   Taban için, $i \geq 0$ olmak üzere $t^a x^i = x^{a + i}y^a$'ya ve $j \ge 1$ olmak üzere $t^a y^j = x^a y^{a + j}$'ye bakın. Birinciler $x$'in üssü en az $y$'nin üssü kadar olan tek terimliler, ikinciler ötekilerdir ve her tek terimli bir kez ortaya çıkar. Demek ki $\sum_i f_i(t)x^i + \sum_j g_j(t)y^j = 0$ doğrusal bağıntısı, farklı tek terimliler arasında bir bağıntıdır. O hâlde bütün $f_i$ ve $g_j$'lerin bütün katsayıları $0$'dır.
2. Evet, çünkü $B$ serbest bir modüldür ve $0$ değildir. Geometrik olarak, her $xy = c$ eğrisi boştan farklıdır.
3. $i \geq j$ ise $x^i \cdot y^j = t^j x^{i - j}$, $i < j$ ise $t^i y^{j - i}$'dir. $t = 0$ üzerindeki lifte, $i, j \ge 1$ iken çarpım, $k[x, y]/(xy)$ içinde olması gerektiği gibi, $0$'dır.
:::

::: solution exr:flt-axes
1. $B$ içinde, katsayısı $x \in A$ ve elemanı $y \in B$ olan $x \cdot y = 0$ bağıntısı geçerlidir. Aşikâr olsaydı $b_j \in A$ ve $x b_j = 0$ olmak üzere $y = \sum_j b_j y_j$ olurdu. $A$ bir tamlık bölgesi olduğundan $b_j = 0$, dolayısıyla $y = 0$ olurdu. Ama $B$ içinde $y \neq 0$'dır. @thm:flt-equational gereğince $B$ düz değildir.
2. $I \cong A$ olduğundan $I \otimes_A B$'nin her elemanı, biricik bir $b$ için $x \otimes b$'dir. Bu eleman $xb$'ye gider. $c \in k$ olmak üzere $b = c + xf(x) + yg(y)$ yazın. O zaman $xb = cx + x^2f(x)$'tir ve bu yalnızca $c = 0$ ve $f = 0$ için $0$'dır. Demek ki çekirdek $x \otimes yg(y)$ elemanlarından oluşur ve $yB$'ye izomorftur.
3. $\mathfrak{p} \neq (x)$ için $x$, $A_{\mathfrak{p}}$'nin tersinir bir elemanıdır. O zaman $xy = 0$, $B_{\mathfrak{p}}$ içinde $y = 0$ verir, dolayısıyla $B_{\mathfrak{p}} = A_{\mathfrak{p}}$ düzdür. $\mathfrak{p} = (x)$ için $s \in k[x]$, $s(0) \neq 0$ olsun. O zaman $sy = s(0)y \neq 0$'dır, dolayısıyla $B_{\mathfrak{p}}$ içinde $y \ne 0$, oysa $xy = 0$'dır. Demek ki $B_{\mathfrak{p}}$'nin $A_{\mathfrak{p}}$ tamlık bölgesi üzerinde burulması vardır ve düz değildir. Yanıt, $(x)$ dışındaki bütün asallardır.
:::

::: solution exr:flt-local
1. $n \otimes m \mapsto n \otimes m/1$ dönüşümünün tersi $n \otimes (m/s) \mapsto \frac1s n \otimes m$'dir. Ters dönüşüm iyi tanımlıdır. $m/s = m'/s'$ ise $us'm = usm'$ olan bir $u \notin \mathfrak{p}$ vardır ve şu elde edilir:
$$ \tfrac{1}{s}n \otimes m = \tfrac{1}{uss'}n \otimes us'm = \tfrac{1}{uss'}n \otimes usm' = \tfrac{1}{s'}n \otimes m' . $$
   İki dönüşüm de $N$'nin dönüşümleriyle uyumludur. $M$, $A$ üzerinde düz ve $N' \to N$, $A_{\mathfrak{p}}$-modüllerinin birebir bir dönüşümü olsun. O zaman $N' \otimes_A M \to N \otimes_A M$ birebirdir ve bu, $N' \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \to N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$'dir. Demek ki $M_{\mathfrak{p}}$, $A_{\mathfrak{p}}$ üzerinde düzdür.
2. $N \otimes_A M$'nin $\mathfrak{m}$'deki yerelleştirmesi $A_{\mathfrak{m}} \otimes_A N \otimes_A M \cong N_{\mathfrak{m}} \otimes_A M$'dir. 1. madde gereğince bu, $N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$'dir. Şimdi bütün $M_{\mathfrak{m}}$'ler düz ve $N' \to N$, $A$-modüllerinin birebir bir dönüşümü olsun. O zaman $N'_{\mathfrak{m}} \to N_{\mathfrak{m}}$ birebirdir ve $M_{\mathfrak{m}}$ ile tensörledikten sonraki dönüşüm de öyledir. Bu, $N' \otimes_A M \to N \otimes_A M$'nin $\mathfrak{m}$'deki yerelleştirmesidir. @prop:lclz-exact-local gereğince $N' \otimes_A M \to N \otimes_A M$ dönüşümü birebirdir. Demek ki $M$ düzdür.

Önermenin 3. maddesi 2. maddesinin özel bir durumudur, dolayısıyla üç madde de denktir.
:::

::: solution exr:flt-local-faithful
$\mathfrak{m}$ ve $\mathfrak{n}$, $A$ ve $B$'nin maksimal idealleri olsun.

1. $\varphi$ sadık düz ise @thm:flt-faithful gereğince $\mathfrak{m}B \neq B$'dir. $B$ yerel halkasının bir has ideali $\mathfrak{n}$'nin içindedir. Demek ki $\varphi(\mathfrak{m}) \subseteq \mathfrak{m}B \subseteq \mathfrak{n}$'dir ve $\varphi$ yereldir. $\mathbb{Z}_{(p)} \to \mathbb{Q}$, yerel halkalar arasında düz bir homomorfizmadır. Yerel değildir, çünkü $p$, $\mathbb{Z}_{(p)}$'nin maksimal idealinin içindedir ve görüntüsü tersinirdir. Demek ki sadık düz değildir.
2. @cor:flt-local-faithful gereğince $\varphi$ sadık düzdür, dolayısıyla @eq:flt-contract geçerlidir. $I = 0$ ile bu, $\varphi$'nin birebir olduğunu söyler. Demek ki $A$, $B$'nin bir alt halkasına izomorftur ve $B$ bir tamlık bölgesi ise $A$ da bir tamlık bölgesidir. $B$ bir Noether halkası ve $I_1 \subseteq I_2 \subseteq \cdots$, $A$'nın bir idealler zinciri olsun. $I_1B \subseteq I_2B \subseteq \cdots$ zinciri sabitleşir. $I_n = \varphi^{-1}(I_nB)$ olduğundan birinci zincir de sabitleşir.
:::

::: solution exr:flt-not-projective
1. Her $a \in A$ için $a^2 = a$'dır, çünkü bu $\mathbb{F}_2$ içinde geçerlidir. $a, b \in A$ için $e = a + b + ab$ koyun. O zaman $ae = a + ab + ab = a$ ve $be = b$'dir, dolayısıyla $(a, b) = (e)$ olur. Tümevarımla her sonlu üreteçli ideal, $e^2 = e$ olmak üzere $J = (e)$'dir. O zaman $A = eA \oplus (1 - e)A$'dır, dolayısıyla $J$, $A$'nın bir direkt toplam terimidir. O hâlde her $M$ modülü için $J \otimes_A M \to A \otimes_A M$ birebirdir. @thm:flt-ideal-criterion gereğince her $A$-modülü düzdür.
2. $A/I$'nın projektif olduğunu varsayın. O zaman $A \to A/I$ parçalanır ve $I$, $A$'nın bir direkt toplam terimidir. $A \to I$ izdüşümü örtendir, dolayısıyla $I$, $1$'in $e$ görüntüsüyle üretilir. $e$ dizisinin yalnızca sonlu sayıda terimi $1$'dir. $e$'nin her katı, $e$'nin $0$ olduğu her yerde $0$'dır. Demek ki, yalnız bir terimi, $e$'nin $0$ olduğu bir yerde, $1$ olan dizi $I$ içindedir ve $(e)$ içinde değildir. Bu bir çelişkidir.
:::

::: solution exr:flt-cusp
1. $x$, $T^2 - x^2$'nin bir kökü olduğundan genişleme tamdır ve iki halka da tamlık bölgesidir. @cor:intx-dimension gereğince $\dim A = \dim k[x] = 1$'dir. $\mathfrak{p}_0 \subseteq \mathfrak{p}_1$, $A$'nın asalları ve $\mathfrak{q}_1$, $B$'nin $\mathfrak{p}_1$'in üstünde bulunan bir asalı olsun. $\mathfrak{p}_0 = \mathfrak{p}_1$ ise $\mathfrak{q}_0 = \mathfrak{q}_1$ alın. Değilse $\mathfrak{p}_0 = (0)$'dır ve $\mathfrak{q}_0 = (0)$ onun üstünde bulunur.
2. $\mathfrak{p}$, $A$'nın sabit terimi $0$ olan elemanlarından oluşur, dolayısıyla $\mathfrak{p} = (x^2, x^3)A$ ve $\mathfrak{p}B = x^2B$'dir. $k[x]/(x^2)$ lif halkasının tabanı $1, x$'tir. $B$'nin $A$ üzerinde düz olduğunu varsayın. O zaman @prop:flt-local gereğince $B_{\mathfrak{p}}$, $A_{\mathfrak{p}}$ üzerinde düzdür. $B = A + Ax$ olduğundan sonlu üreteçlidir. Demek ki @thm:flt-local-free gereğince serbesttir. Rankı, $B_{\mathfrak{p}}/\mathfrak{p}B_{\mathfrak{p}} = B/\mathfrak{p}B$'nin boyutudur ve bu $2$'dir. $(0)$'da daha ileri yerelleştirin. $A$'nın kesirler cismi $x = x^3/x^2$'yi içerir, dolayısıyla $k(x)$'tir. O zaman $B$, rankı $1$ olan $k(x)$ olur. Bu bir çelişkidir.
:::

::: solution exr:flt-ideal-criterion
1. $n = 0$ için gösterilecek bir şey yoktur. $n \ge 1$ için $K_1 = K \cap A^{n - 1}$, $K$'nin son koordinatı $0$ olan elemanları ve $I$, $K$'nin son koordinatlarının ideali olsun. $0 \to K_1 \to K \to I \to 0$ dizisi tamdır, dolayısıyla $K_1 \otimes_A M \to K \otimes_A M \to I \otimes_A M \to 0$ tamdır. $z \in K \otimes_A M$, $M^n$ içinde $0$'a gitsin. $I \otimes_A M$ içindeki görüntüsü, $M$ içinde, yani son koordinatta $0$'a gider. $\mu_I$ birebir olduğundan bu görüntü $0$'dır. Demek ki $z$, bir $z_1 \in K_1 \otimes_A M$'den gelir. $z_1$'in $M^{n - 1} \subseteq M^n$ içindeki görüntüsü $z$'nin görüntüsüdür ve bu $0$'dır. Tümevarımla $z_1 = 0$, dolayısıyla $z = 0$ olur.
2. $K \subseteq L \subseteq A^n$ olsun. O zaman $N' \otimes_A M$, $L \otimes_A M$'nin $K \otimes_A M$'nin görüntüsüne göre bölüm modülüdür; $N \otimes_A M$ ise $M^n$'nin $K \otimes_A M$'nin görüntüsüne göre bölüm modülüdür. $z \in N' \otimes_A M$, $N \otimes_A M$ içinde $0$'a gitsin; onu $w \in L \otimes_A M$'ye kaldırın. $w$'nin $M^n$ içindeki görüntüsü bir $v \in K \otimes_A M$'nin görüntüsüdür. $v'$, $v$'nin $L \otimes_A M$ içindeki görüntüsü olsun. O zaman $w - v'$, $M^n$ içinde $0$'a gider. $L$ için 1. madde gereğince $w = v'$ olur. Demek ki $z = 0$'dır.
3. $N' \subseteq N$ herhangi modüller olsun ve $z = \sum_i n_i \otimes m_i \in N' \otimes_A M$, $N \otimes_A M$ içinde $0$'a gitsin. Tensör çarpımı, çiftler üzerindeki serbest değişmeli grubun çift doğrusallık bağıntılarına göre bölüm grubudur. Demek ki $N \otimes_A M$ içinde $\sum_i n_i \otimes m_i = 0$ olması sonlu sayıda bağıntı kullanır ve bunlarda $N$'nin sonlu sayıda elemanı bulunur. $N_0$, $N$'nin bunların ve $n_i$'lerin ürettiği alt modülü, $N_0' \subseteq N_0$ ise $n_i$'lerin ürettiği alt modül olsun. $N_0' \otimes_A M$'nin $z_0 = \sum_i n_i \otimes m_i$ elemanı $N_0 \otimes_A M$ içinde $0$'a gider. 2. madde gereğince $z_0 = 0$ olur. $N_0' \otimes_A M \to N' \otimes_A M$ dönüşümü $z_0$'ı $z$'ye gönderir, dolayısıyla $z = 0$ olur.
:::

::: solution exr:flt-equational
1. $m = 1$ için 3. madde 2. maddedir. $m \geq 2$ ve $Px = 0$ olsun. $p$, $P$'nin birinci satırı ve $P'$ öteki satırların matrisi olsun. $px = 0$ bağıntısı aşikârdır, dolayısıyla $pB_1 = 0$ olmak üzere $x = B_1 y_1$ olur. O zaman $(P'B_1)y_1 = P'x = 0$'dır ve $P'B_1$'in $m - 1$ satırı vardır. Tümevarımla, $P'B_1B_2 = 0$ olmak üzere $y_1 = B_2 y$ olur. $B = B_1B_2$ koyun. O zaman $x = By$, $pB = (pB_1)B_2 = 0$ ve $P'B = 0$, dolayısıyla $PB = 0$ olur.
2. $N$'nin üreteçleri $e_1, \dots, e_n$ olsun ve $P$ matrisinin satırları bunlar arasındaki bağıntıları üretsin. $f : N \to M$ doğrusal ve $x$, $f(e_i)$'lerin sütunu olsun. O zaman $Px = 0$'dır, dolayısıyla $PB = 0$ ve $y \in M^q$ olmak üzere $x = By$ olur. $B$'nin satırları $N$'nin bağıntılarını sağlar, dolayısıyla $e_i \mapsto (b_{i1}, \dots, b_{iq})$ bir $g : N \to A^q$ doğrusal dönüşümü tanımlar. $h : A^q \to M$, $j$'inci taban vektörünü $y_j$'ye göndersin. O zaman $hg(e_i) = \sum_j b_{ij}y_j = x_i = f(e_i)$'dir, dolayısıyla $f = hg$ olur.
3. $M$ içinde $\sum_i a_i x_i = 0$ olsun ve $N$, $A^n$'nin, $(a_1, \dots, a_n)$'nin ürettiği alt modüle göre bölüm modülü olsun. Bu sonlu sunumludur ve $e_i \mapsto x_i$ bir $N \to M$ doğrusal dönüşümü tanımlar. Onu $N \xrightarrow{g} A^q \xrightarrow{h} M$ olarak yazın. $g(e_i) = (b_{i1}, \dots, b_{iq})$ ve $y_j$, $j$'inci taban vektörünün $h$ altındaki görüntüsü olsun. O zaman $x_i = \sum_j b_{ij}y_j$'dir. $g$'yi $\sum_i a_i e_i = 0$'a uygulamak her $j$ için $\sum_i a_ib_{ij} = 0$ verir. Demek ki bağıntı aşikârdır ve @thm:flt-equational gereğince $M$ düzdür.
:::

::: solution exr:flt-going-down
1. $D = A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$ halkası $A/\mathfrak{p}'$ tamlık bölgesinin bir yerelleştirmesidir. Demek ki kesirler cismi $k(\mathfrak{p}')$ olan bir tamlık bölgesidir ve $D \to k(\mathfrak{p}')$ birebirdir. @prop:flt-base-change önermesinin 3. maddesi gereğince $B_{\mathfrak{q}}$, $A_{\mathfrak{p}}$ üzerinde düzdür. Demek ki $B_{\mathfrak{q}}/\mathfrak{p}'B_{\mathfrak{q}} \to B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}')$ birebirdir. $\mathfrak{p}'B_{\mathfrak{q}} \subseteq \mathfrak{q}B_{\mathfrak{q}} \neq B_{\mathfrak{q}}$ olduğundan sol taraf $0$ değildir. Demek ki sağ taraf, yani $A \to B_{\mathfrak{q}}$'nun $\mathfrak{p}'$ üzerindeki lif halkası, $0$ değildir. Bir asal ideali vardır ve bu, @thm:lclz-fibre gereğince $B_{\mathfrak{q}}$'nun $\mathfrak{p}'$'nün üstünde bulunan bir asalını verir. @thm:lclz-prime-correspondence gereğince bu asal, $\mathfrak{q}' \subseteq \mathfrak{q}$, $B$'nin bir asalı olmak üzere $\mathfrak{q}'B_{\mathfrak{q}}$'dur ve $\mathfrak{q}'$, $\mathfrak{p}'$'nün üstünde bulunur.
2. $\mathfrak{p}_1$, $A$'nın $\mathfrak{q}$'nun altındaki asalı olsun. $\mathfrak{p}B \subseteq \mathfrak{q}$ olduğundan $\mathfrak{p} \subseteq \mathfrak{p}_1$'dir. Aşağı inme gereğince $\mathfrak{p}$'nin üstünde bulunan bir $\mathfrak{q}' \subseteq \mathfrak{q}$ asalı vardır. Bu asal $\mathfrak{p}B$'yi içerir ve $\mathfrak{q}$ bu özelliği taşıyanların minimalidir, dolayısıyla $\mathfrak{q}' = \mathfrak{q}$ olur. O hâlde $\mathfrak{q}$, $\mathfrak{p}$'nin üstünde bulunur.

   $y \mapsto xu$ olan $k[x, y] \to k[x, u]$ ve $\mathfrak{p} = (y)$ için genişletilmiş ideal $(xu)$'dur. Minimal asalları $(x)$ ve $(u)$'dur. $(x)$ asalı $x$'i ve $xu$'yu içerir, dolayısıyla $(y)$'nin değil, $(x, y)$'nin üstünde bulunur.
:::

::: solution exr:flt-blow-up
1. $\mathfrak{q} = (x, u)$ olsun; bu, $\mathfrak{p} = (x, y)$'nin üstünde bulunur. $\varphi$ düz olsaydı $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$, yerel Noether halkalarının düz bir yerel homomorfizması olurdu. İki halkanın da boyutu $2$'dir. $B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} = B_{\mathfrak{q}}/xB_{\mathfrak{q}} \cong k[u]_{(u)}$ lif halkasının boyutu $1$'dir. Ama $2 \ne 2 + 1$'dir; bu, @prop:flt-dimension-formula ile çelişir.
2. $x \notin \mathfrak{q}$ olsun. O zaman $x \notin \mathfrak{p}$'dir. $x$ tersinir yapıldıktan sonra $k[x, y]_x \to k[x, u]_x$ homomorfizması, tersi $u \mapsto y/x$ olan bir izomorfizmadır. Demek ki $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ bir izomorfizmadır ve düzdür.

   $x \in \mathfrak{q}$ olsun. O zaman $\mathfrak{q}$, $xu$'yu da içerir, dolayısıyla $\mathfrak{p} \supseteq (x, y)$ olur. Bu ideal maksimaldir, dolayısıyla $\mathfrak{p} = (x, y)$ ve $\dim A_{\mathfrak{p}} = 2$ olur. Lif halkası $B_{\mathfrak{q}}/xB_{\mathfrak{q}}$'dur ve $x$, $B_{\mathfrak{q}}$ tamlık bölgesinin sıfır böleni değildir. @prop:hsam-hypersurface gereğince boyutu $\dim B_{\mathfrak{q}} - 1$'dir. Homomorfizma düz olsaydı @eq:flt-dimension, $\dim B_{\mathfrak{q}} = 2 + \dim B_{\mathfrak{q}} - 1$ verirdi; bu yanlıştır.
:::

::: solution exr:flt-serre
1. $s \ge 1$ olsun. Sabit terimi sıfırdan farklı olan bir polinom, $\mathbb{C}[x_1, \dots, x_n]$'nin $(x_1, \dots, x_n)$ idealinin $s$'inci kuvveti modülünde tersinirdir. Demek ki $A/\mathfrak{m}^s$, derecesi en az $s$ olan terimler modülünde polinomların halkasıdır; derecesi $s$'den küçük olan tek terimliler onun bir tabanıdır.

   $h \in H$ olsun. O zaman $g$, derecesi $s$'den küçük bir polinom ve $r$, terimlerinin derecesi en az $s$ olan bir seri olmak üzere $h = g + r$'dir. $r$'nin her terimini, onu bölen, derecesi $s$ olan bir tek terimliye verin. O zaman, derecesi $s$ olan $x^\alpha$ tek terimlileri üzerinden, $r = \sum_{\alpha} x^\alpha r_\alpha$ olur. Her $x^\alpha r_\alpha$ mutlak yakınsak bir serinin bir parçasıdır, dolayısıyla $r_\alpha$, $0$ yakınında yakınsar. Demek ki $r \in \mathfrak{n}^s$'dir. Tersine, $\mathfrak{n}^s$'nin her elemanında yalnızca derecesi en az $s$ olan terimler vardır. Demek ki $H/\mathfrak{n}^s$'nin tabanı aynıdır ve $A/\mathfrak{m}^s \to H/\mathfrak{n}^s$ bir izomorfizmadır. $s$ üzerinden ters limitler çakışır. Bunlar, polinom halkasının değişkenlerin idealindeki tamlamasıdır ve bu, @prop:acmp-power-series gereğince $C$'dir.
2. $N' \to N$, $A$-modüllerinin birebir bir dönüşümü ve $K$, $H \otimes_A N' \to H \otimes_A N$'nin çekirdeği olsun. $C$, $H$ üzerinde düz olduğundan $C \otimes_H K$ modülü $C \otimes_H (H \otimes_A N') \to C \otimes_H (H \otimes_A N)$'nin çekirdeğidir. @eq:flt-cancel gereğince bu, $C \otimes_A N' \to C \otimes_A N$ dönüşümüdür ve $C$, $A$ üzerinde düz olduğundan birebirdir. Demek ki $C \otimes_H K = 0$'dır. $C$, $H$ üzerinde sadık düz olduğundan $K = 0$ olur. Demek ki $H$, $A$ üzerinde düzdür.
3. $A$ ve $H$, tamlaması $C$ olan yerel Noether halkalarıdır. @prop:flt-completion gereğince $C$, $A$ üzerinde düz ve $H$ üzerinde sadık düzdür. 2. madde gereğince $H$, $A$ üzerinde düzdür. $\mathfrak{m}H = \mathfrak{n}$ olduğundan $A \to H$ homomorfizması yereldir. @cor:flt-local-faithful gereğince sadık düzdür.

   $I$, $A$'nın $f_1, \dots, f_m$ ile üretilen ideali olsun. O zaman @eq:flt-contract gereğince $f \in IH \cap A = I$'dır. Demek ki $g_i$ polinomları ve $g(0) \neq 0$ olan ortak bir $g$ paydası ile $f = \sum_i (g_i/g)f_i$ olur. O hâlde polinom halkasında $gf = \sum_i g_if_i$ olur.
:::

::: solution exr:flt-local-criterion
Bütün tensör çarpımları $A$ üzerindedir.

1. $0 \to X' \to Y' \to N \to 0$ tam olsun ve $P \subseteq Y' \times F$, $N$'deki görüntüleri aynı olan çiftlerin modülü olsun. $P \to F$ izdüşümü örtendir ve çekirdeği $X'$'dür; $P \to Y'$ örtendir ve çekirdeği $X$'tir. $F$ serbest olduğundan birinci izdüşüm parçalanır, dolayısıyla $P \cong X' \oplus F$ olur ve $X' \otimes M \to P \otimes M$ birebirdir.

   $z \in X' \otimes M$, $Y' \otimes M$ içinde $0$'a gitsin ve $z_P$ onun $P \otimes M$ içindeki görüntüsü olsun. $X \otimes M \to P \otimes M \to Y' \otimes M$ dizisi tamdır, dolayısıyla $z_P$, bir $w \in X \otimes M$'nin görüntüsüdür. $X' \to P \to F$ bileşkesi $0$'dır, dolayısıyla $z_P$, $F \otimes M$ içinde $0$'a gider. $X \to P \to F$ bileşkesi içermedir, dolayısıyla $w$, $F \otimes M$ içinde $0$'a gider. Varsayım gereğince $w = 0$'dır. Demek ki $z_P = 0$ ve $z = 0$ olur. O hâlde $N$ iyidir.

   $N = A/\mathfrak{m}$ için $0 \to \mathfrak{m} \to A \to A/\mathfrak{m} \to 0$ dizisini kullanın. Varsayım, $\mu_{\mathfrak{m}}$'nin birebir olmasıdır.
2. $F \to N$ örten dönüşümü ve $X$ çekirdeği olan serbest bir $F$ modülü seçin. $X_1$, $N_1$'in $F$ içindeki ters görüntüsü olsun. O zaman $X_1/X \cong N_1$ ve $F/X_1 \cong N/N_1$ olmak üzere $X \subseteq X_1 \subseteq F$'dir. Bunlar iyi olduğundan $X \otimes M \to X_1 \otimes M$ ve $X_1 \otimes M \to F \otimes M$ birebirdir. Demek ki bileşke birebirdir ve 1. madde gereğince $N$ iyidir. Sıfır modülü iyidir. Sonlu uzunluklu bir modülün, çarpanları $A/\mathfrak{m}$ olan bir bileşim serisi vardır, dolayısıyla uzunluk üzerinden tümevarımla iyidir.
3. $n \ge 1$ ve $I_n = I \cap \mathfrak{m}^n$ olsun. $I/I_n \to A/\mathfrak{m}^n$ dönüşümü birebirdir ve $A/(I + \mathfrak{m}^n)$ koçekirdeğinin uzunluğu sonludur. 2. madde gereğince $(I/I_n) \otimes M \to (A/\mathfrak{m}^n) \otimes M = M/\mathfrak{m}^nM$ birebirdir. $z$'nin $(I/I_n) \otimes M$ içindeki görüntüsü $\mu_I(z) = 0$'ın sınıfına gider. Demek ki $0$'dır ve sağdan tamlık gereğince $z$, $I_n \otimes M$'nin $I \otimes M$ içindeki görüntüsündedir.

   @thm:acmp-artin-rees gereğince, her $n \ge c$ için $I_n = \mathfrak{m}^{n - c}I_c \subseteq \mathfrak{m}^{n - c}I$ olan bir $c$ vardır. Demek ki her $n \geq c$ için $z \in \mathfrak{m}^{n - c}(I \otimes M) \subseteq \mathfrak{n}^{n - c}(I \otimes M)$ olur. Burada $B$, $I \otimes M$ üzerinde $M$ aracılığıyla etki eder. $I \otimes M$ $B$-modülü, $I$'nın ve $M$'nin üreteçlerinin çarpımlarıyla sonlu üreteçlidir. @thm:acmp-krull-intersection gereğince $\mathfrak{n}^j(I \otimes M)$'lerin kesişimi $0$'dır. Demek ki $z = 0$ olur ve $\mu_I$ her $I$ ideali için birebirdir. @thm:flt-ideal-criterion gereğince $M$, $A$ üzerinde düzdür.
:::

::: solution exr:flt-compute
$(0, 0)$ üzerinde denklemler $x = 0$ ve $xu = 0$'dır ve lif, boyutu $1$ olan $x = 0$ doğrusudur. $(1, 0)$ üzerinde $x = 1$, $xu = 0$'dır; tek nokta $(1, 0)$'dır. $(1, 2)$ üzerinde $x = 1$, $xu = 2$'dir; tek nokta $(1, 2)$'dir. İkisinin de boyutu $0$'dır.

$(x, u) \mapsto (x^2, u^2)$ için $(a, b)$ üzerindeki denklemler $x^2 = a$ ve $u^2 = b$'dir. Demek ki üç lif de sonludur ve boştan farklıdır, boyutları $0$'dır. $k[x, u]$ halkası $k[x^2, u^2]$ üzerinde, tabanı $1, x, u, xu$ olan serbest bir modüldür, dolayısıyla bu homomorfizma düzdür. @eq:flt-height gereğince kapalı noktalardaki bütün liflerinin boyutu $2 - 2 = 0$'dır. Birinci homomorfizma düz değildir ve lif boyutu sıçrar.
:::

::: solution exr:flt-lean
`Module.free_of_flat_of_isLocalRing` lemması yalnızca sonlu üreteçli bir modül ister. Lean, sonlu sunumlu bir modülün sonlu üreteçli olduğunu kendisi bulur.

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  exact Module.free_of_flat_of_isLocalRing
```
:::

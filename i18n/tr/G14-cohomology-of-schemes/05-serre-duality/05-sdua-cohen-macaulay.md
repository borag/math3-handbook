---
title: "Cohen-Macaulay yerel halkaları"
source: content/G14-cohomology-of-schemes/05-serre-duality/05-sdua-cohen-macaulay.md
source_hash: "701ebf30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Boyut kadar denklem

$(B, \mathfrak{n})$, boyutu $n$ olan bir yerel Noether halkası olsun. Her $x_i$, $M/(x_1, \dots, x_{i-1})M$ üzerinde sıfır bölen değilse $x_1, \dots, x_s \in \mathfrak{n}$ dizisi bir $M$ $B$-modülü üzerinde düzenlidir. Dizi $B$ üzerinde düzenli ise her adım boyutu $1$ düşürür (@prop:hsam-hypersurface). Demek ki $s \leq n$'dir. En iyi halkalar $s = n$'ye ulaşır.

::: definition def:sdua-cohen-macaulay (Cohen-Macaulay) {lean="none: not in Mathlib at the pinned version; RingTheory.Sequence.IsRegular is there"}
Boyutu $n$ olan bir $B$ yerel Noether halkasının maksimal ideali, uzunluğu $n$ olan bir düzenli dizi içeriyorsa $B$ *Cohen-Macaulay*'dir. Bütün $\mathcal{O}_{X, x}$ yerel halkaları Cohen-Macaulay olan yerel Noether bir $X$ şemasına **Cohen-Macaulay şeması** (Cohen-Macaulay scheme) denir.
:::

Boyutu $0$ olan bir yerel halka, boş diziyle, Cohen-Macaulay'dir. Düzenli bir $A$ yerel halkası da öyledir: bir düzenli parametre sistemi için $A/(x_1, \dots, x_{i-1})$ bölüm halkaları @prop:rlr-quotient gereğince düzenlidir, dolayısıyla tamlık bölgeleridir (@thm:rlr-domain) ve bunlarda $x_i$, $0$ değildir.

::: example ex:sdua-two-planes-depth (İki düzlemin ortak noktası)
$B$, $X = Y_1 \cup Y_2$'nin $P$'deki yerel halkası, yani $k[x_0, x_1, x_2, x_3]/(x_0x_2, x_0x_3, x_1x_2, x_1x_3)$'ün orijindeki yerel halkası olsun. Boyutu $2$'dir. $u = x_0 + x_2$ elemanı sıfır bölen değildir, çünkü düzlemlerin hiçbirinin üzerinde $0$ değildir ve $B$ indirgenmiştir. $B/uB$'de $x_0 = -x_2$'dir. Demek ki $x_0$ dört koordinatın hepsini sıfırlar: $x_0^2 = -x_0x_2 = 0$, $x_0x_1 = -x_2x_1 = 0$ ve $x_0x_2 = x_0x_3 = 0$'dır. Ama $B/uB$'de $x_0 \neq 0$'dır. Demek ki maksimal idealin her elemanı $B/uB$ üzerinde sıfır bölendir ve $u$ dizisi bir adımdan sonra durur.

Başka bir ilk eleman daha iyisini yapabilir miydi? Sıradaki lemma hayır der.
:::

::: lemma lem:sdua-depth (Düzenli diziler ve Ext) {lean="none: part 1 is ModuleCat.exists_isRegular_tfae in Mathlib, the theorem of Rees; part 2 was not found at the pinned version"}
$(B, \mathfrak{n})$, kalan sınıfı cismi $\kappa$ olan bir yerel Noether halkası, $M \neq 0$ sonlu üreteçli bir $B$-modülü ve $s \geq 0$ olsun.

1. $\mathfrak{n}$'de, $M$ üzerinde düzenli olan $s$ uzunluklu bir dizi ancak ve ancak her $i < s$ için $\operatorname{Ext}^i_B(\kappa, M) = 0$ ise vardır.
2. Bu durumda $\mathfrak{n}$'de, $M$ üzerinde düzenli olan ve uzunluğu en çok $s$ olan her dizi, uzunluğu $s$ olan bir düzenli dizinin başlangıcıdır.
:::

::: proof
$\operatorname{Hom}_B(\kappa, M)$ grubu ancak ve ancak $M$'de sıfırlayanı $\mathfrak{n}$ olan bir $m \neq 0$ varsa, yani $\mathfrak{n} \in \operatorname{Ass} M$ ise $0$ değildir. $\mathfrak{n} \notin \operatorname{Ass} M$ ise $\mathfrak{n}$, sonlu sayıdaki ilişkili asalın birleşimi tarafından içerilmez (@prop:pdec-ass-finite, @prop:kpit-avoidance), dolayısıyla $\mathfrak{n}$, $M$ üzerinde sıfır bölen olmayan bir eleman içerir (@thm:pdec-zero-divisors). Tersine, $\mathfrak{n}$'deki sıfır bölen olmayan bir eleman $\mathfrak{n} \in \operatorname{Ass} M$ olmasını engeller.

$x \in \mathfrak{n}$, $M$ üzerinde sıfır bölen olmasın. O zaman @thm:jrad-nakayama gereğince $M/xM \neq 0$'dır. $x$ elemanı $\operatorname{Ext}^i_B(\kappa, M)$ üzerinde $0$ olarak etki eder, çünkü $\kappa$ üzerinde $0$ olarak etki eder. Demek ki $0 \to M \xrightarrow{x} M \to M/xM \to 0$'ın uzun tam dizisi şu parçalara ayrılır:
$$ 0 \to \operatorname{Ext}^{i-1}_B(\kappa, M) \to \operatorname{Ext}^{i-1}_B(\kappa, M/xM) \to \operatorname{Ext}^i_B(\kappa, M) \to 0 . $$ {#eq:sdua-depth}
Demek ki $s \geq 1$ için, $\operatorname{Ext}^i_B(\kappa, M)$ grupları ancak ve ancak $\operatorname{Ext}^i_B(\kappa, M/xM)$ grupları her $i < s - 1$ için $0$ ise her $i < s$ için $0$'dır. Burada $x$ nedeniyle $\operatorname{Hom}_B(\kappa, M) = 0$'dır.

İki madde de $s$ üzerinde tümevarımla çıkar. Gruplar $i < s$ için $0$ ve $s \geq 1$ ise sıfır bölen olmayan bir $x \in \mathfrak{n}$ vardır. Böyle herhangi bir elemanı, örneğin verilen bir dizinin ilk elemanını alabilir ve $M/xM$ ile $s - 1$'e geçerek devam edebiliriz. Tersine, $x_1, \dots, x_s$, $M$ üzerinde düzenli ise tümevarım gereğince $M/x_1M$'nin grupları $i < s - 1$ için $0$'dır, dolayısıyla $M$'ninkiler $i < s$ için $0$'dır.
:::

Demek ki $M$ üzerindeki, uzatılamayan bütün düzenli dizilerin uzunluğu aynıdır. Buna $M$'nin *derinliği* denir. @ex:sdua-two-planes-depth örneğinde derinlik $1$, boyut $2$'dir, dolayısıyla $B$ Cohen-Macaulay değildir.

## Dışarıdan test

Bize gereken halkalar, düzenli bir $A$ yerel halkasının, örneğin $\mathbb{P}^N_k$'nin bir yerel halkasının, $B = A/I$ bölüm halkalarıdır. $A$ üzerinde, $B$'nin $\operatorname{Ext}$'in birinci yerinde bulunduğu ikinci bir test vardır. Dualiteye uyan budur.

::: theorem thm:sdua-cm-ext (Düzenli bir halka üzerinde Ext testi) {lean="none: not in Mathlib at the pinned version"}
$(A, \mathfrak{m})$, boyutu $N$ olan bir düzenli yerel halka, $M \neq 0$ sonlu üreteçli bir $A$-modülü ve $s \geq 0$ olsun. $\mathfrak{m}$'de, $M$ üzerinde düzenli olan $s$ uzunluklu bir dizi ancak ve ancak her $i > N - s$ için $\operatorname{Ext}^i_A(M, A) = 0$ ise vardır.

Özel olarak $B = A/I$'nın boyutu $n$ olsun. O zaman $B$ ancak ve ancak her $i > N - n$ için $\operatorname{Ext}^i_A(B, A) = 0$ ise Cohen-Macaulay'dir.
:::

::: proof
$\kappa = A/\mathfrak{m}$ ve $x_1, \dots, x_N$ bir düzenli parametre sistemi olsun. Bunun bir düzenli dizi olduğunu gördük. Demek ki $x_1, \dots, x_N$'nin $K$ [[koszul-complex|Koszul kompleksi]], $\kappa$'nın bir serbest çözülümüdür (@thm:exto-koszul-regular). Bu kompleks hakkında iki olguya ihtiyacımız vardır.

*Sınır.* Her sonlu üreteçli $M$ ve $i > N$ için $\operatorname{Ext}^i_A(M, A) = 0$'dır. Gerçekten $i > N$ için $\operatorname{Tor}_i^A(M, \kappa) = H_i(M \otimes K) = 0$'dır. $M$'nin, her $F_j$'nin bir tabanı bir sonraki çekirdeğin minimal bir üreteç kümesine gönderdiği bir $F_\bullet$ serbest çözülümünü kurarız. O zaman @thm:jrad-nakayama gereğince diferansiyellerin matrislerinin elemanları $\mathfrak{m}$'dedir. Demek ki $F_\bullet \otimes \kappa$'nın diferansiyeli $0$'dır ve $\operatorname{rank} F_i = \dim_\kappa\operatorname{Tor}_i^A(M, \kappa)$'dır. Bu, $i > N$ için $0$'dır.

*Kalan sınıfı cismi.* $i < N$ için $\operatorname{Ext}^i_A(\kappa, A) = 0$ ve $\operatorname{Ext}^N_A(\kappa, A) \cong \kappa$'dır. Birinci iddia, $A$ ve $s = N$ için @lem:sdua-depth lemmasıdır. $\operatorname{Hom}_A(K, A)$ kompleksinin son dönüşümü, elemanları $\pm x_1, \dots, \pm x_N$ olan $A^N \to A$'dır, dolayısıyla koçekirdeği $\kappa$'dır.

*Diziden Ext'e.* $y_1, \dots, y_s$, $M$ üzerinde düzenli ve $M_j = M/(y_1, \dots, y_j)M$ olsun. $i > N - s + j$ için $\operatorname{Ext}^i_A(M_j, A) = 0$ olduğunu $j$ üzerinde azalan tümevarımla gösteririz. $j = s$ için bu, sınırdır. $j < s$ için $0 \to M_j \xrightarrow{y_{j+1}} M_j \to M_{j+1} \to 0$ dizisi şu tam diziyi verir:
$$ \operatorname{Ext}^i_A(M_j, A) \xrightarrow{y_{j+1}} \operatorname{Ext}^i_A(M_j, A) \to \operatorname{Ext}^{i+1}_A(M_{j+1}, A) . $$
$i > N - s + j$ için son grup $0$'dır. Demek ki $y_{j+1}$, sonlu üreteçli $\operatorname{Ext}^i_A(M_j, A)$ modülünü kendisinin üzerine gönderir ve @thm:jrad-nakayama gereğince bu modül $0$'dır. $j = 0$ durumu iddiadır.

*Ext'ten diziye.* $s$ üzerinde tümevarım kullanırız. $s = 0$ için gösterilecek bir şey yoktur. $s \geq 1$ olsun. $\mathfrak{m} \in \operatorname{Ass} M$ ise $\kappa \subseteq M$'dir ve $\operatorname{Ext}^N_A(M, A) \to \operatorname{Ext}^N_A(\kappa, A) \to \operatorname{Ext}^{N+1}_A(M/\kappa, A) = 0$ dizisi tamdır. Birinci grup varsayım gereğince $0$, ikincisi ise $\kappa$'dır; bu bir çelişkidir. Demek ki $\mathfrak{m} \notin \operatorname{Ass} M$'dir ve @lem:sdua-depth ispatındaki gibi, $M$ üzerinde sıfır bölen olmayan bir $y \in \mathfrak{m}$ vardır. $\operatorname{Ext}^{i-1}_A(M, A) \to \operatorname{Ext}^i_A(M/yM, A) \to \operatorname{Ext}^i_A(M, A)$ tam dizisi, $i > N - (s - 1)$ için $\operatorname{Ext}^i_A(M/yM, A) = 0$ olduğunu gösterir. Tümevarım gereğince $M/yM$'nin, uzunluğu $s - 1$ olan bir düzenli dizisi vardır ve bu, $y$ ile birlikte, $M$ üzerinde uzunluğu $s$ olan bir düzenli dizidir.

Son iddia $M = B$ ve $s = n$ durumudur, çünkü $\mathfrak{m}$'deki bir dizi $B$ üzerinde, $B$'nin maksimal idealindeki görüntüsü üzerinden etki eder.
:::

::: example ex:sdua-three-axes (Bir noktadan geçen üç doğru)
$X \subset \mathbb{P}^3_k$, $P = (0 : 0 : 0 : 1)$'den geçen ve aynı düzlemde bulunmayan üç doğrunun birleşimi olsun. Uygun koordinatlarda $X$'in ideali $(x_0x_1, x_1x_2, x_2x_0)$'dır. $P$'nin yakınında bu, $\mathbb{A}^3$'teki üç eksenin birleşimidir. Üç üretecin iki bağıntısı vardır:
$$ x_2 \cdot (x_0x_1) - x_0 \cdot (x_1x_2) = 0 , \qquad x_0 \cdot (x_1x_2) - x_1 \cdot (x_2x_0) = 0 . $$
Bunlar bütün bağıntıları üretir. $a \cdot x_0x_1 + b \cdot x_1x_2 + c \cdot x_2x_0 = 0$ olsun. $x_2$, $x_0$ ve $x_1$ modülünde sırasıyla $x_2 \mid a$, $x_0 \mid b$ ve $x_1 \mid c$ olduğunu görürüz. Demek ki $a' + b' + c' = 0$ olmak üzere $a = x_2a'$, $b = x_0b'$, $c = x_1c'$'dür. Bu, iki serbest parametre bırakır. $P' = \mathbb{P}^3_k$ üzerinde şu çözülümü elde ederiz:
$$ 0 \to \mathcal{O}(-3)^2 \to \mathcal{O}(-2)^3 \to \mathcal{O} \to \mathcal{O}_X \to 0 . $$ {#eq:sdua-three-axes}
Demek ki $i \geq 3$ için $\mathcal{E}xt^i(\mathcal{O}_X, \omega_{P'}) = 0$'dır ve teorem gereğince $X$ Cohen-Macaulay'dir. Dualleyici demet, devrik matrisle verilen $\mathcal{O}(-2)^3 \to \mathcal{O}(-1)^2$ dönüşümünün koçekirdeğidir. Bu matrisin bütün elemanları $P$'de sıfırdır. Demek ki $\omega^\circ_X$'in $P$'de iki üretece ihtiyacı vardır ve tersinir değildir. $P$'den geçen ve bir düzlemde bulunan üç doğru için, $N = 2$ ve $d = 3$ ile @eq:sdua-hypersurface gereğince $\omega^\circ_X$, $\mathcal{O}_X$'tir.
:::

`examples/G14/duality` programı, $A = k[x_0, \dots, x_N]$'deki tek terimli idealleri için $\operatorname{Ext}^i_A(A/I, A)$ dereceli modüllerini hesaplar. Üç eksen için yalnızca $\operatorname{Ext}^2$, $0$ değildir. İki düzlemin ideali için, her $\geq -4$ derecesinde boyutu $1$ olan $\operatorname{Ext}^3$'ü de bulur. Bu yine @eq:sdua-planes-omega eşitliğidir: $k(P)$'nin, var olduğu derecelerdeki modülüdür.

## Kurallar

::: proposition prop:sdua-cm-rules (Cohen-Macaulay halkaları için kurallar) {lean="none: not in Mathlib at the pinned version"}
$(B, \mathfrak{n})$, boyutu $n$ olan bir yerel Noether halkası olsun.

1. $x \in \mathfrak{n}$, $B$ üzerinde sıfır bölen olmasın. O zaman $B$ ancak ve ancak $B/xB$ Cohen-Macaulay ise Cohen-Macaulay'dir.
2. $B$ Cohen-Macaulay ise $B$'nin her $\mathfrak{p}$ ilişkili asalı için $\dim B/\mathfrak{p} = n$'dir. Demek ki $B$'nin gömülü asalı yoktur ve $\operatorname{Spec} B$'nin bütün bileşenlerinin boyutu $n$'dir.
3. $B$ Cohen-Macaulay olsun ve $\dim B/(x_1, \dots, x_r) = n - r$ olan $x_1, \dots, x_r \in \mathfrak{n}$ alınsın. O zaman $x_1, \dots, x_r$ bir düzenli dizidir ve $B/(x_1, \dots, x_r)$ Cohen-Macaulay'dir.
4. $B$ indirgenmiş ve $n = 1$ ise $B$ Cohen-Macaulay'dir. $B$ normal bir tamlık bölgesi ve $n \geq 2$ ise $\mathfrak{n}$, uzunluğu $2$ olan bir düzenli dizi içerir. Demek ki boyutu $2$ olan normal yerel tamlık bölgeleri Cohen-Macaulay'dir.
5. Bir cisim üzerinde yerel olarak sonlu tipli bir şema, kapalı noktalardaki yerel halkaları Cohen-Macaulay ise Cohen-Macaulay'dir.
:::

::: proof

1. @prop:hsam-hypersurface gereğince $\dim B/xB = n - 1$'dir. $B/xB$ üzerinde uzunluğu $n - 1$ olan bir düzenli dizi, $B$ üzerinde $x$ ile başlayan $n$ uzunluklu bir düzenli dizi verir. Tersine, $B$ Cohen-Macaulay ise @lem:sdua-depth lemmasının 2. maddesi gereğince $x$ dizisi, uzunluğu $n$ olan bir düzenli dizinin başlangıcıdır.
2. Daha fazlasını gösteririz: $\mathfrak{n}$, $B$ üzerinde düzenli bir $x_1, \dots, x_s$ dizisi içeriyorsa her $\mathfrak{p} \in \operatorname{Ass} B$ için $\dim B/\mathfrak{p} \geq s$'dir. $s = 0$ için bu aşikârdır. $s \geq 1$, $x = x_1$ ve $J = \{b \in B : \mathfrak{p}b = 0\}$ olsun; $J$, $0$ değildir. $J \subseteq xB$ ise her $b \in J$, $xc$ biçimindedir ve $\mathfrak{p}xc = 0$, $\mathfrak{p}c = 0$'ı verir. Demek ki $J = xJ$'dir ve @thm:jrad-nakayama gereğince $J = 0$'dır; bu bir çelişkidir. Demek ki $B/xB$'deki görüntüsü sıfırdan farklı olan bir $b \in J$ vardır. Bu görüntünün sıfırlayanı $\mathfrak{p}$'yi ve $x$'i içerir ve $B/xB$'nin bir $\mathfrak{q}$ ilişkili asalı tarafından içerilir (@prop:pdec-ass-nonempty). $x$ sıfır bölen olmadığından $x \notin \mathfrak{p}$'dir. Demek ki $\mathfrak{p} \subsetneq \mathfrak{q}$'dur ve tümevarım gereğince $\dim B/\mathfrak{p} \geq \dim B/\mathfrak{q} + 1 \geq (s - 1) + 1$'dir.
3. @prop:hsam-hypersurface gereğince $r$ elemanın her biri boyutu en çok $1$ düşürür, dolayısıyla her biri tam olarak $1$ düşürür. Özel olarak $x_1$, $\dim B/\mathfrak{p} = n$ olan hiçbir $\mathfrak{p}$ asalında değildir. 2. madde gereğince hiçbir ilişkili asalda değildir, dolayısıyla @thm:pdec-zero-divisors gereğince sıfır bölen değildir. 1. madde gereğince $B/x_1B$ halkası Cohen-Macaulay'dir. $x_2, \dots, x_r$ ile devam edin.
4. $B$ indirgenmiş ise ilişkili asalları minimal asallardır: $\mathfrak{p}$, $b \neq 0$'ın sıfırlayanı ise, $b \notin \mathfrak{p}'$ olan bir $\mathfrak{p}'$ minimal asalı $\mathfrak{p}$'yi içerir. $n = 1$ için $\mathfrak{n}$ ideali minimal değildir, dolayısıyla sıfır bölen olmayan bir eleman içerir. Şimdi $B$, $n \geq 2$ olan normal bir tamlık bölgesi ve $\mathfrak{n}$'de $x \neq 0$ olsun. @lem:lbd-associated gereğince $B/xB$'nin ilişkili asallarının yüksekliği $1$'dir. Demek ki $\mathfrak{n}$ bunlardan biri değildir ve $B/xB$ üzerinde sıfır bölen olmayan bir eleman içerir.
5. Soru yereldir, dolayısıyla $X = \operatorname{Spec} R$, $\mathbb{A}^N_k$'nin bir kapalı alt şeması olsun. $y \in X$ olsun. $y$'nin kapanışı kapalı bir $x$ noktası içerir (@prop:mph-closed-points). $A$, $\mathbb{A}^N$'nin $x$'teki yerel halkası olsun; bu, boyutu $N$ olan düzenli bir halkadır (@prop:rlr-polynomial-local). $B = \mathcal{O}_{X, x}$'in boyutu $n$ olsun; $\mathfrak{q} \subset A$ ve $\mathfrak{p} \subset B$ de $y$'nin asalları olsun. O zaman @prop:rlr-polynomial gereğince $A_\mathfrak{q}$ düzenlidir. @thm:sdua-cm-ext ve yerelleştirme gereğince $i > N - n$ için $\operatorname{Ext}^i_{A_\mathfrak{q}}(B_\mathfrak{p}, A_\mathfrak{q}) = 0$'dır. @prop:nlst-catenary gereğince $A$'nın verilen iki asalı arasındaki bütün maksimal asal zincirlerinin uzunluğu aynıdır. Demek ki $\dim A_\mathfrak{q} = N - \dim A/\mathfrak{q}$'dur; $\dim B_\mathfrak{p} \leq n - \dim B/\mathfrak{p}$ ise her zaman geçerlidir. $A/\mathfrak{q} = B/\mathfrak{p}$ olduğundan $\dim A_\mathfrak{q} - \dim B_\mathfrak{p} \geq N - n$ elde ederiz. Demek ki gruplar her $i > \dim A_\mathfrak{q} - \dim B_\mathfrak{p}$ için $0$'dır ve @thm:sdua-cm-ext gereğince $B_\mathfrak{p}$ Cohen-Macaulay'dir.
:::

Düzenli bir $A$ halkası için 3. madde *tam kesişimleri* kapsar: $\dim A/(f_1, \dots, f_r) = \dim A - r$ ise $f_1, \dots, f_r$ bir düzenli dizidir ve bölüm halkası Cohen-Macaulay'dir. Demek ki düzenli bir yerel halkanın bir bölüm halkası üzerindeki koşulların bir merdiveni vardır (@fig:sdua-ladder).

::: figure fig:sdua-ladder {fig=g14-sdua-ladder width=0.95}
Her koşul bir sonrakini gerektirir. Her basamağın altında, sağdaki özelliği olan ama soldaki özelliği olmayan bir yerel halka vardır: $y^2 = x^3$ sivri noktası, $\mathbb{A}^3$'teki üç eksen ve $\mathbb{A}^4$'te bir ortak noktası olan iki düzlem.
:::

$k[x, y]/(y^2 - x^3)$ sivri noktalı eğrisi bir tam kesişimdir, ama orijinde düzenli değildir. Üç eksen 4. madde gereğince Cohen-Macaulay'dir. Tam kesişim değildirler: $I$ ideallerinin yüksekliği $2$'dir, ama $I/\mathfrak{m}I$'nın boyutu $3$'tür, dolayısıyla iki eleman $I$'yı üretmez. İki düzlem indirgenmiş bir şema oluşturur, dolayısıyla gömülü asal yoktur; yine de ortak nokta kötüdür. Eşit boyutlar ve gömülü asalların bulunmaması gereklidir, ama yeterli değildir.

::: check chk:sdua-cohen-macaulay

1. $B = k[x, y]/(x^2, xy)$ olsun ve orijinde yerelleştirilsin. $B$'nin Cohen-Macaulay olmadığını @prop:sdua-cm-rules önermesinin hangi maddesi gösterir?
2. Üç eksenin orijindeki yerel halkası üzerinde uzunluğu $1$ olan bir düzenli dizi ve bölüm halkasının $k$ üzerindeki boyutunu bulun.
3. $\mathbb{A}^3$'teki iki düzlem paralel değilse her zaman bir doğruda kesişir. Birleşimleri Cohen-Macaulay midir?
:::

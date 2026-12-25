---
title: "Funktör olarak aileler"
source: content/G13-schemes/12-functor-of-points/07-fop-moduli.md
source_hash: "062e3251"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğru üzerindeki noktalar

Bir doğru üzerinde $n$ noktanın bir ailesi nedir? İki nokta bir araya gelebilir, dolayısıyla kümeler yetmez. Derecesi $n$ olarak kalan kapalı alt şemaları alıyoruz. Bir $T$ şeması için $F_n(T)$, $\pi : Z \to T$ sonlu ve $\pi_\ast\mathcal{O}_Z$, rankı $n$ olan yerel serbest bir demet olacak biçimdeki $Z \subseteq \mathbb{A}^1_T$ kapalı alt şemalarının kümesi olsun. Bir taban değişimi bu koşulları korur, dolayısıyla $F_n$ bir funktördür.

::: proposition prop:fop-points-on-line (Bir doğru üzerindeki noktalar polinomlardır) {lean="none: the proof is long and is left to a later pass"}
Her $A$ halkası için $F_n(\operatorname{Spec} A)$'nın her elemanı, yalnız bir monik polinom için $\operatorname{Spec} A[x]/(f)$'dir; bu polinom şu biçimdedir:
$$ f = x^n - c_1x^{n - 1} + c_2x^{n - 2} - \dots + (-1)^nc_n . $$ {#eq:fop-monic}
Demek ki koordinatları $c_1, \dots, c_n$ olan $\mathbb{A}^n$, $F_n$'yi temsil eder.
:::

::: proof
$f$, derecesi $n$ olan monik bir polinom ise, kalanlı bölme gereğince $A[x]/(f)$ serbesttir ve tabanı $1, x, \dots, x^{n - 1}$'dir. Demek ki $F_n(\operatorname{Spec} A)$'nın bir elemanını verir.

Tersine, $B = A[x]/J$ ile $Z = \operatorname{Spec} B$ bir eleman olsun. $\varphi : A^n \to B$, $(a_i) \mapsto \sum_{i < n} a_ix^i$ dönüşümünü ve $A$'nın, kalan sınıfı cismi $\kappa$ olan bir $\mathfrak{p}$ asalını ele alın. $B \otimes_A \kappa$ halkası, $\kappa[x]$'in, boyutu $n$ olan bir bölüm halkasıdır, dolayısıyla $\deg g = n$ olmak üzere $\kappa[x]/(g)$'dir. Demek ki $\varphi \otimes \kappa$ örtendir. $\varphi$'nin koçekirdeği sonlu üreteçlidir ve Nakayama lemması gereğince her $\mathfrak{p}$'deki yerelleştirmesi $0$'dır. Demek ki $\varphi$ örtendir. $\operatorname{Spec} A$ üzerinde yerel olarak $B$ modülü rankı $n$ olan serbest bir modüldür ve $\varphi$ bir $M$ kare matrisidir. $\varphi$ örten olduğundan $MN = 1$ olan bir $N$ matrisi vardır. Demek ki $\det M$ tersinirdir ve $\varphi$ bir izomorfizmadır.

Bu nedenle $x^n$, $B$'de $1, \dots, x^{n - 1}$'in, katsayıları $A$'da olan bir bileşimi olarak yalnız bir biçimde yazılır. Bu, derecesi $n$ olan yalnız bir monik $f \in J$ verir. $A[x]/(f) \to B$ dönüşümü bir tabanı bir tabana gönderir. Demek ki bir izomorfizmadır ve $J = (f)$'dir.

Bir $A \to A'$ homomorfizması $f$'yi, $Z$'nin geri çekmesinin polinomuna gönderir. Herhangi bir $T$ için afin açık kümeler üzerindeki polinomlar daha küçük afin açık kümelerde uyuşur, çünkü biriciktirler. Demek ki $T$ üzerinde $n$ tane $c_1, \dots, c_n$ fonksiyonuna, yani bir $T \to \mathbb{A}^n$ morfizmasına yapışırlar.
:::

İspatın bir Noether halkasına ihtiyacı yoktur. $a_1, \dots, a_n \in A$ noktaları ve $f = \prod (x - a_i)$ için $c_i$ sayısı, $a_j$'lerin $i$'inci [[elementary-symmetric-polynomial|temel simetrik polinomudur]]. Demek ki noktaların sırası önemli değildir ve koordinatlar bu sırayı unutur. @fig:fop-line-points üç noktadan oluşan bir aileyi gösterir.

::: figure fig:fop-line-points {fig=g13-fop-line-points width=0.95}
Toplamı $0$ olan üç nokta bir doğru üzerinde hareket eder ve $t = 0$ anında buluşur. Sağda: üç noktanın $x^3 + c_2x - c_3$ polinomu, $\mathbb{A}^3$'teki $c_1 = 0$ düzleminin bir noktası olarak. $4c_2^3 + 27c_3^2 = 0$ eğrisi üzerinde noktaların ikisi eşittir.
:::

::: example ex:fop-two-points (İki nokta)
$n = 2$ için, $s$ toplamı ve $p$ çarpımıyla $f = x^2 - sx + p$ yazarız. İki nokta $s^2 = 4p$ eğrisi üzerinde eşittir. $k[\varepsilon]$ üzerinde $x^2 = 0$ çift katlı noktasının birçok küçük hareketi vardır. $f = x^2 - \varepsilon x$ için noktalardan biri yerinde kalır, öteki $1$ hızıyla hareket eder, çünkü $f = x(x - \varepsilon)$'dur. $f = x^2 - \varepsilon$ için toplam değişmez ve hiçbir $a \in k[\varepsilon]$ için $f(a) = 0$ değildir. $\mathbb{A}^2$'nin bu noktadaki teğet uzayının boyutu $2$'dir.
:::

## Hilbert funktörü

Aynı sorunun herhangi bir uzayın alt şemaları için de anlamı vardır.

::: definition def:fop-hilbert (Hilbert funktörü) {lean="none: Mathlib has no Hilbert functor"}
$X$ bir $S$-şeması olsun. $X$'in $S$ üzerindeki **Hilbert funktörü** (Hilbert functor), bir $T$ $S$-şemasını, $T$ üzerinde düz, has ve sonlu sunumlu olan $Z \subseteq X_T$ kapalı alt şemalarının kümesine, alt şemaların geri çekmesiyle birlikte, gönderir.
:::

Bölüm 11'de gördüğümüz gibi, $Z_t$ liflerini bir arada tutan şey düzlüktür. $\mathbb{P}^n_T$'nin, yerel Noether bir $T$ üzerinde düz olan bir kapalı alt şeması için liflerin Hilbert polinomu yerel sabittir (@thm:flm-hilbert). Demek ki funktör, her polinom için bir tane olmak üzere, parçalara ayrılır.

::: theorem thm:fop-hilbert (Grothendieck, Hilbert şemaları) {lean="none: stated here, not proved"}
$S$ bir Noether şeması ve $X$, $\mathbb{P}^n_S$'nin bir kapalı alt şeması olsun. Yerel Noether $S$-şemaları üzerinde, $X$'in $S$ üzerindeki Hilbert funktörü, her $P$ Hilbert polinomu için bir tane olmak üzere, $\operatorname{Hilb}^P$ şemalarının bir ayrık birleşimiyle temsil edilir. Her $\operatorname{Hilb}^P$, $S$ üzerinde projektiftir.
:::

Bu, [@grothendieck1961b, Kısım 3] kaynağında ispatlanır ve [@fantechi2005] kaynağında bütün ayrıntılarıyla bir ispat vardır. Bu şema, $X$'in *Hilbert şemasıdır*. $\mathbb{P}^{n - 1}$'in $r - 1$ boyutlu doğrusal alt uzayları için Grassmann şemasıdır. $P = 1$ için $X$'in kendisidir, çünkü tek bir noktadan oluşan bir aile bir kesittir.

## Doğru demetlerinin böyle bir uzayı yoktur

$X_T$ üzerindeki doğru demetleri benzer bir örnek gibi görünür. Ama bu örnek @thm:fop-representable teoreminin ilk testini geçemez.

::: proposition prop:fop-pic (Doğru demetlerinin funktörü bir demet değildir) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
$X$, bir $k$ cismi üzerinde boş olmayan bir şema olsun. $k$-şemaları üzerindeki $T \mapsto \operatorname{Pic}(X_T)$ funktörü bir Zariski demeti değildir. Demek ki onu hiçbir şema temsil etmez.
:::

::: proof
$T = U_0 \cup U_1$ örtüsüyle $T = \mathbb{P}^1_k$ ve $q : X_T \to T$ izdüşümü için $\mathcal{L} = q^\ast\mathcal{O}(1)$ olsun. $\mathcal{O}(1)$'in $U_i$'ye kısıtlaması aşikârdır. Demek ki $\mathcal{L}$ ve $\mathcal{O}_{X_T}$'nin $X_{U_0}$'a ve $X_{U_1}$'e kısıtlamaları, izomorfizma farkıyla, aynıdır. Bunların izomorf olmadığını gösteriyoruz. $X$'in bir noktasını seçin ve $K$ onun kalan sınıfı cismi olsun. Bu nokta $T$ üzerinde bir $\mathbb{P}^1_K \to X_T$ morfizması verir. $\mathcal{L}$'nin geri çekmesi $\mathbb{P}^1_K$ üzerindeki $\mathcal{O}(1)$'dir ve @cor:lbd-pic-pn gereğince bu demet aşikâr değildir. Demek ki $\mathcal{L}$ aşikâr değildir.
:::

Ters giden ne oldu? Bir doğru demetinin otomorfizmaları vardır: tersinir elemanlar. Bunlarla aşikâr doğru demetlerini yapıştırıp aşikâr olmayan bir doğru demeti elde edebiliriz. Yaygın bir onarım, $T$'den gelen doğru demetlerini çıkarır. $X$, yerel Noether bir $S$ şeması üzerinde projektif ve düz ise, geometrik lifleri tamlık şeması ise ve bir $S \to X$ kesiti varsa, yerel Noether $S$-şemaları üzerinde $T \mapsto \operatorname{Pic}(X_T)/\operatorname{Pic}(T)$'yi bir şema temsil eder. Bu, *Picard şemasıdır* ve ispat [@fantechi2005] kaynağının Kleiman'ın yazdığı parçasındadır. Eğriler için bu şema dereceye göre parçalara ayrılır. Yerel Noether bir taban üzerindeki düz bir projektif eğri ailesinde bir doğru demetinin lifler üzerindeki derecesi yerel sabittir, çünkü $\mathcal{L}$'nin ve $\mathcal{O}$'nun Hilbert polinomları yerel sabittir [@hartshorne1977, Kısım III.9].

## Modül uzayları

::: definition def:fop-moduli (İnce modül uzayı)
$F$, bir $T$ şemasını, belirli bir türden nesnelerin $T$ üzerindeki ailelerinin izomorfizma sınıflarının kümesine gönderen bir funktör olsun. Bir $h_M \cong F$ izomorfizmasıyla birlikte bir $M$ şemasına bu nesneler için bir **ince modül uzayı** (fine moduli space) denir. $M$ üzerindeki, $\operatorname{id}_M$'ye ait olan aile *evrensel ailedir*.
:::

::: lean def:fop-moduli
:::

Yoneda lemması gereğince $T$ üzerindeki her aile, evrensel ailenin yalnız bir $T \to M$ morfizması boyunca geri çekmesidir. Grassmann şemaları, projektif uzaylar ve Hilbert şemaları ince modül uzaylarıdır. Bunların nesneleri, sabit tutulan bir nesnenin alt nesneleri ya da bölüm nesneleridir ve böyle nesnelerin otomorfizmaları yoktur.

::: example ex:fop-no-moduli (Cinsi 0 olan eğriler)
$F(T)$, geometrik lifleri $\mathbb{P}^1$'e izomorf olan pürüzsüz projektif $T$-şemalarının izomorfizma sınıflarının kümesi olsun. $F$'yi bir $M$ şemasının temsil ettiğini varsayalım. @prop:schm-points gereğince $M(\mathbb{R})$'nin bir elemanı, bir $\kappa(x) \to \mathbb{R}$ homomorfizmasıyla birlikte bir $x$ noktasıdır. Demek ki $M(\mathbb{R}) \to M(\mathbb{C})$ dönüşümü birebirdir. Ama $x^2 + y^2 + z^2 = 0$ koniği ve $\mathbb{P}^1_{\mathbb{R}}$, $\mathbb{R}$ üzerinde izomorf değildir, $\mathbb{C}$ üzerinde ise izomorftur (@ex:flm-conic). Demek ki bir ince modül uzayı yoktur.
:::

İki gerçek eğri arasındaki fark, $\mathbb{P}^1_{\mathbb{C}}$'nin, onları yapıştıran otomorfizmasıdır (@ex:flm-conic). Her $g$ için, cinsi $g$ olan ve otomorfizmaları olan eğriler vardır ve aynı sorun geri gelir. *Yığınlar* teorisi otomorfizmaları verinin bir parçası olarak tutar (G23).

::: check chk:fop-moduli
1. $T = \operatorname{Spec} k[t]$ üzerinde, $s = 0$, $p = -t$ olan $T \to \mathbb{A}^2$ morfizmasına hangi aile aittir? $t = 0$ ve $t = 1$ üzerindeki lifleri betimleyin.
2. $T = \operatorname{Spec} k[t]$ üzerinde $\mathbb{A}^1_T$'nin $tx = 1$ kapalı alt şeması neden hiçbir $F_n(T)$'nin elemanı değildir?
3. @prop:fop-pic, $X = \operatorname{Spec} k$ için geçerli midir? O zaman $\operatorname{Pic}(X_T)/\operatorname{Pic}(T)$ bölüm grubu nedir?
4. İzomorfizma farkıyla, rankı $2$ olan yerel serbest demetler için bir ince modül uzayı olmadığını gösterin.
:::

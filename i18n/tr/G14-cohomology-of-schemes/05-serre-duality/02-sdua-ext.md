---
title: "Ext grupları ve Ext demetleri"
source: content/G14-cohomology-of-schemes/05-serre-duality/02-sdua-ext.md
source_hash: "2e50cb1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki funktör ve türetilmişleri

$\mathbb{P}^n$ üzerindeki dualite, $H^{n-i}(\mathcal{F})$'nin $\operatorname{Ext}^i(\mathcal{F}, \omega)$'nın duali olduğunu söyleyecektir. Demek ki demetlerin $\operatorname{Ext}$ gruplarını hesaplamamız gerekir. Plan şudur: önce, $\operatorname{Ext}$'in bir halka üzerinde cebir olduğu yerde, yani her noktanın yakınında hesaplarız; sonra yerel sonuçları kohomolojiyle bir araya getiririz.

$(X, \mathcal{O}_X)$ bir halkalı uzay, $\mathcal{F}$ ve $\mathcal{G}$ de $\mathcal{O}_X$-modülleri olsun. @thm:shfc-injectives gereğince yeterince injektif modül vardır. Demek ki @def:exto-ext tanımının $\operatorname{Ext}^i_X(\mathcal{F}, \mathcal{G})$ grupları elimizdedir: bunlar $\operatorname{Hom}_{\mathcal{O}_X}(\mathcal{F}, -)$'nin sağ türetilmiş funktörleridir. $\mathcal{H}om(\mathcal{F}, -)$ funktörü de soldan tamdır, ama değerleri demetlerdir.

::: definition def:sdua-sheaf-ext (Ext demetleri) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$(X, \mathcal{O}_X)$ bir halkalı uzay, $\mathcal{F}$ ve $\mathcal{G}$ de $\mathcal{O}_X$-modülleri olsun. $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$ **Ext demeti** (Ext sheaf), $\mathcal{H}om(\mathcal{F}, -)$'nin $i$. sağ türetilmiş funktörünün $\mathcal{G}$'deki değeridir. Bir $\mathcal{G} \to \mathcal{I}^\bullet$ injektif çözülümü için, $\mathcal{H}om(\mathcal{F}, \mathcal{I}^\bullet)$ kompleksinin $i$. kohomoloji demetidir.
:::

::: lemma lem:sdua-injective (İnjektif modüller ve homomorfizma demetleri) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$(X, \mathcal{O}_X)$ bir halkalı uzay, $\mathcal{I}$ injektif bir $\mathcal{O}_X$-modülü ve $\mathcal{F}$ herhangi bir $\mathcal{O}_X$-modülü olsun.

1. Her $U$ açık kümesi için $\mathcal{I}|_U$ $\mathcal{O}_U$-modülü injektiftir.
2. $\mathcal{H}om(\mathcal{F}, \mathcal{I})$ demeti gevşektir.
3. $\mathcal{H}om(-, \mathcal{I})$ funktörü tamdır.
:::

::: proof
$j : U \to X$ içerme ve $\mathcal{A}$ bir $\mathcal{O}_U$-modülü olsun. Her $\mathcal{G}$ $\mathcal{O}_X$-modülü için $U$'ya kısıtlama, $\operatorname{Hom}_X(j_!\mathcal{A}, \mathcal{G}) \to \operatorname{Hom}_U(\mathcal{A}, \mathcal{G}|_U)$ biçiminde birebir örten bir dönüşümdür. Birebirdir, çünkü $j_!\mathcal{A}$'nın $U$ dışındaki sapları $0$'dır. Şimdi $\psi : \mathcal{A} \to \mathcal{G}|_U$ olsun. @prop:shfc-extension-zero gereğince $j_!\mathcal{A}$'nın $V$ üzerindeki bir kesiti, desteği $V$'de kapalı olan bir $s \in \mathcal{A}(U \cap V)$ kesitidir. $U \cap V$ üzerindeki $\psi(s)$ kesiti ile $V \setminus \operatorname{Supp}(s)$ üzerindeki $0$ kesiti, ikisinin de tanımlı olduğu yerde uyuşur, dolayısıyla $\mathcal{G}(V)$'nin bir kesitine yapışır. Bu, $\psi$'yi $j_!\mathcal{A}$'ya genişletir.

1. Sapların gösterdiği gibi $j_!$ funktörü tamdır. Demek ki $\operatorname{Hom}_U(-, \mathcal{I}|_U) = \operatorname{Hom}_X(j_!(-), \mathcal{I})$ tamdır.
2. $\mathcal{H}om(\mathcal{F}, \mathcal{I})$'nın $U$ üzerindeki kesitleri $\operatorname{Hom}_U(\mathcal{F}|_U, \mathcal{I}|_U) = \operatorname{Hom}_X(j_!(\mathcal{F}|_U), \mathcal{I})$'dır. $X$'ten $U$'ya kısıtlama, @eq:shfc-open-closed içindeki $j_!(\mathcal{F}|_U) \to \mathcal{F}$ monomorfizmasıyla bileşkedir. $\mathcal{I}$ injektif olduğundan örtendir. $X$'ten kısıtlamalar örten ise bütün kısıtlamalar da örtendir.
3. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ tam olsun. 1. madde gereğince $\operatorname{Hom}_U(-, \mathcal{I}|_U)$ gruplarının dizisi her $U$ açık kümesi üzerinde tamdır. Demek ki demetlerin dizisi tamdır.
:::

::: proposition prop:sdua-ext-rules (Ext demetleri için kurallar) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$(X, \mathcal{O}_X)$ bir halkalı uzay, $\mathcal{F}$ ve $\mathcal{G}$ de $\mathcal{O}_X$-modülleri olsun.

1. $\mathcal{E}xt^0(\mathcal{F}, \mathcal{G}) = \mathcal{H}om(\mathcal{F}, \mathcal{G})$'dir ve $U$ açık kümeleri için $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})|_U = \mathcal{E}xt^i(\mathcal{F}|_U, \mathcal{G}|_U)$'dur.
2. Bir $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ kısa tam dizisi şu uzun tam diziyi verir:
$$ \cdots \to \mathcal{E}xt^i(\mathcal{F}'', \mathcal{G}) \to \mathcal{E}xt^i(\mathcal{F}, \mathcal{G}) \to \mathcal{E}xt^i(\mathcal{F}', \mathcal{G}) \xrightarrow{\ \partial\ } \mathcal{E}xt^{i+1}(\mathcal{F}'', \mathcal{G}) \to \cdots , $$ {#eq:sdua-ext-long}
Aynısı $\operatorname{Ext}^i_X$ grupları için de geçerlidir.

3. $\mathcal{L}$, sonlu ranklı yerel serbest bir demet, $\mathcal{L}^\vee$ de onun duali olsun. O zaman $\operatorname{Ext}^i_X(\mathcal{F} \otimes \mathcal{L}, \mathcal{G}) \cong \operatorname{Ext}^i_X(\mathcal{F}, \mathcal{L}^\vee \otimes \mathcal{G})$ ve $\mathcal{E}xt^i(\mathcal{F} \otimes \mathcal{L}, \mathcal{G}) \cong \mathcal{E}xt^i(\mathcal{F}, \mathcal{L}^\vee \otimes \mathcal{G}) \cong \mathcal{L}^\vee \otimes \mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$'dir. Özel olarak $\operatorname{Ext}^i_X(\mathcal{L}, \mathcal{G}) \cong H^i(X, \mathcal{L}^\vee \otimes \mathcal{G})$'dir.
4. $\cdots \to \mathcal{E}_1 \to \mathcal{E}_0 \to \mathcal{F} \to 0$ tam ve bütün $\mathcal{E}_j$'ler sonlu ranklı yerel serbest olsun. O zaman $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$, $\mathcal{H}om(\mathcal{E}_\bullet, \mathcal{G})$ kompleksinin $i$. kohomoloji demetidir.
:::

::: proof
$\mathcal{G} \to \mathcal{I}^\bullet$ bir injektif çözülüm olsun.

1. Birinci iddia, $\mathcal{H}om(\mathcal{F}, -)$ soldan tam olduğu için geçerlidir. İkincisi için: @lem:sdua-injective gereğince $\mathcal{I}^\bullet|_U$, $\mathcal{G}|_U$'nun bir injektif çözülümüdür.
2. @lem:sdua-injective lemmasının 3. maddesi gereğince komplekslerin $0 \to \mathcal{H}om(\mathcal{F}'', \mathcal{I}^\bullet) \to \mathcal{H}om(\mathcal{F}, \mathcal{I}^\bullet) \to \mathcal{H}om(\mathcal{F}', \mathcal{I}^\bullet) \to 0$ dizisi tamdır. Bunun uzun tam dizisi @eq:sdua-ext-long dizisidir. Gruplar için $\operatorname{Hom}_X(-, \mathcal{I}^\bullet)$'yi alırız.
3. Bir $\mathcal{F} \otimes \mathcal{L} \to \mathcal{G}$ morfizması, $\mathcal{F}$'den $\mathcal{H}om(\mathcal{L}, \mathcal{G}) = \mathcal{L}^\vee \otimes \mathcal{G}$'ye bir morfizmayla aynı şeydir. Demek ki $\operatorname{Hom}_X(-, \mathcal{L}^\vee \otimes \mathcal{I}^j) = \operatorname{Hom}_X(- \otimes \mathcal{L}, \mathcal{I}^j)$ tamdır ve $\mathcal{L}^\vee \otimes \mathcal{I}^j$ injektiftir. $\mathcal{L}^\vee \otimes -$ funktörü tamdır, dolayısıyla $\mathcal{L}^\vee \otimes \mathcal{I}^\bullet$, $\mathcal{L}^\vee \otimes \mathcal{G}$'nin bir injektif çözülümüdür. Şimdi $\operatorname{Hom}_X(\mathcal{F}, \mathcal{L}^\vee \otimes \mathcal{I}^\bullet) = \operatorname{Hom}_X(\mathcal{F} \otimes \mathcal{L}, \mathcal{I}^\bullet)$'nin kohomolojisini alın; $\mathcal{H}om$ için de aynı yolu izleyin. Son olarak, $\mathcal{L}$'nin serbest olduğu yerde gördüğümüz gibi, $\mathcal{H}om(\mathcal{F}, \mathcal{L}^\vee \otimes \mathcal{I}^j) = \mathcal{L}^\vee \otimes \mathcal{H}om(\mathcal{F}, \mathcal{I}^j)$'dir. $\mathcal{F} = \mathcal{O}_X$ durumu @prop:shfc-ext-one önermesidir.
4. $T^i(\mathcal{G})$, $\mathcal{H}om(\mathcal{E}_\bullet, \mathcal{G})$'nin $i$. kohomoloji demeti olsun. $\mathcal{H}om(\mathcal{E}_j, -) = \mathcal{E}_j^\vee \otimes -$ funktörleri tamdır. Demek ki $T^i$'ler $\mathcal{G}$'ye göre bir delta funktörü oluşturur. Soldan tamlık gereğince $T^0 = \mathcal{H}om(\mathcal{F}, -)$'dir. İnjektif $\mathcal{G}$ ve $i > 0$ için, @lem:sdua-injective lemmasının 3. maddesi gereğince $T^i(\mathcal{G}) = 0$'dır. Demek ki $T^i$ ile $\mathcal{E}xt^i(\mathcal{F}, -)$, $i > 0$ için silinebilirdir ve $i = 0$ için uyuşur; @thm:drvf-universal gereğince izomorfturlar.
:::

## Bir noktanın yakınında iş cebirdir

::: proposition prop:sdua-ext-affine (Afin şemalar üzerinde Ext demetleri) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$A$ bir Noether halkası ve $X = \operatorname{Spec} A$ olsun. $M$ sonlu üreteçli bir $A$-modülü, $N$ herhangi bir $A$-modülü olsun. O zaman $\mathcal{E}xt^i(\widetilde{M}, \widetilde{N})$, her $i \geq 0$ için $\operatorname{Ext}^i_A(M, N)$ $A$-modülünün demetidir.
:::

::: proof
$A$ bir Noether halkası olduğundan $M$'nin, sonlu ranklı serbest modüllerle bir $E_\bullet$ çözülümü vardır. @prop:qcoh-tilde-rules gereğince $E_j$'lerin demetleri $\widetilde{M}$'nin bir çözülümünü oluşturur. $\mathcal{H}om(\widetilde{E_\bullet}, \widetilde{N})$ kompleksi $\widetilde{N}$'nin sonlu kuvvetlerinden oluşur ve $\operatorname{Hom}_A(E_\bullet, N)$ kompleksinin demetidir. Demete geçmek tamdır, dolayısıyla kohomolojiyle değişmelidir. @thm:exto-ext-balance gereğince $\operatorname{Hom}_A(E_\bullet, N)$'nin kohomolojisi $\operatorname{Ext}^i_A(M, N)$'dir. Şimdi @prop:sdua-ext-rules önermesinin 4. maddesini kullanın.
:::

::: corollary cor:sdua-ext-coherent (Koherent demetlerin Ext demetleri) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$X$ yerel Noether bir şema, $\mathcal{F}$, $X$ üzerinde koherent, $\mathcal{G}$ ise kuazi koherent bir demet olsun. O zaman bütün $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$'ler kuazi koherenttir; $\mathcal{G}$ koherent ise koherenttirler. $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$'nin bir $x$ noktasındaki sapı $\operatorname{Ext}^i_{\mathcal{O}_{X, x}}(\mathcal{F}_x, \mathcal{G}_x)$'tir.
:::

::: proof
İddialar yereldir, dolayısıyla $X = \operatorname{Spec} A$, $\mathcal{F} = \widetilde{M}$ ve $\mathcal{G} = \widetilde{N}$ olsun. Birinci iddia @prop:sdua-ext-affine önermesidir. $N$ sonlu üreteçli ise her $\operatorname{Hom}_A(E_j, N)$, dolayısıyla kohomoloji de sonlu üreteçlidir. Bir $\mathfrak{p}$ asal idealinde yerelleştirme tamdır. $E_\bullet$'yi $M_\mathfrak{p}$'nin bir serbest çözülümüne, $\operatorname{Hom}_A(E_j, N)$'yi ise $\operatorname{Hom}_{A_\mathfrak{p}}((E_j)_\mathfrak{p}, N_\mathfrak{p})$'ye dönüştürür.
:::

::: example ex:sdua-ext-point (Bir düzlem üzerinde bir nokta ve bir doğru)
$A = k[x, y]$ olsun. $P$ orijininin halkası $k = A/(x, y)$, denklemi $x = 0$ olan $L$ doğrusunun halkası $A/(x)$'tir. @thm:exto-koszul-regular gereğince $c \mapsto (-yc, xc)$ ve $(a, b) \mapsto xa + yb$ dönüşümleriyle $0 \to A \to A^2 \to A \to 0$ kompleksi $k$'nin bir serbest çözülümüdür. Demek ki $\operatorname{Ext}^i_A(k, N)$ şu kompleksin kohomolojisidir:
$$ N \to N^2 \to N , \qquad u \mapsto (xu, yu) , \quad (v, w) \mapsto xw - yv . $$
$N = k$ için iki dönüşüm de $0$'dır. $N = A/(x) = k[y]$ için dönüşümler $u \mapsto (0, yu)$ ve $(v, w) \mapsto -yv$'dir. $N = A$ için yalnızca ikinci dönüşümün $A/(x, y)$ koçekirdeği $0$ değildir. Ayrıca $0 \to A \xrightarrow{x} A$, $A/(x)$'in bir çözülümüdür. Bu, $k$ üzerinde şu boyutları verir:

| $\dim_k$: | $i = 0$ | $i = 1$ | $i = 2$ |
| --- | --- | --- | --- |
| $\operatorname{Ext}^i_A(k, k)$ | $1$ | $2$ | $1$ |
| $\operatorname{Ext}^i_A(k, A/(x))$ | $0$ | $1$ | $1$ |
| $\operatorname{Ext}^i_A(A/(x), k)$ | $1$ | $1$ | $0$ |
| $\operatorname{Ext}^i_A(k, A)$ | $0$ | $0$ | $1$ |

İkinci ve üçüncü satırlar birbirinin ayna görüntüsüdür. Birinci satır kendisinin ayna görüntüsüdür. Bu, bir düzlem üzerindeki yerel dualitedir; henüz onun için bir sözcüğümüz yoktur.
:::

## Yerelden globale

$\mathcal{H}om(\mathcal{F}, \mathcal{G})$'nin $X$ üzerindeki kesitleri $\operatorname{Hom}_X(\mathcal{F}, \mathcal{G})$'dir. Demek ki $\operatorname{Hom}_X(\mathcal{F}, -)$ iki funktörün bileşkesidir ve türetilmiş funktörleri bu iki adımdan gelir.

::: theorem thm:sdua-local-global (Yerelden globale spektral dizi) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$(X, \mathcal{O}_X)$ bir halkalı uzay, $\mathcal{F}$ ve $\mathcal{G}$ de $\mathcal{O}_X$-modülleri olsun. Şu birinci bölge spektral dizisi vardır:
$$ E_2^{p,q} = H^p(X, \mathcal{E}xt^q(\mathcal{F}, \mathcal{G})) \Rightarrow \operatorname{Ext}^{p+q}_X(\mathcal{F}, \mathcal{G}) , $$ {#eq:sdua-local-global}
Buna **Ext için yerelden globale spektral dizi** (local-to-global spectral sequence for Ext) denir. $\mathcal{G}$'ye göre doğaldır.
:::

::: proof
@thm:grss-grothendieck teoremini, $\mathcal{O}_X$-modüllerinden değişmeli grup demetlerine giden $\mathcal{H}om(\mathcal{F}, -)$ funktörüne ve $\Gamma(X, -)$ funktörüne uygularız. İkisi de soldan tamdır. İnjektif bir $\mathcal{I}$ için @lem:sdua-injective gereğince $\mathcal{H}om(\mathcal{F}, \mathcal{I})$ demeti gevşektir. @thm:drvf-flasque gereğince gevşek demetlerin pozitif derecelerde kohomolojisi yoktur, dolayısıyla injektif nesneler üzerindeki varsayım sağlanır.
:::

$A$ bir Noether halkası, $\mathcal{F}$ koherent ve $\mathcal{G}$ kuazi koherent iken $X = \operatorname{Spec} A$ üzerinde, @thm:cech-affine gereğince yalnızca $p = 0$ sütunu $0$ değildir. Demek ki orada $\operatorname{Ext}^i_X(\widetilde{M}, \widetilde{N}) = \operatorname{Ext}^i_A(M, N)$'dir. Sıradaki örnekler öteki iki uç durumu gösterir.

::: example ex:sdua-ext-plane (Bir projektif düzlem üzerinde noktalar ve doğrular)
$\mathbb{P}^2_k$ üzerinde $P$ rasyonel bir nokta, $L$ bir doğru olsun. Bütün $\mathcal{E}xt^q(k(P), \mathcal{G})$ demetlerinin desteği $P$'dedir ve bunların yüksek kohomolojisi yoktur. Demek ki noktalar için global gruplar @ex:sdua-ext-point örneğinin yerel gruplarıdır: $\operatorname{Ext}^i(k(P), k(P))$ gruplarının boyutları $1, 2, 1$'dir. $P \in L$ için $\operatorname{Ext}^i(k(P), \mathcal{O}_L)$ gruplarının boyutları $0, 1, 1$'dir. $Q$ başka bir nokta ise bütün $\operatorname{Ext}^i(k(P), k(Q))$'lar $0$'dır; $P \notin L$ için bütün $\operatorname{Ext}^i(k(P), \mathcal{O}_L)$'ler de öyledir.

$\operatorname{Ext}^i(\mathcal{O}_L, \mathcal{O}_L)$ için $L$'nin kohomolojisi işe karışır. $0 \to \mathcal{O}(-1) \to \mathcal{O} \to \mathcal{O}_L \to 0$ çözülümü $\mathcal{O}_L \xrightarrow{0} \mathcal{O}_L(1)$ kompleksini verir. Demek ki $\mathcal{E}xt^0 = \mathcal{O}_L$, $\mathcal{E}xt^1 = \mathcal{O}_L(1)$'dir ve ötekiler $0$'dır. $L \cong \mathbb{P}^1$ üzerinde iki demet için de $H^1$ sıfır olduğundan $\operatorname{Ext}^i(\mathcal{O}_L, \mathcal{O}_L)$ gruplarının boyutları $1, 2, 0$'dır. $2$ sayısı, düzlemdeki bir doğrunun parametrelerinin sayısıdır.
:::

Büyük bir burgudan sonra kohomoloji ortadan kalkar ve o zaman global gruplar, yerel olanların kesitleridir (@fig:sdua-local-global).

::: proposition prop:sdua-ext-twist (Büyük bir burgudan sonra Ext) {lean="none: not in Mathlib for sheaves of modules at the pinned version"}
$A$ bir Noether halkası, $X$, $\mathbb{P}^N_A$'nın bir kapalı alt şeması, $\mathcal{F}$ ve $\mathcal{G}$ de $X$ üzerinde koherent demetler olsun. Her $i \geq 0$ için öyle bir $m_0$ tam sayısı vardır ki her $m \geq m_0$ için şu geçerlidir:
$$ \operatorname{Ext}^i_X(\mathcal{F}(-m), \mathcal{G}) \cong \operatorname{Ext}^i_X(\mathcal{F}, \mathcal{G}(m)) \cong H^0\bigl(X, \mathcal{E}xt^i(\mathcal{F}, \mathcal{G})(m)\bigr) . $$ {#eq:sdua-ext-twist}
:::

::: proof
Birinci izomorfizma, $\mathcal{L} = \mathcal{O}_X(-m)$ ile @prop:sdua-ext-rules önermesinin 3. maddesidir. Aynı madde $\mathcal{E}xt^q(\mathcal{F}, \mathcal{G}(m)) \cong \mathcal{E}xt^q(\mathcal{F}, \mathcal{G})(m)$'yi verir. @cor:sdua-ext-coherent gereğince $\mathcal{E}xt^q(\mathcal{F}, \mathcal{G})$ demetleri koherenttir. Bunlardan $q \leq i$ olanlar sonlu sayıdadır. Demek ki @thm:sfin-serre gereğince, $p > 0$, $q \leq i$ ve $m \geq m_0$ için $H^p(X, \mathcal{E}xt^q(\mathcal{F}, \mathcal{G})(m)) = 0$ olacak biçimde bir $m_0$ vardır. $\mathcal{F}$ ve $\mathcal{G}(m)$'nin spektral dizisinde $p + q = i$ olan ve $0$'dan farklı olabilecek biricik terim $E_2^{0,i}$'dir. $r \geq 2$ olan bir $d_r$ diferansiyeli $E_r^{0,i}$'den, $0$ olan $E_r^{r, i-r+1}$'e gider; $p = 0$ sütununa ise hiçbiri varmaz. Demek ki $E_2^{0,i} = \operatorname{Ext}^i_X(\mathcal{F}, \mathcal{G}(m))$'dir.
:::

::: figure fig:sdua-local-global {fig=g14-sdua-local-global width=0.95}
$\mathcal{F}$ ve $\mathcal{G}(m)$ için yerelden globale spektral dizinin $E_2$ sayfası. Solda: genel bir $m$. Sağda: büyük bir $m$. $q \leq i$ satırlarında yalnızca $p = 0$ sütunu kalır ve $(0, i)$ yerinden çıkan diferansiyel $0$'a gider.
:::

$m_0$ tam sayısı $\mathcal{F}$, $\mathcal{G}$ ve $i$'ye bağlıdır. $\mathcal{E}xt^q(\mathcal{F}, \mathcal{G})$ demetleri bütün büyük $q$'lar için $0$ ise bütün $i$'ler için ortak bir $m_0$ yeter.

::: example ex:sdua-ext-extension (Yapı demetinin kanonik demetle genişlemeleri)
$\mathbb{P}^1_k$ üzerinde $\omega = \mathcal{O}(-2)$ ve $\operatorname{Ext}^1(\mathcal{O}, \omega) = H^1(\mathbb{P}^1, \omega) \cong k$'dir. @thm:exto-extensions gereğince, $k^\times$'te bir çarpan farkıyla, parçalanmayan tam olarak bir $0 \to \omega \to \mathcal{E} \to \mathcal{O} \to 0$ genişlemesi vardır. Onu tanıyoruz: $\mathcal{O}(1)$'in $x_0, x_1$ kesitleri şu tam diziyi verir:
$$ 0 \to \mathcal{O}(-2) \xrightarrow{(-x_1, x_0)} \mathcal{O}(-1)^2 \xrightarrow{(x_0, x_1)} \mathcal{O} \to 0 . $$
Bu dizi parçalanmaz, çünkü $H^0(\mathcal{O}(-1)^2) = 0$ ve $H^0(\mathcal{O}) = k$'dir. Kısım 5.8'de her pürüzsüz projektif eğri üzerinde böyle bir genişleme buluruz.
:::

::: check chk:sdua-ext

1. $Q \in \mathbb{P}^1$ rasyonel bir nokta olsun. Bütün $i$'ler için $\mathcal{E}xt^i(k(Q), \mathcal{O})$'yu, sonra bütün $m$'ler için $\operatorname{Ext}^i(k(Q), \mathcal{O}(m))$'yi bulun. Burgu neden hiçbir şeyi değiştirmez?
2. $L$ ve $L'$, $\mathbb{P}^2_k$'de farklı iki doğru olsun. $\operatorname{Ext}^i(\mathcal{O}_L, \mathcal{O}_{L'})$'nin boyutlarını bulun.
3. $X = \mathbb{P}^1_k$, $\mathcal{F} = \mathcal{G} = \mathcal{O}$ ve $i = 1$ için @prop:sdua-ext-twist önermesindeki en küçük $m_0$'ı bulun.
:::

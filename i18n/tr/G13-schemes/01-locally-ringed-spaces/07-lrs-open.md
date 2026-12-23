---
title: "Açık parçalar ve uzayların yapıştırılması"
source: content/G13-schemes/01-locally-ringed-spaces/07-lrs-open.md
source_hash: "0125a56b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Açık alt uzaylar

$X$ bir yerel halkalı uzay ve $U \subseteq X$ bir açık küme olsun. O zaman $(U, \mathcal{O}_X|_U)$, $U$'nun noktalarında aynı saplara sahip bir yerel halkalı uzaydır. Ona $X$'in bir *açık alt uzayı* deriz. $j : U \to X$ içermesi bir morfizmadır: $j^\flat$, $\mathcal{O}_X(V) \to \mathcal{O}_X(V \cap U)$ kısıtlamasıdır ve saplar üzerinde birim dönüşümdür. Bir $f : X \to Y$ morfizmasıyla $f \circ j$ bileşkesi için $f|_U$ yazarız.

$f(X)$'i bir $V \subseteq Y$ açık kümesinin içinde olan bir $f : X \to Y$ morfizması, bir $X \to V$ morfizmasıyla aynı şeydir. Gerçekten, her açık $W \subseteq Y$ için $f^{-1}(W) = f^{-1}(W \cap V)$'dir, dolayısıyla $f^\flat_W$, $W \cap V$'ye kısıtlamanın ardından $f^\flat_{W \cap V}$'dir.

::: proposition prop:lrs-glue-morphisms (Uzayların morfizmaları yapışır) {lean="none: the proof is long and is left to a later pass"}
$X = \bigcup_i U_i$ bir yerel halkalı uzayın bir açık örtüsü ve $Y$ bir yerel halkalı uzay olsun. $f_i : U_i \to Y$, bütün $i, j$ için $U_i \cap U_j$ üzerinde $f_i = f_j$ olan morfizmalar olsun. O zaman bütün $i$'ler için $f|_{U_i} = f_i$ olan yalnız bir $f : X \to Y$ morfizması vardır.
:::

::: proof
$f_i$ dönüşümleri tek bir $f : X \to Y$ dönüşümü verir. Süreklidir, çünkü $f^{-1}(V)$, $f_i^{-1}(V)$ açık kümelerinin birleşimidir. $h \in \mathcal{O}_Y(V)$ olsun. $f^{-1}(V) \cap U_i$ kümeleri üzerindeki $f_i^\flat(h)$ fonksiyonları ortak kısımlarda uyuşur. Demek ki $f^{-1}(V)$ üzerinde bunların hepsine kısıtlanan yalnız bir $f^\flat(h)$ fonksiyonu vardır. Mümkün olan biricik seçim budur ve kısıtlamalarla değişmeli olan halka homomorfizmaları verir. $x \in U_i$'de $f^\flat_x = (f_i^\flat)_x$'tir; bu, yerel bir homomorfizmadır.
:::

Demek ki sabit tutulan bir $Y$ için $U \mapsto \{\text{şu türden morfizmalar: } U \to Y\}$ kuralı, $X$ üzerinde bir küme demetidir.

## Uzayları yapıştırma

*Yerel halkalı uzaylar için yapıştırma verisi* şunlardan oluşur:

- bir $I$ indis kümesindeki her $i$ için bir $X_i$ yerel halkalı uzayı,
- her $(i, j)$ ikilisi için, $U_{ii} = X_i$ olmak üzere, bir $U_{ij} \subseteq X_i$ açık alt kümesi,
- her ikili için, yerel halkalı uzayların bir $\varphi_{ij} : U_{ij} \to U_{ji}$ izomorfizması.

Bunlar, bütün $i, j, l \in I$ için şunu sağlamalıdır:
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{ve} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ şu küme üzerinde: } U_{ij} \cap U_{il} . $$ {#eq:lrs-space-cocycle}
Demetlerdeki gibi, ikinci koşul $\varphi_{ii} = \mathrm{id}$ ve $\varphi_{ji} = \varphi_{ij}^{-1}$ verir. Birinci koşul, sağ taraftaki bileşkeyi tanımlı kılar.

::: theorem thm:lrs-glue-spaces (Yerel halkalı uzayların yapıştırılması) {lean="none: the statement uses the gluing of locally ringed spaces, which this library has not stated yet"}
@eq:lrs-space-cocycle koşulunu sağlayan bir $(X_i, U_{ij}, \varphi_{ij})$ yapıştırma verisi verilsin.

1. Bir $X$ yerel halkalı uzayı ve şu özellikleri taşıyan $\psi_i : X_i \to X$ morfizmaları vardır: $\psi_i$, $X_i$'den $X$'in bir açık alt uzayına bir izomorfizmadır, $\psi_i(X_i)$ kümeleri $X$'i örter, $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$'dir ve $U_{ij}$ üzerinde $\psi_i = \psi_j \circ \varphi_{ij}$'dir.
2. $Y$ bir yerel halkalı uzay ve $f_i : X_i \to Y$, bütün $i, j$ için $U_{ij}$ üzerinde $f_i = f_j \circ \varphi_{ij}$ olan morfizmalar olsun. Bütün $i$'ler için $f \circ \psi_i = f_i$ olan yalnız bir $f : X \to Y$ morfizması vardır.
3. $\psi_i$'lerle birlikte $X$ uzayı, $\psi_i$'lere uyan biricik bir izomorfizma farkıyla biriciktir.
:::

::: proof
*Küme.* $X_i$'lerin ayrık birleşimi üzerinde, $x \in U_{ij}$ ve $y = \varphi_{ij}(x)$ ise $x \in X_i$, $y \in X_j$'ye denk olsun. Bu bağıntı yansımalı ve simetriktir, çünkü $\varphi_{ii} = \mathrm{id}$ ve $\varphi_{ji} = \varphi_{ij}^{-1}$'dir. Geçişme için $y = \varphi_{ij}(x)$ ve $z = \varphi_{jl}(y)$ olsun. O zaman $y \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$'dir. $\varphi_{ij}$ birebir olduğundan $x \in U_{il}$ ve $\varphi_{il}(x) = \varphi_{jl}(\varphi_{ij}(x)) = z$'dir. $X$ sınıfların kümesi olsun ve $\psi_i : X_i \to X$, $x$'i sınıfına göndersin.

$\psi_i$ dönüşümü birebirdir, çünkü $\varphi_{ii}$ birim dönüşümdür. Görüntüler $X$'i örter. Bir sınıf, ancak ve ancak $U_{ij}$'de bir temsilcisi varsa hem $\psi_i(X_i)$'de hem $\psi_j(X_j)$'dedir ve $U_{ij}$ üzerinde $\psi_i = \psi_j \circ \varphi_{ij}$'dir.

*Topoloji.* Bütün $i$'ler için $\psi_i^{-1}(W)$, $X_i$'de açık ise $W \subseteq X$'e açık diyelim. Bu bir topolojidir ve $\psi_i$'ler süreklidir. Bir $V \subseteq X_i$ açık kümesi için $\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$ kümesi, her $j$ için $U_{ji}$'de, dolayısıyla $X_j$'de açıktır. Demek ki $\psi_i(V)$, $X$'te açıktır. Bu yüzden $\psi_i$, $X_i$'den $X_i' = \psi_i(X_i)$ açık kümesine bir homeomorfizmadır.

*Demet.* $X_i'$ üzerinde $\mathcal{O}_i = (\psi_i)_\ast \mathcal{O}_{X_i}$ halka demeti vardır. $X_i' \cap X_j'$ üzerinde, fonksiyonların $\varphi_{ij}$ boyunca geri çekmesi, halka demetlerinin bir $\theta_{ji} : \mathcal{O}_j \to \mathcal{O}_i$ izomorfizmasıdır. Geri çekme bir bileşkenin sırasını ters çevirir. Demek ki $\varphi_{il} = \varphi_{jl} \circ \varphi_{ij}$, $X_i' \cap X_j' \cap X_l'$ üzerinde $\theta_{li} = \theta_{ji} \circ \theta_{lj}$ verir. Bu, $\mathcal{O}_i$ demetleri için @eq:lrs-cocycle koçevrim koşuludur. @thm:lrs-glue-sheaves gereğince $X$ üzerinde bir $\mathcal{O}_X$ halka demeti ve $\theta_{ji}$'lerle uyumlu $\mathcal{O}_X|_{X_i'} \cong \mathcal{O}_i$ izomorfizmaları vardır. Demek ki $\psi_i$, $X_i$'den $X_i'$'ye halkalı uzayların bir izomorfizmasıdır ve $\psi_i = \psi_j \circ \varphi_{ij}$, morfizmaların bir eşitliği olarak geçerlidir. $\mathcal{O}_X$'in her sapı, bir $\mathcal{O}_{X_i}$'nin bir sapına izomorftur, dolayısıyla bir yerel halkadır.

*Morfizmalar.* İkinci maddede $f_i \circ \psi_i^{-1} : X_i' \to Y$ morfizmaları ortak kısımlarda uyuşur, çünkü $f_i = f_j \circ \varphi_{ij}$'dir. @prop:lrs-glue-morphisms gereğince yalnız bir $f$'ye yapışırlar. Bu yalnızca birinci maddedeki özellikleri kullandı. Demek ki bu özellikleri taşıyan başka bir $X'$ uzayı için, $X_i$'lerden gelen dönüşümlere uyan biricik $X \to X'$ ve $X' \to X$ morfizmaları vardır. Bileşkeler de bu dönüşümlere uyar, dolayısıyla birim dönüşümlerdir.
:::

@fig:lrs-glue iki parça durumunu gösterir. Orada @eq:lrs-space-cocycle, $\varphi_{21} = \varphi_{12}^{-1}$'den çıkar.

::: figure fig:lrs-glue {fig=g13-lrs-glue width=0.95}
İzomorf açık parçaları olan iki yerel halkalı uzay ve yapıştırılmış $X$ uzayı. $X$ üzerindeki bir fonksiyon, $U_{12}$ üzerinde $a = \varphi_{12}^\flat(b)$ olmak üzere, $X_1$ üzerindeki bir $a$ ve $X_2$ üzerindeki bir $b$ fonksiyonunun ikilisidir.
:::

## Tek bir açık nokta boyunca iki yapıştırma

::: example ex:lrs-disjoint-union (Ayrık birleşim)
$i \ne j$ olan bütün $U_{ij}$'ler boş ise $X$, $X_i$'lerin *ayrık birleşimidir* ve $\Gamma(X, \mathcal{O}_X) = \prod_i \Gamma(X_i, \mathcal{O}_{X_i})$'dir. $(\{\ast\}, k)$ noktasının iki kopyası, iki noktalı sonlu kümeyi ve $k \times k$ halkasını verir.
:::

::: example ex:lrs-two-gluings (Üç nokta, iki uzay)
$X_1 = \{s_1, \eta_1\}$, $t = 0$'da tanımlı olan rasyonel fonksiyonların $R_1 \subseteq k(t)$ halkası için @ex:lrs-two-point uzayı olsun. $X_2 = \{s_2, \eta_2\}$, $R_2 \subseteq k(u)$ ve $u = 0$ ile ikinci bir kopya olsun. Açık parçalar $U_{12} = \{\eta_1\}$ ve $U_{21} = \{\eta_2\}$'dir. Aralarındaki bir izomorfizma, cisimlerin bir $k(u) \to k(t)$ izomorfizmasıdır. Aşağıdaki iki durumda da yapıştırılmış uzayın $s_1$, $s_2$ olmak üzere iki kapalı noktası ve tek bir $\eta$ açık noktası vardır.

1. *$u \mapsto t$ alın.* Bir global fonksiyon, $k(t)$'de $a = b$ olan bir $(a, b)$ ikilisidir. Demek ki $\Gamma(X, \mathcal{O}_X) = R_1$'dir ve her fonksiyonun $s_1$'deki ve $s_2$'deki değeri aynıdır.
2. *$u \mapsto 1/t$ alın.* Bir global fonksiyon, $t = 0$'da tanımlı olan ve $a(1/u)$'su $u = 0$'da tanımlı olan bir $a(t)$ rasyonel fonksiyonudur. Örneğin $1/(1 + t)$'nin $s_1$'deki değeri $1$, $s_2$'deki değeri $0$'dır.

İki uzayın topolojik uzayları homeomorf, sapları izomorftur. Ama izomorf değildirler, çünkü bir global fonksiyon iki kapalı noktada $1$ ve $0$ değerlerini yalnızca ikincisinde alabilir. Bölüm 3 doğruları aynı iki yolla, iki orijinli doğruya ve projektif doğruya yapıştırır.
:::

::: check chk:lrs-open
1. @thm:lrs-glue-spaces ispatında, her $U_{ij}$'nin $X_i$'de açık olduğunu nerede kullanıyoruz?
2. $X$, $X_1$ ve $X_2$'den $U_{12} \cong U_{21}$ boyunca yapıştırılmış olsun. $\Gamma(X, \mathcal{O}_X)$'i, değişmeli grupların bir homomorfizmasının çekirdeği olarak yazın.
3. Her biri $\mathbb{C}$ halkasını taşıyan bir nokta olan $X_1 = X_2 = X_3$ parçalarını ve bütün $i, j$ için $U_{ij} = X_i$ alın. $\varphi_{12}^\flat$ ve $\varphi_{23}^\flat$ karmaşık eşlenik alma olsun. $\varphi_{13}^\flat$ ne olmalıdır?
:::

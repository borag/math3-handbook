---
title: "Projektif morfizmalar"
source: content/G13-schemes/07-proj/06-prj-projective.md
source_hash: "13a01019"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve dönüm noktası

::: definition def:prj-projective (Projektif morfizma) {lean="none: the definition uses projective space over a ring as a scheme, which Mathlib does not have"}
Bir $f : X \to S$ morfizması, bir $n \ge 0$ için, bir $i$ kapalı daldırması ve $\pi$ izdüşümüyle bir
$$ X \xrightarrow{\ i\ } \mathbb{P}^n_S \xrightarrow{\ \pi\ } S $$ {#eq:prj-factor}
bileşkesi ise ona **projektif morfizma** (projective morphism) denir. O zaman $X$'in *$S$ üzerinde projektif* olduğunu söyleriz. $S = \operatorname{Spec} A$ için “$A$ üzerinde projektif” deriz.
:::

@fig:prj-factor içindeki gibi, $i$, $X$ üzerinde koordinatlar verir. Tanım yalnızca böyle bir $i$'nin var olmasını ister. $i$ verinin bir parçası değildir.

::: figure fig:prj-factor {fig=g13-prj-factor width=0.95}
Bir projektif morfizma. $X$ şeması $\mathbb{P}^n_S$'nin kapalı bir parçasıdır, $f$ ise izdüşümdür. $X$'in bir $s$ noktası üzerindeki lifi, $\kappa(s)$ üzerindeki projektif uzayın bir kapalı alt şemasıdır.
:::

::: theorem thm:prj-projective-proper (Projektif morfizmalar hastır) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
Her projektif morfizma hastır.
:::

::: proof
$i$ kapalı daldırması hastır (@prop:vlc-finite-proper) ve $\pi$ hastır (@thm:prj-space-proper). Has morfizmaların bileşkeleri hastır (@prop:vlc-proper-rules).
:::

Bu, cildin birinci yarısının ana sonucudur. Birçok has morfizma verir ve test, homojen denklemler bulmaktır. @prop:vlc-image gereğince $S$ üzerinde projektif bir şemadan $S$ üzerinde ayrılmış bir şemaya giden her morfizmanın görüntüsü kapalıdır.

::: corollary cor:prj-projective-affine (Bir halka üzerinde projektif şemalar) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
$S_0$ üzerinde derecesi $1$ olan sonlu sayıda elemanın ürettiği ve $A \to S_0$'ın örten olduğu $S_\bullet$ dereceli $A$-cebirlerini ele alın. $A$ üzerindeki bir $X$ şeması, ancak ve ancak bunların biri için $X \cong \operatorname{Proj} S_\bullet$ ise $A$ üzerinde projektiftir.
:::

::: proof
@thm:prj-saturation gereğince $\mathbb{P}^n_A$'nın her kapalı alt şeması, bir $I$ homojen ideali için $\operatorname{Proj} A[x_0, \dots, x_n]/I$'dır. Tersine, derecesi $1$ olan $s_0, \dots, s_n$, $S_\bullet$'yi $S_0$ üzerinde üretsin. $x_i \mapsto s_i$ olan $A[x_0, \dots, x_n] \to S_\bullet$ homomorfizması örtendir ve @prop:prj-maps $\mathbb{P}^n_A$'ya bir kapalı daldırma verir.
:::

::: remark rem:prj-wider (Daha geniş bir tanım)
Grothendieck, $\mathbb{P}^n_S$'nin yerinde, $S$ üzerindeki sonlu tipli kuazi koherent demetlerin projektif lif demetlerine izin verir [@grothendieck1961a, Tanım 5.5.2]. Afin $S$ için iki tanım aynıdır [@grothendieck1961a, Açıklama 5.5.4]. Genelde onun sınıfı daha geniştir. Başka bir kitaptan bir teorem kullandığınızda tanıma bakın.
:::

## Segre gömmesi

İki projektif uzayın bir çarpımı genel olarak bir projektif uzay değildir. Ama daha büyük birinin bir kapalı alt şemasıdır. $N = (m + 1)(n + 1) - 1$ olsun ve $0 \le i \le m$ ve $0 \le j \le n$ olan $z_{ij}$'ler $\mathbb{P}^N$ üzerindeki koordinatlar olsun.

::: proposition prop:prj-segre (Segre gömmesi ve projektif morfizmalar için kurallar) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
$S$ bir şema olsun.

1. $\big( (x_i), (y_j) \big) \mapsto (x_iy_j)$ kuralı bir $\sigma : \mathbb{P}^m_S \times_S \mathbb{P}^n_S \to \mathbb{P}^N_S$ kapalı daldırması tanımlar. Görüntüsü, denklemleri şunlar olan kapalı alt şemadır:
$$ z_{ij}z_{kl} = z_{il}z_{kj} \qquad (0 \le i, k \le m, \ 0 \le j, l \le n) . $$ {#eq:prj-segre}
2. Bir projektif morfizmanın bir taban değişimi projektiftir.
3. İki projektif morfizmanın bir bileşkesi projektiftir.
:::

::: proof
1. Kapalı daldırmalar taban değişimi altında korunur, denklemler de öyle. Demek ki $S = \operatorname{Spec}\mathbb{Z}$ olsun. $U_i$, $V_j$ ve $W_{ij}$, $x_i \ne 0$, $y_j \ne 0$ ve $z_{ij} \ne 0$ parçaları olsun. $U_i \times V_j$ çarpımı afindir ve $B_{ij}$ halkası, $k \ne i$ olan $x_k/x_i$'lerin ve $l \ne j$ olan $y_l/y_j$'lerin polinom halkasıdır. Bu parça üzerinde bütün $(x_k/x_i)(y_l/y_j)$'lerin vektörünün bir bileşeni $1$'dir, dolayısıyla $\mathbb{P}^N$'ye bir morfizma verir (@lem:schm-vector-map). İki parçanın kesişimi üzerinde iki vektör bir tersinir eleman çarpanı farkıyla aynıdır. Demek ki morfizmalar $\sigma$'ya yapışır.

$U_k \times V_l$ üzerinde $W_{ij}$'nin ters görüntüsü, $(x_i/x_k)(y_j/y_l)$'nin tersinir olduğu kümedir ve bu, $U_i \times V_j$'deki parçadır. Bu yüzden $\sigma^{-1}(W_{ij}) = U_i \times V_j$'dir ve orada $\sigma$ şununla verilir:
$$ \mathbb{Z}\Big[ \frac{z_{kl}}{z_{ij}} \Big] \to B_{ij} , \qquad \frac{z_{kl}}{z_{ij}} \mapsto \frac{x_k}{x_i} \cdot \frac{y_l}{y_j} . $$ {#eq:prj-segre-pieces}
Bu örtendir: $l = j$ ya da $k = i$ alın. Demek ki $\sigma$ her $W_{ij}$ üzerinde bir kapalı daldırmadır, dolayısıyla bir kapalı daldırmadır. @eq:prj-segre denklemleri $z_{ij} = x_iy_j$ için doğrudur. $W_{ij}$ üzerinde $z_{kl}/z_{ij} = (z_{kj}/z_{ij})(z_{il}/z_{ij})$'yi verirler. Bu bağıntılar modülünde soldaki halka $z_{kj}/z_{ij}$'ler ve $z_{il}/z_{ij}$'ler ile üretilir ve bunlar $B_{ij}$'nin bağımsız değişkenlerine gider. Demek ki denklemler çekirdeği üretir.

2. $S' \to S$ için @eq:prj-factor bileşkesinin taban değişimi, solda bir kapalı daldırmayla, $X \times_S S' \to \mathbb{P}^n_{S'} \to S'$'dür (@prop:fpr-immersions).

3. $X \to Y$ bir $X \to \mathbb{P}^m_Y$ kapalı daldırması üzerinden, $Y \to S$ ise bir $Y \to \mathbb{P}^n_S$ kapalı daldırması üzerinden çarpanlansın. $\mathbb{P}^m_Y = \mathbb{P}^m_S \times_S Y$'dir. Bu, şu kapalı daldırmaları verir:
$$ X \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S . $$ {#eq:prj-composition}
Bunların bileşkesi $S$ üzerinde bir kapalı daldırmadır.
:::

Varyeteler için 1. madde @prop:mrat-segre önermesidir. Yeni olan, denklemlerin her taban üzerinde, dolayısıyla örneğin her asal modülünde doğru denklemler olmasıdır. @exr:prj-product aynı gömmeyi bir $X \times_S Y$ çarpımı için kullanır.

::: example ex:prj-diagonal (Doğrunun köşegeni)
$m = n = 1$ olsun. Segre gömmesi $\mathbb{P}^1_S \times_S \mathbb{P}^1_S$'yi $\mathbb{P}^3_S$'deki $z_{00}z_{11} = z_{01}z_{10}$ kuadriği yapar. Köşegenin denklemi $x_0y_1 = x_1y_0$'dır. $U_0 \times V_0$ üzerinde bu $x_1/x_0 = y_1/y_0$'ı, $U_0 \times V_1$ üzerinde ise $(x_1/x_0)(y_0/y_1) = 1$'i söyler. $z_{ij}$ koordinatlarında denklem $z_{01} = z_{10}$'dır. Demek ki köşegen kuadriğin bir düzlem kesitidir. $z_{00}z_{11} = z_{01}^2$ koniğidir ve $(x_0 : x_1)$, $(x_0^2 : x_0x_1 : x_1^2)$'ye gider.
:::

::: check chk:prj-projective
1. $S \ne \emptyset$ için $\mathbb{A}^1_S \to S$ neden projektif değildir? Tanımı değil, bir sonucu kullanın.
2. Tekrarları ve $0 = 0$'ı dışarıda bırakırsak, $m = 1$ ve $n = 2$ için kaç @eq:prj-segre denklemi vardır?
3. $X$, $S$ üzerinde projektif ve $Z$, $X$'in bir kapalı alt şeması olsun. $Z$, $S$ üzerinde projektif midir?
4. $\deg x = 0$ ve $\deg y = 1$ olan $S_\bullet = k[x][y]$ halkası $S_0$ üzerinde $1$ derecesinde üretilir. $\operatorname{Proj} S_\bullet$, $k$ üzerinde projektif midir?
:::

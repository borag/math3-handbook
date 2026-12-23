---
title: "Demetleri bir dönüşüm boyunca taşıma"
source: content/G13-schemes/01-locally-ringed-spaces/04-lrs-images.md
source_hash: "9cad64f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Direkt ve ters görüntüler

$f : X \to Y$ sürekli olsun. $X$ üzerindeki bir $\mathcal{F}$ demetinin direkt görüntüsü (@def:shv-images), $Y$ üzerindeki, şöyle verilen $f_\ast \mathcal{F}$ demetidir:
$$ (f_\ast \mathcal{F})(V) = \mathcal{F}(f^{-1}(V)) . $$
$Y$ üzerindeki bir $\mathcal{G}$ demetinin $f^{-1}\mathcal{G}$ ters görüntüsü, $U \mapsto \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$ ön demetinin demetleştirmesidir. Direkt görüntü değişmeli grup ya da halka yapısını korur. Ters görüntü de korur, çünkü filtreli kolimitler ve demetleştirme korur.

Direkt görüntü kesitler üzerinde, ters görüntü ise saplar üzerinde kolaydır: @eq:shv-inverse-stalk gereğince $\mathcal{G}$'de doğal olan şu izomorfizma vardır:
$$ (f^{-1}\mathcal{G})_x \cong \mathcal{G}_{f(x)} \quad \text{şunlar için: } x \in X . $$ {#eq:lrs-pullback-stalk}
Ters görüntü, görüntü noktasındaki sapın bir kopyasını taşır (@fig:lrs-stalks).

::: figure fig:lrs-stalks {fig=g13-lrs-stalks width=0.9}
$X$ doğrusundan $Y$ doğrusuna giden $f(x) = x^2$ dönüşümü. $f^{-1}\mathcal{G}$'nin $x$'teki ve $-x$'teki sapı, $\mathcal{G}$'nin $x^2$'deki sapıdır. Öteki yönde, $f_\ast\mathcal{F}$'nin $V$ aralığı üzerindeki bir kesiti, $\mathcal{F}$'nin $f^{-1}(V)$'nin iki aralığı üzerindeki bir kesitidir.
:::

İki funktör eşleniktir (@thm:shv-image-adjunction): $Y$ üzerindeki bir $\beta : \mathcal{G} \to f_\ast\mathcal{F}$ morfizması, $X$ üzerindeki bir $f^{-1}\mathcal{G} \to \mathcal{F}$ morfizmasıyla aynı şeydir. Saplar üzerinde şu dönüşümü elde ederiz. $x \in X$ ve $f(x) \in V$ olmak üzere $t \in \mathcal{G}(V)$ olsun. $\beta(t)$ kesiti $\mathcal{F}(f^{-1}(V))$'dedir ve $x \in f^{-1}(V)$'dir. Şunu koyun:
$$ \beta_x : \mathcal{G}_{f(x)} \to \mathcal{F}_x , \qquad \beta_x(t_{f(x)}) = \beta(t)_x . $$ {#eq:lrs-stalk-map}
İki kesit $f(x)$ çevresindeki bir $V'$ açık kümesi üzerinde uyuşuyorsa görüntüleri $f^{-1}(V')$ üzerinde uyuşur, dolayısıyla $\beta_x$ iyi tanımlıdır. $\beta_x$ dönüşümleri $\beta(t)$ kesitlerinin bütün filizlerini belirler, dolayısıyla $\beta$'yı belirler.

## Direkt görüntü örnekleri

::: example ex:lrs-skyscraper (Bir direkt görüntü olarak gökdelen demeti)
$i : \{x\} \to X$, bir noktanın içermesi olsun. Bir $A$ değişmeli grubu $\{x\}$ üzerinde bir demettir ve $(i_\ast A)(U)$, $x \in U$ ise $A$, $x \notin U$ ise $0$'dır. Bu, @def:shv-skyscraper tanımındaki gökdelen demetidir. $y$'deki sapı, $y$ çevresindeki her açık küme $x$'i içeriyorsa, yani $y$, $\{x\}$'in kapanışında ise $A$'dır. Aksi hâlde $0$'dır. $\{x\}$ kapalı ise sap $x$'te $A$, başka yerlerde $0$'dır. $x$ kapalı değilse ad yanıltıcıdır: @ex:lrs-two-point örneğinin $\{s, \eta\}$ uzayı üzerinde, $\eta$'daki gökdelen demetinin sapı iki noktada da $A$'dır.
:::

::: example ex:lrs-square-map (İki yaprak, bir yaprak, hiç yaprak)
$f : \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$ olsun. $f_\ast\underline{\mathbb{Z}}$'nin $y$'deki saplarını, $y$ çevresindeki küçük $V$ aralıklarıyla buluruz.

- $y > 0$ için $V$'nin ters görüntüsü iki aralıktır, dolayısıyla sap $\mathbb{Z}^2$'dir.
- $y = 0$ için $(-r^2, r^2)$'nin ters görüntüsü yalnız bir aralıktır, $(-r, r)$'dir, dolayısıyla sap $\mathbb{Z}$'dir.
- $y < 0$ için ters görüntü boştur, dolayısıyla sap $0$'dır.

$\mathbb{Z}$'nin kopyalarının sayısı, iki noktanın birleştiği $y = 0$'da sıçrar. @ex:lrs-parabola örneğinde bir halka bu yerde $2$ sayısını tuttu.
:::

## Tamlık

::: proposition prop:lrs-exact (Görüntüler ve tam diziler) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ sürekli olsun.

1. $f^{-1}$ funktörü değişmeli grup demetleri üzerinde iki yandan tamdır: $Y$ üzerindeki demetlerin bir tam dizisini $X$ üzerinde bir tam diziye gönderir.
2. $f_\ast$ funktörü soldan tamdır: $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$, $X$ üzerinde tam ise $0 \to f_\ast\mathcal{F}' \to f_\ast\mathcal{F} \to f_\ast\mathcal{F}''$, $Y$ üzerinde tamdır. Özel olarak $\Gamma(X, -)$ soldan tamdır.
3. $f$, $X$'ten $Y$'nin kapalı bir alt kümesine bir homeomorfizma ise $f_\ast$ iki yandan tamdır. $f_\ast\mathcal{F}$'nin sapı $f(x)$'te $\mathcal{F}_x$'tir, $f(X)$'in dışındaki noktalarda ise $0$'dır.
:::

::: proof
Değişmeli grup demetlerinin bir dizisi, ancak ve ancak her sap üzerinde tam ise tamdır (@thm:shv-abelian).

1. @eq:lrs-pullback-stalk gereğince $f^{-1}\mathcal{G}' \to f^{-1}\mathcal{G} \to f^{-1}\mathcal{G}''$'nün $x$'teki saplarının dizisi $\mathcal{G}'_{f(x)} \to \mathcal{G}_{f(x)} \to \mathcal{G}''_{f(x)}$'tir; bu tamdır.
2. Bir demet morfizmasının çekirdeğinin kesitleri, her açık küme üzerindeki çekirdeklerdir (@thm:shv-abelian). Demek ki $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$'nün tamlığı, her açık $U \subseteq X$ için $0 \to \mathcal{F}'(U) \to \mathcal{F}(U) \to \mathcal{F}''(U)$'nun tam olduğunu söyler. $U = f^{-1}(V)$ kümeleri $f_\ast$ için iddiayı verir. $\Gamma(X, -)$ için $Y$ bir nokta olsun.
3. $X$'in $Y$'nin kapalı bir alt kümesi olduğunu varsayabiliriz. $y \notin X$ ise $V = Y \setminus X$, $y$ çevresinde $f_\ast\mathcal{F}(V) = \mathcal{F}(\varnothing) = 0$ olan bir açık kümedir. Demek ki $y$'deki sap $0$'dır. $y \in X$ ise $X$'te $y$ çevresindeki açık kümeler, $Y$'de $y$ çevresinde açık olan $V$'ler için $V \cap X$ kümeleridir ve $f_\ast\mathcal{F}(V) = \mathcal{F}(V \cap X)$'tir. Demek ki sap $\mathcal{F}_y$'dir. Bu yüzden bir tam dizi her sap üzerinde tam kalır.
:::

::: example ex:lrs-not-exact (Tam olmayan bir direkt görüntü)
$X = \mathbb{C} \setminus \{0\}$ ve $f$, $X$'ten bir noktaya giden dönüşüm olsun. O zaman $f_\ast\mathcal{F}$, $\Gamma(X, \mathcal{F})$ grubudur. @prop:shv-exponential gereğince $g \mapsto \exp \circ g$ dönüşümüyle
$$ 0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0 $$
dizisi $X$ üzerinde tamdır. $f_\ast$'tan sonra son dönüşüm örten değildir, çünkü $z$ fonksiyonunun $X$ üzerinde sürekli bir logaritması yoktur.
:::

@exr:lrs-flasque, $\mathcal{F}'$ üzerinde, son dönüşümün örten kalmasını sağlayan bir koşul verir.

::: check chk:lrs-images
1. $j : U \to X$, bir açık kümenin içermesi olsun. $j^{-1}\mathcal{F}$'nin sapları nelerdir? $X = \mathbb{R}$'de $U = \mathbb{R} \setminus \{0\}$ için $j_\ast\underline{\mathbb{Z}}$'nin $0$'daki sapı nedir?
2. $f$, $y \in Y$ kapalı noktasına giden bir sabit dönüşüm olsun. $f_\ast\mathcal{F}$'yi betimleyin.
3. @prop:lrs-exact önermesinin 3. maddesi neden kapalı bir alt küme gerektirir? $\{\eta\}$'nın $\{s, \eta\}$ içine içermesine ve $s$'deki sapa bakın.
:::

---
title: "Has morfizmalar"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/05-sfin-proper.md
source_hash: "4857f091"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Demetleri az sayıda parçadan kurmak

$\mathbb{Z}/12$ gibi bir sonlu Abel grubu, $\mathbb{F}_2, \mathbb{F}_2, \mathbb{F}_3$'ten iki genişlemeyle kurulur. Cisimlerin yerine $\mathbb{Z}$'yi kullanalım: $0 \to \mathbb{Z} \xrightarrow{12} \mathbb{Z} \to \mathbb{Z}/12 \to 0$ dizisi, $\mathbb{Z}/12$'yi $\mathbb{Z}$'nin iki kopyasından verir. Demek ki bir özellik $\mathbb{Z}$ için geçerliyse ve bir kısa tam dizinin iki üyesinden üçüncüsüne geçiyorsa, sonlu üreteçli bütün Abel grupları için geçerlidir. Bunlar $\operatorname{Spec}\mathbb{Z}$ üzerindeki koherent demetlerdir.

Aynısı her Noether şeması üzerinde yürür. Bu yöntem **koherent demetlerin dévissage'ı**dır (dévissage of coherent sheaves); Fransızca “dévissage” sözcüğü vidaları sökmek demektir: bir demeti, yalnızca basit parçalar kalana kadar sökeriz.

::: lemma lem:sfin-devissage (Dévissage) {lean="none: the statement uses coherent sheaves on schemes, which this library has not stated yet"}
$X$ bir Noether şeması ve $\mathcal{C}$, $X$ üzerindeki koherent demetlerin, izomorfizma altında kapalı olan bir sınıfı olsun. Şunları varsayın:

- (a) Sıfır demeti $\mathcal{C}$'dedir. Koherent demetlerin bir $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ tam dizisindeki üç demetten ikisi $\mathcal{C}$'de ise üçüncüsü de öyledir.
- (b) $X$'in, jenerik noktası $\eta$ olan ve tamlık şeması olan her $Z$ kapalı alt şeması için, $\mathcal{C}$'de şu özellikleri taşıyan bir $\mathcal{G}$ vardır: $\operatorname{Supp}\mathcal{G} \subseteq Z$'dir, $\mathcal{O}_{X, \eta}$'nın maksimal ideali $\mathcal{G}_\eta$'yı sıfırlar ve $\dim_{\kappa(\eta)}\mathcal{G}_\eta = 1$'dir.

O zaman $\mathcal{C}$, $X$ üzerindeki bütün koherent demetleri içerir.
:::

(b) koşulu, örneğin $\mathcal{G}$, $Z$'nin jenerik noktasında rankı $1$ olan bir $\mathcal{O}_Z$-modülü ise sağlanır.

::: proof
En az bir koherent demetin $\mathcal{C}$'de olmadığını varsayın. $X$ uzayı bir Noether uzayıdır. Demek ki böyle demetlerin destekleri arasında minimal bir $W$ kapalı kümesi vardır. $0 \in \mathcal{C}$ olduğundan boş değildir. O zaman desteği $W$'nun daha küçük bir kapalı alt kümesinde olan her koherent demet $\mathcal{C}$'dedir. $\mathcal{F} \notin \mathcal{C}$'nin desteği $W$ olsun.

*İndirgenmiş yapısıyla $W$.* $\mathcal{I}$, indirgenmiş $W$ alt şemasının ideal demeti olsun. Bir afin açık küme üzerinde $\mathcal{I}$'nın bir kuvveti $\mathcal{F}$'yi sıfırlar, çünkü $\mathcal{F}$, bir Noether halkası üzerindeki bir sonlu modülle verilir. Demek ki bir $N$ için $\mathcal{I}^N\mathcal{F} = 0$'dır. Bütün $\mathcal{I}^j\mathcal{F}/\mathcal{I}^{j+1}\mathcal{F}$ katmanları $\mathcal{C}$'de olsaydı, (a) gereğince $\mathcal{F}$ de olurdu. Demek ki bir katman $\mathcal{C}$'de değildir. Desteği $W$'nun içindedir, dolayısıyla $W$'dur. $\mathcal{F}$'nin yerine bu katmanı koyarız. Artık $\mathcal{I}\mathcal{F} = 0$'dır.

*$W$ indirgenemezdir.* Daha küçük kapalı kümelerle $W = W_1 \cup W_2$ ve $\mathcal{I}_1, \mathcal{I}_2$ bunların indirgenmiş ideal demetleri olsun. O zaman $\mathcal{I}_1\mathcal{I}_2 \subseteq \mathcal{I}$, $\mathcal{F}$'yi sıfırlar. $0 \to \mathcal{I}_1\mathcal{F} \to \mathcal{F} \to \mathcal{F}/\mathcal{I}_1\mathcal{F} \to 0$ dizisinde birinci demetin desteği $W_2$'de, sonuncusunun desteği $W_1$'dedir. Demek ki ikisi de $\mathcal{C}$'dedir ve $\mathcal{F} \in \mathcal{C}$'dir. Bu bir çelişkidir. Demek ki $W$, tamlık şeması olan bir $Z$ kapalı alt şemasıdır. $\eta$ onun jenerik noktası ve $r = \dim_{\kappa(\eta)}\mathcal{F}_\eta$ olsun.

*$\mathcal{G}$ ile karşılaştırma.* $Z$ için (b)'den $\mathcal{G}$'yi alın. $\mathcal{G}_\eta^r$ ve $\mathcal{F}_\eta$'nın ikisi de $\kappa(\eta)$ üzerinde boyutu $r$ olan vektör uzaylarıdır, dolayısıyla aralarında $\mathcal{O}_{X,\eta}$-modüllerinin bir $\theta$ izomorfizması vardır. İki demet de koherent olduğundan $\theta$, $\eta$'nın bir $V$ açık komşuluğu üzerindeki bir $\mathcal{G}^r|_V \cong \mathcal{F}|_V$ izomorfizmasının sapıdır. Bunun grafiği $(\mathcal{G}^r \oplus \mathcal{F})|_V$'nin bir koherent alt modülüdür. @prop:qcoh-extend-coherent gereğince, $\mathcal{H}|_V$ bu grafiğe eşit olan bir $\mathcal{H} \subseteq \mathcal{G}^r \oplus \mathcal{F}$ koherent demeti vardır. Demek ki şu iki izdüşüm
$$ p : \mathcal{H} \to \mathcal{G}^r , \qquad q : \mathcal{H} \to \mathcal{F} $$
$V$ üzerinde izomorfizmalardır. Çekirdeklerinin ve koçekirdeklerinin desteği, daha küçük bir kapalı küme olan $Z \setminus V$'dedir. Demek ki $\mathcal{C}$'dedirler. (a) gereğince $\mathcal{G}^r$ demeti, sonra $p$'nin görüntüsü, sonra da $\mathcal{H}$, $\mathcal{C}$'dedir. $q$ için (a) gereğince $q$'nun görüntüsü, sonra da $\mathcal{F}$, $\mathcal{C}$'dedir. Bu bir çelişkidir.
:::

## Has morfizmalar için sonluluk

::: theorem thm:sfin-proper (Has morfizmalar için sonluluk) {lean="none: the statement uses higher direct images of coherent sheaves, which this library has not stated yet"}
$Y$ bir yerel Noether şeması, $f : X \to Y$ bir has morfizma ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. $R^if_\ast\mathcal{F}$ demeti bütün $i \geq 0$ için koherenttir.
2. $Y = \operatorname{Spec} A$ ise $H^i(X, \mathcal{F})$ bütün $i \geq 0$ için sonlu üreteçli bir $A$-modülüdür ve bütün büyük $i$'ler için $0$'dır.
:::

İspatın planının dört adımı vardır:

- $Y = \operatorname{Spec} A$ durumuna ve $H^i(X, \mathcal{F})$ modüllerine indirgemek;
- kohomolojisi sonlu olan demetler, dévissage'ın (a) özelliğini taşıyan bir sınıf oluşturur;
- tamlık şeması olan bir $Z$ için Chow lemması, $Z$ üzerinde projektif bir $Z'$ verir (@fig:sfin-chow);
- $Z'$ üzerindeki yüksek bir burgunun direkt görüntüsü, (b)'nin istediği $\mathcal{G}$ demetidir.

::: figure fig:sfin-chow {fig=g14-sfin-chow width=0.8}
$Y$ üzerinde has olan, tamlık şeması olan bir $Z$ için Chow lemması. $Z'$ şeması $Y$ üzerinde projektiftir ve $\pi$, $U$ açık kümesi üzerinde bir izomorfizmadır. $U$'nun dışında $B$ kapalı kümesi vardır.
:::

::: proof
*İndirgeme.* $V = \operatorname{Spec} A$, $Y$'nin bir afin açık kümesi olsun. @thm:cech-direct-image gereğince $R^if_\ast\mathcal{F}$ kuazi koherenttir ve $V$ üzerindeki kesitleri $H^i(f^{-1}(V), \mathcal{F})$'dir. Demek ki 1. madde, $f^{-1}(V) \to V$ için 2. maddeden çıkar. $A$ bir Noether halkası olmak üzere $Y = \operatorname{Spec} A$ olsun. $X$ şeması ayrılmıştır ve sonlu sayıda afin açık kümeden oluşan bir örtüsü vardır. Demek ki @cor:cech-bound gereğince büyük $i$'ler için $H^i(X, \mathcal{F}) = 0$'dır.

*Sınıf.* $\mathcal{C}$, $X$ üzerinde, bütün $H^i(X, \mathcal{F})$'leri sonlu $A$-modülü olan koherent demetlerin sınıfı olsun. $0$'ı içerir. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$'ın uzun tam dizisinde her grup, öteki iki demetin her birinin bir grubunun arasında durur. Komşuları sonlu ise, $A$ bir Noether halkası olduğundan, kendisi de sonludur. Demek ki (a) geçerlidir.

*Chow lemması.* $v : Z \to X$, tamlık şeması olan bir kapalı alt şema olsun. $A$ üzerinde hastır. @exr:prj-chow gereğince, $A$ üzerinde projektif bir $Z'$ tamlık şeması, $A$ üzerinde örten bir $\pi : Z' \to Z$ morfizması ve $\pi^{-1}(U) \cong U$ olan, boş olmayan bir $U \subseteq Z$ açık kümesi vardır. $w : Z' \to \mathbb{P}^N_A$, $A$ üzerinde bir kapalı daldırma ve $\mathcal{L} = w^\ast\mathcal{O}(1)$ olsun.

$\pi$'nin, aynı $\mathcal{L}$ ile, @cor:sfin-direct-image sonucunun varsayımlarını sağladığını gösteririz. $(w, \pi) : Z' \to \mathbb{P}^N_A \times_A Z = \mathbb{P}^N_Z$ morfizması, $\pi$'nin $Z' \to Z' \times_A Z$ grafiği ile $w$'nin $Z' \times_A Z \to \mathbb{P}^N_A \times_A Z$ taban değişiminin bileşkesidir. $Z$, $A$ üzerinde ayrılmış olduğundan grafik bir kapalı daldırmadır (@prop:vlc-graph). Demek ki $(w, \pi)$ bir kapalı daldırmadır. Bununla $\mathcal{O}(1)$'in geri çekmesi $\mathcal{L}$'dir ve $Z$'ye izdüşümü $\pi$'dir.

*$\mathcal{G}$ demeti.* @cor:sfin-direct-image gereğince, $\pi_\ast\mathcal{L}^m$'nin koherent olduğu ve bütün $i > 0$ için $R^i\pi_\ast\mathcal{L}^m = 0$ olan bir $m$ vardır. $\mathcal{G} = v_\ast\pi_\ast\mathcal{L}^m$ koyun. Bu bir $\mathcal{O}_Z$-modülüdür. $U$ üzerinde $\mathcal{L}^m|_{\pi^{-1}(U)}$ tersinir demetine izomorftur, dolayısıyla $Z$'nin jenerik noktasındaki rankı $1$'dir. @cor:shfc-leray gereğince, önce $v$ için, sonra $\pi$ için kullanılarak, şu elde edilir:
$$ H^i(X, \mathcal{G}) \cong H^i(Z, \pi_\ast\mathcal{L}^m) \cong H^i(Z', \mathcal{L}^m) . $$ {#eq:sfin-chow}
Bu izomorfizmalar $A$ üzerinde doğrusaldır. Son modül, $Z'$, $\mathbb{P}^N_A$'nın bir kapalı alt şeması olduğundan, @thm:sfin-serre gereğince sonludur. Demek ki $\mathcal{G} \in \mathcal{C}$'dir ve (b) geçerlidir. @lem:sfin-devissage gereğince $\mathcal{C}$, $X$ üzerindeki bütün koherent demetleri içerir.
:::

Burada $\mathcal{G} = \mathcal{O}_Z$ alamazdık. İspat bitmeden onun kohomolojisi hakkında hiçbir şey bilmiyoruz. Lemma, her $Z$ için, hesaplaması kolay bir demet seçmemize izin verir.

Bu kısımda bir sıfırlanma teoremi yoktur. Has bir şema üzerinde bol demet bulunmayabilir ve o zaman hiçbir burgu bütün koherent demetlerin yüksek kohomolojisini yok etmez (@thm:sfin-ample).

## Global fonksiyonlar

$k$ bir cisim ve $X$, $k$ üzerinde has olsun. Teorem gereğince bir $\mathcal{F}$ koherent demetinin bütün $H^i(X, \mathcal{F})$ uzayları sonlu boyutludur. $i = 0$ ve $\mathcal{F} = \mathcal{O}_X$ için bu, fonksiyonlar hakkında bir ifadedir.

::: corollary cor:sfin-functions (Has bir şema üzerindeki fonksiyonlar) {lean="none: the proof uses the finiteness theorem for proper morphisms, which this library has not stated yet"}
$X$, bir $k$ cismi üzerinde has bir şema olsun. O zaman $H^0(X, \mathcal{O}_X)$ sonlu boyutlu bir $k$-cebiridir. $X$ bir tamlık şeması ise, $k$'nin sonlu bir genişlemesi olan bir cisimdir. Buna ek olarak $k$ cebirsel kapalı ise $H^0(X, \mathcal{O}_X) = k$'dir.
:::

::: proof
Birinci ifade @thm:sfin-proper teoreminin 2. maddesidir. $X$ bir tamlık şeması ise $H^0(X, \mathcal{O}_X)$, $k$ üzerinde sonlu boyutlu bir tamlık bölgesidir. Sıfırdan farklı bir elemanla çarpma birebirdir, dolayısıyla örtendir. Demek ki sıfırdan farklı her elemanın tersi vardır. Cebirsel kapalı bir cismin kendisinden büyük bir sonlu genişlemesi yoktur.
:::

@prop:vlc-constants önermesinde, geometrik olarak bağlantılı ve geometrik olarak indirgenmiş $X$ için $H^0 = k$ idi. Sonuç, bu varsayımlar olmadan ne kaldığını söyler. $\mathbb{R}$ üzerinde $X = \mathbb{P}^1_{\mathbb{C}}$ için cisim, boyutu $2$ olan $\mathbb{C}$'dir. $X = \operatorname{Spec} k[t]/(t^2)$ çift katlı noktası için cebir bir cisim değildir. $\mathbb{P}^1_k$'nin $r$ ayrık kopyası için $k^r$'dir.

::: check chk:sfin-proper

1. $X$ bir Noether şeması olsun ve $\mathcal{C}$, (a)'yı sağlasın. Tamlık şeması olan her $Z$ kapalı alt şeması için $\mathcal{O}_Z \in \mathcal{C}$ olduğunu varsayın. $\mathcal{C}$ neden bütün koherent demetleri içerir?
2. $\mathcal{C}$, $\mathbb{P}^1_k$ üzerinde $h^0(\mathcal{F}) = h^1(\mathcal{F})$ olan $\mathcal{F}$ koherent demetlerinin sınıfı olsun. $\mathcal{C}$'nin (a)'yı sağladığını gösterin. (b), tamlık şeması olan hangi $Z$ kapalı alt şemaları için bozulur?
3. @thm:sfin-proper teoreminin ispatının hangi adımı $Y = \operatorname{Spec} k$ üzerinde $X = \mathbb{A}^1_k$ için yürümez?
:::

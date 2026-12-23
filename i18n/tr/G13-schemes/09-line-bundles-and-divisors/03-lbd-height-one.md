---
title: "Koboyut bir"
source: content/G13-schemes/09-line-bundles-and-divisors/03-lbd-height-one.md
source_hash: "ee689821"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kutbu olmayan kesirler

Düzlemde, tek bir nokta dışında regüler olan bir fonksiyon o noktada da regülerdir (@prop:aff-punctured). İki değişkenli bir rasyonel fonksiyonun bir kutbu bir eğriyi doldurur. Şimdi bunu tam kapalı olan her Noether halkası için ispatlıyoruz. İfade, yüksekliği bir olan asallar, yani koboyutu bir olan kapalı alt kümelerin jenerik noktaları hakkındadır.

::: lemma lem:lbd-associated (Bir esas idealin ilişkili asalları) {lean="none: the proof is long and is left to a later pass"}
$A$ tam kapalı bir Noether tamlık bölgesi ve $a \in A$, $a \neq 0$ olsun. $A/aA$ modülünün her $\mathfrak{p}$ ilişkili asalının yüksekliği $1$'dir ve $A_{\mathfrak{p}}$ bir ayrık değerleme halkasıdır.
:::

::: proof
@prop:pdec-ass-exact önermesinin 3. maddesi gereğince $B = A_{\mathfrak{p}}$'nin $\mathfrak{m}$ maksimal ideali $B/aB$ ile ilişkilidir. Demek ki $b \notin aB$ ve $\mathfrak{m}b \subseteq aB$ olan bir $b \in B$ vardır. Kesirler cisminde $\beta = b/a$ koyun. O zaman $\beta \notin B$ ve $\beta\mathfrak{m} \subseteq B$'dir.

$\beta\mathfrak{m} \subseteq \mathfrak{m}$ olduğunu varsayın. $\beta$ ile çarpma, sonlu üreteçli $\mathfrak{m}$ $B$-modülünün bir endomorfizmasıdır. @lem:intx-determinant-trick gereğince $\beta$'da, $B$ üzerinde monik bir polinom $\mathfrak{m}$'yi sıfırlar. $a \neq 0$ ve $aB \neq B$ olduğundan $\mathfrak{m} \neq 0$'dır. Demek ki $\beta$ polinomun bir köküdür. Ama $B$ tam kapalıdır, dolayısıyla $\beta \in B$'dir; bu bir çelişkidir.

Bu yüzden $\beta\mathfrak{m} = B$'dir ve $\mathfrak{m} = \beta^{-1}B$ esastır. @thm:kpit-principal gereğince $\mathfrak{p}$'nin yüksekliği en çok $1$'dir ve $0$ değildir. Demek ki $B$, maksimal ideali esas olan, boyutu $1$ olan bir Noether yerel tamlık bölgesidir. @thm:dede-dvr gereğince bir ayrık değerleme halkasıdır.
:::

::: theorem thm:lbd-intersection (Koboyut birde regüler) {lean="none: the proof is long and is left to a later pass"}
$A$, kesirler cismi $K$ olan, tam kapalı bir Noether tamlık bölgesi olsun. O zaman
$$ A = \bigcap_{\operatorname{ht}\mathfrak{p} = 1} A_{\mathfrak{p}} $$ {#eq:lbd-intersection}
eşitliği $K$ içinde geçerlidir. Bir $A$ cismi için yüksekliği $1$ olan asal yoktur ve boş kesişim $K$'dir.
:::

::: proof
$a, b \in A$ ve $a \neq 0$ ile $b/a \in K$ olsun ve $b/a \notin A$ olduğunu varsayın. O zaman $A/aA$'nın $b$ ile üretilen alt modülü $0$ değildir. Demek ki bir $\mathfrak{p}$ ilişkili asalı vardır (@prop:pdec-ass-nonempty) ve bu, bir $cb$'nin sınıfının sıfırlayanıdır. @lem:lbd-associated gereğince $\mathfrak{p}$'nin yüksekliği $1$'dir. $b/a \in A_{\mathfrak{p}}$ ise bir $s \notin \mathfrak{p}$ için $sb \in aA$'dır. Demek ki $s$, $cb$'nin sınıfını sıfırlar; bu bir çelişkidir. Bu yüzden $b/a \notin A_{\mathfrak{p}}$'dir.
:::

::: example ex:lbd-not-normal (Normallik olmadan)
$A = k[x^2, x^3, y, xy]$, içinde $x$ tek teriminin katsayısı $0$ olan polinomların halkası olsun. Tam kapalı değildir, çünkü $x = xy/y$, $T^2 - x^2$'nin bir köküdür. $x = xy/y$ ve $x = x^3/x^2$'dir. Demek ki $y$ ve $x^2$'nin ikisini birden içermeyen her $\mathfrak{p}$ asalı için $x \in A_{\mathfrak{p}}$'dir. Bunları içeren bir asal $xy$ ve $x^3$'ü de içerir. Demek ki o, orijinin, yüksekliği $2$ olan maksimal idealidir. Bu yüzden $x$, @eq:lbd-intersection kesişimindedir ve $A$'da değildir.
:::

## Aynısı şemalar üzerinde

$X$ bir tamlık şeması olsun. @prop:schm-function-field önermesinin $K(X)$ fonksiyon cismini kullanırız. Bu, jenerik noktadaki yerel halkadır ve kesitlerin halkaları ile yerel halkalar onun alt halkalarıdır. $f \in \mathcal{O}_{X, x}$ ise $f \in K(X)$'in $x$'te *regüler* olduğunu söyleriz. Bir $x$ noktası için $\dim\mathcal{O}_{X, x}$ sayısı, $x$'in kapanışının koboyutudur (@prop:mph-dimension-local). Bu sayı $1$ ise $x$'e *koboyutu bir olan nokta* deriz.

::: corollary cor:lbd-codim-one (Fonksiyonlar ve kesitler) {lean="none: the proof is long and is left to a later pass"}
$X$, Noether olan, normal bir tamlık şeması olsun.

1. $f \in K(X)$, koboyutu bir olan bütün noktalarda regüler ise $f \in \Gamma(X, \mathcal{O}_X)$'tir. $f$ bu noktalardaki yerel halkalarda ayrıca tersinir eleman ise $f \in \Gamma(X, \mathcal{O}_X)^\times$'tir.
2. $Z \subseteq X$, $\operatorname{codim}(Z, X) \geq 2$ olan bir kapalı küme ve $\mathcal{E}$, $X$ üzerinde sonlu ranklı yerel serbest demet olsun. O zaman $\Gamma(X, \mathcal{E}) \to \Gamma(X \setminus Z, \mathcal{E})$ birebir örtendir.
3. 2\. maddede $\operatorname{Pic}(X) \to \operatorname{Pic}(X \setminus Z)$ kısıtlaması birebirdir.
:::

::: proof
1. $U = \operatorname{Spec} A$ boş olmayan bir afin açık küme olsun. $U$'da koboyutu bir olan noktalar, $A$'nın yüksekliği bir olan asallarıdır. Demek ki @thm:lbd-intersection gereğince $f \in A$'dır. Bu elemanlar $K(X)$'te aynıdır, dolayısıyla tek bir global fonksiyondur. İkinci iddia için birincisini $f^{-1}$'e uygulayın.
2. $\mathcal{E} = \mathcal{O}_X^r$ ise bu 1. maddeden çıkar, çünkü koboyutu bir olan bütün noktalar $X \setminus Z$'dedir. Genel durum, $X$'in, üzerlerinde $\mathcal{E}$'nin serbest olduğu açık kümelerle bir örtüsü üzerinde bundan çıkar. Parçalar üzerindeki kesitler biriciktir, dolayısıyla ortak kısımlarda uyuşurlar.
3. $\mathcal{L}$, $X$ üzerinde tersinir ve $s$, $\mathcal{L}$'nin $X \setminus Z$ üzerinde, onu orada üreten bir kesiti olsun. O zaman $s^{-1}$, $\mathcal{L}^\vee$'yi üretir. 2\. madde gereğince ikisi de $X$'e genişler. Çarpımları $X \setminus Z$ üzerinde, dolayısıyla $X$ üzerinde $1$'dir. Demek ki $s$, $X$ üzerinde $\mathcal{L}$'yi üretir.
:::

Bir cisim üzerindeki düzlem ve orijin olan $Z$ için, $\mathcal{E} = \mathcal{O}$ ile 2. madde bir kez daha @prop:aff-punctured önermesidir. Şimdi bir cisim üzerindeki normal bir tamlık şeması olan her yüzey ve onun üzerindeki her kapalı nokta için geçerlidir.

::: check chk:lbd-height-one
1. $\mathbb{Z}$'yi @eq:lbd-intersection kesişimi olarak yazın. $\mathbb{Q}$'nun hangi elemanı bütün $p \neq 5$ asalları için $\mathbb{Z}_{(p)}$'dedir ve $\mathbb{Z}$'de değildir?
2. $U = \operatorname{Spec}\mathbb{Z}[x] \setminus \{(5, x)\}$ için $\Gamma(U, \mathcal{O})$'yu bulun.
3. @cor:lbd-codim-one sonucunun 2. maddesi, bir noktası çıkarılmış afin doğru için neden bir şey söylemez?
4. $A$, @ex:lbd-not-normal örneğindeki gibi olsun. $A/yA$'nın, yüksekliği $2$ olan bir ilişkili asalını bulun.
:::

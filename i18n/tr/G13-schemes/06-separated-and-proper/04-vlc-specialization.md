---
title: "Özelleşme"
source: content/G13-schemes/06-separated-and-proper/04-vlc-specialization.md
source_hash: "b4f6d6b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Başka noktalara giden noktalar

Bir şemanın noktalarının büyüklükleri eşit değildir. $\mathbb{A}^2_k$ düzleminde $\eta$ jenerik noktası yoğundur. $x = 0$ doğrusunun $\xi$ jenerik noktasının kapanışı bu doğrudur, $o$ orijini ise kapalıdır (@fig:vlc-specialization). $\eta$'nın $\xi$'ye, $\xi$'nin de $o$'ya özelleştiğini söyleriz. Bu sözcükleri Kısım 3.3 tanıttı ve şimdi bunlar bir araç oluyor.

::: figure fig:vlc-specialization {fig=g13-vlc-specialization width=0.95}
Bir özelleşmeler zinciri. Düzlemin $\eta$ jenerik noktası bütün yüzeyi, $\xi$ noktası yüzeyin içindeki bir eğriyi temsil eder, $o$ ise eğri üzerinde bir kapalı noktadır. Altta $k[x, y]$'nin $(0) \subset (x) \subset (x, y)$ asalları. Sağa doğru bir adım, daha küçük bir kapanışa ve daha büyük bir asala doğru bir adımdır.
:::

::: definition def:vlc-specialization (Özelleşme)
$X$ bir şema ve $x, y \in X$ olsun. $x \in \overline{\{y\}}$ ise $x$ noktasına $y$'nin bir **özelleşme**si (specialization), $y$'ye de $x$'in bir *genelleşmesi* denir. $X$'in bir $T$ alt kümesi, her noktasıyla birlikte bu noktanın bütün özelleşmelerini içeriyorsa *özelleşme altında kararlıdır*.
:::

::: lean def:vlc-specialization
:::

$\operatorname{Spec} A$'da $\mathfrak{q}$ asalı, ancak ve ancak $\mathfrak{p} \subseteq \mathfrak{q}$ ise $\mathfrak{p}$'nin bir özelleşmesidir. $x$ bir $U$ açık kümesindeyse $x$'in bütün genelleşmeleri $U$'dadır. Sürekli bir $f$ dönüşümü, $y$'nin bir özelleşmesini $f(y)$'nin bir özelleşmesine götürür.

Her kapalı küme özelleşme altında kararlıdır. Karşıtı yanlıştır. $\mathbb{A}^1_k$'nin bütün kapalı noktalarının kümesi özelleşme altında kararlıdır ve kapalı değildir. Bu küme, bütün $x$ kapalı noktaları üzerinden $\operatorname{Spec}\kappa(x)$ şemalarının ayrık birleşiminin görüntüsüdür. Bu birleşim kuazi kompakt değildir ve sıradaki teorem nedenin bu olduğunu gösterir.

::: theorem thm:vlc-closed-image (Görüntüler ve özelleşme) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ kuazi kompakt bir morfizma olsun.

1. $\overline{f(X)}$'in her noktası, $f(X)$'in bir noktasının özelleşmesidir.
2. $f(X)$ kümesi, ancak ve ancak özelleşme altında kararlı ise $Y$'de kapalıdır.
:::

::: proof
2\. madde 1. maddeden çıkar. 1\. madde için $y \in \overline{f(X)}$ ve $V$, $Y$'nin $y$'yi içeren bir afin açık kümesi olsun. O zaman $y$, $f(X) \cap V$'nin $V$'deki kapanışındadır. Demek ki $Y$'nin yerine $V$'yi, $X$'in yerine $f^{-1}(V)$'yi koyabilir ve $Y = \operatorname{Spec} A$ olduğunu, $X$'in de kuazi kompakt olduğunu varsayabiliriz. O zaman $X$, sonlu sayıda $U_i$ afin açık kümesinin birleşimidir. $X$'in yerine $U_i$'lerin ayrık birleşimini koyarız. Bu, görüntüyü değiştirmez. Afin şemaların sonlu bir ayrık birleşimi afindir, dolayısıyla $X = \operatorname{Spec} B$'dir.

$I$, $A \to B$'nin çekirdeği olsun. $a \in A$, $f(X)$ üzerinde sıfır oluyorsa $B$'deki görüntüsü nilpotenttir, dolayısıyla $a$'nın bir kuvveti $I$'dadır. Demek ki $\overline{f(X)} = V(I)$'dır ve $y$'nin $\mathfrak{p}$ asalı $I$'yı içerir. $A/I$'ya uygulanan @prop:prsp-minimal-exist gereğince, $I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$ olan ve $I$'yı içeren asallar arasında minimal olan bir $\mathfrak{q}$ asalı vardır. $\mathfrak{q} \in f(X)$ olduğunu gösterelim. $A/I$ halkası $B$'nin bir alt halkasıdır. $\mathfrak{q}$'da yerelleştirme tamlığı korur, dolayısıyla $(A/I)_{\mathfrak{q}} \subseteq B_{\mathfrak{q}}$ ve $B_{\mathfrak{q}} \ne 0$'dır. $B_{\mathfrak{q}}$'nun bir asalı $(A/I)_{\mathfrak{q}}$'nun bir asalının üzerindedir ve bu halkanın yalnız bir asalı vardır. Demek ki $B$'nin, $\mathfrak{q}$ üzerinde bir asalı vardır.
:::

Kapalı bir alt küme üzerindeki indirgenmiş yapıyla teorem kapalı dönüşümleri betimler.

::: corollary cor:vlc-closed-map (Kapalı dönüşümler özelleşmeleri kaldırır) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ kuazi kompakt bir morfizma olsun. Aşağıdakiler denktir.

1. $X$'in her $Z$ kapalı alt kümesi için $f(Z)$ kapalıdır.
2. Her $x \in X$ ve $f(x)$'in her $y'$ özelleşmesi için $x$'in, $f(x') = y'$ olan bir $x'$ özelleşmesi vardır.
:::

::: proof
1 geçerli olsun. $f(\overline{\{x\}})$ kümesi kapalıdır ve $f(x)$'i içerir. Demek ki $y'$'yü içerir. Şimdi 2 geçerli ve $Z$, indirgenmiş yapısıyla (@prop:fpr-reduced), kapalı bir alt küme olsun. $Z \to X$ kapalı daldırması kuazi kompakttır, dolayısıyla $Z \to Y$ kuazi kompakttır. $Z$, noktalarının bütün özelleşmelerini içerdiğinden, 2 gereğince $Z$'nin görüntüsü özelleşme altında kararlıdır. @thm:vlc-closed-image gereğince kapalıdır.
:::

## Her özelleşme bir değerleme halkasından gelir

$R$, kesirler cismi $K$ olan bir [[valuation-ring|değerleme halkası]] olsun. Bir yerel tamlık bölgesidir, dolayısıyla $\operatorname{Spec} R$'nin bir jenerik noktası ve yalnız bir kapalı noktası vardır ve birincisi ikincisine özelleşir. Bir $\operatorname{Spec} R \to X$ morfizması bunları $X$'in iki noktasına götürür ve ikincisi birincisinin bir özelleşmesidir. $X$'teki her özelleşme bu yolla ortaya çıkar ve $K$ cismini önceden belirleyebiliriz. @fig:vlc-domination kullandığımız halkaları gösterir.

::: figure fig:vlc-domination {fig=g13-vlc-domination width=0.95}
Solda: jenerik noktası $\eta$ olan bir $Z$ kapalı kümesi ve üzerindeki bir $x$ noktası. Sağda: $x$'in $Z$ üzerindeki $A$ yerel halkası $\kappa(\eta)$ cisminin, bu cisim de $K$'nin içindedir. $R$ değerleme halkası $A$ ile $K$ arasındadır. Maksimal idealinin $A$ ile kesişimi $A$'nın maksimal idealidir.
:::

::: proposition prop:vlc-valuation (Özelleşmeler ve değerleme halkaları) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema, $\eta \in X$ ve $x$, $\eta$'nın bir özelleşmesi olsun. $\sigma : \kappa(\eta) \to K$, bir $K$ cismine bir homomorfizma olsun. O zaman $K$'nin bir $R$ değerleme halkası ve şu koşulları sağlayan bir $h : \operatorname{Spec} R \to X$ morfizması vardır:

1. $\operatorname{Spec} K \to \operatorname{Spec} R \to X$ bileşkesi, $(\eta, \sigma)$ ikilisinin morfizmasıdır;
2. $h$, $\operatorname{Spec} R$'nin kapalı noktasını $x$'e gönderir.
:::

::: proof
$Z = \overline{\{\eta\}}$, indirgenmiş yapısıyla alınsın. Bu, jenerik noktası $\eta$ olan bir tamlık şemasıdır ve $x \in Z$'dir. $A = \mathcal{O}_{Z,x}$ yerel halkası, kesirler cismi $\kappa(\eta)$ olan bir yerel tamlık bölgesidir. Demek ki $\sigma$, $A$'yı $K$'nin içine gömer. @thm:dede-existence gereğince $K$'nin, $\sigma(A)$'yı içeren ve ona baskın olan bir $R$ değerleme halkası vardır. $h$ şu bileşke olsun:
$$ \operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{Z,x} \to Z \to X . $$ {#eq:vlc-valuation}
$\operatorname{Spec} K$ üzerinde $A \subseteq \kappa(\eta) \to K$ ile verilir ve bu, $(\eta, \sigma)$ ikilisidir. $R$'nin maksimal idealinin $A$'daki ters görüntüsü $A$'nın maksimal idealidir. Demek ki kapalı nokta $\operatorname{Spec} A$'nın kapalı noktasına, sonra da $x$'e gider.
:::

$X$ şemasının $\eta$'da nilpotent fonksiyonları olabilir ve $\eta$, $X$'in bir bileşeninin jenerik noktası olmak zorunda değildir. $Z$ indirgenmiş kapalı alt şeması iki güçlüğü de ortadan kaldırır. $\kappa(\eta)$'dan büyük bir $K$ cismine izin veririz, çünkü ölçütlerde $K$ başka bir şemanın bir noktasına aittir.

::: example ex:vlc-rank-two (Tek bir değerleme halkasında iki adım)
$X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$'yi ve $K = k(x, y)$ üzerinde @ex:dede-lex örneğinin $v$ değerlemesini alın. Bir polinomun değeri, sözlük sırasında, $x^iy^j$ onda geçecek biçimdeki en küçük $(i, j)$ ikilisidir. $R$ değerleme halkası olsun. O zaman $k[x, y] \subset R$'dir, çünkü bu ikililerin hepsi en az $(0, 0)$'dır. $R$ halkasının asalları şunlardır:
$$ 0 \ \subset\ \mathfrak{p} = \{ \varphi : v(\varphi) = (i, j) \text{ öyle ki } i > 0 \text{, ya da } \varphi = 0 \} \ \subset\ \mathfrak{m} = \{ \varphi : v(\varphi) > (0, 0) \text{, ya da } \varphi = 0 \} . $$ {#eq:vlc-rank-two}
Bir polinom, $x$ her teriminde geçtiğinde $\mathfrak{p}$'de, sabit terimi olmadığında $\mathfrak{m}$'dedir. Demek ki $k[x, y]$ ile kesişimler $0$, $(x)$ ve $(x, y)$'dir. $\operatorname{Spec} R \to \mathbb{A}^2_k$ morfizması @fig:vlc-specialization içindeki $\eta$, $\xi$, $o$ zincirinin tamamından geçer. Bir ayrık değerleme halkası için $\operatorname{Spec} R$'nin iki noktası vardır, dolayısıyla yalnız bir adım gösterir.
:::

$X$ yerel Noether, $x \ne \eta$ ve $K$, $\kappa(\eta)$'nın sonlu üreteçli bir genişlemesi olsun. O zaman $R$ bir ayrık değerleme halkası olarak seçilebilir. Neden, @thm:dede-existence teoreminin Noether olan yerel tamlık bölgeleri için daha keskin bir biçimidir [@stacksproject2026, Etiket 00PH]. Onu ispatlamıyoruz ve ispatlarımız onu kullanmaz.

::: check chk:vlc-specialization
1. $\operatorname{Spec}\mathbb{Z}$'de, $\mathfrak{q}$, $\mathfrak{p}$'nin bir özelleşmesi olacak biçimdeki bütün $(\mathfrak{p}, \mathfrak{q})$ ikililerini listeleyin.
2. $\operatorname{Spec}\mathbb{Z}_{(3)} \to \operatorname{Spec}\mathbb{Z}$'nin görüntüsü özelleşme altında kararlı mıdır? Kapalı mıdır?
3. $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ morfizması kuazi kompakttır. @thm:vlc-closed-image teoreminin 1. maddesini onun için kontrol edin.
4. $X = \mathbb{A}^1_k = \operatorname{Spec} k[t]$, jenerik noktası $\eta$ ile, verilsin. $x$, $0$ noktası ve $\sigma$, $K = \kappa(\eta) = k(t)$'nin birim dönüşümü olsun. @prop:vlc-valuation önermesinde hangi $R$ değerleme halkasını elde edersiniz?
:::

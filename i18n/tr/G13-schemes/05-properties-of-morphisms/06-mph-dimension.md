---
title: "Boyut"
source: content/G13-schemes/05-properties-of-morphisms/06-mph-dimension.md
source_hash: "135a3c00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kapalı kümelerin zincirleri

Düzlemde nokta, eğri, düzlem gibi zincirler vardır. Adımların sayısı $2$'dir. Bu, her topolojik uzayda işler.

::: definition def:mph-dimension (Boyut ve koboyut)
$X$ bir şema olsun. $X$'in indirgenemez kapalı alt kümelerinin bir $Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_n$ zincirinin var olduğu $n$ sayılarının $\dim X$ supremumuna $X$ için **şemanın boyutu** (dimension of a scheme) denir. $\dim\varnothing = -\infty$ koyarız.

$Z \subseteq X$ indirgenemez kapalı bir alt küme olsun. $Z_0 = Z$ olan böyle bir zincirin var olduğu $n$'lerin $\operatorname{codim}(Z, X)$ supremumuna $Z$'nin $X$'teki koboyutu, yani **kapalı alt kümenin koboyutu** (codimension of a closed subset) denir.
:::

::: lean def:mph-dimension
:::

::: proposition prop:mph-dimension-local (Boyut ve yerel halkalar) {lean="none: the proof is long and is left to a later pass"}
$X$ bir şema olsun.

1. $\dim\operatorname{Spec} A = \dim A$, yani halkanın Krull boyutudur.
2. $X = \bigcup_i U_i$ bir açık örtü ise $\dim X = \sup_i \dim U_i$'dir.
3. $Z = \overline{\{x\}}$ olsun. O zaman $\operatorname{codim}(Z, X) = \dim\mathcal{O}_{X,x}$'tir. Demek ki $\dim X = \sup_{x \in X}\dim\mathcal{O}_{X,x}$'tir.
:::

::: proof
1. $\operatorname{Spec} A$'nın indirgenemez kapalı alt kümeleri $V(\mathfrak{p})$ kümeleridir (@thm:prsp-irreducible) ve daha büyük asallar daha küçük kümeler verir.
2. $U$, $X$'te açık olsun. $Z \mapsto Z \cap U$ dönüşümü, $X$'in $U$ ile kesişen indirgenemez kapalı alt kümelerinden $U$'nun indirgenemez kapalı alt kümelerine bir birebir eşlemedir. Ters dönüşüm kapanışı alır. Demek ki $\dim U \le \dim X$'tir. $Z_0 \subsetneq \dots \subsetneq Z_n$, $X$'te bir zincir ise bir $U_i$, $Z_0$ ile kesişir ve bütün $Z_j \cap U_i$'ler $U_i$'de bir zincir oluşturur.
3. Aynı birebir eşleme gereğince $X$'in yerine, $x$'i içeren bir $\operatorname{Spec} A$ afin açık kümesini koyabiliriz. O zaman $x$ bir $\mathfrak{p}$ asalıdır ve $V(\mathfrak{p})$'nin yukarısındaki zincirler, asalların $\mathfrak{p}$'de biten zincirleridir. Bunların supremumu $\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$'dir (@prop:lclz-height). $X$'in boyutu, bütün $Z_0$'lar üzerinden supremumdur.
:::

Demek ki $\dim\operatorname{Spec}\mathbb{Z} = 1$ ve $\dim\mathbb{A}^1_{\mathbb{Z}} = 2$'dir (@prop:prsp-dim-zx). Nilpotent fonksiyonlar boyutu değiştirmez: $\dim\operatorname{Spec} k[\varepsilon] = 0$'dır. $X \to Y$ sonlu ve örten ise @cor:intx-dimension gereğince $\dim X = \dim Y$'dir.

::: pitfall pit:mph-dense-open (Yoğun bir açık kümenin boyutu daha küçük olabilir)
$\operatorname{Spec}\mathbb{Z}_{(p)}$ şemasının boyutu $1$'dir. Jenerik noktası, boyutu $0$ olan yoğun bir açık alt kümedir. Sıradaki önerme gereğince, bir cisim üzerinde sonlu tipli şemalar için bu olmaz.
:::

## Bir cisim üzerinde sonlu tipli şemalar

::: proposition prop:mph-dimension (Bir cisim üzerinde boyut) {lean="none: the proof is long and is left to a later pass"}
$X$, bir $k$ cismi üzerinde sonlu tipli indirgenemez bir şema ve $K$, $X_{\mathrm{red}}$'in fonksiyon cismi olsun.

1. Boş olmayan her $U$ açık kümesi için $\dim U = \dim X = \operatorname{trdeg}_k K$'dir. Özel olarak $\dim X$ sonludur.
2. Her $x \in X$ noktası için
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) = \dim X . $$ {#eq:mph-dimension}
Özel olarak bir $x$ kapalı noktası için $\dim\mathcal{O}_{X,x} = \dim X$'tir.
3. Her $Z$ indirgenemez kapalı alt kümesi için $\dim Z + \operatorname{codim}(Z, X) = \dim X$'tir.
:::

::: proof
Bütün sayılar uzaya ya da nilpotent elemanlar modülündeki halkalara bağlıdır, dolayısıyla $X$ indirgenmiş olsun. O zaman $X$ bir tamlık şemasıdır.

1. $U = \operatorname{Spec} A$ boş olmayan bir afin açık küme olsun. O zaman $A$, kesirler cismi $K$ olan bir afin bölgedir (@prop:schm-function-field) ve @thm:nlst-dimension gereğince $\dim A = \operatorname{trdeg}_k K$'dir. Boş olmayan bütün afin açık kümelerin boyutu aynıdır. Şimdi @prop:mph-dimension-local önermesinin 2. maddesini kullanın.
2. $x$ çevresindeki bir $U$ afin açık kümesi için $x$, $A$'nın $\mathfrak{p}$ asalı olsun. @prop:nlst-catenary gereğince $\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$'dır. Burada $\operatorname{ht}\mathfrak{p} = \dim\mathcal{O}_{X,x}$'tir ve $\dim A/\mathfrak{p}$, $A/\mathfrak{p}$'nin $\kappa(x)$ kesirler cisminin aşkınlık derecesidir. Kapalı bir nokta için @prop:mph-closed-points gereğince bu $0$'dır.
3. $x$, $Z$'nin jenerik noktası olsun. İndirgenmiş yapıyla $Z$, fonksiyon cismi $\kappa(x)$ olan bir tamlık şemasıdır. Demek ki 1. madde gereğince $\dim Z = \operatorname{trdeg}_k\kappa(x)$'tir ve geri kalanını @prop:mph-dimension-local önermesinin 3. maddesi verir.
:::

$k$ üzerinde sonlu tipli genel bir $X$ şeması Noether'dir, dolayısıyla $X_1, \dots, X_r$ indirgenemez bileşenlerinin sonlu bir birleşimidir (@thm:prsp-components). Boyutu en büyük $\dim X_i$'dir. Bir $x$ noktası için şunu yazarız:
$$ \dim_x X = \max\{ \dim X_i : x \in X_i \} . $$ {#eq:mph-local-dimension}
$\mathbb{A}^3_k$'de $x$-ekseni, $y$-ekseni ve $z = 1$ düzleminin birleşimi için bu sayı orijinde $1$, düzlem üzerinde $2$'dir. @eq:mph-dimension gereğince
$$ \dim_x X = \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) , $$ {#eq:mph-dimension-at-point}
çünkü $\dim\mathcal{O}_{X,x}$, $x \in X_i$ olan $\dim\mathcal{O}_{X_i,x}$ sayılarının en büyüğüdür.

2\. madde cismi gerektirir. $\operatorname{Spec}\mathbb{Z}_{(p)}[x]$ şemasının boyutu $2$'dir ve yerel halkasının boyutu $1$ olan bir kapalı noktası vardır (@exr:mph-dimension-closed-point).

## Liflerin boyutu

Vektör uzayları arasındaki doğrusal bir dönüşüm için boş olmayan bütün liflerin boyutu aynıdır. Bir morfizma için bu yalnızca bir açık küme üzerinde geçerlidir.

::: example ex:mph-blow-up (Düzlemin orijinde patlatması)
$\beta : X \to \mathbb{A}^2_k$, düzlemin orijinde [[blow-up-at-point|patlatması]] olsun. İki düzlemden yapıştırılır. Birincisinin koordinatları $x, t$ ve dönüşümü $(x, t) \mapsto (x, xt)$'dir; bu, açılışın dönüşümüdür. İkincisinin koordinatları $s, y$ ve dönüşümü $(s, y) \mapsto (sy, y)$'dir. $t \ne 0$ ve $s \ne 0$ boyunca $s = 1/t$ ve $y = xt$ ile yapıştırılırlar. Orijinden farklı bir nokta üzerindeki lif tek bir noktadır. Orijin üzerindeki lif, $t$-doğrusu ile $s$-doğrusunun $s = 1/t$ ile yapıştırılmış birleşimidir, dolayısıyla $\mathbb{P}^1_k$'dir. Liflerin boyutları $0$ ve $1$'dir (@fig:mph-semicontinuity). $X$'in, boyutu $1$ olan bir lifteki noktaları $\beta^{-1}(0)$ kapalı kümesini oluşturur.
:::

::: figure fig:mph-semicontinuity {fig=g13-mph-semicontinuity width=0.95}
Düzlemin orijinde patlatması. Solda: $\beta^{-1}(0)$ eğrisiyle $X$ yüzeyi. Orijinden farklı yönlerde geçen doğrular ayrılmıştır. En yüksek ve en alçak doğru $X$'in aynı doğrusudur. Sağda: her noktada lifin boyutuyla düzlem: orijinde $1$, başka her yerde $0$.
:::

::: theorem thm:mph-fibre-dimension (Liflerin boyutu) {lean="none: the proof is long and is left to a later pass"}
$X$ ve $Y$, bir $k$ cismi üzerinde sonlu tipli şemalar ve $f : X \to Y$ bir $k$-morfizması olsun. $x \in X$ için $X_{f(x)}$, $x$'ten geçen lif olsun; bu, $\kappa(f(x))$ üzerinde sonlu tipli bir şemadır.

1. $X$ ve $Y$ tamlık şemaları, $f(X)$, $Y$'de yoğun ve $e = \dim X - \dim Y$ olsun. O zaman bütün $x \in X$'ler için $\dim_x X_{f(x)} \ge e$'dir. Bütün $x \in f^{-1}(V)$'ler için $\dim_x X_{f(x)} = e$ olan boş olmayan bir $V \subseteq Y$ açık kümesi vardır.
2. Bütün $X$, $Y$ ve $n$ için $\{ x \in X : \dim_x X_{f(x)} \ge n \}$ kümesi $X$'te kapalıdır.
:::

::: proof
1. *Alt sınır.* $x \in X$ ve $y = f(x)$ olsun. $X_y$'nin $x$'teki yerel halkası $\mathcal{O}_{X,x}/\mathfrak{m}_y\mathcal{O}_{X,x}$'tir. Demek ki @prop:kpit-fibre-dimension şunu verir:
$$ \dim\mathcal{O}_{X_y,x} \ge \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{Y,y} . $$ {#eq:mph-fibre-bound}
@eq:mph-dimension gereğince sağ taraf $\dim X - \operatorname{trdeg}_k\kappa(x) - \dim Y + \operatorname{trdeg}_k\kappa(y)$'dir. Aşkınlık dereceleri $k \subseteq \kappa(y) \subseteq \kappa(x)$ kulesinde toplanır. Demek ki sağ taraf $e - \operatorname{trdeg}_{\kappa(y)}\kappa(x)$'tir. Şimdi $\kappa(y)$ üzerindeki $X_y$ şeması için @eq:mph-dimension-at-point, $\dim_x X_y \ge e$ verir.

   *Bir açık küme üzerinde üst sınır.* $Y$'nin yerine boş olmayan bir $\operatorname{Spec} A$ afin açık kümesi koyabiliriz. $X$'i, sonlu sayıda boş olmayan $U_i = \operatorname{Spec} B_i$ afin açık kümesiyle örtün. $f(U_i)$ yoğun olduğundan $A \to B_i$ birebirdir. @lem:mph-generic-structure gereğince, $(B_i)_{a_i}$, $A_{a_i}[t_1, \dots, t_{e_i}]$ üzerinde sonlu olacak biçimde, sıfırdan farklı bir $a_i \in A$ ve cebirsel bağımsız elemanlar vardır. $B_i$'nin kesirler cismi $K(X)$'tir. Demek ki $e_i$, $K(X)$'in $K(Y)$ üzerindeki aşkınlık derecesidir ve bu, $\dim X - \dim Y = e$'dir. $a$, $a_i$'lerin çarpımı ve $y \in V = D(a)$ olsun. $(U_i)_y$ lifinin halkası $\kappa(y)[t_1, \dots, t_e]$'nin bir bölüm halkası üzerinde sonludur, dolayısıyla @cor:intx-dimension gereğince boyutu en çok $e$'dir. $(U_i)_y$ kümeleri $X_y$'nin bir açık örtüsüdür. Demek ki $y$ üzerindeki bütün $x$'ler için $\dim_x X_y \le \dim X_y \le e$'dir.

2. $F_n(X/Y)$ teoremdeki küme olsun. Bütün $X$ ve $n$ için, $\dim Y$ üzerinde tümevarım kullanıyoruz. $Y = \varnothing$ için gösterilecek bir şey yoktur. $\dim_x X_{f(x)}$ sayısı yalnızca uzaylara bağlıdır, dolayısıyla indirgenmiş yapıları alabiliriz.

   *İndirgenemez şemalar yeter.* $X_1, \dots, X_r$, $X$'in bileşenleri olsun. $X_y$ lifi $(X_i)_y$ kapalı alt kümelerinin birleşimidir. Demek ki $\dim_x X_y$, $x \in X_i$ olan $\dim_x (X_i)_y$ sayılarının en büyüğüdür. Bu yüzden $F_n(X/Y)$, $F_n(X_i/Y)$'lerin birleşimidir ve $X$'in bir tamlık şeması olduğunu varsayabiliriz. $Y'$, $f(X)$'in indirgenmiş yapıyla kapanışı olsun. O zaman $f$, $Y'$ üzerinden çarpanlanır ve lifler aynı kalır. Demek ki $Y$'nin bir tamlık şeması ve $f(X)$'in yoğun olduğunu varsayabiliriz.

   *Adım.* $n \le e$ ise 1. madde gereğince $F_n(X/Y) = X$'tir. $n > e$ ise $V$'yi 1. maddedeki gibi alın. $F_n(X/Y)$'nin bütün noktaları $Y'' = Y \setminus V$ üzerindedir. Demek ki $F_n(X/Y) = F_n(f^{-1}(Y'')/Y'')$'dir. @prop:mph-dimension önermesinin 3. maddesi gereğince $\dim Y'' < \dim Y$'dir. Tümevarım gereğince bu küme, $X$'te kapalı olan $f^{-1}(Y'')$'de kapalıdır.
:::

$x \mapsto \dim_x X_{f(x)}$ fonksiyonunun *üstten yarı sürekli* olduğunu söyleriz: kapalı bir küme üzerinde yukarı sıçrayabilir. Cebirsel kapalı bir cisim üzerindeki varyeteler için bu, @cor:vdim-semicontinuous sonucudur. 2\. madde, bir cisim olmadan ve $Y$'nin sonluluğu olmadan, yerel olarak sonlu tipli her morfizma için geçerlidir [@grothendieck1966, Teorem 13.1.3]. Bu genel biçimi ispatlamıyoruz. 1\. madde cismi gerektirir: jenerik noktanın $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}_{(p)}$ içermesi $e = -1$ ile sonlu tiplidir ve lifinin boyutu $0$'dır.

::: pitfall pit:mph-semicontinuity-target (Sıçrama hedefte değil, kaynaktadır)
Teorem, $X$'in kapalı bir alt kümesinden söz eder. $\dim X_y \ge n$ olan $y \in Y$ noktalarının kümesi kapalı olmak zorunda değildir. $X$, $D(t) \times_k \mathbb{A}^1_k$ ile tek bir noktanın ayrık birleşimi olsun; $t$-doğrusuna izdüşüm ek noktayı $0$'a göndersin. Lif $t \ne 0$ için bir doğru, $t = 0$ için bir noktadır. $f$ bir kapalı dönüşüm ise küme, $F_n(X/Y)$'nin görüntüsü olarak, kapalıdır.
:::

::: check chk:mph-dimension
1. $\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 5)$'in ve $\operatorname{Spec}\mathbb{Z}$ üzerindeki liflerinin boyutunu bulun.
2. $X = \mathbb{A}^3_k$ ve $Z$ onun içinde bir doğru olsun. $\operatorname{codim}(Z, X)$'i ve onu gösteren bir zinciri bulun.
3. $(x, y, z) \mapsto (xz, yz)$'nin bütün liflerinin boyutlarını bulun. $(x, y, z)$'deki lif boyutu nerede en az $2$'dir?
4. $X$ ve $Y$, $k$ üzerinde sonlu tipli şemalar ve $f : X \to Y$ örten bir $k$-morfizması olsun. $\dim X \ge \dim Y$ olduğunu gösterin.
:::

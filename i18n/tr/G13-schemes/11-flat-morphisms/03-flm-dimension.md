---
title: "Boyut"
source: content/G13-schemes/11-flat-morphisms/03-flm-dimension.md
source_hash: "ea1f4ba7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktadaki sayım

Düzlemin patlatmasının fazla büyük olan tek bir lifi vardır. Bu kısmın teoremi “fazla büyük” sözünü bir sayıya dönüştürür.

::: theorem thm:flm-dimension (Düz bir ailede boyutlar) {lean="none: the proof is long and is left to a later pass"}
$f : X \to S$ yerel Noether şemalarının düz bir morfizması, $x \in X$ ve $s = f(x)$ olsun. O zaman şu geçerlidir:
$$ \dim\mathcal{O}_{X,x} = \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x} . $$ {#eq:flm-dimension}
:::

::: proof
$X_s$ lifinin $x$'teki yerel halkası $\mathcal{O}_{X,x} \otimes_{\mathcal{O}_{S,s}} \kappa(s) = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$'tir (@eq:fpr-fibre ve bir yerelleştirme). $\mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$ homomorfizması, yerel Noether halkalarının düz bir yerel homomorfizmasıdır. Demek ki iddia @eq:flt-dimension eşitliğidir.
:::

Üç sayı, $x$'teki ve $s$'deki yerel halkaların boyutlarıdır, global boyutlar değildir. $xy = t$ ve $x = (0, 0)$ kapalı noktası için bunlar $2 = 1 + 1$'dir. $y = 0$ doğrusunun jenerik noktasında $1 = 1 + 0$'dır, çünkü bu nokta $t = 0$ üzerindeki lifin bir bileşeninin jenerik noktasıdır.

::: example ex:flm-blow-up (Düzlemin patlatması düz değildir)
$\beta : X \to \mathbb{A}^2_k$, @ex:mph-blow-up içindeki iki haritayla, $o$ orijinindeki patlatma ve $E = \beta^{-1}(o) \cong \mathbb{P}^1_k$ olsun. @eq:flm-dimension eşitliğinin iki tarafını $x \in E$ noktalarında hesaplıyoruz (@fig:flm-dimension).

Tabandaki nokta hep $o$'dur ve $\dim\mathcal{O}_{\mathbb{A}^2,o} = 2$'dir. $x$, $E$'nin bir kapalı noktası olsun. O zaman $x$ bir $\mathbb{A}^2_k$ haritasının bir kapalı noktasıdır, dolayısıyla $\dim\mathcal{O}_{X,x} = 2$'dir (@prop:mph-dimension). Lif $E$'dir ve $\dim\mathcal{O}_{E,x} = 1$'dir. Ama $2 \neq 2 + 1$'dir. Şimdi $x$, $E$'nin jenerik noktası olsun. Bir haritada $E$ düzlemde bir doğrudur, dolayısıyla $\dim\mathcal{O}_{X,x} = 1$'dir. $E$'nin yerel halkası bir cisimdir ve $1 \neq 2 + 0$'dır. Demek ki $\beta$, $E$'nin hiçbir noktasında düz değildir. $E$'nin dışında bir izomorfizmadır ve orada düzdür.
:::

::: figure fig:flm-dimension {fig=g13-flm-dimension width=0.95}
Solda: düzlem üzerinde patlatma ve orijin üzerindeki $E$ lifi. Sağda: $E$'nin bir kapalı noktasındaki sayım. Kaynağın sütununun yüksekliği $2$'dir. Düz bir morfizma, taban ile lifin $2 + 1$ toplamını gerektirirdi.
:::

Yerel Noether şemalarının herhangi bir morfizması için @eq:flm-dimension eşitliğinin sol tarafı sağ tarafı aşmaz (@prop:kpit-fibre-dimension). Demek ki bir lif fazla büyük olabilir, ama hiçbir zaman fazla küçük olamaz.

## Aynı boyutlu lifler

Bir cisim üzerindeki şemalar için yerel halkaları ifadeden çıkarabiliriz. $\dim_x X$'in, $x$'ten geçen bileşenlerin boyutlarının en büyüğü olduğunu hatırlayın (@eq:mph-local-dimension).

::: corollary cor:flm-equal-dimension (Bütün liflerin boyutu aynıdır) {lean="none: the proof is long and is left to a later pass"}
$X$ ve $S$, bir $k$ cismi üzerinde sonlu tipli indirgenemez şemalar ve $f : X \to S$ düz bir $k$-morfizması olsun. O zaman şu geçerlidir:
$$ \dim_x X_{f(x)} = \dim X - \dim S \quad\text{şu noktaların her biri için: } x \in X . $$ {#eq:flm-equal-dimension}
Demek ki boş olmayan her lifin her bileşeninin boyutu $\dim X - \dim S$'dir.
:::

::: proof
$s = f(x)$ olsun. $k$ üzerindeki $X$ için, $k$ üzerindeki $S$ için ve $\kappa(s)$ üzerindeki $X_s$ için @eq:mph-dimension-at-point gereğince şunlar geçerlidir:
$$ \begin{aligned} \dim X &= \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x), \\ \dim S &= \dim\mathcal{O}_{S,s} + \operatorname{trdeg}_k\kappa(s), \\ \dim_x X_s &= \dim\mathcal{O}_{X_s,x} + \operatorname{trdeg}_{\kappa(s)}\kappa(x) . \end{aligned} $$
Birinci satırdan ikincisini çıkarın. @thm:flm-dimension gereğince yerel boyutların farkı $\dim\mathcal{O}_{X_s,x}$'tir. Aşkınlık derecelerinin farkı $\operatorname{trdeg}_{\kappa(s)}\kappa(x)$'tir, çünkü bu dereceler kulelerde toplanır. Demek ki sonuç üçüncü satırdır. Son iddia için $x$ olarak lifin bir bileşeninin jenerik noktasını alın.
:::

Bunu @thm:mph-fibre-dimension ile karşılaştırın. Orada $f$, görüntüsü yoğun olan herhangi bir morfizmadır ve $\dim X - \dim S$ boyutu yalnızca bir alt sınırdır; eşitlik bir açık küme üzerinde geçerlidir. Düzlük eşitliği her yerde verir.

Karşıtı yanlıştır. Düğümün normalleştirmesinin liflerinin boyutu $0 = 1 - 1$'dir, ama normalleştirme düz değildir (@exr:flm-node). Taban düzenli ise ve kaynak çok kötü değilse karşıtı doğrudur. Bu, @exr:flm-miracle alıştırmasıdır ve pürüzsüz varyeteler arasındaki bütün morfizmaları kapsar.

::: check chk:flm-dimension
1. $\mathbb{A}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$ için @eq:flm-dimension eşitliğinin üç sayısını $(5, x^2 + 2)$ noktasında ve $(x)$ noktasında hesaplayın.
2. $S$ düzlem ve $i : \operatorname{Spec} k \to S$ orijinin kapalı daldırması olsun. Hangi sayılar teoremi ihlal eder?
3. $\mathbb{A}^3_k \to \mathbb{A}^2_k$, $(x, y, z) \mapsto (1 + xy, x + z + xyz)$ morfizmasının hangi lifi boştur? Koordinatları $k$'de olan kapalı noktalar üzerindeki öteki liflerin boyutları nedir? $k$ üzerinde düz bir $\mathbb{A}^3_k \to \mathbb{A}^2_k$ morfizmasının boyutu $2$ olan bir lifi olabilir mi?
4. @cor:flm-equal-dimension sonucunun ispatı $X$'in indirgenemez olduğunu nerede kullanır? Bir doğru üzerinde, liflerinin farklı boyutlu bileşenleri olan düz bir aile verin.
:::

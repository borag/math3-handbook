---
title: "Haslık ölçütü"
source: content/G13-schemes/06-separated-and-proper/07-vlc-valuative-proper.md
source_hash: "b8e9b683"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tam olarak bir kaldırma

Ayrılmış, bir hareketli noktanın en çok bir limiti olduğu anlamına gelir. Has, buna bir limitinin var olduğunu ekler. @sec:vlc-valuative-separated kısmında olduğu gibi test bütün değerleme halkaları üzerinden yapılır.

::: theorem thm:vlc-proper (Haslık için değerleme ölçütü)
$f : X \to S$, sonlu tipli, kuazi ayrılmış bir morfizma olsun. $f$, ancak ve ancak $f$ için her değerleme diyagramının tam olarak bir kaldırması varsa hastır.
:::

::: proof
*Tam olarak bir kaldırma haslık verir.* @thm:vlc-separated gereğince $f$ ayrılmıştır. @lem:vlc-lifts gereğince $f$'nin her taban değişiminin her diyagram için bir kaldırması vardır ve taban değişimi kuazi kompakttır. Demek ki şunu ispatlamak yeter: her diyagram için bir kaldırması olan kuazi kompakt bir $f : X \to S$ morfizması kapalı bir dönüşümdür. @cor:vlc-closed-map sonucunu kullanırız.

$x \in X$ ve $s'$, $s = f(x)$'in bir özelleşmesi olsun. $K = \kappa(x)$ ve $\sigma : \kappa(s) \to K$, $f$ ile verilen homomorfizma olsun. @prop:vlc-valuation gereğince $K$'nin bir $R$ değerleme halkası ve bir $b : \operatorname{Spec} R \to S$ morfizması vardır. Kapalı noktayı $s'$'ye gönderir ve $b \circ j$, $(s, \sigma)$ ikilisinin morfizmasıdır. Bu, $i_x : \operatorname{Spec} K \to X$ kanonik morfizmasıyla $f \circ i_x$'tir. Demek ki $(i_x, b)$ bir değerleme diyagramıdır. $c$ bir kaldırma ve $x'$, kapalı noktanın $c$ altındaki görüntüsü olsun. O zaman $x'$, $x$'in bir özelleşmesidir, çünkü $c$ süreklidir ve jenerik noktayı $x$'e gönderir. Ayrıca $f(x') = s'$'dür.

*Haslık tam olarak bir kaldırma verir.* Has bir morfizma ayrılmıştır, dolayısıyla @thm:vlc-separated gereğince en çok bir kaldırma vardır. $(a, b)$ bir diyagram ve $X_R = X \times_S \operatorname{Spec} R$ olsun. $(a, j)$ ikilisi, $\operatorname{Spec} R$ üzerinde bir $a' : \operatorname{Spec} K \to X_R$ morfizması verir. $\xi$ bunun görüntü noktası olsun. $K \to \kappa(\xi) \to K$ homomorfizmalarının bileşkesi $\mathrm{id}_K$'dir. Demek ki $\kappa(\xi) = K$'dir.

$Z = \overline{\{\xi\}} \subseteq X_R$, indirgenmiş yapısıyla alınsın. Bu, fonksiyon cismi $K$ olan bir tamlık şemasıdır. $f$ evrensel kapalı olduğundan $Z$'nin $\operatorname{Spec} R$'deki görüntüsü kapalıdır. Jenerik noktayı içerir, dolayısıyla kapalı noktayı da içerir. $z \in Z$, kapalı noktanın üzerinde bir nokta ve $O = \mathcal{O}_{Z,z}$ olsun. O zaman
$$ R \subseteq O \subseteq K , \qquad \mathfrak{m}_R \subseteq \mathfrak{m}_O . $$ {#eq:vlc-domination}
$O = R$ olduğunu iddia ediyoruz. $e \in O$, $e \notin R$ olacak biçimde olsun. $R$ bir değerleme halkası olduğundan $e^{-1} \in \mathfrak{m}_R \subseteq \mathfrak{m}_O$'dur. O zaman $1 = e \cdot e^{-1} \in \mathfrak{m}_O$ olur; bu bir çelişkidir. Demek ki $z$ noktasının kanonik morfizması, $\operatorname{Spec} R$ üzerinde bir $\operatorname{Spec} R = \operatorname{Spec} O \to Z \to X_R$ morfizmasıdır. Jenerik noktada $a'$'dür. Demek ki $a'$'nün ve $\operatorname{Spec} R$'nin birim dönüşümünün diyagramının bir kaldırmasıdır. @lem:vlc-lifts gereğince $X_R \to X$ ile bileşkesi $(a, b)$'nin bir kaldırmasıdır.
:::

::: lean thm:vlc-proper
:::

Bu, **haslık için değerleme ölçütü**dür (valuative criterion of properness). İspat her varsayımın ne yaptığını gösterir.

- “Haslık tam olarak bir kaldırma verir” yalnızca $f$'nin ayrılmış ve evrensel kapalı olduğunu kullanır.
- “Her diyagram için bir kaldırma vardır”, yalnızca kuazi kompaktlıkla, “evrensel kapalı”yı verir. Bu koşula @cor:vlc-closed-map için ihtiyacımız vardır. $\operatorname{Spec} k$'nin sonsuz sayıda kopyasının ayrık birleşiminin, $k$ üzerindeki her diyagram için tam olarak bir kaldırması vardır. Kuazi kompakt değildir ve @chk:vlc-valuative-proper içinde evrensel kapalı olmadığını görürüz.
- “En çok bir kaldırma”, @thm:vlc-separated teoremindeki gibi kuazi ayrılmışlıkla, “ayrılmış”ı verir.
- Sonlu tiplilik kaldırmaların bir sonucu değildir. Has morfizma tanımının bir parçasıdır.

İspatın ikinci yarısında değerleme halkası, @eq:vlc-domination anlamında baskınlık için $K$'nin yerel halkaları arasında maksimaldir. Kapalı kümenin $O$ yerel halkası daha büyük olamaz, dolayısıyla $R$'dir. Bir düğümdeki yerel halka için bu akıl yürütme bozulur ve sıradaki kısımda bir örneğini göreceğiz.

::: example ex:vlc-projective-space (Projektif uzay hastır)
$S$ bir şema olsun. O zaman $\mathbb{P}^n_S \to S$ hastır. @prop:vlc-examples gereğince ayrılmıştır ve sonlu tiplidir. $\mathbb{P}^n_S$, $\mathbb{P}^n_{\mathbb{Z}}$'nin bir taban değişimi olduğundan $S = \operatorname{Spec}\mathbb{Z}$ olduğunu varsayabiliriz. O zaman diyagramın $b$ üzerinde bir koşulu yoktur ve $\mathbb{P}^n_{\mathbb{Z}}(K)$'nin bir $[a_0 : \dots : a_n]$ noktasını, değerleri $R$'de olan bir noktaya genişletmemiz gerekir.

$v$, $R$'nin değerlemesi olsun. $v(a_i)$, değerlerin en küçüğü olacak biçimde $i$ seçin. O zaman $a_i \ne 0$'dır ve bütün $a_j/a_i$'ler $R$'dedir. $(a_0/a_i, \dots, a_n/a_i)$ vektörünün $1$'e eşit bir bileşeni vardır, dolayısıyla $R^{n+1}$'de unimodülerdir. @thm:schm-local-points gereğince $\mathbb{P}^n_{\mathbb{Z}}(R)$'de bir noktadır ve verilen noktayı genişletir.

Aynı teorem noktanın biricik olduğunu gösterir. $\alpha, \beta \in R^{n+1}$ unimodüler olsun ve $\beta = \lambda\alpha$, $\lambda \in K^\times$ olsun. Bir $\alpha_i$ tersinirdir, dolayısıyla $\lambda = \beta_i\alpha_i^{-1} \in R$'dir. Simetri gereğince $\lambda^{-1} \in R$'dir. Demek ki $\lambda$, $R$'nin bir tersinir elemanıdır ve $R$ üzerinde $[\alpha] = [\beta]$'dır.
:::

$\mathbb{P}^n$'nin, $R = \mathbb{Z}_{(p)}$ için @sec:schm-projective-points kısmında gördüğümüz özelliği budur. Orada kesirler için bir kuraldı: paydaları yok edin ve ortak çarpanı dışarı alın. Şimdi bir adı var. $\mathbb{P}^n_S$'nin bir kapalı alt şeması da, @prop:vlc-finite-proper ve @prop:vlc-proper-rules gereğince, $S$ üzerinde hastır. Bölüm 7, yok etmeyle ikinci bir ispatla, bu örneğe geri döner.

## Hangi değerleme halkalarına ihtiyaç vardır

::: example ex:vlc-line-criterion (İki bozulma)
1. *Afin doğru.* $R = k[t]_{(t)}$ olsun. $t^{-1} \in \mathbb{A}^1_k(K)$ noktası $R$'de değildir. Demek ki kaldırma yoktur ve $\mathbb{A}^1_k$ has değildir.
2. *İki orijinli doğru.* $X$, parçaları $U_1$ ve $U_2$ olan bu şema olsun. $X \to \mathbb{A}^1_k$ için her diyagramın bir kaldırması vardır, çünkü $a$'nın görüntüsü bir $U_i$'nin içindedir ve $U_i \to \mathbb{A}^1_k$ bir izomorfizmadır. $t$ noktasının diyagramının iki kaldırması vardır. Demek ki burada biriciklik olmadan varlık vardır.
:::

Bir önceki kısımda olduğu gibi, iyi bir taban üzerinde ayrık değerleme halkaları yeter. $S$ yerel Noether ve $f$ sonlu tipli olsun. Ayrık bir değerleme halkasıyla her değerleme diyagramının tam olarak bir kaldırması varsa $f$ hastır. Bunu burada ispatlamıyoruz [@stacksproject2026, Etiket 0CM5]. İspat bir adım daha gerektirir. $f$'nin bütün taban değişimlerini test ettik ve $S$ üzerindeki bir şema Noether olmak zorunda değildir. Ama kuazi kompakt bir $f$ için, bütün $m \ge 0$'lar için $\mathbb{A}^m_S$'ye taban değişimlerini test etmek yeter [@stacksproject2026, Etiket 05JX]. İki varsayımla $\mathbb{A}^m_S$ ve $\mathbb{A}^m_X$ yerel Noether'dir ve @thm:dede-existence teoreminin daha keskin biçimi uygulanır. @exr:vlc-dvr-not-enough alıştırmasında taban Noether değildir. Orada ayrık değerleme halkalarıyla bütün diyagramların tam olarak bir kaldırması vardır, ama morfizma has değildir.

::: check chk:vlc-valuative-proper
1. $R$, kesirler cismi $K \ne R$ olan bir değerleme halkası olsun. $\operatorname{Spec} K \to \operatorname{Spec} R$ için, kaldırması olmayan bir diyagram verin.
2. $X$, her $n \in \mathbb{N}$ için bir tane olmak üzere, $\operatorname{Spec} k$'nin kopyalarının ayrık birleşimi olsun. Sonsuz bir $k$ cismi için, $X \times_k \mathbb{A}^1_k$'nin, $\mathbb{A}^1_k$'deki görüntüsü kapalı olmayan kapalı bir alt kümesini bulun.
3. $[1/3 : 2 : 5/9]$ noktasının $R = \mathbb{Z}_{(3)}$ üzerinde $\mathbb{P}^2$'deki limitini bulun.
4. “Haslık tam olarak bir kaldırma verir” ispatı, $R$'nin yalnızca bir yerel tamlık bölgesi değil, bir değerleme halkası olduğunu nerede kullanır?
:::

---
title: "Alıştırmalar"
source: content/G13-schemes/06-separated-and-proper/exercises.md
source_hash: "a3f310f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:vlc-limits {level=1}
$(t^2 : t : 1)$ ve $(1/t : 1/t^2 : 1)$'in $\mathbb{P}^2$'de $t = 0$'daki ve $t = \infty$'daki limitlerini bulun.
:::

::: exercise exr:vlc-reduction {level=1}
$\mathbb{P}^2(\mathbb{Q})$'nun $(6 : 10 : 15)$ noktasını $2$, $3$ ve $5$ modüllerinde indirgeyin. Sonra indirgemeleri $2$ modülünde $(1 : 1 : 0)$ ve $3$ modülünde $(0 : 1 : 1)$ olan bir nokta bulun.
:::

::: exercise exr:vlc-diagonal-line {level=1}
1. $\mathbb{A}^1_k$'nin köşegeninin $\mathbb{A}^1_k \times_k \mathbb{A}^1_k = \operatorname{Spec} k[x, y]$'deki idealini bulun.
2. $k = \mathbb{R}$ ve $P$, $\mathbb{A}^1_{\mathbb{R}}$'nin $(x^2 + 1)$ noktası olsun. Çarpımın $(P, P)$ ikilisi üzerindeki bütün noktalarını bulun. Bunların hangileri köşegenin üzerindedir?
:::

::: exercise exr:vlc-closed-immersion {level=1}
Bir kapalı daldırmanın has olduğunu @def:vlc-proper tanımından gösterin. Bir açık daldırma ne zaman hastır?
:::

::: exercise exr:vlc-composition {level=2}
$f : X \to Y$ ve $g : Y \to Z$ ayrılmış olsun. $g \circ f$'nin ayrılmış olduğunu gösterin. $X$'in $Z$ üzerindeki köşegenini iki morfizmanın bileşkesi olarak yazın.
:::

::: exercise exr:vlc-two-planes {level=2}
$\mathbb{A}^2_k$'nin $U_1$ ve $U_2$ kopyalarını orijinlerin tümleyenleri boyunca birim dönüşümle yapıştırın. $X$ sonuç olsun.

1. $U_1 \cap U_2$'nin afin olmadığını ve $X$'in $k$ üzerinde ayrılmış olmadığını gösterin.
2. $X \to \operatorname{Spec} k$ için iki kaldırması olan bir değerleme diyagramı bulun.
3. $X \to \operatorname{Spec} k$ kuazi ayrılmış mıdır?
:::

::: exercise exr:vlc-open-point {level=2}
$R$, kesirler cismi $K$ olan bir ayrık değerleme halkası olsun. $\operatorname{Spec} K \to \operatorname{Spec} R$'nin sonlu tipli ve kuazi sonlu olduğunu, has olmadığını gösterin. Her $R$ değerleme halkası için sonlu tipli midir?
:::

::: exercise exr:vlc-proper-affine {level=2}
$A$, $\operatorname{Spec} A$ bir $k$ cismi üzerinde has olacak biçimde bir halka olsun. $A$'nın $k$ üzerindeki boyutunun sonlu olduğunu gösterin. Bir $a \in A$ elemanı altında $\operatorname{Spec} A$'nın $\mathbb{P}^1_k$'deki görüntüsüne bakın.
:::

::: exercise exr:vlc-image {level=2}
$X$, $S$ üzerinde has, $Y$, $S$ üzerinde ayrılmış ve $u : X \to Y$ bir $S$-morfizması olsun.

1. $u(X)$'in kapalı olduğunu değerleme ölçütüyle ispatlayın. @prop:vlc-image önermesini değil, @thm:vlc-closed-image teoremini kullanın.
2. $S = \operatorname{Spec} k$ ve $Y$, $k$ üzerinde afin ve sonlu tipli olsun. $u(X)$'in sonlu bir küme olduğunu gösterin.
:::

::: exercise exr:vlc-cancel {level=3}
$f : X \to Y$ ve $g : Y \to Z$, $g \circ f$ has ve $g$ ayrılmış olacak biçimde morfizmalar olsun. $f$'nin has olduğunu gösterin. Sonra $g \circ f$ has, $g$ ayrılmış değil ve $f$ has değil iken bir örnek verin.
:::

::: exercise exr:vlc-g7 {level=3}
$k$ cebirsel kapalı olsun.

1. @prop:vlc-g7 önermesini ispatlayın. Önce $(Y \times_k Y)_0$'ın, aynı kapalı kümelerle, $Y_0$ ön varyetesinin kendisiyle çarpımı olduğunu gösterin.
2. $Y$, $k$ üzerinde indirgenmiş ve has olsun. $Y_0$'ın bir tam varyete olduğunu gösterin.
:::

::: exercise exr:vlc-dvr-not-enough {level=3}
$V$, $n \ge 1$ için $k[x^{1/n}]_{(x^{1/n})}$ halkalarının, $k(x^{1/n})$ cisimlerinin $K$ birleşimi içindeki birleşimi olsun.

1. $V$'nin, değer grubu $\mathbb{Q}$ olan bir değerleme halkası olduğunu ve $j : \operatorname{Spec} K \to \operatorname{Spec} V$'nin sonlu tipli bir açık daldırma olduğunu gösterin.
2. $j$ için, ayrık bir değerleme halkasıyla her değerleme diyagramının tam olarak bir kaldırması olduğunu gösterin.
3. $j$'nin has olmadığını gösterin. @sec:vlc-valuative-proper kısmında, iyi bir taban üzerinde ayrık değerleme halkalarının yettiğini söyledik. Bu ifadenin hangi varsayımı bozulur?
:::

::: exercise exr:vlc-plane {level=3}
$(x : y) : \mathbb{A}^2_k \setminus \{0\} \to \mathbb{P}^1_k$ morfizmasının $\mathbb{A}^2_k$'ye genişlemediğini gösterin. @thm:vlc-extend ispatı hangi adımda bozulur?
:::

::: exercise exr:vlc-valuations {level=3}
$x \mapsto \mathcal{O}_{\mathbb{P}^1_k, x}$'in, $\mathbb{P}^1_k$'nin noktalarından $k(t)$'nin $k$'yi içeren değerleme halkalarına birebir örten bir dönüşüm olduğunu gösterin. Burada $k(t)$'nin kendisi de bir değerleme halkası sayılır. Onu hangi nokta verir?
:::

::: exercise exr:vlc-curves-isomorphic {level=3}
$C$ ve $C'$, $k$ üzerinde has olan ve fonksiyon cisimleri $k$ üzerinde izomorf olan normal eğriler olsun. $C$ ve $C'$'nün $k$ üzerinde izomorf olduğunu gösterin.
:::

::: exercise exr:vlc-quasi-finite {level=4 source=grothendieck1966}
$Y$ bir Noether şeması ve $f : X \to Y$ has, kuazi sonlu bir morfizma olsun. @thm:mph-zariski ile $f$'nin sonlu olduğunu gösterin. Örten ve ayrılmış olan, sonlu olmayan bir kuazi sonlu morfizma örneği verin.
:::

::: exercise exr:vlc-random {level=2 compute=true}
$\mathbb{P}^n(\mathbb{Q})$'nun bir noktası için ortak çarpanı olmayan bir tam sayılar vektörü bulan bir program yazın. $\mathbb{P}^3(\mathbb{Q})$'nun $100$ rastgele noktası ve $30$'dan küçük bütün asallar için bu vektörü indirgeyin ve @alg:vlc-reduce sonucuyla karşılaştırın. Neden vektörleri değil, noktaları karşılaştırmalısınız?
:::

::: exercise exr:vlc-lean {level=2 lean=true}
Şemaların bir kapalı daldırmasının has olduğunu Lean'de ifade edin ve ispatlayın. Has morfizmalar için bir örnek (instance) kullanmayın: tanımın üç parçasını verin.
:::

::: lean exr:vlc-lean
:::

## Konuşalım

1. Bir arkadaşınıza, bir metrik uzay için “her dizinin en çok bir limiti vardır” ile “köşegen kapalıdır”ın neden aynı şeyi söylediğini açıklayın. Şemalar için dizinin yerini ne alır?
2. Bir rasyonel sayının bir paydası vardır, ama $\mathbb{P}^1$'in bir rasyonel noktası bir tam sayı noktasıdır. İkisi birden nasıl doğru olabilir?
3. Kompakt bir manifoldun hangi özelliklerini bir cisim üzerindeki has bir şema da taşır? Kompakt bir kümenin hangi resmi burada yanlıştır?

Proje: $\mathbb{P}^2(\mathbb{Q})$'nun bir rasyonel noktasını ve $\mathbb{Z}$ üzerinde ondan geçen bir düzlem kübik eğrisini seçin. Noktayı ve eğriyi $30$'dan küçük asallar modülünde indirgeyin ve indirgenmiş noktanın indirgenmiş eğri üzerinde tekil olduğu asalları işaretleyin.

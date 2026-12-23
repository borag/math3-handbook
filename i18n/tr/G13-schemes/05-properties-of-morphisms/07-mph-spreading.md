---
title: "Yayma"
source: content/G13-schemes/05-properties-of-morphisms/07-mph-spreading.md
source_hash: "40f71f4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hemen hemen bütün asallar üzerinde tek bir denklem

$x^3 = 2$ denklemini ve $\operatorname{Spec}\mathbb{Z}$ üzerindeki $X = \operatorname{Spec}\mathbb{Z}[x]/(x^3 - 2)$ şemasını alın. Jenerik lif, $\mathbb{Q}(\sqrt[3]{2})$ cisminin spektrumudur. $\mathbb{Q}$'nun bir cebirsel kapanışı üzerinde üç nokta olur. Asallar üzerindeki lifler nelerdir?

$2$ modülünde $x^3$, $3$ modülünde ise $x^3 - 2 = (x + 1)^3$ elde ederiz. Bu iki lif üç katlı noktalardır. Öteki her $p$ asalı için $3x^2$ türevi ile $x^3 - 2$'nin ortak sıfırı yoktur. Demek ki $\overline{\mathbb{F}_p}$ üzerinde lif, jenerik lifteki gibi, üç farklı nokta olur. Üç noktanın $\mathbb{F}_p$ üzerinde nasıl gruplandığı $p$ ile değişir (@fig:mph-spreading).

::: figure fig:mph-spreading {fig=g13-mph-spreading width=0.95}
$x^3 = 2$'nin $\operatorname{Spec}\mathbb{Z}$ üzerindeki lifleri. $2$ ve $3$ üzerindeki lifler üç katlı noktalardır. Öteki her asal üzerinde, cebirsel kapanış üzerinde üç nokta vardır. Bir çerçeve eşlenik noktaları, yani lifin tek bir noktasını içerir. Sağdaki jenerik lif, sonlu sayıda asal dışında hepsi için resmi belirler.
:::

$n \ge 2$ olmak üzere $x^n = 2$ için kötü asallar $2n$'yi bölen asallardır. $p$, $2n$'yi bölmüyorsa $nx^{n - 1}$ ile $x^n - 2$'nin ortak sıfırı yoktur ve $\overline{\mathbb{F}_p}$ üzerinde $n$ farklı nokta vardır. $2$ üzerinde polinom $x^n$'dir. $p$, $n = pm$ ile $n$'yi bölüyorsa polinom $p$ modülünde $(x^m - 2)^p$'dir. Demek ki iyi asallar $\operatorname{Spec}\mathbb{Z}[1/2n]$ açık kümesinin kapalı noktalarıdır.

Jenerik lif hakkında, sonlu sayıda polinom kullanan bir ifade, sonlu sayıda paydayı tersinir yaptıktan sonra geçerlidir. Bu ispat yöntemine ve bu türden her sonuca **yayma** (spreading out) denir.

## Teorem

$S$, jenerik noktası $\eta$ ve fonksiyon cismi $K = \kappa(\eta)$ olan bir tamlık şeması olsun. Bir $X$ $S$-şeması ve bir $V \subseteq S$ açık kümesi için $X_V$, $V$'nin ters görüntüsü olsun. Bir $f : X \to Y$ $S$-morfizması için $f_\eta : X_\eta \to Y_\eta$ ve $f_V : X_V \to Y_V$ yazarız.

::: proposition prop:mph-spreading (Yayma) {lean="none: the proof is long and is left to a later pass"}
$S$ bir Noether tamlık şeması, $X$ ve $Y$, $S$ üzerinde sonlu tipli şemalar ve $f : X \to Y$ bir $S$-morfizması olsun. $f_\eta$ şu özelliklerden birini taşıyorsa, $f_V$ aynı özelliği taşıyacak biçimde, boş olmayan bir $V \subseteq S$ açık kümesi vardır:

1. örten;
2. sonlu;
3. bir izomorfizma.
:::

::: proof
$S$'nin yerine boş olmayan bir $\operatorname{Spec} A$ afin açık kümesi koyabiliriz. O zaman $A$, kesirler cismi $K$ olan bir Noether tamlık bölgesidir. “$S$'yi küçültmek”, sıfırdan farklı bir $a \in A$ için $A$'nın yerine $A_a$'yı koymak demektir. Bunu sonlu sayıda kez yapabiliriz. Buradaki bütün şemalar Noether'dir ve $f$ sonlu tiplidir.

*Üç maddenin hepsi için bir not.* $q : Y \to S$ yapı morfizması ve $C \subseteq Y$, $Y_\eta$'nın hiçbir noktasını içermeyen inşa edilebilir bir küme olsun. @thm:mph-chevalley gereğince $q(C)$ kümesi inşa edilebilirdir ve $\eta$'yı içermez. $q(C)$'nin tümleyeni inşa edilebilirdir ve $\eta$'yı içerir, dolayısıyla, @cor:mph-generic-image ispatındaki gibi, boş olmayan bir $V$ açık kümesini içerir. $S$'yi küçülttükten sonra $C$ kümesi boştur.

*Örten.* $f(X)$ kümesi $Y$'de inşa edilebilirdir. $C$ tümleyeni $Y_\eta$'nın hiçbir noktasını içermez, çünkü $f_\eta$ örtendir. Not gereğince $C$ boş olur.

*Sonlu.* $Y$ şeması $Y_j$ afin açık kümelerinin sonlu bir birleşimidir. Her $Y_j$'yi ele almak ve $V$ kümelerinin kesişimini almak yeter. Demek ki $Y = \operatorname{Spec} C$ olsun. O zaman $X_\eta$ afindir, çünkü $f_\eta$ sonludur.

Önce $X$'in afin olduğunu gösteriyoruz. $R = \Gamma(X, \mathcal{O}_X)$ olsun ve $X$, $U_1, \dots, U_r$ afin açık kümelerinin birleşimi olsun. $R$ halkası, $\prod_i \mathcal{O}_X(U_i)$'den $\mathcal{O}_X(U_{ijk})$ halkalarının sonlu bir çarpımına giden bir homomorfizmanın çekirdeğidir; burada $U_{ijk}$'ler, $U_i \cap U_j$'yi örten sonlu sayıda afin açık kümedir. Yerelleştirme tamdır, dolayısıyla $\Gamma(X_\eta, \mathcal{O}_{X_\eta}) = R \otimes_A K$'dir. Aynı yolla, sıfırdan farklı bir $a \in A$ için $\Gamma(X_a, \mathcal{O}_X) = R_a$'dır. $X_\eta$ afin şeması, her biri bir $(U_i)_\eta$'nın içinde olan sonlu sayıda $(X_\eta)_{h_1}, \dots, (X_\eta)_{h_m}$ temel açık kümesiyle örtülür. Demek ki $\sum_j g_jh_j = 1$ olan $g_j \in R \otimes_A K$ vardır. $S$'yi, bütün $g_j$ ve $h_j$'ler $R$'den gelecek ve denklem $R$'de geçerli olacak biçimde küçültürüz. Her $j$ için $X_{h_j} \setminus U_{i(j)}$ kümesi yerel kapalıdır ve $X_\eta$'nın hiçbir noktasını içermez. $Y$ yerine $X$ için açıklama gereğince $S$'yi, bütün $j$'ler için $X_{h_j} \subseteq U_{i(j)}$ olacak biçimde küçültebiliriz. O zaman $X_{h_j}$, $U_{i(j)}$ afin şemasının bir temel açık kümesidir, dolayısıyla afindir. @thm:schm-affine-criterion gereğince $X$ afindir.

$B$, $C$ üzerinde $b_1, \dots, b_m$ ile üretilmek üzere $X = \operatorname{Spec} B$ olsun. $B \otimes_A K$'de her $b_j$, katsayıları $C \otimes_A K$'de olan monik bir denklemi sağlar. $S$'yi, katsayılar $C$'den gelecek ve denklemler $B$'de geçerli olacak biçimde küçültürüz. O zaman $B$, $C$ üzerinde sonludur.

*İzomorfizma.* İkinci madde gereğince $S$'yi, $f$ sonlu olacak biçimde küçültürüz. Yine $Y = \operatorname{Spec} C$ ve $B$, $C$ üzerinde sonlu olmak üzere $X = \operatorname{Spec} B$ olsun. $C \to B$'nin $I$ çekirdeği ve $M$ koçekirdeği sonlu üreteçli $C$-modülleridir, çünkü $C$ Noether'dir. Varsayım gereğince $I \otimes_A K = 0$ ve $M \otimes_A K = 0$'dır. Demek ki sonlu sayıda üretecin her birini $A$'nın sıfırdan farklı bir elemanı sıfırlar. Bu elemanların $a$ çarpımı $I$ ve $M$'yi sıfırlar. $S$'yi $D(a)$'ya küçülttükten sonra $C \to B$ homomorfizması bir izomorfizmadır.
:::

$V$ açık kümesi boş değildir, dolayısıyla $S = \operatorname{Spec}\mathbb{Z}$ için, sonlu sayıda asal dışında bütün asalları içerir.

::: pitfall pit:mph-spreading (Sonlu tip gerekir)
$S = Y = \operatorname{Spec}\mathbb{Z}$ ve $X = \operatorname{Spec}\mathbb{Q}$ olsun. O zaman $f_\eta$ bir izomorfizmadır, ama $f_V$ boş olmayan hiçbir $V$ açık kümesi için örten değildir.
:::

Noether koşulu yerine sonlu sunum için ve başka özelliklerin bir listesi için bkz. [@grothendieck1966, Teorem 8.10.5]. Aynı yöntem, bir cisim üzerinde sonlu tipli bir şemanın, $\mathbb{Z}$ üzerinde sonlu üreteçli bir halka üzerindeki bir şemadan geldiğini gösterir. @exr:mph-ax alıştırmasında bunu, karmaşık varyeteler üzerine bir teoremi sonlu cisimlerle ispatlamak için kullanırsınız.

::: check chk:mph-spreading
1. $x^2 = 5$'in kötü asallarını bulun. @ex:mph-root-five örneğindeki tabloyla karşılaştırın.
2. $f : \operatorname{Spec}\mathbb{Z}[x]/(3x - 1) \to \operatorname{Spec}\mathbb{Z}$ olsun. $f_\eta$'nın bir izomorfizma olduğunu gösterin. $f_V$'nin bir izomorfizma olduğu en büyük $V$'yi bulun.
3. $\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 6) \to \mathbb{A}^1_{\mathbb{Z}}$ $\mathbb{Z}$-morfizması $x$'e izdüşümdür. Hangi asallar üzerinde bütün lifleri sonludur?
4. $X$, $X_\eta = \varnothing$ ile, $\mathbb{Z}$ üzerinde sonlu tipli olsun. Bir $m \ge 1$ için $X$'in $\mathbb{Z}/m$ üzerinde sonlu tipli olduğunu gösterin ya da bir karşı örnek verin.
:::

---
title: "Alıştırmalar"
source: content/G13-schemes/05-properties-of-morphisms/exercises.md
source_hash: "06767952"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mph-three-algebras {level=1}
$\mathbb{Z} \to \mathbb{Q}$, $\mathbb{Z} \to \mathbb{Z}[1/2]$ ve $\mathbb{Z} \to \mathbb{Z}[x]/(2x)$ halka homomorfizmalarının hangileri sonlu tipli bir morfizma verir? Hangileri sonlu, hangileri kuazi sonlu bir morfizma verir?
:::

::: exercise exr:mph-degree-two {level=1}
$\mathbb{F}_3$ üzerindeki $\mathbb{A}^1$'in derecesi $2$ olan kapalı noktalarını bulun. Bunların her biri için, $i^2 = -1$ olmak üzere $\mathbb{F}_9 = \mathbb{F}_3(i)$'nin iki eşlenik elemanını verin.
:::

::: exercise exr:mph-image-localization {level=1}
$T$, bir $A$ halkasının çarpımsal bir alt kümesi olsun. $\operatorname{Spec} T^{-1}A \to \operatorname{Spec} A$'nın görüntüsünü bulun. Sonra $A = \mathbb{Z}$ ve $T$, $10$ ile aralarında asal olan tam sayıların kümesi olsun. Görüntü inşa edilebilir midir?
:::

::: exercise exr:mph-affine-source {level=1}
1. $f : X \to Y$ bir afin morfizma ve $Y$ afin olsun. $X$'in afin olduğunu gösterin.
2. $X$ bir afin şema ve $U$, $X$'in bir açık kümesi olsun. $U$'nun, ancak ve ancak $U \to X$ içermesi bir afin morfizma ise afin olduğunu gösterin.
3. $U$ ve $V$ bir afin şemanın afin açık kümeleri olsun. $U \cap V$'nin afin olduğunu gösterin.
:::

::: exercise exr:mph-generic-open {level=1}
$X$, jenerik noktası $\eta$ olan indirgenemez bir şema olsun. $\eta$'nın $X$'in boş olmayan her açık kümesinde olduğunu gösterin. $f : X' \to X$, $\eta \in f(X')$ olan bir morfizma olsun. $f(X')$'nün $X$'te yoğun olduğunu gösterin. Tersi doğru mudur?
:::

::: exercise exr:mph-closed-immersion-finite {level=2}
1. Bir kapalı daldırmanın sonlu olduğunu gösterin.
2. $f : X \to Y$ sonlu ve $Z$, $X$'in bir kapalı alt şeması olsun. $Z \to Y$'nin sonlu olduğunu gösterin.
3. $Y$ bağlantılı ve $U$, boş olmayan ve $Y$ olmayan bir açık alt küme olsun. $U \to Y$ içermesinin sonlu olmadığını gösterin.
:::

::: exercise exr:mph-bijective {level=2}
Şu morfizmaların sonlu ve birebir örten olduğunu, ama izomorfizma olmadığını gösterin.

1. Herhangi bir $k$ cismi için, $t \mapsto (t^2, t^3)$ ile $\mathbb{A}^1_k \to \operatorname{Spec} k[x, y]/(y^2 - x^3)$.
2. Karakteristiği $p$ olan bir $k$ cismi için, $t \mapsto t^p$ ile $\mathbb{A}^1_k \to \mathbb{A}^1_k$.
:::

::: exercise exr:mph-quasi-compact-base-change {level=2}
1. $f : X \to S$ kuazi kompakt ve $S' \to S$ bir morfizma olsun. $X_{S'} \to S'$'nün kuazi kompakt olduğunu gösterin.
2. Kuazi ayrılmış morfizmaların taban değişimi altında ve bileşke altında korunduğunu gösterin.
:::

::: exercise exr:mph-pairwise-products {level=2}
$k$ bir cisim olsun. $\mathbb{A}^3_k \to \mathbb{A}^3_k$, $(x, y, z) \mapsto (xy, xz, yz)$'nin görüntüsünü bulun. Yerel kapalı mıdır?
:::

::: exercise exr:mph-integral-not-finite-type {level=2}
1. $L$, bütün asalların kareköklerinin $\mathbb{Q}$ üzerinde ürettiği cisim olsun. $\operatorname{Spec} L \to \operatorname{Spec}\mathbb{Q}$'nun tam olduğunu ve sonlu tipli olmadığını gösterin.
2. $k$ bir cisim ve $R$, $n \ge 0$ için $k[x^{1/2^n}]$ halkalarının birleşimi olsun. $\operatorname{Spec} R \to \operatorname{Spec} k[x]$'in tam olduğunu gösterin. $x = 0$ üzerindeki lifinin tek bir nokta olduğunu ve bu lifin halkasının Noether olmadığını gösterin.
:::

::: exercise exr:mph-normal-double-cover {level=2}
$k$, $2 \ne 0$ olan bir cisim, $g \in k[x]$, $k[x]$'te kare olmayan bir polinom ve $A = k[x, y]/(y^2 - g)$ olsun.

1. $A$'nın bir tamlık bölgesi olduğunu ve kesirler cisminin $k(x)$ üzerindeki bir tabanının $1, y$ olduğunu gösterin.
2. $A$'nın, ancak ve ancak sabit olmayan bir $q$ polinomunun hiçbir $q^2$ karesi $g$'yi bölmüyorsa tam kapalı olduğunu gösterin.
3. $y^2 = x^3$ sivri noktalı eğrisinin normal olmadığını ve halkasında tek türlü çarpanlama olmadığını çıkarın. $x^2 + y^2 = 1$ çemberi normal midir?
:::

::: exercise exr:mph-count-images {level=2 compute=true}
$h : \mathbb{A}^2 \to \mathbb{A}^2$, hedefteki $u, v$ koordinatlarıyla, $(x, y) \mapsto (xy, x^2y + x)$ olsun.

1. $p \le 13$ için, $x, y \in \mathbb{F}_p$ olan $h(x, y)$ ikililerinin kümesini bulan bir program yazın.
2. Görüntüyü @alg:mph-image ile yerel kapalı kümelerin sonlu bir birleşimi olarak bulun. Onu 1. maddenin ikilileriyle karşılaştırın ve ikililerin sayısı için bir formül bulun.
3. Aynısını $(x, y) \mapsto (x^2, xy)$ ve tek sayı olan $p$ için yapın. Sayılar neden uyuşmaz?
:::

::: exercise exr:mph-lean {level=2 lean=true}
@prop:mph-finite-local önermesinin 3. maddesini Lean'de ifade edin ve ispatlayın: şemaların bir morfizması, ancak ve ancak tam ve yerel olarak sonlu tipli ise sonludur. “Yerel olarak” sözü bir fark yaratmaz, çünkü bir tam morfizma afindir ve bu yüzden kuazi kompakttır.
:::

::: lean exr:mph-lean
:::

::: exercise exr:mph-normal-not-geometric {level=3}
$k$, karakteristiği $p$ olan bir cisim ve $a \in k$, bir $p$'inci kuvvet olmayan bir eleman olsun. $\alpha^p = a$ ile $K = k(\alpha)$ olsun.

1. $p$ tek sayı ve $X = \operatorname{Spec} k[x, y]/(y^2 - x^p + a)$ olsun. $X$'in normal olduğunu ve $X_K$'nin bir tamlık şeması olduğunu, ama normal olmadığını gösterin.
2. $p = 2$ ve $X = \operatorname{Spec} k[x, y]/(x^2 - y^3 - a)$ olsun. Aynısını gösterin.
:::

::: exercise exr:mph-specialization {level=3}
Bir $X$ şemasının bir $C$ alt kümesi, her $x \in C$ için $\overline{\{x\}} \subseteq C$ ise *özelleşme altında kararlıdır*.

1. $X$ bir Noether şeması ve $C$ inşa edilebilir ve özelleşme altında kararlı olsun. $C$'nin kapalı olduğunu gösterin.
2. $f : X \to Y$, $Y$ Noether olmak üzere, sonlu tipli bir morfizma olsun. $f(X)$'in, ancak ve ancak özelleşme altında kararlı ise kapalı olduğunu gösterin.
3. Her $k$ cismi için, $\mathbb{A}^1_k$'nin özelleşme altında kararlı olan ve kapalı olmayan bir alt kümesini bulun.
:::

::: exercise exr:mph-dimension-closed-point {level=3}
$X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$ olsun.

1. $\dim X = 2$ olduğunu ve $x_0 = (px - 1)$'in, $X$'in $\dim\mathcal{O}_{X,x_0} = 1$ olan bir kapalı noktası olduğunu gösterin.
2. $\dim\mathcal{O}_{X,x_1} = 2$ olan bir $x_1$ kapalı noktası bulun.
3. $Z = \{x_0\}$ ve $Z = \{x_1\}$ kapalı alt kümelerinin $\dim Z + \operatorname{codim}(Z, X)$'in farklı değerlerini verdiğini gösterin. @prop:mph-dimension önermesinin hangi varsayımı sağlanmaz?
:::

::: exercise exr:mph-finitely-many-points {level=3}
$X$, $\mathbb{Z}$ üzerinde sonlu tipli bir şema ve $q$ bir asal kuvveti olsun.

1. $X$'in, kalan sınıfı cisminin $q$ elemanı olan yalnızca sonlu sayıda kapalı noktası olduğunu gösterin.
2. $X$, $\mathbb{A}^m_{\mathbb{Z}}$'nin bir kapalı alt şeması ve $q = p^n$ olsun. Bunlardan en çok $q^m/n$ tane olduğunu gösterin.
3. $X = \mathbb{A}^1_{\mathbb{Z}}$ için $q = 2, 3, 4, 5, 7, 8, 9$'a ait sayıları bulun.
:::

::: exercise exr:mph-ax {level=4 source=ax1969}
$k$ cebirsel kapalı bir cisim, $X$, $k$ üzerinde sonlu tipli bir şema ve $f : X \to X$ birebir bir $k$-morfizması olsun. $f$'nin örten olduğunu gösterin.

1. $X$ ve $f$'nin küçük bir halkadan geldiğini gösterin. $\mathbb{Z}$ üzerinde sonlu üreteçli bir $A \subseteq k$ alt halkası, $A$ üzerinde sonlu tipli bir $X_0$ şeması ve bir $f_0 : X_0 \to X_0$ $A$-morfizması vardır. $k$'ye taban değişimi $X$ ve $f$'yi verir.
2. $k$, $\mathbb{F}_p$'nin bir cebirsel kapanışı olsun. Değerleri $\mathbb{F}_{q^n}$'de olan noktaların sonlu kümelerini kullanın.
3. Genel olarak $E$, $f_0$'ın kendisiyle lif çarpımı ve $C \subseteq E$, $X_0 \to E$ köşegeninin görüntüsünün tümleyeni olsun. $C$'nin inşa edilebilir olduğunu ve $\operatorname{Spec} A$'nın jenerik noktası üzerinde noktası olmadığını gösterin.
4. $f$'nin örten olmadığını varsayın. $\operatorname{Spec} A$'nın, $f_0$'ın $s$ üzerindeki lifi 2. maddeyle çelişecek biçimde bir $s$ kapalı noktasını bulun.

Her örten $X \to X$ $k$-morfizması birebir midir?
:::

## Konuşalım

1. “Bir polinom dönüşümünün görüntüsü denklemlerle ve sıfırdan farklı olma koşullarıyla verilir.” Bu cümleyi bir arkadaşınıza $(x, y) \mapsto (x, xy)$ dönüşümüyle açıklayın. Gerçek sayılar için nerede geçersiz olur?
2. Sonlu bir morfizma, kuazi sonlu bir morfizma ve lifleri sonsuz olan bir morfizma: tabanın noktası hareket ettiğinde lifin bir noktasına neler olabileceğini betimleyin.
3. $\mathbb{Z}$ üzerindeki bir denklem hakkında, karakteristik $0$'daki çözümlerinden ne öğrenirsiniz? Neyi öğrenmezsiniz?

Proje: $\mathbb{Z}[x, y]$'de üç polinom seçin. $20$'den küçük asallar üzerinde derecesi $1$, $2$ ve $3$ olan kapalı noktaları sayın. Sayıları doğrununkilerle karşılaştırın ve farkı betimleyin.

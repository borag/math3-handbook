---
title: "Çarpımlar ve limitler"
source: content/A10-homological-algebra/06-group-cohomology/07-grco-cup.md
source_hash: "bbd0e02c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kup çarpımı

$A$ ve $B$, $G$-modülleri olsun. Bu kısımda $A \otimes B$, $g(a \otimes b) = ga \otimes gb$ etkisiyle, $\mathbb{Z}$ üzerinde tensör çarpımıdır. $A$'nın bir değişmezi ile $B$'nin bir değişmezinin çarpımı, $A \otimes B$'nin bir değişmezidir. Bu çarpımı bütün derecelere **grup kohomolojisinde kup çarpımı** (cup product in group cohomology) genişletir.

::: definition def:grco-cup (Kup çarpımı) {lean="none: Mathlib has no the cup product on group cohomology"}
$x \in C^p(G, A)$ ve $y \in C^q(G, B)$ olsun. Bunların *kup çarpımı* $x \cup y \in C^{p+q}(G, A \otimes B)$ şudur:
$$ (x \cup y)(g_1, \dots, g_{p+q}) = x(g_1, \dots, g_p) \otimes g_1 \cdots g_p \, y(g_{p+1}, \dots, g_{p+q}) . $$ {#eq:grco-cup}
:::

Formülü @eq:grco-bar-homogeneous içindeki demetler üzerinde kullanmak daha kolaydır. $X\colon F_p \to A$, $X([g_1 | \cdots | g_p]) = x(g_1, \dots, g_p)$ olan, $G$-modüllerinin homomorfizması olsun ve $Y\colon F_q \to B$, $y$'ye ait olsun. O zaman $x \cup y$ şuna aittir:
$$ (X \cup Y)(g_0, \dots, g_{p+q}) = X(g_0, \dots, g_p) \otimes Y(g_p, \dots, g_{p+q}) . $$ {#eq:grco-cup-homogeneous}
Demek ki bir yol $g_p$ köşesinden kesilir. Birinci parça $X$'e, ikincisi $Y$'ye gider.

::: proposition prop:grco-cup-rules (Kup çarpımının kuralları) {lean="none: the statement uses the cup product on group cohomology, which Mathlib does not have"}
1. $d(x \cup y) = dx \cup y + (-1)^p x \cup dy$'dir. Demek ki çift doğrusal bir $H^p(G, A) \times H^q(G, B) \to H^{p+q}(G, A \otimes B)$ çarpımı vardır.
2. Çarpım birleşmelidir ve $1 \in H^0(G, \mathbb{Z})$ onun birim elemanıdır.
3. $0 \to A' \to A \to A'' \to 0$ tam olsun ve $\otimes B$'den sonra tam kalsın. O zaman $x \in H^p(G, A'')$ için $\delta(x \cup y) = \delta(x) \cup y$'dir. Dizi $B \otimes$'den sonra tam kalıyorsa $y \in H^q(G, B)$ için $\delta(y \cup x) = (-1)^q y \cup \delta(x)$'tir.
4. $t\colon B \otimes A \to A \otimes B$ çarpanların yerlerini değiştirsin. O zaman $t(y \cup x) = (-1)^{pq} x \cup y$'dir.
5. $G$'nin bir $H$ alt grubu için $\operatorname{res}(x \cup y) = \operatorname{res}(x) \cup \operatorname{res}(y)$'dir. İndeks sonluysa $z \in H^p(H, A)$ için $\operatorname{cor}(z \cup \operatorname{res}(y)) = \operatorname{cor}(z) \cup y$'dir.
:::

::: proof
*Madde 1.* @eq:grco-cup-homogeneous içinde her seferinde bir elemanı atın. $(g_0, \dots, g_{p+q+1})$'de hesaplanan $dX \cup Y$'de $g_0, \dots, g_{p+1}$ elemanları atılır. $i \leq p$ olan terimler $d(X \cup Y)$'de geçer. $i = p+1$ terimi $(-1)^{p+1} X(g_0, \dots, g_p) \otimes Y(g_{p+1}, \dots)$'dir. $(-1)^pX \cup dY$'de $g_p, \dots, g_{p+q+1}$ elemanları atılır. Birinci terim $(-1)^pX(g_0, \dots, g_p) \otimes Y(g_{p+1}, \dots)$'dir, ötekiler ise aynı işaretlerle $d(X \cup Y)$'de geçer. Fazladan iki terim sadeleşir. Demek ki koçevrimlerin bir çarpımı bir koçevrimdir ve bir koçevrimin bir kosınırla çarpımı bir kosınırdır.

*Madde 2.* Bu, @eq:grco-cup-homogeneous eşitliğinden çıkar: üç çarpan bir yolu iki köşeden keser.

*Madde 3.* $X$ koçevrimini, değerleri $A$'da olan bir $\tilde X$ kozincirine kaldırın. Bölüm 1'deki $\delta$ kuralı gereğince $d\tilde X$, $\delta(x)$ için bir koçevrimdir. $\tilde X \cup Y$ kozinciri $X \cup Y$'yi kaldırır ve madde 1 gereğince $d(\tilde X \cup Y) = d\tilde X \cup Y$'dir. Öteki sırada $d(Y \cup \tilde X) = (-1)^qY \cup d\tilde X$'tir.

*Madde 4.* $F$ bar çözülümü olsun. $\mathbb{Z}$ üzerindeki $F \otimes F$ kompleksi, $G$'nin köşegen etkisiyle, serbest $G$-modüllerinden oluşur: $G$, $F_p \otimes F_q$'nun bir tabanı olan $G^{p+1} \times G^{q+1}$ kümesi üzerinde serbest etki eder. $F \to \mathbb{Z}$ morfizması, değişmeli grupların komplekslerinin bir homotopi denkliğidir ve $F \otimes F \to \mathbb{Z} \otimes \mathbb{Z} = \mathbb{Z}$ de öyledir. Demek ki $F \otimes F$, $\mathbb{Z}$'nin bir serbest çözülümüdür. Şu dönüşüm
$$ \Delta(g_0, \dots, g_n) = \sum_{p=0}^{n} (g_0, \dots, g_p) \otimes (g_p, \dots, g_n) $$
madde 1'deki hesap gereğince, komplekslerin bir $F \to F \otimes F$ morfizmasıdır. $a \in F_p$ ve $b \in F_q$ için $\tau(a \otimes b) = (-1)^{pq} b \otimes a$ yer değiştirmesi de öyledir. $\Delta$ ve $\tau\Delta$ morfizmaları $\mathbb{Z}$'nin birim dönüşümünü kaldırır, dolayısıyla homotoptur (@thm:resl-comparison). $X$ ve $Y$ koçevrimler olsun. O zaman $F_q \otimes F_p$'nin dışında $0$ olan $Y \otimes X$, $F \otimes F$ üzerinde bir koçevrimdir ve $Y \cup X = (Y \otimes X)\Delta$'dır. Demek ki $t(Y \cup X)$'in sınıfı şununkiyle aynıdır:
$$ t(Y \otimes X)\tau\Delta = (-1)^{pq}(X \otimes Y)\Delta = (-1)^{pq} X \cup Y . $$

*Madde 5.* Birinci kural kozincirler için geçerlidir. İkincisi için $Z$, $H$-doğrusal ve $Y$, $G$-doğrusal olsun. O zaman $c \in F_{p+q}$ olmak üzere $\Delta(c)$'nin her $c' \otimes c''$ terimi için $g(Z \otimes Y)(g^{-1}c' \otimes g^{-1}c'') = gZ(g^{-1}c') \otimes Y(c'')$'dir. $g$ üzerinden toplam $\operatorname{Tr}(Z \cup Y) = \operatorname{Tr}(Z) \cup Y$ verir.
:::

$R$, üzerinde $G$'nin halka otomorfizmalarıyla etki ettiği değişmeli bir halka olsun. O zaman $R \otimes R \to R$ çarpması $H^\ast(G, R) = \bigoplus_n H^n(G, R)$'yi bir dereceli halka yapar ve onda $yx = (-1)^{pq}xy$'dir.

::: proposition prop:grco-cyclic-ring (Devirli bir grubun kohomoloji halkası) {lean="none: the statement uses the cup product on group cohomology, which Mathlib does not have"}
$H^\ast(C_n, \mathbb{Z}) = \mathbb{Z}[t]/(nt)$'dir; burada $t$, $2$ dereceli bir üreteçtir. Her $A$ $C_n$-modülü ve $i \geq 1$ için $x \mapsto t \cup x$, bir $H^i(C_n, A) \to H^{i+2}(C_n, A)$ izomorfizmasıdır.
:::

::: proof
$G = C_n$ olsun. @thm:grco-cyclic teoremindeki $0 \to \mathbb{Z} \xrightarrow{N} \mathbb{Z}[G] \xrightarrow{s-1} \mathbb{Z}[G] \xrightarrow{\varepsilon} \mathbb{Z} \to 0$ tam dizisi serbest Abel gruplarından oluşur. Orta terimi $\mathbb{Z}[G]$ olan iki kısa tam diziden yapılmıştır ve bunlar $\otimes A$'dan sonra tam kalır. $g \otimes a \mapsto g \otimes g^{-1}a$ dönüşümü, $\mathbb{Z}[G] \otimes A$'dan, yalnızca birinci çarpan üzerindeki etkiyle alınan aynı gruba bir izomorfizmadır. $G$ sonlu olduğundan bu modül $\operatorname{Coind}_1^GA$'dır ve kohomolojisi pozitif derecelerde $0$'dır. Demek ki iki bağlantı dönüşümü
$$ H^i(G, A) \xrightarrow{\ \delta\ } H^{i+1}(G, I_G \otimes A) \xrightarrow{\ \delta\ } H^{i+2}(G, A) $$
$i \geq 1$ için izomorfizmalardır ve $i = 0$ için örtendir. $t = \delta\delta(1) \in H^2(G, \mathbb{Z})$ olsun. @prop:grco-cup-rules önermesinin 3. maddesi gereğince $\delta\delta(x) = \delta\delta(1 \cup x) = t \cup x$'tir. $A = \mathbb{Z}$ için $\mathbb{Z} = H^0 \to H^2 \cong \mathbb{Z}/n$ dönüşümü örtendir, dolayısıyla $t$, $H^2$'yi üretir. O zaman bütün $i \geq 1$ için $t^i$, $H^{2i} \cong \mathbb{Z}/n$'yi üretir ve tek sayı olan derecelerdekiler $0$'dır.
:::

## Profinit gruplar

Bir *profinit grup*, sonlu grupların bir $G = \varprojlim G_i$ limitidir. Topolojisi, $G \to G_i$ dönüşümlerinin çekirdeklerinin ve onların sonlu kesişimlerinin $1$'in bir komşuluk tabanı olduğu topolojidir. Demek ki açık normal $U$ alt grupları böyle bir taban oluşturur ve her $G/U$ sonludur. Grup kompakttır, çünkü sonlu kümelerin bir çarpımının kapalı bir alt kümesidir. Ayrıca $G = \varprojlim G/U$'dur: $G$'den bu limite giden dönüşüm birebirdir, çünkü bütün $U$'ların kesişimi $1$'dir. Örtendir, çünkü görüntüsü kompakt ve yoğundur. İki örnek, $\widehat{\mathbb{Z}} = \varprojlim \mathbb{Z}/n$ (@fig:grco-profinite) ve sonsuz bir Galois genişlemesinin Galois grubudur.

::: definition def:grco-discrete (Ayrık modül) {lean="none: the definition is left to a later pass, with the results that use it"}
$G$ bir profinit grup olsun. Her elemanının sabitleyeni açık olan bir $A$ $G$-modülüne **profinit grup üzerinde ayrık modül** (discrete module) ya da ayrık $G$-modülü denir. $C^n_c(G, A)$, $A$'nın topolojisi ayrık topoloji olmak üzere *sürekli* $G^n \to A$ fonksiyonlarının grubu olsun. Diferansiyeli @eq:grco-cochain olan $C^\bullet_c(G, A)$ kompleksinin kohomolojisi $H^n(G, A)$'dır. $G \times A \to A$ etkisi süreklidir, çünkü sabitleyenler açıktır. Demek ki sürekli bir fonksiyonun diferansiyeli süreklidir.
:::

Bir modül, ancak ve ancak açık normal $U$'lar üzerinden $A = \bigcup_U A^U$ ise ayrıktır. Bir profinit grup için $H^n(G, A)$ simgesi her zaman bu anlamdadır. $G$ sonluysa bu, eski anlamdır.

::: theorem thm:grco-profinite (Bir profinit grubun kohomolojisi) {lean="none: the statement uses the cohomology of profinite groups with discrete modules, which Mathlib does not have"}
$G$ bir profinit grup ve $A$ bir ayrık $G$-modülü olsun.

1. Açık normal $U$ alt grupları üzerinden, $V \subseteq U$ için bir kozincirin $G/V \to G/U$ ile bileşkesini alan dönüşümlerle, $H^n(G, A) = \varinjlim_U H^n(G/U, A^U)$'dur.
2. $A \mapsto H^n(G, A)$ funktörleri, $A \mapsto A^G$'nin ayrık $G$-modülleri kategorisi üzerindeki türetilmiş funktörleridir.
:::

::: proof
*Madde 1.* $G/U$'nun, değerleri $A^U$'da olan bir kozinciri $G^n$ üzerinde sürekli bir fonksiyon verir. Her sürekli $f\colon G^n \to A$'nın böyle ortaya çıktığını gösteririz. Her $x \in G^n$ noktasının etrafında, $f$'nin $xV^n$ üzerinde sabit olduğu açık normal bir $V$ vardır. Kompaktlık gereğince sonlu sayıda $x_iV_i^n$ kümesi $G^n$'yi örter. Demek ki $f$'nin sonlu sayıda değeri vardır. $U$, bütün $V_i$'lerin içinde ve bu değerlerin sabitleyenlerinin içinde olan açık normal bir alt grup olsun. $x \in x_iV_i^n$ ise $xU^n \subseteq x_iV_i^n$'dir, dolayısıyla $f$, $xU^n$ üzerinde sabittir ve değerleri $A^U$'dadır. Demek ki $C^n_c(G, A)$, $C^n(G/U, A^U)$ gruplarının birleşimidir ve bu bir filtreli kolimittir. Kohomoloji filtreli kolimitlerle değişmelidir (@prop:lexh-filtered).

*Madde 2.* $0 \to A \to B \to C \to 0$, ayrık modüllerin bir tam dizisi olsun. $0 \to C^n_c(G, A) \to C^n_c(G, B) \to C^n_c(G, C) \to 0$ dizisi tamdır: $C$'ye giden sürekli bir fonksiyonun, ön görüntüler seçen herhangi bir $C \to B$ küme dönüşümüyle bileşkesini alın. Demek ki $H^n(G, -)$'ler bir delta funktörü oluşturur ve $H^0(G, A) = A^G$'dir.

$C(G, A)$, $(g\varphi)(x) = \varphi(xg)$ ile sürekli $\varphi\colon G \to A$ fonksiyonlarının modülü olsun. $n = 1$ için madde 1 gereğince her $\varphi$, açık normal bir $U$'nun yan kümeleri üzerinde sabittir, dolayısıyla $U$ onu sabit bırakır ve modül ayrıktır. $a \mapsto (x \mapsto xa)$ dönüşümü $A$'yı $C(G, A)$'nın içine gömer. $n \geq 1$ olmak üzere $f \in C^n_c(G, C(G, A))$ için şöyle koyun:
$$ (\sigma f)(g_1, \dots, g_{n-1})(x) = f(x, g_1, \dots, g_{n-1})(1) . $$
Madde 1 gereğince, $f$'nin $U^n$'nin yan kümeleri üzerinde sabit olduğu açık normal bir $U$ vardır. Demek ki $\sigma f$, değerleri $C(G, A)$'da olan sürekli bir fonksiyondur. $\sigma(df)(g_1, \dots, g_n)(x) = (df)(x, g_1, \dots, g_n)(1)$'de birinci terim $(xf(g_1, \dots, g_n))(1) = f(g_1, \dots, g_n)(x)$'tir. Öteki terimler $-d(\sigma f)(g_1, \dots, g_n)(x)$'inkilerdir. Demek ki pozitif derecelerde $d\sigma + \sigma d = 1$'dir ve $n \geq 1$ için $H^n(G, C(G, A)) = 0$'dır. Demek ki delta funktörü pozitif derecelerde silinebilirdir.

$I$ injektif bir $G$-modülüyse $\bigcup_U I^U$, ayrık modüller kategorisinde injektiftir, çünkü $I \mapsto \bigcup_U I^U$ içermenin sağ eşleniğidir (@prop:resl-adjoint). Demek ki bu kategorinin yeterince injektif nesnesi vardır ve iddiayı @cor:drvf-universal verir.
:::

::: figure fig:grco-profinite {fig=a10-grco-profinite width=0.95}
$\widehat{\mathbb{Z}}$'nin sonlu bölüm grupları: $2$, $4$ ve $8$ noktalı halkalar olarak $\mathbb{Z}/2$, $\mathbb{Z}/4$, $\mathbb{Z}/8$ grupları. Limit üzerindeki sürekli bir fonksiyon, değerlerini zaten tek bir halka üzerinde alır. Renkli noktalar $\mathbb{Z}/4$ üzerinde böyle bir fonksiyonu ve onun $\mathbb{Z}/8$'e geri çekmesini gösterir.
:::

@cor:grco-annihilate gereğince, $n \geq 1$ olan $H^n(G, A)$ grupları sonlu mertebeli elemanlardan oluşur. Demek ki $\mathbb{Q}$ aşikâr modülü için $H^n(G, \mathbb{Q}) = 0$'dır ve $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ şunu verir:
$$ H^2(G, \mathbb{Z}) \cong H^1(G, \mathbb{Q}/\mathbb{Z}) = \operatorname{Hom}_c(G, \mathbb{Q}/\mathbb{Z}) , $$ {#eq:grco-characters}
bu, sürekli homomorfizmaların grubudur. $G = \widehat{\mathbb{Z}}$ için bu $\mathbb{Q}/\mathbb{Z}$'dir, çünkü böyle bir homomorfizma $1$'deki değeriyle verilir. Sonsuz $\mathbb{Z}$ grubu için $H^2(\mathbb{Z}, \mathbb{Z}) = 0$'dır. Demek ki $\widehat{\mathbb{Z}}$'nin ve onun yoğun $\mathbb{Z}$ alt grubunun kohomolojileri farklıdır.

::: check chk:grco-cup
1. $x \in H^1(G, \mathbb{Z})$ olsun. $2(x \cup x) = 0$ olması neden doğrudur?
2. $x \mapsto t \cup x$, bir $H^0(C_n, A) \to H^2(C_n, A)$ izomorfizması da mıdır?
3. Aşikâr etki için $H^1(\widehat{\mathbb{Z}}, \mathbb{Z}/n)$'yi bulun.
:::

---
title: "Kapalı noktalar"
source: content/G13-schemes/05-properties-of-morphisms/05-mph-closed-points.md
source_hash: "3cb23593"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küçük bir cisim üzerindeki bir doğrunun noktaları

$\mathbb{A}^1_{\mathbb{F}_2} = \operatorname{Spec}\mathbb{F}_2[x]$'in kapalı noktaları $\mathbb{F}_2[x]$'in maksimal idealleridir. Her biri monik indirgenemez tek bir $g$ polinomuyla üretilir ve $\mathbb{F}_2[x]/(g)$ kalan sınıfı cisminin, $d = \deg g$ için, $2^d$ elemanı vardır. $x$ ve $x + 1$ polinomları, koordinatları $\mathbb{F}_2$'de olan iki noktayı verir. $(x^2 + x + 1)$ noktası $\mathbb{F}_2$ üzerinde görünmez. $\mathbb{F}_4$'ün, $\mathbb{F}_2$'nin dışındaki, eşlenik olan iki elemanına aittir. @fig:mph-closed-points $5$ derecesine kadar olan noktaları gösterir.

::: figure fig:mph-closed-points {fig=g13-mph-closed-points width=0.95}
$\mathbb{F}_2$ üzerindeki $\mathbb{A}^1$'in, kalan sınıfı cisminin derecesine göre sıralanmış kapalı noktaları. Derecesi $d$ olan bir nokta, tek bir çerçeve içinde $\mathbb{F}_{2^d}$'nin $d$ eşlenik elemanı olarak çizilmiştir.
:::

Genel bir şemada kapalı noktalar seyrek olabilir. $\operatorname{Spec}\mathbb{Z}_{(p)}$ şemasının iki noktası ve tek bir kapalı noktası vardır. $\{(0)\}$ açık kümesi şemanın hiçbir kapalı noktasını içermez. Kapalı noktası olmayan boş olmayan şemalar bile vardır (@exr:schm-no-closed-point). Bir cisim üzerinde ya da $\mathbb{Z}$ üzerinde sonlu tipli şemalar için bu olmaz.

## Kapalı noktalar kalan sınıfı cisimlerinden tanınır

::: proposition prop:mph-closed-points (Kapalı noktalar ve kalan sınıfı cisimleri) {lean="none: the proof is long and is left to a later pass"}
$S$, bir $k$ cismi için $\operatorname{Spec} k$ ya da $\operatorname{Spec}\mathbb{Z}$ olsun. $X$, $S$ üzerinde yerel olarak sonlu tipli bir şema olsun.

1. $S = \operatorname{Spec} k$ için bir $x \in X$ noktası, ancak ve ancak $\kappa(x)$, $k$'nin sonlu bir genişlemesi ise kapalıdır. $S = \operatorname{Spec}\mathbb{Z}$ için bir $x$ noktası, ancak ve ancak $\kappa(x)$ sonlu bir cisim ise kapalıdır.
2. $U \subseteq X$ açık ise $U$'nun, $U$'da kapalı olan bir noktası $X$'te kapalıdır.
3. $X$'in kapalı noktaları $X$'in her kapalı alt kümesinde yoğundur: $Z$ kapalı, $U$ açık ve $Z \cap U \ne \varnothing$ ise $Z \cap U$, $X$'in bir kapalı noktasını içerir.
4. $Y$ de $S$ üzerinde yerel olarak sonlu tipli olsun. O zaman her $X \to Y$ $S$-morfizması kapalı noktaları kapalı noktalara götürür.
:::

::: proof
$S$'nin iki durumu için, $\kappa(x)$ cismi $k$ üzerinde sonlu ise ya da sonlu bir cisim ise $\kappa(x)$'e *küçük* deriz.

*Bir afin açık kümenin bir kapalı noktasının kalan sınıfı cismi küçüktür.* $U = \operatorname{Spec} A$ bir afin açık küme olsun. O zaman $A$, $k$ üzerinde ya da $\mathbb{Z}$ üzerinde sonlu üreteçli bir cebirdir. $U$'nun bir kapalı noktası $A$'nın bir $\mathfrak{m}$ maksimal idealidir. $A/\mathfrak{m}$ cismi @prop:nlst-residue-fields gereğince $k$ üzerinde sonludur ya da @prop:nlst-z-residue gereğince sonlu bir cisimdir.

*Kalan sınıfı cismi küçük olan bir nokta $X$'te kapalıdır.* $\kappa(x)$ küçük ve $U = \operatorname{Spec} A$, $x$'i içeren herhangi bir afin açık küme olsun. $x$, $A$'nın $\mathfrak{p}$ asalı olsun. $S = \operatorname{Spec} k$ ise $k \subseteq A/\mathfrak{p} \subseteq \kappa(x)$'tir. $A/\mathfrak{p}$ tamlık bölgesi $k$ cismi üzerinde tamdır, dolayısıyla bir cisimdir (@prop:intx-field). $S = \operatorname{Spec}\mathbb{Z}$ ise $A/\mathfrak{p}$ sonlu bir tamlık bölgesidir, dolayısıyla bir cisimdir. Her iki durumda $\mathfrak{p}$ maksimaldir ve $x$, $U$'da kapalıdır. $x$'i içermeyen bir afin açık küme $\{x\}$ kümesiyle kesişmez. Demek ki $\{x\}$ bir açık örtünün her üyesinde kapalıdır ve $x$, $X$'te kapalıdır.

Şimdi 1. madde ve 2. madde çıkar. $x$ bir $U$ açık kümesinde kapalı ise $x \in U'$ olan her $U' \subseteq U$ afin açık kümesinde kapalıdır. Demek ki $\kappa(x)$ küçüktür ve $x$, $X$'te kapalıdır.

Madde 3 için $Z$ ile kesişen bir $U' \subseteq U$ afin açık kümesi alın. $Z \cap U'$ kümesi bir afin şemanın boş olmayan kapalı bir alt kümesidir, dolayısıyla halkasının bir maksimal idealini, yani $U'$'nün bir kapalı noktasını içerir. Madde 2 gereğince bu nokta $X$'te kapalıdır.

Madde 4 için $x$ kapalı ve $y$ onun görüntüsü olsun. O zaman $\kappa(y)$, $\kappa(x)$'in bir alt cismidir ve $S = \operatorname{Spec} k$ ise $k$'yi içerir. Demek ki $\kappa(y)$ küçüktür.
:::

Cebirsel kapalı bir $k$ cismi için 1. madde $\kappa(x) = k$ verir ve @lem:schm-closed-points lemmasını geri elde ederiz. Madde 4, varyetelerin bir morfizmasının kapalı noktalar üzerindeki etkisiyle betimlenebilmesinin nedenidir. Sonlu tip olmadan geçersizdir: $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ morfizması bir kapalı noktayı jenerik noktaya götürür.

## Kapalı noktaları sayma

$k$ bir cisim ve $X$, $k$ üzerinde yerel olarak sonlu tipli olsun. Bir $x$ kapalı noktasının *derecesi* $[\kappa(x) : k]$'dir. $k = \mathbb{F}_q$ için $N_d$, $X$'in derecesi $d$ olan kapalı noktalarının sayısı olsun.

::: proposition prop:mph-count (Değerli noktalar ve kapalı noktalar) {lean="none: the proof is long and is left to a later pass"}
$X$, $\mathbb{F}_q$ üzerinde sonlu tipli bir şema olsun. O zaman her $N_d$ sonludur ve $\mathbb{F}_{q^n}$ değerli noktaların sayısı için şu geçerlidir:
$$ |X(\mathbb{F}_{q^n})| = \sum_{d \mid n} d\,N_d . $$ {#eq:mph-count}
Burada $X(\mathbb{F}_{q^n})$, $\operatorname{Spec}\mathbb{F}_{q^n} \to X$ $\mathbb{F}_q$-morfizmalarının kümesini gösterir.
:::

::: proof
@prop:schm-points gereğince $X(\mathbb{F}_{q^n})$'nin bir elemanı, $\mathbb{F}_q$ üzerinde bir $\kappa(x) \to \mathbb{F}_{q^n}$ homomorfizmasıyla birlikte bir $x \in X$ noktasıdır. Demek ki $\kappa(x)$ sonlu bir cisimdir ve $x$, @prop:mph-closed-points gereğince kapalıdır. $d$ onun derecesi olsun. $\mathbb{F}_{q^n}$ cismi, ancak ve ancak $d$, $n$'yi bölüyorsa $\mathbb{F}_{q^d}$'yi içerir. Bu durumda $d$ homomorfizma vardır, çünkü $a \mapsto a^q$ dönüşümünün kuvvetleri $\mathbb{F}_{q^d}$'nin $\mathbb{F}_q$ üzerindeki $d$ otomorfizmasının hepsini verir. Bu, formülü ispatlar.

$X(\mathbb{F}_{q^n})$ kümesi sonludur. Gerçekten, $X$ afin açık kümelerin sonlu bir birleşimidir ve $A$'nın $m$ üretecinin olduğu $U = \operatorname{Spec} A$ için en çok $q^{nm}$ tane $A \to \mathbb{F}_{q^n}$ homomorfizması vardır. Demek ki $n = d$ için formül gereğince $N_d$ sonludur.
:::

::: example ex:mph-count-line (Doğru ve düzlem)
1. Doğru için $|X(\mathbb{F}_{2^n})| = 2^n$'dir. Demek ki
$$ 2 = N_1 , \quad 4 = N_1 + 2N_2 , \quad 8 = N_1 + 3N_3 , \quad 16 = N_1 + 2N_2 + 4N_4 , \quad 32 = N_1 + 5N_5 . $$ {#eq:mph-count-line}
Bu, $N_1, \dots, N_5 = 2, 1, 2, 3, 6$ verir.
2. Düzlem için $|X(\mathbb{F}_{2^n})| = 4^n$'dir. Demek ki $N_1 = 4$, $N_2 = (16 - 4)/2 = 6$ ve $N_3 = (64 - 4)/3 = 20$'dir. Böyle bir nokta için tek bir polinom yoktur. $\omega^2 + \omega + 1 = 0$ olmak üzere, $x = y = \omega$ olan, derecesi $2$ olan nokta $(x^2 + x + 1, y - x)$ idealidir.
:::

::: example ex:mph-count-circle (Yedi elemanlı bir cisim üzerinde çember)
$X$, $\mathbb{F}_7$ üzerinde $x^2 + y^2 = 1$ çemberi olsun. @sec:fpr-opening kısmındaki sayma gereğince $\mathbb{F}_7$'de $8$ çözüm vardır, çünkü $-1$ orada bir kare değildir. $\mathbb{F}_{49}$'da $i^2 = -1$ olan bir $i$ elemanı vardır. $(-1, 0)$'dan geçen doğrularla aynı sayma $49 + 1 - 2 = 48$ çözüm verir. Demek ki $N_1 = 8$ ve $N_2 = (48 - 8)/2 = 20$'dir.
:::

$\mathbb{Z}$ üzerinde, $\mathbb{A}^1_{\mathbb{Z}}$'nin kapalı noktaları, $g$, $p$ modülünde indirgenemez olmak üzere $(p, g)$ idealleridir. Bütün kalan sınıfı cisimleri sonludur. Bir $q$ sayısı için yalnızca sonlu sayıda kapalı noktanın kalan sınıfı cisminin $q$ elemanı vardır (@exr:mph-finitely-many-points). Demek ki bütün kapalı noktalar üzerinden, her biri için tek bir çarpanla, bir çarpım oluşturabiliriz. $\operatorname{Spec}\mathbb{Z}$ için bu, Riemann'ın zeta fonksiyonuna götürür.

::: check chk:mph-closed-points
1. $\mathbb{F}_3$ üzerindeki doğru için $N_1$, $N_2$ ve $N_3$'ü bulun.
2. $\operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2 + 1)$'in hangi noktaları kapalıdır? Şemanın, kalan sınıfı cismi $\mathbb{R}$ olan bir noktası var mıdır?
3. $\mathbb{A}^1_{\mathbb{Z}}$'nin $(2x - 1)$ noktasının kalan sınıfı cismi $\mathbb{Q}$'dur. Kapalı olmadığını doğrudan gösterin.
4. $X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$ olsun. $X$'in, $\operatorname{Spec}\mathbb{Z}_{(p)}$'deki görüntüsü jenerik nokta olan bir kapalı noktasını bulun. Bu neden @prop:mph-closed-points önermesinin 4. maddesiyle çelişmez?
:::

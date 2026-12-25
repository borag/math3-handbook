---
title: "Yeterince injektif nesne"
source: content/A10-homological-algebra/03-resolutions/05-resl-enough-injectives.md
source_hash: "331dd61f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Demetler

$X$ bir topolojik uzay ve $\mathsf{Sh}(X, \mathsf{Ab})$, $X$ üzerindeki değişmeli grupların demetlerinin kategorisi olsun. Her noktada bir demetin tek bir grubu, yani sapı vardır ve her sapı bölünebilir bir grubun içine gömebiliriz.

$x \in X$ ve $E$ bir değişmeli grup olsun. $x_\ast E$ gökdelen demetinin (@def:shv-skyscraper) kesitleri, $x$'i içeren açık kümeler üzerinde $E$, ötekiler üzerinde $0$'dır. Bir $\mathcal{F}$ demeti için şu doğal izomorfizma vardır:
$$ \operatorname{Hom}(\mathcal{F}, x_\ast E) \cong \operatorname{Hom}(\mathcal{F}_x, E) . $$ {#eq:resl-skyscraper-adjoint}
Gerçekten, bir $\mathcal{F} \to x_\ast E$ morfizması, her açık $U \ni x$ için bir tane olmak üzere, kısıtlamalarla uyumlu $\mathcal{F}(U) \to E$ homomorfizmalarından oluşan bir ailedir. Sapın evrensel özelliği gereğince (@def:shv-stalk) böyle bir aile, $\mathcal{F}_x$ sapından çıkan tek bir homomorfizmadır. Demek ki $x_\ast$, sap funktörünün sağ eşleniğidir ve sap funktörü iki yandan tamdır (@thm:shv-abelian).

::: theorem thm:resl-sheaves (Demetlerde yeterince injektif nesne vardır) {lean="none: the statement uses the category of sheaves of abelian groups on a space as an abelian category with its derived functors, which Mathlib does not have"}
$X$ bir topolojik uzay olsun. $X$ üzerindeki değişmeli grupların her demetinden, $E_x$ bölünebilir gruplar olmak üzere $\prod_{x \in X} x_\ast E_x$ biçimindeki injektif bir demete bir mono vardır.
:::

::: proof
$\mathcal{F}$ bir demet olsun. Her $x$ için bölünebilir bir gruba giden bir $j_x\colon \mathcal{F}_x \to E_x$ monosu seçin ($R = \mathbb{Z}$ için @thm:injf-enough-injectives ve @thm:injf-pid-divisible). $x_\ast E_x$ demeti @prop:resl-adjoint gereğince injektiftir. Demetlerin limitleri kesitler üzerinde alınır, dolayısıyla $\mathcal{I} = \prod_x x_\ast E_x$ çarpımı $\mathcal{I}(U) = \prod_{x \in U} E_x$ olan demettir ve injektif nesnelerin bir çarpımı olarak injektiftir (@exr:resl-product). @eq:resl-skyscraper-adjoint gereğince $j_x$'ler bir $\mathcal{F} \to \mathcal{I}$ morfizması verir. Bu, bir $s \in \mathcal{F}(U)$ kesitini, $x \in U$ olan $j_x(s_x)$'lerin ailesine gönderir. Bütün $j_x(s_x)$'ler $0$ ise $s$'nin bütün filizleri $0$'dır ve $s = 0$'dır (@prop:shv-germs-equal). Demek ki morfizma kesitler üzerinde birebirdir ve monodur.
:::

$\mathcal{I}$'nin bir kesiti, @fig:resl-skyscrapers içindeki gibi, her nokta için tek bir elemanın herhangi bir seçimidir. Bu bölümde $\underline{\mathbb{Z}}$ sabit demeti (@def:shv-constant) için $\mathbb{Z}$ yazarız.

::: figure fig:resl-skyscrapers {fig=a10-resl-skyscrapers width=0.95}
Bir doğru üzerindeki $\mathbb{Z}$ sabit demeti, $x_\ast\mathbb{Q}$ gökdelen demetlerinin çarpımının içinde. Solda: $\mathbb{Z}$'nin bir açık aralık üzerindeki bir kesitinin değeri bütün noktalarda aynıdır. Sağda: çarpımın bir kesitinin her noktada herhangi bir rasyonel değeri vardır.
:::

::: example ex:resl-sierpinski (Sierpiński uzayı)
$S = \{0, 1\}$ olsun; açık kümeler $\varnothing$, $\{1\}$ ve $S$'dir. $S$ üzerindeki değişmeli grupların bir demeti bir $\mathcal{F}(S) \to \mathcal{F}(\{1\})$ homomorfizmasıdır (@prop:shv-sierpinski). $0$'daki sap $\mathcal{F}(S)$, $1$'deki sap $\mathcal{F}(\{1\})$'dir. Gökdelenler $0_\ast E = (E \to 0)$ ve $1_\ast E = (E \xrightarrow{1} E)$, sabit demet $\mathbb{Z} = (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$'dir. Buradan $0 \to \mathbb{Z} \to 1_\ast\mathbb{Q} \to 1_\ast(\mathbb{Q}/\mathbb{Z}) \to 0$ bir injektif çözülümdür: her sap üzerinde @ex:resl-z-injective örneğindeki dizidir.

$E_0 = E_1 = \mathbb{Q}$ ile @thm:resl-sheaves teoreminin ispatı daha büyük $\mathcal{I} = 0_\ast\mathbb{Q} \times 1_\ast\mathbb{Q}$ demetini verir; bu, $(a, b) \mapsto b$ ile $(\mathbb{Q}^2 \to \mathbb{Q})$'dur. Bir $n$ tam sayısı $S$ üzerinde $(n, n)$'ye, $\{1\}$ üzerinde $n$'ye gider. $(a, b) \mapsto (a - b,\ b + \mathbb{Z})$ dönüşümü, $\mathcal{I}/\mathbb{Z}$ bölüm demetinin $0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z})$ olduğunu gösterir. Bu injektiftir, dolayısıyla uzunluğu $1$ olan ikinci bir çözülümümüz vardır. @cor:resl-unique gereğince ikisi homotopi denktir. İkincinin iki teriminde de fazladan bir $0_\ast\mathbb{Q}$ toplam terimi vardır.
:::

## Çok az projektif nesne

::: proposition prop:resl-no-projectives (Çok az projektif demet) {lean="none: the statement uses the category of sheaves of abelian groups on a space as an abelian category with its derived functors, which Mathlib does not have"}
$\mathbb{R}$ uzayı üzerindeki $\mathbb{Z}$ sabit demeti, projektif bir demetin bir bölüm demeti değildir. Demek ki $\mathsf{Sh}(\mathbb{R}, \mathsf{Ab})$'de yeterince projektif nesne yoktur.
:::

Bir $U \subseteq \mathbb{R}$ açık kümesi için $\mathbb{Z}_U$, $\mathbb{Z}$'nin, $W$ üzerindeki kesitleri, bütün $x \in W \setminus U$ için $s_x = 0$ olan $s \in \mathbb{Z}(W)$'ler olan alt demeti olsun. Bu, filizler üzerinde bir koşuldur, dolayısıyla $\mathbb{Z}_U$ bir demettir. $U$'nun noktalarındaki sapı $\mathbb{Z}$'dir. Bir $x \notin U$ noktasında $\mathbb{Z}_U$'nun her filizi $0$'dır, dolayısıyla sap $0$'dır. @fig:resl-no-projective ihtiyacımız olan açık kümeleri gösterir.

::: figure fig:resl-no-projective {fig=a10-resl-no-projective width=0.95}
$V$ ve $\mathbb{R} \setminus \{0\}$ kümeleri doğruyu örter. $W$ aralığı, ikinci kümede olmayan $0$'ı ve $V$'de olmayan bir $w$ noktasını içerir.
:::

::: proof
$\pi\colon \mathcal{P} \to \mathbb{Z}$ projektif bir demetten çıkan bir morfizma olsun. $0$ noktasındaki $\pi_0$ sapının $0$ olduğunu gösteriyoruz. O zaman $\pi$ epi değildir, çünkü $\mathbb{Z}$'nin $0$'daki sapı $\mathbb{Z}$'dir.

$W$, $0 \in W$ olan bir açık aralık olsun. $w \neq 0$ olan bir $w \in W$ ve $0 \in V$ ve $w \notin V$ olan bir $V$ açık aralığı seçin. $\mathbb{R}$'nin her noktası $V$'de ya da $U = \mathbb{R} \setminus \{0\}$'dadır. Demek ki $(s, t) \mapsto s + t$ olan $\mathbb{Z}_V \oplus \mathbb{Z}_U \to \mathbb{Z}$ morfizması her sap üzerinde örtendir ve epidir. $\mathcal{P}$ projektif olduğundan $\alpha\colon \mathcal{P} \to \mathbb{Z}_V$ ve $\beta\colon \mathcal{P} \to \mathbb{Z}_U$ ile $\pi = \alpha + \beta$'dır.

$q \in \mathcal{P}(W)$ olsun. $\mathbb{Z}$'nin bağlantılı $W$ kümesi üzerindeki kesitleri sabit fonksiyonlardır. $\alpha(q)$ kesiti $w$'de $0$'dır, dolayısıyla $\alpha(q) = 0$'dır. $\beta(q)$ kesiti $0$ noktasında $0$'dır, dolayısıyla $\beta(q) = 0$'dır. Buradan her $q \in \mathcal{P}(W)$ için $\pi(q) = 0$ çıkar. $0$'ın çevresindeki açık aralıklar $0$'ın bir komşuluk tabanıdır, dolayısıyla $\pi_0 = 0$'dır.
:::

Sonlu bir uzayda her noktanın en küçük bir komşuluğu vardır ve yeterince projektif nesne vardır (@exr:resl-finite-space).

## Hepsi için tek bir teorem

Modüllerde ve demetlerde yeterince injektif nesne bulunmasının ortak bir nedeni vardır. Bir $\mathcal{A}$ kategorisinin bir *üreteci*, morfizmaları ayıran bir $G$ nesnesidir: $A$'dan $B$'ye $f \neq g$ için $fh \neq gh$ olan bir $h\colon G \to A$ vardır.

::: definition def:resl-grothendieck-category (Grothendieck kategorisi)
Bir **Grothendieck kategorisi** (Grothendieck category), bütün koçarpımların bulunduğu, filtreli kolimitlerin tam olduğu ve bir üreteci olan bir Abel kategorisidir.
:::

::: lean def:resl-grothendieck-category
:::

Bir $R$ halkası üzerindeki modüller için $R$ modülü bir üreteçtir. $X$ üzerindeki demetler için, bütün açık $U$'lar üzerinden $\mathbb{Z}_U$ demetlerinin direkt toplamı bir üreteçtir, çünkü $\operatorname{Hom}(\mathbb{Z}_U, \mathcal{F}) \cong \mathcal{F}(U)$'dur. Bu, her uzayın her açık $U$'su için geçerlidir: bir morfizma, @exr:resl-finite-space alıştırmasının çözümündeki gibi, $U$ üzerindeki $1$ kesitinin görüntüsüyle verilir. Demetlerin filtreli kolimitleri tamdır, çünkü saplarla değişmelidirler ve değişmeli gruplar için tamdırlar.

::: theorem thm:resl-grothendieck (Grothendieck, ispatsız)
Her Grothendieck kategorisinde yeterince injektif nesne vardır [@grothendieck1957].
:::

::: lean thm:resl-grothendieck
:::

::: check chk:resl-enough-injectives
1. $X$'in tek bir noktası olsun. @thm:resl-sheaves ve ispatı ne söyler?
2. @prop:resl-no-projectives önermesinin ispatının hangi adımı ayrık bir uzayda geçersizdir?
3. Sierpiński uzayı üzerindeki $(0 \to \mathbb{Z})$ demetinin bir injektif çözülümünü bulun.
:::

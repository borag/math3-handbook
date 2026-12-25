---
title: Sonsuz genişlemeler için temel teorem
source: content/A5-galois-theory/12-infinite-galois/04-igal-fundamental.md
source_hash: "769feaec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir Galois genişlemesi için @thm:ftgt-fundamental, bütün alt grupları bütün ara cisimlerle eşler. Sonsuz bir genişlemede çok fazla alt grup vardır. $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ grubunun $\langle\operatorname{Fr}\rangle$ alt grubu, bütün grup gibi yalnızca $\mathbb{F}_p$ cismini sabit bırakır. Krull teoremi, saymak için doğru alt grupların kapalı alt gruplar olduğunu söyler.

## Teorem

::: theorem thm:igal-fundamental (Sonsuz Galois teorisinin temel teoremi)
$L/K$ bir Galois genişlemesi olsun, $L$ sayılabilir olsun ve $G = \operatorname{Gal}(L/K)$, Krull topolojisiyle birlikte alınsın.

1. $G$'nin her $H$ alt grubu için $\operatorname{Gal}(L/L^H) = \overline{H}$ olur.
2. $F \mapsto \operatorname{Gal}(L/F)$ ve $H \mapsto L^H$ dönüşümleri, $L/K$ genişlemesinin ara cisimleri ile $G$'nin kapalı alt grupları arasında birbirinin tersi olan birebir örten dönüşümlerdir. Bu dönüşümler kapsamayı tersine çevirir.
3. $F/K$, ancak ve ancak $\operatorname{Gal}(L/F)$ açık ise sonludur; bu durumda $[G : \operatorname{Gal}(L/F)] = [F : K]$ olur.
4. $F/K$, ancak ve ancak $\operatorname{Gal}(L/F)$, $G$ içinde normal ise Galois'dır; bu durumda kısıtlama $G/\operatorname{Gal}(L/F) \cong \operatorname{Gal}(F/K)$ izomorfizmasını verir.
:::

::: proof
Adım A: Her $F$ ara cismi için $L^{\operatorname{Gal}(L/F)} = F$ olur. $F$'nin her elemanı sabittir. $\alpha \in L$ ve $\alpha \notin F$ olsun. $L/F$ genişlemesi Galois'dır, çünkü bir elemanın $F$ üzerindeki minimal polinomu, $K$ üzerindeki minimal polinomunu böler. $F$ üzerinde @prop:igal-finite-pieces gereğince $\alpha$, $L$ içinde $F$'nin sonlu bir $M$ Galois genişlemesinde bulunur. @thm:ftgt-fundamental gereğince $\operatorname{Gal}(M/F)$ grubunun sabit cismi $F$'dir, bu yüzden bir $\tau \in \operatorname{Gal}(M/F)$ elemanı $\alpha$'yı hareket ettirir. @prop:igal-extend gereğince $\tau$, bir $\sigma \in G$ elemanına genişler. O zaman $\sigma$, $F$'yi sabit bırakır ve $\alpha$'yı hareket ettirir.

Madde 1. $\operatorname{Gal}(L/L^H)$ grubu $H$'yi içerir ve @prop:igal-closed-open gereğince kapalıdır, bu yüzden $\overline{H}$'yi içerir. Tersine, $\sigma$ elemanı $L^H$'yi sabit bıraksın ve $E \in \mathcal{E}$ olsun. $H|_E$ grubunun $E$ içindeki sabit cismi $E \cap L^H$'dir ve $\sigma$ onu sabit bırakır. $E/K$ için @thm:ftgt-fundamental gereğince $\sigma|_E \in H|_E$ olur. Bu her $E$ için geçerlidir, bu yüzden $\sigma \in \overline{H}$.

Madde 2. @prop:igal-closed-open gereğince $\operatorname{Gal}(L/F)$ kapalıdır ve Adım A, $L^{\operatorname{Gal}(L/F)} = F$ eşitliğini verir. Kapalı bir $H$ için madde 1, $\operatorname{Gal}(L/L^H) = H$ eşitliğini verir. Her iki dönüşüm de kapsamayı tersine çevirir.

Madde 3. $F/K$ sonlu olsun, örneğin $F = K(\alpha_1, \dots, \alpha_r)$. @prop:igal-finite-pieces gereğince $\mathcal{E}$ içinden bir $E$, $F$'yi içerir. O zaman $N_E \subseteq \operatorname{Gal}(L/F)$ olur ve bu grup bu yüzden açıktır. $E$'ye kısıtlama, @prop:igal-extend gereğince $\operatorname{Gal}(E/K)$ üzerine örtendir. Aynı sonuç $F$ üzerinde uygulandığında kısıtlama, $\operatorname{Gal}(L/F)$ grubunu $\operatorname{Gal}(E/F)$ üzerine gönderir. Çekirdek $N_E$, $\operatorname{Gal}(L/F)$ içindedir. Bu yüzden indeks, @thm:ftgt-fundamental gereğince $[\operatorname{Gal}(E/K) : \operatorname{Gal}(E/F)] = [F : K]$ olur. Tersine, $\operatorname{Gal}(L/F) \supseteq N_E$ ise Adım A, $F \subseteq L^{N_E} = E$ sonucunu verir, bu yüzden $F/K$ sonludur.

Madde 4. $F/K$ normal ise her $\sigma \in G$ elemanı, her $\alpha \in F$ elemanını $m_\alpha$ polinomunun bir köküne götürür ve bu kök $F$ içindedir. Yani $\sigma(F) \subseteq F$ olur, aynı şekilde $\sigma^{-1}(F) \subseteq F$ olur, bu yüzden $\sigma(F) = F$. O zaman $\sigma\operatorname{Gal}(L/F)\sigma^{-1} = \operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$ olur. Tersine, alt grup normal ise $\operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$ olur ve Adım A gereğince $\sigma(F) = F$ olur. $\alpha \in F$ olsun ve $\beta \in L$, $m_\alpha$ polinomunun bir kökü olsun. @thm:splf-extension gereğince $\alpha \mapsto \beta$ olacak biçimde bir $K(\alpha) \to L$ homomorfizması vardır. Bu homomorfizma bir $\sigma \in G$ elemanına genişler, bu yüzden $\beta = \sigma(\alpha) \in F$ olur. Demek ki $F/K$ normaldir ve $L/K$ ayrılabilir olduğu için ayrılabilirdir. $G \to \operatorname{Gal}(F/K)$ kısıtlamasının çekirdeği $\operatorname{Gal}(L/F)$'dir ve kısıtlama @prop:igal-extend gereğince örtendir.
:::

::: lean thm:igal-fundamental
:::

Sonlu bir genişlemede her alt grup kapalıdır, çünkü sonlu bir $G$ grubunun her alt kümesi açıktır: $E = L$ alın. Bu yüzden sayılabilir $L$ için teorem, @thm:ftgt-fundamental sonucunu içerir. Mathlib, teoremi sayılabilir olsun ya da olmasın her Galois genişlemesi için `InfiniteGalois.IntermediateFieldEquivClosedSubgroup` adıyla ispatlar.

## Sonlu bir cismin cebirsel kapanışının alt cisimleri

$L = \overline{\mathbb{F}}_p$ ve $G = \widehat{\mathbb{Z}}$ alın. Açık alt gruplar $n\widehat{\mathbb{Z}}$ alt gruplarıdır ve madde 3, $n\widehat{\mathbb{Z}}$ alt grubunu $\mathbb{F}_{p^n}$ ile eşler (@fig:igal-lattices). Her alt grup normaldir, bu yüzden her alt cisim $\mathbb{F}_p$ üzerinde Galois'dır ve grubu $\widehat{\mathbb{Z}}/n\widehat{\mathbb{Z}} \cong \mathbb{Z}/n$ olur.

::: figure fig:igal-lattices {fig=a5-igal-lattices width=0.95}
$\overline{\mathbb{F}}_p/\mathbb{F}_p$ için Galois eşlemesinin bir parçası. Solda: $n \mid 12$ için $\widehat{\mathbb{Z}}$ grubunun $n\widehat{\mathbb{Z}}$ açık alt grupları, en üstte $\{0\}$ ile, ve $\widehat{\mathbb{Z}}$ yanında yoğun alt grup $\mathbb{Z} = \langle\operatorname{Fr}\rangle$. Sağda: aynı yerlerde $\mathbb{F}_{p^n}$ cisimleri, en üstte $\overline{\mathbb{F}}_p$ ile. $\mathbb{Z}$ ve $\widehat{\mathbb{Z}}$ alt gruplarının ikisinin de sabit cismi $\mathbb{F}_p$'dir ve yalnızca $\widehat{\mathbb{Z}}$ kapalıdır.
:::

Sonsuz alt cisimler, sonsuz indeksli kapalı alt gruplardan gelir. $\sigma_e$, @ex:igal-not-power içindeki otomorfizma olsun. Bu otomorfizma bir $x \in \mathbb{F}_{p^n}$ elemanını ancak ve ancak $x^{p^{e_n}} = x$ ise, yani $d = \gcd(e_n, n)$ olmak üzere $x \in \mathbb{F}_{p^d}$ ise sabit bırakır. $m$ tek sayı olmak üzere $n = 2^j m$ için $e_n$ sayısı $2^j$ ile bölünür ve $m$ ile aralarında asaldır, bu yüzden $d = 2^j$ olur. Böylece $\langle\sigma_e\rangle$ grubunun sabit cismi şudur:
$$ \mathbb{F}_{p^{2^\infty}} = \bigcup_{j \geq 0} \mathbb{F}_{p^{2^j}} . $$
Madde 1 gereğince bunun grubu, $\langle\sigma_e\rangle$ grubunun kapanışıdır. @prop:igal-zhat-product içindeki çarpımda bu kapanış $\{0\} \times \prod_{\ell \text{ tek}} \mathbb{Z}_\ell$ olur. $\widehat{\mathbb{Z}}$'nin bu kapanışa göre bölüm grubu olan $\operatorname{Gal}(\mathbb{F}_{p^{2^\infty}}/\mathbb{F}_p)$, $\mathbb{Z}_2$'dir.

Her $F$ alt cismi, içerdiği $\mathbb{F}_{p^n}$ cisimlerinin birleşimidir. Bu $n$ sayılarının kümesi bölenler ve ekok altında kapalıdır. Bu küme, her asal $\ell$ için içindeki en büyük $\ell^k$ kuvveti verilerek belirlenir, $k = \infty$ da olabilir. Steinitz, $\overline{\mathbb{F}}_p$ cisminin alt cisimlerini 1910'da bu biçimde betimledi (@exr:igal-steinitz). Üslerin her seçimine karşılık bir tane olmak üzere, sayılamaz çoklukta alt cisim vardır.

::: check chk:igal-fundamental
1. $\widehat{\mathbb{Z}}$ grubunun hangi kapalı alt grubu $\mathbb{F}_{p^6}$ cismini sabit bırakır? İndeksi nedir?
2. $\mathbb{F}_{p^{2^\infty}}$, $\mathbb{F}_p$ üzerinde Galois mudur? $\mathbb{F}_{p^2}$ üzerinde Galois mudur?
3. $\langle\operatorname{Fr}\rangle$ ve $\widehat{\mathbb{Z}}$ alt gruplarının sabit cismi aynıdır. Teoremin hangi maddesi bunu açıklar?
:::

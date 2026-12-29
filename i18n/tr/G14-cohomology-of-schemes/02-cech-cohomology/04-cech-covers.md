---
title: "Afin örtüler kohomolojiyi hesaplar"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/04-cech-covers.md
source_hash: "3412b724"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karşılaştırma teoremi

::: theorem thm:cech-compare (Bir afin örtünün Čech kohomolojisi) {lean="none: Mathlib does not have the comparison of Čech cohomology with sheaf cohomology"}
$X$ bir şema ve $\mathfrak{U} = (U_i)_{i \in I}$, bütün $U_{i_0 \dots i_p}$ kesişimleri afin olan bir açık örtü olsun. $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman
$$ \kappa^i : \check{H}^i(\mathfrak{U}, \mathcal{F}) \to H^i(X, \mathcal{F}) $$ {#eq:cech-compare}
karşılaştırma dönüşümü her $i \geq 0$ için bir izomorfizmadır. $X$ ayrılmış ise hipotez, afin açık kümelerden oluşan her açık örtü için geçerlidir.
:::

::: proof
$i = 0$ için bu, @prop:cech-map önermesinin 1. maddesidir. $i \geq 1$ olsun. @thm:cech-affine gereğince her $q > 0$ için $H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$'dır. Demek ki @lem:cech-low lemmasının hipotezi geçerlidir ve @eq:cech-low dizisinin son terimi $0$'dır. Buradan $\kappa^i$'nin bir izomorfizma olduğu çıkar. Ayrılmış bir şemada iki afin açık kümenin kesişimi afindir (@prop:vlc-affine-intersection), dolayısıyla bütün sonlu kesişimler de öyledir.
:::

Böyle bir açık örtü için $\check{C}^\bullet(\mathfrak{U}, \mathcal{F})$, **afin örtünün Čech kompleksi**dir (Čech complex of an affine cover). Terimleri afin şemalar üzerindeki kesitlerin modülleridir, dolayısıyla onunla hesap yapabiliriz. @prop:cech-map gereğince izomorfizma doğal ve doğrusaldır; inceltmelerle ve kısıtlamalarla uyumludur. Kuazi koherent demetlerin bütün tam dizilerinin bağlantı dönüşümleriyle de uyumludur, çünkü afin şemalar üzerinde kesit almak iki yandan tamdır (@cor:qcoh-sections-exact).

::: corollary cor:cech-bound (Parça sayısıyla bir sınır) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
Bir $X$ şemasının, bütün kesişimleri afin olan $r \geq 1$ açık kümeden oluşan bir açık örtüsü olsun. O zaman her $i \geq r$ ve $X$ üzerindeki her $\mathcal{F}$ kuazi koherent demeti için $H^i(X, \mathcal{F}) = 0$'dır.
:::

::: proof
Sıralı komplekste, $p \geq r$ olan $i_0 < \dots < i_p$ artan dizileri yoktur.
:::

@thm:shfc-vanishing, bir Noether uzayı üzerindeki bütün demetler için boyutla bir sınır verir. Buradaki sınır kuazi koherent demetler içindir ve çok daha iyi olabilir. $\mathbb{A}^3_k \setminus \{0\}$ uzayının boyutu $3$'tür ve onu üç afin küme örter. Demek ki $i \geq 3$ için $H^i = 0$'dır.

## Dört hesap

::: example ex:cech-line ($\mathbb{P}^1$ doğrusu)
$A$ bir halka olsun. $\mathbb{P}^1_A$'nın iki standart afin kümesi bir afin kümede kesişir. Demek ki @sec:cech-opening içindeki sayım artık her halka üzerinde bir teoremdir: $H^0(\mathbb{P}^1_A, \mathcal{O}(m))$, $m \geq 0$ için rankı $m + 1$ olan bir serbest modül, $m < 0$ için $0$'dır. $H^1(\mathbb{P}^1_A, \mathcal{O}(m))$ modülü, $m \leq -2$ için rankı $-m - 1$ olan bir serbest modül, $m \geq -1$ için $0$'dır. $i \geq 2$ olan bütün $H^i$ grupları $0$'dır.
:::

::: example ex:cech-punctured (Orijini çıkarılmış afin uzaylar)
$X = \mathbb{A}^2_k \setminus \{0\}$ için $H^1(X, \mathcal{O}_X)$ grubunun tabanı, $a, b \geq 1$ olan $x^{-a}y^{-b}$'lerdir. $X = \mathbb{A}^3_k \setminus \{0\}$ için @ex:cech-three-pieces örneğinde $H^1(X, \mathcal{O}_X) = 0$ ve $H^2(X, \mathcal{O}_X) \neq 0$ olduğunu hesapladık. Demek ki kesişimi afin olan iki afin açık küme $\mathbb{A}^3_k \setminus \{0\}$'ı örtemez.
:::

::: example ex:cech-plane-curve (Düzlem eğrileri)
$F \in k[x, y, z]$, derecesi $d \geq 1$ olan ve $x^d$'nin $F$ içindeki katsayısı $1$ olan bir homojen polinom olsun. $C = V_+(F) \subseteq \mathbb{P}^2_k$ olsun. $[1 : 0 : 0]$ noktası $C$ üzerinde değildir, dolayısıyla $U_1 = C \cap \{z \neq 0\}$ ve $U_2 = C \cap \{y \neq 0\}$ olmak üzere $C = U_1 \cup U_2$'dir. $z = 1$'in koordinatlarını kullanırız. $U_1$ üzerindeki fonksiyonlar $k[x, y]/(F(x, y, 1))$'dir. $F$, $x$'e göre monik olduğundan kalanlı bölme, $0 \leq j < d$ ve $m \geq 0$ olan $x^jy^m$ tabanını verir. $U_2$ üzerindeki fonksiyonların tabanı $0 \leq j < d$ ve $n \geq 0$ olan $(x/y)^j(1/y)^n$'dir. $U_1 \cap U_2$ üzerinde taban, $0 \leq j < d$ ve $m \in \mathbb{Z}$ olan $x^jy^m$'dir. Demek ki

| şu küme üzerindeki fonksiyonlar | $0 \leq j < d$ olan $x^jy^m$ tabanı, koşul |
| --- | --- |
| $U_1$ | $m \geq 0$ |
| $U_2$ | $m \leq -j$ |
| ikisi de | $m = j = 0$ |
| hiçbiri | $-j < m < 0$ |

Buradan $H^0(C, \mathcal{O}_C) = k$ çıkar ve $H^1(C, \mathcal{O}_C)$'nin boyutu $\sum_{j=1}^{d-1} (j - 1) = (d-1)(d-2)/2$'dir. $k$ herhangi bir cisimdir ve $C$'nin tekil noktaları ya da katlı bileşenleri olabilir. $d = 1, 2, 3, 4, 5$ için boyutlar $0, 0, 1, 3, 6$'dır.

$y^2z = x^3 + xz^2$ kübik eğrisi için tabanın bir elemanı vardır: $x^2y^{-1}$. $U_1 \cap U_2$ üzerinde
$$ \frac{y}{x} = \frac{y^2}{xy} = \frac{x^2 + 1}{y} = \frac{x^2}{y} + \frac{1}{y} , $$ {#eq:cech-cubic}
eşitlikleri geçerlidir ve $1/y$, $U_2$ üzerinde bir fonksiyondur. Demek ki $y/x$'in sınıfı da $H^1(C, \mathcal{O}_C)$'yi üretir.
:::

## Açık kümeler üzerinde bir tümevarım

Ayrılmış olmayan bir şema için sonlu bir afin örtünün, afin olmayan kesişimleri olabilir. Her defasında bir afin parça eklersek yine de afin kümelerden bütün kuazi kompakt açık kümelere ulaşırız.

::: lemma lem:cech-induction (Kuazi kompakt açık kümeler üzerinde tümevarım) {lean="none: Mathlib has the principle as AlgebraicGeometry.compact_open_induction_on in a different form, and the statement is left to a later pass"}
$X$ bir kuazi ayrılmış şema ve $P(U)$, $U \subseteq X$ kuazi kompakt açık kümeleri hakkında bir ifade olsun. Şunları varsayın:

1. $P(U)$ bütün $U$ afin açık kümeleri için doğrudur;
2. $P(U)$, $P(V)$ ve $P(U \cap V)$ doğru ise $P(U \cup V)$ doğrudur.

O zaman $P(U)$, $X$'in bütün $U$ kuazi kompakt açık kümeleri için doğrudur.
:::

::: proof
$X$ kuazi ayrılmış olduğundan, $U$ ve $V$ kuazi kompakt ise $U \cap V$ de öyledir. Önce $W$, bir $\operatorname{Spec} A$ afin açık kümesinin içinde olsun. O zaman $W = D(f_1) \cup \dots \cup D(f_n)$'dir ve $n$ üzerinde tümevarım kullanırız. $n \leq 1$ için $W$ kümesi afindir. $n > 1$ için $U = D(f_1) \cup \dots \cup D(f_{n-1})$ ve $V = D(f_n)$ alın. $U \cap V$ kümesi, $n - 1$ tane $D(f_if_n)$ kümesinin birleşimidir, dolayısıyla $P(U)$ ve $P(U \cap V)$ tümevarımla geçerlidir.

Şimdi $W_i$'ler afin olmak üzere $W = W_1 \cup \dots \cup W_n$ olsun ve yine $n$ üzerinde tümevarım kullanın. $U = W_1 \cup \dots \cup W_{n-1}$ ve $V = W_n$ alın. O zaman $P(U)$ tümevarımla geçerlidir; $U \cap V$, $W_n$ afin kümesinin içinde olduğundan $P(U \cap V)$ birinci durum gereğince geçerlidir.
:::

::: proposition prop:cech-localize (Yerelleştirme ve filtreli kolimitler) {lean="none: the statement uses the cohomology of quasi-coherent sheaves as modules, which this library has not stated yet"}
$X$ bir kuazi kompakt ve kuazi ayrılmış şema ve $i \geq 0$ olsun.

1. $\mathcal{F}$ kuazi koherent, $f \in \Gamma(X, \mathcal{O}_X)$ ve $X_f$, $f$'nin tersinir olduğu açık küme olsun. $H^i(X, \mathcal{F}) \to H^i(X_f, \mathcal{F})$ kısıtlaması bir $H^i(X, \mathcal{F})_f \cong H^i(X_f, \mathcal{F})$ izomorfizmasını indükler.
2. Kuazi koherent demetlerin filtreli bir $(\mathcal{F}_j)$ sistemi için $\operatorname{colim} H^i(X, \mathcal{F}_j) \to H^i(X, \operatorname{colim} \mathcal{F}_j)$ bir izomorfizmadır.
:::

::: proof
*Madde 1.* $P(U)$, her $i \geq 0$ için $H^i(U, \mathcal{F})_f \to H^i(U \cap X_f, \mathcal{F})$'nin bir izomorfizma olduğu ifadesi olsun. $U$ afin ise $U \cap X_f$ de afindir. $i = 0$ için ifade @thm:qcoh-affine teoreminin 3. maddesidir, $i > 0$ için iki yan da $0$'dır. Şimdi $P(U)$, $P(V)$ ve $P(U \cap V)$'yi varsayın. Godement çözülümü $\Gamma(X, \mathcal{O}_X)$ üzerinde doğrusal olduğundan $U$ ve $V$'nin Mayer-Vietoris dizisi de (@thm:drvf-mayer-vietoris) öyledir. $f$'de yerelleştirmeden sonra tam kalır. Onu $U \cap X_f$ ve $V \cap X_f$'nin Mayer-Vietoris dizisine göndeririz. Komşu üç dönüşümden ikisi izomorfizmadır, dolayısıyla beş lemması (@thm:chcx-five) gereğince $P(U \cup V)$ geçerlidir. @lem:cech-induction, $P(X)$'i verir.

*Madde 2.* Akıl yürütme aynıdır. Bir afin açık küme üzerinde $M \mapsto \widetilde{M}$ funktörü, bir sol eşlenik olduğundan (@prop:qcoh-tilde-functor) kolimitlerle değişmelidir. Ayrıca filtreli kolimitler iki yandan tamdır ve yüksek gruplar $0$'dır.
:::

Orijini çıkarılmış $X$ düzlemi ve $f = x$ için 1. madde $H^1(X, \mathcal{O}_X)_x = H^1(D(x), \mathcal{O}) = 0$ olduğunu söyler. Bunu tabanda görürüz: her $x^{-a}y^{-b}$'yi $x$'in bir kuvveti sıfırlar.

## İki orijinli şemalar

::: example ex:cech-doubled (Ayrılmış olmayan iki şema)
@ex:schm-two-origins örneğinin iki şeması @fig:cech-doubled içindedir.

1. *Doğru.* İki afin doğru bir afin kümede kesişir, dolayısıyla $X$ ayrılmış olmasa da @thm:cech-compare bu açık örtü için geçerlidir. @eq:shfc-two-origins gereğince $H^0(X, \mathcal{O}_X) = k[t]$'dir ve $H^1(X, \mathcal{O}_X) = k[t, t^{-1}]/k[t]$'nin tabanı $t^{-1}, t^{-2}, \dots$'dir. @cor:cech-bound gereğince öteki bütün gruplar $0$'dır.
2. *Düzlem.* $U_1$ ve $U_2$ iki düzlem ve $W = U_1 \cap U_2 = \mathbb{A}^2_k \setminus \{0\}$ olsun. $U_1$ ve $U_2$'nin yüksek kohomolojisi $0$'dır. $k[x, y] \times k[x, y] \to \Gamma(W, \mathcal{O}) = k[x, y]$ dönüşümü örtendir. Demek ki Mayer-Vietoris dizisi şunu verir:
$$ H^1(X, \mathcal{O}_X) = 0 , \qquad H^2(X, \mathcal{O}_X) \cong H^1(W, \mathcal{O}_W) \neq 0 . $$ {#eq:cech-doubled-plane}
$U_1, U_2$ afin kümelerinden oluşan açık örtünün Čech kompleksinin $2$ derecesinde terimi yoktur. Demek ki $\kappa^2$ burada örten değildir ve iki afin küme $X$'i örttüğü hâlde $H^2 \neq 0$'dır. @thm:cech-compare ve @cor:cech-bound, kesişimler üzerindeki hipotezi gerektirir.
:::

::: figure fig:cech-doubled {fig=g14-cech-doubled width=0.95}
Doğrunun iki kopyası ve düzlemin iki kopyası orijinin dışında yapıştırılmıştır. İki doğrunun kesişimi, $t \neq 0$ afin kümesidir. İki düzlemin kesişimi, afin olmayan orijini çıkarılmış düzlemdir.
:::

::: check chk:cech-covers

1. Ayrılmış bir $X$ şemasını dört afin açık küme örtüyor ve bir $\mathcal{F}$ kuazi koherent demeti için $H^3(X, \mathcal{F}) \neq 0$ olsun. $X$'i üç afin açık küme örtebilir mi?
2. $C$, @ex:cech-plane-curve örneğindeki gibi, derecesi $4$ olan bir düzlem eğrisi olsun. $H^1(C, \mathcal{O}_C)$'nin bir tabanını veren üç $x^jy^m$ tek terimlisini yazın.
3. @thm:cech-compare teoreminin ispatının hangi adımı, iki orijinli düzlem için ve hangi derecede geçersiz olur?
:::

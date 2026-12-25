---
title: "Weil bölenleri"
source: content/G13-schemes/09-line-bundles-and-divisors/04-lbd-weil.md
source_hash: "c35c1e28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mertebeler ve bölenler

Bu kısımda $X$, fonksiyon cismi $K = K(X)$ olan, Noether ve normal bir tamlık şemasıdır.

::: definition def:lbd-weil (Asal bölen, Weil böleni)
Bir $X$ şeması için **şema üzerinde asal bölen** (prime divisor on a scheme), koboyutu $1$ olan ve tamlık şeması olan bir $Y$ kapalı alt şemasıdır. $X$ üzerinde bir **Weil böleni** (Weil divisor), asal bölenler üzerindeki $\operatorname{Div}(X)$ serbest değişmeli grubunun bir $D = \sum_Y n_Y Y$ elemanıdır: $n_Y \in \mathbb{Z}$'dir ve yalnızca sonlu sayıda $n_Y$, $0$'dan farklıdır. Bütün $n_Y \geq 0$ ise $D$ böleni *efektiftir*, $D \geq 0$.
:::

::: lean def:lbd-weil
:::

Tamlık şeması olan bir kapalı alt şemayı jenerik noktası belirler. Demek ki asal bölenler, $\dim\mathcal{O}_{X, y} = 1$ olan $y$ noktalarına karşılık gelir. Böyle bir yerel halka Noether'dir ve tam kapalıdır. Demek ki, bir $v_Y : K^\times \to \mathbb{Z}$ değerlemesiyle, bir ayrık değerleme halkasıdır (@thm:dede-dvr). $v_Y(f)$'ye $f$'nin $Y$ boyunca *mertebesi* deriz. Pozitif ise $f$'nin $Y$ boyunca bir sıfırı, negatif ise bir kutbu vardır.

::: lemma lem:lbd-finite (Sonlu sayıda sıfır ve kutup) {lean="none: the proof is long and is left to a later pass"}
$f \in K^\times$ için yalnızca sonlu sayıda $Y$ asal böleni için $v_Y(f) \neq 0$'dır.
:::

::: proof
$X$ şeması, $U = \operatorname{Spec} A$ afin açık kümelerinin sonlu bir birleşimidir. $U$ ile kesişen asal bölenler, $A$'nın yüksekliği $1$ olan asallarına karşılık gelir. Sıfırdan farklı $a, b \in A$ ile $f = a/b$ olsun. $v_{\mathfrak{p}}(f) \neq 0$ ise $a \in \mathfrak{p}$ ya da $b \in \mathfrak{p}$'dir. $a \neq 0$ elemanını içeren, yüksekliği $1$ olan bir asal, $(a)$ üzerinde minimaldir ve bir Noether halkasında bunlardan sonlu sayıda vardır (@cor:prsp-minimal-components, @thm:prsp-components).
:::

Demek ki *$f$ fonksiyonunun böleni* tanımlıdır:
$$ \operatorname{div} f = \sum_Y v_Y(f)\,Y . $$ {#eq:lbd-div}
$v_Y(fg) = v_Y(f) + v_Y(g)$ olduğundan fonksiyonların bölenleri bir alt grup oluşturur. Bunlara *esas* denir.

::: definition def:lbd-class-group (Sınıf grubu) {lean="none: the definition is left to a later pass, with the results that use it"}
$X$'in **Weil bölen sınıfları grubu** (Weil divisor class group), $\operatorname{Div}(X)$'in esas bölenlere göre $\operatorname{Cl}(X)$ bölüm grubudur. $D - E$ esas ise iki bölen *doğrusal denktir*, $D \sim E$.
:::

$A$ bir Dedekind bölgesi olmak üzere $X = \operatorname{Spec} A$ için asal bölenler sıfırdan farklı asallardır. @thm:dede-factorization gereğince $\operatorname{Div}(X)$ kesirli idealler grubudur ve $\operatorname{Cl}(X) = \operatorname{Cl}(A)$'dır. Örneğin $\operatorname{Spec}\mathbb{Z}$ üzerinde $\operatorname{div}(12) = 2(2) + (3)$'tür.

::: example ex:lbd-plane-function (Düzlem üzerinde bir fonksiyon)
$k$ bir cisim ve $\mathbb{P}^2_k$ üzerinde $f = (x^2 - y^2)/z^2$ olsun. $D_+(z)$ ile kesişmeyen biricik asal bölen $V_+(z)$'dir. $D_+(z)$ üzerinde fonksiyon $(x/z - y/z)(x/z + y/z)$'dir. Karakteristik $2$ değilse çarpanlar orantılı değildir ve
$$ \operatorname{div} f = V_+(x - y) + V_+(x + y) - 2V_+(z) . $$ {#eq:lbd-plane-function}
olur. $V_+(z)$'deki katsayı $D_+(x)$ üzerinde hesaplanır: orada $f = (1 - (y/x)^2)/(z/x)^2$'dir ve pay $z/x$ ile bölünmez. Karakteristik $2$'de iki doğru eşittir ve $\operatorname{div} f = 2V_+(x - y) - 2V_+(z)$'dir. @fig:lbd-divisor içindeki, bir kübiğin bir kübiğe oranı da aynı biçimde işler.
:::

::: figure fig:lbd-divisor {fig=g13-lbd-divisor width=0.9}
Düzlem üzerindeki $f = z(xy - z^2)/(x + y)^3$ fonksiyonu, $x/z$ ve $y/z$ koordinatlarında çizilmiştir. $xy = z^2$ hiperbolü, mertebesi $1$ olan bir sıfırdır. $x + y = 0$ doğrusu, mertebesi $3$ olan bir kutuptur. Sonsuzdaki $z = 0$ doğrusu resimde değildir ve $f$'nin orada mertebesi $1$ olan bir sıfırı vardır. İşaretler $f$'nin nerede pozitif, nerede negatif olduğunu gösterir.
:::

::: proposition prop:lbd-factorial-ring (Sınıf grubu sıfır) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$A$ tam kapalı bir Noether tamlık bölgesi olsun. O zaman, ancak ve ancak $A$ bir tek türlü çarpanlama bölgesi ise $\operatorname{Cl}(\operatorname{Spec} A) = 0$'dır. Bu durumda asal bölenler, $f$ asal elemanları için $V(f)$'lerdir ve $\operatorname{div} f = V(f)$'dir.
:::

::: proof
@prop:kpit-ufd gereğince $A$ halkası, ancak ve ancak yüksekliği $1$ olan her asal esas ise bir tek türlü çarpanlama bölgesidir. $\mathfrak{p} = (f)$'nin yüksekliği $1$ ise $v_{\mathfrak{p}}(f) = 1$'dir. Yüksekliği $1$ olan başka bir $\mathfrak{q}$ asalı için $f \notin \mathfrak{q}$'dur, dolayısıyla $v_{\mathfrak{q}}(f) = 0$'dır. Bu yüzden $\operatorname{div} f = V(\mathfrak{p})$'dir. Tersine, $V(\mathfrak{p}) = \operatorname{div} f$ olsun. @thm:lbd-intersection gereğince $f \in A$'dır ve böylece $f \in \mathfrak{p}A_{\mathfrak{p}} \cap A = \mathfrak{p}$'dir. $g \in \mathfrak{p}$, $g \neq 0$ için $g/f$'nin bütün mertebeleri en az $0$'dır. Demek ki aynı teorem gereğince $g/f \in A$ ve $\mathfrak{p} = (f)$'dir.
:::

Demek ki her $k$ cismi için $\operatorname{Cl}(\mathbb{A}^n_k) = 0$ ve $\operatorname{Cl}(\mathbb{A}^n_{\mathbb{Z}}) = 0$'dır, çünkü $k$ üzerindeki ve $\mathbb{Z}$ üzerindeki polinom halkalarında çarpanlama tek türlüdür.

## Kapalı bir alt kümeyi çıkarmak

::: proposition prop:lbd-open (Bir açık alt kümenin sınıf grubu) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$Z$, $X$'in $Z \neq X$ olan kapalı bir alt kümesi ve $U = X \setminus Z$ olsun. $Z_1, \dots, Z_r$, $Z$'nin $X$'teki koboyutu $1$ olan indirgenemez bileşenleri olsun. O zaman
$$ \mathbb{Z}^r \xrightarrow{\ (n_i) \mapsto \sum n_i[Z_i]\ } \operatorname{Cl}(X) \xrightarrow{\ Y \mapsto Y \cap U\ } \operatorname{Cl}(U) \to 0 $$ {#eq:lbd-open}
dizisi tamdır. Burada $Y \cap U$ boş ise $0$ sayılır. Özel olarak $Z$'nin her bileşeninin koboyutu en az $2$ ise $\operatorname{Cl}(X) \cong \operatorname{Cl}(U)$'dur.
:::

::: proof
$U$'nun koboyutu bir olan noktaları, $X$'inkilerden $U$'da olanlardır ve yerel halkaları aynıdır. Demek ki $Y \mapsto Y \cap U$, $X$'in $U$ ile kesişen asal bölenlerinden $U$'nun asal bölenlerine bir birebir eşlemedir ve mertebeleri korur. Bu yüzden $\operatorname{div}_X f$, $\operatorname{div}_U f$'ye kısıtlanır. İkinci dönüşüm tanımlı ve örtendir. İki dönüşümün bileşkesi $0$'dır.

$D \in \operatorname{Div}(X)$, $\operatorname{div}_U f$'ye kısıtlansın. O zaman $D - \operatorname{div}_X f$'de yalnızca $Y \subseteq Z$ olan asal bölenler geçer. Böyle bir $Y$, $Z$'nin bir $Z'$ indirgenemez bileşeninin içindedir ve $Z' \neq X$'tir. $Y$'nin koboyutu $1$ olduğundan $Y = Z'$ elde ederiz. Demek ki $Y$, $Z_i$'lerden biridir.
:::

::: theorem thm:lbd-class-pn (Projektif uzayın sınıf grubu) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$k$ bir cisim ve $n \geq 1$ olsun. $\mathbb{P}^n_k$'nin asal bölenleri, $F$ indirgenemez formları için $V_+(F)$'lerdir ve $F$, $k^\times$'te bir çarpan farkıyla biriciktir. $V_+(F) \mapsto \deg F$ kuralı şu izomorfizmayı verir:
$$ \deg : \operatorname{Cl}(\mathbb{P}^n_k) \to \mathbb{Z} . $$ {#eq:lbd-class-pn}
:::

::: proof
$S = k[x_0, \dots, x_n]$ olsun. $F$, derecesi $d$ olan indirgenemez bir form olsun. O zaman $(F)$, $S$'nin bir homojen asalıdır. $n \ge 1$ olduğundan $\operatorname{Proj} S = \mathbb{P}^n_k$'nin bir $y$ noktasıdır (@prop:prj-projective-space) ve kapanışı $V_+(F)$'dir. $x_i \notin (F)$ ise $y$'nin $A_i = S_{(x_i)}$'deki asalı, $G \in S_e$ olan $FG/x_i^{d + e}$ elemanlarından oluşur. Demek ki $F/x_i^d$ ile üretilir. @thm:kpit-principal gereğince yüksekliği $1$'dir. Bu yüzden $V_+(F)$ bir asal bölendir ve $F/x_i^d$'nin onun boyunca mertebesi $1$'dir. $U_i$ ile kesişen öteki asal bölenler boyunca mertebesi $0$'dır.

$H = V_+(x_0)$ olsun. Son iki cümle gereğince $F \ne cx_0$ için
$$ \operatorname{div}(F/x_0^d) = V_+(F) - dH . $$ {#eq:lbd-form-divisor}
olur. $H$'deki katsayı için bir $i \neq 0$ alın. $U_i$ üzerinde fonksiyon $(F/x_i^d)/(x_0/x_i)^d$'dir ve $F/x_i^d$'nin $H$ boyunca mertebesi $0$'dır.

Tersine, $Y \neq H$ bir asal bölen olsun. $U_0$ ile kesişir, çünkü $H$'nin içindeki bir asal bölen $H$'ye eşittir. O zaman @prop:lbd-factorial-ring gereğince $A_0$'ın bir $g$ asal elemanıyla $Y \cap U_0 = V(g)$'dir. $F = x_0^dg \in S$ olan en küçük $d$ için $F$ formu $x_0$ ile bölünmez. İndirgenemezdir, çünkü $F$'nin bir çarpanlaması $g$'nin bir çarpanlamasını verir. $V_+(F)$ kümesi indirgenemezdir ve $U_0$ üzerinde $Y$ ile uyuşur. Demek ki $V_+(F) = Y$'dir.

@eq:lbd-form-divisor gereğince her sınıf $[H]$'nin bir katıdır. $mH = \operatorname{div} f$ olduğunu varsayın. $U_0 = \mathbb{A}^n_k$ üzerinde bu bölen $0$'dır. Demek ki @cor:lbd-codim-one gereğince $f$, $A_0$'ın bir tersinir elemanı, yani bir sabittir ve $m = 0$'dır. Demek ki $m \mapsto m[H]$, bir $\mathbb{Z} \to \operatorname{Cl}(\mathbb{P}^n_k)$ izomorfizmasıdır. $V_+(F)$'nin sınıfı $\deg(F)[H]$'dir.
:::

Bu, son önermeyle birlikte, bir eğrisi çıkarılmış düzlemin sınıf grubunu verir (@fig:lbd-complement).

::: corollary cor:lbd-complement (Bir eğrisi çıkarılmış düzlem) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$F$, $k$ üzerinde üç değişkenli, derecesi $d$ olan indirgenemez bir form olsun. $\mathbb{P}^2_k \setminus V_+(F)$'nin sınıf grubu $\mathbb{Z}/d$'dir.
:::

::: proof
@eq:lbd-open dizisinde $\mathbb{Z}$'nin $\operatorname{Cl}(\mathbb{P}^2_k) = \mathbb{Z}$'deki görüntüsü $d\mathbb{Z}$'dir.
:::

::: figure fig:lbd-complement {fig=g13-lbd-complement width=0.95}
Bir $C$ koniği çıkarılmış düzlem. Bir $L$ doğrusu, $U$ tümleyeni üzerinde bir bölendir ve sınıfı $1$'dir. İki katı, düzlem üzerinde, $\ell^2/F$ fonksiyonuyla, $C$'ye doğrusal denktir. $U$ üzerinde $C$ eğrisi eksiktir, dolayısıyla $2L$ orada esastır. $U$'nun sınıf grubunun iki elemanı vardır: $L$'nin sınıfı ve $0$.
:::

::: example ex:lbd-real-conic (Cisim önemlidir)
$\mathbb{R}$ üzerinde $F = x^2 + y^2$ formu indirgenemezdir. Demek ki $\mathbb{R}$ üzerindeki, $V_+(F)$'si çıkarılmış düzlemin sınıf grubu $\mathbb{Z}/2$'dir. $\mathbb{C}$ üzerinde formun çarpanları $x \pm iy$'dir ve iki doğrunun tümleyeninin sınıf grubu $0$'dır, çünkü bir doğrunun sınıfı $1$'dir. Çelişki yoktur. $k$ üzerindeki sınıf grubu, katsayıları $k$'de olan formlardan kurulur ve ne $x + iy$ ne de onun bir kuvvetinin bir sabit katı böyle bir formdur.
:::

::: check chk:lbd-weil
1. $y^2/(x(x - z))$'nin $\mathbb{P}^2_k$ üzerindeki bölenini bulun. Derecesinin $0$ olduğunu kontrol edin.
2. $X = \operatorname{Spec}\mathbb{Z}[x]$ olsun. $(x^2 - 4)/6$'nın bölenini bulun.
3. $U = \mathbb{P}^3_k \setminus Z$ için $\operatorname{Cl}(U)$'yu, $Z$ bir doğru iken ve $Z$ bir düzlem ile bir kuadrik koninin birleşimi iken bulun.
4. $U$, $d = 2$ ile @cor:lbd-complement sonucundaki gibi ve $\ell$ doğrusal bir form olsun. $U$ üzerinde, böleni $2(V_+(\ell) \cap U)$ olan bir fonksiyon bulun.
:::

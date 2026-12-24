---
title: De Rham grupları
source: content/G4-manifolds/10-de-rham/01-drc-definition.md
source_hash: "51353089"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Delinmiş düzlemde $d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$ açı formu kapalıdır. Tam değildir, çünkü birim çember üzerindeki integrali $0$ değil $2\pi$'dir (@eq:stk-angle-integral). $\mathbb{R}^2$ üzerinde her kapalı $1$-form tamdır (@thm:poincare-lemma-forms). Demek ki kapalı ve tam formlar arasındaki fark, orijindeki deliği görür. Bu kısım bu farkı bir vektör uzayıyla ölçer.

## Tam formlara göre kapalı formlar

$M$, $n$ boyutlu bir manifold olsun. $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ dış türevi doğrusaldır. Çekirdeği, kapalı $k$-formların $Z^k(M)$ uzayıdır (@def:dfm-closed). $k$ derecesindeki görüntüsü ise tam $k$-formların $B^k(M)$ uzayıdır (@def:dfm-exact). $d \circ d = 0$ olduğundan (@thm:dfm-dd-zero) her tam form kapalıdır ve $B^k(M) \subseteq Z^k(M)$ olur. $\Omega^{-1}(M) = 0$ alırız, yani $B^0(M) = 0$.

::: definition def:drc-de-rham-group (De Rham grubu) {lean="none: Mathlib has no de Rham cohomology"}
$M$'nin $k$. dereceden **de Rham kohomolojisi** (de Rham cohomology) grubu, şu bölüm vektör uzayıdır:
$$ H^k(M) = \frac{Z^k(M)}{B^k(M)} = \frac{\ker \big( d \colon \Omega^k(M) \to \Omega^{k+1}(M) \big)}{\operatorname{im} \big( d \colon \Omega^{k-1}(M) \to \Omega^k(M) \big)} . $$ {#eq:drc-de-rham-group}
Kapalı bir $\omega$ formunun $[\omega] = \omega + B^k(M)$ yan kümesine onun **kohomoloji sınıfı** (cohomology class) denir. İki kapalı formun sınıfı aynıysa, yani farkları tamsa, bu formlar kohomologdur.
:::

Bazı kitaplar $H^k_{\mathrm{dR}}(M)$ yazar. Bu bölüm uzayı, A2'deki @def:quo-quotient-space tanımındaki bölüm uzayıdır. Kapalı bir form ancak ve ancak sınıfı $0$ ise tamdır. $k > n$ için $0$ dışında $k$. dereceden form yoktur, çünkü $\Lambda^k(T_p^*M) = 0$. Bu yüzden $k > n$ için $H^k(M) = 0$ olur, $k < 0$ için de öyledir.

::: example ex:drc-line (Gerçek doğru)
$M = \mathbb{R}$ üzerinde her $1$-form $g(t) \, dt$ biçimindedir. Bunun $d$'si, $1$-manifold üzerinde bir $2$-formdur ve $0$'dır. Yani her $1$-form kapalıdır. Her biri aynı zamanda tamdır: $f(t) = \int_0^t g(s) \, ds$ için $g \, dt = df$. Böylece $H^1(\mathbb{R}) = 0$. Kapalı bir $0$-form, $f' = 0$ olan bir $f$ fonksiyonudur, yani sabittir. Böylece $H^0(\mathbb{R}) \cong \mathbb{R}$.
:::

Aynı argüman iki doğrunun ayrık birleşiminde, her doğru için bir tane olmak üzere iki sabit verir. $0$. derecede de Rham grubu, $M$'nin parçalarını sayar.

::: proposition prop:drc-h0 (Sıfırıncı derece) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(M)$, $M$ üzerindeki yerel olarak sabit fonksiyonların uzayıdır. $M$'nin sonlu sayıda, $m$ tane bileşeni varsa $H^0(M) \cong \mathbb{R}^m$ olur.
:::

::: proof
$B^0(M) = 0$ olduğundan $H^0(M) = Z^0(M)$, $df = 0$ olan pürüzsüz fonksiyonların uzayıdır. Bir haritada $df = 0$, $f$'nin her kısmi türevinin $0$ olduğunu söyler. Haritadaki bir yuvar üzerinde $f$, ortalama değer teoremi gereğince sabittir. Yani $f$ yerel olarak sabittir. Tersine, her yerel olarak sabit fonksiyon pürüzsüzdür ve $df = 0$ sağlar. Yerel olarak sabit bir fonksiyon her bağlantılı küme üzerinde sabittir. $M$ yerel bağlantılı olduğundan $M$'nin bileşenleri açıktır. Bu yüzden $f$'yi $m$ bileşen üzerindeki değerlerine gönderen dönüşüm, $\mathbb{R}^m$ üzerine bir izomorfizmadır.
:::

@exr:drc-lean alıştırması, ana adımı $\mathbb{R}$'nin açık ve bağlantılı bir kümesi için Lean'de ispatlar.

## Sınıfların çarpımları

Formların kama çarpımı sınıflara geçer. $\omega$ kapalı bir $k$-form, $\eta$ kapalı bir $l$-form olsun. O zaman $d(\omega \wedge \eta) = d\omega \wedge \eta + (-1)^k \omega \wedge d\eta = 0$. $\eta = d\sigma$ tamsa $\omega \wedge \eta = (-1)^k d(\omega \wedge \sigma)$ tamdır ve $\omega$ ile $\eta$'nın rolleri karşılıklı değiştirilince de aynısı geçerlidir. Dolayısıyla
$$ [\omega] \wedge [\eta] = [\omega \wedge \eta] $$ {#eq:drc-wedge}
iyi tanımlıdır. $H^*(M) = \bigoplus_{k=0}^n H^k(M)$ direkt toplamı bu çarpımla bir halkadır ve $[\eta] \wedge [\omega] = (-1)^{kl} [\omega] \wedge [\eta]$ olur. $\theta$ ve $\varphi$ açılarıyla $T^2$ simidinde $[d\theta] \wedge [d\varphi] = [d\theta \wedge d\varphi]$ olur ve @sec:drc-spheres-tori kısmı bu sınıfın $0$ olmadığını gösterir.

## İndüklenmiş dönüşümler

$F \colon M \to N$ pürüzsüz bir dönüşüm olsun. Geri çekme $d$ ile değişmelidir (@thm:dfm-pullback-d). Dolayısıyla $F^*$ kapalı formları kapalı formlara, tam formları tam formlara götürür: $F^*(d\eta) = d(F^*\eta)$.

::: definition def:drc-induced-map (İndüklenmiş dönüşüm) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
Pürüzsüz bir $F \colon M \to N$ dönüşümünün $k$. derecedeki **indüklenmiş dönüşüm**ü (induced map) şu doğrusal dönüşümdür:
$$ F^* \colon H^k(N) \to H^k(M), \qquad F^*[\omega] = [F^*\omega] . $$ {#eq:drc-induced-map}
:::

Formlar üzerinde $(G \circ F)^* = F^* \circ G^*$ olduğundan aynısı sınıflar için de geçerlidir ve $\mathrm{id}^* = \mathrm{id}$ olur. $F$ bir difeomorfizma ise $F^*$'ın tersi $(F^{-1})^*$ dönüşümüdür. Yani difeomorf manifoldların her derecede izomorf de Rham grupları vardır. $F^*(\omega \wedge \eta) = F^*\omega \wedge F^*\eta$ olduğundan indüklenmiş dönüşüm @eq:drc-wedge çarpımına da uyar.

## Çember

Bölüm 8 çemberin bütün kapalı formlarını buldu. $S^1$ üzerindeki her $1$-form $\eta$, $c = \frac{1}{2\pi} \int_{S^1} \eta$ olmak üzere $c \, d\theta + df$ biçimindedir (@prop:dfm-angle-form). Bu kısmın diliyle bu, hesapladığımız ve derecesi pozitif olan ilk de Rham grubudur.

::: proposition prop:drc-circle (Çember) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
İntegral şu izomorfizmayı verir:
$$ H^1(S^1) \to \mathbb{R}, \qquad [\eta] \mapsto \int_{S^1} \eta , $$ {#eq:drc-circle}
ve $H^1(S^1)$, $[d\theta]$ tarafından gerilir. Ayrıca $H^0(S^1) \cong \mathbb{R}$ ve $k \ge 2$ için $H^k(S^1) = 0$ olur.
:::

::: proof
$S^1$ üzerindeki her $1$-form kapalıdır. Tam bir $df$ formunun $S^1$ üzerindeki integrali $0$'dır (@prop:stk-exact-zero), yani @eq:drc-circle dönüşümü iyi tanımlıdır. Doğrusaldır ve $\int_{S^1} d\theta = 2\pi$ olduğundan örtendir. $\int_{S^1} \eta = 0$ ise @eq:dfm-circle-forms içinde $c = 0$ olur ve $\eta = df$ tamdır. Yani dönüşüm birebirdir. Diğer dereceler @prop:drc-h0 önermesinden ve $\dim S^1 = 1$ olmasından çıkar.
:::

İspat iki parçalıdır ve genel teori bunları tekrar eder. Stokes teoremi, integrali sıfırdan farklı olan kapalı bir formun tam olmadığını gösterir. Bir inşa, integrali $0$ olan kapalı bir formun tam olduğunu gösterir. Burada inşa, çember boyunca alınan bir ilkeldi; genel durumda ise @sec:drc-homotopy kısmının homotopi operatörü ile @sec:drc-mayer-vietoris kısmının Mayer-Vietoris dizisidir.

::: check chk:drc-definition
1. $\mathbb{R}$ ile $S^1$'in ayrık birleşiminin $H^0$ ve $H^1$ gruplarını bulun.
2. $S^1$ üzerinde $\omega = d\theta$ ve $\eta = d\theta + d(\cos\theta)$ olsun. $\omega$ ile $\eta$ kohomolog mudur? $[\omega] \wedge [\eta]$ nedir?
3. $F \colon S^1 \to S^1$, açıda $F(\theta) = 3\theta$ olsun. $F^*[d\theta]$ sınıfını $[d\theta]$'nın bir katı olarak bulun.
:::

---
title: Karoubi zarfı
source: content/F14-monoidal-categories/08-coends-day-convolution/06-cody-karoubi.md
source_hash: "9a959038"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemin bir doğru üzerine bir $e$ izdüşümü $e^2 = e$ eşitliğini sağlar ve bu doğru onun görüntüsüdür. Bazı kategorilerde $e^2 = e$ olan bir morfizmanın görüntüsü yoktur. Eksik nesneleri ekleyebilir miyiz?

## İdempotentler ve parçalanışlar

Bir $A$ nesnesi üzerinde bir *idempotent*, $e \circ e = e$ olan bir $e \colon A \to A$ morfizmasıdır. $e$'nin bir *parçalanışı*, bir $B$ nesnesi ile $s \circ r = e$ ve $r \circ s = 1_B$ olan $r \colon A \to B$ ve $s \colon B \to A$ morfizmalarından oluşur. Bir parçalanış varsa $e$ *parçalanır*. Kümeler ve vektör uzayları için $B$ olarak $e$'nin görüntüsünü alabiliriz. Her funktör parçalanışları korur. Bir parçalanış izomorfizma farkıyla tektir: ikinci bir $(B', r', s')$ için $(r s')(r' s) = r e s = (r s)(r s) = 1_B$ ve aynı biçimde $(r' s)(r s') = 1_{B'}$ olur.

::: definition def:cody-karoubi (Karoubi zarfı)
Bir $\mathcal{C}$ kategorisinin **Karoubi zarfı** (Karoubi envelope) $\operatorname{Kar}(\mathcal{C})$'nin nesneleri, bir $A$ nesnesi ile $A$ üzerinde bir $d$ idempotentinden oluşan $(A, d)$ ikilileridir. Bir $(A, d) \to (B, e)$ morfizması, şu eşitliği sağlayan bir $f \colon A \to B$ morfizmasıdır:
$$ e \circ f \circ d = f . $$ {#eq:cody-karoubi}
Bileşke $\mathcal{C}$'ninkidir ve $(A, d)$'nin birim morfizması $d$'dir. $J \colon \mathcal{C} \to \operatorname{Kar}(\mathcal{C})$ funktörü $A$'yı $(A, 1_A)$'ya ve $f$'yi $f$'ye gönderir.
:::

@eq:cody-karoubi gereğince $e \circ f = f = f \circ d$ olur. Demek ki $d$ bir birim morfizmadır ve bileşkeler yine morfizmadır. $(A, d)$'yi $d$'nin görüntüsü olarak düşünün.

::: example ex:cody-walking (Bir idempotenti daha olan monoid)
$\mathcal{C}$'nin tek $\ast$ nesnesi ve $e^2 = e$ olmak üzere $1$ ve $e$ morfizmaları olsun. Burada $e$ parçalanmaz: $r s = 1$, $r = s = 1$ verir ve o zaman $s r = 1 \ne e$ olur.

Zarfın iki nesnesi vardır: $(\ast, 1)$ ve $(\ast, e)$. $(\ast, 1)$'in endomorfizmaları $1$ ve $e$'dir. Öbür her sıralı nesne ikilisi arasında tek morfizma $e$'dir (@fig:cody-karoubi). $e$'nin verdiği iki morfizma için $r \colon (\ast, 1) \to (\ast, e)$ ve $s \colon (\ast, e) \to (\ast, 1)$ yazın. Şimdi $e = s \circ r$'dir ve $r \circ s$, $(\ast, e)$'nin birim morfizmasıdır.
:::

::: figure fig:cody-karoubi {fig=f14-cody-karoubi width=0.85}
Solda: bir nesnesi ve bir $e$ idempotenti olan kategori. Sağda: onun Karoubi zarfı. Şimdi $e$, yeni $(\ast, e)$ nesnesi üzerinden çarpanlara ayrılır.
:::

## Evrensel özellik

::: theorem thm:cody-karoubi (Karoubi zarfının evrensel özelliği)
$\mathcal{C}$ bir kategori olsun.

1. $J \colon \mathcal{C} \to \operatorname{Kar}(\mathcal{C})$ funktörü tam sadıktır ve $\operatorname{Kar}(\mathcal{C})$'nin her idempotenti parçalanır.
2. $\mathcal{D}$, her idempotenti parçalanan bir kategori olsun. $J$ boyunca kısıtlama, kategorilerin bir $[\operatorname{Kar}(\mathcal{C}), \mathcal{D}] \to [\mathcal{C}, \mathcal{D}]$ denkliğidir.
:::

::: proof
*Madde 1.* $(A, 1)$'den $(B, 1)$'e morfizmalar, $\mathcal{C}$'nin bütün $A \to B$ morfizmalarıdır. $g$, $(A, d)$ üzerinde bir idempotent olsun. O zaman $g$, $\mathcal{C}$'nin $d g = g = g d$ olan bir idempotentidir, dolayısıyla $(A, g)$ bir nesnedir. $\mathcal{C}$'nin $g$ morfizması $r \colon (A, d) \to (A, g)$ ve $s \colon (A, g) \to (A, d)$'yi verir. $s r = g$ olur ve $r s = g$, $(A, g)$'nin birim morfizmasıdır.

*İki özel morfizma.* Bir $(A, d)$ nesnesi için $d$ morfizması, $r_d s_d = 1$ ve $s_d r_d = J(d)$ olan $r_d \colon J(A) \to (A, d)$ ve $s_d \colon (A, d) \to J(A)$'yı verir. Bir $f \colon (A, d) \to (B, e)$ morfizması için şu eşitlik vardır:
$$ f = r_e \circ J(f) \circ s_d . $$ {#eq:cody-karoubi-factor}

*Madde 2, tam sadıklık.* $F, G \colon \operatorname{Kar}(\mathcal{C}) \to \mathcal{D}$ funktörler, $\tau \colon F J \to G J$ de bir doğal dönüşüm olsun. $\bar\tau \colon F \to G$'nin kısıtlaması $\tau$ ise $r_d$ için doğallık $\bar\tau_{(A, d)} = \bar\tau_{(A, d)} F(r_d) F(s_d) = G(r_d) \, \tau_A \, F(s_d)$ verir, dolayısıyla $\bar\tau$ tektir. Bunu tanım olarak alın. $d = 1$ için $\tau_A$'yı verir. Doğaldır: $f \colon (A, d) \to (B, e)$ için, @eq:cody-karoubi-factor ve $\tau$'nun doğallığı gereğince
$$ \begin{aligned} \bar\tau_{(B, e)} F(f) &= G(r_e) \, \tau_B \, F(s_e r_e) \, F J(f) \, F(s_d) = G(r_e) \, \tau_B \, F J(e f) \, F(s_d) = G(r_e) \, G J(f) \, \tau_A \, F(s_d) , \\ G(f) \bar\tau_{(A, d)} &= G(r_e) \, G J(f) \, G(s_d r_d) \, \tau_A \, F(s_d) = G(r_e) \, G J(f d) \, \tau_A \, F(s_d) = G(r_e) \, G J(f) \, \tau_A \, F(s_d) . \end{aligned} $$

*Madde 2, özünde örtenlik.* $F \colon \mathcal{C} \to \mathcal{D}$ bir funktör olsun. Her $(A, d)$ nesnesi için $F(d)$ idempotentinin bir $\rho_d \colon F(A) \to \bar F(A, d)$, $\sigma_d \colon \bar F(A, d) \to F(A)$ parçalanışını seçin. $d = 1_A$ için birim morfizmalarla $\bar F(A, 1) = F(A)$ seçin. $f \colon (A, d) \to (B, e)$ için $\bar F(f) = \rho_e \circ F(f) \circ \sigma_d$ alın. Bu bir funktördür. $d$ birim morfizması $\rho_d \sigma_d \rho_d \sigma_d = 1$'e gider. $g \colon (B, e) \to (C, c)$ için $\bar F(g) \bar F(f) = \rho_c F(g) \sigma_e \rho_e F(f) \sigma_d = \rho_c F(g e f) \sigma_d = \bar F(g f)$ elde ederiz. Birim morfizmalar için yapılan seçim gereğince $\bar F \circ J = F$ olur. Demek ki kısıtlama bir denkliktir (@thm:eqv-criterion).
:::

$\mathsf{Set}$ içinde her idempotent parçalanır ve $\operatorname{Kar}(\mathcal{C}^{\mathrm{op}}) = \operatorname{Kar}(\mathcal{C})^{\mathrm{op}}$ olur. Demek ki bir kategori ile zarfının ön demetleri aynıdır: $[\operatorname{Kar}(\mathcal{C})^{\mathrm{op}}, \mathsf{Set}] \simeq [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$. Halkalar için @thm:mrt-morita ile karşılaştırın.

## Doğrusal biçim

Modüller için doğrudan toplamları da isteriz. $\mathcal{C}$ bir $K$-doğrusal kategori olsun: hom-kümeleri vektör uzaylarıdır ve bileşke çift doğrusaldır. $\mathcal{C}^{\oplus}$'un nesneleri $n \ge 0$ olan $(A_1, \ldots, A_n)$ sonlu dizileri, morfizmaları ise, matris çarpımıyla birlikte, morfizmalardan oluşan matrisler olsun. $\mathcal{C}^{\oplus}$ içinde bir dizi, terimlerinin doğrudan toplamıdır.

::: proposition prop:cody-linear (Doğrusal zarf)
$\mathcal{C}$ bir $K$-doğrusal kategori, $\mathcal{D}$ de sonlu doğrudan toplamları olan ve her idempotenti parçalanan bir $K$-doğrusal kategori olsun. $\mathcal{C} \to \operatorname{Kar}(\mathcal{C}^{\oplus})$ boyunca kısıtlama, $\mathcal{D}$'ye giden $K$-doğrusal funktörlerin kategorileri arasında bir denkliktir.
:::

::: proof
Bir doğrusal funktör, $\pi_i \iota_j = \delta_{ij}$ ve $\sum_i \iota_i \pi_i = 1$ eşitlikleriyle verilen sonlu doğrudan toplamları korur. Demek ki $\mathcal{C}$ üzerindeki bir $F$ doğrusal funktörü dizilere $\bigoplus_i F(A_i)$ ile, matrislere $(F(f_{ij}))$ ile genişler ve bu, izomorfizma farkıyla tek yoldur. Bir dönüşüm köşegen matrislerle genişler. Demek ki $\mathcal{C} \to \mathcal{C}^{\oplus}$ boyunca kısıtlama bir denkliktir. İkinci adım için @thm:cody-karoubi teoremini kullanın: $F$ doğrusal ise $\bar F(f) = \rho_e F(f) \sigma_d$ funktörü de doğrusaldır.
:::

Tek nesneli bir kategori olarak görülen bir $R$ $K$-cebiri için $\mathcal{C}^{\oplus}$, $R^n$ serbest sağ modüllerinin kategorisidir. Onun zarfı, sonlu üreteçli projektif modüllerin kategorisidir (@exr:cody-projective). $R = K \times K$ ve $R$'nin $(1, 0)$ idempotenti için yeni nesne $K \times 0$'dır. Serbest değildir, çünkü $R^n$'nin $K$ üzerindeki boyutu $2n$'dir.

## Sağ eşleniği olan profunktörler

$\mathcal{C}$ üzerinde bir ön demet, tek morfizmalı $\mathsf{1}$ kategorisinden $\mathcal{C}$'ye bir profunktördür. @prop:cody-representable gereğince $\mathcal{C}(-, a)$'nın bir sağ eşleniği vardır. Başkaları var mıdır?

::: proposition prop:cody-cauchy (Parçalanan idempotentler ve eşlenikler)
$\mathcal{C}$ küçük bir kategori olsun. $\mathcal{C}$'nin her idempotenti ancak ve ancak $\mathsf{1}$'den $\mathcal{C}$'ye sağ eşleniği olan her profunktör bir $a$ nesnesi için $\mathcal{C}(-, a)$'ya izomorf ise parçalanır.
:::

::: proof
$P \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$'in sağ eşleniği $Q \colon \mathcal{C} \to \mathsf{Set}$ olsun. $\eta$ birimi $\int^c Q(c) \times P(c)$'nin bir elemanını seçer. Bu, bir $b$ nesnesi için $q_0 \in Q(b)$ ve $p_0 \in P(b)$ olan bir ikilinin $q_0 \otimes p_0$ sınıfıdır. Kobirim, doğal bir $\varepsilon \colon P(c) \times Q(c') \to \mathcal{C}(c, c')$ ailesidir. @eq:cody-profunctor-triangles içindeki iki bileşke şunu verir:
$$ p_0 \, \varepsilon(p, q_0) = p , \qquad \varepsilon(p_0, q) \, q_0 = q \qquad \text{şunların hepsi için: } p \in P(c), \; q \in Q(c') . $$ {#eq:cody-cauchy}
$e = \varepsilon(p_0, q_0) \colon b \to b$ alın. $\varepsilon$'un doğallığı ve @eq:cody-cauchy gereğince $e \circ \varepsilon(p, q_0) = \varepsilon(p_0 \, \varepsilon(p, q_0), q_0) = \varepsilon(p, q_0)$ olur. $p = p_0$ için bu, $e^2 = e$ olduğunu söyler. Demek ki $p \mapsto \varepsilon(p, q_0)$, $P(c)$'den, $e h = h$ olan bütün $h \colon c \to b$'lerin $P_e(c)$ kümesine bir dönüşümdür. Tersi $h \mapsto p_0 h$'dir, çünkü $\varepsilon(p_0 h, q_0) = e h = h$ olur. Buna göre $P \cong P_e$'dir.

*Parçalanan idempotentler temsil edilebilirlik verir.* $r s = 1_a$ olmak üzere $e = s r$ olsun. O zaman $h \mapsto r h$, tersi $k \mapsto s k$ olan birebir örten bir $P_e(c) \to \mathcal{C}(c, a)$ fonksiyonudur. Demek ki $P \cong \mathcal{C}(-, a)$ olur.

*Temsil edilebilirlik parçalanışlar verir.* $e$, $b$ üzerinde bir idempotent olsun. $P_e$ ön demetinin, $e \otimes e$ birimi ve $\varepsilon(h, k) = k h$ kobirimiyle, $Q_e(c) = \{ k \colon b \to c \mid k e = k \}$ sağ eşleniği vardır. @eq:cody-cauchy eşitlikleri $e \circ e h = h$ ve $k e \circ e = k$'dir. Varsayım gereğince bir $\mathcal{C}(-, a) \cong P_e$ izomorfizması vardır. $s \in P_e(a)$, $1_a$'nın görüntüsü olsun. O zaman her $h \in P_e(c)$, tam olarak bir $k \colon c \to a$ için $s k$'dir. $h = e$ için bu, $s r = e$ olan bir $r \colon b \to a$ verir. Şimdi $s (r s) = e s = s = s \, 1_a$ olur, dolayısıyla $r s = 1_a$'dır.
:::

::: check chk:cody-karoubi
1. $\operatorname{Kar}(\mathcal{C})$ içinde $1_A$ neden genel olarak $(A, d)$'den $(A, d)$'ye bir morfizma değildir?
2. $e$, $B$ üzerinden parçalansın. $\operatorname{Kar}(\mathcal{C})$ içinde $(A, e) \cong (B, 1_B)$ olduğunu gösterin.
3. $G$ bir grup olsun. $\operatorname{Kar}(\mathsf{B}G)$ nedir?
:::

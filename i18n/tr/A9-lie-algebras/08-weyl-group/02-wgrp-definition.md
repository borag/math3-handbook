---
title: "Weyl grubu"
source: content/A9-lie-algebras/08-weyl-group/02-wgrp-definition.md
source_hash: "3c7db813"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Herhangi bir kök sisteminin yansımaları bir grup üretir. Bu grubun sonlu olduğunu gösterir ve onu klasik tipler için buluruz.

## Tanım

::: definition def:wgrp-weyl-group (Weyl grubu)
$E$'deki bir $\Phi$ kök sisteminin **Weyl grubu** (Weyl group) $W = W(\Phi)$, $\alpha \in \Phi$ olan $s_\alpha$ yansımalarının ürettiği, $E$'nin doğrusal dönüşümlerinden oluşan gruptur.
:::

::: lean def:wgrp-weyl-group
:::

$s_\alpha^{-1} = s_\alpha$ olduğundan $W$'nin elemanları, $\beta_1, \dots, \beta_k \in \Phi$ olmak üzere $s_{\beta_1}s_{\beta_2}\cdots s_{\beta_k}$ çarpımlarıdır. Boş çarpım $e$'dir. Yarı basit bir Lie cebirinin kök sistemi için $W$'ye cebirin Weyl grubu denir.

::: proposition prop:wgrp-finite (Kökler üzerindeki etki) {lean="none: this library has only the first part, that W keeps the invariant forms and permutes the roots, not that W is finite and not the conjugation of reflections"}
$w \in W$ olsun.

1. $w$ iç çarpımı korur, $w\Phi = \Phi$'dir ve $v \in E$ ile $\alpha \in \Phi$ için $\langle wv, w\alpha\rangle = \langle v, \alpha\rangle$'dır.
2. Her $\alpha \in \Phi$ için $w\alpha = \alpha$ ise $w = e$'dir. Demek ki $W$, $\Phi$'nin permütasyonlarının bir grubuna izomorftur ve sonludur.
3. Her $\alpha \in \Phi$ için $ws_\alpha w^{-1} = s_{w\alpha}$'dır.
:::

::: proof
1. Bir yansıma iç çarpımı korur ve (R3) gereğince $\Phi$'yi $\Phi$'nin üzerine götürür. Her iki özellik çarpımlara geçer. $\langle v, \alpha\rangle$ sayısı iç çarpımlarla tanımlanır, dolayısıyla $w$ onu korur.

2. (R1) gereğince kökler $E$'yi gerer. Geren bir kümeyi eleman eleman sabit bırakan bir doğrusal dönüşüm birim dönüşümdür. Demek ki $W$'den $\Phi$'nin permütasyonlarının grubuna giden homomorfizma birebirdir. $\Phi$ kümesi sonludur, bu grup da öyledir.

3. $v \in E$ için
$$ ws_\alpha w^{-1}(v) = w\bigl(w^{-1}v - \langle w^{-1}v, \alpha\rangle\alpha\bigr) = v - \langle v, w\alpha\rangle w\alpha = s_{w\alpha}(v) , $$ {#eq:wgrp-conjugate}
burada $\langle w^{-1}v, \alpha\rangle = \langle v, w\alpha\rangle$ eşitliğini 1. madde verir.
:::

3\. madde, $w$'nin $\alpha$'nın aynasını $w\alpha$'nın aynasına taşıdığını söyler. Aşağıdaki ispatların hemen hepsinde bu formülü kullanırız.

## Ortogonal parçalar

$\Phi$, $E = E_1 \oplus E_2$ olmak üzere $\Phi_1$ ile $\Phi_2$'nin ortogonal birleşimi olsun. $\Phi_1$'in bir köküne göre yansıma $E_2$'nin her vektörünü sabit bırakır ve $E_1$'i kendisine götürür; iki parçanın yerleri değiştirildiğinde de aynısı geçerlidir. Demek ki bir parçanın yansımaları öteki parçanınkilerle değişmelidir ve her $w \in W$, $w_i$, $\Phi_i$'nin yansımalarının ürettiği grupta olmak üzere, bir $w_1w_2$ çarpımıdır. $w_i$ çarpanı, $w$'nin $E_i$'ye kısıtlamasının birim dönüşümle genişletilmişidir. Demek ki $w$, $w_1$ ve $w_2$'yi belirler ve
$$ W(\Phi) \cong W(\Phi_1) \times W(\Phi_2) . $$ {#eq:wgrp-product}
@prop:rsys-decomposition gereğince her Weyl grubu, indirgenemez kök sistemlerinin Weyl gruplarının direkt çarpımıdır. Örneğin $W(A_1) = \{e, -1\}$'in mertebesi $2$, $W(A_1 \times A_1)$'in mertebesi $4$'tür.

## Klasik tipler

@prop:rsys-classical önermesinin kök sistemlerini kullanırız. $\mathbb{R}^n$'nin bir işaretli permütasyonu, $\sigma$ bir permütasyon ve her $c_i$, $1$ ya da $-1$ olmak üzere $w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$ olan bir doğrusal dönüşümdür. $c_i = -1$ ise $w$'nin $i$'de bir işaret değişikliği vardır deriz.

::: proposition prop:wgrp-classical (Klasik tiplerin Weyl grupları) {lean="none: Mathlib does not compute the Weyl groups of the classical types"}

1. $W(A_n)$, $S_{n+1}$'e izomorftur. $w \in S_{n+1}$ olan $\varepsilon_i \mapsto \varepsilon_{w(i)}$ dönüşümlerinin, koordinatlarının toplamı $0$ olan vektörlere kısıtlamalarından oluşur. Mertebesi $(n + 1)!$'dir.
2. $W(B_n) = W(C_n)$, $\mathbb{R}^n$'nin bütün işaretli permütasyonlarının grubudur. Mertebesi $2^nn!$'dir.
3. $n \geq 2$ olan $W(D_n)$, işaret değişikliklerinin sayısı çift olan işaretli permütasyonların grubudur. Mertebesi $2^{n-1}n!$'dir.
:::

::: proof
1. @eq:wgrp-swap eşitliğinden $\varepsilon_i - \varepsilon_j$'ye göre yansıma, $i$ ve $j$ koordinatlarının yerlerini değiştirir. Demek ki $W(A_n)$'yi transpozisyonlar üretir ve @prop:alt-transpositions-generate gereğince bunlar $n + 1$ koordinatın bütün permütasyonlarını üretir. Bir $w$ permütasyonu $\varepsilon_i - \varepsilon_j$'yi sabit bırakıyorsa $w(i) = i$'dir. Demek ki iki farklı permütasyon, $E$'nin farklı dönüşümlerini verir.

2. $\varepsilon_i$ ile $2\varepsilon_i$ vektörlerinin aynası aynıdır ve $B_n$ ile $C_n$'nin öteki kökleri aynıdır. Demek ki her iki grubun üreteçleri aynıdır. $\varepsilon_i$'ye göre yansıma $v_i$'nin işaretini değiştirir. $\varepsilon_i - \varepsilon_j$'ye göre yansıma $v_i$ ile $v_j$'nin yerlerini değiştirir. $\varepsilon_i + \varepsilon_j$'ye göre yansıma $v$'yi $v - (v_i + v_j)(\varepsilon_i + \varepsilon_j)$'ye gönderir, dolayısıyla $i$ yerine $-v_j$'yi, $j$ yerine $-v_i$'yi koyar. Bütün bu dönüşümler işaretli permütasyonlardır. Tersine, bir işaretli permütasyon, koordinatların bir permütasyonunun ardından gelen işaret değişiklikleridir ve ikisi de köklere göre yansımaların çarpımıdır. İşaretli permütasyonların sayısı $2^nn!$'dir (@prop:sdp-hyperoctahedral-order).

3. Bu, @exr:wgrp-dn alıştırmasıdır. $\varepsilon_i - \varepsilon_j$ ve $\varepsilon_i + \varepsilon_j$'ye göre yansımaların çarpımı $v_i$ ve $v_j$'nin işaretlerini değiştirir, başka hiçbir şeyi değiştirmez.
:::

A3, 2. maddedeki gruba hiperoktahedral grup der ve onun için $B_n$ yazar. Bu ciltte $B_n$ kök sistemidir.

::: example ex:wgrp-small-orders (Küçük mertebeler)
$W(A_3)$'ün $4! = 24$, $W(B_3)$'ün $2^3 \cdot 3! = 48$ ve $W(D_4)$'ün $2^3 \cdot 4! = 192$ elemanı vardır. $W(D_3)$ grubunun, olması gerektiği gibi, $2^2 \cdot 3! = 24$ elemanı vardır: $A_3$ ile $D_3$ izomorftur (@exr:rsys-a3-d3) ve kök sistemlerinin bir izomorfizması yansımaları yansımalara taşır.
:::

::: check chk:wgrp-definition
1. $w \in W(A_3)$, $w(1) = 2$, $w(2) = 3$, $w(3) = 4$, $w(4) = 1$ olan $4$'lü döngü ve $\alpha = \varepsilon_1 - \varepsilon_2$ olsun. $w\alpha$'yı bulun ve @prop:wgrp-finite önermesinin 3. maddesini transpozisyonlarla kontrol edin.
2. $\Phi$, $A_2$ ile $B_2$'nin ortogonal birleşimi ise $W(\Phi)$ ne kadar büyüktür?
3. $-1$, $W(D_3)$'te midir? $W(D_4)$'te midir?
:::

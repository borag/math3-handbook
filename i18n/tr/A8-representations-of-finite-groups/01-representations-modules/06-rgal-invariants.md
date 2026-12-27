---
title: "Değişmez vektörler ve doğrusal karakterler"
source: content/A8-representations-of-finite-groups/01-representations-modules/06-rgal-invariants.md
source_hash: "0fb4322f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rgal-invariants (Değişmez vektörler)
Bir $V$ temsilinde $V^G = \{v \in V : \rho(g)v = v \text{, her } g \in G\}$ kümesinin vektörlerine temsilin **değişmez vektörler**i (invariant vectors) denir.
:::

::: lean def:rgal-invariants
:::

$V^G$ bir alt temsildir ve her $g$ onun üzerinde birim dönüşüm olarak etki eder. Bir $k^X$ permütasyon temsilinde $v = \sum_x a_x e_x$ vektörü için $\rho(g)v = \sum_x a_{g^{-1}x} e_x$ olur. Demek ki $v$ ancak ve ancak $a$ her yörünge üzerinde sabit ise değişmezdir. $e_x$'lerin yörüngeler üzerindeki toplamları $(k^X)^G$'nin bir tabanını oluşturur ve $\dim (k^X)^G$ yörüngelerin sayısıdır. Düzenli temsil için $k[G]^G$, $\sum_{g} g$'nin gerdiği doğrudur.

::: theorem thm:rgal-hom-invariants (Örgüleyen dönüşümler değişmezlerdir)
$G$'nin $V$ ve $W$ temsilleri için $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ olur. Dolayısıyla $\operatorname{Hom}_G(V, W) \cong (V^{*} \otimes W)^G$ olur.
:::

::: proof
Bir $f$ doğrusal dönüşümü, bütün $g$ için $\sigma(g)f\rho(g)^{-1} = f$ ise, yani bütün $g$ için $\sigma(g)f = f\rho(g)$ ise değişmezdir; bu da örgüleyen dönüşümün tanımıdır. @prop:rgal-dual-tensor-hom önermesindeki $\Phi$ denkliği bir örgüleyen dönüşümdür, bu yüzden $V^{*} \otimes W$'nin değişmez vektörlerini $\operatorname{Hom}(V, W)$'ninkiler üzerine götürür.
:::

::: lean thm:rgal-hom-invariants
:::

$V = k$ aşikâr olarak alınınca bir $f: k \to W$ dönüşümü $w = f(1)$ ile belirlenir ve ancak ve ancak $w \in W^G$ ise bir örgüleyen dönüşümdür. Demek ki $\operatorname{Hom}_G(k, W) \cong W^G$ olur. Bölüm 2, $\dim V^G$'yi izlerden hesaplar; Bölüm 3, $\dim \operatorname{Hom}_G(V, W)$'yi aynı yolla hesaplar.

## Doğrusal karakterler

::: definition def:rgal-linear-character (Doğrusal karakter)
Bir $\chi: G \to k^{\times}$ homomorfizmasına, yani derecesi $1$ olan bir temsile, $G$'nin $k$ üzerinde bir **doğrusal karakter**i (linear character) denir.
:::

::: lean def:rgal-linear-character
:::

Aşikâr temsil ve işaret temsili, $C_n$'nin $g^j \mapsto \zeta^{mj}$ dönüşümleri ve herhangi bir $\rho$ temsili için $g \mapsto \det\rho(g)$ (@exr:rgal-determinant) birer doğrusal karakterdir. $k^{\times}$ değişmeli olduğundan bir doğrusal karakter $G$'nin komütatörlerini göremez. $G'$ komütatör alt grubu olsun.

::: proposition prop:rgal-linear-abelianization (Doğrusal karakterler ve değişmelileştirme)
$G$'nin her $\chi$ doğrusal karakteri için $G' \subseteq \ker \chi$ olur. $\pi: G \to G/G'$ bölüm dönüşümü olmak üzere $\bar\chi \mapsto \bar\chi \circ \pi$ dönüşümü, $G/G'$'nün doğrusal karakterlerinden $G$'ninkilere birebir örten bir dönüşümdür.
:::

::: proof
$x, y \in G$ için, $k^{\times}$ değişmeli olduğundan, $\chi(xyx^{-1}y^{-1}) = \chi(x)\chi(y)\chi(x)^{-1}\chi(y)^{-1} = 1$ olur. Demek ki her komütatör $\ker \chi$ içindedir; onların ürettiği $G'$ alt grubu da öyledir. A3, @prop:hom-abelianization gereğince, çekirdeği $G'$'nü içeren bir homomorfizma, bir $\bar\chi: G/G' \to k^{\times}$ homomorfizması için $\chi = \bar\chi \circ \pi$ biçiminde çarpanlara ayrılır. Bu, ters dönüşümü verir ve $\pi$ örten olduğundan $\bar\chi$ tektir.
:::

::: lean prop:rgal-linear-abelianization
:::

$A_4$ için $\mathbb{C}$ üzerinde bir $\chi$ doğrusal karakteri alın. $V_4$'ün mertebesi $2$ olan üç elemanı $(1\ 2\ 3)$ ile birbirine eşleniktir, bu yüzden $\chi$ bunların üzerinde tek bir $\varepsilon$ değeri alır. $(1\ 2)(3\ 4) \cdot (1\ 3)(2\ 4) = (1\ 4)(2\ 3)$ olduğundan $\varepsilon^2 = \varepsilon$, dolayısıyla $\varepsilon = 1$ ve $V_4 \subseteq \ker\chi$ buluruz. $A_4/V_4$ bölüm grubu, mertebesi $3$ olan devirli bir gruptur; dolayısıyla $A_4$'ün üç doğrusal karakteri vardır ve bunlar için $\chi((1\ 2\ 3)) = 1$, $\omega$ ya da $\omega^2$ olur.

::: proposition prop:rgal-sign-standard (İşaret temsili ve standart temsil)
$n \ge 2$ olsun ve $k$, $1 + 1 \ne 0$ olan bir cisim olsun.

1. $S_n$'nin $k$ üzerindeki doğrusal karakterleri yalnızca aşikâr temsil ve işaret temsilidir ve bunlar birbirinden farklıdır.
2. $k$'nin karakteristiği $n$'yi bölmüyorsa $k^n = L \oplus V_0$ olur; burada $L$, $(1, \dots, 1)$'in gerdiği doğrudur ve aşikâr bir temsildir, $V_0$ ise standart temsildir.
:::

::: proof
1. $\chi$ bir doğrusal karakter olsun. Bir $t$ transpozisyonu için $\chi(t)^2 = \chi(t^2) = 1$, dolayısıyla $\chi(t) = \pm 1$ olur. Bütün transpozisyonlar $S_n$'de eşleniktir (A3, @thm:alt-conjugacy) ve $\chi(xtx^{-1}) = \chi(t)$ olur, bu yüzden $\chi$ onların üzerinde tek bir $\varepsilon$ değeri alır. Transpozisyonlar $S_n$'yi üretir (A3, @prop:alt-transpositions-generate), dolayısıyla $\varepsilon = 1$ ise $\chi = 1$, $\varepsilon = -1$ ise $\chi = \operatorname{sgn}$ olur. $k$'de $-1 \ne 1$ olduğundan bunlar farklıdır.
2. $L$ de $V_0$ da alt temsildir. $L$'nin bir $a(1, \dots, 1)$ vektörünün koordinatlarının toplamı $na$'dır; $k$'de $n \ne 0$ olduğundan bu toplam yalnızca $a = 0$ için $0$'dır. Demek ki $L \cap V_0 = 0$ ve $\dim L + \dim V_0 = 1 + (n - 1) = n$ olur.
:::

::: lean prop:rgal-sign-standard
:::

Bu, @fig:rgal-matrices içindeki resmi açıklar. $P(g)$'nin izi, $L$ üzerindeki iz olan $1$ ile $V_0$ üzerindeki izin toplamıdır; $V_0$ ise üçgenin düzlemidir. Karakteristik $n$'yi böldüğünde $(1, \dots, 1)$ vektörü $V_0$'dadır ve toplam direkt değildir.

::: check chk:rgal-invariants
1. $\{1, 2, 3\}$'ün farklı elemanlarının $6$ sıralı $(i, j)$ ikilisi üzerinde etki eden $S_3$ için $\dim (k^X)^G$'yi bulun.
2. Üçgenin düzlemi için $V^G$'yi bulun.
3. $C_2 \times C_2$'nin $\mathbb{C}$ üzerinde kaç doğrusal karakteri vardır?
:::

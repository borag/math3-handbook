---
title: "Bağlantı: Tate modülü üzerinde etki eden endomorfizmalar"
source: content/T4-elliptic-curves/09-isogenies/07-isog-link-a6.md
source_hash: "89ff3315"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $\operatorname{End}(E)$, A6 anlamında bir modül endomorfizmaları halkası olarak Tate modülü üzerinde etki eder.

## End(E)'nin Tate modülü üzerindeki etkisi {#sec:isog-endomorphism-modules link=A6}

A6, Bölüm 1, bir modülün $\operatorname{End}_R(M)$ endomorfizma halkasını tanımlar (@def:lmod-endomorphism-ring) ve $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$ olduğunu gösterir (@thm:lmod-end-free). Bu halka, değişmeli $R$ için $M_n(R)$'dir. $\ell \neq p$ asal olsun. Bir $\alpha$ endomorfizması $\ell$ ile değişmelidir, bu yüzden $\alpha_\ell(P_k) = (\alpha P_k)$ ile verilen dönüşüm, $T_\ell(E)$ üzerinde $\mathbb{Z}_\ell$-doğrusaldır. $T_\ell(E) \cong \mathbb{Z}_\ell^2$ olduğundan bir halka homomorfizması elde ederiz:
$$ \operatorname{End}(E) \to \operatorname{End}_{\mathbb{Z}_\ell}(T_\ell(E)) \cong M_2(\mathbb{Z}_\ell) , \qquad \alpha \mapsto \alpha_\ell . $$ {#eq:isog-tate-rep}
Bu homomorfizma birebirdir. $\alpha_\ell = 0$ ise $\alpha$, mertebesi $\ell$'nin bir kuvveti olan her noktayı sıfırlar, çünkü bu noktaların her biri bir $P_k$ olarak ortaya çıkar. Sıfırdan farklı bir izojeninin çekirdeği sonludur, dolayısıyla $\alpha = 0$ olur.

Uyumlu tabanlar alın ve $\zeta_k = e_{\ell^k}(P_k, Q_k)$ olsun. @thm:isog-weil-properties teoreminin 5. maddesi $\zeta_k^{\deg \alpha} = e_{\ell^k}(\alpha P_k, \alpha Q_k)$ verir. @prop:isog-galois-gl2 ispatındaki hesap ise $\zeta_k^{\det \alpha_\ell}$ verir. Böylece her $k$ için $\det \alpha_\ell \equiv \deg \alpha$ (mod $\ell^k$) olur ve şu eşitlikler elde edilir:
$$ \det \alpha_\ell = \deg \alpha , \qquad \operatorname{tr} \alpha_\ell = \alpha + \hat{\alpha} . $$
İz için birinci formülü $1 - \alpha$ üzerine uygulayın. Burada 2'ye 2'lik bir $A$ matrisi için $\det(I - A) = 1 - \operatorname{tr} A + \det A$ olur ve @thm:isog-endomorphism-classification ispatına göre $\deg(1 - \alpha) = 1 - (\alpha + \hat{\alpha}) + \deg \alpha$ olur. Dolayısıyla $\alpha_\ell$'nin karakteristik polinomu, o teoremdeki $T^2 - tT + \deg \alpha$ polinomudur. $\mathbb{F}_q$ üzerindeki bir eğrinin Frobenius endomorfizması için şu eşitlik geçerlidir:
$$ \#E(\mathbb{F}_q) = \deg(1 - \varphi) = \det(I - \varphi_\ell) . $$

$y^2 = x^3 - x$ üzerindeki $[i]$ için $A = [i]_2$ matrisinde $A^2 = -I$, iz 0 ve determinant 1'dir. 2 modülünde bu matris $E[2]$ üzerindeki etkidir ve $(1, 0)$ ile $(-1, 0)$ noktalarının yerlerini değiştirir. $P_1 = (1, 0)$, $Q_1 = (-1, 0)$ tabanında $A \equiv \bigl(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\bigr)$ buluruz. Karesi $I$'dır ve bu, olması gerektiği gibi, 2 modülünde $-I$'ya eşittir.

@eq:isog-tate-rep eşitliğindeki birebirlik, $\operatorname{End}(E) \otimes \mathbb{Z}_\ell \to M_2(\mathbb{Z}_\ell)$ dönüşümü için de geçerlidir [@silverman2009, Teorem III.7.4]. $M_2(\mathbb{Z}_\ell)$'nin rankı 4 olduğundan bu, $\operatorname{End}(E)$'nin rankının en çok 4 olduğunu gösterir. Bu, @thm:isog-endomorphism-classification teoreminin 2. maddesine doğru ilk adımdır.

::: check chk:isog-link-a6
1. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için $\varphi_\ell$'nin $\det$ ve $\operatorname{tr}$ değerlerini bulun.
2. $[2]$ dışında hiçbir endomorfizma $T_\ell(E)$ üzerinde neden $2I$ matrisiyle etki edemez?
:::

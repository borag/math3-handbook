---
title: Alıştırmalar
source: content/A3-groups/03-homomorphisms-quotients/exercises.md
source_hash: "ad7263da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hom-test-maps {level=1}
Bu dönüşümlerden hangileri homomorfizmadır? Her cevap için bir gerekçe verin.

1. $\mathbb{Z} \to \mathbb{Z}$, $x \mapsto 3x$.
2. $\mathbb{R}^{\times} \to \mathbb{R}^{\times}$, $x \mapsto \lvert x \rvert$.
3. $(\mathbb{R}, +) \to (\mathbb{R}, +)$, $x \mapsto x^2$.
4. $\mathrm{GL}_2(\mathbb{R}) \to \mathrm{GL}_2(\mathbb{R})$, $A \mapsto A^{-1}$.
5. $\mathbb{Z}/6 \to \mathbb{Z}/3$, $a \mapsto a \bmod 3$.
6. $S_3 \to S_3$, $\sigma \mapsto (1\ 2)\sigma$.
:::

::: exercise exr:hom-kernels-images {level=1}
Her homomorfizmanın çekirdeğini ve görüntüsünü bulun.

1. $\mathbb{Z} \to \mathbb{Z}/6$, $x \mapsto 4x \bmod 6$.
2. $\mathbb{C}^{\times} \to \mathbb{R}^{\times}$, $z \mapsto \lvert z \rvert$.
3. $D_4 \to \{1, -1\}$, dönmeleri $1$'e, yansımaları $-1$'e gönderen dönüşüm.
4. $\mathbb{Z}/12 \to \mathbb{Z}/12$, $x \mapsto 3x$.
:::

::: exercise exr:hom-normal-d4 {level=1}
@fig:cos-opening içindeki resim $D_4$'ün on alt grubunu gösterir. Bunlardan hangilerinin normal olduğuna karar verin ve altı tane olduğunu kontrol edin.
:::

::: exercise exr:hom-aut-z8 {level=2}
$\mathbb{Z}/8$'in otomorfizmalarını $\mu_k$ dönüşümleri olarak sıralayın. $\operatorname{Aut}(\mathbb{Z}/8)$'in tablosunu yazın ve bu grubun $\mathbb{Z}/4$'e değil, Klein dörtlü grubuna izomorf olduğunu gösterin.
:::

::: exercise exr:hom-center-dn {level=2}
$n \geq 3$ olsun. Tek $n$ için $Z(D_n) = \{e\}$, çift $n$ için $Z(D_n) = \{e, r^{n/2}\}$ olduğunu gösterin.
:::

::: exercise exr:hom-z2-mod-diagonal {level=2}
$(\mathbb{Z} \times \mathbb{Z})/\langle (1, 1) \rangle \cong \mathbb{Z}$ olduğunu gösterin. $(\mathbb{Z} \times \mathbb{Z})/\langle (2, 0) \rangle$ nedir?
:::

::: exercise exr:hom-center-cyclic-quotient {level=2}
$G$, $G/Z(G)$ devirli olan bir grup olsun. $G$'nin değişmeli olduğunu gösterin. Buradan, $|Z(G)| = 4$ olan 8 mertebeli bir $G$ grubunun var olmadığı sonucunu çıkarın.
:::

::: exercise exr:hom-commutator-dn {level=2}
$n \geq 3$ olsun. $D_n' = \langle r^2 \rangle$ olduğunu gösterin. Tek ve çift $n$ için $D_n/D_n'$ grubunun mertebesini bulun.
:::

::: exercise exr:hom-homs-z6-z4 {level=2}
1. $\mathbb{Z}/6$'dan $\mathbb{Z}/4$'e giden bütün homomorfizmaları bulun.
2. $\mathbb{Z}/m$'den $\mathbb{Z}/n$'ye giden homomorfizmaların sayısının $\gcd(m, n)$ olduğunu gösterin.
:::

::: exercise exr:hom-quotient-table {level=2 compute=true}
@alg:hom-quotient-table algoritmasının paketini kullanın.

1. $S_4$'ün tablosunu $(1\ 2\ 3\ 4)$ ve $(1\ 2)$ üreteçlerinden, $V$ alt grubunu da $(1\ 2)(3\ 4)$ ve $(1\ 3)(2\ 4)$ ile üretin. $S_4/V$'nin tablosunu yazdırın ve değişmeli olmadığını kontrol edin.
2. Altı yan kümenin mertebelerini bulun ve $S_4/V \cong S_3$ olmasının nedenini açıklayın.
3. Aynısını $D_4$ ve onun dönmeleri $\langle r \rangle$ için yapın.
:::

::: exercise exr:hom-correspondence-proof {level=3}
@thm:hom-correspondence teoremini ispatlayın. $\pi(H)$'nin bir alt grup olduğunu, $\pi^{-1}(\bar H)$'nin $N$'yi içeren bir alt grup olduğunu, iki dönüşümün birbirinin tersi olduğunu ve bunların kapsamayı, indeksi ve normalliği koruduğunu gösterin.
:::

::: exercise exr:hom-second-proof {level=3}
@thm:hom-second-isomorphism teoremini ispatlayın.
:::

::: exercise exr:hom-inner-center {level=3}
$\operatorname{Inn}(G) \cong G/Z(G)$ olduğunu gösterin. $\operatorname{Inn}(D_4)$ ve $\operatorname{Inn}(S_3)$ gruplarını bulun.
:::

::: exercise exr:hom-aut-cyclic-proof {level=3}
@prop:hom-aut-cyclic önermesini ispatlayın.
:::

::: exercise exr:hom-no-onto-q8-z4 {level=3}
$Q_8$'in 4 mertebeli elemanları olmasına rağmen, $Q_8$'den $\mathbb{Z}/4$'e giden örten bir homomorfizma olmadığını gösterin.
:::

::: exercise exr:hom-squares {level=3}
$G^2$, bütün elemanların $x^2$ karelerinin ürettiği, $G$'nin alt grubu olsun. $G^2$'nin normal olduğunu, $G/G^2$'nin her elemanının kendi tersi olduğunu ve $G' \subseteq G^2$ olduğunu gösterin.
:::

::: exercise exr:hom-noether-operators {level=4 source=noether1927}
Noether, izomorfizma teoremlerini operatörlü değişmeli gruplar olan modüller için ifade etti. $M$, $+$ ile yazılan bir değişmeli grup ve $\Omega$ bir küme olsun. $\Omega$'daki her $\omega$'nın $M$ üzerinde bir $x \mapsto \omega x$ homomorfizmasıyla etki ettiğini varsayın. Her $\omega$ için $\omega N \subseteq N$ olan bir $N$ alt grubuna $\Omega$-alt grup, $\varphi(\omega x) = \omega\varphi(x)$ sağlayan bir $\varphi$ homomorfizmasına $\Omega$-dönüşüm denir.

1. Bir $\Omega$-alt grup $N$ için $\omega(x + N) = \omega x + N$ tanımının $M/N$ üzerinde iyi tanımlı olduğunu gösterin.
2. Bir $\Omega$-dönüşümün çekirdeğinin ve görüntüsünün $\Omega$-alt grup olduğunu ve @thm:hom-first-isomorphism teoremindeki izomorfizmanın bir $\Omega$-dönüşüm olduğunu gösterin.
3. $\Omega$-alt gruplar için ikinci ve üçüncü izomorfizma teoremlerini ifade edin ve ispatlayın.
4. $\Omega$ boş olduğunda, $\Omega$ bir vektör uzayına etki eden bir $F$ cismi olduğunda ve bir vektör uzayı üzerindeki doğrusal operatör $T$ için $\Omega = \{T\}$ olduğunda $\Omega$-alt gruplar nelerdir?
:::

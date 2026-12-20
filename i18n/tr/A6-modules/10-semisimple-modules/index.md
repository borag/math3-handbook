---
title: Basit ve yarı basit modüller
source: content/A6-modules/10-semisimple-modules/index.md
source_hash: "33415dc7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi $6$ olan devirli grubun grup cebiri $\mathbb{Q}[C_6]$, $\mathbb{Q}$ üzerinde boyutu $6$ olan bir halkadır. Bu halka dört cismin çarpımı olarak ayrışır: $\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$. Bu cisimlerin boyutları $1$, $1$, $2$ ve $2$'dir (@fig:ssm-opening). Her çarpan, $0$ ve kendisi dışında alt modülü olmayan bir modüldür ve halka bunların direkt toplamıdır. Bu bölümde böyle modülleri, yani basit modülleri, ve bunların direkt toplamı olan modülleri, yani yarı basit modülleri inceleyeceğiz. Schur lemması aralarındaki dönüşümleri denetler ve sonuç, $\mathbb{Q}[C_6]$ gibi halkalar üzerindeki her modülü betimler. Aynı fikirler, bir matrisin her değişmez alt uzayı için değişmez bir tümleyeni olup olmadığına da karar verir.

::: figure fig:ssm-opening {fig=a6-ssm-opening width=0.9}
$\mathbb{Q}[C_6] \cong \mathbb{Q}[x]/(x^6 - 1)$ halkası, $6$ boyutlu bir şerit olarak gösteriliyor. $x^6 - 1 = \Phi_1 \Phi_2 \Phi_3 \Phi_6$ çarpanları onu boyutları $1$, $1$, $2$ ve $2$ olan dört basit toplam terimine ayırır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}$, $k[x]$ ve $M_n(D)$ üzerindeki basit modülleri bulmak ve aralarındaki dönüşümlerde Schur lemmasını kullanmak;
- bir modülün yarı basit olup olmadığına, birbirine denk üç biçiminin her biriyle karar vermek;
- bir matrisin yarı basit bir modül verip vermediğine minimal polinomundan karar vermek;
- devirli bir grubun grup cebirini basit toplam terimlerine ayırmak ve karakteristiğin mertebeyi böldüğü durumda bunun neden bozulduğunu görmek;
- bir modülün izotipik bileşenlerini, endomorfizma halkasını ve kaidesini bulmak;
- yarı basit halkaları tanımak ve bütün modüllerinin yarı basit ve projektif olduğunu kullanmak.

## Ön koşullar

[[zorns-lemma|Zorn lemmasını]] (@thm:fld-zorn) ve modüller için izomorfizma teoremlerini (@thm:modh-isomorphism-theorems) bilmeniz gerekir. Ayrıca elemanter bölenleriyle birlikte [[module-of-operator|operatörün modülünü]] (@def:canf-module-of-operator, @thm:snf-elementary), [[group-algebra|grup cebirlerini]] (@def:lmod-group-algebra), [[endomorphism-ring|endomorfizma halkalarını]] (@thm:lmod-end-of-r) ve [[projective-module|projektif modülleri]] (@thm:proj-equivalent) bilmeniz gerekir. Bölüm 9 [[composition-series|bileşim serilerini]] (@thm:flen-jordan-holder) verir, A4 ise Çin kalan teoremini (@thm:rcrt-crt) verir. A2'deki [[semisimple-operator|yarı basit operatörler]] (@def:minp-semisimple), @sec:ssm-operators kısmına motivasyon sağlar.

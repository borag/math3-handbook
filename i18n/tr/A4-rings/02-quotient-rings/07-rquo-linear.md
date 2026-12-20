---
title: Vektör uzaylarında ve gruplarda bölüm yapıları
source: content/A4-rings/02-quotient-rings/07-rquo-linear.md
source_hash: "bef1bed3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Vektör uzaylarında ve gruplarda bölüm yapıları {#sec:rquo-linear-link link=A2}

Bu kısım, bu bölümü A2 ve A3'teki bölüm yapılarına bağlar. Kitabın geri kalanı bu kısma dayanmaz. A2, Bölüm 2, bir vektör uzayının bir alt uzaya göre [[quotient-space|bölüm uzayı]] $V/W$ yapısını kurar. A3, Bölüm 3, bir grubun bir normal alt gruba göre bölüm grubu $G/N$ yapısını kurar. Bu bölüm ise bir halkanın bir ideale göre [[quotient-ring|bölüm halkası]] $R/I$ yapısını kurar. Üçü de aynı kurulumdur.

Her durumda sınıflar bir alt grubun yan kümeleridir ve ek yapı, alt grubun bir özelliği sayesinde sınıflara geçer. Gruplarda bu özellik normalliktir (@prop:hom-quotient-group), vektör uzaylarında skalerlerle kapalılıktır (@prop:quo-well-defined), halkalarda ise ideallerin emme özelliğidir (@prop:rquo-well-defined).

Teoremler de teker teker eşleşir. Bu bölümdeki her ispat, gruplar için olan teoremi $(R, +)$ üzerine uygular ve çarpımlar hakkında bir satır ekler. A2'deki her ispat da skalerler hakkında bir satır ekler.

| A3, Bölüm 3 | A2, Bölüm 2 | Bu bölüm |
| --- | --- | --- |
| @prop:hom-universal | @thm:quo-universal | @prop:rquo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism | @thm:rquo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism | @prop:rquo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism | @prop:rquo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence | @thm:rquo-correspondence |

Alt nesneler bir bakımdan ayrılır. Bir vektör uzayında her alt uzay bir çekirdektir. Bir grupta yalnızca normal alt gruplar çekirdektir. Bir halkada çekirdekler ideallerdir ve bir ideal hemen hiçbir zaman alt halka değildir: bir alt halka $1$'i içerir ve $1$'i içeren bir ideal bütün halkadır.

## Bir operatörün ürettiği halka

$T$, $F$ cismi üzerinde sonlu boyutlu bir $V$ vektör uzayında bir doğrusal operatör olsun. $T$'de değerlendirme, $p \mapsto p(T)$, $F[x]$'ten $V$ üzerindeki operatörler halkasına bir halka homomorfizmasıdır (A2'deki [[polynomial-of-operator|bir operatörün polinomları]]). Görüntüsü, $T$'nin bütün polinomlarından oluşan $F[T]$ halkasıdır. Çekirdeği, $T$'yi sıfırlayan polinomların kümesidir. Bu küme, @thm:minp-minimal-polynomial gereğince minimal polinomun katlarından oluşan $(m_T)$ idealidir. Böylece @thm:rquo-first-isomorphism şunu verir:
$$ F[T] \cong F[x]/(m_T) . $$
@prop:rquo-irreducible-maximal gereğince $F[T]$ halkası, ancak ve ancak $m_T$ indirgenemez ise bir cisimdir.

::: example ex:rquo-rotation (Bir dönme ve bir izdüşüm)
$J$, $\mathbb{R}^2$'nin çeyrek dönmesi olsun. O zaman $J^2 = -I$ ve $m_J = x^2 + 1$ olur. Yani $\mathbb{R}[J] = \{aI + bJ\} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ ve $aI + bJ$ matrisleri karmaşık sayılar gibi çarpılır.

$P$, $\mathbb{R}^2$'nin bir doğru üzerine izdüşümü olsun. O zaman $P^2 = P$ ve $m_P = x^2 - x = x(x - 1)$ olur. Bu polinom indirgenemez değildir ve $\mathbb{R}[P] \cong \mathbb{R}[x]/(x(x - 1))$ halkasında sıfır bölenler vardır: $P \neq 0$ ve $P \neq I$ iken $P(P - I) = 0$. Bölüm 7, bu halkanın $\mathbb{R} \times \mathbb{R}$ olduğunu gösterir.
:::

::: check chk:rquo-linear
1. $T$, $\mathbb{Q}^2$ üzerinde $T(x, y) = (y, 2x)$ ile verilen operatör olsun. $m_T$'yi bulun ve $\mathbb{Q}[T]$'nin bir cisim olup olmadığına karar verin.
2. $T$, $\mathbb{R}^3$'ün bir düzlem üzerine izdüşümü olsun. $\mathbb{R}[T]$ bir tamlık bölgesi midir?
:::

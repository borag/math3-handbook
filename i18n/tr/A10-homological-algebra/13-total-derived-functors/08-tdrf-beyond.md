---
title: "Türetilmiş bir kategorinin unuttuğu"
source: content/A10-homological-algebra/13-total-derived-functors/08-tdrf-beyond.md
source_hash: "dd067d64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küçük kümeler üzerinde sıfır olan morfizmalar

Demetler yapıştırılabilir: bir demet morfizması, onu bir açık örtünün kümeleri üzerinde bildiğimizde bilinir. Türetilmiş kategorilerdeki morfizmaların bu özelliği yoktur.

::: example ex:tdrf-gluing (Yapıştırma başarısız olur)
Çemberi iki açık $U$ ve $V$ yayı ile örtün. @thm:dcat-ext gereğince
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(S^1))}(\mathbb{Z}, \mathbb{Z}[1]) = H^1(S^1, \mathbb{Z}) \cong \mathbb{Z} . $$
$\varepsilon$ bir üreteç olsun. $U$ yayı üzerinde o, $H^1(U, \mathbb{Z}) = 0$'ın bir elemanıdır, $V$ üzerinde de aynı biçimde. Dolayısıyla $\varepsilon$ ve $0$, $U$ üzerinde ve $V$ üzerinde eşittir, ama $\varepsilon \neq 0$'dır.

Konileri de farklıdır. $0$'ın konisi $(\mathbb{Z} \oplus \mathbb{Z})[1]$'dir. $\varepsilon$'un konisi $\mathcal{E}[1]$'dir; burada $0 \to \mathbb{Z} \to \mathcal{E} \to \mathbb{Z} \to 0$, sınıfı $-\varepsilon$ olan genişlemedir (@thm:dcat-ext). Bu demet her yay üzerinde $\mathbb{Z}^2$'dir ve çemberin çevresinde bir tur, köşegen dışındaki elemanın işareti farkıyla, satırları $(1, 1)$ ve $(0, 1)$ olan bir matrisle etki eder. Dolayısıyla iki koni $U$ üzerinde ve $V$ üzerinde izomorftur. Çember üzerinde izomorf değillerdir, çünkü $H^0(S^1, \mathbb{Z}^2) = \mathbb{Z}^2$ ve $H^0(S^1, \mathcal{E}) = \mathbb{Z}$'dir.
:::

@fig:tdrf-gluing kaybolan bilgiyi gösterir.

::: figure fig:tdrf-gluing {fig=a10-tdrf-gluing width=0.9}
Çember üzerinde $\mathbb{Z} \to \mathbb{Z}[1]$ morfizmaları. $U$ ve $V$ yaylarının her biri üzerinde $\varepsilon$'dan $0$'a bir homotopi vardır. Kesişimin iki parçası üzerinde homotopiler $0$ ve $1$ tam sayıları kadar farklıdır ve türetilmiş kategorinin unuttuğu bu farktır.
:::

Her yay üzerinde $\varepsilon$ bir nedenle, yani bir homotopi nedeniyle $0$'dır ve türetilmiş kategori yalnızca bu olguyu saklar. Funktöryel olmayan koniler (@prop:tria-cone-not-functor) aynı kaybın başka bir biçimidir.

## Zenginleştirmeler

Bilgi hâlâ oradadır: $\operatorname{Hom}^\bullet(A, B)$ komplekslerindedir. Bir $\mathcal{C}$ *dg kategorisinin* nesneleri, herhangi iki nesne için bir $\operatorname{Hom}_{\mathcal{C}}(A, B)$ kompleksi ve birim morfizmalarla birlikte, $\operatorname{Hom}_{\mathcal{C}}(B, C) \otimes \operatorname{Hom}_{\mathcal{C}}(A, B) \to \operatorname{Hom}_{\mathcal{C}}(A, C)$ kompleks morfizmaları olan birleşmeli bileşkeleri vardır. $H^0(\mathcal{C})$ homotopi kategorisinin nesneleri aynıdır, morfizmaları ise $H^0(\operatorname{Hom}_{\mathcal{C}}(A, B))$ gruplarıdır. $\mathcal{C}$'nin kaydırmaları ve konileri varsa $H^0(\mathcal{C})$ üçgenlenmiş bir kategoridir.

::: definition def:tdrf-enhancement (Zenginleştirme) {lean="none: Mathlib has no dg categories and their enhancements"}
Üçgenlenmiş bir $\mathcal{T}$ kategorisinin bir **dg zenginleştirme**si (dg enhancement), üçgenlenmiş kategorilerin bir $H^0(\mathcal{C}) \simeq \mathcal{T}$ denkliğiyle birlikte, kaydırmaları ve konileri olan bir $\mathcal{C}$ dg kategorisidir.
:::

Örneğin, aralarındaki $\operatorname{Hom}^\bullet_R$ kompleksleriyle birlikte, $R$-modüllerin K-injektif komplekslerini alın. @thm:dcat-unbounded gereğince bunlar $\mathsf{D}(R)$'nin bir zenginleştirmesidir. Bir zenginleştirmede koni, $0$ dereceli kapalı morfizmalar üzerinde bir funktördür ve homotopileri sakladığımızda yapıştırma işler [@keller2006].

::: theorem thm:tdrf-lunts-orlov (Lunts ve Orlov) {lean="none: the statement uses dg categories and their enhancements, which Mathlib does not have"}
$k$ bir cisim olsun. Bir $A$ $k$-cebirinin $\mathsf{D}(A)$ türetilmiş kategorisinin $k$-doğrusal bir zenginleştirmesi vardır ve bu, kuazi denklik farkıyla biriciktir. $k$ üzerindeki kuazi projektif bir $X$ şeması için aynısı, kuazi koherent demetlerin türetilmiş kategorisi, onun mükemmel kompleksleri ve koherent demetlerin sınırlı türetilmiş kategorisi için geçerlidir.
:::

Bir *kuazi denklik*, dg kategorilerinin iki özelliği olan bir funktörüdür. Bütün morfizma kompleksleri üzerinde bir kuazi izomorfizma, $H^0$ üzerinde ise bir denkliktir. Böyle funktörlerin bir zinciri onları birleştiriyorsa iki zenginleştirme aynıdır. İspat [@luntsorlov2010] içindedir. Teoremi yalnızca bilgi olarak kullanıyoruz.

Teorem bütün üçgenlenmiş kategoriler için doğru değildir. @exr:tria-no-model alıştırmasındaki kategorinin zenginleştirmesi yoktur. Rizzardo ve Van den Bergh, bir cisim üzerinde iki farklı zenginleştirmesi olan üçgenlenmiş bir kategori buldu [@rizzardovandenbergh2019].

## Daha yeni biçimler

Bir zenginleştirme, bir *kararlı sonsuz kategorinin* bir biçimidir. Birçok modern metin onu ilk kavram olarak alır ve üçgenlenmiş kategoriyi ondan elde eder. Clausen ve Scholze'nin yoğunlaştırılmış matematiği böyle çalışır. Orada yoğunlaştırılmış değişmeli grupların türetilmiş kategorisi, topolojik grupların kötü davranan bir kategorisinin yerini alır [@scholze2022]. Sıvı vektör uzayları üzerine merkezî teoremi, belirli $\operatorname{Ext}^i$ gruplarının $0$ olduğunu söyler [@scholze2021]. Bu teorem Temmuz 2022'de Lean'de denetlendi [@commelin2022]. Projede, bu cildin uzun tam dizileri ve $\operatorname{Ext}$ grupları Lean'de gerekliydi.

::: check chk:tdrf-beyond
1. Çember üzerinde $\mathbb{Z} \oplus \mathbb{Z}[1]$'in, $U$ üzerinde ve $V$ üzerinde eşit olan iki farklı endomorfizmasını bulun.
2. Bir dg kategorisindeki hangi morfizmalar $H^0(\mathcal{C})$'de morfizma verir?
3. @ex:tdrf-gluing neden demetlerin yapıştırılmasıyla çelişmez?
:::

---
title: Notlar
source: content/F5-computability/11-turing-degrees/notes.md
source_hash: "56049294"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Post, 1944 tarihli konuşmasında $K$'nın altında karar verilemez bir h.s. küme olup olmadığını sordu ve bu arayışta yaratıcı, basit ve hiperbasit kümeleri tanıttı [@post1944]. Kleene ve Post 1954'te Turing derecelerini bir yapı olarak tanımladılar ve sonlu genişletmelerle $\mathbf{0}'$'ın altında karşılaştırılamaz dereceler kurdular [@kleenepost1954]. Myhill 1955'te yaratıcı kümelerin $1$-tam olduğunu ve $1$-denk kümelerin hesaplanabilir olarak izomorf olduğunu ispatladı [@myhill1955]. Muchnik 1956'da, Friedberg ise 1957'de Post problemini birbirinden bağımsız olarak öncelik yöntemiyle cevapladı [@muchnik1956; @friedberg1957]. Sacks, 1963'te bölme teoremini, 1964'te yoğunluk teoremini ispatladı [@sacks1963; @sacks1964]. Lachlan ve Yates 1966'da birbirinden bağımsız olarak minimal ikililer buldular [@lachlan1966; @yates1966].

## Buradan nereye

Bölüm 12'de, kümesi ko-h.s. olan ama karar verilebilir olmayan sıkıştırılamaz dizgilerle karşılaşacaksınız. Bölüm 13, her h.s. kümenin, bir $p$ polinomu için $p(a, x_1, \dots, x_k) = 0$ denkleminin doğal sayılarda bir çözümü bulunan $a$ parametreleri kümesi olduğunu gösterir. Demek ki bu bölümün dereceleri sayı teorisinde de ortaya çıkar. Sonsuz zarar yöntemi ve h.s. derecelerin yapısı, hesaplanabilirlik üzerine yazılmış lisansüstü cilde aittir.

## Başka kitaplar

[@rogers1967], m-derecelerini, yaratıcı kümeleri ve Myhill teoremlerini ayrıntılı biçimde işler. [@odifreddi1989], m ile $T$ arasındaki indirgenebilirlikleri kapsar. [@soare1987] ve [@soare2016], öncelik yöntemini sonlu zarardan yoğunluk teoremine kadar geliştirir. [@mathlib2026] içinde `TuringDegree` ve onun kısmi sıralaması `TuringDegree.instPartialOrder`, `TuringEquivalent` ve `partrec_iff_forall_turingReducible` bulunur. Ayrıca `ManyOneEquiv` ve `ManyOneDegree` vardır; orada birleşim toplama olarak tanımlanır ve `ManyOneDegree.add_le` de bulunur.

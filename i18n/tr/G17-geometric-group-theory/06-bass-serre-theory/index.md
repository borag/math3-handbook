---
title: "Bass-Serre teorisi"
source: content/G17-geometric-group-theory/06-bass-serre-theory/index.md
source_hash: "594d0cfe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:bsth-opening içinde üç grup ağaçlar üzerinde etki eder ve alttaki bölüm çizgeleri küçüktür. Bölüm çizgesi grubu geri vermez. Ama köşelerindeki ve ayrıtlarındaki sabitleyenleri de yazarsak grubun tamamını elde ederiz.

::: figure fig:bsth-opening {fig=g17-bsth-opening width=1.0}
Üç grup ağaçlar üzerinde etki eder. Her ağacın altında onun bölüm çizgesi vardır. $D_\infty$ için içi boş köşeler eski ayrıtların orta noktalarıdır.
:::

Teori, birleştirilmiş serbest çarpımlar ve $BS(m, n)$ grupları için normal biçimler verir ve bunların alt gruplarını betimler. Bölüm 5'teki ağaçla birlikte Stallings teoremini ispatlar: birden fazla ucu olan sonlu üreteçli bir grup, sonlu bir grup üzerinde parçalanır. Sonda, hiç parçalanmayan gruplarla karşılaşırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ağaç üzerindeki bir etkinin bölüm çizgesini ve sabitleyenlerini bulmak;
- bir kelimenin $1$ olup olmadığına normal biçimlerle ve Britton lemmasıyla karar vermek;
- bir ağaç üzerinde etki eden bir grubu birleştirilmiş serbest çarpım, HNN genişlemesi ya da gruplar çizgesi olarak yazmak;
- $SL(2, \mathbb{Z})$ içindeki bir matrisi, sonlu mertebeli iki üretecin bir kelimesi olarak yazmak;
- bir grubun her ağacın bir köşesini sabit bıraktığını ispatlamak.

## Ön koşullar

Ağaçları ve maksimal ağaçları (@def:svk-graph, @def:svk-maximal-tree), birleştirilmiş serbest çarpımları (@def:svk-amalgam), sunumları (@def:pres-presentation) ve @sec:wmet-gallery kısmındaki grupları bilmeniz gerekir. Kısım 6.7, kesimleri ve Bölüm 5'teki yapı ağacını (@thm:gend-structure-tree) kullanır. Daha önce olduğu gibi, gruplar soldan etki eder ve $[x, y] = xyx^{-1}y^{-1}$ olur.

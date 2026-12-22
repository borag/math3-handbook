---
title: "Siklotomik cisimler ve düzenli asallar için Fermat'nın son teoremi"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/index.md
source_hash: "101d286e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1 Mart 1847'de Gabriel Lamé, Paris'teki Bilimler Akademisi'ne Fermat'nın son teoremini ispatladığını söyledi [@lame1847; @oconnor1996fl]. Fikri çarpanlara ayırmaktı. Beşinci birim kökler $1, \zeta, \dots, \zeta^4$ ile $33 = 2^5 + 1^5$ sayısı, @fig:cyfd-opening içindeki beş $2 + \zeta^i$ sayısının çarpımıdır. Beş çarpanın ortak hiçbir şeyi yoksa ve çarpımları bir beşinci kuvvetse, sıradan tam sayılarda olduğu gibi, her çarpan bir beşinci kuvvettir. Lamé'den sonra Joseph Liouville konuştu ve bu son adımın böyle sayılar için neden doğru olması gerektiğini sordu. Doğru mudur?

::: figure fig:cyfd-opening {fig=t2-cyfd-opening width=0.95}
$\zeta = e^{2\pi i/5}$ olmak üzere, $33 = 2^5 + 1^5$ sayısının beş $2 + \zeta^i$ çarpanı düzlemde. Merkezi $2$ ve yarıçapı $1$ olan çemberin üzerinde dururlar. Gerçek çarpan $3$'tür, öteki dördünün çarpımı ise $11$'dir.
:::

Adım bazı üsler için doğru, bazıları için yanlıştır ve $23$, tek türlü çarpanlamanın geçersiz olduğu ilk üstür. Bu bölümde soruyu Kummer'in teoremine kadar izliyoruz. $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkasını, bütün asalların onun içindeki parçalanışını ve birimleri için bir kuralı belirliyoruz. Sonra, $p$ düzenli bir asal olduğunda $x^p + y^p = z^p$ denkleminin $p \nmid xyz$ olan hiçbir çözümü olmadığını ve $3$ üssünün hiçbir çözümü olmadığını ispatlıyoruz. Son kısımlar düzensiz asalların nasıl bulunduğunu, Jacobi toplamlarının kübik bir eğri üzerindeki noktaları nasıl saydığını ve teorinin Kummer'den sonra nereye gittiğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}[\zeta_n]$'nin $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkası olduğunu ispatlamak ve bu cismin diskriminantını hesaplamak;
- $\mathbb{Q}(\zeta_n)$'de her asal sayı için, $n$'yi bölen asallar için de, $e$, $f$ ve $g$'yi bulmak;
- $\mathbb{Z}[\zeta_p]$'nin her birimini $\zeta_p$'nin bir kuvveti ile gerçek bir birimin çarpımı olarak yazmak;
- $\mathbb{Z}[\zeta_3]$ ve $\mathbb{Z}[\zeta_5]$'te tek türlü çarpanlamanın geçerli olduğunu, $\mathbb{Z}[\zeta_{23}]$'te ise geçerli olmadığını göstermek;
- düzenli bir asal için Fermat'nın son teoreminin birinci durumunu, $3$ üssü için ise teoremin tamamını ispatlamak;
- bir sınıra kadar olan düzensiz asalları $p$ modülündeki Bernoulli sayılarından bulmak;
- Jacobi toplamlarını hesaplamak ve $x^3 + y^3 = 1$'in $\mathbb{F}_p$ üzerindeki noktalarını saymak.

## Ön koşullar

Bu cildin Bölüm 1-4'ü gerekir. Bölüm 1'den [[ring-of-integers|tam sayılar halkasını]] ve eşlenikler üzerine Kronecker teoremini, Bölüm 2'den diskriminantı ve iki cismin bileşik cismini kullanırız. Bölüm 3'ten [[norm-of-ideal|idealin normunu]] ve tek türlü çarpanlamayı, Bölüm 4'ten $e$, $f$, $g$ sayılarını ve [[frobenius-element|Frobenius elemanını]] kullanırız. A5'ten [[cyclotomic-field|siklotomik cisimler]] ve Galois grupları, [[gauss-period|Gauss periyotları]] ile birlikte (Bölüm 7) gerekir. A4'ten [[euclidean-domain|Öklid bölgeleri]] (Bölüm 4), A7'den [[ideal-class-group|ideal sınıf grubu]] (Bölüm 10), T1'den ise Gauss toplamları gerekir. Kısım 8, N5'teki Bernoulli sayılarını kullanır.

Bu bölümde $\zeta_n = e^{2\pi i/n}$'dir ve $\sigma_a$, $\mathbb{Q}(\zeta_n)$'nin $\sigma_a(\zeta_n) = \zeta_n^a$ olan otomorfizmasıdır. $p$ harfi bir asal sayıdır. Kısım 4'ten itibaren tek sayıdır ve o zaman $\zeta_p$ için $\zeta$, $1 - \zeta$ için $\lambda$ yazarız. $x$'in karmaşık eşleniği $\bar x$'tir.

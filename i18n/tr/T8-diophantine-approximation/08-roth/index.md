---
title: Roth teoremi
source: content/T8-diophantine-approximation/08-roth/index.md
source_hash: "807d095f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Liouville, derecesi $n$ olan bir cebirsel sayı için $n$ üssüne izin veriyordu, Thue $\frac n2 + 1$ üssüne, Dyson ise $\sqrt{2n}$ üssüne. Roth'un 1955 tarihli teoremi $2$'ye ulaşır ve Dirichlet teoremi bunun son nokta olduğunu gösterir: cebirsel bir irrasyonel sayı için $\lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$ koşulunu sağlayan yalnızca sonlu sayıda kesir vardır. @fig:drot-convergents, $\sqrt[3]2$ sayısının yakınsayanları için $\lvert\sqrt[3]2 - p/q\rvert = q^{-e}$ eşitliğini sağlayan $e$ üslerini gösterir.

::: figure fig:drot-convergents {fig=t8-drot-convergents width=0.9}
$\sqrt[3]2$ sayısının $p_n/q_n$ yakınsayanlarının $1 \leq n \leq 44$ için üsleri, $\log_{10}q_n$ değerine karşı. Doğrular, sırasıyla Liouville'in, Thue ve Siegel'in, Dyson'ın ve Roth'un $3$, $2.5$, $\sqrt6$ ve $2$ üsleridir. Yalnızca $\frac54$, $3$'ün üstündedir. $q_{34}$'teki nokta $534$ kısmi bölümünden gelir.
:::

İspat, Bölüm 7'deki yöntemi $m$ değişkene taşır. Çok değişkenli bir polinomun tek terimlilerinin büyük bölümünün ağırlıklı derecesi ortaya yakındır, bu yüzden Siegel lemması $(\alpha, \dots, \alpha)$ noktasında indeksi büyük olan bir polinom verir. $m$ tane iyi kesirde indeks büyük kalır. Genelleştirilmiş Wronskiyenlerle ispatlanan Roth lemması ise indeksin küçük olması gerektiğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çok değişkenli bir polinomun indeksini hesaplamak ve bir kutunun ağırlıklı bir düzeyin altında kalan noktalarını saymak;
- Roth'un yardımcı polinomunu kurmak ve katsayılarını sınırlamak;
- genelleştirilmiş Wronskiyenleri kullanmak ve Roth lemmasının tümevarımını izlemek;
- Roth teoremini, seçimleri doğru sırada yaparak ispatlamak ve ispatın neyi vermediğini söylemek;
- Ridout teoremini aşkınlık için ve $\frac32$'nin kuvvetleri için kullanmak.

## Ön koşullar

Bölüm 5'ten Siegel lemması (@lem:dgsc-siegel), Bölüm 7'den ise indeks (@def:dsie-index), türevlerin determinantı (@lem:dsie-nonvanishing) ve boşluk ilkesi (@lem:dsie-gap) gereklidir. Bölüm 2'den bir sayının üssünün kısmi bölümlerinden elde edilmesi (@thm:dcfr-exponent), A4'ten de Gauss lemması (@thm:pring-gauss-lemma) gereklidir.

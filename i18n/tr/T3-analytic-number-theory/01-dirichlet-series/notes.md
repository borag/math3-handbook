---
title: "Notlar"
source: content/T3-analytic-number-theory/01-dirichlet-series/notes.md
source_hash: "4f27ae51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler $\zeta(s)$ için çarpımı ve $\sum \frac1p$'nin ıraksadığını 1737'de buldu [@euler1737]. Dirichlet $\tau(n)$'nin ortalama değerini $O(\sqrt x)$ hatasıyla 1849'da buldu [@dirichlet1849]. Mertens asallar üzerinden toplamlar ve çarpım hakkındaki teoremlerini 1874'te ispatladı [@mertens1874]. Yarı düzlemlerdeki yakınsaklık 1884'te J. L. W. V. Jensen'e aittir [@jensen1884], teoriyi ise 1894'te E. Cahen geliştirdi [@cahen1894]. Landau lemmasını 1905'te ispatladı [@landau1905]. Onu, Chebyshev'in $4n + 1$ ve $4n + 3$ asalları hakkındaki bir iddiası için kullandı. @exr:ands-turan alıştırmasındaki ispat 1934'te P. Turán'a aittir [@turan1934].

## Buradan nereye

Bölüm 2, $\zeta(s)$'yi kritik şeride devam ettirir. Bölüm 3, @prop:ands-integral-formula önermesini tersine çevirir: bir kontur integrali $A(x)$'in ana terimini verir ve bu, asal sayı teoremini ispatlar. Bölüm 7 integraller için Landau lemmasını kullanır, Bölüm 9 ise bölen problemine geri döner.

## Başka kitaplar

[@montgomeryvaughan2007, Bölüm 1 ve 2] bu bölümün teorisini ve çok daha fazla alıştırma içerir. [@davenport2000, Bölüm 7] asallar üzerinden toplamları, [@titchmarsh1986, Bölüm 1] $\zeta(s)$'den kurulan serileri, [@hardyriesz1915] ise genel Dirichlet serilerinin yakınsaklığını içerir.

Bu bölümün büyük bir parçası Mathlib'de vardır [@mathlib2026]. Orada kısmi toplama için `sum_mul_eq_sub_integral_mul`, @prop:ands-integral-formula için `LSeries_eq_mul_integral` ve @thm:ands-uniqueness için `LSeries_injOn` vardır. $\mu$ ve $\Lambda$'nın serileri `ArithmeticFunction.LSeries_zeta_mul_Lseries_moebius` ve `ArithmeticFunction.LSeries_vonMangoldt_eq_deriv_riemannZeta_div` adlarını taşır. Landau lemmasının bir parçası `LSeries.positive_of_differentiable_of_eqOn` olarak vardır. Oradaki `LSeries`, mutlak yakınsayan bir toplamdır. $\sigma_c$ apsisini ve Mertens teoremlerinden hiçbirini bulamadık. Bu bölüm için bir Lean modülü `Math3/T3/Ch01DirichletSeries.lean` olurdu.

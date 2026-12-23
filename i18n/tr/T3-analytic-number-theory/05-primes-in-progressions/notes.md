---
title: "Notlar"
source: content/T3-analytic-number-theory/05-primes-in-progressions/notes.md
source_hash: "e3499de4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Legendre teoremi karşılıklılık üzerine çalışmasında kullandı ve ispatlamaya çalıştı, ama akıl yürütmesi ispatı olmayan bir gözleme dayanır. Dirichlet ispatı 1837'de buldu [@dirichlet1837]. Bileşik modüller için $L(1, \chi) \ne 0$ ispatı, kuadratik formların sınıflarının sayısını kullanır. Ch.-J. de la Vallée Poussin 1896'da sınıfların paylarının eşit olduğunu ispatladı [@vallee1896]. Kısım 5.4'teki ikinci ispat, E. Landau'nun 1905 tarihli bir teoremini kullanır [@landau1905]. A. Selberg 1950'de aritmetik diziler için asal sayı teoreminin elementer bir ispatını verdi [@selberg1950].

Chebyshev, 4 modülündeki yarışta yanlılığı 1853'te fark etti. J. E. Littlewood 1914'te her iki sınıfın da sonsuz kez öne geçtiğini ispatladı [@littlewood1914; @granvillemartin2006]. M. Rubinstein ve P. Sarnak yanlılığı 1994'te, iki varsayım altında açıkladı [@rubinsteinsarnak1994]. Yu. V. Linnik 1944'te bir sınıfın en küçük asalını sınırladı [@linnik1944].

## Buradan nereye

Bölüm 6, gerçek bir sıfırı 1 noktasından uzak tutmak için @thm:anpr-lower-bound teoremini kullanır. Bölüm 7, $\psi(x; q, a)$'yı $L(s, \chi)$ fonksiyonlarının sıfırlarıyla yazar. Bölüm 8, $q$'nun $x$ ile birlikte büyümesine izin verir ve orada gerçek karakterler yine zor durumdur. A5 cildi Chebotarev teoremini ispatsız ifade eder.

## Başka kitaplar

[@davenport2000, Bölüm 1, 4, 6 ve 7], Dirichlet'nin bir asal modül için kendi ispatıyla başlar. [@montgomeryvaughan2007, Kısım 4.3], teoremi bizim yaptığımız gibi $\frac{\Lambda(n)}{n}$ üzerinden toplamlarla ispatlar. [@serre1973, Bölüm VI] kısadır ve bütün L-fonksiyonlarının çarpımını Landau lemmasıyla birlikte kullanır. [@granvillemartin2006] yarışların hikâyesini birçok tabloyla anlatır.

Mathlib'de [@mathlib2026] teorem `Nat.infinite_setOfPred_prime_and_eq_mod` adıyla, $\frac1p$'nin bir sınıf üzerinden toplamının ıraksaması da `ArithmeticFunction.vonMangoldt.not_summable_residueClass_prime_div` adıyla vardır. Doğru üzerinde sıfır olmama (@thm:anpr-line) `DirichletCharacter.LFunction_ne_zero_of_one_le_re`, asimptotik formül de `Nat.isEquivalent_card_prime_modEq` adını taşır. Orada $L(1, \chi)$ için bir alt sınır bulmadık.

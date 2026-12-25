---
title: "Notlar"
source: content/N12-spectral-theory/10-schrodinger-operators/notes.md
source_hash: "7c7c9cbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Balmer 1885'te hidrojenin görünen dört çizgisine tek bir formül uydurdu [@balmer1885] ve kırk yıl boyunca formülün mekanikten bir türetilişi yoktu. Heisenberg 1925'te yörüngelerin yerine genlik dizileri koydu [@heisenberg1925] ve bu matris mekaniğinde Pauli, hidrojenin düzeylerini Runge ve Lenz vektöründen buldu [@pauli1926]; bu, @exr:schr-pauli1926 içindeki hesaptır. Schrödinger 1926 başında denklemini bir varyasyon problemi olarak yazdı ve aynı makalede hidrojenin radyal denklemini çözdü [@schrodinger1926a]; bu, @exr:schr-schrodinger1926a alıştırmasının yoludur. Makalesinin dördüncü kısmı zamanı ekledi [@schrodinger1926]. Von Neumann 1931'de, komütasyon bağıntılarının Weyl biçiminin konumu ve momentumu üniter denklik farkıyla belirlediğini ispatladı [@vonneumann1931]. Mehler, Hermite polinomlarının çift doğrusal üreteç fonksiyonunu 1866'da bulmuştu [@mehler1866]. Lieb ve Thirring 1975'te eşitsizliklerini ispatladı ve onunla maddenin kararlılığının kısa bir ispatını verdi [@liebthirring1975].

## Buradan nereye

Bölüm 11, @prop:schr-mehler-trace önermesinin $e^{-t\bar H}$'si bir örnek olmak üzere iz ideallerini ve @eq:schr-oscillator-multiplicity eşitliğinin açık bir durumu olduğu Weyl yasasını işler. Bölüm 12 saçılmayı işler; saçılma, bu bölümün bir kenara bıraktığı, spektrumun $[0, \infty)$'daki kısmını inceler. N9, Bölüm 7'de, Legendre polinomları, toplama teoremi ve Laplace serisiyle birlikte $S^2$'nin küresel harmonikleri vardır. Planlanan C39 Kuantum Çok Cisim Sistemleri cildi, @sec:schr-stability kısmında ifade edilen Lieb ve Thirring eşitsizliğiyle, maddenin kararlılığını ele alır.

## Başka kitaplar

[@reedsimon1975, Kısım X.2] atomlar için Kato teoremini, [@reedsimon1978, Kısım XIII.13] pozitif özdeğerler üzerine Kato teoremini ispatlar. [@teschl2014, Bölüm 7, 8 ve 10], serbest Schrödinger operatörünü, cebirsel yöntemlerle salınıcıyı ve radyal indirgemeyle hidrojen atomunu işler. [@hall2013, Bölüm 9, 11, 14 ve 18], merdiven operatörleriyle salınıcıyı, Stone ve von Neumann teoremini ve Runge ve Lenz vektörüyle hidrojeni verir. [@liebseiringer2010, Bölüm 2 ve 4], belirsizlik ilkesinden Lieb-Thirring eşitsizliğine gider.

Mathlib'de olasılıkçıların uzlaşımıyla `Polynomial.hermite` Hermite polinomları, `Polynomial.hermite_succ` ve açık katsayılarla birlikte, vardır; @sec:schr-ladder kısmının $H_n$ polinomları $H_n(x) = 2^{n/2} He_n(\sqrt 2 \, x)$'tir. Hermite fonksiyonları, salınıcı ve küresel harmonikler yoktur, hidrojen atomu üzerine de hiçbir şey yoktur [@mathlib2026]. @exr:schr-lean-hermite, $He_3$'ü hesaplar.

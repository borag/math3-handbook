---
title: "Dedekind zeta fonksiyonları ve analitik sınıf sayısı formülü"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/index.md
source_hash: "5dae6c37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 - \frac13 + \frac15 - \frac17 + \cdots$ toplamı $\frac{\pi}{4}$'tür. Tek sayıların bir çemberle ne ilgisi vardır? Cevap, $\mathbb{Z}[i]$'nin ideallerinin bir sayımıdır (@fig:dzet-opening). Sayım bir diskin alanını görür ve hangi asalların parçalandığını görür. Aynı fikir her sayı cismi için işler mi ve $\frac{\pi}{4}$'ün yerini ne alır?

::: figure fig:dzet-opening {fig=t2-dzet-opening width=0.95}
Solda: serinin kısmi toplamları ve $\frac{\pi}{4}$ değeri (kesikli). Sağda: $\operatorname{N}(\alpha) \leq 10$ olan $36$ tane $\alpha \neq 0$ Gauss tam sayısı. Dört ilişkili eleman aynı ideali ürettiğinden $9$ ideal üretirler.
:::

Cevap bu cildin dönüm noktasıdır. $\mathcal{O}_K$'de normu en çok $X$ olan ideallerin sayısı, bir sabit çarpı $X$ gibi büyür. Sabit; diskriminantı, regülatörü, birim köklerin sayısını ve sınıf sayısını içerir. Bu sabit, $K$'nin asal ideallerden kurulan zeta fonksiyonunun rezidüsüdür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Dirichlet serisinin kutbunu, katsayılarının büyümesinden bulmak;
- büyük bir cisimdeki kafes noktalarını ve normu en çok $X$ olan idealleri, hata için bir sınırla birlikte saymak;
- analitik sınıf sayısı formülünü ispatlamak ve onunla rezidüler hesaplamak;
- $\mathbb{Q}(\zeta_m)$'nin zeta fonksiyonunu L-fonksiyonlarının bir çarpımı olarak yazmak ve aritmetik dizilerdeki asallar üzerine Dirichlet teoremini çıkarmak;
- bir sanal kuadratik cismin sınıf sayısını sonlu bir toplamdan hesaplamak;
- $\mathbb{Q}$'nun bir Galois genişlemesinde tam parçalanan asalların yoğunluğunu bulmak.

## Ön koşullar

[[norm-of-ideal|İdealin normu]] (Bölüm 3), asalların parçalanışı (Bölüm 4) ve bir idealin kafesi ile eş hacmi (Bölüm 5) gerekir. Sonlu [[ideal-class-group|sınıf grubu]] (Bölüm 6), [[fundamental-units|temel birimler]] ve [[regulator-number-field|regülatör]] (Bölüm 7) de gerekir. Kısım 7, $\chi_d$ karakterini (Bölüm 8), Kısım 6 ise $\mathbb{Q}(\zeta_m)$'deki parçalanışı (Bölüm 9) kullanır. T1'den karesel karşılıklılık ve Gauss toplamının karesi, N1'den kuvvet serileri üzerine Abel teoremi gerekir. N5'ten [[holomorphic-function|holomorf fonksiyonlar]] ve $\zeta(s)$ zeta fonksiyonu, N2'den integrallerde değişken değiştirme, A3'ten ise sonlu değişmeli grupların yapısı gerekir. Kısım 8, A5'ten Chebotarev teoremini aktarır.

Bu bölümde $s$ karmaşık bir değişkendir, $\log$ ise pozitif bir sayının gerçek logaritmasıdır. Derecesi $n$ ve imzası $(r_1, r_2)$ olan bir $K$ sayı cismi için diskriminantı, sınıf sayısını, regülatörü ve birim köklerin sayısını $d_K$, $h_K$, $R_K$ ve $w_K$ ile yazarız. $p$ üzerinden toplamlar ve çarpımlar asal sayıları dolaşır. Kestirimlerde $O(1)$, $s$'nin sınırlı bir fonksiyonudur.

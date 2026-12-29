---
title: "Notlar"
source: content/N15-several-complex-variables/07-weierstrass-preparation/notes.md
source_hash: "c0bf1717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weierstrass hazırlık teoremine “Vorbereitungssatz” dedi. Teorem, toplu eserlerinin ikinci cildindeki, çok değişkenli fonksiyonlar üzerine bir makalenin başındadır [@weierstrass1895]. Oradaki bir dipnot, teoremi 1860'tan beri üniversite derslerinde defalarca sunduğunu söyler. İspatı, bizimki gibi, logaritmik türevi ve sıfırların kuvvet toplamlarını kullanır.

Puiseux, bir $f(u, z) = 0$ cebirsel denkleminin köklerini, bazılarının eşit olduğu bir noktanın yakınında inceledi. Köklerin, $z$'nin bir turunun her kökü bir sonrakine götürdüğü sistemler oluşturduğunu ve kesirli kuvvetlere göre yakınsak seriler olduklarını gösterdi [@puiseux1850]. @thm:wprp-puiseux için verdiğimiz ispat bu yolu izler.

Rückert filizler halkasının cebirini kullandı. 1933'te, bir idealin ortak sıfırları üzerinde sıfır olan bir filizin bir kuvvetinin idealde olduğunu ispatladı [@ruckert1933]. Noguchi, bu makalenin öneminin başta görülmediğini ve fikirlerinin sonradan tekil noktaları olan uzaylar ve koherent demetler için temel olduğunu yazar [@noguchi2018]. Rückert'in teoremini Bölüm 8'de ispatlıyoruz.

## Buradan nereye

Bölüm 8, $\mathcal{O}_n$'nin bir idealinin ortak sıfırlarını inceler. @thm:wprp-noether teoreminden başlar ve bir noktadan yakın noktalara geçmek için @prop:wprp-coprime önermesini kullanır. Bölüm 9, @thm:wprp-division ve @lem:wprp-hensel ile, holomorf fonksiyonlar arasındaki bağıntıların, yalnızca bir noktada değil, o noktanın yakınında da sonlu sayıda üreteci olduğunu ispatlar. @thm:wprp-bounds teoremindeki üst sınırlar, bir demetin daha büyük bir küme üzerindeki kesitlerinin limitler olduğu Bölüm 10'da ve son bölümde geri gelir.

## Başka kitaplar

Hörmander yerel teoriyi kitabının altıncı bölümünde [@hormander1990], Gunning ve Rossi ise ikinci bölümlerinde ele alır [@gunningrossi2009]. Grauert ve Remmert'in koherent demetler üzerine kitabında yerel Weierstrass teorisi üzerine bir bölüm vardır [@grauertremmert1984].

## Lean

Mathlib'de bu bölümün iki teoreminin, tam yerel bir halka üzerinde bir değişken için, formal biçimleri vardır [@mathlib2026]. Formal serilerin bir bölmesi `PowerSeries.IsWeierstrassDivisionAt`, varlığı `PowerSeries.exists_isWeierstrassDivision`'dır. Bir hazırlama `PowerSeries.IsWeierstrassFactorization`'dır. Diskriminant `Polynomial.discr`, çok değişkenli formal seriler `MvPowerSeries`'tir. Katsayı halkası $\mathbb{C}[[z_1, \dots, z_{n - 1}]]$ alındığında bunlar $\hat{\mathcal{O}}_n$ üzerine ifadelerdir. Üst sınırlı yakınsak biçimler, kapalı modüller ve yakınsak Puiseux serileri orada yoktur.

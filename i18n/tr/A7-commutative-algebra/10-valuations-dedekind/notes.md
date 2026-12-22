---
title: "Notlar"
source: content/A7-commutative-algebra/10-valuations-dedekind/notes.md
source_hash: "812b20f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1847'de Kummer, mertebesi asal olan birim köklerden kurulan tam sayıları çarpanlara ayırdı ve gerçek asal çarpanların eksik olduğu yerde ideal asal çarpanları işin içine kattı [@kummer1847]. Dedekind, 1871'de Dirichlet'nin derslerine yazdığı Ek X'da Kummer'in ideal çarpanlarının yerine sayı kümelerini, yani idealleri koydu [@dedekind1871]. 1894 baskısının Ek XI'inde teoriye geri döndü [@dedekind1894]. Aralarında zincir koşulu ve tam kapalılık bulunan aksiyomlar ve ideallerin çarpanlara tek türlü ayrılışının bunlardan ispatı, 1927 tarihli bir makalesiyle Noether'e atfedilir [@noether1927].

Bir tam sayılar halkası üzerindeki sonlu üreteçli modüllerin yapısı, 1911 tarihli bir makalesiyle Steinitz'e atfedilir [@steinitz1911]. @thm:dede-steinitz bunu her Dedekind bölgesi üzerindeki burulmasız modüller için ifade eder.

Krull'un genel değerlemeler hakkındaki 1932 tarihli makalesi, herhangi bir sıralı değişmeli gruptaki değerlere izin verdi [@krull1932]. Ondan önce değerler gerçek sayılardı. Aynı yıl Prüfer cisimlerde bölünebilirliği inceledi [@prufer1932]. Sıfırdan farklı sonlu üreteçli idealleri tersinir olan tamlık bölgeleri onun adını taşır. Zariski ve Samuel'in ikinci cildi değerlemelere uzun bir bölüm ayırır [@zariskisamuel1960].

## Buradan nereye

Bölüm 8 bir halkayı bir idealde tamladı. Bölüm 11, DVR'leri, maksimal idealinin üreteç sayısı boyutun izin verdiği kadar az olan düzenli yerel halkalara genelleştirir. T2 Cebirsel Sayı Teorisi @prop:dede-closure ve @thm:dede-factorization sonuçlarından başlar, bir sayı cisminin sınıf grubunun sonlu olduğunu ispatlar ve bir asal sayının üstündeki asalları inceler. G7 Cebirsel Varyeteler'de DVR'ler bir eğrinin pürüzsüz noktalarındaki yerel halkalardır ve sınıf grubu, bölen sınıflarının grubu olur. G25 ve A13, değerlemelere ve Dedekind bölgeleri üzerindeki modüllere geri döner.

Mathlib'de [@mathlib2026] bir değerleme halkası `ValuationRing`, bir cismin alt halkası olarak ise `ValuationSubring`'dir; bir değerleme, değerleri çarpımsal gösterimle yazılan `Valuation`'dır. @thm:dede-existence `LocalSubring.exists_le_valuationSubring`, @cor:dede-intersection ise `iInf_valuationSubring_superset`'tir. Bir DVR `IsDiscreteValuationRing`, @thm:dede-dvr ise `IsDiscreteValuationRing.TFAE`'dir. Bir Dedekind bölgesi, boyut koşulu `Ring.DimensionLEOne` ile `IsDedekindDomain`'dir; dolayısıyla cisimler orada da içeridedir. @prop:dede-local `isDedekindDomain_iff_isDiscreteValuationRing_atPrime`, @prop:dede-closure ise `integralClosure.isDedekindDomain`'dir. Bir kesirli ideal `FractionalIdeal`, @thm:dede-invertible ise `isDedekindDomain_iff_mul_inv_cancel`'dır. Çarpanlara ayırma için `Ideal.uniqueFactorizationMonoid` ve `Ideal.prod_normalizedFactors_eq_self` vardır. Sıfırdan farklı bir asal bir `IsDedekindDomain.HeightOneSpectrum`'dur, @prop:dede-crt önermesinin 1. maddesi `IsDedekindDomain.exists_forall_sub_mem_ideal`'dır ve @prop:dede-two-generators `IsDedekindDomain.exists_eq_span_pair`'dir. Sınıf grubu `ClassGroup`'tur ve `card_classGroup_eq_one_iff`, @prop:dede-class-trivial önermesinin bir parçasıdır. @prop:dede-sum, @thm:dede-steinitz ve @prop:dede-class-z-sqrt-5 ispatları kütüphane için yenidir.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 9] ayrık değerleme halkalarını ve Dedekind bölgelerini birkaç sayfada ele alır; değerleme halkaları o kitapta Bölüm 5'tedir. [@matsumura1986] ve [@eisenbud1995] ikisini de genel teorinin içine yerleştirir. [@swansonhuneke2006] değerlemeleri ve tam kapanışı ayrıntılı olarak kapsar. [@zariskisamuel1958] Dedekind bölgelerinin klasik ideal teorisini verir.

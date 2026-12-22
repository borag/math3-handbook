---
title: "Notlar"
source: content/T2-algebraic-number-theory/01-number-fields/notes.md
source_hash: "b5a430a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss 1831'de dördüncü dereceden kalanlar üzerine ikinci incelemesini duyurdu; bu inceleme, rasyonel tam sayıların yerine $a + bi$ sayılarıyla çalışır. Gauss onları düzlemin noktaları olarak çizdi [@gauss1831]. Kummer, mertebesi asal olan bir birim kökten kurulan tam sayıları inceledi. Asal çarpanların eksik olduğu yerlerde ideal çarpanlar ekledi ve onlara ayrılışın biricik olduğunu ispatladı [@kummer1847].

Bu bölümün kullandığı tanımı Dedekind verdi. 1871'de, Dirichlet'nin derslerine yazdığı bir ekte, bir cebirsel sayılar cisminin tam sayılarını, katsayıları tam sayı olan monik polinomların kökleri olarak tanımladı [@dedekind1871]. 1877 tarihli incelemesi teoriyi uzun uzun açıklar [@dedekind1877]; Stillwell onu İngilizceye çevirdi [@dedekind1996]. İnceleme, tek türlü çarpanlamanın neden geçersiz olduğunu $a + b\sqrt{-5}$ sayılarıyla gösterir. Hilbert'in 1897 tarihli raporu Kummer'in, Dedekind'in ve Kronecker'in teorisini düzenledi [@hilbert1897].

Kronecker'in 1857 tarihli makalesinde, katsayıları tam sayı olan monik denklemler hakkında iki teorem vardır [@kronecker1857]. Birincisine göre, köklerin hepsinin mutlak değeri $1$ ise kökler birim köklerdir ve @thm:nfld-kronecker ona dayanır. İkincisi @exr:nfld-two-cos alıştırmasına yakındır. Schinzel ve Zassenhaus 1965'te iki teoremi de keskinleştirdi [@schinzelzassenhaus1965]. Bir birim kök olmayan, derecesi $n$ olan, sıfırdan farklı bir tam sayının evinin, bir $c > 0$ sabitiyle, en az $1 + c/n$ olduğu sanısını ortaya attılar. Dimitrov bunu 2019'da ispatladı [@dimitrov2019].

## Buradan nereye

T1, $\mathbb{Z}[i]$ ve $\mathbb{Z}[\sqrt{-2}]$ içinde çalıştı ve $\mathbb{Z}[\sqrt{-5}]$ içinde $6$'nın iki ayrılışıyla karşılaştı (T1, @exr:sqs-sqrt-minus-5). @ex:nfld-quadratic gereğince üçü de tam sayılar halkasıdır, dolayısıyla sonuncusundaki bozulma daha fazla sayıyla onarılmaz. Bölüm 2, $\mathcal{O}_K$'yi diskriminantla hesaplar. Bölüm 3, tek türlü çarpanlamayı ideallerle yeniden kurar. Bölüm 5, @fig:nfld-real-dense içindeki resmi sayılar geometrisine dönüştürür; Bölüm 7 ise, sonlu parçası $\mu_K$ olmak üzere, $\mathcal{O}_K$'nin bütün birimlerini bulur.

Mathlib'de [@mathlib2026] bir sayı cismi `NumberField` sınıfıdır ve $\mathcal{O}_K$ `NumberField.RingOfIntegers`'tır. @prop:nfld-minimal-polynomial, `minpoly.isIntegrallyClosed_eq_field_fractions'` teoreminden çıkar. Gömmelerin sayısı `NumberField.Embeddings.card`'dır. Kütüphane, gerçek gömmeleri ve karmaşık çiftleri, `NumberField.InfinitePlace.nrRealPlaces` ve `NumberField.InfinitePlace.nrComplexPlaces` ile, sonsuz yerler olarak sayar. @thm:nfld-integral-basis `NumberField.RingOfIntegers.basis`'tir, rankı `NumberField.RingOfIntegers.rank`'tedir ve `NumberField.integralBasis`, $\mathbb{Q}$ üzerindeki aynı tabandır. @thm:nfld-bounded, bir tek cismin tam sayıları için ifade edilmiş olan `NumberField.Embeddings.finite_of_norm_le`'dir. @thm:nfld-kronecker `NumberField.Embeddings.pow_eq_one_of_norm_le_one`'dır. Ev `NumberField.house`'tur, $\mu_K$ ve $w_K$ ise `NumberField.Units.torsion` ve `NumberField.Units.torsionOrder`'dır.

## Başka kitaplar

[@marcus2018, Bölüm 2] sayı cisimlerini ve sayı halkalarını birçok alıştırmayla kapsar. [@stewarttall2015] cebirsel sayılardan başlar ve kuadratik ve siklotomik cisimleri erken ele alır. [@neukirch1999, Bölüm I] daha kısa ve daha geneldir ve birkaç sayfada ideallere ulaşır.

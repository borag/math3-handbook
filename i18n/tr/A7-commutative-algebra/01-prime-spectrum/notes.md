---
title: "Notlar"
source: content/A7-commutative-algebra/01-prime-spectrum/notes.md
source_hash: "bfea44ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Noether'in halkalarda ideal teorisi üzerine 1921 tarihli makalesi, değişmeli bir halkanın ideallerini ve onların zincir koşulunu incelemenin ana nesneleri yaptı [@noether1921]. Krull asal idealleri temel kavram olarak aldı. 1928'de asal ideallerin zincirlerini inceledi ve boyut teorisinin başlangıcı olan esas ideal teoremini ispatladı [@krull1928b]. 1929'da halkanın bir iyi sıralamasıyla, her has idealin bir maksimal idealin içinde olduğunu ispatladı [@krull1929]. @thm:prsp-nilradical ispatı aynı fikri Zorn lemması biçiminde kullanır. Bütün asalların kümesinin bir uzay olarak alınması daha sonra, cebirsel geometriden geldi. Mumford'un Red Book adlı kitabı $\operatorname{Spec}\mathbb{Z}[x]$'i $\operatorname{Spec}\mathbb{Z}$ doğrusunun üstünde bir düzlem olarak çizdi; bu, @fig:prsp-opening içindeki resimdir [@mumford1999]. 1969'da Hochster hangi topolojik uzayların halkaların spektrumu olduğunu buldu [@hochster1969].

## Buradan nereye

Bölüm 2 spektrumun her noktasına bir yerel halka bağlar ve bir kesirler halkasının asallarını bulur. Bölüm 6, cebirsel kapalı $k$ için $\operatorname{Spec} k[x_1, \dots, x_n]$'nin kapalı noktalarını belirleyen Nullstellensatz'ı ispatlar ve $\dim k[x_1, \dots, x_n] = n$'yi hesaplar. Bölüm 7 esas ideal teoremini ispatlar ve bir Noether halkasının asallarının yüksekliğinin sonlu olduğunu gösterir.

Mathlib'de [@mathlib2026] spektrum, `PrimeSpectrum.zariskiTopology` topolojisiyle birlikte `PrimeSpectrum`'dur. $V(I)$ ve $D(f)$ kümeleri `PrimeSpectrum.zeroLocus` ve `PrimeSpectrum.basicOpen`'dır. @prop:prsp-functorial önermesindeki dönüşüm `PrimeSpectrum.comap`, @thm:prsp-nilradical ise `nilradical_eq_sInf`'tir. @thm:prsp-correspondence, `PrimeSpectrum.zeroLocus_vanishingIdeal_eq_closure` ile birlikte `PrimeSpectrum.vanishingIdeal_zeroLocus_eq_radical`'dır. @thm:prsp-irreducible, `PrimeSpectrum.isIrreducible_iff_vanishingIdeal_isPrime`'dır. Minimal asallar `Ideal.minimalPrimes`, Krull boyutu `ringKrullDim`, yükseklik `Ideal.height`'tır; bir `p : PrimeSpectrum R` asalı için yükseklik, `PrimeSpectrum.height_eq_orderHeight` gereğince `Order.height p`'dir. @prop:prsp-dim-zx bu biçimiyle henüz Mathlib'de yoktur.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 1] nilradikal ve radikal üzerine olguları ispatlar ve onun Bölüm 1'inin alıştırmaları Zariski topolojisini geliştirir. [@eisenbud1995, Bölüm 1] konunun köklerini sayı teorisine ve geometriye kadar izler ve idealleri varyetelere bağlar. [@matsumura1986, Bölüm 2] spektrumu ele alır ve boyut teorisinin ilk adımlarını atar.

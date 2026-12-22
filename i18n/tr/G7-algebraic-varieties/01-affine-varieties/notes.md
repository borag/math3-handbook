---
title: "Notlar"
source: content/G7-algebraic-varieties/01-affine-varieties/notes.md
source_hash: "36ed4ab1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert sıfırlar teoremini 1893'te, değişmezler teorisi için bir araç olarak ispatladı [@hilbert1893]. Rabinowitsch, teoremin güçlü biçimini zayıf biçiminden, bir sayfalık bir makalede, fazladan bir değişkenle türetti [@rabinowitsch1930]. Aynı değişken, @prop:avar-principal önermesinde $D(f)$'yi bir afin varyete yapar. Lasker 1905'te polinom ideallerini birincil ideallere ayırdı [@lasker1905] ve Noether 1921'de böyle ayrışımları zincir koşulundan çıkardı [@noether1921].

1944'te Zariski, cebirsel fonksiyonlardan oluşan bir cismin değerlemelerinin kümesi üzerine bir topoloji koydu ve bu uzayın kuazi kompakt olduğunu ispatladı [@zariski1944]. Varyeteler üzerinde sıfır kümeleriyle verilen topoloji onun adını taşır.

Motzkin ve Taussky 1955'te, değişmeli matris çiftlerinin varyetesinin indirgenemez olduğunu ispatladı [@motzkintaussky1955]. Bu, @exr:avar-commuting alıştırmasıdır. Ax, @exr:avar-ax alıştırmasının teoremini sonlu cisimlere bir indirgemeyle ispatladı [@ax1969].

## Buradan nereye

Bölüm 2 sonsuzdaki noktaları ekler ve aynı sözlüğü projektif varyeteler için ispatlar. Bölüm 3, esas olmayan açık kümeler üzerindeki fonksiyonları ve kesirlerle verilen dönüşümleri tanımlar. Bölüm 4 ve 5 boyutu ve teğet uzayları ele alır. Bölüm 12'nin son kısmı spektrumun kapalı noktalarına geri döner ve nilpotent fonksiyonların ne eklediğini söyler.

Mathlib'de [@mathlib2026] `MvPolynomial.zeroLocus` ve `MvPolynomial.vanishingIdeal`, polinomlar için $V$ ve $I$ dönüşümleridir. Güçlü Nullstellensatz `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`, $X = \mathbb{A}^n$ için @thm:avar-dictionary teoreminin 3. maddesi ise `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton` adını taşır. Bir topolojik uzayın kapalı noktaları `closedPoints`'tir.

## Başka kitaplar

[@shafarevich2013, Bölüm I], kapalı kümeleri ve polinom dönüşümlerini Kısım 2'de, indirgenemez kümeleri Kısım 3'te ele alır. [@reid1988, Bölüm II], aynı sözlükle kısa bir ilk derstir. [@harris1992, Ders 1 ve 2], çoğu projektif olan geniş bir örnek dağarcığı verir. [@mumford1999], varyetelerden, indirgenemez kapalı kümelerle, başlar ve şemalara geçer.

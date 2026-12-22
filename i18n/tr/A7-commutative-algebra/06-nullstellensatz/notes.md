---
title: "Notlar"
source: content/A7-commutative-algebra/06-nullstellensatz/notes.md
source_hash: "dda0122e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert sıfır yeri teoremini 1893'te, değişmezler üzerine bir makalede ispatladı [@hilbert1893]. Teoremi homojen polinomlar için ifade etti ve değişkenleri, @exr:nlst-hilbert alıştırmasındaki gibi, birbiri ardına resültantlarla yok etti. Aynı makale, Noether normalleştirmesinin homojen bir biçimini içerir. [@stevens2023] bu ispatı ve öteki ilk ispatları ayrıntılı olarak izler.

Rabinowitsch, on üç satırlık bir makalede güçlü biçimi zayıf biçimden türetti [@rabinowitsch1930]. Noether, normalleştirmeyi karakteristik $p$'de sonlu grupların değişmezleri için kullandı [@noether1926]. Zariski 1947'de, kendi lemmasına dayanan ispatı verdi [@zariski1947b]. Krull [@krull1951] ve Goldman [@goldman1951], 1951'de birbirinden bağımsız olarak, her asalın maksimal ideallerin bir kesişimi olduğu halkaları incelediler ve @prop:nlst-jacobson önermesini ispatladılar. Krull onlara Jacobson'ın adını verdi, Goldman ise Hilbert halkaları dedi. [@goelpatilverma2018] bu teoremleri, @exr:nlst-uncountable alıştırmasının ispatıyla birlikte, toplu olarak sunar.

Hermann'ın 1926 tarihli makalesi, bir sertifikadaki dereceler için ilk sınırı verdi [@hermann1926]. [@reid1970] biyografisi Hilbert'in ve zamanının hikâyesini anlatır.

## Buradan nereye

Bölüm 7, bir asalın yüksekliğini, onu tanımlayan denklemlerin sayısıyla inceler. Bölüm 9 bir yerel halkanın boyutunu iki yolla daha ölçer, Bölüm 13 ise @alg:nlst-certificate içindeki aramanın yerine Gröbner tabanlarını koyar.

Mathlib'de [@mathlib2026] bir afin cebir `Algebra.FiniteType`'tır ve @thm:nlst-zariski, taban olarak herhangi bir Jacobson halkası için, `finite_of_finite_type_of_isJacobsonRing`'dir. @thm:nlst-weak teoreminin 1. maddesi `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton`, @thm:nlst-strong ise `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`'dır. @prop:nlst-finite-field-normalization, `exists_finite_inj_algHom_of_fg`'dir. Aşkınlık derecesi `Algebra.trdeg`, bir Jacobson halkası `IsJacobsonRing`'dir. @thm:nlst-noether-normalization teoremindeki doğrusal değişken değiştirmeler ve buradaki biçimleriyle @thm:nlst-dimension, @prop:nlst-catenary ve @prop:nlst-z-residue kütüphane için yenidir.

## Başka kitaplar

[@atiyahmacdonald1969] Zariski lemmasını metinde ispatlar, normalleştirmeyi ve güçlü biçimi alıştırmalara bırakır. [@eisenbud1995] kitabının “Integral Dependence and the Nullstellensatz” bölümü baştan itibaren Jacobson halkalarıyla çalışır. [@matsumura1986] teoremi afin cebirlerin boyutuyla birlikte ele alır.

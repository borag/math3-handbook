---
title: "Notlar"
source: content/T5-local-fields/06-unramified-ramified/notes.md
source_hash: "13b3c6b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schönemann 1846'da, $\deg F < n$ olmak üzere $(x - a)^n + pF(x)$ biçimindeki bir polinomun, $p$, $F(a)$'yı bölmüyorsa indirgenemez olduğunu ispatladı [@schonemann1846]. Eisenstein, katsayılarla olan ölçütü dört yıl sonra, lemniskatın bölünmesi üzerine bir makalede yayımladı [@eisenstein1850]. İki makalede de bu bir testtir. Hensel'in 1908 tarihli kitabı $p$-adik cisimlerin kendilerini, yerel üreteçleri ve onların denklemleriyle birlikte, içerir [@hensel1908].

Krasner 1966'da, @sec:lext-krasner kısmındaki lemmayla ve Eisenstein polinomları kümelerinin ölçüsüyle, verilmiş bir dereceden genişlemeleri saydı [@krasner1966]. Serre 1978'de ağırlıklı toplamın her zaman $n$ olduğunu buldu. Biri polinom kümelerinin hacimleriyle, biri bölme cebirleriyle olmak üzere iki ispat verdi [@serre1978].

Jones ve Roberts 2006'da $\mathbb{Q}_p$'nin küçük dereceli genişlemelerinin, her cismin $e$'si, $f$'si, diskriminantı ve Galois grubuyla birlikte, bir veri tabanını yayımladı [@jonesroberts2006]. @ex:lunr-cubic-three örneğindeki liste böyle bir tablonun küçük bir parçasıdır.

## Buradan nereye

Bölüm 7, $p$ dereceyi böldüğünde, tam dallanan bir genişlemenin Galois grubunu inceler. Orada $\varphi\tau\varphi^{-1} = \tau^q$ bağıntısı yalnızca birinci katmandır. Bölüm 8, $d(L)$'nin $L/K$'nin diskriminantının üssü olduğunu ve genel olarak bir $a$ için $\mathcal{O}_L = \mathcal{O}_K[a]$ olduğunu gösterir. Bölüm 9, $K = \mathbb{Q}_p$ için $\mathcal{O}_{K_n}$ halkasını kalan sınıfı cisminden kurar.

T6'da $K_n$'nin norm grubu, yerel karşılıklılık yasasının ilk durumudur. @prop:lunr-norm-units, ispatı başlatan adımdır.

## Başka kitaplar

[@serre1979, Bölüm III ve IV], dallanmamış ve uysal genişlemeleri diferent ve dallanma gruplarıyla ele alır. [@neukirch1999, Bölüm II, Kısım 7], Hensel cisimlerinin dallanmamış ve uysal genişlemelerini, değerlemenin ayrık olduğu varsayımı olmadan içerir. [@cassels1986, Bölüm 7 ve 8], tam cisimlerin ve $\mathbb{Q}_p$'nin genişlemelerini, birçok alıştırmayla ele alır.

Mathlib'de bir asal ideal için Eisenstein ölçütü ve $\Phi_{p^n}(x + 1)$'in bir Eisenstein polinomu olduğu teoremi vardır [@mathlib2026]. Dallanmamış genişlemelerin sınıflandırılması, bu el kitabının Lean metni için henüz yapılmamış bir iştir.

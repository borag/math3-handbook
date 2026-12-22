---
title: "Notlar"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/notes.md
source_hash: "95d9d943"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lagrange, birinci mertebeden doğrusal ve doğrusal olmayan denklemleri 1770'lerde adi denklemlere indirgedi [@lagrange1779]. Charpit, 1784 tarihli, basılmamış bir makalede iki değişken için genel bir yöntem buldu. Monge, formüllerin arkasındaki koni, şerit ve karakteristik geometrisini gördü. Demidov bu tarihi anlatır [@demidov1982]. Clairaut denklemi, 1734 yılına ait bir incelemeden gelir [@clairaut1734].

Hamilton optikle başladı. 1828 tarihli incelemesi bir ışın sistemini, düzey yüzeyleri ışınlara normal olan bir fonksiyonla betimler [@hamilton1828]. Bu, eikonal denklemidir (@exr:phj-hamilton1828).

Minimum formülünün kökeni şokların incelenmesindedir. Hopf 1950'de $u_t + uu_x = \mu u_{xx}$'i çözdü ve $\mu$'yü $0$'a götürdü [@hopf1950]. Lax, dışbükey akılı bir skaler korunum yasası için formülü 1957'de verdi [@lax1957]; Hopf da 1965'te çok değişkenli Hamilton-Jacobi denklemini ele aldı [@hopf1965]. Crandall ve Lions 1983'te, dışbükeylik olmadan işleyen çözüm kavramını buldu [@crandalllions1983].

## Buradan nereye

$n = 1$ için, $u_t + H(u_x) = 0$'ın bir çözümünün $w = u_x$ eğimi $w_t + H(w)_x = 0$ korunum yasasını sağlar. $u$'nun bir köşesi $w$'nin bir sıçraması, yani bir şoktur. Bölüm 10 bu gözlemden başlar: Hopf-Lax formülü korunum yasasının çözümünü verir ve yarı içbükeylik onu seçen koşul olur. N11 ikinci mertebeden denklemlerin zayıf çözümlerini tanımlar. Viskozite çözümleri teorisi N17'dedir.

## Başka kitaplar

[@evans2010, Kısım 3.1-3.3] zarfları, karakteristikleri ve Hopf-Lax formülünü ele alır; bizim teklik ispatımız oradaki ispatın planını izler. [@john1982, Bölüm 1] iki değişkende şeritlerin ve konilerin geometrisini içerir. [@couranthilbert1962, Bölüm II], tam integraller ve odak eğrileriyle birlikte, klasik teorinin uzun bir anlatımıdır.

Mathlib'de birinci mertebeden doğrusal olmayan denklemler için bir teori yoktur [@mathlib2026]. Elle ispatlanması en zor olan iki aracı içerir. Rademacher teoremi, her sonlu boyutta, `LipschitzWith.ae_differentiableAt`'tir. @thm:phj-local ispatındaki yerel ters `HasStrictFDerivAt.toOpenPartialHomeomorph`'tur.

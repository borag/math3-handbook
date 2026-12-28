---
title: Notlar
source: content/F14-monoidal-categories/09-representation-categories/notes.md
source_hash: "bfe5cf86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Larson ve Sweedler, Hopf modülleri için yapı teoremini 1969'da ispatladı ve onu sonlu boyutlu Hopf cebirlerinin integralleri için kullandı [@larsonsweedler1969]. Radford 1976'da böyle bir cebirin antipodunun mertebesinin sonlu olduğunu ispatladı [@radford1976]. @sec:rphf-integrals kısmındaki, $S^2$ üzerine teorem, Larson ve Radford'un 1988 tarihli iki makalesindendir. Birincisi $H$ ve $H^*$'ın yarı basit olduğunu varsayar [@larsonradford1988]. İkincisi, karakteristik 0'da iki koşuldan birinin yeterli olduğunu gösterir [@larsonradford1988b].

Tambara ve Yamagami 1998'de, basit nesneleri sonlu bir grubun elemanları ve bir $X$ nesnesi daha olan yarı basit doğrusal monoidal kategorileri sınıflandırdı [@tambarayamagami1998]. Burada $X \otimes X$, grubun elemanlarının toplamıdır ve grup bir Abel grubu olmak zorundadır. $(\mathbb{Z}/2)^2$ grubu ve karmaşık sayılar için bunlardan dört tane vardır. Üçü, boyutu 8 olan Hopf cebirlerinden gelir: $\mathbb{C}[D_4]$, $\mathbb{C}[Q_8]$ ve Kac ile Paljutkin'in bir cebiri. Etingof ve Gelaki izokategorik grupları 2001'de inceledi [@etingofgelaki2001].

## Buradan nereye

Bölüm 10, sonlu bir grubu temsillerinden, onların tensör çarpımı, takas ve unutkan funktörle birlikte, geri bulur. Bölüm 11 bunu değişmeli Hopf cebirleri için yapar ve orada @thm:rphf-finiteness ilk adımlardan biridir. Bölüm 12, @prop:rphf-super içindeki örgüyü kullanır.

## Mathlib

Mathlib'de [@mathlib2026] temsillerin `Rep` ve `FDRep` kategorileri, `RepresentationTheory/Character.lean` içinde karakterler, `RepresentationTheory/Maschke.lean` içinde Maschke teoremi ve `Coalgebra`, `Bialgebra` ve `HopfAlgebra` sınıfları vardır. Orada komodüller, Hopf modülleri, Hopf cebirlerinin integralleri ya da R-matrisleri bulamadık. @exr:rphf-lean, bir tensör çarpımı üzerindeki etkiyi kurar.

## Başka kitaplar

[@etingof2015], Hopf cebirlerinin temsil kategorilerini Bölüm 5'te, yarı üçgensel Hopf cebirlerini Kısım 8.3'te ele alır. [@montgomery1993], Hopf cebirlerinin cebirine on bölümde genel bir bakıştır ve daha uzun ispatlar için kaynaklar verir. [@kassel1995], Yang-Baxter denklemini ve evrensel R-matrislerini Kesim II'de, düğümleri ve tensör kategorilerini Kesim III'te ele alır.

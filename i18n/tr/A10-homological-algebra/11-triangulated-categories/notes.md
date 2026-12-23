---
title: "Notlar"
source: content/A10-homological-algebra/11-triangulated-categories/notes.md
source_hash: "77a45143"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Puppe, 1962'de kararlı homotopi kategorisi için tam üçgenlerin aksiyomlarını verdi [@may1999, Kısım 20]. Verdier'nin Grothendieck'in yönetimindeki tezinde sekizyüzlü aksiyomu ve $\mathcal{T}/\mathcal{N}$ bölüm kategorisi vardır. Tez 1967 tarihlidir ve tam olarak 1996'da basıldı [@verdier1996]. Neeman [@neeman2001] büyük üçgenlenmiş kategorileri inceler.

## Buradan nereye

Bölüm 12, @thm:tria-verdier-quotient teoremini asiklik komplekslere uygular ve türetilmiş kategoriyi elde eder. Sınırsız kompleksleri teleskoplarla çözer. Bölüm 13 funktörleri bölüm kategorisine genişletir ve @thm:tria-adjoint onun eşlenik çiftlerini üçgenlenmiş yapar.

Mathlib'de [@mathlib2026] TR1-TR3 aksiyomları `CategoryTheory.Pretriangulated`'dır ve sekizyüzlü aksiyomu `CategoryTheory.IsTriangulated` içinde eklenir. İki kesirler hesabı, `CategoryTheory.MorphismProperty` ad uzayındaki `HasLeftCalculusOfFractions` ve `HasRightCalculusOfFractions`'dır. İkincisi bizim @def:tria-calculus tanımımızdır.

## Başka kitaplar {#sec:tria-other-books}

Weibel'de [@weibel1994, Bölüm 10], koninin öteki işaretiyle, türetilmiş kategoriye giden aynı yol vardır. Kashiwara ve Schapira [@kashiwaraschapira2006, Bölüm 7 ve 10] yerelleştirmeyi önce ve daha genel olarak ele alır. Neeman'ın kitabında sekizyüzlü aksiyomunun başka bir biçimi vardır: TR3'teki doldurma, konisi yine seçkin olacak biçimde seçilebilir.

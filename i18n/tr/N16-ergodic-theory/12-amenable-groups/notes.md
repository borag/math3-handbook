---
title: Notlar ve tarihçe
source: content/N16-ergodic-theory/12-amenable-groups/notes.md
source_hash: "8cb1af62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Banach ve Tarski paradokslarını 1924'te yayımladı [@banachtarski1924]. Von Neumann'ın 1929 tarihli makalesi, değişmez ortalaması olan grupları inceler ve paradoksun arkasındaki serbest grubu bulur [@vonneumann1929c]. Følner'in sonlu kümelerle verdiği koşul 1955'tendir [@folner1955]. Day'in değişmez ortalamalar üzerine makalesinin başlığında “amenable” (amenabl) kelimesi vardır [@day1957].

Wiener 1939'da, birkaç boyuttaki yuvarlar için bir maksimal eşitsizlik ispatladı ve onu birbiriyle değişmeli birkaç akış için kullandı [@wiener1939]. Calderón'un 1968 tarihli notu gruptan sisteme geçiş adımını ele alır [@calderon1968]; bu adımı @prop:flr-maximal içinde kullandık. Lindenstrauss, ılımlı diziler için noktasal teoremi 2001'de ispatladı [@lindenstrauss2001].

## Buradan nereye

N51, sayılabilir olmayan gruplar da içinde olmak üzere, amenabl grupları daha ayrıntılı inceler. N43 daha büyük gruplar için tekrarlamayı inceler. Einsiedler, Katok ve Lindenstrauss, değişmez ölçüleri inceleyerek, Littlewood sanısının istisnalarının Hausdorff boyutunun $0$ olduğunu ispatladı [@einsiedlerkatoklindenstrauss2006].

## Başka kitaplar

Einsiedler ve Ward, sayılabilir olması gerekmeyen grupları işler [@einsiedler2011, Bölüm 8]. Kerr ve Li'nin kitabı, entropi ve sofik gruplarla birlikte, sayılabilir grupların etkileri üzerinedir [@kerrli2016]. Glasner, genel gruplar için teoriyi birleştirmeler üzerine kurar [@glasner2003].

Mathlib'de Følner dizileri, bir ölçü uzayı üzerinde etki eden bir grup için `IsFoelner` olarak vardır ve `IsFoelner.amenable` bir değişmez ortalama verir [@mathlib2026]. Dosyanın kendisinin söylediği gibi, orada amenabl grupların bir tanımı hâlâ eksiktir.

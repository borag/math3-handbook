---
title: Notlar
source: content/A3-groups/12-small-groups/notes.md
source_hash: "9a64a212"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

[Arthur Cayley]{.idx}, 1854 tarihli ve grubu tanımladığı aynı makalede küçük grupların sınıflandırılmasını başlattı [@cayley1854]. Mertebesi 4 olan iki grubu buldu ve çarpım tablolarını yazarak mertebesi 6 olan tam iki grup bulunduğunu gösterdi.

[Otto Hölder]{.idx}, 1893'te mertebeleri $p$, $q$ ve $r$ asal sayıları için $p^3$, $p q^2$, $p q r$ ve $p^4$ biçiminde olan bütün grupları belirledi [@holder1893]. Listelerinde @prop:cls-p-cubed içindeki mertebesi $p^3$ olan beş grup ve mertebesi 16 olan on dört grup yer alır. Yöntem bu bölümün yöntemidir: Sylow alt grupları ve devirli gruplardan kurulan yarı direkt çarpımlar.

[Hans Ulrich Besche]{.idx}, [Bettina Eick]{.idx} ve [E. A. O'Brien]{.idx}, mertebesi 2000'e kadar olan her mertebedeki grupları bilgisayarla kurdu [@besche2002]. Listeleri GAP ve Magma sistemlerinin küçük gruplar kütüphanesidir ve sayılar On-Line Encyclopedia of Integer Sequences içindeki A000001 dizisidir.

## Buradan nereye

Halkalar cildinde, bu bölümdeki $U(n)$ grupları $\mathbb{Z}/n$ halkalarının tersinir elemanlar grubudur. Klasik geometri cildi, dönme grubu $\mathrm{SO}(3)$'ün sonlu alt gruplarını Platon cisimleriyle bulur. Devirli ve dihedral gruplardan başka bunlar dörtyüzlü, küp ve yirmiyüzlünün dönme gruplarıdır ve ilki @fig:cls-tetrahedron-a4 içindeki $A_4$'tür. Lean kütüphanesi Mathlib, dihedral grupları `DihedralGroup` olarak, disiklik grupları $\mathrm{Dic}_n$ ise `QuaternionGroup` olarak tanımlar. $Q_8$ bunun $n = 2$ durumudur.

## Başka kitaplar

[@dummitfoote2004, Kısım 5.3], küçük mertebeli grupların sunumlarla birlikte bir tablosunu verir. [@rotman1995, Bölüm 4], küçük mertebeli gruplar üzerine bir kısım içerir ve mertebesi 8 ve 12 olan grupları Sylow teoremleriyle sınıflandırır.

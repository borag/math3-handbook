---
title: Notlar
source: content/G17-geometric-group-theory/09-cat-zero-spaces/notes.md
source_hash: "f272def4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Alexandrov 1951'de metrik uzaylardaki üçgenleri düzlemdeki üçgenlerle karşılaştırdı [@alexandrov1951]. Bruhat ve Tits 1972'de, binalar üzerinde etki eden grupların sabit noktalarını bulmak için @eq:catz-cn eşitsizliğini kullandı [@bruhattits1972]. Gromoll ve Wolf [@gromollwolf1971] ile Lawson ve Yau [@lawsonyau1972] düz simit teoremini manifoldlar için ispatladı. 1987'de Gromov CAT(0) adını ve link koşulunu ortaya koydu [@gromov1987]. Alexander ve Bishop 1990'da @thm:catz-cartan-hadamard teoremini jeodezik uzaylar için ispatladı [@alexanderbishop1990].

$E^3$ üzerinde geometrik olarak etki eden burulmasız bir grup 2021'de bir sürpriz getirdi. Gardam, aşikâr olmayan bir tersinir eleman buldu. Bu eleman, iki elemanlı cisim üzerinde şu grubun grup halkasındadır:
$$ P = \langle a, b \mid b^{-1}a^2b = a^{-2}, \ a^{-1}b^2a = b^{-2} \rangle $$
[@gardam2021]. Bu, Kaplansky'nin tersinir elemanlar üzerine bir sanısına ilk karşı örnekti.

## Buradan nereye

Bölüm 11, link koşulunun kombinatoryal olduğu küp komplekslerini ele alır. $K \leq 0$ olan manifoldlar ve simetrik uzaylar G8'de, simetrik uzayların kafesleri G30'da, binalar G25'tedir.

## Başka kitaplar

Bridson ve Haefliger standart kaynaktır ve ispatlarımız sık sık onu izler [@bridsonhaefliger1999, Bölüm II.1-II.7]. Başka bir bakış için bkz. [@drutukapovich2018, Bölüm 3].

Mathlib'de paralelkenar yasası `parallelogram_law_with_norm` ve bir iç çarpım uzayındaki dışbükey bir kümenin en yakın noktası, `exists_norm_eq_iInf_of_complete_convex`, vardır [@mathlib2026]. Orada CAT(0) uzayı bulamadık.

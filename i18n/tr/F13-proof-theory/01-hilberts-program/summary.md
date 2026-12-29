---
title: Özet
source: content/F13-proof-theory/01-hilberts-program/summary.md
source_hash: "f2fd4865"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Toplamlar için sekiz kurallı bir hesapta $2 + 2 = 4$ türetilebilir (@ex:hilp-two-plus-two, @fig:hilp-opening) ve sembolleri saymak $0 = S0$'ın türetimi olmadığını gösterir (@prop:hilp-toy-consistent).
- Hilbert, bütün matematik için biçimsel bir sistem ve bunun tutarlı olduğunun sonlucu bir ispatını istedi (@fig:hilp-program). $\mathsf{Q}$'yu içeren tutarlı bir teori yalnızca doğru $\Pi_1$ cümlelerini ispatlar (@prop:hilp-real-statements).
- $\mathsf{PRA}$'da ilkel özyinelemeli bir fonksiyonun her tanımı için bir sembol ve niceleyicisiz formüller için tümevarım vardır (@def:hilp-pra). Tait tezi, sonlucu yöntemlerin bunlar olduğunu söyler.
- Her ilkel özyinelemeli fonksiyon için $\mathsf{PRA}$, onun doğru eşitliklerinin her birinin bir ispatı olduğunu ispatlar (@thm:hilp-provable-completeness) ve bu, $\mathsf{PRA}$'da üç türetilebilirlik koşulunu verir (@cor:hilp-derivability).
- $\mathsf{PRA}$'yı içeren ve aksiyomlarının kümesi h.s. olan hiçbir tutarlı teori kendi tutarlılığını ispatlamaz (@thm:hilp-second, @fig:hilp-second).
- Formül önemlidir: Rosser'in ispatlanabilirlik formülü için, $\mathsf{PA}$'nın tutarlılık önermesini $\mathsf{PRA}$ bile ispatlar (@prop:hilp-rosser-consistency).
- $S$'nin sonlu sayıda aksiyomu varsa ya da $\mathsf{PRA}$, çevrilmiş aksiyomların ispatlarını izleyebiliyorsa, $S$'nin $T$'deki bir yorumu $\mathrm{Con}_T \rightarrow \mathrm{Con}_S$'nin $\mathsf{PRA}$'da bir ispatını verir (@thm:hilp-relative).
- Programdan geriye kalan, hangi ideal yöntemlerin hangi sonlu yöntemler üzerinde korunumlu olduğu sorusudur (@def:hilp-conservative, @eq:hilp-remaining-question).
- $\mathrm{Con}_{\mathsf{PA}}$ aksiyomuyla $\mathsf{PA}$'nın bazı teoremleri, her hesaplanabilir fonksiyonun ölçüsünden daha çok kısalan ispatlar kazanır (@thm:hilp-speedup, @fig:hilp-speedup).
- Kitaba beş soru yön verir: tutarlılık, ordinaller, tam fonksiyonlar, bağımsız önermeler, korunumluluk (@fig:hilp-questions). Bir program türetimleri denetler ve bulur (@alg:hilp-check).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{PRA}$ | ilkel özyinelemeli aritmetik | @sec:hilp-pra |
| $\chi_A$ | niceleyicisiz $A$ formülünün sağlandığı yerde değeri 1, başka yerde 0 olan fonksiyon | @sec:hilp-pra |
| $\ulcorner A \urcorner$ | $A$ formülünün kodu | @sec:hilp-arithmetization |
| $\operatorname{num}$ | $x$'i, $x$'in sayı teriminin koduna götüren fonksiyon | @sec:hilp-arithmetization |
| $\ulcorner A(\dot{x}) \urcorner$ | değişkenin yerine $x$'in sayı terimi konmuş $A$'nın kodu | @sec:hilp-arithmetization |
| $\mathrm{Prf}_T$ | $\mathsf{PRA}$'nın, $T$ teorisindeki ispatları denetleyen fonksiyonu | @sec:hilp-arithmetization |
| $A^{\circ}$ | $\mathsf{PRA}$'nın $A$ formülünün $T$'nin diline çevirisi | @sec:hilp-arithmetization |
| $\Box_T A$ | $T$'nin $A^{\circ}$'yi ispatladığını söyleyen cümle | @sec:hilp-arithmetization |
| $\mathrm{Con}_T$ | $T$'nin tutarlı olduğunu söyleyen cümle | @sec:hilp-arithmetization |
| $\mathrm{Prov}^{R}$ | Rosser'in ispatlanabilirlik formülü | @sec:hilp-second |
| $A^{\iota}$ | $A$'nın bir $\iota$ yorumuyla çevirisi | @sec:hilp-relative |
| $\mathsf{PA}^{+}$ | $\mathrm{Con}_{\mathsf{PA}}$ aksiyomu eklenmiş $\mathsf{PA}$ | @sec:hilp-speedup |
| $2_k$ | $2_0 = 1$ olmak üzere $k$ tane ikinin kulesi | @sec:hilp-speedup |

---
title: Özet
source: content/F1-proofs/01-statements/summary.md
source_hash: "8a38dbca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Önerme, doğru ya da yanlış olan ama ikisi birden olmayan bir cümledir (@def:statement). Doğruluk değeri D ya da Y'dir. Soru, emir ve $x + 1 = 3$ gibi serbest bir harf içeren cümle önerme değildir.
- $\neg$, $\wedge$, $\vee$ bağlaçları yeni önermeler kurar ve sonucun doğruluk değeri yalnızca parçaların doğruluk değerlerine bağlıdır (@def:connective). Matematikte “veya” sözcüğü kapsayıcıdır.
- $n$ harfli bir formülün doğruluk tablosunda $2^n$ satır vardır. Her satır, harfler için yapılan bir doğruluk değeri seçimine karşılık gelir.
- $p \Rightarrow q$ koşullu önermesi yalnızca $p$ doğru ve $q$ yanlış olduğunda yanlıştır (@def:implication). Hipotezi yanlış olan bir koşullu önerme doğrudur. “ancak $q$ ise $p$” ve “$q$, $p$ için gereklidir” ifadeleri $p \Rightarrow q$ anlamına gelir.
- $p \Leftrightarrow q$ iki yönlü koşullu önermesi, $p$ ile $q$ aynı doğruluk değerine sahip olduğunda doğrudur. Bu önerme $(p \Rightarrow q) \wedge (q \Rightarrow p)$ ile denktir.
- İki formül, doğruluk tablosunun her satırında aynı değeri alıyorsa mantıksal olarak denk olur ve $A \equiv B$ yazılır (@def:logical-equivalence). Bir denkliği bir tabloyla ya da bir yasalar zinciriyle ispatlarız.
- De Morgan yasaları: $\neg(p \wedge q) \equiv \neg p \vee \neg q$ ve $\neg(p \vee q) \equiv \neg p \wedge \neg q$ (@prop:de-morgan-logic). Ayrıca $p \Rightarrow q \equiv \neg p \vee q$ ve $\neg(p \Rightarrow q) \equiv p \wedge \neg q$ (@prop:implication-as-or).
- Bir koşullu önerme, karşıt tersi olan $\neg q \Rightarrow \neg p$ ile denktir (@prop:contrapositive). Ama karşıtı olan $q \Rightarrow p$ ile ya da tersi olan $\neg p \Rightarrow \neg q$ ile denk değildir.
- Totoloji her satırda doğrudur, çelişki her satırda yanlıştır (@def:tautology). Bir çıkarımda bütün öncüllerin doğru olduğu her satırda sonuç da doğruysa çıkarım geçerlidir. Modus ponens, modus tollens ve zincir kuralı geçerlidir. Hükmü onaylamak ve hipotezi yadsımak geçerli değildir.
- Lean'de `theorem name : statement := proof` satırı bir sonucu ifade eder ve ispatlar. Lean bu satırı yalnızca ispat doğruysa kabul eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\neg p$ | $p$ değil, $p$'nin değillemesi | @sec:not-and-or |
| $p \wedge q$ | $p$ ve $q$, $p$ ile $q$'nun tümel evetlemesi | @sec:not-and-or |
| $p \vee q$ | $p$ veya $q$ (veya ikisi birden), $p$ ile $q$'nun tikel evetlemesi | @sec:not-and-or |
| $p \Rightarrow q$ | $p$ ise $q$; $p$'den $q$'ya koşullu önerme | @sec:if-then |
| $p \Leftrightarrow q$ | $p$ ancak ve ancak $q$ ise; iki yönlü koşullu önerme | @sec:if-then |
| $A \equiv B$ | $A$ ve $B$ formülleri mantıksal olarak denktir | @sec:equivalence |
| `¬ ∧ ∨ → ↔` | Lean'deki bağlaçlar | @sec:lean |

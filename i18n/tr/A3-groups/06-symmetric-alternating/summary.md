---
title: Özet
source: content/A3-groups/06-symmetric-alternating/summary.md
source_hash: "e1cf6600"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her permütasyon, ayrık devirlerin bir çarpımıdır ve bu çarpım çarpanların sırası farkıyla tektir (@thm:alt-cycle-decomposition). Devirler $\langle \sigma \rangle$ grubunun yörüngeleridir ve mertebe, devir uzunluklarının en küçük ortak katıdır.
- Eşleme noktaları yeniden adlandırır: $\sigma (a_1\ \dots\ a_k) \sigma^{-1} = (\sigma(a_1)\ \dots\ \sigma(a_k))$. İki permütasyon $S_n$ içinde ancak ve ancak aynı devir tipine sahipse eşleniktir (@thm:alt-conjugacy) ve bir sınıfın $n!/\prod_k k^{m_k} m_k!$ elemanı vardır (@prop:alt-class-size).
- Transpozisyonlar $S_n$ grubunu üretir, komşu transpozisyonlar da üretir (@prop:alt-transpositions-generate). İşaret bir homomorfizmadır, bir transpozisyon tek permütasyondur ve bir $k$-devrin işareti $(-1)^{k-1}$ olur (@prop:alt-sign-hom).
- Alterne grup $A_n$, işaretin çekirdeğidir ve mertebesi $n!/2$'dir (@def:alt-alternating-group). 3-devirler tarafından üretilir (@prop:alt-three-cycles-generate).
- $S_n$ grubunun bir sınıfı, $A_n$ içinde ancak ve ancak merkezleyen $A_n$ içinde kalıyorsa, yani devir uzunlukları tek sayı ve birbirinden farklıysa, $A_n$ grubunun iki sınıfına ayrılır (@prop:alt-class-split). $A_4$ grubunun sınıfları $1, 3, 4, 4$ ve $A_5$ grubunun sınıfları $1, 15, 20, 12, 12$ elemanlıdır.
- On beş bulmacasında, boşluğun başlangıç yerinden başlangıç yerine yaptığı bir yürüyüş çift permütasyon verir (@prop:alt-fifteen-puzzle) ve her çift permütasyona ulaşılabilir. Küpte köşe ve kenar permütasyonlarının işareti aynıdır (@prop:alt-rubik-parity) ve grubun $43\,252\,003\,274\,489\,856\,000$ elemanı vardır.
- $A_5$ grubu, sınıf büyüklükleri sayesinde basittir (@thm:alt-a5-simple), yirmiyüzlünün dönme grubu da öyledir. $n \geq 5$ için $A_n$ basittir ve bunu 3-devir üreten komütatörler gösterir (@thm:alt-an-simple). $S_n$ grubunun normal alt grupları $\{e\}$, $A_n$ ve $S_n$'dir (@cor:alt-normal-sn).
- Bir sabitleyen zinciri, $|G|$ değerini temel yörünge büyüklüklerinin çarpımı olarak verir (@prop:alt-chain-order) ve üyeliği eleme yoluyla test eder (@alg:alt-sift). Schreier lemması bir sabitleyenin üreteçlerini verir (@lem:alt-schreier) ve Schreier-Sims algoritması zinciri üreteçlerden kurar (@alg:alt-schreier-sims).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A_n$ | $n$ noktanın çift permütasyonlarından oluşan alterne grup | @sec:alt-sign |

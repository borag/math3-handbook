---
title: Özet
source: content/F7-type-theory/04-cut-elimination/summary.md
source_hash: "03b9bb0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\Gamma \Rightarrow C$ sekuentinin solunda bir formül çoklu kümesi, sağında tek bir formül vardır (@def:cutel-sequent). LJ hesabının her bağlaç için bir sağ kuralı ve bir sol kuralı vardır, yapısal kuralı yoktur (@def:cutel-lj, @alg:cutel-lj).
- Zayıflatma ve daraltma kabul edilebilirdir ve yüksekliği korur. Kuralların çoğu tersinirdir (@lem:cutel-weaken, @prop:cutel-inversion, @thm:cutel-admissible). Kesme kuralı bir lemma kullanır (@def:cutel-cut).
- İspat terimleri ile LJ + Cut içindeki türetimler birbirine çevrilir. Ana kısmı bir değişken olmayan bir eleme, kesmeye dönüşür. Kesmesiz bir türetim normal bir terim verir (@thm:cutel-translation).
- Her kesme kaldırılabilir (@thm:cutel-hauptsatz, @lem:cutel-cut, @fig:cutel-principal, @alg:cutel-eliminate). Ama boyut üstel olarak artabilir (@prop:cutel-growth, @fig:cutel-growth).
- Kesmesiz türetimlerin alt formül özelliği vardır (@prop:cutel-subformula). Bu özellik tutarlılığı, disjonksiyon özelliğini (@prop:cutel-disjunction), karar verilebilirliği (@prop:cutel-decidable) ve Craig interpolasyonunu (@thm:cutel-interpolation) verir.
- LJ içindeki arama döngüye girebilir (@fig:cutel-loop). G4ip hesabında öncüller, bir çoklu küme sıralamasına göre sonuçlarından küçüktür, bu yüzden araması durur (@def:cutel-g4ip, @thm:cutel-g4ip-terminates, @alg:cutel-g4ip). G4ip, LJ ile aynı sekuentleri türetir (@prop:cutel-g4ip-equivalent) ve Lean'in `itauto` taktiği onu çalıştırır.
- LK, sağ tarafta birden fazla formüle izin verir ve klasik totolojileri türetir. Bütün kuralları tersinirdir, bu yüzden araması doğruluğa karar verir ve LK için kesme elemesi buradan çıkar (@alg:cutel-lk, @thm:cutel-lk).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma \Rightarrow C$ | sol tarafı $\Gamma$, sağ tarafı $C$ olan sekuent | @sec:cutel-sequents |
| $h^*(\Gamma \Rightarrow C)$ | bir sekuentin türetimlerinin en küçük yüksekliği | @sec:cutel-consequences |
| $\top$ | $\bot \to \bot$ formülü | @sec:cutel-consequences |
| $w(A)$ | bir formülün ağırlığı | @sec:cutel-g4ip |
| $N \prec M$ | ağırlıklar üzerindeki çoklu küme sıralaması | @sec:cutel-g4ip |
| $\Gamma \Rightarrow \Delta$ | sağ tarafında bir çoklu küme bulunan bir LK sekuenti | @sec:cutel-lk |

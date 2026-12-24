---
title: "Özet"
source: content/A7-commutative-algebra/05-integral-extensions/summary.md
source_hash: "20cda901"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $b \in B$ elemanı, $A$ üzerindeki monik bir polinomun kökü olduğunda $A$ üzerinde tamdır. Bu, ancak ve ancak $A[b]$ sonlu bir $A$-modülü ise ya da $b$, $A$ üzerinde sonlu olan sadık bir $A[b]$-modülü üzerinde etki ediyorsa geçerlidir (@thm:intx-integral-criteria). İspat determinant hilesidir (@lem:intx-determinant-trick).
- Tam elemanların toplamları ve çarpımları tamdır ve tam genişlemeler kulelerde birleşir (@prop:intx-tower). Demek ki $A$'nın $B$ içindeki tam kapanışı bir alt halkadır.
- Bir tek türlü çarpanlama bölgesi tam kapalıdır (@prop:intx-ufd-normal). $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt d)$ içindeki tam kapanışı $d \equiv 2, 3 \pmod 4$ için $\mathbb{Z}[\sqrt d]$, $d \equiv 1 \pmod 4$ için $\mathbb{Z}[(1 + \sqrt d)/2]$'dir (@prop:intx-quadratic).
- Tam kapanış yerelleştirmeyle değişmelidir ve tam kapalı olmak yerel bir özelliktir (@prop:intx-normal-local).
- Tamlık bölgelerinin bir tam genişlemesinde $A$ ancak ve ancak $B$ bir cisim ise bir cisimdir (@prop:intx-field). Üstte bulunma, karşılaştırılamazlık ve yukarı çıkma her tam genişleme için geçerlidir (@thm:intx-lying-over, @prop:intx-incomparability, @thm:intx-going-up), dolayısıyla $\dim B = \dim A$ olur (@cor:intx-dimension).
- Aşağı inme, bir $A \subseteq B$ tam genişlemesi için, $B$ bir tamlık bölgesi ve $A$ tam kapalı olduğunda geçerlidir (@thm:intx-going-down). İkinci koşul olmadan geçersiz olabilir (@exr:intx-going-down-fails).
- Bir $p$ asalının üstünde $\mathbb{Z}[i]$'nin, $p = 2$ olduğunda yalnız bir, $p \equiv 1 \pmod 4$ olduğunda iki ve $p \equiv 3 \pmod 4$ olduğunda yalnız bir asalı vardır. Lif, $p$ modülünde $x^2 + 1$'den okunur ve $efg = 2$ olur (@prop:intx-gaussian-fibres).
- $A$ tam kapalı bir Noether bölgesi ve $L$, onun kesirler cisminin sonlu ayrılabilir bir genişlemesi olsun. $A$'nın $L$ içindeki tam kapanışı sonlu bir $A$-modülüdür (@thm:intx-finite-closure). İspat, dejenere olmayan iz formunu kullanır (@lem:intx-trace-form).
- $\mathbb{Z}[\sqrt d]$'nin diskriminantı $4d$, $\mathbb{Z}[(1 + \sqrt d)/2]$'ninki ise $d$'dir. İndeksi $m$ olan bir alt halkanın diskriminantı bunun $m^2$ katıdır (@prop:intx-discriminant).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{A}$ | bir $A$ tamlık bölgesinin kesirler cismi içindeki tam kapanışı | @sec:intx-closure |
| $\mathcal{O}$ | $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt d)$ içindeki tam kapanışı | @sec:intx-closure |
| $\operatorname{disc}(w_1, \dots, w_n)$ | bir tabanın diskriminantı, $\det(\operatorname{Tr}(w_i w_j))$ | @sec:intx-finite |
| $\mathcal{O}_L$ | bir $L$ sayı cisminin tam sayılar halkası | @sec:intx-closure |

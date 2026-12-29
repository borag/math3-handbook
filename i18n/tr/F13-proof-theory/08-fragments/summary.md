---
title: Özet
source: content/F13-proof-theory/08-fragments/summary.md
source_hash: "d6685113"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathsf{I}\Sigma_n$ teorisi, birincisi $\exists$ türünden olan, sırayla değişen $n$ sınırsız niceleyici bloğu bulunan formüller için tümevarıma izin verir (@def:frag-sigma-induction). $\Sigma_n$ için tümevarım, $\Pi_n$ için tümevarım ve iki sınıftan herhangi biri için en küçük sayı ilkesi aynı formülleri ispatlar (@thm:frag-induction-least).
- Koleksiyon, sonlu sayıda sayının tanıkları için ortak bir sınır bulur. Tümevarımın iki basamağı arasında durur (@thm:frag-collection) ve herhangi iki basamak birbirinden farklıdır (@thm:frag-strict).
- $\mathsf{I}\Sigma_1$ sonlu dizileri kodlar ve özyinelemeyle fonksiyonlar tanımlar (@lem:frag-coding, @lem:frag-recursion). Demek ki $\mathsf{PRA}$'nın ispatladığı her şeyi ispatlar (@thm:frag-pra-in-isigma).
- Tümevarım, sekuent hesabının bir kuralı olarak, bazı kesmelerin elenmesini durdurur. Bu kesmelerin formülü tümevarımın sınıfındandır ve öbürlerinin hepsi kaldırılabilir (@thm:frag-free-cut).
- Tanık yöntemi böyle bir ispattan ilkel özyinelemeli bir fonksiyon okur (@lem:frag-witnessing). Bir kesme bir bileşke, bir tümevarım da bir özyineleme olur. Demek ki $\mathsf{I}\Sigma_1$ ve $\mathsf{PRA}$ aynı $\Pi_2$ cümlelerini ispatlar (@thm:frag-parsons).
- $\mathsf{I}\Sigma_{n + 1}$, $\mathsf{I}\Sigma_n$'nin tutarlı olduğunu ispatlar (@thm:frag-consistency). Demek ki teoriler farklıdır ve $\mathsf{PA}$'nın sonlu bir aksiyom listesi yoktur (@cor:frag-not-finite).
- $\mathsf{I}\Sigma_n$'nin tam olduğunu ispatladığı fonksiyonlar, süresi $\alpha < e_{n - 1}$ olan bir $F_\alpha$ ile sınırlı programları olan fonksiyonlardır (@thm:frag-classification). Tümevarımda bir niceleyici daha, ordinallerde bir üstel daha demektir.
- Hilbert programı için kısmi sonuçlar korunumluluktan gelir: sonlucu araçlar $\mathsf{PRA}$'nınkiler sayılırsa, bir $\Pi_2$ cümlesinin $\mathsf{I}\Sigma_1$'deki bir ispatı sonlucu araçlı bir ispata çevrilebilir.
- Bir program bir formülün sınıfını biçiminden bulur (@alg:frag-classify), bir başkası da bir türetimden tanıklar hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Sigma_n$, $\Pi_n$ | öndeki sınırsız niceleyicilere göre formül sınıfları | @sec:frag-principles |
| $\Delta_1$ | $\Sigma_1$ ve aynı zamanda $\Pi_1$, ikisi de $\mathsf{I}\Sigma_1$'de | @sec:frag-isigma-one |
| $\mathsf{I}\Sigma_n$, $\mathsf{I}\Pi_n$ | sınıfın formülleri için tümevarım | @sec:frag-principles |
| $\mathsf{L}\Sigma_n$, $\mathsf{L}\Pi_n$ | sınıf için en küçük sayı ilkesi | @sec:frag-principles |
| $\mathsf{B}\Sigma_n$, $\mathsf{B}\Pi_n$ | sınıf için koleksiyon | @sec:frag-principles |
| $A_w$ | ilk niceleyicileri için $w$ sınırı konmuş $A$ formülü | @sec:frag-principles |
| $\beta(c, d, i)$ | kodu $c, d$ olan dizinin $i$ numaralı elemanı | @sec:frag-isigma-one |
| $\Sigma_n^+$, $\mathsf{I}\Sigma_n^+$ | ilkel özyinelemeli fonksiyonlar için sembollü sınıf ve teori | @sec:frag-isigma-one |
| $\Phi_n$ | bütün $\Sigma_n$ ve $\Pi_n$ formüllerinin kümesi | @sec:frag-free-cut |
| $\operatorname{rk}_\Phi(A)$ | $A$'nın $\Phi$ sınıfı üzerindeki rankı | @sec:frag-free-cut |
| $\mathrm{Tr}_{\Sigma_n}$, $\mathrm{Tr}_{\Pi_n}$, $\mathrm{Tr}$ | sınıflar için ve $\Phi_n$ için doğruluk formülleri | @sec:frag-consistency |
| $V(d)$ | $d$ türetiminin son sekuenti bütün değerler için doğrudur | @sec:frag-consistency |
| $e_n$, $t_i$ | ordinal kuleleri: $e_0 = \omega$, $t_0 = \omega \cdot k$ | @sec:frag-functions |
| $\mathsf{J}(j)$ | bir tümevarımın adım adım türetimi için ad | @sec:frag-functions |
| $W(a)$ | $\hat{\omega}^a$'dan başlayan Hardy yürüyüşü her sayı için biter | @sec:frag-functions |

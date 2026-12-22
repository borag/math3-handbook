---
title: Özet
source: content/F5-computability/11-turing-degrees/summary.md
source_hash: "17501205"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birbirine indirgenen kümeler bir derece oluşturur. m-dereceleri kısmi sıralıdır, $A \oplus B$ birleşimi en küçük üst sınırı verir ve $\deg_m(K)$ en büyük h.s. m-derecesidir (@def:tdeg-m-degree, @prop:tdeg-m-order).
- Tümleyeni üretken olan h.s. bir kümeye yaratıcı küme denir. $K$ yaratıcıdır; $\mathsf{Q}$'yu içeren tutarlı bir h.s. teorinin teoremleri de yaratıcıdır (@def:tdeg-creative, @prop:tdeg-k-creative, @prop:tdeg-theory-creative).
- Myhill: yaratıcı kümeler $1$-tamdır ve $1$-denk kümeler, ileri geri yöntemiyle hesaplanabilir olarak izomorftur. Yani her yaratıcı küme $K$'nın bir kopyasıdır (@thm:tdeg-myhill-creative, @thm:tdeg-myhill-isomorphism, @prop:tdeg-creative-iso).
- Post'un basit kümesi h.s. ve karar verilemez bir kümedir, ama yaratıcı değildir (@alg:tdeg-simple, @thm:tdeg-post-simple, @prop:tdeg-simple-not-creative).
- Turing derecelerinin en küçük bir elemanı $\mathbf{0}$, birleşimleri ve bir sıçraması vardır. Her derece sayılabilirdir ve sayılamaz çoklukta derece vardır (@def:tdeg-turing-degree, @prop:tdeg-uncountable).
- Kleene ve Post: $\emptyset'$ kâhini ile yapılan sonlu genişletmeler, $\mathbf{0}'$'ın altında karşılaştırılamaz dereceler kurar (@thm:tdeg-kleene-post, @alg:tdeg-kleene-post).
- Friedberg ve Muchnik: sonlu zararlı bir öncelik inşası karşılaştırılamaz h.s. dereceler kurar ve bu, Post problemini yanıtlar (@thm:tdeg-friedberg-muchnik, @alg:tdeg-friedberg-muchnik, @prop:tdeg-finite-injury).
- H.s. dereceler yoğundur, $\mathbf{0}$'ın üstündeki her h.s. derece bölünür ve minimal ikililer vardır (@thm:tdeg-sacks, @thm:tdeg-minimal-pair).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \equiv_m B$ | $A \le_m B$ ve $B \le_m A$, m-denklik | @sec:tdeg-m-degrees |
| $A \equiv_1 B$ | $A \le_1 B$ ve $B \le_1 A$ | @sec:tdeg-m-degrees |
| $\deg_m(A)$ | $A$'nın m-derecesi | @sec:tdeg-m-degrees |
| $A \oplus B$ | birleşim, $\{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$ | @sec:tdeg-m-degrees |
| $\mathrm{Thm}_T$ | $T$'nin teoremlerinin kodları | @sec:tdeg-creative |
| $W_{e, s}$ | $P_e$'nin $s$ adım içinde durduğu $x < s$ değerleri | @sec:tdeg-simple |
| $\deg(A)$ | $A$'nın Turing derecesi | @sec:tdeg-degrees |
| $\mathbf{0}$, $\mathbf{0}'$ | $\emptyset$ ve $\emptyset'$ kümelerinin dereceleri | @sec:tdeg-degrees |
| $\mathbf{a} \vee \mathbf{b}$ | iki derecenin birleşimi | @sec:tdeg-degrees |
| $\varphi^\tau_e$ | $\tau$ dizgisinin yanıtlarıyla $e$ kâhinli programının kısmi fonksiyonu | @sec:tdeg-degrees |
| $\varphi^Y_e(x)[s]$ | $e$ kâhinli programının $x$ üzerindeki, $Y$ kâhiniyle en çok $s$ adım süren çalışması | @sec:tdeg-friedberg-muchnik |

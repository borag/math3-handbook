---
title: D7'de birleşime kapalı aileler
source: content/P5-information-theory/03-entropy-inequalities/11-shea-link-union-closed.md
source_hash: "d699ec10"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir birleşimin entropisi {#sec:shea-link-union-entropy link=D7}

[[union-closed-family|Birleşime kapalı aile]], bütün $A, B \in \mathcal{F}$ için $A \cup B$'yi içeren, sonlu kümelerden oluşan sonlu bir $\mathcal{F}$ ailesidir. Frankl sanısı, $\mathcal{F}$ boş olmayan bir küme içeriyorsa bir elemanın kümelerin en az yarısında bulunduğunu söyler. 2022'de Justin Gilmer, aileye bağlı olmayan ilk sınırı buldu: bir eleman kümelerin en az $\%1$'inde bulunur [@gilmer2022]. D7 bunu daha iyi olan $\psi = \frac{3 - \sqrt5}2 = 0.382$ sabitiyle ispatlar (@thm:sunf-gilmer).

İspat, bir entropi için bir eşitsizliktir. $A$ ve $B$, $\mathcal{F}$'de bağımsız ve düzgün dağılımlı olsun. $A \cup B$ birleşimi yine $\mathcal{F}$'dedir, bu yüzden $H(A \cup B) \le \log |\mathcal{F}| = H(A)$ olur. Her elemanın, kümelerin $\psi$ oranından daha azında bulunduğunu varsayalım. D7 o zaman $H(A \cup B)$'yi zincir kuralıyla, taban kümesinin elemanlarını birbiri ardına alarak açar. Bir eleman $A \cup B$'de ancak iki kümede de yoksa yoktur. Küçük olasılıklar için bu bitin entropisi $A$'nın bitininkinden fazladır ve D7 ikisini @lem:sunf-two-variables içinde karşılaştırır. Terimlerin toplamı $H(A \cup B) > H(A)$ verir ve bu bir çelişkidir.

Zincir kuralının buradaki rolü @sec:shea-shearer kısmındakiyle aynıdır. Bir sayı için sınır, bir koşul altındaki bir bit için bir sınıra dönüşür ve bir bit için eşitsizlik analizle ispatlanabilir.

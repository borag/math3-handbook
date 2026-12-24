---
title: "Özet"
source: content/A9-lie-algebras/05-semisimple-weyl/summary.md
source_hash: "3c4b6799"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir türetmenin iki parçası türetmelerdir (@lem:ssla-derivation-parts). Demek ki $\mathbb{C}$ üzerinde yarı basit bir $L$'de her $x$; $\operatorname{ad} x_s$ köşegenleştirilebilir, $\operatorname{ad} x_n$ nilpotent ve $[x_s, x_n] = 0$ olmak üzere $x_s + x_n$'dir (@thm:ssla-abstract-jordan).
- $\mathbb{C}$ üzerinde yarı basit bir cebirin sadık bir modülünün $\beta_V$ iz formu dejenere değildir (@prop:ssla-trace-nondegenerate). Demek ki bir $x_i$ tabanının bir $y_i$ dual tabanı vardır.
- $\sum_i x_iy_i$ Casimir elemanı $L$ ile değişmelidir (@prop:ssla-casimir-commutes). $\mathbb{C}$ üzerinde sadık ve indirgenemez bir $V$ için $c_V = \dim L/\dim V$'dir (@prop:ssla-casimir-scalar).
- $\mathbb{C}^2$ üzerindeki $\operatorname{tr}(xy)$ ile $\mathfrak{sl}_2$ için $c = ef + \tfrac12h^2 + fe$, $V(m)$ üzerinde $\tfrac12m(m + 2)$'dir. $\mathbb{C}^3$ üzerindeki $\operatorname{tr}(xy)$ ile $\mathfrak{sl}_3$ için $\mathbb{C}^3$ üzerinde $\tfrac83$, adjoint modül üzerinde $6$'dır.
- Weyl teoremi: $\mathbb{C}$ üzerinde, yarı basit bir cebirin sonlu boyutlu bir modülünün her alt modülünün bir tümleyeni vardır (@thm:ssla-weyl). Koboyutun $1$ olduğu durum, Casimir elemanının çekirdeğini kullanır (@lem:ssla-codim-one). Genel durum $\operatorname{Hom}(V, W)$'yi kullanır.
- $L \subseteq \mathfrak{gl}(V)$, $\mathbb{C}$ üzerinde yarı basitse elemanlarının parçalarını içerir (@prop:ssla-parts-in-l). Her temsil $x_s$ ve $x_n$'yi korur (@thm:ssla-preserve-jordan).
- $\mathbb{C}$ üzerinde sonlu boyutlu her modülde, bir $e, h, f$ üçlüsünün $h$ elemanının özdeğerleri tam sayıdır (@cor:ssla-integer-eigenvalues).
- $\mathbb{C}$ üzerinde, yarı basit bir $L$'den sonlu boyutlu bir modüle her türetme, bir $v$ vektörü için $x \mapsto xv$'dir (@prop:ssla-whitehead).
- Weyl teoremi yarı basit olmayan cebirler için, karakteristik $p$'de ve sonsuz boyutta geçerli değildir (@ex:ssla-no-complement, @ex:ssla-char-p, @ex:ssla-infinite).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x_s$ | yarı basit bir Lie cebirinin bir $x$ elemanının yarı basit parçası | @sec:ssla-jordan |
| $x_n$ | yarı basit bir Lie cebirinin bir $x$ elemanının nilpotent parçası | @sec:ssla-jordan |
| $c_\beta$ | bir Lie cebiri üzerinde dejenere olmayan, simetrik, değişmez bir $\beta$ formunun Casimir elemanı, yani dual tabanlar üzerinden $x_i y_i$ toplamı | @sec:ssla-casimir |
| $c_V$ | sadık bir $V$ modülünün iz formunun Casimir elemanı | @sec:ssla-casimir |

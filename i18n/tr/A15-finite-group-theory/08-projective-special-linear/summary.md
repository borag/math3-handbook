---
title: "Özet"
source: content/A15-finite-group-theory/08-projective-special-linear/summary.md
source_hash: "7845016b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her $q$ asal kuvveti için $q$ elemanlı tek bir cisim vardır ve otomorfizmaları $x \mapsto x^p$'nin kuvvetleridir (@prop:pslq-finite-field).
- $d = \gcd(n, q - 1)$ olmak üzere $|\mathrm{PSL}_n(q)| = \frac{1}{d}\,q^{n(n-1)/2}\prod_{i=2}^{n}(q^i - 1)$'dir (@thm:pslq-orders).
- Transveksiyonlar $\mathrm{SL}_n(q)$'yu üretir. Bu grup $(n, q) = (2, 2)$ ve $(2, 3)$ dışında mükemmeldir (@thm:pslq-generate, @thm:pslq-perfect).
- Iwasawa lemması: mükemmel ve ilkel bir grup, bir noktanın sabitleyeninin değişmeli bir normal alt grubunun grubu üretmeye yetecek kadar eşleniği varsa basittir (@lem:pslq-iwasawa). Bundan $\mathrm{PSL}_n(q)$'nun, aynı iki istisna dışında, basit olduğu çıkar (@thm:pslq-simple).
- $\mathrm{GL}_n(q)$'nun Sylow $p$-alt grupları tam bayraklara karşılık gelir (@thm:pslq-flags). Grup, $n!$ tane $BwB$ hücresinin ayrık birleşimidir ve $|BwB| = |B|q^{\ell(w)}$'dir (@thm:pslq-bruhat).
- Küçük izomorfizmalar $\mathrm{PSL}_2(4) \cong \mathrm{PSL}_2(5) \cong A_5$, $\mathrm{PSL}_2(9) \cong A_6$ ve $\mathrm{PSL}_3(2) \cong \mathrm{PSL}_2(7)$'dir (@thm:pslq-isomorphisms, @thm:pslq-168). $A_8$ ve $\mathrm{PSL}_3(4)$ gruplarının mertebeleri aynıdır ve bu gruplar izomorf değildir (@prop:pslq-20160).
- $\mathrm{PSL}_2(q)$'nun 1'den farklı elemanlarının bir ya da iki sabit noktası vardır ya da hiç yoktur. Bunlara karşılık gelen alt gruplar grubun bir bölüntüsünü oluşturur (@thm:pslq-partition).
- $p \ge 5$ olan $\mathrm{PSL}_2(p)$'nin, indeksi $p$ olan bir alt grubu yalnızca $p = 5, 7, 11$ için vardır (@thm:pslq-galois).
- $\operatorname{Aut}(\mathrm{PSL}_2(q)) \cong \mathrm{P}\Gamma\mathrm{L}_2(q)$'dur (@thm:pslq-aut-two).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V$, $X$ | $\mathbb{F}_q^n$ uzayı ve noktalarının, yani 1 boyutlu alt uzaylarının kümesi | @sec:pslq-orders |
| $\mathrm{SL}_n(q)$, $\mathrm{PSL}_n(q)$ | determinantı 1 olan matrisler ve bunların skaler matrislere göre bölüm grubu | @sec:pslq-orders |
| $S$ | $\mathbb{F}_q$'nun sıfırdan farklı karelerinin kümesi | @sec:pslq-orders |
| $t_{a,f}$, $u_{ij}(c)$ | $v \mapsto v + f(v)a$ ve $1 + cE_{ij}$ transveksiyonları | @sec:pslq-transvections |
| $B$ | tersinir üst üçgensel matrislerin grubu | @sec:pslq-flags |
| $U$ | köşegeninde birler olan üst üçgensel matrislerin grubu | @sec:pslq-flags |
| $T$ | tersinir köşegen matrislerin grubu | @sec:pslq-flags |
| $\ell(w)$ | bir $w$ permütasyonunun inversiyonlarının sayısı | @sec:pslq-flags |
| $U_x$ | yalnızca $x$ noktasını sabit bırakan elemanların 1 ile birlikte oluşturduğu grup | @sec:pslq-subgroups |
| $\mathrm{P}\Gamma\mathrm{L}_2(q)$ | $\mathrm{PGL}_2(q)$ ve $x \mapsto x^p$'nin ürettiği grup | @sec:pslq-automorphisms |

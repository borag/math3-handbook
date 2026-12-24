---
title: Özet
source: content/A3-groups/05-sylow/summary.md
source_hash: "6b834332"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $|G| = p^k m$ olsun ve $p \nmid m$ olsun. Sylow $p$-alt grubu, mertebesi $p^k$ olan bir alt gruptur ve $n_p$ bunların sayısıdır (@def:syl-sylow-subgroup, @def:syl-number).
- $\binom{p^k m}{p^k}$ binom katsayısı $p$ modülünde $m$ ile denktir (@lem:syl-binomial-mod-p). Bu, $(1 + x)^{p} \equiv 1 + x^{p}$ bağıntısından çıkar.
- Birinci teorem: bir Sylow $p$-alt grubu vardır (@thm:syl-first). Wielandt'ın ispatında $G$, $p^k$ elemanlı alt kümeleri üzerinde etki eder ve büyüklüğü $p$ ile aralarında asal olan bir yörüngedeki bir kümenin sabitleyeni alınır.
- İkinci teorem: her $p$-alt grubu, verilen bir Sylow $p$-alt grubunun bir eşleniğinin içinde yer alır. Bu yüzden bütün Sylow $p$-alt grupları birbirinin eşleniğidir (@thm:syl-second).
- Üçüncü teorem: $n_p = [G : N_G(P)]$ olur, $n_p$ sayısı $m$'yi böler ve $n_p \equiv 1 \pmod p$ sağlanır (@thm:syl-third). Bir Sylow alt grubu, ancak ve ancak $n_p = 1$ ise normaldir.
- $|\mathrm{GL}_n(\mathbb{F}_p)| = \prod_{i=0}^{n-1} (p^n - p^i)$ olur ve birim üst üçgensel matrisler, mertebesi $p^{n(n-1)/2}$ olan bir Sylow $p$-alt grubu $U_n(\mathbb{F}_p)$ oluşturur.
- $p < q$ ve $p \nmid q - 1$ ise mertebesi $pq$ olan her grup devirlidir. Mertebesi 60'tan küçük olan ve asal olmayan hiçbir grup basit değildir. İspatlar Sylow alt gruplarını ve onların elemanlarını sayar ya da Sylow alt grupları üzerinde bir etki kullanır.
- Frattini argümanı: $H$, $G$'de normal ve $P$, $H$'nin bir Sylow alt grubu ise $G = H \, N_G(P)$ olur. Bir Sylow alt grubunun normalleyeni, kendi normalleyenidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Syl}_p(G)$ | $G$'nin Sylow $p$-alt gruplarının kümesi | @sec:syl-question |
| $n_p$ | Sylow $p$-alt gruplarının sayısı | @sec:syl-question |
| $U_n(\mathbb{F})$ | $\mathbb{F}$ üzerindeki $n \times n$ birim üst üçgensel matrisler | @sec:syl-matrix |

---
title: Özet
source: content/G17-geometric-group-theory/03-growth/summary.md
source_hash: "86466244"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $b(n)$'nin büyüme tipi bir kuazi izometri değişmezidir (@prop:grow-invariant). $b(n)^{1/n}$'nin limiti vardır ve bu limitin $1$'den büyük olması üreteçlere bağlı değildir (@prop:grow-rate).
- Sonlu üreteçli nilpotent gruplar polinom büyümelidir (@thm:grow-nilpotent). $H(\mathbb{Z})$ için büyüme tipi $n^4$'tür (@prop:grow-heisenberg).
- $G$ üstelden yavaş büyüyorsa ve $\mathbb{Z}$ üzerine örten bir homomorfizması varsa, çekirdek sonlu üreteçlidir (@lem:grow-milnor). Sonlu üreteçli çözülebilir bir grup ya üstel büyümelidir ya da sanal nilpotenttir (@thm:grow-milnor-wolf).
- Üstelden yavaş büyüyen sonsuz bir grubun, sabit olmayan harmonik bir Lipschitz fonksiyonu vardır (@thm:grow-harmonic-exists). Büyüme polinom ise bütün harmonik Lipschitz fonksiyonları, sabitlerle birlikte, sonlu boyutlu bir uzay oluşturur (@thm:grow-kleiner).
- Üniter matrislerden oluşan, polinom büyümeli, sonlu üreteçli bir grup sanal olarak değişmelidir (@thm:grow-unitary).
- Sonlu üreteçli bir grup ancak ve ancak sanal nilpotent ise polinom büyümelidir (@thm:grow-gromov). Dolayısıyla nilpotent bir gruba kuazi izometrik olan bir grup sanal nilpotenttir (@cor:grow-rigidity).
- Grigorchuk grubu sonsuzdur, her elemanının mertebesi sonludur (@thm:grow-grigorchuk) ve büyümesi ara büyümedir (@thm:grow-intermediate).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $b(n)$ | bir grubun $B(n)$ yuvarının eleman sayısı | @sec:grow-functions |
| $f \lesssim g$ | bir $C$ ve bütün $n \geq 1$ için $f(n) \leq C g(Cn)$ | @sec:grow-functions |
| $\omega$ | $b(n)^{1/n}$'nin limiti | @sec:grow-functions |
| $\operatorname{Lip}(f)$ | $f$'nin en küçük Lipschitz sabiti | @sec:grow-harmonic |
| $\lvert \nabla f \rvert^2(x)$ | $(f(xs) - f(x))^2$ ifadesinin $s \in S$ üzerinden toplamı | @sec:grow-harmonic |
| $\rho(g)$ | sağ öteleme $(\rho(g)f)(x) = f(xg)$ | @sec:grow-harmonic |
| $\Delta$ | $1 - A$ operatörü; burada $A$, $\rho(s)$'lerin ortalamasıdır | @sec:grow-harmonic |
| $Q_R$ | $Q_R(f) = \sum_{B(R)} f^2$ formu | @sec:grow-kleiner |
| $\mathfrak{G}$ | Grigorchuk grubu | @sec:grow-intermediate |
| $(g_0, g_1)$ | $0$ ve $1$'i yerinde bırakan bir elemanın iki parçası | @sec:grow-intermediate |

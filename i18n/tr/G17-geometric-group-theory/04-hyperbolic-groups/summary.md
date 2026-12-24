---
title: Özet
source: content/G17-geometric-group-theory/04-hyperbolic-groups/summary.md
source_hash: "a2d5c4be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\delta$-hiperbolik bir uzayda bir üçgenin her kenarı diğer iki kenarın $\delta$ yakınındadır (@def:hypg-hyperbolic). Bir ağaç için $\delta = 0$, $\mathbb{H}^2$ için $\delta = \log(1 + \sqrt2)$ olur (@prop:hypg-plane).
- Jeodezik uzaylar için, dört noktaya ilişkin @eq:hypg-four-points koşulu, başka bir sabitle, aynı şeyi söyler (@prop:hypg-four-points).
- Bir kuazi jeodezik bir jeodeziğin yakınında kalır (@thm:hypg-morse). Bu yüzden hiperboliklik bir kuazi izometri değişmezidir (@cor:hypg-invariant). $8\delta$'dan uzun parçalar üzerinde jeodezik olan bir yol bir kuazi jeodeziktir (@thm:hypg-local-geodesic).
- Her hiperbolik grubun bir Dehn sunumu vardır (@thm:hypg-dehn). Bu yüzden grup sonlu sunumludur, Dehn fonksiyonu en çok doğrusaldır ve Dehn algoritması grubun kelime problemini çözer. Bir yüzey grubu için bir bağıntı sözcüğü yeter (@lem:hypg-surface-dehn).
- Bir hiperbolik grubun sonlu alt gruplarının eşlenik sınıfları sonlu sayıdadır (@thm:hypg-finite-subgroups) ve sonsuz bir hiperbolik grubun sonsuz mertebeli bir elemanı vardır (@prop:hypg-infinite-order).
- Böyle bir $g$ elemanının kuvvetleri bir kuazi jeodezik oluşturur ve $\langle g \rangle$, $g$'nin merkezleyeninde sonlu indekslidir (@thm:hypg-centralizer). Bu yüzden $\mathbb{Z}^2$ bir alt grup değildir (@cor:hypg-no-plane).
- Bir hiperbolik grup ya sonludur, ya sonlu indeksli bir $\mathbb{Z}$ alt grubuna sahiptir, ya da rankı $2$ olan bir serbest grup içerir (@thm:hypg-free-subgroup).
- Sınır kompakt ve metriklenebilirdir ve bir kuazi izometri, sınırlar arasında bir homeomorfizma verir (@prop:hypg-boundary-compact, @thm:hypg-boundary-map). Sınır, bir yüzey grubu için bir çember, bir serbest grup için bir Cantor kümesidir (@ex:hypg-boundaries).
- Büyük bir yarıçap için Rips kompleksi büzülebilirdir (@thm:hypg-rips).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N_r(A)$ | $A$'ya uzaklığı en çok $r$ olan noktalar | @sec:hypg-slim |
| $(y \mid z)_o$ | $y$ ile $z$'nin $o$ noktasındaki Gromov çarpımı | @sec:hypg-slim |
| $E(g)$ | $0$ olmayan bazı $m, n$ tam sayıları için $xg^mx^{-1} = g^n$ eşitliğini sağlayan bütün $x$ elemanlarının grubu | @sec:hypg-subgroups |
| $\partial X$, $\partial G$ | bir hiperbolik uzayın ya da grubun sınırı | @sec:hypg-boundary |
| $P_r(Y)$ | köşe kümesi $Y$ olan Rips kompleksi | @sec:hypg-common |

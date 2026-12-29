---
title: Özet
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/summary.md
source_hash: "383582e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $N \trianglelefteq G$ değişmeli olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. Yan kümeler üzerinden alınan bir ortalama bir tümleyen verir ve bütün tümleyenler $N$'nin elemanlarıyla eşleniktir (@thm:schz-abelian).
- Değişmeli normal bir $p$-alt grubunun $G$'de bir tümleyeni, ancak ve ancak $G$'nin bir Sylow $p$-alt grubunda bir tümleyeni varsa vardır (@thm:schz-gaschutz).
- $|N|$ ile $|G : N|$ aralarında asal olan her $N$ normal alt grubunun bir tümleyeni vardır. $N$ ya da $G/N$ çözülebilirse bütün tümleyenler eşleniktir. Tek mertebeli gruplar teoremi gereğince bu varsayım her zaman sağlanır (@thm:schz-existence, @thm:schz-conjugacy).
- $A$, $G$ üzerinde aralarında asal bir etkiyle etki etsin ve $A$ ya da $G$ çözülebilir olsun. O zaman $A$, uyumlu her geçişli $G$-kümesinde bir noktayı sabit bırakır ve $A$-değişmez Sylow alt grupları vardır. Sabit noktalar bölüm gruplarından yukarı kaldırılır ve $G = [G, A]\,C_G(A)$ olur (@lem:schz-glauberman, @thm:schz-coprime-action, @cor:schz-abelian-split).
- Çözülebilir bir grupta her $\pi$ için Hall $\pi$-alt grupları vardır. Bunlar eşleniktir ve her $\pi$-alt grubu bunlardan birinin içindedir (@thm:schz-hall).
- Her $p$ asalı için bir $p$-tümleyeni olan bir grup çözülebilirdir (@lem:schz-three-subgroups, @thm:schz-converse).
- Çözülebilir bir grubun, her $i$ ve $j$ için $P_iP_j = P_jP_i$ olan bir $P_i$ Sylow alt grupları sistemi vardır ve böyle iki sistem eşleniktir. Ayrıca kendi normalleyeni olan nilpotent alt gruplarının tek bir sınıfı vardır (@thm:schz-sylow-system, @thm:schz-carter).
- Bir grup, ancak ve ancak ana çarpanlarının mertebeleri asalsa ve ancak ve ancak maksimal alt gruplarının indeksleri asalsa süperçözülebilirdir (@prop:schz-chief-prime, @thm:schz-huppert).
- Elemanter değişmeli bir normal alt grubun tümleyenleri, $\mathbb{F}_p$ üzerinde bir doğrusal sistemin çözümleridir. Her ana çarpan için bir sistem çözmek bir Hall alt grubu verir (@prop:schz-linear, @alg:schz-hall).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi$, $\pi'$ | bir asallar kümesi ve öbür bütün asalların kümesi | @sec:schz-opening |
| $d(S, T)$ | iki transversal için $st^{-1}$ oranlarının çarpımı | @sec:schz-abelian |
| $a(g)$ | $g \in G$'nin, $a \in A$'ya ait otomorfizma altındaki görüntüsü | @sec:schz-coprime |
| $C_G(A)$ | $G$'nin, $A$'nın sabit bıraktığı elemanlarının alt grubu | @sec:schz-coprime |
| $[g, a]$, $[G, A]$ | $g\,a(g)^{-1}$ elemanı ve bu elemanların ürettiği alt grup | @sec:schz-coprime |
| $\mathcal{X}_i$ | çözülebilir bir grubun $p_i$-tümleyenlerinin kümesi | @sec:schz-systems |
| $g \cdot v$ | elemanter değişmeli bir normal alt gruptaki bir $v$ vektörünün $gvg^{-1}$ görüntüsü | @sec:schz-computing |

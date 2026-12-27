---
title: Özet
source: content/D14-computational-complexity/02-np-revisited/summary.md
source_hash: "a92622ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $T$ zaman kurulabilir olsun ve $N$, $A$'ya $c \, T$ nondeterministik zamanında karar versin. Uzunluğu $n$ olan her $x$ için, her birinde en çok üç literal bulunan $O(T(n) \log T(n))$ tümceli, konjonktif normal biçimde bir $\varphi_x$ formülü vardır (@thm:npcr-short-cook-levin). Bu formülü sağlayan atamalar, $N$'nin $x$ üzerindeki kabul eden yollarına birebir karşılık gelir. Formül, yalnızca $n$'ye bağlı olan bir $\Phi_n$ formülünden ve $x$'i sabitleyen, tek literalli $n$ tümceden oluşur. $\operatorname{bin}(T(n))$, $\operatorname{bin}(n)$'den $\log T(n)$'ye göre polinom zamanda hesaplanabiliyorsa, $\Phi_n$'nin $j$'inci tümcesi $\operatorname{bin}(n)$ ve $\operatorname{bin}(j)$'den böyle bir zamanda hesaplanabilir.
- $\mathrm{E} = \mathrm{NE}$ ancak ve ancak $\mathrm{NP}$ içindeki her çetele kümesi $\mathrm{P}$ içindeyse doğrudur (@thm:npcr-tally).
- $\mathrm{P} \neq \mathrm{NP}$ ise $\mathrm{NP}$ içindeki en az bir küme ne $\mathrm{P}$ içindedir ne de NP-tamdır (@thm:npcr-ladner).
- Birbirine indirgenen iki doldurulabilir küme polinom zamanda izomorftur (@thm:npcr-berman-hartmanis). $\mathrm{SAT}$, $\mathrm{3SAT}$ ve $\mathrm{CLIQUE}$ doldurulabilirdir (@prop:npcr-sat-paddable).
- $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir seyrek küme NP-zor değildir (@thm:npcr-mahaney).
- Öyle bir makine vardır ki sağlanabilir her $\varphi$ için, bir $A$ makinesi $\varphi$'yi sağlayan bir atamayı $t \geq 2$ adımda buluyorsa, bu makine $\varphi$'yi sağlayan bir atamayı en çok $c_A (t \log t + q(|\varphi|))$ adımda bulur (@thm:npcr-levin-search). Burada $q$ sabit tutulan bir polinomdur ve $c_A$ sabiti yalnızca $A$'ya bağlıdır.
- $\mathrm{FACTOR} \in \mathrm{NP} \cap \mathrm{coNP}$ (@prop:npcr-factoring). $\mathrm{TFNP}$ içindeki bir problem NP-zor ise $\mathrm{NP} = \mathrm{coNP}$ olur (@prop:npcr-tfnp).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{SAT}$, $\mathrm{3SAT}$ | konjonktif normal biçimdeki sağlanabilir formüllerin kodları ve bunlardan her tümcesinde üç literal olanların kodları | @sec:npcr-opening |
| $\Phi_n$, $\varphi_x$ | uzunluğu $n$ olan bütün girdiler için formül ve $x$ girdisi için formül | @sec:npcr-short |
| $U_A$ | $A$ için çetele kümesi | @sec:npcr-tally |
| $H(n)$, $S$ | Ladner teoreminin ispatındaki yavaş büyüyen fonksiyon ve küme | @sec:npcr-ladner |
| $\mathrm{pad}$, $\mathrm{dec}$ | bir kümenin doldurma fonksiyonu ve bunun kod çözücüsü | @sec:npcr-isomorphism |
| $\mathrm{Left}$, $a^*$ | $\mathrm{SAT}$'ın sol kümesi ve en soldaki sağlayan atama | @sec:npcr-sparse |
| $\mathrm{FACTOR}$ | $N$'nin $1 < e \leq d$ koşulunu sağlayan bir $e$ böleninin bulunduğu $\langle N, d \rangle$ ikilileri | @sec:npcr-tfnp |
| $\mathrm{TFNP}$ | her zaman polinom uzunlukta bir çözümü olan ve bu çözümü polinom zamanda kontrol edilebilen arama problemleri | @sec:npcr-tfnp |
| $\mathrm{PPAD}$ | şu probleme indirgenen arama problemleri: her köşesinde en çok bir giren ve en çok bir çıkan ayrıt bulunan bir yönlü çizgede bir yolun başlangıcı verildiğinde başka bir uç bulun | @sec:npcr-tfnp |

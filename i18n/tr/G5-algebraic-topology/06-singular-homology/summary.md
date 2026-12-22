---
title: "Özet"
source: content/G5-algebraic-topology/06-singular-homology/summary.md
source_hash: "2120fded"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Euler'in $V - E + F$ sayımı bir çokyüzlü için $2$, bir simit için $0$'dır. Homoloji farkı açıklar: sınır olmayan çevrimleri sayar ve simidin $1$ derecesinde böyle iki çevrimi vardır (@sec:shom-examples).
- Bir zincir kompleksi, $\partial \partial = 0$ olan bir değişmeli gruplar dizisidir. Homolojisi, sınırlar modülünde çevrimlerdir. Zincir dönüşümleri homoloji üzerinde etki eder ve zincir homotop dönüşümler aynı biçimde etki eder (@def:shom-chain-complex, @prop:shom-chain-map-homology, @def:shom-chain-homotopy, @prop:shom-chain-homotopy).
- Sonlu bir serbest kompleks için sınır matrislerinin Smith normal biçimi, $H_n$'yi $\mathbb{Z}^{c_n - r_n - r_{n+1}}$ ile $1$'den büyük değişmez çarpanların devirli gruplarının direkt toplamı olarak verir (@thm:shom-snf-homology, @alg:shom-snf, @alg:shom-homology).
- Bir Delta kompleksi, simpleksleri yüzleri boyunca bir sırayla yapıştırır. Simpleksel homolojisi, simplekslerin zincirlerinden alterne sınırla gelir (@def:shom-standard-simplex, @def:shom-simplicial-complex, @def:shom-delta-complex, @prop:shom-dd, @def:shom-simplicial-homology).
- İki üçgen simidi, $\mathbb{R}P^2$'yi ve Klein şişesini verir; $H_1$ sırasıyla $\mathbb{Z}^2$, $\mathbb{Z}/2$ ve $\mathbb{Z} \oplus \mathbb{Z}/2$, $H_2$ ise $\mathbb{Z}$, $0$ ve $0$'dır. Bir program aynı grupları $7$ köşeli simitten ve $6$ köşeli $\mathbb{R}P^2$'den hesaplar (@prop:shom-torus, @prop:shom-rp2, @prop:shom-klein, @alg:shom-boundary).
- Tekil homoloji bütün $\Delta^n \to X$ dönüşümlerini kullanır. Bir funktördür, yol bileşenlerine ayrılır, $H_0$ yol bileşenleri üzerinde serbesttir ve bir nokta için $H_0 \cong \mathbb{Z}$'dir ve başka homoloji yoktur (@def:shom-singular, @lem:shom-functor, @lem:shom-components, @thm:shom-h0, @thm:shom-point, @def:shom-reduced).
- Prizma operatörü, homotop $f$ ve $g$ dönüşümleri için $f_\sharp$ ile $g_\sharp$ arasında bir zincir homotopisidir. Demek ki homotopi denk uzayların homolojileri izomorftur ve büzülebilir uzaylar bir noktanın homolojisine sahiptir (@prop:shom-prism, @thm:shom-homotopy-invariance, @cor:shom-contractible).
- Bir ilmek bir $1$-çevrimdir. $\pi_1(X, x_0) \to H_1(X)$ Hurewicz dönüşümü örtendir ve çekirdeği komütatör alt grubudur, dolayısıyla $H_1$, $\pi_1$'in değişmelileştirmesidir. Bu, kürelerin, çizgelerin, yüzeylerin, projektif uzayların ve mercek uzaylarının $H_1$'ini verir (@lem:shom-paths, @def:shom-hurewicz, @thm:shom-hurewicz, @cor:shom-h1-examples).
- Simpleksel ve tekil homoloji Delta kompleksleri için aynıdır. Betti sayıları ve burulma katsayıları uzayın değişmezleridir ve Betti sayılarının alterne toplamı Euler karakteristiğidir (@lem:shom-comparison-chain-map, @thm:shom-simplicial-singular, @def:shom-betti, @prop:shom-euler).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\partial_n$ | $C_n \to C_{n-1}$ sınır homomorfizması | @sec:shom-chain-complex |
| $Z_n(C)$, $B_n(C)$ | $n$ derecesindeki çevrimler ve sınırlar | @sec:shom-chain-complex |
| $H_n(C)$ | bir zincir kompleksinin $Z_n(C) / B_n(C)$ homolojisi | @sec:shom-chain-complex |
| $c_n$, $r_n$ | $C_n$'nin rankı ve $\partial_n$'nin rankı | @sec:shom-chain-complex |
| $\Delta^n$ | $\mathbb{R}^{n+1}$'deki standart $n$-simpleks | @sec:shom-simplicial |
| $\delta_i$ | $i$-inci $\Delta^{n-1} \to \Delta^n$ yüz dönüşümü | @sec:shom-simplicial |
| $[v_0, \ldots, v_n]$ | köşeleri bu sırayla $v_0, \ldots, v_n$ olan afin simpleks | @sec:shom-simplicial |
| $d_i$ | bir Delta kompleksinin $i$-inci yüz dönüşümü; bir tam sayı matrisinin $i$-inci değişmez çarpanı da | @sec:shom-simplicial |
| $\mathcal{K}$ | bir simpleksel kompleks | @sec:shom-simplicial |
| $C^\Delta_n(X)$, $H^\Delta_n(X)$ | bir Delta kompleksinin simpleksel zincirleri ve simpleksel homolojisi | @sec:shom-simplicial |
| $C_n(X)$, $H_n(X)$ | bir uzayın tekil zincirleri ve tekil homolojisi | @sec:shom-singular |
| $f_\sharp$ | bir $f$ dönüşümünün tekil zincirler üzerinde indüklediği zincir dönüşümü | @sec:shom-singular |
| $\varepsilon$ | $C_0(X) \to \mathbb{Z}$ genişletme dönüşümü | @sec:shom-singular |
| $\tilde{H}_n(X)$ | bir uzayın indirgenmiş homolojisi | @sec:shom-singular |
| $P$ | bir homotopinin prizma operatörü | @sec:shom-invariance |
| $h$ | $\pi_1(X, x_0) \to H_1(X)$ Hurewicz homomorfizması | @sec:shom-hurewicz |
| $b_n(X)$ | bir uzayın $n$-inci Betti sayısı | @sec:shom-comparison |
| $\chi(X)$ | sonlu bir Delta kompleksinin Euler karakteristiği | @sec:shom-comparison |

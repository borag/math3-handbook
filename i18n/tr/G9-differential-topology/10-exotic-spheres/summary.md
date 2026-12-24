---
title: Özet
source: content/G9-differential-topology/10-exotic-spheres/summary.md
source_hash: "97a04ae0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Egzotik küre, $S^n$'ye homeomorf olan ama difeomorf olmayan pürüzsüz bir manifolddur (@def:exot-exotic-sphere). $n \leq 3$ için böyle bir küre yoktur.
- $M_{h,j}$, $S^4$ üzerinde lifi $S^3$ olan bir demettir. İki yarısı, kuaterniyonlarla yazılan $v \mapsto u^hvu^j$ ile yapıştırılır (@def:exot-milnor-bundle). Bu demet ancak ve ancak $h + j = \pm 1$ ise bir homotopi küresidir (@prop:exot-homology-sphere) ve $M_{1,0} \cong S^7$ olur (@ex:exot-hopf).
- $h + j = 1$ için $\operatorname{Re}(v)/\sqrt{1 + |u|^2}$ fonksiyonunun iki kritik noktası vardır ve her ikisi de yozlaşmamıştır. Bu yüzden $M_{h,j}$, $S^7$'ye homeomorftur (@thm:exot-topological-sphere).
- Dışarıdan Pontryagin sınıflarını ve kapalı pürüzsüz 8-manifoldlar için $45\sigma = 7p_2 - p_1^2$ denklemini alırız (@thm:exot-pontryagin-facts). Bunlar $p_1(E_{h,j}) = 2(h - j)\iota$ eşitliğini verir (@prop:exot-p1-bundle).
- İki 8-manifold bir homoloji 7-küresi boyunca yapıştırılırsa, sonucun $\sigma$ ve $p_1^2$ değerleri birer farktır (@lem:exot-signature-gluing). Bu yüzden $7$ modülüne göre $\ell(M) = 2p_1^2[W] - \sigma(W)$ yalnızca yönlendirilmiş $M = \partial W$ manifolduna bağlıdır (@thm:exot-milnor-invariant).
- $k = h - j$ olmak üzere $\ell(M_{h,j}) = k^2 - 1$ olur. Bu değer $0$ değilse $M_{h,j}$ bir egzotik küredir (@thm:exot-seven-spheres). İlk örnek $M_{2,-1}$'dir; burada $p_2$'nin $81/7$ olması gerekirdi (@ex:exot-first-sphere).
- Borulama, iki disk demetini bir kare üzerinde, taban ile lifin yerlerini değiştirerek yapıştırır (@def:exot-plumbing). $TS^4$'ün disk demetinin $E_8$ boyunca sekiz kopyası, $p_1 = 0$ ve $\sigma = 8$ olan bir manifold verir ve bu manifoldun sınırı bir egzotik küredir (@prop:exot-e8-plumbing).
- $n \geq 3$ boyutlu yönlendirilmiş homotopi küreleri, h-kobordizm farkıyla, bağlantılı toplam işlemiyle değişmeli bir $\Theta_n$ grubu oluşturur. $n \geq 5$ için bu grubun elemanları difeomorfizma sınıflarıdır (@def:exot-theta, @thm:exot-group).
- $n \geq 6$ için her homotopi küresi bir $\Sigma_\varphi$ burulmuş küresidir. Bu küre ancak ve ancak $\varphi$ diskin bir difeomorfizmasına genişliyorsa standarttır (@prop:exot-twisted). Bu yüzden $S^6$'nın $D^7$'ye genişlemeyen difeomorfizmaları vardır (@cor:exot-diffeomorphism-s6).
- $\Theta_n$, $n \geq 4$ için sonludur. Bernoulli sayıları $bP_{4k}$ alt grubunun mertebesini verir (@thm:exot-kervaire-milnor). $7$ boyutunda grup $28$ mertebeli devirli bir gruptur ve $\mu$ onun elemanlarını birbirinden ayırır (@thm:exot-eells-kuiper). $28$ sınıfın $16$'sı $M_{h,1-h}$ demetleridir (@ex:exot-sixteen).
- Tek boyutlarda yalnızca $S^1$, $S^3$, $S^5$ ve $S^{61}$ kürelerinin bir tek pürüzsüz yapısı vardır (@thm:exot-wang-xu). $S^4$ için soru açıktır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E_{h,j}$ | $S^4$ üzerinde, yapıştırma dönüşümü $v \mapsto u^hvu^j$ olan vektör demeti | @sec:exot-bundles |
| $W_{h,j}$ | onun disk demeti, kompakt bir 8-manifold | @sec:exot-bundles |
| $M_{h,j}$ | $W_{h,j}$'nin sınırı, Milnor küre demeti | @sec:exot-bundles |
| $k$ | $h - j$ tek sayısı, $h + j = 1$ için | @sec:exot-bundles |
| $p_1$, $p_2$ | bir vektör demetinin ilk iki Pontryagin sınıfı | @sec:exot-invariant |
| $J$ | $H^4(W, \partial W)$ grubundan $H^4(W)$ grubuna izomorfizma | @sec:exot-invariant |
| $p_1^2[W]$ | bir tam sayı olarak $p_1(TW)$'nin karesi | @sec:exot-invariant |
| $\ell(M)$ | $7$ modülüne göre Milnor değişmezi | @sec:exot-invariant |
| $\Sigma_E$ | $E_8$ borulamasının sınırı | @sec:exot-plumbing |
| $\Theta_n$ | $n$ boyutlu homotopi küreleri grubu | @sec:exot-group |
| $\Sigma_\varphi$ | $\varphi$ difeomorfizmasıyla yapıştırılmış iki disk | @sec:exot-group |
| $bP_{n+1}$ | $\Theta_n$ içinde, paralelleştirilebilir bir manifoldu sınırlayan sınıflar | @sec:exot-table |
| $\mu(\Sigma)$ | Eells ve Kuiper'in sayısı | @sec:exot-table |

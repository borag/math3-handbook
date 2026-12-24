---
title: Özet
source: content/G5-algebraic-topology/01-homotopy/summary.md
source_hash: "f8ed7111"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir bölüm uzayı üzerindeki homotopiler, ilk uzay üzerinde yapıştırmaya uyan homotopilerden gelir (@cor:htpy-quotient-homotopy).
- Homotopi, bileşkeyle uyumlu bir denklik bağıntısıdır (@thm:htpy-equivalence-relation, @prop:htpy-composition) ve $S^n$'den çıkan bir dönüşüm, ancak ve ancak $D^{n+1}$'e genişletilebiliyorsa sıfıra homotoptur (@prop:htpy-nullhomotopic-extends).
- $\mathbb{R}^n \setminus \{ 0 \} \simeq S^{n-1}$ olur, Möbius şeridi $\simeq S^1$ olur ve büyük harfler üç homotopi tipine ayrılır (@prop:htpy-punctured-space, @ex:htpy-mobius, @ex:htpy-letters).
- Bir deformasyon retraksiyonu bir homotopi denkliği verir (@lem:htpy-deformation-equivalence). Delinmiş simit ve Klein şişesi $\simeq S^1 \vee S^1$ olur ve tarak uzayı sabit noktanın önemli olduğunu gösterir (@ex:htpy-punctured-torus, @prop:htpy-comb-no-retraction).
- Her dönüşüm, dönüşüm silindiri aracılığıyla bir homotopi denkliği ile ardından gelen bir içerme dönüşümünün bileşkesidir (@thm:htpy-mapping-cylinder). Koniler büzülebilirdir ve $S(S^n) \cong S^{n+1}$ olur (@prop:htpy-cone-contractible, @prop:htpy-suspension-sphere).
- Homotopi genişleme özelliği olan büzülebilir bir alt uzayı çökertmek bir homotopi denkliğidir (@thm:htpy-collapse). Bu yüzden bağlantılı bir çizge, $E - V + 1$ çemberin kama toplamıdır (@prop:htpy-graph-wedge).
- Vuruş noktalarını çıkarmak, sonlu bir $T_0$ uzayını çekirdeğine indirger. İki sonlu $T_0$ uzayı, ancak ve ancak çekirdekleri homeomorf ise aynı homotopi tipine sahiptir (@thm:htpy-stong, @alg:htpy-core).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I$ | birim aralık $[0, 1]$ | @sec:htpy-examples |
| $H_t$ | bir $H$ homotopisinin $x \mapsto H(x, t)$ dönüşümü | @sec:htpy-examples |
| $f \simeq g$ | $f$ ve $g$ dönüşümleri homotoptur | @sec:htpy-classes |
| $[X, Y]$ | $X$'ten $Y$'ye dönüşümlerin homotopi sınıflarının kümesi | @sec:htpy-classes |
| $X \simeq Y$ | $X$ ve $Y$ uzayları aynı homotopi tipine sahiptir | @sec:htpy-equivalence |
| $\Theta$ | teta çizgesi | @sec:htpy-retraction |
| $M_f$ | bir $f$ dönüşümünün dönüşüm silindiri | @sec:htpy-cylinder |
| $[x, s]$ | $M_f$ içinde $(x, s)$'den gelen nokta | @sec:htpy-cylinder |
| $C X$ | $X$ üzerinde koni | @sec:htpy-cylinder |
| $S X$ | $X$'in süspansiyonu | @sec:htpy-cylinder |
| $U_x$ | sonlu bir uzayın bir $x$ noktasını içeren en küçük açık küme | @sec:htpy-finite |
| $x \le y$ | sonlu bir uzayın sıralaması: $x \in U_y$ | @sec:htpy-finite |
| $\hat{U}_x$ | sonlu bir uzayda $x$'in altındaki noktalar | @sec:htpy-finite |
| $\hat{F}_x$ | sonlu bir uzayda $x$'in üstündeki noktalar | @sec:htpy-finite |
| $\mathcal{X}(K)$ | bir $K$ simpleksel kompleksinin yüz uzayı | @sec:htpy-finite |

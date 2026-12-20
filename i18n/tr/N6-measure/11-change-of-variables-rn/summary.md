---
title: Özet
source: content/N6-measure/11-change-of-variables-rn/summary.md
source_hash: "bd60afbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{R}^n$ üzerindeki bir doğrusal dönüşüm $T$, ölçülebilir kümeleri ölçülebilir kümelere taşır ve $m(T(E)) = |\det T| \, m(E)$ olur (@thm:cvar-linear). İspat, $T$'yi elemanter dönüşümlere ayırır. Dönmeler Lebesgue ölçüsünü korur (@prop:cvar-rotation).
- Bir $C^1$ dönüşümü $\varphi$ için küçük bir $Q(x, s)$ küpünün görüntüsünün ölçüsü en çok $(|\det D\varphi(x)| + \varepsilon) s^n$ olur (@prop:cvar-cube-image).
- Lipschitz dönüşümleri sıfır ölçülü kümeleri sıfır ölçülü kümelere taşır (@thm:cvar-lipschitz-null). Böylece $C^1$ dönüşümleri sıfır ölçülü kümeleri ve ölçülebilir kümeleri aynı türden kümelere taşır (@cor:cvar-c1-measurable). $\mathbb{R}^n$'den $\mathbb{R}^n$'ye bir $C^1$ dönüşümünün kritik değerleri sıfır ölçülü bir küme oluşturur (@thm:cvar-sard).
- Bir $C^1$ difeomorfizma olan $\varphi : U \to V$ için $m(\varphi(E)) = \int_E |\det D\varphi| \, dm$ olur. Her $f \ge 0$ ve her integrallenebilir $f$ için $\int_V f \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm$ eşitliği geçerlidir (@thm:cvar-change-of-variables). İspat, $E \mapsto m(\varphi(E))$ ölçüsünün türevini küçük küpler boyunca alır ve ters yöndeki eşitsizlik için ters dönüşümü kullanır.
- Küre üzerindeki yüzey ölçüsü $\sigma(A) = n \, m(C_A)$ olarak tanımlanır (@def:cvar-surface-measure). Her Borel $f \ge 0$ için $\int f \, dm = \int_0^\infty \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \, r^{n-1} \, dr$ olur ve $\sigma$ dönmeler altında değişmezdir (@thm:cvar-polar).
- Bir radyal fonksiyon $f(x) = f_0(|x|)$ için $\int f \, dm = n \omega_n \int_0^\infty f_0(r) r^{n-1} \, dr$ olur (@def:cvar-radial). Böylece $|x|^{-a}$ fonksiyonu $0$ yakınında ancak ve ancak $a < n$ ise, sonsuz yakınında ancak ve ancak $a > n$ ise integrallenebilirdir (@prop:cvar-power-integrable).
- Gauss integrali $\int e^{-|x|^2} \, dm = \pi^{n/2}$ eşitliğidir (@prop:cvar-gaussian). Radyal formülle birlikte kürenin alanı $\sigma(S^{n-1}) = n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$ ve yuvarın hacmi $\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$ bulunur (@prop:cvar-sphere-area, @alg:cvar-ball-volume). Alan $n = 7$ için en büyüktür. $\mathbb{R}^n$ içinde standart bir Gauss vektörünün uzunluğu neredeyse her zaman $\sqrt n$'ye $2$'den daha yakındır.
- $X$ rastgele vektörünün yoğunluğu $f$ ise $\varphi(X)$ vektörünün yoğunluğu $f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)|$ olur (@prop:cvar-density). Box-Muller yöntemi iki düzgün dağılımlı değeri iki bağımsız standart normal değere dönüştürür (@prop:cvar-box-muller).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\det D\varphi(x)$ | $\varphi$'nin $x$ noktasındaki Jacobi determinantı | @sec:cvar-cubes |
| $Q(x, s)$ | merkezi $x$ ve kenarı $s$ olan kapalı küp | @sec:cvar-cubes |
| $\lVert A \rVert$ | bir $A$ matrisinin operatör normu | @sec:cvar-cubes |
| $S^{n-1}$ | $\mathbb{R}^n$'nin birim küresi | @sec:cvar-polar |
| $\omega_n$ | $\mathbb{R}^n$'nin birim yuvarının hacmi | @sec:cvar-polar |
| $C_A$ | $0 < r < 1$ ve $\xi \in A$ olmak üzere $r\xi$ noktalarının konisi | @sec:cvar-polar |
| $\sigma$ | $S^{n-1}$ üzerindeki yüzey ölçüsü | @sec:cvar-polar |

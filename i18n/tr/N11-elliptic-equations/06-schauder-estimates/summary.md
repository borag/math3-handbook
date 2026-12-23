---
title: "Özet"
source: content/N11-elliptic-equations/06-schauder-estimates/summary.md
source_hash: "4dbf7c29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sürekli bir sağ taraf sürekli ikinci türevler vermez. $u = xy \sqrt{-\log r}$ için Laplasyen süreklidir ve $\partial_{12} u$ sınırlı değildir (@prop:esc-counterexample). Sürekli katsayılar da yetmez (@ex:esc-continuous-coefficient).
- $C^{m,\gamma}(\bar U)$ uzayları tamdır, her sınırlı dizinin daha küçük üsler için yakınsayan bir alt dizisi vardır ve $\nabla u$ ile $D^2 u$'yu $[D^2 u]_\gamma$ ve $\sup |u|$ denetler (@prop:esc-rules, @prop:esc-compact, @lem:esc-interpolation).
- Bir fonksiyon, ancak ve ancak bütün küçük yuvarlar için $J(u, B_r(x)) \le M^2 r^{n + 2\gamma}$ ise $\gamma > 0$ üssüyle Hölder süreklidir (@thm:esc-campanato). $\gamma = 0$ için $\log |x|$ fonksiyonu bir karşı örnektir.
- Sabit katsayılar için $J(\nabla v, B_r)$, $r^{n+2}$ gibi azalır (@lem:esc-decay). $b < n + 2$ ile $R^b$ büyüklüğündeki bir hata, ölçekler üzerinde yinelemeyle $r^b$ olur (@lem:esc-iteration).
- Katsayıları dondurma, $(A(x_0) - A) \nabla u$'yu sağ tarafa taşır (@eq:esc-frozen). $A, F \in C^{0,\gamma}$ ve $f \in L^\infty$ ile $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$ için bu, $u \in C^{1,\gamma}$ verir (@thm:esc-divergence).
- İç kestirim, $B_1$'de $Lu = f$ için $\lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2})} \le C (\sup |u| + \lVert f \rVert_{C^{0,\gamma}})$'dır (@thm:esc-interior). Bir yansıtma aynısını yarım yuvarlarda, bir örtü ise global kestirimi verir (@thm:esc-global). Sınır $C^{2,\gamma}$ sınıfından olmalıdır. $c \ge 0$ için $\sup |u|$ terimi atılabilir.
- $L_0$ ile $L_1$ arasındaki bütün operatörler için $\lVert x \rVert \le K \lVert L_t x \rVert$ ise ve $L_0$ örtense $L_1$ de örtendir (@thm:esc-continuity). Demek ki $c \ge 0$ ise ve $\partial U$, $C^\infty$ sınıfındansa $U$'da $Lu = f$, $\partial U$ üzerinde $u = G$'nin $C^{2,\gamma}(\bar U)$'da yalnız bir çözümü vardır (@thm:esc-solvability). Genel $c$ için bir alternatif vardır (@cor:esc-fredholm).
- $k$ türevi daha olan veriler, $k$ türevi daha olan bir çözüm verir (@thm:esc-higher). $f$ pürüzsüz olmak üzere $-\Delta u = f(u)$'nun sınırlı zayıf çözümleri pürüzsüzdür (@prop:esc-semilinear).
- İki yuvar üzerindeki integraller bir üssü ölçer (@alg:esc-oscillation) ve süreklilik yöntemi bilgisayarda, uzunluğu ızgaraya bağlı olmayan adımlarla çalışır (@alg:esc-continuation).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | ikinci mertebeden bir eliptik operatör | @sec:esc-interior |
| $\Lambda$ | bir operatörün katsayılarının bir Hölder uzayındaki normları için bir sınır | @sec:esc-interior |
| $C^{m,\gamma}(\bar U)$ | m türevi olan ve m mertebeli türevleri Hölder sürekli olan fonksiyonlar | @sec:esc-spaces |
| $[u]_\gamma$ | u'nun gamma üslü Hölder yarı normu | @sec:esc-spaces |
| $J(g, E)$ | g'nin ortalamasına uzaklığının karesinin E üzerindeki integrali, J(g, E) olarak | @sec:esc-campanato |
| $J_n(g, E)$ | g'nin, son birim vektörün bir katına uzaklığının karesinin E üzerindeki en küçük integrali, J_n(g, E) olarak | @sec:esc-boundary |
| $L_t$ | iki operatör arasındaki (1 - t) L_0 + t L_1 operatörü | @sec:esc-continuity |

---
title: "Özet"
source: content/N7-functional-analysis/03-bounded-operators/summary.md
source_hash: "425b65bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kitabın dört operatörü $V$ Volterra operatörü, telin $K$ operatörü, $S$ ve $S^*$ kaydırmaları ve $M_g$ çarpma operatörleridir (@sec:bop-examples). Bir $T_k$ integral operatörü, bir $k$ çekirdeğiyle çarpıp integral alır (@def:bop-integral-operator). $K f$, $u(0) = u(1) = 0$ koşuluyla $-u'' = f$ denklemini çözer.
- $X$ üzerinde $0$ olmayan bir fonksiyonel varsa $B(X, Y)$, ancak ve ancak $Y$ bir Banach uzayı ise bir Banach uzayıdır (@thm:bop-complete). $\lVert S \rVert = \lVert S^* \rVert = 1$ ve $\lVert M_g \rVert = \lVert g \rVert_\infty$ olur (@prop:bop-mult-norm). $L^2$ içindeki bir çekirdek, normu kendi normuyla (@prop:bop-kernel-bound), Schur testi ise ağırlıklarla (@prop:bop-schur) sınırlar. Test $\lVert V \rVert \le 2/\pi$ verir ve $\cos(\pi x/2)$ eşitliği verir (@ex:bop-volterra-norm). Test ayrıca $\pi$ sabitiyle Hilbert eşitsizliğini verir (@thm:bop-hilbert-inequality). Kuvvet yöntemi bir matrisin normunu hesaplar (@alg:bop-power).
- Tersinir bir operatöre yakın bir operatör tersinirdir. $\lVert V^n \rVert \le 1/n!$ olur (@prop:bop-volterra-powers), dolayısıyla $I - \lambda V$ her $\lambda$ için tersinirdir ve tersi, $I$ ile çekirdeği $\lambda e^{\lambda (x - y)}$ olan bir integral operatörünün toplamıdır (@thm:bop-volterra-inverse). @alg:bop-neumann bilgisayarda Neumann serisini toplar.
- $X^*$ duali, fonksiyonelin normuyla birlikte, sınırlı doğrusal fonksiyonellerin Banach uzayıdır (@def:bop-dual, @prop:bop-dual-complete). $c_0^* \cong \ell^1$, $(\ell^1)^* \cong \ell^\infty$ (@thm:bop-dual-ell1) ve $1 < p < \infty$ için $(\ell^p)^* \cong \ell^q$ olur (@thm:bop-dual-ellp). $c_0$ üzerindeki bir $\varphi_a$ fonksiyonelinin normuna yalnızca $a$'nın $0$ olmayan terimleri sonlu sayıda iken ulaşılır (@exr:bop-dual-c0-attain).
- $C(K)$'nin duali, toplam değişim normuyla işaretli Radon ölçülerinin uzayıdır (@sec:bop-measures). $C[a, b]$ üzerinde bir fonksiyonel bir Stieltjes integralidir ve normu, integratörün değişimidir (@ex:bop-variation). $C[0, 1]$'in duali ayrılabilir değildir.
- Sınırlı bir operatörün çekirdeği kapalıdır, görüntü kümesi ise kapalı olmak zorunda değildir. $V$'nin görüntü kümesi yoğundur ve kapalı değildir (@prop:bop-volterra-range), dolayısıyla $V f = u$ kötü konulmuştur. Bir Banach uzayı üzerinde alttan sınırlı bir operatörün görüntü kümesi kapalıdır (@thm:bop-closed-range).
- Bir izometrik izomorfizma, normu koruyan doğrusal birebir örten bir dönüşümdür (@def:bop-isometric-iso) ve $\ell^2 \cong L^2[0, 1]$ olur (@ex:bop-ell2-l2). Sonlu boyutta normu koruyan doğrusal bir dönüşüm örtendir; sağa kaydırma bunun $\ell^2$ içinde bozulduğunu gösterir (@prop:bop-shift-isometry). Bir Hilbert uzayı üzerindeki üniter bir operatör, uzaydan kendisi üzerine bir izometrik izomorfizmadır (@ex:bop-unitary).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B(X, Y)$ | $X$'ten $Y$'ye sınırlı doğrusal dönüşümlerin operatör normlu uzayı; $B(X) = B(X, X)$ | @sec:bop-examples |
| $T_k$ | çekirdeği $k$ olan integral operatörü | @sec:bop-examples |
| $V$ | Volterra operatörü, $V f(x)$, $f$'nin 0'dan $x$'e integralidir | @sec:bop-examples |
| $K$ | $L^2[0, 1]$ üzerinde telin operatörü, çekirdeği $\min(x, y) - xy$ | @sec:bop-examples |
| $S$ | bir dizi uzayı üzerinde sağa kaydırma | @sec:bop-examples |
| $S^*$ | bir dizi uzayı üzerinde sola kaydırma, $S$ sağa kaydırmasının eşlenik operatörü | @sec:bop-examples |
| $M_g$ | $L^2[0, 1]$ üzerinde $f \mapsto gf$ çarpma operatörü; $M$, $g(x) = x$ için $M_g$'dir | @sec:bop-examples |
| $X^*$ | bir $X$ normlu uzayının duali, $X$ üzerindeki sınırlı doğrusal fonksiyonellerin uzayı | @sec:bop-dual |
| $\varphi_b$ | bir dizi uzayı üzerinde $x \mapsto \sum_k b_k x_k$ fonksiyoneli | @sec:bop-dual |
| $X \cong Y$ | $X$ ve $Y$ izometrik izomorftur | @sec:bop-isometry |

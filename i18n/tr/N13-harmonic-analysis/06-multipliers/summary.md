---
title: "Özet"
source: content/N13-harmonic-analysis/06-multipliers/summary.md
source_hash: "03bd55b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sınırlı bir $m$, $\lVert T_m f \rVert_p \le C \lVert f \rVert_p$ ise $L^p$ üzerinde bir çarpandır. Normlar $p$ ve $p'$ için eşittir ve $p = 2$ için en küçüktür. $\xi$'nin doğrusal değişiklikleri altında değişmezler ve sınırlar limitlere geçer (@prop:hml-rules).
- $\mathcal{M}_1$ ölçülerin dönüşümlerinden oluşur (@prop:hml-one). $e^{i\xi^2}$ sembolü yalnızca $p = 2$ için bir çarpandır (@prop:hml-chirp).
- Yarı uzaylardaki, aralıklardaki ve çokgenlerdeki kesimlerin, büyüklüklerine ya da yerlerine bağlı olmayan sınırları vardır (@prop:hml-polygon). Doğru üzerinde sınırlı değişim yeter (@prop:hml-bounded-variation).
- $|m| \le A$ ise ve $m$'nin her dyadik aralık üzerindeki değişimi en çok $A$ ise $\lVert m \rVert_{\mathcal{M}_p} \le C_p A$'dır (@thm:hml-marcinkiewicz).
- $\mathbb{R}^n$'de $|\beta| \le [\frac n2] + 1$ için $|\partial^\beta m| \le A |\xi|^{-|\beta|}$ koşulu ya da bunun her oktav üzerindeki kareler ortalaması yeter (@thm:hml-mikhlin).
- $1 < p < \infty$ için $H^{k,p}$ ve $W^{k,p}$ uzayları eşittir ve $\partial_j^k$ türevleri bütün ötekileri denetler (@thm:hml-bessel-potential).
- Her değişkenin kendi ölçeği varsa doğru koşul, her değişkende mertebesi en çok bir olan türevler ve dyadik dikdörtgenlerdir (@thm:hml-product). Bu, ısı denklemi için olan sınırları verir (@eq:hml-heat-estimate).
- Tam sayılarda sürekli olan bir çarpan, simit üzerinde, normu daha büyük olmayan bir çarpan verir (@thm:hml-transference). Demek ki kareler üzerindeki Fourier toplamları $L^p$'de yakınsar (@cor:hml-square-sums).
- Kuvvet yöntemi $p$ çift sayı iken gerçek alt sınırlar verir (@prop:hml-lower-bound).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $T_m$ | sembolü $m$ olan operatör | @sec:hml-opening |
| $\mathcal{M}_p$ | $L^p$ üzerindeki çarpanların, normlarıyla birlikte, uzayı | @sec:hml-rules |
| $V(m)$ | $m$'nin doğru üzerindeki değişimi | @sec:hml-half-spaces |
| $J_s$ | sembolü $(1 + \lvert \xi \rvert^2)^{s/2}$ olan operatör | @sec:hml-derivatives |
| $H^{s,p}$ | $J_s u \in L^p$ olan $u$'ların Bessel potansiyel uzayı | @sec:hml-derivatives |
| $W^{k,p}$ | $k$ mertebesine kadar, $k$ de içinde, türevleri $L^p$'de olan fonksiyonlar | @sec:hml-derivatives |
| $\tilde T_m$ | simit üzerinde çarpanları $m(k)$ olan operatör | @sec:hml-transference |

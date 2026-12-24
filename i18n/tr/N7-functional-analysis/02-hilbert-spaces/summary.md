---
title: "Özet"
source: content/N7-functional-analysis/02-hilbert-spaces/summary.md
source_hash: "a3a57abc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{K}^n$, $\ell^2$, $L^2(\mu)$ ve $H_0^1$ uzayları Hilbert uzaylarıdır. $H_0^1$ içinde $|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$ olur (@prop:hilb-h01).
- Bir norm ancak ve ancak paralelkenar yasasını sağlıyorsa bir iç çarpımdan gelir (@thm:hilb-jordan-von-neumann). $p \ne 2$ için $\ell^p$'nin, $c_0$'ın ve $C[0, 1]$'in normları yasayı sağlamaz (@ex:hilb-law-fails).
- Her kapalı $M$ alt uzayı $H = M \oplus M^\perp$ verir ve $P_M x$, $M$'nin $x$'e en yakın noktasıdır (@thm:hilb-decomposition). Her alt uzay için $(M^\perp)^\perp = \overline M$ olur (@prop:hilb-perp-perp). Sonlu bir sistemde izdüşüm, normal denklemleri çözer (@alg:hilb-best).
- Riesz-Fréchet teoremi gereğince her sınırlı doğrusal fonksiyonel, tek bir $y$ için $f(x) = \langle y, x \rangle$ biçimindedir ve $\lVert f \rVert = \lVert y \rVert$ olur (@thm:hilb-riesz-frechet). $H_0^1$ üzerinde $a$'daki nokta değerinin vektörü $G_a$ çadırıdır (@ex:hilb-green).
- Bir tam ortonormal sistem $x = \sum \langle e_i, x \rangle e_i$ açılımını ve Parseval özdeşliğini verir (@thm:hilb-parseval). Her Hilbert uzayının böyle bir sistemi vardır (@prop:hilb-zorn) ve ayrılabilir olanı $\mathbb{K}^n$'nin ya da $\ell^2$'nin bir kopyasıdır (@thm:hilb-separable).
- Legendre polinomları, $e^{i n x}$ fonksiyonları ve Haar fonksiyonları tam sistemler oluşturur (@prop:hilb-legendre, @thm:hilb-trig-complete, @prop:hilb-haar-complete). $x$ için Parseval özdeşliği $\sum 1/n^2 = \pi^2/6$ verir (@prop:hilb-basel).
- Lax-Milgram teoremi gereğince $u(0) = u(1) = 0$ koşuluyla $-u'' + u = f$ probleminin $H_0^1$ içinde tek bir zayıf çözümü vardır (@thm:hilb-lax-milgram). Galerkin hatası, en iyi hatanın en çok $C / \alpha$ katıdır (@prop:hilb-galerkin).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H_0^1$ | $[0, 1]$ üzerinde $f' \in L^2$ olan ve $f(0) = f(1) = 0$ koşulunu sağlayan mutlak sürekli $f$ fonksiyonlarının uzayı, türevlerin iç çarpımıyla | @sec:hilb-examples |
| $M^\perp$ | bir $M$ alt uzayının ortogonal tümleyeni, $M$'nin her vektörüne ortogonal olan vektörlerin kümesi | @sec:hilb-projection |
| $P_M$ | kapalı bir $M$ alt uzayı üzerine ortogonal izdüşüm; $x$'i $M$ içindeki en yakın noktasına gönderir | @sec:hilb-projection |
| $P_n$ | $n$ dereceli Legendre polinomu, $P_n(1) = 1$ | @sec:hilb-orthonormal |
| $\psi_{j,k}$ | $j$ düzeyindeki ve $k$ konumundaki Haar fonksiyonu; $[k 2^{-j}, (k + 1) 2^{-j})$ aralığının iki yarısında $2^{j/2}$ ve $-2^{j/2}$ değerlerini alır | @sec:hilb-fourier |

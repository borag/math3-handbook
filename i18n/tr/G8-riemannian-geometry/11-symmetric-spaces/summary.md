---
title: "Özet"
source: content/G8-riemannian-geometry/11-symmetric-spaces/summary.md
source_hash: "66421aaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir simetrik uzayın her $p$ noktasında, türevi $-1$ olan bir $s_p$ izometrisi vardır. Tamdır ve homojendir (@thm:rsym-homogeneous). $s_{\gamma(t/2)}s_{\gamma(0)}$ transveksiyonları $\gamma$ boyunca paralel taşımayı gerçekleştirir (@prop:rsym-transvection).
- Koşulun yerel biçimi $\nabla R = 0$'dır (@thm:rsym-parallel-curvature). $M$ tam ve basit bağlantılı ise yerel biçim yeter (@thm:rsym-global). $L(5, 1)$ mercek uzayı yalnızca yerel simetriktir (@ex:rsym-lens).
- Bir involüsyonu ve kompakt bir $K$ alt grubu olan bir Lie grubu bir $G/K$ simetrik uzayı verir (@thm:rsym-pair) ve her simetrik uzay bu biçimdedir (@prop:rsym-converse).
- $\mathfrak{p}$ üzerinde $R(X, Y)Z = -[[X, Y], Z]$'dir ve $o$'dan çıkan jeodezikler $\exp(tX)o$'dur (@thm:rsym-curvature). Lie üçlü sistemleri, tamamen jeodezik altmanifoldların teğet uzaylarıdır (@prop:rsym-triple).
- Kompakt tipin eğriliği $\ge 0$ ve $\pi_1$'i sonludur; kompakt olmayan tip bir Hadamard manifoldudur (@thm:rsym-types). Dualite eğriliğin işaretini değiştirir (@prop:rsym-dual). Basit bağlantılı bir simetrik uzay, üç tipin bir çarpımıdır (@prop:rsym-splitting).
- $\mathcal{P}_n$'de uzaklık $|\log(A^{-1/2}BA^{-1/2})|$, jeodezik ise $A^{1/2}(A^{-1/2}BA^{-1/2})^tA^{1/2}$'dir (@thm:rsym-spd). Determinantı $1$ olan parça $\mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$'dir (@prop:rsym-spd-one).
- $o$'dan geçen düz altmanifoldlar, $\mathfrak{p}$'nin değişmeli alt uzaylarıdır (@lem:rsym-flats). Bütün maksimal düz altmanifoldlar birbirine benzer ve her jeodezik bunlardan birinin içindedir (@thm:rsym-maximal-flats). $\mathcal{P}_n^1$ için bu, spektral teoremdir.
- $\mathrm{SL}(n, \mathbb{R})$'nin her kompakt alt grubu, $\mathrm{SO}(n)$'nin bir alt grubuna eşleniktir (@cor:rsym-maximal-compact).
- Bir Hadamard manifoldunun noktalarının tek bir $c$ kütle merkezi vardır ve $d(x, c) \le |\operatorname{grad} f(x)|$'tir (@prop:rsym-mean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $s_p$ | $p$'deki simetri | @sec:rsym-definition |
| $\tau_t$ | bir jeodezik boyunca $t$ kadar transveksiyon | @sec:rsym-definition |
| $\mathfrak{k}$ | bir $(G, K)$ simetrik çiftinin $K$ alt grubunun Lie cebiri | @sec:rsym-pairs |
| $\mathfrak{p}$ | bir simetrik çiftin involüsyonunun $-1$ özdeğerine ait özuzayı | @sec:rsym-pairs |
| $X^*$ | $X \in \mathfrak{g}$'nin Killing alanı | @sec:rsym-curvature |
| $\mathfrak{g}^*$ | dual çiftin $\mathfrak{k} \oplus i\mathfrak{p}$ Lie cebiri | @sec:rsym-duality |
| $\mathcal{P}_n$, $\mathcal{P}_n^1$ | pozitif tanımlı matrisler ve bunlardan determinantı $1$ olanlar | @sec:rsym-spd |
| $\mathfrak{a}$ | $\mathfrak{p}$'nin maksimal değişmeli bir alt uzayı | @sec:rsym-rank |

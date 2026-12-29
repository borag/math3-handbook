---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/summary.md
source_hash: "5e5ffd44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bernstein polinomları $\lVert B_n f - f \rVert \le \frac32 \omega(f, n^{-1/2})$'yi sağlar (@thm:jkbn-popoviciu). Pürüzsüz $f$ için hata yaklaşık $\frac{x(1-x)}{2n} f''(x)$'tir (@thm:jkbn-voronovskaya).
- $\omega_2(f, \delta)$ ikinci modülü en çok $2 \omega(f, \delta)$'dır. Zygmund sınıfını $\omega_2(f, h) \le Ch$ koşulu verir. Bu sınıf Lipschitz fonksiyonlarını, ayrıca hiçbir noktada türevi olmayan bazı fonksiyonları içerir (@ex:jkbn-lacunary).
- Favard: $E_n^*(f) \le \frac{\pi}{2(n+1)} \lVert f' \rVert$'dür; bir üçgen dalga için eşitlik vardır. Ayrıca $E_n^*(f) \le \frac{\pi}{2(n+1)} E_n^*(f')$'dür (@thm:jkbn-favard).
- Jackson: $E_n^*(f) \le 2 \omega(f, \frac{\pi}{2(n+1)})$'dir ve aynı sınır $[-1, 1]$ üzerinde $E_n(f)$ için de geçerlidir (@thm:jkbn-jackson, @cor:jkbn-jackson-interval). $r$ türevle hız $n^{-r}$'dir (@thm:jkbn-smooth, @thm:jkbn-smooth-interval).
- M. Riesz: $T'(t)$, $T$'nin $2n$ değerinin, mutlak değerlerinin toplamı $n$ olan ağırlıklarla toplamıdır (@thm:jkbn-riesz). Demek ki $\lVert T' \rVert \le n \lVert T \rVert$'dir (@thm:jkbn-bernstein).
- $[-1, 1]$ üzerinde: içeride $|p'(x)| \le \frac{n}{\sqrt{1 - x^2}} \lVert p \rVert$, uçlara kadar $\lVert p' \rVert \le n^2 \lVert p \rVert$'dir (@cor:jkbn-bernstein-interval, @thm:jkbn-markov).
- $0 < \alpha < 1$ için $E_n^*(f) = O(n^{-\alpha})$, ancak ve ancak $f$, $\alpha$ üssüyle Hölder sürekli ise geçerlidir. $\alpha = 1$ için koşul Zygmund sınıfıdır (@thm:jkbn-inverse). Türevler üssü sayıları kadar kaydırır (@cor:jkbn-inverse-smooth).
- Bir aralıkta hız $f(\cos \theta)$'ya aittir (@ex:jkbn-square-root).
- $E_n(f)$, $\rho$'nun istenildiği kadar az değişmesi farkıyla, ancak ve ancak $f$, $\rho$'nun elipsinin içinde holomorf ise $\rho^{-n}$ gibi azalır (@thm:jkbn-analytic, @thm:jkbn-analytic-converse).
- Fejér ortalamalarının hatası yalnızca sabitler için $o(\frac1n)$'dir (@prop:jkbn-saturation). En iyi hatalar istenildiği kadar yavaş azalabilir (@thm:jkbn-lethargy).
- $\frac{1}{4\pi(n+1)} \le E_n(|x|) \le \frac{\pi}{2(n+1)}$ (@prop:jkbn-absolute). $n E_n(|x|)$ çarpımları $\beta = 0.28017$ Bernstein sabitine yakınsar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B_n f$, $b_{n,k}$ | $f$'nin Bernstein polinomu ve ağırlıkları | @sec:jkbn-opening |
| $\omega(f, \delta)$ | süreklilik modülü | @sec:jkbn-opening |
| $\omega_2(f, \delta)$ | ikinci süreklilik modülü | @sec:jkbn-moduli |
| $f_h$ | $f$'nin $h$ uzunluğu üzerindeki Steklov ortalaması; ortalamanın ortalaması $f_{hh}$'dir | @sec:jkbn-moduli |
| $\mathcal{T}_n$ | derecesi en çok $n$ olan gerçek trigonometrik polinomlar | @sec:jkbn-jackson |
| $E_n^*(f)$, $E_n(f)$ | $f$'nin çember üzerinde $\mathcal{T}_n$'ye ve $[-1, 1]$ üzerinde $\mathcal{P}_n$'ye uzaklığı | @sec:jkbn-jackson |
| $B$, $\tau$ | $(0, 2\pi)$ üzerinde $\frac{\pi - t}{2}$ çekirdeği ve ona $\mathcal{T}_n$ içindeki yaklaşım | @sec:jkbn-jackson |
| $K_r$ | Favard, Akhiezer ve Krein'in en iyi sabitleri | @sec:jkbn-smooth |
| $t_k$, $w_k$ | M. Riesz formülündeki noktalar ve ağırlıklar | @sec:jkbn-inequalities |
| $S_k$, $P_k$ | $2^k$. dereceden en iyi yaklaşımlar ve farkları | @sec:jkbn-inverse |
| $D_\rho$ | odakları $\pm 1$ ve yarı eksenleri $\frac12(\rho \pm \frac1\rho)$ olan elipsin içi | @sec:jkbn-analytic |
| $\sigma_n f$, $F_n$ | Fejér ortalaması ve Fejér çekirdeği | @sec:jkbn-saturation |
| $\beta$ | Bernstein sabiti, $n E_n(\lvert x \rvert)$'in limiti | @sec:jkbn-absolute-value |

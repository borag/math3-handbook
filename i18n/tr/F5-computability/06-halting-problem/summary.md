---
title: Özet
source: content/F5-computability/06-halting-problem/summary.md
source_hash: "55771278"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hesaplanabilir bir $f$ fonksiyonunun indisi, $\varphi^{(k)}_e = f$ olacak şekilde bir $e$ sayısıdır. $W_e$ ise $\varphi_e$'nin tanım kümesidir (@def:halt-index, @fig:halt-numbering). Dolgu lemması, $\varphi_{\operatorname{pad}(e)} = \varphi_e$ ve $\operatorname{pad}(e) > e$ olan ilkel özyinelemeli bir $\operatorname{pad}$ fonksiyonu verir. Bu yüzden her hesaplanabilir fonksiyonun sonsuz sayıda indisi vardır (@prop:halt-padding).
- $\Phi_k(e, x) \simeq \varphi^{(k)}_e(x)$ evrensel fonksiyonu hesaplanabilirdir (@def:halt-universal, @thm:halt-universal). Yorumlayıcı yazmaçları $G = 2^{R_0} 3^{R_1} 5^{R_2} \cdots$ sayısında tutar ve çalışmanın her adımı için bir tur yapar (@alg:halt-universal, @fig:halt-universal, @fig:halt-universal-trace).
- s-m-n teoremi: ilkel özyinelemeli bir $s^m_n$ fonksiyonu, bir programın ilk $m$ girdisini sabitler: $\varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y)$ (@thm:halt-smn, @alg:halt-smn, @fig:halt-smn).
- $K = \{ e : \varphi_e(e) \downarrow \}$ durma kümesi karar verilebilir değildir; bunu köşegen yöntemi gösterir. $K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}$ kümesi de karar verilebilir değildir; bunu cildin ilk indirgemesi gösterir (@def:halt-halting-set, @thm:halt-halting, @prop:halt-pairs, @fig:halt-opening, @fig:halt-diagonal).
- $K$ üzerindeki çalışma sürelerini sınırlayan tam bir hesaplanabilir fonksiyon yoktur (@prop:halt-time-bound). Meşgul kunduz fonksiyonu $\Sigma$, er ya da geç her tam hesaplanabilir fonksiyonu aşar (@thm:halt-busy-beaver, @fig:halt-busy-beaver). Bazı kısmi hesaplanabilir fonksiyonların tam bir hesaplanabilir genişlemesi yoktur (@thm:halt-no-extension).
- Dönüşümlü yürütme bütün hesaplamaları sırayla çalıştırır. Bu yüzden hiçbir program $K$'ya karar vermese de bir program $W_e$'yi ve $K$'yı listeler (@alg:halt-dovetail, @prop:halt-dovetail, @fig:halt-dovetail).
- Derleyiciler ve ispat asistanları bazı programları kabul eder, geri kalanını reddeder ya da açık bırakır. Collatz problemi açık durma sorularından biridir (@fig:halt-collatz).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W_e$ | $\varphi_e$'nin tanım kümesi, $P_e$'nin durduğu girdilerin kümesi | @sec:halt-indices |
| $\operatorname{pad}(e)$ | $P_e$'nin ardına bir $\mathrm{halt}$ eklenmiş programın numarası, aynı fonksiyonun bir indisi | @sec:halt-indices |
| $\Phi_k(e, x)$ | $k$ argümanlı evrensel fonksiyon, $\varphi^{(k)}_e(x)$ | @sec:halt-universal |
| $\Phi(e, x)$ | tek argümanlı evrensel fonksiyon, $\Phi_1(e, x)$ | @sec:halt-universal |
| $s^m_n(e, a)$ | ilk $m$ girdisi $a$'ya sabitlenmiş $P_e$'nin numarası | @sec:halt-smn |
| $K$ | durma kümesi, $\varphi_e(e)$ tanımlı olan $e$ sayıları | @sec:halt-halting |
| $K_0$ | ikililer için durma kümesi, $\varphi_e(x)$ tanımlı olan $\pi(e, x)$ sayıları | @sec:halt-halting |

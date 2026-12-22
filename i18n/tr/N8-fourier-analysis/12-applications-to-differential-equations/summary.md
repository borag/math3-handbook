---
title: "Özet"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/summary.md
source_hash: "e7780ae6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $x$'e göre dönüşüm, sabit katsayılı bir denklemi, her frekans için $t$'ye göre bir adi denkleme çevirir. Geriye doğru işleyen bir çözümle test etmek tekliği ispatlar (@lem:fpde-product).
- $K_t * f$, her $f \in \mathcal{S}'(\mathbb{R}^n)$ için ısı denklemini çözer ve $f$'ye, $f$'ye uyan anlamda yakınsar, ama $L^\infty$ normunda yakınsamaz (@thm:fpde-heat). $t > 0$ için pürüzsüzdür (@cor:fpde-heat-smoothing) ve polinom hızıyla büyüyen çözümler arasında biriciktir (@prop:fpde-heat-uniqueness).
- Dalga denkleminin çarpanları $\cos(2\pi t|\xi|)$ ve $\frac{\sin(2\pi t|\xi|)}{2\pi|\xi|}$'dir (@thm:fpde-wave). $n = 1$ için bu, d'Alembert formülüdür (@prop:fpde-dalembert). Enerji sabittir (@prop:fpde-wave-energy).
- $P_y * f$, yarı düzlem üzerinde sınır değerleri sınırlı sürekli $f$ olan yegâne sınırlı harmonik fonksiyondur (@thm:fpde-half-plane). Eşleniğinin sınır değerleri $Hf$'dir (@prop:fpde-conjugate).
- Yavaş artan bir Fourier çarpanı $\mathcal{S}'$ üzerinde, sınırlı bir çarpan ise $L^2$ üzerinde etki eder (@def:fpde-multiplier). $u - \Delta u = f$ için çözümün $f$'den iki fazla türevi vardır (@thm:fpde-elliptic).
- Serbest Schrödinger denklemi her $H^s$ normunu korur (@thm:fpde-schrodinger), oysa $|u| \le (4\pi|t|)^{-n/2} \lVert f \rVert_1$'dir (@prop:fpde-dispersion).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K_t$ | bütün uzaydaki ısı çekirdeği | @sec:fpde-heat |
| $C_t$ | dalga denkleminde konumun çarpanı | @sec:fpde-wave |
| $S_t$ | dalga denkleminde hızın çarpanı | @sec:fpde-wave |
| $E(t)$ | bir dalganın $t$ anındaki enerjisi | @sec:fpde-wave |
| $P_y$ | yarı düzlem için Poisson çekirdeği | @sec:fpde-half-plane |
| $\tilde P_y$ | yarı düzlem için eşlenik çekirdek | @sec:fpde-half-plane |
| $T_m$ | $m$ çarpanlı operatör | @sec:fpde-multipliers |
| $h_t$ | serbest Schrödinger denkleminin çarpanı | @sec:fpde-schrodinger |
| $g_z$ | karmaşık bir $z$ zamanındaki ısı çekirdeği | @sec:fpde-schrodinger |

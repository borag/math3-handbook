---
title: Özet
source: content/P7-mathematical-statistics/12-convolution-theorem/summary.md
source_hash: "98e26b4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hodges kestiricisi limitte bir noktada ortalamadan daha iyidir, ama en büyük riski ortalamanınkinin en az $\frac12(\sqrt n + 1)$ katıdır (@prop:cvlm-hodges).
- Bir kestiricinin ölçeklenmiş hatasının limit dağılımı bütün $\theta_0 + h/\sqrt n$'ler altında aynıysa kestirici düzenlidir (@def:cvlm-regular). Asimptotik doğrusal bir kestirici ancak ve ancak $E_{\theta_0} [a \, s^{\mathsf T}] = \dot\psi$ ise düzenlidir (@prop:cvlm-linear-regular).
- Düzenli bir kestiricinin limit dağılımı, $\Sigma = \dot\psi I^{-1} \dot\psi^{\mathsf T}$ ile $N(0, \Sigma) * M$'dir (@thm:cvlm-convolution). Demek ki kovaryansı en az $\Sigma$'dır (@cor:cvlm-covariance).
- Bağımsız gürültü, ortalaması $0$ olan normal bir vektörün çanak biçimli bir kaybının ortalamasını hiçbir zaman azaltmaz (@lem:cvlm-anderson). İspat, integraller için bir eşitsizlik kullanır (@lem:cvlm-prekopa-leindler).
- $N(h, I^{-1})$'den tek bir gözlem için minimaks risk, $Z \sim N(0, \Sigma)$ ile $E \, \ell(Z)$'dir (@thm:cvlm-gaussian-minimax).
- Her kestirici dizisi için $\theta_0$ yakınındaki en büyük limit riski en az $E \, \ell(Z)$'dir (@thm:cvlm-minimax).
- Bir kestirici ancak ve ancak $a = \dot\psi I^{-1} s$ ile asimptotik doğrusalsa asimptotik etkindir (@thm:cvlm-best-regular). Olabilirlik denkleminin tutarlı bir sıfırı, klasik koşullar altında böyledir (@thm:cvlm-mle-efficient).
- Bir noktada $0$'a giden bir riskin, o noktanın yakınında sınırsız bir bedeli vardır (@prop:cvlm-price).
- Biçimi bilinmeyen bir dağılımın ortalaması için sınır varyanstır (@thm:cvlm-mean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_n$ | $\sqrt n \, (T_n - \psi(\theta_0))$ | @sec:cvlm-regular |
| $E_{n,h}$ | $\theta_0 + h/\sqrt n$ altındaki ortalama | @sec:cvlm-regular |
| $\Sigma$ | $\dot\psi I^{-1} \dot\psi^{\mathsf T}$ | @sec:cvlm-convolution |
| $L_1 * L_2$ | iki dağılımın evrişimi | @sec:cvlm-convolution |
| $V_\tau$ | sonsal dağılımın kovaryansı | @sec:cvlm-gaussian-minimax |
| $\Lambda(h)$ | $h$'nin $0$'a karşı olabilirlik oranlarının limiti | @sec:cvlm-local-minimax |
| $\ell_\varepsilon$ | $\ell$'nin alt zarfı | @sec:cvlm-local-minimax |
| $\tilde s_1$ | etkin skor | @sec:cvlm-efficient |
| $P_{t,g}$ | $(1 + tg) \, dP$ dağılımı | @sec:cvlm-beyond |

---
title: "Özet"
source: content/P4-stochastic-processes/06-chains-queues/summary.md
source_hash: "4d170740"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sayılabilir bir küme üzerindeki sürekli zamanlı bir zincir, sıçrama zincirinden ve üstel saatlerden kurulur. Minimal zincir $\zeta$ patlama zamanında durur, dolayısıyla geçiş matrislerinin satır toplamları $1$'in altında olabilir (@def:ctq-explosion-time, @def:ctq-minimal-chain, @lem:ctq-markov).
- Zincir ancak ve ancak sıçrama zinciri boyunca ortalama kalma sürelerinin toplamı sonluysa patlar. Sınırlı hızlar, kalıcı bir sıçrama zinciri ya da bir sürüklenme koşulu bunu dışlar (@thm:ctq-explosion, @prop:ctq-nonexplosion, @exr:ctq-explosion-drift).
- $P_t$ matrisleri, ilk sıçrama yoluyla geri denklemin, son sıçrama yoluyla da ileri denklemin negatif olmayan minimal çözümüdür. Patlama yokken bunlar, satır toplamları en çok $1$ olan biricik çözümdür (@thm:ctq-backward, @prop:ctq-forward, @prop:ctq-uniqueness).
- Sınırlı hızlar için $P_t$, tek bir stokastik matrisin kuvvetlerinin bir Poisson karışımıdır (@prop:ctq-uniformization).
- Kalıcılık yalnızca sıçrama zincirine bağlıdır. Patlamasız indirgenemez bir zincir ancak ve ancak $\pi Q = 0$'ın bir dağılım olan bir çözümü varsa pozitif kalıcıdır ve o zaman $\pi(x) = 1/(q(x) m_x)$'tir. Patlamalı bir zincir için böyle bir dağılım hiçbir şey ispatlamaz (@prop:ctq-recurrence, @thm:ctq-invariant, @ex:ctq-false-law).
- Pozitif kalıcı bir zincir için, bir aperiyodiklik koşulu olmadan, zaman oranları $\pi(x)$'e ve $t$ anındaki dağılım $\pi$'ye yakınsar (@thm:ctq-ergodic).
- M/M/c kuyruğunun $\rho < 1$ için bir durağan dağılımı vardır. Erlang formülü bekleyen müşterilerin oranını verir (@prop:ctq-mmc, @prop:ctq-erlang-c).
- Ters çevrilmiş durağan zincir, hızları $\pi(y) q(y, x) / \pi(x)$ olan bir zincirdir. Dolayısıyla durağan bir M/M/c kuyruğunun ayrılışları bir Poisson süreci oluşturur (@prop:ctq-reversal, @thm:ctq-burke).
- Her istasyonun kendi trafiğine hizmet verebildiği açık bir Jackson ağında durağan dağılım, M/M/c kuyruklarının dağılımlarının bir çarpımıdır (@prop:ctq-jackson).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $q(x, y)$, $q(x)$ | $x$'ten $y$'ye sıçramaların hızı ve $x$'ten ayrılma hızı | @sec:ctq-construction |
| $\Pi$, $Y_n$ | sıçrama matrisi ve sıçrama zinciri | @sec:ctq-construction |
| $S_n$, $J_n$ | kalma süreleri ve sıçrama zamanları | @sec:ctq-construction |
| $\zeta$ | patlama zamanı | @sec:ctq-explosion-time |
| $\partial$ | $S$'nin dışında, minimal zincirin $\zeta$'dan sonra bulunduğu nokta | @sec:ctq-explosion-time |
| $P_t$ | minimal zincirin $t$ anındaki geçiş matrisi | @sec:ctq-explosion-time |
| $R$ | sıçrama zinciri boyunca ortalama kalma sürelerinin toplamı; Kısım 6.8'de yönlendirme matrisi | @sec:ctq-explosion |
| $N_t$ | Yule süreci | @sec:ctq-markov |
| $\theta$, $K$ | hızların bir sınırı ve $I + Q/\theta$ matrisi | @sec:ctq-uniformization |
| $H_x$, $m_x$ | $x$'e ilk dönüş zamanı ve ortalaması | @sec:ctq-return |
| $\lambda_x$ | $x$'e dönüşten önce her durumda geçirilen ortalama süreler | @sec:ctq-return |
| $\lambda$, $\mu$, $c$ | varış hızı, hizmet hızı ve sunucu sayısı | @sec:ctq-mmc |
| $a$, $\rho$ | $\lambda/\mu$ sunulan yükü ve bir sunucunun $a/c$ yükü | @sec:ctq-mmc |
| $C(c, a)$ | Erlang'ın bekleme olasılığı | @sec:ctq-erlang |
| $\hat Q$, $\hat X$ | ters Q-matrisi ve ters zincir | @sec:ctq-reversal |
| $\alpha_i$, $\lambda_i$, $r_{ij}$ | bir ağın dış hızı, toplam hızı ve yönlendirme olasılıkları | @sec:ctq-jackson |

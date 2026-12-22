---
title: "Özet"
source: content/P4-stochastic-processes/07-renewal-theory/summary.md
source_hash: "91bab58c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir yenileme sürecinin, ortalaması $\mu$ olan, bağımsız ve aynı dağılımlı pozitif boşlukları vardır. Sayısı hemen hemen kesin olarak $N_t / t \to 1/\mu$'yü sağlar ve $U(t) = \mathbb{E}[N_t]$ yenileme fonksiyonu sonludur (@def:renw-process, @prop:renw-finite).
- $t$'den sonraki ilk yenilemede Wald özdeşliği, ortalama sayıyı ortalama beklemeye bağlar: $U(t) = \frac t\mu - 1 + \frac{\mathbb{E}[R_t]}{\mu}$ (@eq:renw-count-residual). Bu, $U(t)/t \to 1/\mu$ verir (@thm:renw-elementary).
- İlk boşluğa göre koşullamak bir yenileme denklemi verir. Onun yerel sınırlı biricik çözümü $Z(t) = \mathbb{E}[\sum_{n \le N_t} z(t - S_n)]$'dir (@prop:renw-equation).
- Aritmetik olmayan dağılımlar için, başlangıçtan uzakta uzunluğu $h$ olan bir pencere ortalama $h/\mu$ yenileme içerir (@thm:renw-blackwell).
- Dağılım aritmetik değilse ve $z$ doğrudan Riemann integrallenebilirse, çözüm $\frac1\mu \int_0^\infty z(s) \, ds$'ye yakınsar (@thm:renw-key).
- Aritmetik olmayan bir dağılım için, geç bir $t$ anını kapsayan boşluğun limitte büyüklük yanlı dağılımı vardır ve $t$ onun içinde düzgün dağılımlıdır. Ortalama kalan ömür $\mathbb{E}[X^2]/(2\mu)$'ye yakınsar (@prop:renw-age-limit).
- Birim zaman başına uzun vadeli bir ödül, tek bir döngünün ortalama ödülünün tek bir döngünün ortalama uzunluğuna oranıdır (@thm:renw-reward, @prop:renw-regenerative).
- Tekrar tekrar boşalan bir kuyrukta, hizmet sırası ne olursa olsun, $L = \lambda W$'dir (@thm:renw-little). M/G/1 kuyruğunda $L = \rho + \frac{\lambda^2 \mathbb{E}[B^2]}{2(1 - \rho)}$'dur, dolayısıyla düzensiz hizmetler daha uzun bir sıra oluşturur (@prop:renw-pollaczek-khinchine).
- Bir zincir için gezintiler üzerindeki toplamlar bağımsız ve aynı dağılımlıdır ve bu bir merkezî limit teoremi verir. Varyansı, tek bir blok toplamının karesinin ortalamasının ortalama dönüş zamanına oranıdır (@thm:renw-chain-clt). İki durum için $\pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda}$'dır (@eq:renw-two-state-variance).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu$ | ortalama boşluk | @sec:renw-process |
| $S_n$ | yenileme zamanları | @sec:renw-process |
| $N_t$ | $t$'ye kadarki yenilemelerin sayısı | @sec:renw-process |
| $U(t)$ | $\mathbb{E}[N_t]$ yenileme fonksiyonu | @sec:renw-process |
| $u_n$ | $n$'nin bir yenileme zamanı olma olasılığı | @sec:renw-key |
| $A_t, R_t$ | $t$ anındaki yaş ve kalan ömür | @sec:renw-age |
| $L_t$ | $t$'yi kapsayan boşluğun uzunluğu | @sec:renw-age |
| $Q_t$ | kendini yenileyen bir süreç ya da bir sistemdeki sayı | @sec:renw-reward |
| $L, W$ | bir sistemdeki ortalama sayı ve orada geçirilen ortalama süre | @sec:renw-queues |
| $\lambda, \rho$ | bir kuyruğun varış hızı ve yükü | @sec:renw-queues |

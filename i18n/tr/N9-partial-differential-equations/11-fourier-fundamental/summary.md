---
title: "Özet"
source: content/N9-partial-differential-equations/11-fourier-fundamental/summary.md
source_hash: "7bf044e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Dönüşüm $P(\partial)u = f$'yi, $P(2\pi i\xi)$ sembolüne bölmeye çevirir. Engeller, sembolün gerçek sıfırları ve büyüyen çözümlerdir (@sec:pfs-opening).
- $t > 0$ için ısı çekirdeği, $t \le 0$ için $0$, $\partial_t - \Delta$'nın bir ileri temel çözümüdür (@prop:pfs-heat). Başka ılımlı ileri temel çözüm yoktur, ama başka ileri temel çözümler vardır.
- $n = 1, 2, 3$ için dalga çekirdekleri sabit bir yoğunluk, kenarı sonsuz olan bir yoğunluk ve bir küredir. Dönüşümleri aynıdır (@thm:pfs-wave). $\Box$'ın $W$'den başka ileri temel çözümü yoktur (@prop:pfs-forward).
- $n \ge 3$ için ısı çekirdeğinin bütün zamanlar üzerinden integrali, $-\Delta\Phi = \delta$ olan $\Phi$'dir (@prop:pfs-laplace).
- $\frac{e^{ik|x|}}{4\pi|x|}$, $\mathbb{R}^3$ üzerinde $-\Delta - k^2$'nin bir temel çözümüdür. Sommerfeld koşulu dışa giden çözümü seçer, başkasını seçmez (@prop:pfs-helmholtz).
- $P \ne 0$ olan her $P(\partial)$'nin, açık bir formülle verilen bir temel çözümü vardır (@thm:pfs-malgrange).
- $P(\partial)$ ancak ve ancak $0$'dan uzakta pürüzsüz olan bir temel çözümü varsa hipoeliptiktir (@thm:pfs-hypoelliptic). Laplace operatörü ve ısı operatörü hipoeliptiktir, dalga operatörü değildir.
- Tepeler $\frac{\omega}{|k|}$ ile, paketler $\nabla\omega$ ile hareket eder (@def:pfs-dispersion). Klein-Gordon için birincisi $1$'den büyük, ikincisi $1$'den küçüktür (@prop:pfs-klein-gordon).
- Periyodik çözücü zamanda kesindir ve bütün doğru üzerindeki veriler için hataya periyot yol açar (@alg:pfs-spectral).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(\partial)$ | P polinomunun sabit katsayılarıyla diferansiyel operatör | @sec:pfs-opening |
| $\Box$ | hızı 1 olan dalga operatörü, t'ye göre ikinci türev eksi x'e göre Laplace operatörü | @sec:pfs-wave |
| $S_t(\xi)$ | sin(2 pi t\|xi\|)/(2 pi\|xi\|), dalga çekirdeğinin dönüşümü, S_t(xi) biçiminde | @sec:pfs-wave |
| $W_t$ | t anındaki dalga çekirdeği, R^n üzerinde pozitif bir ölçü, W_t biçiminde | @sec:pfs-wave |
| $W$ | dalga operatörünün ileri temel çözümü | @sec:pfs-wave |
| $E_k$ | bir nokta kaynakla Helmholtz denkleminin dışa giden exp(ik\|x\|)/(4 pi\|x\|) çözümü, E_k biçiminde | @sec:pfs-helmholtz |
| $P_m$ | m. dereceden bir P polinomunun m. dereceden parçası, P_m biçiminde | @sec:pfs-malgrange |
| $\omega(k)$ | dalga vektörü k olan bir düzlem dalganın frekansı, omega(k) biçiminde | @sec:pfs-dispersion |

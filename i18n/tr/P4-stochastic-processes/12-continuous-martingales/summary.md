---
title: "Özet"
source: content/P4-stochastic-processes/12-continuous-martingales/summary.md
source_hash: "d3c28591"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sürekli uyarlanmış bir süreç için, kapalı bir kümeye ulaşma zamanı $(\mathcal{F}_t)$ için, açık bir kümeye ulaşma zamanı $(\mathcal{F}_{t+})$ için bir durma zamanıdır (@prop:ctm-hitting-times). Her durma zamanı, dyadik ızgaralar üzerindeki durma zamanlarının yukarıdan limitidir (@lem:ctm-dyadic).
- Olağan koşullar altında her martingalin càdlàg bir modifikasyonu vardır (@thm:ctm-cadlag). Sağdan sürekli yollar için Doob eşitsizlikleri ve yakınsaklık teoremi ayrık zamandaki gibi geçerlidir (@prop:ctm-doob, @prop:ctm-convergence).
- Sağdan sürekli bir martingal ve sınırlı $\sigma \le \tau$ durma zamanları için hemen hemen kesin olarak $\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$ olur (@thm:ctm-optional-stopping). Sınırı olmayan $\tau < \infty$ için $(M_{\tau \wedge t})$'nin düzgün integrallenebilirliği $\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$ verir (@cor:ctm-unbounded).
- $\mu \ne 0$ ile $B_t + \mu t$, $(-b, a)$'dan $\frac{e^{2 \mu b} - 1}{e^{2 \mu b} - e^{-2 \mu a}}$ olasılıkla $a$'da çıkar (@prop:ctm-wald).
- Hemen hemen kesin olarak sonlu bir durma zamanından sonra bir Brown hareketi, $\mathcal{F}_{\tau+}$'dan bağımsız olarak, yeniden başlar (@thm:ctm-strong-markov). Demek ki hemen hemen kesin olarak hiçbir sıfır yalıtılmış değildir (@cor:ctm-zero-set-perfect).
- Bir durma zamanından sonra yansıtılan yol bir Brown hareketidir (@thm:ctm-reflection). Bu, $(M_t, B_t)$'nin dağılımını (@cor:ctm-maximum), geçiş zamanlarını (@prop:ctm-first-passage) ve son sıfırın arksinüs yasasını (@prop:ctm-arcsine-last-zero) verir.
- Kompakt destekli $f \in C^2$ ve $\mathbb{E}_x[\tau] < \infty$ için Dynkin formülü $f(B_\tau)$'nun ortalamasını verir (@thm:ctm-dynkin). Hemen hemen kesin olarak Brown hareketi, $d \le 2$ için boş olmayan her açık kümeyi istenildiği kadar büyük anlarda ziyaret eder, $d \ge 3$ için ise sonsuza gider (@prop:ctm-recurrence).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{F}_\tau$ | $\tau$ durma zamanından önceki olayların σ-cebiri | @sec:ctm-filtrations |
| $\mu$ | bir Brown hareketinin sürüklenmesi | @sec:ctm-opening |
| $X_t$ | sürüklenmeli hareket | @sec:ctm-opening |
| $W$ | bir durma zamanından sonraki hareket | @sec:ctm-strong-markov |
| $\mathbb{P}_x$, $\mathbb{E}_x$ | başlangıcı $x$ olan bir Brown hareketi için olasılık ve ortalama | @sec:ctm-strong-markov |
| $M_t$ | bir martingal, @sec:ctm-reflection kısmında ise bir Brown hareketinin $[0, t]$ üzerindeki maksimumu | @sec:ctm-filtrations |
| $T_a$ | bir yolun $a$ düzeyinde olduğu ilk zaman | @sec:ctm-reflection |
| $K_t$ | $t$ anına kadar tamamlanmış gidiş gelişlerin sayısı | @sec:ctm-reflection |
| $g$ | bir Brown hareketinin $1$ anından önceki son sıfırı | @sec:ctm-reflection |
| $S_\rho$ | $0$'a uzaklığın $\rho$ olduğu ilk zaman | @sec:ctm-dynkin |
| $N_t$ | Dynkin formülünün martingali | @sec:ctm-dynkin |
| $p_t(z)$ | bir Brown hareketinin $t$ süresindeki artımının yoğunluğu | @sec:ctm-dynkin |

$\mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s$ filtrasyonu, $\mathcal{F}_{\tau+}$ geçmişi ve $\tau$'dan sonraki $\tau_n$ ızgara anları @sec:ctm-filtrations kısmında tanımlanır. Yansıtılmış $\widetilde{B}$ yolu @eq:ctm-reflected ile tanımlanır.

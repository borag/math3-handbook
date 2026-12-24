---
title: "Özet"
source: content/A9-lie-algebras/11-highest-weight-modules/summary.md
source_hash: "6d866e9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bütün eş kökler üzerindeki değerleri tam sayı olan ağırlıklar, tabanı temel ağırlıklar olan $\Lambda$ ağırlık kafesini oluşturur (@prop:hwm-lattice-basis). $Q$'nun $\Lambda$ içindeki indeksi $(\langle\alpha_i, \alpha_j\rangle)$ matrisinin determinantıdır (@prop:hwm-index).
- Sonlu boyutlu bir modülün ağırlıkları $\Lambda$'dadır ve $W$ onları katlılıklarıyla birlikte permüte eder (@prop:hwm-weights-integral). $\Lambda$ içindeki her yörüngede yalnız bir baskın ağırlık vardır ve @alg:hwm-orbit yörüngeyi listeler.
- En yüksek ağırlık vektörü, $\mathfrak{n}^+$'nın sıfırladığı bir ağırlık vektörüdür. Ürettiği bir modülün bütün ağırlıkları $\leq \lambda$'dır, ağırlık uzayları sonlu boyutludur ve yalnız bir maksimal alt modülü vardır (@thm:hwm-structure).
- $M(\lambda)$ Verma modülünün tabanı $y^av_\lambda$'dır (@prop:hwm-verma-free) ve $M(\lambda)$, en yüksek ağırlığı $\lambda$ olan her en yüksek ağırlık modülünün üzerine gider (@prop:hwm-verma-universal). Katlılıkları $p(\lambda - \mu)$ sayılarıdır (@cor:hwm-verma-dims, @alg:hwm-verma-dims).
- Her $\lambda \in H^*$ için, en yüksek ağırlığı $\lambda$ olan, izomorfizma farkıyla, tam olarak bir indirgenemez $L(\lambda)$ modülü vardır (@thm:hwm-classification).
- $\dim L(\lambda)$ ancak ve ancak $\lambda$ baskın ise sonludur (@thm:hwm-dominant-finite). $\lambda \in \Lambda^+$ olan $L(\lambda)$ modülleri, izomorfizma farkıyla, sonlu boyutlu bütün indirgenemez modüllerdir (@cor:hwm-finite-classification).
- $\lambda \in \Lambda^+$ için $L(\lambda)$'nın ağırlıkları, baskın $\mu \leq \lambda$'ların yörüngeleridir (@prop:hwm-weight-set, @alg:hwm-dominant).
- $\mathfrak{sl}_n$ için $L(\omega_k) \cong \Lambda^k\mathbb{C}^n$'dir (@prop:hwm-sl-n-fundamental). $L(\lambda)$'nın duali $L(-w_0\lambda)$'dır (@prop:hwm-dual).
- $\mathfrak{sl}_2$ için $M(\lambda)$, $\lambda$ sayısı $\geq 0$ olan bir tam sayı olmadıkça indirgenemezdir (@prop:hwm-sl2-verma). Genel olarak Verma modülleri arasındaki homomorfizmalar birebirdir (@prop:hwm-verma-injective) ve hangilerinin var olduğunu $\mu \preceq \lambda$ zincirleri belirler (@sec:hwm-limits).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_\mu$ | $V$ modülünde $\mu$'nün ağırlık uzayı | @sec:hwm-highest |
| $\mathfrak{n}^+$, $\mathfrak{n}^-$ | pozitif köklerin kök uzaylarının toplamı ve negatif köklerinkilerin toplamı | @sec:hwm-highest |
| $\mu \leq \lambda$ | $\lambda - \mu$, basit köklerin bir toplamıdır | @sec:hwm-highest |
| $\Lambda$ | ağırlık kafesi | @sec:hwm-weights |
| $\omega_i$ | değeri $\alpha_i$'nin eş kökü üzerinde 1, öteki basit köklerinkiler üzerinde 0 olan temel ağırlık | @sec:hwm-weights |
| $\Lambda^+$ | baskın ağırlıkların kümesi | @sec:hwm-weights |
| $M(\lambda)$, $v_\lambda$ | $\lambda$'nın Verma modülü ve üreteci | @sec:hwm-verma |
| $p(\gamma)$ | Kostant bölüntü fonksiyonu | @sec:hwm-verma |
| $N(\lambda)$, $L(\lambda)$ | $M(\lambda)$'nın en büyük has alt modülü ve indirgenemez bölüm modülü | @sec:hwm-verma |
| $L(a, b)$ | rank ikide $a \omega_1 + b \omega_2$ ağırlığı için $L(\lambda)$ modülü | @sec:hwm-examples |
| $\rho$ | pozitif köklerin toplamının yarısı | @sec:hwm-limits |
| $\mu \preceq \lambda$ | $\lambda$'dan aşağıya, $\mu$'ye bir adımlar zinciri götürür | @sec:hwm-limits |

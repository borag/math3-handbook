---
title: "Özet"
source: content/P4-stochastic-processes/02-countable-chains/summary.md
source_hash: "07469d08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Los Angeles'taki kış yağmuru, $a = 269/2148$ ve $b = \frac12$ kayda uydurulmuş olmak üzere, $\{\text{kuru}, \text{yağışlı}\}$ üzerindeki bir zincire uyar. Zincirin $269/1343$ durağan yağışlı oranı, uydurma nedeniyle kayda yakındır ve kaydın kuru dönemleri model için tipiktir. $\mathbb{N}$ üzerindeki yansıtılmış yürüyüş, $p$ değeri $\frac12$'yi geçerken geçici, sıfır kalıcı ya da pozitif kalıcıdır (@sec:cmc-opening).
- Ulaşma zamanları ve dönüş zamanları durma zamanlarıdır ve güçlü Markov özelliği zinciri bu zamanlarda yeniden başlatır. Kalıcı bir sınıf kapalıdır (@def:cmc-hitting-time, @def:cmc-return-time, @prop:cmc-recurrent-closed).
- Kalıcı bir duruma dönüşler yolu bağımsız ve aynı dağılımlı gezintilere böler ve $x$'te geçirilen zamanın oranı $1/m_x$'e yakınsar (@prop:cmc-excursions-iid, @eq:cmc-visit-fraction).
- $x$'ten bir gezintide $y$'ye yapılan ziyaretlerin ortalama sayısı bir değişmez ölçüdür ve kalıcı bir zincir için, bir çarpan farkıyla, biricik değişmez ölçüdür. Geçici bir zincirin birkaç değişmez ölçüsü olabilir (@thm:cmc-invariant-measure, @prop:cmc-transient-invariant).
- İndirgenemez bir zincirin ancak ve ancak pozitif kalıcıysa bir durağan dağılımı vardır ve o zaman $\pi(x) = 1/m_x$'tir. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş sıfır kalıcıdır (@thm:cmc-positive-recurrence, @eq:cmc-kac, @prop:cmc-srw-null).
- Pozitif kalıcı bir zincir için, $\pi$'ye göre integrallenebilir fonksiyonların zaman ortalamaları her başlangıçtan $\pi(f)$'ye yakınsar. Aksi hâlde her durum zamanın $0$ oranını alır (@thm:cmc-ergodic, @prop:cmc-null-fraction).
- Aperiyodik pozitif kalıcı bir zincir, bağlaşımla, toplam varyasyonda $\pi$'ye yakınsar. Periyodu $d$ olan bir zincir $d$ sınıfı sırayla dolaşır ve $P^{nd+j}$ bunların her biri üzerinde yakınsar (@thm:cmc-convergence, @prop:cmc-cyclic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S$ | sayılabilir bir durum uzayı | @sec:cmc-opening |
| $P$ | $S$ üzerindeki bir zincirin geçiş matrisi | @sec:cmc-opening |
| $P^n(x, y)$ | $x$'ten $y$'ye $n$ adımlık geçiş olasılığı | @sec:cmc-opening |
| $a$ | kurudan yağışlıya bir adımın olasılığı | @sec:cmc-opening |
| $b$ | yağışlıdan kuruya bir adımın olasılığı | @sec:cmc-opening |
| $\mathbb{P}_x$ | $x$'ten başlayan kanonik zincirin dağılımı | @sec:cmc-hitting |
| $\mathbb{E}_x$ | $\mathbb{P}_x$ altında beklenen değer | @sec:cmc-hitting |
| $\mathbb{P}_\mu$ | başlangıç dağılımı $\mu$ olan kanonik zincirin dağılımı | @sec:cmc-hitting |
| $\theta_n$ | bir yolun $n$ adımlık kaydırması | @sec:cmc-hitting |
| $\tau_A$ | bir $A$ kümesine ulaşma zamanı | @sec:cmc-hitting |
| $\tau_x^+$ | $x$'e ilk dönüş zamanı | @sec:cmc-hitting |
| $\tau_x^{(k)}$ | $x$'e $k$-inci dönüşün zamanı | @sec:cmc-hitting |
| $m_x$ | $x$'e ortalama dönüş zamanı | @sec:cmc-hitting |
| $E_k$ | bir durumdan $k$-inci gezinti | @sec:cmc-excursions |
| $L_k$ | $k$-inci gezintinin uzunluğu | @sec:cmc-excursions |
| $V_x(n)$ | $n$ anından önce $x$'e yapılan ziyaretlerin sayısı | @sec:cmc-excursions |
| $\lambda$ | bir zincirin bir değişmez ölçüsü | @sec:cmc-invariant |
| $\mu_x$ | gezinti ölçüsü, yani $x$'ten bir gezintideki ortalama ziyaret sayısı | @sec:cmc-invariant |
| $\pi$ | bir durağan dağılım | @sec:cmc-positive |
| $\pi(f)$ | $f$'nin durağan dağılım altındaki ortalaması | @sec:cmc-ergodic |
| $p_k$ | bir doğum-ölüm zincirinde $k$'den yukarı bir adımın olasılığı | @sec:cmc-positive |
| $q_k$ | bir doğum-ölüm zincirinde $k$'den aşağı bir adımın olasılığı | @sec:cmc-positive |
| $w_k$ | bir doğum-ölüm zincirinin değişmez ölçüsü | @sec:cmc-positive |
| $\tilde P$ | $P$'nin iki kopyasının çarpım zinciri | @sec:cmc-convergence |
| $d_{TV}(\mu, \nu)$ | toplam varyasyon uzaklığı | @sec:cmc-convergence |
| $d$ | bir zincirin periyodu | @sec:cmc-convergence |
| $C_r$ | periyodu $d$ olan bir zincirin bir döngüsel sınıfı | @sec:cmc-convergence |

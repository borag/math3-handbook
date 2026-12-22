---
title: Özet
source: content/P3-probability-theory/13-brownian-motion/summary.md
source_hash: "b6c280d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yeniden ölçeklenmiş yürüyüş $W_n(t) = S_{\lfloor nt \rfloor}/\sqrt{n}$, kovaryansı $\min(s, t)$ olan Gauss sonlu boyutlu limitlere sahiptir (@prop:brown-walk-fdd).
- Bir Gauss süreci, sonlu sayıda zamanda Gauss vektörleri verir ve bu dağılımları ortalaması ile kovaryansı belirler (@def:brown-gaussian-process). Brown hareketi, ortalaması $0$, kovaryansı $\min(s, t)$ olan ve yolları sürekli olan Gauss sürecidir (@def:brown-brownian). Buna denk olarak, $B_t - B_s \sim N(0, t - s)$ olan bağımsız artımlara sahiptir (@prop:brown-increments).
- Lévy inşası, orta noktaları normal düzeltmelerle ekler. Schauder fonksiyonlarının serisi, bir Gauss kuyruk sınırı ve Borel-Cantelli ile düzgün yakınsar ve toplamı Brown hareketidir (@def:brown-schauder, @prop:brown-gaussian-tail, @thm:brown-levy-construction). Bu sürecin $C[0, \infty)$ üzerindeki dağılımı Wiener ölçüsüdür (@def:brown-wiener-measure).
- $\mathbb{E}\sup_{s \le T} B_s^2 \le 4T$ ve $B_t/t \to 0$ olur (@prop:brown-lln). Simetri, $c^{-1/2} B_{ct}$ ölçeklemesi, kaydırmalar ve $t B_{1/t}$ zaman terslemesi yeni Brown hareketleri verir (@thm:brown-invariance). $\mathcal{F}_{0+}$ içindeki olayların olasılığı $0$ ya da $1$'dir (@prop:brown-blumenthal).
- Artımların kareleri toplamı $t$'ye yakınsar (@thm:brown-quadratic-variation). Bu yüzden yolların her aralıkta sınırsız değişimi vardır (@prop:brown-unbounded-variation). Yolların ayrıca hiçbir yerde türevi yoktur (@thm:brown-nowhere-differentiable).
- $B_t$, $B_t^2 - t$ ve $e^{\theta B_t - \theta^2 t/2}$ martingaldir (@prop:brown-martingales). $(-a, b)$ aralığından çıkış $b/(a + b)$ olasılığıyla $-a$ noktasındadır ve ortalama çıkış zamanı $ab$'dir (@prop:brown-exit).
- Yansıma ilkesi, bir yürüyüşün maksimumunun dağılımını verir: $\mathbb{P}(M_n \ge a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$ (@thm:brown-walk-reflection). Limitte $\mathbb{P}(\max_{s \le t} B_s \ge a) = 2\,\mathbb{P}(B_t \ge a)$ olur (@prop:brown-maximum).
- Bir ızgara üzerindeki yol, ızgara zamanlarında kesin dağılıma sahiptir. Bu yol, kümülatif toplamlarla, Lévy'nin orta noktalarıyla ya da köprü dağılımı @eq:brown-bridge ile elde edilir. Izgara maksimumu gerçek maksimumu $n^{-1/2}$ mertebesinde bir yanlılıkla kaçırır.
- Yeniden ölçeklenmiş yürüyüşler, $C[0, 1]$ üzerinde dağılımda Wiener ölçüsüne yakınsar (@prop:brown-donsker).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_k$, $W_n(t)$ | basit rastgele yürüyüş ve yeniden ölçeklenmiş biçimi | @sec:brown-scaling-walks |
| $B_t$ | bir Brown hareketi | @sec:brown-definition |
| $N(0, t)$ | ortalaması $0$ ve varyansı $t$ olan normal dağılım | @sec:brown-scaling-walks |
| $\mu(t)$ | bir sürecin ortalama fonksiyonu | @sec:brown-definition |
| $c(s, t)$ | bir sürecin kovaryans fonksiyonu | @sec:brown-definition |
| $D_n$ | $[0, 1]$ içindeki $n$ düzeyindeki $k 2^{-n}$ dyadik noktaları | @sec:brown-levy |
| $s_0$, $s_{n,k}$ | Schauder fonksiyonları | @sec:brown-levy |
| $Z_0$, $Z_{n,k}$ | Lévy serisinin normal katsayıları | @sec:brown-levy |
| $F_n$ | Lévy serisinin $n$ düzeyindeki kısmı | @sec:brown-levy |
| $\varphi$ | $N(0, 1)$ dağılımının yoğunluğu | @sec:brown-levy |
| $\Phi$ | $N(0, 1)$ dağılımının dağılım fonksiyonu | @sec:brown-martingales |
| $C$, $\mathcal{C}$, $\mathbb{W}$ | sürekli yollar, bunların koordinat σ-cebiri ve Wiener ölçüsü | @sec:brown-levy |
| $\mathcal{F}_t$ | yolun $t$ anına kadarki σ-cebiri | @sec:brown-martingales |
| $\mathcal{F}_{0+}$ | $0$ noktasındaki filiz σ-cebiri | @sec:brown-invariance |
| $M_t$ | $B$'nin $[0, t]$ üzerindeki maksimumu | @sec:brown-invariance |
| $M_n$ | $S$'nin $n$'ye kadarki maksimumu | @sec:brown-martingales |
| $Q(f, \pi)$, $\lvert \pi \rvert$ | bir bölüntü boyunca artımların kareleri toplamı ve bölüntünün inceliği | @sec:brown-paths |
| $\tau$ | bir aralıktan çıkış zamanı | @sec:brown-martingales |
| $\widetilde{W}_n$ | yeniden ölçeklenmiş basit rastgele yürüyüşün $[0, 1]$ üzerindeki çokgeni | @sec:brown-next |

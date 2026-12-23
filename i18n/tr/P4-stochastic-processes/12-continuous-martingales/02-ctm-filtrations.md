---
title: "Filtrasyonlar ve durma zamanları"
source: content/P4-stochastic-processes/12-continuous-martingales/02-ctm-filtrations.md
source_hash: "91eff96d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, Bölüm 10'da bir $\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \cdots$ filtrasyonu ve tam sayı değerli durma zamanları vardır. Gerçek bir zamanla yeni bir soru ortaya çıkar: $t$'den hemen sonraki ana bakabilir miyiz?

Bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayını sabit tutalım. Sürekli zamanlı bir filtrasyon, σ-cebirlerin, $s \le t$ için $\mathcal{F}_s \subseteq \mathcal{F}_t \subseteq \mathcal{F}$ olan bir $(\mathcal{F}_t)_{t \ge 0}$ ailesidir. Her bir $t$ için $X_t$, $\mathcal{F}_t$-ölçülebilir ise $X$ süreci uyarlanmıştır.

::: definition def:ctm-right-continuous (Sağdan sürekli filtrasyon)
$\mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s$ alalım. Her $t \ge 0$ için $\mathcal{F}_{t+} = \mathcal{F}_t$ ise filtrasyona **sağdan sürekli filtrasyon** (right-continuous filtration) denir.
:::

::: lean def:ctm-right-continuous
:::

$(\mathcal{F}_{t+})$ ailesi her zaman sağdan süreklidir, çünkü $\bigcap_{s > t} \mathcal{F}_{s+} = \mathcal{F}_{t+}$ olur. Bir Brown hareketinin $\mathcal{F}_t = \sigma(B_u : u \le t)$ doğal filtrasyonu ise sağdan sürekli değildir. Sürekli yolların uzayında, $B$'nin her $(t, t + \varepsilon)$ aralığında bir anda $B_t$'nin üstünde olduğu olayı alın. Bu olay $\mathcal{F}_{t+}$'dadır, ama $t$'ye kadarki yol bu olayı belirlemez. Ayrıntılar Bölüm 11'dedir.

::: definition def:ctm-usual-conditions (Olağan koşullar)
$\mathcal{F}$ tam olsun. Filtrasyon sağdan sürekliyse ve $\mathcal{F}_0$, olasılığı $0$ olan her olayın her alt kümesini içeriyorsa filtrasyon **olağan koşullar**ı (usual conditions) sağlar.
:::

::: lean def:ctm-usual-conditions
:::

Her filtrasyon, olağan koşulları sağlayan bir filtrasyona genişletilebilir. $\mathcal{F}$'yi tamlayın ve $\bar{\mathcal{F}}_t$, $\mathcal{F}_{t+}$'nın bir kümesinden sıfır ölçülü bir küme kadar farklı olan kümelerin sınıfı olsun. Her $n$ için $A \in \bar{\mathcal{F}}_{t + 1/n}$ ise, $A$'dan sıfır ölçülü bir küme kadar farklı olan bir $A_n \in \mathcal{F}_{(t + 1/n)+}$ seçin. O zaman $A$, $\mathcal{F}_{t+}$'da olan $\limsup_n A_n$'den sıfır ölçülü bir küme kadar farklıdır. Demek ki $\bar{\mathcal{F}}$ sağdan süreklidir.

::: definition def:ctm-stopping-time (Sürekli zamanda durma zamanı)
Bir $\tau \colon \Omega \to [0, \infty]$ dönüşümü, her $t \ge 0$ için $\{\tau \le t\} \in \mathcal{F}_t$ ise $(\mathcal{F}_t)$ için bir durma zamanıdır. $\tau$'nun $\mathcal{F}_\tau$ geçmişi, her $t \ge 0$ için $A \cap \{\tau \le t\} \in \mathcal{F}_t$ olan $A \in \mathcal{F}$ olaylarının σ-cebiridir. $(\mathcal{F}_{t+})$ için bir $\tau$ durma zamanının bu daha büyük filtrasyondaki geçmişi $\mathcal{F}_{\tau+}$ ile yazılır.
:::

::: lean def:ctm-stopping-time
:::

$(\mathcal{F}_t)$ için her durma zamanı $(\mathcal{F}_{t+})$ için de bir durma zamanıdır. Daha geniş sınıfın basit bir testi vardır: $\tau$, ancak ve ancak her $t > 0$ için $\{\tau < t\} \in \mathcal{F}_t$ ise $(\mathcal{F}_{t+})$ için bir durma zamanıdır. Bir yön $\{\tau < t\} = \bigcup_n \{\tau \le t - \frac1n\}$ eşitliğidir, öteki yön ise her $m$ için $\{\tau \le t\} = \bigcap_{n \ge m} \{\tau < t + \frac1n\}$ eşitliğidir. Aynı biçimde, ancak ve ancak her $t > 0$ için $A \cap \{\tau < t\} \in \mathcal{F}_t$ ise $A \in \mathcal{F}_{\tau+}$ olur. Ayrık zamanda olduğu gibi $\sigma \wedge \tau$ bir durma zamanıdır ve $\sigma \le \tau$ olması $\mathcal{F}_\sigma \subseteq \mathcal{F}_\tau$ ve $\mathcal{F}_{\sigma+} \subseteq \mathcal{F}_{\tau+}$ olmasını gerektirir.

Başlıca örnekler, $\inf \emptyset = \infty$ olmak üzere, $T_A = \inf\{t \ge 0 : X_t \in A\}$ ulaşma zamanlarıdır. $X_0 \in A$ ise $T_A = 0$'dır.

::: proposition prop:ctm-hitting-times (Ulaşma zamanları) {lean="none: hitting times of closed sets for continuous paths need a countable approximation argument, which is not in Lean yet"}
$X$, değerleri $\mathbb{R}^d$'de olan uyarlanmış bir süreç olsun ve bütün yolları sürekli olsun.

1. $A$ kapalıysa $T_A$, $(\mathcal{F}_t)$ için bir durma zamanıdır ve $\{T_A < \infty\}$ üzerinde $X_{T_A} \in A$ olur.
2. $A$ açıksa $T_A$, $(\mathcal{F}_{t+})$ için bir durma zamanıdır.
:::

::: proof
1. $A \ne \emptyset$ olsun. $\{s : X_s \in A\}$ kümesi kapalıdır, dolayısıyla boş değilse infimumunu içerir. Demek ki ancak ve ancak bir $s \le t$ için $X_s \in A$ ise $T_A \le t$ olur. $d(x)$, $x$'in $A$'ya uzaklığı olsun; bu fonksiyon süreklidir. $Q_t$ de $t$'den ve $[0, t]$'deki rasyonel sayılardan oluşsun. Sürekli $s \mapsto d(X_s)$ fonksiyonunun $[0, t]$ üzerinde bir minimumu vardır. Demek ki $\{T_A \le t\} = \{\inf_{q \in Q_t} d(X_q) = 0\}$ olur ve bu olay $\mathcal{F}_t$'dedir.
2. Ancak ve ancak bir $s < t$ için $X_s \in A$ ise $T_A < t$ olur. $A$ açık ve yol sürekli olduğundan, o zaman böyle rasyonel bir $s$ vardır. Demek ki, $q$ rasyonel olmak üzere, $\{T_A < t\} = \bigcup_{q < t} \{X_q \in A\} \in \mathcal{F}_t$ olur.
:::

2\. maddede $(\mathcal{F}_t)$ filtrasyonu yetmez. Bir yol $1$ düzeyine ilk kez $t$ anında ulaşsın. Yol hemen $1$'in üstüne çıkarsa $1$'in üstündeki ilk zaman $t$'dir, yol geri dönerse bu zaman daha sonradır.

Rastgele bir $\tau$ zamanının, P3'teki yöntemler için fazla çok değeri vardır. Onu yukarıdan, dyadik bir ızgara üzerindeki zamanlarla yaklaştırırız (@fig:ctm-dyadic).

::: lemma lem:ctm-dyadic (Yukarıdan yaklaştırma)
$\tau$, $(\mathcal{F}_{t+})$ için bir durma zamanı olsun. $\{\tau < \infty\}$ üzerinde $\tau_n = 2^{-n} \big( \lfloor 2^n \tau \rfloor + 1 \big)$, bunun dışında $\tau_n = \infty$ olsun. O zaman $\tau_n$, $(\mathcal{F}_t)$ için bir durma zamanıdır ve $\tau < \infty$ ise $\tau < \tau_n \le \tau + 2^{-n}$ olur. $\tau_n$ zamanları azalarak $\tau$'ya yakınsar ve $\bigcap_n \mathcal{F}_{\tau_n} = \mathcal{F}_{\tau+}$ olur.
:::

::: proof
$k = \lfloor 2^n t \rfloor$ ve $r = k 2^{-n} \le t$ olsun. O zaman $\{\tau_n \le t\} = \{\tau < r\} \in \mathcal{F}_r$ olur. $A \in \mathcal{F}_{\tau+}$ için ayrıca $A \cap \{\tau_n \le t\} = A \cap \{\tau < r\} \in \mathcal{F}_r$ olur, dolayısıyla $A \in \mathcal{F}_{\tau_n}$'dir. Sınırlar açıktır ve daha ince bir ızgara daha küçük bir $\tau_n$ verir. $A$ bütün $\mathcal{F}_{\tau_n}$'lerdeyse $A \cap \{\tau < t\} = \bigcup_n (A \cap \{\tau_n < t\}) \in \mathcal{F}_t$ olur, dolayısıyla $A \in \mathcal{F}_{\tau+}$'dır.
:::

::: lean lem:ctm-dyadic
:::

::: figure fig:ctm-dyadic {fig=p4-ctm-dyadic width=1.0}
$89$ numpy tohumuyla simüle edilmiş bir yol, $\frac12$ düzeyindeki ilk $\tau$ zamanı ve ondan sonraki $\tau_1 > \tau_2 > \tau_3 > \tau_4$ ızgara anlarıyla birlikte. $\tau_n$ anında $\tau$'nun geçtiğini biliriz. $\tau$'dan önceki son ızgara anı ise geleceğin bilinmesini gerektirirdi.
:::

$X$ uyarlanmış, bütün yolları sağdan sürekli ve $\tau < \infty$ ise $X_\tau = \lim_n X_{\tau_n}$ olur. Her $X_{\tau_n}$, $\mathcal{F}_{\tau_n}$-ölçülebilirdir, dolayısıyla $X_\tau$, $\mathcal{F}_{\tau+}$-ölçülebilirdir. $\tau$, $(\mathcal{F}_t)$ için bir durma zamanıysa $X_\tau$, $\mathcal{F}_\tau$-ölçülebilirdir bile. $\{\tau < t\}$ üzerinde $\mathcal{F}_t$-ölçülebilir $X_{\min(\tau_n, t)}$ değişkenlerinin limitidir, $\{\tau = t\}$ üzerinde ise $X_t$'dir.

::: definition def:ctm-martingale (Sürekli zamanlı martingal)
İntegrallenebilir değişkenlerden oluşan uyarlanmış bir $(M_t)_{t \ge 0}$ sürecine, her $s < t$ için hemen hemen kesin olarak $\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$ ise **sürekli zamanlı martingal** (martingale in continuous time) denir. $=$ yerine $\ge$ konursa süreç bir alt martingal, $\le$ konursa bir üst martingaldir.
:::

::: lean def:ctm-martingale
:::

$B$'nin doğal filtrasyonu için $B_t$, $B_t^2 - t$ ve $e^{\theta B_t - \theta^2 t/2}$ süreçleri @prop:brown-martingales gereğince martingaldir. $N_t$, hızı $\lambda$ olan bir Poisson sürecinin $[0, t]$'deki noktalarını sayıyorsa $N_t - \lambda t$ doğal filtrasyonu için bir martingaldir, çünkü artımlar bağımsızdır ve ortalamaları $0$'dır. Yolları sıçrar.

::: definition def:ctm-cadlag (Càdlàg yol)
$[0, \infty)$ üzerinde bir fonksiyon her $t \ge 0$'da sağdan sürekliyse ve her $t > 0$'da sonlu bir soldan limiti varsa bu fonksiyona **càdlàg yol** (càdlàg path) denir.
:::

::: lean def:ctm-cadlag
:::

Bu sözcük Fransızca “continue à droite, limite à gauche” ifadesinin kısaltmasıdır. Bir martingalin tanımı yollar hakkında hiçbir şey söylemez ve bu önemlidir.

::: example ex:ctm-bad-version (Yolları kötü olan bir martingal)
$U$, $[0, 1]$ üzerinde düzgün dağılımlı olsun. $t = U$ ise $M_t = 1$, değilse $M_t = 0$ alalım. Sabit tutulan her bir $t$ için hemen hemen kesin olarak $M_t = 0$'dır. Demek ki $M$, yalnızca olasılığı $0$ ya da $1$ olan olayları içeren σ-cebirler için bir martingaldir. Ama $\sup_{t \le 1} M_t = 1$ ve $\mathbb{E}[M_1^+] = 0$'dır. Burada hiçbir maksimal eşitsizlik geçerli olamaz.
:::

::: check chk:ctm-filtrations
1. $\tau$ bir durma zamanı ve $c > 0$ olsun. $\tau + c$ bir durma zamanı mıdır? $\max(\tau - c, 0)$ bir durma zamanı mıdır?
2. Bir $B$ Brown hareketi ve $A = (0, \infty)$ için $T_A$ hemen hemen kesin olarak nedir? $B_{T_A} \in A$ mıdır?
3. $\lfloor 2^n \tau \rfloor 2^{-n}$ bir durma zamanı mıdır?
:::

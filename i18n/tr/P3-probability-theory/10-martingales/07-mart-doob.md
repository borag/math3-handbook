---
title: Doob ayrışımı ve eşitsizlikleri
source: content/P3-probability-theory/10-martingales/07-mart-doob.md
source_hash: "4bca8db1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir alt martingal, bir martingal ile bir adım önceden bilinen bir sürüklenmenin toplamıdır. Bir martingal, uzakta bitmediği sürece uzağa gidemez.

## Doob ayrışımı

::: theorem thm:mart-doob-decomposition (Doob ayrışımı)
$(X_n)$ uyarlanmış ve integrallenebilir olsun. O zaman $X_n = X_0 + M_n + A_n$ olur. Burada $(M_n)$, $M_0 = 0$ olan bir martingaldir ve $(A_n)$, $A_0 = 0$ olan öngörülebilir bir süreçtir. Ayrışım sıfır ölçülü kümeler farkıyla tektir ve
$$ A_n = \sum_{k=1}^n \mathbb{E}[X_k - X_{k-1} \mid \mathcal{F}_{k-1}] . $$ {#eq:mart-compensator}
$(X_n)$ ancak ve ancak her $n$ için hemen hemen kesin olarak $A_n \le A_{n+1}$ ise bir alt martingaldir.
:::

::: proof
$A_n$'yi @eq:mart-compensator ile tanımlayalım. Her terim $\mathcal{F}_{k-1}$-ölçülebilir ve integrallenebilirdir, dolayısıyla $A$ öngörülebilirdir. $M_n = X_n - X_0 - A_n$ olsun. O zaman $M_n$ uyarlanmış ve integrallenebilirdir ve
$$ \mathbb{E}[M_k - M_{k-1} \mid \mathcal{F}_{k-1}] = \mathbb{E}[X_k - X_{k-1} \mid \mathcal{F}_{k-1}] - (A_k - A_{k-1}) = 0 , $$
çünkü $A_k - A_{k-1}$, $\mathcal{F}_{k-1}$-ölçülebilirdir. Teklik için $X_0 + M + A = X_0 + M' + A'$ iki böyle ayrışım olsun. O zaman $D = M - M' = A' - A$, $D_0 = 0$ olan öngörülebilir bir martingaldir. Bu yüzden $D_n = \mathbb{E}[D_n \mid \mathcal{F}_{n-1}] = D_{n-1}$ olur ve tümevarımla $D_n = 0$ bulunur. Son olarak $A_{n+1} - A_n = \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n]$, ancak ve ancak alt martingal eşitsizliği $n$ anında geçerli ise $\ge 0$ olur.
:::

Bu, $X$'in **Doob ayrışımı** (Doob decomposition) olarak adlandırılır ve $A$ onun dengeleyicisidir. Her $M_n \in L^2$ olan bir $M$ martingali için $M_n^2$ alt martingalinin dengeleyicisi şudur:
$$ \langle M \rangle_n = \sum_{k=1}^n \mathbb{E}\big[(M_k - M_{k-1})^2 \bigm| \mathcal{F}_{k-1}\big] , $$
Bunun nedeni, $M_k^2 = \big(M_{k-1} + (M_k - M_{k-1})\big)^2$ açıldığında $\mathbb{E}[M_k^2 - M_{k-1}^2 \mid \mathcal{F}_{k-1}] = \mathbb{E}[(M_k - M_{k-1})^2 \mid \mathcal{F}_{k-1}]$ çıkmasıdır. Bu, öngörülebilir karesel değişimdir ve $\mathbb{E}[M_n^2] = \mathbb{E}[M_0^2] + \mathbb{E}[\langle M \rangle_n]$ olur. Adil yürüyüş için $\langle S \rangle_n = n$'dir.

Adil yürüyüşün $\lvert S_n \rvert$ alt martingalinde, $\lvert S_{k-1} \rvert$'den atılan adımın koşullu ortalaması $S_{k-1} \ne 0$ iken $0$, $S_{k-1} = 0$ iken $+1$'dir. Dolayısıyla
$$ A_n = \#\{k < n : S_k = 0\} , \qquad \mathbb{E}\lvert S_n \rvert = \sum_{k=0}^{n-1} \mathbb{P}(S_k = 0) . $$
$0$'a olan ortalama uzaklık, $0$'a yapılan önceki ziyaretlerin ortalama sayısına eşittir. Go fonksiyonu `AbsMeanWalk`, $\mathbb{E}\lvert S_{100} \rvert = 7.9589$ değerini hesaplar.

## Maksimal eşitsizlik

Kolmogorov maksimal eşitsizliğinin ispatı (@thm:slaw-maximal), toplam bir bandın dışına ilk çıktığında toplamı durduruyordu. Aynı ispat, her alt martingal için **Doob maksimal eşitsizliği**ni (Doob's maximal inequality) verir.

::: theorem thm:mart-doob-maximal (Doob maksimal eşitsizliği)
$(X_n)$ bir alt martingal, $\lambda > 0$ ve $\bar X_n = \max_{k \le n} X_k$ olsun. O zaman
$$ \lambda \, \mathbb{P}(\bar X_n \ge \lambda) \le \mathbb{E}\big[X_n \mathbf{1}\{\bar X_n \ge \lambda\}\big] \le \mathbb{E}[X_n^+] . $$
:::

::: proof
$A = \{\bar X_n \ge \lambda\}$ olsun ve $\tau = \min\{k : X_k \ge \lambda\} \wedge n$ alalım. Bu, $\tau \le n$ olan bir durma zamanıdır. $A$ üzerinde $X_\tau \ge \lambda$'dır. $A$ dışında $\tau = n$ ve $X_\tau = X_n$'dir. @thm:mart-optional-stopping teoreminin 1. maddesi şunu verir:
$$ \mathbb{E}[X_n] \ge \mathbb{E}[X_\tau] = \mathbb{E}[X_\tau \mathbf{1}_A] + \mathbb{E}[X_n \mathbf{1}_{A^c}] \ge \lambda \, \mathbb{P}(A) + \mathbb{E}[X_n \mathbf{1}_{A^c}] . $$
İki taraftan $\mathbb{E}[X_n \mathbf{1}_{A^c}]$'yi çıkarın. Son sınır, $X_n \le X_n^+$ olduğu için geçerlidir.
:::

Bir $(M_n)$ martingali ve her $n$ için $\mathbb{E}\lvert M_n \rvert^p < \infty$ olan $p \ge 1$ için $\lvert M_n \rvert^p$ süreci bir alt martingaldir (@prop:mart-convex). Teorem şunu verir:
$$ \mathbb{P}\Big(\max_{k \le n} \lvert M_k \rvert \ge \lambda\Big) \le \frac{\mathbb{E}\lvert M_n \rvert^p}{\lambda^p} . $$ {#eq:mart-maximal-p}
$p = 2$ için bu, artık bağımsızlık gerektirmeyen Kolmogorov eşitsizliğidir. Yol boyunca alınan maksimum, uç nokta için Chebyshev eşitsizliğine kıyasla hiçbir şeye mal olmaz.

Go fonksiyonu `MaxAbsWalk`, tohum $5$ ile $100$ adımlık $200\,000$ adil yürüyüş çalıştırır. Tablo, $\mathbb{P}(\max_{k \le 100} \lvert S_k \rvert \ge l)$ değerini @eq:mart-maximal-p ile karşılaştırır: $p = 1$ için $7.9589 / l$ sınırı ve $p = 2$ için Kolmogorov sınırı $100 / l^2$.

| $l$ | $10$ | $15$ | $20$ | $25$ | $30$ |
| --- | --- | --- | --- | --- | --- |
| simülasyon | $0.63445$ | $0.26656$ | $0.09231$ | $0.02428$ | $0.00529$ |
| $p = 1$ | $0.7959$ | $0.5306$ | $0.3979$ | $0.3184$ | $0.2653$ |
| $p = 2$ | $1.0000$ | $0.4444$ | $0.2500$ | $0.1600$ | $0.1111$ |

$\sqrt{100} = 10$ civarında $p = 1$ sınırı daha iyidir. $l = 15$'ten itibaren ise $p = 2$ daha iyidir. Gerçek kuyruk bir Gauss kuyruğu gibi düşer ve @sec:mart-azuma bunu yakalar. @fig:mart-doob-maximal bir yolu ve kuyruğu gösterir.

::: figure fig:mart-doob-maximal {fig=p3-mart-doob-maximal width=1.0 panels=2}
$100$ adımlık bir adil yürüyüş için Doob maksimal eşitsizliği. (a) numpy tohumu $10$ ile elde edilen bir $\lvert S_k \rvert$ yolu ve onun o ana kadarki maksimumu. (b) $\mathbb{P}(\max_{k \le 100} \lvert S_k \rvert \ge l)$ kuyruğu, logaritmik ölçekte; numpy tohumu $11$ ile $20\,000$ yürüyüşten elde edildi (noktalar). Doob'un $\mathbb{E}\lvert S_{100} \rvert / l$ ve Kolmogorov'un $100 / l^2$ sınırları da çizilmiştir.
:::

## $L^p$ eşitsizliği

Maksimal eşitsizliğin $\lambda$ üzerinden integrali, maksimumun momentleri için **Doob $L^p$ eşitsizliği**ni (Doob's $L^p$ inequality) verir.

::: theorem thm:mart-doob-lp (Doob $L^p$ eşitsizliği)
$p > 1$ olsun ve $(X_n)$, her $k$ için $\mathbb{E}[X_k^p] < \infty$ olan negatif olmayan bir alt martingal olsun. O zaman
$$ \mathbb{E}\Big[\max_{k \le n} X_k^p\Big] \le \Big(\frac{p}{p - 1}\Big)^p \, \mathbb{E}[X_n^p] . $$
Her $M_k \in L^p$ olan bir $(M_n)$ martingali için, $X_k$ yerine $\lvert M_k \rvert$ alınarak aynı eşitsizlik geçerlidir.
:::

::: proof
$Y = \bar X_n = \max_{k \le n} X_k$ olsun. O zaman $Y^p \le \sum_{k \le n} X_k^p$ olur, dolayısıyla $\mathbb{E}[Y^p] < \infty$'dur. $t = \lambda^p$ değişken değiştirmesiyle katmanlı pasta formülü (N6, @prop:fub-layer-cake), sonra @thm:mart-doob-maximal ve Tonelli teoremi (N6, @thm:fub-tonelli) şunu verir:
$$ \mathbb{E}[Y^p] = \int_0^\infty p \lambda^{p-1} \, \mathbb{P}(Y > \lambda) \, d\lambda \le \int_0^\infty p \lambda^{p-2} \, \mathbb{E}\big[X_n \mathbf{1}\{Y \ge \lambda\}\big] \, d\lambda = \frac{p}{p - 1} \mathbb{E}[X_n Y^{p-1}] . $$
$p$ ve $\frac{p}{p - 1}$ üsleriyle Hölder eşitsizliğine (N6, @thm:lsp-holder) göre
$$ \mathbb{E}[X_n Y^{p-1}] \le \mathbb{E}[X_n^p]^{1/p} \, \mathbb{E}[Y^p]^{(p-1)/p} . $$
$\mathbb{E}[Y^p] = 0$ ise ispatlanacak bir şey yoktur. Değilse sonlu olan $\mathbb{E}[Y^p]^{(p-1)/p}$ ile bölün ve $p$-inci kuvvetini alın. Bir martingal için $\lvert M_n \rvert$, @prop:mart-convex gereğince negatif olmayan bir alt martingaldir.
:::

$p = 2$ için sabit $4$'tür: $\mathbb{E}[\max_{k \le n} M_k^2] \le 4 \, \mathbb{E}[M_n^2]$. Adil yürüyüş için $5$ tohumlu çalıştırma $\mathbb{E}[\max_{k \le 100} S_k^2] = 171.433$ verir, sınır ise $400$'dür. $p = 1$ için böyle bir eşitsizlik yoktur (@exr:mart-doob-l1). Bölüm 11, $L^p$'de sınırlı martingallerin $L^p$'de yakınsadığını ispatlamak için $L^p$ eşitsizliğini kullanır.

::: check chk:mart-doob
1. Adımları bağımsız, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bir yürüyüş için $S_n^2$'nin Doob ayrışımını bulun.
2. $(M_n)$, her $n$ için $\mathbb{E}[M_n^2] \le 1$ olan bir martingal olsun. $\mathbb{P}(\max_{k \le n} \lvert M_k \rvert \ge 10)$ ve $\mathbb{E}[\max_{k \le n} M_k^2]$ için birer sınır bulun.
3. $\mathbb{E}\lvert S_n \rvert$ formülünü $n = 1, 2, 3$ için yolları listeleyerek kontrol edin.
:::

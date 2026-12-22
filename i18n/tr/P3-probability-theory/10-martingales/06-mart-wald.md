---
title: Wald özdeşlikleri ve çıkış zamanları
source: content/P3-probability-theory/10-martingales/06-mart-wald.md
source_hash: "cca61a90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, @thm:wald-identity, terim sayısı rastgele ve terimlerden bağımsız olan bir toplamın beklenen değerini bulmuştu. Bir oyunda tur sayısı sonuçlara bağlıdır. İsteğe bağlı durdurma, bu tür zamanlar için Wald özdeşliklerini verir.

Bu kısımda $\xi_1, \xi_2, \ldots$ bağımsız ve aynı dağılımlıdır, integrallenebilirdir, $S_n = \xi_1 + \cdots + \xi_n$ olur ve her $\xi_n$, $\mathcal{F}_n$-ölçülebilirdir ve $\mathcal{F}_{n-1}$'den bağımsızdır.

::: theorem thm:mart-wald (Wald özdeşlikleri)
$\tau$, $\mathbb{E}[\tau] < \infty$ olan bir durma zamanı olsun.

1. $S_\tau$ integrallenebilirdir ve $\mathbb{E}[S_\tau] = \mathbb{E}[\xi_1] \, \mathbb{E}[\tau]$ olur.
2. Ayrıca $\mathbb{E}[\xi_1] = 0$ ve $\operatorname{Var}(\xi_1) = \sigma^2 < \infty$ ise $\mathbb{E}[S_\tau^2] = \sigma^2 \, \mathbb{E}[\tau]$ olur.
:::

::: proof
1. $\mu = \mathbb{E}[\xi_1]$ olsun. $\{\tau \ge i\}$ olayı $\mathcal{F}_{i-1}$ içindedir, bu yüzden $\xi_i$ ondan bağımsızdır. @prop:pexp-random-sum, $\lvert \xi_i \rvert$ terimleri için şunu verir:
$$ \mathbb{E}[W] = \mathbb{E}\lvert \xi_1 \rvert \, \mathbb{E}[\tau] < \infty , \qquad W = \sum_{i=1}^{\tau} \lvert \xi_i \rvert . $$
$S_n - n\mu$ bir martingaldir (@prop:mart-examples, 1. madde; ispatı yalnızca $\xi_{n+1}$'in $\mathcal{F}_n$'den bağımsız olmasını kullanır). Sınırlı $\tau \wedge n$ zamanında @thm:mart-optional-stopping teoreminin 1. maddesi $\mathbb{E}[S_{\tau \wedge n}] = \mu \, \mathbb{E}[\tau \wedge n]$ verir. $n \to \infty$ iken $S_{\tau \wedge n} \to S_\tau$ olur, $\lvert S_{\tau \wedge n} \rvert \le W$ sağlanır ve $\tau \wedge n \uparrow \tau$ olur. Solda baskın yakınsaklık, sağda monoton yakınsaklık özdeşliği verir.

2. Şimdi $S_n^2 - n\sigma^2$ bir martingaldir (@prop:mart-examples, 2. madde, aynı not geçerlidir). Bu yüzden $\mathbb{E}[S_{\tau \wedge n}^2] = \sigma^2 \, \mathbb{E}[\tau \wedge n]$ olur. $D_k = \xi_k \mathbf{1}\{\tau \ge k\}$ olsun; böylece $S_{\tau \wedge n} = \sum_{k \le n} D_k$ olur. $j < k$ için $D_j \mathbf{1}\{\tau \ge k\}$ değişkeni $L^2$ içindedir ve $\mathcal{F}_{k-1}$-ölçülebilirdir. $\xi_k$ ise $\mathcal{F}_{k-1}$'den bağımsızdır ve ortalaması $0$'dır. Dolayısıyla $\mathbb{E}[D_j D_k] = 0$ olur ve $m < n$ için
$$ \mathbb{E}\big[(S_{\tau \wedge n} - S_{\tau \wedge m})^2\big] = \sum_{k=m+1}^n \mathbb{E}[D_k^2] = \sigma^2 \sum_{k=m+1}^n \mathbb{P}(\tau \ge k) . $$
$\sum_k \mathbb{P}(\tau \ge k) = \mathbb{E}[\tau]$ serisi yakınsar, bu yüzden $(S_{\tau \wedge n})$, $L^2$ içinde bir Cauchy dizisidir. $L^2$ içindeki limiti, hemen hemen kesin limiti $S_\tau$ ile aynıdır. Böylece $\mathbb{E}[S_{\tau \wedge n}^2] \to \mathbb{E}[S_\tau^2]$ olur. Sağda monoton yakınsaklık ispatı bitirir.
:::

$\tau$, adil yürüyüşün $1$'e ilk ulaştığı zaman olsun. $\mathbb{E}[\tau]$ sonlu olsaydı birinci özdeşlik $1 = \mathbb{E}[S_\tau] = 0$ verirdi. O hâlde $\mathbb{E}[\tau] = \infty$ olur, oysa hemen hemen kesin olarak $\tau < \infty$'dur.

## Çıkış zamanları

Adımlar $\pm 1$ iken @prop:mart-gambler-ruin, $(0, N)$ aralığından çıkış için $i(N - i)$ ortalama süresini verir. Başka adımlarda yürüyüş ucun ötesine bilinmeyen bir aşma ile atlar. Wald'ın ikinci özdeşliği yine de sınırlar verir.

::: proposition prop:mart-exit-time (Ortalama çıkış zamanı)
$\mathbb{E}[\xi_1] = 0$, $\operatorname{Var}(\xi_1) = \sigma^2 > 0$ ve $\lvert \xi_1 \rvert \le c$ olsun. $a, b > 0$ için $\tau = \min\{n : S_n \notin (-a, b)\}$ olsun. O zaman $\mathbb{E}[\tau] < \infty$ olur ve
$$ \frac{ab}{\sigma^2} \le \mathbb{E}[\tau] \le \frac{(a + c)(b + c)}{\sigma^2} . $$
:::

::: proof
Yürüyüş $(-a, b)$ aralığından en çok $c$ büyüklüğünde bir adımla çıkar, bu yüzden her $n$ için $S_{\tau \wedge n} \in [-a - c, b + c]$ olur. @thm:mart-wald teoreminin 2. maddesindeki gibi, $\sigma^2 \, \mathbb{E}[\tau \wedge n] = \mathbb{E}[S_{\tau \wedge n}^2] \le \big(\max(a, b) + c\big)^2$ olur. Monoton yakınsaklık $\mathbb{E}[\tau] < \infty$ verir. @thm:mart-wald gereğince $\mathbb{E}[S_\tau] = 0$ ve $\mathbb{E}[S_\tau^2] = \sigma^2 \, \mathbb{E}[\tau]$ olur.

Şimdi $S_\tau \le -a$ ya da $S_\tau \ge b$ olduğundan $(S_\tau + a)(S_\tau - b) \ge 0$ olur. Beklenen değer alın ve $\mathbb{E}[S_\tau] = 0$ kullanın: $\mathbb{E}[S_\tau^2] \ge ab$. Ayrıca $-a - c \le S_\tau \le b + c$ olduğundan $(S_\tau + a + c)(S_\tau - b - c) \le 0$ olur ve aynı yolla $\mathbb{E}[S_\tau^2] \le (a + c)(b + c)$ bulunur.
:::

Adımlar $\pm 1$ ve $a$, $b$ tam sayı olduğunda birinci çarpım $0$ olur ve $\mathbb{E}[\tau] = ab$ çıkar. Adımlar $[-1, 1]$ üzerinde düzgün olduğunda $\sigma^2 = \frac13$ ve $c = 1$ olur. Go fonksiyonu `ExitTime`, $a = 3$ ve $b = 7$ için $0$'dan başlayan $100\,000$ yürüyüşü $4$ tohumuyla çalıştırır.

| nicelik | simülasyon | teori |
| --- | --- | --- |
| $\mathbb{E}[\tau]$ | $72.693$ | $63$ ile $96$ arasında |
| $\mathbb{E}[S_\tau]$ | $0.0075$ | $0$ |
| $\mathbb{E}[S_\tau^2] / \sigma^2$ | $72.433$ | $\mathbb{E}[\tau]$ |

Ortalama, $63$ alt sınırı artı aşma için bir terimdir. @fig:mart-exit-time iki durumu da gösterir.

::: figure fig:mart-exit-time {fig=p3-mart-exit-time width=1.0 panels=2}
Ortalama çıkış zamanları, numpy tohumu $9$. (a) Adımları $\pm 1$ olan adil bir yürüyüş, $i$'den başlayıp $0$'a ya da $20$'ye ulaşana kadar: $i(20 - i)$ parabolü ve her çift başlangıçtan $2000$ yürüyüşün ortalamaları (noktalar). (b) Adımları $[-1, 1]$ üzerinde düzgün olan bir yürüyüş, $0$'dan başlayıp $(-a, 10 - a)$ aralığından çıkana kadar: @prop:mart-exit-time sınırları arasındaki bant ve $a = 1, \ldots, 9$ için $2000$ yürüyüşün ortalamaları (noktalar).
:::

::: check chk:mart-wald
1. Hilesiz bir zar ilk $6$ gelene kadar atılıyor. @thm:mart-wald ile atışların toplamının beklenen değerini bulun.
2. @prop:mart-exit-time içinde $a = b$ iken, $c$ ve $\sigma$ sabit kalarak $a \to \infty$ iken sınırlar ne söyler?
3. @thm:mart-wald neden yalnızca $\tau < \infty$ değil, $\mathbb{E}[\tau] < \infty$ ister?
:::

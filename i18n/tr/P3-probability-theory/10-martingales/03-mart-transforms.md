---
title: Bahis stratejileri dönüşüm olarak
source: content/P3-probability-theory/10-martingales/03-mart-transforms.md
source_hash: "af4efa21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir strateji, $n$. turun bahsini $n - 1$. turdan sonra bilinenlerden seçer. $X_n$, her turda $1$ bahis yapan bir oyuncunun serveti ise, $n$. turda $H_n$ bahis yapan bir oyuncu o turda $H_n (X_n - X_{n-1})$ kazanır.

::: definition def:mart-predictable (Öngörülebilir süreç ve martingal dönüşümü)
Her $n \ge 1$ için $H_n$, $\mathcal{F}_{n-1}$-ölçülebilir ise $(H_n)_{n \ge 1}$ sürecine $(\mathcal{F}_n)$ için **öngörülebilir** (predictable) denir. Uyarlanmış bir $(X_n)_{n \ge 0}$ süreci ve öngörülebilir bir $(H_n)$ için, $X$'in $H$ ile **martingal dönüşümü** (martingale transform) şudur:
$$ (H \cdot X)_n = \sum_{k=1}^n H_k (X_k - X_{k-1}) , \qquad (H \cdot X)_0 = 0 . $$ {#eq:mart-transform}
:::

Dönüşüm, kesikli bir stokastik integraldir: $\int H \, dX$. Kayıptan sonra $2$, kazançtan sonra $1$ bahis yapan bir strateji öngörülebilirdir, çünkü $H_k$ yalnızca $k - 1$. atışa bağlıdır.

::: theorem thm:mart-transform (Adil bir oyunu yenemezsiniz)
$(X_n)$ uyarlanmış olsun ve $(H_n)$, $c_n$ sabitleri için $\lvert H_n \rvert \le c_n$ olan öngörülebilir bir süreç olsun.

1. $(X_n)$ bir martingal ise $(H \cdot X)_n$ bir martingaldir.
2. $(X_n)$ bir alt martingal ise ve her $n$ için $H_n \ge 0$ ise $(H \cdot X)_n$ bir alt martingaldir. Aynısı üst martingaller için de geçerlidir.

Özellikle 1. maddede her $n$ için $\mathbb{E}[(H \cdot X)_n] = 0$ olur.
:::

::: proof
$k \le n$ için $H_k$, $\mathcal{F}_{k-1}$-ölçülebilir ve $X_k, X_{k-1}$, $\mathcal{F}_k$-ölçülebilir olduğundan $(H \cdot X)_n$, $\mathcal{F}_n$-ölçülebilirdir. $\lvert H_k (X_k - X_{k-1}) \rvert \le c_k (\lvert X_k \rvert + \lvert X_{k-1} \rvert)$ olduğundan integrallenebilirdir. Sınırlı $H_{n+1}$ değişkeni $\mathcal{F}_n$-ölçülebilir olduğundan, bilinenleri dışarı almak (@thm:cexp-properties, 4. madde) şunu verir:
$$ \mathbb{E}\big[(H \cdot X)_{n+1} - (H \cdot X)_n \bigm| \mathcal{F}_n\big] = \mathbb{E}[H_{n+1} (X_{n+1} - X_n) \mid \mathcal{F}_n] = H_{n+1} \, \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n] . $$
1\. maddede son çarpan $0$'dır. 2. maddede $\ge 0$'dır ve $H_{n+1}$ de öyledir. Üst martingaller için 2. maddeyi $-X$'e uygulayın. $0$ anında değeri $0$ olan bir martingalin ortalaması $0$'dır.
:::

Öngörülebilirlik önemlidir: bahis yapmadan önce atışı bilen bir oyuncu $H_k = X_k - X_{k-1}$ alır ve $n$ hilesiz atışta $n$ kazanır. $H$ üzerindeki sınır yalnızca her terimi integrallenebilir yapar. Örneğin her $n$ için $H_n, X_n \in L^2$ olması da yeterlidir (@exr:mart-transform-l2).

İki katına çıkarma stratejisi, $H_k = 2^{k-1} \mathbf{1}\{\tau \ge k\}$ olan dönüşümdür; burada $\tau$ ilk kazanç atışıdır. $\{\tau \ge k\}$ olayı ilk $k - 1$ atışın kayıp olduğunu söyler, dolayısıyla $H$ öngörülebilirdir ve $\lvert H_k \rvert \le 2^{k-1}$ olur. @thm:mart-transform gereğince kazancın her sabit $n$ anındaki ortalaması $0$'dır. $1$ kazancı yalnızca sınırsız rastgele $\tau$ anında gelir, bu yüzden soru bahislerden durma zamanına kayar.

::: check chk:mart-transforms
1. $H_n = \mathbf{1}\{X_{n-1} > 0\}$, $(X_n)$'nin doğal filtrasyonu için öngörülebilir midir? $H_n = \mathbf{1}\{X_{n+1} > X_n\}$ öngörülebilir midir?
2. Her $X_n \in L^2$ olan bir martingal $X$ ve $H_n = X_{n-1}$ için $(H \cdot X)_n = \frac12\big(X_n^2 - X_0^2 - \sum_{k \le n} (X_k - X_{k-1})^2\big)$ olduğunu gösterin. Adil yürüyüş için bu nedir?
:::

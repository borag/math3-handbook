---
title: "Paley-Zygmund eşitsizliği"
source: content/D4-probabilistic-method/03-second-moment/02-smm-paley.md
source_hash: "6fc866cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:smm-second-moment teoreminin sınırı, $\operatorname{Var} X \ge (\mathbb{E} X)^2$ olduğunda hiçbir şey söylemez; beklenen değeri 1 mertebesinde olan birçok sayım için durum budur. Daha keskin bir sınırın paydasında $\mathbb{E}[X^2]$ vardır.

## Eşitsizlik

::: theorem thm:smm-paley-zygmund (Paley ve Zygmund)
$X \ge 0$, $0 < \mathbb{E}[X^2] < \infty$ olan bir rastgele değişken ve $0 \le \theta < 1$ olsun. O zaman
$$ \mathbb{P}(X > \theta \, \mathbb{E} X) \ge (1 - \theta)^2 \, \frac{(\mathbb{E} X)^2}{\mathbb{E}[X^2]} . $$ {#eq:smm-paley-zygmund}
:::

::: proof
$X \le 1 + X^2$ olduğundan $\mathbb{E} X$ beklenen değeri sonludur. $B$, $\{X > \theta \, \mathbb{E} X\}$ olayı olsun. $X = X \mathbf{1}_{B^c} + X \mathbf{1}_B$ diye ayırın. $B^c$ tümleyeni üzerinde $X \le \theta \, \mathbb{E} X$'tir, dolayısıyla $\mathbb{E}[X \mathbf{1}_{B^c}] \le \theta \, \mathbb{E} X$. $X$ ve $\mathbf{1}_B$ için Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz-expectation) şunu verir:
$$ \mathbb{E}[X \mathbf{1}_B] \le \sqrt{\mathbb{E}[X^2] \, \mathbb{E}[\mathbf{1}_B^2]} = \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)} . $$
İki sınırı toplarız ve $(1 - \theta) \, \mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)}$ elde ederiz. İki taraf da en az 0'dır. Karelerini alıp $\mathbb{E}[X^2] > 0$'a böleriz ve bu @eq:smm-paley-zygmund eşitsizliğini verir.
:::

::: lean thm:smm-paley-zygmund
:::

Bu sonuca **Paley-Zygmund eşitsizliği** (Paley-Zygmund inequality) denir [@paleyzygmund1932]. $\theta = 0$ ile şunu söyler:
$$ \mathbb{P}(X > 0) \ge \frac{(\mathbb{E} X)^2}{\mathbb{E}[X^2]} , \qquad \text{dolayısıyla} \qquad \mathbb{P}(X = 0) \le \frac{\operatorname{Var} X}{\mathbb{E}[X^2]} . $$ {#eq:smm-pz-zero}
$\mathbb{E}[X^2] \ge (\mathbb{E} X)^2$ olduğundan bu sınır hiçbir zaman @eq:smm-second-moment sınırından kötü değildir ve 1'den küçüktür. $G(100, p)$ içindeki $K_4$ kopyaları için bu, @fig:smm-chebyshev içindeki alttaki eğridir ve $c = 2$'de $0.589$ yerine $0.371$ verir.

## Bir permütasyonun sabit noktaları

$\sigma(i) = i$ olduğunda $i$, $[n]$'nin bir $\sigma$ [[permutation|permütasyonunun]] sabit noktasıdır. Hiç sabit noktası olmayan bir permütasyon bir [[derangement|düzensiz sıralamadır]] (@def:derangement). $\sigma$, $n!$ permütasyon arasından düzgün dağılımla seçilsin ve $F$ onun sabit noktalarının sayısı olsun.

::: proposition prop:smm-fixed-points (Sabit noktalar) {lean="none: random permutations as a probability space and their moments; the proof is long"}
$n \ge 2$ olsun. O zaman $\mathbb{E} F = 1$, $\mathbb{E}[F^2] = 2$ ve $\operatorname{Var} F = 1$ olur. @thm:smm-second-moment teoreminin $\mathbb{P}(F = 0)$ için verdiği sınır 1'dir, @thm:smm-paley-zygmund ise şunu verir:
$$ \mathbb{P}(F > \theta) \ge \frac{(1 - \theta)^2}{2} \quad \text{şu değerler için: } 0 \le \theta < 1 , \qquad \text{dolayısıyla} \quad \mathbb{P}(F \ge 1) \ge \frac{1}{2} . $$
:::

::: proof
$A_i$, $\sigma(i) = i$ olayı olsun. $i$'yi sabit bırakan bir permütasyon, öteki $n - 1$ noktanın bir permütasyonudur, dolayısıyla $\mathbb{P}(A_i) = (n - 1)!/n! = 1/n$. Aynı biçimde, $i \ne j$ için $\mathbb{P}(A_i \cap A_j) = (n - 2)!/n! = 1/(n(n - 1))$ olur. Demek ki $\mathbb{E} F = n \cdot (1/n) = 1$. $F^2 = \sum_i \sum_j \mathbf{1}_{A_i} \mathbf{1}_{A_j}$ açılımını yazın. $i = j$ olan $n$ terimin her birinin beklenen değeri $1/n$, $i \ne j$ olan $n(n - 1)$ terimin her birinin beklenen değeri $1/(n(n - 1))$'dir. Dolayısıyla $\mathbb{E}[F^2] = 1 + 1 = 2$ ve $\operatorname{Var} F = 2 - 1 = 1 = (\mathbb{E} F)^2$ olur. Bu yüzden @eq:smm-second-moment, $\mathbb{P}(F = 0) \le 1$ verir. $\mathbb{E} F = 1$ ve $\mathbb{E}[F^2] = 2$ ile @eq:smm-paley-zygmund, iddia edilen sınırdır. $\theta = 0$ için $F > 0$ olayı $F \ge 1$ olayıdır.
:::

Gerçek değer $\mathbb{P}(F \ge 1) = 1 - D_n / n!$'dir; burada $D_n$, düzensiz sıralamaların sayısıdır (@thm:derangement-count). Bu değer $1 - 1/e \approx 0.632$'ye yakınsar (@prop:ie-derangement-limit). Demek ki $1/2$ sınırı gerçek değerden küçük bir çarpanla ayrılır.

@fig:smm-paley, sınırı $n = 10$ ile $F$ için ve $B(20, 1/2)$ binom dağılımlı $X$ için çiziyor. Burada $\mathbb{E} X = 10$ ve $\mathbb{E}[X^2] = \operatorname{Var} X + 100 = 105$'tir. $(1 - \theta)^2 \cdot 100/105$ sınırı $\theta = 0$ yakınında gerçek değere yakındır ve $\theta \to 1$ iken 0'a iner. Gerçek değer ise yalnızca $\mathbb{P}(X \ge 10) \approx 0.588$'e kadar iner.

::: figure fig:smm-paley {fig=d4-smm-paley width=1}
$0 \le \theta < 1$ için Paley-Zygmund sınırı (kesikli) ve gerçek $\mathbb{P}(X > \theta \, \mathbb{E} X)$ olasılığı (düz). (a) 10 noktanın rastgele bir permütasyonunun sabit noktalarının sayısı $F$: gerçek değer her $\theta$ için $\mathbb{P}(F \ge 1) = 0.632$, sınır ise $(1 - \theta)^2/2$'dir. (b) $B(20, 1/2)$ binom dağılımlı bir $X$ değişkeni: gerçek değer basamaklar hâlinde 1'den $0.588$'e iner, sınır ise $(1 - \theta)^2 \cdot 100/105$'tir.
:::

::: check chk:smm-paley
1. Bir $X \ge 0$ değişkeni için $\mathbb{E} X = 3$ ve $\mathbb{E}[X^2] = 18$'dir. @eq:smm-second-moment ve @eq:smm-pz-zero eşitsizliklerinin $\mathbb{P}(X = 0)$ için verdiği sınırları karşılaştırın.
2. @thm:smm-paley-zygmund teoreminin ispatının hangi adımı $X \ge 0$ koşulunu kullanır?
3. @prop:smm-fixed-points önermesinde $A_1$ ile $A_2$ neden bağımsız değildir?
:::

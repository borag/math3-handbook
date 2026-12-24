---
title: Supremum nasıl büyür
source: content/P8-high-dimensional-probability/12-generic-chaining/03-gnc-growth.md
source_hash: "d0b18053"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan itibaren $(X_t)_{t \in T}$ merkezlenmiş bir Gauss sürecidir ve $d$ onun kanonik metriğidir (@def:gcp-canonical-metric). Boş olmayan bir $H \subseteq T$ kümesi için şunu yazarız:
$$ F(H) = \mathbb{E} \sup_{t \in H} X_t , $$ {#eq:gnc-functional}
burada sonsuz kümeler için @eq:gcp-sup-finite kuralı kullanılır. O zaman $F(\{t\}) = 0$ olur ve $H \subseteq H'$ için $F(H) \le F(H')$ olur. Sudakov eşitsizliği $F(T)$'yi tek bir uzaklıkla alttan sınırlar. Her noktanın yakınında ne olduğunu da gören bir biçime ihtiyacımız var.

::: example ex:gnc-clusters (Yüz öbek)
$l, j \le 100$ için $g_l$ ve $g_{l,j}$ bağımsız standart Gauss değişkenleri olsun. $X_{l,j} = g_l + 0.1 \, g_{l,j}$ değişkenleri $100$ öbek oluşturur. Bir öbek için $\mathbb{E} \max_j X_{l,j} = 0.1 \cdot 2.51 = 0.25$, merkezler için $\mathbb{E} \max_l g_l = 2.51$ olur. Bir örneklem $\mathbb{E} \max_{l,j} X_{l,j} \approx 2.76$ verir. İki sayı toplanır. Nedeni şudur: bir öbeğin maksimumu kendi beklenen değerinden yalnızca yaklaşık $0.04$ kadar farklıdır, bu yüzden $g_l$ değeri en büyük olan öbek de $0.25$'lik payının neredeyse tamamını alır.
:::

@fig:gnc-growth bir sonraki önermenin noktalarını ve yuvarlarını gösteriyor. Bölüm 6'daki gibi $B(t, \rho)$, $T$ içindeki açık yuvardır.

::: figure fig:gnc-growth {fig=p8-gnc-growth width=0.62}
Ayrılmış $t_1, \ldots, t_6$ noktalarıyla bir $T$ kümesi (açık renkli). Büyük kesikli çemberlerin yarıçapı $a/2$'dir. Bunlar kesişmez, bu yüzden noktaların uzaklıkları en az $a$'dır. Küçük disklerin yarıçapı $a/r$'dir ve $H_l$, $t_l$ çevresindeki diskin boş olmayan herhangi bir parçasıdır. Burada $r = 6$ alınmıştır.
:::

::: proposition prop:gnc-growth (Supremumun büyümesi) {lean="none: it rests on thm:gcp-sudakov, which has no tie"}
Öyle evrensel $c > 0$ ve $r \ge 2$ sabitleri vardır ki şu özellik sağlanır. $N \ge 2$ ve $a > 0$ olsun, $t_1, \ldots, t_N \in T$ noktaları $l \ne m$ için $d(t_l, t_m) \ge a$ koşulunu sağlasın ve $H_l \subseteq B(t_l, a/r)$ boş olmayan kümeler olsun. O zaman şu geçerlidir:
$$ F\Big( \bigcup_{l \le N} H_l \Big) \ge c \, a \sqrt{\log N} + \min_{l \le N} F(H_l) . $$ {#eq:gnc-growth}
:::

::: proof
@eq:gcp-separated ve ondan sonraki satırlar gereğince, $\mathbb{E} \max_{l \le N} X_{t_l} \ge c_2 a \sqrt{\log N}$ olacak şekilde evrensel bir $c_2 > 0$ sabiti vardır. $c_2 \le 1$ alabiliriz. @eq:gnc-growth eşitsizliğini $r = 2\pi/c_2$ ve $c = c_2/2$ ile gösteririz.

*Sonlu kümeler.* Bütün $H_l$ kümeleri sonlu olsun ve $Y_l = \max_{s \in H_l} (X_s - X_{t_l})$ olsun. O zaman $\mathbb{E} Y_l = F(H_l)$ olur. $s \in H_l$ için $X_s = X_{t_l} + (X_s - X_{t_l})$ olduğundan şunu elde ederiz:
$$ \max_{l} \max_{s \in H_l} X_s = \max_l (X_{t_l} + Y_l) \ge \max_l X_{t_l} + \min_l \mathbb{E} Y_l - \max_l \lvert Y_l - \mathbb{E} Y_l \rvert . $$ {#eq:gnc-growth-split}
$X_s - X_{t_l}$, $s \in H_l$, değişkenleri bir standart Gauss vektörünün doğrusal fonksiyonlarıdır ve standart sapmaları $a/r$'den küçüktür. Bu yüzden $Y_l$, bu vektörün $a/r$ sabitli bir Lipschitz fonksiyonudur. $Y_l$'ye ve $-Y_l$'ye uygulanan @eq:cms-gauss-mgf gereğince, $\sigma = \frac{\pi a}{2r}$ olmak üzere, bütün $\lambda \in \mathbb{R}$ için $\mathbb{E} e^{\lambda (Y_l - \mathbb{E} Y_l)} \le e^{\sigma^2 \lambda^2 / 2}$ olur. $2N$ tane $\pm(Y_l - \mathbb{E} Y_l)$ değişkeni için @prop:sgv-maximum şunu verir:
$$ \mathbb{E} \max_l \lvert Y_l - \mathbb{E} Y_l \rvert \le \sigma \sqrt{2 \log(2N)} \le 2 \sigma \sqrt{\log N} = \frac{\pi a}{r} \sqrt{\log N} , $$
çünkü $2N \le N^2$ olur. @eq:gnc-growth-split eşitsizliğinin beklenen değerini alın:
$$ F\Big( \bigcup_l H_l \Big) \ge \Big( c_2 - \frac{\pi}{r} \Big) a \sqrt{\log N} + \min_l F(H_l) = \frac{c_2}{2} \, a \sqrt{\log N} + \min_l F(H_l) . $$

*Genel kümeler.* $M < \min_l F(H_l)$ olsun. Her $H_l$ kümesinin $F(H_l') > M$ olan sonlu bir $H_l'$ alt kümesi vardır. Bu yüzden $F(\bigcup_l H_l) \ge c a \sqrt{\log N} + M$ olur. $M$'yi $\min_l F(H_l)$ değerine doğru artırın.
:::

Sayısal olarak $\mathbb{E} \max_{l \le N} g_l / \sqrt{\log N}$ en küçük değerini $N = 2$ için alır ve bu, $c_2 = 0.479$ ve $r \approx 13$ verir.

Kısım 12.4 yalnızca @eq:gnc-growth eşitsizliğini kullanır, Gauss dağılımını kullanmaz. Bu yüzden bu özelliğe bir ad veriyoruz. $N = 2^{2^n}$ ile karekök $\sqrt{\log N} = \sqrt{\log 2} \cdot 2^{n/2}$ olur.

::: definition def:gnc-growth (Büyüme koşulu) {lean="none: a condition for this text, not in Mathlib"}
$T$, üzerinde bir $d$ uzaklığı olan bir küme olsun. $F$, $T$'nin boş olmayan alt kümelerini $[0, \infty]$ içine götürsün ve $H \subseteq H'$ için $F(H) \le F(H')$ olsun. Bütün $n \ge 0$, $a > 0$ ve $N = 2^{2^n}$ için aşağıdaki geçerliyse, $F$ fonksiyoneli $c_0 > 0$ ve $r \ge 2$ sabitleriyle **büyüme koşulu**nu (growth condition) sağlar. $t_1, \ldots, t_N \in T$ noktaları $l \ne m$ için $d(t_l, t_m) \ge a$ koşulunu sağlıyorsa ve $H_l \subseteq B(t_l, a/r)$ kümeleri boş değilse, şu geçerlidir:
$$ F\Big( \bigcup_{l \le N} H_l \Big) \ge c_0 \, a \, 2^{n/2} + \min_{l \le N} F(H_l) . $$ {#eq:gnc-growth-condition}
:::

@prop:gnc-growth gereğince @eq:gnc-functional ile verilen fonksiyonel, büyüme koşulunu $c_0 = c \sqrt{\log 2}$ ve evrensel bir $r$ ile sağlar.

::: check chk:gnc-growth
1. @prop:gnc-growth içinde $H_l = \{t_l\}$ alın. Bölüm 8'in hangi teoremi ortaya çıkar?
2. $r$ o kadar küçük olsun ki bir $H$ kümesi bütün $B(t_l, a/r)$ yuvarlarının içinde bulunsun ve bütün $l$ için $H_l = H$ alın. @eq:gnc-growth neden yanlıştır?
:::

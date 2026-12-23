---
title: "Kararlılık"
source: content/C6-signal-processing/01-lti-systems/04-ltis-stability.md
source_hash: "f8c139a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makinedeki bir filtre, daha önce kimsenin görmediği girdiler üzerinde uzun süre çalışır. Sınırlı bir girdi ne zaman her zaman sınırlı bir çıktı verir?

## Sınırlı girdi, sınırlı çıktı

$y[n] = y[n-1] + x[n]$ birikimli toplamının darbe yanıtı $u$ birim basamağıdır. $0$ zamanından başlayan $1, 1, 1, \dots$ girdisi $1$ ile sınırlıdır, ama çıktı $n + 1$'dir. $\lvert x[n] \rvert \le 1$ olan $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$ için $\lvert y[n-1] \rvert \le 1$ sınırından $\lvert y[n] \rvert \le 0.9 + 0.1 = 1$ çıkar. Demek ki bu çıktı $1$ ile sınırlı kalır.

::: definition def:ltis-stable (Kararlı filtre)
Darbe yanıtı $h$ olan bir filtre, her sınırlı $x$ sinyali için $x * h$ evrişimi varsa ve sınırlıysa **sınırlı girdi sınırlı çıktı anlamında kararlı**dır (bounded-input bounded-output stable); buna kısaca kararlı deriz.
:::

::: lean def:ltis-stable
:::

Tanım, bütün girdiler için geçerli bir ortak sabit istemez, ama böyle bir sabit sonuç olarak çıkar.

::: theorem thm:ltis-stability (Kararlılık)
Bir filtre, ancak ve ancak $h$ darbe yanıtı $\ell^1$'deyse kararlıdır. Bu durumda $x \mapsto x * h$ dönüşümü $\ell^\infty$ üzerinde sınırlıdır ve normu tam olarak $\lVert h \rVert_1$'dir.
:::

::: proof
$h \in \ell^1$ ise, $p = \infty$ ile @prop:ltis-convolution-rules[(a)] gereğince çıktı vardır ve $\lVert x * h \rVert_\infty \le \lVert h \rVert_1 \lVert x \rVert_\infty$ olur. Demek ki filtre kararlıdır ve normu en çok $\lVert h \rVert_1$'dir.

Karşıtı için filtre kararlı olsun. $0$ zamanındaki toplamda her çarpımı pozitif yapan girdiyi seçiyoruz:
$$ x[k] = \frac{\overline{h[-k]}}{\lvert h[-k] \rvert} \quad \text{eğer } h[-k] \ne 0, \qquad x[k] = 0 \quad \text{öteki durumda}. $$ {#eq:ltis-worst-input}
Bu sinyal $1$ ile sınırlıdır ve $x[k]\, h[-k] = \lvert h[-k] \rvert$'dir. $(x * h)[0]$ var olduğundan $\sum_k \lvert h[-k] \rvert < \infty$, yani $h \in \ell^1$ olur. $h \ne 0$ için aynı girdide $\lVert x \rVert_\infty = 1$ ve $(x * h)[0] = \lVert h \rVert_1$'dir. Demek ki norm en az $\lVert h \rVert_1$'dir.
:::

::: lean thm:ltis-stability
:::

@fig:ltis-worst-input içindeki resme bakın.

::: figure fig:ltis-worst-input {fig=c6-ltis-worst-input width=1}
Sınırlı girdilerin en kötüsü. (a) $n \ge 0$ için $h[n] = 0.8^n \cos \frac{\pi n}{3}$ darbe yanıtı. (b) Değerleri $1$ ve $-1$ olan ve her $k \le 0$ zamanında $h[-k]$'nin işaretini taşıyan girdi. (c) Çıktı $0$ zamanında $\lVert h \rVert_1 \approx 3.525$ değerine ulaşır. $1$ ile sınırlı hiçbir girdi daha yükseğe çıkamaz.
:::

::: example ex:ltis-norms (Dört filtrenin normları)
Üç komşunun ortalaması ve $\frac14, \frac12, \frac14$ ağırlıkları için $\lVert h \rVert_1 = 1$'dir; $\sum_n 0.1 \cdot 0.9^n = 1$ olduğundan özyineleme için de öyledir. $h \ge 0$ olan her filtre için en kötü girdi bir sabittir.

$h[n] = 0.8^n \cos \frac{\pi n}{3}$ için kosinüs $1, \frac12, -\frac12, -1, -\frac12, \frac12$ değerlerinden geçer. Demek ki büyüklükler üç adım sonra $0.8^3 = 0.512$ çarpanı farkıyla yinelenir ve $\lVert h \rVert_1 = \frac{1 + 0.4 + 0.32}{1 - 0.512} \approx 3.525$ olur. Saf bir ton bu değere ulaşmaz. Bu filtrenin bir tonu en çok büyütmesi $2.793$ katıdır; bu, $\omega \approx 1.056$'da olur.
:::

$y[n] = a\,y[n-1] + x[n]$ özyinelemesi için $n \ge 0$ iken $h[n] = a^n$'dir. Geometrik seri gereğince ancak ve ancak $\lvert a \rvert < 1$ ise kararlıdır ve o zaman normu $\frac{1}{1 - \lvert a \rvert}$'dir.

Her FIR filtre kararlıdır. Bir sonraki kısım $\ell^2$ üzerindeki normu bulur.

::: check chk:ltis-stability
1. $n \ge 0$ için $h[n] = \frac{1}{n+1}$ olan filtre kararlı mıdır? Cevabınızı gösteren sınırlı bir girdi verin.
2. $y[n] = x[n] - x[n-1]$'in $\ell^\infty$ üzerindeki normu nedir? Hangi girdi bu norma ulaşır?
:::

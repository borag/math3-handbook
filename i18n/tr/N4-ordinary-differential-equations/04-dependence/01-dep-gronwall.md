---
title: Grönwall eşitsizliği
source: content/N4-ordinary-differential-equations/04-dependence/01-dep-gronwall.md
source_hash: "1a549222"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, $u(t) \le C + L \int_{a}^t u$ koşulunu sağlayan sürekli bir $u \ge 0$ fonksiyonunun en çok $C e^{L(t - a)}$ olduğunu ispatladı (@thm:gronwall). $C$ sabiti ve $L$ sabiti bu bölüm için fazla katıdır. Bozulmuş denklemlerin iki çözümünün farkı, $t$ ile büyüyen fazladan bir terim içeren bir eşitsizliği sağlar. Bir çözümün türevi ise çözüm boyunca değişen bir katsayı içeren bir eşitsizliği sağlar. Bu kısım genel biçimi ispatlar.

## İntegral biçimi

Varsayım, $u$ fonksiyonunun verilen bir fonksiyon ile $u$'nun kendisinin bir integralinin toplamıyla sınırlı olduğunu söyler. Sonuç, $u$'yu sağ taraftan kaldırır.

::: theorem thm:dep-gronwall (Grönwall eşitsizliği)
$u$, $\alpha$ ve $\beta$ fonksiyonları $[a, b]$ üzerinde sürekli olsun, $\beta \ge 0$ olsun ve şu eşitsizlik sağlansın:
$$ u(t) \le \alpha(t) + \int_a^t \beta(s) u(s) \, ds \qquad \text{şu değerlerin her biri için: } t \in [a, b] . $$ {#eq:dep-gronwall-hyp}
O zaman şu eşitsizlik sağlanır:
$$ u(t) \le \alpha(t) + \int_a^t \alpha(s) \beta(s) \exp\Big( \int_s^t \beta(r) \, dr \Big) \, ds \qquad \text{şu değerlerin her biri için: } t \in [a, b] . $$ {#eq:dep-gronwall-general}
Ayrıca $\alpha$ artan ise $u(t) \le \alpha(t) \exp\big( \int_a^t \beta(r) \, dr \big)$ olur.
:::

::: proof
$v(t) = \int_a^t \beta(s) u(s) \, ds$ ve $B(t) = \int_a^t \beta(r) \, dr$ olsun. Analizin temel teoremine göre $v' = \beta u$ olur. @eq:dep-gronwall-hyp ve $\beta \ge 0$ ile şunu buluruz:
$$ v'(t) = \beta(t) u(t) \le \beta(t) \alpha(t) + \beta(t) v(t) . $$
Böylece $e^{-B(t)} v(t)$ fonksiyonunun türevi $e^{-B(t)} \big( v'(t) - \beta(t) v(t) \big) \le e^{-B(t)} \alpha(t) \beta(t)$ olur. $a$'dan $t$'ye integral alın ve $v(a) = 0$ olduğunu kullanın:
$$ e^{-B(t)} v(t) \le \int_a^t e^{-B(s)} \alpha(s) \beta(s) \, ds . $$
$e^{B(t)}$ ile çarpın. $B(t) - B(s) = \int_s^t \beta$ olduğundan bu, $v(t) \le \int_a^t \alpha(s) \beta(s) e^{\int_s^t \beta} \, ds$ demektir ve $u \le \alpha + v$ olduğundan @eq:dep-gronwall-general çıkar.

$\alpha$ artan ise $s \le t$ için $\alpha(s) \le \alpha(t)$ olur. Bu yüzden @eq:dep-gronwall-general içindeki integral en çok şu değere eşittir:
$$ \alpha(t) \int_a^t \beta(s) e^{B(t) - B(s)} \, ds = \alpha(t) \Big[ -e^{B(t) - B(s)} \Big]_{s = a}^{s = t} = \alpha(t) \big( e^{B(t)} - 1 \big) . $$
O zaman $u(t) \le \alpha(t) + \alpha(t)(e^{B(t)} - 1) = \alpha(t) e^{B(t)}$ olur.
:::

@thm:dep-gronwall ve onun özel hâllerine **Grönwall eşitsizliği** (Grönwall's inequality) deriz. Teorem $u \ge 0$ koşulunu istemez ve $\alpha$ negatif olabilir. $\alpha = C$ ve $\beta = L$ sabit alınırsa N1'in biçimi geri gelir: $u(t) \le C e^{L(t - a)}$. Sınıra ulaşılır: $u(t) = C e^{L(t - a)}$ fonksiyonu varsayımı eşitlikle sağlar.

@fig:dep-gronwall içindeki resim, $C = L = 1$ için varsayımı sağlayan bir fonksiyonu, varsayımın sağ tarafı ve sınırla birlikte gösterir. $U(t) = 1 + \int_0^t u$ sağ tarafı, $u$ ile $e^t$ arasında kalır. İspatın sırası budur: önce $u \le U$, sonra $U$ için bir diferansiyel eşitsizlikle $U \le e^t$.

::: figure fig:dep-gronwall {fig=n4-dep-gronwall width=0.55}
$[0, 2]$ üzerinde $u(t) = \exp\big( t/2 + \tfrac18 \sin 4t \big)$ fonksiyonu; $u' = \tfrac12(1 + \cos 4t) u \le u$ eşitsizliğini ve dolayısıyla $u(t) \le 1 + \int_0^t u$ eşitsizliğini sağlar. Kesik çizgili eğri $U(t) = 1 + \int_0^t u$ sağ tarafıdır, en üstteki eğri ise Grönwall eşitsizliğinin $e^t$ sınırıdır. $t = 2$ için üç değer yaklaşık $3.1$, $4.5$ ve $7.4$'tür.
:::

## Sabit oranlı ve sabit hatalı biçim

İki farklı denklemin iki çözümünün farkı, $t$ ile doğrusal büyüyen bir terim içeren bir varsayımı sağlar. Sonraki biçim bunu ele alır. Mathlib'in `gronwallBound` adıyla kullandığı biçim budur.

::: corollary cor:dep-gronwall-affine (Bir oran ve bir hata)
$u$, $[a, b]$ üzerinde sürekli olsun, $C \ge 0$, $L > 0$ ve $\varepsilon \ge 0$ olsun ve şu eşitsizlik sağlansın:
$$ u(t) \le C + \int_a^t \big( L u(s) + \varepsilon \big) \, ds \qquad \text{şu değerlerin her biri için: } t \in [a, b] . $$
O zaman şu eşitsizlik sağlanır:
$$ u(t) \le C e^{L(t - a)} + \frac{\varepsilon}{L} \big( e^{L(t - a)} - 1 \big) \qquad \text{şu değerlerin her biri için: } t \in [a, b] . $$ {#eq:dep-gronwall-affine}
:::

::: proof
$w = u + \varepsilon / L$ olsun. O zaman şu eşitsizlik sağlanır:
$$ w(t) \le C + \frac{\varepsilon}{L} + L \int_a^t u(s) \, ds + \varepsilon (t - a) = C + \frac{\varepsilon}{L} + L \int_a^t w(s) \, ds . $$
@thm:dep-gronwall, $\alpha = C + \varepsilon/L$ sabiti ve $\beta = L$ ile $w(t) \le (C + \varepsilon/L) e^{L(t - a)}$ verir. $\varepsilon / L$ çıkarın.
:::

::: lean cor:dep-gronwall-affine
:::

Küçük bir $L$ için @eq:dep-gronwall-affine sınırı, $L = 0$ olduğunda varsayımın verdiği $C + \varepsilon (t - a)$ sınırına yakındır. Gerçekten de $L \to 0$ iken $(e^{Lx} - 1)/L \to x$ olur.

## Diferansiyel biçim

Çoğu zaman elimizdeki bilgi türev üzerinde bir sınırdır. $u$ türevlenebilir ise ve $[a, b]$ üzerinde $u' \le \beta u + \gamma$ sağlanıyorsa ($\beta$ ve $\gamma$ sürekli), integral almak $u(t) \le u(a) + \int_a^t \gamma + \int_a^t \beta u$ verir. Bu, @eq:dep-gronwall-hyp varsayımıdır. $\beta \ge 0$ olduğunda teorem uygulanır. Ama diferansiyel biçimde $\beta$'nın işareti önemli değildir ve ispat daha kısadır.

::: proposition prop:dep-gronwall-differential (Diferansiyel biçim)
$u$, $[a, b]$ üzerinde türevlenebilir olsun ve $u'(t) \le \beta(t) u(t)$ sağlansın; burada $\beta$, işareti ne olursa olsun sürekli bir fonksiyondur. O zaman $[a, b]$ üzerinde $u(t) \le u(a) \exp\big( \int_a^t \beta \big)$ olur.
:::

::: proof
$B(t) = \int_a^t \beta$ ile $e^{-B} u$ fonksiyonunun türevi $e^{-B}(u' - \beta u) \le 0$ olur. Böylece $e^{-B(t)} u(t) \le u(a)$ olur.
:::

::: lean prop:dep-gronwall-differential
:::

İntegral biçim $\beta \ge 0$ ister. $[0, 1]$ üzerinde $\beta = -1$ ve $\alpha = 1$ ile $u = \tfrac12$ sabiti $u(t) \le 1 - \int_0^t u = 1 - t/2$ eşitsizliğini sağlar. Teoremin sonucu $\tfrac12 \le e^{-t}$ olurdu ve bu $t = 1$ için yanlıştır. Diferansiyel biçim bu $u$ için uygulanmaz, çünkü $u' = 0$, $-u$'dan küçük ya da ona eşit değildir.

::: example ex:dep-gronwall-norm (Doğrusal bir sistemin çözümünün normu)
$\mathbf{x}$, $[a, b]$ üzerinde $\mathbf{x}' = A(t) \mathbf{x}$ denklemini çözsün; burada $A$ sürekli bir matris fonksiyonudur. İntegral denklemi şu eşitsizliği verir:
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert + \int_a^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds , $$
burada $\lVert A(s) \rVert$ operatör normudur. @thm:dep-gronwall, $\alpha = \lVert \mathbf{x}(a) \rVert$ sabitiyle $\lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert \exp \int_a^t \lVert A(s) \rVert \, ds$ verir. Sabit bir matris için bu, Bölüm 2'deki sınır olan $\lVert e^{(t - a)A} \mathbf{x}(a) \rVert \le e^{(t - a) \lVert A \rVert} \lVert \mathbf{x}(a) \rVert$ eşitsizliğidir.
:::

::: check chk:dep-gronwall
1. Sürekli bir $u$ fonksiyonu $[0, 1]$ üzerinde $u(t) \le 2 + \int_0^t 3u(s) \, ds$ eşitsizliğini sağlıyor. $u(1)$ için bir sınır verin.
2. Sürekli bir $u$ fonksiyonu $[0, 2]$ üzerinde $u(t) \le t + \int_0^t u(s) \, ds$ eşitsizliğini sağlıyor. @cor:dep-gronwall-affine ile $u(t)$ için bir sınır verin.
3. Grönwall eşitsizliğinin sınırı genel olarak neden iyileştirilemez?
:::

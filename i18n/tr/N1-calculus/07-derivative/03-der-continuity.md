---
title: Türevlenebilir fonksiyonlar süreklidir
source: content/N1-calculus/07-derivative/03-der-continuity.md
source_hash: "dbb4e78d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunun grafiğinde $a$ noktasındaki bir sıçrama, fark bölümünü büyük yapar. Bölüm 5'teki $H$ basamak fonksiyonu için, yani $x < 0$ iken $H(x) = 0$ ve $x \ge 0$ iken $H(x) = 1$ için, 0'daki fark bölümü $h < 0$ olduğunda $\big(H(h) - H(0)\big)/h = -1/h$ olur. Bu fark bölümü 0'ın yakınında sınırlı değildir, bu yüzden $H$'nin 0'da türevi yoktur. Aşağıdaki teorem bunun genel durum olduğunu söyler.

::: theorem thm:differentiable-continuous (Türevlenebilir fonksiyonlar süreklidir)
$f$ fonksiyonu $a$ noktasında türevlenebilirse, $f$ bu noktada süreklidir.
:::

::: proof
0'a yakın $h \ne 0$ için,
$$ f(a + h) - f(a) = \frac{f(a + h) - f(a)}{h} \cdot h . $$
$h \to 0$ iken birinci çarpan $f'(a)$'ya, ikinci çarpan 0'a yakınsar. @prop:cont-limit-algebra gereğince çarpım $f'(a) \cdot 0 = 0$'a yakınsar. Böylece $\lim_{h \to 0} f(a + h) = f(a)$ olur, bu da $f$'nin $a$'da sürekli olması demektir.
:::

::: lean thm:differentiable-continuous
:::

Bunun karşıtı yanlıştır. Sürekli bir fonksiyonun türevi üç yolla olmayabilir ve @fig:der-corner bunlardan ikisini gösterir.

::: figure fig:der-corner {fig=n1-corner width=1}
0'da türevi olmayan iki sürekli fonksiyon. (a) $|x|$: sağdan gelen kesenlerin hepsinin eğimi 1, soldan gelenlerin eğimi $-1$'dir ve teğet olan tek bir doğru yoktur. (b) $\sqrt[3]{x}$: orijinden geçen kesenler giderek dikleşir ve grafiğin düşey bir teğeti vardır; bu teğet $y = mx + c$ biçiminde bir doğru değildir.
:::

**Bir köşe.** $f(x) = |x|$ için 0'daki fark bölümü $|h|/h$ olur. Bu, $h > 0$ iken $1$, $h < 0$ iken $-1$'dir. Tek yönlü limitler vardır ve birbirinden farklıdır, bu yüzden limit yoktur (@prop:cont-two-sides). Sağ türev $f'_+(0) = 1$ ve sol türev $f'_-(0) = -1$, grafiğin iki yarısının eğimleridir. Genel olarak, $f$ bir iç nokta olan $a$'da ancak ve ancak iki tek yönlü türev de var ve eşitse türevlenebilirdir. Bu da yine @prop:cont-two-sides sonucudur.

**Düşey bir teğet.** $f(x) = \sqrt[3]{x}$ için 0'daki fark bölümü $\sqrt[3]{h}/h = 1/\sqrt[3]{h^2}$ olur ve $h \to 0$ iken sonsuza ıraksar. Kesenler düşey eksene yaklaşır. Grafiğin 0'da düşey bir teğeti olduğunu söyleriz, ama $f$ orada türevlenebilir değildir: türev bir gerçek sayıdır ve $\infty$ gerçek sayı değildir. Aynısı 0'da sağdan $\sqrt x$ için de geçerlidir.

**Bir salınım.** $g(0) = 0$ olmak üzere $g(x) = x \sin(1/x)$ için (Bölüm 16 $\sin$'i tanımlar; biz yalnızca $|\sin t| \le 1$ eşitsizliğini ve @ex:cont-sequential-no-limit içindeki değerleri kullanırız) 0'daki fark bölümü şudur:
$$ \frac{g(h) - g(0)}{h} = \sin\frac 1h , $$
ve bunun $h \to 0$ iken limiti yoktur (@ex:cont-sequential-no-limit). Böylece $g$, 0'da süreklidir (@ex:cont-x-sin) ama orada türevlenebilir değildir. Bir $x$ çarpanı daha bunu değiştirir. $k(0) = 0$ olmak üzere $k(x) = x^2 \sin(1/x)$ için 0'daki fark bölümü $h \sin(1/h)$ olur ve $|h \sin(1/h)| \le |h|$ sağlanır. @prop:cont-squeeze gereğince fark bölümü 0'a yakınsar, yani $k'(0) = 0$ olur. @exr:der-x2-sin, $k'$ türevinin her noktada var olduğunu ama 0'da sürekli olmadığını gösterir.

Bu aksaklıklar tek tek noktalardadır. 1872'de Weierstrass, $\mathbb{R}$ üzerinde hiçbir noktada türevi olmayan sürekli bir fonksiyon verdi [@oconnor1998w]. Grafiğinde her ölçekte köşeler vardır. Bölüm 14 böyle bir fonksiyonu, sürekli fonksiyonlardan oluşan bir serinin toplamı olarak kurar.

::: pitfall pit:der-formula-at-point
$a$'dan farklı $x$ noktalarında $f'(x)$ için bulunan bir formül, $f'(a)$ hakkında hiçbir şey söylemez. $x \ne 0$ için $f(x) = x^2$ ve $f(0) = 1$ olsun. $x \ne 0$ için fonksiyon, $x$'in yakınında $x^2$ ile aynıdır, bu yüzden $f'(x) = 2x$ olur ve $x \to 0$ iken $2x \to 0$ olur. Ama $f$, 0'da sürekli değildir, bu yüzden @thm:differentiable-continuous gereğince orada türevi yoktur. Özel bir noktada @def:derivative içindeki fark bölümüne geri dönün.
:::

::: check chk:der-continuity
1. $f(x) = |x^2 - 4|$ fonksiyonunun 2'deki tek yönlü türevlerini bulun. $f$, 2'de türevlenebilir mi?
2. $x \le 1$ için $f(x) = x^2$ ve $x > 1$ için $f(x) = 2x - 1$ olsun. $f$, 1'de türevlenebilir mi?
3. $x|x|$ fonksiyonu 0'da türevlenebilir mi? Fark bölümünü kullanın.
:::

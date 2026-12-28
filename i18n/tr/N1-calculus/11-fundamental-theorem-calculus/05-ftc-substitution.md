---
title: Değişken değiştirme
source: content/N1-calculus/11-fundamental-theorem-calculus/05-ftc-substitution.md
source_hash: "caaa8b78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zincir kuralı, ikinci hesaplama kuralını verir. Okulda bu kural “$u = g(x)$ ve $du = g'(x) \, dx$ alın” kuralıdır. İşte onun arkasındaki teorem.

::: theorem thm:substitution (Değişken değiştirme)
$g$, $[a, b]$ üzerinde türevlenebilir olsun ve $g'$ türevi sürekli olsun. $f$, $g([a, b])$ kümesini içeren bir $J$ aralığında sürekli olsun. O zaman
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du . $$ {#eq:ftc-substitution}
:::

::: proof
$g$ fonksiyonu $[a, b]$ üzerinde süreklidir. Bu yüzden uç değer teoremi (@thm:extreme-value) ve ara değer teoremi (@thm:intermediate-value) gereğince, $g([a, b])$ görüntüsü $J$ içinde kalan kapalı bir $[p, q]$ aralığıdır. $p = q$ ise $g$ sabittir, $g' = 0$ olur ve @eq:ftc-substitution eşitliğinin iki tarafı da 0'dır. Şimdi $p < q$ olsun.

$f$ ve $g$ fonksiyonlarını $\mathbb{R}$'ye genişletiriz. Böylece açık aralıklarda ifade edilen @thm:chain-rule zincir kuralı uygulanabilir. $u < p$ için $\tilde f(u) = f(p)$, $p \le u \le q$ için $\tilde f(u) = f(u)$ ve $u > q$ için $\tilde f(u) = f(q)$ olsun. Bu fonksiyon $\mathbb{R}$ üzerinde süreklidir. $x < a$ için $\tilde g(x) = g(a) + g'(a)(x - a)$, $[a, b]$ üzerinde $\tilde g(x) = g(x)$ ve $x > b$ için $\tilde g(x) = g(b) + g'(b)(x - b)$ olsun. $a$ ve $b$ noktalarındaki tek yönlü türevler iki yanda da uyuşur, bu yüzden $\tilde g$ fonksiyonu $\mathbb{R}$ üzerinde türevlenebilirdir.

$u \in \mathbb{R}$ için $F(u) = \int_{p}^{u} \tilde f$ olsun ve yön kuralı @eq:ri-additivity-any-order kullanılsın. Her $[-r, r]$ aralığında @cor:ftc-continuous gereğince $F$, $\mathbb{R}$ üzerinde türevlenebilirdir ve $F' = \tilde f$ olur. Zincir kuralı, $[a, b]$ içindeki her $x$ için şunu verir:
$$ (F \circ \tilde g)'(x) = \tilde f\big( \tilde g(x) \big) \, \tilde g'(x) = f\big( g(x) \big) \, g'(x) , $$
burada $a$ ve $b$ noktalarında tek yönlü türevler kullanılır. Sağ taraf $[a, b]$ üzerinde sürekli olduğundan integrallenebilirdir. İkinci biçim (@thm:ftc-second) şunu verir:
$$ \int_a^b f\big( g(x) \big) \, g'(x) \, dx = F\big( g(b) \big) - F\big( g(a) \big) = \int_{g(a)}^{g(b)} f(u) \, du , $$
burada son adım, @eq:ri-additivity-any-order biçimindeki toplamsallıktır.
:::

::: lean thm:substitution
:::

Teorem, $g$ fonksiyonunun artan, hatta birebir olmasını gerektirmez. $g$ yükselip geri dönerse, sağdaki integral $g$'nin iki kez kapladığı kısımda zıt işaretlerle iki kez alınır ve bu katkılar birbirini götürür. Yön kuralıyla birlikte $g(b) < g(a)$ durumuna da izin verilir.

## Resim

@fig:ftc-substitution-stretch kuralı artan bir $g$ için gösteriyor. $u = g(x)$ dönüşümü $[a, b]$ aralığını $[g(a), g(b)]$ aralığına uzatır. $x$ yakınındaki $\Delta x$ genişliğindeki kısa bir parça, $g(x)$ yakınında yaklaşık $g'(x) \Delta x$ genişliğinde bir parçaya gider. Bu yüzden görüntü parçası üzerinde $f(g(x))$ yüksekliğindeki bir dikdörtgenin alanı, özgün parça üzerinde $f(g(x)) g'(x)$ yüksekliğindeki bir dikdörtgenin alanıyla yaklaşık aynıdır. $g'(x)$ çarpanı uzatmayı dengeler.

::: figure fig:ftc-substitution-stretch {fig=n1-substitution-stretch width=1}
$[0, 2]$ üzerinde $f(u) = 1 + 0.6u - 0.2u^2$ ile $u = g(x) = x^2/2$ değişken değiştirmesi. (a) $[0, 2]$ üzerinde $f(g(x)) \, g'(x)$ altındaki bölge. (b) $[g(0), g(2)] = [0, 2]$ üzerinde $f$ altındaki bölge. $x_k = k/4$ işaretleri (a)'da eşit aralıklıdır. Görüntüleri $u_k = x_k^2/2$ ise (b)'de 0 yakınında sıkışır, 2 yakınında açılır. İki bölgenin alanı da $8/3$'tür.
:::

## Kuralı soldan sağa kullanmak

İlk kullanımda @eq:ftc-substitution eşitliğinin sol tarafını tanırsınız: $g(x)$'in bir fonksiyonu çarpı $g'(x)$ türevi.

::: example ex:ftc-substitution-forward ($g$ ve türevini tanımak)
1. $\int_0^1 x (1 + x^2)^3 \, dx$ integralinde $g(x) = 1 + x^2$ alın; $g'(x) = 2x$ olur. $f(u) = u^3/2$ alın. O zaman
$$ \int_0^1 x (1 + x^2)^3 \, dx = \int_1^2 \frac{u^3}{2} \, du = \Big[ \frac{u^4}{8} \Big]_1^2 = \frac{16 - 1}{8} = \frac{15}{8} . $$
2. $\int_0^2 x \sqrt{1 + x^2} \, dx$ integralinde aynı $g$ ve $f(u) = \sqrt{u}/2$ şunu verir:
$$ \int_1^5 \frac{\sqrt{u}}{2} \, du = \Big[ \frac{u^{3/2}}{3} \Big]_1^5 = \frac{5 \sqrt5 - 1}{3} \approx 3.393 . $$
:::

Okuldaki $du = g'(x) \, dx$ gösterimi, $g'(x)$ çarpanı için bir hatırlatıcıdır. Sınırları değiştirmeyi unutmayın: $x = a$ olduğunda $u = g(a)$ olur.

::: corollary cor:ftc-linear-substitution (Doğrusal değişken değiştirmeler)
$f$, $c a + d$ ve $c b + d$ noktalarını ve aralarındaki bütün noktaları içeren bir aralıkta sürekli olsun ve $c \ne 0$ olsun. O zaman
$$ \int_a^b f(c x + d) \, dx = \frac1c \int_{ca + d}^{cb + d} f(u) \, du . $$
Özel olarak $\int_a^b f(x + d) \, dx = \int_{a + d}^{b + d} f(u) \, du$ (bir kaydırma) ve $\int_a^b f(c x) \, dx = \frac1c \int_{ca}^{cb} f(u) \, du$ (bir uzatma).
:::

::: proof
@thm:substitution teoremini, $g'(x) = c$ olan $g(x) = c x + d$ fonksiyonuna ve $f/c$ fonksiyonuna uygulayın.
:::

::: lean cor:ftc-linear-substitution
:::

## Kuralı sağdan sola kullanmak

İkinci kullanımda $\int_\alpha^\beta f(u) \, du$ ile başlarsınız ve seçtiğiniz bir $g$ fonksiyonu için $u = g(x)$ koyarsınız. $g(a) = \alpha$ ve $g(b) = \beta$ olan $a$ ve $b$ değerlerine ihtiyacınız vardır. O zaman @eq:ftc-substitution eşitliği sağdan sola $\int_a^b f(g(x)) g'(x) \, dx$ verir.

::: example ex:ftc-substitution-backward (Kökü yok eden bir değişken değiştirme)
$\int_0^3 \frac{u}{\sqrt{1 + u}} \, du$ integralini hesaplamak için $[1, 2]$ üzerinde $u = g(x) = x^2 - 1$ koyun. O zaman $g(1) = 0$, $g(2) = 3$, $g'(x) = 2x$ ve $x \ge 1$ için $\sqrt{1 + g(x)} = x$ olur. Böylece
$$ \int_0^3 \frac{u}{\sqrt{1 + u}} \, du = \int_1^2 \frac{x^2 - 1}{x} \, 2x \, dx = \int_1^2 (2x^2 - 2) \, dx = \Big[ \frac{2x^3}{3} - 2x \Big]_1^2 = \frac{8}{3} . $$
:::

::: pitfall pit:ftc-substitution-domain
Değişken değiştirmedeki fonksiyon, bütün $[a, b]$ aralığında türevlenebilir olmalıdır. İntegrand pozitif olduğundan $\int_{-1}^1 \frac{dx}{1 + x^2}$ integrali pozitiftir. $x = 1/u$ koyun. Biçimsel olarak $dx = -du/u^2$ ve $\frac{1}{1 + x^2} = \frac{u^2}{u^2 + 1}$ olur. Yeni sınırlar $u = -1$ ve $u = 1$'dir ve hesap şunu verir:
$$ \int_{-1}^{1} \frac{u^2}{1 + u^2} \cdot \Big( -\frac{1}{u^2} \Big) \, du = -\int_{-1}^1 \frac{du}{1 + u^2} , $$
yani integral kendi negatifine eşit olurdu ve 0 çıkardı. Hata şudur: $x = 1/u$ dönüşümü $u = 0$ noktasında tanımsızdır. Bu yüzden $[-1, 1]$ üzerinde, aralığı bu biçimde $[-1, 1]$ aralığına gönderen türevlenebilir bir $g$ yoktur.
:::

::: check chk:ftc-substitution
1. $u = 1 + x^3$ ile $\int_0^1 x^2 (1 + x^3)^4 \, dx$ integralini hesaplayın.
2. @cor:ftc-linear-substitution sonucunu kullanarak $\int_0^1 (2x + 1)^5 \, dx$ integralini hesaplayın.
3. $f$, $[-c, c]$ üzerinde sürekli olsun ve tek fonksiyon olsun, yani $f(-x) = -f(x)$. $u = -x$ değişken değiştirmesini kullanarak $\int_{-c}^{c} f = 0$ olduğunu gösterin.
:::

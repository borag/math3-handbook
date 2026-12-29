---
title: Gerçek sayılarla ters çevirme
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/05-lopc-post-widder.md
source_hash: "a41df8f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktada toplanan yoğunluklar

Bromwich integrali $F$'yi karmaşık düzlemdeki bir doğru üzerinde gerektirir. Ama @thm:lopc-lerch gereğince $F$'nin pozitif eksen üzerindeki değerleri $f$'yi belirler. $f$ için yalnızca gerçek sayıları kullanan bir formül de vardır.

@eq:lopc-derivative gereğince $n$. mertebeden türev, işaret dışında, $f(u)$'nun $u^n e^{-su}$ ağırlığıyla integralidir. Bu ağırlığın tepesi $u = \frac ns$'dedir. $s = \frac nt$ için tepe $t$'dedir ve büyük $n$ için dardır. Bu yüzden $t > 0$ ve $n = 1, 2, \dots$ için şöyle olsun:
$$ L_n f(t) = \frac{(-1)^n}{n!} \Big( \frac nt \Big)^{n+1} F^{(n)}\Big( \frac nt \Big) . $$ {#eq:lopc-widder-operator}
Bu, $\frac nt > \sigma_c$ ise anlamlıdır, dolayısıyla her $t$ için bütün büyük $n$'lerde tanımlıdır. @eq:lopc-derivative içinde $u = tv$ değişken değiştirmesi şunu verir:
$$ L_n f(t) = \int_0^\infty k_n(v) \, f(tv) \, dv , \qquad k_n(v) = \frac{n^{n+1}}{n!} \, v^n e^{-nv} . $$ {#eq:lopc-widder-kernel}
@fig:lopc-widder $k_n$ yoğunluklarını gösteriyor. Gama fonksiyonu için Euler integrali gereğince
$$ \int_0^\infty v^j k_n(v) \, dv = \frac{(n + j)!}{n! \, n^j} \qquad (j = 0, 1, 2, \dots) . $$ {#eq:lopc-widder-moments}
$j = 0$ için bu 1'dir. Demek ki $L_n f(t)$, $f$'nin $t$ yakınındaki değerlerinin bir ortalamasıdır.

::: figure fig:lopc-widder {fig=n23-lopc-widder width=0.85}
$n = 5$, $20$ ve $80$ için $k_n(v) = \frac{n^{n+1}}{n!} v^n e^{-nv}$ yoğunlukları. Her biri en büyük değerini $v = 1$'de alır, bu yaklaşık $\sqrt{n/(2\pi)}$'dir. Standart sapma $\sqrt{n + 1}/n$'dir. $n$ mertebesi dört katına çıkınca tepenin genişliği yaklaşık yarıya iner.
:::

$k_n$ için tepeden uzakta bir sınır gerekir. $\varphi(v) = v e^{1 - v}$ olsun. Bu fonksiyon $[0, 1]$ üzerinde 0'dan 1'e artar ve $[1, \infty)$ üzerinde azalır. $n! \ge (\frac ne)^n$ olduğundan
$$ k_n(v) = \frac{n^{n+1}}{n! \, e^n} \, \varphi(v)^n \le n \, \varphi(v)^n . $$ {#eq:lopc-widder-bound}

::: theorem thm:lopc-post-widder (Post ve Widder) {lean="none: Mathlib has no inversion formula with derivatives of the transform"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun ve dönüşümü en az bir noktada yakınsasın.

1. $f$, $t > 0$'da sürekliyse $n \to \infty$ iken $L_n f(t) \to f(t)$'dir. $f$ açık bir $J \subseteq (0, \infty)$ aralığında sürekliyse yakınsaklık $J$'nin her kompakt alt kümesi üzerinde düzgündür.
2. $f'(t)$ ve $f''(t)$ gibi iki sayıyla, $u \to t$ iken $f(u) = f(t) + f'(t) (u - t) + \frac12 f''(t) (u - t)^2 + o\big( (u - t)^2 \big)$ ise
$$ L_n f(t) = f(t) + \frac1n \Big( t f'(t) + \frac{t^2}{2} f''(t) \Big) + o\Big( \frac1n \Big) \qquad (n \to \infty) . $$ {#eq:lopc-widder-error}
:::

Birinci madde **Post-Widder formülü** (Post-Widder formula) adını taşır:
$$ f(t) = \lim_{n \to \infty} \frac{(-1)^n}{n!} \Big( \frac nt \Big)^{n+1} F^{(n)}\Big( \frac nt \Big) . $$ {#eq:lopc-post-widder}
İkinci maddenin varsayımı, $f$'nin $t$'de iki türevi varsa sağlanır. İspat, $k_n$ yoğunluğu için Laplace yöntemidir. Yalnızca sağdaki uzak kısım özen ister, çünkü orada integral yalnızca koşullu yakınsayabilir.

::: proof
$K$, $(0, \infty)$'un kompakt bir alt kümesi olsun ve dönüşümün yakınsadığı gerçek bir $s_0 > 0$ alalım. $0 < \eta < 1$ ve $q = \max(\varphi(1 - \eta), \varphi(1 + \eta)) < 1$ olsun.

*Sol kısım.* $0 \le v \le 1 - \eta$ için @eq:lopc-widder-bound gereğince $k_n(v) \le n q^n$'dir. Demek ki $t \in K$ için
$$ \int_0^{1 - \eta} k_n(v) \, |f(tv)| \, dv \le n q^n \, \frac1t \int_0^t |f(u)| \, du , $$
ve bu, $t \in K$ için düzgün olarak 0'a yakınsar.

*Sağ kısım.* $\rho$, @eq:lopc-rest içindeki gibi ve $R = \sup_{t \ge 0} |\rho(t)|$ olsun. Şöyle yazarız:
$$ k_n(v) f(tv) = h(v) \, e^{-s_0 tv} f(tv) , \qquad h(v) = k_n(v) \, e^{s_0 tv} . $$
$v \ge 1 + \eta$ için $\ln h$'nin türevi $\frac nv - n + s_0 t \le -\frac{n\eta}{1 + \eta} + s_0 t$'dir. Büyük $n$ için bu, bütün $t \in K$ için negatiftir. Demek ki $h$, $[1 + \eta, \infty)$ üzerinde azalır ve $v \to \infty$ iken $h(v) \to 0$'dır. $-\frac1t \rho(tv)$ fonksiyonunun türevi hemen hemen her yerde $e^{-s_0 tv} f(tv)$'dir. Kısmi integrasyon şunu verir:
$$ \Big| \int_{1 + \eta}^\infty k_n(v) f(tv) \, dv \Big| \le \frac Rt \Big( h(1 + \eta) + \int_{1 + \eta}^\infty |h'(v)| \, dv \Big) = \frac{2R}{t} \, h(1 + \eta) . $$
Sağ taraf en çok $\frac{2R}{t} \, n q^n e^{2 s_0 t}$'dir. Bu, $t \in K$ için düzgün olarak 0'a yakınsar.

*Madde 1.* İki adım da, $L_n 1 = 1$ olan 1 fonksiyonuna da uygulanır. Demek ki $k_n$'nin $|v - 1| \ge \eta$ üzerindeki integrali 0'a yakınsar. Demek ki
$$ |L_n f(t) - f(t)| \le \sup_{|v - 1| \le \eta} |f(tv) - f(t)| + o(1) . $$
$f$, $K$ üzerinde sınırlıysa $o(1)$ terimi $t \in K$ için düzgündür. $f$, $t$'de sürekliyse $K = \{t\}$ alırız ve supremum küçük $\eta$ için istediğimiz kadar küçüktür. $f$, $J$ üzerinde sürekliyse ve $K \subset J$ kompaktsa $f$, $K$'nin $J$ içindeki kompakt bir komşuluğunda düzgün süreklidir. Demek ki $\eta \to 0$ iken supremum $t \in K$ için düzgün olarak 0'a yakınsar.

*Madde 2.* $j = 1, 2$ için @eq:lopc-widder-moments formülünden
$$ \int_0^\infty (v - 1) \, k_n(v) \, dv = \frac1n , \qquad \int_0^\infty (v - 1)^2 \, k_n(v) \, dv = \frac{(n+1)(n+2)}{n^2} - \frac{2(n + 1)}{n} + 1 = \frac{n + 2}{n^2} . $$ {#eq:lopc-widder-variance}
$p(u)$, $f(t) + f'(t)(u - t) + \frac12 f''(t) (u - t)^2$ polinomu olsun. Bu formüller gereğince
$$ L_n p(t) = f(t) + \frac{t f'(t)}{n} + \frac{t^2 f''(t)}{2} \cdot \frac{n + 2}{n^2} , $$
ve bu, @eq:lopc-widder-error biçimindedir. $\varepsilon > 0$ olsun. $|v - 1| \le \eta$ için $|f(tv) - p(tv)| \le \varepsilon (v - 1)^2$ olan bir $\eta$ vardır. $k_n(v) (f - p)(tv)$'nin integralinin bu kısmı en çok $\varepsilon \frac{n + 2}{n^2} \le \frac{3\varepsilon}{n}$'dir. $|v - 1| \ge \eta$ olan kısımlar, $f - p$'ye uygulanan ilk iki adım gereğince $O(n q^n)$'dir. Demek ki büyük $n$ için $n \, |L_n f(t) - L_n p(t)| \le 4\varepsilon$'dur.
:::

## İspatlar için iyi, sayılar için kötü

::: example ex:lopc-post-widder ($e^{-t}$ için hata)
$f(t) = e^{-t}$ için $F(s) = \frac{1}{s + 1}$ ve $F^{(n)}(s) = \frac{(-1)^n n!}{(s + 1)^{n+1}}$'dir. Demek ki
$$ L_n f(t) = \Big( \frac{n/t}{1 + n/t} \Big)^{n+1} = \Big( 1 + \frac tn \Big)^{-n-1} , $$
ve limit iyi bilinen bir limittir. $t = 1$'de:

| $n$ | $L_n f(1)$ | $L_n f(1) - e^{-1}$ | $-\frac{1}{2n} e^{-1}$ |
| --- | --- | --- | --- |
| 10 | 0.3504939 | -0.0173855 | -0.0183940 |
| 100 | 0.3660507 | -0.0018287 | -0.0018394 |

Limit $e^{-1} = 0.3678794$'tür. Son sütun, hatanın ilk terimi olan $\frac1n (t f' + \frac12 t^2 f'')$'dir. Mertebenin on katıyla bir basamak kazanırız.
:::

$\frac1n$ büyüklüğünde bir hata, zorluklardan biridir. Öteki, $n$. mertebeden türevdir. $F$ yalnızca bir miktar hata taşıyan değerleriyle biliniyorsa yüksek mertebeli bir sayısal türev işe yaramaz. Türevlerin kesin değeri bir kuvvet serisinden gelebilir ve bu, bazı fonksiyonlar için bir yoldur. Sayılar için @sec:lopc-talbot kısmının konturunu kullanırız.

İspatlar için formül mükemmeldir. Örneğin dönüşümü bütün $n$'ler ve bütün büyük $s$'ler için $(-1)^n F^{(n)}(s) \ge 0$ koşulunu sağlayan sürekli bir $f$ için $(0, \infty)$ üzerinde $f \ge 0$ olduğunu gösterir. Sonraki kısım hangi $F$ fonksiyonlarının bu özelliği taşıdığını sorar.

::: pitfall pit:lopc-widder-order (Mertebe $t$'ye göre büyük olmalıdır)
$L_n f(t)$ sayısı $F$'yi $\frac nt$ noktasının yakınında kullanır. $\frac nt$, $\sigma_c$'den büyük değilse anlamı yoktur. $f(t) = e^{2t}$ ve $t = 10$ için $n > 20$ gerekir. Burada $L_n f(t) = \big( 1 - \frac{2t}{n} \big)^{-n-1}$'dir. Bu, ancak $\frac{(2t)^2}{n} = \frac{400}{n}$ küçükse $e^{2t}$'ye yakındır, dolayısıyla $n$ binler düzeyinde olmalıdır.
:::

::: check chk:lopc-post-widder
1. $f(t) = t$ için $L_n f(t)$'yi bulun. Hatayı @eq:lopc-widder-error ile karşılaştırın.
2. $[0, 1)$ üzerinde $f = 0$ ve $[1, \infty)$ üzerinde $f = 1$ olsun. @thm:lopc-post-widder, $t < 1$ ve $t > 1$ için $L_n f(t)$ hakkında ne söyler?
3. @eq:lopc-widder-kernel ile şunu gösterin: $f$ sürekli ve $M$ ile sınırlıysa $|F^{(n)}(s)| \le \frac{M \, n!}{s^{n+1}}$'dir. @eq:lopc-derivative eşitliğinin doğrudan kestirimi aynı sınırı verir mi?
:::

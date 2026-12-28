---
title: "Limit kuralları"
source: content/S24-precalculus/08-sequence-limits/03-sql-rules.md
source_hash: "fc252bbd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $\varepsilon$ için bir $N$ bulmak işe yarar ama yavaştır. Bu kısımda birkaç kuralı bir kez ispatlayıp sonra hep kullanacağız. Sonra toplamların, çarpımların ve bölümlerin limitleri, parçalarının limitlerinden çıkar ve çoğu limit için hiç $\varepsilon$ gerekmez.

## Toplamlar, çarpımlar ve bölümler

::: theorem thm:sql-rules (Limit kuralları)
$a_n \to A$ ve $b_n \to B$ olsun ve $c$ bir sayı olsun. O hâlde

1. $a_n + b_n \to A + B$ ve $a_n - b_n \to A - B$;
2. $c\,a_n \to cA$;
3. $a_n b_n \to AB$;
4. $B \ne 0$ ise belli bir indisten sonra $b_n \ne 0$ olur ve $\frac{a_n}{b_n} \to \frac{A}{B}$.
:::

::: proof
1. $\varepsilon > 0$ olsun. $n \ge N_1$ için $|a_n - A| < \frac{\varepsilon}{2}$ olacak bir $N_1$ vardır ve $n \ge N_2$ için $|b_n - B| < \frac{\varepsilon}{2}$ olacak bir $N_2$ vardır. $N$, bu ikisinden büyük olanı olsun. $n \ge N$ için @thm:ieq-triangle şunu verir:
$$ |(a_n + b_n) - (A + B)| \le |a_n - A| + |b_n - B| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$
Fark için de aynıdır, çünkü $-b_n \to -B$ olur ve bu, 2. maddenin $c = -1$ durumudur.

2. Bu, 3. maddenin $a_n = c$ sabit dizisiyle yazılmış hâlidir.

3. Şunu yazın:
$$ a_n b_n - AB = a_n(b_n - B) + B(a_n - A). $$
@prop:sql-bounded gereğince öyle bir $K > 0$ vardır ki her $n$ için $|a_n| \le K$ olur. $\varepsilon > 0$ olsun. Belli bir indisten sonra $|b_n - B| < \frac{\varepsilon}{2K}$ ve $|a_n - A| < \frac{\varepsilon}{2(|B| + 1)}$ olur. O zaman
$$ |a_n b_n - AB| \le K \cdot \frac{\varepsilon}{2K} + |B| \cdot \frac{\varepsilon}{2(|B| + 1)} < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$

4. Belli bir indisten sonra $|b_n - B| < \frac{|B|}{2}$ olur ve bu durumda $|b_n| \ge |B| - |B - b_n| > \frac{|B|}{2} > 0$ bulunur. Bu $n$ değerleri için
$$ \left|\frac{1}{b_n} - \frac{1}{B}\right| = \frac{|B - b_n|}{|b_n|\,|B|} < \frac{2}{B^2}\,|b_n - B|. $$
$\varepsilon > 0$ verilsin. Belli bir indisten sonra $|b_n - B| < \frac{B^2 \varepsilon}{2}$ olur ve bu durumda sol taraf $\varepsilon$'dan küçüktür. Demek ki $\frac{1}{b_n} \to \frac1B$. 3. maddeyi $a_n$ ve $\frac{1}{b_n}$ ile uygularsak $\frac{a_n}{b_n} \to \frac{A}{B}$ bulunur.
:::

$\frac1n \to 0$ ve 3. madde ile $\frac{1}{n^2} = \frac1n \cdot \frac1n \to 0$ elde ederiz. Tümevarımla, her $k \ge 1$ doğal sayısı için $\frac{1}{n^k} \to 0$ olur.

::: example ex:sql-divide (En yüksek kuvvete bölün)
$n \ge 6$ için $a_n = \frac{3n^2 + 1}{n^2 - 5n}$ dizisinin limitini bulun.

Kurallar pay ve paydaya uygulanamaz, çünkü bunların limiti yoktur. İkisini de paydadaki en yüksek kuvvete, yani $n^2$'ye bölün:
$$ a_n = \frac{3 + \frac{1}{n^2}}{1 - \frac{5}{n}}. $$
Şimdi pay $3 + 0 = 3$'e, payda $1 - 0 = 1 \ne 0$'a yakınsar. 4. maddeden $a_n \to 3$ bulunur.
:::

Aynı adım, $n$'nin iki polinomunun her bölümünü çözer. Payın derecesi küçükse bölüm 0'a yakınsar. Dereceler eşitse bölüm, baş katsayıların bölümüne yakınsar. Payın derecesi büyükse bölümün limiti yoktur ve nasıl büyüdüğünü @sec:sql-growth anlatır.

::: pitfall pit:sql-rules-exist (Kurallar limitlerin var olmasını ister)
Kurallar $a_n \to A$ ve $b_n \to B$ varsayımından başlar. Bunlar olmadan hiçbir şey söylemezler. $(-1)^n$ ve $-(-1)^n$ dizilerinin limiti yoktur ama toplamları her $n$ için $0$'dır. $n$ dizisinin limiti yoktur ama her $n$ için $n \cdot \frac1n = 1$ olur; öte yandan $n \cdot \frac{1}{n^2} \to 0$ olur ve $n^2 \cdot \frac1n$ dizisinin limiti yoktur. Büyüyen bir dizi ile küçülen bir dizinin çarpımı her şey olabilir, bu yüzden “sonsuz çarpı sıfır” bir kural değildir.
:::

## Sıkıştırma

::: theorem thm:sql-squeeze (Sıkıştırma teoremi, öbür adıyla Sandviç teoremi)
Belli bir indisten sonra $a_n \le c_n \le b_n$ olsun ve $a_n \to L$, $b_n \to L$ olsun. O hâlde $c_n \to L$.
:::

::: proof
$\varepsilon > 0$ olsun. Belli bir indisten sonra $|a_n - L| < \varepsilon$, $|b_n - L| < \varepsilon$ ve $a_n \le c_n \le b_n$ olur. O zaman $L - \varepsilon < a_n \le c_n \le b_n < L + \varepsilon$ olur, yani $|c_n - L| < \varepsilon$.
:::

::: example ex:sql-sin-n (sin n bölü n dizisi)
Her $n$ için $-1 \le \sin n \le 1$ olduğundan $-\frac1n \le \frac{\sin n}{n} \le \frac1n$ olur. İki sınır da 0'a yakınsar, bu yüzden sıkıştırmayla $\frac{\sin n}{n} \to 0$ bulunur (@fig:sql-squeeze). Pay olan $\sin n$'nin limiti yoktur, bu yüzden bölüm kuralı burada işe yaramaz.
:::

::: figure fig:sql-squeeze {fig=s24-sql-squeeze width=0.9}
$n$ radyan cinsinden olmak üzere $\frac{\sin n}{n}$ terimleri $-\frac1n$ ile $\frac1n$ arasında kalır. İki sınır da 0'a yakınsar, bu yüzden aralarındaki terimler de 0'a sıkışır.
:::

Sıkıştırma, bir dizinin mutlak değeri 0'a yakınsıyorsa dizinin de 0'a yakınsadığını ispatlar: $-|a_n| \le a_n \le |a_n|$. Bu yolla S20'deki @thm:gsq-size, $|r| < 1$ olduğunda $r^n \to 0$ olduğunu söyler.

::: proposition prop:sql-root (Sabit bir sayının kökleri)
Her $b > 0$ sayısı için $b^{1/n} \to 1$.
:::

::: proof
$b > 1$ olsun. O zaman $b^{1/n} > 1$ olur, yani $d_n > 0$ için $b^{1/n} = 1 + d_n$ yazılır. Bernoulli eşitsizliği (@prop:dbl-bernoulli) gereğince şunu buluruz:
$$ b = (1 + d_n)^n \ge 1 + n d_n, \qquad \text{yani} \qquad 0 < d_n \le \frac{b - 1}{n}. $$
Sıkıştırma $d_n \to 0$ verir, dolayısıyla $b^{1/n} \to 1$ olur. $b = 1$ için ispatlanacak bir şey yoktur. $0 < b < 1$ için $b^{1/n} = \frac{1}{(1/b)^{1/n}}$ ifadesi, @thm:sql-rules teoreminin 4. maddesi gereğince $\frac11 = 1$'e yakınsar.
:::

## Fonksiyonların içindeki limitler

Hesap makinesi oyununu bitirmek için farklı türden bir kurala daha ihtiyacımız var: girdiler $L$'ye yakınsıyorsa $\cos$ fonksiyonunun değerleri $\cos L$'ye yakınsar.

::: proposition prop:sql-inside (Kosinüs, sinüs ve karekökün içindeki limitler)
$a_n \to L$ olsun. O hâlde $\cos a_n \to \cos L$ ve $\sin a_n \to \sin L$. Tüm $a_n \ge 0$ ise $\sqrt{a_n} \to \sqrt{L}$.
:::

::: proof
Önce, her $u$ için $|\sin u| \le |u|$ olduğunu gösterelim. $0 < |u| < \frac{\pi}{2}$ için bu, @thm:nfo-sinc teoreminden çıkar. $|u| \ge \frac{\pi}{2} > 1$ için ise $|\sin u| \le 1$ olduğundan geçerlidir. Toplam formülleri $\cos(p + q) - \cos(p - q) = -2\sin p \sin q$ verir. $p = \frac{a + b}{2}$ ve $q = \frac{a - b}{2}$ ile bu şöyle yazılır:
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le 2 \cdot 1 \cdot \frac{|a - b|}{2} = |a - b|. $$
Demek ki $|\cos a_n - \cos L| \le |a_n - L|$ olur ve sıkıştırma $\cos a_n \to \cos L$ verir. Sinüs de aynıdır, yalnızca $\sin(p + q) - \sin(p - q) = 2\cos p \sin q$ kullanılır.

Kök için $L \ge 0$ olur, çünkü $a_n \ge 0$ olan sayıların limiti negatif olamaz (@exr:sql-sign). $L > 0$ ise şunu buluruz:
$$ \left|\sqrt{a_n} - \sqrt{L}\right| = \frac{|a_n - L|}{\sqrt{a_n} + \sqrt{L}} \le \frac{|a_n - L|}{\sqrt{L}}, $$
bu da 0'a yakınsar. $L = 0$ ise $a_n < \varepsilon^2$ olur olmaz $\sqrt{a_n} < \varepsilon$ olur.
:::

Bu önerme, bir indirgeme bağıntısının terimlerinin nereye gidebileceğini açıklar. $g$, önermedeki fonksiyonlardan biri ya da kurallarla bunlardan kurulmuş bir fonksiyon olsun ve $x_{n+1} = g(x_n)$ ile $x_n \to L$ olsun. O zaman $x_{n+1}$ dizisi de $L$'ye yakınsar, çünkü bu aynı dizinin bir adım sonrasıdır. Ama aynı zamanda $g(L)$'ye de yakınsar. @prop:sql-unique gereğince $g(L) = L$ olur.

::: example ex:sql-fixed (İç içe bir kökün limiti)
$x_0 = 0$ ve $x_{n+1} = \sqrt{2 + x_n}$ dizisinin bir $L$ limiti olduğunu varsayın. O zaman $L = \sqrt{2 + L}$ olur, yani $L^2 = L + 2$ ve $(L - 2)(L + 1) = 0$. $L \ge 0$ olduğundan $L = 2$. Aynı biçimde, Heron kuralının bir $L > 0$ limiti varsa $L = \frac12\left(L + \frac2L\right)$ olur, yani $L^2 = 2$ ve $L = \sqrt2$.
:::

::: pitfall pit:sql-fixed (Önce limitin var olduğunu gösterin)
$g(L) = L$ denklemi, limiti ancak bir limit varsa bulur. $x_0 = 1$ ve $x_{n+1} = 2x_n$ için $L = 2L$ denklemi $L = 0$ verir ama $1, 2, 4, 8, \dots$ terimlerinin limiti yoktur. Bir limitin var olduğunu ispatlamanın bir yolunu @sec:sql-growth verir.
:::

::: check chk:sql-rules
1. $\lim_{n \to \infty} \frac{5n^3 - n}{2n^3 + 7}$ ve $\lim_{n \to \infty} \frac{4n + 1}{n^2 + 1}$ değerlerini bulun.
2. $\frac{\cos(n^2)}{\sqrt n} \to 0$ olduğunu gösterin.
3. $\sqrt{n + 1} - \sqrt{n} \to 0$ olduğunu gösterin. Pay ve paydayı $\sqrt{n + 1} + \sqrt{n}$ ile çarpın.
4. $x_{n+1} = \frac{x_n}{2} + 3$ dizisinin bir limiti olduğunu varsayın. Bu limit hangi sayı olmalıdır?
:::

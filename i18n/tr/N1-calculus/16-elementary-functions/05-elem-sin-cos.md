---
title: Sinüs ve kosinüs
source: content/N1-calculus/16-elementary-functions/05-elem-sin-cos.md
source_hash: "eacaef6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $\sin x$, bir $x$ açısı olan bir dik üçgenin iki kenarının oranıdır ve açı, birim çemberin bir yayının uzunluğuyla ölçülür. Bu adımların her biri, bu kitabın henüz kurmadığı bir geometriye dayanır: bir eğrinin uzunluğu, Bölüm 10'daki integrallerin eğrilere uygulanmasını gerektirir ve bu, N2'yi bekler. Bu yüzden sinüs ve kosinüsü, $\exp$ fonksiyonunu tanımladığımız gibi serilerle tanımlıyoruz, kurallarını serilerden ispatlıyoruz ve çemberle en sonda, Kısım 6'da karşılaşıyoruz.

::: definition def:sin (Sinüs)
Şu biçimde tanımlanan $\sin : \mathbb{R} \to \mathbb{R}$ fonksiyonuna **sinüs** (sine) denir:
$$ \sin x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k+1}}{(2k + 1)!} = x - \frac{x^3}{6} + \frac{x^5}{120} - \frac{x^7}{5040} + \cdots . $$ {#eq:elem-sin-series}
:::

::: lean def:sin
:::

::: definition def:cos (Kosinüs)
Şu biçimde tanımlanan $\cos : \mathbb{R} \to \mathbb{R}$ fonksiyonuna **kosinüs** (cosine) denir:
$$ \cos x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k}}{(2k)!} = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \frac{x^6}{720} + \cdots . $$ {#eq:elem-cos-series}
:::

::: lean def:cos
:::

Her iki seri de her $x$ için mutlak yakınsar: terimleri, işaret farkıyla, $\exp |x|$ serisinin terimleridir, bu yüzden @thm:comparison-test uygulanır. Sinüs yalnızca üssü tek sayı olan kuvvetler içerir, bu yüzden $\sin(-x) = -\sin x$ olur. Kosinüs yalnızca çift kuvvetler içerir, bu yüzden $\cos(-x) = \cos x$ olur. 0'da $\sin 0 = 0$ ve $\cos 0 = 1$'dir. $\exp$ serisi çift ve tek terimlerine ayrılır ve dönüşümlü işaretlerle bunlar $\cos$ ve $\sin$ serileri olur. Bu cildin kullanmadığı karmaşık sayılarla bu, $e^{ix} = \cos x + i \sin x$ Euler formülü olur. Bölümün notları bu konuda daha fazlasını söyler.

## Türevler

::: theorem thm:sin-cos-derivatives (Sinüs ve kosinüsün türevleri)
$\sin$ ve $\cos$, $\mathbb{R}$ üzerinde türevlenebilirdir ve
$$ \sin' = \cos , \qquad \cos' = -\sin . $$
:::

::: proof
İkisi de yakınsaklık yarıçapı sonsuz olan kuvvet serileridir. @thm:power-series-differentiable gereğince bunları terim terim türevleyebiliriz. $(-1)^k x^{2k+1}/(2k + 1)!$ teriminin türevi $(-1)^k x^{2k}/(2k)!$ olur ve bu, kosinüs serisinin terimidir. $(-1)^k x^{2k}/(2k)!$ teriminin türevi $k = 0$ için 0'dır ve $k \ge 1$ için şudur:
$$ \frac{(-1)^k x^{2k-1}}{(2k - 1)!} = -\frac{(-1)^{k-1} x^{2(k-1)+1}}{(2(k - 1) + 1)!} , $$
bu da sinüs serisinin $k - 1$ indisli teriminin eksi işaretlisidir.
:::

::: lean thm:sin-cos-derivatives
:::

Demek ki $\sin'' = -\sin$ ve $\cos'' = -\cos$. İki fonksiyon da $y'' + y = 0$ denklemini çözer. Bölüm 17, bu denklemin her çözümünün $a \cos + b \sin$ olduğunu ve $\sin$ ile $\cos$ fonksiyonlarının sırasıyla $y(0) = 0, y'(0) = 1$ ve $y(0) = 1, y'(0) = 0$ başlangıç değerli çözümler olduğunu ispatlar.

Sonraki ispatın yöntemini öğrenmeye değer. İki ifadenin eşit olduğunu göstermek için, farklarının türevinin 0 olduğunu ve farkın bir noktada 0 olduğunu gösterin.

::: proposition prop:sin-sq-add-cos-sq (Sinüs ve kosinüs için Pisagor)
Her gerçek $x$ için $\sin^2 x + \cos^2 x = 1$ olur. Özel olarak $|\sin x| \le 1$ ve $|\cos x| \le 1$ olur.
:::

::: proof
$f = \sin^2 + \cos^2$ olsun. @thm:sin-cos-derivatives ve çarpım kuralı gereğince $f' = 2 \sin \cos + 2 \cos \cdot (-\sin) = 0$ olur. @prop:zero-derivative-constant gereğince $f$ sabittir ve $f(0) = 0 + 1 = 1$ olur.
:::

::: lean prop:sin-sq-add-cos-sq
:::

$|\sin x| \le 1$ sınırı seriden hiç de açık değildir. $x = 10$ için terimler düşmeden önce $10^9/9! = 2756$ değerine kadar büyür ve birbirini götürerek $\sin 10 = -0.544$ toplamını verir.

## Toplam formülleri

::: proposition prop:elem-addition (Toplam formülleri)
Her gerçek $x$ ve $y$ için
$$ \sin(x + y) = \sin x \cos y + \cos x \sin y , \qquad \cos(x + y) = \cos x \cos y - \sin x \sin y . $$ {#eq:elem-addition}
:::

::: proof
$y$'yi sabitleyin ve şu fonksiyonları alın:
$$ f(x) = \sin(x + y) - \sin x \cos y - \cos x \sin y , \qquad g(x) = \cos(x + y) - \cos x \cos y + \sin x \sin y . $$
@thm:sin-cos-derivatives ve zincir kuralı gereğince $f' = g$ ve $g' = -f$ olur. Böylece $(f^2 + g^2)' = 2 f g - 2 g f = 0$ olur ve $f^2 + g^2$ sabittir. $x = 0$ için $f(0) = \sin y - \sin y = 0$ ve $g(0) = \cos y - \cos y = 0$ olur. Demek ki her yerde $f^2 + g^2 = 0$ ve $f = g = 0$ olur.
:::

::: lean prop:elem-addition
:::

$y = x$ ile iki kat açı formüllerini elde ederiz: $\sin 2x = 2 \sin x \cos x$ ve $\cos 2x = \cos^2 x - \sin^2 x = 1 - 2 \sin^2 x$. $y$ yerine $-y$ alırsak $\cos(x - y) = \cos x \cos y + \sin x \sin y$ olur. @exr:elem-addition-series, $\exp$ için yaptığımız gibi Cauchy çarpımıyla, @eq:elem-addition için doğrudan seriden ikinci bir ispat ister.

## Seriyle hesap yapmak

$|x| \le 2$ için iki serinin terimleri de ikinci terimden başlayarak mutlak değerce azalır, çünkü iki terimin oranı en çok $x^2/6 \le \tfrac23$ olur. Bu yüzden @thm:alternating-series-test değeri ardışık herhangi iki kısmi toplamın arasına yerleştirir. Örneğin $0 \le x \le 2$ için
$$ 1 - \frac{x^2}{2} \le \cos x \le 1 - \frac{x^2}{2} + \frac{x^4}{24} , \qquad x - \frac{x^3}{6} \le \sin x \le x . $$ {#eq:elem-sin-cos-bounds}
Bu sınırlar, sonraki kısmın araçlarıdır. $x = 1$ için $0.5 \le \cos 1 \le 0.5417$ verirler. Gerçek değer $\cos 1 = 0.540302$'dir. Daha çok terim daha çok basamak verir: $\cos 1$ için $x^6$'ya ve $x^8$'e kadar olan kısmi toplamlar $0.5402778$ ve $0.5403026$'dır.

::: check chk:elem-sin-cos
1. $\sin^2 x$ ve $\cos(x^2)$ ifadelerinin türevini bulun.
2. @eq:elem-sin-cos-bounds ile $\sin \tfrac12$ değerini alttan ve üstten sınırlayın.
3. $\cos 2x = 2 \cos^2 x - 1$ eşitliğini @eq:elem-addition ve @prop:sin-sq-add-cos-sq ile ispatlayın.
:::

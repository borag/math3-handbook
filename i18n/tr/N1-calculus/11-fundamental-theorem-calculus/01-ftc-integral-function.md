---
title: Üst ucunun fonksiyonu olarak integral
source: content/N1-calculus/11-fundamental-theorem-calculus/01-ftc-integral-function.md
source_hash: "19c2dfdb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'da integral aralığının uçları sabitti. Burada üst uç değişiyor. Bölüm boyunca $f$, $[a, b]$ üzerinde integrallenebilirdir. Toplamsallık (@thm:integral-properties) gereğince $f$, $a < x \le b$ olan her $[a, x]$ aralığı üzerinde de integrallenebilirdir, bu yüzden aşağıdaki tanım anlamlıdır.

::: definition def:integral-function (İntegral fonksiyonu)
$f$, $[a, b]$ üzerinde integrallenebilir olsun. $f$'nin $a$ taban noktalı **integral fonksiyonu** (integral function), şu eşitlikle verilen $F : [a, b] \to \mathbb{R}$ fonksiyonudur:
$$ F(x) = \int_a^x f(t) \, dt . $$ {#eq:ftc-integral-function}
Özel olarak $F(a) = 0$.
:::

::: lean def:integral-function
:::

@eq:ftc-integral-function içindeki $t$ harfi, bir $\sum_{k=1}^{n} a_k$ toplamındaki $k$ göstergesi gibi bir kukla değişkendir. $F(x)$ değeri $x$'e bağlıdır ama integral değişkeninin adına bağlı değildir. $[a, b]$ içinde başka bir $c$ taban noktası, $x \mapsto \int_c^x f$ fonksiyonunu verir. Bu fonksiyon @eq:ri-additivity-any-order gereğince $F(x) - F(c)$'dir. Yani $F$'den bir sabit kadar farklıdır.

::: example ex:ftc-integral-functions (İki integral fonksiyonu)
1. $[0, b]$ üzerinde $f(t) = t$ için integral fonksiyonu, @exr:ri-integral-x gereğince $F(x) = \int_0^x t \, dt = x^2/2$'dir.
2. $[-1, 1]$ üzerinde $t < 0$ için $f(t) = -1$ ve $t \ge 0$ için $f(t) = 1$ olsun. $x \le 0$ için $F(x) = \int_{-1}^x (-1) \, dt = -(x + 1)$'dir. $x > 0$ için toplamsallık $F(x) = F(0) + \int_0^x 1 \, dt = -1 + x$ verir. Yani $F(x) = |x| - 1$. $f$ fonksiyonu 0'da sıçrar ama $F$ orada süreklidir ve bir köşesi vardır.
:::

İkinci örnek genel bir olguyu gösterir. İntegral almak fonksiyonu daha pürüzsüz yapar: $f$'nin bir sıçraması, $F$'nin bir köşesi olur. Sonraki önerme $F$'nin her zaman sürekli olduğunu söyler ve $F$'nin değişimi için bir sınır verir.

::: proposition prop:integral-function-continuous (İntegral fonksiyonu süreklidir)
$f$, $[a, b]$ üzerinde integrallenebilir olsun ve her $t \in [a, b]$ için $|f(t)| \le B$ olsun. $F$ de onun integral fonksiyonu olsun. Bu durumda
$$ |F(y) - F(x)| \le B \, |y - x| \qquad\text{şu değerlerin her biri için: } x, y \in [a, b] . $$ {#eq:ftc-lipschitz}
Özel olarak $F$, $[a, b]$ üzerinde düzgün süreklidir.
:::

::: proof
$x < y$ olsun. Toplamsallık gereğince $F(y) - F(x) = \int_x^y f$. $[x, y]$ üzerinde $-B \le f(t) \le B$ olduğundan, @eq:ri-integral-bounds gereğince
$$ -B(y - x) \le \int_x^y f \le B(y - x) , $$
bulunur. Bu, @eq:ftc-lipschitz eşitsizliğidir. $x > y$ için iki noktanın yerini değiştirin. $x = y$ için iki taraf da 0'dır. $\varepsilon > 0$ verilsin. $B > 0$ ise $\delta = \varepsilon/B$ alın, $B = 0$ ise herhangi bir $\delta > 0$ alın. O zaman $|y - x| < \delta$ için $|F(y) - F(x)| < \varepsilon$ olur. Böylece $F$ düzgün süreklidir.
:::

::: lean prop:integral-function-continuous
:::

@eq:ftc-lipschitz sınırının bir resmi vardır. $x$ ile $y$ arasındaki bölge, eksenin altında ve üstünde $B$ yüksekliğinde, $|y - x|$ genişliğinde bir dikdörtgenin içinde kalır. Bu yüzden işaretli alanı mutlak değerce en çok $B |y - x|$'tir.

::: pitfall pit:ftc-dummy-variable
$\int_a^x f(x) \, dx$ yazmayın. Bu durumda $x$ harfi hem üst ucu, yani sabit bir sayıyı, hem de $a$'dan $x$'e kadar giden değişkeni adlandırır. @eq:ftc-integral-function içinde bu iki role iki ayrı harf verilmiştir. Aynı kural toplamlar için de geçerlidir: $\sum_{k=1}^{k} a_k$ anlamsızdır.
:::

::: check chk:ftc-integral-function
1. $[0, 3]$ üzerinde $f(t) = 2t + 1$ fonksiyonunun integral fonksiyonunu bulun. Doğrusallığı ve @exr:ri-integral-x alıştırmasını kullanın.
2. $[0, 2]$ üzerinde $t \le 1$ için $f(t) = 1$ ve $t > 1$ için $f(t) = 3$ olsun. İntegral fonksiyonu $F$'yi ve @eq:ftc-lipschitz eşitsizliğinin geçerli olduğu en küçük $B$ değerini bulun.
3. Dirichlet fonksiyonu $D$, $[0, 1]$ üzerinde sınırlıdır. Bir integral fonksiyonu var mıdır?
:::

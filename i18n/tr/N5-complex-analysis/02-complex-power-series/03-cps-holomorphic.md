---
title: Kuvvet serileri holomorfturlar
source: content/N5-complex-analysis/02-complex-power-series/03-cps-holomorphic.md
source_hash: "603f8898"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \subseteq \mathbb{C}$ açık kümesi üzerinde tanımlı bir $f$ fonksiyonu, $h \ne 0$ karmaşık sayısı $0$'a giderken $(f(z + h) - f(z))/h$ fark bölümünün bir limiti varsa $z \in U$ noktasında [[complex-differentiable|karmaşık türevlenebilirdir]] (@def:hol-complex-differentiable). $U$'nun her noktasında karmaşık türevlenebilir ise $U$ üzerinde bir [[holomorphic-function|holomorf fonksiyondur]] (@def:hol-holomorphic). Bu kısım, bir kuvvet serisinin toplamının yakınsaklık diskinde holomorf olduğunu ispatlar. Türevi, serinin terim terim türevlenmesiyle elde edilen serinin toplamıdır. N1'deki gerçek kuvvet serilerinde de durum böyledir (@thm:power-series-differentiable).

## Türev serisi

$\sum_{n \ge 1} n a_n (z - c)^{n-1}$ serisi, @eq:cps-power-series serisinin türev serisidir. Yarıçapı, asıl serinin yarıçapına eşittir.

::: lemma lem:cps-derived-radius (Türev serisinin yarıçapı aynıdır)
$\sum a_n (z - c)^n$, $\sum_{n \ge 1} n a_n (z - c)^{n-1}$ ve $\sum_{n \ge 2} n(n - 1) a_n (z - c)^{n-2}$ serilerinin yakınsaklık yarıçapları aynıdır.
:::

::: proof
Bir seriyi $z - c$ ile çarpmak, serinin yakınsadığı $z \ne c$ noktalarının kümesini değiştirmez. Bu yüzden türev serisinin yarıçapı $\sum n a_n (z - c)^n$ serisinin yarıçapıdır. $n^{1/n} = e^{(\ln n)/n} \to 1$ olduğundan şunu elde ederiz:
$$ \limsup_{n \to \infty} |n a_n|^{1/n} = \limsup_{n \to \infty} n^{1/n} |a_n|^{1/n} = \limsup_{n \to \infty} |a_n|^{1/n} , $$
ve @thm:cps-cauchy-hadamard aynı yarıçapı verir. İkinci türev serisi, birinci türev serisinin türev serisidir.
:::

::: lean lem:cps-derived-radius
:::

## Terim terim türev alma

N1'de gerçek seriler için yaptığımız ispat ortalama değer teoremini kullanıyordu. Bu teoremin karmaşık fonksiyonlar için eşitlikli bir biçimi yoktur. Onun yerine binom formülünü kullanırız.

::: theorem thm:cps-holomorphic (Kuvvet serileri holomorftur)
$f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$ serisinin yakınsaklık yarıçapı $R > 0$ olsun. O zaman $f$, $D(c, R)$ diski üzerinde holomorftur ve
$$ f'(z) = \sum_{n=1}^{\infty} n a_n (z - c)^{n-1} \qquad \text{şu değerler için: } |z - c| < R . $$ {#eq:cps-derived}
:::

::: proof
$c = 0$ alalım ve $g(z)$, türev serisinin toplamı olsun. Bu seri @lem:cps-derived-radius gereğince $D(0, R)$ üzerinde yakınsar. $|z| < R$ olacak biçimde bir $z$ sabitleyelim, $|z| < r < R$ olacak biçimde bir $r$ seçelim ve $0 < |h| \le r - |z|$ olsun. Binom formülüne göre
$$ (z + h)^n - z^n - n z^{n-1} h = \sum_{k=2}^{n} \binom{n}{k} z^{n-k} h^k . $$
$k \ge 2$ için $\binom{n}{k} = \frac{n(n-1)}{k(k-1)} \binom{n-2}{k-2} \le \frac{n(n-1)}{2} \binom{n-2}{k-2}$ olur. Bu yüzden sağ tarafın modülü en çok şudur:
$$ \frac{n(n-1)}{2} |h|^2 \sum_{j=0}^{n-2} \binom{n-2}{j} |z|^{n-2-j} |h|^{j} = \frac{n(n-1)}{2} |h|^2 \big( |z| + |h| \big)^{n-2} \le \frac{n(n-1)}{2} |h|^2 r^{n-2} . $$
$a_n$ ile çarpın, $n$ üzerinden toplayın ve $h$'ye bölün:
$$ \left| \frac{f(z + h) - f(z)}{h} - g(z) \right| \le \frac{|h|}{2} \sum_{n=2}^{\infty} n(n - 1) |a_n| r^{n-2} . $$
Sağdaki toplam sonludur, çünkü ikinci türev serisi $r < R$ noktasında mutlak yakınsar (@lem:cps-derived-radius). Bu yüzden sol taraf $h \to 0$ iken $0$'a yakınsar ve $f'(z) = g(z)$ olur.
:::

::: lean thm:cps-holomorphic
:::

Türev serisi yine $R$ yarıçaplı bir kuvvet serisidir. Bu yüzden teoremi istediğimiz kadar kez yeniden uygulayabiliriz.

::: corollary cor:cps-smooth (Bütün türevler)
Yarıçapı $R > 0$ olan bir kuvvet serisinin toplamı $f$'nin, $D(c, R)$ üzerinde her mertebeden karmaşık türevi vardır ve
$$ f^{(k)}(z) = \sum_{n=k}^{\infty} n(n - 1) \cdots (n - k + 1) \, a_n (z - c)^{n-k} . $$
:::

::: lean cor:cps-smooth
:::

Katsayılar, bu türevlerin merkezdeki değerlerinin faktöriyellere bölünmesiyle bulunur. Bu yüzden toplam, katsayılarını belirler.

::: proposition prop:cps-coefficients (Katsayılar)
$f(z) = \sum a_n (z - c)^n$ serisinin yarıçapı $R > 0$ olsun.

1. Her $n$ için $a_n = f^{(n)}(c)/n!$ olur.
2. $g(z) = \sum b_n (z - c)^n$ serisinin yarıçapı pozitif olsun. $z_k \to c$ olan ve $z_k \ne c$ koşulunu sağlayan bir $z_k$ nokta dizisi için $f(z_k) = g(z_k)$ olsun. O zaman her $n$ için $a_n = b_n$ olur.
:::

::: proof
@cor:cps-smooth sonucunda $z = c$ koyun. $n > k$ olan bütün terimler sıfır olur ve $n = k$ terimi $k! \, a_k$ değerine eşittir. Bu, madde 1'i ispatlar.

Madde 2 için $d_n = a_n - b_n$ olsun ve $d_n$ sayılarından en az birinin $0$ olmadığını varsayalım. $m$, bu özelliği taşıyan en küçük $n$ olsun. $c$ yakınında şu eşitlik vardır:
$$ f(z) - g(z) = (z - c)^m \, q(z) , \qquad q(z) = \sum_{n=m}^{\infty} d_n (z - c)^{n-m} . $$
$q$ kuvvet serisinin yarıçapı pozitiftir, bu yüzden $q$, $c$ noktasında süreklidir ve $q(c) = d_m \ne 0$ olur. Dolayısıyla $c$ yakınındaki $z$ için $q(z) \ne 0$ olur. $c$ yakınında $z \ne c$ için $f(z) \ne g(z)$ buluruz. Bu, büyük $k$ için $f(z_k) = g(z_k)$ olmasıyla çelişir.
:::

::: lean prop:cps-coefficients
:::

Madde 2, N1'deki teklik teoreminden (@cor:ps-uniqueness) daha güçlüdür. Bölüm 4 bunu, özdeşlik teoremi olarak bölgelere genişletir.

::: pitfall pit:cps-real-series
Yarıçapı $R$ olan bir gerçek kuvvet serisi, aynı katsayılara sahip ve $D(c, R)$ diski üzerinde yakınsayan bir karmaşık kuvvet serisinin kısıtlamasıdır. Bu yüzden gerçek toplam, disk üzerinde holomorf bir fonksiyona genişler. Gerçek sayı doğrusu üzerindeki pürüzsüzlük, böyle bir genişleme için yeterli değildir. $0$'da değeri $0$ alınan $e^{-1/x^2}$ gerçek fonksiyonu pürüzsüzdür ama $0$ merkezli hiçbir kuvvet serisi ona eşit değildir. Onun genişlemesi olan $e^{-1/z^2}$, $0$ yakınında sınırlı değildir, çünkü $z = it$ için $e^{1/t^2}$ değerine eşittir.
:::

::: check chk:cps-holomorphic
1. Geometrik serinin türevini alarak $|z| < 1$ üzerinde $\sum_{n \ge 1} n z^{n-1}$ serisinin toplamını bulun.
2. $f(z) = \sum_{n \ge 0} z^{2n}/(2n)!$ olsun. $f''(z)$ ifadesini seri olarak hesaplayın ve $f$ ile karşılaştırın.
3. Seriyi toplamadan, $f(z) = \sum_{n \ge 0} z^n/2^n$ fonksiyonunun $f^{(5)}(0) = 120/32$ eşitliğini sağladığını gösterin.
:::

---
title: Daha küçük aralıklarda düzgün yakınsaklık
source: content/N1-calculus/15-power-series/02-ps-uniform.md
source_hash: "1f9b4963"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik seri için $s_n(x) = 1 + x + \dots + x^n$ kısmi toplamının hatası şudur:
$$ \frac{1}{1 - x} - s_n(x) = \frac{x^{n+1}}{1 - x} \qquad\text{şu değerler için: } |x| < 1 . $$
$[-\tfrac12, \tfrac12]$ aralığında hata her noktada en çok $(\tfrac12)^{n+1}/(1 - \tfrac12) = 2^{-n}$ olur, yani tek bir $n$ bütün aralık için yeter. $(-1, 1)$ aralığında hiçbir $n$ yetmez: $x \to 1$ iken hata, sabit her $n$ için sonsuza ıraksar. Bölüm 14'ün sözleriyle, kısmi toplamlar $[-\tfrac12, \tfrac12]$ aralığında düzgün yakınsar ama $(-1, 1)$ aralığında düzgün yakınsamaz.

Aynısı her kuvvet serisi için geçerlidir: $r < R$ olan her $[-r, r]$ kapalı aralığında düzgün yakınsaklık vardır.

::: theorem thm:ps-uniform (Yakınsaklık yarıçapı içinde düzgün yakınsaklık)
$\sum c_n x^n$ serisinin yakınsaklık yarıçapı $R > 0$ olsun, $(-R, R)$ üzerindeki toplamı $f$ olsun ve $0 < r < R$ alalım.

1. $s_n(x) = \sum_{k=0}^n c_k x^k$ kısmi toplamları $[-r, r]$ üzerinde $f$'ye düzgün yakınsar ve
$$ |f(x) - s_n(x)| \le \sum_{k=n+1}^\infty |c_k| r^k \qquad\text{şu değerler için: } |x| \le r . $$ {#eq:ps-tail-bound}
2. $f$ fonksiyonu $(-R, R)$ üzerinde süreklidir.
:::

::: proof
Madde 1 için $M_k = |c_k| r^k$ alalım. $|x| \le r$ için $|c_k x^k| \le M_k$ olur. $r < R$ olduğundan ve seri $x = r$ noktasında @prop:ps-radius gereğince mutlak yakınsadığından $\sum M_k$ serisi yakınsar. Weierstrass M-testi (@thm:weierstrass-m-test), $[-r, r]$ üzerinde düzgün yakınsaklığı verir. @eq:ps-tail-bound ile verilen sınır, $|f(x) - s_n(x)| = \bigl|\sum_{k > n} c_k x^k\bigr| \le \sum_{k > n} M_k$ eşitsizliğinden çıkar.

Madde 2 için $|x_0| < R$ olsun ve $|x_0| < r < R$ olacak biçimde bir $r$ seçelim. Her $s_n$ bir polinomdur, dolayısıyla süreklidir. Madde 1'den ve @thm:uniform-limit-continuous teoreminden $f$, $[-r, r]$ üzerinde süreklidir. $x_0$ noktası $(-r, r)$ içinde olduğundan $f$ fonksiyonu, $(-R, R)$ üzerinde bir fonksiyon olarak $x_0$ noktasında süreklidir.
:::

::: lean thm:ps-uniform
:::

Süreklilik her noktada ayrı ayrı söz konusudur, bu yüzden her noktanın yakınında düzgün yakınsaklık yeterlidir.

::: example ex:ps-uniform-examples (Düzgün yakınsaklık ve yokluğu)
1. $\sum x^n/n^2$ serisinde $R = 1$ olur ve $[-1, 1]$ üzerinde $|x^n/n^2| \le 1/n^2$ sağlanır. M-testi $[-1, 1]$ üzerinde düzgün yakınsaklığı verir, dolayısıyla toplam orada süreklidir.
2. $\sum x^n$ serisinde $R = 1$ olur ve $(-1, 1)$ üzerinde düzgün yakınsamaz: her $n$ için $x^{n+1}/(1 - x)$ hatası, 1'e yakın noktalarda 1'den büyüktür.
:::

@eq:ps-tail-bound ile verilen sınır bir durdurma kuralıdır: $\sum |c_k| r^k$ serisinin kuyruğu toleransın altındaysa, bütün $[-r, r]$ üzerinde $s_n$ ile $f$ arasındaki fark toleransı aşmaz.

::: example ex:ps-exp-terms (Bir aralıkta kaç terim gerekir)
$E(x) = \sum_{k=0}^\infty x^k/k!$ serisinin kaç terimi, bütün $x \in [-1, 1]$ için hatayı en çok $10^{-6}$ yapar? Bölüm 16, $E(x) = e^x$ olduğunu gösterir.

@eq:ps-tail-bound içinde $r = 1$ alın. $k \ge n + 1$ için $k! \ge (n + 1)! \, (n + 2)^{k - n - 1}$ olur, bu yüzden kuyruk en çok bir geometrik seri kadardır:
$$ \sum_{k=n+1}^\infty \frac{1}{k!} \le \frac{1}{(n + 1)!} \Bigl(1 + \frac{1}{n + 2} + \frac{1}{(n + 2)^2} + \cdots\Bigr) = \frac{1}{(n + 1)!} \cdot \frac{n + 2}{n + 1} . $$
$n = 8$ için sınır $3.06 \times 10^{-6}$ olur ve fazla büyüktür, $n = 9$ için $3.03 \times 10^{-7}$ olur. Yani 9. dereceden bir polinom olan $s_9$ ile $E$ arasındaki fark, bütün $[-1, 1]$ üzerinde en çok $10^{-6}$ olur. Geometrik seri $[-\tfrac12, \tfrac12]$ üzerinde $n = 20$ ister, ama $[-0.9, 0.9]$ üzerinde $n = 152$ ister.
:::

::: pitfall pit:ps-uniform-closed
Her $r < R$ için $[-r, r]$ üzerinde düzgün yakınsaklık, $(-R, R)$ üzerinde düzgün yakınsaklıktan daha zayıftır. Süreklilik verir, ama bir tolerans için gereken terim sayısı $r \to R$ iken sınırsız büyüyebilir.
:::

::: check chk:ps-uniform
1. $[-0.2, 0.2]$ üzerinde $\bigl|\frac{1}{1 - x} - (1 + x + x^2 + x^3)\bigr|$ için bir sınır verin.
2. $\sum x^n/n$ serisi $[-\tfrac12, \tfrac12]$ üzerinde düzgün yakınsar mı? $[-1, 0]$ üzerinde? Birincisi için M-testini kullanın; ikincisi için alterne seri testinin @eq:ser-alternating-bound sınırını kullanın.
3. @thm:ps-uniform teoremi, $\sum x^n/n$ serisinin toplamının $x = -1$ noktasında sürekli olduğunu neden ispatlamaz?
:::

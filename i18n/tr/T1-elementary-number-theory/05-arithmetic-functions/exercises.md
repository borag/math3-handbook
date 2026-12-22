---
title: Alıştırmalar
source: content/T1-elementary-number-theory/05-arithmetic-functions/exercises.md
source_hash: "5e85a638"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:arf-compute {level=1}
$n = 210$, $1024$ ve $2025$ için $\tau(n)$, $\sigma(n)$, $\varphi(n)$ ve $\mu(n)$ değerlerini hesaplayın.
:::

::: exercise exr:arf-sigma-odd {level=1}
$\sigma(n)$ sayısının ancak ve ancak $n$ bir kare ya da bir karenin iki katı ise tek sayı olduğunu ispatlayın. Tek sayı olan $p$ için ve $p = 2$ için $\sigma(p^a)$ değerine bakın.
:::

::: exercise exr:arf-convolution-12 {level=2}
$(\mu * \tau)(12)$ ve $(\varphi * \sigma)(12)$ değerlerini tanımdan hesaplayın. Sonra ilk değeri @ex:arf-convolution-examples örneği yardımıyla açıklayın, ikinci değeri de 4'teki ve 3'teki değerlerle kontrol edin.
:::

::: exercise exr:arf-amicable {level=2}
Dokuzuncu yüzyılda Thābit ibn Qurra şu kuralı verdi. $k \geq 2$ olsun ve $p = 3 \cdot 2^{k-1} - 1$, $q = 3 \cdot 2^k - 1$ ve $r = 9 \cdot 2^{2k-1} - 1$ sayılarının üçü de asal olsun. $2^k p q$ ve $2^k r$ sayılarının bir dost sayı çifti oluşturduğunu ispatlayın. $k = 2$ ve $k = 4$ için ikilileri bulun ve kuralın $k = 3$ için bozulduğunu gösterin.
:::

::: exercise exr:arf-inverse-completely {level=2}
$f$ çarpımsal bir fonksiyon olsun. $f$'nin ancak ve ancak $f^{-1} = \mu f$ ise tam çarpımsal olduğunu ispatlayın; burada $\mu f$ noktasal çarpımdır. Buradan $\lambda$'nın tersinin $\mu^2$ olduğunu çıkarın.
:::

::: exercise exr:arf-liouville-sum {level=2}
$\sum_{d \mid n} \lambda(d)$ toplamının $n$ bir kare olduğunda 1, diğer durumlarda 0 olduğunu ispatlayın.
:::

::: exercise exr:arf-tau-bound {level=2}
Her $n \geq 1$ için $\tau(n) < 2\sqrt{n}$ olduğunu ispatlayın. Sonra her $p$ asalı için $(a + 1)/p^{a/3}$ üzerine bir sınır kullanarak $\tau(n) \leq 4 n^{1/3}$ olduğunu ispatlayın. Buradan $\tau(n) > \sqrt{n}$ eşitsizliğinin yalnızca sonlu sayıda $n$ için geçerli olduğunu çıkarın. Bilgisayarla yapılan bir arama, bunların en büyüğünün 1260 olduğunu gösterir.
:::

::: exercise exr:arf-even-perfect-digits {level=3}
$n$ çift sayı olan bir mükemmel sayı olsun.

1. $n$'nin son basamağının 6 ya da 8 olduğunu ispatlayın.
2. $n \neq 6$ için $n \equiv 1 \pmod 9$ olduğunu ispatlayın. $p$'nin tek sayı olduğunu ve $2^6 \equiv 1 \pmod 9$ olduğunu kullanın.
:::

::: exercise exr:arf-mu-floor {level=3}
Her gerçek $x \geq 1$ için $\sum_{n \leq x} \mu(n) \lfloor x/n \rfloor = 1$ olduğunu ispatlayın. $nm \leq x$ koşulunu sağlayan $(n, m)$ ikililerini çarpımlarına göre sayın. Buradan $\big| \sum_{n \leq x} \mu(n)/n \big| \leq 1$ olduğunu çıkarın.
:::

::: exercise exr:arf-irreducible {level=3}
@sec:arf-mobius kısmındaki gibi $N_p(n)$, $p$ modülünde $n$. dereceden monik indirgenemez polinomların sayısı olsun.

1. $n \leq 6$ için $N_2(n)$ değerlerini ve $N_3(2)$ değerini hesaplayın. 3 modülünde 2. dereceden indirgenemez polinomları listeleyin.
2. $n N_p(n) > p^n - 2 p^{n/2}$ olduğunu ispatlayın ve buradan $p$ modülünde her dereceden bir indirgenemez polinom bulunduğunu çıkarın.
3. $n N_p(n)/p^n$ oranının 1'e yakınsadığını gösterin; yani $n$. dereceden monik polinomların yaklaşık $n$ tanesinden biri indirgenemezdir.
:::

::: exercise exr:arf-odd-perfect {level=3}
$n$ tek sayı olan bir mükemmel sayı olsun.

1. Her asal kuvveti için $\sigma(p^a)/p^a < p/(p - 1)$ olduğunu ve $\sigma(n)/n < \prod_{p \mid n} p/(p - 1)$ olduğunu ispatlayın.
2. Buradan $n$'nin en az üç farklı asal çarpanı olduğunu çıkarın.
3. $n$'nin tam üç farklı asal çarpanı olduğunu varsayın: $p < q < r$. $p = 3$, $q = 5$ olduğunu ve $r$'nin 7, 11 ya da 13 olduğunu ispatlayın.
:::

::: exercise exr:arf-lambert {level=4 source=mobius1832}
Bu alıştırma Möbius'un serilerin ters çevrilmesi üzerine yazdığı makaleyi izler. Formal kuvvet serileriyle ya da $(0, 1)$ aralığındaki gerçek $x$ değerleri ve mutlak yakınsak toplamlarla çalışın. $f(x) = \sum_{n \geq 1} a_n x^n$ olsun ve şunu tanımlayın:
$$
F(x) = \sum_{m \geq 1} f(x^m) .
$$

1. $b = a * \mathbf{1}$ olmak üzere $F(x) = \sum_{N \geq 1} b_N x^N$ olduğunu ispatlayın.
2. $f(x) = \sum_{m \geq 1} \mu(m) \, F(x^m)$ olduğunu ispatlayın.
3. $\sum_{m \geq 1} x^m/(1 - x^m) = \sum_N \tau(N) x^N$ ve $\sum_{m \geq 1} \varphi(m) x^m/(1 - x^m) = x/(1 - x)^2$ olduğunu gösterin.
4. $\sum_{m \geq 1} \mu(m) x^m/(1 - x^m) = x$ olduğunu ispatlayın.
:::

::: exercise exr:arf-dirichlet-divisor {level=4 source=hardy2008}
N1'den şu olguyu kullanın: $m \geq 1$ tam sayıları için $H(m) = \log m + \gamma + \delta(m)$ ve $|\delta(m)| \leq 1/m$.

1. @prop:arf-hyperbola ve $s = \lfloor \sqrt{x} \rfloor$ ile $D(x) = 2x H(s) - s^2 + E_1$ ve $|E_1| \leq 2s$ olduğunu gösterin.
2. $0 \leq t < 1$ olmak üzere $s = \sqrt{x} - t$ yazın. $0 \leq u \leq 1/2$ için $|\log(1 - u) + u| \leq u^2$ eşitsizliğini kullanarak $x \geq 4$ için $2x \log s = x \log x - 2t\sqrt{x} + E_2$ ve $|E_2| \leq 2t^2$ olduğunu gösterin.
3. $x \geq 4$ için, açık bir $C$ ile $|D(x) - x \log x - (2\gamma - 1)x| \leq C\sqrt{x}$ olduğu sonucuna varın.
:::

::: exercise exr:arf-abundant-compute {level=2 compute=true}
@alg:arf-sieve algoritmasındaki gibi $\sigma$ için bir kalbur kullanarak $10^5$'ten küçük bol sayıları listeleyen bir program yazın. Bunların 24 794 tane olduğunu, tek sayı olanların en küçüğünün 945 olduğunu ve 210 tanesinin tek sayı olduğunu kontrol edin. Sonra $k = 2, \dots, 5$ için $10^k$'den küçük bol sayıların oranını yazdırın.
:::

---
title: Kuvvet serilerinin çarpımı
source: content/N1-calculus/15-power-series/07-ps-products.md
source_hash: "b83a91ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, geometrik serinin karesini aldı ve $\sum (n + 1) x^n = 1/(1 - x)^2$ sonucunu buldu (@ex:ser-cauchy-geometric). Bu, @sec:ps-termwise içindeki türevle aynı seridir. Bunun arkasındaki kural Cauchy çarpımıdır ve kuvvet serileri için her iki yarıçapın içinde işe yarar.

::: proposition prop:ps-product (Kuvvet serilerinin çarpımı)
$f(x) = \sum a_n x^n$ serisinin yakınsaklık yarıçapı $R_1$, $g(x) = \sum b_n x^n$ serisinin yarıçapı $R_2$ olsun ve şunu tanımlayalım:
$$ d_n = \sum_{k=0}^n a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
O zaman $\sum d_n x^n$ serisi $|x| < \min(R_1, R_2)$ için yakınsar ve toplamı $f(x) g(x)$ olur. Yarıçapı en az $\min(R_1, R_2)$ kadardır.
:::

::: proof
$|x| < \min(R_1, R_2)$ olsun. @prop:ps-radius gereğince iki seri de $x$ noktasında mutlak yakınsaktır. Bunların Cauchy çarpımının (@def:cauchy-product) terimleri şunlardır:
$$ \sum_{k=0}^n a_k x^k \, b_{n-k} x^{n-k} = d_n x^n , $$
ve @thm:cauchy-product gereğince çarpım yakınsar ve toplamı $f(x) g(x)$ olur. Çarpım, $|x| < \min(R_1, R_2)$ koşulunu sağlayan her $x$ için yakınsadığından yarıçapı en az bu minimum kadardır.
:::

::: lean prop:ps-product
:::

::: example ex:ps-product-examples (Çarpımlar)
1. $a_n = 1$ ve $b_n = (-1)^n$ için $d_n = \sum_{k=0}^n (-1)^{n-k}$ olur. Bu toplam çift $n$ için 1, tek $n$ için 0'dır. Böylece $\frac{1}{1 - x} \cdot \frac{1}{1 + x} = \sum x^{2n}$ bulunur. Bu, olması gerektiği gibi $\frac{1}{1 - x^2}$ için geometrik seridir.
2. $\sum x^n$ ile $\sum_{n \ge 1} x^n/n$ serilerinin çarpımında $n \ge 1$ için $d_n = 1 + \frac12 + \dots + \frac1n$ olur. Bu, harmonik toplam $H_n$'dir. Yani $|x| < 1$ için $\sum H_n x^n = \frac{1}{1 - x} \sum_{n \ge 1} \frac{x^n}{n}$ olur. İkinci çarpan, @eq:ps-log-series ve Bölüm 16 gereğince $-L(-x) = -\ln(1 - x)$ ifadesidir.
:::

Bir uç noktada bu kural bozulabilir: $\sum (-1)^n x^n/\sqrt{n + 1}$ serisinin karesi $x = 1$ noktasında ıraksar (@ex:ser-cauchy-fails).

Çarpım, bir oranın serisini de verir. $g(x) = \sum b_n x^n$ serisinde $b_0 \ne 0$ olsun ve $1/g$ fonksiyonunun 0 civarında bir $\sum e_n x^n$ serisi olsun. O zaman çarpım $1$ serisidir, yani $b_0 e_0 = 1$ ve $n \ge 1$ için $\sum_{k=0}^n b_k e_{n-k} = 0$ olur. Bu, katsayıları teker teker verir:
$$ e_0 = \frac{1}{b_0} , \qquad e_n = -\frac{1}{b_0} \sum_{k=1}^n b_k e_{n-k} \quad (n \ge 1) . $$ {#eq:ps-reciprocal}

::: example ex:ps-fibonacci (Fibonacci katsayılı bir seri)
$1/(1 - x - x^2)$ için bir kuvvet serisi bulun.

Burada $b_0 = 1$, $b_1 = b_2 = -1$ ve $n \ge 3$ için $b_n = 0$'dır. @eq:ps-reciprocal gereğince $e_0 = 1$, $e_1 = e_0 = 1$ ve $n \ge 2$ için $e_n = e_{n-1} + e_{n-2}$ olur. Bunlar Fibonacci sayılarıdır: $e_n = F_{n+1}$ ve değerler $1, 1, 2, 3, 5, 8, 13, \dots$ biçimindedir.

Serinin var olduğunu varsaydık, bu yüzden kontrol etmemiz gerekir. Tümevarımla $F_{n+1} \le 2^n$ olur, bu yüzden $\sum F_{n+1} x^n$ serisi $\sum (2|x|)^n$ ile karşılaştırılarak $|x| < \frac12$ için yakınsar. $1 - x - x^2$ polinomunun yarıçapı $\infty$'dur, bu yüzden @prop:ps-product gereğince $|x| < \frac12$ için şu eşitlik geçerlidir:
$$ (1 - x - x^2) \sum_{n=0}^\infty F_{n+1} x^n = \sum_{n=0}^\infty (F_{n+1} - F_n - F_{n-1}) x^n = 1 , $$
burada $F_0 = F_{-1} = 0$ alınır ve son eşitlik özyinelemeden gelir. Yani $|x| < \frac12$ için $\sum F_{n+1} x^n = 1/(1 - x - x^2)$ olur. @exr:ps-fibonacci, yarıçapın $(\sqrt 5 - 1)/2 \approx 0.618$ olduğunu gösterir. Bu, $1 - x - x^2$ polinomunun 0'a en yakın köküdür.
:::

::: remark rem:ps-reciprocal
$g$, bir kuvvet serisinin toplamıysa ve $g(0) \ne 0$ ise, $1/g$ fonksiyonu 0 civarında @eq:ps-reciprocal serisinin toplamıdır. Yarıçapın pozitif olduğunun ispatı, @ex:ps-fibonacci içindeki gibi $e_n$ değerlerini sınırlar ve karmaşık sayılarla daha kolaydır (N5). Böylece analitik fonksiyonların toplamları, çarpımları, oranları ve bileşkeleri tanımlı oldukları yerde analitiktir.
:::

::: pitfall pit:ps-product-not-termwise
İki kuvvet serisinin çarpımı $\sum a_n b_n x^n$ değildir. $\sum x^n$ serisinin kendisiyle çarpımında bu seri yine $\sum x^n = \frac{1}{1 - x}$ olur, $\frac{1}{(1 - x)^2}$ olmaz. Çarpımın her $d_n$ katsayısı, kuvvetleri toplamı $n$ olan bütün $a_k b_{n-k}$ çiftlerini toplar.
:::

::: check chk:ps-product
1. $\sum x^n$ ile $\sum x^{2n}$ serilerinin çarpımının ilk dört katsayısını bulun.
2. @eq:ps-reciprocal ile $1/(1 - x + x^2)$ serisinin ilk dört katsayısını bulun.
3. $\sum a_n x^n$ ve $\sum b_n x^n$ serilerinin yarıçapları 2 ve 3 olsun. Çarpımlarının yarıçapı hakkında ne söyleyebilirsiniz?
:::

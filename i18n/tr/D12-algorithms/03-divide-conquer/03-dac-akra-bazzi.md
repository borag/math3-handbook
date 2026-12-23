---
title: Akra-Bazzi teoremi
source: content/D12-algorithms/03-divide-conquer/03-dac-akra-bazzi.md
source_hash: "3b17022f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'deki ortancaların ortancası (@alg:srt-select), yaklaşık $n/5$ anahtar üzerinde bir çağrı ve en çok yaklaşık $7n/10$ anahtar üzerinde bir çağrı yapar. Maliyeti, yuvarlamayı saymazsak $T(n) = T(n/5) + T(7n/10) + n$ eşitliğini sağlar. İki parçanın büyüklükleri farklıdır, bu yüzden ana teorem uygulanamaz. Özyineleme ağacının düzeylerinde artık tek büyüklükte düğümler yoktur ve yapraklar farklı derinliklerde bulunur. M. Akra ve L. Bazzi 1998'de bu tür bütün indirgeme bağıntıları için tek bir formül buldu [@akra1998].

## İndirgeme bağıntıları

Teorem, $x \ge 1$ gerçek değişkenli bir fonksiyon için en basit hâlindedir. Orada $b_i x$ büyüklüklerinin yuvarlanmasına gerek yoktur.

::: definition def:dac-akra-bazzi-recurrence (Akra-Bazzi indirgeme bağıntısı)
$k \ge 1$ olsun. $a_1, \dots, a_k > 0$ ve $0 < b_1, \dots, b_k < 1$ sabit olsun. Her $i$ için $x_0 \ge 1/b_i$ olsun. $g$, $[1, \infty)$ aralığından $[0, \infty)$ aralığına giden ve her $[1, x]$ aralığında bir [[riemann-integral|Riemann integrali]] olan bir fonksiyon olsun. $[1, \infty)$ üzerinde tanımlı bir $T$ fonksiyonu, $[1, x_0]$ üzerinde iki pozitif sabit arasında kalıyorsa ve şu eşitliği sağlıyorsa bir Akra-Bazzi indirgeme bağıntısını sağlar:
$$
T(x) = \sum_{i=1}^{k} a_i T(b_i x) + g(x) \qquad \text{şu değerler için: } x > x_0 .
$$
:::

::: lean def:dac-akra-bazzi-recurrence
:::

$x_0 \ge 1/b_i$ koşulu, $x > x_0$ için $b_i x \ge 1$ olmasını sağlar. Böylece indirgeme bağıntısı, $T$'nin yalnızca $[1, \infty)$ üzerindeki değerlerini kullanır. $g$ fonksiyonu çok hızlı değişmemelidir. Bunun anlamı şudur.

::: definition def:dac-polynomial-growth (Polinom büyüme)
$[1, \infty)$ aralığından $[0, \infty)$ aralığına giden bir $g$ fonksiyonu, $0 < b < 1$ olan her $b$ için şu koşulu sağlayan $c_1, c_2 > 0$ ve $x_1 \ge 1/b$ sabitleri varsa polinom büyümeye sahiptir:
$$
c_1 g(x) \le g(u) \le c_2 g(x) \qquad \text{eğer } x \ge x_1 \text{ ve } bx \le u \le x .
$$
:::

::: lean def:dac-polynomial-growth
:::

$c \ge 0$ ve $d \ge 0$ olmak üzere her $x^c (\log x)^d$ fonksiyonu polinom büyümeye sahiptir. Her pozitif sabit de öyledir. $2^x$ fonksiyonu sahip değildir, çünkü $2^{x/2}/2^x = 2^{-x/2}$ 0'a yakınsar.

## Üs

$\varphi(p) = \sum_i a_i b_i^p$ fonksiyonu süreklidir ve her $b_i < 1$ olduğu için kesin azalandır. $p \to -\infty$ iken $\infty$'a, $p \to \infty$ iken 0'a gider. Bu yüzden $\varphi(p) = 1$ olan tek bir gerçek $p$ sayısı vardır. @fig:dac-akra-bazzi üç indirgeme bağıntısı için $\varphi$ fonksiyonunu gösteriyor.

::: figure fig:dac-akra-bazzi {fig=d12-dac-akra-bazzi width=0.75}
Üç indirgeme bağıntısı için $\varphi(p) = \sum_i a_i b_i^p$ fonksiyonu ve $\varphi = 1$ doğrusu. Her eğri azalır ve doğruyu kendi indirgeme bağıntısının üssünde keser: $T(n/5) + T(7n/10)$ için $p \approx 0.840$, $T(n/3) + T(2n/3)$ için $p = 1$, $3T(n/2)$ için $p = \log_2 3$.
:::

Tek parça için $a b^p = 1$ eşitliği $p = \log_{1/b} a$ verir. Bu, ana teoremdeki yaprakların üssüdür. Genel durumda $x^p$, özyineleme ağacının yapraklarının ağırlıklı bir sayımıdır ve aşağıdaki integral bütün düzeylerin $g$ işini toplar.

::: theorem thm:dac-akra-bazzi (Akra-Bazzi teoremi) {lean="none: Mathlib has the Akra-Bazzi theorem only for recurrences on the natural numbers, with a sum in place of the integral"}
$T$, $g$ fonksiyonu polinom büyümeye sahip (@def:dac-polynomial-growth) bir Akra-Bazzi indirgeme bağıntısını (@def:dac-akra-bazzi-recurrence) sağlasın. $p$, $\sum_i a_i b_i^p = 1$ olan gerçek sayı olsun. O zaman
$$
T(x) = \Theta\Bigl( x^p \Bigl( 1 + \int_1^x \frac{g(u)}{u^{p+1}} \, du \Bigr) \Bigr) .
$$
:::

Bu ifadeye **Akra-Bazzi teoremi** (Akra-Bazzi theorem) denir [@akra1998]. Buradaki polinom büyümeli biçim, [@cormen2022, Kısım 4.7] içindeki biçimdir.

::: proof
$I(x) = \int_1^x g(u) u^{-p-1} \, du$ ve $F(x) = x^p (1 + I(x))$ yazın. İlk adım, $F$'nin indirgeme bağıntısındaki kusurunu sınırlar. $x > x_0$ olsun. O zaman $b_i x \ge 1$ ve $I(b_i x) = I(x) - J_i(x)$ olur. Burada $J_i(x) = \int_{b_i x}^x g(u) u^{-p-1} \, du$. $\sum_i a_i b_i^p = 1$ olduğundan
$$
\sum_{i=1}^{k} a_i F(b_i x) = x^p \sum_{i=1}^{k} a_i b_i^p \bigl( 1 + I(x) - J_i(x) \bigr) = F(x) - E(x) ,
$$
olur. Burada $E(x) = x^p \sum_i a_i b_i^p J_i(x)$. $b = \min_i b_i$ olsun ve @def:dac-polynomial-growth içinde bu $b$ için $c_1, c_2$ ve $x_1$ sabitlerini alın. $x_0 \ge x_1$ olduğunu varsayabiliriz. Daha büyük bir $x_0$ varsayımları korur, çünkü $g$ sınırlı aralıklarda sınırlıdır. Böylece indirgeme bağıntısı, $T$'yi $[1, x_1]$ üzerinde iki pozitif sabit arasında tutar. $u$, $[b_i x, x]$ aralığında iken $c_1 g(x) \le g(u) \le c_2 g(x)$ olur ve $u^{-p-1}$, $x^{-p-1}$ ile $(b_i x)^{-p-1}$ arasında kalır. Aralığın uzunluğu $(1 - b_i)x$'tir. Dolayısıyla $J_i(x)$, $g(x)/x^p$ ile çarpılmış iki pozitif sabit arasında kalır ve $0 < d_1 \le d_2$ olan sabitler vardır:
$$
d_1 g(x) \le E(x) \le d_2 g(x) \qquad \text{şu değerler için: } x > x_0 .
$$

Şimdi $[1, \infty)$ aralığını $[1, x_0]$, $(x_0, x_0/\beta]$, $(x_0/\beta, x_0/\beta^2]$ ve bu biçimde devam eden aralıklara bölün. Burada $\beta = \max_i b_i$. İlkinden sonraki bu aralıklardan birindeki bir $x$ için her $b_i x \le \beta x$ daha önceki bir aralıkta kalır. Böylece her $x \ge 1$ için $c F(x) \le T(x) \le C F(x)$ eşitsizliğini, aralıklar üzerinde tümevarımla ispatlayabiliriz. $[1, x_0]$ üzerinde $T$ iki pozitif sabit arasında kalır, $F$ de öyledir, çünkü $1 \le 1 + I(x) \le 1 + I(x_0)$. Bu yüzden yeterince küçük bir $c > 0$ ve yeterince büyük bir $C$ için sınırlar $[1, x_0]$ üzerinde geçerlidir. Ayrıca $c \le 1/d_2$ ve $C \ge 1/d_1$ alırız. $x > x_0$ için tümevarım şunu verir:
$$
T(x) \le C \sum_{i=1}^{k} a_i F(b_i x) + g(x) = C F(x) - C E(x) + g(x) \le C F(x) - (C d_1 - 1) g(x) \le C F(x) ,
$$
ve aynı biçimde $T(x) \ge c F(x) + (1 - c d_2) g(x) \ge c F(x)$ olur.
:::

## Taban, tavan ve küçük değişiklikler

Bir algoritma kendisini tam sayı büyüklüklerinde çağırır, örneğin $\lfloor n/5 \rfloor$ ve $\lceil 7n/10 \rceil + 6$ gibi. Teorem, tam sayılar üzerinde tanımlı ve
$$
T(n) = \sum_{i=1}^{k} a_i T(b_i n + h_i(n)) + g(n) ,
$$
eşitliğini sağlayan bir $T$ fonksiyonu için de geçerlidir. Burada $b_i n + h_i(n)$, $n$'den küçük bir tam sayıdır ve $h_i(n)$ değişikliği küçüktür. $|h_i(n)| \le 1$ olan taban ve tavan işlemlerine izin verilir [@cormen2022, Kısım 4.7]. Lean kütüphanesi teoremi, $n/(\log n)^2$'den daha yavaş büyüyen $h_i(n)$ değişiklikleriyle ispatlar. Bu, sabit değişiklikleri kapsar. Kütüphane integral yerine bir toplam kullanır, bunu bölümün sonundaki Lean kısmı gösterir. İspat, yukarıdakini izler ve değişikliklere daha fazla özen gösterir. Uygulamada indirgeme bağıntısını yuvarlamadan çözeriz ve sonucu yuvarlanmış indirgeme bağıntısı için kullanırız.

::: check chk:dac-akra-bazzi
1. $T(x) = 4T(x/2) + x$ ve $T(x) = T(x/2) + T(x/2) + 1$ için $p$'yi bulun.
2. $g(x) = x^2 \log x$ polinom büyümeye sahip midir? $g(x) = x^{\log x}$ sahip midir?
3. $T(x) = T(x/2) + T(x/3) + T(x/6) + x$ için $p$, 1'den büyük müdür, küçük müdür?
:::

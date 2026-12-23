---
title: "Fark denklemleri"
source: content/C6-signal-processing/05-z-transform/03-ztrf-difference.md
source_hash: "5e3b6557"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y[n] = x[n] + y[n-1] - \frac14 y[n-2]$'yi alın ve içine darbeyi gönderin. Elle $1, 1, \frac34, \frac12, \frac{5}{16}$ elde edersiniz. Bunlar @ex:ztrf-inversion örneğindeki $(n+1)\, 2^{-n}$ sayılarıdır. Bunu tahmin etmeden nasıl görebilirsiniz?

## Geçmişi sıfır olan bir özyineleme

$b_0, \dots, b_M$ ve $a_1, \dots, a_N$ sayılarını sabit tutun ve şunu ele alın:
$$ y[n] = \sum_{k=0}^{M} b_k\, x[n-k] + \sum_{j=1}^{N} a_j\, y[n-j] \qquad (n \in \mathbb{Z}) . $$ {#eq:ztrf-recursion}
Bu, girdisi olan bir [[linear-difference-equation|doğrusal fark denklemi]]dir (@thm:lmm-difference-equation içinde $x = 0$ durumu vardır). @rem:ltis-many-solutions açıklamasının gösterdiği gibi, birçok $y$ çözümü vardır ve sıfır olan bir geçmiş bunlardan yalnız birini seçer. Bütün $n < n_0$'lar için $x[n] = 0$ olsun. O zaman $y[n] = 0$ koşulunu bütün $n < n_0$'lar için sağlayan tam olarak bir çözüm vardır, çünkü denklem $y[n_0]$'ı, sonra $y[n_0 + 1]$'i ve böyle devam ederek ötekileri verir. Bu çözüm $x$'e doğrusal olarak bağlıdır ve ötelenmiş bir girdi ötelenmiş çözümü verir. Demek ki özyineleme, geçmişi sıfır olan sinyaller üzerinde tek bir DZD sistemi tanımlar ve bu sistem nedenseldir.

Darbe yanıtı $h$ en çok geometrik olarak büyür. $L = \max(1, \sum_j |a_j|)$ koyun ve $m_n$, $k \le n$ üzerinden $|h[k]|$'nin maksimumu olsun. $n > M$ için girdi bitmiştir, dolayısıyla $|h[n]| \le \sum_j |a_j|\, |h[n-j]|$, $m_n \le L\, m_{n-1}$ verir. Demek ki $h$'nin dönüşümü en azından $|z| > L$ için yakınsar.

::: definition def:ztrf-transfer-function (Aktarım fonksiyonu)
Bir DZD sisteminin, yakınsama bölgesi boş olmayan bir $h$ darbe yanıtı olsun. Sistemin **aktarım fonksiyonu** (transfer function), yakınsama bölgesiyle birlikte, $h$'nin $H(z) = \sum_n h[n]\, z^{-n}$ z dönüşümüdür.
:::

::: lean def:ztrf-transfer-function
:::

Özyineleme için @eq:ztrf-recursion içinde $x = \delta$ koyun ve dönüşüm alın. $j$ adımlık bir gecikme bir $z^{-j}$ çarpanıdır, dolayısıyla şu geçerlidir:
$$ H(z) = \frac{B(z)}{A(z)} , \qquad B(z) = \sum_{k=0}^{M} b_k\, z^{-k} , \qquad A(z) = 1 - \sum_{j=1}^{N} a_j\, z^{-j} . $$ {#eq:ztrf-quotient}
Filtre katsayıları payda, eski çıktılar ise zıt işaretle paydada durur. Birim çember üzerinde bu, @eq:ltis-rational eşitliğidir. Bu kısmın başındaki özyineleme için $H(z) = \frac{1}{1 - 1/z + 1/(4z^2)} = \frac{1}{(1 - 0.5/z)^2}$'dir ve bu, sayıları açıklar.

## Kutuplar ve kuvvetler

$A$ da $B$ de $w = \frac1z$'nin polinomlarıdır. $b_M \ne 0$ ise, $a_N \ne 0$ ya da $N = 0$ ise ve $A$ ile $B$'nin ortak sıfırı yoksa, $H = B/A$'nın en sade biçimde olduğunu söyleriz. $A$'nın sabit terimi $1$'dir, dolayısıyla şu geçerlidir:
$$ A(z) = \prod_{i=1}^{\ell} \Big( 1 - \frac{p_i}{z} \Big)^{m_i} , \qquad m_1 + \dots + m_\ell = N , $$ {#eq:ztrf-factored}
burada $p_i \ne 0$ sayıları birbirinden farklıdır. Bir kutbu her zaman, $A$'nın $w$'deki $\frac{1}{p_i}$ sıfırıyla değil, $z$ düzlemindeki $p_i$ yeriyle adlandırırız.

::: theorem thm:ztrf-rational (Özyinelemelerin darbe yanıtları) {lean="none: the impulse responses of a recursion as sums of polynomials times powers of the poles need partial fractions for rational functions, which Mathlib does not have in this form"}
$H = B/A$, @eq:ztrf-factored içindeki $A$ ile, en sade biçimde olsun ve $h$, geçmişi sıfır olan @eq:ztrf-recursion özyinelemesinin darbe yanıtı olsun.

(a) $q_i$'nin derecesi tam olarak $m_i - 1$ olmak üzere, öyle $q_1, \dots, q_\ell$ polinomları vardır ki şu geçerlidir:
$$ h[n] = \sum_{i=1}^{\ell} q_i(n)\, p_i^n \qquad \text{şunu sağlayan bütün } n \ge 0 \text{ için: } n > M - N . $$ {#eq:ztrf-powers}
$0 \le n \le M - N$ için $h[n] = s_n + \sum_i q_i(n)\, p_i^n$ olan $s_n$ sayıları vardır ve $s_{M-N} \ne 0$'dır.

(b) $h$'nin yakınsama bölgesi $|z| > \max_i |p_i|$'dir. $N = 0$ ise bölge $\mathbb{C} \setminus \{0\}$'dır.

(c) $\mathbb{C} \setminus \{0\}$'da $H$'nin kutupları, mertebeleri $m_i$ olmak üzere, $p_i$'lerdir. $0$'da $H$ fonksiyonunun $M > N$ ise mertebesi $M - N$ olan bir kutbu, $M < N$ ise mertebesi $N - M$ olan bir sıfırı, $M = N$ ise $0$ olmayan bir değeri vardır.
:::

::: proof
$N = 0$ için $h[n] = b_n$'dir ve bütün maddeler çıkar. $N \ge 1$ olsun. $A$'nın $w$'deki sıfırları, mertebeleri $m_i$ olmak üzere, $\frac{1}{p_i}$ noktalarıdır. @cor:laur-partial-fractions gereğince şu geçerlidir:
$$ \frac BA = \sum_{n=0}^{M-N} s_n w^n + \sum_{i=1}^{\ell} \sum_{l=1}^{m_i} \frac{A_{il}}{(w - 1/p_i)^l} , \qquad A_{i m_i} \ne 0 . $$
Birinci toplam, $B$'nin $A$'ya bölünmesindeki bölüm polinomudur. Derecesi $M - N$'dir ve $M < N$ ise $0$'dır. $|w| < \min_i \frac{1}{|p_i|}$ için her kesri seriye açarız. $w - \frac{1}{p} = -\frac1p (1 - pw)$ olduğundan şu geçerlidir:
$$ \frac{1}{(w - 1/p)^l} = \frac{(-p)^l}{(1 - pw)^l} = (-p)^l \sum_{n \ge 0} \binom{n + l - 1}{l - 1}\, p^n w^n . $$
Binom katsayısı, $n$'nin derecesi $l - 1$ olan bir polinomudur. Demek ki $p_i$ kutuplu terimlerin toplamı $\sum_n q_i(n) p_i^n w^n$'dir. $q_i$'nin derecesi $m_i - 1$'dir, çünkü yalnızca $l = m_i$ olan terim bu dereceye ulaşır ve onun $A_{i m_i}$ çarpanı $0$ değildir. $h$'nin dönüşümü $\sum_{n \ge 0} h[n] w^n$ kuvvet serisidir ve $w = 0$ yakınında $B/A$'ya eşittir. Katsayıları biriciktir ve bu (a)'yı verir.

(b) Açılım $|w| < \min_i \frac{1}{|p_i|}$ için yakınsamayı gösterir. Daha büyük bir bölge bir $p_i$ noktasını içerirdi ve $H$ orada holomorf olurdu. Ama $B(p_i) \ne 0 = A(p_i)$'dir, dolayısıyla $H$, $p_i$'nin yakınında sınırsızdır.

(c) $p_i$'lerdeki mertebeler @eq:ztrf-factored eşitliğinden ve $B(p_i) \ne 0$'dan çıkar. $z \to 0$, yani $|w| \to \infty$ iken $B/A$ oranı, $0$ olmayan bir çarpanla, $-\frac{b_M}{a_N} w^{M-N}$ gibi davranır.
:::

Demek ki her kutup tek bir tür hareket verir. $0 < p < 1$ olan bir kutup bir azalma verir; gerçek bir özyinelemenin basit bir $re^{\pm i\theta}$ çifti ise $r^n$ ile frekansı $\theta$ olan bir tonun çarpımını verir. $0$'daki bir kutup yalnızca ilk $M - N + 1$ örneği değiştirir.

::: example ex:ztrf-double-pole (Çift katlı bir kutup ve iki istisna örnek)
$y[n] = x[n] + x[n-3] + y[n-1] - \frac14 y[n-2]$ olsun. Burada $M = 3$ ve $N = 2$'dir. $n \ge 0$ için $g[n] = (n+1) 2^{-n}$ ile $h[n] = g[n] + g[n-3]$ elde ederiz. $n \ge 3$ için bu, $\frac{n+1}{2^n} + \frac{8(n-2)}{2^n} = \frac{9n - 15}{2^n}$'dir, yani derecesi $1$ olan bir polinomla $0.5^n$'nin çarpımıdır. Teorem bu formülün daha $n > M - N = 1$ için geçerli olduğunu söyler. $n = 2$'de $\frac34 = g[2]$ verir. $n = 0$ ve $n = 1$'de $-15$ ve $-3$ verir, ama örnekler $1$ ve $1$'dir. Demek ki $s_0 = 16$ ve $s_1 = 4$'tür ve $1 + w^3$'ün $1 - w + \frac14 w^2$'ye bölünmesindeki bölüm polinomu $16 + 4w$'dir.
:::

::: example ex:ztrf-fibonacci (Fibonacci sayıları)
$y[n] = x[n] + y[n-1] + y[n-2]$ özyinelemesi darbeye $1, 1, 2, 3, 5, 8, \dots$ ile, yani Fibonacci sayılarıyla yanıt verir. Aktarım fonksiyonu $H(z) = \frac{1}{1 - 1/z - 1/z^2}$'dir. Kutupları $z^2 - z - 1$'in kökleri, yani $\varphi = \frac{1 + \sqrt5}{2} = 1.618$ ve $\psi = \frac{1 - \sqrt5}{2} = -0.618$'dir. Teorem gereğince $n \ge 0$ için $h[n] = c\, \varphi^n + d\, \psi^n$'dir ve $h[0] = h[1] = 1$, $h[n] = \frac{1}{\sqrt5} (\varphi^{n+1} - \psi^{n+1})$ verir. Bölge $|z| > 1.618$'dir ve birim çemberi içermez. Filtre kararsızdır: $0$ zamanındaki tek bir vuruş $h[50] = 20\,365\,011\,074$ çıktısını verir.
:::

::: check chk:ztrf-difference
1. $y[n] = 2x[n] - x[n-1] + 0.9\, y[n-1]$'in aktarım fonksiyonunu, kutbunu ve sıfırını bulun.
2. Bölgesi $|z| > 1$ olan $H(z) = \frac{1}{(1 - 1/z)(1 - 0.5/z)}$ için $h[n]$'yi bulun. İlk dört örneği iki yolla hesaplayın.
3. Nedensel bir özyineleme için $H(z) = \frac{1}{1 + 0.81/z^2}$'dir. Kutupları nelerdir? $h$'nin işaret deseni hangi periyotla değişir?
:::

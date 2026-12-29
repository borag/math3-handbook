---
title: Bernstein ve Markov eşitsizlikleri
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/05-jkbn-inequalities.md
source_hash: "8aa2cd31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türev için bir formül

Ters teoremler için öteki yönde bir sınıra ihtiyacımız var. Bir polinom en çok 1 ise türevi ne kadar büyük olabilir? Marcel Riesz, $T'$ için, cevabın kendisinden okunabildiği bir formül buldu [@rieszm1914].

::: theorem thm:jkbn-riesz (M. Riesz formülü) {lean="none: Mathlib has no such formula; the proof comes with the Lean file of the volume"}
$n \ge 1$ olsun, $T$, derecesi en çok $n$ olan, gerçek ya da karmaşık katsayılı bir trigonometrik polinom olsun ve $t_k = \frac{(2k-1)\pi}{2n}$ olsun. O zaman her gerçek $t$ için
$$ T'(t) = \sum_{k=1}^{2n} (-1)^{k+1} w_k \, T(t + t_k) , \qquad w_k = \frac{1}{4n \sin^2 \frac{t_k}{2}} , \qquad \sum_{k=1}^{2n} w_k = n . $$ {#eq:jkbn-riesz}
:::

Buna **M. Riesz interpolasyon formülü** (interpolation formula of M. Riesz) denir.

::: proof
$t_1, \dots, t_{2n}$ sayıları $\cos nt$'nin $[0, 2\pi)$ içindeki sıfırlarıdır. Şöyle olsun:
$$ \ell_k(t) = \frac{(-1)^k}{2n} \cos nt \, \cot \frac{t - t_k}{2} = \frac{1}{2n} \sin n(t - t_k) \, \cot \frac{t - t_k}{2} . $$
$n t_k = k\pi - \frac\pi2$ olduğundan iki biçim aynıdır. $\sin nu \cot \frac u2 = 1 + 2 \sum_{j=1}^{n-1} \cos ju + \cos nu$ olduğundan $\ell_k$ fonksiyonu $n$. dereceden bir trigonometrik polinomdur. $t_k$'de 1, öteki $t_j$'lerde 0'dır.

Demek ki $R = T - \sum_k T(t_k) \, \ell_k$ bütün $t_k$'lerde 0'dır. O zaman $R(t) - R(0) \cos nt$'nin bu $2n$ sıfırı ve ayrıca $0$ sıfırı vardır. Derecesi en çok $n$'dir, dolayısıyla 0'dır. $\cos nt$'nin $0$'daki türevi 0'dır. Bu yüzden $T'(0) = \sum_k T(t_k) \, \ell_k'(0)$'dır ve $\ell_k$'nin birinci biçimi şunu verir:
$$ \ell_k'(0) = \frac{(-1)^k}{2n} \cdot \frac{-1}{2 \sin^2 (t_k / 2)} = (-1)^{k+1} w_k . $$
Bu, $t = 0$ için formüldür. Her $t$ için elde etmek üzere onu $s \mapsto T(t + s)$'ye uygularız. $T(t) = \sin nt$ ve $t = 0$ ile formül $n = \sum_k (-1)^{k+1} w_k \sin n t_k = \sum_k w_k$ der.
:::

::: example ex:jkbn-riesz-one (Küçük dereceler)
$n = 1$ için noktalar $\frac\pi2$ ve $\frac{3\pi}{2}$'dir ve $w_1 = w_2 = \frac12$'dir. Demek ki
$$ T'(t) = \tfrac12 \Big( T \Big( t + \frac\pi2 \Big) - T \Big( t - \frac\pi2 \Big) \Big) $$
eşitliği $T(t) = a + b \cos t + c \sin t$ için geçerlidir. Bu, büyük adımlı bir sayısal türev gibi görünür, ama kesindir. $n = 4$ için ağırlıklar $1.6421$, $0.2025$, $0.0904$ ve $0.0650$, sonra ters sırayla aynı sayılardır. @fig:jkbn-riesz içinde görüldüğü gibi, 4 olan toplamın çoğu $t$'ye komşu iki noktadadır.
:::

::: figure fig:jkbn-riesz {fig=n23-jkbn-riesz width=0.85}
$n = 4$ için M. Riesz formülü. $t$'den $t_k$ uzaklığında, $T(t + t_k)$'nin $(-1)^{k+1} w_k$ çarpanı durur. Mutlak değerlerin toplamı 4'tür.
:::

Aşağıdaki program parçası, formülün Go dilindeki hâlidir. Paket onu, rastgele katsayılar için kesin türevle karşılaştırır.

```go file=examples/N23/jackson/jackson.go region=riesz
func RieszDerivative(f func(float64) float64, n int, t float64) float64 {
    sum := 0.0
    for k := 1; k <= 2*n; k++ {
        tk := float64(2*k-1) * math.Pi / float64(2*n)
        s := math.Sin(tk / 2)
        w := 1 / (4 * float64(n) * s * s)
        if k%2 == 0 {
            w = -w
        }
        sum += w * f(t+tk)
    }
    return sum
}
```

## Bernstein eşitsizliği

::: theorem thm:jkbn-bernstein (Bernstein eşitsizliği) {lean="none: Mathlib has no such inequality for trigonometric polynomials; the proof comes with the Lean file of the volume"}
$T$, derecesi en çok $n$ olan, gerçek ya da karmaşık katsayılı bir trigonometrik polinom olsun. O zaman $\lVert T' \rVert \le n \, \lVert T \rVert$'dir. $\sin nt$ için eşitlik geçerlidir.
:::

::: proof
$n = 0$ için iki taraf da 0'dır. $n \ge 1$ için @eq:jkbn-riesz, $|T'(t)| \le \sum_k w_k \lVert T \rVert = n \lVert T \rVert$ verir.
:::

Buna **trigonometrik polinomlar için Bernstein eşitsizliği** (Bernstein's inequality for trigonometric polynomials) denir. $x = \cos \theta$ değişken değiştirmesi onu aralığa taşır.

::: corollary cor:jkbn-bernstein-interval (Bir aralık üzerinde Bernstein eşitsizliği) {lean="none: Mathlib has no such inequality; the proof comes with the Lean file of the volume"}
$p$, derecesi en çok $n$ olan gerçek ya da karmaşık bir polinom ve $\lVert p \rVert$, $|p|$'nin $[-1, 1]$ üzerindeki maksimumu olsun. O zaman $|x| < 1$ için
$$ |p'(x)| \le \frac{n}{\sqrt{1 - x^2}} \, \lVert p \rVert . $$
:::

::: proof
$T(\theta) = p(\cos \theta)$ olsun. Derecesi en çok $n$'dir ve $T'(\theta) = -p'(\cos \theta) \sin \theta$'dır. Demek ki $|p'(\cos \theta)| \, |\sin \theta| \le n \lVert p \rVert$'dir.
:::

Aralığın içinde türevin büyüklüğü $n$'dir. Uçlarda sınır sonsuzdur ve orada başka bir sınıra ihtiyacımız var.

## Markov eşitsizliği

::: lemma lem:jkbn-schur (Bir ağırlıktan uçlara) {lean="none: Mathlib has no such lemma; it comes with the Lean file of the volume"}
$n \ge 1$ olsun ve $q$, derecesi en çok $n - 1$ olan, $[-1, 1]$ üzerinde $|q(x)| \sqrt{1 - x^2} \le 1$ koşulunu sağlayan bir polinom olsun. O zaman $[-1, 1]$ üzerinde $|q(x)| \le n$'dir.
:::

::: proof
$1 \le k \le n$ için $x_k = \cos \frac{(2k-1)\pi}{2n}$ olsun. Bunlar $T_n$'nin sıfırlarıdır.

*Ortada.* $|x| \le x_1$ olsun. O zaman $\sqrt{1 - x^2} \ge \sin \frac{\pi}{2n} \ge \frac1n$'dir, çünkü $0 \le u \le \frac\pi2$ için $\sin u \ge \frac{2u}{\pi}$'dir. Demek ki $|q(x)| \le n$'dir.

*Uçların yakınında.* $x_1 < x \le 1$ olsun; öteki uç benzerdir. $q$'nun $T_n$'nin sıfırlarında interpolasyonu şunu verir:
$$ q(x) = \sum_{k=1}^n \frac{q(x_k)}{T_n'(x_k)} \cdot \frac{T_n(x)}{x - x_k} , \qquad |T_n'(x_k)| = \frac{n}{\sqrt{1 - x_k^2}} . $$
Demek ki $|q(x_k) / T_n'(x_k)| \le \frac1n$'dir. Bütün $\frac{T_n(x)}{x - x_k}$ sayıları pozitiftir ve toplamları $T_n'(x)$'tir. Bu yüzden $|q(x)| \le \frac1n T_n'(x) = U_{n-1}(x)$'tir. $x = \cos \theta$ ile bu $\frac{\sin n\theta}{\sin \theta}$'dır ve $n$ üzerinden tümevarımla $|\sin n\theta| \le n |\sin \theta|$'dır.
:::

::: theorem thm:jkbn-markov (Markov) {lean="none: Mathlib has bounds for derivatives of polynomials at points outside the interval; the proof comes with the Lean file of the volume"}
$p$, derecesi en çok $n$ olan gerçek ya da karmaşık bir polinom olsun. $[-1, 1]$ üzerinde $\lVert p' \rVert \le n^2 \lVert p \rVert$'dir. $T_n$ için eşitlik geçerlidir.
:::

::: proof
$n \ge 1$ ve $\lVert p \rVert > 0$ olsun. @cor:jkbn-bernstein-interval gereğince $q = \frac{p'}{n \lVert p \rVert}$ polinomu @lem:jkbn-schur lemmasının koşulunu sağlar. Demek ki $|p'| \le n^2 \lVert p \rVert$'dir. $T_n$ için $T_n'(1) = n U_{n-1}(1) = n^2$'dir.
:::

Bu eşitsizliği A. A. Markov, bütün yüksek mertebeli türevler için en iyi sınırı ise kardeşi V. A. Markov buldu [@markoff1916]. Bu sınır $\lVert p^{(k)} \rVert \le T_n^{(k)}(1) \, \lVert p \rVert$'dir; onu ispatsız ifade ediyoruz. İkisine birlikte **Markov kardeşler eşitsizliği** (Markov brothers' inequality) denir. Aralığın dışında $T_n^{(k)}$'li sınır @thm:chba-growth teoreminin bir parçasıdır. @fig:jkbn-markov, $T_6$'nın türevi için iki sınırı gösteriyor.

::: figure fig:jkbn-markov {fig=n23-jkbn-markov width=0.8}
$[-1, 1]$ üzerinde $|T_6'(x)|$ mutlak değeri (düz çizgi); Bernstein'ın $\frac{6}{\sqrt{1 - x^2}}$ sınırının (kesikli) ve Markov'un $36$ sınırının (noktalı) altındadır. Eğri birinci sınıra 6 noktada değer, ikincisine ise yalnızca $\pm 1$'de ulaşır.
:::

İki eşitsizlik de gereklidir. İki sınırın küçük olanı yalnızca $1 - x^2 < \frac{1}{n^2}$ için, yani uçlara yakın yerlerde Markov'unkidir.

::: check chk:jkbn-inequalities
1. $T \in \mathcal{T}_{10}$ ve $|T| \le 3$ olsun. $|T'|$ ne kadar büyük olabilir?
2. $p$, $[-1, 1]$ üzerinde $|p| \le 1$ olan 10. dereceden bir polinom olsun. $|p'(0)|$ için Bernstein'dan hangi sınırı, Markov'dan hangi sınırı elde edersiniz?
3. @thm:jkbn-markov teoreminin ispatı, $x = 1$ yakınında Bernstein sınırını neden kullanmaz?
:::

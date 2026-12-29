---
title: Daha çok türev
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/04-jkbn-smooth.md
source_hash: "527b6bf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Periyodik durum

Bir türev, büyüklüğü $\frac1n$ olan bir çarpan verir. @eq:jkbn-favard-step ile her yeni türev bir çarpan daha verir.

::: theorem thm:jkbn-smooth (Pürüzsüz periyodik fonksiyonlar) {lean="none: Mathlib has no rate of approximation; the proof comes with the Lean file of the volume"}
$r \ge 1$ olsun ve $f$'nin periyodu $2\pi$ olsun. $f^{(r-1)}$'in mutlak sürekli ve $f^{(r)}$'nin sınırlı olduğunu varsayalım. O zaman her $n \ge 0$ için
$$ E_n^*(f) \le \Big( \frac{\pi}{2(n+1)} \Big)^r \, \lVert f^{(r)} \rVert . $$
:::

::: proof
$q = \frac{\pi}{2(n+1)}$ olsun. $f', \dots, f^{(r-1)}$ türevleri süreklidir. Demek ki @eq:jkbn-favard-step şunu verir:
$$ E_n^*(f) \le q \, E_n^*(f') \le \dots \le q^{r-1} \, E_n^*(f^{(r-1)}) , $$
ve @thm:jkbn-favard teoreminin 1. maddesi gereğince $E_n^*(f^{(r-1)}) \le q \, \lVert f^{(r)} \rVert$'dir.
:::

$n + 1$'in kuvveti doğrudur, ama $r \ge 2$ için $(\frac\pi2)^r$ sabiti en iyisi değildir. En iyisi Favard, Akhiezer ve Krein'in şu sayısıdır:
$$ K_r = \frac4\pi \sum_{j=0}^\infty \frac{(-1)^{j(r+1)}}{(2j+1)^{r+1}} , \qquad K_1 = \frac\pi2 , \quad K_2 = \frac{\pi^2}{8} , \quad K_3 = \frac{\pi^3}{24} . $$
Bunu ispatsız ifade ediyoruz; [@devorelorentz1993] kitabına bakın. $r \ge 2$ için bütün $K_r$'ler $\frac\pi2$'den küçüktür ve $K_r \to \frac4\pi$'dir. $r = 3$ için teoremde $K_3 = 1.29$ yerine $3.88$ vardır. Burada yalnızca $n$'nin kuvvetine ihtiyacımız var.

## Aralık

$[-1, 1]$ üzerinde bir polinomun integrali sorunsuz alınabilir. Bedeli, derecenin her adımda 1 azalmasıdır.

::: theorem thm:jkbn-smooth-interval (Bir aralık üzerinde pürüzsüz fonksiyonlar) {lean="none: Mathlib has no rate of approximation; the proof comes with the Lean file of the volume"}
$r \ge 1$ olsun ve $f$, $[-1, 1]$ üzerinde $f^{(r-1)}$'i mutlak sürekli ve $f^{(r)}$'si sınırlı olan bir fonksiyon olsun. O zaman her $n \ge r - 1$ için
$$ E_n(f) \le \Big( \frac\pi2 \Big)^r \, \frac{\lVert f^{(r)} \rVert}{(n+1) \, n \cdots (n - r + 2)} . $$
:::

::: proof
$r = 1$ için bu, @cor:jkbn-jackson-interval sonucunun 3. maddesidir. $r \ge 2$ olsun; o zaman $n \ge 1$'dir ve $f'$ süreklidir. $p \in \mathcal{P}_{n-1}$, $f'$'ye en iyi yaklaşım olsun ve $P$, $P' = p$ olan bir polinom olsun. O zaman $P \in \mathcal{P}_n$'dir, dolayısıyla
$$ E_n(f) = E_n(f - P) \le \frac{\pi}{2(n+1)} \, \lVert f' - p \rVert = \frac{\pi}{2(n+1)} \, E_{n-1}(f') . $$
Bunu $r - 1$ kez kullanırız. Son adım $E_{n-r+1}(f^{(r-1)}) \le \frac{\pi}{2(n-r+2)} \, \lVert f^{(r)} \rVert$'dir. Buradaki $n - r + 1$ derecesi negatif değildir.
:::

::: example ex:jkbn-cube ($|x|^3$ fonksiyonu)
$f(x) = |x|^3$ olsun. O zaman $f''(x) = 6|x|$ mutlak süreklidir ve $f''' = \pm 6$'dır. $r = 3$ ile teorem $E_n(f) \le (\frac\pi2)^3 \frac{6}{(n+1) n (n-1)}$ verir.

| $n$ | $4$ | $10$ | $20$ | $32$ |
| --- | --- | --- | --- | --- |
| $E_n(f)$ | $8.883 \cdot 10^{-3}$ | $5.852 \cdot 10^{-4}$ | $7.369 \cdot 10^{-5}$ | $1.802 \cdot 10^{-5}$ |
| sınır | $3.876 \cdot 10^{-1}$ | $2.349 \cdot 10^{-2}$ | $2.914 \cdot 10^{-3}$ | $7.104 \cdot 10^{-4}$ |

İki satır da $n^{-3}$ gibi azalır. $n^3 E_n(f)$ sayıları $0.569$, $0.585$, $0.590$ ve $0.590$'dır. $r = 1$ ya da $r = 2$ ile teorem yalnızca $n^{-1}$ ve $n^{-2}$ hızlarını verir.
:::

$f$'nin bütün mertebelerden türevleri varsa her $r$ için $n^r E_n(f) \to 0$'dır. @sec:jkbn-inverse kısmında, periyodik fonksiyonlar için karşıtının da geçerli olduğunu gösteriyoruz.

::: check chk:jkbn-smooth
1. $f$'nin periyodu $2\pi$ olsun ve $|f''| \le 1$ olsun. $E_n^*(f) \le 10^{-4}$'ün kesinleşmesi için $n$ ne kadar büyük olmalıdır?
2. $[-1, 1]$ üzerinde $f(x) = |x|^5$ için hangi $r$'ler kullanılabilir?
3. @thm:jkbn-smooth-interval teoremindeki paydanın çarpanları neden farklıdır, @thm:jkbn-smooth teoremindeki ise neden bir kuvvettir?
:::

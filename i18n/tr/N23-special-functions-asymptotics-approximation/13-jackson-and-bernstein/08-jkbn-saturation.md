---
title: Doygunluk ve yavaş yakınsama
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/08-jkbn-saturation.md
source_hash: "3e84db80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınırı olan bir yöntem

Bernstein polinomlarının hatasının büyüklüğü $x^2$ için $\frac1n$'dir ve doğrusal olmayan hiçbir fonksiyon için bundan küçük değildir (@exr:jkbn-bernstein-saturation). Fejér ortalamaları aynı olguyu gösterir. $\sigma_n f = \frac{1}{n+1} \sum_{k=0}^n S_k f$, Fourier serisinin kısmi toplamlarının ortalaması olsun (@def:fejr-cesaro-mean). Bu, $\mathcal{T}_n$'nin bir fonksiyonudur ve $\sigma_n f \to f$ yakınsaması düzgündür (@thm:fejr-fejer).

::: proposition prop:jkbn-saturation (Fejér ortalamalarının doygunluğu) {lean="none: Mathlib has the convergence of the Fejér means and no rate; the proof comes with the Lean file of the volume"}
$f$, periyodu $2\pi$ olan sürekli bir fonksiyon olsun.

1. $n \to \infty$ iken $\lVert \sigma_n f - f \rVert = o(\frac1n)$ ise $f$ sabittir.
2. $\sum_{k \in \mathbb{Z}} |k| \, |\hat f(k)| < \infty$ ise $\lVert \sigma_n f - f \rVert \le \frac{1}{n+1} \sum_{k \in \mathbb{Z}} |k| \, |\hat f(k)|$'dir.
:::

::: proof
$\sigma_n f$ ortalamasının Fourier katsayıları $|k| \le n$ için $(1 - \frac{|k|}{n+1}) \hat f(k)$, $|k| > n$ için 0'dır.

1. $k \ne 0$ ve $n \ge |k|$ olsun. $\sigma_n f - f$'nin $k$'deki Fourier katsayısı $-\frac{|k|}{n+1} \hat f(k)$'dir ve mutlak değeri en çok $\lVert \sigma_n f - f \rVert$'dir. Demek ki $|k| \, |\hat f(k)| \le (n+1) \lVert \sigma_n f - f \rVert \to 0$'dır ve $\hat f(k) = 0$'dır. Sürekli bir fonksiyonu Fourier katsayıları belirler (@thm:ltwo-parseval-fejer). Demek ki $f$, $\hat f(0)$ sabitidir.
2. Koşuldan $\sum |\hat f(k)| < \infty$ çıkar. Demek ki $f$, Fourier serisinin toplamıdır (@thm:fser-absolute-convergence) ve $\sigma_n f - f$'nin katsayılarının mutlak değerlerini toplarız. Bunlar $|k| \le n$ için $\frac{|k|}{n+1} |\hat f(k)|$'dir ve $|k| > n$ için $|\hat f(k)| \le \frac{|k|}{n+1} |\hat f(k)|$'dir.
:::

Madde 2, örneğin iki sürekli türevi olan her $f$ için geçerlidir. O zaman $f''$'nün katsayıları $c_k = -k^2 \hat f(k)$'dir ve $k \ne 0$ için $|k| \, |\hat f(k)| = \frac{|c_k|}{|k|} \le \frac12 \big( |c_k|^2 + \frac{1}{k^2} \big)$'dir. $k$ üzerinden toplam, Parseval formülü (@thm:ltwo-parseval-fejer) gereğince sonludur. $f(t) = \cos t$ için hata $\frac{1}{n+1}$'dir ve $n \ge 1$ için $E_n^*(f) = 0$'dır.

::: definition def:jkbn-saturation (Doygunluk) {lean="none: Mathlib has no notion of saturation; the definition comes with the Lean file of the volume"}
$A_1, A_2, \dots$, bir sürekli fonksiyonlar uzayından kendisine doğrusal dönüşümler olsun ve $\phi_n \to 0$ olmak üzere $\phi_n > 0$ olsun. Şu iki koşul geçerliyse dizi, $\phi_n$ mertebesiyle *doygundur*.

1. $\lVert A_n f - f \rVert = o(\phi_n)$ ise her $n$ için $A_n f = f$'dir.
2. $\lVert A_n f - f \rVert = O(\phi_n)$ olan ve en az bir $n$ için $A_n f \ne f$ olan bir $f$ vardır.

$\lVert A_n f - f \rVert = O(\phi_n)$ olan bütün $f$'lerin kümesine **doygunluk sınıfı** (saturation class) denir.
:::

Demek ki Fejér ortalamaları $\frac1n$ mertebesiyle doygundur. Doygunluk sınıfları, iki sürekli türevi olan bütün fonksiyonları içerir. Bernstein polinomları da $\frac1n$ mertebesiyle doygundur. $n(B_n f - f) \to 0$ yakınsaması düzgünse $f$ doğrusaldır (@exr:jkbn-bernstein-saturation) ve doğrusal $f$ için $B_n f = f$'dir.

En iyi yaklaşımda doygunluk yoktur: $E_n^*(f)$, 0'a istediğimiz kadar hızlı yakınsayabilir, örneğin trigonometrik polinomlar için. Demek ki basit bir doğrusal yöntem, tam da en pürüzsüz fonksiyonlar için en iyi yaklaşımın gerisinde kalabilir.

## Yavaş yakınsama

Öteki yönde hiçbir sınır yoktur.

::: theorem thm:jkbn-lethargy (Bernstein'ın uyuşukluk teoremi) {lean="none: Mathlib has no such theorem; the proof comes with the Lean file of the volume"}
$\varepsilon_0, \varepsilon_1, \dots$, $\varepsilon_n \to 0$ olan pozitif sayılar olsun. Her $n \ge 0$ için $E_n(f) \ge \varepsilon_n$ olan bir $f \in C[-1, 1]$ vardır.
:::

Buna **uyuşukluk teoremi** (lethargy theorem) denir.

::: proof
$\varepsilon_n' = \sup_{j \ge n} \varepsilon_j$ olsun. Bu sayılar artmaz, 0'a yakınsar ve $\varepsilon_n' \ge \varepsilon_n$'dir. Şöyle olsun:
$$ a_0 = \varepsilon_0' - \varepsilon_1' , \qquad a_k = \varepsilon_{3^{k-1}}' - \varepsilon_{3^k}' \quad (k \ge 1) , \qquad f = \sum_{k=0}^\infty a_k T_{3^k} . $$
O zaman $a_k \ge 0$ ve $\sum a_k = \varepsilon_0'$'dür. $[-1, 1]$ üzerinde $|T_{3^k}| \le 1$ olduğundan seri düzgün yakınsar ve $f$ süreklidir.

*$E_n(f)$'nin değeri.* $m \ge 0$, $3^m > n$ olan en küçük tam sayı olsun ve $p = \sum_{k < m} a_k T_{3^k} \in \mathcal{P}_n$ olsun. $0 \le j \le 3^m$ için $x_j = \cos \frac{j\pi}{3^m}$ olsun. $k \ge m$ için $3^{k-m}$ bir tek sayıdır, dolayısıyla $T_{3^k}(x_j) = \cos (3^{k-m} j \pi) = (-1)^j$'dir. Bu nedenle
$$ (f - p)(x_j) = (-1)^j \sum_{k \ge m} a_k . $$
Böyle $3^m + 1 \ge n + 2$ nokta vardır. Demek ki @prop:chba-lower-bound gereğince $E_n(f) \ge \sum_{k \ge m} a_k$'dir ve $p$, eşitliğin geçerli olduğunu gösterir.

*Sınır.* $n = 0$ için $m = 0$ ve $E_0(f) = \varepsilon_0'$'dür. $n \ge 1$ için $m \ge 1$'dir ve $3^{m-1} \le n$ olduğundan $E_n(f) = \varepsilon_{3^{m-1}}' \ge \varepsilon_n'$'dür.
:::

Weierstrass teoremi, her sürekli $f$ için $E_n(f) \to 0$ olduğunu söyler. Uyuşukluk teoremi, onların hepsi için bundan fazlasının doğru olmadığını söyler. Jackson teoremi gereğince böyle yavaş bir $f$'nin süreklilik modülü de 0'a yavaş yakınsar.

::: example ex:jkbn-slow (Yavaş bir fonksiyon)
$\varepsilon_n = \frac{1}{\ln(n + 3)}$ alın. O zaman her $n$ için $E_n(f) \ge \frac{1}{\ln (n + 3)}$'tür. $0.05$'lik bir hata elde etmek için $\ln(n + 3) \ge 20$, yani en az $4.8 \cdot 10^8$ olan bir derece gerekir.
:::

::: check chk:jkbn-saturation
1. Hangi $f$'ler için her $n \ge 1$'de $\lVert \sigma_n f - f \rVert \le \frac{1}{n^2}$'dir?
2. @thm:jkbn-lethargy teoreminin ispatı neden 2'nin kuvvetlerini değil de 3'ün kuvvetlerini kullanır?
:::

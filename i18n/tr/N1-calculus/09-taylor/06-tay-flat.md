---
title: Kalanın yok olmadığı durum
source: content/N1-calculus/09-taylor/06-tay-flat.md
source_hash: "57f6f45e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunun $a$ noktasında her mertebeden türevi olsun. O zaman $T_n(x)$ Taylor polinomları şu serinin kısmi toplamlarıdır:
$$ \sum_{k=0}^{\infty} \frac{f^{(k)}(a)}{k!} (x - a)^k , $$
bu, $f$ fonksiyonunun $a$ noktasındaki Taylor serisidir. Bölüm 15 bu tür kuvvet serilerini inceler. Burada yalnızca bir gerçeği not ediyoruz: $f(x) - T_n(x) = R_n(x)$ olduğundan, seri ancak ve ancak $n \to \infty$ iken $R_n(x) \to 0$ ise $f(x)$'e yakınsar.

0 noktasında $\exp$, $\sin$ ve $\cos$ için kalan, @ex:tay-exp-remainder gereğince her gerçek $x$ için 0'a yakınsar. 0 noktasında $1/(1 - x)$ için kalan, @ex:tay-polynomials gereğince $|x| < 1$ iken 0'a yakınsar ve seri $|x| \ge 1$ iken ıraksar. Her iki durumda da seri, yakınsadığı yerde fonksiyonu verir. Sıradaki örnek bunun her zaman doğru olmadığını gösteriyor.

::: lemma lem:tay-exp-small (Üstel fonksiyon her kuvveti aşar)
Her $m \ge 0$ ve her gerçek $x \ne 0$ için şu geçerlidir:
$$ \exp(-1/x^2) < m!\, x^{2m} . $$
:::

::: proof
@ex:tay-exp-remainder gereğince her $s > 0$ için $\exp(s) > s^m/m!$ olur. $s = 1/x^2$ alın. O zaman $\exp(1/x^2) > 1/(m!\, x^{2m})$ olur ve çarpmaya göre tersleri alırız.
:::

::: lean lem:tay-exp-small
:::

Demek ki $|x|^{-j} \exp(-1/x^2) < m!\, |x|^{2m - j}$ olur ve $2m > j$ için sağ taraf $x \to 0$ iken 0'a yakınsar. $|x|$'in negatif bir kuvveti, $\exp(-1/x^2)$ ifadesinin 0'a yakınsamasını engellemez.

::: example ex:tay-flat (0 noktasında bütün türevleri 0 olan pürüzsüz bir fonksiyon)
$x \ne 0$ için $f(x) = \exp(-1/x^2)$ ve $f(0) = 0$ olsun. @fig:tay-flat-function grafiği gösteriyor. $f$ fonksiyonunun $\mathbb{R}$ üzerinde her mertebeden türevi olduğunu ve her $k$ için $f^{(k)}(0) = 0$ olduğunu göstereceğiz.

$x \ne 0$ için zincir kuralı $f'(x) = 2x^{-3} \exp(-1/x^2)$ verir. Tümevarımla, $x \ne 0$ için şunu buluruz:
$$ f^{(k)}(x) = p_k(1/x) \exp(-1/x^2) , $$
burada $p_k$ polinomları $p_0 = 1$ ve $p_{k+1}(u) = 2u^3 p_k(u) - u^2 p_k'(u)$ eşitliklerini sağlar. Tümevarım adımı, çarpım kuralı ve zincir kuralıdır; $1/x$ ifadesinin türevi olarak $-1/x^2$ kullanılır.

0 noktasında yine tümevarım kullanırız. $f^{(k)}(0) = 0$ olsun. O zaman şu geçerlidir:
$$ \frac{f^{(k)}(x) - f^{(k)}(0)}{x} = \frac{1}{x}\, p_k(1/x) \exp(-1/x^2) . $$
Sağ taraf, $x^{-j} \exp(-1/x^2)$ terimlerinin sabit katlarının toplamıdır ve her biri @lem:tay-exp-small gereğince 0'a yakınsar. Böylece $f^{(k+1)}(0) = 0$ olur.

Demek ki $f$ fonksiyonunun 0 noktasındaki bütün Taylor polinomları 0'dır ve $f$ fonksiyonunun 0 noktasındaki Taylor serisi her $x$ için 0'a yakınsar. Ama $x \ne 0$ için $f(x) > 0$ olur. $R_n(x) = f(x)$ kalanı, hiçbir $x \ne 0$ için 0'a yakınsamaz.
:::

::: figure fig:tay-flat-function {fig=n1-flat-function width=0.9}
(a) $\exp(-1/x^2)$ fonksiyonunun $[-4, 4]$ üzerindeki grafiği. $|x| \to \infty$ iken 1'e yakınsar. (b) Aynı grafik $[-0.6, 0.6]$ üzerinde. 0 yakınında her $x^{2m}$ kuvvetinden daha düzdür ve 0 noktasındaki bütün türevleri 0'dır.
:::

@ex:tay-flat içindeki fonksiyon pürüzsüzdür ama 0 yakınındaki değerleri, 0 noktasındaki türevleriyle belirlenmez. $f$ fonksiyonunu $\exp$ fonksiyonuna ekleyin: toplam, 0 noktasında $\exp$ ile aynı Taylor serisine sahiptir ama farklı bir fonksiyondur. Demek ki Taylor teoremi, her seferinde tek bir $n$ için $T_n$ ve $R_n$ hakkında bir önermedir. Serinin $f$ fonksiyonuna yakınsayıp yakınsamadığı, @cor:tay-bound içindeki gibi $f^{(n+1)}$ türevinin büyüklüğüne bağlıdır; yalnızca var olmasına bağlı değildir.

$\exp(-1/x^2)$ gibi fonksiyonların bir kullanımı vardır. Bunlarla, bir aralığın dışında 0 olan ve içinde pozitif olan pürüzsüz fonksiyonlar kurulur, @exr:tay-bump içindeki gibi. Bu tür tümsek fonksiyonlar analizde ve geometride temel bir araçtır. Ayrıca pürüzsüz bir fonksiyonun bir noktadaki türevleri, @exr:tay-borel içindeki gibi, herhangi bir gerçek sayı dizisi olabilir.

::: check chk:tay-flat
1. @ex:tay-flat içindeki $p_1$ ve $p_2$ polinomlarını hesaplayın.
2. $g(x) = \exp(-1/x^2) + \exp(x)$ fonksiyonu, $x = 1$ noktasında 0 noktasındaki Taylor serisinin toplamına eşit midir?
3. @cor:tay-bound neden @ex:tay-flat içindeki fonksiyon için $R_n(x) \to 0$ sonucunu vermez?
:::

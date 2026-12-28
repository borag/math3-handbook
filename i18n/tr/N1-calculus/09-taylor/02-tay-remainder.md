---
title: Kalan
source: content/N1-calculus/09-taylor/02-tay-remainder.md
source_hash: "2106c596"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n = 0$ için $T_0$ polinomu $f(a)$ sabitidir ve ortalama değer teoremi, $a$ ile $x$ arasındaki bir $\xi$ için $R_0(x) = f(x) - f(a) = f'(\xi)(x - a)$ eşitliğini verir. Taylor teoremi bunu her $n$ için genişletir: kalan, polinomun bir sonraki terimine benzer ve türev bilinmeyen bir $\xi$ noktasında alınır.

::: theorem thm:taylor-lagrange (Lagrange kalanlı Taylor teoremi)
$f$, açık bir $I$ aralığında $n + 1$ kez türevlenebilir olsun ve $a, x \in I$, $x \ne a$ olsun. O zaman $a$ ile $x$ arasında, ikisinden de farklı öyle bir $\xi$ vardır ki
$$ f(x) = T_n(x) + \frac{f^{(n+1)}(\xi)}{(n+1)!} (x - a)^{n+1} . $$ {#eq:tay-lagrange}
:::

::: lean thm:taylor-lagrange
:::

::: theorem thm:taylor-cauchy (Cauchy kalanlı Taylor teoremi)
@thm:taylor-lagrange içindeki varsayımlar altında, $a$ ile $x$ arasında, ikisinden de farklı öyle bir $\xi$ vardır ki
$$ R_n(x) = \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n (x - a) . $$ {#eq:tay-cauchy}
:::

::: proof
$x$'i sabitleyin ve $J$, uç noktaları $a$ ile $x$ olan kapalı aralık olsun. $t \in J$ için $F(t)$ şöyle olsun:
$$ F(t) = f(x) - \sum_{k=0}^{n} \frac{f^{(k)}(t)}{k!} (x - t)^k . $$
Bu, hareketli $t$ noktasındaki Taylor polinomunun $x$'teki kalanıdır. Yani $F(a) = R_n(x)$ ve $F(x) = f(x) - f(x) = 0$ olur. $k \le n$ olan her $f^{(k)}$, $I$ üzerinde türevlenebilirdir. Çarpım kuralı ve zincir kuralı ile $k \ge 1$ olan terimin türevi şudur:
$$ \frac{f^{(k+1)}(t)}{k!} (x - t)^k - \frac{f^{(k)}(t)}{(k-1)!} (x - t)^{k-1} , $$
$k = 0$ olan terimin türevi ise $f'(t)$'dir. $k$ üzerindeki toplamda her terimin ikinci kısmı, kendinden önceki terimin birinci kısmıyla sadeleşir. Yalnızca son terimin birinci kısmı kalır ve şunu buluruz:
$$ F'(t) = -\frac{f^{(n+1)}(t)}{n!} (x - t)^n . $$ {#eq:tay-f-prime}
Şimdi $G$, $J$ üzerinde sürekli olsun, iç noktalarda türevlenebilir olsun ve orada $G' \ne 0$ olsun. $J$ üzerinde @thm:cauchy-mean-value ile $J$'nin öyle bir iç noktası $\xi$ vardır ki $\big(F(x) - F(a)\big) G'(\xi) = \big(G(x) - G(a)\big) F'(\xi)$ olur, yani
$$ R_n(x)\, G'(\xi) = \big(G(x) - G(a)\big) \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n . $$
@thm:taylor-lagrange için $G(t) = (x - t)^{n+1}$ alın. O zaman $G'(\xi) = -(n + 1)(x - \xi)^n \ne 0$ ve $G(x) - G(a) = -(x - a)^{n+1}$ olur. $G'(\xi)$'ye bölünce @eq:tay-lagrange bulunur. @thm:taylor-cauchy için $G(t) = t$ alın. O zaman $G' = 1$ ve $G(x) - G(a) = x - a$ olur, bu da @eq:tay-cauchy eşitliğini verir.
:::

::: lean thm:taylor-cauchy
:::

İki biçim, aynı $R_n(x)$ sayısını farklı $\xi$ noktalarıyla yazmanın iki yoludur. En çok kullanılan Lagrange biçimidir. Cauchy biçimi bazı durumlarda daha iyi sınırlar verir, @exr:tay-log-series içinde olduğu gibi. $n = 0$ için ikisi de ortalama değer teoremidir.

Teorem $\xi$'nin nerede olduğunu söylemez, bu yüzden uygulamada $a$ ile $x$ arasında $f^{(n+1)}$ için bir sınır kullanırız.

::: corollary cor:tay-bound (Hata sınırı)
@thm:taylor-lagrange içindeki varsayımlar altında, $a$ ile $x$ arasındaki bütün $t$ için $|f^{(n+1)}(t)| \le M$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ |f(x) - T_n(x)| \le \frac{M}{(n+1)!} |x - a|^{n+1} . $$ {#eq:tay-bound}
:::

::: lean cor:tay-bound
:::

Sınırı küçük yapan iki çarpan vardır: $x$, $a$'ya yakınken $|x - a|^{n+1}$ kuvveti ve büyük $n$ için $(n+1)!$ faktöriyeli. $M$ sınırı $n$ ile büyüyebilir ve o zaman faktöriyelin baskın çıkması gerekir.

::: example ex:tay-exp-remainder (Üstel fonksiyonun kalanı)
$\exp$ için 0'da @thm:taylor-lagrange şunu verir:
$$ \exp(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!} + \frac{\exp(\xi)}{(n+1)!} x^{n+1} $$
Burada $\xi$, 0 ile $x$ arasındadır. $\exp > 0$ olduğundan, $x > 0$ için kalan pozitiftir. Bu yüzden her $x > 0$ ve her $n$ için $\exp(x) > 1 + x + \dots + x^n/n!$ olur ve özellikle $\exp(x) > x^n/n!$ olur. @sec:tay-flat bunu kullanır. Her sabit $x$ için $\exp$'in monotonluğundan $|\exp(\xi)| \le \exp(|x|)$ olur ve @ex:ser-ratio içindeki gibi $|x|^{n+1}/(n+1)! \to 0$ olur. Yani kalan, $n \to \infty$ iken 0'a yakınsar ve şunu buluruz:
$$ \exp(x) = \sum_{k=0}^{\infty} \frac{x^k}{k!} \quad \text{şu gerçek sayıların her biri için: } x . $$
$x = 1$ için bu, $e = \sum_{k \ge 0} 1/k!$ eşitliğini, yani Bölüm 4'teki seriyi verir. Bölüm 16, bu argümanın kullandığı $\exp$ ile ilgili olguları ispatlar.
:::

Aynı biçimde, $\sin$ ve $\cos$ fonksiyonlarının bütün türevleri 1 ile sınırlıdır, bu yüzden 0'daki kalanları en çok $|x|^{n+1}/(n+1)!$ olur. Böylece @ex:tay-exp-sin içindeki Taylor polinomları, tüm $x$ için $\sin x$ ve $\cos x$'e yakınsar.

::: check chk:tay-remainder
1. $f(x) = 1/(1 - x)$ için $a = 0$ ve $n = 1$ iken @eq:tay-lagrange eşitliğini yazın ve onu @ex:tay-polynomials içindeki tam kalanla karşılaştırın.
2. $\sin$ fonksiyonunun 0'daki $T_3$ polinomunun $[-1, 1]$ üzerindeki hatasını sınırlayın. $T_3 = T_4$ olduğunu kullanın.
3. $n$. dereceden bir $f$ polinomu için @thm:taylor-lagrange ne söyler?
:::

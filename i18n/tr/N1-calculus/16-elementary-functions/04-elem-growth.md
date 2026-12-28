---
title: Büyüme
source: content/N1-calculus/16-elementary-functions/04-elem-growth.md
source_hash: "89db561a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük $x$ için hangisi daha büyüktür, $e^x$ mi yoksa $x^{10}$ mu? $x = 10$ noktasında kuvvet açık farkla öndedir: $e^{10} = 22\,026$, oysa $10^{10}$ on milyardır. $x = 20$ noktasında da kuvvet öndedir, $e^{20}/20^{10} = 4.7 \times 10^{-5}$. Ama sonunda üstel fonksiyon her kuvvete karşı kazanır. Bu kısım bunu ve buna karşılık gelen şu olguyu ispatlar: $\ln x$, $x$'in her pozitif kuvvetine karşı kaybeder.

::: proposition prop:exp-dominates-polynomials (exp her kuvveti geçer)
Her $n \ge 0$ tam sayısı için,
$$ \lim_{x \to \infty} \frac{x^n}{e^x} = 0 . $$
:::

::: proof
$x > 0$ için @eq:elem-exp-series serisinin bütün terimleri pozitiftir, bu yüzden $e^x$ bunlardan herhangi birinden büyüktür. $n + 1$. dereceden terimi alırsak,
$$ 0 < \frac{x^n}{e^x} < \frac{x^n (n + 1)!}{x^{n+1}} = \frac{(n + 1)!}{x} , $$
ve sağ taraf $x \to \infty$ iken 0'a yakınsar.
:::

::: lean prop:exp-dominates-polynomials
:::

İspat kısadır ama sınırı kabadır. $n = 10$ için $x^{10}/e^x < 11!/x = 39\,916\,800/x$ elde edilir ve bu yalnızca $x > 39\,916\,800$ için 1'den küçüktür. Gerçek durum çok daha erken ortaya çıkar. @fig:elem-exp-growth iki fonksiyonu logaritmik ölçekte çizer, burada $e^x$ bir doğrudur. Eğriler $x = 1.1183$ ve $x = 35.7715$ noktalarında kesişir. İkinci kesişimden sonra $e^x$ önde kalır: $e^{35}/35^{10} = 0.575$ ve $e^{40}/40^{10} = 22.4$.

::: figure fig:elem-exp-growth {fig=n1-exp-growth width=0.8}
$0 < x \le 50$ için $e^x$ (renkli) ve $x^{10}$ (kesikli) fonksiyonları. Düşey eksen logaritmik ölçeklidir, bu yüzden $e^x$ bir doğrudur. Kuvvet, $x = 1.12$ ile $x = 35.77$ arasında daha büyüktür. Ondan sonra üstel fonksiyon daha büyüktür ve fark sınırsız artar.
:::

$n$. dereceden bir $p$ polinomu, $1, x, \dots, x^n$ ifadelerinin katlarının toplamıdır. Bu yüzden @prop:exp-dominates-polynomials ve @thm:limit-algebra bize $p(x)/e^x \to 0$ sonucunu da verir. Bölüm 2, aynı olguyu diziler için ispatlamıştı: $b > 1$ için $n^k/b^n \to 0$ (@prop:seq-power-over-exp).

## Logaritma her kuvvete karşı kaybeder

::: proposition prop:elem-log-slow (ln her kuvvete karşı kaybeder)
Her $a > 0$ gerçek sayısı için,
$$ \lim_{x \to \infty} \frac{\ln x}{x^a} = 0 \qquad\text{ve}\qquad \lim_{x \to 0^+} x^a \ln x = 0 . $$
:::

::: proof
$x > 1$ için $t = a \ln x$ alalım. Böylece $t > 0$, $x^a = e^t$ olur ve $x \to \infty$ iken $t \to \infty$ olur. Bu durumda
$$ \frac{\ln x}{x^a} = \frac{t}{a e^t} , $$
ve bu ifade, $n = 1$ için @prop:exp-dominates-polynomials gereğince 0'a yakınsar. İkinci limit için $x = 1/y$ alalım. O zaman $x^a \ln x = -(\ln y)/y^a$ olur ve $x \to 0^+$ iken $y \to \infty$ olur.
:::

::: lean prop:elem-log-slow
:::

Demek ki $\ln x$, $\sqrt x$'ten daha yavaş ve $x^{0.01}$'den de daha yavaş büyür. Burada da limit geç ortaya çıkar. $x = 10^{100}$ için $\ln x = 230.3$ iken $x^{0.01} = 10$'dur. İkisi $x = 1.3 \times 10^{281}$ civarında buluşur ve orada $\ln x = 647.3$ olur. $x \to 0^+$ iken $x \ln x \to 0$ limiti, $x^x = e^{x \ln x}$ ifadesine $0^+$ noktasında bir değer verir: ifade $e^0 = 1$ değerine yakınsar.

## exp için bir limit

Bölüm 3'te $e$ sayısıyla $(1 + 1/n)^n$ ifadesinin limiti olarak karşılaştık. Bu, $\%100$ faizin yılda $n$ kez ödendiği durumda bir birim paranın bir yıl sonraki değeridir. Faiz oranı $x$ olunca hesapta bir yıl sonra $(1 + x/n)^n$ birim bulunur.

::: proposition prop:elem-exp-limit (limit olarak exp)
Her $x$ gerçek sayısı için,
$$ \lim_{n \to \infty} \Bigl( 1 + \frac{x}{n} \Bigr)^n = e^x . $$
:::

::: proof
$x = 0$ için iki taraf da 1'dir. $x \ne 0$ ve $n > |x|$ olsun, böylece $1 + x/n > 0$ olur. O zaman
$$ \Bigl( 1 + \frac{x}{n} \Bigr)^n = \exp\Bigl( n \ln\Bigl(1 + \frac xn\Bigr) \Bigr) , \qquad n \ln\Bigl(1 + \frac xn\Bigr) = x \cdot \frac{\ln(1 + h_n) - \ln 1}{h_n} , $$
ve burada $h_n = x/n \to 0$, $h_n \ne 0$'dır. Sağdaki kesir, @thm:elem-log-derivative gereğince $\ln' 1 = 1$ değerine yakınsar, bu yüzden üs $x$'e yakınsar. $\exp$ sürekli olduğu için @cor:cont-sequential limitin $e^x$ olduğunu verir.
:::

::: lean prop:elem-exp-limit
:::

$x = 1$ için bu, @prop:elem-exp-one önermesinin yeni bir ispatıdır; bunun için $\ln$ fonksiyonunun türevlenebilir olduğunu bilmemiz yeter. $x = -1$ için $(1 - 1/n)^n \to 1/e = 0.367879$ olduğunu söyler. Yakınsama yavaştır: $n = 100$ için değer $0.366032$'dir.

::: check chk:elem-growth
1. $\lim_{x \to \infty} x^3 e^{-x/2}$ limitini bulun. $x = 2t$ alın.
2. $\lim_{x \to \infty} (\ln x)^2/\sqrt x$ limitini bulun.
3. $\lim_{n \to \infty} (1 + 2/n)^{3n}$ limitini bulun.
:::

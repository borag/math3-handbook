---
title: Momentler ve türevler
source: content/P3-probability-theory/06-characteristic-functions/04-chf-moments.md
source_hash: "4cae775e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$, ortalaması $1$ olan üstel dağılımlı olsun. O hâlde $\varphi(t) = 1/(1 - it)$ olur. Gerçek bir kesirde olduğu gibi türev alın: $\varphi'(t) = i/(1 - it)^2$ ve $\varphi''(t) = 2i^2/(1 - it)^3$. $t = 0$ için bunlar $\varphi'(0) = i$ ve $\varphi''(0) = -2$ olur. Bunları $\mathbb{E} X = 1$ ve $\mathbb{E} X^2 = 2$ momentleriyle karşılaştırın: $\varphi'(0) = i \, \mathbb{E} X$ ve $\varphi''(0) = i^2 \, \mathbb{E} X^2$ buluruz. Biçimsel olarak, $\mathbb{E}[e^{itX}]$ ifadesinin türevini beklenen değerin içinde alın: her türev bir $iX$ çarpanı getirir. Bu kısım kuralı kesin hâle getirir. Bunun için $e^{ix}$ fonksiyonunun Taylor polinomlarına keskin bir sınır gerekir.

## Üstel fonksiyon için iki sınır

Gerçek $x$ ve $n \ge 0$ için $R_n(x)$ şöyle olsun:
$$ R_n(x) = e^{ix} - \sum_{k=0}^{n} \frac{(ix)^k}{k!} . $$
Go programı $n = 1$ ve $2$ için $\lvert R_n(x) \rvert$ değerini hesaplar ve $\lvert x \rvert^{n+1} / (n + 1)!$ ile $2 \lvert x \rvert^n / n!$ değerlerinden küçük olanıyla karşılaştırır:

| $x$ | $0.1$ | $0.5$ | $1$ | $2$ | $4$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\lvert R_1(x) \rvert$ | $0.00500$ | $0.12413$ | $0.48626$ | $1.78749$ | $5.03604$ | $7.10361$ |
| $n = 1$ için sınır | $0.00500$ | $0.125$ | $0.5$ | $2$ | $8$ | $16$ |
| $\lvert R_2(x) \rvert$ | $0.00017$ | $0.02074$ | $0.16357$ | $1.23714$ | $7.93117$ | $31.64094$ |
| $n = 2$ için sınır | $0.00017$ | $0.02083$ | $0.16667$ | $1.33333$ | $10.66667$ | $64$ |

$0$ yakınında birinci sınır hataya neredeyse eşittir. Büyük $x$ için ikinci sınır daha küçüktür: $x^{n+1}$ gibi değil $x^n$ gibi büyür, çünkü $e^{ix}$ birim çember üzerinde kalırken polinom büyür. @fig:chf-taylor hatayı ve iki sınırı çizer.

::: figure fig:chf-taylor {fig=p3-chf-taylor width=1.0 panels=2}
$e^{ix}$ için Taylor polinomunun $\lvert R_n(x) \rvert$ hatası (düz çizgi): (a) $n = 1$ ve (b) $n = 2$ için, $x^{n+1}/(n + 1)!$ (kesikli) ve $2x^n/n!$ (noktalı) sınırlarıyla birlikte. Hata, iki sınırdan küçük olanın altında kalır.
:::

::: proposition prop:chf-taylor-bound ($e^{ix}$ için Taylor sınırı)
Gerçek $x$ ve $n \ge 0$ için
$$ \lvert R_n(x) \rvert \le \min\Big( \frac{\lvert x \rvert^{n+1}}{(n + 1)!} , \frac{2 \lvert x \rvert^n}{n!} \Big) . $$
:::

::: proof
Önce $n$ üzerinden tümevarımla şu eşitliği gösterelim:
$$ R_n(x) = \frac{i^{n+1}}{n!} \int_0^x (x - s)^n e^{is} \, ds . $$ {#eq:chf-taylor-remainder}
Karmaşık fonksiyonların integralleri gerçek ve sanal kısımlar için alınır ve $x < 0$ iken $\int_0^x$ ifadesi $-\int_x^0$ anlamına gelir. $n = 0$ için sağ taraf $i \int_0^x e^{is} \, ds = e^{ix} - 1 = R_0(x)$ olur, çünkü $e^{is}$ fonksiyonunun türevi $i e^{is}$ ifadesidir (@lem:chf-complex-exp). @eq:chf-taylor-remainder eşitliğinin $n$ için geçerli olduğunu varsayalım. Kısmi integral alınınca şu bulunur:
$$ \int_0^x (x - s)^n e^{is} \, ds = \frac{x^{n+1}}{n + 1} + \frac{i}{n + 1} \int_0^x (x - s)^{n+1} e^{is} \, ds . $$
$i^{n+1}/n!$ ile çarpın. İlk terim $(ix)^{n+1}/(n + 1)!$ olur. Böylece şu elde edilir:
$$ R_{n+1}(x) = R_n(x) - \frac{(ix)^{n+1}}{(n + 1)!} = \frac{i^{n+2}}{(n + 1)!} \int_0^x (x - s)^{n+1} e^{is} \, ds . $$
$\lvert e^{is} \rvert = 1$ olduğundan @eq:chf-taylor-remainder eşitliğinden $\lvert R_n(x) \rvert \le \frac{1}{n!} \big\lvert \int_0^x \lvert x - s \rvert^n \, ds \big\rvert = \frac{\lvert x \rvert^{n+1}}{(n + 1)!}$ çıkar.

İkinci sınır için $n \ge 1$ olsun. $\frac{i^n}{(n - 1)!} \int_0^x (x - s)^{n-1} \, ds = \frac{(ix)^n}{n!}$ olduğundan, @eq:chf-taylor-remainder eşitliğinin $n - 1$ için hâli şunu verir:
$$ R_n(x) = R_{n-1}(x) - \frac{(ix)^n}{n!} = \frac{i^n}{(n - 1)!} \int_0^x (x - s)^{n-1} (e^{is} - 1) \, ds . $$
$\lvert e^{is} - 1 \rvert \le 2$ ile bu ifade en çok $\frac{2}{(n - 1)!} \cdot \frac{\lvert x \rvert^n}{n} = \frac{2 \lvert x \rvert^n}{n!}$ olur. $n = 0$ için $\lvert R_0(x) \rvert = \lvert e^{ix} - 1 \rvert \le 2$ olur.
:::

## Momentler türevleri verir

::: theorem thm:chf-moments (Momentler ve karakteristik fonksiyonun türevleri)
$n \ge 1$ ve $\mathbb{E} \lvert X \rvert^n < \infty$ olsun. O zaman:

1. $\varphi$ fonksiyonunun $n$ tane sürekli türevi vardır ve $k \le n$ için $\varphi^{(k)}(t) = \mathbb{E}\big[(iX)^k e^{itX}\big]$ olur; dolayısıyla $\varphi^{(k)}(0) = i^k \, \mathbb{E} X^k$ olur;
2. $t \to 0$ iken
$$ \varphi(t) = \sum_{k=0}^{n} \frac{(it)^k}{k!} \mathbb{E} X^k + o(\lvert t \rvert^n) ; $$
3. daha kesin olarak, her gerçek $t$ için
$$ \Big\lvert \varphi(t) - \sum_{k=0}^{n} \frac{(it)^k}{k!} \mathbb{E} X^k \Big\rvert \le \lvert t \rvert^n \, \mathbb{E}\Big[ \min\Big( \frac{\lvert t \rvert \lvert X \rvert^{n+1}}{(n + 1)!} , \frac{2 \lvert X \rvert^n}{n!} \Big) \Big] . $$
:::

::: proof
$k \le n$ için $\lvert x \rvert^k \le 1 + \lvert x \rvert^n$ olduğundan, $k \le n$ olan bütün $\mathbb{E} \lvert X \rvert^k$ momentleri sonludur.

Madde 1. $k$ üzerinden tümevarım kullanın. $k < n$ için $\varphi^{(k)}(t) = \mathbb{E}[(iX)^k e^{itX}]$ olduğunu varsayalım. $(ix)^k e^{itx}$ ifadesinin $t$'ye göre türevi $(ix)^{k+1} e^{itx}$ olur ve modülü en çok $\lvert x \rvert^{k+1}$ değerindedir. Bu zarf $t$'ye bağlı değildir ve $\mathbb{E} \lvert X \rvert^{k+1} < \infty$ olur. Dolayısıyla gerçek ve sanal kısımlara uygulanan @thm:mct-parameter-derivative, $\varphi^{(k+1)}(t) = \mathbb{E}[(iX)^{k+1} e^{itX}]$ verir. Aynı zarf ve @thm:mct-parameter-continuity, her $\varphi^{(k)}$ fonksiyonunun sürekli olduğunu gösterir.

Madde 3. @prop:chf-taylor-bound içinde $x = tX$ koyun ve beklenen değeri alın. @lem:chf-modulus gereğince sol taraf en çok $\mathbb{E} \lvert R_n(tX) \rvert$ olur ve @prop:chf-taylor-bound sınırı sağ tarafı verir.

Madde 2. $M_t = \min\big( \lvert t \rvert \lvert X \rvert^{n+1}/(n + 1)! , 2 \lvert X \rvert^n / n! \big)$ olsun. O zaman $M_t \le 2 \lvert X \rvert^n / n!$ olur ve bu integrallenebilirdir; ayrıca $t \to 0$ iken $M_t \to 0$ her noktada geçerlidir. Baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince $\mathbb{E} M_t \to 0$ olur. Dolayısıyla 3. maddedeki sınır $o(\lvert t \rvert^n)$ olur.
:::

3\. maddedeki iki sınırın amaçları farklıdır. Birincisi $\mathbb{E} \lvert X \rvert^{n+1} < \infty$ koşulunu ister ve $\lvert t \rvert^{n+1}$ mertebesinde bir hata verir. İkincisi yalnızca $n$'inci momenti ister ve bir sonraki bölümde Lindeberg teoreminin ispatında bu ikisinin minimumu kullanılır.

::: corollary cor:chf-second-order (İkinci mertebeden açılım)
$\mathbb{E} X = 0$ ve $\mathbb{E} X^2 = \sigma^2 < \infty$ ise şu açılım geçerlidir:
$$ \varphi(t) = 1 - \frac{\sigma^2 t^2}{2} + o(t^2) \qquad (t \to 0) , $$
ayrıca her $t$ için $\big\lvert \varphi(t) - 1 + \frac{\sigma^2 t^2}{2} \big\rvert \le t^2 \, \mathbb{E}\big[ \min\big( \lvert t \rvert \lvert X \rvert^3 / 6 , X^2 \big) \big]$ geçerlidir.
:::

::: proof
Bu, @thm:chf-moments teoreminin $n = 2$ için hâlidir.
:::

Ortalaması $0$ ve varyansı $1$ olan $[-\sqrt{3}, \sqrt{3}]$ üzerindeki düzgün dağılım için karakteristik fonksiyon $\sin(\sqrt{3} t) / (\sqrt{3} t)$ ifadesidir. $t = 0.1$ için değeri $0.995007$ olur ve $1 - t^2/2 = 0.995$ bulunur.

## Karşıt yön tek mertebeli momentlerde geçerli değildir

Standart Cauchy dağılımında $\mathbb{E} \lvert X \rvert = \infty$ olur ve $e^{-\lvert t \rvert}$ fonksiyonunun $0$'da türevi yoktur: sağdan türev $-1$, soldan türev $1$ olur. Yani birinci momentin yokluğu $\varphi$ üzerinde görülür. Öbür yönde @exr:chf-second-derivative, $\varphi''(0)$ varsa $\mathbb{E} X^2 < \infty$ olduğunu gösterir. Aynısı her çift mertebe için geçerlidir. Tek mertebelerde geçerli değildir: $\mathbb{E} \lvert X \rvert = \infty$ olduğu hâlde karakteristik fonksiyonu $0$'da türevlenebilir olan dağılımlar vardır [@durrett2019].

::: check chk:chf-moments
1. Ortalaması $\lambda$ olan Poisson dağılımlı $X$ için $\mathbb{E} X$ ve $\mathbb{E} X^2$ değerlerini bulmak üzere @thm:chf-moments kullanın.
2. @prop:chf-taylor-bound içindeki sınırlardan hangisi $x = 0.1$ ve $n = 1$ için, hangisi $x = 8$ için daha küçüktür?
3. $1 - t^4$, $t = 0$ yakınında varyansı sonlu bir dağılımın karakteristik fonksiyonu olabilir mi?
:::

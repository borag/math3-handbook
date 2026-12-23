---
title: "Birçok biçimde tek bir teorem"
source: content/T3-analytic-number-theory/03-prime-number-theorem/02-anpt-equivalents.md
source_hash: "5220aaf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi(x)$ fonksiyonu her asalı 1 ağırlığıyla sayar. $\psi(x) = \sum_{n \le x} \Lambda(n)$ fonksiyonu $p$'nin kuvvetlerini $\log p$ ağırlığıyla sayar. Ana terimi $x$, Dirichlet serisi de $-\frac{\zeta'(s)}{\zeta(s)}$'dir. Bu yüzden teoremi $\psi$ için ispatlar ve $\pi$'ye aktarırız.

## Dört ifade

$x = 10^6$'da $\psi(x) = 999\,586.60$ ve $\theta(x) = 998\,484.18$'dir. Fark yaklaşık $1102$'dir ve $\sqrt x = 1000$'den uzak değildir. Genel olarak, bir $p \le x$ asalının $x$'e kadar $\big\lfloor \frac{\log x}{\log p} \big\rfloor$ kuvveti vardır, dolayısıyla $\psi(x)$ içindeki toplam ağırlığı en çok $\log x$'tir. $x \ge 2$ için $\pi(x) \le \frac{4x}{\log x}$ ile (@thm:cheb-bounds, gerçek $x$ için @ex:ands-theta-pi) şunu elde ederiz:
$$ 0 \le \psi(x) \le \pi(x) \log x \le 4x . $$ {#eq:anpt-psi-bound}
Yalnızca $p \le \sqrt x$ asallarının $x$'e kadar bir ikinci kuvveti vardır. Demek ki $x \ge 4$ için
$$ 0 \le \psi(x) - \theta(x) \le \pi(\sqrt x) \log x \le \frac{4 \sqrt x}{\log \sqrt x} \log x = 8 \sqrt x , $$ {#eq:anpt-psi-theta}
ve $x < 4$ için fark 0'dır.

::: proposition prop:anpt-equivalents (Asal sayı teoreminin biçimleri)
$p_n$, $n$. asal olsun. $x \to \infty$ ve $n \to \infty$ iken aşağıdaki ifadeler birbirine denktir.

(a) $\pi(x) \sim \frac{x}{\log x}$.

(b) $\theta(x) \sim x$.

(c) $\psi(x) \sim x$.

(d) $p_n \sim n \log n$.
:::

::: proof
@ex:ands-theta-pi gereğince $\frac{\theta(x)}{x} = \frac{\pi(x) \log x}{x} + O\big( \frac{1}{\log x} \big)$ olur. Demek ki (a) ile (b) denktir. @eq:anpt-psi-theta gereğince $\frac{\psi(x)}{x} = \frac{\theta(x)}{x} + O\big( \frac{1}{\sqrt x} \big)$ olur. Demek ki (b) ile (c) denktir.

(a)'yı varsayın ve $x = p_n$ alın. O zaman $\pi(p_n) = n$ ve dolayısıyla $n = \frac{p_n}{\log p_n} (1 + o(1))$ olur. Bu eşitliğin logaritması $\log n = \log p_n - \log \log p_n + o(1)$'dir. Demek ki $\log n \sim \log p_n$ olur. İki bağıntının çarpımı $n \log n \sim p_n$'dir.

(d)'yi varsayın. $x \ge 2$ için $n = \pi(x)$ olsun; o zaman $p_n \le x < p_{n + 1}$ olur. $(n + 1) \log(n + 1) \sim n \log n$ olduğundan iki uç da $\sim n \log n$'dir. Demek ki $x \sim n \log n$ olur. Önceki gibi bu, $\log x \sim \log n$ ve $n \sim \frac{x}{\log n} \sim \frac{x}{\log x}$ verir.
:::

::: example ex:anpt-nth-prime (10 000. asal)
$n = 10^4$ için ana terim $10^4 \log 10^4 = 92\,103$'tür. $10\,000$. asal $104\,729$'dur ve bunun $1.1371$ katıdır. $n = 10, 100, 1000$ için oranlar $1.2595$, $1.1748$ ve $1.1464$'tür. Yavaş inerler, çünkü ispat $\log p_n$'nin yerine $\log n$ koydu ve aradaki fark yaklaşık $\log \log n$'dir.
:::

## Bir hata terimi de taşınır

$\psi(x) - x$'in ne kadar küçük olduğunu bildiğinizi varsayın. $\pi(x)$ hakkında ne bilirsiniz? O zaman $\pi(x)$'in doğru eşi $\frac{x}{\log x}$ değil, $\operatorname{li}(x)$'tir.

::: proposition prop:anpt-transfer (Bir hatayla ψ'den π'ye)
$E \colon [2, \infty) \to [0, \infty)$ sınırlı her aralıkta Riemann integrallenebilir olsun ve $x \ge 2$ için $\psi(x) = x + O(E(x))$ olduğunu varsayın. O zaman $x \ge 2$ için
$$ \pi(x) = \operatorname{li}(x) + O\Big( \frac{E(x) + \sqrt x}{\log x} + \int_2^x \frac{E(t)}{t \log^2 t}\, dt \Big) . $$ {#eq:anpt-transfer}
Sabit yalnızca varsayımdaki sabite bağlıdır.
:::

::: proof
$R(x) = \theta(x) - x$ olsun. $\log p$ terimleri ve $\frac{1}{\log t}$ fonksiyonu ile kısmi toplama, $\pi(x) = \frac{\theta(x)}{\log x} + \int_2^x \frac{\theta(t)}{t \log^2 t}\, dt$ verir. Kısmi integrasyon $\operatorname{li}(x) = \frac{x}{\log x} - \frac{2}{\log 2} + \int_2^x \frac{t}{t \log^2 t}\, dt$ verir. Fark kesindir:
$$ \pi(x) - \operatorname{li}(x) = \frac{R(x)}{\log x} + \frac{2}{\log 2} + \int_2^x \frac{R(t)}{t \log^2 t}\, dt . $$ {#eq:anpt-transfer-exact}
@eq:anpt-psi-theta gereğince $R(t) = O(E(t) + \sqrt t)$ olur. $\sqrt t$ parçası $\int_2^x \frac{dt}{\sqrt t \log^2 t}$ integralini verir. Bunu $\sqrt x$'te keseriz. Birinci parça en çok $\frac{2 x^{1/4}}{\log^2 2}$, ikincisi en çok $\frac{2 \sqrt x}{\log^2 \sqrt x} = \frac{8 \sqrt x}{\log^2 x}$'tir. İkisi de $O\big( \frac{\sqrt x}{\log x} \big)$'tir ve $\frac{2}{\log 2}$ sabiti de öyledir.
:::

$x = 10^6$'da @eq:anpt-transfer-exact eşitliğinin sağındaki üç terim $-109.7$, $2.9$ ve $-21.7$, toplamları da $-128.5$'tir. Burada $R(x) = -1515.8$'dir ve bunun çoğu $\theta(x) - \psi(x)$'tir. Demek ki tabloda $\operatorname{li}(x)$'in $\pi(x)$'ten büyük olmasının asıl nedeni asalların kareleridir.

$E(x) = \sqrt x \log^2 x$ ise integral en çok $2 \sqrt x$'tir ve $\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$ olur. Bölüm 7, Riemann hipotezinin bunu verdiğini gösterir. $E(x) = \frac{x}{\log^2 x}$ için @exr:anpt-transfer-log alıştırmasına bakın.

## li'nin açılımı

$\operatorname{li}(x)$, $\frac{x}{\log x}$'ten ne kadar uzaktır? Kısmi integrasyon bir sonraki terimi verdi ve onu yineleyebiliriz.

::: proposition prop:anpt-li-expansion (Logaritmik integralin açılımı)
$K \ge 1$ bir tam sayı olsun. $x \ge 2$ için
$$ \operatorname{li}(x) = \sum_{k = 1}^K \frac{(k - 1)!\, x}{\log^k x} + O_K\Big( \frac{x}{\log^{K + 1} x} \Big) . $$ {#eq:anpt-li-expansion}
Özel olarak $\operatorname{li}(x) \sim \frac{x}{\log x}$'tir ve asal sayı teoremi $\pi(x) \sim \operatorname{li}(x)$ ifadesine de denktir.
:::

::: proof
$k \ge 1$ için kısmi integrasyon şunu verir:
$$ \int_2^x \frac{dt}{\log^k t} = \frac{x}{\log^k x} - \frac{2}{\log^k 2} + k \int_2^x \frac{dt}{\log^{k + 1} t} . $$
$k = 1$ ile başlar ve formülü $K$ kez kullanırız. Sonuç, önermedeki toplamdan, $K$'ye bağlı bir sabitten ve $K! \int_2^x \frac{dt}{\log^{K + 1} t}$ integralinden oluşur. Bu integrali $\sqrt x$'te keseriz. $\sqrt x$'e kadar olan parça en çok $\frac{\sqrt x}{\log^{K + 1} 2}$, oradan sonraki parça en çok $\frac{x}{\log^{K + 1} \sqrt x} = \frac{2^{K + 1} x}{\log^{K + 1} x}$'tir. Bunların hepsi $O_K\big( \frac{x}{\log^{K + 1} x} \big)$'tir.
:::

@fig:anpt-li, üç terimin bir terimden çok daha iyi olduğunu gösteriyor. 25 terim 12 terimden daha mı iyidir? $x = 10^6$ için kısmi toplamlar şöyledir.

| $K$ | 1 | 2 | 3 | 6 | 12 | 25 |
| --- | --- | --- | --- | --- | --- | --- |
| toplam | 72 382.4 | 77 621.6 | 78 380.1 | 78 609.7 | 78 626.5 | 78 678.3 |

Gerçek değer $78\,626.5$'tir. $k + 1$ indisli terimin $k$ indisli terime oranı $\frac{k}{\log x}$'tir. Demek ki terimler $k < \log x = 13.8$ olduğu sürece küçülür, sonra sınırsız büyür. Sabit tutulan her $x$ için sonsuz seri ıraksar. Önerme, sabit tutulan bir $K$ ve $x \to \infty$ üzerinedir ve bunun için yeterlidir.

::: figure fig:anpt-li {fig=t3-anpt-li width=0.9}
Açılımın ilk $K$ teriminin toplamının $\operatorname{li}(x)$'e oranı; $K = 1$ (düz çizgi), $K = 2$ (kesikli) ve $K = 3$ (noktalı) için. Yatay eksen logaritmiktir.
:::

::: check chk:anpt-equivalents
1. $\psi(100)$, $\theta(100)$'ün saymadığı hangi asal kuvvetlerini sayar? Bunlar kaç tanedir?
2. Bir $c > 0$ sabiti için $\pi(x) \ge \frac{cx}{\log x}$ olmasından yararlanarak ve asal sayı teoremi olmadan $\log p_n \sim \log n$ olduğunu gösterin.
3. Yeterince büyük $x$ için $\frac{x}{\log x - a} = \frac{x}{\log x} + \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$ olacak biçimde bir $a$ sabiti bulun.
:::

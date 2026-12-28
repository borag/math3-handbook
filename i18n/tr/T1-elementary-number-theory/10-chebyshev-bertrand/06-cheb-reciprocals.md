---
title: Asalların çarpmaya göre terslerinin toplamı
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/06-cheb-reciprocals.md
source_hash: "d01b27a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareler tam sayılar arasında seyrektir ve $\sum 1/n^2$ yakınsar. Asallar ise çok daha sık bulunur. 1737'de Euler, asallar üzerinden alınan $1/p$ toplamının sonsuz olduğunu gösterdi ve bu toplamın $\sum 1/n$ toplamının logaritması gibi davrandığını yazdı [@euler1737]. Aşağıdaki ispat, onun fikrini açık bir sınırla izler.

::: proposition prop:cheb-reciprocals (Euler'in ıraksaklığı)
Her $x \geq 2$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$
\sum_{p \leq x} \frac{1}{p} > \log \log x - 1 .
$$
Yani bütün asallar üzerinden alınan $1/p$ toplamı ıraksar.
:::

::: proof
$P(x) = \prod_{p \leq x} (1 - 1/p)^{-1}$ olsun. Her çarpan bir geometrik seridir: $(1 - 1/p)^{-1} = \sum_{k \geq 0} p^{-k}$. Sonlu sayıdaki bu serileri çarpın. Çarpımın her terimi, bütün asal çarpanları en çok $x$ olan bir $m$ sayısı için $1/m$ biçimindedir. Asal çarpanlara ayırmanın tekliği (@thm:fundamental-theorem-arithmetic) gereğince, böyle her $m$ bir kez görünür. $m \leq x$ olan her sayı böyle bir sayıdır, bu yüzden @lem:arf-harmonic gereğince şunu elde ederiz:
$$
P(x) \geq \sum_{m \leq x} \frac{1}{m} > \log x .
$$
$0 \leq t \leq 1/2$ için şu eşitsizlik geçerlidir:
$$
-\log(1 - t) = t + \frac{t^2}{2} + \frac{t^3}{3} + \cdots \leq t + \frac{t^2}{2}(1 + t + t^2 + \cdots) = t + \frac{t^2}{2(1 - t)} \leq t + t^2 .
$$
$P(x)$'in logaritmasını alın ve bunu $t = 1/p$ ile uygulayın:
$$
\log \log x < \log P(x) = \sum_{p \leq x} -\log\Big(1 - \frac1p\Big) \leq \sum_{p \leq x} \frac1p + \sum_{p \leq x} \frac{1}{p^2} .
$$
Son toplam $\sum_{n \geq 2} \frac{1}{n(n - 1)} = 1$ değerinden küçüktür. Bu da sınırı ispatlar.
:::

::: lean prop:cheb-reciprocals
:::

@fig:cheb-reciprocals içindeki resim toplamı $\log \log x$ ile karşılaştırıyor. Fark çabucak bir değere yerleşir. $x = 10$ için $0.342$, $x = 100$ için $0.276$ ve $x = 10^6$ için $0.2615$'tir.

::: figure fig:cheb-reciprocals {fig=t1-cheb-reciprocals width=0.85}
$x \leq 10^6$ için $\sum_{p \leq x} 1/p$ toplamı ($x$ ekseni logaritmik ölçekte), $\log \log x + 0.2615$ eğrisi (düz çizgi) ve @prop:cheb-reciprocals içindeki $\log \log x - 1$ alt sınırı (kesik çizgi) ile birlikte.
:::

1874'te Mertens, farkın bir limiti olduğunu ispatladı [@mertens1874]:
$$
\sum_{p \leq x} \frac{1}{p} = \log \log x + M + E(x), \qquad |E(x)| \leq \frac{c}{\log x} ,
$$
burada $c$ bir sabittir ve $M = 0.2614972\ldots$ Meissel-Mertens sabitidir. Toplam o kadar yavaş büyür ki 3'ü ilk kez $5\,195\,977$ asalında aşar ve 4'ü ancak $x = 2 \cdot 10^{18}$ civarında geçer.

Önerme, sonsuz sayıda asal olduğunun ikinci bir ispatını verir. Daha fazlasını söyler: asallar, kareler kadar da, 2'nin kuvvetleri kadar da seyrek değildir. Erdős 1938'de ıraksaklığın yalnızca tam sayıları sayan bir ispatını buldu [@erdos1938]. @exr:cheb-erdos-reciprocals alıştırması bu ispatı izler.

::: check chk:cheb-reciprocals
1. $\sum_{p \leq 30} 1/p$ toplamını hesaplayın ve onu $\log \log 30 - 1$ ve $\log \log 30 + M$ ile karşılaştırın.
2. $x \geq 2$ için $\prod_{p \leq x}(1 - 1/p) < 1/\log x$ olduğunu gösterin.
3. $\sum_{p} 1/p^2$ toplamı neden yakınsar?
:::

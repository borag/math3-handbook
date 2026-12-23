---
title: "Gauss'un yaptığı tablo"
source: content/T3-analytic-number-theory/03-prime-number-theorem/01-anpt-opening.md
source_hash: "f2d205cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asallar $10^5$ yakınında ne kadar yoğundur? Onları $(100\,000, 110\,000]$ aralığında sayın: 861 tanedir. Demek ki orada yaklaşık her $11.6$ sayıdan biri asaldır ve $\log 10^5 = 11.51$'dir. Gauss asal tablolarından böyle sayımlar yaptı. $\frac{1}{\log t}$'yi asalların $t$'deki yoğunluğu olarak aldı ve yoğunluğu topladı.

::: definition def:anpt-li (Logaritmik integral)
$x \ge 2$ için **logaritmik integral** (logarithmic integral) şudur:
$$ \operatorname{li}(x) = \int_2^x \frac{dt}{\log t} . $$ {#eq:anpt-li}
:::

::: pitfall pit:anpt-two-li
Bazı kitaplar ve birçok program integrali 0'dan başlatır. İntegrali alınan fonksiyon $t = 1$'de sınırlı değildir; onlar bir $(1 - \varepsilon, 1 + \varepsilon)$ aralığını dışarıda bırakır ve $\varepsilon \to 0$ yaparlar. Onların değeri her $x \ge 2$ için bizimkinden $1.0452$ sabiti kadar büyüktür. Bu hiçbir limiti değiştirmez, ama bir tabloyu değiştirir.
:::

## Tablo

| $x$ | $\pi(x)$ | $\frac{x}{\log x}$ | $\operatorname{li}(x)$ | $\pi(x) - \frac{x}{\log x}$ | $\pi(x) - \operatorname{li}(x)$ |
| --- | --- | --- | --- | --- | --- |
| $10$ | 4 | 4.3 | 5.1 | $-0.3$ | $-1.1$ |
| $10^2$ | 25 | 21.7 | 29.1 | 3.3 | $-4.1$ |
| $10^3$ | 168 | 144.8 | 176.6 | 23.2 | $-8.6$ |
| $10^4$ | 1 229 | 1 085.7 | 1 245.1 | 143.3 | $-16.1$ |
| $10^5$ | 9 592 | 8 685.9 | 9 628.8 | 906.1 | $-36.8$ |
| $10^6$ | 78 498 | 72 382.4 | 78 626.5 | 6 115.6 | $-128.5$ |

$10^6$'da $\frac{x}{\log x}$ değerinin yanlışı 6116, integralinki 129'dur. Nedeni şudur: $\frac{x}{\log x}$'te her $t \le x$, sağ uçtaki $\frac{1}{\log x}$ yoğunluğunu alır, oysa daha küçük $t$'lerin yoğunluğu daha büyüktür.

Birinci hata satırdan satıra büyür ve $10^6$'da $\pi(x)$'in yaklaşık $\%8$'idir. $\pi(x) \sim \frac{x}{\log x}$ yine de doğru mudur? @fig:anpt-ratio içindeki oranlara bakın.

::: figure fig:anpt-ratio {fig=t3-anpt-ratio width=0.95}
$10 \le x \le 10^6$ için $\frac{\pi(x) \log x}{x}$ (düz çizgi) ve $\frac{\pi(x)}{\operatorname{li}(x)}$ (kesikli) oranları. Yatay eksen logaritmiktir.
:::

Birinci oran en büyük değeri olan $1.2551$'i $x = 113$'te alır ve $10^6$'da hâlâ $1.0845$'tir. İkincisi orada $0.9984$'tür. İkisi de 1'e yakınsıyor olabilir, birincisi yavaş. Bir tablo bir limiti ispatlamaz.

## Neyin ispatlanması gerekiyor

Chebyshev'in sınırları büyüklük mertebesini verir. @thm:cheb-bounds gereğince, $x \ge 2$ için $c \le \frac{\pi(x) \log x}{x} \le C$ olacak biçimde $0 < c < C$ sabitleri vardır. Chebyshev'in sabitleri 1'e yakındı: yeterince büyük $x$ için $0.92129 < \frac{\psi(x)}{x} < 1.10555$'tir (@rem:cheb-chebyshev-constants). Ama bu türden sınırlar, ne kadar iyi olurlarsa olsunlar, bir limitin var olduğunu söylemez. $A(x) = x + \frac{x}{10} \sin(\log x)$ fonksiyonu artandır ve $\frac{A(x)}{x}$, $0.9$ ile $1.1$ arasındadır. Ama oran sonsuza dek salınır.

Demek ki $\frac{\psi(x)}{x}$'in salınmadığını göstermeliyiz. $\frac{x}{10} \sin(\log x)$ biçimindeki bir salınım, bir $x^{1 + i}$ teriminden gelirdi. @sec:anpt-line kısmında, böyle bir terimin $\zeta(s)$'nin $\sigma = 1$ doğrusu üzerindeki bir sıfırına ait olduğunu göreceğiz; böyle bir sıfır da yoktur.

::: check chk:anpt-opening
1. $10^8$ ile $10^8 + 1000$ arasındaki asalların sayısını $\frac{1}{\log t}$ yoğunluğuyla tahmin edin.
2. $\pi(x)$'in iki yaklaşımından hangisi $x = 10$'da daha iyidir? Sıralama tablonun hangi satırında değişir?
3. Bir arkadaşınız, $\pi(x) \log x / x$'in 100'den $10^6$'ya kadar $10$'un her kuvvetinde 1'in üzerinde olduğunu, dolayısıyla limitinin 1'in üzerinde olduğunu söylüyor. Bunda yanlış olan nedir?
:::

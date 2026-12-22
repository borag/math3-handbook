---
title: "İkinci momentin başarısız olduğu durum"
source: content/D4-probabilistic-method/03-second-moment/07-smm-limits.md
source_hash: "0f6440c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beklenen değerin çoğunu birkaç seyrek sonuç taşıdığında varyans büyüktür ve yöntem başarısız olur. @sec:fmm-limits kısmındaki çizge için bunun gerçekleştiği bütün $p$ aralığını buluruz.

## Yoğun bir parçası olan bir çizge

$H$, 1, 2, 3, 4 köşeleri üzerindeki $K_4$'e, 1 köşesine bağlı bir 5 köşesi daha eklenerek elde edilen çizge olsun. $v = 5$ köşesi ve $e = 7$ ayrıtı vardır, dolayısıyla $e/v = 7/5$'tir. $K_4$ parçasında köşe başına $6/4 = 3/2$ ayrıt vardır; bu, $H$'nin kendisindekinden çoktur. @fig:smm-unbalanced, $H$'yi ve iki sayımın beklenen değerlerindeki $n$'nin üslerini çiziyor.

::: figure fig:smm-unbalanced {fig=d4-smm-unbalanced width=1}
(a) $H$ çizgesi: 1'den 4'e kadar olan köşeler üzerinde kalın çizilmiş bir $K_4$ ve 5 köşesine giden sarkan bir ayrıt. Köşe başına $7/5$ ayrıtı, $K_4$'ünün ise $3/2$ ayrıtı vardır. (b) $p = n^{-a}$ için, $0.6 \le a \le 0.8$ aralığında, $\mathbb{E} X_H$'deki $n$'nin üssü $5 - 7a$ ve $\mathbb{E} X_{K_4}$'teki üs $4 - 6a$. $2/3 < a < 5/7$ şeridinde birincisi pozitif, ikincisi negatiftir.
:::

::: proposition prop:smm-unbalanced (Büyük bir beklenen değer ve hiç kopya olmaması) {lean="none: copies of a fixed graph in `G(n, p)` and asymptotics; the proof is long"}
$H$ yukarıdaki çizge ve $2/3 < a < 5/7$ olmak üzere $p = n^{-a}$ olsun. $X_H$, $H$'nin $G(n, p)$ içindeki kopyalarının sayısı olsun. O zaman
$$ \mathbb{E} X_H \to \infty , \qquad \mathbb{P}(X_H > 0) \to 0 , \qquad \frac{\operatorname{Var} X_H}{(\mathbb{E} X_H)^2} \to \infty . $$
:::

::: proof
$H$'nin otomorfizmaları 1 ve 5 köşelerini sabit bırakır ve 2, 3 ve 4'ü permüte eder, dolayısıyla $a_H = 6$'dır. @eq:smm-xh-mean gereğince, $n \ge 8$ için
$$ \mathbb{E} X_H = \frac{n (n - 1)(n - 2)(n - 3)(n - 4)}{6} \, p^7 \ge \frac{n^5 p^7}{6 \cdot 2^5} = \frac{n^{5 - 7a}}{192} $$
olur. $a < 5/7$ olduğundan bu sonsuza ıraksar. $H$'nin her kopyası bir $K_4$ kopyası içerir. Dolayısıyla, birinci moment ve @eq:smm-k4-mean gereğince
$$ \mathbb{P}(X_H > 0) \le \mathbb{P}(X_{K_4} > 0) \le \mathbb{E} X_{K_4} \le \frac{n^{4 - 6a}}{24} \to 0 , $$
çünkü $a > 2/3$'tür. Son iddia için, @thm:smm-paley-zygmund teoreminin $\theta = 0$ durumu $\mathbb{E}[X_H^2] / (\mathbb{E} X_H)^2 \ge 1 / \mathbb{P}(X_H > 0) \to \infty$ verir. $\operatorname{Var} X_H / (\mathbb{E} X_H)^2$ oranı bu niceliğin 1 eksiğidir.
:::

Bir sayım yüksek olasılıkla 0 ise ikinci momenti, beklenen değerinin karesinden çok daha büyüktür. Varyans, $G$'nin bir $K_4$ içerdiği seyrek olaydan gelir. O zaman $X_H$ yaklaşık $4np \to \infty$ olur, çünkü $K_4$'ün her köşesinin onun dışında yaklaşık $np$ komşusu vardır. Aynı $K_4$'e ve aynı köşede sarkan ayrıtlara sahip iki $H$ kopyasının 7'şer ayrıtından 6'sı ortaktır ve $\Delta$'yı bu ikililer büyütür.

Demek ki $H$'nin eşiği, beklenen değerinin büyüdüğü $n^{-5/7}$ değildir. Eşik $n^{-2/3}$'tür, yani en yoğun parçasının eşiğidir. $n^{-2/3}$'ün üstünde bir $K_4$ ve onunla birlikte bir $H$ kopyası ortaya çıkar. Bölüm 4, her sabit çizgenin eşiğinin bu biçimde en yoğun parçasıyla belirlendiğini ispatlar.

## Öteki sınırlamalar

$\mathbb{E} X$, $K_4$'ün eşiğinde olduğu gibi sınırlı kaldığında ikinci moment yöntemi $\mathbb{P}(X = 0)$'ın limitini vermez. Bölüm 9 bu limiti Janson eşitsizlikleriyle bulur. Bu eşitsizlikler, @thm:smm-second-moment teoreminin $n$'nin bir kuvvetini verdiği yerde $\mathbb{P}(X = 0)$ için üstel olarak küçük sınırlar da verir.

Asal çarpanların sayısı $\omega(n)$ için ikinci moment, @thm:smm-hardy-ramanujan teoremindeki yoğunlaşmayı verir, ama @prop:smm-erdos-kac önermesinin momentler yöntemiyle ispatı bütün momentleri kullanır. $G(n, 1/2)$'nin kromatik sayısı, küçük yapıların bir sayımı değildir. Bölüm 7 onun yoğunlaşmasını P3'ün martingalleriyle ispatlar, Bölüm 9 da birinci mertebedeki değeri olan $n / (2 \log_2 n)$'yi bulur.

::: check chk:smm-limits
1. $p = n^{-0.7}$ için $\mathbb{E} X_H$ ve $\mathbb{E} X_{K_4}$ içindeki $n$'nin üsleri nedir?
2. $H'$, sarkan bir ayrıtı olan bir üçgen olsun. $\mathbb{E} X_{H'} \to \infty$ olduğu ve yüksek olasılıkla $X_{H'} = 0$ olduğu $p$ şeridi nerededir?
3. $\mathbb{E} X > 0$ olduğunda, yüksek olasılıkla $X = 0$ olması neden $\operatorname{Var} X / (\mathbb{E} X)^2 \to \infty$ olmasını zorunlu kılar?
:::

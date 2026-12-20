---
title: Çözümler
source: content/S20-sequences-and-series/10-infinite-sums/solutions.md
source_hash: "7dfe86c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inf-zeno
1. $\frac12, \frac34, \frac78, \frac{15}{16}, \frac{31}{32}$.
2. $2^n > 10\,000$ olmalıdır. $2^{13} = 8192$ ve $2^{14} = 16\,384$ olduğundan, fark $n = 14$'ten başlayarak $0.0001$'den küçüktür.
3. Aşamalar $2$ s, $0.2$ s ve $0.02$ s sürer. @thm:gsm-sum ile ilk $n$ aşama $\frac{20}{9}\left(1 - \frac1{10^n}\right)$ s sürer ve bu süre $\frac{20}{9}$ s'nin yakınında yerleşir. Kontrol: $10t = 20 + t$ eşitliğinden $t = \frac{20}{9} \approx 2.22$ s bulunur.
4. $2, 0, 2, 0, 2, 0$. Sayılar 2 ile 0 arasında sıçrar ve yerleşmez.
:::

::: answer chk:inf-partial-sums
1. $\frac12, \frac23, \frac34, \frac45$.
2. $\frac1{n + 1} < 0.001$ olmalıdır, yani $n + 1 > 1000$. En küçük seçim $N = 1000$'dir.
3. Bu seri, Zenon'un serisinin $5$ katıdır, dolayısıyla toplam $5 \cdot 1 = 5$ olur.
4. $0.7 + 0.07 + 0.007 + \dots$ için $a = 0.7$ ve $r = 0.1$ alınır, $S_n = \frac79\left(1 - \frac1{10^n}\right)$ olur. $\frac{7}{9 \cdot 10^n}$ farkı $\frac1{10^n}$'den küçüktür, dolayısıyla toplam $\frac79$'dur.
:::

::: answer chk:inf-without-bound
1. $S_n = 2n$. Her $M$ sayısı için $n > \frac M2$ olduğunda $S_n > M$ olur, yani kısmi toplamlar her sayıyı aşar.
2. @thm:gau-sum ile $S_n = \frac{n(3n + 7)}{2}$. $S_{24} = 948$ ve $S_{25} = 1025$ olduğundan, kısmi toplamlar $n = 25$'ten başlayarak 1000'i geçer.
3. $m = 11$ ile $H_{2048} \ge 1 + \frac{11}{2} = 6.5 > 6$ olur. (Aslında $H_n > 6$ koşulu $n = 227$'den başlayarak zaten sağlanır.)
4. Hayır. 0'ın yakınında yerleşen terimler bir toplam vermez: harmonik seri @thm:inf-harmonic gereğince ıraksaktır.
:::

::: answer chk:inf-no-sum
1. $2, -1, 1, -2, 0, -3$. $S_{2m} = -m$ olduğundan kısmi toplamlar her sayının altına iner, bu yüzden serinin toplamı yoktur. Terimler @thm:inf-term-test teoreminin koşulunu da sağlamaz.
2. $\frac{2k}{k + 3} = 2 - \frac6{k + 3}$ ve bu terimler 0'ın değil, 2'nin yakınında yerleşir. Dolayısıyla seri ıraksaktır.
3. Hayır. 0'ın yakınında yerleşen terimler bir toplamı ispatlamaz (@pit:inf-converse). Serinin toplamı vardır ama gerekçesi @ex:inf-squares örneğindedir.
4. $1 + (-1 + 1) + (-1 + 1) + \dots$ gruplaması, hepsi 1 olan $S_1, S_3, S_5, \dots$ kısmi toplamlarını korur.
:::

::: answer chk:inf-compare
1. $\frac1{k^3} \le \frac1{k^2}$ olduğundan her kısmi toplam, $\sum \frac1{k^2}$ serisinin kısmi toplamından büyük değildir ve bu toplam 2'den küçüktür. @thm:inf-bounded gereğince serinin toplamı vardır.
2. Evet. $\frac1{10^k + k} < \frac1{10^k}$ ve $\sum \frac1{10^k} = 0.111\dots = \frac19$. @thm:inf-compare teoreminin 1. kısmı bir toplam verir.
3. Hayır. $\frac2k \ge \frac1k$ ve harmonik seri ıraksaktır, dolayısıyla @thm:inf-compare teoreminin 2. kısmı uygulanır.
4. $s_4 = \frac{65}{24} \approx 2.7083$ ve $\frac{65}{24} < e \le \frac{65}{24} + \frac1{96} = \frac{87}{32} = 2.71875$.
:::

## Alıştırmalar

::: solution exr:inf-first-sums
(a) $0.1, 0.11, 0.111, 0.1111$: $0.111\dots = \frac19$ sayısının yakınında yerleşiyor gibi görünür. (b) $1, 3, 6, 10$: büyürler. (c) $1, -1, 2, -2$: sıçrarlar ve birbirinden uzaklaşırlar. Yalnızca (a) yerleşiyor gibi görünür.
:::

::: solution exr:inf-tolerance
$2^N > \frac1\varepsilon$ olmalıdır. $\varepsilon = 0.1$ için: $2^N > 10$, yani $N = 4$. $\varepsilon = 0.01$ için: $2^N > 100$, yani $N = 7$. $\varepsilon = 0.0001$ için: $2^N > 10\,000$, yani $N = 14$.
:::

::: solution exr:inf-decimals
$0.5 + 0.05 + \dots$ için $S_n = \frac59\left(1 - \frac1{10^n}\right)$ olur, dolayısıyla $0.555\dots = \frac59$. $0.12 + 0.0012 + \dots$ için $a = 0.12$ ve $r = 0.01$ olur, bu yüzden $S_n = \frac{0.12}{0.99}\left(1 - \frac1{100^n}\right)$ ve $0.1212\dots = \frac{12}{99} = \frac4{33}$.
:::

::: solution exr:inf-use-rules
(a) $7 \cdot 1 = 7$. (b) $4 \cdot 1 = 4$. (c) $1 - 1 = 0$; ikinci seri için $c = -1$ çarpanı kullanılır.
:::

::: solution exr:inf-which-test
(a) $1 + \frac1k$ terimleri 1'in yakınında yerleşir, dolayısıyla seri ıraksaktır. (b) Her $k$ için $|a_k| = 3$ olduğundan seri ıraksaktır. (c) Terimler 0'ın yakınında yerleşir, bu yüzden test bir şey söylemez. Kısmi toplamlar $H_{n+5} - H_5$ olduğundan seri aslında ıraksaktır.
:::

::: solution exr:inf-down
Terimler $a_k = 13 - 3k$ olduğundan $k \ge 5$ için $a_k \le -2$ olur. $n \ge 5$ için $S_n \le S_4 - 2(n - 4) = 22 - 2(n - 4)$ olur ve bu değer her sayının altına iner. Dolayısıyla seri, @prop:inf-beyond önermesinden sonraki açıklama gereğince ıraksaktır. Terimler @thm:inf-term-test teoreminin koşulunu da sağlamaz.
:::

::: solution exr:inf-hare
Aşamalar $\frac{72}{8} = 9$ s, sonra $\frac{7.2}{8} = 0.9$ s, sonra $0.09$ s sürer. @thm:gsm-sum ile ilk $n$ aşama $10\left(1 - \frac1{10^n}\right)$ s sürer, dolayısıyla toplam süre $10$ s'dir. Kontrol: $8t = 72 + 0.8t$ eşitliğinden $7.2t = 72$, yani $t = 10$ bulunur.
:::

::: solution exr:inf-odd-pairs
$\left|\frac{n}{2n + 1} - \frac12\right| = \frac1{2(2n + 1)}$ ve bu değer $2n + 1 > \frac1{2\varepsilon}$ olduğunda $\varepsilon$'dan küçüktür. Dolayısıyla toplam $\frac12$'dir. $\varepsilon = 0.01$ için $2n + 1 > 50$ olmalıdır, yani $N = 25$.
:::

::: solution exr:inf-gap-two
$\frac1k - \frac1{k + 2} = \frac{(k + 2) - k}{k(k + 2)} = \frac2{k(k + 2)}$. Terimlerin çoğu birbirini götürür ve $S_n = 1 + \frac12 - \frac1{n + 1} - \frac1{n + 2}$ olur. $\frac32$ ile fark $\frac2{n + 1}$'den küçüktür, dolayısıyla toplam $\frac32$'dir.
:::

::: solution exr:inf-three-factors
$\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)} = \frac{(k + 2) - k}{k(k + 1)(k + 2)} = \frac2{k(k + 1)(k + 2)}$. $b_k = \frac1{k(k + 1)}$ ile @thm:sig-telescope, $S_n = \frac12\left(\frac12 - \frac1{(n + 1)(n + 2)}\right)$ sonucunu verir. Toplam $\frac14$'tür.
:::

::: solution exr:inf-upper
Başlangıç adımı: $H_1 = 1 \le 1$. Adım: $H_{2^{m+2} - 1}$, $H_{2^{m+1} - 1}$'e $\frac1{2^{m+1}}$'den $\frac1{2^{m+2} - 1}$'e kadar $2^{m+1}$ terim ekler. Her biri en çok $\frac1{2^{m+1}}$ olduğundan toplamları en çok 1 eder ve $H_{2^{m+2} - 1} \le m + 2$ olur. $2^m \le 2^{m+1} - 1$ olduğundan ve kısmi toplamlar arttığından $H_{2^m} \le H_{2^{m+1} - 1} \le m + 1$ olur.
:::

::: solution exr:inf-doubling
Tom, serinin bir $S$ toplamı olduğunu varsayar. @thm:gsm-sum ile kısmi toplamlar $2^n - 1$'dir ve her sayıyı aşacak kadar büyür. @prop:inf-beyond gereğince seri ıraksaktır, dolayısıyla hesapta kullanılacak bir $S$ sayısı yoktur.
:::

::: solution exr:inf-odd-harmonic
$\sum \frac1{2k}$ serisinin bir $A$ toplamı olsaydı, @prop:inf-rules ile $\sum \frac1k = \sum 2 \cdot \frac1{2k}$ serisinin toplamı $2A$ olurdu. Bu, @thm:inf-harmonic ile çelişir, dolayısıyla $\sum \frac1{2k}$ ıraksaktır. $\frac1{2k - 1} \ge \frac1{2k}$ olduğundan, @thm:inf-compare teoreminin 2. kısmı $1 + \frac13 + \frac15 + \dots$ serisinin ıraksak olduğunu gösterir.
:::

::: solution exr:inf-decide
(a) Evet: $\frac1{k \cdot 2^k} \le \frac1{2^k}$ ve toplam en çok 1'dir. (b) Hayır: $2k + 1 \le 3k$ olduğundan $\frac1{2k + 1} \ge \frac13 \cdot \frac1k$ olur ve $\sum \frac13 \cdot \frac1k$, @exr:inf-odd-harmonic içindeki gibi ıraksaktır. (c) Hayır: $k^2 + 1 \le 2k^2$ olduğundan $\frac{k}{k^2 + 1} \ge \frac1{2k}$ olur. (d) Hayır: terimler 0'ın değil, 1'in yakınında yerleşir.
:::

::: hint exr:inf-root-sum
$n$ terimin her biri en az $\frac1{\sqrt n}$ olduğundan toplam en az $n \cdot \frac1{\sqrt n} = \sqrt n$ olur. $M > 0$ sayısı için $n > M^2$ olduğunda $\sqrt n > M$ olur. Sonra @prop:inf-beyond önermesini kullanın.
:::

::: hint exr:inf-five-thirds
Sağ taraf $\frac1{k^2 - \frac14}$ ifadesidir ve bu, $\frac1{k^2}$'den büyüktür. Sağ tarafın $k = 2$'den $n$'ye toplamı katlanır ve $\frac23 - \frac1{n + \frac12} < \frac23$ olur. Böylece $S_n < 1 + \frac23 = \frac53 \approx 1.667$ olur ve gerçekten de $\frac{\pi^2}{6} \approx 1.645 < \frac53$.
:::

::: hint exr:inf-squares-of-terms
@thm:inf-term-test ile, $k \ge K$ için $a_k < 1$ olacak bir $K$ vardır ve o zaman $a_k^2 \le a_k$ olur. Dolayısıyla $\sum a_k^2$ serisinin her kısmi toplamı en çok $a_1^2 + \dots + a_{K-1}^2 + S$ kadardır; burada $S$, $\sum a_k$ serisinin toplamıdır. @thm:inf-compare teoreminin ispatının ilk adımını, sonra da @thm:inf-bounded teoremini kullanın.
:::

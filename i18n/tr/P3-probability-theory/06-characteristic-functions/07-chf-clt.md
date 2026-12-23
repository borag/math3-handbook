---
title: Merkezî limit teoremi
source: content/P3-probability-theory/06-characteristic-functions/07-chf-clt.md
source_hash: "5ec37215"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_k$ adımları bağımsız olsun ve $[-\sqrt{3}, \sqrt{3}]$ aralığında düzgün dağılsın; ortalamaları $0$, varyansları $1$ olsun. @prop:chf-table ve @prop:chf-basic gereğince bir adımın karakteristik fonksiyonu $\varphi(t) = \sin(\sqrt{3} t) / (\sqrt{3} t)$ olur. Standartlaştırılmış toplam $Z_n = (X_1 + \cdots + X_n)/\sqrt{n}$ için karakteristik fonksiyon $\varphi_n(t) = \varphi(t/\sqrt{n})^n$ olur. Go programı bunu hesaplar:

| $n$ | $\varphi_n(1)$ | $\varphi_n(2)$ | $[0, 4]$ üzerinde $e^{-t^2/2}$ ile en büyük fark |
| --- | --- | --- | --- |
| $1$ | $0.56986$ | $-0.09149$ | $0.26053$ |
| $2$ | $0.58997$ | $0.06787$ | $0.06747$ |
| $5$ | $0.60026$ | $0.11193$ | $0.02340$ |
| $20$ | $0.60500$ | $0.12982$ | $0.00551$ |
| $100$ | $0.60623$ | $0.13425$ | $0.00109$ |
| limit | $0.60653$ | $0.13534$ | |

Limit satırı $e^{-1/2}$ ve $e^{-2}$ değerleridir; bunlar standart normal dağılımın karakteristik fonksiyonunun değerleridir. Fark $1/n$ gibi azalır: $n$ ile çarpıldığında $n = 20$ için $0.110$, $n = 100$ için $0.109$ olur. Nedeni $\varphi$'nin Taylor serisindedir. Bu dağılım simetriktir ve $\mathbb{E} X^4 = 9/5$ olduğundan $\varphi(s) = 1 - s^2/2 + 3s^4/40 + O(s^6)$ ve $\log \varphi(s) = -s^2/2 - s^4/20 + O(s^6)$ olur. Buradan $n \log \varphi(t/\sqrt{n}) = -t^2/2 - t^4/(20n) + O(1/n^2)$ bulunur ve fark yaklaşık olarak $e^{-t^2/2} t^4 / (20n)$ değerine eşittir. Bu fark $t = 2$ noktasında en büyüktür ve $16 e^{-2} / (20n) = 0.108/n$ olur. @fig:chf-clt, $n$'nin dört değeri için $\varphi(t/\sqrt{n})^n$ fonksiyonlarını limitleriyle birlikte çizer.

::: figure fig:chf-clt {fig=p3-chf-clt width=0.8}
$n$ düzgün adımın standartlaştırılmış toplamlarının $\varphi(t/\sqrt{n})^n$ karakteristik fonksiyonları ($n = 1$, $2$, $5$ ve $20$ için) ve standart normal dağılımın karakteristik fonksiyonu $e^{-t^2/2}$ (kesikli çizgi). $n = 5$ için eğriler şimdiden birbirine yakındır.
:::

## Merkezî limit teoreminin ispatı

P1 cildi merkezî limit teoremini (@thm:clt) verdi ve ispatının taslağını, $\psi$ ile yazdığı karakteristik fonksiyonlarla çizdi. Şimdi bütün parçalar ispatlandı: ikinci mertebeden açılım (@cor:chf-second-order), çarpımlar (@lem:chf-power-gap), normal karakteristik fonksiyon (@prop:chf-table) ve süreklilik teoremi (@thm:chf-levy-continuity).

::: theorem thm:chf-clt (Merkezî limit teoremi)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun; ortalamaları $m$, varyansları $\sigma^2$ olsun ve $0 < \sigma^2 < \infty$ olsun. $S_n = X_1 + \cdots + X_n$ olsun. O zaman $Z$ standart normal olmak üzere $(S_n - nm)/(\sigma \sqrt{n}) \Rightarrow Z$ olur ve dağılım fonksiyonları $\mathbb{R}$ üzerinde düzgün yakınsar. Bu, @thm:clt teoremini ispatlar.
:::

::: proof
$Y_k = (X_k - m)/\sigma$ olsun. Bunlar bağımsızdır ve aynı dağılıma sahiptir; $\mathbb{E} Y_k = 0$ ve $\mathbb{E} Y_k^2 = 1$ olur. $\varphi$ onların karakteristik fonksiyonu olsun. @prop:chf-sum ve @prop:chf-basic gereğince $Z_n = (S_n - nm)/(\sigma \sqrt{n}) = (Y_1 + \cdots + Y_n)/\sqrt{n}$ değişkeninin karakteristik fonksiyonu $\varphi(t/\sqrt{n})^n$ olur.

$t$'yi sabitleyin. @cor:chf-second-order gereğince $n r_n \to 0$ olmak üzere $\varphi(t/\sqrt{n}) = 1 - t^2/(2n) + r_n$ olur. $n \ge t^2/2$ için $1 - t^2/(2n)$ sayısı $[0, 1]$ aralığındadır ve $\lvert \varphi(t/\sqrt{n}) \rvert \le 1$ olur. @lem:chf-power-gap gereğince şu eşitsizlik geçerlidir:
$$ \Big\lvert \varphi(t/\sqrt{n})^n - \Big(1 - \frac{t^2}{2n}\Big)^n \Big\rvert \le n \lvert r_n \rvert \to 0 . $$
$c_n = -t^2/2$ ile @lem:clt-exp-limit gereğince $(1 - t^2/(2n))^n \to e^{-t^2/2}$ olur. Yani her $t$ için $\varphi_{Z_n}(t) \to e^{-t^2/2}$ olur. Limit süreklidir ve @prop:chf-table gereğince $Z$'nin karakteristik fonksiyonudur. @thm:chf-levy-continuity gereğince $Z_n \Rightarrow Z$ olur.

Normal dağılım fonksiyonu $\Phi$ süreklidir, bu yüzden @prop:wconv-cdf gereğince her $x$ için $\mathbb{P}(Z_n \le x) \to \Phi(x)$ olur. Pólya teoremi (@prop:clt-polya) gereğince yakınsama düzgündür.
:::

İspat yalnızca ikinci momente ihtiyaç duyar. P1'deki moment üreten fonksiyon ispatında $M$'nin $0$ civarında sonlu olması gerekiyordu; bu, örneğin yoğunluğu $c/(1 + \lvert x \rvert^5)$ olan ve varyansı sonlu olan dağılım için bozulur. Adımların aynı dağılıma sahip olması gerekmez: bir sonraki bölüm, @cor:chf-second-order içindeki tam sınırı kullanarak aynı araçlarla Lindeberg teoremini ispatlar.

## Poisson limiti

Karakteristik fonksiyonlar normal olmayan limitleri de ele alır. P1, Poisson limit teoremini (@thm:poisson-limit) kütleler üzerinde doğrudan bir hesapla ispatladı. İşte karakteristik fonksiyonlarla kısa bir ispat.

::: proposition prop:chf-poisson-limit (Poisson limiti)
$X_n$ binom($n$, $p_n$) olsun ve $n p_n \to \lambda > 0$ olsun. O zaman $X_n \Rightarrow X$ olur; burada $X$ ortalaması $\lambda$ olan Poisson değişkenidir.
:::

::: proof
$t$'yi sabitleyin ve $w_n = p_n (e^{it} - 1)$ olsun; böylece $\lvert w_n \rvert \le 2 p_n$ olur. @prop:chf-table gereğince $X_n$'nin karakteristik fonksiyonu $(1 + w_n)^n$'dir. Burada $1 + w_n = 1 - p_n + p_n e^{it}$ sayısının modülü en çok $1$'dir; $\lvert e^{w_n} \rvert = e^{p_n(\cos t - 1)}$ olduğundan $e^{w_n}$ için de aynısı geçerlidir. @lem:chf-power-gap gereğince şu eşitsizlik geçerlidir:
$$ \big\lvert (1 + w_n)^n - e^{n w_n} \big\rvert \le n \lvert e^{w_n} - 1 - w_n \rvert \le n \lvert w_n \rvert^2 \le 4 n p_n^2 \to 0 . $$
Ortadaki adım, $\lvert w \rvert \le 1$ için $\lvert e^w - 1 - w \rvert \le \lvert w \rvert^2 \sum_{k \ge 2} 1/k! \le \lvert w \rvert^2$ eşitsizliğini kullanır. $p_n \to 0$ olduğundan bu, büyük $n$ için geçerlidir. Ayrıca $e^{n w_n} = e^{n p_n (e^{it} - 1)} \to e^{\lambda(e^{it} - 1)}$ olur. Yani karakteristik fonksiyonlar Poisson dağılımının karakteristik fonksiyonuna yakınsar ve @thm:chf-levy-continuity ispatı tamamlar.
:::

::: example ex:chf-poisson-numbers (Binom ve Poisson karşılaştırması)
$p_n = 2/n$ alın; böylece $\lambda = 2$ olur. Go programı, iki karakteristik fonksiyon arasındaki $[-\pi, \pi]$ üzerindeki en büyük farkı ve binom kütleleri $b_k$ ile Poisson kütleleri $q_k$ arasındaki farkların $\sum_k \lvert b_k - q_k \rvert$ toplamını hesaplar:

| $n$ | karakteristik fonksiyonların en büyük farkı | $\sum_k \lvert b_k - q_k \rvert$ |
| --- | --- | --- |
| $10$ | $0.08352$ | $0.10440$ |
| $100$ | $0.00744$ | $0.00914$ |
| $1000$ | $0.00074$ | $0.00090$ |

İki fark da $1/n$ gibi azalır. İspattaki $4 n p_n^2 = 16/n$ sınırı doğrudur ama gerçek farkın yaklaşık yirmi katıdır. Birinci sütun hiçbir zaman ikinciden büyük değildir: $\lvert \sum_k (b_k - q_k) e^{itk} \rvert \le \sum_k \lvert b_k - q_k \rvert$. İki karakteristik fonksiyonun periyodu $2\pi$ olduğundan $[-\pi, \pi]$ üzerinde bir ızgara yeterlidir.
:::

::: check chk:chf-clt
1. @thm:chf-clt ispatında $\sigma^2 > 0$ koşulu nerede kullanılır?
2. Adımlar hilesiz $\pm 1$ işaretleri olsun. $Z_n = S_n / \sqrt{n}$ için $\varphi_n(t)$'yi yazın ve $\cos s = 1 - s^2/2 + O(s^4)$ açılımını kullanarak limitini doğrudan bulun.
3. Açılış örneğindeki $\log \varphi_n(t) \approx -t^2/2 - t^4/(20n)$ açılımını kullanarak $e^{-1/2} - \varphi_{100}(1)$ değerini tahmin edin ve tabloyla karşılaştırın.
:::

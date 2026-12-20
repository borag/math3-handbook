---
title: Örnekler ve başarısızlıklar
source: content/P3-probability-theory/07-lindeberg-feller/04-lind-examples.md
source_hash: "293e5131"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım @thm:lind-lindeberg-feller teoremini @sec:lind-arrays kısmındaki dizilere uygular. Bunlardan ikisi Lindeberg koşulunu sağlar. Diğer ikisinde koşul farklı biçimlerde bozulur ve toplamlarının limitleri başkadır.

## Devirler, rekorlar ve ağırlıklı işaretler

::: example ex:lind-cycles-clt (Devirler ve rekorlar)
Devir dizisinde her $(I_k - 1/k)/s_n$ terimi $1/s_n$ ile sınırlıdır ve $s_n \to \infty$. @prop:lind-lyapunov-implies önermesinin 4. maddesi ve @thm:lind-lindeberg-feller gereğince
$$ \frac{K_n - H_n}{s_n} \Rightarrow Z . $$
$H_n - \log n \to 0.5772$ ve $s_n / \sqrt{\log n} \to 1$ olduğundan @prop:clt-affine önermesi de $(K_n - \log n)/\sqrt{\log n} \Rightarrow Z$ sonucunu verir. $R_n$ rekor sayısının dağılımı aynıdır, bu yüzden bu, @ex:clt-records örneğindeki iddiayı ispatlar. Yakınsama yavaştır. Go programı, @alg:lind-cycles algoritmasındaki dağılımdan $d_n = \sup_x \lvert \mathbb{P}(K_n \le x) - \Phi((x - H_n)/s_n) \rvert$ kesin uzaklığını hesaplar:

| $n$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- | --- |
| $d_n$ | $0.18195$ | $0.13141$ | $0.10574$ | $0.08946$ | $0.08000$ |
| $d_n s_n$ | $0.2137$ | $0.2477$ | $0.2556$ | $0.2553$ | $0.2586$ |

$d_n s_n$ çarpımı $0.26$ civarında yerleşir, bu yüzden $d_n$, $1/\sqrt{\log n}$ gibi azalır. Uzaklığın büyük kısmı, $K_n$ değişkeninin dağılım fonksiyonunun sıçramalarından gelir. $K_n$, yayılımı $s_n$ olan bir kafes değişkenidir.
:::

::: example ex:lind-weighted-signs (Ağırlıklı işaretler)
Adil işaretlerle $S_n = \sum_{k \le n} a_k \varepsilon_k$ ve $s_n^2 = \sum_{k \le n} a_k^2 > 0$ olsun. Her $a_k \varepsilon_k / s_n$ teriminin büyüklüğü sabit $\lvert a_k \rvert / s_n$ değeridir, bu yüzden
$$ L_n(\varepsilon) = \frac{1}{s_n^2} \sum_{k \le n, \ \lvert a_k \rvert > \varepsilon s_n} a_k^2 . $$
$\max_{k \le n} \lvert a_k \rvert / s_n \to 0$ ise büyük $n$ için $L_n(\varepsilon) = 0$ olur ve $S_n / s_n \Rightarrow Z$ elde edilir. Bu, her $b \ge -\frac12$ için $a_k = k^b$ durumunu kapsar: bu durumda $s_n^2 \to \infty$ olur ve $\max_k a_k^2$ değeri $b \le 0$ için $1$, $b > 0$ için $n^{2b}$ olur. Bu değer $s_n^2$ yanında küçüktür. Oran $0$'a yakınsamıyorsa Feller koşulu sağlanmaz ve teorem bir şey söylemez. $a_k = 2^k$ için @exr:lind-binary-signs alıştırması, $S_n / s_n$ değişkeninin $[-\sqrt{3}, \sqrt{3}]$ üzerindeki düzgün dağılıma yakınsadığını gösterir.
:::

## Tek bir ağır terim

Ağır dizide $n$. satır, $1/(2\sqrt{n})$ ile çarpılmış $n$ adil işaret ve $\sqrt{3}/2$ ile çarpılmış bir adil işaret $\eta$ daha içerir. Toplamın ilk parçası olan $T_n = \sum_{k \le n} \varepsilon_k / (2\sqrt{n})$, @thm:chf-clt gereğince $N(0, \frac14)$ dağılımına yakınsar. Bu parça $\eta$'dan bağımsızdır. Böylece $S_n = T_n + (\sqrt{3}/2) \eta$ şu karışıma yakınsar:
$$ \frac12 N\Big(-\frac{\sqrt3}{2}, \frac14\Big) + \frac12 N\Big(\frac{\sqrt3}{2}, \frac14\Big) , $$
bu karışımın beklenen değeri $0$, varyansı $\frac14 + \frac34 = 1$ olur, ama normal değildir. Go programı, $0.01$ adımlı bir ızgarada kesin uzaklıkları hesaplar:

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| $\Phi$'ye uzaklık | $0.1200$ | $0.0921$ | $0.0830$ |
| karışıma uzaklık | $0.0601$ | $0.0183$ | $0.0059$ |

Daha ince bir ızgarada karışım ile $\Phi$ arasındaki uzaklık $0.0782$ olur. Dağılım fonksiyonları farkı iyi saklar, ama yoğunluklar saklamaz: karışımın $0$'daki yoğunluğu $0.1780$, normal dağılımın yoğunluğu ise $0.3989$'dur. @fig:lind-failure içindeki resim ikisini de gösterir.

::: figure fig:lind-failure {fig=p3-lind-failure width=1.0 panels=2}
Tek ağır terimli dizi. (a) $S_{1000}$ değişkeninin dağılım fonksiyonu (ince çizgi), karışım limiti (kalın çizgi) ve $\Phi$ (kesikli çizgi). İlk ikisi neredeyse çakışır. (b) $\pm\sqrt{3}/2$ yakınında iki tepesi olan karışımın yoğunluğu, standart normal yoğunluk (kesikli çizgi) ve $S_{1000}$ değişkeninin $10^5$ simüle edilmiş değerinin histogramı.
:::

Bu dizi için her $\varepsilon < \sqrt{3}/2$ değerinde $L_n(\varepsilon) \ge \frac34$ olur, çünkü ağır terim her zaman $\varepsilon$'u aşar. Feller koşulu da sağlanmaz. Şimdi $\eta \sqrt{3}/2$ yerine bağımsız bir $N(0, \frac34)$ değişkeni $W$ koyun. Lindeberg toplamı yine küçük $\varepsilon$ için $L_n(\varepsilon) \ge \frac34 \mathbb{P}(\lvert W \rvert > \varepsilon)$ eşitsizliğini sağlar ve bu değer $0$'a yakınsamaz. Ama $S_n = T_n + W$, $N(0, \frac14) * N(0, \frac34) = N(0, 1)$ dağılımına yakınsar. Demek ki merkezî limit teoremi Lindeberg koşulu olmadan da geçerli olabilir ve @thm:lind-lindeberg-feller teoreminin 2. maddesi Feller koşuluna ihtiyaç duyar.

## Seyrek büyük değerler

::: example ex:lind-rare (Seyrek değerlerden gelen varyans)
$Y_k$, $+k$ ve $-k$ değerlerinin her birini $1/(2k^2)$ olasılıkla alsın, aksi hâlde $Y_k = 0$ olsun; $Y_k$'ler bağımsız olsun. Her $Y_k$ değişkeninin varyansı $1$'dir, bu yüzden $s_n = \sqrt{n}$ olur ve $1/n$ payları Feller koşulunu sağlar. @sec:lind-condition kısmında hesaplandığı gibi $L_n(\varepsilon) = 1 - \lfloor \varepsilon \sqrt{n} \rfloor / n \to 1$ olur ve Lindeberg koşulu sağlanmaz. Böylece @thm:lind-lindeberg-feller teoreminin 2. maddesi gereğince $S_n / \sqrt{n}$, $N(0, 1)$ dağılımına yakınsamaz.

Hatta $S_n / \sqrt{n}$ hemen hemen kesin olarak $0$'a yakınsar. $\sum_k \mathbb{P}(Y_k \ne 0) = \sum_k 1/k^2 < \infty$ olduğundan, Borel ve Cantelli'nin birinci lemması (@thm:borel-cantelli-first) hemen hemen kesin olarak yalnızca sonlu sayıda $Y_k$ değişkeninin $0$ olmadığını söyler. Bu olayda büyük $n$ için $S_n$ sabittir ve $S_n / \sqrt{n} \to 0$ olur.
:::

$S_n$ değişkeninin varyansı $n$'dir, ama bu varyans olasılığı küçük olaylarda toplanmıştır. Burada $S_n$ için doğru ölçek $s_n$ değildir. Varyans sonsuz olduğunda hiçbir $s_n$ yoktur. @sec:lind-stable kısmı, Pareto değişkenlerinin toplamlarının o zaman $n^{1/\alpha}$ ölçeğine ihtiyaç duyduğunu ve limitlerinin normal değil, kararlı dağılımlar olduğunu gösterir.

::: check chk:lind-examples
1. $a_k = 1/\sqrt{k}$ için $S_n / s_n \Rightarrow Z$ olup olmadığına karar verin.
2. Ağır dizide limitte $\mathbb{P}(S_n > 0)$ değerini hesaplayın ve $\frac12$ ile karşılaştırın. Bu karşılaştırma, limitin normal olmadığını görmek için neden işe yaramaz?
3. @ex:lind-rare örneğinde $\mathbb{P}(Y_k = 0 \text{, her } k \ge 2 \text{ için})$ değerini hesaplayın.
:::

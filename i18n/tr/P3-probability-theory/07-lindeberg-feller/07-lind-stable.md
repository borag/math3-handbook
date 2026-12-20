---
title: Sonsuz varyans ve kararlı dağılımlar
source: content/P3-probability-theory/07-lindeberg-feller/07-lind-stable.md
source_hash: "b8a8c555"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki bütün teoremler sonlu varyans ister. Bu kısımda varyans olmadığında ne olduğunu gösteriyoruz. Toplamlar bir ölçek değişikliğinden sonra yine dağılımda yakınsar, ama ölçek $\sqrt{n}$ yerine $n^{1/\alpha}$ olur ve limitler yeni dağılımlardır.

## Pareto değişkenlerinin toplamları

::: example ex:lind-symmetric-pareto (Simetrik Pareto toplamları)
$0 < \alpha < 2$ olsun ve $X$'in yoğunluğu $\lvert x \rvert \ge 1$ için $\alpha / (2 \lvert x \rvert^{\alpha + 1})$ olsun. Böylece $x \ge 1$ için $\mathbb{P}(\lvert X \rvert > x) = x^{-\alpha}$ olur. O zaman $\mathbb{E} X^2 = \int_1^\infty \alpha x^{1 - \alpha} \, dx = \infty$ olur. Tablonun üç satırı için $40$, $41$ ve $42$ tohumlarıyla Go programı $n = 1000$ için $S_n / n^{1/\alpha}$ değerini $20\,000$ kez üretir ve onun karakteristik fonksiyonunu $\mathbb{E} \cos(t S_n / n^{1/\alpha})$ ile kestirir. Limit sütunu, @thm:lind-stable içindeki $c_\alpha$ sabitiyle $e^{-c_\alpha \lvert t \rvert^\alpha}$ değeridir.

| $\alpha$ | $c_\alpha$ | $t = 0.5$, simülasyon | limit | $t = 1$, simülasyon | limit |
|:---|---:|---:|---:|---:|---:|
| $0.5$ | $1.25331$ | $0.4164$ | $0.4122$ | $0.2841$ | $0.2856$ |
| $1$ | $1.57080$ | $0.4500$ | $0.4559$ | $0.2058$ | $0.2079$ |
| $1.5$ | $2.50663$ | $0.4280$ | $0.4122$ | $0.0911$ | $0.0815$ |

İlk iki satır, yaklaşık $0.005$ olan simülasyon hatası içinde uyuşur. $\alpha = 1.5$ için uyum daha kötüdür ve aşağıdaki ispat bunun nedenini gösterir.
:::

::: theorem thm:lind-stable (Pareto toplamları ve kararlı limitler)
$X_1, X_2, \ldots$, @ex:lind-symmetric-pareto örneğindeki dağılıma sahip bağımsız değişkenler olsun, $0 < \alpha < 2$ olsun ve $S_n = X_1 + \cdots + X_n$ olsun. O zaman $S_n / n^{1/\alpha}$, karakteristik fonksiyonu $e^{-c_\alpha \lvert t \rvert^\alpha}$ olan bir dağılıma dağılımda yakınsar. Burada $c_\alpha$ şudur:
$$ c_\alpha = \alpha \int_0^\infty \frac{1 - \cos u}{u^{\alpha + 1}} \, du . $$ {#eq:lind-stable-constant}
Özel olarak, her $c > 0$ ve $0 < \alpha < 2$ için $e^{-c \lvert t \rvert^\alpha}$ bir karakteristik fonksiyondur.
:::

::: proof
@eq:lind-stable-constant içindeki integral sonludur: $0$ yakınında $1 - \cos u \le u^2/2$ ve $\alpha < 2$ olduğundan $u^{1 - \alpha}$ integrallenebilirdir. $\infty$ yakınında $1 - \cos u \le 2$ ve $\alpha > 0$ olduğundan $u^{-\alpha - 1}$ integrallenebilirdir. $X$'in dağılımı simetriktir, bu yüzden karakteristik fonksiyonu gerçek değerlidir. $s \ne 0$ için $u = \lvert s \rvert x$ değişken değiştirmesi şunu verir:
$$ 1 - \varphi(s) = \int_1^\infty (1 - \cos sx) \frac{\alpha}{x^{\alpha + 1}} \, dx = \alpha \lvert s \rvert^\alpha \int_{\lvert s \rvert}^\infty \frac{1 - \cos u}{u^{\alpha + 1}} \, du . $$ {#eq:lind-pareto-chf}
$t \ne 0$ sabitleyin ve $s = t/n^{1/\alpha}$ koyun. O zaman $n \lvert s \rvert^\alpha = \lvert t \rvert^\alpha$ olur ve
$$ n (1 - \varphi(t / n^{1/\alpha})) = c_\alpha \lvert t \rvert^\alpha - \alpha \lvert t \rvert^\alpha \int_0^{\lvert s \rvert} \frac{1 - \cos u}{u^{\alpha + 1}} \, du \to c_\alpha \lvert t \rvert^\alpha , $$
çünkü $[0, \lvert s \rvert]$ üzerindeki integral $0$'a yakınsar. @prop:chf-sum ve @prop:chf-basic önermesinin 4. maddesi gereğince $S_n / n^{1/\alpha}$ değişkeninin karakteristik fonksiyonu $\varphi(t/n^{1/\alpha})^n = (1 - c_n/n)^n$ olur ve $c_n \to c_\alpha \lvert t \rvert^\alpha$ olur. @lem:clt-exp-limit gereğince bu, $e^{-c_\alpha \lvert t \rvert^\alpha}$ değerine yakınsar. Limit $0$'da süreklidir, bu yüzden @thm:chf-levy-continuity dağılımda yakınsamayı verir. Son iddia için, $W$ limit ise $e^{-c \lvert t \rvert^\alpha}$, $(c/c_\alpha)^{1/\alpha} W$ değişkeninin karakteristik fonksiyonudur.
:::

Sabitin kapalı biçimi $\alpha \ne 1$ için $c_\alpha = \Gamma(1 - \alpha) \cos(\pi \alpha / 2)$, $\alpha = 1$ için $c_1 = \pi/2$'dir [@feller1971]. Yani $c_{1/2} = \sqrt{\pi/2}$ ve $c_{3/2} = \sqrt{2\pi}$ olur. Go programı @eq:lind-stable-constant integralini bir seri ve Simpson kuralıyla hesaplar ve bu değerleri kontrol eder.

İspat, $\alpha = 1.5$ için yavaş yakınsamayı da açıklar. $[0, \lvert s \rvert]$ üzerinde $1 - \cos u \approx u^2/2$ olduğundan oradaki integral yaklaşık $\lvert s \rvert^{2 - \alpha}/(2(2 - \alpha))$ olur ve
$$ n (1 - \varphi(t / n^{1/\alpha})) \approx c_\alpha \lvert t \rvert^\alpha - \frac{\alpha t^2}{2(2 - \alpha)} \, n^{1 - 2/\alpha} . $$
Düzeltme $n^{1 - 2/\alpha}$ gibi azalır; bu, $\alpha = 1.5$ için $n^{-1/3}$, $\alpha = 0.5$ için $n^{-3}$ eder. $\alpha = 1.5$, $n = 1000$ ve $t = 0.5$ için bu, $e^{-0.8862 + 0.0375} = 0.428$ değerini öngörür ve simülasyondaki $0.4280$ ile uyuşur.

## Kararlı dağılımlar

::: definition def:lind-stable (Kararlı dağılım)
$\mu$, $\mathbb{R}$ üzerinde bir nokta kütlesi olmayan bir dağılım olsun. $\mu$ dağılımlı bağımsız $X, X_1, X_2, \ldots$ için ve her $n \ge 1$ için, $X_1 + \cdots + X_n$ toplamının $a_n X + b_n$ ile aynı dağılıma sahip olmasını sağlayan $a_n > 0$ ve $b_n \in \mathbb{R}$ varsa $\mu$'ye **kararlı dağılım** (stable law) denir.
:::

Normal dağılımlar $a_n = \sqrt{n}$ ile kararlıdır. Karakteristik fonksiyonu $e^{-c \lvert t \rvert^\alpha}$, $0 < \alpha \le 2$, olan dağılım $a_n = n^{1/\alpha}$ ve $b_n = 0$ ile kararlıdır, çünkü $(e^{-c \lvert t \rvert^\alpha})^n = e^{-c \lvert n^{1/\alpha} t \rvert^\alpha}$ olur. Buna $\alpha$ indeksli simetrik kararlı dağılım denir. $\alpha = 2$ için bu bir normal dağılımdır, $\alpha = 1$ için bir Cauchy dağılımıdır (@prop:chf-table). Her kararlı dağılım için bir $\alpha \in (0, 2]$ ile $a_n = n^{1/\alpha}$ olduğu gösterilebilir [@feller1971]. @fig:lind-stable içindeki resim, @prop:chf-density önermesiyle hesapladığımız yoğunlukları gösteriyor. Bütün kararlı dağılımlar arasında yalnızca üçünün yoğunluğu temel fonksiyonlarla kapalı biçimdedir: normal dağılım, Cauchy dağılımı ve $\alpha = 1/2$ için tek taraflı Lévy dağılımı.

::: figure fig:lind-stable {fig=p3-lind-stable width=1.0 panels=2}
Karakteristik fonksiyonu $e^{-\lvert t \rvert^\alpha}$ olan simetrik kararlı dağılımlar. (a) $\alpha = 0.5$, $1$, $1.5$ ve $2$ için yoğunluklar; @prop:chf-density önermesindeki ters çevirme formülüyle hesaplanmıştır. Daha küçük $\alpha$ daha yüksek bir tepe ve daha ağır kuyruklar verir. (b) $\alpha = 1$ ve $1.5$ için $\log_{10} x$ karşısında $\log_{10} \mathbb{P}(X > x)$ kuyruğu, eğimi $-\alpha$ olan doğrularla (kesikli). Normal kuyruk panelin dışına düşer.
:::

::: proposition prop:lind-stable-moments (Kararlı dağılımların varyansı yoktur)
$X$'in karakteristik fonksiyonu $c > 0$ ve $0 < \alpha < 2$ için $e^{-c \lvert t \rvert^\alpha}$ olsun. O zaman $\mathbb{E} X^2 = \infty$ olur. $\alpha < 1$ ise ayrıca $\mathbb{E} \lvert X \rvert = \infty$ olur.
:::

::: proof
$\mathbb{E} X^2 < \infty$ ise simetri gereğince $\mathbb{E} X = 0$ olur ve @cor:chf-second-order, $t \to 0$ iken $(1 - \varphi(t))/t^2 \to \mathbb{E} X^2 / 2 < \infty$ verir. Ama küçük $t$ için $1 - e^{-c \lvert t \rvert^\alpha} \ge c \lvert t \rvert^\alpha / 2$ ve $\lvert t \rvert^{\alpha - 2} \to \infty$ olur. $\mathbb{E} \lvert X \rvert < \infty$ ise, $\lvert e^{iu} - 1 \rvert \le \lvert u \rvert$ olduğundan $\lvert 1 - \varphi(t) \rvert \le \lvert t \rvert \, \mathbb{E} \lvert X \rvert$ olur. $\alpha < 1$ için bu, aynı alt sınırla çelişir, çünkü $\lvert t \rvert^{\alpha - 1} \to \infty$.
:::

Daha kesin olarak, (b) panelindeki gibi $\mathbb{P}(X > x)$ kuyruğu $x^{-\alpha}$ gibi azalır ve bu yüzden ancak ve ancak $p < \alpha$ ise $\mathbb{E} \lvert X \rvert^p < \infty$ olur. $\alpha = 1$ olan Cauchy dağılımı için de $\mathbb{E} \lvert X \rvert = \infty$ olur. Yani $\alpha < 2$ olan bir kararlı dağılım merkezî limit teoreminin limiti olamaz.

## Tek taraflı bir Pareto dağılımı

::: example ex:lind-one-sided-pareto (Merkezlenmiş Pareto toplamları)
$X \ge 1$ olsun ve $x \ge 1$ için $\mathbb{P}(X > x) = x^{-3/2}$ olsun. O zaman $\mathbb{E} X = 3$ ve $\mathbb{E} X^2 = \infty$ olur. Güçlü yasa $S_n / n \to 3$ verir, ama örneklem varyansı bir değere yerleşmez. $30$ tohumuyla Go programı, $10^3$, $10^5$ ve $10^7$ değer için örneklem ortalamalarını $2.5544$, $2.9850$ ve $2.9903$, örneklem varyanslarını ise $14.23$, $477.32$ ve $811.45$ bulur. $S_n - 3n$ için doğru ölçek $n^{2/3}$'tür. $20$, $21$ ve $22$ tohumlarıyla program her $n$ için $(S_n - 3n)/n^{2/3}$ değerini $20\,000$ kez üretir. Sonuçların kantilleri şöyledir.

| | $\%1$ | $\%25$ | $\%50$ | $\%75$ | $\%99$ |
|:---|---:|---:|---:|---:|---:|
| $n = 10$ | $-3.5358$ | $-2.4264$ | $-1.4990$ | $0.0658$ | $22.0582$ |
| $n = 100$ | $-4.7912$ | $-2.7366$ | $-1.4438$ | $0.4360$ | $19.9822$ |
| $n = 1000$ | $-5.4414$ | $-2.9184$ | $-1.4082$ | $0.6672$ | $19.7718$ |
| limit | $-6.2206$ | $-3.0130$ | $-1.3225$ | $0.8885$ | $21.5053$ |

Dağılım simetrikten çok uzaktır: ortanca negatiftir ve sağ kuyruk uzundur. Son satır, sayısal ters çevirmeyle @exr:lind-one-sided-pareto alıştırmasındaki limit dağılımdan gelir. Çeyrekler ona doğru yavaş yavaş, yukarıdaki düzeltmenin $n^{-1/3}$ hızıyla ilerler. @fig:lind-pareto içindeki resim, $n = 1000$ için dağılımı ve örneklem varyansının büyümesini çizer.
:::

::: figure fig:lind-pareto {fig=p3-lind-pareto width=1.0 panels=2}
$\mathbb{P}(X > x) = x^{-3/2}$ olan Pareto dağılımı. (a) $n = 1000$ ve $20\,000$ örnek için $(S_n - 3n)/n^{2/3}$ histogramı ve kararlı limitin yoğunluğu (çizgi). (b) İlk $m$ değerin örneklem ortalaması (noktalar) ve örneklem varyansının $\log_{10}$ değeri (daireler), $\log_{10} m$ karşısında. Ortalama $3$'te yerleşir, varyans büyümeye devam eder.
:::

## Çekim bölgeleri ve sonsuz bölünebilir dağılımlar

Bağımsız ve $\mu$ dağılımlı $X_1, X_2, \ldots$ için $(X_1 + \cdots + X_n - b_n)/a_n \Rightarrow G$ olacak şekilde $a_n > 0$ ve $b_n$ varsa, $\mu$ dağılımı $G$ dağılımının **çekim bölgesi**ndedir (domain of attraction). @thm:chf-clt gereğince sonlu pozitif varyanslı her dağılım $N(0, 1)$'in çekim bölgesindedir. @thm:lind-stable gereğince $\alpha$ indeksli simetrik Pareto dağılımı, $\alpha$ indeksli simetrik kararlı dağılımın çekim bölgesindedir. Çekim bölgesi yalnızca kararlı dağılımların ve nokta kütlelerinin vardır, çünkü $(S_{kn} - b_{kn})/a_{kn}$ limiti aynı zamanda $k$ bağımsız bloğun toplamının da limitidir. Bir dağılım, kuyrukları $x^{-\alpha}$ mertebesindeyse, $\alpha < 2$ indeksli bir kararlı dağılımın çekim bölgesindedir. Buradaki “mertebe”, yavaş değişen bir çarpana izin veren kesin bir anlamdadır [@feller1971].

Her $n$ için $\mu$, aynı dağılıma sahip $n$ bağımsız değişkenin toplamının dağılımıysa $\mu$'ye **sonsuz bölünebilir dağılım** (infinitely divisible law) denir. Normal dağılımlar, Poisson dağılımları ve kararlı dağılımlar sonsuz bölünebilirdir: örneğin $e^{\lambda(e^{it} - 1)} = (e^{(\lambda/n)(e^{it} - 1)})^n$. $[-1, 1]$ üzerindeki düzgün dağılım sonsuz bölünebilir değildir, çünkü $\sin t / t$ karakteristik fonksiyonunun sıfırları vardır, oysa sonsuz bölünebilir bir dağılımın karakteristik fonksiyonu hiç sıfır almaz. Sonsuz bölünebilir dağılımlar $X_{n,1} + \cdots + X_{n,k_n} - b_n$ satır toplamlarının limitleridir ve bu tür her limit sonsuz bölünebilirdir. Burada her satırın terimleri bağımsızdır ve olasılıkta düzgün biçimde küçüktür, $b_n$ ise sabitlerdir. Terimlerin merkezlenmesi gerekmez ve varyanslarının toplamı $1$ olmak zorunda değildir. P1'deki, $\lambda/n$ parametreli $n$ Bernoulli değişkeninin toplamı için Poisson limiti bir örnektir. Lévy ve Khinchin hepsini betimlemiştir [@gnedenkokolmogorov1954]: karakteristik fonksiyon, aşağıdaki $\psi$ ile $e^{\psi(t)}$ biçimindedir:
$$ \psi(t) = i b t - \frac{\sigma^2 t^2}{2} + \int_{\mathbb{R} \setminus \{0\}} \big( e^{itx} - 1 - itx \mathbf{1}\{\lvert x \rvert \le 1\} \big) \, \nu(dx) , $$ {#eq:lind-levy-khinchin}
burada $b \in \mathbb{R}$, $\sigma^2 \ge 0$ ve $\nu$, $\int \min(1, x^2) \, \nu(dx) < \infty$ koşulunu sağlayan bir ölçüdür. Normal kısım $\sigma^2$'dir, $\nu$ ise sıçramaları betimler. $\alpha < 2$ indeksli simetrik kararlı dağılım için, @eq:lind-pareto-chf eşitliğinin de ima ettiği gibi, $\sigma^2 = 0$ ve $\nu(dx) = c \lvert x \rvert^{-\alpha - 1} dx$ olur. Bölüm 12'de artımları Poisson dağılımlı olan Poisson süreciyle karşılaşacağız ve P4 cildi, artımları sonsuz bölünebilir olan süreçleri ele alır.

::: check chk:lind-stable
1. @ex:lind-symmetric-pareto örneğinde $\alpha = 1$ için $S_n / n$ değişkeninin limit dağılımı nedir? $S_n / n$ hemen hemen kesin yakınsar mı?
2. Aynı $\alpha$ indeksli ve $c_1$, $c_2$ sabitli iki bağımsız simetrik kararlı değişkenin toplamının, $c_1 + c_2$ sabitli simetrik kararlı olduğunu gösterin.
3. Üstel dağılım sonsuz bölünebilir mi? $1/(1 - it)$ karakteristik fonksiyonunu kullanın.
:::

## P2'de Pearson testi ve Gauss modelleri {#sec:lind-link-p2 link=P2}

P2'de @def:lind-gaussian-vector içindeki $N(\mu, \Sigma)$ vektörü [[multivariate-normal-distribution|çok değişkenli normal dağılım]]dır ve $\Sigma$ onun [[covariance-matrix|kovaryans matrisi]]dir. @prop:lind-pearson, ki-kare [[goodness-of-fit-test|uyum iyiliği testi]]nin temelidir: $X^2$, $\chi^2(k - 1)$ dağılımının $\%95$ noktasını aştığında $p$ modeli $0.05$ düzeyinde reddedilir; zar için bu nokta $11.07$'dir. $\mathbb{R}^d$ içindeki [[delta-method|delta yöntemi]], @thm:lind-multivariate ile bir Taylor açılımını birleştirir ve [[linear-regression-model|doğrusal regresyon modeli]] Gauss vektörlerini ve @prop:lind-pearson içindeki izdüşümleri kullanır.

---
title: Seyreltme, süperpozisyon ve denetim paradoksu
source: content/P3-probability-theory/12-markov-processes/05-mkv-poisson-operations.md
source_hash: "9717adf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Müşteriler $\lambda = 5$ oranıyla geliyor ve her biri bağımsız bir madenî parayla $0.3$ olasılıkla alışveriş yapıyor. Alışveriş yapanlar bir Poisson süreci oluşturur mu ve bize diğerleri hakkında bir şey söyler mi? Go fonksiyonu `ThinStats` bunu $[0, 1]$ üzerinde $10^5$ kez, $5$ tohumuyla çalıştırır. Alışveriş yapanların ortalama sayısı $1.4980$, varyansı $1.4991$; diğerlerinin ise $3.5013$ ve $3.5089$. İki sayının kovaryansı $-0.0081$'dir. Yani iki sayı da ortalamaları $1.5$ ve $3.5$ olan Poisson gibi görünüyor ve ikisi tek bir akıştan gelmelerine rağmen bağımsız görünüyor.

::: theorem thm:mkv-thinning (Seyreltme)
$(N_t)$, varış zamanları $T_1 < T_2 < \cdots$ olan, oranı $\lambda$ olan bir Poisson süreci olsun. $\xi_1, \xi_2, \ldots$ da $\mathbb{P}(\xi_n = 1) = p$ olan, $(N_t)$'den bağımsız, bağımsız madenî paralar olsun. $N^1_t$, $T_n \le t$ ve $\xi_n = 1$ olan $n$'leri saysın ve $N^2_t = N_t - N^1_t$ olsun. O zaman $N^1$ ve $N^2$, oranları $p \lambda$ ve $(1 - p) \lambda$ olan bağımsız Poisson süreçleridir.
:::

::: proof
@def:mkv-poisson-process tanımının 1. maddesi iki süreç için de açıktır. $0 = t_0 < t_1 < \cdots < t_k$ seçelim ve $\Delta_j = t_j - t_{j-1}$ olsun. $N$'nin $k$ aralıktaki artışları bağımsızdır ve dağılımları $\operatorname{Poisson}(\lambda \Delta_j)$'dir. Bu sayılar $n_1, \ldots, n_k$ verildiğinde, $k$ aralıktaki varışların madenî paraları $(\xi_n)$ dizisinin ayrık blokları olur. Bu yüzden aralıklardaki alışveriş yapanların sayıları bağımsızdır ve dağılımları $\operatorname{Bin}(n_j, p)$'dir. $q = 1 - p$ olmak üzere, her $j$ için aralıkların $N^1$'in $a_j$ varışını ve $N^2$'nin $b_j$ varışını içermesi olasılığı şudur:
$$ \prod_{j=1}^{k} e^{-\lambda \Delta_j} \frac{(\lambda \Delta_j)^{a_j + b_j}}{(a_j + b_j)!} \binom{a_j + b_j}{a_j} p^{a_j} q^{b_j} = \prod_{j=1}^{k} e^{-p \lambda \Delta_j} \frac{(p \lambda \Delta_j)^{a_j}}{a_j!} \cdot e^{-q \lambda \Delta_j} \frac{(q \lambda \Delta_j)^{b_j}}{b_j!} , $$
çünkü $e^{-\lambda \Delta_j} = e^{-p \lambda \Delta_j} e^{-q \lambda \Delta_j}$ olur. Yani $2k$ artış bağımsızdır ve dağılımları $\operatorname{Poisson}(p \lambda \Delta_j)$ ve $\operatorname{Poisson}(q \lambda \Delta_j)$'dir. Bu, $N^1$ ve $N^2$ için 2. ve 3. maddeleri ispatlar. İkilinin sonlu boyutlu dağılımları çarpımdır, bu yüzden iki süreç bağımsızdır.
:::

Buna **seyreltme** (thinning) denir. Madenî para yerine $p_1, \ldots, p_m$ olasılıklı $m$ renk alınırsa aynı hesap, oranları $p_i \lambda$ olan $m$ bağımsız Poisson süreci verir. Bu, boyama teoremidir [@kingman1993, Bölüm 5]. Ters işlem süreçleri birleştirir.

::: proposition prop:mkv-superposition (Süperpozisyon)
$N^1$ ve $N^2$, oranları $\lambda_1$ ve $\lambda_2$ olan bağımsız Poisson süreçleri olsun. O zaman $N = N^1 + N^2$, oranı $\lambda_1 + \lambda_2$ olan bir Poisson sürecidir. İlk varışı $\lambda_1 / (\lambda_1 + \lambda_2)$ olasılıkla $N^1$'den gelir.
:::

::: proof
$N^2$'nin her varış zamanının bir yoğunluğu vardır ve $N^1$'den bağımsızdır, bu yüzden $N^1$'in sayılabilir sonsuzluktaki varış zamanlarından birine $0$ olasılıkla denk gelir. Dolayısıyla hemen hemen kesin olarak $N$, $1$ büyüklüğünde sıçramalarla artar. $s < t$ için $N_t - N_s$, dağılımları $\operatorname{Poisson}(\lambda_1 (t - s))$ ve $\operatorname{Poisson}(\lambda_2 (t - s))$ olan bağımsız sayıların toplamıdır. Bağımsız $X \sim \operatorname{Poisson}(a)$ ve $Y \sim \operatorname{Poisson}(b)$ için binom teoremi şunu verir:
$$ \mathbb{P}(X + Y = k) = \sum_{j=0}^{k} e^{-a} \frac{a^j}{j!} e^{-b} \frac{b^{k-j}}{(k-j)!} = e^{-(a+b)} \frac{(a + b)^k}{k!} . $$
$N$'nin ayrık aralıklardaki artışları, $N^1$ ve $N^2$'nin bağımsız artışlarının ayrık gruplarının fonksiyonlarıdır, bu yüzden bağımsızdır. $N^1$ ve $N^2$'nin ilk varışları bağımsızdır ve dağılımları $\operatorname{Exp}(\lambda_1)$ ve $\operatorname{Exp}(\lambda_2)$'dir. İlkinin $N^1$'den olma olasılığı $\int_0^\infty \lambda_1 e^{-\lambda_1 s} e^{-\lambda_2 s} \, ds = \lambda_1 / (\lambda_1 + \lambda_2)$'dir.
:::

@fig:mkv-thinning her iki işlemi gösteriyor.

::: figure fig:mkv-thinning {fig=p3-mkv-thinning width=1.0 panels=2}
$[0, 4]$ üzerinde seyreltme ve süperpozisyon, numpy tohumu $5$ ile. (a) Üst satırda oranı $5$ olan bir sürecin varışları; her biri $0.3$ olasılıkla orta satıra, aksi hâlde alt satıra gönderiliyor. (b) Üst satırlarda oranları $1$ ve $2$ olan süreçler, alt satırda bunların birleşimi olan, oranı $3$ olan süreç.
:::

## Denetim paradoksu

Otobüsler oranı $1$ olan bir Poisson süreci olarak gelir, yani otobüsler arasındaki ortalama boşluk $1$'dir. Siz $t = 10$ anında geliyorsunuz. Düştüğünüz boşluğun ortalama uzunluğu nedir? Go fonksiyonu `Inspection`, $6$ tohumuyla $10^5$ süreç çalıştırır. İlk boşluğun ortalaması $1.0004$'tür, ama $10$ anını kapsayan boşluğun ortalaması $2.0028$'dir. Uzun bir boşluğun sabit bir anı kapsaması kısa bir boşluğa göre daha olasıdır, bu yüzden gördüğünüz boşluk uzun olanlara doğru yanlıdır.

::: proposition prop:mkv-inspection (Denetim paradoksu)
$(N_t)$, oranı $\lambda$ olan bir Poisson süreci olsun, $t > 0$ sabit olsun ve $L_t = T_{N_t + 1} - T_{N_t}$, $t$'yi kapsayan boşluğun uzunluğu olsun. O zaman $L_t = A_t + R_t$ olur; burada $A_t = t - T_{N_t}$ ve $R_t = T_{N_t + 1} - t$'dir ve

1. $R_t \sim \operatorname{Exp}(\lambda)$, $A_t$'den bağımsızdır ve $A_t$'nin dağılımı, $E \sim \operatorname{Exp}(\lambda)$ için $\min(E, t)$'nin dağılımıdır;
2. $\mathbb{E}[L_t] = (2 - e^{-\lambda t}) / \lambda$'dır;
3. $[0, t]$ üzerinde $L_t$'nin dağılımının yoğunluğu, dağılımı $\operatorname{Exp}(\lambda)$ olan iki bağımsız değişkenin toplamının yoğunluğu olan $\lambda^2 x e^{-\lambda x}$'tir.
:::

::: proof
$R_t$ zamanı, kaydırılmış $N_{t+u} - N_t$ sürecinin ilk varışıdır. @thm:mkv-poisson-increments gereğince dağılımı $\operatorname{Exp}(\lambda)$'dir ve $\mathcal{F}_t$'den bağımsızdır; $A_t$ ise $\mathcal{F}_t$ için ölçülebilirdir. $0 \le a < t$ için $A_t > a$, $(t - a, t]$ içinde varış olmaması demektir, bu yüzden $\mathbb{P}(A_t > a) = e^{-\lambda a}$ olur; $A_t \le t$ ise her zaman geçerlidir. Bu, $\min(E, t)$'nin dağılımıdır ve 1. madde ispatlanmıştır. 2. madde, $\mathbb{E}[\min(E, t)] = \int_0^t e^{-\lambda a} \, da = (1 - e^{-\lambda t}) / \lambda$ eşitliğinden çıkar. 3. madde için $E$'yi $R_t$'den bağımsız alın. $x \le t$ için $\{\min(E, t) + R_t \le x\}$ olayı $E < t$ olmasını gerektirir, bu yüzden sıfır ölçülü bir küme farkıyla $\{E + R_t \le x\}$ olayına eşittir. Böylece $L_t$ ve $E + R_t$'nin $[0, t]$ üzerinde aynı dağılım fonksiyonu vardır ve iki üstel yoğunluğun evrişimi $\lambda^2 x e^{-\lambda x}$'tir; bu, $\operatorname{Gamma}(2, \lambda)$'nın yoğunluğudur (P1, @def:gamma-law).
:::

$\lambda = 1$ ve $t = 10$ için 2. madde $2 - e^{-10} = 1.99995$ verir; simülasyondaki değer $2.0028$'dir. @fig:mkv-inspection boşluğu ve dağılımını gösteriyor.

::: figure fig:mkv-inspection {fig=p3-mkv-inspection width=1.0 panels=2}
Oranı $1$ olan bir süreç için denetim paradoksu. (a) $[0, 20]$ üzerinde, numpy tohumu $15$ ile üretilen bir sürecin varışları; $t = 10$'u kapsayan boşluk işaretli. (b) numpy tohumu $6$ ile $100\,000$ çalıştırmada kapsayan boşluğun uzunluğu, genişliği $0.25$ olan kutularla, $x e^{-x}$ yoğunluğuna karşı. Kesikli $e^{-x}$ yoğunluğu, tipik bir boşluğun dağılımıdır.
:::

::: check chk:mkv-poisson-operations
1. Aramalar saatte $4$ oranıyla geliyor ve her biri $\frac14$ olasılıkla uzun. İki saatte hiç uzun arama olmaması olasılığını bulun.
2. @prop:mkv-superposition içinde $N_1 = 5$ verildiğinde $N^1_1$'in dağılımı nedir?
3. $x > t$ için $\mathbb{P}(L_t > x) = (1 + \lambda t) e^{-\lambda x}$ olduğunu gösterin. Bu değer, @prop:mkv-inspection içindeki 3. maddedeki yoğunluğun $(1 + \lambda x) e^{-\lambda x}$ kuyruğundan neden küçüktür?
:::

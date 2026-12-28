---
title: Çözümler
source: content/P7-mathematical-statistics/09-multiple-testing/solutions.md
source_hash: "5592ef77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mltp-opening
1. $1 - 0.95^m > 0.5$ olmalıdır, dolayısıyla $m > \frac{\ln 0.5}{\ln 0.95} = 13.51$'dir. $14$ testten başlayarak.
2. Hepsi. Bir sonuç çıktığında pay $1$'dir.
3. $p_i \le \frac{0.05}{1000} = 0.00005$ olanları.
:::

::: answer chk:mltp-closed
1. $1$'i içeren kümeler $\{2, 3, 4\}$'ün alt kümeleriyle verilir. Demek ki $2^3 = 8$ test reddetmelidir.
2. Hiçbir dağılım iki hipotezi birden sağlamaz, dolayısıyla kesişimin testi her zaman reddedebilir. O zaman kapanış her $H_i$'yi, ancak ve ancak $\alpha$ düzeyindeki kendi testi reddediyorsa reddeder. İkinci test burada hiçbir şeye mal olmaz.
3. $I$'nın en küçük indisi $l$ ile $\min_{i \in I} p_i = p_l$ iddiası için.
:::

::: answer chk:mltp-simes
1. Küçük değerin en çok $\frac{\alpha}{2}$ olduğu bölgenin alanı $1 - (1 - \frac{\alpha}{2})^2 = \alpha - \frac{\alpha^2}{4}$'tür. İki değerin de $(\frac{\alpha}{2}, \alpha]$'da olduğu kare $\frac{\alpha^2}{4}$ ekler. Toplam, teoremdeki gibi $\alpha$'dır.
2. Bonferroni testi reddetmez: $0.012 > \frac{0.05}{6} = 0.0083$'tür. Simes testi reddeder: $k = 3$ için $0.024 \le \frac{3 \cdot 0.05}{6} = 0.025$'tir.
3. O zaman $p_{(1)} = p_{(2)} = U$'dur ve olay $U \le \frac{\alpha}{2}$ ya da $U \le \alpha$ olduğunu söyler. Olasılığı $\alpha$'dır.
:::

::: answer chk:mltp-bh
1. $k = 3$ için $0.04 \le 0.05$'tir, dolayısıyla kural üçünü de reddeder. Holm yöntemi yalnızca birincisini reddeder, çünkü $0.03 > 0.025$'tir.
2. Oran, birçok çalışma üzerinden bir ortalamadır. Bu çalışmada $40$ sonucun dörtten çoğu yanlış olabilir.
3. $\mathbf{1}\{p_i \le \frac{q R_i}{m}\}$'nin $R_i$ verildiğinde ortalamasını hesaplamak için. $R_i$ sayısı yalnızca öteki p-değerlerine bağlıdır.
:::

::: answer chk:mltp-dependence
1. Evet. $p_i = u$ verildiğinde bütün değerler $u$'dur, dolayısıyla $h(u)$, $(u, \ldots, u) \in D$ ise $1$, değilse $0$'dır. Bu, artan bir $D$ için azalmayandır. Kural $U \le q$ ise bütün hipotezleri reddeder, değilse hiçbirini reddetmez. Demek ki oran $q$'dur.
2. Burada $s_3 = \frac{11}{6}$'dır ve sayılar $\frac{0.05 k}{3 s_3}$, yani $0.0091$, $0.0182$ ve $0.0273$'tür.
3. $p_i$ p-değeri $X_i$'nin monoton bir fonksiyonu değildir. $p_i$ verilirse $X_i$, iki $\pm x$ değerinden biridir. Ayrıca p-değerlerinin artan bir kümesi, $X$'in değerlerinin monoton bir kümesi değildir.
:::

::: answer chk:mltp-storey
1. Burada $\hat\pi = \frac{1 + m}{m (1 - \lambda)}$'dır, dolayısıyla düzey $\frac{q \, m (1 - \lambda)}{m + 1}$'dir. Bu, $q$'dan küçüktür.
2. $0.05 \cdot (1 - \frac12) = 0.025$'tir.
3. $0$'a yakın $\lambda$ için neredeyse bütün p-değerleri, yanlış hipotezlerinkiler de, $\lambda$'nın üstündedir. Kestirim $\frac{m + 1}{m}$'ye yakındır ve hiçbir şey kazanılmaz. $1$'e yakın $\lambda$ için $\lambda$'nın üstünde az sayıda p-değeri vardır, dolayısıyla kestirimin saçılımı büyüktür ve eklenen $\frac{1}{m (1 - \lambda)}$ terimi büyüktür.
:::

::: answer chk:mltp-two-groups
1. Bayes teoremi gereğince $Q(z) = \frac{\pi_0 (1 - F_0(z))}{P(T_i \ge z)}$'dir ve payda en çok $1$'dir.
2. $\frac{0.95 \, f_0(3)}{0.95 \, f_0(3) + 0.05 \, f_1(3)} = 0.174$'tür.
3. $E V = E \sum_i \delta_i \, \ell(T_i) \le 0.2 \, E \sum_i \delta_i = 0.2 \, E R$'dir. $q = 0.2$ için en iyi kural bu değildir: @thm:mltp-local-fdr gereğince o kuralın yerel orandaki kesim noktası $c > 0.2$'dir.
:::

::: answer chk:mltp-sparse
1. $a = \sqrt{2 \ln 10^6} = 5.257$'dir. Ortalama sayı $10^6 (1 - \Phi(5.257)) = 0.073$'tür.
2. $\rho(0.6) = 0.1$ ve $(1 - \sqrt{0.4})^2 = 0.135$'tir. Demek ki $0.1 < r < 0.135$.
3. Terim $\frac{11 - 12.5}{\sqrt{250 \cdot 0.05 \cdot 0.95}} = -0.435$'tir. Küçük p-değerleri beklenenden azdır, dolayısıyla bu kesim noktası bir etkinin işaretini vermez.
:::

::: answer chk:mltp-intervals
1. Burada $R = m$'dir, dolayısıyla düzey $1 - q$'dur.
2. Evet. Her zaman $R = k$'dir.
3. $\theta = 3$ için aralık $X < 1.04$ ya da $X > 4.96$ ise yanlıştır. $X < 1.04$ değerleri neredeyse hiç bildirilmez. Demek ki seçimle hataların yaklaşık yarısı, ama bütün aralıkların yalnızca $\%15$'i kaybolur.
:::

::: answer chk:mltp-computing
1. Çarpımlar $3 \cdot 0.01 = 0.03$, $\frac32 \cdot 0.03 = 0.045$ ve $0.04$'tür. Sağdan alınan minimum $0.03$, $0.04$, $0.04$ verir.
2. Çarpımlar $\frac{15}{6} \cdot 0.0278 = 0.0695$ ve $\frac{15}{7} \cdot 0.0298 = 0.0639$'dur. $k = 6$ için düzeltilmiş değer, bütün $k \ge 6$'lar üzerinden minimumdur, dolayısıyla o da $0.0639$'dur.
3. Teorem $P(V \ge 1)$'i değil, $\frac{V}{\max(R, 1)}$'in ortalamasını sınırlar. İkisi yalnızca pay her zaman $0$ ya da $1$ ise, örneğin bütün hipotezler doğruysa eşittir.
:::

## Alıştırmalar

::: solution exr:mltp-by-hand
- Bonferroni: kesim noktası $\frac{0.05}{6} = 0.0083$'tür. $0.002$ ile bir hipotez.
- Holm: $0.002 \le 0.0083$, ama $0.011 > \frac{0.05}{5} = 0.01$'dir. Bir.
- Hochberg: sayılar $0.0083$, $0.01$, $0.0125$, $0.0167$, $0.025$, $0.05$'tir. Yukarıdan başlayarak: $0.6 > 0.05$, $0.030 > 0.025$, $0.021 > 0.0167$ ve $0.012 \le 0.0125$. Üç.
- Benjamini-Hochberg: sayılar $0.0083 k$'dir. $0.6 > 0.05$ ve $0.030 \le 0.0417$ olduğundan beş hipotez reddeder.
- Benjamini-Yekutieli: $s_6 = 2.45$'tir ve sayılar $0.0034 k$, yani $0.0034$, $0.0068$, $0.0102$, $0.0136$, $0.0170$, $0.0204$'tür. Yalnızca $0.002$ en çok kendi sayısı kadardır, çünkü $0.011$, $0.012$, $0.021$, $0.030$ ve $0.6$ kendi sayılarının üstündedir. Bir.
:::

::: solution exr:mltp-many-true
1. $1 - 0.95^m > 0.9$, $m > \frac{\ln 0.1}{\ln 0.95} = 44.89$ için geçerlidir. Demek ki $45$ testten başlayarak.
2. $(1 - \alpha')^{100} = 0.95$ olmalıdır, dolayısıyla $\alpha' = 1 - 0.95^{1/100} = 0.000513$'tür. Bonferroni'nin $0.0005$ sayısı biraz daha küçüktür ve bağımsızlığa ihtiyaç duymaz.
:::

::: solution exr:mltp-all-true
Reddedilen her hipotez doğrudur, dolayısıyla $V = R$'dir. $\frac{V}{\max(R, 1)}$ payı $R \ge 1$ için $1$, $R = 0$ için $0$'dır. Demek ki $\mathbf{1}\{V \ge 1\}$'e eşittir ve ortalaması $P(V \ge 1)$'dir.
:::

::: solution exr:mltp-coin
Kural reddederse $R = m$ ve $V = m_0$'dır. Demek ki yanlış keşif oranı $\frac{q \, m_0}{m}$'dir, @thm:mltp-bh teoremindekiyle aynıdır. Aile bazında hata oranı $m_0 \ge 1$ ise $q$, değilse $0$'dır. Demek ki yararsız bir kural iki oranı da denetleyebilir. Bir hata oranı hataları sınırlar, ama bir kuralın bir şey bulduğunu söylemez.
:::

::: solution exr:mltp-closure-simes
Testler şu koşullar altında reddeder:

- $\{i\}$: $p_i \le \alpha$;
- $\{1, 2\}$: $p_1 \le \frac{\alpha}{2}$ ya da $p_2 \le \alpha$;
- $i = 1, 2$ için $\{i, 3\}$: $p_i \le \frac{\alpha}{2}$ ya da $p_3 \le \alpha$;
- $\{1, 2, 3\}$: $p_1 \le \frac{\alpha}{3}$ ya da $p_2 \le \frac{2 \alpha}{3}$ ya da $p_3 \le \alpha$.

$p_3 \le \alpha$ ise bütün testler reddeder ve kapanış üç hipotezin hepsini reddeder. $p_3 > \alpha$ olsun. O zaman $H_3$ reddedilmez. $H_2$ için $\{2, 3\}$ kümesi $p_2 \le \frac{\alpha}{2}$ gerektirir ve o zaman öteki üç test de reddeder. Demek ki $H_2$ ancak ve ancak $p_2 \le \frac{\alpha}{2}$ ise reddedilir. $H_1$ için $\{1, 3\}$ kümesi $p_1 \le \frac{\alpha}{2}$ gerektirir ve o zaman $\{1\}$ ve $\{1, 2\}$ reddeder. Demek ki $H_1$ ancak ve ancak $p_1 \le \frac{\alpha}{2}$ ise ve ayrıca $p_1 \le \frac{\alpha}{3}$ ya da $p_2 \le \frac{2 \alpha}{3}$ ise reddedilir.

Hochberg yöntemi $p_3 \le \alpha$ için üçünü de reddeder, değilse $p_2 \le \frac{\alpha}{2}$ için $H_1$ ve $H_2$'yi, o da değilse $p_1 \le \frac{\alpha}{3}$ için $H_1$'i reddeder. Demek ki kapanış, Hochberg yönteminin reddettiği her şeyi reddeder. Ancak ve ancak şu durumda daha çoğunu, yani $H_1$'i de reddeder:
$$ \frac{\alpha}{3} < p_1 \le \frac{\alpha}{2} < p_2 \le \frac{2 \alpha}{3} \quad \text{ve} \quad p_3 > \alpha . $$
:::

::: solution exr:mltp-opposite
İki hipotez de doğrudur, dolayısıyla @exr:mltp-all-true gereğince oran, ret olasılığıdır. Kural, küçük değer en çok $\frac{q}{2}$ ise ya da büyük değer en çok $q$ ise reddeder.

Küçük değer, $p_1 \le \frac{q}{2}$ için ve $p_1 \ge 1 - \frac{q}{2}$ için en çok $\frac{q}{2}$'dir; bunun olasılığı $q$'dur. Büyük değer, $1 - q \le p_1 \le q$ için en çok $q$'dur. Bu, $q \ge \frac12$ için mümkündür ve olasılığı $2 q - 1$'dir. $1 - q > \frac{q}{2}$ olduğu sürece, yani $q < \frac23$ için, iki olayın ortak bir $p_1$ değeri yoktur. $q \ge \frac23$ için $[0, 1]$'i kaplarlar. Demek ki oran şudur:
$$ \begin{cases} q & \text{şunun için: } q \le \frac12 , \\ 3 q - 1 & \text{şunun için: } \frac12 \le q \le \frac23 , \\ 1 & \text{şunun için: } q \ge \frac23 . \end{cases} $$

Bu oran $q$'ya bölünürse önce $1$, sonra $3 - \frac1q$, sonra $\frac1q$ çıkar. Çıkan sayı $q = \frac23$'te en büyüktür ve orada değeri $\frac32$'dir. Bu $s_2$'dir, dolayısıyla @prop:mltp-simes-worst önermesindeki $\alpha s_2$ sınırına $\alpha = \frac23$ için ulaşılır.
:::

::: solution exr:mltp-two-tests
$\mu = 0$ için iki hipotez de doğrudur ve $p_1 = p_2$ düzgün dağılımlıdır. Kural $p_1 \le q$ için ikisini de reddeder, değilse hiçbirini reddetmez. Demek ki pay $q$ olasılıkla $1$, değilse $0$'dır ve oran $q$'dur.

$\mu > 0$ için yalnızca $H_1$ doğrudur ve $p_2 < p_1$'dir. $p_1 \le q$ ise ikisi de reddedilir ve pay $\frac12$'dir. $p_1 > q$ ise en çok $H_2$ reddedilir ve pay $0$'dır. Demek ki pay $q$ olasılıkla $\frac12$, değilse $0$'dır ve oran $\frac{q}{2} = \frac{q m_0}{m}$'dir. Dağılım her $\mu > 0$ için aynıdır ve $\mu \downarrow 0$ iken $\mu = 0$ için olan dağılıma gitmez.
:::

::: solution exr:mltp-storey-bias
Geçerli bir p-değeri için $P(p_i > \lambda) \ge 1 - \lambda$'dır. Demek ki $\lambda$'nın üstündeki p-değerlerinin ortalama sayısı en az $m_0 (1 - \lambda)$'dır ve şu sağlanır:
$$ E \hat\pi \ge \frac{1 + m_0 (1 - \lambda)}{m (1 - \lambda)} = \frac{m_0}{m} + \frac{1}{m (1 - \lambda)} > \frac{m_0}{m} . $$
İkinci durumda ortalama sayı tam olarak $m_0 (1 - \lambda) + (m - m_0) \, \varepsilon$'dur. Fark şudur:
$$ E \hat\pi - \frac{m_0}{m} = \frac{1 + (m - m_0) \, \varepsilon}{m (1 - \lambda)} . $$
Bu fark, eklenen $1$'den ve büyük p-değerli yanlış hipotezlerden gelir.
:::

::: solution exr:mltp-largest
Aralık $0$'ı ancak ve ancak en büyük kestirim $[-1.96, 1.96]$'da ise içerir. Bunun olasılığı $0.975^{20} - 0.025^{20} = 0.603$'tür, $0.95$'in çok altındadır.

Kural her zaman tek bir parametre seçer, dolayısıyla basittir ve $R = 1$'dir. Aralığın düzeyi $1 - \frac{0.05}{20} = 0.9975$, yarı genişliği $z_{0.00125} = 3.023$'tür. $0$'ı $0.99875^{20} - 0.00125^{20} = 0.975$ olasılıkla içerir. Demek ki yanlış kapsama oranı $0.025$'tir, $q = 0.05$'in altındadır. En büyük kestirim için alt uçtaki hatalar neredeyse hiç ortaya çıkmaz.
:::

::: solution exr:mltp-window
Penceredeki doğru hipotezlerin ortalama sayısı en çok $10\,000 \cdot P(2.9 \le Z \le 3.1) = 8.98$'dir. Demek ki kestirim $\frac{8.98}{48} = 0.187$'dir. İhtiyatlıdır, çünkü $10\,000$ hipotezin hepsini doğru sayar, yani $\pi_0 \le 1$'i kullanır.

Modelde $\ell(3) = 0.174$'tür. $0.95$ çarpanı $0.187$'yi $0.178$'e dönüştürür. Farkın geri kalanı, modelin ortalamasının $48.4$ olduğu $48$ sayısından ve pencerenin genişliğinden gelir.
:::

::: solution exr:mltp-normal-simes
*Denetim.* $m_0 \ge 1$ olsun. $(X_i)_{i \in I_0}$ vektörü normaldir, varyansları $1$'dir ve kovaryansları negatif değildir. Yalnızca bu $m_0$ hipoteze bakarız; hepsi doğrudur. p-değerleri geçerlidir, çünkü $\mu_i \le 0$ şunu verir:
$$ P(p_i \le t) = P(X_i \ge z_t) = 1 - \Phi(z_t - \mu_i) \le t . $$
@prop:mltp-gaussian-prds gereğince bunların pozitif regresyon bağımlılığı vardır. $m_0$ hipotez ve $q = \alpha$ düzeyi için @thm:mltp-prds gereğince @alg:mltp-bh yönteminin oranı en çok $\alpha$'dır. Bütün hipotezler doğrudur, dolayısıyla bu oran, algoritmanın bir şey reddetme olasılığıdır (@exr:mltp-all-true). Bu, ancak ve ancak bir $j$ için $p^0_{(j)} \le \frac{j \alpha}{m_0}$ ise olur. Demek ki @eq:mltp-simes-true sağlanır ve @prop:mltp-hochberg denetimi verir.

*Başarısızlık.* $m = 2$, $\mu = 0$ ve $\Sigma_{12} = -1$ olsun, dolayısıyla $X_2 = -X_1$ ve $p_2 = 1 - p_1$'dir. $m = 2$ için Hochberg'in $\frac{\alpha}{2}$ ve $\alpha$ kritik sayıları, $q = \alpha$ ile @alg:mltp-bh yöntemininkilerdir. @exr:mltp-opposite gereğince aile bazında hata oranı $\frac12 < \alpha < \frac23$ için $3 \alpha - 1$'dir ve bu $\alpha$'dan büyüktür.

Olağan bir düzeyde de başarısız olabilir. Genel olarak, $\mu = 0$ için ret olasılığı şudur:
$$ \alpha - P \big( p_1, p_2 \le \tfrac{\alpha}{2} \big) + P \big( \tfrac{\alpha}{2} < p_1, p_2 \le \alpha \big) . $$
$\Sigma_{12} = -0.5$ ve $\alpha = 0.05$ için iki olasılık, sayısal integrasyonla, $0.0000046$ ve $0.0000302$'dir. Demek ki oran $0.05$'in üstündedir, ama yalnızca $0.00003$ kadar.
:::

::: solution exr:mltp-best-cut
*Madde 1.* p-değerleri bağımsızdır ve dağılım fonksiyonları şudur:
$$ G(t) = \pi_0 t + (1 - \pi_0) \, G_1(t) , \qquad G_1(t) = 1 - \Phi(z_t - \mu) . $$
$0 < t < 1$ için $G_1$'in türevi $\exp(\mu z_t - \frac{\mu^2}{2})$'dir. $\infty$'dan $0$'a kesin azalır. Demek ki $G$ kesin içbükeydir ve $G(0) = 0$'dır. Buradan $\frac{G(t)}{t}$ süreklidir ve $0$'daki $\infty$'dan $G(1) = 1$'e kesin azalandır. $\frac1q > 1$ olduğundan, $\frac{t^*}{G(t^*)} = q$ olan tam olarak bir $t^* \in (0, 1)$ vardır. Ayrıca $0 < t < t^*$ için $t < q G(t)$ ve $t > t^*$ için $t > q G(t)$'dir.

$N(t)$, en çok $t$ olan p-değerlerinin sayısı ve $G_m(t) = \frac1m \max(N(t), 1)$ olsun. $T_m = \frac{q}{m} \max(R, 1)$ kesim noktası olsun. $T_m$'nin, $t \le q G_m(t)$ olan en büyük $t \in [0, 1]$ olduğunu iddia ediyoruz.

- $t = T_m$'de bu geçerlidir, çünkü $N(T_m) \ge R$'dir.
- $t \le q G_m(t)$ ve $n = N(t)$ olsun. $n = 0$ ise $t \le \frac{q}{m} \le T_m$'dir. $n \ge 1$ ise $p_{(n)} \le t \le \frac{q n}{m}$'dir. Demek ki $n \le R$ ve $t \le \frac{q R}{m} \le T_m$'dir.

@thm:desc-glivenko-cantelli gereğince ve $0 \le G_m - \frac{N}{m} \le \frac1m$ olduğundan, hemen hemen kesin olarak $\sup_t \lvert G_m(t) - G(t) \rvert \to 0$ olur. $0 < \delta < \min(t^*, 1 - t^*)$ olsun. Sürekli $t - q G(t)$ fonksiyonu $[t^* + \delta, 1]$ üzerinde pozitiftir, dolayısıyla orada pozitif bir minimumu vardır. Buradan, büyük $m$ için hiçbir $t \ge t^* + \delta$ sayısı $t \le q G_m(t)$ koşulunu sağlamaz ve $T_m < t^* + \delta$'dır. $t = t^* - \delta$'da $t < q G(t)$'dir, dolayısıyla büyük $m$ için $t < q G_m(t)$ ve $T_m \ge t^* - \delta$'dır. $\delta$ keyfî olduğundan hemen hemen kesin olarak $T_m \to t^*$ olur.

*Madde 2.* “$p_i \le t$ ise reddedin” kuralı için $E V = m \pi_0 t$ ve $E R = m G(t)$'dir. $t = t^*$ için marjinal oran $\pi_0 \cdot \frac{t^*}{G(t^*)} = \pi_0 q$'dur.

Yerel oran şudur:
$$ \ell(x) = \Big( 1 + \frac{1 - \pi_0}{\pi_0} \, e^{\mu x - \mu^2 / 2} \Big)^{-1} . $$
Süreklidir ve $x$'e göre $1$'den $0$'a kesin azalandır. Demek ki $P(\ell(T_1) < \pi_0 q) > 0$'dır ve $0 < \pi_0 q < \pi_0$ olduğundan @thm:mltp-local-fdr, $q$ yerine $\pi_0 q$ ile geçerlidir. Oradaki en iyi kural $\ell(T_i) < c$ için reddeder. $\ell(T_i) = c$ olayının olasılığı $0$'dır. $c < 1$ ise kural bir $t \in (0, 1)$ ile $p_i < t$ için reddeder. $c = 1$ ise her şeyi reddeder, bu $t = 1$ durumudur. Marjinal oranı $\pi_0 \frac{t}{G(t)} = \pi_0 q$'dur. Ama $\frac{t}{G(t)}$ kesin artandır, dolayısıyla $t = t^*$'dır. Olasılığı $0$ olan bir olay farkıyla en iyi kural bizim kuralımızdır.

@ex:mltp-two-groups içinde $q = 0.05$ ile $t^* = 0.0013$ kesim noktası $T_i \ge 3.011$'e karşılık gelir. $10\,000$ hipotezden ortalama olarak $260$ tanesini reddeder ve bunların $12.4$'ü doğrudur. Bu, $0.0475 = 0.95 \cdot 0.05$ payıdır.
:::

::: solution exr:mltp-dense
*Madde 1.* $a = a_m$ ve $c = c_m$ yazalım, dolayısıyla $\Phi(c_m)^m = 1 - \alpha$'dır. (Alıştırmadaki $c$ sayısı burada yalnızca $a_m \to 0$ içinde ortaya çıkar.) O zaman $\Phi(c_m) \to 1$ olur, dolayısıyla $c_m \to \infty$'dur. $m \ln \Phi(c_m) = \ln(1 - \alpha)$'dan ve $x \to 0$ için $\frac{\ln(1 - x)}{-x} \to 1$ olmasından şunu elde ederiz:
$$ m \, (1 - \Phi(c_m)) \to - \ln(1 - \alpha) . $$
@prop:mltp-max-test önermesinin ispatındaki gibi, büyük $m$ için $c_m \le \sqrt{2 \ln m}$'dir. Demek ki $a_m c_m \to 0$ olur.

Güç $1 - \Phi(c_m - a_m)^m$'dir. $\frac{1 - \Phi(c_m - a_m)}{1 - \Phi(c_m)} \to 1$ olduğunu gösteririz. Bu oran en az $1$'dir. Üst sınır için $\varphi_0$, $N(0, 1)$'in yoğunluğu olsun. $N(a, 1)$'in yoğunluğu $\varphi_0(y) \, e^{a y - a^2/2}$'dir, dolayısıyla şu sağlanır:
$$ \begin{aligned} 1 - \Phi(c - a) &= \int_c^{2c} \varphi_0(y) \, e^{a y - a^2 / 2} \, dy + 1 - \Phi(2 c - a) \\ &\le e^{2 a c} \, (1 - \Phi(c)) + 1 - \Phi(2 c - a) . \end{aligned} $$
$h \ge 0$ ve $y \ge c$ için $\varphi_0(y + h) \le e^{-c h} \varphi_0(y)$'dir, dolayısıyla $1 - \Phi(c + h) \le e^{-c h} (1 - \Phi(c))$'dir. Büyük $m$ için $c - a \ge \frac{c}{2}$'dir, dolayısıyla $h = \frac{c}{2}$ ile son terim en çok $e^{-c^2 / 2} (1 - \Phi(c))$'dir. Buradan oran en çok $e^{2 a c} + e^{-c^2/2} \to 1$'dir.

Demek ki $m (1 - \Phi(c_m - a_m)) \to - \ln (1 - \alpha)$ olur. Bu yüzden $\Phi(c_m - a_m)^m \to 1 - \alpha$'dır ve güç $\alpha$'ya gider.

*Madde 2.* Bağımsız standart normal $Z_i$'lerle $X_i = Z_i + a_m$ yazalım. $H_1$ altında $m a_m^2 = c \sqrt m$'dir, dolayısıyla şu sağlanır:
$$ \frac{\sum X_i^2 - m}{\sqrt{2 m}} = \frac{\sum (Z_i^2 - 1)}{\sqrt{2 m}} + \frac{2 a_m \sum Z_i}{\sqrt{2 m}} + \frac{c}{\sqrt 2} . $$
$Z_i^2$'lerin ortalaması $1$, varyansı $2$'dir. @thm:chf-clt gereğince ilk terim dağılımda $N(0, 1)$'e yakınsar. İkinci terimin ortalaması $0$, varyansı $2 a_m^2 \to 0$'dır, dolayısıyla olasılıkta $0$'a gider (@thm:chebyshev-inequality). @thm:wconv-slutsky gereğince sol taraf, $Z \sim N(0, 1)$ ile, dağılımda $Z + \frac{c}{\sqrt 2}$'ye yakınsar. Test, sol taraf $z_\alpha$'nın üstündeyse reddeder. Demek ki güç şuna gider:
$$ P \Big( Z > z_\alpha - \frac{c}{\sqrt 2} \Big) = \Phi \Big( \frac{c}{\sqrt 2} - z_\alpha \Big) . $$
$H_0$ altında son iki terim yoktur ve büyüklük $P(Z > z_\alpha) = \alpha$'ya gider.

$\alpha = 0.05$ ve $c = 3$ için limit $0.683$'tür. Her etki maksimum için fazla küçüktür, ama birlikte görülebilirler.
:::

::: solution exr:mltp-criticism
$L = \ln m$ olsun. Boş indis kümesi üzerinden maksimum $0$'dır. $H_0$ durumu bütün kesim noktalarıyla birden, öteki durum tek bir iyi kesim noktasıyla ilgilidir.

*$H_0$ altında.* p-değerleri bağımsızdır ve düzgün dağılımlıdır. $0 \le t \le \frac12$ için
$$ Y(t) = \frac{N(t) - m t}{1 - t} = m - \frac{m - N(t)}{1 - t} , $$
olsun ve $\mathcal{F}_t$, bütün $\min(p_i, t)$'lerin ve bütün $\{p_i \le t\}$ olaylarının σ-cebiri olsun. $\mathcal{F}_t$ verildiğinde $t$'nin üstündeki her p-değeri $(t, 1)$ üzerinde düzgün dağılımlıdır. Bu yüzden $t < t'$ için $t'$'nün üstündekilerin ortalama sayısı $(m - N(t)) \frac{1 - t'}{1 - t}$'dir. Demek ki $Y$ bir martingaldir. İkinci momenti şudur:
$$ E \, Y(t)^2 = \frac{m t (1 - t)}{(1 - t)^2} = \frac{m t}{1 - t} . $$

$i$, @eq:mltp-criticism içinde bir indis ve $t = p_{(i)}$ olsun. O zaman $i \le N(t)$'dir ve $i$'nin terimi en çok şudur:
$$ \frac{N(t) - m t}{\sqrt{m t (1 - t)}} = \frac{\sqrt{1 - t} \; Y(t)}{\sqrt{m t}} \le \frac{\lvert Y(t) \rvert}{\sqrt{m t}} . $$
En çok $m \cdot \frac{1}{m L} = \frac1L$ olasılıkla bir p-değeri $\frac{1}{m L}$'nin altındadır. Değilse söz konusu bütün $t$ kesim noktaları $[\frac{1}{m L}, \frac12]$'dedir. Bu aralığı, $2 s = 2^{-k}$, $k = 1, \ldots, K$ olan $[s, 2s]$ bloklarıyla örteriz; burada $K$, $2^{-K - 1} \le \frac{1}{m L}$ olan en küçük sayıdır. O zaman $K \le 1 + \log_2(m L)$'dir ve bu, büyük $m$ için en çok $3 L$'dir.

Tek bir blok alın. Yukarıdaki sınır bir $t \in [s, 2 s]$ için $L$'den büyükse, bu $t$ için $\lvert Y(t) \rvert > L \sqrt{m s}$'dir. $Y^2$ süreci bir alt martingaldir. $[s, 2s]$ içindeki, $2 s$'yi içeren sonlu ızgaralar üzerinde @thm:mart-doob-maximal gereğince ve $Y$'nin sağdan sürekliliği gereğince, bunun olasılığı en çok şudur:
$$ \frac{E \, Y(2 s)^2}{L^2 m s} = \frac{2}{(1 - 2 s) L^2} \le \frac{4}{L^2} . $$
Hepsi birlikte $P_0(\mathrm{HC}^* > L) \le \frac1L + 3 L \cdot \frac{4}{L^2} = \frac{13}{L} \to 0$ verir.

*$H_1$ altında: tek bir kesim noktası.* $s = \min(4 r, 1)$, $v = \sqrt{2 s L}$ ve $t = 1 - \Phi(v) < \frac12$ olsun. Demek ki $N(t)$, $X_i \ge v$ olanların sayısıdır. $N(t) > m t$ olduğunu varsayın ve $i = N(t) \ge 1$ koyun. O zaman $0 < p_{(i)} \le t$'dir. $b > t$ için $x \mapsto \frac{b - x}{\sqrt{x (1 - x)}}$ fonksiyonu $(0, t]$ üzerinde azalandır. $b = \frac{i}{m}$ ile şunu elde ederiz:
$$ \mathrm{HC}^* \ge \frac{N(t) - m t}{\sqrt{m t (1 - t)}} \ge \frac{N(t) - m t}{\sqrt{m t}} . $$

*Büyüklükler.* Sabit $u > 0$ ve $x = \sqrt{2 u L}$ için, @prop:brown-gaussian-tail gereğince $1 - \Phi(x) \le \frac{\varphi_0(x)}{x}$'tir ve $[x, x + 1]$ aralığından $1 - \Phi(x) \ge \varphi_0(x + 1)$'dir. Burada $\varphi_0(x) = \frac{m^{-u}}{\sqrt{2 \pi}}$'dir ve $\frac{x}{L} \to 0$ olmak üzere $\varphi_0(x + 1) = \varphi_0(x) \, e^{-x - 1/2}$'dir. Demek ki
$$ 1 - \Phi(\sqrt{2 u L}) = m^{-u + o(1)} . $$
olur. Özellikle $t = m^{-s + o(1)}$'dir. $d = \max(\sqrt s - \sqrt r, 0)$ olsun ve şunu alalım:
$$ D = E_1 N(t) - m t = m^{1 - \beta} \big( \Phi(a - v) - t \big) , \qquad a - v = (\sqrt r - \sqrt s) \sqrt{2 L} . $$
$\Phi(a - v) - t = m^{-d^2 + o(1)}$ olduğunu iddia ediyoruz.

- $r < 1$ için $d > 0$'dır, dolayısıyla $\Phi(a - v) = m^{-d^2 + o(1)}$'dir. Ayrıca $d < \sqrt s$'dir, dolayısıyla $t$ daha küçük mertebededir.
- $r \ge 1$ için $s = 1$ ve $d = 0$'dır. O zaman $\Phi(a - v) \ge \frac12$'dir ve $t \to 0$ olur.

Demek ki $D = m^{A + o(1)}$ ve $\frac{D}{\sqrt{m t}} = m^{B + o(1)}$'dir; burada
$$ A = 1 - \beta - d^2 , \qquad 2 B = 1 - 2 \beta + s - 2 d^2 . $$

*İki üs de pozitiftir.* $\rho$ fonksiyonu artandır ve $\rho(\frac34) = \frac14$'tür.

- $r < \frac14$ olsun. O zaman $s = 4 r$ ve $d^2 = r$'dir. $\rho(\beta) < r < \frac14$'ten $\beta < \frac34$ elde ederiz, dolayısıyla $\rho(\beta) = \beta - \frac12$'dir. Buradan $2 B = 1 - 2 \beta + 2 r > 0$ ve $A = 1 - \beta - r > \frac14 - r > 0$'dır.
- $r \ge \frac14$ olsun. O zaman $s = 1$'dir ve $d = \max(1 - \sqrt r, 0)$ ile $B = A = 1 - \beta - d^2$'dir. Bu, ancak ve ancak $\sqrt r > 1 - \sqrt{1 - \beta}$ ise pozitiftir. $\beta > \frac34$ için bu, $r > \rho(\beta)$ varsayımıdır. $\beta < \frac34$ için sağ taraf $\frac12 \le \sqrt r$'den küçüktür. $\beta = \frac34$ için $\frac12$'dir ve varsayım $r > \frac14$'tür.

*Son.* $N(t)$ bağımsız göstergelerin bir toplamıdır, dolayısıyla varyansı en çok $m t + D$ ortalaması kadardır. $A > 0$ ve $B > 0$ olduğundan @thm:chebyshev-inequality şunu verir:
$$ P_1 \Big( N(t) - m t \le \frac D2 \Big) \le \frac{4 (m t + D)}{D^2} = \frac{4 m t}{D^2} + \frac4D \to 0 , $$
Değilse $\mathrm{HC}^* \ge \frac{D}{2 \sqrt{m t}} = m^{B + o(1)}$'dir ve bu, büyük $m$ için $L = \ln m$'den büyüktür. Demek ki test, $1$'e giden bir olasılıkla reddeder.
:::

::: solution exr:mltp-factor
$m \to \infty$ limitinde, bir kesim noktasına kadar olan p-değerlerinin payı yalnızca $Z$'nin bir fonksiyonudur. Program her $Z = z$ değeri için, $t$'nin bu payın $q$ katı olduğu en büyük $t$ kesim noktasını bulur, sonuçlar arasındaki doğru hipotezlerin payını alır ve $z$ üzerinden integral alır. `groups` değişkeni alıştırmanın üç grubunu, her birini kendi payı, $\mu_i$, $b_i$ ve hipotezlerinin doğruluğuyla birlikte tutar.

O zaman `LimitRate(groups, 0.01, 20)` $0.0116$ verir ve integralde yarısı kadar adımla çıkan sonuç bütün bu basamaklarda uyuşur. Demek ki büyük $m$ için oran, Kısım 9.5'teki gibi, $0.01$'in üstündedir.

$m = 1000$ için gruplarda $960$, $10$ ve $30$ test vardır. `SimulateFactor`, $20\,000$ çalışma ve $1$ tohumuyla, $0.0003$ standart hatasıyla $0.0100$ oranını verir. Demek ki $m = 1000$ için hiçbir aşım görülmez. Simülasyon, büyük $m$ hakkında olan teoremle çelişmez.
:::

::: solution exr:mltp-lean
`I₀` boşsa olay boştur. Değilse olay `φ I₀`'ın içindedir, çünkü koşul `I = I₀` için geçerlidir.

```lean
example {Ω ι : Type*} [MeasurableSpace Ω] (P : MeasureTheory.Measure Ω)
    (α : ENNReal) (I₀ : Finset ι) (φ : Finset ι → Set Ω)
    (h : I₀.Nonempty → P (φ I₀) ≤ α) :
    P {ω | ∃ i ∈ I₀, ∀ I : Finset ι, i ∈ I → ω ∈ φ I} ≤ α := by
  rcases I₀.eq_empty_or_nonempty with h₀ | h₀
  · simp [h₀]
  · refine (MeasureTheory.measure_mono ?_).trans (h h₀)
    rintro ω ⟨i, hi, hφ⟩
    exact hφ I₀ hi
```
:::

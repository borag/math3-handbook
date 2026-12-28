---
title: "Kestirilmiş parametrelerle Pearson istatistiği"
source: content/P7-mathematical-statistics/06-delta-method/07-dlth-pearson.md
source_hash: "a365f318"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pearson istatistiğinin beklenen sayımları kestirilmiş parametreler içeriyorsa her parametre bir serbestlik derecesine mal olur. Bu hangi kestirimler için doğrudur?

$m$ hücre vardır ve bir gözlem $j$ numaralı hücreye $\pi_j(\theta)$, $\theta \in \Theta \subseteq \mathbb{R}^k$, olasılığıyla düşer. $N_1, \ldots, N_m$, $n$ bağımsız gözlemin sayımları olsun. $\hat\theta$ kestirimi, hücrelerin olabilirliğinin, yani $\sum_j N_j \ln \pi_j(\theta)$'nın, bir maksimum noktasıdır. İki istatistik şunlardır:
$$ X_n^2 = \sum_{j=1}^m \frac{(N_j - n \pi_j(\hat\theta))^2}{n \pi_j(\hat\theta)} , \qquad G_n^2 = 2 \sum_{j=1}^m N_j \ln \frac{N_j}{n \pi_j(\hat\theta)} . $$ {#eq:dlth-pearson-statistic}

::: theorem thm:dlth-pearson (Kestirilmiş hücre olasılıkları) {lean="none: not in Mathlib"}
$\theta_0$ gerçek parametre ve $\Theta$'nın bir iç noktası olsun, bütün $\pi_j(\theta_0) > 0$ olsun ve $\theta \mapsto \pi(\theta) \in \mathbb{R}^m$, $\theta_0$ yakınında iki kez sürekli türevlenebilir olsun ve $\theta_0$'daki türevinin rankı $k$ olsun. $k < m - 1$ olsun.

1. Olasılıkta $\hat\theta \to \theta_0$ ise $X_n^2 \Rightarrow \chi^2_{m - 1 - k}$ ve $G_n^2 - X_n^2 = o_P(1)$ olur.
2. $\Theta$'daki bütün diziler için $\pi(\theta_j) \to \pi(\theta_0)$ olması $\theta_j \to \theta_0$ olmasını gerektiriyorsa her $\hat\theta$ maksimum noktası tutarlıdır.
:::

::: proof
*Madde 1.* Bir gözlem, bir hücrenin numarasıdır. $\pi = \pi(\theta_0)$ olsun, $\dot\pi$, $\theta_0$'daki $m \times k$ boyutlu türev olsun, $D$, $\pi_j$'lerin köşegen matrisi olsun ve $A = D^{-1/2} \dot\pi$ olsun. $\theta_0$'da $j$ numaralı hücre için skor, $\dot\pi$'nin $j$ numaralı satırının $\pi_j$'ye bölümüdür, dolayısıyla bilgi $A^{\mathsf T} A$'dır. $A$'nın rankı $k$ olduğundan bu tersinirdir. $\theta_0$ yakınında olasılıkları pozitif olan sonlu sayıda hücre vardır, dolayısıyla @cor:mzes-mle sonucunun koşullarındaki bütün sınırlar sağlanır. $Y_n = D^{-1/2} (N - n \pi)/\sqrt n$ olsun ve $u$, elemanları $\sqrt{\pi_j}$ olan vektör olsun. $m$ gösterge için merkezî limit teoremi $Y_n \Rightarrow N(0, \mathbf{1}_m - u u^{\mathsf T})$ verir. Olasılıkların toplamı $1$'dir, dolayısıyla $\dot\pi$'nin sütunlarının toplamı $0$'dır. Bu yüzden $A^{\mathsf T} u = 0$ ve $G_n s_{\theta_0} = A^{\mathsf T} Y_n$'dir. $\Pi = A (A^{\mathsf T} A)^{-1} A^{\mathsf T}$, $A$'nın görüntüsü üzerine izdüşüm olsun. $\hat\theta$ kestirimi tutarlıdır, dolayısıyla $1$'e giden bir olasılıkla bir iç noktadır ve orada ortalama skor $0$'dır. @eq:mzes-mle-law ve @thm:dlth-delta gereğince $\sqrt n \, D^{-1/2} ( \pi(\hat\theta) - \pi ) = \Pi Y_n + o_P(1)$'dir. Bunu $Y_n$'den çıkarırız:
$$ \tfrac{1}{\sqrt n} D^{-1/2} \big( N - n \pi(\hat\theta) \big) = (\mathbf{1}_m - \Pi) Y_n + o_P(1) . $$ {#eq:dlth-residuals}
$X_n^2$'de paydalar için $\pi_j(\hat\theta) \to \pi_j$ olur. Demek ki $X_n^2 = \lvert (\mathbf{1}_m - \Pi) Y_n \rvert^2 + o_P(1)$'dir. $Y_n$'nin limit dağılımı, standart normal bir $Z$ ile $(\mathbf{1}_m - u u^{\mathsf T}) Z$'nin dağılımıdır. $\Pi u = 0$ olduğundan $(\mathbf{1}_m - \Pi)(\mathbf{1}_m - u u^{\mathsf T}) = \mathbf{1}_m - \Pi - u u^{\mathsf T}$'dir. Bu matris simetrik ve idempotenttir, rankı $m - k - 1$'dir. Demek ki limit dağılımını @thm:nlm-idempotent-chi-squared verir.

$E_j = n \pi_j(\hat\theta)$ ve $N_j = E_j (1 + \delta_j)$ olsun. @eq:dlth-residuals gereğince $\delta_j = O_P(1/\sqrt n)$'dir. Şimdi $(1 + \delta) \ln(1 + \delta) = \delta + \frac12 \delta^2 + O(\delta^3)$ ve $\sum_j E_j \delta_j = 0$'dır. Demek ki $G_n^2 = \sum_j E_j \delta_j^2 + o_P(1) = X_n^2 + o_P(1)$ olur.

*Madde 2.* $p$ ve $q$ olasılıkları için $- \ln x \ge 2 (1 - \sqrt x)$ eşitsizliği şunu verir:
$$ \sum_j p_j \ln \frac{p_j}{q_j} \ge 2 - 2 \sum_j \sqrt{p_j q_j} = \sum_j \big( \sqrt{p_j} - \sqrt{q_j} \big)^2 . $$
$p = N/n$ olsun, dolayısıyla olasılıkta $p \to \pi$ olur. Bir $\hat\theta$ maksimum noktasında, $q = \pi(\hat\theta)$ için sol taraf, $q = \pi(\theta_0)$ için olan sol taraftan büyük değildir ve bu sonuncusu $0$'a gider. Demek ki olasılıkta $\pi(\hat\theta) \to \pi(\theta_0)$ olur ve varsayım gereğince $\hat\theta \to \theta_0$'dır.
:::

Bu, @prop:hyt-pearson-df önermesini koşullarıyla birlikte ispatlar. R. A. Fisher serbestlik derecesini istatistiğe 1922'de, olumsallık tabloları üzerine bir makalede getirdi [@fisher1922b].

*Bağımsızlık.* Bir tablonun $a$ satırı ve $b$ sütunu olsun ve $\pi_{ij} = \alpha_i \beta_j$ olsun; burada $\alpha_i$'ler ve $\beta_j$'ler pozitiftir ve toplamları $1$'dir. $k = (a - 1) + (b - 1)$ serbest parametre vardır. $\pi$'nin satır ve sütun toplamları bunları geri verir. Demek ki türevin rankı $k$'dir ve 2. maddedeki koşul sağlanır. Serbestlik derecesi, @prop:hyt-independence-test önermesindeki gibi, $ab - 1 - k = (a - 1)(b - 1)$'dir. $2 \times 2$ boyutlu bir tablo için bu $1$'dir (@fig:dlth-pearson-df).

::: figure fig:dlth-pearson-df {fig=p7-dlth-pearson-df width=0.85}
Aynı $0.4$ başarı olasılığına sahip, $20$'şer kişilik iki grup için $X^2$'nin kesin dağılım fonksiyonu (basamaklar) ve $\chi^2_1$'in (düz çizgi) ve $\chi^2_3$'ün (kesikli) dağılım fonksiyonları. Serbestlik derecesi $3$ olsaydı test neredeyse hiç reddetmezdi.
:::

::: example ex:dlth-horse (At tepmesinden ölümler)
Bortkiewicz, $10$ kolorduda $20$ yıl boyunca at tepmesinden ölümleri saydı [@bortkiewicz1898]. Bu, her biri bir kolordu ve bir yıl için olan $200$ rapor verir. $0$, $1$, $2$ ve en az $3$ ölümlü raporların sayısı $109$, $65$, $22$ ve $4$'tür (@ex:hyt-horse-fit). Poisson modelinde bu dört hücrenin olabilirliği en büyük değerini $\hat\lambda = 0.608$'de alır. Bu, $4 - 1 - 1 = 2$ serbestlik derecesiyle $X^2 = 0.324$'ü ve $0.850$ p-değerini verir. Verinin tamamının ortalaması $0.61$'dir ve burada da $X^2$, $0.324$'tür. Ama @thm:dlth-pearson bu ikinci kestirimi kapsamaz.
:::

Verinin tamamından elde edilen en çok olabilirlik kestirimi için Chernoff ve Lehmann, düzenlilik koşulları altında, şunun limit dağılımını buldu:
$$ \chi^2_{m - 1 - k} + \sum_{j=1}^k \lambda_j Z_j^2 , \qquad 0 \le \lambda_j < 1 , $$ {#eq:dlth-chernoff-lehmann}
burada terimler bağımsızdır ve $\lambda_j$ sayıları $\theta_0$'a bağlı olabilir [@chernofflehmann1954]. Bunu ispatsız ifade ediyoruz. Demek ki limit, $\chi^2_{m - 1 - k}$ ile $\chi^2_{m - 1}$ arasındadır. Birinci dağılımın kritik değeri fazla sık, ikincisininki fazla seyrek reddeder. At tepmeleri için p-değeri $0.851$ ile $0.956$ arasındadır, dolayısıyla fark önemli değildir.

::: check chk:dlth-pearson
1. Kestirimler hücrelerden geliyorsa, ortalaması ve varyansı bilinmeyen bir normal dağılımın $8$ hücreli testinin serbestlik derecesi kaçtır?
2. $\pi$'nin türevinin rankı neden $k$ olmalıdır? Yalnızca $\theta_1 + \theta_2$'ye bağlı olan bir $\pi$ düşünün.
3. $\hat\lambda = 0.608$ neden $0.61$'den biraz farklıdır?
:::

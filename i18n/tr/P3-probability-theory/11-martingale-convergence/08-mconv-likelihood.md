---
title: Olabilirlik oranları ve Kakutani teoremi
source: content/P3-probability-theory/11-martingale-convergence/08-mconv-likelihood.md
source_hash: "b1941d4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$, bir $\mathbb{P}$ dağılımı altında bağımsız standart normal olsun. İkinci bir $\mathbb{Q}$ dağılımı altında bunlar bağımsız olsun ve $X_k$, ortalaması $a_k$ ve varyansı $1$ olan normal dağılsın. Olabilirlik oranı
$$ L_n = \prod_{k=1}^n \frac{\varphi(X_k - a_k)}{\varphi(X_k)} = \exp\Big( \sum_{k=1}^n \big(a_k X_k - \tfrac12 a_k^2\big) \Big) $$ {#eq:mconv-gauss-ratio}
ortalaması $1$ olan bir $\mathbb{P}$-martingaldir, bunu @exr:mart-likelihood alıştırmasında gördük. Burada $\varphi$ standart normal yoğunluktur. $\mathbb{P}$ altında $\log L_n$, ortalaması $-\frac12 s_n$ ve varyansı $s_n = \sum_{k \le n} a_k^2$ olan normal dağılır. Go fonksiyonu `Likelihood`, $(a_k)$ için iki seçimle $\mathbb{P}$ altında $100\,000$ yol üretir.

1. $a_k = 1/k$, tohum $7$, $n = 1000$. Burada $s_n = 1.6439$. Çalıştırma, $\log L_n$ için $-0.8291$ ortalamasını ve $1.6323$ varyansını verir. Kesin değerler $-0.8220$ ve $1.6439$'dur. $L_n$'nin örneklem ortalaması $0.9885$'tir ve $1$'e yakındır.
2. $a_k = \frac12$, tohum $8$, $n = 100$. Burada $s_n = 25$. Çalıştırma, $\log L_n$ için $-12.4934$ ortalamasını ve $24.91$ varyansını verir. Kesin değerler $-12.5$ ve $25$'tir. $L_n$'nin örneklem ortalaması $0.2814$'tür. $n = 1000$ için bu değer $3.6 \cdot 10^{-30}$ olur.

İlk durumda $L_n$, ortalaması $1$ olan pozitif bir rastgele limite yerleşir. İkinci durumda $L_n \to 0$ olur ve $1$ ortalaması, örneklemde çıkmayacak kadar seyrek yollarda toplanır. @fig:mconv-kakutani her ikisini gösterir. Hangi durumun gerçekleştiğini karekök belirler: $\mathbb{E}\sqrt{L_n} = e^{-s_n/8}$ ve bu değer ilk durumda $0.8142$, ikinci durumda $0.04394$'tür. Örneklem ortalamaları ise $0.8103$ ve $0.04143$'tür.

::: figure fig:mconv-kakutani {fig=p3-mconv-kakutani width=1.0 panels=2}
$\mathbb{P}$ altında $\log L_n$ için yirmi yol, numpy tohumu $9$. (a) $a_k = 1/k$: her yol sonlu bir düzeye yerleşir. (b) $a_k = \frac12$: yollar $-n/8$ doğrusunu izleyerek aşağı iner, bu yüzden $L_n \to 0$.
:::

::: theorem thm:mconv-kakutani (Çarpımlar için Kakutani teoremi)
$\xi_1, \xi_2, \ldots$ bağımsız olsun, $\xi_k \ge 0$ ve $\mathbb{E}[\xi_k] = 1$ olsun. $M_n = \xi_1 \cdots \xi_n$ ve $\rho_k = \mathbb{E}\sqrt{\xi_k}$ olsun. Bu durumda hemen hemen kesin olarak $M_n \to M_\infty$ olur ve:

1. $\prod_k \rho_k > 0$ ise $(M_n)$ düzgün integrallenebilirdir, $L^1$ içinde $M_n \to M_\infty$ olur ve $\mathbb{E}[M_\infty] = 1$ olur;
2. $\prod_k \rho_k = 0$ ise hemen hemen kesin olarak $M_\infty = 0$ olur.
:::

::: proof
$(M_n)$ negatif olmayan bir martingaldir (@prop:mart-examples), bu yüzden @prop:mconv-supermartingale gereğince hemen hemen kesin yakınsar. Jensen eşitsizliğine göre $\rho_k \le \sqrt{\mathbb{E}[\xi_k]} = 1$ olur. Bu yüzden $\prod_{k \le n} \rho_k$ çarpımları $\rho = \prod_k \rho_k$ değerine azalarak yakınsar. Her $\rho_k > 0$'dır, çünkü $\xi_k \ge 0$ ve $\mathbb{E}[\xi_k] = 1$ olduğundan $\xi_k$ hemen hemen kesin olarak $0$ değildir. $N_n = \prod_{k \le n} \sqrt{\xi_k} / \rho_k$ olsun. @prop:mart-examples önermesinin 3. maddesi gereğince bu, negatif olmayan bir martingaldir ve $\mathbb{E}[N_n^2] = \prod_{k \le n} \rho_k^{-2}$ olur.

1. Şimdi $\mathbb{E}[N_n^2] \le \rho^{-2}$ olur, bu yüzden @prop:mconv-lp gereğince $\mathbb{E}[\sup_n N_n^2] \le 4 \rho^{-2}$ elde ederiz. $M_n = N_n^2 \prod_{k \le n} \rho_k^2 \le N_n^2$ olduğundan $(M_n)$ ailesi integrallenebilir bir değişkenle baskılanır ve düzgün integrallenebilirdir (@prop:pexp-bounded-lp-ui). @thm:mconv-ui, $L^1$ içinde yakınsamayı verir, dolayısıyla $\mathbb{E}[M_\infty] = \lim_n \mathbb{E}[M_n] = 1$ olur.
2. @prop:mconv-supermartingale gereğince $N_n$ hemen hemen kesin olarak sonlu bir limite yakınsar. Böylece hemen hemen kesin olarak $\sqrt{M_n} = N_n \prod_{k \le n} \rho_k \to 0$ olur.
:::

Gauss oranları için $\xi_k = \varphi(X_k - a_k)/\varphi(X_k)$ olur ve tam kareye tamamlama şunu verir:
$$ \rho_k = \int \sqrt{\varphi(x - a_k) \, \varphi(x)} \, dx = e^{-a_k^2 / 8} . $$
Dolayısıyla $\prod_k \rho_k > 0$ ancak ve ancak $\sum_k a_k^2 < \infty$ ise gerçekleşir. Bu durumda teorem, bütün dizinin iki dağılımı $\mathbb{P}$ ve $\mathbb{Q}$'nun birbiriyle nasıl ilişkili olduğunu söyler.

::: proposition prop:mconv-kakutani-measures (Çarpım dağılımları denktir ya da tekildir)
$\mathbb{P}$ ve $\mathbb{Q}$, $\mathbb{R}^{\mathbb{N}}$ üzerinde iki dağılım olsun. Bu dağılımlar altında $X_k$ koordinatları bağımsız olsun, $\mathbb{P}$ altında dağılımları $\mu_k$, $\mathbb{Q}$ altında $\nu_k$ olsun. $\nu_k = g_k \, \mu_k$ olsun, burada $g_k > 0$ bir yoğunluktur. $\rho_k = \int \sqrt{g_k} \, d\mu_k$ ve $L_n = \prod_{k \le n} g_k(X_k)$ olsun.

1. $\prod_k \rho_k > 0$ ise $\mathbb{Q} \ll \mathbb{P}$ olur ve yoğunluk $L_\infty = \lim_n L_n$'dir.
2. $\prod_k \rho_k = 0$ ise $\mathbb{Q} \perp \mathbb{P}$ olur.
:::

::: proof
$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$ olsun. $\mathbb{P}$ altında $\xi_k = g_k(X_k)$ çarpanları bağımsızdır, $\mathbb{E}[\xi_k] = 1$ ve $\mathbb{E}\sqrt{\xi_k} = \rho_k$ olur. $A \in \mathcal{F}_n$ için $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_n ; A]$ olur, çünkü iki taraf da ilk $n$ koordinatın çarpım dağılımıdır. Bu eşitlik $(L_n)$'yi, $\mathbb{P}$ altında $(\mathcal{F}_n)$ için bir martingal de yapar, çünkü $A \in \mathcal{F}_n$ için $\mathbb{E}_{\mathbb{P}}[L_{n+1} ; A] = \mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_n ; A]$ olur.

1. @thm:mconv-kakutani gereğince $L^1(\mathbb{P})$ içinde $L_n \to L_\infty$ olur, dolayısıyla @thm:mconv-ui gereğince $L_n = \mathbb{E}_{\mathbb{P}}[L_\infty \mid \mathcal{F}_n]$ olur. Böylece $\bigcup_n \mathcal{F}_n$ π-sistemindeki $A$ için $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_\infty ; A]$ olur. Her iki taraf da $A$'ya göre olasılık ölçüleridir, bu yüzden çarpım σ-cebirinde de eşit olurlar (N6, @thm:salg-pi-lambda).
2. @thm:mconv-kakutani gereğince $\mathbb{P}$-hemen hemen kesin olarak $L_n \to 0$ olur. $\mathbb{Q}$ altında $1/g_k(X_k)$ çarpanları bağımsızdır, ortalamaları $\int g_k^{-1} \, d\nu_k = 1$ ve $\int g_k^{-1/2} \, d\nu_k = \rho_k$ olur. Teorem yeniden uygulanınca $\mathbb{Q}$-hemen hemen kesin olarak $1/L_n \to 0$ olur. $\{L_n \to 0\}$ olayının olasılığı $\mathbb{P}$ altında $1$, $\mathbb{Q}$ altında $0$'dır.
:::

Bu, **Kakutani dikotomisi**dir (Kakutani's dichotomy) [@kakutani1948]: çarpanları denk olan iki çarpım dağılımı ya denktir ya da tekildir, ikisi arasında bir durum yoktur. Gauss kaydırmaları için $\sum_k a_k^2 < \infty$ olduğunda $\mathbb{Q} \ll \mathbb{P}$ olur, simetriyle $\mathbb{P} \ll \mathbb{Q}$ de olur. $\sum_k a_k^2 = \infty$ olduğunda iki dağılım ayrık dizi kümeleri üzerinde yaşar ve bütün diziyi gören bir test ikisini hatasız ayırt eder. İlk durumda dizi ne kadar uzun olursa olsun hiçbir test bunu yapamaz.

## Martingallerle Radon-Nikodym teoremi

Birinci durumdaki $L_\infty$ yoğunluğu, sonlu σ-cebirler üzerindeki yoğunlukların limitidir. Aynı fikir, σ-cebir sonlu bölüntülerden oluşan bir diziyle üretildiğinde Radon-Nikodym teoremini de ispatlar (N6, @thm:radn-radon-nikodym). $[0, 1)$ üzerindeki Borel σ-cebirinin dyadik aralıklarla üretilmesi buna örnektir.

::: proposition prop:mconv-radon-nikodym (Martingallerle Radon-Nikodym)
$\mathbb{P}$ ve $\mathbb{Q}$, $(\Omega, \mathcal{F})$ üzerinde $\mathbb{Q} \ll \mathbb{P}$ olan olasılık ölçüleri olsun. $\mathcal{F} = \sigma\big(\bigcup_n \mathcal{F}_n\big)$ olsun, burada $\mathcal{F}_n$ bir sonlu $\pi_n$ bölüntüsüyle üretilir ve $\pi_{n+1}$, $\pi_n$'yi inceltir. $\mathbb{P}(A) > 0$ olan her $A \in \pi_n$ bloğunda $X_n = \mathbb{Q}(A)/\mathbb{P}(A)$, diğer bloklarda $X_n = 0$ olsun. Bu durumda $X_n$, bir $X_\infty$ limitine $\mathbb{P}$-hemen hemen kesin olarak ve $L^1(\mathbb{P})$ içinde yakınsar ve her $A \in \mathcal{F}$ için $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_\infty ; A]$ olur.
:::

::: proof
Bir $A \in \pi_n$ bloğu için $\mathbb{E}_{\mathbb{P}}[X_n ; A] = \mathbb{Q}(A)$ olur. Bu, $\mathbb{P}(A) = 0$ olduğunda da geçerlidir, çünkü o zaman $\mathbb{Q}(A) = 0$ olur. Her $A \in \mathcal{F}_n$ sonlu sayıda bloğun birleşimidir, bu yüzden $A \in \mathcal{F}_n$ için $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_n ; A]$ olur. $A \in \mathcal{F}_n \subseteq \mathcal{F}_{n+1}$ için bu, $\mathbb{E}[X_{n+1} ; A] = \mathbb{E}[X_n ; A]$ verir, dolayısıyla $(X_n)$ bir $\mathbb{P}$-martingaldir.

$\varepsilon > 0$ olsun ve $\delta$ sayısını N6, @thm:radn-epsilon-delta teoreminden alalım, öyle ki $\mathbb{P}(A) < \delta$ iken $\mathbb{Q}(A) < \varepsilon$ olsun. Markov eşitsizliğine göre $\mathbb{P}(X_n > K) \le \mathbb{E}[X_n] / K = 1/K$ olur. $K > 1/\delta$ için $\{X_n > K\}$ olayı $\mathcal{F}_n$ içindedir, dolayısıyla her $n$ için $\mathbb{E}[X_n ; X_n > K] = \mathbb{Q}(X_n > K) < \varepsilon$ olur. Böylece $(X_n)$ düzgün integrallenebilirdir. @thm:mconv-ui gereğince hemen hemen kesin olarak ve $L^1$'de yakınsar ve $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$ olur. Böylece $\bigcup_n \mathcal{F}_n$ π-sisteminde $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_\infty ; A]$ olur ve π-λ teoremi (N6, @thm:salg-pi-lambda) bunu $\mathcal{F}$'ye genişletir.
:::

İspat yoğunluğu hesaplar: $X_n$ iki sayının oranıdır ve teorem bu oranların yakınsadığını söyler. $\mathbb{P}$, $[0, 1)$ üzerindeki Lebesgue ölçüsü ve bölüntüler dyadik olduğunda $X_n$, $\mathbb{Q}$'nun dağılım fonksiyonunun bir dyadik aralık üzerindeki eğimidir.

::: check chk:mconv-likelihood
1. $\mu_k$, $\{0, 1\}$ üzerinde hilesiz bir madenî para, $\nu_k$ ise $\nu_k(\{1\}) = \frac12 + \varepsilon_k$ olan bir madenî para olsun. $\rho_k$ değerini bulun.
2. Her $k$ için $\mu_k = \nu_k$ olsun. $L_n$ ve $L_\infty$ nedir?
3. @thm:mconv-kakutani içindeki 2. maddede $M_n$'nin ortalaması her $n$ için $1$'dir. Bu neden $M_\infty = 0$ ile çelişmez?
:::

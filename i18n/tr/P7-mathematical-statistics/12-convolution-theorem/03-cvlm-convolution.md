---
title: Evrişim teoremi
source: content/P7-mathematical-statistics/12-convolution-theorem/03-cvlm-convolution.md
source_hash: "11a99d4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzenli bir kestiricinin limit dağılımı, iki bağımsız değişkenin toplamının dağılımıdır. İkisinden biri her zaman aynı normal değişkendir.

## Teorem

Bundan sonra $I$ tersinirdir. Şu matris, Bölüm 3'te $\psi$'nin yansız kestiricileri için tek bir gözlemden elde edilen sınırdır:
$$ \Sigma = \dot\psi \, I^{-1} \dot\psi^{\mathsf T} $$ {#eq:cvlm-sigma}
$\mathbb{R}^m$ üzerindeki iki $L_1, L_2$ dağılımı için $L_1 * L_2$, dağılımları bunlar olan iki bağımsız vektörün toplamının dağılımı olsun. Sıradaki sonuç **Hájek-Le Cam evrişim teoremi**dir (Hájek-Le Cam convolution theorem).

::: theorem thm:cvlm-convolution (Hájek ve Le Cam) {lean="none: not in Mathlib"}
Modelin, $\Theta \subseteq \mathbb{R}^k$'nin $\theta_0$ iç noktasında, tersinir bir $I$ ile yerel asimptotik normallik özelliği olsun. $\psi \colon \Theta \to \mathbb{R}^m$, $\theta_0$'da türevlenebilir olsun ve $T_n$, $\psi$ için $\theta_0$'da $L$ limit dağılımıyla düzenli olsun. O zaman $\mathbb{R}^m$ üzerinde şunu sağlayan tam olarak bir $M$ dağılımı vardır:
$$ L = N(0, \Sigma) * M , \qquad \Sigma = \dot\psi \, I^{-1} \dot\psi^{\mathsf T} . $$ {#eq:cvlm-convolution}
Ayrıca $\theta_0$ altında şu geçerlidir:
$$ \big( \sqrt n \, (T_n - \psi(\theta_0)) - \dot\psi I^{-1} \Delta_n , \; \Delta_n \big) \Rightarrow (R, \Delta) , $$ {#eq:cvlm-split}
Burada $R \sim M$ ve $\Delta \sim N(0, I)$ bağımsızdır.
:::

*İspatın planı.*

1. $\theta_0$ altında $S_n = \sqrt n \, (T_n - \psi(\theta_0))$ ve $\Delta_n$'nin ortak bir limit dağılımının olduğu bir alt dizi alın.
2. Üçüncü lemma her $h$ için $S_n$'nin $\theta_0 + h/\sqrt n$ altındaki limitini verir. Düzenlilik onu ikinci kez verir. Bu, bütün gerçek $h$'ler için bir özdeşliktir.
3. İki taraf da $h$'ye göre kuvvet serisidir, dolayısıyla özdeşlik karmaşık $h$ için de geçerlidir.
4. Uygun karmaşık $h$'ler için özdeşlik, $R$ ve $\Delta$'nın bağımsız olduğunu söyler.

::: proof
*Adım 1.* $\theta_0$ altında $S_n \Rightarrow L$ ($h = 0$ alın) ve $\Delta_n \Rightarrow N(0, I)$'dır. Demek ki $S_n$'nin dağılımları sıkıdır, $\Delta_n$'ninkiler de öyledir ve dolayısıyla çiftlerinkiler de sıkıdır (@thm:wconv-prokhorov). Herhangi bir alt dizi alın. Aynı teorem gereğince onun, $\theta_0$ altında $S \sim L$ ve $\Delta \sim N(0, I)$ ile $(S_n, \Delta_n) \Rightarrow (S, \Delta)$ olduğu bir alt dizisi daha vardır. Bu alt dizi boyunca çalışırız.

*Adım 2.* $h \in \mathbb{R}^k$'yi sabitleyin. @eq:cgla-lan, @thm:wconv-slutsky ve dönüşüm teoremi (@thm:wconv-mapping) gereğince $\theta_0$ altında şu geçerlidir:
$$ \Big( S_n, \frac{dP^n_{\theta_0 + h/\sqrt n}}{dP^n_{\theta_0}} \Big) \Rightarrow (S, V) , \qquad V = e^{h^{\mathsf T} \Delta - \frac12 h^{\mathsf T} I h} . $$
Dağılımlar bitişiktir (@cor:cgla-linear). Demek ki @thm:cgla-third-lemma gereğince $S_n$'nin $\theta_0 + h/\sqrt n$ altındaki limit dağılımı $B \mapsto E [\mathbf{1}_B(S) V]$'dir. @eq:cvlm-shift gereğince bu dağılım, $S' \sim L$ olmak üzere, $S' + \dot\psi h$'nin dağılımıdır. $\varphi_L$, $L$'nin karakteristik fonksiyonu ve $u \in \mathbb{R}^m$ olsun. $e^{i u^{\mathsf T} x}$'in iki dağılım altındaki ortalamaları eşittir ve buradan şu çıkar:
$$ E \, e^{i u^{\mathsf T} S + h^{\mathsf T} \Delta} = e^{\frac12 h^{\mathsf T} I h + i u^{\mathsf T} \dot\psi h} \, \varphi_L(u) . $$ {#eq:cvlm-identity}

*Adım 3.* $u$'yu sabitleyin. @eq:cvlm-identity eşitliğinin iki tarafının da $h \in \mathbb{C}^k$ için anlamı vardır, çünkü her $r$ için $E e^{r \lvert \Delta \rvert} < \infty$'dur. Orada da eşit olduklarını ileri sürüyoruz. $h$'nin $h_j$ dışındaki bütün koordinatlarını sabitleyin. Solda $e^{h_j \Delta_j}$'yi açarız. Bütün terimlerin mutlak değerlerinin toplamı, bir $r$ için en çok $e^{r \lvert \Delta \rvert}$'dir. Demek ki baskın yakınsaklıkla sol taraf $h_j$'ye göre, her $h_j \in \mathbb{C}$ için yakınsayan bir kuvvet serisidir. Sağ taraf, $h_j$'ye göre 2. dereceden bir polinomun üsteli olduğundan o da böyle bir seridir. Özdeşlik karmaşık $h_1, \ldots, h_{j-1}$ ve gerçek $h_j, \ldots, h_k$ için geçerli olsun. O zaman $h_j$'ye göre iki kuvvet serisi gerçek $h_j$ için eşittir, dolayısıyla katsayıları aynıdır (gerçek ve sanal kısımlar için @cor:ps-uniqueness) ve seriler karmaşık $h_j$ için de eşittir. Böyle $k$ adımdan sonra iddia ispatlanmış olur.

*Adım 4.* $v \in \mathbb{R}^k$, $w = I^{-1} \dot\psi^{\mathsf T} u$ ve $h = i (v - w)$ olsun. $R = S - \dot\psi I^{-1} \Delta$ koyun. $w^{\mathsf T} \Delta = u^{\mathsf T} \dot\psi I^{-1} \Delta$ olduğundan @eq:cvlm-identity eşitliğinin sol tarafı $E \, e^{i u^{\mathsf T} R + i v^{\mathsf T} \Delta}$'dır. $u^{\mathsf T} \dot\psi = w^{\mathsf T} I$ olduğundan sağ taraftaki üs şudur:
$$ - \tfrac12 (v - w)^{\mathsf T} I (v - w) - w^{\mathsf T} I (v - w) = - \tfrac12 v^{\mathsf T} I v + \tfrac12 w^{\mathsf T} I w , $$
Ayrıca $w^{\mathsf T} I w = u^{\mathsf T} \Sigma u$'dur. Demek ki bütün $u$ ve $v$'ler için şu sağlanır:
$$ E \, e^{i u^{\mathsf T} R + i v^{\mathsf T} \Delta} = e^{\frac12 u^{\mathsf T} \Sigma u} \varphi_L(u) \cdot e^{-\frac12 v^{\mathsf T} I v} . $$ {#eq:cvlm-product}
$v = 0$ için bu $\varphi_R(u) = e^{\frac12 u^{\mathsf T} \Sigma u} \varphi_L(u)$ verir. Demek ki sağ taraf $\varphi_R(u) \varphi_\Delta(v)$'dir ve @prop:chf-vector-uniqueness gereğince $R$ ve $\Delta$ bağımsızdır.

*Son.* $M$, $R$'nin dağılımı olsun. Şimdi $S = \dot\psi I^{-1} \Delta + R$ iki bağımsız vektörün toplamıdır ve $\dot\psi I^{-1} \Delta \sim N(0, \Sigma)$'dır. Bu, @eq:cvlm-convolution eşitliğidir. Bu eşitlik $\varphi_L(u) = e^{-\frac12 u^{\mathsf T} \Sigma u} \varphi_M(u)$ verir, dolayısıyla $M$ tektir ve alt diziye bağlı değildir. Her alt dizinin, limiti @eq:cvlm-split içindeki limit olan bir alt dizisi vardır, dolayısıyla bütün dizinin limiti budur.
:::

İspat yalnızca @eq:cgla-delta ve @eq:cgla-lan özelliklerini kullandı. Demek ki teorem, bu iki özelliği olan her deney dizisi için geçerlidir. $\dot\psi$ matrisinin rankı herhangi bir sayı olabilir.

@fig:cvlm-independence iki parçayı ortanca için gösterir.

::: figure fig:cvlm-independence {fig=p7-cvlm-independence width=0.98 panels=2}
$T_n$ ortanca olmak üzere, $N(0, 1)$'den $n = 100$ değerli $400$ örneklem. (a) $\Delta_n = \sqrt n \bar X$'e göre $S_n = \sqrt n \, T_n$ hatası ve $S_n = \Delta_n$ doğrusu. (b) $\Delta_n$'ye göre $S_n - \Delta_n$ kalanı: hiçbir bağımlılık kalmamıştır.
:::

## Örnekler

::: example ex:cvlm-convolution (Hata eklenmiş bir ortalama ve ortanca)
$P_\theta = N(\theta, 1)$ ve $\psi(\theta) = \theta$ olsun, dolayısıyla her $\theta_0$'da $\Sigma = 1$'dir.

*Eklenen bir hata.* $W$, veriden bağımsız olsun ve dağılımı herhangi bir $M$ olsun. $\bar X + W/\sqrt n$ kestiricisi $L = N(0, 1) * M$ ile düzenlidir. Demek ki @eq:cvlm-convolution içinde her $M$ ortaya çıkar.

*Ortanca*, $L = N(0, \frac\pi2)$ ile düzenlidir. Bağımsız normal değişkenlerin varyansları toplanır, dolayısıyla şu sağlanır:
$$ N \big( 0, \tfrac\pi2 \big) = N(0, 1) * N \big( 0, \tfrac\pi2 - 1 \big) , \qquad \tfrac\pi2 - 1 = 0.571 . $$
$M$ tek olduğundan $N(0, \frac\pi2 - 1)$'dir (@fig:cvlm-convolution). Ortanca, bağımsız bir hata eklenmiş ortalama gibi davranır.
:::

::: figure fig:cvlm-convolution {fig=p7-cvlm-convolution width=0.8}
Ortalamanın $N(0, 1)$ limit dağılımı (düz), eklenen hatanın $M = N(0, 0.571)$ dağılımı (noktalı) ve bunların evrişimi olan $N(0, \frac\pi2)$ (kalın, renkli), yani ortancanın limit dağılımı.
:::

::: corollary cor:cvlm-covariance (Kovaryans sınırı) {lean="none: rests on thm:cvlm-convolution"}
$T_n$, $L$, $M$ ve $\Sigma$, @thm:cvlm-convolution içindeki gibi olsun.

1. $L$'nin ikinci momentleri sonluysa $M$'ninkiler de sonludur ve şu sağlanır:
$$ \operatorname{Cov} L = \Sigma + \operatorname{Cov} M \ge \Sigma . $$ {#eq:cvlm-covariance}
Burada ancak ve ancak $M$ bir nokta kütlesi ise $\operatorname{Cov} L = \Sigma$'dır.
2. Her $u \in \mathbb{R}^m$ için şu sağlanır:
$$ \liminf_{n \to \infty} \, n E_{\theta_0} \big( u^{\mathsf T} (T_n - \psi(\theta_0)) \big)^2 \ge u^{\mathsf T} \Sigma \, u . $$ {#eq:cvlm-mse}
:::

::: proof
*Madde 1.* $Y \sim N(0, \Sigma)$ ve $R \sim M$ bağımsız olsun, dolayısıyla $Y + R \sim L$'dir. $E \lvert Y + R \rvert^2 < \infty$ ise $Y$'nin hemen her $y$ değeri için $E \lvert y + R \rvert^2 < \infty$'dur (@thm:fub-tonelli), dolayısıyla $E \lvert R \rvert^2 < \infty$'dur. Bağımsız vektörlerin kovaryansları toplanır. $\operatorname{Cov} M = 0$ olması, $R$'nin sabit olduğu anlamına gelir.

*Madde 2.* $S \sim L$ olsun. Her $K$ için $\min \{(u^{\mathsf T} x)^2, K\}$ fonksiyonu sınırlı ve süreklidir, dolayısıyla alt limit en az $E \min \{(u^{\mathsf T} S)^2, K\}$'dır. $K \to \infty$ olsun. Alt limit en az $E (u^{\mathsf T} S)^2$'dir (bu $\infty$ olabilir). $S = Y + R$ ve $E Y = 0$ ile bu, $u^{\mathsf T} \Sigma u + E (u^{\mathsf T} R)^2$'dir.
:::

İki madde farklı ifadelerdir. Bir limit dağılımının varyansı, varyansların limitinden küçük olabilir, çünkü seyrek büyük hatalar yalnızca ikincisinde sayılır.

İkinci bir bakış daha vardır. @thm:cgla-representation gereğince $S_n$'nin bütün $h$'ler için limit dağılımları, tek bir $X \sim N(h, I^{-1})$ gözlemi için aynı rastgeleleştirilmiş kuralın dağılımlarıdır. Düzenli bir $T_n$ için bu kuralın dağılımı her $h$ için, $\dot\psi X$ artı bağımsız gürültünün dağılımıdır.

## Düzenlilik olmadan

Hodges kestiricisi yalnızca bir noktada süper etkindir. Sıradaki teorem bunun rastlantı olmadığını gösterir. Onu ispatsız ifade ediyoruz [@vandervaart1997, Kısım 27.3; @vandervaart1998, Kısım 8.6]; @exr:cvlm-almost-all onu tek bir parametre için ispatlar.

::: theorem thm:cvlm-almost-all (Hemen hemen bütün parametreler) {lean="none: not in Mathlib"}
$\Theta \subseteq \mathbb{R}^k$ açık olsun, $p_\theta(x)$ yoğunlukları iki değişkene birlikte göre ölçülebilir olsun ve model her $\theta$'da, tersinir bir $I(\theta)$ ile, karesel ortalamada türevlenebilir olsun. $\psi$, $\Theta$ üzerinde türevlenebilir olsun. Her $\theta \in \Theta$ için $\theta$ altında $\sqrt n \, (T_n - \psi(\theta)) \Rightarrow L_\theta$ olsun. O zaman hemen her $\theta$ için $L_\theta = N(0, \Sigma_\theta) * M_\theta$ olan bir $M_\theta$ dağılımı vardır; burada $\Sigma_\theta$, @eq:cvlm-sigma matrisinin $\theta$'daki değeridir.
:::

::: check chk:cvlm-convolution
1. $N(\theta, 1)$ modelinde düzenli bir kestiricinin $L$ limit dağılımının yoğunluğu $\frac12 e^{-\lvert x \rvert}$'tir. Bu mümkün müdür? $\varphi_L(u) = \frac{1}{1 + u^2}$ ile $e^{u^2/2} \varphi_L(u)$'ya bakın.
2. Hangi düzenli kestiriciler için $\Delta_n$ limitte $S_n$'den bağımsızdır?
3. İspat, düzenliliği $h \ne 0$ vektörleri için nerede kullanır?
:::

---
title: Testler için sınırlar
source: content/P7-mathematical-statistics/10-contiguity/09-cgla-test-bounds.md
source_hash: "0b454ce7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir normal gözlem için en iyi gücü Neyman-Pearson lemması verir. Bu, büyük örneklemler için ne söyler?

$\psi$, $\Theta$ üzerinde, $\theta_0$'da türevi, yani $\dot\psi \ne 0$ satır vektörü olan gerçek değerli bir fonksiyon olsun ve $\psi(\theta_0) = 0$ olsun. $\psi(\theta) \le 0$'ı $\psi(\theta) > 0$'a karşı test ederiz. Örneğin $\psi(\theta) = \theta_1$'dir ve öteki parametreler bilinmez.

::: theorem thm:cgla-power-bound (Asimptotik güç için sınır) {lean="none: rests on thm:cgla-third-lemma"}
Modelin, $\Theta \subseteq \mathbb{R}^k$'nin bir iç noktası olan $\theta_0$'da, tersinir bir $I$ ile, yerel asimptotik normalliği olsun. $0 < \alpha < 1$ olsun ve $\phi_n$, değerleri $[0, 1]$'de olan ve şu koşulu sağlayan testler olsun:
$$ \limsup_n E_{\theta_0 + h/\sqrt n} \, \phi_n \le \alpha \quad \text{şu koşuldaki her } h \text{ için: } \dot\psi h < 0 . $$ {#eq:cgla-level}
O zaman $\dot\psi h > 0$ olan her $h$ için şu sağlanır:
$$ \limsup_n E_{\theta_0 + h/\sqrt n} \, \phi_n \le \Phi \Big( \frac{\dot\psi h}{\sqrt{\dot\psi I^{-1} \dot\psi^{\mathsf T}}} - z_\alpha \Big) . $$ {#eq:cgla-bound}
:::

$\dot\psi h < 0$ ise bütün büyük $n$'ler için $\psi(\theta_0 + h/\sqrt n) < 0$'dır. Demek ki @eq:cgla-level, $\psi(\theta) \le 0$ hipotezinin $\alpha$ düzeyindeki bütün testleri için sağlanır.

::: proof
*Bir limit testi.* $\dot\psi h > 0$ olan bir $h$'yi sabitleyin ve boyunca $\theta_0 + h/\sqrt n$'deki gücün kendi üst limiti olan $\bar\beta$'ya gittiği bir alt dizi alın. @thm:cgla-representation teoreminin ispatındaki gibi, bunun, boyunca $\theta_0$ altında $(\phi_n, \Delta_n) \Rightarrow (S, \Delta)$ olan bir alt dizisi vardır. $\phi_n$ ve $S$'nin değerleri $[0, 1]$'dedir. $X = I^{-1} \Delta$ olsun ve $\phi(x) \in [0, 1]$, $S$'nin $X = x$ verildiğinde düzenli koşullu dağılımının ortalaması olsun. @thm:cgla-third-lemma gereğince her $u \in \mathbb{R}^k$ için $\theta_0 + u/\sqrt n$'deki güç bu alt dizi boyunca şuna gider:
$$ \pi(u) = E \big[ S \, e^{u^{\mathsf T} I X - \frac12 u^{\mathsf T} I u} \big] = \int \phi \, dN(u, I^{-1}) . $$ {#eq:cgla-limit-test}
Demek ki $\pi(h) = \bar\beta$'dır ve $\dot\psi u < 0$ ise $\pi(u) \le \alpha$'dır. $N(u, I^{-1})$ dağılımları $u$'ya göre toplam varyasyonda süreklidir. Buradan $\pi$ süreklidir ve $\dot\psi u = 0$ ise de $\pi(u) \le \alpha$'dır.

*Karşılaştırma noktası.* $v = \dot\psi I^{-1} \dot\psi^{\mathsf T} > 0$ ve $h_0 = h - \frac{\dot\psi h}{v} \, I^{-1} \dot\psi^{\mathsf T}$ olsun. O zaman $\dot\psi h_0 = 0$'dır, dolayısıyla $\pi(h_0) \le \alpha$'dır. @eq:cgla-gauss-ratio gereğince $N(h, I^{-1})$'in $N(h_0, I^{-1})$'e oranının $x$'teki logaritması, $(h - h_0)^{\mathsf T} I x = \frac{\dot\psi h}{v} \, \dot\psi x$ artı bir sabittir. Demek ki $h_0$'ın $h$'ye karşı en güçlü testi, $\dot\psi X$'in büyük değerleri için reddeder (@thm:hyt-neyman-pearson). Bu değişkenin dağılımı $h_0$ altında $N(0, v)$, $h$ altında $N(\dot\psi h, v)$'dir. Büyüklüğü $\alpha$ olan test $\dot\psi X > \sqrt v \, z_\alpha$ için reddeder ve gücü $\Phi(\dot\psi h/\sqrt v - z_\alpha)$'dır. $\phi$ testinin büyüklüğü en çok $\alpha$'dır, dolayısıyla $\bar\beta = \pi(h)$ bundan büyük değildir.
:::

*Sınıra ulaşılır.* Model, tek bir $\gamma = \psi$ koşulu için @prop:cgla-noncentral önermesinin varsayımlarını sağlasın. @eq:cgla-one-sided gereğince tek yönlü Wald testinin limit gücü her $h$ için @eq:cgla-bound sınırıdır.

Tek bir gerçek parametre ve $\psi(\theta) = \theta - \theta_0$ için sınır $\Phi(\sqrt I \, h - z_\alpha)$'dır. @thm:cgla-slope gereğince eğimi $c$ olan bir test ona ancak ve ancak $c = \sqrt I$ ise ulaşır.

::: example ex:cgla-logistic (Lojistik veri için Wilcoxon testi)
$f = F (1 - F)$ olmak üzere $F(x) = 1/(1 + e^{-x})$ olsun ve bunu $\theta$ kadar öteleyin. $0$'daki skor $-f'/f = 2F - 1$'dir. $f$ altında $F(X_1)$ değişkeni $(0, 1)$ üzerinde düzgün dağılımlıdır, dolayısıyla $I = E(2 F(X_1) - 1)^2 = \frac13$'tür. Ayrıca $\int f^2 = \int_0^1 u (1 - u) \, du = \frac16$'dır. Wilcoxon işaretli rank testinin eğimi $\sqrt{12} \int f^2 = 1/\sqrt3 = \sqrt I$'dır. Demek ki lojistik veri için Wilcoxon testi sınıra ulaşır.
:::

@fig:cgla-envelope içinde üç testin hiçbiri ona ulaşmaz.

::: figure fig:cgla-envelope {fig=p7-cgla-envelope width=0.85}
$3$ serbestlik dereceli $t$ dağılımından gelen verinin $h/\sqrt n$ ötelemeleri, $\%5$ düzeyinde. Kalın eğri, $\sqrt I = 0.816$ ile @eq:cgla-bound sınırıdır. Altında Wilcoxon işaretli rank testinin (kesikli, eğim $0.796$), işaret testinin (noktalı, eğim $0.735$) ve t testinin (ince, eğim $0.577$) asimptotik güç fonksiyonları vardır.
:::

## Normal limiti olmayan bir model

::: proposition prop:cgla-uniform (Bir düzgün dağılımın ucu) {lean="none: rests on def:cgla-contiguous"}
$P_\theta$, $(0, \theta)$ üzerindeki düzgün dağılım, $\theta_0 > 0$ ve $h \ge 0$ olmak üzere $\theta_n = \theta_0 - h/n$ olsun. $M_n$, $n$ verinin en büyüğü ve $Z_n = n (\theta_0 - M_n)$ olsun. $Z$'nin dağılımı, ortalaması $\theta_0$ olan üstel dağılım olsun.

1. $\theta_0$ altında $Z_n \Rightarrow Z$, $\theta_n$ altında $Z_n \Rightarrow h + Z$ olur.
2. $\theta_0$ altında, her $n > h/\theta_0$ için $1$ olasılıkla, sonlu sayıda $h$ için birlikte,
$$ \frac{dP^n_{\theta_n}}{dP^n_{\theta_0}} = \Big( 1 - \frac{h}{n \theta_0} \Big)^{-n} \mathbf{1} \{ Z_n > h \} \Rightarrow e^{h/\theta_0} \, \mathbf{1} \{ Z > h \} , $$ {#eq:cgla-uniform-ratio}
olur. Limit, $h + Z$ ile $Z$'nin dağılımlarının olabilirlik oranıdır.
3. $P^n_{\theta_n}$, $P^n_{\theta_0}$'a bitişiktir. $h > 0$ için karşıtı yanlıştır.
4. $n > h/\theta_0$ için iki örneklemin toplam varyasyon uzaklığı $1 - (1 - \frac{h}{n \theta_0})^n$'dir. Bu, $1 - e^{-h/\theta_0}$'a gider.
:::

::: proof
*Madde 1.* $x > 0$ ve büyük $n$ için $P_{\theta_0}(Z_n > x) = P_{\theta_0}(M_n < \theta_0 - \frac xn) = (1 - \frac{x}{n \theta_0})^n \to e^{-x/\theta_0}$ olur. $\theta_n$ altında $n(\theta_n - M_n) = Z_n - h$ değişkeni, $\theta_n \to \theta_0$ olduğundan, aynı biçimde $Z$'ye gider.

*Madde 2.* Örneklemin $\theta$ altındaki yoğunluğu $\theta^{-n} \mathbf{1} \{ M_n < \theta \}$'dır ve $M_n < \theta_n$, $Z_n > h$ demektir. Demek ki oran $(\theta_0/\theta_n)^n \mathbf{1} \{Z_n > h\}$'dir. Çarpan $e^{h/\theta_0}$'a gider. $z \mapsto \mathbf{1} \{z > h\}$ fonksiyonu $h$ dışında süreklidir ve $P(Z = h) = 0$'dır. Demek ki @thm:wconv-mapping ortak limiti verir. $h + Z$'nin yoğunluğu $z > h$ için $\frac{1}{\theta_0} e^{-(z - h)/\theta_0}$'dır; bu, $Z$'ninkinin $e^{h/\theta_0}$ katıdır.

*Madde 3.* @eq:cgla-uniform-ratio içindeki $V$ limiti için $E V = e^{h/\theta_0} P(Z > h) = 1$'dir ve $h > 0$ için $P(V > 0) = e^{-h/\theta_0} < 1$'dir. Şimdi @thm:cgla-first-lemma iki iddiayı da verir.

*Madde 4.* $\theta_n$ altındaki yoğunluk, pozitif olduğu yerde, $\theta_0$ altındakinden küçük değildir. Demek ki uzaklık $P_{\theta_0}(M_n \ge \theta_n) = 1 - (\theta_n/\theta_0)^n$'dir.
:::

Demek ki $h \ge 0$ için oranların limitleri, bilinmeyen bir $h$ noktasından başlayan üstel bir dağılımdan alınan tek bir gözleminkilerdir. Hız $\sqrt n$ değil $n$'dir ve yerel asimptotik normallik yoktur.

$\theta_0 = 1$, $h = 1$ ve $n = 100$ için uzaklık $1 - 0.99^{100} = 0.6340$, limit $1 - e^{-1} = 0.6321$'dir.

::: check chk:cgla-test-bounds
1. $k = 2$ olsun, $I$'nın köşegeni $1, 1$, öteki elemanları $\lvert \rho \rvert < 1$ olmak üzere $\rho$ olsun ve $\psi(\theta) = \theta_1$ olsun. Sınırı bulun. Bilinmeyen $\theta_2$ neye mal olur?
2. Bu modelde bir test düzeyi yalnızca $\theta_0$'ın kendisinde koruyor. $h = (1, 1)$'deki en büyük limit gücü nedir?
3. Düzgün dağılım için, $h > 0$ ile, $\theta_0$ ve $\theta_0 - h/\sqrt n$ için olan örneklemler arasındaki toplam varyasyon uzaklığının limitini bulun.
:::

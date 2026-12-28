---
title: Yerel asimptotik minimaks teoremi
source: content/P7-mathematical-statistics/12-convolution-theorem/06-cvlm-local-minimax.md
source_hash: "6aedfbd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi her kestirici dizisini, hiçbir limit dağılımı olmayanları da, kabul ediyoruz.

## Teorem

Sıradaki sonuç **yerel asimptotik minimaks teoremi**dir (local asymptotic minimax theorem).

::: theorem thm:cvlm-minimax (Yerel asimptotik minimaks) {lean="none: not in Mathlib"}
Modelin, $\Theta \subseteq \mathbb{R}^k$'nin $\theta_0$ iç noktasında, tersinir bir $I$ ile yerel asimptotik normallik özelliği olsun. $\psi \colon \Theta \to \mathbb{R}^m$, $\theta_0$'da türevlenebilir, $\ell$ çanak biçimli ve $Z \sim N(0, \dot\psi I^{-1} \dot\psi^{\mathsf T})$ olsun. O zaman her $T_n$ kestirici dizisi için şu sağlanır:
$$ \sup_J \, \liminf_{n \to \infty} \, \max_{h \in J} \, E_{n,h} \, \ell \Big( \sqrt n \, \big( T_n - \psi(\theta_0 + \tfrac{h}{\sqrt n}) \big) \Big) \ge E \, \ell(Z) , $$ {#eq:cvlm-minimax}
Burada $J$, $\mathbb{R}^k$'nin bütün sonlu alt kümelerini dolaşır.
:::

$J$ kümesi $n \to \infty$'dan önce seçilir. Demek ki her $b < E \, \ell(Z)$ sayısı için öyle sonlu bir $h$ noktaları kümesi vardır ki bütün büyük $n$'ler için $\theta_0 + h/\sqrt n$ parametrelerinin birindeki risk $b$'nin üstündedir. Aynısı, $\theta_0$'ın sabit bir komşuluğu üzerindeki en büyük risk için de geçerlidir.

*İspatın planı.*

1. $J$ üzerindeki bir maksimum, en az $J$ üzerindeki bir önsel dağılıma göre ortalama kadardır.
2. Sonlu bir önsel için en küçük ortalama kayıp, olabilirlik oranlarının sürekli bir fonksiyonudur. Bu oranların bir limit dağılımı vardır.
3. İnce bir ızgara üzerindeki bir önsel, $N(0, \tau^2 \mathbf{1}_k)$ normal önselinin yerini tutar.
4. Normal önsel, Kısım 12.5'teki $r_\tau$'yu verir. Sonra $\tau \to \infty$ olur.

## Limitte Bayes riskleri

Sonlu bir $J$ kümesi, toplamı $1$ olan $\pi_h > 0$ ağırlıkları ve bir $\ell_* \colon \mathbb{R}^m \to [0, K]$ Borel fonksiyonu için şunu alalım:
$$ G(z) = \inf_{a \in \mathbb{R}^m} \sum_{h \in J} \pi_h z_h \, \ell_*(a - \dot\psi h) , \qquad z \in [0, \infty)^J . $$ {#eq:cvlm-g}
$z_h$, $h$'nin $0$'a karşı olabilirlik oranı ise $G(z)$, bir çarpan farkıyla, en iyi eylemin sonsal kaybıdır. Limitte $h$'nin $0$'a karşı olabilirlik oranı, $\Delta \sim N(0, I)$ ile, şudur:
$$ \Lambda(h) = e^{h^{\mathsf T} \Delta - \frac12 h^{\mathsf T} I h} . $$ {#eq:cvlm-ratio}

::: lemma lem:cvlm-bayes-limit (Limitte Bayes riskleri) {lean="none: rests on thm:cgla-lan"}
Modelin $\theta_0$'da yerel asimptotik normallik özelliği olsun. $a_n$, $\mathbb{R}^m$'de, verinin ve belki de bağımsız bir rastgele sayının fonksiyonu olan rastgele vektörler olsun. O zaman şu sağlanır:
$$ \liminf_{n \to \infty} \sum_{h \in J} \pi_h E_{n,h} \, \ell_*(a_n - \dot\psi h) \ge E \, G \big( (\Lambda(h))_{h \in J} \big) . $$ {#eq:cvlm-bayes-limit}
:::

::: proof
*$G$ fonksiyonu süreklidir.* $z$ yerine $z'$ koyarsak, @eq:cvlm-g içindeki toplam her $a$ için en çok $K \sum_h \pi_h \lvert z_h - z_h' \rvert$ kadar değişir. Bu özelliği olan fonksiyonların infimumunun da bu özelliği vardır.

*Her $n$ için sınır.* $\Lambda_n(h)$, $n$ veri için olabilirlik oranı olsun, yani $P^n_{\theta_0 + h/\sqrt n}$'in $P^n_{\theta_0}$'a göre yoğunluğu olan parçasının yoğunluğu. $\ell_* \ge 0$ olduğundan şu sağlanır:
$$ E_{n,h} \, \ell_*(a_n - \dot\psi h) \ge E_{n,0} \big[ \Lambda_n(h) \, \ell_*(a_n - \dot\psi h) \big] . $$
$\pi_h$ ile çarpar ve toplarız. İntegralin içi her $a_n$ için en az $G((\Lambda_n(h))_h)$'dir. Demek ki @eq:cvlm-bayes-limit içindeki toplam en az $E_{n,0} \, G((\Lambda_n(h))_h)$'dir.

*Limit.* @eq:cgla-lan gereğince, sonlu sayıdaki $h \in J$'nin her biri için, aynı $\Delta_n \Rightarrow \Delta$ ile, $\theta_0$ altında $\ln \Lambda_n(h) = h^{\mathsf T} \Delta_n - \frac12 h^{\mathsf T} I h + o_P(1)$'dir. Demek ki @thm:wconv-slutsky ve @thm:wconv-mapping gereğince $(\Lambda_n(h))_{h \in J} \Rightarrow (\Lambda(h))_{h \in J}$ olur. $G$ fonksiyonu süreklidir ve negatif değildir, dolayısıyla @eq:cvlm-lsc için verilen gerekçe ona da uygulanır.
:::

## İspat

Kayıp, değişkeninin küçük ölçüde yer değiştirmesine izin vermelidir. $\varepsilon > 0$ için $\ell$'nin *alt zarfı* şudur:
$$ \ell_\varepsilon(x) = \inf_{\lvert y - x \rvert \le \varepsilon} \ell(y) . $$ {#eq:cvlm-envelope}
Alttan yarı sürekli bir fonksiyonun her kapalı yuvarda bir minimumu vardır, dolayısıyla infimuma ulaşılır. Buradan, $\{\ell_\varepsilon \le c\}$'nin, $\{\ell \le c\}$'nin bir noktası ile $\{\lvert y \rvert \le \varepsilon\}$ yuvarının bir noktasının bütün toplamlarının kümesi olduğu çıkar. Böyle bir küme kapalı, dışbükey ve simetriktir, dolayısıyla $\ell_\varepsilon$ çanak biçimlidir. Üç gerçeğe daha ihtiyacımız vardır:

- $\lvert x - x' \rvert \le \varepsilon$ ise $\ell(x) \ge \ell_\varepsilon(x')$'dür;
- $\lvert x - x' \rvert \le \varepsilon$ ise $\ell_\varepsilon(x) \ge \ell_{2 \varepsilon}(x')$'dür;
- $\varepsilon$ azalarak $0$'a giderken $\ell_\varepsilon(x)$ artarak $\ell(x)$'e gider.

Sonuncusu için $\lvert y_\varepsilon - x \rvert \le \varepsilon$ ile $\ell_\varepsilon(x) = \ell(y_\varepsilon)$ olsun. $\ell$ alttan yarı sürekli olduğundan $\liminf \ell(y_\varepsilon) \ge \ell(x)$ olur.

::: proof (@thm:cvlm-minimax için ispat)
$r$, @eq:cvlm-minimax eşitsizliğinin sol tarafı olsun. $K, \varepsilon, \tau > 0$'ı sabitleyin ve $\ell^K = \min \{\ell, K\}$ olsun. Bu kayıp çanak biçimlidir, $\ell^K_\varepsilon$ zarfları da öyledir.

*Adım 1: sonlu bir önsel.* $J$, ağırlıkları $\pi_h$ olan sonlu bir küme ve $a_n = \sqrt n \, (T_n - \psi(\theta_0))$ olsun. @eq:cvlm-target gereğince, $n$ büyükse, bütün $h \in J$ için $h$'deki hatanın $a_n - \dot\psi h$'den farkı $\varepsilon$'dan küçüktür. O zaman $h$'deki kayıp en az $\ell^K_\varepsilon(a_n - \dot\psi h)$'dir. Bir maksimum en az bir ortalama kadardır. Demek ki $\ell_* = \ell^K_\varepsilon$ ile @lem:cvlm-bayes-limit şunu verir:
$$ r \ge E \, \inf_a \sum_{h \in J} \pi_h \Lambda(h) \, \ell^K_\varepsilon(a - \dot\psi h) . $$ {#eq:cvlm-step-one}

*Adım 2: ızgara.* $p$, $N(0, \tau^2 \mathbf{1}_k)$'nin yoğunluğu ve $Q$, $0$ çevresinde bir küp olsun. $Q$'yu, merkezleri $h_j$ olan eşit küçük $Q_j$ küplerine kesin; bunlar, $h \in Q_j$ için $\lvert \dot\psi (h - h_j) \rvert \le \varepsilon$ olacak kadar küçük olsun. $J$, merkezlerin kümesi, ağırlıklar da $\pi_j = \int_{Q_j} p / \int_Q p \ge \int_{Q_j} p$ olsun. $h \in Q_j$ için $\ell^K_\varepsilon(a - \dot\psi h_j) \ge \ell^K_{2 \varepsilon}(a - \dot\psi h)$'dir. Demek ki her $a$ için şu sağlanır:
$$ \begin{aligned} & \sum_j \pi_j \Lambda(h_j) \, \ell^K_\varepsilon(a - \dot\psi h_j) \\ & \quad \ge \sum_j \int_{Q_j} p(h) \Lambda(h_j) \, \ell^K_{2 \varepsilon}(a - \dot\psi h) \, dh \\ & \quad \ge \int_{\mathbb{R}^k} p(h) \Lambda(h) \, \ell^K_{2 \varepsilon}(a - \dot\psi h) \, dh - K (B_1 + B_2) , \end{aligned} $$
Buradaki iki hata şunlardır:
$$ B_1 = \int_{\mathbb{R}^k \setminus Q} p(h) \Lambda(h) \, dh , \qquad B_2 = \sum_j \int_{Q_j} p(h) \lvert \Lambda(h) - \Lambda(h_j) \rvert \, dh . $$
Bunlar $a$'ya bağlı değildir. Birincisi, $E \Lambda(h) = 1$ olduğundan $E B_1 = \int_{\mathbb{R}^k \setminus Q} p$'dir ve büyük bir küp için bu küçüktür. İkincisi, $E \Lambda(h) \Lambda(g) = e^{h^{\mathsf T} I g}$ olduğundan şu sağlanır:
$$ E \big( \Lambda(h) - \Lambda(g) \big)^2 = e^{h^{\mathsf T} I h} - 2 e^{h^{\mathsf T} I g} + e^{g^{\mathsf T} I g} . $$
Bu, $Q \times Q$ üzerinde sürekli olan ve $g = h$ için $0$ olan bir fonksiyondur. Demek ki küpler küçükse $E \lvert \Lambda(h) - \Lambda(h_j) \rvert$ bütün $j$'ler ve bütün $h \in Q_j$'ler için birlikte küçüktür ve o zaman $E B_2$ küçüktür.

*Adım 3: normal önsel.* @eq:cvlm-shift-ratio gereğince $\Lambda(h)$, $N(h, I^{-1})$ deneyinde $I^{-1} \Delta$ gözlemindeki olabilirlik oranıdır. Demek ki $h$'nin fonksiyonu olarak $p(h) \Lambda(h)$, bir $c(\Delta)$ sayısı çarpı $N(V_\tau \Delta, V_\tau)$'nun yoğunluğudur. $\ell^K_{2 \varepsilon}$ kaybı için @eq:cvlm-posterior-loss gereğince her $a$ için şu sağlanır:
$$ \int p(h) \Lambda(h) \, \ell^K_{2 \varepsilon}(a - \dot\psi h) \, dh \ge c(\Delta) \, E \, \ell^K_{2 \varepsilon}(Z_\tau) , $$
Burada $Z_\tau$, @eq:cvlm-bayes-risk içindeki vektördür, $c(\Delta) = \int p(h) \Lambda(h) \, dh$'dir ve $E \, c(\Delta) = 1$'dir. @eq:cvlm-step-one içinde $a$ üzerinden infimumu ve ortalamayı alırız. Her küp için ızgara incelir ve sonra küp büyür. Sonuç şudur:
$$ r \ge E \, \ell^K_{2 \varepsilon}(Z_\tau) . $$ {#eq:cvlm-step-three}

*Adım 4: son limitler.* $\tau \to \infty$ olsun. $\ell^K_{2 \varepsilon}$ kaybı için @thm:cvlm-gaussian-minimax gereğince $r \ge E \, \ell^K_{2 \varepsilon}(Z)$ elde ederiz. $\varepsilon \to 0$ ve sonra $K \to \infty$ olsun. İki limitte de kayıplar artarak $\ell^K$'ye ve $\ell$'ye gider. Monoton yakınsaklıkla $r \ge E \, \ell(Z)$ olur.
:::

## Sınıra ulaşılır

::: corollary cor:cvlm-attained (Sınıra ulaşan kestiriciler) {lean="none: rests on thm:cvlm-minimax"}
$T_n$, $\psi$ için $\theta_0$'da, $Z$'nin $N(0, \Sigma)$ dağılımı limit dağılımı olmak üzere düzenli olsun. $\ell$ sınırlı ve çanak biçimli olsun. $\ell$ sürekli olsun ya da $\dot\psi$'nin rankı $m$ olsun. O zaman her $h$ için şu geçerlidir:
$$ E_{n,h} \, \ell \Big( \sqrt n \, \big( T_n - \psi(\theta_0 + \tfrac{h}{\sqrt n}) \big) \Big) \to E \, \ell(Z) . $$ {#eq:cvlm-attained}
Demek ki $T_n$ için @eq:cvlm-minimax içinde eşitlik geçerlidir.
:::

::: proof
Hata, $\theta_0 + h/\sqrt n$ altında dağılımda $Z$'ye yakınsar. $Z$ için olasılığı $0$ olan bir kümenin dışında sürekli olan sınırlı bir fonksiyon limiti korur (@thm:wconv-mapping). Bu, birinci durumu çözer.

İkinci durumda $\Sigma$ tersinirdir, dolayısıyla $Z$'nin bir yoğunluğu vardır. $\ell$'nin, Lebesgue ölçüsü $0$ olan bir kümenin dışında sürekli olduğunu gösteriyoruz. $\ell$'nin $x$'te bir sıçraması olsun. $\ell$ alttan yarı sürekli olduğundan $\ell(x_n) > c > \ell(x)$ olan $x_n \to x$ ve rasyonel bir $c$ vardır. Demek ki $x$, $C = \{\ell \le c\}$'dedir, ama $C$'nin bir iç noktası değildir. $C$'den içi çıkarılınca kalan kümenin ölçüsünün $0$ olduğunu göstermek yeterlidir.

$C$ kümesi dışbükey ve simetriktir. Daha küçük boyutlu bir alt uzayda yer alıyorsa ölçüsü $0$'dır. Almıyorsa $m$ bağımsız vektörü ve bunların ters işaretlilerini içerir, dolayısıyla $0$ çevresinde bir $B$ yuvarı içerir. $x \in C$ ve $0 < t < 1$ için $t x + (1 - t) B$ kümesi $C$'nin içinde kalır, dolayısıyla $t x$ bir iç noktadır. $C'$, $C$'nin $0$ çevresindeki büyük bir yuvarda kalan parçası olsun. O zaman $t C'$, $C$'nin iç noktalarından oluşur ve aynı büyük yuvardadır. Demek ki $C'$'nün, $C$'nin iç noktası olmayan noktalarının ölçüsü en çok $(1 - t^m) \lvert C' \rvert$'dür. $t \to 1$ olsun.
:::

$\lvert x \rvert^2$ gibi sınırlı olmayan bir kayıp için daha fazlası gerekir: $T_n$'nin kayıpları $\theta_0 + h/\sqrt n$ altında düzgün integrallenebilir olmalıdır (@prop:wconv-ui-means).

Bir kuralın bazı $h$'lerdeki riski daha küçük olabilir (@fig:cvlm-minimax). Normal bir ortalama ve kare kayıp için, sabit bir $c$ ile yalnızca $\lvert h \rvert \le c$ kabul edilirse minimaks risk de daha küçüktür (@exr:cvlm-ball).

::: figure fig:cvlm-minimax {fig=p7-cvlm-minimax width=0.8}
Normal bir ortalama, $\theta_0 = 0$ ve $n = 100$ için $n E_{n,h} (T_n - h/\sqrt n)^2$ riskinin $h$'ye göre grafiği: ortalama (düz), Hodges kestiricisi (kalın, renkli) ve $\frac34 \bar X$ (kesikli). @thm:cvlm-minimax teoreminin en büyük risk için verdiği sınır $1$'dir.
:::

::: check chk:cvlm-local-minimax
1. $T_n = \psi(\theta_0)$ olsun. $k = m = 1$, $\dot\psi = 1$ ve kare kayıp için @eq:cvlm-minimax eşitsizliğinin sol tarafını hesaplayın.
2. $J$ üzerinden supremum yerine tek $J = \{0\}$ kümesi alınırsa sınır doğru mudur?
3. $m = 1$, $\ell = \mathbf{1}\{\lvert x \rvert > 0\}$ ve $\dot\psi \ne 0$ olsun. Sınır nedir? $\dot\psi = 0$ için nedir?
:::

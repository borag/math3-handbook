---
title: Yeniden M-kestiriciler
source: content/P7-mathematical-statistics/07-empirical-processes/07-dnkc-m-estimators.md
source_hash: "f56760c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.7 bir ölçütün dışbükeyliğini kullandı. Onun yerini, ampirik süreç için küçük yuvarlar üzerinde bir sınır alır. Bundan sonra $F$ yine bir zarftır.

::: theorem thm:dnkc-lipschitz (Lipschitz ölçütler için limit dağılımları) {lean="none: it rests on chaining"}
$\Theta \subseteq \mathbb{R}^k$, $\delta_0 > 0$ olmak üzere $\lvert \theta - \theta_0 \rvert \le \delta_0$ yuvarını içersin ve $m_\theta$'lar, bu yuvardaki $\theta$'lar için $P \lvert m_\theta \rvert < \infty$ olan ölçülebilir fonksiyonlar olsun. Şunları varsayın.

1. $P L^2 < \infty$ olan ve yuvardaki bütün $\theta, \theta'$ için $\lvert m_\theta - m_{\theta'} \rvert \le L \, \lvert \theta - \theta' \rvert$ koşulunu sağlayan ölçülebilir bir $L : S \to [0, \infty)$ vardır.
2. $P \lvert \dot m \rvert^2 < \infty$ olan ve $\theta \to \theta_0$ için $\lVert m_\theta - m_{\theta_0} - (\theta - \theta_0)^{\mathsf T} \dot m \rVert_{P,2} = o(\lvert \theta - \theta_0 \rvert)$ koşulunu sağlayan bir $\dot m : S \to \mathbb{R}^k$ vardır.
3. $P m_\theta = P m_{\theta_0} - \frac12 (\theta - \theta_0)^{\mathsf T} V (\theta - \theta_0) + o(\lvert \theta - \theta_0 \rvert^2)$ olan simetrik ve pozitif tanımlı bir $V$ matrisi vardır.
4. Olasılıkta $\hat\theta_n \to \theta_0$ olur ve supremum yuvar üzerinden olmak üzere $P_n m_{\hat\theta_n} \ge \sup_\theta P_n m_\theta - o_P(1/n)$'dir.

O zaman $\sqrt n \, (\hat\theta_n - \theta_0) = V^{-1} G_n \dot m + o_P(1)$'dir ve dolayısıyla şu sağlanır:
$$ \sqrt n \, (\hat\theta_n - \theta_0) \Rightarrow N \big( 0, \, V^{-1} P(\dot m \dot m^{\mathsf T}) \, V^{-1} \big) . $$ {#eq:dnkc-lipschitz-law}
:::

Koşul 2, karesel ortalamada bir türev ister, dolayısıyla $\theta \mapsto m_\theta(x)$'in köşeleri olabilir.

::: proof
Koşul 2 ve 3, $P \dot m = 0$ verir. $P L^2 = 0$ ise $P m_\theta$, $\theta_0$ yakınında sabittir ve bu 3. koşula aykırıdır. Demek ki $P L^2 > 0$'dır.

*Adım 1: küçük yuvarlar.* $0 < \delta \le \delta_0$ için $\mathcal{M}_\delta$, $\lvert \theta - \theta_0 \rvert \le \delta$ olan $m_\theta - m_{\theta_0}$ fonksiyonlarından oluşsun. Zarfı $\delta L$'dir ve supremumlar için kurala uyar. Yuvarın, yarıçapı $\varepsilon \delta$ olan bir ağı, 1. koşul gereğince, her $Q$ için $\mathcal{M}_\delta$'nın yarıçapı $\varepsilon \lVert \delta L \rVert_{Q,2}$ olan bir ağını verir. Demek ki @prop:rmn-volume gereğince şu sağlanır:
$$ N \big( \mathcal{M}_\delta, L_2(Q), \varepsilon \lVert \delta L \rVert_{Q,2} \big) \le (3/\varepsilon)^k , \qquad 0 < \varepsilon \le 1 . $$ {#eq:dnkc-ball-covering}
Dolayısıyla bütün bu sınıfların $J$ fonksiyonlarının, $a \to 0$ için $\bar J(a) \to 0$ olan ortak bir $\bar J$ üst sınırı vardır ve @eq:dnkc-size gereğince şunu sağlayan bir $C$ sabiti vardır:
$$ E \sup_{\lvert \theta - \theta_0 \rvert \le \delta} \lvert G_n(m_\theta - m_{\theta_0}) \rvert \le C \delta \qquad \text{şunların hepsi için: } n \text{ ve } \delta \le \delta_0 . $$ {#eq:dnkc-ball}

*Adım 2: hız.* Koşul 3 gereğince, $\lvert \theta - \theta_0 \rvert \le \delta_1$ için $P(m_\theta - m_{\theta_0}) \le - c \lvert \theta - \theta_0 \rvert^2$ olacak biçimde $c > 0$ ve $\delta_1 \le \delta_0$ vardır. Bu yuvarı $2^{j-1} < \sqrt n \, \lvert \theta - \theta_0 \rvert \le 2^j$ kabuklarına böleriz. $\hat\theta_n$'nin $j$ kabuğunda ve 4. koşuldaki hatanın en çok $\frac1n$ olduğunu varsayın. O zaman şu sağlanır:
$$ - \tfrac1n \le P_n (m_{\hat\theta_n} - m_{\theta_0}) \le - c \, \frac{4^{j-1}}{n} + \frac1{\sqrt n} \, G_n (m_{\hat\theta_n} - m_{\theta_0}) . $$
$c \, 4^{j-1} \ge 2$ ise $G_n(m_{\hat\theta_n} - m_{\theta_0}) \ge c \, 4^{j-1} / (2 \sqrt n)$ olur. Markov eşitsizliği ve $\delta = 2^j / \sqrt n$ (ya da daha küçükse $\delta_1$) ile @eq:dnkc-ball gereğince bunun olasılığı en çok şudur:
$$ \frac{C \, 2^j}{\sqrt n} \cdot \frac{2 \sqrt n}{c \, 4^{j-1}} = \frac{8 C}{c} \, 2^{-j} . $$
$j > j_0$ üzerinden toplam, her $n$ için, $\frac{8C}{c} 2^{-j_0}$'dır. Koşul 4 ile $\hat h_n = \sqrt n \, (\hat\theta_n - \theta_0) = O_P(1)$ elde ederiz.

*Adım 3: süreç doğrusaldır.* $R > 0$ ve $\lvert h \rvert \le R$ için şu olsun:
$$ Z_n(h) = G_n \big( \sqrt n \, ( m_{\theta_0 + h/\sqrt n} - m_{\theta_0} ) \big) - h^{\mathsf T} G_n \dot m . $$
O zaman olasılıkta $\sup_{\lvert h \rvert \le R} \lvert Z_n(h) \rvert \to 0$ olur. Sabit bir $h$ için $Z_n(h)$'nin varyansı 2. koşul gereğince $0$'a gider. Birinci terimdeki fonksiyonlar, zarfı $R L$ olan $\sqrt n \, \mathcal{M}_{R/\sqrt n}$ sınıfını oluşturur ve $\lvert h - h' \rvert \le \eta$ olan iki tanesi en çok $\eta L = \frac\eta R \cdot R L$ kadar farklıdır. Demek ki @lem:dnkc-maximal şunu verir:
$$ E \sup_{\lvert h - h' \rvert \le \eta} \lvert Z_n(h) - Z_n(h') \rvert \le 52 \, \bar J(\eta/R) \, R \, \lVert L \rVert_{P,2} + \eta \, E \lvert G_n \dot m \rvert . $$
Burada $E \lvert G_n \dot m \rvert \le (P \lvert \dot m \rvert^2)^{1/2}$'dir. Sınır $n$'ye bağlı değildir ve $\eta$ ile birlikte $0$'a gider. $h$'yi, yuvarın yarıçapı $\eta$ olan sonlu bir ağıyla karşılaştırın, önce $n \to \infty$, sonra $\eta \to 0$ alın.

*Adım 4: en yüksek nokta.* $U_n = G_n \dot m$ olsun. Koşul 3 ve Adım 3 gereğince, $\lvert h \rvert \le R$ üzerinde düzgün olarak, şu sağlanır:
$$ n P_n ( m_{\theta_0 + h/\sqrt n} - m_{\theta_0} ) = h^{\mathsf T} U_n - \tfrac12 h^{\mathsf T} V h + o_P(1) . $$ {#eq:dnkc-quadratic}
Hatasız sağ taraf, $h_n = V^{-1} U_n$ ile $\frac12 h_n^{\mathsf T} V h_n - \frac12 (h - h_n)^{\mathsf T} V (h - h_n)$'dir. $\hat h_n$ de $h_n$ de $O_P(1)$'dir, dolayısıyla büyük bir $R$ için $1$'e yakın bir olasılıkla yuvardadırlar. Orada sol tarafın $\hat h_n$'deki değeri, en az $h_n$'deki değeri eksi $o_P(1)$'dir. Demek ki $(\hat h_n - h_n)^{\mathsf T} V (\hat h_n - h_n) = o_P(1)$ ve $\hat h_n - h_n = o_P(1)$ olur. @thm:lind-multivariate gereğince $U_n \Rightarrow N(0, P \dot m \dot m^{\mathsf T})$ olur.
:::

::: example ex:dnkc-lipschitz (Köşeleri olan üç ölçüt)
Hemen hemen her $x$ için $\theta \mapsto m_\theta(x)$'in $\theta_0$'da $\dot m(x)$ türevi varsa 2. koşul baskın yakınsaklıkla sağlanır.

1. *Ortanca.* $m_\theta(x) = \lvert x \rvert - \lvert x - \theta \rvert$ olsun ve verinin dağılım fonksiyonunun $\theta_0$ ortancasında $f(\theta_0) > 0$ türevi olsun. O zaman $L = 1$, $\dot m = \operatorname{sgn}(x - \theta_0)$ ve $V = 2 f(\theta_0)$'dır.
2. *Huber ölçütü*, $b$ kesme değeriyle. $\lvert u \rvert \le b$ için $h(u) = \frac12 u^2$, başka yerde $h(u) = b \lvert u \rvert - \frac12 b^2$ olsun. $m_\theta(x) = h(x) - h(x - \theta)$ olsun ve $\theta_0$, $P m_\theta$'yı en büyük yapsın. O zaman $L = b$'dir ve $\dot m$, $-b$ ve $b$'de kesilmiş $x - \theta_0$'dır. $\theta_0 \pm b$ noktalarının kütlesi yoksa $V = P(\lvert X - \theta_0 \rvert < b)$'dir ve bu pozitif olmalıdır.
3. *Mutlak hatalar.* $z$ ve $e$ bağımsız rastgele olmak üzere $Y = z^{\mathsf T} \beta_0 + e$ olsun; burada $E \lvert z \rvert^2 < \infty$ ve $E z z^{\mathsf T}$ tersinirdir. $e$'nin dağılımının ortancası $0$ olsun ve dağılım fonksiyonunun $0$'da $f(0) > 0$ türevi olsun. $m_\beta = \lvert Y \rvert - \lvert Y - z^{\mathsf T} \beta \rvert$ için $L = \lvert z \rvert$, $\dot m = z \operatorname{sgn}(e)$ ve $V = 2 f(0) \, E z z^{\mathsf T}$ elde ederiz. Bütün $s$ için $E( \lvert e - s \rvert - \lvert e \rvert ) \le C s^2$ olduğundan 3. koşul baskın yakınsaklıkla çıkar.
:::

Bu ölçütler içbükeydir, dolayısıyla Kısım 5.7'nin yöntemi onlar için de işe yarar. Sıradaki içbükey değildir.

::: example ex:dnkc-cut-criterion (Kesilmiş bir uzaklık)
$m_\theta(x) = - \min(\lvert x - \theta \rvert, c)$ olsun. Verinin, $0$'a göre simetrik olan ve $[0, \infty)$ üzerinde kesin azalan sürekli bir $f$ yoğunluğu olsun. O zaman $P m_\theta = - \int_0^c P(\lvert X - \theta \rvert > t) \, dt$'nin tek maksimumu $0$'dadır. $\hat\theta_n$, $P_n m_\theta$'yı $[-A, A]$ üzerinde en büyük yapsın. @ex:dnkc-criteria ve @thm:mzes-argmax gereğince tutarlıdır. Koşul 1-3, $L = 1$, $\dot m = \operatorname{sgn}(x) \mathbf{1}\{\lvert x \rvert < c\}$ ve $V = 2 (f(0) - f(c))$ ile sağlanır. Limit dağılımının varyansı şudur:
$$ \frac{P(\lvert X \rvert < c)}{4 \, (f(0) - f(c))^2} . $$
$N(0, 1)$ ve $c = 2$ için bu $0.9545 / 0.6899^2 = 2.005$'tir. Ortancanınki $\pi/2 = 1.571$'dir.
:::

::: check chk:dnkc-m-estimators
1. Yalnızca $P L < \infty$ olduğunu bilirsek ispatın hangi adımı geçerli olmaz?
2. @ex:dnkc-cut-criterion içinde $f$, $[-3, 3]$ üzerindeki düzgün yoğunluk ve $c = 2$ olsun. Hangi koşul sağlanmaz?
3. $P_n m_{\hat\theta_n} \ge \sup_\theta P_n m_\theta - \frac1n$ olsun. İspat yine de neyi verir?
:::

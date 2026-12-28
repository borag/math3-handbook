---
title: "Salınım azalır"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/03-edg-oscillation.md
source_hash: "16e18ea5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir basamağın bedeli

@thm:edg-bounded $u$'nun büyüklüğünü denetler, değişimlerini değil. Sınırlı bir fonksiyon sıçrayabilir. Bir sıçramayı yasaklayan enerjidir: $W^{1,2}$'deki bir fonksiyon, arada bir gradyan olmadan bir düzeyden ötekine gidemez ve küçük bir küme üzerindeki bir gradyan pahalıdır (@fig:edg-isoperimetric).

::: lemma lem:edg-isoperimetric (Bir basamağın bedeli)
$u \in W^{1,2}(B_r)$ ve $k < l$ olsun. $P = \{ u \le k \}$, $Q = \{ u \ge l \}$ ve $M = \{ k < u < l \}$, $B_r$'nin parçaları olsun. O zaman
$$ (l - k) \, |P| \, |Q| \le C \, r^{n+1} \int_M |\nabla u| \, dx \le C \, r^{n+1} \, |M|^{1/2} \Big( \int_M |\nabla u|^2 \, dx \Big)^{1/2} , $$ {#eq:edg-isoperimetric}
burada $C$ yalnızca $n$'ye bağlıdır.
:::

::: figure fig:edg-isoperimetric {fig=n11-edg-isoperimetric width=0.9}
(a) @lem:edg-isoperimetric lemmasının bir diskteki üç kümesi. (b) $u$'nun kesikli doğru boyunca bir kesiti. Fonksiyon gölgeli $M$ kümesi üzerinde $k$'den $l$'ye tırmanır. $M$ inceyse eğim diktir.
:::

::: proof
$v = \min \big( (u - k)_+ , \, l - k \big)$ olsun. O zaman $P$ üzerinde $v = 0$, $Q$ üzerinde $v = l - k$'dir ve $\nabla v$, $M$ üzerinde $\nabla u$, başka yerlerde $0$'dır (@lem:esb-truncation). $m$, $v$'nin $B_r$ üzerindeki ortalaması olsun. $B_r$'ye ölçeklenmiş, $p = 1$ için @thm:esm-poincare-wirtinger gereğince
$$ m \, |P| + (l - k - m) \, |Q| \le \int_{B_r} |v - m| \, dx \le C r \int_M |\nabla u| \, dx . $$
Sol taraf en az $(l - k) \min(|P|, |Q|) \ge (l - k) \, |P| \, |Q| / |B_r|$'dir. İkinci eşitsizlik Cauchy ve Schwarz'ınkidir.
:::

Demek ki $u$'nun bir enerji sınırı varsa ve $P$ ile $Q$'nun ikisinin de belirli bir büyüklüğü varsa $M$'nin de belirli bir büyüklüğü vardır. Bu, De Giorgi'nin ikinci fikridir ve onu şöyle kullandı.

::: lemma lem:edg-oscillation (Maksimumun altında bir boşluk)
$\theta \in (0, 1)$ olsun. Yalnızca $n$, $q$, $a_0$, $a_1$ ve $\theta$'ya bağlı, şu özelliği olan bir $\eta \in (0, \frac12)$ vardır. $w$, $B_R$'de @eq:edg-levels düzey eşitsizliklerini bir $N \le \eta$ sayısıyla sağlasın, $B_R$'de $w \le 1$ olsun ve şu koşul sağlansın:
$$ |\{ w \le 0 \} \cap B_{R/2}| \ge \theta \, |B_{R/2}| . $$
O zaman $B_{R/4}$'te $w \le 1 - \eta$'dır.
:::

::: proof
*Plan.* $w$'ye, $1$'in altındaki bölgeyi $2$ katına büyüten bir mercekle, yeniden ve yeniden bakarız. Her adımda sıfır kümesi büyüklüğünü korur. Büyük değerlerin kümesi de büyüklüğünü korusaydı aradaki bölgenin her adımda belirli bir hacmi olurdu ve bu bölgeler ayrıktır. Demek ki sınırlı sayıda adımdan sonra büyük değerlerin kümesi küçüktür. O zaman @thm:edg-bounded daha küçük yuvarda hiç büyük değer olmadığını söyler.

$R = 1$ olsun. $j \ge 0$ için $w_j$ şöyle tanımlansın:
$$ w_j = 2^j (w - 1) + 1 , \qquad \text{öyle ki } \quad w_0 = w , \quad w_{j+1} = 2 w_j - 1 , \quad w_j \le 1 . $$
O zaman $w_j = 2^j (w - (1 - 2^{-j}))$, düzey eşitsizliklerini $2^j N$ sayısıyla sağlar.
$$ P_j = \{ w_j \le 0 \} , \quad M_j = \{ 0 < w_j < \tfrac12 \} , \quad Q_j = \{ w_j \ge \tfrac12 \} = \{ w_{j+1} \ge 0 \} $$
$B_{1/2}$'nin parçaları olsun. $P_j \supset P_0$'dır, dolayısıyla $|P_j| \ge \theta |B_{1/2}|$'dir. $M_j$ kümesi $\{ 1 - 2^{-j} < w < 1 - 2^{-j-1} \}$'dir. Demek ki $M_j$ kümeleri ayrıktır.

$J \ge 1$ ve $2^J N \le 1$ olsun. $j < J$ için @eq:edg-levels eşitsizliğini $k = 0$ ile ve $B_{1/2}$ üzerinde $1$ olan, sabit tutulan bir kesme fonksiyonuyla kullanın. $0 \le (w_j)_+ \le 1$ olduğundan bu, $\int_{B_{1/2}} |\nabla (w_j)_+|^2 \, dx \le C$ verir. Şimdi $(w_j)_+$ için $0$ ve $\frac12$ düzeyleriyle @lem:edg-isoperimetric şunu gösterir:
$$ \tfrac12 \, \theta \, |B_{1/2}| \, |Q_j| \le C |M_j|^{1/2} , \qquad \text{dolayısıyla } \quad |Q_j|^2 \le C_1 |M_j| . $$ {#eq:edg-thin-zone}
$\mu > 0$ olsun. Bütün $j < J$ için $|Q_j| > \mu$ ise $J \mu^2 \le C_1 \sum_j |M_j| \le C_1 |B_{1/2}|$'dir. Demek ki $J > C_1 |B_{1/2}| / \mu^2$ için $|Q_j| \le \mu$ olan bir $j < J$ vardır.

Bu $j$ için $0 \le (w_{j+1})_+ \le 1$'dir ve $B_{1/2} \setminus Q_j$'de $(w_{j+1})_+ = 0$'dır. $B_{1/2}$ yuvarında @thm:edg-bounded teoreminin $C_2 \ge 1$ sabitiyle
$$ \sup_{B_{1/4}} w_{j+1} \le C_2 \Big( \Big( \frac{\mu}{|B_{1/2}|} \Big)^{1/2} + 2^{j+1} N \Big) . $$
Önce $\mu = |B_{1/2}| / (4 C_2)^2$'yi, sonra $J$'yi, sonra $\eta = 2^{-J} / (4 C_2)$'yi seçin. $N \le \eta$ için sağ taraf en çok $\frac14 + \frac14$'tür. Demek ki $B_{1/4}$'te $w_{j+1} \le \frac12$'dir, bu da $w \le 1 - 2^{-j-2} \le 1 - 2^{-J-1} \le 1 - \eta$ demektir.
:::

Adımların $J$ sayısı büyüktür. Bu yüzden $\eta$ çok küçüktür, ama bilmediğimiz hiçbir şeye bağlı değildir.

## Hölder süreklilik

::: lemma lem:edg-decay (Tek bir adımdan bütün ölçeklere)
$\omega \colon (0, \rho] \to [0, \infty)$ artan olsun ve $0 < \eta < 1$, $\sigma > 0$ ve $K \ge 0$ ile şu sağlansın:
$$ \omega(r/4) \le (1 - \eta) \, \omega(r) + K (r/\rho)^\sigma \qquad \text{şunlar için: } 0 < r \le \rho . $$ {#eq:edg-decay-step}
$4^\gamma (1 - \eta) \le 1 - \frac\eta2$ ile $0 < \gamma \le \min(\sigma, 1)$ olsun. O zaman $0 < r \le \rho$ için $\omega(r) \le C (r/\rho)^\gamma ( \omega(\rho) + K )$'dir; burada $C$ yalnızca $\eta$'ya bağlıdır.
:::

::: proof
$z_j = 4^{j\gamma} \omega(4^{-j} \rho)$ olsun. O zaman $z_{j+1} \le (1 - \frac\eta2) z_j + 4K$'dir, çünkü $4^{j\gamma} 4^{-j\sigma} \le 1$ ve $4^\gamma \le 4$'tür. Tümevarımla $z_j \le \omega(\rho) + \frac{8K}{\eta}$'dır. $4^{-j-1} \rho < r \le 4^{-j} \rho$ ise $\omega(r) \le 4^{-j\gamma} z_j \le 4 \, (r/\rho)^\gamma z_j$'dir.
:::

::: theorem thm:edg-holder (De Giorgi-Nash-Moser teoremi)
$U \subset \mathbb{R}^n$ açık ve sınırlı, $q > n$, $f \in L^{q/2}(U)$ ve $F \in L^q(U; \mathbb{R}^n)$ olsun. Yalnızca $n$, $q$, $a_0$ ve $a_1$'e bağlı, şu özelliği olan $\gamma \in (0, 1)$ ve $C$ vardır. $u \in H^1(U)$, $U$'da $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir zayıf çözümü olsun. Sıfır ölçülü bir kümede değiştirildikten sonra $u$ süreklidir ve her $B_R = B_R(x_0) \subset U$ yuvarı ve her $m \in \mathbb{R}$ için
$$ |u(x) - u(y)| \le C \Big( \frac{|x - y|}{R} \Big)^\gamma \big( m_2(u - m, B_R) + N_R \big) \qquad \text{şunların hepsi için: } x, y \in B_{R/2} . $$ {#eq:edg-holder}
$f = 0$ ve $F = 0$ ise $\gamma$ ve $C$ yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.
:::

Bu, **De Giorgi-Nash-Moser teoremi**dir (De Giorgi-Nash-Moser theorem).

::: proof
$x \in B_{R/2}(x_0)$ ve $\rho = \frac R4$ olsun. Bu ispattaki bütün $B_r$ yuvarlarının merkezi $x$'tir. $B_{2\rho} \subset B_R(x_0)$'dır, dolayısıyla $u - m$ için @thm:edg-bounded şunu verir:
$$ \sup_{B_\rho} |u - m| \le C E , \qquad E = m_2(u - m, B_R(x_0)) + N_R . $$
$r \le \rho$ için $\omega(r) = \sup_{B_r} u - \inf_{B_r} u$, $u$'nun $B_r$'deki *salınımı* olsun. Verileri $B_r$'de ölçen sayı en çok $(r/\rho)^\delta N_R$'dir.

*Tek bir adım.* $\omega(r) > 0$ olsun ve $c$, $\sup_{B_r} u$ ile $\inf_{B_r} u$'nun tam ortası olsun. $w = \frac{2}{\omega(r)} (u - c)$ fonksiyonu $B_r$'de $|w| \le 1$'i sağlar. $\{ w \le 0 \}$ ve $\{ -w \le 0 \}$ kümelerinden biri $B_{r/2}$'nin en az yarısını doldurur. Bunun birincisi olduğunu varsayabiliriz, çünkü $-u$ aynı biçimde bir denklemi çözer. $\eta$, @lem:edg-oscillation lemmasının $\theta = \frac12$ için sayısı olsun. $w$ fonksiyonu düzey eşitsizliklerini $\frac{2}{\omega(r)} (r/\rho)^\delta N_R$ sayısıyla sağlar. Bu sayı en çok $\eta$ ise $B_{r/4}$'te $w \le 1 - \eta$'dır ve böylece $\omega(r/4) \le (1 - \frac\eta2) \, \omega(r)$'dir. Değilse $\omega(r) < \frac2\eta (r/\rho)^\delta N_R$'dir. İki durumda da
$$ \omega(r/4) \le \Big( 1 - \frac\eta2 \Big) \, \omega(r) + \frac2\eta \Big( \frac r\rho \Big)^\delta N_R . $$ {#eq:edg-one-step}

*Bütün adımlar.* @lem:edg-decay gereğince, yalnızca $\eta$ ve $\delta$'ya bağlı, $\omega(r) \le C (r/\rho)^\gamma (\omega(\rho) + N_R) \le C (r/R)^\gamma E$ olan bir $\gamma$ vardır. $x, y \in B_{R/2}(x_0)$, $u$'nun Lebesgue noktaları olsun. $|x - y| < \frac\rho2$ ise $B_{2|x-y|}(x)$ ikisinin de bir komşuluğudur ve $|u(x) - u(y)| \le \omega(2|x - y|)$'dir. Bu, @eq:edg-holder kestirimidir. $|x - y| \ge \frac\rho2$ ise $|u(x) - u(y)| \le 2CE$'yi kullanın. Demek ki $u$, $B_{R/2}(x_0)$'ın Lebesgue noktaları üzerinde (bunlar hemen hemen bütün noktalardır) düzgün süreklidir ve aynı eşitsizlikle sürekli bir fonksiyona genişler. Sağ taraf yoksa $q = 2n$ alın.
:::

@eq:edg-one-step adımı, salınımın yuvardan yuvara kendisinin sabit bir parçasını yitirdiğini söyler. Bu, **salınımın azalması**dır (decay of oscillation) (@fig:edg-oscillation). Tek bir ölçek üzerine bir ifadedir ve her ölçekte aynı $\eta$ sayısıyla geçerlidir, çünkü ölçeklediğimizde $a_0$ ve $a_1$ değişmez. Sürekli bir $A$ için operatör gittikçe sabit katsayılı bir operatöre benzerdi. Burada küçük yuvarlarda hiçbir şey iyileşmez. Bu yüzden bir üs elde ederiz, ama bir türev elde etmeyiz.

::: figure fig:edg-oscillation {fig=n11-edg-oscillation width=0.75}
$u = r^{1/2} \cos \theta$'nın, $j = 0, \dots, 4$ için $4^{-j}$ yarıçaplı yuvarlardaki en büyük ve en küçük değeri. Kutular her yuvardaki değerlerin bandını gösterir. Kutudan kutuya genişlik $\frac12$ ile, yani $4^{-1/2}$ ile çarpılır.
:::

$\gamma$ nedir? İspat, $\sqrt{a_0 / a_1}$'den çok daha küçük bir sayı verir. Çoğu kullanım için bunun önemi yoktur: herhangi bir $\gamma > 0$ bir başlangıçtır ve sonra ikinci bir akıl yürütme onu iyileştirir. @sec:edg-hilbert en iyi örnektir.

::: check chk:edg-oscillation
1. @lem:edg-isoperimetric içinde $n = 1$, $r = 1$ olsun ve $u$, ortadaki $\varepsilon$ uzunluklu bir aralıkta $k$'den $l$'ye tırmansın. Birinci eşitsizliğin iki tarafını $C$ olmadan hesaplayın.
2. Yuvarın sol yarısında $0$, sağ yarısında $1$ olan fonksiyon sınırlıdır ve $w \le 1$'i sağlar. @lem:edg-oscillation lemmasının hangi varsayımı sağlanmaz?
3. Bütün $r \le 1$ için $\omega(r/4) \le \frac12 \omega(r)$ olduğunu varsayın. Hangi üs çıkar?
4. @thm:edg-holder teoreminin ispatı, $u$'nun yalnızca bir alt çözüm değil bir çözüm olduğunu nerede kullanır?
:::

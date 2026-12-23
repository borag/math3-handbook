---
title: İkinci Dahlquist engeli
source: content/C1-numerical-analysis/12-stiffness/05-stf-second-barrier.md
source_hash: "be398b76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yamuk yöntemi, mertebesi 2 olan A-kararlı bir doğrusal çok adımlı yöntemdir ve BDF2 de bunlardan biridir. @fig:stf-bdf-regions içindeki resim, daha yüksek mertebeli BDF yöntemlerinin A-kararlılığı yitirdiğini düşündürür; @fig:stf-adams-regions içindeki resim de aynı şeyi Adams yöntemleri için gösterir. Dahlquist 1963'te bunun bir rastlantı olmadığını ispatladı [@dahlquist1963]. Bu sonuç **ikinci Dahlquist engeli** (second Dahlquist barrier) olarak bilinir.

::: theorem thm:stf-second-barrier (İkinci Dahlquist engeli) {lean="none: the proof needs the order star argument or a map of the left half plane by a rational function, and it is long"}
Tutarlı bir doğrusal çok adımlı yöntem A-kararlı olsun ve $\rho$ ile $\sigma$ ortak bir köke sahip olmasın. O zaman yöntemin mertebesi en çok 2'dir. Mertebesi 2 ise $C = C_3/\sigma(1)$ hata sabiti şu eşitsizliği sağlar:
$$ C \le -\frac{1}{12} . $$ {#eq:stf-barrier-constant}
Yamuk yönteminin mertebesi 2'dir ve $C = -\frac{1}{12}$'dir.
:::

Demek ki mertebesi 2 olan A-kararlı yöntemler arasında hata sabiti büyüklükçe en küçük olan, yamuk yöntemidir. BDF2 için $C = -\frac{1}{3}$'tür. İspat, Dahlquist'in fikrini Hairer ve Wanner'in sunduğu biçimde izler [@hairer1996, Kısım V.1]. A-kararlılığı $\sigma/\rho$ fonksiyonu üzerinde bir işaret koşuluna çevirir, bu fonksiyonu bir yarı düzleme taşır ve sonsuzdaki iki açılımı karşılaştırır.

## İspat

::: proof
$p \ge 1$ mertebe olsun ve $q(\zeta) = \sigma(\zeta)/\rho(\zeta)$ olsun.

*Adım 1: bir işaret koşulu.* $0 \in \mathbb{C}^{-} \subseteq \mathcal{S}$ olduğundan yöntem sıfır kararlıdır. Bu yüzden $\rho$'nun $\lvert \zeta \rvert > 1$ koşulunu sağlayan kökü yoktur ve birim çember üzerindeki kökleri basittir. $\lvert \zeta \rvert > 1$ olsun. $\sigma(\zeta) = 0$ ise $q(\zeta) = 0$'dır. Değilse $z = \rho(\zeta)/\sigma(\zeta)$ alalım. O zaman $\zeta$, $\rho - z \sigma$ polinomunun kapalı diskin dışındaki bir köküdür. Dolayısıyla $z \notin \mathcal{S}$'dir ve A-kararlılık $\operatorname{Re} z > 0$ verir. Böylece $\operatorname{Re} q(\zeta) = \operatorname{Re} z / \lvert z \rvert^{2} > 0$ olur. Yani $q$, $\lvert \zeta \rvert > 1$ üzerinde ve $\infty$'da da ($\beta_k$ değeriyle) holomorftur ve orada $\operatorname{Re} q \ge 0$'dır.

*Adım 2: $\zeta = 1$ noktasındaki açılım.* $y = e^{t}$ ile @thm:lmm-order-conditions gereğince $p$ mertebesi, $\rho(e^{h}) - h \sigma(e^{h}) = C_{p + 1} h^{p + 1} + O(h^{p + 2})$ demektir. $\zeta = 1$ yakınında $(\zeta - 1) + O((\zeta - 1)^{2})$ olan $h = \log \zeta$ alalım:
$$ \rho(\zeta) - \log \zeta \, \sigma(\zeta) = C_{p + 1} (\zeta - 1)^{p + 1} + O((\zeta - 1)^{p + 2}) . $$
Bunu $\rho(\zeta) \log \zeta = \rho'(1) (\zeta - 1)^{2} + O((\zeta - 1)^{3})$ ifadesine bölün ve tutarlılık ile sıfır kararlılıktan gelen $\rho'(1) = \sigma(1) \ne 0$ eşitliğini kullanın:
$$ q(\zeta) = \frac{1}{\log \zeta} - C (\zeta - 1)^{p - 1} + O((\zeta - 1)^{p}) . $$ {#eq:stf-q-expansion}
$q$ ve $1/\log \zeta$ fonksiyonlarının ikisi de 1'de rezidüsü 1 olan basit bir kutba sahiptir. Bu yüzden farkları 1 yakınında holomorftur ve @eq:stf-q-expansion eşitliği 1'in tam bir komşuluğunda geçerlidir.

*Adım 3: yarı düzlem.* $\zeta = (w + 1)/(w - 1)$ alın, yani $w = (\zeta + 1)/(\zeta - 1)$. O zaman ancak ve ancak $\lvert w + 1 \rvert > \lvert w - 1 \rvert$, yani $\operatorname{Re} w > 0$ ise $\lvert \zeta \rvert > 1$ olur. $\lvert \zeta \rvert = 1$ çemberi sanal eksene, $\zeta = 1$ noktası $w = \infty$'a, $\zeta = \infty$ noktası $w = 1$'e gider. $Q(w) = q((w + 1)/(w - 1))$ olsun. Adım 1'e göre $Q$, $\operatorname{Re} w > 0$ üzerinde holomorftur ve $\operatorname{Re} Q \ge 0$'dır. Ayrıca $Q$, $\rho$'nun çember üzerindeki $\zeta_j \ne 1$ köklerinden gelen $w_j = i \eta_j$ noktaları dışında sanal eksene sürekli olarak genişletilebilir. $w = \infty$ yakınında $\zeta - 1 = 2/(w - 1)$ olur ve şu açılımlar geçerlidir:
$$ \log \zeta = \log \frac{1 + 1/w}{1 - 1/w} = 2 \Big( \frac{1}{w} + \frac{1}{3 w^{3}} + \dots \Big) , \qquad \frac{1}{\log \zeta} = \frac{w}{2} - \frac{1}{6 w} + O(w^{-3}) , $$
bu yüzden @eq:stf-q-expansion şuna dönüşür:
$$ Q(w) = \frac{w}{2} - \frac{1}{6 w} - C \Big( \frac{2}{w - 1} \Big)^{p - 1} + O(w^{-p}) . $$ {#eq:stf-qw-expansion}

*Adım 4: eksen üzerindeki kutuplar.* Her $\zeta_j$, $\rho$'nun basit bir köküdür ve $\sigma(\zeta_j) \ne 0$'dır. Bu yüzden $Q(w) = c_j/(w - w_j) + g_j(w)$ yazılır; burada $c_j \ne 0$ ve $g_j$, $w_j$ yakınında holomorftur. $\lvert \phi \rvert < \pi/2$ ve küçük $\varepsilon$ için $w = w_j + \varepsilon e^{i \phi}$ alalım. $\operatorname{Re} Q(w) \ge 0$ koşulu $\operatorname{Re} (c_j e^{-i \phi}) \ge -O(\varepsilon)$ verir. $\varepsilon \to 0$ iken her $\lvert \phi \rvert < \pi/2$ için $\operatorname{Re} (c_j e^{-i \phi}) \ge 0$ olur ve bu $c_j > 0$ olmasını zorunlu kılar.

*Adım 5: gerçek kısmı negatif olmayan bir fonksiyon.* Şunu tanımlayın:
$$ k(w) = Q(w) - \frac{w}{2} - \sum_j \frac{c_j}{w - w_j} . $$
Kutuplar giderildiği için bu fonksiyon $\operatorname{Re} w > 0$ üzerinde holomorftur ve $\operatorname{Re} w \ge 0$ üzerinde süreklidir. Sanal eksende $w/2$ ve her $c_j/(w - w_j)$ saf sanaldır, dolayısıyla $\operatorname{Re} k(i y) = \operatorname{Re} Q(i y) \ge 0$'dır. Şimdi $p \ge 2$ olsun. O zaman @eq:stf-qw-expansion gereğince $\lvert w \rvert \to \infty$ iken $k(w) \to 0$'dır. $k$'nin gerçek kısmı bir [[harmonic-function|harmonik fonksiyon]]dur. $\lvert w \rvert < r$, $\operatorname{Re} w > 0$ yarı diski üzerinde bu fonksiyon, sınırdaki minimumundan küçük olamaz ve bu minimum, $r \to \infty$ iken $\ge 0$ olan bir sayıya yakınsar. Yani $\operatorname{Re} k \ge 0$ bütün yarı düzlemde geçerlidir.

*Adım 6: karşılaştırma.* Gerçek $x \to \infty$ için $Q(x)$ gerçektir; $S = \sum_j c_j \ge 0$ olsun. Ayrıca şu eşitlik geçerlidir:
$$ \operatorname{Re} \frac{c_j}{x - i \eta_j} = \frac{c_j x}{x^{2} + \eta_j^{2}} = \frac{c_j}{x} + O(x^{-3}) . $$
Böylece @eq:stf-qw-expansion şunu verir:
$$ x \, \operatorname{Re} k(x) \to \begin{cases} -\frac{1}{6} - S & \text{eğer } p \ge 3 , \\ -\frac{1}{6} - 2 C - S & \text{eğer } p = 2 . \end{cases} $$
$p \ge 3$ için limit negatiftir ve bu Adım 5'e aykırıdır. Demek ki $p \le 2$'dir. $p = 2$ için limit $\ge 0$ olmalıdır, dolayısıyla $C \le -\frac{1}{12} - \frac{1}{2} S \le -\frac{1}{12}$ bulunur.

Yamuk yönteminde $\rho(\zeta) = \zeta - 1$ ve $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$'dir. Bu yüzden @eq:lmm-constants gereğince ve $\sigma(1) = 1$ olduğundan $C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$ olur.
:::

@fig:stf-barrier-proof içindeki resim, Adım 3'teki değişken değiştirmeyi gösterir. Adım 1'in işaret koşulunu verdiği birim diskin dışı sağ yarı düzlem olur ve $\lvert \zeta \rvert = r$ çemberleri, $\zeta = \infty$ noktasının görüntüsü olan $w = 1$ noktası etrafındaki çemberlere dönüşür.

::: figure fig:stf-barrier-proof {fig=c1-stf-barrier-proof width=0.95}
$w = (\zeta + 1)/(\zeta - 1)$ dönüşümü. (a) Birim çemberin ve $\lvert \zeta \rvert = 1.5$, $2$ ve $3$ çemberlerinin bulunduğu $\zeta$ düzlemi; diskin dışı gölgelidir. (b) $w$ düzlemi: birim çember sanal eksene, diskin dışı $\operatorname{Re} w > 0$ bölgesine, $\lvert \zeta \rvert = r$ ise merkezi $(r^{2} + 1)/(r^{2} - 1)$ ve yarıçapı $2 r/(r^{2} - 1)$ olan çembere gider. A'dan E'ye noktalar $\zeta = -1$, $i$, $-i$, $2$ ve $-2$'dir.
:::

Yamuk yönteminde $q(\zeta) = (\zeta + 1)/(2 (\zeta - 1)) = w/2$ olur. Bu yüzden tam olarak $Q(w) = w/2$ olur ve $k = 0$'dır: bu, ispatın uç durumudur. İspat, @eq:stf-barrier-constant eşitsizliğinde eşitliğin ne zaman geçerli olduğunu da gösterir: o zaman $S = 0$'dır, yani $\rho$'nun birim çember üzerinde 1'den başka kökü yoktur.

## Mertebe yıldızları

G. Wanner, E. Hairer ve S. P. Nørsett 1978'de, bu tür engelleri birkaç satırda veren geometrik bir araç buldular [@wanner1978]. Kararlılık fonksiyonu $R$ olan bir Runge-Kutta yöntemi için **mertebe yıldızı** (order star) şu kümedir:
$$ A_{+} = \{ z \in \mathbb{C} : \lvert R(z) \rvert > \lvert e^{z} \rvert \} , $$ {#eq:stf-order-star}
ve bununla birlikte $A_{-} = \{ \lvert R(z) \rvert < \lvert e^{z} \rvert \}$ tanımlanır. Mertebe yıldızı, yöntemi 1 sayısıyla değil, test denkleminin kesin çözümüyle karşılaştırır. Üç olgu onu yararlı kılar.

1. 0 yakınında, $p$ tam mertebe olduğunda $R(z) e^{-z} = 1 + K z^{p + 1} + O(z^{p + 2})$ ve $K \ne 0$'dır. Yani $\lvert R e^{-z} \rvert > 1$ koşulu, 0'da $\pi/(p + 1)$ açılı $p + 1$ sektörde geçerlidir ve bunlar $A_{-}$'nin $p + 1$ sektörüyle dönüşümlü sıralanır: yıldızın $2 (p + 1)$ kolu vardır.
2. $A_{+}$'nın sınırlı her bağlantılı bileşeni $R$'nin bir kutbunu içerir. Sınırlı bir $F$ bileşeninde kutup olmasaydı $g = R e^{-z}$, $F$'nin kapanışında holomorf olurdu; sınırda $\lvert g \rvert = 1$ ve içeride $\lvert g \rvert > 1$ olurdu ve bu maksimum modül ilkesine aykırı olurdu. Aynı biçimde $A_{-}$'nin sınırlı her bileşeni $R$'nin bir sıfırını içerir.
3. Sanal eksende $\lvert e^{z} \rvert = 1$'dir. @prop:stf-maximum-principle gereğince yöntem ancak ve ancak $R$'nin $\mathbb{C}^{-}$ içinde kutbu yoksa ve $A_{+}$ sanal eksenle kesişmiyorsa A-kararlıdır.

@fig:stf-order-star içindeki resim iki mertebe yıldızını gösterir. Mertebesi 2 olan yamuk yönteminde 0'da altı kol buluşur. Sanal eksen sınırın bir parçasıdır ve sağda bulunan, $A_{+}$'nın tek sınırlı bileşeni $z = 2$ kutbunu içerir. RK4'ün mertebesi 4'tür ve on kolu vardır. Onun $R$ fonksiyonu kutupsuz bir polinomdur, dolayısıyla 2. olguya göre $A_{+}$'nın her bileşeni sınırsızdır ve $A_{+}$, $\lvert y \rvert > 2 \sqrt{2}$ olan yerde sanal ekseni keser.

::: figure fig:stf-order-star {fig=c1-stf-order-star width=0.95}
Mertebe yıldızları; $A_{+} = \{ \lvert R(z) \rvert > \lvert e^{z} \rvert \}$ gölgelidir. (a) Yamuk yöntemi: 0'da 6 kol buluşur, $A_{+}$ sanal ekseni hiç kesmez ve sağdaki sınırlı kısmı $z = 2$ kutbunu içerir. (b) RK4: 10 kol vardır ve $A_{+}$, $\lvert \operatorname{Im} z \rvert > 2 \sqrt{2}$ için sanal ekseni keser; bu yüzden RK4 A-kararlı değildir.
:::

Yöntem A-kararlı olduğunda, $A_{+}$'nın sağ yarı düzleme doğru başlayan kolları sanal ekseni kesemez. Wanner, Hairer ve Nørsett bu kolların, her biri bir kutup içeren sınırlı bileşenlerde olduğunu gösterdi. Kolları kutuplarla karşılaştırarak, paydasının derecesi $j$ olan A-kararlı bir rasyonel $R$ için mertebenin $p \le 2 j$ olduğunu ispatladılar. Ayrıca $e^{z}$'nin hangi Padé yaklaşımlarının A-kararlı olduğunu da belirlediler [@wanner1978]. Çok adımlı bir yöntemde $\rho - z \sigma$'nın kökleri, $z$'nin $k$ dallı cebirsel bir fonksiyonunu oluşturur ve mertebe yıldızı onun Riemann yüzeyi üzerinde yaşar. Aynı sayma bu kez ikinci engeli yeniden verir [@wanner1978; @hairer1996, Kısım V.4].

::: check chk:stf-second-barrier
1. $\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$ ve $\sigma(\zeta) = \frac{2}{3} \zeta^{2}$ ifadelerinden BDF2'nin hata sabitini hesaplayın ve onu @eq:stf-barrier-constant ile karşılaştırın.
2. $\zeta = 3$ ve $\zeta = e^{i \pi/3}$ noktalarının $w = (\zeta + 1)/(\zeta - 1)$ altındaki görüntülerini bulun.
3. Kapalı Euler yönteminin mertebe yıldızı kaç koldan oluşur ve $R$'nin kutbu nerededir?
:::

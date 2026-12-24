---
title: Gauss vektörlerinin işaretleri
source: content/P8-high-dimensional-probability/02-random-vectors/08-rvd-grothendieck.md
source_hash: "b864b2d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A = (a_{ij})$ gerçek bir $m \times n$ matris olsun. $\sum a_{ij} s_i t_j$ toplamını olabildiğince büyük yapan $s_i, t_j \in \{-1, 1\}$ işaretlerini arıyoruz. Genel durumda hızlı bir yöntem bilinmiyor. Daha kolay bir problem her işaretin yerine bir birim vektör koyar: $\sum a_{ij} \langle u_i, v_j \rangle$ toplamını, herhangi bir boyuttaki bir uzayın birim vektörleri üzerinde maksimum yapın. Bu bir yarı tanımlı programdır ve C4 cildi böyle programları verilen her kesinlikte polinom zamanda çözer. İşaretler $\mathbb{R}^1$ içindeki birim vektörlerdir, bu yüzden ikinci maksimum en az birincisi kadardır. Grothendieck, matrisin büyüklüğü ne olursa olsun, ikincinin birinciden en çok sabit bir çarpan kadar büyük olduğunu ispatladı. İspat, birim vektörleri işaretlere dönüştürmek için bir Gauss vektörü kullanır.

## İşaretlerin çarpımının ortalaması

$x \ge 0$ için $\operatorname{sgn}(x) = 1$ ve $x < 0$ için $\operatorname{sgn}(x) = -1$ yazarız.

::: lemma lem:rvd-sign-identity (İşaret özdeşliği) {lean="none: a new tie, planned for this chapter"}
$u$ ve $v$, $\mathbb{R}^d$ içinde birim vektörler, aralarındaki açı da $\alpha = \arccos \langle u, v \rangle \in [0, \pi]$ olsun. O zaman şunlar geçerlidir:
$$ \mathbb{P}\big( \operatorname{sgn} \langle g, u \rangle \ne \operatorname{sgn} \langle g, v \rangle \big) = \frac{\alpha}{\pi} , \qquad \mathbb{E}\big[ \operatorname{sgn} \langle g, u \rangle \, \operatorname{sgn} \langle g, v \rangle \big] = \frac2\pi \arcsin \langle u, v \rangle . $$ {#eq:rvd-sign-identity}
:::

::: proof
$d = 1$ için $v = \pm u$ olur ve her iki formül de geçerlidir. $d \ge 2$ olsun. Yalnızca $g$'nin, $u$ ile $v$'yi içeren bir düzlem üzerindeki izdüşümü önemlidir. Bu düzlemin ortonormal bir tabanında izdüşümün iki koordinatı bağımsızdır ve dağılımları $N(0, 1)$ olur (@prop:lind-gaussian-linear), bu yüzden $\theta$ yönü birim çember üzerinde düzgün dağılımlıdır (@lem:rvd-direction). $\langle \theta, u \rangle$'nin işareti bir yarım çember üzerinde negatiftir ve $v$ için olan yarım çember, aynı yarım çemberin $\alpha$ kadar döndürülmüşüdür. İşaretler, uç noktalar farkıyla, $\alpha$ uzunluğundaki iki yay üzerinde farklıdır. Bu yüzden olasılık, @fig:rvd-signs ile gösterildiği gibi, $\frac{2\alpha}{2\pi} = \frac\alpha\pi$ olur. Çarpımın ortalaması $1 - \frac{2\alpha}{\pi} = \frac2\pi \big( \frac\pi2 - \alpha \big)$ olur ve $\frac\pi2 - \arccos s = \arcsin s$ eşitliği geçerlidir.
:::

::: figure fig:rvd-signs {fig=p8-rvd-signs width=0.62}
$u$'ya ve $v$'ye ortogonal olan iki doğru düzlemi dört dilime ayırır. Her birinin açısı $\alpha$ olan boyalı dilimlerde $\langle g, u \rangle$ ile $\langle g, v \rangle$ sayılarının işaretleri farklıdır. Burada $\alpha = 50$ derecedir, bu yüzden işaretler $\frac{50}{180} = 0.278$ olasılıkla farklıdır.
:::

Arksinüs olmasaydı özdeşlik problemi hemen çözerdi: $\langle g, u_i \rangle$ ve $\langle g, v_j \rangle$ sayılarının işaretleri, ortalamada, vektörler için olan değerin $\frac2\pi$ katını verirdi. Krivine'in ispatı arksinüsü ortadan kaldırır. İspat önce vektörlerin yerine başka birim vektörler koyar. Bunların iç çarpımları, eski iç çarpımların katlarının sinüsleridir.

## Grothendieck eşitsizliği

::: theorem thm:rvd-grothendieck (Grothendieck eşitsizliği) {lean="none: not in Mathlib, and the proof needs infinite sums of tensor powers"}
$A = (a_{ij})$ gerçek bir $m \times n$ matris olsun ve bütün $s_i, t_j \in \{-1, 1\}$ işaretleri için $\big\lvert \sum_{i,j} a_{ij} s_i t_j \big\rvert \le 1$ olsun. O zaman gerçek bir Hilbert uzayındaki bütün $u_1, \ldots, u_m, v_1, \ldots, v_n$ birim vektörleri için şu geçerlidir:
$$ \Big\lvert \sum_{i,j} a_{ij} \langle u_i, v_j \rangle \Big\rvert \le K , \qquad K = \frac{\pi}{2 \log(1 + \sqrt2)} = 1.7822\ldots $$ {#eq:rvd-grothendieck}
:::

Buna **Grothendieck eşitsizliği** (Grothendieck's inequality) denir. $K$ sabiti $m$'ye, $n$'ye ya da uzaya bağlı değildir.

::: proof
*Adım 1: yeni vektörler.* Verilen $m + n$ vektör sonlu bir $d$ boyutunda bir uzay gerer, bu yüzden vektörlerin $\mathbb{R}^d$ içinde olduğunu varsayabiliriz. $x \in \mathbb{R}^d$ ve $q \ge 1$ için $x^{\otimes q}$, $\mathbb{R}^{d^q}$ içindeki, koordinatları $x_{k_1} x_{k_2} \cdots x_{k_q}$, $1 \le k_1, \ldots, k_q \le d$, olan vektör olsun. Bu, $x \otimes \cdots \otimes x$ tensörüdür (@def:tp-tensor-product). $q$ tane eşit toplamın çarpımı şunu verir:
$$ \langle x^{\otimes q}, y^{\otimes q} \rangle = \sum_{k_1, \ldots, k_q} x_{k_1} y_{k_1} \cdots x_{k_q} y_{k_q} = \langle x, y \rangle^q . $$ {#eq:rvd-tensor-power}
$c > 0$ olsun. Sinüsün serisi $\sin(c s) = \sum_{q \text{ tek}} (-1)^{(q-1)/2} \frac{c^q}{q!} s^q$ olur. Her tek $q$ için bir parçası olan iki vektörü şöyle tanımlayalım:
$$ \Phi(x) = \Big( \sqrt{\tfrac{c^q}{q!}} \; x^{\otimes q} \Big)_{q \text{ tek}} , \qquad \Psi(y) = \Big( (-1)^{(q-1)/2} \sqrt{\tfrac{c^q}{q!}} \; y^{\otimes q} \Big)_{q \text{ tek}} . $$
Bunlar kareleri toplanabilir dizilerdir, bu yüzden $\ell^2$ Hilbert uzayının elemanlarıdır ve @eq:rvd-tensor-power gereğince şunlar geçerlidir:
$$ \langle \Phi(x), \Psi(y) \rangle = \sin( c \langle x, y \rangle ) , \qquad \lvert \Phi(x) \rvert^2 = \lvert \Psi(x) \rvert^2 = \sum_{q \text{ tek}} \frac{c^q}{q!} \lvert x \rvert^{2q} = \sinh c \quad \text{eğer } \lvert x \rvert = 1 . $$
$c$'yi $\sinh c = 1$ olacak şekilde, yani $c = \log(1 + \sqrt2)$ seçelim. O zaman $U_i = \Phi(u_i)$ ve $V_j = \Psi(v_j)$ birim vektörlerdir ve şunları sağlar:
$$ \langle U_i, V_j \rangle = \sin( c \langle u_i, v_j \rangle ) , \qquad \lvert c \langle u_i, v_j \rangle \rvert \le c < 1 < \tfrac\pi2 . $$ {#eq:rvd-krivine-vectors}

*Adım 2: rastgele işaretler.* $U_i$ ve $V_j$ vektörleri, $\ell^2$'nin boyutu en çok $m + n$ olan bir alt uzayını gerer. Bu alt uzayın ortonormal bir tabanı onları $\mathbb{R}^{m+n}$ içindeki, iç çarpımları aynı olan birim vektörlere taşır. $g$ orada standart bir Gauss vektörü olsun ve $s_i = \operatorname{sgn} \langle g, U_i \rangle$ ve $t_j = \operatorname{sgn} \langle g, V_j \rangle$ koyalım. @lem:rvd-sign-identity ve @eq:rvd-krivine-vectors gereğince $\mathbb{E}[s_i t_j] = \frac2\pi \arcsin \sin( c \langle u_i, v_j \rangle ) = \frac{2c}{\pi} \langle u_i, v_j \rangle$ olur.

*Adım 3: ortalama.* $g$'nin her değeri için $\lvert \sum a_{ij} s_i t_j \rvert \le 1$ olur. Ortalama aynı sınırı sağlar:
$$ 1 \ge \Big\lvert \mathbb{E} \sum_{i,j} a_{ij} s_i t_j \Big\rvert = \frac{2c}{\pi} \Big\lvert \sum_{i,j} a_{ij} \langle u_i, v_j \rangle \Big\rvert . $$
Demek ki @eq:rvd-grothendieck eşitsizliği $K = \frac{\pi}{2c}$ ile geçerlidir.
:::

::: example ex:rvd-two-by-two (2'nin karekökü kadar bir açıklık)
$A$'nın satırları $(1, 1)$ ve $(1, -1)$ olsun. İşaretler için $\sum a_{ij} s_i t_j = s_1 (t_1 + t_2) + s_2 (t_1 - t_2)$ olur. İki parantezden biri $0$, öbürü $\pm 2$ olur, bu yüzden maksimum $2$'dir. Birim vektörler için en iyi $u_1$ ve $u_2$, $v_1 + v_2$ ve $v_1 - v_2$ yönündedir ve değer $\lvert v_1 + v_2 \rvert + \lvert v_1 - v_2 \rvert$ olur. İki karenin toplamı $4$'tür, bu yüzden değer en çok $\sqrt{2 \cdot 4} = 2 \sqrt2$ olur ve ortogonal $v_1$ ve $v_2$ için eşitlik vardır. İki maksimumun oranı $\sqrt2$'dir.
:::

Demek ki Grothendieck eşitsizliğindeki en iyi sabit en az $1.414$'tür. Bu sabit Krivine'in sayısından küçüktür [@braverman2013] ve değeri bilinmiyor.

## En büyük kesim

İşaret özdeşliği çizgeler için de bir algoritma verir. Bir çizgenin köşeleri $1, \ldots, N$ ve ayrıtları üzerindeki ağırlıklar $w_{ij} \ge 0$ olsun. İki parçaya ayıran bir kesimin değeri, parçalar arasındaki ayrıtların ağırlığıdır. Parçalar için işaretler kullanılırsa en büyük kesim şudur:
$$ M = \max_{s \in \{-1, 1\}^N} \sum_{\text{ayrıtlar } ij} w_{ij} \, \frac{1 - s_i s_j}{2} , \qquad M \le M_v = \max_{\lvert u_i \rvert = 1} \sum_{\text{ayrıtlar } ij} w_{ij} \, \frac{1 - \langle u_i, u_j \rangle}{2} . $$ {#eq:rvd-cut}
İkinci maksimum $\mathbb{R}^N$ içindeki birim vektörler üzerinden alınır ve bu yine bir yarı tanımlı programdır. Goemans ve Williamson böyle vektörleri hesaplar ve $s_i = \operatorname{sgn} \langle g, u_i \rangle$ koyar.

::: proposition prop:rvd-rounding (Goemans ve Williamson'ın yuvarlaması) {lean="none: needs the sign identity first"}
$u_1, \ldots, u_N$, @eq:rvd-cut içindeki $M_v$ değerini veren birim vektörler olsun. $s_i = \operatorname{sgn} \langle g, u_i \rangle$ rastgele kesiminin ortalama değeri en az $\beta M_v$ olur; burada $\beta$ şudur:
$$ \beta = \min_{0 < \alpha \le \pi} \frac{2 \alpha}{\pi (1 - \cos \alpha)} = 0.8785\ldots $$ {#eq:rvd-cut-factor}
Demek ki $\beta M_v \le M \le M_v$ olur.
:::

::: proof
@lem:rvd-sign-identity gereğince bir $ij$ ayrıtı $\alpha_{ij} / \pi$ olasılıkla kesilir; burada $\alpha_{ij}$, $u_i$ ile $u_j$ arasındaki açıdır. $\beta$'nın tanımı gereğince bu olasılık en az $\beta \, \frac{1 - \cos \alpha_{ij}}{2}$ olur, $\alpha_{ij} = 0$ için de böyledir. $w_{ij} \ge 0$ ile çarpalım ve ayrıtlar üzerinden toplayalım.

$F(\alpha) = \alpha / (1 - \cos \alpha)$ fonksiyonunun türevinin işareti $k(\alpha) = 1 - \cos \alpha - \alpha \sin \alpha$ fonksiyonunun işaretidir. Burada $k(0) = 0$, $k(\pi) = 2$ ve $k'(\alpha) = - \alpha \cos \alpha$ olur. Bu yüzden $k$, $[0, \frac\pi2]$ üzerinde azalır, $[\frac\pi2, \pi]$ üzerinde artar ve $(0, \pi)$ içinde tek bir $\alpha_0$ sıfırı vardır. $F$ minimumunu orada alır. İkiye bölme yöntemi $\alpha_0 = 2.3311$ ve $\beta = \frac2\pi F(\alpha_0) = 0.87857$ verir. Bu, @fig:rvd-cut içindeki en alçak noktadır.
:::

::: figure fig:rvd-cut {fig=p8-rvd-cut width=0.85}
$40$ ile $180$ derece arasındaki açılar için $\frac{2 \alpha}{\pi (1 - \cos \alpha)}$ çarpanı. Minimum $0.8786$'dır ve $133.6$ derecededir.
:::

$5$ köşeli döngü için oran $0.8845$'tir (@exr:rvd-five-cycle). Burada her ayrıt için bir sınır yeterlidir, çünkü ağırlıklar negatif değildir. Grothendieck eşitsizliğinde $a_{ij}$ sayıları her iki işareti de alır, bu yüzden ispat için Adım 1 gerekir.

::: check chk:rvd-grothendieck
1. @lem:rvd-sign-identity, $u = v$ için ve $u = -v$ için ne söyler?
2. $A$, $n \times n$ birim matris olsun. İşaretler üzerinden maksimumu birim vektörler üzerinden maksimumla karşılaştırın.
3. İspat $c < \frac\pi2$ olduğunu nerede kullanır?
:::

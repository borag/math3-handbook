---
title: "Alan ve imza"
source: content/G6-riemann-surfaces/10-fuchsian-groups/05-fuch-area.md
source_hash: "a707c67d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir temel çokgenin açılarını eliptik noktalar belirler ve açılar alanı belirler. Demek ki $H/\Gamma$'nın alanı yalnızca birkaç tam sayıya bağlıdır. Bu, en küçük bir alan ve onunla birlikte Hurwitz sınırını verir.

## Sivri uçlar ve imza

::: definition def:fuch-cusp (Sivri uç)
Bir $\Gamma$ **Fuchs grubunun sivri ucu** (cusp of a Fuchsian group), $\mathbb{R} \cup \{ \infty \}$'un, $\Gamma$'nın parabolik bir elemanının sabit noktası olan bir noktasıdır.
:::

::: lean def:fuch-cusp
:::

$\Gamma$'nın bir *temel çokgeni*, sonsuzda köşeleri olabilen, bir temel bölge olan ve $\Gamma$'nın elemanlarıyla bir kenar eşleştirmesi bulunan bir $P$ jeodezik çokgenidir. Örneğin kompakt bir Dirichlet bölgesi böyledir. Böyle bir bölge, @thm:fuch-dirichlet gereğince bir jeodezik çokgen ve bir temel bölgedir; kenar eşleştirmesini de Kısım 10.3 kurar. $F$ modüler bölgesi de böyledir ve sonsuzda yalnız bir köşesi, $\infty$ sivri ucu, vardır.

$P$'ye sonsuzdaki köşelerini ekleyin ve kenarları yapıştırın. @prop:cw-word-surface gereğince sonuç kapalı bir yüzeydir. Her $g_s$, $P$'nin çevresinde dolandığımız yönü ters çevirir, dolayısıyla $P$'nin kelimesinde her harf her üsle birer kez geçer. Demek ki @thm:cw-classification gereğince yüzey $S^2$ ya da bir $M_g$'dir ve bir $g$ cinsi vardır. $v \in H$, $P$'nin, devri $v_1, \dots, v_n$ olan bir köşesi ve $m = |\Gamma_v|$ olsun. Kısım 10.4'teki gibi, kenarları geçerek $v$'nin çevresinde dolanırsak yalnızca, bir $k$ için $h v_k = v$ olan $hP$ çokgenleriyle karşılaşırız. Bunlar $v$'nin çevresindeki bir diski bir kez doldurur, dolayısıyla başka hiçbir $hP$, $v$'yi içermez. Her $k$ için böyle $m$ tane $h$ vardır. Demek ki devrin açı toplamı $\frac{2 \pi}{m}$'dir.

::: definition def:fuch-signature (İmza) {lean="none: the definition uses the genus of the quotient surface, which Mathlib does not have"}
$\Gamma$'nın bir $P$ temel çokgeni olsun. $\Gamma$ **Fuchs grubunun imzası** (signature of the Fuchsian group) $(g; m_1, \dots, m_r; s)$'dir; burada $g$, yukarıdaki kapalı yüzeyin cinsidir. $m_i$'ler, $H$'deki köşe devirleri için $|\Gamma_v| \geq 2$ sayılarıdır; $s$ ise sonsuzdaki köşelerin devirlerinin sayısıdır. $s = 0$ ise $(g; m_1, \dots, m_r)$ yazarız.
:::

$m_i$'ler, $H/\Gamma$'daki eliptik noktaların mertebeleridir. $P$ kompakt ise kapalı yüzey, @thm:fuch-poincare-polygon teoreminin ispatındaki gibi, $H/\Gamma$'dır. Genel olarak, sivri uçların her yörüngesi için yalnız bir tane olmak üzere $s$ noktayla birlikte $H/\Gamma$'dır. Bunu ispatsız ifade ediyoruz ve kullanmıyoruz. Demek ki imza $P$'ye değil, $\Gamma$'ya aittir.

## Alan

::: theorem thm:fuch-area (Bir Fuchs grubunun alanı) {lean="none: Mathlib has no hyperbolic area of a fundamental domain"}
$\Gamma$ bir Fuchs grubu olsun.

1. $\Gamma$'nın, sınırlarının alanı $0$ olan iki temel bölgesinin alanı aynıdır. $\Gamma$'nın sonlu $n$ indeksli bir alt grubu için bu alan, bunun $n$ katıdır.
2. $\Gamma$'nın bir temel çokgeni ve $(g; m_1, \dots, m_r; s)$ imzası varsa bu alan şudur:
$$ 2 \pi \Big( 2g - 2 + s + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:fuch-area}
3. Cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyinin hiperbolik alanı $2 \pi (2g - 2)$'dir.
:::

::: proof
1. Bölgeler $A$ ve $B$ olsun. @thm:fuch-discrete gereğince $\Gamma$ sayılabilirdir. $A \cap gB$ kümeleri $A$'yı örter ve alanı $0$ olan kümelerde üst üste biner; aynısı $B \cap g^{-1} A = g^{-1}(A \cap gB)$ için de geçerlidir. Otomorfizmalar alanları korur (@prop:unfm-area). Demek ki iki alan da $\sum_g \operatorname{area}(A \cap gB)$'ye eşittir. $h_1, \dots, h_n$, $\Gamma'$ alt grubunun $\Gamma' h_i$ yan kümelerinin temsilcileri ise $h_1 A \cup \dots \cup h_n A$, $\Gamma'$'nın bir temel bölgesidir.
2. $P$'nin $2k$ kenarı ve $H$'de $V$ köşe devri olsun. Kapalı yüzeyin $V + s$ köşesi, $k$ ayrıtı ve yalnız bir yüzü vardır, dolayısıyla $V + s - k + 1 = 2 - 2g$'dir. Açı toplamları $\frac{2 \pi}{m}$'dir; burada imzada sayılmayan devirler için $m = 1$'dir. Sonsuzdaki köşeler için açı toplamları $0$'dır. @cor:fuch-polygon-area gereğince alan şudur:
$$ (2k - 2) \pi - \sum \frac{2 \pi}{m} = 2 \pi \Big( k - 1 - V + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) , $$
ve $k - 1 - V = 2g - 2 + s$'dir.
3. Yüzey $H/\Gamma$'dır; burada $\Gamma$ bir Fuchs grubudur ve eliptik elemanı yoktur. @thm:fuch-dirichlet gereğince bir Dirichlet bölgesi kompakttır. Onun içi, tümleyeninin alanı $0$ olan bir küme üzerine izometrik olarak gönderilir. İmzanın kapalı yüzeyi $H/\Gamma$'nın kendisidir, dolayısıyla cinsi $g$'dir ve $s = r = 0$'dır.
:::

Bu, Kısım 9.7'nin duyurduğu formülü ispatlar. Modüler grup için $F$'nin açıları $0$, $\frac{\pi}{3}$, $\frac{\pi}{3}$ ve $i$'de $\pi$'dir. Alanı $2 \pi - \frac{5 \pi}{3} = \frac{\pi}{3}$'tür. Devirler $\{ \infty \}$, $\{ i \}$ ve $\{ \rho, \rho + 1 \}$'dir, dolayısıyla $k = 2$, $g = 0$'dır ve imza $(0; 2, 3; 1)$'dir. Bir Fuchs grubunun temel çokgeni olmayabilir; örneğin aşikâr grubun yoktur. Siegel, alanı sonlu olan bir Dirichlet bölgesinin sonlu sayıda kenarı olduğunu ispatladı [@siegel1945]. Bunu kullanmıyoruz.

::: proposition prop:fuch-least-area (En küçük alan) {lean="none: the proof uses the area formula for a Fuchsian group, which needs hyperbolic area that Mathlib does not have"}
$\Gamma$'nın, alanı $A$ olan bir temel çokgeni olsun. O zaman $A \geq \frac{\pi}{21}$'dir; eşitlik ancak ve ancak imza $(0; 2, 3, 7)$ ise vardır ve $\Delta(2, 3, 7)$'nin imzası budur. $s \geq 1$ ise $A \geq \frac{\pi}{3}$'tür; eşitlik ancak ve ancak imza, modüler grubun $(0; 2, 3; 1)$ imzası ise vardır.
:::

::: proof
$s = 0$ ise $\frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$'dır. @thm:brc-hurwitz-bound teoreminin ispatı, $g \geq 0$ ve $m_i \geq 2$ tam sayılarıyla bu biçimde olan pozitif bir sayının en az $\frac{1}{42}$ olduğunu, eşitliğin de ancak ve ancak $(0; 2, 3, 7)$ için bulunduğunu gösterir. @prop:fuch-triangle-groups gereğince $\Delta(2, 3, 7)$ grubunun $k = 2$ ve $V = 3$ olan bir temel çokgeni vardır, dolayısıyla $g = 0$'dır; açı toplamları $m_i = 2, 3, 7$ verir.

$s \geq 1$ olsun. $g \geq 1$ ya da $s \geq 3$ ise $\frac{A}{2 \pi} \geq 1$'dir. $g = 0$ ve $s = 2$ ise, toplam pozitif olduğundan, $\frac{A}{2 \pi} = \sum (1 - \frac{1}{m_i}) \geq \frac{1}{2}$'dir. $g = 0$ ve $s = 1$ olsun, dolayısıyla $\frac{A}{2 \pi} = - 1 + \sum (1 - \frac{1}{m_i})$'dir. Bu pozitif olduğundan $r \geq 2$'dir. $r \geq 3$ için en az $\frac{1}{2}$'dir. $r = 2$ için $1 - \frac{1}{m_1} - \frac{1}{m_2}$'dir ve $m_1 = m_2 = 2$ dışlanır. Demek ki en az $1 - \frac{1}{2} - \frac{1}{3} = \frac{1}{6}$'dır ve eşitlik yalnızca $2$ ile $3$ için vardır.
:::

## Yine Hurwitz sınırı

Kısım 2.7, cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyinin sonlu bir otomorfizmalar grubunun en çok $84(g - 1)$ elemanı olduğunu ispatladı. Şimdi bütün otomorfizmaların grubunun her zaman sonlu olduğunu, dolayısıyla sınırın onun için de geçerli olduğunu gösteriyoruz.

::: proposition prop:fuch-hurwitz-area (Kompakt bir hiperbolik yüzeyin otomorfizmaları) {lean="none: the proof uses the Hurwitz bound and the area of a Fuchsian group, which Mathlib does not have"}
$X$, cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyi olsun. O zaman $\operatorname{Aut}(X)$ sonludur ve en çok $84(g - 1)$ elemanı vardır.
:::

::: proof
@thm:unfm-quotients teoremindeki gibi $X = H/\Gamma$ olsun. Bu teoremin ispatının 3. maddesi gereğince $X$'in her otomorfizması, $H$'nin $h \Gamma h^{-1} = \Gamma$ olan bir $h$ otomorfizmasına yükselir ve böyle her $h$, $X$'in bir otomorfizmasını verir. Bu, ancak ve ancak $h \in \Gamma$ ise birim dönüşümdür. Demek ki $N = \{ h : h \Gamma h^{-1} = \Gamma \}$ ile $\operatorname{Aut}(X) \cong N/\Gamma$'dır.

*$N$ ayrıktır.* Aksi hâlde $h_n \to 1$ olan $h_n \in N$, $h_n \neq 1$ vardır. $\Gamma \cong \pi_1(X)$ grubu değişmeli değildir (@exr:svk-genus-onto-free), dolayısıyla $\gamma_1 \gamma_2 \neq \gamma_2 \gamma_1$ olan $\gamma_1, \gamma_2 \in \Gamma$ vardır. Ayrık $\Gamma$ grubunun $h_n \gamma_j h_n^{-1}$ elemanları $\gamma_j$'ye yakınsar. Demek ki büyük $n$'ler için $\gamma_j$'ye eşittirler ve $\gamma_1$, $\gamma_2$ aynı $h = h_n \neq 1$ ile değişmelidir. $h$ ile değişmeli olan bütün elemanların birbiriyle değişmeli olduğunu göstereceğiz; bu bir çelişkidir. @prop:fuch-trace-types içindeki normal biçimleri kullanırız. $h$ eliptik ise böyle bir eleman aynı $p$ noktasını sabit bırakır, dolayısıyla $p$ çevresinde bir dönmedir. $h(z) = z \pm 1$ ise $\infty$'u sabit bırakır ve bir ötelemedir. $h(z) = \lambda z$ ise $\{ 0, \infty \}$'u korur; bir $- \mu/z$ dönüşümü $h$ ile değişmeli değildir, dolayısıyla eleman $\mu z$'dir.

*Alanlar.* $E$, $N$'nin $p$ merkezli bir Dirichlet bölgesi olsun. $\Gamma$'nın, kompakt olan $D_p$ Dirichlet bölgesinin içindedir. Demek ki $E$, $N$'nin bir temel çokgenidir ve alanı $A \geq \frac{\pi}{21}$'dir. $h_1, \dots, h_n$ farklı $\Gamma h_i$ yan kümelerindeyse $h_i E$ kümelerinin içleri $X$'te ayrık kümelere gider. Demek ki $n A \leq 2 \pi (2g - 2)$'dir ve
$$ |\operatorname{Aut}(X)| = |N/\Gamma| \leq \frac{4 \pi (g - 1)}{\pi/21} = 84 (g - 1) . $$
:::

::: example ex:fuch-genus-three (168 otomorfizması olan bir yüzey)
$\bar{S}$ ve $\bar{T}$, $S$'nin ve $T$'nin $\operatorname{PSL}(2, \mathbb{F}_7)$'deki görüntüleri olsun. O zaman $\bar{S}^2 = 1$, $(\bar{S} \bar{T})^3 = 1$ ve $\bar{T}^7 = 1$'dir. $\bar{S}$ ile $\bar{S} \bar{T}$'nin çarpımı $\bar{T}$'dir. Demek ki @prop:fuch-triangle-groups içindeki bağıntılar gereğince $\Delta(2, 3, 7)$'den $\operatorname{PSL}(2, \mathbb{F}_7)$ üzerine, $x \mapsto \bar{S}$ ve $y \mapsto \bar{S} \bar{T}$ olan bir homomorfizma vardır. $\Gamma$ onun çekirdeği olsun. @thm:fuch-poincare-polygon teoreminin 2. maddesi gereğince $\Delta(2, 3, 7)$'nin eliptik bir elemanı $x$, $y$ ya da $xy$'nin bir kuvvetine eşleniktir ve bunların mertebeleri, görüntülerininkilerle aynı olan $2$, $3$, $7$'dir. Demek ki $\Gamma$'nın eliptik elemanı yoktur. İndeksi $168$'dir, dolayısıyla $X = H/\Gamma$ kompakttır ve alanı $168 \cdot \frac{\pi}{21} = 8 \pi$'dir. Demek ki $X$'in cinsi $3$'tür ve $84 \cdot 2 = 168$ sınırına ulaşır. $336$ üçgenden, yani $24$ yedigenden oluşur (@fig:fuch-klein). $X$'in Klein kuartiği olduğu bilinir [@klein1879; @elkies1999]. Bunu ispatlamıyoruz.
:::

::: check chk:fuch-area
1. $(1; 2)$ imzası için alanı bulun ve hiçbir $(0; m_1, m_2)$ imzasının ortaya çıkmadığını gösterin.
2. Cinsi $2$ olan kompakt bir $X$ yüzeyinin, asal $p$ mertebeli, sabit noktası olmayan bir $\neq 1$ otomorfizması olduğunu varsayın. Bunun olamayacağını gösterin.
3. Modüler bölgenin alanı $\frac{\pi}{3}$'tür. $\Gamma(7)$'nin bir temel bölgesinin alanını bulun.
:::

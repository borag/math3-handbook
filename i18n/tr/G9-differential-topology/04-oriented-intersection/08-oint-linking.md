---
title: Kenetlenme
source: content/G9-differential-topology/04-oriented-intersection/08-oint-linking.md
source_hash: "7634c270"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir zincirin iki halkası birbirinden çekilip ayrılamaz. Uzayda iki eğri kapalıdır, ayrıktır ve boyutları için $1 + 1 < 3$ olur, bu yüzden bir kesişim sayıları yoktur. Ama eğrilerden biri bir diski sınırlıyorsa öbürü bu diskin içinden geçebilir. Geçişlerin işaretli sayısı diske bağlı değildir. Bu sayıyı, disk gerektirmeyen bir dereceyle tanımlarız.

## Sayı

::: definition def:oint-linking-number (Kenetlenme sayısı) {lean="none: Mathlib has no degree of maps between manifolds"}
$K$ ve $L$, boyutları $k$ ve $l$ olan, sınırı olmayan kompakt yönlendirilmiş manifoldlar olsun; burada $k + l \geq 1$ olsun. Bunlar $\mathbb{R}^{k + l + 1}$ uzayının ayrık altmanifoldları olsun. $K$ ile $L$'nin **kenetlenme sayısı** (linking number) şu derecedir:
$$ \operatorname{lk}(K, L) = \deg \lambda , \qquad \lambda \colon K \times L \to S^{k + l} , \quad \lambda(x, y) = \frac{y - x}{|y - x|} . $$ {#eq:oint-linking}
Burada $K \times L$ çarpım yönlendirmesini taşır. İki ayrık sürekli dönüşüm $K \to \mathbb{R}^{k + l + 1}$ ve $L \to \mathbb{R}^{k + l + 1}$ için sayı aynı formülle tanımlanır.
:::

*Bir değişmezdir.* Her iki dönüşüm sürekli olarak hareket eder ve birbirinden ayrık kalırsa $\lambda$ bir homotopiyle değişir ve sayı aynı kalır. Bu sırada bir eğri kendisini bile kesebilir.

*Neredeyse simetriktir.* $(y, x) \mapsto (x - y)/|x - y|$ dönüşümü, çarpanların yer değiştirmesi, ardından $\lambda$ ve ardından antipodal dönüşümdür. Yer değiştirmenin ve antipodal dönüşümün işaretleri $(-1)^{kl}$ ve $(-1)^{k + l + 1}$ olur (@prop:drc-antipodal). Buna göre
$$ \operatorname{lk}(L, K) = (-1)^{(k + 1)(l + 1)} \operatorname{lk}(K, L) . $$ {#eq:oint-linking-swap}
$\mathbb{R}^3$ içindeki iki eğri için işaret $+1$'dir.

::: proposition prop:oint-linking-bound (Kenetlenme ve sınırlanan bir manifold) {lean="none: Mathlib has no degree of maps between manifolds"}
$K$ ve $L$, @def:oint-linking-number içindeki gibi olsun. $W$, boyutu $k + 1$ olan ve $\partial W = K$ koşulunu sağlayan kompakt yönlendirilmiş bir manifold olsun. $F \colon W \to \mathbb{R}^{k + l + 1}$ ise $K$ üzerinde içerme dönüşümü olan ve $L$'ye transversal olan pürüzsüz bir dönüşüm olsun. O zaman
$$ \operatorname{lk}(K, L) = (-1)^{k + 1} \sum_{F(w) \in L} \operatorname{sign}(w) , $$ {#eq:oint-linking-bound}
burada $\operatorname{sign}(w)$ ters görüntü yönlendirmesidir: önce $dF(T_wW)$, sonra $T L$. Özel olarak, $K$ kompakt yönlendirilmiş bir $W \subset \mathbb{R}^{k + l + 1} \setminus L$ manifoldunu sınırlıyorsa $\operatorname{lk}(K, L) = 0$ olur.
:::

::: proof
$\Psi \colon W \times L \to \mathbb{R}^{k + l + 1}$, $\Psi(w, y) = y - F(w)$ olsun. Her iki tarafın boyutu $k + l + 1$'dir. $W \times L$'nin sınırı, çarpım yönlendirmesiyle $K \times L$'dir, çünkü $W$'nin dışa doğru vektörü önce gelir. Orada $\Psi$'nin sıfırı yoktur ve $\Psi/|\Psi| = \lambda$ olur. $\Psi$'nin sıfırları, $F(w) \in L$ olan $(w, F(w))$ ikilileridir. $A$ ve $C$'nin sütunları, $T_wW$ ve $T_yL$'nin pozitif tabanlarının görüntüleri olsun. O zaman $d\Psi$'nin matrisi $\begin{pmatrix} -A & C \end{pmatrix}$ olur ve
$$ \det \begin{pmatrix} -A & C \end{pmatrix} = (-1)^{k + 1} \det \begin{pmatrix} A & C \end{pmatrix} . $$
Bu, $0$ değildir, çünkü $F \pitchfork L$. $\det \begin{pmatrix} A & C \end{pmatrix}$ determinantının işareti $\operatorname{sign}(w)$'dir. Demek ki iddia, $\Psi$ için @lem:oint-direction ile verilen sonuçtur.
:::

$\mathbb{R}^3$ içindeki bir $K$ eğrisi için çarpan $+1$'dir: *kenetlenme sayısı, $L$'nin $K$ ile sınırlanan bir yüzeyin içinden kaç kez geçtiğini işaretli olarak sayar*. @fig:oint-linking bir disk gösteriyor. Sağ el kuralına göre, parmaklar $K$'yi izlerken $L$ başparmağın yönünde gidiyorsa geçiş pozitiftir.

::: figure fig:oint-linking {fig=g9-oint-linking width=0.95}
$K$ eğrisi bir diski sınırlar. (a) $L$ diskin içinden bir kez, $+1$ işaretiyle geçer. Bu yüzden $\operatorname{lk}(K, L) = 1$. (b) $L$ iki kez, $+1$ ve $-1$ işaretleriyle geçer. Bu yüzden $\operatorname{lk}(K, L) = 0$ ve burada $L$ çekilip çıkarılabilir.
:::

## Gauss'un integrali

@lem:oint-degree-homology gereğince bir derece bir integraldir. Bu, eğriler için Gauss'un 1833'te yazdığı bir formülü verir.

$K$ ve $L$, $\mathbb{R}^3$ içinde $x(s)$ ve $y(t)$ parametrelemeleriyle verilen kapalı eğriler olsun. $S^2$'nin alan formu $\sigma_u(a, b) = \det(u, a, b)$'dir ve integrali $4\pi$'dir. $r = y(t) - x(s)$ olsun, yani $\lambda = r/|r|$. $\lambda$'nın türevleri, $r$'nin türevlerinin $|r|$'ye bölümü ile $r$'nin katlarının toplamıdır ve bu katların determinantta bir etkisi yoktur. Buna göre
$$ \lambda^* \sigma (\partial_s, \partial_t) = \frac{\det(r, \partial_s r, \partial_t r)}{|r|^3} = \frac{\det(y - x, -x', y')}{|y - x|^3} = \frac{\det(x - y, x', y')}{|x - y|^3} . $$
Dolayısıyla
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \oint_K \oint_L \frac{\det \bigl( x(s) - y(t), \, x'(s), \, y'(t) \bigr)}{|x(s) - y(t)|^3} \, dt \, ds . $$ {#eq:oint-gauss}
Buna **Gauss kenetlenme integrali** (Gauss linking integral) denir. Sağ taraf bir tam sayıdır, oysa formüldeki hiçbir şey bunu göstermez.

::: example ex:oint-hopf-link (Hopf halkası)
$K$, $x(s) = (\cos s, \sin s, 0)$ birim çemberi olsun; $L$ de onun merkezinden geçen $y(t) = (1 + \cos t, 0, \sin t)$ çemberi olsun. Bunlar ayrıktır.

*Diskle.* $K$, $(\mathbf{e}_1, \mathbf{e}_2)$ tabanını taşıyan birim diskin sınırıdır. $L$, $z = 0$ düzlemiyle $t = 0$ için diskin dışındaki $(2, 0, 0)$ noktasında, $t = \pi$ için de $\mathbf{0}$ noktasında buluşur. Orada $y'(\pi) = (0, 0, -1)$'dir, bu yüzden işaret $\det(\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_3) = -1$ determinantının işaretidir. @prop:oint-linking-bound gereğince $\operatorname{lk}(K, L) = -1$. $L$ öbür yönde ilerlerse sayı $1$ olur.

*İntegralle.* Determinantın ve uzaklığın hesabı şunu verir:
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \int_0^{2\pi} \!\! \int_0^{2\pi} \frac{\cos t - \cos s - \cos s \cos t}{\bigl( 3 + 2\cos t - 2\cos s \, (1 + \cos t) \bigr)^{3/2}} \, dt \, ds . $$ {#eq:oint-hopf-integral}
Fonksiyon pürüzsüz ve periyodiktir, bu yüzden yamuk kuralı hızlı yakınsar. Her yönde $64$ noktayla Kısım 4.9'daki program $-1.000000000000$ bulur.
:::

::: example ex:oint-spheres-link (Bir nokta ve bir küre)
Tanım, $\mathbb{R}^{k + 1}$ içindeki bir $K = S^{k}$ küresini ve $l = 0$ durumunu da kapsar; o zaman $L$ işaretli noktalardan oluşan sonlu bir kümedir. Açık yuvarda bulunan, işareti $+1$ olan bir $y$ noktası için, $W$ yuvarına uygulanan @prop:oint-linking-bound $\operatorname{lk}(S^k, y) = (-1)^{k + 1}$ verir; yuvarın dışındaki $y$ için ise sayı $0$'dır. Öbür sırayla @eq:oint-linking-swap $\operatorname{lk}(y, S^k) = (-1)^{k+1}(-1)^{k + 1} = 1$ verir. Bu, $S^k$'nin $y$ etrafındaki dolanım sayısıdır. Demek ki dolanım sayısı kenetlenmenin bir durumudur ve @def:mint-winding-number onun mod $2$ değeridir.
:::

::: pitfall pit:oint-linking (Öbürünün içinden geçen bir eğri)
$\mathbb{R}^3$ içindeki iki eğri, bir hareket boyunca birbirinden ayrık kalmalıdır. $L$'nin bir parçası $K$'yi bir kez keserek geçerse $\operatorname{lk}(K, L)$ sayısı $1$ ya da $-1$ kadar değişir. Gerçekten de $L$, $K$ ile sınırlanan bir diskle bir geçiş kazanır ya da kaybeder. İki eğri için $K$ ile $L$'nin sırası önemli değildir. Başka boyutlarda, @eq:oint-linking-swap içindeki işaret nedeniyle önemli olabilir; @prop:oint-symmetry içindeki $S \cdot Z$ ve $Z \cdot S$ için de böyledir.
:::

İki eğri çekilip ayrılabiliyorsa kenetlenme sayıları $0$'dır. Karşıtı yanlıştır ve Kısım 4.9 bir örnek gösterir. Bölüm 8 daha yüksek boyutlu kenetlenme sayılarını kullanır: G5'teki Hopf değişmezi, iki ters görüntünün kenetlenme sayısıdır.

::: check chk:oint-linking
1. $K$ ve $L$ aynı düzlemde iki ayrık çember olsun. $\operatorname{lk}(K, L)$ kaçtır?
2. Hangi $k = l$ boyutlarında $K$ ile $L$'nin sırası önemlidir?
3. $K$, $x^2 + y^2 = 1$, $z = 0$ çemberi olsun. Bir $L$ eğrisi $z$ ekseni boyunca $3$ kez yukarı doğru gider ve uzakta kapanır. $\operatorname{lk}(K, L)$ ve $\operatorname{lk}(-K, L)$ kaçtır?
:::

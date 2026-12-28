---
title: Kaydırmalar
source: content/G9-differential-topology/07-handle-decompositions/06-hndl-slides.md
source_hash: "d7a65442"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yapıştırma dönüşümünün bir izotopisi manifoldu değiştirmez (@prop:hndl-isotopy). Bir kulbun yapıştırma küresi, aynı indeksli başka bir kulbun üzerinden geçip öbür tarafta aşağı da inebilir. Bu bir kaydırmadır. Matrislerde bir sütunu başka bir sütuna ekler.

## Bir kaydırma ne yapar

$h_1, \dots, h_c$, $\lambda \geq 1$, $\lambda$-kulplarının $W_{(\lambda-1)}$'in üst sınırına $\varphi_1, \dots, \varphi_c$ dönüşümleriyle aynı anda yapıştırıldığı sıralı bir ayrışım kullanıyoruz. $i$'yi sabit tutalım. $Y$, $W_{(\lambda-1)}$ ile $h_i$ dışındaki bütün $\lambda$-kulplarının oluşturduğu manifold, $N$ de $Y$'nin üst sınırı olsun. $N$, $j \neq i$ için $B_j$ kuşak kürelerini içerir. $\varphi_i^r$, $0 \leq r \leq 1$, $N$ içinde yapıştırma dönüşümlerinin bir izotopisi olsun; $\varphi_i$'de başlasın ve görüntüsü diğer kulplarla kesişmeyen bir $\varphi_i'$ dönüşümünde bitsin. Yapıştırma küresinin *izi* şudur:
$$ F \colon [0, 1] \times S^{\lambda-1} \to N , \qquad F(r, u) = \varphi_i^r(u, 0) . $$ {#eq:hndl-track}
İz, iki ucunda da kuşak küreleriyle kesişmez. Bu yüzden $m_j = I(F, B_j)$ sayıları, $[0, 1] \times S^{\lambda-1}$ üzerindeki çarpım yönlendirmesiyle tanımlıdır ve uçları sabit tutan homotopiler bu sayıları değiştirmez.

::: definition def:hndl-slide (Kulp kaydırma) {lean="none: Mathlib has no handle decompositions"}
İz, $B_j$ kuşak küresini tek bir noktada ve transversal olarak kessin, başka hiçbir kuşak küresini kesmesin. O zaman yapıştırma dönüşümü $\varphi_i'$ olan $h_i'$ kulbunun, $h_i$'den $h_j$ üzerinden bir **kulp kaydırma** (handle slide) ile elde edildiğini söyleriz. Kaydırmanın *işareti* $m_j = \pm 1$ sayısıdır.
:::

@fig:hndl-slide, $2$ boyutta $\lambda = 1$ durumunu gösteriyor. $h_i$'nin yapıştırma küresi bir nokta çiftidir ve bu noktalardan biri hareket eder.

::: figure fig:hndl-slide {fig=g9-hndl-slide width=1.0}
Bir yüzeyde bir kaydırma. (a) Bir disk üzerinde $h_i$ ve $h_j$ şeritleri. (b) $h_i$'nin bir ucu $h_j$'nin kenarı boyunca yukarı çıkar. $h_j$'nin kuşak küresini keser; bu küre, şeridin kenarlarının ortasındaki iki noktadan oluşur. (c) Uç, $h_j$'nin öbür ayağının yanında aşağı iner.
:::

Genel olarak $\varphi_i'$ şöyle görünür. Kesişmeden kısa süre önce $S_i$ küresinin küçük bir diski, $h_j$'nin bir $D^\lambda \times w_0$ lifinin ortasının yakınında, lifin bir tarafında bulunur. Kesişmeden sonra onu, @thm:hndl-rearrangement ispatındaki gibi, radyal yönde kulbun dışına iteriz. O zaman disk, küçük bir disk dışında $S^{\lambda-1} \times w_0$ küresini örter. Demek ki $S_i'$, $S_j$'nin paralel bir kopyasına ince bir tüple birleştirilmiş $S_i$'dir.

::: proposition prop:hndl-slide (Kaydırmalar sütun işlemleridir) {lean="none: Mathlib has no handle decompositions"}
Yukarıdaki durumda $E_{ji}$, $j$ satırı ile $i$ sütunundaki elemanı $1$, diğer yerlerdeki elemanları $0$ olan matris olsun ve şunu tanımlayalım:
$$ P = I + \sum_{j \neq i} m_j E_{ji} . $$ {#eq:hndl-slide-matrix}

1. $W_{(\lambda)}$, $h_i'$ kulbunun $h_i$'nin yerine geçtiği $W_{(\lambda)}'$ manifolduna difeomorftur. Difeomorfizma, $h_i \to h_i'$ üzerinde ve $N$'nin bir komşuluğunun dışında özdeşliktir. Sonraki kulplar $W_{(\lambda)}'$ manifolduna, eskilerine karşılık gelen dönüşümlerle yapıştırılır ve sonuç $W$'dir.
2. Yeni ayrışımın matrisleri şunlardır:
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hndl-slide-action}
ve diğerleri değişmez. Demek ki $D_\lambda$'nın $i$ sütunu, $i$ sütunu artı $\sum_j m_j \cdot$ $j$ sütunu olur ve her $j \neq i$ için $D_{\lambda+1}$'in $j$ satırı, $j$ satırı eksi $m_j \cdot$ $i$ satırı olur.
3. $\gamma$, $N$ içinde $S_i$ üzerinde başlayan, $B_j$ üzerinde biten, $S_i$ ve kuşak küreleriyle başka hiçbir yerde kesişmeyen ve uçlarında $S_i$ ile $B_j$'ye teğet olmayan gömülü bir yay olsun. O zaman $h_i$'nin $h_j$ üzerinden $\gamma$ boyunca bir kaydırması vardır. $2 \leq \lambda \leq n - 2$ için her iki işaret de mümkündür ve $S_i$ ile $B_j$, $N$'nin aynı bileşeninde bulunuyorsa böyle bir yay vardır.
:::

::: proof
*Madde 1.* @thm:tubn-isotopy-extension gereğince $N$'nin, $\varphi_i^r = \Psi_r \circ \varphi_i$ koşulunu sağlayan bir $\Psi_r$ çevreleyen uzay izotopisi vardır. $N$'nin $Y$ içindeki bir $\kappa$ yakası ile $0$ yakınında $1$, $s \geq \delta$ için $0$ olan pürüzsüz bir $\chi$ alalım ve şunu tanımlayalım:
$$ \alpha(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s) \ \text{ şunun üzerinde: } Y , \qquad \alpha = \mathrm{id} \colon h_i \to h_i' . $$
@lem:hndl-side gereğince bu bir $\alpha \colon Y \cup h_i \to Y \cup h_i'$ difeomorfizmasıdır. $\psi$ sonraki bir kulbun yapıştırma dönüşümü ise, bu kulbu $W_{(\lambda)}'$ manifolduna $\alpha \circ \psi$ ile yapıştırırız.

*Madde 2, $D_\lambda$ matrisi.* İz, $Y$ içinde bir homotopidir. Uçlarını $W_{(\lambda-1)}$'in içine ittikten sonra $H_\lambda(Y, W_{(\lambda-1)})$ içinde bir $[F]$ sınıfı tanımlar ve bu sınıfın sınırı $[S_i'] - [S_i]$ olur, çünkü $[0, 1]$ aralığının bitiş noktası $1$, başlangıç noktası $0$'dır. Grubun tabanı $e_j$, $j \neq i$, elemanlarıdır. @thm:hndl-boundary-operator ispatındaki gibi, $e_j$'nin katsayısı $c_j \circ F$'nin derecesidir; burada $c_j$, $h_j$'nin dışındaki her şeyi bir noktaya büzer. Bu derece $I(F, B_j) = m_j$'dir. Demek ki $[F] = \sum_j m_j e_j$ ve $H_{\lambda-1}(W_{(\lambda-1)})$ içinde şu geçerlidir:
$$ [S_i'] = [S_i] + \sum_{j \neq i} m_j [S_j] . $$ {#eq:hndl-slide-class}
Bu sınıfların $C_{\lambda-1}$ içindeki görüntüleri $D_\lambda'$ ve $D_\lambda$ matrislerinin sütunlarıdır.

*Madde 2, $D_{\lambda+1}$ matrisi.* $\alpha$'yı, $Y$'yi hareket ettirmeyen bir dönüşümle karşılaştırıyoruz. $g \colon Y \cup h_i \to Y \cup h_i'$, $Y$ üzerinde özdeşlik olsun, $h_i$ üzerinde ise şöyle verilsin:
$$ g(x, y) = (2x, y) \in h_i' \ \text{ şunun için: } |x| \leq \tfrac12 , \qquad g(x, y) = \varphi_i^{2 - 2|x|}\bigl( \tfrac{x}{|x|}, y \bigr) \in N \ \text{ şunun için: } |x| \geq \tfrac12 . $$ {#eq:hndl-slide-map}
$|x| = \frac12$ için her iki formül de aynı değeri verir ve $|x| = 1$ için $\varphi_i$'yi elde ederiz. $g$ ve $\alpha$ dönüşümleri homotoptur. $a \in [0, 1]$ için $Y$ üzerinde $\kappa(p, s) \mapsto \kappa(\Psi_{a\chi(s)}(p), s)$ dönüşümünü kullanın. $h_i$ üzerinde $|x| \leq \frac{1+a}{2}$ olan iç kısım, yarıçap değiştirilerek $h_i'$ kulbuna gönderilsin; geri kalan kısım ise $r$, $1$'den $a$'ya inerken $\varphi_i^{r}$ ile gönderilsin. Bu, $a = 0$ için $g$, $a = 1$ için $\alpha$'dır.

Demek ki $\alpha$ ve $g$ homolojide aynı dönüşümleri verir. $g$ dönüşümü $W_{(\lambda-1)}$'i kendisine, $j \neq i$ için $e_j$'yi $e_j$'ye, $e_i$'yi de yeni özün, ters yönde katedilen izle birlikte oluşturduğu sınıfa gönderir. Demek ki $g_* e_i = e_i' - \sum_j m_j e_j$. $g_*$'ın bu iki tabandaki matrisi $P^{-1}$'dir. $S_\beta$ bir $(\lambda+1)$-kulbunun yapıştırma küresi ise yeni yapıştırma küresi $\alpha(S_\beta)$'dır. Onun $C_\lambda' = H_\lambda(W_{(\lambda)}', W_{(\lambda-1)})$ içindeki sınıfı, eski sınıfın $g_*$ altındaki görüntüsüdür. Bu, $D_{\lambda+1}'$ için olan iddiadır.

*Madde 3.* $\gamma$'nın bir tüpünü, yani $\gamma$ yakınında $|v|, |w| < 3$ olan ve şunları sağlayan $(t, v, w) \in \mathbb{R} \times \mathbb{R}^{\lambda-1} \times \mathbb{R}^{n-\lambda-1}$ koordinatlarını seçin:
$$ \gamma = \{ (t, 0, 0) : 0 \leq t \leq 1 \} , \qquad S_i = \{ t = 0, w = 0 \} , \qquad B_j = \{ t = 1, v = 0 \} . $$ {#eq:hndl-finger-chart}
Böyle bir tüp vardır: yayın normal demeti aşikârdır ve uçlarında çatıyı, $v$ $S_i$'ye, $w$ da $B_j$'ye ait olacak şekilde önceden belirleyebiliriz. $\chi \colon [0, \infty) \to [0, 1]$ pürüzsüz olsun ve $\chi(0) = 1$, $a > 0$ için $\chi(a) < 1$, $a \geq 1$ için $\chi(a) = 0$ olsun. $S_i$'nin
$$ (0, v, 0) \mapsto (\tfrac32 r \chi(|v|^2), v, 0) , \qquad 0 \leq r \leq 1 , $$ {#eq:hndl-finger}
izotopisi $B_j$ ile yalnızca $v = 0$ ve $r = \frac23$ için kesişir. Oradaki hız $\partial/\partial t$'nin pozitif bir katıdır ve $v$ yönleri hareket eden küreye teğettir, bu yüzden kesişme transversaldir. @thm:tubn-isotopy-extension gereğince izotopi $\varphi_i$'ye genişler. Sonunda küre, kuşak küreleriyle kesişmez. @thm:hndl-rearrangement ispatındaki gibi, yapıştırma dönüşümünü inceltir ve onu hiçbir kuşak küresini kesmeden bütün $h_j$ kulplarının dışına iteriz. Bu, $\varphi_i'$ dönüşümünü verir.

İşaret ancak ve ancak $(\partial/\partial t, v)$ sonda $h_j$'nin özünün yönlendirmesine sahip ise $+1$'dir; burada $v$, başlangıçta $S_i$ için pozitif olan bir çatıdır. $2 \leq \lambda \leq n - 2$ olsun. O zaman $v$ ve $w$'nin her birinin en az bir koordinatı vardır. $\gamma$'nın sonunda $v$'nin bir yönünü ve $w$'nin bir yönünü değiştirirsek çatı, $\mathrm{GL}_{n-2}(\mathbb{R})$'nin aynı bileşeninde kalır. Bu yüzden başlangıçtaki çatıyla yine birleştirilebilir ve işaret öbür işaret olur. Kuşak kürelerinin $N$ içindeki koboyutu $\lambda \geq 2$, $S_i$'nin koboyutu $n - \lambda \geq 2$'dir. $N$ manifoldunun boyutu $n - 1 \geq 3$'tür. $S_i$ ile $B_j$'nin $N$'nin aynı bileşeninde bulunduğunu varsayalım. O zaman $S_i$'den $B_j$'ye, uçları $S_i$ ve $B_j$'ye teğet olmayan kısa gömülü yaylar olan bir yol vardır. Yolu uçlarının yakınında olduğu gibi tutun. @prop:trnv-discs ve onun ispatından sonraki açıklamanın söylediği gibi, küçük bir homotopi onu, $S_i$ ve kuşak küreleriyle yalnızca uçlarında kesişen gömülü bir $\gamma$ yayına dönüştürür.
:::

$W_{(\lambda-1)}$'in üst sınırı bağlantılıysa ve $2 \leq \lambda \leq n - 2$ ise $N$ üzerindeki koşul sağlanır. Çünkü kulpları yapıştırmak, koboyutu en az $2$ olan kürelerin tüplerini çıkarır ve yerlerine bağlantılı $D^\lambda \times S^{n-\lambda-1}$ parçalarını yapıştırır. $\lambda = 1$ için bir kaydırmanın işareti, $h_i$'nin iki ucundan hangisinin hareket ettiğine ve $h_j$ üzerinden hangi yönde geçtiğine bağlıdır.

::: pitfall pit:hndl-slide-row (Hangi satır değişir?)
$h_i$, $h_j$ üzerinden kayarsa $D_\lambda$'nın $i$ sütunu değişir, ama $D_{\lambda+1}$'de değişen $i$ satırı değil, $j$ satırıdır. $h_i$ üzerinden geçen plakalar artık $h_i'$ üzerinden geçer ve $h_j$ üzerinden geri dönmek zorundadır. $h_i$ üzerinden kaç kez geçtikleri aynı kalır.
:::

::: example ex:hndl-slide-klein (İki yarım dönüş)
Yan yana iki $h_1$, $h_2$ şeridi olan bir disk alın; her iki şeritte de bir yarım dönüş olsun. Bir de kapak ekleyin. Bu yüzey Klein şişesidir: $\mathbb{R}P^2 \# \mathbb{R}P^2$. @ex:hndl-projective-plane örneğindeki gibi kapak her şeridin üzerinden aynı yönde iki kez geçer, bu yüzden matrisler şunlardır:
$$ D_1 = \begin{pmatrix} 0 & 0 \end{pmatrix} , \qquad D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix} . $$
$h_1$'i $h_2$ üzerinden $+1$ işaretiyle kaydırın. O zaman $2$ satırı, $2$ satırı eksi $1$ satırı olur ve $D_2' = \begin{pmatrix} 2 \\ 0 \end{pmatrix}$ elde edilir. Buradan $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$ olduğunu okuruz. Yeni $h_1'$ şeridi, biri kendisinin, öbürü $h_2$'nin olmak üzere iki yarım dönüşten geçer, bu yüzden düz bir şerittir.
:::

## Bir ayrışımın matrisleri

Kaydırmalar matrisleri elemanter sütun ve satır işlemleriyle değiştirir. Yeni bir numaralama ve bir özün yeni bir yönlendirmesi, sütun ve satırların yerlerini ve işaretlerini değiştirir. $2 \leq \lambda \leq n - 2$ olsun ve $W_{(\lambda-1)}$'in üst sınırı bağlantılı olsun. O zaman bu adımlarla her $P \in \mathrm{GL}_c(\mathbb{Z})$ için $D_\lambda$'yı sağdan $P$ ile, $D_{\lambda+1}$'i soldan $P^{-1}$ ile çarpabiliriz, çünkü bu matrisler bu grubu üretir. Demek ki Smith normal biçiminin adımları kulpların hareketleridir. @sec:hndl-computing kısmı böyle adımların bir listesini tutar.

Bir matris işlemi hâlâ eksiktir. $1 \leq \lambda \leq n - 2$ için $D_{\lambda+1}$'e, kesiştikleri yerdeki elemanı $1$, diğer yerlerdeki elemanları $0$ olan bir satır ve bir sütun ekleyebiliriz. Bu, birbirini sadeleştiren bir kulp çiftidir.

::: proposition prop:hndl-standard-pair (Standart çift) {lean="none: Mathlib has no Morse functions"}
$W$, sınırı kompakt olan bir $n$-manifold, $q$, $\partial W$'nin bir noktası, $U$, $q$'nun $W$ içindeki bir komşuluğu ve $0 \leq \lambda \leq n - 1$ olsun. O zaman $W$, $W \cup h \cup h'$ manifolduna difeomorftur; burada $h$ bir $\lambda$-kulbu, $h'$ bir $(\lambda+1)$-kulbudur ve her ikisi de $U$'nun içinde yapıştırılır. $h'$ kulbunun yapıştırma küresi, $h$'nin kuşak küresiyle tek bir noktada ve transversal olarak kesişir. Difeomorfizma $U$'nun dışında özdeşliktir.
:::

::: proof
Bir dış yaka yapıştırın. Böylece $N = \partial W$ ve $t$ koordinatı ile $N \times \mathbb{R}$'ye ve $N$'nin $q$ yakınındaki $z = (x, y) \in \mathbb{R}^\lambda \times \mathbb{R}^{n-1-\lambda}$ koordinatlarına bakarız. Ölçek değiştirerek bu koordinatların, aşağıda seçeceğimiz bir $R$ sayısı ile, bütün $|z| \leq R$ için var olduğunu kabul edebiliriz.

*Kritik noktası olmayan bir fonksiyon.* $\rho$, $|z|^2$'nin pürüzsüz bir fonksiyonu olsun; $|z| \leq R/2$ yakınında $\rho = 1$, $|z| = R$ yakınında $\rho = 0$ olsun. $F_0 = t + \rho \cdot (|y|^2 - |x|^2)$ olsun ve bu fonksiyon $t$ ile devam ettirilsin. $\partial F_0/\partial t = 1$ olduğu için kritik nokta yoktur.

*İki kritik nokta.* $u \colon \mathbb{R} \to \mathbb{R}$ pürüzsüz bir fonksiyon olsun; $|t| \leq 2$ için $u(t) = t^3/3 - t$, $|t| > 1$ için $u' > 0$ ve $|t| \geq 3$ için $u(t) = t$ olsun. $c$, $|u(t) - t|$'nin maksimumu olsun. $\chi$, $\sigma = |z|^2$'nin pürüzsüz bir fonksiyonu olsun; küçük $\sigma$ için $1$, $\sigma \geq R^2/4$ için $0$ değerini alsın ve $|\chi'| \leq 8/R^2$ olsun. $R$'yi $8c/R^2 < 1$ olacak şekilde seçeriz. Şunu tanımlayalım:
$$ F = F_0 + \chi(|z|^2) \cdot (u(t) - t) . $$ {#eq:hndl-pair-function}
$\chi$'nin desteğinin dışında $\partial F/\partial t = 1$'dir. Destek üzerinde $\rho = 1$'dir ve $b = \chi'(|z|^2) (u(t) - t)$, $|b| < 1$, ile şunlar geçerlidir:
$$ \frac{\partial F}{\partial x} = 2(b - 1) \, x , \qquad \frac{\partial F}{\partial y} = 2(b + 1) \, y . $$
Demek ki bir kritik noktada $z = 0$'dır ve orada $\partial F/\partial t = u'(t)$'dir. Kritik noktalar $p = (t, z) = (1, 0)$ ve $p' = (-1, 0)$'dır. Bunların yakınında $F = u(t) - |x|^2 + |y|^2$'dir. $p$'de $u$ fonksiyonunun, değeri $-\frac23$ olan bir minimumu vardır, bu yüzden $p$'nin indeksi $\lambda$'dır. $p'$ noktasında, değeri $\frac23$ olan bir maksimumu vardır, bu yüzden $p'$ noktasının indeksi $\lambda + 1$'dir.

*Kulplar.* $F - t$ fonksiyonu sınırlıdır. $L$'yi, bütün $\{ F = \pm L \}$ kümeleri $\chi(u - t) = 0$ olan bölgede bulunacak kadar büyük seçin. Orada bu kümeler $N$ üzerinde grafiklerdir. Demek ki $W$, $\{ t \geq -2L \}$ dış yakasının $\{ F \leq -L \}$ kısmıyla birlikte de, $\{ F \leq L \}$ kısmıyla birlikte de, $\partial/\partial t$ boyunca itilerek $W$'ye difeomorftur. İki seviye arasındaki kısımda iki kritik nokta bulunur ve @thm:hndl-morse gereğince ikinci manifold, birinci manifolda önce bir $\lambda$-kulbu $h$, sonra bir $(\lambda+1)$-kulbu $h'$ yapıştırılarak elde edilir. $|z| \geq R$ için $F = t$'dir ve alan $\partial/\partial t$'dir, bu yüzden orada her iki manifold da aynı çarpım yakasıyla birlikte $W$'dir. Yakayı geri bastırmak, $U$'nun dışında özdeşlik olan bir difeomorfizma verir.

*Kesişme.* Gradyan benzeri bir alana ihtiyacımız var. $z = 0$ yakınında $\xi = (v(t), -x, y)$ alın; burada $t \neq \pm 1$ için $v(t) u'(t) > 0$ olsun ve $v$, $\pm 1$ yakınında, $u$'nun $\pm$ bir kare artı bir sabit olduğu koordinatta doğrusal olsun. Başka yerlerde, $t$ ve $|z|^2$ cinsinden bir birimin ayrışımı kullanarak, $F$'nin bu koordinatlardaki gradyanını, dışarıda da $\partial/\partial t$'yi alın. Bütün fonksiyonlar $\mathrm{O}(\lambda) \times \mathrm{O}(n - 1 - \lambda)$ altında simetriktir, bu yüzden $\xi$, $\{ x = 0 \}$'a ve $\{ y = 0 \}$'a teğettir. $p$'nin çıkan diski $t$ ve $y$ yönlerinde başlar, bu yüzden $\{ x = 0 \}$ içinde bulunur. $p'$ noktasının inen diski de aynı nedenle $\{ y = 0 \}$ içinde bulunur. Ortak noktaları $z = 0$ ekseni üzerindedir. Eksen üzerinde $\xi$, $p$ ile $p'$ arasında $t$'yi azaltacak yönde, $t > 1$ için artıracak yönde ve $t < -1$ için artıracak yönde ilerler. Demek ki $p$'nin çıkan diski eksenin $t > -1$ olan noktalarını, $p'$ noktasının inen diski ise $t < 1$ olan noktalarını içerir. $F = 0$ seviyesinde yalnızca $t = 0$ noktası her ikisinde birden bulunur. Bu noktanın yakınında seviyenin koordinatları $z$'dir, kuşak küresi $\{ x = 0 \}$, yapıştırma küresi $\{ y = 0 \}$'dır. Demek ki transversal olarak kesişirler.
:::

$\lambda = 0$ için bu, özel bir 1-kulpla @ex:hndl-ball-pair örneğidir. Çift, bir ayrışımın herhangi bir yerine konabilir. $1 \leq \lambda \leq n - 2$ olsun. O zaman küçük yuvarı, indeksi en çok $n - 1$ olan bütün yapıştırma dönüşümlerinden uzakta seçebiliriz. Demek ki özlerin uygun yönlendirmeleri için $D_{\lambda+1}$, kesiştikleri yerdeki elemanı $1$, diğer yerlerdeki elemanları $0$ olan yeni bir satır ve yeni bir sütun kazanır. Komşu matrisler sıfırlardan oluşan bir sütun ya da bir satır kazanır. Böyle bir çift yeniden çıkarılabilir de.

::: check chk:hndl-slides
1. @fig:hndl-slide içinde $h_i$ düz olsun ve $h_j$'de bir yarım dönüş olsun. $h_i'$ nedir?
2. $D_\lambda' D_{\lambda+1}'= 0$ eşitliğinin @eq:hndl-slide-action eşitliklerinden çıktığını gösterin.
3. $2 \leq \lambda \leq n - 2$ için neden her iki işaret de ortaya çıkabilir?
4. Kapalı bir manifolda, indeksleri $1$ ve $2$ olan yeni bir standart çift ekleniyor. $D_1$, $D_2$ ve $D_3$ matrisleri nasıl değişir?
:::

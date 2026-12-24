---
title: Çözümler
source: content/G17-geometric-group-theory/10-mapping-class-groups/solutions.md
source_hash: "ace5aa01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcgs-opening
1. $T^{-1}(\theta, t) = (\theta - t, t)$ olur. Dış çemberden iç çembere giden yolda $t$, $1$'den $0$'a iner, dolayısıyla açı büyür. Merkeze doğru büyüyen açılar yönünde yürüyen kişi sağa döner. Demek ki hangi taraftan gelirseniz gelin, $T^{-1}$ sağa döner.
2. Doğru parçası üzerindeki açı $\theta$'dan $\theta + 3$'e büyür. Demek ki tam sayı $3$'tür.
:::

::: answer chk:mcgs-curves
1. Burada $\binom pq = \binom32$ olur. $a = \binom10$ ile $|3 \cdot 0 - 2 \cdot 1| = 2$ kesişim noktası, $b = \binom01$ ile $|3 \cdot 1 - 2 \cdot 0| = 3$ kesişim noktası buluruz.
2. Hiç yoktur. Bir eğri küreyi iki diske keser. Bunlardan biri, işaretli üç noktanın en çok birini içerir.
:::

::: answer chk:mcgs-definition
1. $-1$ dönüşümü her eğrinin yönünü ters çevirir. $H_1(\mathbb{T})$ üzerinde $-1$ olarak etki eder, özdeşlik ise $1$ olarak etki eder. Yönsüz eğriler üzerindeki etki bu farkı görmez.
2. İki tür. Parçaların cinsleri $1$ ve $3$ ya da $2$ ve $2$'dir. @prop:mcgs-change, madde 3 gereğince cinsler belirleyicidir. Cinsi $0$ olan bir parça bir disk olurdu.
:::

::: answer chk:mcgs-twists
1. $T_a^3(b) = 3a + b$ ve $T_a^{-1}(b) = b - a$. @eq:mcgs-algebraic gereğince bunlar $b$'yi sırasıyla en az $3$ kez ve en az bir kez keser. Formül $|3| \cdot 1^2 = 3$ ve $|-1| \cdot 1^2 = 1$ verir.
2. $i(T_a^2(b), b) = 2 \cdot 3^2 = 18$.
:::

::: answer chk:mcgs-generators
1. @thm:mcgs-birman negatif bir Euler karakteristiği gerektirir, $(1, 0)$ için ise $2 - 2g - n = 0$ olur. Bu bir kayıp değildir, çünkü @thm:mcgs-torus, $(1, 1)$ için grubu doğrudan verir.
2. İki eğri eşit işaretlerle iki kez kesişir. İki kesişim noktası arasında $b$ sağa doğru $1$ ilerler ve $\frac12$ yükselir. $a$'nın bir yayı bu parçayı yukarı ya da aşağı doğru kapatır. Demek ki $c$'nin eğimi $\frac11$ ya da $\frac01$'dir. Her iki durumda da $a$'yı bir kez, $b$'yi bir kez keser.
:::

::: answer chk:mcgs-lantern
1. $L$, $S_2$ içinde bulunsun. Geri kalanın Euler karakteristiği $-2 - (-2) = 0$'dır. Bütün $d_j$'ler aşikâr değilse geri kalanın hiçbir parçası disk değildir, dolayısıyla geri kalan iki dairesel halkadan oluşur. Her dairesel halka $L$'nin çemberlerinden ikisini birleştirir. Biri $d_2$ ile $d_3$'ü birleştiriyorsa $y$ eğrisi $S_2$'yi ayırır. Öbür iki durumda aynı biçimde $z$ ya da $x$ ayırır. Demek ki yedi burgunun hepsinin birbirine eşlenik olduğu doğru değildir.
2. İndeksi $2$ olan bir alt grup normaldir. Bölümün mertebesi $2$'dir, dolayısıyla bölüm değişmelidir ve ona giden dönüşüm aşikâr değildir. Bu, @thm:mcgs-perfect ile çelişir.
:::

::: answer chk:mcgs-homology
1. $c = b_1 - b_2$, $c_1$'in sınıfı olsun. O zaman $a_1 \cdot c = -1$, $a_2 \cdot c = 1$ ve $b_1 \cdot c = b_2 \cdot c = 0$ olur. Demek ki $a_1 \mapsto a_1 - b_1 + b_2$ ve $a_2 \mapsto a_2 + b_1 - b_2$ olur ve $a_1, b_1, a_2, b_2$ tabanında matris şudur:
$$ \begin{pmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 1 & 0 \\ 0 & 0 & 1 & 0 \\ 1 & 0 & -1 & 1 \end{pmatrix} . $$
2. @eq:mcgs-transvection formülü yalnızca eğrinin sınıfını içerir. @cor:mcgs-twist-facts gereğince burgular yalnızca $a$ ile $b$ izotop ise eşittir.
:::

::: answer chk:mcgs-graphs
1. Altı köşe vardır. Üç noktanın herhangi ikisi yayların tek bir sınıfıyla birleştirilir, bu $3$ verir. Her noktada, öbür iki noktayı ayıran tek bir ilmek sınıfı vardır ve bu da $3$ tane daha verir.
2. $\pi$ kesişim noktası olsun. Her seçim, bir tek boynuz yayı $c = [\alpha, \pi]_a \cup [\pi, \beta]_b$ ile bir $(a, c, b)$ yolu verir. Demek ki dört seçim, $a$'nın bir ucundan $\pi$'ye, sonra da $b$'nin bir ucuna gitmenin dört yolunu verir.
:::

::: answer chk:mcgs-classification
1. İz $6 > 2$'dir, dolayısıyla sınıf sözde Anosov'dur. Uzatma çarpanı $\frac12(6 + \sqrt{32}) = 3 + 2\sqrt2 = 5.828$'dir.
2. İndirgenebilirdir, çünkü $a$ ile $b$'yi korur. $a$ ile $b$ izotop değilse periyodik değildir, çünkü o zaman @prop:mcgs-not-hyperbolic ispatındaki gibi $T_a^kT_b^k = 1$ yalnızca $k = 0$ için olur. İzotop iseler sınıf $T_a^2$'dir ve onun da mertebesi sonsuzdur.
:::

## Alıştırmalar

::: solution exr:mcgs-slopes
@prop:mcgs-torus-curves gereğince sayılar $|1 \cdot 4 - 2 \cdot 3| = 2$, $|2 \cdot 3 - 5 \cdot (-1)| = 11$ ve $|5 \cdot 5 - 8 \cdot 3| = 1$'dir.
:::

::: solution exr:mcgs-diagonal-twist
Sınıf $c = a + b$'dir. $a \cdot b = -1$ ve $b \cdot a = 1$ eşitliklerinden $a \cdot c = -1$ ve $b \cdot c = 1$ buluruz. Demek ki @eq:mcgs-transvection, $T_c(a) = a - c = -b$ ve $T_c(b) = b + c = a + 2b$ verir. Matrisin sütunları bu görüntülerdir:
$$ T_c = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
Öbür yolda @eq:mcgs-conjugation gereğince $T_c = T_aT_bT_a^{-1}$ olur ve şunu buluruz:
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
:::

::: solution exr:mcgs-finite-order
İzler $1$, $3$ ve $-2$'dir. @prop:mcgs-torus-classes gereğince birinci matrisin mertebesi $6$'dır. İkincinin mertebesi sonsuzdur, çünkü $|t| > 2$ olur. Üçüncüsü $-T_a^{-1}$'dir. $\pm 1$ değildir, dolayısıyla onun da mertebesi sonsuzdur.
:::

::: solution exr:mcgs-regions
Kesişim noktaları ve aralarındaki yaylar $S_2$ üzerinde bir çizge oluşturur. Bu çizgenin $n$ köşesi ve $2n$ ayrıtı vardır, çünkü her köşede dört ayrıt ucu buluşur. Bölgeler disktir, dolayısıyla $n - 2n + F = -2$ olur ve bölgelerin sayısı $F = n - 2$'dir.

Bir bölgenin her köşesinde $a$ üzerindeki bir kenar $b$ üzerindeki bir kenarla buluşur. Demek ki kenarlar dönüşümlü olarak sıralanır ve sayıları çifttir. İki kenarlı bir bölge bir ikigen olurdu, ama eğriler sıkıdır. Demek ki her diskin en az $4$ kenarı vardır.

$F \geq 1$ olduğundan $n \geq 3$ olur. Her ayrıt iki kez kenar olur, dolayısıyla bütün disklerin birlikte $4n$ kenarı vardır. $n = 4$ için, birlikte $16$ kenarı olan iki disk vardır. (Gerçekte $n = 3$ ortaya çıkmaz.) Genel olarak kenar sayılarının $4$ eksiklerinin toplamı $4n - 4(n - 2) = 8$'dir.
:::

::: solution exr:mcgs-conjugation
$r(\theta, t) = (-\theta, t)$ dairesel halkanın yansıması olsun. O zaman şu olur:
$$ rTr^{-1}(\theta, t) = rT(-\theta, t) = r(-\theta + t, t) = (\theta - t, t) = T^{-1}(\theta, t) . $$
$\varphi$, $T_a$'nın tanımındaki homeomorfizma olsun. $f\varphi$ dönüşümü yönlendirmeyi ters çevirir, dolayısıyla $\psi = f\varphi r$ yönlendirmeyi korur. Orta çemberi $f(a)$'ya gönderir. Demek ki $T_{f(a)}$'nın tanımında $\psi$'yi kullanabiliriz. Dairesel halka üzerinde şu olur:
$$ fT_af^{-1} = f\varphi T\varphi^{-1}f^{-1} = \psi r^{-1}Tr\psi^{-1} = \psi T^{-1}\psi^{-1} , $$
çünkü $r^{-1} = r$. Dışarıda her iki taraf da özdeşliktir. Bu, $T_{f(a)}^{-1}$'dir.

Simit üzerinde, $a$'yı koruyan $f = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ dönüşümünü alın. O zaman şu olur:
$$ fT_af^{-1} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = T_a^{-1} . $$
:::

::: solution exr:mcgs-conjugate-twists
@eq:mcgs-braid-relation ile verilen örgü bağıntısı $(T_aT_b)T_a = T_bT_aT_b = T_b(T_aT_b)$ verir. Demek ki $T_b = (T_aT_b)T_a(T_aT_b)^{-1}$ olur.

$a$ ile $a'$, $S_g$ üzerinde ayırmayan herhangi iki eğri olsun. @lem:mcgs-connected gereğince $i(v_j, v_{j+1}) = 1$ olacak şekilde $a = v_0, v_1, \dots, v_m = a'$ eğrileri vardır. İki komşu etrafındaki burgular eşleniktir, dolayısıyla $T_a$ ile $T_{a'}$ eşleniktir. Lemmanın ispatı yüzeyleri keser ve noktaları yaylarla birleştirir, ama @prop:mcgs-change sonucunu kullanmaz.
:::

::: solution exr:mcgs-orders
$1$ matrisinin mertebesi $1$, $-1$'in mertebesi $2$'dir. $M \neq \pm 1$ matrisinin izi $t$ olsun. @prop:mcgs-torus-classes gereğince mertebe, $|t| < 2$ ise $3$, $4$ ya da $6$'dır, $|t| = 2$ ise sonsuzdur. $|t| > 2$ ise $k \geq 1$ için $M^k$ matrisinin $\pm\lambda^k \neq \pm 1$ özdeğeri vardır, dolayısıyla mertebe yine sonsuzdur.

@eq:mcgs-torus-twists ile, izi $1$ olan $T_aT_b = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ matrisini ve izi $0$ olan $T_aT_bT_a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisini hesaplarız. Bu, bütün mertebeleri verir:

| Mertebe | Eleman |
| --- | --- |
| $1$ | $(T_aT_b)^6$ |
| $2$ | $(T_aT_bT_a)^2 = -1$ |
| $3$ | $(T_aT_b)^2$ |
| $4$ | $T_aT_bT_a$ |
| $6$ | $T_aT_b$ |
:::

::: solution exr:mcgs-pants
*Plan.* Bir yayın görüntüsünü $d_0$ ve $d_1$ etrafındaki burgularla yayın kendisine geri taşırız. Sonra yay boyunca keser ve bir dairesel halka elde ederiz.

*Üç burgu üretir.* $f$, $\partial R$'nin her noktasını sabit bıraksın ve $e$, $d_0$'dan $d_1$'e bir yay olsun. $f(e)$ yayının uçları aynıdır. İpucu gereğince $f(e)$'den $e$'ye, uçların çemberler boyunca kaydığı bir izotopi vardır. Bunu, $R$'nin homeomorfizmalarından oluşan, $H_0 = \mathrm{id}$ ve $H_1(f(e)) = e$ olan, $d_0, d_1$ çemberlerini döndüren ve $d_2$'yi sabit bırakan sürekli bir $H_s$ ailesine genişletin. Sonunda her çember belli bir sayıda tam dönüş yapmıştır, dolayısıyla $H_1$, $\partial R$'yi sabit bırakır. $d_0$ ve $d_1$ yanındaki ince dairesel halkalarda bu dönmeleri geri çevirebiliriz. Demek ki $H_1$, sınır sabit kalmak üzere, bir $T_{d_0}^pT_{d_1}^q$ çarpımına izotoptur.

Dolayısıyla $h = T_{d_0}^pT_{d_1}^qf$, $e$'yi, uçlar sabit kalmak üzere $e$'ye izotop olan bir yaya gönderir. $h$'yi bir izotopiyle, $e$'nin her noktasını sabit bırakacak şekilde değiştirin. $R$'yi $e$ boyunca kesersek bir dairesel halka elde ederiz. Sınır çemberlerinden biri $d_2$'dir. $h$ dönüşümü yönlendirmeyi korur, dolayısıyla $e$'nin taraflarını değiş tokuş etmez ve bu dairesel halkanın sınırı sabit bırakan bir homeomorfizmasını verir. @prop:mcgs-annulus gereğince bu, burgunun bir kuvvetidir ve bu da $T_{d_2}^k$'dir. Demek ki $f = T_{d_0}^{-p}T_{d_1}^{-q}T_{d_2}^k$ olur.

*Bağımsızdırlar.* Üç burgu ayrık dairesel halkalarda yaşar, dolayısıyla birbirleriyle değişmelidir. $T_{d_0}^pT_{d_1}^qT_{d_2}^r = 1$ olsun. $d_2$'ye bir disk yapıştırın. O zaman $R$ bir dairesel halka olur. $T_{d_2}$ burgusu $1$ olur ve hem $T_{d_0}$ hem $T_{d_1}$, $\operatorname{Mod}(A) \cong \mathbb{Z}$ grubunu üreten $T$ sol burgusu olur. Demek ki $p + q = 0$ olur. Aynı biçimde $p + r = 0$ ve $q + r = 0$ olur. İlk ikisinin toplamından üçüncüsü çıkarılınca $2p = 0$ bulunur, dolayısıyla $p = q = r = 0$ olur.
:::

::: solution exr:mcgs-free
$X_a$, $i(c, b) > i(c, a)$ olan $c$ izotopi sınıflarının kümesi, $X_b$ de $i(c, a) > i(c, b)$ olanların kümesi olsun. Bunlar ayrıktır. Boş değildirler: $i(a, b) = n > 0 = i(a, a)$, $a \in X_a$ olduğunu gösterir ve aynı biçimde $b \in X_b$ olur.

$c \in X_b$ ve $k \neq 0$ olsun. $T_a^k(a) = a$ olduğundan $i(T_a^k(c), a) = i(c, a)$ olur. @eq:mcgs-twist-formula gereğince şu olur:
$$ i(T_a^k(c), b) \geq |k|\, n\, i(a, c) - i(b, c) \geq 2\, i(a, c) - i(b, c) > i(a, c) = i(T_a^k(c), a) . $$
Demek ki $T_a^k(X_b) \subseteq X_a$ olur. $a$ ile $b$'yi değiş tokuş edince $T_b^k(X_a) \subseteq X_b$ buluruz. @lem:hypg-ping-pong gereğince $T_a$ ve $T_b$ burguları bir serbest grubun tabanıdır.
:::

::: solution exr:mcgs-centre
*Plan.* Merkezin bir elemanı her eğriyi korur. Demek ki pantolonlara bir ayrışımın parçalarını korur ve burguların bir çarpımıdır. Ayrışımı kesen eğriler bütün üslerin $0$ olduğunu gösterir.

*Her eğriyi korur.* $f$ merkezde olsun ve $c$ esaslı bir eğri olsun. @eq:mcgs-conjugation gereğince $T_{f(c)} = fT_cf^{-1} = T_c$ olur. Demek ki @cor:mcgs-twist-facts gereğince $f(c)$, $c$'ye izotoptur.

*Bir ayrışım.* İndisler modulo $2g - 2$ olmak üzere $2g - 2 \geq 4$ tane pantolon $R_0, \dots, R_{2g-3}$ alın. $R_j$'yi bir çember boyunca $R_{j+1}$'e, bir çember boyunca $R_{j-1}$'e ve bir çember boyunca $R_{j+g-1}$'e, sonuç yönlendirilmiş olacak şekilde yapıştırın. Sonuç kapalı ve bağlantılıdır, Euler karakteristiği $-(2g - 2)$'dir, dolayısıyla $S_g$'dir. $u_1, \dots, u_{3g-3}$, üzerlerinden yapıştırma yaptığımız eğriler olsun. Farklı pantolonların üç eğriden oluşan kümeleri farklıdır, çünkü $g \geq 3$ olur. Hiçbir $u_j$ eğrisi aşikâr değildir ve bunların hiçbir ikisi izotop değildir. Aksi hâlde parçaların bazıları birlikte bir disk ya da bir dairesel halka oluştururdu, ama böyle bir birleşimin Euler karakteristiği negatiftir.

*$f$'yi, her $u_j$'yi kendisine gönderecek şekilde hareket ettirebiliriz.* Bunu eğriler için birbiri ardınca yaparız. $u_j$'den önceki eğriler tamamlanmış olsun. Bunlar $u_j$'den ve $f(u_j)$'den ayrıktır. $f(u_j)$'yi, $u_j$'den ayrık olana kadar ikigenlerin üzerinden itin. Bir ikigen başka hiçbir $u_l$ eğrisini içermez, çünkü $u_l$ aşikâr değildir. O zaman @thm:mcgs-homotopy-isotopy, madde 2 gereğince $f(u_j)$ ile $u_j$ bir dairesel halkayı sınırlar. Bu halka hiçbir $u_l$ içermez, çünkü $u_l$, $u_j$'ye izotop değildir. Demek ki $f(u_j)$'yi bu dairesel halkanın içinde $u_j$'ye taşıyabiliriz.

*Üsler.* Şimdi $f$ her $R_l$'yi aynı üç eğriye sahip bir parçaya gönderir, dolayısıyla $f(R_l) = R_l$ olur. Dönüşüm $R_l$'nin yönlendirmesini korur, dolayısıyla sınır çemberlerinin yönlerini de korur. Böylece $f$'nin her $u_j$'nin her noktasını sabit bırakmasını da sağlayabiliriz. @exr:mcgs-pants gereğince $f$, her $R_l$ üzerinde sınır çemberleri etrafındaki burguların bir çarpımıdır. Hepsi birlikte $f = T_{u_1}^{k_1} \cdots T_{u_{3g-3}}^{k_{3g-3}}$ olur.

$j$'yi sabit tutalım. $S_g$'yi $l \neq j$ olan bütün $u_l$'ler boyunca kesin. $u_j$'yi içeren parçada bu eğri esaslıdır. @lem:mcgs-partner gereğince parçada, $u_j$ ile sıkı olan ve onu kesen bir $v$ eğrisi vardır. Bu eğri öbür $u_l$'lerden ayrıktır. Demek ki $v = f(v) = T_{u_j}^{k_j}(v)$ olur ve şunu buluruz:
$$ 0 = i(T_{u_j}^{k_j}(v), v) = |k_j|\, i(u_j, v)^2 . $$
Dolayısıyla her $j$ için $k_j = 0$ ve $f = 1$ olur.
:::

::: solution exr:mcgs-braids
*Plan.* Noktaların bir hareketinin sonu bir dönüşüm sınıfıdır. Bu dönüşümün iyi tanımlı, örten ve birebir olduğunu gösteririz.

*Dönüşüm.* $\gamma$, $P_0 = P_1 = P$ olan bir $P_t$ ilmeği olsun ve $h_t$, olgudaki gibi ona ait olsun. O zaman $h_1(P) = P$ olur. $\Psi(\gamma)$, $h_1$'in $\operatorname{Mod}(D)$ içindeki sınıfı olsun.

Bu, $h_t$'nin seçimine bağlı değildir. $h_t'$ başka bir seçim ise $h_t^{-1}h_t'$ her $t$ için $P$'yi $P$'ye gönderir. Bu, $\mathrm{id}$'den $h_1^{-1}h_1'$'ye, @def:mcgs-group içindeki gibi dönüşümlerden geçen bir izotopidir. $\gamma$'nın kendi homotopi sınıfı içindeki seçimine de bağlı değildir. İlmeklerin bir $\gamma_s$ homotopisi için olgu $h_{t,s}$ dönüşümlerini verir ve $h_{1,s}$, $P$'yi koruyan bir izotopidir.

*Çarpımlar.* $\gamma\gamma'$, önce $\gamma$'yı sonra $\gamma'$'yü dolaşan ilmek olsun. $h_t$ dönüşümleri ve ardından gelen $h'_th_1$ dönüşümleri ona aittir, çünkü $h'_th_1(P) = h'_t(P) = P'_t$ olur. Demek ki $\Psi(\gamma\gamma') = \Psi(\gamma')\Psi(\gamma)$ olur. Sıra tersine döner, çünkü dönüşümlerin çarpımlarını sağdan sola, ilmeklerin çarpımlarını soldan sağa okuruz. Demek ki $\gamma \mapsto \Psi(\gamma)^{-1}$ bir $B_n \to \operatorname{Mod}(D)$ homomorfizmasıdır.

*Örten.* $f$, $\operatorname{Mod}(D)$ içindeki bir sınıfı temsil etsin. $P$'yi unutursak @lem:mcgs-alexander, $\mathrm{id}$'den $f$'ye sınırı sabit bırakan bir $h_t$ izotopisi verir. O zaman $P_t = h_t(P)$ bir ilmektir ve $\Psi$ onu $f$'ye gönderir.

*Birebir.* $\Psi(\gamma) = 1$ olsun. O zaman $h_1$'den $\mathrm{id}$'ye, $P$'yi koruyan bir izotopi vardır. Önce $h_t$'den, sonra bu izotopiden geçersek noktalar $\gamma$'yı izler ve sonra durur. Demek ki $h_1 = \mathrm{id}$ olduğunu varsayabiliriz. $0 \leq s < 1$ için şu tanımı yapalım:
$$ h_{t,s}(x) = (1 - s)\, h_t\!\left( \frac{x}{1 - s} \right) \ \text{ eğer } |x| \leq 1 - s , \qquad h_{t,s}(x) = x \ \text{ eğer } |x| \geq 1 - s , $$
ve $h_{t,1} = \mathrm{id}$ olsun. Bu, $(t, s, x)$'e göre süreklidir, $s = 1$'de de öyledir, çünkü $|h_{t,s}(x) - x| \leq 2(1 - s)$ olur. Her $h_{t,s}$ bir homeomorfizmadır ve $h_{0,s} = h_{1,s} = \mathrm{id}$ olur. Demek ki $t \mapsto h_{t,s}(P)$, her $s$ için $n$ noktalı kümelerin bir ilmeğidir. $s = 0$ için bu ilmek $\gamma$'dır, $s = 1$ için ise sabittir. Dolayısıyla $B_n$ içinde $\gamma = 1$ olur.
:::

::: solution exr:mcgs-humphries
*Plan.* Cinsi $3$ olan, bir delikli bir yüzeyin temel grubunda hesap yaparız. $h(b_i) = b_{i+2}$ ise @eq:mcgs-conjugation gereğince $T_{b_{i+2}} = hT_{b_i}h^{-1}$ olur. Demek ki $b_{i+2}$ etrafındaki burgu, $b_i$, $b_{i+1}$ ve $a_j, c_j$ eğrileri etrafındaki burguların bir çarpımıdır. $i = 1, 2, \dots, g - 2$ ile $b_3, \dots, b_g$ etrafındaki bütün burguları elde ederiz.

*Model.* $a_i, b_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}, b_{i+2}$ eğrileri, cinsi $3$ olan ve bir sınır çemberi bulunan bir $H \subseteq S_g$ parçasında bulunur. $i, i + 1, i + 2$ indisleri yerine $1, 2, 3$ yazarız. Taban noktasını $\partial H$ üzerinde seçeriz. $\pi_1(H)$ serbest grubunun bir tabanı olan $a_j, b_j$ ilmeklerini de, sınır $j = 1, 2, 3$ için $a_jb_ja_j^{-1}b_j^{-1}$ komütatörlerinin çarpımı olacak şekilde seçeriz. Bu kelimede $c_j = b_j^{-1}a_{j+1}b_{j+1}a_{j+1}^{-1}$ parçası bulunur. Demek ki $c_j$ ilmeği sınırın bir parçası boyunca ilerler ve basittir. @fig:mcgs-chain içindeki gibi, $b_j$ ve $b_{j+1}$ ile birlikte bir pantolonu sınırlar. @alg:mcgs-twist içindeki gibi, sol burgular aşağıdaki harfleri değiştirir ve bütün öbür harfler aynı kalır:

| Burgu | Görüntüler |
| --- | --- |
| $T_{a_j}$ | $b_j \mapsto b_ja_j$ |
| $T_{b_j}$ | $a_j \mapsto a_jb_j^{-1}$ |
| $T_{c_j}$ | $a_j \mapsto a_jc_j$, $\ b_j \mapsto c_j^{-1}b_jc_j$, $\ a_{j+1} \mapsto c_j^{-1}a_{j+1}$ |

Bütün bu dönüşümler sınır kelimesini korur.

*Çarpım.* $b_1$ ile başlayın. Eğrileri, en elverişli yönde, devirli kelimeler olarak yazarız.

| Burgu | Görüntü | Burgu | Görüntü |
| --- | --- | --- | --- |
| $a_1$ | $a_1b_1$ | $c_1$ | $a_1b_1^{-1}a_2b_2a_2^{-1}a_3$ |
| $c_1$ | $a_1a_2b_2a_2^{-1}$ | $a_2$ | $a_1b_1^{-1}a_2b_2a_3$ |
| $a_2$ | $a_1a_2b_2$ | $a_1$ | $b_1^{-1}a_2b_2a_3$ |
| $b_2$ | $a_1a_2$ | $c_1$ | $a_2a_3$ |
| $c_2$ | $a_1a_2b_2^{-1}a_3b_3a_3^{-1}$ | $b_2$ | $a_2b_2^{-1}a_3$ |
| $a_3$ | $a_1a_2b_2^{-1}a_3b_3$ | $a_2$ | $b_2^{-1}a_3$ |
| $a_2$ | $a_1b_2^{-1}a_3b_3$ | $c_2$ | $a_3^{-1}b_3$ |
| $c_2$ | $a_1a_3$ | $a_3$ | $b_3$ |

Önce sol yarıyı yukarıdan aşağıya, sonra sağ yarıyı okuyun. Demek ki
$$ h = T_{a_3}T_{c_2}T_{a_2}T_{b_2}T_{c_1}T_{a_1}T_{a_2}T_{c_1} \cdot T_{c_2}T_{a_2}T_{a_3}T_{c_2}T_{b_2}T_{a_2}T_{c_1}T_{a_1} $$
çarpımı $b_1$'i, yön farkıyla $b_3$'e homotop olan bir eğriye gönderir. @thm:mcgs-homotopy-isotopy gereğince bu eğri $b_3$'e izotoptur. İddia edildiği gibi, $b_j$ eğrilerinden yalnızca $b_2$, $h$ içinde geçer.

Ortadaki $a_1a_3$ eğrisi birinci ve üçüncü deliğin etrafını dolaşır. Bu, $h$'nin seçimini açıklar: yolun ikinci yarısı, birinci yarının yansıtılmış ve geriye doğru yürünmüş hâlidir. `examples/G17/mapping_class` içindeki `TestHumphries` testi bu hesabı tekrarlar ve bütün harfler üzerinde $hT_{b_1} = T_{b_3}h$ olduğunu kontrol eder.
:::

::: solution exr:mcgs-growth
Kelimeler çok uzar, bu yüzden yalnızca $pa + qb$ sınıfını tutarız. @prop:mcgs-torus-curves gereğince eğrinin $a$ ile $|q|$ kesişim noktası vardır. $T_a$ burgusu $p$'ye $q$ ekler, $T_b$ ise $q$'dan $p$ çıkarır.

```go file=examples/G17/mapping_class/growth.go region=growth
// Growth starts with the curve a, applies random twists, and returns the number of digits of the
// intersection number with a after each 100 steps. The curve has the class p*a + q*b.
func Growth(seed int64, steps int) []int {
    rng := rand.New(rand.NewSource(seed))
    p, q := big.NewInt(1), big.NewInt(0)
    var digits []int
    for i := 1; i <= steps; i++ {
        switch rng.Intn(4) {
        case 0:
            p.Add(p, q) // the twist about a
        case 1:
            p.Sub(p, q)
        case 2:
            q.Sub(q, p) // the twist about b
        case 3:
            q.Add(q, p)
        }
        if i%100 == 0 {
            digits = append(digits, len(new(big.Int).Abs(q).String()))
        }
    }
    return digits
}
```

$1$ tohumu için çıktı şudur:

| Adımlar | $100$ | $200$ | $300$ | $400$ | $500$ | $600$ | $700$ | $800$ | $900$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $i(\cdot, a)$ sayısının basamak sayısı | $6$ | $10$ | $12$ | $13$ | $19$ | $24$ | $29$ | $33$ | $36$ | $41$ |

Basamak sayısı kabaca adım sayısı gibi büyür, $100$ adımda yaklaşık $4$ basamak artar. Demek ki kesişim sayısı üstel olarak, adım başına yaklaşık $1.1$ çarpanıyla büyür. Deney bir ispat değildir. $2$ ve $3$ tohumları için sonda $53$ ve $40$ basamak elde edersiniz.
:::

::: solution exr:mcgs-lean
Bütün elemanlar somut tam sayılardır, dolayısıyla Lean her iki eşitliğe de hesapla karar verebilir. Son teorem, daha küçük hiçbir kuvvetin işe yaramadığını söyler.

```lean
def Ta : Matrix (Fin 2) (Fin 2) ℤ := !![1, 1; 0, 1]
def Tb : Matrix (Fin 2) (Fin 2) ℤ := !![1, 0; -1, 1]

theorem braid : Ta * Tb * Ta = Tb * Ta * Tb := by decide

theorem order_six : (Ta * Tb) ^ 6 = 1 := by decide

theorem order_six_least : ∀ k ∈ Finset.Icc 1 5, (Ta * Tb) ^ k ≠ 1 := by decide
```
:::

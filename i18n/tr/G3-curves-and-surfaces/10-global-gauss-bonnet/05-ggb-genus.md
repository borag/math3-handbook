---
title: Cins ve yüzeylerin sınıflandırılması
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/05-ggb-genus.md
source_hash: "5927bdc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küre alın, üzerine iki küçük yuvarlak delik açın ve deliklerin kenarlarını bir tüple birleştirin. Ortaya çıkan şekil bir simide benzer. Böyle her tüp bir kulptur. İki kulplu bir küre, iki delikli bir pretzele benzer. Bu kısımda bir kulpun Euler karakteristiğine ne yaptığını sayarız ve uzaydaki her kompakt yüzeyin kulplu bir küre olduğunu söyleyen teoremi veririz.

## Bölgeleri yapıştırmak

Gauss-Bonnet teoremi, ortak bir üçgenleme gerekmeden, iki bölgeyi sınırları boyunca yapıştırdığımızda $\chi$ için bir kural verir.

::: lemma lem:ggb-gluing (Bölgeleri yapıştırmak)
$R_1$ ve $R_2$, yönlendirilmiş bir yüzeyin regüler bölgeleri olsun. $R_1 \cap R_2$ kümesinin, $R_1$'in bazı sınır eğrilerinin birleşimi olduğunu, bu eğrilerin aynı zamanda $R_2$'nin de sınır eğrileri olduğunu ve pürüzsüz kapalı eğriler olduklarını varsayın. O zaman $R = R_1 \cup R_2$ bir regüler bölgedir ve
$$ \chi(R) = \chi(R_1) + \chi(R_2) . $$ {#eq:ggb-gluing}
:::

::: proof
Ortak bir $C$ eğrisinin yakınında $R_1$ bölgesi $C$'nin bir yanında, $R_2$ ise öbür yanında yer alır. Bu yüzden $C$, $R$'nin içinde kalır ve $R$'nin sınır eğrileri, $R_1$ ve $R_2$'nin geri kalan sınır eğrileridir. Yani $R$ bir regüler bölgedir. @eq:ggb-gauss-bonnet-region eşitliğini $R_1$ ve $R_2$ için toplayın. Her bölge pozitif yönlendirilmiş sınırının solunda yer alır, bu yüzden iki bölge $C$ boyunca zıt yönlerde dolaşır ve @thm:ggb-gauss-bonnet-region ispatındaki gibi $\kappa_g$'nin $C$ boyunca integralleri birbirini götürür. Pürüzsüz bir eğrinin $0$'dan başka dış açısı yoktur. $K$'nin $R_1$ ve $R_2$ üzerindeki integrallerinin toplamı $R$ üzerindeki integrale eşittir, çünkü $C$'nin alanı $0$'dır. Geriye, sağ tarafında $2\pi(\chi(R_1) + \chi(R_2))$ bulunan ve $R$ için yazılmış @eq:ggb-gauss-bonnet-region eşitliği kalır. @thm:ggb-chi-invariant gereğince bu, $2\pi\chi(R)$'dir.
:::

Örneğin birim küre, iki kalota yapıştırılmış, iki enlem arasındaki bir şerittir. Lemma $2 = \chi(\text{şerit}) + 1 + 1$ verir, yani bir şerit için $\chi = 0$'dır. Bunu @ex:ggb-region-worked örneğinde de bulmuştuk. Aynı biçimde $P_k$, $k$ ayrık kalotun içleri çıkarılmış birim küre olsun. O zaman $S^2$, $k$ kalota yapıştırılmış $P_k$'dir, dolayısıyla şu eşitlik geçerlidir:
$$ \chi(P_k) = 2 - k . $$ {#eq:ggb-holes}

## Kulplar ve cins

::: definition def:ggb-genus (Kulp ve cins)
$S$ kompakt ve bağlantılı bir yüzey olsun. İki pürüzsüz sınır eğrisi olan ve şu özelliği taşıyan bir $H \subseteq S$ regüler bölgesine $S$ üzerinde bir **kulp** (handle) denir: $H$'nin bir komşuluğundan silindirin $Z = \{ x^2 + y^2 = 1, \ 0 \le z \le 1 \}$ şeridinin bir komşuluğu üzerine giden ve $H$'yi $Z$'nin üzerine götüren bir difeomorfizma vardır. $S$, ayrık $g$ tane $H_1, \dots, H_g$ kulbu içeriyorsa ve kulpların içleri çıkarılmış $S$, aynı anlamda, $2g$ delikli $P_{2g}$ küresine difeomorfsa $S$'nin **cins**i (genus) $g$'dir.
:::

Kürenin cinsi $0$'dır, kulbu yoktur. Dönel simidin cinsi $1$'dir: iç yarısı $\cos v \le 0$ bir kulptur, dış yarısı $\cos v \ge 0$ ise $P_2$'ye difeomorf bir şerittir. İçinden kare biçiminde bir delik açılmış ve kenarları yuvarlatılmış bir küpün cinsi $1$'dir. Kompakt bir yüzey olmayan bir kümenin bu anlamda cinsi yoktur. Bir noktada değen iki küre bir yüzey oluşturmaz, çünkü değme noktasının hiçbir komşuluğu bir düzlem üzerindeki bir fonksiyonun grafiği değildir.

Her $g \ge 1$ için $\mathbb{R}^3$ içinde cinsi $g$ olan bir $\Sigma_g$ yüzeyi vardır. Merkezleri $x$ ekseni üzerinde olan $g$ dönel simit alın, her biri bir sonrakine örtüşecek kadar yakın olsun ve birleştikleri yerlerin kenarlarını yuvarlayın. @fig:ggb-genus içindeki resim bu yüzeyleri $g = 0, 1, 2, 3$ için gösteriyor. Her deliğin iç duvarı bir kulptur, geri kalan kısım ise $2g$ delikli bir küredir.

::: figure fig:ggb-genus {fig=g3-ggb-genus width=1.0}
Cinsi $0$, $1$, $2$ ve $3$ olan kapalı yüzeyler. Her deliğin iç duvarındaki koyu şerit bir kulptur. Kulplar çıkarılınca her yüzey $2g$ delikli bir küre olur. Her yüzeyin altında Euler karakteristiği $2 - 2g$ ve toplam eğriliği $4\pi(1 - g)$ yazılıdır.
:::

::: proposition prop:ggb-genus-chi (Cins ve Euler karakteristiği)
Cinsi $g$ olan kompakt ve bağlantılı bir yüzeyde $\chi(S) = 2 - 2g$ olur. Yani cins $S$ tarafından belirlenir ve
$$ \iint_S K\,dA = 4\pi(1 - g) . $$ {#eq:ggb-genus-total}
:::

::: proof
@thm:ggb-chi-invariant ve @ex:ggb-chi-values örneğinin 4. maddesi gereğince her $H_i$ kulbu için $\chi(H_i) = \chi(Z) = 0$'dır. $S$'nin geri kalan $P$ kısmı için, @thm:ggb-chi-invariant ve @eq:ggb-holes gereğince $\chi(P) = \chi(P_{2g}) = 2 - 2g$'dir. Kulpları $P$'ye teker teker yapıştırın. Her kulp, geri kalanla pürüzsüz olan iki sınır eğrisi boyunca buluşur. @lem:ggb-gluing gereğince her adım $0$ ekler, dolayısıyla $\chi(S) = 2 - 2g$ olur. O zaman $g = (2 - \chi(S))/2$ yalnızca $S$'ye bağlıdır ve @thm:ggb-gauss-bonnet, @eq:ggb-genus-total eşitliğini verir.
:::

@sec:ggb-discrete kısmındaki voksel yüzeylerin sayımları, ağlar için aynı yasayı gösterir. Üçgenlerin bir sayımı, bir kulbun neden $2$'ye mal olduğunu gösterir. Üçgenlenmiş bir yüzeyden birbirine değmeyen iki üçgeni çıkarın ve sınırlarını, bir prizmanın yan yüzü gibi altı üçgenden oluşan bir tüple birleştirin. Tüp köşe eklemez, tüp boyunca $3$ ayrıt ve $3$ köşegen ekler, $2$ üçgen giderken $6$ üçgen ekler. Böylece $V - E + F$ değeri $0 - 6 + 4 = -2$ kadar değişir.

## Sınıflandırma

Her kompakt yüzey kulplu bir küre midir? Evet, ve bu önermeye **kompakt yüzeylerin sınıflandırılması** (classification of compact surfaces) denir. Bu sonuç on dokuzuncu yüzyılda, diğerlerinin yanı sıra Möbius [@mobius1863] tarafından bulundu ve ilk tam ispatları Radó'nun üçgenlemelerini kullanır. Teoremi söylüyoruz, ispatı G5 cildindedir.

::: theorem thm:ggb-classification (Kompakt yüzeylerin sınıflandırılması)
$\mathbb{R}^3$ içindeki her kompakt ve bağlantılı yüzeyin $g \ge 0$ olan bir cinsi vardır. $\mathbb{R}^3$ içindeki iki kompakt ve bağlantılı yüzey ancak ve ancak aynı cinse, ya da buna denk olarak aynı Euler karakteristiğine sahipse difeomorftur.
:::

$\mathbb{R}^3$ içindeki kompakt bir yüzey yönlendirilebilirdir [@samelson1969], bu yüzden bu bölümün varsaydığı yönlendirme onlar için bir kısıtlama değildir. Bu teorem ve @prop:ggb-genus-chi birlikte, $\chi(S)$ değerinin yalnızca $2, 0, -2, -4, \dots$ değerlerini aldığını ve bu tek sayının $S$'nin biçimini difeomorfizma farkıyla belirlediğini söyler.

::: proposition prop:ggb-positive-sphere (Pozitif eğrilik küre verir)
Her yerde $K > 0$ olan kompakt ve bağlantılı bir yüzey küreye difeomorftur.
:::

::: proof
Toplam eğrilik pozitiftir, dolayısıyla @thm:ggb-gauss-bonnet gereğince $\chi(S) > 0$'dır. @thm:ggb-classification gereğince $S$'nin bir $g$ cinsi vardır ve @prop:ggb-genus-chi gereğince $2 - 2g > 0$'dır. Yani $g = 0$ ve @def:ggb-genus gereğince $S$ yüzeyi $P_0 = S^2$'ye difeomorftur.
:::

## Pozitif eğrilikli bir yüzeyde kapalı jeodezikler

Dönel simitte $u = u_1$ ve $u = u_2$ meridyenleri, birbirine değmeyen kapalı jeodeziklerdir. Birim kürede iki büyük çember her zaman kesişir. Aşağıdaki önerme, $K > 0$ için kürenin tipik olduğunu söyler.

::: proposition prop:ggb-closed-geodesics-meet (K > 0 iken kapalı jeodezikler kesişir)
$S$, $K > 0$ olan kompakt ve bağlantılı bir yüzey olsun. O zaman $S$'nin herhangi iki basit kapalı jeodeziği kesişir.
:::

::: proof
Önce $\boldsymbol{\gamma}$ bir basit kapalı jeodezik olsun. @prop:ggb-positive-sphere gereğince $S$'den $S^2$'ye giden bir $\psi$ difeomorfizması vardır. $S^2$'nin $\psi(\boldsymbol{\gamma})$ üzerinde olmayan bir $\mathbf{q}$ noktasını seçin. $\mathbf{q}$ noktasından yapılan stereografik izdüşüm $S^2 \setminus \{\mathbf{q}\}$ kümesini düzlemin üzerine götürür (@prop:rsf-stereographic) ve $\psi(\boldsymbol{\gamma})$'yi bir basit kapalı eğriye götürür. [[jordan-curve-theorem|Jordan eğri teoremi]] (@thm:jordan-curve) gereğince bu eğri çıkarılmış düzlemin iç ve dış olmak üzere iki bağlantılı parçası vardır ve eğri ikisinin de sınırıdır. Yani $\boldsymbol{\gamma}$ çıkarılmış $S$'nin iki bağlantılı parçası vardır ve bunlardan birinde $\psi^{-1}(\mathbf{q})$ noktası bulunur. Bu parçaların kapanışları olan $R_1$ ve $R_2$, tek sınır eğrisi $\boldsymbol{\gamma}$ olan regüler bölgelerdir. $\boldsymbol{\gamma}$ üzerinde $\kappa_g = 0$'dır ve dış açı yoktur, bu yüzden @thm:ggb-gauss-bonnet-region, $\iint_{R_i} K\,dA = 2\pi\chi(R_i)$ eşitliğini verir. İki integral de pozitiftir, dolayısıyla $\chi(R_1) \ge 1$ ve $\chi(R_2) \ge 1$'dir. Toplamları $\frac{1}{2\pi}\iint_S K\,dA = \chi(S) = 2$'dir. Böylece
$$ \iint_{R_1} K\,dA = \iint_{R_2} K\,dA = 2\pi . $$ {#eq:ggb-half-curvature}
Her basit kapalı jeodezik $S$'yi, toplam eğriliği $2\pi$ olan iki bölgeye ayırır.

Şimdi $\boldsymbol{\gamma}$ ve $\boldsymbol{\delta}$ kesişmeyen basit kapalı jeodezikler olsun. $Q_1$ ve $Q_2$, $\boldsymbol{\delta}$'nın iki bölgesi olsun. Bağlantılı $\boldsymbol{\gamma}$ kümesi, $\boldsymbol{\delta}$ çıkarılmış $S$'nin iki parçasından birinde yer alır. Bunları, $\boldsymbol{\gamma}$ kümesi $Q_1$ ile kesişmeyecek biçimde numaralandırın. O zaman $Q_1$, $\boldsymbol{\gamma}$ ile kesişmeyen bağlantılı bir kümedir, dolayısıyla $R_1$'in ya da $R_2$'nin içinde yer alır, diyelim $R_1$'in. $Q_1$ kümesi kompakttır ve $\boldsymbol{\gamma}$ ile kesişmez, bu yüzden $\boldsymbol{\gamma}$'nın bir komşuluğu $Q_1$ ile kesişmez. $\boldsymbol{\gamma}$, $R_1$'in içinin sınırı olduğundan bu komşuluk $R_1$'in içinden noktalar içerir. Yani $R_1 \setminus Q_1$ kümesi boş olmayan bir $W$ açık kümesi içerir. $K > 0$ olduğundan
$$ \iint_{R_1} K\,dA \ge \iint_{Q_1} K\,dA + \iint_{W} K\,dA > \iint_{Q_1} K\,dA . $$
@eq:ggb-half-curvature gereğince bu eşitsizliğin iki tarafı da $2\pi$'dir, bu imkânsızdır. Demek ki $\boldsymbol{\gamma}$ ve $\boldsymbol{\delta}$ kesişir.
:::

::: example ex:ggb-genus-worked (Çözümlü örnek: cinsi 2 olan bir yüzeyin eğriliği)
$S$, @fig:ggb-genus içindeki resimdeki üçüncü yüzey gibi cinsi $2$ olan bir yüzey olsun. O zaman $\chi(S) = 2 - 4 = -2$'dir ve @thm:ggb-gauss-bonnet, $S$'nin biçimi ne olursa olsun $\iint_S K\,dA = -4\pi$ verir. Yüzeyin $K > 0$ olan noktaları vardır (@thm:gcv-compact-elliptic). $A \ge 0$, $K$'nin $K > 0$ olan kısım üzerindeki integrali olsun. O zaman $K$'nin $K < 0$ olan kısım üzerindeki integrali $-4\pi - A$'dır, yani en çok $-4\pi$'dir. Aslında @exr:ggb-genus-two-total alıştırmasının açıkladığı gibi $A \ge 4\pi$'dir ve bu durumda $K < 0$ olan kısmın toplamı en çok $-8\pi$'dir.
:::

::: pitfall pit:ggb-genus-holes
Cins, günlük anlamdaki delikleri değil, kulpları sayar. $P_k$ bölgesinin $k$ deliği vardır ama sınır eğrileri olduğu için kompakt bir yüzey değildir ve cinsi yoktur. Tek kulplu dolu bir fincanın yüzeyinin cinsi $1$'dir: kulbu çıkarılınca fincan iki delikli bir küre olur ve kulp bu delikleri kapatır.
:::

::: check chk:ggb-genus
1. Kompakt bir yüzeyde $\iint K\,dA = -12\pi$ olsun. Cinsi kaçtır?
2. @lem:ggb-gluing lemmasını kullanarak, üç ayrık kalotun içleri çıkarılmış birim kürenin $\chi$ değerini bulun.
3. Simidin iki meridyeni kesişmez. Bu neden @prop:ggb-closed-geodesics-meet ile çelişmez?
:::

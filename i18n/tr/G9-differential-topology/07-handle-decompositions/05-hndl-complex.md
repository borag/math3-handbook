---
title: Zincir kompleksi
source: content/G9-differential-topology/07-handle-decompositions/05-hndl-complex.md
source_hash: "f434e6ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W$, $\partial W = V \sqcup V'$ olan kompakt bir $n$-manifold olsun ve @thm:hndl-rearrangement içindeki gibi sıralı bir ayrışımı bulunsun. Bir $(\lambda+1)$-kulp bir $\lambda$-kulbun üzerinden kaç kez geçer? Onun yapıştırma küresi $S_\beta$ ile kuşak küresi $B_\alpha$, $N_\lambda$ içinde yatar ve boyutları olan $\lambda$ ile $n - \lambda - 1$ sayılarının toplamı $\dim N_\lambda$ eder. Bu yüzden kesişmeleri işaretleriyle sayarız.

## Sınır operatörü

Her kulbun özü $D^\lambda$'yı herhangi bir seçimle yönlendirin. Bu, iki yönlendirme verir. Yapıştırma küresi özün sınırıdır ve sınır yönlendirmesini alır. Kuşak küresi $B_\alpha$'nın $N_\lambda$ içindeki normal demeti, $B_\alpha = 0 \times S^{n-\lambda-1}$ boyunca $T D^\lambda$'dır ve özün yönlendirmesini alır. Böylece @def:oint-intersection-number ile verilen yönlü kesişim sayısı $S_\beta \cdot B_\alpha$ tanımlıdır ve $W$'nin yönlendirilebilir olması gerekmez.

::: definition def:hndl-complex (Kulp zincir kompleksi) {lean="none: Mathlib has no handle decompositions"}
Ayrışımın **kulp zincir kompleksi** (handle chain complex) şu gruplardan ve dönüşümlerden oluşur:
$$ C_\lambda = H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) , \qquad d \colon H_{\lambda+1}(W_{(\lambda+1)}, W_{(\lambda)}) \xrightarrow{\partial} H_\lambda(W_{(\lambda)}) \to H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) . $$ {#eq:hndl-complex}
:::

@def:cell-cellular-complex içindeki gibi $d \circ d = 0$ elde ederiz, çünkü bu bileşkede bir tam dizinin iki dönüşümü art arda gelir. Bir tabana ad vermek için $H_\lambda(D^\lambda, S^{\lambda-1})$ gruplarının $\iota_\lambda$ üreteçlerini birbiri ardına seçeriz. $\iota_0$ nokta olsun. $\iota_\lambda$ seçilmişse, $\iota_{\lambda+1}$'i şöyle seçin: $\partial \iota_{\lambda+1}$, $S^\lambda$'nın her noktasında, $\iota_\lambda$'nın yönlendirilmiş $S^\lambda = \partial D^{\lambda+1}$ küresinin pozitif bir haritasında verdiği yerel sınıfı versin. $\lambda = 0$ için bu, $\partial\iota_1 = [1] - [-1]$ demektir. Bir $h_\alpha$ kulbunun özü ve onun yönlendirmesi bir $e_\alpha \in C_\lambda$ sınıfı tanımlar; bu sınıf $\iota_\lambda$'nın görüntüsüdür. Yapıştırma küresinin sınıfı için $[S_\beta] = \partial e_\beta$ yazarız.

::: theorem thm:hndl-boundary-operator (Sınır operatörü) {lean="none: Mathlib has no handle decompositions"}
1. $C_\lambda$, her $\lambda$-kulp için bir eleman olmak üzere $e_\alpha$ tabanına sahip bir serbest Abel grubudur.
2. Her $(\lambda+1)$-kulp $h_\beta$ için
$$ d e_\beta = \sum_{\alpha} (S_\beta \cdot B_\alpha) \, e_\alpha , $$ {#eq:hndl-boundary-operator}
eşitliği geçerlidir; burada toplam $\lambda$-kulplar üzerindendir.
3. Bütün $k$ için $H_k(C) \cong H_k(W, V)$ olur. Her değişmeli $G$ grubu için $C \otimes G$ kompleksinin homolojisi $H_k(W, V; G)$'dir.
:::

::: proof
*Madde 1.* @lem:hndl-core gereğince $(W_{(\lambda)}, W_{(\lambda-1)})$ çifti, bir deformasyon farkıyla, her $\lambda$-kulp için bir $\lambda$-hücre eklenmiş $W_{(\lambda-1)}$'dir. @lem:cell-skeleta içindeki madde 1'in ispatı yalnızca bunu kullanır. Bu yüzden $H_k(W_{(\lambda)}, W_{(\lambda-1)})$, $k = \lambda$ için $e_\alpha$'lar üzerinde serbesttir, $k \neq \lambda$ için de $0$'dır.

*Madde 2.* $\lambda$-kulp $h_\alpha$ için
$$ c_\alpha \colon W_{(\lambda)} \to D^\lambda / S^{\lambda-1} , \qquad c_\alpha(x, y) = x \ \text{ şurada: } h_\alpha , $$ {#eq:hndl-collapse}
olsun ve $c_\alpha$ geri kalan her şeyi $S^{\lambda-1}/S^{\lambda-1}$ taban noktasına göndersin. Bu dönüşüm süreklidir, çünkü $h_\alpha$'nın başka bir parçada da yatan noktaları için $|x| = 1$ olur. $c_\alpha$ dönüşümü $W_{(\lambda-1)}$'i taban noktasına, $e_\alpha$'yı $\iota_\lambda$'nın sınıfına, diğer bütün $e_{\alpha'}$ elemanlarını da $0$'a gönderir. Tanım gereği $d e_\beta$, $[S_\beta]$'nın görüntüsüdür. Bu yüzden onun $e_\alpha$'daki katsayısı, $(c_\alpha|_{S_\beta})_* [S_\beta]$'nın $\iota_\lambda$'nın sınıfındaki katsayısıdır.

$\lambda \geq 1$ olsun. O zaman $S_\beta$ ve $D^\lambda/S^{\lambda-1}$, $\lambda$ boyutlu kürelerdir ve katsayı $c_\alpha|_{S_\beta}$'nın derecesidir. $S_\beta$'yı, $B_\alpha$'ya transversal olana kadar küçük bir izotopiyle hareket ettirebiliriz. Bu ne dereceyi ne de kesişim sayısını değiştirir. $S_\beta$'nın $0 \in D^\lambda$ üzerindeki noktaları, $S_\beta \cap B_\alpha$'nın noktalarıdır. Böyle bir $p$ noktasında $x|_{S_\beta}$'nın türevi $T_pS_\beta \to T_pN_\lambda \to T_pN_\lambda/T_pB_\alpha = T_0D^\lambda$ dönüşümüdür. Transversallik gereğince bu bir izomorfizmadır. Noktanın $S_\beta \cdot B_\alpha$ içindeki işareti, ancak ve ancak bu izomorfizma yönlendirmeyi koruyorsa $+1$'dir. Üreteçlerin seçimi gereğince $c_\alpha|_{S_\beta}$'nın $p$'deki yerel derecesi o zaman $+1$, diğer durumda $-1$'dir. @lem:cell-local-sum gereğince derece bunların toplamıdır, yani $S_\beta \cdot B_\alpha$'dır.

$\lambda = 0$ olsun. O zaman $B_\alpha$, $h_\alpha$ yuvarının sınır küresinin bütünüdür ve $[S_\beta] = [\varphi(1, 0)] - [\varphi(-1, 0)]$ olur. Bu yüzden katsayı, 1-kulp bu yuvarda bitiyorsa $+1$, orada başlıyorsa $-1$, her ikisini de yapıyorsa ya da hiçbirini yapmıyorsa $0$'dır. Bu $S_\beta \cdot B_\alpha$'dır, çünkü $S^0 = \partial D^1$'in $\pm 1$ noktalarının işaretleri $\pm 1$'dir. Burada $h_\alpha$'nın bir nokta olan özünün işareti $+$'dır. İşaret $-$ olursa hem $e_\alpha$ hem de $B_\alpha$'nın normal uzayının yönlendirmesi değişir ve formül doğru kalır.

*Madde 3.* $W_{(-1)} = V \times [0, 1]$ kümesi $V$'ye retrakte olur. $(W_{(\lambda)}, W_{(\lambda-1)}, V)$ üçlülerinin dizilerinden ve madde 1'deki değerlerden tümevarımla şunları elde ederiz: $k > \lambda$ için $H_k(W_{(\lambda)}, V) = 0$ ve $k < \lambda$ için $H_k(W_{(\lambda)}, V) \cong H_k(W, V)$. @thm:cell-cellular-singular teoreminin ispatı yalnızca bu olguları kullanır. O ispatı $X^\lambda$'nın yerine $(W_{(\lambda)}, V)$ koyarak okuyun. $G$ katsayılarıyla gruplar $H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}; G) = C_\lambda \otimes G$ olur ve aynı ispat işler.
:::

Boyut $3$ iken ve $\lambda = 1$ için $S_\beta \cdot B_\alpha$ sayılarını, @fig:hndl-matrix içindeki gibi, bir yüzey üzerindeki eğrilerin kesişmeleri olarak çizebiliriz.

::: figure fig:hndl-matrix {fig=g9-hndl-matrix width=0.95}
İki kirişli bir yuvarı sınırlayan $N_1$ yüzeyi, $B_1$ ve $B_2$ kuşak çemberleri boyunca kesilip açılmış. Sonuç, her kuşak çemberi için iki tane olmak üzere dört delikli bir küredir ve bir düzlem olarak çizilmiştir. Aynı numaralı noktalar birbirine yapıştırılır. Bir plakanın yapıştırma çemberi $S$, $B_1$'i $+$, $+$, $-$ işaretleriyle üç kez, $B_2$'yi $-$ işaretiyle bir kez keser. Bu yüzden plaka için $d e = e_1 - e_2$ olur.
:::

Demek ki $d \colon C_{\lambda+1} \to C_\lambda$ dönüşümünün $D_{\lambda+1}$ matrisinde her $\lambda$-kulp için bir satır, her $(\lambda+1)$-kulp için bir sütun vardır ve matrisin elemanları $S_\beta \cdot B_\alpha$ sayılarıdır. Bir özün yeni bir yönlendirmesi, komşu iki matriste bir satırın ve bir sütunun işaretini değiştirir.

::: example ex:hndl-projective-plane (Projektif düzlem)
$\mathbb{R}P^2$; bir disk, yarım dönüşlü bir şerit ve bir kapaktır. Şerit aynı diskte başlar ve biter, bu yüzden $D_1 = (0)$ olur. Kapağın yapıştırma çemberi Möbius şeridinin kenarıdır. Şeridin kuşak küresi $(0, 1)$ ve $(0, -1)$ noktalarından oluşur ve normal yönü $\partial/\partial x$'tir. Kenar, $y = 1$ tarafı boyunca $x$ yönünde ilerler, sonra disk boyunca gider ve yarım dönüş nedeniyle başladığı yer olan $x = -1$ ucuna geri gelir. Bu yüzden $y = -1$ boyunca da $x$ yönünde ilerler. Her iki noktanın işareti $+1$'dir ve $D_2 = (2)$ olur. $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$ ve $H_2 = 0$ elde ederiz. Mod $2$ her iki matris de $0$'dır ve bu, @ex:mrse-rpn ile uyumludur.

Düz bir şeritte $y = -1$ tarafındaki kenar $x$'e ters yönde ilerler. Bu yüzden iki kenar ve iki kapak vardır; $D_2 = \begin{pmatrix} 1 & -1 \end{pmatrix}$, $H_1 = 0$ ve $H_2 = \mathbb{Z}$ olur, tıpkı kürede olduğu gibi.
:::

::: example ex:hndl-lens-matrices (Mercek uzayları)
$V_1$ içi dolu simit, yani bir 1-kulbu olan bir 0-kulp olsun. Onun kuşak çemberi, $\partial V_1$ simidinin bir $B$ meridyenidir. $p \geq 1$ olsun ve $S$, bu simit üzerinde, içi dolu simit boyunca $p$ kez ve meridyen çevresinde $q$ kez dolanan bir eğri olsun; burada $q$ ile $p$ aralarında asaldır. $S$, simit üzerinde düz bir eğri olarak $B$'yi tam $p$ kez, hep aynı yönde keser. $S$ boyunca bir 2-kulp yapıştırın. Sonucun sınırı, $S$ boyunca kesilip açılmış ve iki diskle kapatılmış simittir; bu da bir küredir. Bir 3-kulp onu kapatır. 2-kulp ve 3-kulp, meridyeni $S$ olan ikinci bir içi dolu simit oluşturur. Bu yüzden @ex:tubn-solid-tori gereğince kapalı manifold, $p = 1$ için $S^3$, $p \geq 2$ için $L(p, q)$ mercek uzayıdır. Matrisler şunlardır:
$$ D_1 = (0) , \qquad D_2 = (p) , \qquad D_3 = (0) . $$ {#eq:hndl-lens-matrices}
3-kulbun $S_\beta$ küresi plakanın her iki yüzünün üzerinden ters yönlerde geçer, bu yüzden $D_3 = 0$ olur. Dolayısıyla homoloji $\mathbb{Z}$, $\mathbb{Z}/p$, $0$, $\mathbb{Z}$'dir. Matrisler $q$'yu bilmez.
:::

## Resimden dualite

Ayrışımı baş aşağı çevirin (@prop:hndl-dual). Yapıştırma küreleri ile kuşak küreleri rollerini değiştirir. Bu yüzden $S_\beta \cdot B_\alpha$ sayıları, işaret farkıyla ve satırlar ile sütunlar yer değiştirmiş olarak, dual matrislerin de elemanlarıdır. Poincaré dualitesinin nedeni budur ve bu bir ispat verir.

::: theorem thm:hndl-duality (Bir kobordizm için dualite) {lean="none: Mathlib has no Poincaré duality for manifolds"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir $n$-manifold olsun. $W$ yönlendirilmişse, bütün $k$ için
$$ H_k(W, V) \cong H^{n-k}(W, V') , \qquad H^k(W, V) \cong H_{n-k}(W, V') $$ {#eq:hndl-duality}
izomorfizmaları vardır. Bir yönlendirme olmadan aynısı $\mathbb{Z}/2$ katsayılarıyla geçerlidir.
:::

::: proof
$W$ yönlendirilmiş olsun. $V$'ye göre, $e_\alpha$ tabanlarında matrisleri $D_{\lambda+1}$ olan sıralı bir ayrışım alın. $V'$ sınırına göre dual ayrışımın özleri, kulpların eş özleridir. Her eş özü şöyle yönlendirin: özün yönlendirmesi, ardından eş özün yönlendirmesi, $W$'nin kulp üzerindeki yönlendirmesi olsun. $C^*$ dual ayrışımın zincir kompleksi, $e_\alpha^*$ da onun tabanı olsun. $h_\alpha$'nın indeksi $\lambda$ ise $e_\alpha^*$, $C^*_{n-\lambda}$ içinde yatar.

*İşaretler.* $p$, $S_\beta$ ile $B_\alpha$'nın $N_\lambda$ içindeki bir kesişmesi olsun. $\mathbf{s}$, $T_pS_\beta$'nın pozitif bir tabanı, $\mathbf{b}$ de $T_pB_\alpha$'nın pozitif bir tabanı olsun; burada $B_\alpha$ eş özün sınırı olarak yönlendirilmiştir. $\mathbf{u}$ yukarıyı, yani $W_{(\lambda)}$'dan $(\lambda+1)$-kulpların içini gösteren bir vektör olsun. Kesişme $D_{\lambda+1}$'de bir $\varepsilon$ işaretiyle, dual matriste bir $\varepsilon^*$ işaretiyle sayılır.

- Aşağıdan, $h_\alpha$'ya bakın. Öz boyunca $\mathbf{s}$'nin yönlendirmesi $\varepsilon$'dur. Eş özün pozitif bir tabanı $(\mathbf{u}, \mathbf{b})$'dir, çünkü $\mathbf{u}$, $h_\alpha$'nın dışını gösterir. Bu yüzden $(\mathbf{s}, \mathbf{u}, \mathbf{b})$'nin $W$ içindeki yönlendirmesi $\varepsilon$'dur.
- Yukarıdan, $h_\beta$'ya bakın. Onun özünün $p$'deki dış yönü $-\mathbf{u}$'dur, bu yüzden $(-\mathbf{u}, \mathbf{s})$ özün pozitif bir tabanıdır. $h_\beta$'nın eş özü boyunca $\mathbf{b}$ tabanının yönlendirmesi $\varepsilon^*$ olur. Bu yüzden $(-\mathbf{u}, \mathbf{s}, \mathbf{b})$'nin $W$ içindeki yönlendirmesi $\varepsilon^*$ olur.

$\mathbf{u}$'yu $\mathbf{s}$'nin $\lambda$ vektörünün ötesine geçirmek $(-1)^\lambda$ çarpanını, $\mathbf{u}$'nun işareti de bir çarpan daha verir. Bu yüzden
$$ \varepsilon^* = (-1)^{\lambda+1} \varepsilon , \qquad D^*_{n-\lambda} = (-1)^{\lambda+1} D_{\lambda+1}^{\mathsf{T}} , $$ {#eq:hndl-dual-matrix}
eşitlikleri geçerlidir; burada $D^*_{n-\lambda}$, $d^* \colon C^*_{n-\lambda} \to C^*_{n-\lambda-1}$ dönüşümünün matrisidir.

*İzomorfizma.* $\operatorname{Hom}(C, \mathbb{Z})$ kozincir kompleksinin $\lambda$ derecesinde $e_\alpha^\vee$ dual tabanı vardır ve $\lambda$ derecesinden $\lambda + 1$ derecesine giden $\delta$ dönüşümünün matrisi $D_{\lambda+1}^{\mathsf{T}}$'dir. İşaretleri $\theta_0 = 1$ ve $\theta_{\lambda+1} = (-1)^{\lambda+1} \theta_\lambda$ ile tanımlayın, ayrıca şunu tanımlayın:
$$ T \colon \operatorname{Hom}(C_\lambda, \mathbb{Z}) \to C^*_{n-\lambda} , \qquad T(e_\alpha^\vee) = \theta_\lambda \, e_\alpha^* . $$
O zaman @eq:hndl-dual-matrix gereğince $d^* T = T \delta$ olur. Bu yüzden $T$ bir kompleks izomorfizmasıdır ve şunu elde ederiz:
$$ H^\lambda(\operatorname{Hom}(C, \mathbb{Z})) \cong H_{n-\lambda}(C^*) \cong H_{n-\lambda}(W, V') . $$
Soldaki grup $H^\lambda(W, V)$'dir. @thm:coh-uct gereğince her ikisi de $\operatorname{Hom}(H, \mathbb{Z}) \oplus \operatorname{Ext}(H', \mathbb{Z})$'dir; burada @thm:hndl-boundary-operator içindeki madde 3 gereğince $H \cong H_\lambda(W, V)$ ve $H' \cong H_{\lambda-1}(W, V)$ olur. Bu, $k = \lambda$ ile @eq:hndl-duality içindeki ikinci izomorfizmadır. Birincisi, $V$'nin yerine $V'$ ve $k$'nin yerine $n - k$ konmuş ikincisidir.

*Mod $2$.* Aynı ispat işaretler ve yönlendirmeler olmadan işler. @thm:coh-uct içinde $\mathbb{Z}$'nin yerine $\mathbb{Z}/2$ cismini koyarız: $\operatorname{Hom}(C \otimes \mathbb{Z}/2, \mathbb{Z}/2)$'nin kohomolojisi, $C \otimes \mathbb{Z}/2$'nin homolojisinin dual uzayıdır ve aynısı $H^\lambda(W, V; \mathbb{Z}/2)$ için de geçerlidir.
:::

Bir sonuç homoloji gerektirmez. $V = \emptyset$ alın. $\lambda$ indeksli $c_\lambda$ kulbu olan ayrışım için ve dual ayrışım için @eq:hndl-euler gereğince şunlar geçerlidir:
$$ \chi(W) = \sum_\lambda (-1)^\lambda c_\lambda , \qquad \chi(W) = \chi(\partial W) + \sum_\lambda (-1)^{n-\lambda} c_\lambda . $$ {#eq:hndl-euler-boundary}
Bu yüzden tek $n$ için $\chi(\partial W) = 2\chi(W)$ olur. Çift $n$ için sınırın boyutu tektir ve @prop:pdual-odd-euler gereğince $\chi(\partial W) = 0$ olur. Demek ki bir sınırın Euler karakteristiği her zaman çifttir ve ne $\mathbb{R}P^2$ ne de $\mathbb{C}P^2$ kompakt bir manifoldun sınırıdır.

## Sınırı olan bir manifoldun formu

$W$, $4k$ boyutlu, $k \geq 1$, kompakt yönlendirilmiş bir manifold olsun. Kapalı bir $W$'nin, @def:pdual-intersection-form ile verilen kesişim formu vardır. Bu forma $W$'nin bir sınırı olduğunda da ihtiyacımız var. Bir yaka, $K \subset \operatorname{int} W$ olan öyle kompakt kümeler verir ki $W$'den $K$ çıkarılınca $\partial W$'nin açık bir yakası kalır. Eksizyon ve homotopi gereğince $H_m(\operatorname{int} W, \operatorname{int} W \setminus K) \cong H_m(W, \partial W)$ olur ve aynısı kohomoloji için de geçerlidir. Böylece yönlendirmenin $\mu_K$ sınıfı bir $[W, \partial W] \in H_{4k}(W, \partial W)$ sınıfı verir. Bu $K$ kümeleri kompakt kümeler arasında kofinaldir, bu yüzden $H^m_c(\operatorname{int} W) \cong H^m(W, \partial W)$ olur ve @thm:pdual-duality şunu söyler:
$$ D \colon H^m(W, \partial W) \to H_{4k-m}(W) , \qquad D(a) = a \frown [W, \partial W] , $$ {#eq:hndl-lefschetz}
dönüşümü her $m$ için bir izomorfizmadır.

::: definition def:hndl-form-boundary (Sınır varken form ve imza) {lean="none: Mathlib has no fundamental class of a manifold"}
$W$ kompakt yönlendirilmiş bir $4k$-manifold olsun, $k \geq 1$. Onun *kesişim formu* şudur:
$$ Q_W \colon H^{2k}(W, \partial W) \times H^{2k}(W, \partial W) \to \mathbb{Z} , \qquad Q_W(a, b) = \langle a \smile b, [W, \partial W] \rangle . $$ {#eq:hndl-form}
Onun *radikali*, bütün $b$ için $Q_W(a, b) = 0$ olan bütün $a$'ların kümesidir. $\mathbb{R}$ üzerinde form, radikale göre bölüm üzerinde dejenere olmayan simetrik bir form doğurur ve *imza*, $\sigma(W) = n_+ - n_-$ sayısıdır; burada $(n_+, n_-)$ bu formun imzasıdır (@def:form-signature).
:::

::: proposition prop:hndl-radical (Form ne zaman dejenere değildir?) {lean="none: Mathlib has no fundamental class of a manifold"}
$k \geq 1$ olmak üzere kompakt yönlendirilmiş bir $4k$-manifold $W$ için $j^* \colon H^{2k}(W, \partial W) \to H^{2k}(W)$ çiftin dönüşümü olsun.

1. $Q_W$ simetriktir ve $Q_W(a, b) = \langle j^*a, D(b) \rangle$ olur. Radikali, $j^*a$'nın bir burulma elemanı olduğu $a$'lardan oluşur. $Q_W$'nin rankı $j^*$ dönüşümünün rankıdır.
2. $W$ kapalıysa ya da $\partial W$'nin her bileşeni $S^{4k-1}$'in homolojisine sahipse, $Q_W$, $H^{2k}(W, \partial W)$'nin burulma alt grubuna göre bölümü üzerinde unimodülerdir: bir tabandaki matrisinin determinantı $\pm 1$'dir.
:::

::: proof
*Madde 1.* Her iki sınıfın derecesi çifttir, bu yüzden $a \smile b = b \smile a$ olur (@thm:cup-commutative). Çift için @prop:pdual-cap-cup içindeki madde 2 gereğince $\langle b \smile a, [W, \partial W] \rangle = \langle j^*a, b \frown [W, \partial W] \rangle$ olur. @eq:hndl-lefschetz gereğince $D(b)$ elemanı $H_{2k}(W)$'nin bütününü dolaşır. Bu yüzden $a$, ancak ve ancak $j^*a$'nın $H_{2k}(W)$'nin bütünü üzerindeki değeri $0$ ise radikaldedir. @thm:coh-uct gereğince bu özelliği taşıyan sınıflar $\operatorname{Ext}(H_{2k-1}(W), \mathbb{Z})$'yi oluşturur; bu da $H^{2k}(W)$'nin burulma alt grubudur. Formun rankı, grubun rankı eksi radikalin rankıdır.

*Madde 2.* Çiftin tam dizisi şunu içerir:
$$ H^{2k-1}(\partial W) \to H^{2k}(W, \partial W) \xrightarrow{j^*} H^{2k}(W) \to H^{2k}(\partial W) . $$
$W$ kapalıysa dıştaki gruplar $0$'dır. Değilse, $0 < 2k - 1$ ve $2k < 4k - 1$ olduğu için $0$'dırlar. Bu yüzden $j^*$ bir izomorfizmadır. Burulma farkıyla, değerlendirme $H^{2k}(W)$'den $\operatorname{Hom}(H_{2k}(W), \mathbb{Z})$'ye bir izomorfizmadır, $D$ de $H^{2k}(W, \partial W)$'den $H_{2k}(W)$'ye bir izomorfizmadır. Bu yüzden $a \mapsto Q_W(a, \cdot)$, grubun burulma alt grubuna göre bölümünden bu bölümün dualine bir izomorfizmadır ve matris $\mathbb{Z}$ üzerinde tersinirdir.
:::

::: check chk:hndl-complex
1. Klein şişesinin homolojisini bir disk, yarım dönüşlü iki şerit ve bir kapaktan hesaplayın.
2. @eq:hndl-boundary-operator içinde neden $W$'nin bir yönlendirmesi gerekmez?
3. Yukarıdan bakarsak hangi matrisin elemanları $S_\beta \cdot B_\alpha$ olur ve $n = 3$ ile $\lambda = 1$ için işareti nedir?
4. Kompakt yönlendirilmiş bir 4-manifold $W$'nin bir 0-kulbu ve bir 2-kulbu vardır. $H_2(W)$ ve $H_1(W, \partial W)$ nedir?
5. Kompakt bir 5-manifoldun sınırı $S^4 \sqcup \mathbb{C}P^2$ olabilir mi?
:::

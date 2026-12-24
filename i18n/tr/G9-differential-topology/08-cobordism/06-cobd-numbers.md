---
title: Ayırt eden sayılar
source: content/G9-differential-topology/08-cobordism/06-cobd-numbers.md
source_hash: "5f0c419d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir manifoldun sınır olmadığını nasıl gösteririz? Bütün kompakt $W$ manifoldlarına bakamayız. Her sınır için $0$ olan bir sayıya ihtiyacımız var. Bu kısımda böyle iki sayı tam ispatlarıyla yer alır: mod $2$ Euler karakteristiği ve imza.

## Mod 2 Euler karakteristiği

::: proposition prop:cobd-euler (Mod 2 Euler karakteristiği) {lean="none: Mathlib has no cobordism relation"}
Kapalı bir $M$ manifoldu sınır ise $\chi(M)$ çifttir. Dolayısıyla $[M] \mapsto \chi(M) \bmod 2$, iyi tanımlı bir $\mathfrak{N}_* \to \mathbb{Z}/2$ halka homomorfizmasıdır.
:::

::: proof
$W$ kompakt olmak üzere $M = \partial W$ olsun. $\dim M$ tek ise $\chi(M) = 0$ olur (@prop:pdual-odd-euler). $\dim M$ çift ise @eq:hndl-euler-boundary gereğince $\chi(M) = 2\chi(W)$ olur. Euler karakteristiği ayrık birleşimler için toplamsaldır. $M$ ile $M'$ kobordant ise $M \sqcup M'$ sınırdır, dolayısıyla $\chi(M) + \chi(M')$ çifttir. Kapalı manifoldlar sonlu CW komplekslerinin homotopi tipindedir (@thm:mrse-cw). Dolayısıyla bir çarpım için, $\mathbb{R}$ katsayılı @thm:cup-kunneth gereğince $\chi(M \times N) = \chi(M)\chi(N)$ olur.
:::

Cerrahi de aynı şeyi gösterir: @eq:cobd-surgery-euler gereğince her cerrahi $\chi$'yi $0$ ya da $\pm 2$ kadar değiştirir. @exr:cobd-double, $W$'nin çiftlenmişiyle üçüncü bir ispat verir.

::: example ex:cobd-rp-even (Sınır olmayan projektif uzaylar)
$\chi(\mathbb{R}P^{2k}) = 1$ ve $\chi(\mathbb{C}P^{2k}) = 2k + 1$ olur, böyle uzayların bir çarpımının Euler karakteristiği de tektir. Dolayısıyla bunların hiçbiri sınır değildir. Özel olarak, her çift $n$ için $\mathfrak{N}_n \neq 0$ olur. $k = 1$ için bu, @prop:cobd-low ispatının son adımıdır.
:::

Bu sayı her şeyi görmez. $\mathbb{R}P^4$ ve $\mathbb{R}P^2 \times \mathbb{R}P^2$ manifoldlarının her ikisi için de $\chi = 1$ olur, ama bunlar kobordant değildir (@exr:cobd-rp4).

## İmza

$M$, boyutu $n = 4k$ olan kapalı yönlendirilmiş bir manifold ve $k \geq 0$ olsun. Şu form
$$ Q_M(x, y) = \langle x \smile y, [M] \rangle , \qquad x, y \in H^{2k}(M; \mathbb{R}) , $$ {#eq:cobd-form}
$2k$ çift olduğu için simetriktir ve @thm:pdual-pairing gereğince dejenere değildir. $M$ bağlantılı değilse bu form, bileşenlerin formlarının ortogonal toplamıdır. $M$ için **manifoldun imzası** (signature of a manifold), bu formun $\sigma(M) = n_+ - n_-$ imzasıdır, yani pozitif karelerin sayısı eksi negatif karelerin sayısıdır. @def:form-signature içinde bu sözcük $(n_+, n_-)$ ikilisi anlamına gelir, burada ise fark anlamına gelir. $n = 0$ için imza, noktaların işaretlerinin toplamıdır. $4$ sayısı $n$'yi bölmüyorsa $\sigma(M) = 0$ alırız, ayrıca $\sigma(\emptyset) = 0$ alırız.

::: lemma lem:cobd-half (Uzayın yarısı izotroptur) {lean="none: Mathlib has sigPos and sigNeg for a quadratic form, but no statement about an isotropic subspace of half the dimension; the statement for the dimensions of a positive and a negative definite part is the Lean exercise of this chapter"}
$Q$, boyutu $2r$ olan bir $V$ gerçek vektör uzayı üzerinde dejenere olmayan simetrik bir çift doğrusal form olsun. Boyutu $r$ olan ve bütün $x, y \in L$ için $Q(x, y) = 0$ koşulunu sağlayan bir $L$ alt uzayı varsa $Q$'nun imzası $0$'dır.
:::

::: proof
$V = P \oplus N$ olsun; burada $Q$, $P$ üzerinde pozitif tanımlı ve $N$ üzerinde negatif tanımlıdır. $L \cap P$ içindeki bir vektör için $Q(x, x) = 0$ olur, dolayısıyla bu vektör $0$'dır. Buradan $\dim L + \dim P \leq 2r$, dolayısıyla $\dim P \leq r$ olur. Aynı şekilde $\dim N \leq r$ olur. Toplam $2r$'dir, dolayısıyla $\dim P = \dim N = r$ olur.
:::

::: theorem thm:cobd-signature (İmza bir kobordizm değişmezidir) {lean="none: Mathlib has no fundamental class and no signature of a manifold"}
$M$, $M'$ ve $N$ kapalı yönlendirilmiş manifoldlar olsun.

1. $\dim M = \dim M'$ ise $\sigma(M \sqcup M') = \sigma(M) + \sigma(M')$ olur, ayrıca $\sigma(-M) = -\sigma(M)$ olur.
2. $M$, kompakt yönlendirilmiş bir manifoldun yönlendirilmiş sınırı ise $\sigma(M) = 0$ olur.
3. $\sigma(M \times N) = \sigma(M) \, \sigma(N)$.

Dolayısıyla $\sigma \colon \Omega_* \to \mathbb{Z}$ bir halka homomorfizmasıdır.
:::

Madde 1 tanımdan çıkar, çünkü $[-M] = -[M]$ olur. İşin özü madde 2'dir. @fig:cobd-half bunun fikrini gösterir: $W$ üzerine genişleyen sınıflar orta kohomolojinin yarısını doldurur.

::: figure fig:cobd-half {fig=g9-cobd-half width=0.9}
(a) $S^2 \times S^2$'nin formu, $\mathbb{R}^2$ üzerinde $2xy$'dir. Boyalı kısımda pozitiftir. $L$ doğrusu $W = D^3 \times S^2$'den gelir. Pozitif kısım ile negatif kısım arasında yer alır, dolayısıyla negatif yön sayısı kadar pozitif yön vardır. (b) $\mathbb{C}P^2 \sqcup \mathbb{C}P^2$'nin formu $x^2 + y^2$'dir. Hiçbir doğru izotrop değildir, dolayısıyla yönlendirilmiş hiçbir $W$ yoktur.
:::

::: proof (Madde 2)
$M = \partial W$, $\dim M = 4k$ ve $p = 2k$ olsun. $k = 0$ için iddia @eq:oint-sum-zero eşitliğidir, o hâlde $k \geq 1$ olsun. Bütün kohomolojiler gerçek katsayılıdır. $i \colon M \to W$ içerme dönüşümü olsun ve $L$ şu olsun:
$$ L = i^* H^p(W) \subseteq H^p(M) . $$

*$L$ izotroptur.* De Rham teoremi gereğince $H^p(W)$'nin iki sınıfını $W$ üzerindeki $\omega$ ve $\omega'$ kapalı formlarıyla temsil ederiz. Stokes teoremi gereğince şu eşitlik geçerlidir:
$$ Q_M(i^*[\omega], i^*[\omega']) = \int_{\partial W} \omega \wedge \omega' = \int_W d(\omega \wedge \omega') = 0 . $$ {#eq:cobd-stokes}

*$L$'nin boyutu yarısı kadardır.* $(W, M)$ çiftinin uzun tam dizisine bakalım. Onu $H^p(M)$'de keseriz:
$$ 0 \to H^0(W, M) \to H^0(W) \to H^0(M) \to \dots \to H^p(W, M) \to H^p(W) \to L \to 0 , $$ {#eq:cobd-left}
$$ 0 \to H^p(M)/L \to H^{p+1}(W, M) \to H^{p+1}(W) \to \dots \to H^{4k+1}(W, M) \to H^{4k+1}(W) \to 0 . $$ {#eq:cobd-right}
Her ikisi de tamdır, çünkü $L$, $H^p(W)$'nin görüntüsüdür ve dolayısıyla bir sonraki dönüşümün çekirdeğidir. @thm:hndl-duality ve @thm:coh-uct gereğince gerçek boyutlar şu eşitlikleri sağlar:
$$ \dim H^j(W, M) = \dim H^{4k+1-j}(W) , \qquad \dim H^j(M) = \dim H^{4k-j}(M) . $$
Dolayısıyla ikinci dizi, sağdan sola okunduğunda, birinciyle aynı boyutlara sahiptir: $H^{4k+1}(W)$ ile $H^0(W, M)$ eşleşir, $H^{4k+1}(W, M)$ ile $H^0(W)$ eşleşir, $H^{4k}(M)$ ile $H^0(M)$ eşleşir ve bu böyle sürer; en sonda $H^{p+1}(W, M)$ ile $H^p(W)$ eşleşir. Bir tam dizide boyutların almaşık toplamı $0$'dır, dolayısıyla son boyutu diğerleri belirler. Buradan $\dim L = \dim H^p(M)/L$, yani $\dim H^p(M) = 2 \dim L$ olur. Şimdi @lem:cobd-half, $\sigma(M) = 0$ verir.
:::

::: proof (Madde 3)
$m = \dim M$ ve $n = \dim N$ olsun. $4$ sayısı $m + n$'yi bölmüyorsa her iki taraf da $0$'dır. $m + n = 4k$ olsun. Gerçek katsayılarla, @thm:mrse-cw ve @thm:cup-kunneth gereğince şu geçerlidir:
$$ H^{2k}(M \times N) = \bigoplus_i A_i , \qquad A_i = H^i(M) \otimes H^{2k-i}(N) . $$
$a \otimes b \in A_i$ ile $a' \otimes b' \in A_j$'nin çarpımı $\pm (a \smile a') \otimes (b \smile b')$'dür. $i + j = m$ olmadıkça bu çarpım en üst derecede $0$'dır. Dolayısıyla form, $i < m/2$ olmak üzere $A_i \oplus A_{m-i}$ parçalarının ve, çift $m$ için, $A_{m/2}$ parçasının ortogonal toplamıdır. Bu parçaların hiçbiri dejenere değildir. Birinci türde $A_i$ izotroptur ve $M$ ile $N$ üzerindeki dualite gereğince $\dim A_i = \dim A_{m-i}$ olur. Dolayısıyla @lem:cobd-half gereğince bu parçaların imzası $0$'dır. $m$ tek ise başka parça yoktur ve $\sigma(M)\sigma(N) = 0$ da olur.

$m$ çift olsun. O zaman $n$ çifttir ve $A_{m/2} = H^{m/2}(M) \otimes H^{n/2}(N)$ üzerinde form, $(-1)^{(m/2)(n/2)}$ işaretiyle $\pm Q_M \otimes Q_N$'dir. $4$ sayısının $m$ ile $n$'yi böldüğünü varsayalım. İşaret $+$'dır. $Q_M$ ile $Q_N$'yi köşegenleştiren tabanlarda tensör çarpımı köşegendir ve köşegeninde bu iki formun köşegen elemanlarının çarpımları bulunur. Dolayısıyla imza $\sigma(M)\sigma(N)$ çarpımıdır. Diğer durumda mod $4$'te $m \equiv n \equiv 2$ olur. O zaman $Q_M$ ile $Q_N$ alternedir. Alterne formların normal biçimi gereğince (@thm:form-symplectic-basis), boyutu yarısı kadar olan izotrop bir $L' \subset H^{m/2}(M)$ vardır. Dolayısıyla $L' \otimes H^{n/2}(N)$ izotroptur ve boyutu yarısı kadardır, imza da iddia edildiği gibi $0$'dır.
:::

::: example ex:cobd-cp2 (Karmaşık sayılar üzerinde projektif düzlem)
$H^2(\mathbb{C}P^2; \mathbb{R})$'nin, $\langle a \smile a, [\mathbb{C}P^2] \rangle = 1$ koşulunu sağlayan $a$ tabanı vardır, dolayısıyla $\sigma(\mathbb{C}P^2) = 1$ olur. Aynı şekilde bütün $k$ için $\sigma(\mathbb{C}P^{2k}) = 1$ olur. Dolayısıyla $\mathbb{C}P^{2k}$'nin $\Omega_{4k}$ içindeki mertebesi sonsuzdur. Euler karakteristiği tektir, dolayısıyla yönlendirme olmadan da sınır değildir. $S^2 \times S^2$ için formun matrisi, imzası $0$ olan $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisidir ve gerçekten de $S^2 \times S^2$, $D^3 \times S^2$'nin sınırıdır.
:::

Bu kısmın iki sayısı birbiriyle ilişkilidir. *Boyutu $4k$ olan her kapalı yönlendirilmiş $M$ için mod $2$'de $\chi(M) \equiv \sigma(M)$ olur.* Dualite gereğince $b_i$ ve $b_{4k-i}$ Betti sayıları eşittir, dolayısıyla $\chi(M) \equiv b_{2k}$ olur. İmza, toplamı $b_{2k}$ olan iki sayının farkıdır.

Boyut 4'te imza her şeyi belirler. @thm:cobd-ring teoreminin 3. maddesi gereğince $\Omega_4$'ü $[\mathbb{C}P^2]$ üretir ve $\sigma(\mathbb{C}P^2) = 1$ olur. Dolayısıyla $[M] = \sigma(M) [\mathbb{C}P^2]$ olur ve *kapalı yönlendirilmiş bir 4-manifold, ancak ve ancak imzası $0$ ise kompakt yönlendirilmiş bir 5-manifoldun sınırıdır*.

## Karakteristik sayılar

Boyut 8'de imza yeterli değildir: $\mathbb{C}P^4$ ve $\mathbb{C}P^2 \times \mathbb{C}P^2$ manifoldlarının her ikisi için de $\sigma = 1$ olur, ama @thm:cobd-ring gereğince sınıfları bağımsızdır. Başka ne var? Nereye bakacağımızı Thom'un yapısı söyler. Kapalı bir $M^n \subset \mathbb{R}^{n+k}$ manifoldunun, Grassmann manifolduna giden bir $\nu \colon M \to \mathrm{Gr}(k, \mathbb{R}^N)$ dönüşümü vardır. Her $c \in H^n(\mathrm{Gr}; \mathbb{Z}/2)$ sınıfı bir $\langle \nu^* c, [M] \rangle \in \mathbb{Z}/2$ sayısı verir. $M = \partial W$ ise, @thm:cobd-thom ispatında gördüğümüz gibi, $\nu$ dönüşümü $W$ üzerine genişler. Dolayısıyla $\nu^*c$, $W$'nin bir sınıfının kısıtlamasıdır ve sayı $0$'dır. Bunlar $M$'nin *karakteristik sayılarıdır*.

Söz konusu sınıfları G11 kurar. Her $E \to B$ vektör demeti için $w_i(E) \in H^i(B; \mathbb{Z}/2)$ *Stiefel-Whitney sınıfları* ve $p_i(E) \in H^{4i}(B; \mathbb{Z})$ *Pontryagin sınıfları* vardır. $E = TM$ için $w_i(M)$ ve $p_i(M)$ yazarız. $w_1(M)$ sınıfı yönlendirme karakteridir: bir ilmek yönlendirmeyi tersine çeviriyorsa sınıfın o ilmek üzerindeki değeri $1$'dir. Toplam derecesi $n = \dim M$ olan bir $w_i(M)$ sınıfları çarpımının $[M]$ üzerinde bir değeri vardır, bu bir *Stiefel-Whitney sayısıdır*. Toplam derecesi $n = 4k$ olan bir $p_i(M)$ çarpımı bir *Pontryagin sayısı* verir. Örneğin $w_n(M)$'nin değeri $\chi(M) \bmod 2$'dir.

::: theorem thm:cobd-numbers (Karakteristik sayılar belirler: Thom ve Wall, ispatsız verilmiştir) {lean="none: Mathlib has no characteristic classes of vector bundles"}
1. Aynı boyutlu iki kapalı manifold, ancak ve ancak Stiefel-Whitney sayıları aynı ise kobordanttır.
2. Aynı boyutlu iki kapalı yönlendirilmiş manifold, ancak ve ancak Stiefel-Whitney sayıları aynı ve Pontryagin sayıları aynı ise yönlendirilmiş kobordanttır.
:::

Madde 1, [@thom1954] içindedir. Madde 2, [@wall1960b] kaynağının ana sonucudur. @thm:cobd-signature gereğince imza bir $\Omega_{4k} \to \mathbb{Z}$ homomorfizmasıdır, dolayısıyla Pontryagin sayılarının rasyonel bir bileşimi olmalıdır. $k = 1$ ve $k = 2$ için bu bileşim şudur:
$$ \sigma(M^4) = \tfrac{1}{3} \langle p_1, [M] \rangle , \qquad \sigma(M^8) = \tfrac{1}{45} \langle 7p_2 - p_1^2, [M] \rangle . $$ {#eq:cobd-l-genus}
Bu, Hirzebruch'un imza teoreminin düşük boyutlardaki hâlidir [@milnorstasheff1974, Kısım 19]. Paydaların bir sonucu vardır. $\sigma = 8$ ve $p_1 = 0$ olan kapalı pürüzsüz bir 8-manifold için $[M]$ üzerinde $7p_2 = 360$ olurdu, oysa $360$, $7$'nin bir katı değildir. Dolayısıyla böyle bir manifold yoktur. Ama Bölüm 10, $E_8$ formundan bu türden, sınırı olan bir 8-manifold kurar ve bu çelişki, boyutu $7$ olan ve $S^7$'ye difeomorf olmayan bir küre bulur.

::: check chk:cobd-numbers
1. $M$, boyutu $4k$ olan kapalı ve yönlendirilmiş bir manifolddur ve yönlendirmeyi tersine çeviren bir difeomorfizması vardır. $\sigma(M)$ nedir? Bu, $\mathbb{C}P^2$ hakkında ne söyler?
2. $\mathbb{C}P^2 \mathbin{\#} \mathbb{C}P^2 \mathbin{\#} (-\mathbb{C}P^2)$ için $\sigma$ ve $\chi$ değerlerini bulun. Bu manifold, yönlendirmeyle ya da yönlendirme olmadan, sınır mıdır?
3. @thm:cobd-signature teoreminin 2. maddesinin ispatı, $W$'nin yönlendirilmiş olmasını nerede kullanır?
:::

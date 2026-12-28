---
title: Çözümler
source: content/G9-differential-topology/09-h-cobordism-theorem/solutions.md
source_hash: "23f65350"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hcob-opening
1. Şeritten sonraki üst sınır iki çemberden oluşur ve kapak bunlardan birini kapatır. Bu çember şeridin üzerinden bir kez geçer. Dolayısıyla özün yönlendirmesine göre $D_2 = (1)$ ya da $D_2 = (-1)$ olur.
2. Küçük bir yuvarı çıkarılmış $S^2 \times D^4$ uzayı, iç sınırına göre, $2$ indeksli bir kulbu olan bir ayrışımdır. $C$ kompleksi $2$ derecesinde $\mathbb{Z}$, diğer yerlerde $0$'dır, dolayısıyla $H_2(W, V) = \mathbb{Z}$.
3. Evet. Tam dizi $\chi(W) = \chi(V)$ verir. $\mathbb{Z}/2$ katsayılı gruplar da sıfırdır ve @thm:hndl-duality gereğince $H_*(W, V'; \mathbb{Z}/2)$ de öyledir. Demek ki $\chi(W) = \chi(V')$.
:::

::: answer chk:hcob-statement
1. $V$ kapalı olduğundan $W$ kompakttır. $V$'nin homotopi tipinde olduğundan basit bağlantılıdır ve her iki ucu $V$'nin kopyasıdır. $V \times 0$ kümesi bir deformasyon retraktıdır, dolayısıyla $H_*(W, V) = 0$. Boyut en az $6$ olmalıdır, dolayısıyla $\dim V \geq 5$.
2. Evet. Yuvarın merkezi $\mathbf{0}$ ve yarıçapı $\frac12$ ise, $x \mapsto (x/|x|, |x|)$ ile $S^{n-1} \times [\frac12, 1]$'e difeomorftur. Dolayısıyla $S^{n-1}$'den $S^{n-1}$'e bir h-kobordizmdir.
3. “bağlantılı” satırı. $W$ bir h-kobordizm ise ve $V$'nin iki bileşeni varsa, $W$'nin de iki bileşeni vardır ve $V'$'nün bunların her birinde bir bileşeni vardır. Öyleyse teoremi her bileşene uygulayın.
:::

::: answer chk:hcob-first
1. 0-kulp disktir ve kuşak küresi onun bütün sınır çemberidir. Şerit bu çemberi soldaki bölgeye bağlar. Dolayısıyla 1-kulbun yapıştırma küresi iki noktadan oluşur ve bunlardan biri, çemberin üzerinde şeridin bittiği noktadır.
2. 0-kulbun kuşak küresi bütün $\partial D^n$ küresidir. Yapıştırma küresinin iki noktası vardır. Biri $V$'nin, biri $\partial D^n$'nin üzerindeyse, kesişim tek bir noktadır ve noktalar düzeyin açık bir parçasına transversaldir.
3. Grafik için. $S$, $B = \{ x = 0 \}$'a transversal olduğundan, $S$'nin $x$'e izdüşümü ortak noktada bir yerel difeomorfizmadır. Dolayısıyla $B$'nin yakınında $S$ küresi $x$'in bir fonksiyonunun grafiğidir.
4. Teorem, $h_\beta$'nın $Y \cup h_\alpha$'ya yapıştırılmış olmasını gerektirir. Bir indeksin bütün kulpları aynı anda, ayrık görüntülerle yapıştırıldığından, herhangi bir sıra alabiliriz. Diğerleri daha sonra gelir ve difeomorfizma ile birlikte taşınır.
:::

::: answer chk:hcob-whitney
1. $5$ boyutu, disk bir gömmeye dönüşürken kullanılır (@prop:trnv-discs). $M$'nin $3$ koboyutu, $s \geq 3$ koşuludur. Bu, disk $M$'den uzaklaştırılırken kullanılır, çünkü $2$ boyutlu bir disk, genel konumda, koboyutu en az $3$ olan bir altmanifolda değmez.
2. $\xi$'nin rankı $r - 1 = 1$, $\zeta$'nın rankı $s - 1 = 2$'dir. Dolayısıyla rankı $3$ olan bir demetteki bir $\mathbf{v}_1$ vektörü sınırdan diske genişletilmelidir.
3. Eğri, $x \neq 0$ olan noktalara aittir. $N$ tabakasının bu koordinatlarda yalnızca $x = 0$ olan noktaları vardır.
4. $\mathbf{v}$ çatısı merceğin her iki kenarı boyunca $q$'ya geri gelir. İki hâli ancak aynı yönlendirmeye sahiplerse birbirine uyar ve @eq:hcob-sign-frame bunun ters işaretler demek olduğunu söyler. Çatı olmadan, her iki tabakanın düz olduğu koordinatlar yoktur.
:::

::: answer chk:hcob-second
1. $2 \leq \lambda$ ve $\lambda + 1 \leq 3$ gerekir. Dolayısıyla yalnızca $\lambda = 2$.
2. $\lambda = n - 2$ için yapıştırma küresinin $N$ içindeki koboyutu $2$'dir ve tümleyeninin basit bağlantılı olması gerekmez. $n = 4$ ve $\lambda = 2$ için $D^4$'e, $S^3$ içindeki aşikâr bir çember boyunca $0$ çatılamasıyla bir 2-kulp yapıştırın. Yeni sınır $S^2 \times S^1$'dir ve grubu $\mathbb{Z}$'dir.
3. $n = 4$ için düzeylerin boyutu $3$'tür. Orada homotop çemberlerin izotop olması gerekmez, çünkü düğümler vardır, dolayısıyla @lem:hcob-circles geçerli olmaz. Adım 2'de dual kulpların indeksleri $2$ ve $3$'tür ve $2$ boyutlu bir hücre temel grubu değiştirebilir. Dolayısıyla $N_2$'nin basit bağlantılı olması gerekmez.
4. $c_1$ bir azalır ve $c_3$ bir artar. Her ikisinin işareti $-1$'dir, dolayısıyla alterne toplam değişmez.
:::

::: answer chk:hcob-matrix
1. Matris $I - 3E_{21}$'dir. Birinci kulp ikincinin üzerinden, her seferinde $-1$ işaretiyle, üç kez kayar.
2. Sütunları $C_{\lambda+1}$ serbest Abel grubunun bir tabanıdır. Dolayısıyla standart tabanın her vektörü bunların tam sayı katsayılı bir bileşimidir. Katsayılar tam sayı elemanlı bir ters matris oluşturur.
3. Sonraki tur eski biçimi kullanmaz. Yeni kompleksin tam olmasından yeniden başlar, yeni $b_\alpha$ elemanları seçer ve yeniden kaydırır. Yalnızca $\lambda$-kulpların sayısı önemlidir ve bu sayı her turda azalır.
4. Adım 3'te. Orada ayrışım $V'$'nden okunur ve @thm:hcob-second-cancellation alt ucun basit bağlantılı olmasını gerektirir.
:::

::: answer chk:hcob-spheres
1. $H_3(W, V) \cong H_3(M, B) = \mathbb{Z}^2$ grubu $0$ değildir. Dolayısıyla @thm:hcob-h-cobordism uygulanamaz. Basit bağlantılı uçlar sorun değildir.
2. Birim küreyi koruyan bir doğrusal dönüşüm ortogonaldir. Böyle bir dönüşüm için $\rho u \mapsto \rho \varphi^{-1}(u)$ formülü diskin bir doğrusal dönüşümüdür, dolayısıyla bir difeomorfizmadır.
3. $W$ h-kobordizminin boyutu $\dim V + 1$'dir ve teorem bunun en az $6$ olmasını gerektirir.
4. Van Kampen teoremi $S^2 \times D^k$ ve $S^2 \times S^{k-1}$ parçalarını kullanır. $k \geq 3$ için $S^{k-1}$ küresi basit bağlantılıdır, dolayısıyla her iki parça da öyledir. $k = 2$ için $P^\circ \times S^1$ parçasında ek olarak $\mathbb{Z}$ grubu vardır ve yapıştırma onu yok eder. Dolayısıyla sonuç aynıdır, ama akıl yürütme daha uzundur.
:::

::: answer chk:hcob-limits
1. Hepsinin burulması $0$'dır, dolayısıyla @thm:hcob-s-cobordism gereğince her biri bir $V \times [0, 1]$ silindiridir. Özellikle $V$'ye h-kobordant olan her manifold $V$'ye difeomorftur.
2. @lem:hcob-elementary gereğince determinantı $\pm 1$ olan her tam sayı elemanlı matris, elemanter matrislerin ve elemanları $\pm 1$ olan bir köşegen matrisin çarpımıdır. Bu sonuncusu, $1$ boyutlu bir $(\pm 1)$ matrisinin büyütülmüş ve iki koordinatın yerini değiştiren bir matrisle eşlenmiş hâlidir. Grup değişmelidir, dolayısıyla onun sınıfı da $0$'dır.
3. $W$'nin her ucuna bir $D^4$ diski yapıştırın. Elde edilen $\Sigma$ basit bağlantılıdır ve $S^4$'ün homolojisine sahiptir. Varsayım gereğince $S^4$'e difeomorftur. @thm:tubn-disc gereğince bir diski bir yarım küreye, sonra da diğerini karşı yarım küredeki küçük yuvarlak bir diske taşıyabiliriz. Dolayısıyla iki diskin tümleyeni $S^3 \times [0, 1]$'dir. $V$ ucunun bir difeomorfizması silindire bir çarpım olarak genişler, dolayısıyla onu $V$ üzerinde özdeşlik yapabiliriz.
:::

::: answer chk:hcob-computing
1. Sütun $2$'yi sütun $1$'den iki kez çıkarın: $\begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix}$. Sütun $1$'i sütun $2$'den iki kez çıkarın: $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$. Sütun $2$'yi sütun $1$'den çıkarın. Bunlar üç satır ve beş kaydırmadır.
2. Bir kaydırma determinantı değiştirmez, bir yönlendirme değişikliği ise işaretini değiştirir. Dolayısıyla köşegenin çarpımı $2$'dir ve birim matrise ulaşılamaz. Koçekirdeğin iki elemanı vardır.
3. Hayır. Matris için bir kaydırma listesinin var olduğunu ispatlar. Kulpların hareketi ayrıca her kaydırma için bir yay ve yok olması gereken her nokta çifti için bir Whitney diski gerektirir. Matris bunları bilmez.
:::

::: answer chk:hcob-g28-link
1. $m = n - 1$ boyutlu bir manifoldda $\lambda - 1$ boyutlu bir küre üzerinde cerrahi, bir $\lambda$-kulbun sınıra yaptığı şeydir. Kobordizm onun izidir. Son adım için, izin, içi üzerinde birkaç cerrahi daha yapıldıktan sonra, $H_*(W, V) = 0$ koşulunu sağlaması gerekir. O zaman @thm:hcob-h-cobordism homolojiyi bir difeomorfizmaya dönüştürür.
:::

## Alıştırmalar

::: solution exr:hcob-count
1. Sonlu ranklı serbest Abel gruplarından oluşan bir kompleks için rankların alterne toplamı homolojininkine eşittir. $C$ kompleksinin rankları $c_\lambda$, homolojisi $H_*(W, V) = 0$'dır. Dolayısıyla toplam $0$'dır.
2. $0 \to C_4 \to C_3 \to C_2 \to 0$ kompleksi tamdır. Dolayısıyla $D_3$ örtendir ve rankı $c_2$'dir, $D_4$ birebirdir ve rankı $c_4$'tür. Ayrıca $c_3 = c_2 + c_4$.
3. $0 \to C_4 \to C_3 \to 0$ kompleksi tamdır, dolayısıyla $D_4$ bir izomorfizmadır. Demek ki $c_3 = c_4$ ve $\det D_4 = \pm 1$.
:::

::: solution exr:hcob-one-five
1. $h_2$ kulbu $h_1$'in üzerinden $-1$ işaretiyle beş kez kayar. Her kaydırma sütun $1$'i sütun $2$'den çıkarır, dolayısıyla $5$ elemanı $0$'a iner.
2. $P = \begin{pmatrix} 1 & -5 \\ 0 & 1 \end{pmatrix}$ ve $P^{-1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$. İkincisi $D_{\lambda+1}$'in kendisidir ve $D_{\lambda+1} P = I$ olduğunda böyle olması gerekir.
3. Sütun $\mathbf{x}$ olsun. $D_{\lambda+1} D_{\lambda+2} = 0$ olduğundan $D_{\lambda+1}\mathbf{x} = \mathbf{0}$ olur. $D_{\lambda+1}$ matrisi tersinirdir, dolayısıyla $\mathbf{x} = \mathbf{0}$.
:::

::: solution exr:hcob-dimensions
1. $r = 1$, $s = 5$ için teorem hiçbir şey söylemez. $r = 2$, $s = 4$ için koşul 2 gerekir: $4$ boyutlu kürenin tümleyeni basit bağlantılıdır. $r = s = 3$ için koşul 1 yeterlidir: çevreleyen manifold basit bağlantılıdır, dolayısıyla her $C \cup C'$ ilmeği büzülebilirdir.
2. Düzeyin boyutu $5$'tir. 3-kulpların yapıştırma kürelerinin boyutu $2$, 2-kulpların kuşak kürelerinin boyutu $6 - 2 - 1 = 3$'tür.
3. Düzeyin boyutu yine $5$'tir. Şimdi 4-kulpların yapıştırma kürelerinin boyutu $3$, 3-kulpların kuşak kürelerinin boyutu $2$'dir. Dolayısıyla $s = 2$'dir, ama teorem $s \geq 3$ gerektirir. İki kürenin adlarını değiş tokuş edebiliriz. O zaman $r = 2$ ve $s = 3$ olur ve koşul 2, yapıştırma küresinin tümleyeninin basit bağlantılı olup olmadığını sorar. $V'$'nden gördüğümüz budur.
:::

::: solution exr:hcob-cylinder-pair
*$0$ ve $1$ indeksleri.* $V$'nin bir yakası ve ayrı bir disk, yani 0-kulp ile başlayın. Bir şerit yakanın dış kenarını diske bağlar. Kuşak küresi diskin sınır çemberidir. Yapıştırma küresi, şeridin özünün biri yakada, biri diskte olan iki ucundan oluşur. Ortak nokta diskteki uçtur ve $D_1 = (1)$ ya da $(-1)$ olur.

*$1$ ve $2$ indeksleri.* Bir şeridi, bükmeden, her iki ayağıyla yakanın dış kenarına yapıştırın. Üst sınırın artık iki çemberi vardır: içeride küçük bir çember ve dışarıda büyük bir çember. Kuşak küresi şeridin uzun kenarlarının iki orta noktasından oluşur. Küçük çemberin üzerine konan bir kapak dairesel halkayı verir. Yapıştırma küresi küçük çemberdir ve iki noktadan yalnız birini içerir. Dolayısıyla $D_2 = (1)$ ya da $(-1)$ olur.
:::

::: solution exr:hcob-three-slides
1. $h_1$'i $h_2$'nin üzerinden $+$ işaretiyle, sonra $h_2$'yi $h_1$'in üzerinden $-$ işaretiyle, sonra $h_1$'i $h_2$'nin üzerinden $+$ işaretiyle kaydırın:
$$ \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$
2. Bir kaydırma matrisi, determinantı $1$ olan $I + mE_{ji}$ ile çarpar. Dolayısıyla kaydırmalar determinantı korur ve burada determinant $-1$'dir. $h_1$'in özünün yönlendirmesinin değiştirilmesi madde 1'deki matrisi verir. Ardından üç kaydırma gelir.
3. Taban $(e_1, e_2)$'den $(e_1 + e_2, e_2)$'ye, sonra $(e_1 + e_2, -e_1)$'e, sonra $(e_2, -e_1)$'e geçer. Dolayısıyla üç kaydırma iki kulbun yerini değiştirir ve birini ters çevirir.
:::

::: solution exr:hcob-other-side
1. Bütün $H_i(W, V)$ grupları $0$ olduğundan, @thm:coh-uct gereğince bütün $H^j(W, V)$ grupları $0$'dır. Dualite, $V$ ile $V'$'nün rolleri değiştirilerek, $H_k(W, V') \cong H^{n-k}(W, V) = 0$ verir.
2. $C$, $V$'ye göre bir ayrışımın kompleksi olsun. Tamdır ve sonlu ranklı serbest değişmeli gruplardan oluşur. Dolayısıyla her $C_\lambda$, $\ker D_\lambda \oplus C_\lambda'$ biçimindedir ve $D_\lambda$, $C_\lambda'$'yü $\ker D_{\lambda-1}$ üzerine izomorf olarak gönderir. Burada $\ker D_{\lambda-1}$'in serbest olduğunu kullanırız. Dolayısıyla uygun tabanlarda her matris $\begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$ olur. Devrik matrisler de, bloklar ters sırada olmak üzere, bu biçimdedir ve tam bir kompleks oluştururlar. @eq:hndl-dual-matrix gereğince bunlar işaretler farkıyla dual ayrışımın matrisleridir ve işaretler ne çekirdekleri ne de görüntüleri değiştirir.
3. Önermede $W$ basit bağlantılıdır, dolayısıyla @prop:pdual-orientation-cover içindeki madde 4, $W$'nin içine uygulandığında, $W$'nin yönlendirilebilir olduğunu verir. Dolayısıyla madde 1, koşul 2'nin koşul 3'ü gerektirdiğini gösterir. $W$'yi baş aşağı çevirin: $V$ ile $V'$'nün yerleri değiştirilerek yapılan aynı akıl yürütme diğer yönü verir.
:::

::: solution exr:hcob-contractible
1. $\partial M = \emptyset$ ise $M$ kapalı, bağlantılı, yönlendirilmiş bir manifolddur ve $H_n(M) \cong \mathbb{Z}$ olur (@thm:pdual-closed). Ama $n \geq 2$'dir ve $M$ bir noktanın homolojisine sahiptir.
2. $V = \emptyset$ ve $V' = \partial M$ ile @thm:hndl-duality gereğince $H_k(M, \partial M) \cong H^{n-k}(M)$ olur. Bu, $k = n$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$'dır. Çiftin indirgenmiş gruplarla tam dizisi, $\tilde{H}_*(M) = 0$ olduğundan, bütün $k$'ler için $\tilde{H}_{k}(\partial M) \cong H_{k+1}(M, \partial M)$ verir. Dolayısıyla $\tilde{H}_{n-1}(\partial M) \cong \mathbb{Z}$ olur ve diğer bütün indirgenmiş gruplar $0$'dır. Bu, $S^{n-1}$'in homolojisidir.
3. Madde 2 gereğince $H_0(\partial M) = \mathbb{Z}$ ve $H_1(\partial M) = 0$. Dolayısıyla $\partial M$, cinsi $0$ olan bir tane kapalı yönlendirilmiş yüzeydir, yani bir küredir (@thm:cw-classification).
:::

::: solution exr:hcob-minus-disc
$B = f(D^n)$ ve $c$ onun merkezi olsun. $B \setminus c$ kümesi ışınlar boyunca $\partial B$'ye itilebilir, dolayısıyla $M$, $\Sigma \setminus c$'nin bir deformasyon retraktıdır. Bir noktanın koboyutu $n \geq 3$'tür. @prop:trnv-complement içindeki madde 2 gereğince $\pi_1(M) \cong \pi_1(\Sigma \setminus c) \cong \pi_1(\Sigma) = 1$ olur ve $M$ bağlantılıdır.

Eksizyon gereğince $H_k(M, \partial M) \cong H_k(\Sigma, B)$. $B$ büzülebilir olduğundan bu, $\tilde{H}_k(\Sigma)$'dır. Dolayısıyla $k = n$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$'dır. $M$ manifoldu $\Sigma$'nın bir parçası olarak yönlendirilmiştir. Dualite gereğince $H^{j}(M) \cong H_{n-j}(M, \partial M)$ ve bu, $j \geq 1$ için $0$'dır. $H_j(M)$ grupları sonlu üreteçlidir. @thm:coh-uct gereğince her $j \geq 1$ için $\operatorname{Hom}(H_j(M), \mathbb{Z}) = 0$ ve $\operatorname{Ext}(H_{j}(M), \mathbb{Z}) = 0$ olur. Birinci eşitlik $H_j(M)$'nin sonlu olduğunu, sonra ikincisi de $0$ olduğunu söyler.
:::

::: solution exr:hcob-linear-gluing
1. $S^{n-1}$'in ortogonal bir dönüşümü, $D^n$'nin doğrusal bir difeomorfizmasının kısıtlamasıdır. Dolayısıyla bu, madde 2'nin bir durumudur.
2. $\Phi$, $D^n$'nin bir difeomorfizması olmak üzere $\varphi = \Phi|_{S^{n-1}}$ olsun. @prop:tubn-isotopic-gluing içindeki madde 2'yi, birinci yapıştırma dönüşümü $\varphi$, ikincisi $\varphi' = \mathrm{id}$, birinci disk üzerinde $\alpha = \mathrm{id}$ ve ikinci disk üzerinde $\beta = \Phi^{-1}$ ile kullanırız. Koşul, küre üzerinde $\varphi' \circ \alpha = \beta \circ \varphi$ olmasıdır ve her iki taraf özdeşliktir. Dolayısıyla $D^n \cup_\varphi D^n \cong D^n \cup_{\mathrm{id}} D^n$. Bu sonuncusu, iki yarım küresiyle $S^n$'dir.
3. $\psi_t$, difeomorfizmalar içinden $\mathrm{id}$'den $\psi$'ye bir izotopi olsun. O zaman $\varphi \circ \psi_t$, $\varphi$'den $\varphi\psi$'ye bir izotopidir. Aynı önermenin madde 1'i gereğince iki manifold difeomorftur.
:::

::: solution exr:hcob-four-handles
*Kobordizm.* $M$ içinde iki ayrık kapalı $B_1$ ve $B_2$ diski alın ve $W$, bunların içleri çıkarıldıktan sonra geriye kalan olsun. Bu, $V = \partial B_1$'den $V' = \partial B_2$'ye bir kobordizmdir ve her iki uç $S^5$ küresidir. @exr:hcob-minus-disc alıştırmasındaki gibi $W$ basit bağlantılıdır. $M_2 = M \setminus \operatorname{int} B_2$ olsun. $H_k(M, M_2) \cong H_k(B_2, \partial B_2)$ grubu $k = 6$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$'dır ve $H_6(M) \to H_6(M, M_2)$ bir izomorfizmadır. Dolayısıyla $k \leq 5$ için $H_k(M_2) \cong H_k(M)$ ve $H_6(M_2) = 0$ olur. Eksizyon gereğince $H_k(W, V) \cong H_k(M_2, B_1) = \tilde{H}_k(M_2)$. Bu, $k = 3$ için $\mathbb{Z}^2$, diğer bütün $k$'ler için $0$'dır.

*$2$ indeksi.* @prop:hcob-index-0-1 gereğince $W$'nin yalnızca $2$, $3$, $4$ indeksli bir ayrışımı vardır. $H_2(W, V) = 0$ olduğundan $D_3$ dönüşümü örtendir. h-kobordizm teoreminin ispatındaki Adım 2, $\lambda = 2 = n - 4$ için başka hiçbir şey kullanmaz. Dolayısıyla bütün 2-kulpları, her birini bir 3-kulp ile birlikte, kaldırır.

*$4$ indeksi.* $W$'yi baş aşağı çevirin. 4-kulplar artık 2-kulplardır. @thm:hndl-duality ve @thm:coh-uct gereğince, $H_3(W, V)$ serbest olduğundan, $H_2(W, V') \cong H^4(W, V) \cong \operatorname{Hom}(H_4(W, V), \mathbb{Z}) \oplus \operatorname{Ext}(H_3(W, V), \mathbb{Z}) = 0$ olur. Dolayısıyla aynı adım onları kaldırır. Yeni bir indekste kulp ortaya çıkmaz.

*Son.* Yalnızca 3-kulplar kalmıştır. Bütün matrisler $0$'dır, dolayısıyla sayıları $H_3(W, V)$'nin rankıdır ve bu $2$'dir. Şimdi $B_1$ bir 0-kulptur ve en sonda bütün sınırı boyunca yapıştırılan $B_2$ bir 6-kulptur. Dolayısıyla $M$'nin dört kulbu vardır.
:::

::: solution exr:hcob-slice-exterior
$D = D^{n+3}$ ve $T \cong \Delta \times D^2$ kapalı tüp olsun. $\Delta$ büzülebilir olduğundan $\Delta$'nın normal demeti aşikârdır.

1. Eksizyon gereğince $H_k(D, X) \cong H_k(T, \Delta \times S^1) \cong H_k(D^2, S^1)$. Bu, $k = 2$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$'dır. $D$ büzülebilir olduğundan $\tilde{H}_{k-1}(X) \cong H_k(D, X)$. Dolayısıyla $H_1(X) = \mathbb{Z}$ olur ve daha yüksek bütün gruplar $0$'dır. Üreteç, $H_2(D^2, S^1)$'in üretecinin sınırıdır: $\Delta$'nın çevresindeki küçük bir $x \times S^1$ çemberi.
2. $S = S^{n+2}$ içinde $H_k(S, Y) \cong H_k(K \times D^2, K \times S^1)$ elde ederiz. $K \cong S^n$ olduğundan bu, $k = 2$ ve $k = n + 2$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$'dır. ($k = 2$ ve $k = n+2$ için sınıflar $\text{nokta} \times D^2$ ve $K \times D^2$'dir.) $(S, Y)$'nin dizisinde $H_{n+2}(S) \to H_{n+2}(S, Y)$ dönüşümü temel sınıfı $[K \times D^2]$ üretecine gönderir. Dolayısıyla bir izomorfizmadır. Diğer $\tilde{H}_k(S)$ grupları $0$'dır. Dolayısıyla $\tilde{H}_1(Y) \cong H_2(S, Y) = \mathbb{Z}$ olur ve diğer bütün indirgenmiş gruplar $0$'dır. Üreteç, $K$'nin çevresindeki küçük bir çemberdir ve $X$ içinde aynı zamanda $\Delta$'nın çevresindeki küçük bir çemberdir. Dolayısıyla $H_*(Y) \to H_*(X)$ bir izomorfizmadır ve $H_*(X, Y) = 0$.
:::

::: solution exr:hcob-surface-curves
*Çember.* $F_1$ içinde $F_1$'i ayırmayan bir $a_1$ çemberi ve $F_2$ içinde aynı türden bir $a_2$ çemberi alın. Bunları $M$'yi bir kez kesen dar bir bantla birleştirin. Bandın uçları çıkarılmış iki çember, bandın iki uzun kenarıyla birlikte bir $N$ çemberi oluşturur. Bu çember $M$ ile, bandın her kenarında bir tane olmak üzere, iki noktada kesişir. $M$, $F_1$'in sınırı olduğundan sınıfı $0$'dır ve $I(M, N) = 0$. Dolayısıyla işaretler terstir. $N - a_1 - a_2$ zinciri işaret farkıyla bandın sınırı olduğundan, uygun yönlendirmelerle $[N] = [a_1] + [a_2]$ olur.

*İzotopi yok.* $F$'nin bir $\Phi$ izotopisi için $\Phi_1(M) \cap N = \emptyset$ olduğunu varsayalım. O zaman $N' = \Phi_1^{-1}(N)$, $M$ ile kesişmez. Bağlantılıdır, dolayısıyla $F_1$ ya da $F_2$ içindedir. $\Phi_1$ özdeşliğe homotop olduğundan sınıfı $[N]$'ye eşittir. Ama $H_1(F) = H_1(F_1) \oplus H_1(F_2)$'dir ve $[N]$'nin bileşenleri $[a_1] \neq 0$ ve $[a_2] \neq 0$'dır. Dolayısıyla $[N]$ iki toplanandan hiçbirinde değildir. Bu bir çelişkidir.

*Varsayım.* İki nokta $N$'yi $F_1$ içinde bir yaya ve $F_2$ içinde bir yaya böler. Bunlardan birini $M$'nin bir $C$ yayı ile kapatın. $[M] = 0$ olduğundan ilmek $\pm a_1$'e ya da $\pm a_2$'ye homologdur. Dolayısıyla $F$ içinde büzülebilir değildir ve yaylar arasında bir disk yoktur.
:::

::: solution exr:hcob-schoenflies
*İki parça.* $\tau$, $S$'yi bir kez, transversal olarak kesen kısa bir yay olsun. $S^n \setminus S$ içindeki bir yolun onun iki ucunu birleştirdiğini varsayalım. Birlikte, $S$ ile bir noktada kesişen bir ilmek oluştururlar. Ama ilmek $S^n$ içinde büzülebilirdir, dolayısıyla $S$ ile $2$ modülüne göre kesişim sayısı $0$'dır. Bu bir çelişkidir. Dolayısıyla $S$'nin her noktanın yakınındaki iki yanı $S^n \setminus S$'nin farklı bileşenlerine aittir. $S$'nin normal demeti basit bağlantılı bir uzay üzerinde bir doğru demetidir, dolayısıyla aşikârdır ve $S$'nin iki yanı vardır. Tümleyenin her bileşeninin $S$'nin yakınında noktaları vardır. Dolayısıyla bileşenlerin sayısı tam olarak ikidir. $M_1$ ve $M_2$ bunların kapanışları, yani sınırı $S$ olan kompakt manifoldlar olsun.

*Gruplar.* $S$ küresi basit bağlantılıdır. Küçük yakalarla @thm:svk-van-kampen gereğince $\pi_1(M_1) * \pi_1(M_2) \cong \pi_1(S^n) = 1$. Dolayısıyla her iki grup aşikârdır.

*Homoloji.* Mayer-Vietoris dizisinin şu parçası vardır:
$$ H_{k+1}(S^n) \to H_k(S) \to H_k(M_1) \oplus H_k(M_2) \to H_k(S^n) . $$
$1 \leq k \leq n - 2$ için ikinci ve dördüncü grup $0$'dır, dolayısıyla $H_k(M_i) = 0$. $k = n - 1$ için son grup $0$'dır, dolayısıyla $H_{n-1}(S)$ toplamın üzerine örten olarak gider. Ama $S = \partial M_i$'nin temel sınıfı, $M_i$'nin temel sınıfının sınırıdır. Dolayısıyla her iki grupta $0$'a gider ve $H_{n-1}(M_i) = 0$ olur. Son olarak, $M_i$'nin sınırı olduğundan $H_n(M_i) = 0$. Dolayısıyla $M_i$ bir noktanın homolojisine sahiptir.

*Son.* $M_i$ ve $\partial M_i \cong S^{n-1}$ basit bağlantılıdır ve $n \geq 6$'dır. @thm:hcob-disc gereğince $M_i \cong D^n$.
:::

::: solution exr:hcob-no-one-handles
1. $M$ içinde iki ayrık $B_1$ ve $B_2$ diski alın ve $W$, bunların içleri çıkarıldıktan sonra geriye kalan olsun. @exr:hcob-minus-disc alıştırmasındaki gibi $W$ basit bağlantılıdır. Uçları $n - 1 \geq 4$ boyutlu kürelerdir, dolayısıyla bağlantılıdır. @prop:hcob-index-0-1 gereğince $W$'nin, indeksleri $2$ ile $n - 2$ arasında olan bir ayrışımı vardır. $B_1$'i 0-kulp ve $B_2$'yi $n$-kulp alarak $M$'nin bir ayrışımını elde ederiz.
2. Sayılar $c_0 = 1$, $c_2$, $c_3$, $c_5 = 1$'dir. Boyutu tek sayı olan kapalı bir manifoldun Euler karakteristiği $0$'dır (@prop:pdual-odd-euler). Dolayısıyla $1 + c_2 - c_3 - 1 = 0$ ve $c_2 = c_3$. $C_1 = 0$ olduğundan $H_2(M) = C_2 / D_3 C_3$ olur. Bu, $D_3$ kare matrisinin koçekirdeğidir.
3. Homotopi farkıyla $M$, boyutu en az $2$ olan hücreler eklenmiş bir noktadır (@lem:hndl-core). Bir noktadan boyutu en az $2$ olan hücrelerle elde edilen bir uzay bağlantılıdır ve temel grubu aşikâr grubun bir bölüm grubudur (@thm:svk-attach-cell, @prop:svk-higher-cells).
:::

::: solution exr:hcob-with-boundary
Bir adımdan diğerine neyin değiştiğini söylüyoruz. *Düzey* artık sınırı $\partial V$ olan kompakt bir manifolddur ve bu sınırın yakınında hiçbir şey olmaz.

*Ayrışım.* $V$ üzerinde $0$ ve $V'$ üzerinde $1$ olan ve $Q$ üzerinde ikinci koordinat olan bir $f \colon W \to [0, 1]$ Morse fonksiyonu alın. Bunu elde etmek için $Q$'nun yakınında bu fonksiyonla başlayın, onu genişletin ve sınırdan uzakta yapılan bir değişiklikle bir Morse fonksiyonu hâline getirin. Gradyan benzeri alan $Q$'ya teğettir. Dolayısıyla $W$, düzeylerin içinde yapıştırılmış kulplarla birlikte $V \times [0, 1]$'dir ve $Q$ yakanın bir parçasıdır.

*Topoloji.* Bir düzeyin içi, aynı temel gruba sahip, sınırı olmayan bir manifolddur. Dolayısıyla @prop:trnv-complement, @lem:hcob-levels, Whitney hilesi ve @lem:hcob-circles içlerde kullanılır. Orada bütün izotopilerin desteği kompakttır. Birinci sadeleşme teoremi yalnızca içteki bir yuvarın bir komşuluğunu değiştirir.

*Homoloji.* Matrisler önceki gibi $H_*(W, V)$'yi hesaplar. Dual ayrışım için dualite yine $H_k(W, V') \cong H^{n-k}(W, V)$ biçimindedir. Bütün kulplar içte olduğundan, @eq:hndl-dual-matrix matrisleriyle yapılan ispat değişmez. Genel teoremle bir kontrol: $V$, $V \cup Q$'nun bir deformasyon retraktıdır.

*Son.* h-kobordizm teoreminin ispatındaki Adım 1-4 artık kulpsuz bir ayrışım verir. Alanın akışı bir $W \cong V \times [0, 1]$ difeomorfizması verir ve $Q$ üzerinde $x \times [0, 1]$ doğrularını izler. Dolayısıyla $Q$'nun verilen difeomorfizmasını genişletir. $\partial V$ sınırının herhangi bir sayıda bileşeni olabilir. İspat $\partial V$ içindeki yolları hiç kullanmaz.

Ayrıntılar için bkz. [@kosinski1993, Bölüm 8].
:::

::: solution exr:hcob-mazur
1. $S^1 \times D^3$ homotopi farkıyla bir çemberdir. @lem:hndl-core gereğince $M$, homotopi farkıyla, bir 2-hücre eklenmiş bu çemberdir. $K \to S^1 \times D^3$ yapıştırma dönüşümü çemberin özdeşliğine homotoptur. Dolayısıyla $M$, $D^2$'ye homotopi denktir ve büzülebilirdir. Özellikle $M$ yönlendirilebilirdir. @exr:hcob-contractible gereğince $\partial M$, $S^3$'ün homolojisine sahiptir.
2. $S^1 \times D^3$, bir 1-kulp yapıştırılmış $D^4$'tür ve kulbun kuşak küresi $\mathrm{pt} \times S^2$'dir. $S^1 \times \mathrm{pt}$ çemberi onunla bir noktada, transversal olarak kesişir. @thm:hcob-first-cancellation gereğince, çatılama ne olursa olsun, $M \cong D^4$.
3. [@mazur1961] kaynağındaki $K$ çemberi 1-kulbun üzerinden, ikisi bir yönde ve biri diğer yönde olmak üzere, üç kez geçer ve kendisiyle kenetlenmiştir. Mazur bir çatılama için $\partial M$'nin grubunun aşikâr olmadığını gösterir. Laudenbach daha fazlasını gösterir [@laudenbach1979]. $K$, bir $\mathrm{pt} \times S^2$ küresiyle en çok üç noktada kesişiyorsa ve $S^1 \times \mathrm{pt}$'ye izotop değilse, çatılama ne olursa olsun, grup aşikâr değildir. Mazur'un çemberinin bu türden olduğunu gösterir. Bu ispatları tekrarlamıyoruz. $D^4$'ün sınırı $S^3$'tür ve $S^3$ basit bağlantılıdır. Manifoldların bir homeomorfizması sınırı sınıra gönderir (@cor:exc-boundary), dolayısıyla $M$, $D^4$'e homeomorf değildir.
4. $M \times [0, 1]$, köşeleri pürüzsüzleştirildiğinde, $K$ boyunca bir 2-kulp yapıştırılmış $S^1 \times D^4$'tür ve $K$ artık $4$ boyutlu $S^1 \times S^3$ sınırının içindedir. @lem:hcob-circles gereğince $K$ bu manifoldda $S^1 \times \mathrm{pt}$'ye izotoptur. Madde 2'deki gibi kulplar sadeleşir ve sonuç $D^5$'tir. $M \times [0, 1]$'in boyutu $5$'tir, dolayısıyla @thm:hcob-disc uygulanamaz. Ama yalnız bir kulp çifti vardır ve birinci sadeleşme teoreminin boyut üzerinde hiçbir koşulu yoktur.
:::

::: solution exr:hcob-random-matrices
500 matrisin hepsi birim matrise ulaşır ve her liste @alg:hcob-check denetiminden geçer. @sec:hcob-computing kısmındaki tabloda bizim değerlerimiz vardır. Ortalama satır sayısı, $2$ boyutu için $3.5$'ten $8$ boyutu için $67.1$'e, yaklaşık olarak $c^2$ kadar hızlı büyür.

Başlangıçta en büyük elemanların iki ya da üç basamağı vardır. Yol boyunca boyutla birlikte büyürler: $4$ boyutu için dört basamağa kadar, $8$ boyutu için on basamağa kadar. Nedeni Adım 4'tür. Bu adım sütun $k$'nin büyük bir katını çıkarır ve satır $k$'nin altındaki satırlar, sütun $k$'nin elemanlarının bu katını alır. Sizin sayılarınız rastgele sayılara bağlıdır. Elemanların büyüklüğü benzer olmalıdır.

`examples/G9/hcobordism` içindeki `TestRandom` fonksiyonu bu deneyi yapar.
:::

::: solution exr:hcob-lean-matrices
$S$ matrisi üç elemanter matrisin çarpımıdır ve $T$'nin kendisi elemanterdir. Dolayısıyla kapanış, Mathlib'in bildiği her iki üreteci içerir. $S$ için eşitlik, $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisi için üç kaydırmanın listesidir. Buradaki bütün matrislerin elemanları belirli tam sayılardır, dolayısıyla `decide` aralarındaki eşitlikleri ispatlar.

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  decide

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  have hU : upper 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hL : lower 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hi : upper (-1) = (upper 1)⁻¹ := eq_inv_of_mul_eq_one_left (by decide)
  have hT : T = upper 1 := by decide
  rw [eq_top_iff, ← SpecialLinearGroup.SL2Z_generators, closure_le]
  rintro A (rfl | rfl)
  · rw [S_eq, hi]
    exact mul_mem (mul_mem (inv_mem hU) hL) (inv_mem hU)
  · rw [hT]
    exact hU
```
:::

---
title: Bütün diskler birbirine benzer
source: content/G9-differential-topology/05-tubular-neighbourhoods/06-tubn-discs.md
source_hash: "1019ae84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küreden bir disk kesip çıkarın: kuzey kutbunun yakınında ya da ekvatorun yakınında, küçük bir disk ya da tuhaf biçimli bir disk. Geriye kalan her zaman bir disktir. Bu kısım, her bağlantılı manifold için bu türden bir önermeyi ispatlar, sonra da bunu manifoldları toplamak için kullanır.

$D^n \subset \mathbb{R}^n$ kapalı birim yuvar olsun. Bir $n$-manifold $M$ içinde gömülü bir disk, bir $f \colon D^n \to M$ pürüzsüz gömmesidir. $M$ yönlendirilmişse $f$, yönlendirmeyi ya $D^n$'nin bütün noktalarında korur ya da hiçbirinde korumaz.

## Disk teoremi

::: lemma lem:tubn-gl (Matris yolları) {lean="none: Mathlib has no statement on the components of the general linear group over the reals in this form"}
$n \geq 1$ olsun. Her gerçek tersinir $n \times n$ matris $L$ için, tersinir matrislerden oluşan ve $L$'den başlayan pürüzsüz bir yol vardır; bu yol $\det L > 0$ ise $I$'ya, $\det L < 0$ ise $R = \operatorname{diag}(-1, 1, \dots, 1)$ matrisine gider.
:::

::: proof
Bir satırın $c$ katını başka bir satıra eklemek, bir elemanter matrisle çarpmaktır. $c$'nin yerinde $tc$ bulunan aynı matris, birim matrise giden bir yol verir. Gauss yok etmesi böyle adımlarla $L$'yi bir köşegen matrise dönüştürür. Köşegen matrislerden oluşan bir yol, elemanları $\pm 1$ yapar. İki $-1$ elemanı, düzlemlerinde $\pi$ açısı kadar bir dönmeyle $1$ olur. Böylece en çok bir $-1$ kalır ve bir düzlemde $\pi/2$ açısı kadar bir dönme onu ilk yere taşır. Determinant işaretini korur. Parçaları $h$ basamak fonksiyonuyla birleştirin; yol pürüzsüz olur.
:::

::: theorem thm:tubn-disc (Disk teoremi) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$M$, boyutu $n \geq 1$ olan sınırsız bağlantılı bir manifold, $f_0, f_1 \colon D^n \to M$ de pürüzsüz gömmeler olsun.

1. $M$ yönlendirilebilir ise, $M$'nin bir yönlendirmesi için iki dönüşümün her ikisinin de yönlendirmeyi koruduğunu ya da her ikisinin de ters çevirdiğini varsayalım. O zaman çevreleyen uzay $M$'nin, kompakt destekli ve $\Phi_1 \circ f_0 = f_1$ eşitliğini sağlayan bir $\Phi$ izotopisi vardır.
2. $M$ yönlendirilebilir değilse, böyle bir $\Phi$ hiçbir koşul olmadan vardır.

Sınırı olan bağlantılı bir $X$ manifoldu için aynısı $X \setminus \partial X$ içindeki diskler için geçerlidir.
:::

Buna **disk teoremi** (disc theorem) denir. $n = 0$ için manifold bir noktadır ve ispatlanacak bir şey yoktur.

::: proof
*Adım 1: merkezleri taşımak.* $\widetilde{M}$, @def:stk-orientation-cover ile tanımlanan yönlendirme çift örtüsü olsun. Noktaları, $o$ bir $T_pM$ yönlendirmesi olmak üzere $(p, o)$ ikilileridir. Çevreleyen uzayın bir $\Phi$ izotopisi böyle bir ikiliyi $(\Phi_1(p), d\Phi_1(o))$ ikilisine taşır. Çevreleyen uzayın kompakt destekli bir izotopisi iki ikiliden birini öbürüne taşıyorsa bu iki ikiliye denk deyin.

Her sınıf açıktır. $(p, o)$ verilsin ve $\psi$, $p$'nin bir $O$ komşuluğundan $\mathbb{R}^n$ üzerine, $o$ için pozitif olan bir harita olsun. Her $q \in O$ için çevreleyen uzayın, $O$ içinde kompakt destekli ve $\Phi_1(p) = q$ olan bir $\Phi$ izotopisi vardır ($O$ manifoldu için @lem:oint-move-points). $d(\Phi_t)$'nin $\psi$ haritasındaki determinantı hiçbir zaman $0$ değildir ve $t = 0$ için $1$'dir. Bu yüzden $d\Phi_1$, $o$'yu $T_qM$'nin $\psi$'yi pozitif yapan yönlendirmesine götürür. Bu ikililer $(p, o)$'nun $\widetilde{M}$ içinde bir komşuluğunu oluşturur.

Sınıflar açık ve ayrıktır, bu yüzden her biri aynı zamanda kapalıdır ve $\widetilde{M}$'nin bileşenlerinin bir birleşimidir. $i = 0, 1$ için $o_i$, $\mathbb{R}^n$'nin standart yönlendirmesinin $d(f_i)_{\mathbf{0}}$ altındaki görüntüsü olsun. $M$ yönlendirilebilir değilse $\widetilde{M}$ bağlantılıdır, bu yüzden $(f_0(\mathbf{0}), o_0)$ ile $(f_1(\mathbf{0}), o_1)$ denktir. $M$'nin bir yönlendirmesi varsa, bu yönlendirmenin ikilileri bağlantılı $M$ manifoldunun bir kopyasını oluşturur; ters yönlendirmenin ikilileri de öyle. Varsayım gereğince her iki ikili aynı kopyada bulunur, bu yüzden denktirler. O hâlde çevreleyen uzayın bir izotopisinden sonra $f_0(\mathbf{0}) = f_1(\mathbf{0}) = p$ ve $o_0 = o_1$ olduğunu varsayabiliriz.

*Adım 2: diskleri doğrusal yapmak.* $\psi$, $p$'nin bir komşuluğundan $\mathbb{R}^n$ üzerine, $\psi(p) = \mathbf{0}$ olan ve $o_0$ için pozitif olan bir harita olsun. Küçük $r > 0$ için $f_i(rD^n)$ görüntüsü $\psi$'nin tanım kümesinde bulunur. $s$, $1$'den $r$'ye giderken $x \mapsto f_i(sx)$ dönüşümleri bir izotopidir. $g(x) = \psi(f_i(rx))$ dönüşümü, $D^n$'nin $\mathbb{R}^n$ içine $g(\mathbf{0}) = \mathbf{0}$ olan bir gömmesidir. $S = \{\mathbf{0}\}$ için @lem:tubn-microscope içinde olduğu gibi, $\tfrac1t g(tx)$ dönüşümleri $g$'den $L = dg_{\mathbf{0}}$ doğrusal dönüşümüne bir izotopidir. $\psi$'nin seçimi gereği $\det L > 0$ olur ve @lem:tubn-gl, $L$'den birim dönüşüme bir izotopi verir. Demek ki $f_i$, $i = 0$ için de $i = 1$ için de $\psi^{-1}|_{D^n}$ dönüşümüne izotoptur.

*Adım 3.* O hâlde $f_0$ ile $f_1$ izotoptur. @thm:tubn-isotopy-extension gereğince çevreleyen uzayın $\Phi_1 \circ f_0 = f_1$ olan bir izotopisi vardır.

*Sınır varken.* $X$ bağlantılıysa $X \setminus \partial X$ manifoldu da bağlantılıdır, çünkü $X$ içindeki bir yol bir yaka boyunca içeri itilebilir. Teoremi bu manifolda uygulayın ve $\Phi$'yi birim dönüşümle genişletin.
:::

$M$ yönlendirilebilir ise koşul gereklidir, çünkü çevreleyen uzayın bir izotopisi her yönlendirmeyi korur. Madde 2'yi bir Möbius şeridinde görebilirsiniz: üzerine bir ok boyanmış küçük bir diski öz boyunca bir kez dolaştırın. Disk yerine geri döner ve yönlendirmesi ters çevrilmiştir.

::: corollary cor:tubn-disc-complement (Bir diski çıkarmak) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$M$, boyutu $n \geq 1$ olan sınırsız bağlantılı bir manifold olsun. $M \setminus f(\operatorname{int} D^n)$ manifoldu, difeomorfizma farkıyla, $f \colon D^n \to M$ gömmesine bağlı değildir.
:::

::: proof
$f$'nin görüntüsü, öbür yönlendirmeye sahip olan $f \circ R$'nin de görüntüsüdür. Bu yüzden $f_1$'in yönlendirmesini teoremdeki gibi seçebiliriz.
:::

$M = S^n$ için $f$'nin görüntüsü olarak bir yarım küre alın. Geriye kalan öbür yarım küredir. Demek ki $S^n$ içindeki her gömülü $n$-diskin içinin tümleyeni $D^n$'ye difeomorftur.

## Bağlantılı toplam

$M$ ve $N$ sınırsız, bağlantılı, yönlendirilmiş $n$-manifoldlar olsun. Her birinden bir disk kesip çıkarın ve iki sınır küresini birbirine yapıştırın. @fig:tubn-sum bunu iki yüzey için gösteriyor.

::: figure fig:tubn-sum {fig=g9-tubn-sum width=1.0}
İki yüzeyin bağlantılı toplamı. (a) Her birinden bir açık disk çıkarılmış iki simit. (b) Sınır çemberleri yapıştırılmıştır ve yakalarıyla birlikte bir tüp oluştururlar. Turuncu çemberler iki yakanın dış uçlarıdır. Sonucun cinsi $2$'dir.
:::

::: definition def:tubn-connected-sum (Pürüzsüz manifoldların bağlantılı toplamı) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$n \geq 2$ olsun ve $M$ ile $N$ sınırsız, bağlantılı, yönlendirilmiş $n$-manifoldlar olsun. $f \colon D^n \to M$ yönlendirmeyi koruyan, $g \colon D^n \to N$ ise ters çeviren bir gömme olsun. $M$ ve $N$ **pürüzsüz manifoldların bağlantılı toplamı** (connected sum of smooth manifolds) şudur:
$$ M \# N = \bigl( M \setminus f(\operatorname{int} D^n) \bigr) \cup_\varphi \bigl( N \setminus g(\operatorname{int} D^n) \bigr) , \qquad \varphi = g \circ f^{-1} \colon f(S^{n-1}) \to g(S^{n-1}) . $$ {#eq:tubn-connected-sum}
:::

Yönlendirmeler birbirine uyar. $f(S^{n-1})$ küresinin, $f(D^n)$'nin sınırı olarak bir yönlendirmesi, $M \setminus f(\operatorname{int} D^n)$'nin sınırı olarak da bunun tersi olan yönlendirmesi vardır; aynısı $g$ için de geçerlidir. Bu yüzden iki parçanın sınırlarında $f$, $S^{n-1}$'in yönlendirmesini ters çevirir, $g$ ise korur. O zaman $\varphi$ sınır yönlendirmelerini ters çevirir. @prop:tubn-gluing içindeki madde 4 gereğince $M \# N$'nin, iki parça üzerinde $M$ ve $N$'nin yönlendirmeleriyle uyuşan bir yönlendirmesi vardır.

::: theorem thm:tubn-connected-sum (Bağlantılı toplamlar iyi tanımlıdır) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$n \geq 2$ olsun ve $M$, $N$ ile $P$ sınırsız, bağlantılı, yönlendirilmiş $n$-manifoldlar olsun. Aşağıdaki bütün difeomorfizmalar yönlendirmeleri korur.

1. Bir difeomorfizma farkıyla $M \# N$; $f$'ye, $g$'ye ve yakalara bağlı değildir. Bağlantılıdır.
2. $M \# N \cong N \# M$.
3. $(M \# N) \# P \cong M \# (N \# P)$.
4. $M \# S^n \cong M$.
:::

::: proof
*Madde 1.* $f'$ ve $g'$ başka gömmeler olsun. @thm:tubn-disc gereğince $M$'nin bir $\alpha$ ve $N$'nin bir $\beta$ difeomorfizması vardır ki $\alpha \circ f = f'$ ve $\beta \circ g = g'$ olur. Bu yüzden $\alpha$, $M \setminus f(\operatorname{int} D^n)$'yi $M \setminus f'(\operatorname{int} D^n)$'ye gönderir, $\beta$ da $N$ içinde aynısını yapar. Ayrıca $f(S^{n-1})$ üzerinde $\varphi' \circ \alpha = g' \circ f'^{-1} \circ \alpha = g' \circ f^{-1} = \beta \circ \varphi$ olur. @prop:tubn-isotopic-gluing içindeki madde 2, toplamların bir difeomorfizmasını verir ve bu difeomorfizma yönlendirmeleri korur, çünkü $\alpha$ ve $\beta$ korur. Yakalar için @prop:tubn-gluing içindeki madde 3'ü kullanın; oradaki dönüşüm de yönlendirmeyi korur. @prop:trnv-complement gereğince $f(\mathbf{0})$ noktası çıkarılmış $M$ manifoldu bağlantılıdır ve delinmiş disk dışarıya, sınırına itilebilir. Bu yüzden her iki parça bağlantılıdır ve kesişirler.

*Madde 2.* $N \# M$ için, $R$ yansımasıyla, $N$ içinde $g \circ R$ ve $M$ içinde $f \circ R$ gömmelerini kullanın. Yönlendirmeleri doğrudur. Yapıştırma dönüşümü $f \circ R \circ (g \circ R)^{-1} = \varphi^{-1}$ olur. Demek ki iki toplam aynı uzaydır.

*Madde 3.* Madde 1 gereğince, $M \# N$'nin $P$ ile toplam için çıkarılan diskini $N \setminus g(D^n)$ parçasının içinde seçebiliriz. Aynı biçimde $N \# P$'nin $M$ ile toplam için kullanılan diskini $N$'den gelen parçanın içinde seçeriz. O zaman her iki taraf, iki ayrık açık diski çıkarılmış $N$'dir; açık diskleri çıkarılmış $M$ ve $P$, iki sınır küresine aynı dönüşümlerle yapıştırılmıştır.

*Madde 4.* $\sigma$, $S^n$'nin yarım küreleri değiş tokuş eden ve ekvatoru sabit tutan yansıması olsun. $g$, $D^n$'den alt yarım küre üzerine, yönlendirmeyi ters çeviren bir difeomorfizma olsun. O zaman $g^+ = \sigma \circ g$, $D^n$'yi üst yarım küre üzerine gönderir, yönlendirmeyi korur ve $S^{n-1}$ üzerinde $g$ ile aynıdır. $M$ manifoldu $X_1 = M \setminus f(\operatorname{int} D^n)$ ile $f(D^n)$'nin birleşimidir. @cor:tubn-cut gereğince $X_1 \cup_{\mathrm{id}} f(D^n)$'ye difeomorftur. $X_1$'in birim dönüşümünü ve $\beta = g^+ \circ f^{-1} \colon f(D^n) \to S^n \setminus g(\operatorname{int} D^n)$ dönüşümünü alın. $f(S^{n-1})$ üzerinde $\varphi = g \circ f^{-1} = \beta$ olur. Bu yüzden @prop:tubn-isotopic-gluing içindeki madde 2, $X_1 \cup_{\mathrm{id}} f(D^n)$ ile $M \# S^n$'nin difeomorf olduğunu söyler.
:::

*Düşük boyutlarda iki kontrol.* $n = 2$ için, cinsi $g$ olan bir yüzey ile cinsi $g'$ olan bir yüzeyin toplamının cinsi $g + g'$'dir. $n = 1$ için @eq:tubn-connected-sum iki çember söz konusu olduğunda yine anlamlıdır ve bir çember verir: iki ucundan yapıştırılmış iki yay. Ama $M = N = \mathbb{R}$ için iki doğru verir, çünkü bir açık aralığı çıkarılmış bir doğrunun iki parçası vardır. Tanım bu nedenle $n \geq 2$ olmasını ister.

## Yönlendirmelerin etkisi

Ters yönlendirmeyle alınan $N$ için $-N$ yazın. $M \# N$ ve $M \# (-N)$ toplamları, yönlendirmeleri unutsak bile, farklı manifoldlar olabilir.

::: proposition prop:tubn-sum-homology (Bir bağlantılı toplamın kohomolojisi) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$M$ ve $N$, boyutu $n \geq 2$ olan sınırsız, kompakt, bağlantılı, yönlendirilmiş manifoldlar olsun. Derecesi $1$ olan öyle $c_M \colon M \# N \to M$ ve $c_N \colon M \# N \to N$ dönüşümleri vardır ki şu dönüşüm
$$ H^k(M) \oplus H^k(N) \to H^k(M \# N) , \qquad (x, y) \mapsto c_M^*x + c_N^*y $$ {#eq:tubn-sum-cohomology}
$0 < k < n$ için bir izomorfizmadır. $x$ ve $y$'nin dereceleri pozitifse $c_M^*x \smile c_N^*y = 0$ olur. $n = 2m$ ise $M \# N$'nin [[intersection-form|kesişim formu]], $Q_M$ ile $Q_N$'nin ortogonal toplamıdır.
:::

::: proof
$B$ dikiş olsun. $c_M$, $M \setminus f(\operatorname{int} D^n)$ üzerinde, sınırının bir yakası dışında birim dönüşüm olsun. Yaka üzerinde doğru parçalarını $f(D^n)$ diskinin üzerine radyal olarak uzatır, öyle ki $B$, $f(\mathbf{0})$'a gider. Öbür parça da $f(\mathbf{0})$'a gider. $c_N$'yi aynı biçimde tanımlayın. O zaman $(c_M, c_N)$, $M \# N$'den $M \vee N$ kama toplamı üzerine bir dönüşümdür; bu kama toplamında $f(\mathbf{0})$ ile $g(\mathbf{0})$ bir noktadır. Bu dönüşüm $B$'yi bu noktaya gönderir ve $B$ dışında birebirdir. Demek ki $M \# N \to (M \# N)/B \cong M \vee N$ bölüm dönüşümüdür. $c_M$'nin, $f(D^n)$'nin ve yakanın dışındaki bir regüler değerinin, işareti $+1$ olan bir tek ters görüntüsü vardır. Bu yüzden $c_M$'nin derecesi $1$'dir.

Dikişin iki yanlı bir yakası vardır, bu yüzden çift iyi bir çifttir. @prop:exc-good-pair-quotient ve çiftin tam dizisinin kohomoloji için olan biçimi gereğince şu dizi tamdır:
$$ \tilde{H}^{k-1}(B) \to \tilde{H}^k(M \vee N) \to \tilde{H}^k(M \# N) \to \tilde{H}^k(B) $$ {#eq:tubn-sum-sequence}
Burada $B$, boyutu $n - 1$ olan bir küredir. $0 < k < n - 1$ için her iki uç $0$'dır. $k = n - 1$ için sol uç $0$'dır ve dizi şöyle devam eder:
$$ H^{n-1}(M \# N) \to H^{n-1}(B) \cong \mathbb{Z} \to H^n(M \vee N) \cong \mathbb{Z}^2 \to H^n(M \# N) \cong \mathbb{Z} \to 0 . $$ {#eq:tubn-sum-top}
$\mathbb{Z}^2$'den $\mathbb{Z}$ üzerine bir homomorfizmanın çekirdeği $\mathbb{Z}$'ye izomorftur. Bu yüzden ikinci dönüşümün görüntüsü sonsuzdur, bu dönüşüm birebirdir ve birinci dönüşüm $0$'dır. O hâlde @eq:tubn-sum-cohomology ile verilen dönüşüm $0 < k < n$ için bir izomorfizmadır.

$c_M^*x \smile c_N^*y$ çarpımı $M \vee N$ üzerindeki bir çarpımdan gelir ve bunun $M$'ye ve $N$'ye kısıtlamaları $x \smile 0$ ve $0 \smile y$'dir. Bu yüzden $0$'dır. $x, x' \in H^m(M)$ için derece şunu verir:
$$ \langle c_M^*x \smile c_M^*x', [M \# N] \rangle = \langle x \smile x', [M] \rangle . $$ {#eq:tubn-sum-form}
Aynısı $N$ için de geçerlidir ve karışık çarpımlar $0$'dır.
:::

::: example ex:tubn-forms (Boyutu 4 olan üç manifold)
$x \in H^2(\mathbb{C}P^2)$ bir üreteç olsun. Karmaşık yönlendirmeyle $\langle x \smile x, [\mathbb{C}P^2] \rangle = 1$ olur, ters yönlendirmeyle değer $-1$'dir. Bu yüzden @prop:tubn-sum-homology ve $S^2 \times S^2$ için çapraz çarpım (@prop:cup-cross-ring) şu matrisleri verir:

| manifold | $\mathbb{C}P^2 \# \mathbb{C}P^2$ | $\mathbb{C}P^2 \# (-\mathbb{C}P^2)$ | $S^2 \times S^2$ |
| --- | --- | --- | --- |
| kesişim formu | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ | $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ |
| $Q(a, a)$ değerleri | $u^2 + v^2$ | $u^2 - v^2$ | $2uv$ |

Üç manifoldun hepsi basit bağlantılıdır: bir yuvarı çıkarmak, boyutu $4$ olan bir manifoldun grubunu değiştirmez (@prop:trnv-complement), sonra da Seifert-van Kampen teoremi uygulanır. Üçünün de kohomoloji grupları aynıdır. Birinci formun yalnızca tek bir işaretten değerleri vardır, öbür ikisinin ise her iki işaretten değerleri vardır. Üçüncü formun yalnızca çift $Q(a, a)$ değerleri vardır, ikincisi ise $1$ değerini alır. Bir homotopi denkliği formu işaret farkıyla korur, bu yüzden üç manifoldun herhangi ikisi homotopi denk değildir. Özel olarak $M \# N$ ile $M \# (-N)$ farklı olabilir.
:::

İki manifolddan biri yönlendirilebilir değilse seçim ortadan kalkar. $M$ bağlantılı ve yönlendirilemez olsun, $f$ ve $g$ de herhangi gömmeler olsun. $g$'yi $g \circ R$ ile değiştirmenin $\varphi = g \circ f^{-1}$ üzerindeki etkisi, $f$'yi $f \circ R$ ile değiştirmenin etkisiyle aynıdır. @thm:tubn-disc içindeki madde 2 gereğince bu, $M \# N$'yi yalnızca bir difeomorfizma farkıyla değiştirir. Demek ki $M$ ya da $N$ yönlendirilebilir değilse $M \# N$ yönlendirmeler olmadan iyi tanımlıdır ve @thm:tubn-connected-sum içindeki 2 ile 4 arası maddelerin ispatları yine geçerlidir. Madde 3'te $M$ yönlendirilebilir değil, $N$ ve $P$ ise yönlendirilebilir ise, önce $N$ ve $P$'nin yönlendirmelerini seçin.

::: example ex:tubn-rp2-sum (İki projektif düzlem)
$\mathbb{R}P^2$ içindeki bir doğrunun kapalı bir tüpü, @prop:mint-one-sided gereğince bir Möbius şerididir. Geriye kalan bir disktir: $[x, y, z]$ koordinatlarında $z = 0$ doğrusunun $z^2 \leq x^2 + y^2$ kapalı tüpü vardır ve bunun tümleyeni $x^2 + y^2 < z^2$'dir. Demek ki bir açık diski çıkarılmış $\mathbb{R}P^2$, kapalı bir Möbius şerididir. O hâlde $\mathbb{R}P^2 \# \mathbb{R}P^2$, sınır çemberleri boyunca yapıştırılmış iki Möbius şeridinden oluşur. @exr:tubn-two-discs gereğince bir çemberin her difeomorfizması, $S^1$'in bir dönmesine ya da bir yansımasına izotoptur. Bunların hepsi Möbius şeridine genişler. @prop:tubn-isotopic-gluing gereğince toplam, Möbius şeridinin çiftlenmişidir ve bu da Klein şişesidir (@exr:tubn-double-mobius). G5 aynısını @prop:cw-klein-rp2 içinde çokgenlerle, bir homeomorfizma farkıyla ispatlar.
:::

::: check chk:tubn-discs
1. @thm:tubn-disc ispatında $M$'nin bağlantılı olduğunu nerede kullanıyoruz?
2. $f \colon D^2 \to \mathbb{R}^2$ içerme dönüşümü ve $f_1 = f \circ R$ olsun. Çevreleyen uzay $\mathbb{R}^2$'nin, $f$'den $f_1$'e bir izotopisi var mıdır? $f(D^2)$ ve $f_1(D^2)$ görüntüleri için böyle bir izotopi var mıdır?
3. Üç $\mathbb{C}P^2$ kopyası ile bir $-\mathbb{C}P^2$ kopyasının toplamının kesişim formu nedir?
4. $n \geq 2$ için $\mathbb{R}^n \# \mathbb{R}^n$'nin $S^{n-1} \times \mathbb{R}$'ye difeomorf olduğunu gösterin.
:::

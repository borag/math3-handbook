---
title: Çözümler
source: content/G9-differential-topology/05-tubular-neighbourhoods/solutions.md
source_hash: "ba7e6438"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tubn-opening
1. Hiçbiri. Simit yönlendirilebilirdir, bu yüzden içindeki her kapalı eğri iki yanlıdır.
2. $\mathbb{R}P^2$ içindeki bir doğru için $C \cdot C = 1$ olduğundan şerit bir Möbius şerididir. Geri kalan kısım bir disktir. $S^2$'nin, ekvatorun çevresindeki bir şeridin dışında kalan parçası iki kapaktan oluşur ve antipodal dönüşüm bunların yerlerini değiştirir.
3. Dairesel halka iki parça verir. Möbius şeridi bir parça verir: $\nu_C$'nin $v \neq 0$ vektörleri bağlantılı bir küme oluşturur, çünkü bir turdan sonra $v$, $-v$ olur.
:::

::: answer chk:tubn-tubes
1. İki kez. Adım 3'te, $E(z, v) = E(z', v')$ ise $z$ ile $z'$ arasındaki uzaklığı sınırlar ve böylece her iki ikili, üzerinde $E$'nin birebir olduğu aynı kümede bulunur. Özellik 2 için $z_j$ noktalarını sınırlı tutar. $|v|$ için bir sınır, $z + v$'den $z$'ye olan uzaklığı sınırlar. Ama $E(z, v)$, $\rho(z + v)$'dir ve $\rho$ retraksiyonu noktayı bir kez daha, bilinmeyen bir uzaklık kadar hareket ettirir.
2. Düşey bir $v$ vektörü için $e((x, 0), v) = (x, v)$ alın. Görüntü $(0, 1) \times \mathbb{R}$'dir ve kapalı tüp $(0, 1) \times [-c, c]$, $\mathbb{R}^2$ içinde kapalı değildir. $x = 0$ ya da $x = 1$ olan yığılma noktaları eksiktir.
3. $f(z, w) = w$, regüler değeri $1$ ile.
4. Hayır. Fonksiyonun gradyanı sıfırı olmayan bir normal alan olurdu, bu yüzden normal demet aşikâr olurdu. Ama o, Möbius şerididir.
:::

::: answer chk:tubn-isotopy
1. Hız, sabit $y - x$ vektörüdür ve iz üzerinde, yani $\mathbb{R}^n \times \mathbb{R}$ içindeki $(x + t(y - x), t)$ noktalarının doğru parçası üzerinde verilmiştir. Teorem onu kompakt destekli bir alana genişletir.
2. Hız, $M \times J$ içindeki iz üzerinde bir fonksiyondur. Orada iki nokta $(F_0(x), 0)$ ve $(F_1(x'), 1)$'dir ve bunlar farklıdır.
3. Hayır. @thm:tubn-isotopy-extension gereğince bir izotopi, çevreleyen uzayın bir $\Phi$ izotopisini verir. $\Phi_t$ dönüşümü bir çifti öbürüne taşır ve kenetlenme sayısı, onu tanımlayan dönüşümün bir homotopi değişmezidir (@def:oint-linking-number). İzotopi boyunca iki çember ayrık kalır, bu yüzden sayı $1$ olarak kalır.
4. Düğümlü parçanın ortası $u = \frac1t$ parametresine aittir. $k(u - \frac1t) + (\frac1t, 0, 0)$ ifadesinin $t$'ye göre türevi $\frac{1}{t^2} (k'(u - \frac1t) - \mathbf{e}_1)$'dir. Bu parametrede türev $\frac{1}{t^2} (k'(0) - \mathbf{e}_1)$'dir.
:::

::: answer chk:tubn-uniqueness
1. $f_t(z, y) = (z + t^2y^2, \ \frac1t(ty + zt^2y^2)) = (z + t^2y^2, \ y + tzy^2)$ ve $f_0(z, y) = (z, y)$.
2. $e_1^{-1} \circ e_0$ dönüşümü yalnızca $e_0$'ın $e_1$'in görüntüsünde değer aldığı yerde anlamlıdır. Bu, $S$'nin yakınında geçerlidir, $\nu_S$'nin tamamında değil. Adım 1, $e_0$'ı bu bölgenin içine küçültür.
3. $\nu_S$ demeti, $T_pM$ vektör uzayıdır. Sonuç şunu söyler: $p$ çevresinde tüplerden gelen iki kapalı disk, çevreleyen uzayın $p$'yi sabit bırakan bir izotopisi kadar farklıdır.
4. Adım 1'de bir $r$ sayısı bütün $z \in S$ için işe yaramalıdır. Sonda, izotopi genişleme teoremi $\overline{D}_c\nu_S$'nin kompakt olmasını gerektirir.
:::

::: answer chk:tubn-gluing
1. Örneğin $y \in S^{n-1}$ ve $0 \leq s < 1$ için $\kappa(y, s) = (1 - \frac{s}{2})y$. Görüntüsü $|x| > \frac12$ kümesidir. Bir yükseklik fonksiyonu $b(x) = 1 - |x|^2$'dir, çünkü $y \in S^{n-1}$ noktasında $db(-y) = 2$'dir.
2. Birincisi simit, ikincisi Klein şişesidir. $[0, 1] \times S^1$'e çarpım yönlendirmesini verin. $\partial/\partial s$ yönü $s = 1$'de dışa, $s = 0$'da içe bakar, bu yüzden iki çemberin sınır yönlendirmeleri zıttır. $(1, w) \mapsto (0, w)$ dönüşümü bunları ters çevirir, bu yüzden @prop:tubn-gluing içindeki madde 4'ün kuralına uyar. İkinci dönüşüm uymaz.
3. Burada $c = 2$ ve $2$ modülüne göre $a = 7 \equiv 1$'dir. Böylece $M_A \cong L(2, 1) = \mathbb{R}P^3$.
4. @thm:tubn-collar içindeki madde 2'yi kullanır ve bu madde kompakt bir sınır gerektirir.
:::

::: answer chk:tubn-discs
1. Adım 1'de. Denklik sınıfları bileşenlerin birleşimleridir. $M$'nin birden çok bileşeni varsa iki diskin merkezleri farklı bileşenlerde bulunabilir ve çevreleyen uzayın hiçbir izotopisi birini öbürüne taşımaz.
2. $f$'den $f_1$'e böyle bir izotopi yoktur, çünkü çevreleyen uzayın bir izotopisi yönlendirmeyi korur, $R$ ise onu ters çevirir. Görüntüler aynı $D^2$ kümesidir, bu yüzden görüntüler için sabit izotopi işe yarar.
3. Elemanları $1, 1, 1, -1$ olan köşegen matris.
4. @cor:tubn-disc-complement gereğince birim yuvarı çıkarabiliriz. Geri kalan $\{ |x| \geq 1 \} \cong S^{n-1} \times [0, \infty)$'dur. Bunun, $S^{n-1}$'in bir $\varphi$ difeomorfizmasıyla yapıştırılmış iki kopyası $S^{n-1} \times \mathbb{R}$'yi verir. Bunu görmek için birinci kopyada özdeşliği, ikincisinde $\varphi^{-1} \times \mathrm{id}$'yi kullanın.
:::

::: answer chk:tubn-corners
1. Kare için yanlar $\{0, 1\} \times [0, 1]$ ve $[0, 1] \times \{0, 1\}$'dir ve $C$ dört köşeden oluşur. Silindir için yanlar $S^1 \times [0, 1]$ ve $D^2 \times \{0, 1\}$'dir ve $C = S^1 \times \{0, 1\}$'dir.
2. $q(1, 1) = (0, \sqrt2)$ ve $q(3, 4) = \frac15(-7, 24)$. $q(s, t)$'nin uzunluğu $\sqrt{s^2 + t^2}$'dir, yani öncekiyle aynıdır.
3. Görüntü $b = 0$ doğrusudur. $q^{-1}$ dönüşümü bu doğruyu bir dik açı kadar dönen bir eğriye götürür. $q^{-1}$, $\mathbf{0}$'da pürüzsüz olsaydı $a \mapsto q^{-1}(a, 0)$'ın $a = 0$'da bir türevi olurdu. Ama iki tek yanlı türev $(0, -1)$ ve $(1, 0)$'dır.
4. $u$ fonksiyonu $s = 0$ ve bütün $t$ için sıfırdır, bu yüzden $(y, 0, 0)$'da $\partial u/\partial t = 0$'dır. Aynı şekilde $\partial v/\partial s = 0$'dır, çünkü $t = 0$ için $v = 0$'dır.
:::

::: answer chk:tubn-ehresmann
1. Alanların yükseltilmesi. $p|_{\partial E}$, $x$'te kritikse $x$'te $\partial E$'ye teğet olan hiçbir vektör, belli bir $\partial_i$'nin üzerinde bulunmaz. $\partial E$'ye teğet olmayan bir alanın $E$'den çıkan akış çizgileri vardır.
2. Hayır. Küre basit bağlantılıdır, bu yüzden bir $f \colon S^2 \to \mathbb{R}/\mathbb{Z}$ dönüşümü $\tilde{f} \colon S^2 \to \mathbb{R}$'ye yükselir (@cor:covr-simply-connected-lift). Yükseltmenin bir maksimumu vardır ve orada $d\tilde{f} = 0$, dolayısıyla $df = 0$'dır.
3. Bütün lifler difeomorftur, bu yüzden her birinin tek bir noktası vardır ve $p$ birebir örtendir. Boyutlar eşit olduğundan her $dp$ bir izomorfizmadır ve $p$'nin tersi pürüzsüzdür.
:::

::: answer chk:tubn-computing
1. Merkez $\mathbf{0}$ olsun. Küre üzerindeki $x, y$ için $|y - x|^2 = 2r^2 - 2\langle x, y \rangle$. $y - x$'in normal kısmının uzunluğu $|\langle y - x, x/r \rangle| = (r^2 - \langle x, y \rangle)/r$'dir. Böylece bütün ikililer için $\varrho(x, y) = r$'dir ve erişim $r$'dir.
2. $\frac12$'dir. Eğrilik $1$ verir. En kısa darboğaz, çemberler arasındaki $1$ uzunluğundaki boşluktur.
3. Erişim en çok $0.7$'dir. Alt sınır yoktur: iki örnek noktası arasında eğri keskin bir dönüş yapabilir ya da kendisine yaklaşabilir.
4. Eğrilik. Maksimumu uzun eksenin uçlarında $a/b^2$'dir ve $1/\kappa = b^2/a < b$'dir. Kısa eksen $\beta/2 = b$ verir.
:::

## Alıştırmalar

::: solution exr:tubn-circle-tube
$S$'nin merkezi $\mathbf{0}$ olsun. $z \in S$ için $n = z/r$ olsun ve $\mathbf{e}$, $P$'ye ortogonal bir birim vektör olsun.

1. $z$'deki normal vektörler $a \in \mathbb{R}$ olmak üzere $an$'dir ve $E(z, an) = (r + a)n$'dir. $|a| < r$ için $r + a$ sayısı pozitiftir, bu yüzden $y = (r + a)n$ noktası $n = y/|y|$ ve $a = |y| - r$'yi belirler. $c > r$ ise $-rn$ vektörüne her $z$'de izin vardır ve bu vektörlerin hepsi $\mathbf{0}$'a gider. Böylece $E$, ancak ve ancak $c \leq r$ ise birebirdir. $c = r$ için görüntü $\{ y \in P : 0 < |y| < 2r \}$, yani merkezi çıkarılmış bir disktir.
2. Normal vektörler $an + b\mathbf{e}$'dir ve $E(z, an + b\mathbf{e}) = (r + a)n + b\mathbf{e}$'dir. $a^2 + b^2 < r^2$ ise $r + a > 0$'dır ve nokta, önceki gibi $n$, $a$ ve $b$'yi belirler. $c > r$ için $\mathbf{0}$ noktasının yine birçok ters görüntüsü vardır. Böylece en büyük $c$ yine $r$'dir. Görüntü, $S$'ye uzaklığı $r$'den küçük olan noktaların kümesidir. Bu, deliği kapanmış açık bir dolu simittir: $\mathbb{R}\mathbf{e}$ eksenini kesmez ve eksenin yalnızca $\mathbf{0}$ noktası onun bir yığılma noktasıdır.
3. $P$ içinde merkez ve $|y| \geq 2r$ olan noktalar. $\mathbb{R}^3$ içinde $S$'ye uzaklığı en az $r$ olan bütün noktalar.
:::

::: solution exr:tubn-pullback-normal
1. $k$, $Z$'nin koboyutu olsun. @thm:trnv-preimage-boundary gereğince $S$, koboyutu $k$ olan bir altmanifolddur ve $T_zS$, $T_{f(z)}Z$'nin $df_z$ altındaki ters görüntüsüdür. $z$'deki $v \in \nu_S$ için $b_z(v)$, $df_z(v)$'nin $T_{f(z)}N$ içinde, $T_{f(z)}Z$'ye göre normal kısmı olsun. $b_z(v) = \mathbf{0}$ ise $df_z(v) \in T_{f(z)}Z$'dir, dolayısıyla $v \in T_zS$'dir. $v$, $S$'ye normal olduğundan $\mathbf{0}$'dır. Her iki normal uzayın boyutu $k$'dir, bu yüzden $b_z$ bir izomorfizmadır. $(z, v) \mapsto (z, b_z(v))$ dönüşümü pürüzsüzdür, bu yüzden $\nu_S$'den $\nu_Z$'nin geri çekmesine bir izomorfizmadır (@lem:vbd-fibrewise-iso).
2. $Z = \{c\}$ alın. $\nu_Z$ demeti, bir nokta üzerindeki $T_cN$ vektör uzayıdır ve geri çekmesi $S \times T_cN$'dir.
3. $S^2$'nin $z \in C$'deki teğet düzlemi, $z$'ye ortogonal olan uzaydır. $g|_{S^2}$'nin $z$'deki diferansiyeli, bu düzlem üzerinde $\operatorname{grad} g(z)$ ile çarpımdır. Bu $0$ değildir, çünkü $\operatorname{grad} g(z)$, $z$'nin bir katı değildir. Böylece $C$'nin yakınında eğri, $g|_{S^2}$'nin regüler bir seviye kümesidir ve madde 2 uygulanır. $S^2$ içindeki her kapalı eğri için iddia @prop:mint-one-sided ile verilir, çünkü $S^2$ yönlendirilebilirdir: eğri iki yanlıdır ve sıfırı olmayan bir kesiti olan bir doğru demeti aşikârdır.
:::

::: solution exr:tubn-klein-annulus
@ex:tubn-klein-curves içindeki dönüşümler, şu dönüşümlerin grubunu üretir:
$$ g(x, y) = (x + k, \ (-1)^k y + l) , \qquad k, l \in \mathbb{Z} , $$ {#eq:tubn-klein-group}
ve $\mathbb{R}^2 \to K$ bir örtüdür. $\gamma \colon \mathbb{R} \to K$, $C$'nin periyodu $1$ olan, $[0, 1)$ üzerinde birebir olan ve $\gamma'(t) \neq \mathbf{0}$ sağlayan bir parametrelemesi olsun ve $\gamma(0) \notin A$ olsun. Bu mümkündür, çünkü $C \cap A$ sonludur. $\tilde{\gamma} = (x(t), y(t))$ bir yükseltme olsun. O zaman grubun bir $g$ dönüşümüyle, bütün $t$ için $\tilde{\gamma}(t + 1) = g(\tilde{\gamma}(t))$'dir.

*Şerit.* $J$, $\mathbb{R}^2$'nin bir dik açı kadar dönmesi olsun ve $n(t) = J\tilde{\gamma}'(t)$ olsun. Bu, yükseltilmiş eğrinin bir normal vektörüdür. $g$'nin doğrusal kısmı $G = \operatorname{diag}(1, (-1)^k)$ matrisidir ve $JG = (-1)^kGJ$'dir. Böylece $n(t + 1) = JG\tilde{\gamma}'(t) = (-1)^k G n(t)$. $k$ çiftse $n$, $C$'nin sıfırı olmayan bir normal alanını verir ve şerit bir dairesel halkadır. $k$ tekse $C$'nin her normal alanı, $\mu(t + 1) = -\mu(t)$ olmak üzere $\mu(t)n(t)$ biçimindedir. Böylece $\mu$'nün bir sıfırı vardır, normal demet aşikâr değildir ve şerit bir Möbius şerididir.

*Kesişmeler.* $C$ ile $A$'nın ortak noktaları, $x(t) \in \mathbb{Z}$ olan $t \in (0, 1)$ değerlerine aittir. Bu $t$ değerlerinde $x'(t) \neq 0$'dır, çünkü eğriler transversaldir. Böylece $x(t)$'nin tam kısmı orada $1$ ya da $-1$ kadar değişir, başka hiçbir yerde değişmez. $t = 0$'dan $t = 1$'e toplam $k$ kadar değişir. Böylece ortak noktaların sayısının paritesi $k$'ninkiyle aynıdır.

*Dört eğri.* $y = 0$ ve $y = \frac12$'nin görüntüleri $A$'yı bir kez keser ve şeritleri Möbius şeritleridir. $y = \frac14$'ün görüntüsü $A$'yı iki kez keser: $(0, \frac14)$'te ve $(1, \frac14)$'ün görüntüsünde, ki bu $(0, -\frac14)$'tür. Şeridi bir dairesel halkadır. Dördüncü eğri $A$'nın kendisidir. $A$'ya transversal değildir ama $s \to 0$ için $x = s$ eğrilerinin limitidir. Bunlar $A$'yı kesmez, bu yüzden şeritleri dairesel halkalardır ve $g = x$ ile @prop:tubn-framed gereğince $A$'nın şeridi de öyledir.
:::

::: solution exr:tubn-move-point
1. $p$'den $q$'ya doğru parçası, dışbükey $B$ kümesinin kompakt bir alt kümesidir. $\lambda \colon \mathbb{R}^n \to [0, 1]$, desteği $B$ içinde kompakt olan ve doğru parçası üzerinde $\lambda = 1$ sağlayan pürüzsüz bir fonksiyon olsun. $V(y) = \lambda(y)(q - p)$ alanının akışı, @lem:tubn-time-flow gereğince, çevreleyen uzayın desteği $B$ içinde olan bir izotopisidir. $p + t(q - p)$ eğrisi $0 \leq t \leq 1$ için denklemi çözer, bu yüzden $\Phi_1(p) = q$'dur.
2. Ortalama değer teoremi gereğince $|\lambda(y) - \lambda(y')| \cdot |q - p| \leq c|y - y'|$. Böylece $|\Phi_t(y) - \Phi_t(y')| \geq (1 - c)|y - y'|$'dir ve $\Phi_t$ birebirdir. Aynı şekilde $|d\Phi_t(w)| \geq (1 - c)|w|$'dir, bu yüzden diferansiyel tersinirdir ve $\Phi_t$'nin görüntüsü açıktır. Görüntü aynı zamanda kapalıdır, çünkü $\Phi_t$ kompakt bir kümenin dışında özdeşliktir. Böylece $\Phi_t$, $\mathbb{R}^n$ üzerine örtendir ve ters fonksiyon teoremi gereğince bir difeomorfizmadır. Ayrıca $h(0) = 0$ olduğundan $\Phi_0 = \mathrm{id}$'dir ve $\Phi_1(p) = p + (q - p) = q$'dur.
3. $d = |q - p| < R$ olsun ve $d/R < c < 1$ olacak şekilde $c$ seçin. O zaman $c/d > 1/R$'dir. Böylece $\mathbb{R}$ üzerinde değerleri $[0, c/d]$ içinde olan, desteği $(0, R)$ içinde kompakt olan ve integrali $1$ olan pürüzsüz bir $\beta$ fonksiyonu vardır. $\lambda(y) = 1 - \int_0^{|y - p|} \beta(s) \, ds$ olsun. Bu fonksiyon $p$'nin yakınında $1$, $B$'nin sınırının yakınında ve $B$'nin dışında $0$'dır. Gradyanının uzunluğu $\beta(|y - p|) \leq c/d$'dir.
:::

::: solution exr:tubn-double-mobius
1. $X$'ten $K$'ye iki dönüşümü şöyle tanımlayın:
$$ i_1(x, v) = \bigl[ x, \tfrac{v}{4} \bigr] , \qquad i_2(x, v) = \bigl[ x, \tfrac12 - \tfrac{v}{4} \bigr] . $$ {#eq:tubn-double-klein}
Bunlar iyi tanımlıdır. Birincisi için $(x + 1, -\frac v4)$, $(x, \frac v4)$'e denktir. İkincisi için $(x + 1, \frac12 + \frac v4)$, $(x, -\frac12 - \frac v4)$'e ve $(x, \frac12 - \frac v4)$'e denktir. $K$'nin bir noktasının $-\frac14 \leq y < \frac34$ olan bir temsilcisi vardır ve $|y| \leq \frac14$ ile $\frac14 \leq y \leq \frac34$, $i_1$ ve $i_2$'nin görüntüleridir. $i_1$ ve $i_2$ dönüşümleri, ortak bir sınırı olan iki kapalı bölge üzerine gömmelerdir; bu sınır $y = \pm \frac14$'ün görüntüsüdür. $v = 1$ için her iki dönüşüm $y = \frac14$ verir. $v = -1$ için $y = -\frac14$ ve $y = \frac34$ verirler ve bunlar denktir. Böylece $\partial X$ üzerinde $i_1 = i_2$'dir ve birlikte bir $D(X) \to K$ homeomorfizması verirler. $X$'in $v = \pm(1 - s)$ yakasını alın. $K$'nin $y$ haritasında çift yaka, $y = \frac14$'ün yakınında $y = \frac14 + \frac s4$, $y = -\frac14$'ün yakınında $y = -\frac14 - \frac s4$'tür. Böylece homeomorfizma bir difeomorfizmadır. Özler, $y = 0$ ve $y = \frac12$'nin görüntüleridir. Dikiş, $y = \frac14$'ün görüntüsüdür ve uzunluğu $2$ olan bir kapalı eğridir.
2. $W$, açık bir diski çıkarılmış Möbius şeridi olsun. Euler karakteristiği $0 - 1 = -1$'dir ve bir çemberinki $0$'dır. @thm:exc-mayer-vietoris gereğince $\chi(D(W)) = 2 \cdot (-1) - 0 = -2$. $D(W)$ yüzeyi kompakt ve bağlantılıdır, sınırı yoktur ve bir Möbius şeridi içerir. Yönlendirilebilir değildir ve @cor:cw-distinct-surfaces gereğince $N_4$ yüzeyine, yani dört projektif düzlemin toplamına homeomorftur. Aynı zamanda, madde 1'deki Klein şişesinden iki diskin çıkarılması ve iki sınır çemberinin birbirine yapıştırılmasıyla elde edilen yüzeydir.
:::

::: solution exr:tubn-double-bounds
1. $\chi \colon [0, 1) \to [0, 1]$, $s \leq \frac13$ için $\chi(s) = 1$ ve $s \geq \frac23$ için $\chi(s) = 0$ olan pürüzsüz bir fonksiyon olsun. $b(\kappa(y, s)) = \chi(s)s + 1 - \chi(s)$ ve $\partial X \times [0, \frac23]$'ün görüntüsünün dışında $b = 1$ olsun. Bu görüntü kompakttır, dolayısıyla kapalıdır ve $b$ pürüzsüzdür. $\partial X$'in dışında pozitiftir ve $s \leq \frac13$ için $s$'dir.
2. $X'$ kümesi $X \times \mathbb{R}$ içinde kapalı ve ikinci çarpanda sınırlıdır, bu yüzden kompakttır. $(x, s) \in X'$ olsun. $x \notin \partial X$ ise $X \times \mathbb{R}$, $(x, s)$'nin yakınında sınırı olmayan bir manifolddur. $f = b(x) - s^2$ fonksiyonu için $0$ orada bir regüler değerdir: bir sıfırda $s^2 = b(x) > 0$, dolayısıyla $\partial f/\partial s = -2s \neq 0$'dır. Böylece $X' = \{ f \geq 0 \}$, $(x, s)$'nin yakınında sınırı $f = 0$ olan bir manifolddur. $x = y \in \partial X$ ise $s = 0$'dır. $(y, 0)$'ın yakınında $X'$ kümesi $\{ (\kappa(y', \sigma), s) : \sigma \geq s^2 \}$'dir. $\sigma \geq 0$ koşulu $\sigma \geq s^2$'den çıkar. Böylece $(y', s, \sigma - s^2)$, $\partial X \times \mathbb{R} \times [0, \infty)$ içinde koordinatlardır ve $X'$ orada sınırı $\sigma = s^2$ olan bir manifolddur.
3. $g \colon [0, \frac13) \to [0, \frac13)$ pürüzsüz olsun; $0$'ın yakınında $g(t) = t^2$, $t \geq \frac14$ için $g(t) = t$ ve $t > 0$ için $g'(t) > 0$ olsun. Örneğin $1$'den $0$'a inen pürüzsüz bir $\mu$ ile $g = \mu t^2 + (1 - \mu)t$. O zaman $g' = 2\mu t + (1 - \mu) + \mu'(t^2 - t)$'dir ve hiçbir terim negatif değildir. $D(X)$'in dikişe yakın bir noktasını, @eq:tubn-bicollar ile verilen çift yakada $t = -s$ ile, $|t| < \frac13$ olmak üzere $(y, t)$ olarak yazın; böylece $t \geq 0$ birinci kopyadır. Şu dönüşümü alın:
$$ \Theta(y, t) = \Bigl( \kappa(y, g(|t|)), \ \operatorname{sign}(t) \sqrt{g(|t|)} \Bigr) , $$ {#eq:tubn-double-boundary}
ve öbür noktalarda, birinci kopyada $+$ olmak üzere, $\Theta(x) = (x, \pm\sqrt{b(x)})$ olsun. $|t| \geq \frac14$ için her iki kural aynı sonucu verir. Dönüşüm, $s^2 = b(x)$ kümesi üzerine birebir örtendir. $b > 0$ olan yerde bir difeomorfizmadır, çünkü kök pürüzsüzdür ve $g' > 0$'dır. Dikişin yakınında $(y, t) \mapsto (\kappa(y, t^2), t)$'dir ve orada $(y, s)$, $\partial X'$ üzerinde koordinatlardır. Böylece $\Theta$ bir difeomorfizmadır.
4. $n \geq 1$ için $S^n = D(D^n)$'dir, simit dairesel halkanın çiftlenmişidir ve Klein şişesi Möbius şeridinin çiftlenmişidir (@exr:tubn-double-mobius).
:::

::: solution exr:tubn-hopf-boundary
*Hazırlık.* $\kappa$, $\partial X$'in bir yakası olsun. $\partial X$'in yakınında alanın $\partial/\partial s$ boyunca bir bileşeni vardır ve $s = 0$'da bu bileşen negatiftir. $\partial X$ kompakt olduğundan bu bileşen, bir $\varepsilon > 0$ ile $s \leq \varepsilon$ için negatiftir. $\chi(s)$, $s \leq \varepsilon/3$ için $1$ ve $s \geq 2\varepsilon/3$ için $0$ olsun. Orada $V$'nin yerine $(1 - \chi)V - \chi \, \partial/\partial s$ koyun. $\partial/\partial s$ boyunca bileşen negatif kalır, bu yüzden yeni sıfır yoktur ve eski sıfırların indisleri eskisi gibidir. Böylece $\partial X$'in yakınında $V = -\partial/\partial s$ olduğunu varsayabiliriz.

1. $D(X)$ uzayı kompakt bir manifolddur ve $X$, katlama yoluyla onun bir retraktıdır. Böylece $X$'in homolojisi, $D(X)$'in homolojisinin bir direkt toplam terimidir ve bütün Betti sayıları sonludur. $X$'in iki kopyası, çift yakadan elde ettiğimiz açık komşulukların deformasyon retraktlarıdır ve kesişimleri $\partial X$'tir. @thm:exc-mayer-vietoris gereğince rankların alterne toplamı $\chi(\partial X) - 2\chi(X) + \chi(D(X)) = 0$'dır.
2. @eq:tubn-bicollar ile verilen çift yakada birinci kopya $s \leq 0$'dır ve orada $V$, çift yakanın koordinatında $+\partial/\partial s$'dir. İkinci kopyada $-V$'yi alın; bu da $+\partial/\partial s$'dir. İki alan birbirine uyarak $D(X)$ üzerinde sürekli bir alan verir. $V$'nin bir $p$ sıfırı, indisleri $\operatorname{ind}_p(V)$ ve $\operatorname{ind}_p(-V) = (-1)^n \operatorname{ind}_p(V)$ olan iki sıfır verir, çünkü $S^{n-1}$'in antipodal dönüşümünün derecesi $(-1)^n$'dir. @thm:oint-poincare-hopf ve madde 1 gereğince
$$ (1 + (-1)^n) \sum_p \operatorname{ind}_p(V) = 2\chi(X) - \chi(\partial X) . $$ {#eq:tubn-hopf-double}
Çift $n$ için $\partial X$ manifoldunun boyutu tektir ve sınırı yoktur. Böylece @prop:pdual-odd-euler gereğince $\chi(\partial X) = 0$'dır ve iddia çıkar. ($\partial X = \emptyset$ ise doğrudan @thm:oint-poincare-hopf teoremini kullanın.)
3. $n$ tek olsun. @exr:tubn-double-bounds içindeki $X'$ manifoldunun boyutu, çift olan $n + 1$'dir. $c > 0$ ile $U(x, s) = (V(x), cs)$ olsun.

*$U$ dışa bakar.* $X' = \{ s^2 - b(x) \leq 0 \}$'dır, bu yüzden $s^2 - b$'nin $U$ yönündeki türevinin $s^2 = b(x)$ olan yerde pozitif olduğunu göstermeliyiz. Bu türev $2cs^2 - db(V) = 2c \, b(x) - db(V(x))$'tir. $\partial X$'in yakınında $db(V) = -1$'dir, bu yüzden türev en az $1$'dir. $X$'in geri kalanında $b$ fonksiyonunun pozitif bir minimumu vardır ve $db(V)$ sınırlıdır, bu yüzden büyük $c$ için türev pozitiftir.

*Sıfırlar.* Bunlar, $V(p) = \mathbf{0}$ olan $(p, 0)$ noktalarıdır. $\operatorname{ind}_{(p, 0)}(U) = \operatorname{ind}_p(V)$ olduğunu gösterelim. Bir haritada $B' \subset \mathbb{R}^{n+1}$, $(p, 0)$ çevresinde başka sıfır içermeyen kapalı bir yuvar olsun ve $B = B' \cap \mathbb{R}^n$ olsun. @lem:oint-index-diffeo ispatındaki gibi, $B$'nin yakınında, $V$'ye istediğimiz kadar yakın olan ve $B$ içindeki $p_i$ sıfırları yozlaşmamış olan pürüzsüz bir $G$ vardır. O zaman $\operatorname{ind}_p(V)$, $\det dG_{p_i}$'lerin işaretlerinin toplamıdır. $G$, $V$'ye yeterince yakınsa $(V, cs)$'den $(G, cs)$'ye homotopinin $\partial B'$ üzerinde sıfırı yoktur. $(G, cs)$'nin $B'$ içindeki sıfırları $(p_i, 0)$ noktalarıdır ve orada determinant $c \det dG_{p_i}$'dir. Böylece @lem:oint-direction aynı toplamı verir.

*Son.* $X'$ için madde 2 gereğince indislerin toplamı $\chi(X')$'tür. $(x, s) \mapsto (x, (1 - t)s)$ dönüşümleri $X'$ içinde kalır ve onu $X \times \{0\}$'a büzer. Böylece $\chi(X') = \chi(X)$'tir.

4. $D^n$ üzerinde $V(x) = x$ alanı dışa bakar ve tek sıfırının indisi $1 = \chi(D^n)$'dir. $V$ içe bakıyorsa $-V$ dışa bakar ve $\sum_p \operatorname{ind}_p(V) = (-1)^n \chi(X)$'tir.
:::

::: solution exr:tubn-euler-sum
1. $M^\circ$, açık diski çıkarılmış $M$ olsun. $M$ manifoldu, $M^\circ$ ile kapalı bir diskin birleşimidir ve bunlar $S^{n-1}$'de kesişir. @thm:exc-mayer-vietoris gereğince $\chi(M) = \chi(M^\circ) + 1 - \chi(S^{n-1})$'dir ve aynısı $N$ için geçerlidir. $M \# N$ toplamı, $S^{n-1}$'de kesişen $M^\circ$ ile $N^\circ$'nin birleşimidir. Böylece
$$ \chi(M \# N) = \chi(M^\circ) + \chi(N^\circ) - \chi(S^{n-1}) = \chi(M) + \chi(N) - 2 + \chi(S^{n-1}) . $$ {#eq:tubn-euler-sum}
Son olarak $\chi(S^{n-1}) + \chi(S^n) = 2$'dir, çünkü iki sayıdan biri $2$, öbürü $0$'dır.
2. $\mathbb{R}P^2$'nin $k$ kopyası için $k - 2(k - 1) = 2 - k$ buluruz. $\mathbb{C}P^2$'nin $k$ kopyası için $3k - 2(k - 1) = k + 2$ buluruz.
3. $4$ boyutunda $\mathbb{C}P^2$ ile toplam $\chi$'yi $1$ artırır, $S^1 \times S^3$ ile toplam ise onu $2$ azaltır, çünkü $\chi(S^1 \times S^3) = 0$'dır. $\chi = 2$ olan $S^4$ ile başlayın. $\mathbb{C}P^2$'nin $j$ kopyası ve $S^1 \times S^3$'ün $l$ kopyasıyla sayı $2 + j - 2l$'dir. $m \geq 2$ için $l = 0$ ve $j = m - 2$ alın. $m < 2$ için $2$ modülüne göre $j \equiv m$ olan $j \in \{0, 1\}$ ve $l = (2 + j - m)/2$ alın.
:::

::: solution exr:tubn-collar-field
1. $X$'i, kendilerine bağlı bir $(\psi_i)$ birimin ayrışımı olan $U_i$ haritalarıyla örtün. Bir yarı uzaya giden ve $\partial X$'i kesen bir haritada $V_i = \partial/\partial x_n$, öbür haritalarda $V_i = \mathbf{0}$ olsun. $V = \sum_i \psi_i V_i$ olsun. $\partial X$'in bir noktasında bir vektör, her haritada, ancak ve ancak son bileşeni pozitif ise içe bakar. Böyle vektörlerin bir dışbükey bileşimi yine böyle bir vektördür. Böylece $V$, $\partial X$ boyunca içe bakar.
2. $y \in \partial X$ olsun. $y$ çevresindeki bir haritada $V$'yi $\mathbb{R}^n$'nin açık bir alt kümesi üzerinde pürüzsüz bir alana genişletin. @thm:vff-fundamental-flows gereğince $\theta_s(x)$ akışı, $y$'nin yakınındaki $x$ ve $|s| < \varepsilon_y$ için tanımlı ve pürüzsüzdür. $\varepsilon_y$'yi ve komşuluğu küçük alırsak $V$'nin son bileşeni bütün $\theta_s(x)$ noktalarında pozitiftir. Böylece $x \in \partial X$ için $\theta_s(x)$'in son koordinatı $s > 0$ için pozitif, $s < 0$ için negatiftir. Özel olarak $s \geq 0$ için $\theta_s(x) \in X$'tir. $V$'nin $X$ içindeki, başlangıcı aynı olan integral eğrileri çakışır, bu yüzden yerel dönüşümler birbirine uyar. Komşulukların sonlu tanesi $\partial X$'i örter ve $\varepsilon$, bunların $\varepsilon_y$ sayılarının en küçüğüdür.
3. $\theta$'nın $(y, 0)$'daki diferansiyeli $T_y\partial X$ üzerinde özdeşliktir ve $\partial/\partial s$'yi içe bakan $V(y)$ vektörüne gönderir. Böylece bir izomorfizmadır. Ters fonksiyon teoremi gereğince genişletilmiş dönüşüm, $(y, 0)$'ın ve $\mathbb{R}^n$ içinde $y$'nin komşulukları arasında bir difeomorfizmadır. Madde 2 gereğince $s \geq 0$'ı $X$'e, $s < 0$'ı dışarıya gönderir. Böylece $(y, 0)$'ın yakınında $\theta \colon \partial X \times [0, \varepsilon) \to X$ dönüşümü, $X$'in açık bir alt kümesi üzerine bir difeomorfizmadır.

$\theta$'nın hiçbir $\varepsilon' > 0$ için $\partial X \times [0, \varepsilon')$ üzerinde birebir olmadığını varsayalım. O zaman görüntüleri aynı olan ve $s_j, s_j' \to 0$ sağlayan $(y_j, s_j) \neq (y_j', s_j')$ noktaları vardır. Bir alt dizi seçtikten sonra $y_j \to y$ ve $y_j' \to y'$'dür. Limitte $y = y'$'dür. Böylece büyük $j$ için her iki nokta, $(y, 0)$'ın üzerinde $\theta$'nın birebir olduğu bir komşuluğunda bulunur; bu bir çelişkidir. Böylece küçük bir $\varepsilon'$ için $\theta$ dönüşümü $\partial X \times [0, \varepsilon')$ üzerinde birebir bir yerel difeomorfizmadır ve $\kappa(y, s) = \theta_{\varepsilon's}(y)$ bir yakadır.
:::

::: solution exr:tubn-proper-diffeo
1. $n = 0$ için gösterilecek bir şey yoktur. $n \geq 1$ için @thm:tubn-ehresmann gereğince $p$ örtendir ve sonlu sayıda yaprağı olan bir örtüdür. $\mathbb{R}^n$ uzayı bağlantılı ve basit bağlantılıdır, bu yüzden tabanın özdeşliğinin, herhangi bir $x$ noktasından geçen ve $p \circ \sigma = \mathrm{id}$ sağlayan bir $\sigma \colon \mathbb{R}^n \to \mathbb{R}^n$ yükseltmesi vardır (@cor:covr-simply-connected-lift). O zaman $\sigma \circ p$ ve $\mathrm{id}$, $p$'nin $x$'te çakışan iki yükseltmesidir, bu yüzden eşittirler. Dolayısıyla $p$ birebir örtendir. Her $dp$ bir izomorfizmadır, bu yüzden $p$ bir difeomorfizmadır.
2. $p \colon \mathbb{R}^n \to \mathbb{R}^m$'nin $n > m \geq 1$ olan has bir batırma olduğunu varsayalım. $F = p^{-1}(\mathbf{0})$ lifi, boyutu $n - m \geq 1$ olan, sınırı olmayan kompakt bir manifolddur ve boş değildir. $H(x, t) = (1 - t)x$ dönüşümü $F$'yi $\mathbb{R}^n$ içinde büzer ve $F \times [0, 1]$'in görüntüsü kompakttır. Böylece $p \circ H$ değerlerini bir $Q = (-R, R)^m$ küpünde alır. @thm:tubn-ehresmann ispatı bu küp için işler, çünkü taban bir haritadır: $Q$ üzerinde $\chi = 1$ alın. Böylece $\Psi(x, \mathbf{0}) = x$ olan bir $\Psi \colon F \times Q \to p^{-1}(Q)$ difeomorfizması vardır. $\operatorname{pr}$, $F \times Q$'dan $F$'ye izdüşüm olsun. $\operatorname{pr} \circ \Psi^{-1} \circ H_t$ dönüşümleri, $F$'nin özdeşliğinden sabit bir dönüşüme bir homotopidir. Böylece $F$ büzülebilirdir. @prop:mint-contractible gereğince bu, pozitif boyutlu, sınırı olmayan kompakt bir manifold için olanaksızdır.
3. $(x, y) \mapsto (e^x \cos y, e^x \sin y)$ dönüşümünün determinantı $e^{2x} \neq 0$'dır ve $(0, 0)$ ile $(0, 2\pi)$'nin görüntüsü aynıdır. Dönüşüm has değildir.
:::

::: solution exr:tubn-two-discs
1. $\varphi$'yi $\varphi(e^{i\theta}) = e^{ig(\theta)}$ olan pürüzsüz bir $g$ fonksiyonuna yükseltin. O zaman her yerde $g' \neq 0$'dır ve bir $d$ tam sayısıyla $g(\theta + 2\pi) = g(\theta) + 2\pi d$'dir. $g$ monoton olduğundan $d \neq 0$'dır. $|d| \geq 2$ ise $g$, $(0, 2\pi)$'nin bir noktasında $g(0) + 2\pi$ ya da $g(0) - 2\pi$ değerini alır ve $\varphi$ birebir değildir. Böylece $d = \pm 1$'dir ve $g'$, $d$'nin işaretini taşır. $g_t(\theta) = (1 - t)g(\theta) + t \, d\theta$ olsun. Türevi $d$'nin işaretini taşır ve $g_t(\theta + 2\pi) = g_t(\theta) + 2\pi d$'dir. Böylece $g_t$, uzunluğu $2\pi$ olan bir aralığı yine böyle bir aralığa birebir örten olarak götürür ve $S^1$'in bir $\varphi_t$ difeomorfizmasını verir. $\varphi_0 = \varphi$'dir ve $\varphi_1$, $w \mapsto w$ ya da $w \mapsto \bar{w}$'dir.
2. Madde 1 ve @prop:tubn-isotopic-gluing gereğince yapıştırma dönüşümünün özdeşlik ya da yansıma olduğunu varsayabiliriz. Yansıma $D^2$'ye genişler. Böylece o önermenin 2. maddesi, $\alpha = \mathrm{id}$ ve $\beta$ yansıma olmak üzere, her iki durumun aynı manifoldu verdiğini söyler. Özdeşlik için bu manifold $D(D^2) = S^2$'dir.
3. $\varphi_1$, madde 1'deki izotopinin sonu olsun. $D^2$'nin bir $L$ izometrisine genişler. $\varphi_t \circ \varphi_1^{-1}$ dönüşümleri $\varphi \circ \varphi_1^{-1}$'den özdeşliğe götürür. @eq:tubn-collar-twist eşitliğindeki gibi, $S^1$'in $D^2$ içindeki bir yakası, $D^2$'nin $S^1$ üzerinde $\varphi \circ \varphi_1^{-1}$, içeride ise özdeşlik olan bir $\Psi$ difeomorfizmasını verir. O zaman $\Psi \circ L$, $\varphi$'yi genişletir.
:::

::: solution exr:tubn-one-form
1. $x_0 \in M$'yi sabit tutalım ve $f(x)$, herhangi bir yol boyunca $\int_{x_0}^x \alpha$'nın $\mathbb{Z}$ modülüne göre sınıfı olsun. İki yol bir kapalı eğri kadar farklıdır, bu yüzden $f$ iyi tanımlıdır. Her noktanın yakınında pürüzsüz bir $g$ fonksiyonuyla $\alpha = dg$'dir ve $f$, $g$ artı bir sabittir. Böylece $f$ pürüzsüzdür ve $f^*(dt) = \alpha$'dır. $\alpha$'nın sıfırı olmadığından $f$ bir batırmadır. $M$ manifoldu kompakttır, bu yüzden $f$, @thm:tubn-ehresmann gereğince bir liflenmedir.
2. Bütün integraller $0$ olsaydı, $M$ üzerinde bir $g$ fonksiyonuyla $\alpha = dg$ olurdu ve $g$'nin bir maksimumunda form sıfır olurdu. Böylece grup, $d \geq 1$ ile $d\mathbb{Z}$'dir.

*$d = 1$ durumu.* $M$ üzerinde bir metrik seçin. $\alpha$'ya karşılık gelen vektör alanının $|\alpha|^2$'ye bölünmesiyle elde edilen $V$ alanı $\alpha(V) = 1$ sağlar. $\theta_s$ akışı bütün zamanlar için vardır ve $f(\theta_s(x)) = f(x) + s$'dir. $x$ ve $x'$ bir lifin noktaları olsun ve $\gamma$, $M$ içinde $x$'ten $x'$'ye bir yol olsun. $\int_\gamma \alpha$ sayısı bir $k$ tam sayısıdır, çünkü $f(x) = f(x')$'dür. İntegrali $-k$ olan bir kapalı eğri vardır ve $x'$'ye gidip gelen bir yolla bu eğri $x'$'de başlar. Onu $\gamma$'ya ekleyin. Böylece $\int_\gamma \alpha = 0$ olduğunu varsayabiliriz. $a(t)$, $\alpha$'nın $\gamma$ üzerinde $0$'dan $t$'ye integrali olsun. $t \mapsto \theta_{-a(t)}(\gamma(t))$ yolu lifin içinde kalır, çünkü $f(\gamma(t)) = f(x) + a(t)$'dir. $x$'ten $x'$'ye gider, çünkü $a(0) = a(1) = 0$'dır. Böylece lif bağlantılıdır.

*Genel durum.* $\alpha/d$ formu, lifleri bağlantılı olan bir $f_1$ dönüşümünü verir ve $\mathbb{R}/\mathbb{Z}$ üzerinde $m(t) = d \cdot t$ ile $f = m \circ f_1$'dir. Her noktanın $m$ altında $d$ ters görüntüsü vardır. Böylece $f$'nin bir lifi, $f_1$'in kapalı, ayrık ve bağlantılı olan $d$ lifinin birleşimidir.

3. Burada $1$ modülüne göre $f(x, y) = 2x + 4y$'dir. $(p, q)$ sınıfından bir ilmeğin integrali $2p + 4q$'dur, bu yüzden $d = 2$ ve $f_1(x, y) = x + 2y$'dir. $f$'nin $c$ üzerindeki lifi, $1$ modülüne göre $x + 2y = \frac c2$ ve $x + 2y = \frac{c + 1}{2}$ olan iki kapalı eğriden oluşur. Her ikisi düzdür ve $(-2, 1)$ yönünde gider.
:::

::: solution exr:tubn-homology-spheres
1. Kompakt, bağlantılı, yönlendirilmiş bir $n$-manifold için $H_0$ ve $H_n$ grupları $\mathbb{Z}$'dir. $0 < k < n$ için @thm:pdual-closed, $H_k \cong H^{n-k}$ verir. Böylece @prop:tubn-sum-homology gereğince $H_k(M \# N) \cong H_k(M) \oplus H_k(N)$, $0 < k < n$ için geçerlidir. Toplam, ancak ve ancak her iki terim $0$ ise $0$'dır.
2. $M^\circ$, açık diski çıkarılmış $M$ olsun. Bu, bir noktası çıkarılmış $M$'nin bir deformasyon retraktıdır, bu yüzden @prop:trnv-complement gereğince $\pi_1(M^\circ) \cong \pi_1(M)$'dir, çünkü bir noktanın koboyutu $n \geq 3$'tür. Aynısı $N$ için geçerlidir. $M^\circ$ ve $N^\circ$'yi $M \# N$ içinde çift yakayla açık kümelere kalınlaştırın. Kesişimleri $S^{n-1} \times (-1, 1)$'dir ve bu, $n \geq 3$ için basit bağlantılıdır. Böylece @thm:svk-van-kampen serbest çarpımı verir.
3. $P_k$, $P$'nin $k$ kopyasının bağlantılı toplamı olsun. Madde 1 gereğince bir homoloji küresidir ve madde 2 gereğince grubu, $G$'nin $k$ kopyasının serbest çarpımıdır. Bu çarpımdan $G$'ye bir homomorfizma, $G \to G$ homomorfizmalarının bir $k$-lisidir. Böylece sayıları $h^k$'dir; burada $h$, $G \to G$ homomorfizmalarının sayısıdır. $G$ sonlu olduğundan bu sayı sonludur ve $h \geq 2$'dir, çünkü özdeşlik ile aşikâr homomorfizma farklıdır. Böylece $k = 1, 2, 3, \dots$ için $\pi_1(P_k)$ grupları birbirine izomorf değildir ve $P_k$ manifoldlarının hiçbir ikisi homeomorf değildir.
:::

::: solution exr:tubn-mapping-tori
1. $I$, uzunluğu en çok $1$ olan bir açık aralık olsun ve $U$, onun $\mathbb{R}/\mathbb{Z}$ içindeki görüntüsü olsun. $U$ üzerindeki her yörüngenin $M \times I$ içinde tek bir noktası vardır. Böylece $M \times I \to p^{-1}(U)$, $1$ modülüne göre $p([x, s]) = s$ olmak üzere birebir örtendir ve bir homeomorfizmadır, çünkü grubun dönüşümleri öyledir. İki aralık için bir betimlemeden öbürüne geçiş, kesişimin her parçasında $(x, s) \mapsto (f^k(x), s - k)$'dir ve bu pürüzsüzdür. Böyle üç aralık çemberi örter, bu yüzden $T_f$ ikinci sayılabilirdir. Çemberin farklı noktaları üzerindeki iki noktanın ayrık komşulukları vardır, $U$ üzerindeki iki noktanın da öyle. Böylece $T_f$ bir manifolddur ve $M \times I \to p^{-1}(U)$ dönüşümleri, $p$'nin lifi $M$ olan bir demet olduğunu gösterir.
2. $f_t$, $f_0 = f$'den $f_1 = g$'ye, $t \leq 0$ için ve $t \geq 1$ için sabit olan izotopi olsun. $0 \leq s \leq 1$ için $\psi_s = g^{-1} \circ f_{2 - 3s}$ olsun. Bu, $s \leq \frac13$ için özdeşlik, $s \geq \frac23$ için $g^{-1} \circ f$'dir. Bu aileyi bütün $s \in \mathbb{R}$'ye şöyle genişletin:
$$ \psi_s = g^{-1} \circ \psi_{s-1} \circ f . $$ {#eq:tubn-equivariant}
$s = 1$ için kural $g^{-1} \circ f$ verir ve bu, ilk tanımla uyuşur. Aile her tam sayının yakınında sabittir, bu yüzden $(x, s)$'ye göre pürüzsüzdür. $M \times \mathbb{R}$ üzerinde $\Psi(x, s) = (\psi_s(x), s)$ olsun. Diferansiyeli tersinir olan birebir örten bir dönüşümdür, bu yüzden bir difeomorfizmadır. Bu kural gereğince $\psi_{s-1}(f(x)) = g(\psi_s(x))$'tir. Böylece $\Psi$, $(f(x), s - 1)$ ikilisini $(g(\psi_s(x)), s - 1)$'e gönderir ve $f$'nin yörüngelerini $g$'nin yörüngelerine taşır. Bir $T_f \to T_g$ difeomorfizması verir.
3. @exr:tubn-two-discs gereğince yalnızca özdeşliğe ve yansımaya ihtiyacımız var. Özdeşlik simidi verir. Yansıma için $w = e^{2\pi iy}$ yazın. $(y, s)$, $(y + 1, s)$ ve $(-y, s - 1)$ noktaları özdeşleştirilir ve bu, $x = s$ ile @ex:tubn-klein-curves içindeki Klein şişesidir.
4. $p$ has olduğundan $E$ manifoldu kompakttır. @thm:tubn-ehresmann ispatındaki gibi, $E$ üzerinde $dp(V) = \partial/\partial t$ olan bir $V$ alanı vardır. Akışı $p(\theta_s(x)) = p(x) + s$ sağlar. $F = p^{-1}(0)$ olsun. Bütün lifler difeomorftur, bu yüzden $F \cong M$'dir. $f = \theta_1|_F$ dönüşümü $F$'nin bir difeomorfizmasıdır. $F \times \mathbb{R} \to E$, $(x, s) \mapsto \theta_s(x)$ dönüşümü örtendir, çünkü $p(e)$ sınıfındaki $s$ için $e = \theta_s(\theta_{-s}(e))$'dir. Diferansiyeli bir izomorfizmadır, çünkü $V$ liflere teğet değildir. $\theta_s(x) = \theta_{s'}(x')$ ise $k \in \mathbb{Z}$ ile $s' = s - k$ ve $x' = \theta_k(x) = f^k(x)$'tir. Böylece bir $T_f \to E$ difeomorfizması doğurur.
:::

::: solution exr:tubn-rn-isotopic
1. $f - tf(\mathbf{0})$ dönüşümleri, $\mathbf{0}$'ı sabit bırakan bir difeomorfizmaya bir izotopidir, bu yüzden $f(\mathbf{0}) = \mathbf{0}$ olsun. $0 < t \leq 1$ için $f_t(x) = \frac1t f(tx)$ olsun; bu, $\mathbb{R}^n$'nin bir difeomorfizmasıdır. Analizin temel teoremi gereğince pürüzsüz bir $B(x)$ matrisiyle $f(x) = B(x)x$ ve $B(\mathbf{0}) = df_{\mathbf{0}}$'dır. Böylece $f_t(x) = B(tx)x$'tir; bu, $t = 0$'da da $(x, t)$'ye göre pürüzsüzdür ve $f_0$, $df_{\mathbf{0}}$ doğrusal dönüşümüdür. Determinantı pozitiftir. @lem:tubn-gl, ondan $I$'ya tersinir matrislerden oluşan pürüzsüz bir yol verir. Üç parçayı $h$ basamak fonksiyonuyla birleştirin.
2. Bir izotopinin desteği kompaktsa sonu, kompakt bir kümenin dışında özdeşliktir. Ama ötelemenin sabit noktası yoktur. $B$ yuvarı için $\lambda$, $B$ ve $B + \mathbf{e}_1$'i içeren bir yuvar üzerinde $1$ olan, kompakt destekli pürüzsüz bir fonksiyon olsun. Bu daha büyük yuvar dışbükeydir. Böylece $\lambda\mathbf{e}_1$ alanının akışı, $0 \leq t \leq 1$ için $x \in B$'yi $x + t\mathbf{e}_1$'e taşır.
3. $\overline{B}$ kapalı yuvar olsun. Madde 1 gereğince özdeşlikten $f$'ye difeomorfizmalardan geçen bir $f_t$ izotopisi vardır. Bunun $\overline{B}$'ye kısıtlaması, kompakt $\overline{B}$ manifoldunun $\mathbb{R}^n$ içine gömmelerinin, kapsama dönüşümünden $f|_{\overline{B}}$'ye bir izotopisidir. @thm:tubn-isotopy-extension gereğince çevreleyen uzayın, desteği kompakt olan ve bütün $x \in \overline{B}$ için $\Phi_1(x) = f(x)$ sağlayan bir $\Phi$ izotopisi vardır.
:::

::: solution exr:tubn-tischler
*1, 2'yi verir.* $f \colon M \to \mathbb{R}/\mathbb{Z}$ bir batırma ve $\alpha = f^*(dt)$ olsun. $dt$ kapalı olduğundan bu form kapalıdır ve her $x$ için $df_x$ örten olduğundan sıfırı yoktur.

*2, 1'i verir.* $\alpha$ kapalı ve sıfırsız olsun. G5'in @sec:pdual-consequences kısmında söylediği gibi, kompakt $M$ manifoldunun homolojisi sonlu üreteçlidir. Böylece $H_1(M)$, sonlu bir grup ile tabanı $a_1, \dots, a_b$ olan serbest değişmeli bir grubun toplamıdır. @thm:shom-hurewicz gereğince her $a_i$, bir $c_i$ kapalı eğrisinin sınıfıdır ve bu eğriyi pürüzsüz seçebiliriz. @thm:drc-de-rham gereğince, $\int_{c_i} \beta_j = 1$ değeri $i = j$ için, $0$ değeri $i \neq j$ için alınacak şekilde $\beta_1, \dots, \beta_b$ kapalı $1$-formları vardır. $\varepsilon_j$ gerçek sayıları için
$$ \alpha' = \alpha + \sum_{j=1}^b \varepsilon_j \beta_j $$ {#eq:tubn-rational-form}
formu kapalıdır ve $\int_{c_i} \alpha' = \int_{c_i} \alpha + \varepsilon_i$'dir. Bir metrik seçin. $M$ kompakt olduğundan $|\alpha|$'nın pozitif bir minimumu vardır ve $|\beta_j|$'ler sınırlıdır. Böylece küçük $\varepsilon_j$ için $\alpha'$ formunun sıfırı yoktur. Rasyonel sayılar yoğundur, bu yüzden bütün $\int_{c_i} \alpha'$ sayıları rasyonel olacak şekilde küçük $\varepsilon_i$'ler seçebiliriz.

$q \geq 1$ bir ortak payda olsun. Kapalı $q\alpha'$ formunun bir kapalı eğri üzerindeki integrali yalnızca eğrinin $H_1(M)$ içindeki sınıfına bağlıdır ve bir homomorfizmadır. Sonlu mertebeli sınıflarda $0$, her $a_i$'de bir tam sayıdır. Böylece $q\alpha'$'nün kapalı eğriler üzerindeki bütün integralleri tam sayıdır ve @exr:tubn-one-form bir $M \to \mathbb{R}/\mathbb{Z}$ liflenmesi verir.
:::

::: solution exr:tubn-reach-curves
1. `examples/G9/tubes` içindeki program, burada altı basamakla verilen şu değerleri yazar.

| eğri | çıktı | $1/\kappa$ |
| --- | --- | --- |
| elips $(1, 1)$ | $1.000000$ | $1$ |
| elips $(2, 1)$ | $0.500004$ | $0.5$ |
| elips $(3, 1)$ | $0.333340$ | $0.333333$ |
| elips $(3, 2)$ | $1.333337$ | $1.333333$ |
| $r = 1 + 0.1 \cos 3t$ | $0.605001$ | $0.605$ |
| $r = 1 + 0.3 \cos 2t$ | $0.676001$ | $0.676$ |
| $r = 1 + 0.2 \cos 5t$ | $0.152405$ | $0.152381$ |
| düğüm $(2, 3)$ | $0.831642$ | $1.430293$ |
| düğüm $(2, 5)$ | $0.564406$ | $1.208041$ |
| düğüm $(3, 5)$ | $0.534271$ | $1.380513$ |

Üç düğüm için bir darboğaz belirleyicidir: çıktı $1/\kappa$'dan çok daha küçüktür ve program, eğri üzerinde birbirinden uzak olan iki noktayı bildirir. Çember için her iki sayı $1$'dir. Öbür altı eğri için eğrilik belirleyicidir ve en iyi ikili komşu noktalardan oluşur.

2. Kutupsal koordinatlarda bir $r(t)$ eğrisi için $\kappa = |r^2 + 2r'^2 - rr''| / (r^2 + r'^2)^{3/2}$'dir. $t = 0$'da $r = 1 + a$, $r' = 0$ ve $r'' = -ak^2$'dir. $t = \pi/k$'de $r = 1 - a$, $r' = 0$ ve $r'' = ak^2$'dir. Böylece değerler şunlardır:
$$ \frac{1 + a + ak^2}{(1 + a)^2} \quad \text{ve} \quad \frac{|1 - a - ak^2|}{(1 - a)^2} . $$ {#eq:tubn-flower-curvature}
Eğri, bu iki açıdaki eksenlere göre simetriktir. Böylece eğrilik, $t$'nin bu parametrelere uzaklığının bir çift fonksiyonudur ve türevi orada $0$'dır. $(0.1, 3)$ için değerler $2/1.21$ ve $0$'dır. Büyük olanı $1/\kappa = 0.605$ verir. $(0.3, 2)$ için değerler $2.5/1.69$ ve $0.5/0.49$'dur, bu yüzden $1/\kappa = 0.676$'dır. $(0.2, 5)$ için değerler $6.2/1.44$ ve $4.2/0.64$'tür. Burada ikincisi daha büyüktür ve $1/\kappa = 0.152381$'dir: eğri en çok, içe doğru çöktüğü yerde bükülür. Üç sayının hepsi tabloyla uyuşur.

3. Çıktılar $20$ nokta için $0.536708$, $200$ nokta için $0.500370$ ve $2000$ nokta için $0.500004$'tür. @eq:tubn-ellipse-pair gereğince hata, $m$ nokta için $\theta = 2\pi/m$ olmak üzere $\frac34(1 - \cos\theta) \approx \frac38\theta^2$'dir. Böylece on kat fazla nokta, hatayı yaklaşık olarak $100$'de birine indirir.
:::

::: solution exr:tubn-lean-flow
$b$ zamanında $\Phi(a, b, x)$ noktasında başlayan bir çözüm, biriciklik gereğince, $a$ zamanında $x$'ten geçen çözümdür. Böylece $\Phi(b, a, \cdot)$ ve $\Phi(a, b, \cdot)$ birbirinin tersidir.

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  have back : ∀ a b x, Φ b a (Φ a b x) = x := by
    intro a b x
    have h : (fun s => Φ b s (Φ a b x)) = fun s => Φ a s x :=
      ODE_solution_unique_univ (s := fun _ => Set.univ) (t₀ := b)
        (fun s => (hV s).lipschitzOnWith)
        (fun s => ⟨flow b (Φ a b x) s, Set.mem_univ _⟩)
        (fun s => ⟨flow a x s, Set.mem_univ _⟩)
        (start b (Φ a b x))
    have h' := congrFun h a
    simpa [start] using h'
  exact Function.bijective_iff_has_inverse.mpr ⟨Φ t 0, back 0 t, back t 0⟩
```

İspat kompakt destek gerektirmez. Varsayımı, bütün zamanlar için bir çözümdür ve Lipschitz sabiti biricikliği verir.
:::

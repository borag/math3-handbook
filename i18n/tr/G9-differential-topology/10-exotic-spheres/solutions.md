---
title: Çözümler
source: content/G9-differential-topology/10-exotic-spheres/solutions.md
source_hash: "01950563"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exot-opening
1. $M$'nin bir atlasını alın ve her haritayı $g^{-1}$ ile bileştirin. $S^7$ üzerindeki harita değişimleri $(x_2 g^{-1})(x_1 g^{-1})^{-1} = x_2 x_1^{-1}$ olur. Bunlar $M$'nin harita değişimleridir, dolayısıyla pürüzsüzdür.
2. Hiçbiri. Üç sayının hepsi homolojiden ve kup çarpımından gelir. Homeomorf manifoldlarda bu değerler aynıdır.
3. Sınırların bir homeomorfizması boyunca yapıştırırız. $W$ ve $D^8$'in iç noktalarının $\mathbb{R}^8$ içinde açık olan komşulukları vardır. Bir dikiş noktasında iki yarı uzay, sınırlarının bir homeomorfizması boyunca yapıştırılır. Bu homeomorfizmayı yarı uzaylardan birine çarpım olarak genişletin. Böylece noktanın, $\mathbb{R}^8$'in bir açık kümesine homeomorf olan bir komşuluğu vardır.
:::

::: answer chk:exot-bundles
1. Yapıştırma $(u, v) \sim (u/|u|^2, \, vu/|u|)$ şeklindedir. $vu$'nun eşleniği $\bar{u}\bar{v}$'dir. Dolayısıyla her iki haritada $(u, v) \mapsto (\bar{u}, \bar{v})$, $M_{0,1}$ manifoldundan $M_{1,0}$ manifolduna bir difeomorfizmadır ve @ex:exot-hopf gereğince $M_{1,0} \cong S^7$ olur.
2. $h + j = \pm 2$ için.
3. $u \mapsto u^{h+j}$ dönüşümünün derecesi birim küre üzerinde bir derecedir. İki parçanın kesişimi $|u| = 1$'dir ve orada @eq:exot-gluing içindeki payda $1$'dir.
4. O zaman $u^hvu^j = u^{h+j}v$ olur ve yalnızca $h + j$ önem taşırdı.
:::

::: answer chk:exot-reeb
1. $u$ gerçek olduğundan ve $v$ ile değişmeli olduğundan $u' = 2/4 = \frac12$ ve $v' = \mathbf{i}$ olur. Dolayısıyla $u'' = \frac12 \mathbf{i}^{-1} = -\frac12\mathbf{i}$. Her iki gerçek kısım $0$'dır ve her iki formülde $f = 0$ olur.
2. $h + j = 2$ için $u'' = u^{h-1}v^{-1}u^{-h}$ buluruz. Bunun gerçek kısmı $\operatorname{Re}(v^{-1}u^{-1})$'dir ve bu, $\operatorname{Re}(v)/|u|$ değildir. $u$'nun kuvvetleri sadeleşmez. Yöntem başarısız olmak zorundadır, çünkü iki kritik noktası olan bir Morse fonksiyonu $M_{h,j}$'yi bir küre yapardı, ama $H_3 = \mathbb{Z}/2$'dir.
3. $f = 0$ düzeyi. Bu düzey $u'' = 0$ lifini de içerir.
:::

::: answer chk:exot-invariant
1. $M_{3,-2}$ için $k = 5$ ve $\ell = 24 \equiv 3$ olur. $M_{4,-3}$ için $k = 7$ ve $\ell = 48 \equiv 6$ olur. Her ikisi de egzotiktir.
2. $N$ manifoldu pürüzsüz olmalıdır. Teğet demet ve bir $p_2[N]$ tam sayısıyla @eq:exot-signature-theorem denklemi yalnızca kapalı pürüzsüz bir manifold için elimizdedir.
3. $\sigma = -1$ ve $p_1^2 = -36$. Dolayısıyla $\ell = -72 + 1 = -71 \equiv -1 \equiv 6$ (modulo $7$).
4. $p_1 \smile p_1$ çarpımı $H^8(W)$ içindedir ve $W$ bağlantılı ve sınırı olan bir manifoldsa bu grup $0$'dır. Bir sayı elde etmek için $p_1$, $H^4(W, \partial W)$ grubundan tek bir yolla gelmelidir.
:::

::: answer chk:exot-plumbing
1. Matris $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ matrisidir ve determinantı $3$'tür. Çiftin dizisi, $H_3(\partial W)$'nin koçekirdek, yani $\mathbb{Z}/3$ olduğunu gösterir.
2. Demetlerin içinden döngü boyunca, kareden kareye geçen bir ilmek büzülebilir değildir. Her demeti tabanının bir noktasına, her kareyi de bir ayrıta çökertin. Bu, $W$'den çizgeye, ilmeği döngüye gönderen bir dönüşüm verir.
3. $\varepsilon^4$ demetinin Euler sayısı $0$'dır. Dolayısıyla matrisin köşegeninde $0$ vardır. Matris çifttir ve imzası $0$'dır, bu yüzden madde 1 geçerli olmaz; ayrıca $\ell(\partial W) = 0$'dır, bu yüzden madde 4 geçerli olmaz. Madde 2 doğru kalır. Madde 3 de doğru kalır, çünkü bu matrisin determinantı yine $1$'dir.
:::

::: answer chk:exot-group
1. $[\Sigma] = [-\Sigma] = -[\Sigma]$, dolayısıyla $2[\Sigma] = 0$. O zaman $\mathbb{Z}/7$ içinde $2\ell(\Sigma) = 0$ ve $\ell(\Sigma) = 0$ olur.
2. Yayın $W$ içindeki koboyutu en az $3$ olmalıdır. Aksi hâlde tümleyeninin basit bağlantılı olması gerekmez. $S^{n-1}$ küresi bağlantılı olmalıdır ve @exr:hcob-minus-disc için $n \geq 3$ gerekir.
3. $1 + 6 \equiv 0$ (modulo $7$). $\ell$ sayısı karar vermez. @eq:exot-mu-bundle ile toplam için $28\mu = 1 + 6 = 7 \neq 0$ olur, dolayısıyla toplam egzotiktir.
4. $\Psi$, $\psi$'nin bir genişlemesi olsun. $\Sigma_{\varphi\psi}$'nin birinci diskini $\Sigma_\varphi$'nin birinci diskine $\Psi$ ile, ikinci diski de ikinciye özdeşlikle gönderin. Bir $x$ sınır noktası $\psi(x)$'e gider ve bu nokta $\varphi(\psi(x))$ ile özdeşleştirilir. Dolayısıyla iki dönüşüm birbirine uyar ve @prop:tubn-isotopic-gluing önermesinin 2. maddesi bir difeomorfizma verir.
:::

::: answer chk:exot-table
1. $k = 3$: $2^4 (2^5 - 1) \cdot 2 = 16 \cdot 31 \cdot 2 = 992$.
2. $h(h-1)/2$ sayısı $h = 1, 2, 3, 4$ için sırasıyla $0, 1, 3, 6$'dır. Yalnızca $M_{1,0}$.
3. $28\mu = 7 \cdot 6/2 = 21 \neq 0$. Dolayısıyla egzotiktir, ama $\ell$ bunu görmez.
4. Sayılar $3$ ve $1$'dir. Dolayısıyla $[M_{3,-2}] = 3[M_{2,-1}]$.
:::

::: answer chk:exot-computing
1. $k = 9$, $p_1^2 = 324$, $\sigma = 1$. Dolayısıyla $\ell = 647 \equiv 3$ (modulo $7$) ve $28\mu = 320/32 = 10$. Gerçekten de $10 \equiv 3$ (modulo $7$).
2. $4k^2 - 4 = 4(k-1)(k+1)$ olur; $k - 1$ ve $k + 1$ ardışık iki çift sayıdır. Bunlardan biri $4$ ile bölünür. Dolayısıyla çarpım $32$ ile bölünür.
3. Payın $1$ olduğu $k = 2$ ve $k = 4$ için doğrudur. $k = 3$ için $16 \cdot 31 = 496$ bulur. $2$ payı eksiktir ve mertebe $992$'dir.
:::

::: answer chk:exot-g28-link
1. @thm:hcob-disc gereğince $P \cong D^8$, dolayısıyla $\Sigma \cong S^7$ olur. $W$'nin içinde yapılan bir cerrahi imzayı değiştirmez. Bunu görmek için aynı $-W$'yi hem $W$'ye hem de yeni manifolda yapıştırın. Cerrahinin izi, iki kapalı manifold arasında bir kobordizmdir. Ama $\sigma(P) = 0$'dır.
:::

## Alıştırmalar

::: solution exr:exot-zero-bundle
$h = j = 0$ için yapıştırma $(u, v) \sim (u/|u|^2, v)$ şeklindedir. Dolayısıyla $M_{0,0} = S^4 \times S^3$ olur. Bütün gruplar serbesttir ve Künneth teoremi, $k = 0, 3, 4, 7$ için $H_k = \mathbb{Z}$, diğer $k$ değerleri için $0$ verir. Bu, $\mathbb{Z}/0 = \mathbb{Z}$ olduğundan, $h + j = 0$ ile @eq:exot-homology eşitliğidir. Aynı gruplar tam da bütün $M_{h,-h}$ manifoldlarında ortaya çıkar, başkasında çıkmaz.
:::

::: solution exr:exot-seven-values
$k = 2h - 1$ ile $k^2 - 1$ sayıları $0, 8, 24, 48, 80, 120, 168$ olur. Modulo $7$ bunlar şunlardır:
$$ 0, \ 1, \ 3, \ 6, \ 3, \ 1, \ 0 . $$
Dolayısıyla $M_{h,1-h}$, $h = 2, 3, 4, 5, 6$ için egzotiktir. $h = 1$ için $S^7$'dir. $h = 7$ için $\ell$ sayısı bir cevap vermez. @sec:exot-table kısmında $M_{7,-6}$'nın da egzotik olduğunu görürüz.
:::

::: solution exr:exot-chain-determinant
Determinant $d_m$ olsun. Matrisin köşegeninde $2$, köşegenin yanında $1$ vardır. Son satıra göre açın: $d_m = 2d_{m-1} - d_{m-2}$; burada $d_0 = 1$ ve $d_1 = 2$'dir. $m + 1$ dizisi bunu sağlar.

@prop:exot-e8-plumbing önermesinin ispatındaki gibi, $H^4(\partial W)$, matrisi $A$ borulama matrisi olan $J$'nin koçekirdeğidir. Dualite gereğince $H_3(\partial W) \cong \mathbb{Z}^m / A\mathbb{Z}^m$ olur ve bu, mertebesi $m + 1$ olan bir gruptur. Bu grup devirlidir. Çünkü $a_1, \dots, a_m$ tabanın sınıflarıysa, sütunlar $2a_1 + a_2 = 0$ ve $a_{i-1} + 2a_i + a_{i+1} = 0$ verir. Dolayısıyla $a_1$ her şeyi üretir. Böylece $H_3(\partial W) \cong \mathbb{Z}/(m+1)$ olur ve sınır, $m \geq 1$ için hiçbir zaman bir homoloji küresi değildir.
:::

::: solution exr:exot-standard-classes
$h(h-1)/2 \equiv 0$ (modulo $28$) olması, $56 = 8 \cdot 7$ sayısının $h(h - 1)$'i bölmesi demektir. $h$ ve $h - 1$ sayılarının ortak böleni yoktur. Dolayısıyla $8$ bunlardan birini böler, $7$ de bunlardan birini böler. Bu, modulo $56$ dört durum verir:

- $h \equiv 0$ (modulo $8$ ve modulo $7$): $h \equiv 0$;
- $h \equiv 1$ (modulo $8$ ve modulo $7$): $h \equiv 1$;
- $h \equiv 0$ (modulo $8$) ve $h \equiv 1$ (modulo $7$): $h \equiv 8$;
- $h \equiv 1$ (modulo $8$) ve $h \equiv 0$ (modulo $7$): $h \equiv 49$.

@thm:exot-eells-kuiper gereğince en küçük $h > 1$ değeri $8$'dir. Dolayısıyla $M_{8,-7}$, $S^7$'ye difeomorftur, oysa demet $M_{1,0}$'ın demetine izomorf değildir: burada $p_1 = \pm 30\iota$'dır.
:::

::: solution exr:exot-mirror-bundle
1. Eşlenik alma sıra farkıyla çarpımsaldır, $\overline{xy} = \bar{y}\bar{x}$, ama biz yalnızca $u$'nun eşleniğini alırız. $u \neq 0$ için $\bar{u} = |u|^2u^{-1}$ olur. Dolayısıyla $\bar{u}^{-h} = |u|^{-2h}u^h$ ve
$$ \frac{\bar{u}^{-h} \, v \, \bar{u}^{-j}}{|u|^{-h-j}} = \frac{u^h v u^j}{|u|^{h+j}} = v' . $$
Sol taraf, $M_{-h,-j}$ içindeki görüntünün ikinci koordinatıdır. Birincisi $\bar{u}/|u|^2 = \overline{u'}$'dür. Dolayısıyla dönüşüm ikinci haritada $(u', v') \mapsto (\overline{u'}, v')$ şeklindedir ve orada pürüzsüzdür. Kendi kendisinin tersidir. $\mathbb{R}^4$'ün eşlenik alma dönüşümü üç koordinatın işaretini değiştirir. Dolayısıyla $(u, v) \mapsto (\bar{u}, v)$ dönüşümü birinci haritanın, buna göre de bağlantılı manifoldun yönlendirmesini ters çevirir.
2. $v' = u^hvu^j/|u|^{h+j}$'nin eşleniği $\bar{u}^j\bar{v}\bar{u}^h/|u|^{h+j} = u^{-j}\bar{v}u^{-h}/|u|^{-h-j}$'dir. Dolayısıyla hedef $M_{-j,-h}$'dir ve dönüşüm ikinci haritada $(u', v') \mapsto (u', \overline{v'})$ şeklindedir. $S^3$ üzerinde $v \mapsto \bar{v}$ dönüşümünün derecesi $-1$'dir. Dolayısıyla yönlendirme yine ters çevrilir.
3. İki dönüşümü bileştirin. Önce $M_{h,j} \to M_{-h,-j}$ alınır, sonra $-h$ ve $-j$ sayılarıyla madde 2, $M_{-h,-j} \to M_{j,h}$ verir. Bileşke yönlendirmeyi korur ve $j = 1 - h$ için iddia budur. $k = h - j$ sayısı $-k$ olur ve $k^2 - 1$ değişmez. Bu, @thm:exot-milnor-invariant teoreminin 1. maddesiyle uyuşur.
:::

::: solution exr:exot-euler-number
Bütün $c_i$'ler gerçektir, dolayısıyla bütün çarpanlar birbiriyle ve $u$ ile değişmelidir.

1. Kesit $v' = u^h s(u) u^j/|u|^e = s(u)u^e/|u|^e$ şeklindedir. $u = u'/|u'|^2$ için $\bar{u} = (u')^{-1}$ olur, dolayısıyla $\bar{u} - c_i = (u')^{-1}(1 - c_iu')$ ve $u^e = |u'|^{-2e}(u')^e$ olur. Ayrıca $|u|^{-e} = |u'|^e$ ve $(1 + |u|^2)^{-e/2} = |u'|^e(1 + |u'|^2)^{-e/2}$ olur. $u'$ ve $|u'|$'nün bütün kuvvetleri sadeleşir ve
$$ v' = \frac{(1 - c_1u') \cdots (1 - c_eu')}{(1 + |u'|^2)^{e/2}} . $$
Bu, bütün $u'$ değerleri için pürüzsüzdür ve $u' = 0$ için $1$'dir.
2. $\mathbb{H}$ içinde bir çarpım yalnızca çarpanlardan biri $0$ ise $0$'dır. Dolayısıyla sıfırlar $u = c_1, \dots, c_e$'dir. $c_i$'deki türev $w \mapsto r\bar{w}$ dönüşümüdür; burada $r \neq 0$ bir gerçek sayıdır: $l \neq i$ olan bütün $c_i - c_l$'lerin çarpımının pozitif bir sayıya bölümü. $\mathbb{R}^4$'ün bir dönüşümü olarak determinantı $-r^4 < 0$'dır. Dolayısıyla bütün sıfırlar yozlaşmamıştır ve işaretleri $-1$'dir. $S^4$'ün yönlendirmesi $u$ koordinatının, lifin yönlendirmesi de $v$'nin yönlendirmesi ise @eq:oint-euler-zeros gereğince Euler sayısı $-e$'dir. $u \mapsto u/|u|^2$ dönüşümü $\mathbb{R}^4$'ün yönlendirmesini ters çevirir. Dolayısıyla $S^4$'ün $u'$ ile verilen yönlendirmesi için Euler sayısı $+(h + j)$'dir.
3. $e = -m < 0$ için $v = (u - c_1) \cdots (u - c_m)/(1 + |u|^2)^{m/2}$ alın. Aynı hesap, $u^{-1} = \overline{u'}$ ile, $v' = (1 - c_1\overline{u'}) \cdots (1 - c_m\overline{u'})/(1 + |u'|^2)^{m/2}$ verir. Sıfırlardaki türevler $w \mapsto rw$ dönüşümleridir ve determinantları $r^4 > 0$'dır. Dolayısıyla, önceki gibi $u$ ile verilen yönlendirme için Euler sayısı $m = -e$'dir. $e = 0$ için $v = 1$, $v' = 1$ kesitinin sıfırı yoktur.
:::

::: solution exr:exot-tree-boundary
*Parçalar.* $S(E_i)$, $i$ numaralı demetin birim küreler demeti olsun. Bu, $D^m \times S^{m-1}$'in iki kopyasının birleşimidir ve kesişimleri $S^{m-1} \times S^{m-1}$'dir. $m \geq 3$ için iki parça basit bağlantılıdır ve kesişim yol bağlantılıdır. Dolayısıyla $S(E_i)$ basit bağlantılıdır. Köşenin $d$ ayrıtı olsun ve $B_i$, $S(E_i)$'den $d$ diskin üzerindeki açık parçalar çıkarılınca kalan küme olsun. Bir diskin üzerindeki parça, diskin merkezinin üzerindeki life büzülür. Dolayısıyla $B_i$, homotopi farkıyla, $S(E_i)$'nin $d$ lifi çıkarılmış hâlidir. Bir lifin koboyutu $m \geq 3$'tür. @prop:trnv-complement önermesinin 2. maddesi gereğince $B_i$ basit bağlantılıdır.

*Birleşim.* $\partial W$ sınırı bütün $B_i$'lerin birleşimidir. Her ayrıt için iki parça, diskin sınırının üzerindeki küme boyunca yapıştırılır; bu küme $S^{m-1} \times S^{m-1}$'dir. Bu küme yol bağlantılıdır. Parçaları ağacın sırasına göre ekleyin. Her yeni parça, öncekilerin birleşimiyle böyle tek bir kümede kesişir. @thm:svk-van-kampen gereğince, yakalar kullanılarak, her adım basit bağlantılı bir uzay verir.

*$m = 2$ durumu.* $D^2 \times S^1$ parçaları basit bağlantılı değildir. Bir lifin koboyutu yalnızca $2$'dir. $TS^2$ taşıyan bir tek köşe için sınır, $S^2$'ye teğet bütün birim vektörlerin kümesidir. Bu, $SO(3)$'tür ve temel grubunun iki elemanı vardır (@thm:lgp-su2-so3).
:::

::: solution exr:exot-times-line
$\Sigma$, $S^7$'ye homeomorftur, dolayısıyla çarpımlar homeomorftur. $F \colon \Sigma \times \mathbb{R} \to S^7 \times \mathbb{R}$ bir difeomorfizma olsun.

*Parça.* $\Sigma_0 = F(\Sigma \times 0)$ kümesi kompakttır. $a$'yı, bu küme $S^7 \times (-a, a)$ içinde kalacak şekilde seçin. $\Sigma_0$'ın tümleyeninin iki bileşeni $F(\Sigma \times (0, \infty))$ ve $F(\Sigma \times (-\infty, 0))$'dır. $S^7 \times [a, \infty)$ ve $S^7 \times (-\infty, -a]$ bağlantılı kümeleri $\Sigma_0$ ile kesişmez. Dolayısıyla her biri bir bileşenin içindedir. Her ikisi aynı bileşende olsaydı, diğer bileşenin kapanışı $S^7 \times [-a, a]$'nın kapalı bir alt kümesi olur ve kompakt olurdu. Ama $\Sigma \times [0, \infty)$ kompakt değildir. $\mathbb{R}$'de bir işaret değişikliğinden sonra $S^7 \times [a, \infty) \subset F(\Sigma \times (0, \infty))$ olsun. Şunları tanımlayalım:
$$ U = F(\Sigma \times [0, \infty)) , \qquad W = U \cap \bigl( S^7 \times (-\infty, a] \bigr) . $$
$W$, $S^7 \times [-a, a]$'nın kapalı bir alt kümesidir. Dolayısıyla sınırı $\Sigma_0 \sqcup (S^7 \times a)$ olan kompakt bir manifolddur.

*Bu bir h-kobordizmdir.* $U$, $W$ ile $S^7 \times [a, \infty)$'un birleşimidir. İkinci parçayı $S^7 \times a$'ya itin. Dolayısıyla $W$, $U$'nun bir deformasyon retraktıdır. $\Sigma_0 \to U$ içermesi bir homotopi denkliğidir, $\Sigma_0 \to W$ de öyledir. Böylece $W$ basit bağlantılıdır ve $H_*(W, \Sigma_0) = 0$ olur. @prop:hcob-homology-form gereğince $W$ bir h-kobordizmdir.

*Son.* @cor:hcob-diffeomorphic sonucunun 1. maddesi gereğince $\Sigma \cong \Sigma_0 \cong S^7$ olur. Bu bir çelişkidir.
:::

::: solution exr:exot-codimension-one
*1'den 3'e.* $S^n$, $S^{n+1}$'in ekvatorudur.

*3'ten 2'ye.* $\Sigma \subset S^{n+1}$ altmanifold olsun. @exr:hcob-schoenflies çözümündeki ilk iki adım yalnızca hiperyüzeyin basit bağlantılı olmasını kullanır. Dolayısıyla $\Sigma$, $S^{n+1}$'i iki parçaya ayırır ve bunların $P$ ve $P'$ kapanışları, sınırı $\Sigma$ olan kompakt ve basit bağlantılı manifoldlardır. Üçüncü adım yalnızca hiperyüzeyin homolojisinin $S^n$'nin homolojisi olmasını kullanır. Dolayısıyla $P$'nin homolojisi bir noktanın homolojisidir.

*2'den 1'e.* $\Sigma = \partial P$ olsun. O zaman $P$'nin boyutu $n + 1 \geq 6$'dır ve $P$ ile $\partial P$ basit bağlantılıdır. @thm:hcob-disc gereğince $P \cong D^{n+1}$ olur. Dolayısıyla $\Sigma \cong S^n$.

$\mathbb{R}^{n+1}$ içindeki bir hiperyüzey, $S^{n+1} = \mathbb{R}^{n+1} \cup \{\infty\}$ içinde de bir hiperyüzeydir. Dolayısıyla hiçbir egzotik küre böyle bir hiperyüzey değildir.
:::

::: solution exr:exot-other-functions
1. $h + j = -1$ ile @eq:exot-gluing gereğince $u' = u/|u|^2$ ve $v' = |u| \, u^hvu^j$ olur. Dolayısıyla
$$ u'' = v'u' = \frac{u^h v u^{j+1}}{|u|} = \frac{u^h v u^{-h}}{|u|} . $$
Böylece $\operatorname{Re}(u'') = \operatorname{Re}(v)/|u|$ ve $|u''| = 1/|u|$ olur. @eq:exot-function-second eşitliğindeki gibi $f = \operatorname{Re}(u'')/\sqrt{1 + |u''|^2}$ olur. $(u', v') \mapsto (v'u', v')$ dönüşümü, tersi $(u'', v') \mapsto ((v')^{-1}u'', v')$ olan, $\mathbb{H} \times S^3$'ün bir difeomorfizmasıdır. Dolayısıyla $f$ ikinci haritada pürüzsüzdür. @eq:exot-no-critical gereğince orada kritik noktası yoktur. Birinci haritada fonksiyon @thm:exot-topological-sphere teoremindekiyle aynıdır. Dolayısıyla kritik noktalar, değeri $1$ ve indeksi $7$ olan $(0, 1)$ ile değeri $-1$ ve indeksi $0$ olan $(0, -1)$'dir.
2. @eq:exot-gluing eşitliğini $u$ ve $v$ için çözün. $u = u'/|u'|^2$ ve şunu buluruz:
$$ v = |u|^{h+j}u^{-h}v'u^{-j} = \frac{(u')^{-h}v'(u')^{-j}}{|u'|^{-h-j}} . $$
Dolayısıyla iki haritanın adlarını değiş tokuş edersek $M_{h,j}$, $M_{-h,-j}$ olur. $h + j = 1$ için yeni sayıların toplamı $-1$'dir ve $g$, madde 1'deki fonksiyondur. Kritik noktaları $u' = 0$, $v' = \pm 1$'dir. Bunlar yozlaşmamıştır ve indeksleri $7$ ve $0$'dır. $S^7 = M_{1,0}$ üzerinde bu fonksiyon $\operatorname{Re}(a)$'dır, $f$ ise $\operatorname{Re}(b)$'dir.
:::

::: solution exr:exot-e8-minors
1. $q$ köşeli kolun ucundan başlayın, ortadaki köşeye gidin, sonra iki köşeli kol boyunca ilerleyin. Bu, $q + 3$ köşeli bir zincirdir ve ortadaki köşenin numarası $q + 1$'dir. Tek başına duran köşe sonuncudur. @exr:exot-chain-determinant gereğince ilk $q + 3$ minör $2, 3, \dots, q + 4$'tür. Sonuncusu için son satıra göre açın; bu satırın $q + 1$ sütunundaki elemanı $1$, sonundaki elemanı $2$'dir:
$$ \det A_q = 2(q + 4) - \det C . $$
Burada $C$, zincirin $q + 1$ numaralı köşesi çıkarılınca kalan matrisidir. Bu, $q$ ve $2$ köşeli iki zincire ayrılır. Dolayısıyla $\det C = 3(q + 1)$ ve $\det A_q = 2q + 8 - 3q - 3 = 5 - q$ olur.
2. $q = 4$ için minörler $2, 3, 4, 5, 6, 7, 8, 1$'dir. Hepsi pozitiftir, dolayısıyla asal minörler ölçütü gereğince matris pozitif tanımlıdır ve imza $8$'dir.
3. $q = 6$ için on köşe vardır. Minörler $2, 3, \dots, 10, -1$'dir. İlk dokuzu, formun $9$ boyutlu bir alt uzay üzerinde pozitif tanımlı olduğunu gösterir. Determinant negatiftir, dolayısıyla bir negatif yön vardır. İmza $9 - 1 = 8$'dir. Determinant $-1$'dir, dolayısıyla @prop:exot-e8-plumbing önermesinin ispatı burada da yürür: $\Sigma$ sınırı bir homotopi küresidir, $p_1 = 0$ ve $\ell = -8 \equiv 6$ olur. Ayrıca $28\mu(\Sigma) = -4 \cdot 8/32 = -1$ olur; bu, $\Sigma_E$'nin sayısıdır. @thm:exot-eells-kuiper gereğince, yönlendirme korunarak, $\Sigma \cong \Sigma_E$ olur.
:::

::: solution exr:exot-seven-classes
1. $r = 0, 1, \dots, 6$ için $\Sigma_r$, $M_{2,-1}$'in $r$ kopyasının bağlantılı toplamı olsun; burada $\Sigma_0 = S^7$'dir. @thm:exot-milnor-invariant gereğince $\mathbb{Z}/7$ içinde $\ell(\Sigma_r) = r$ olur. Dolayısıyla yedi sayı farklıdır ve bunların ikisi arasında yönlendirmeyi koruyan hiçbir difeomorfizma yoktur.
2. $\Sigma_0, \Sigma_1, \Sigma_2, \Sigma_3$'ü alın. $\Sigma_r$ ile $\Sigma_s$ arasında bir difeomorfizma, $r \equiv s$ ya da $r \equiv -s$ (modulo $7$) verir. $0$ ile $3$ arasındaki farklı $r$ ve $s$ için bu olanaksızdır, çünkü $0 < r + s < 7$'dir. Dördü de homotopi küresidir, dolayısıyla @thm:hcob-poincare gereğince $S^7$'ye homeomorftur. Atlaslarını homeomorfizmalarla $S^7$'ye taşıyın.
:::

::: solution exr:exot-minus-point
$f \colon D^n \to \Sigma$, $f(\mathbf{0}) = p$ olan bir gömme olsun. $1$'in yakınında özdeşlik olan bir $\alpha \colon (0, 1] \to (\frac12, 1]$ difeomorfizması seçin. $0 < \rho \leq 1$ için $f(\rho u) \mapsto f(\alpha(\rho)u)$ olan ve $f(D^n)$'nin dışında özdeşlik olan dönüşüm, $\Sigma \setminus \{p\}$'den $\Sigma \setminus f(\frac12D^n)$'ye bir difeomorfizmadır. İkinci küme, $\Sigma \setminus f(\frac12 \operatorname{int} D^n)$ kompakt manifoldunun içidir. @thm:hcob-poincare teoreminin 1. maddesi gereğince bu manifold $D^n$'ye difeomorftur. Bir difeomorfizma içi içe gönderir. Dolayısıyla $\Sigma \setminus \{p\} \cong \operatorname{int} D^n \cong \mathbb{R}^n$.

Egzotik olan yalnızca $p$ noktasının eklenme biçimidir. $p$'nin çevresindeki bir harita, $\mathbb{R}^7$ üzerindeki hangi fonksiyonların sonsuzda pürüzsüz olduğunu söyler. $S^7$ için bunlar, $x/|x|^2$ cinsinden pürüzsüz olan fonksiyonlardır. Bir egzotik küre için bunlar başka fonksiyonlardır ve $\mathbb{R}^7$'nin hiçbir difeomorfizması bir türü öbürüne dönüştürmez.
:::

::: solution exr:exot-mapping-class
1. @prop:exot-twisted önermesinin 1. maddesi gereğince $\Sigma_\varphi$, $S^7$'ye homeomorftur, dolayısıyla yönlendirilmiş bir homotopi küresidir. $\varphi_0$ ve $\varphi_1$ izotop olsun. @prop:tubn-isotopic-gluing önermesinin 1. maddesi gereğince $\Sigma_{\varphi_0}$'dan $\Sigma_{\varphi_1}$'e, birinci disk üzerinde özdeşlik olan bir difeomorfizma vardır. Dolayısıyla bu difeomorfizma yönlendirmeyi korur.
2. $r$, $D^7$'nin bir yansıması olsun. $f$, önce $r$, sonra ikinci diskin $\Sigma_\varphi$ içine içermesi uygulanarak elde edilen dönüşüm olsun. İkinci diskin yönlendirmesi $-D^7$'nin yönlendirmesidir, dolayısıyla $f$ yönlendirmeyi korur. $g$, önce $r$, sonra birinci diskin $\Sigma_\psi$ içine içermesi uygulanarak elde edilen dönüşüm olsun. Bu, yönlendirmeyi ters çevirir. $\Sigma_\varphi \# \Sigma_\psi$'yi $f$ ve $g$ ile hesaplarız. Geriye $\Sigma_\varphi$'nin birinci diski ve $\Sigma_\psi$'nin ikinci diski kalır. Birinci diskin bir $x$ sınır noktası, $\Sigma_\varphi$'nin ikinci diskinin $\varphi(x)$ noktasıdır; bu da $f(r\varphi(x))$'tir. $g \circ f^{-1}$ yapıştırma dönüşümü onu $g(r\varphi(x))$'e, yani $\Sigma_\psi$'nin birinci diskinin $\varphi(x)$ noktasına gönderir. Bu, ikinci diskin $\psi(\varphi(x))$ noktasıdır. Dolayısıyla sonuç $D^7 \cup_{\psi\varphi} (-D^7) = \Sigma_{\psi\varphi}$ olur. $\Theta_7$ değişmeli olduğundan, $[\Sigma_{\psi\varphi}] = [\Sigma_\varphi] + [\Sigma_\psi]$ eşitliği dönüşümün bir homomorfizma olduğunu gösterir.
3. @prop:exot-twisted önermesinin 3. maddesi gereğince dönüşüm örtendir. Bu önermenin 2. maddesi ve @thm:exot-group teoreminin 3. maddesi gereğince çekirdek, $D^7$'nin bir difeomorfizmasına genişleyen bütün $\varphi$'lerin sınıflarından oluşur. Dolayısıyla $\Theta_7$, $S^6$'nın yönlendirmeyi koruyan bütün difeomorfizmalarının grubunun, $D^7$'ye genişleyenlere bölümüdür.
:::

::: solution exr:exot-brieskorn
Bu, Brieskorn'un bir teoremidir [@brieskorn1966]. İlk adımı gösterir, iki olguyu kaynak vererek aktarır ve sayımı yaparız.

*Halka bir manifolddur.* $f = \sum z_i^{a_i}$ olsun. $f$'nin gradyanının elemanları $a_iz_i^{a_i - 1}$'dir, dolayısıyla $0$, orijinin dışında $f$'nin bir regüler değeridir. $m$, $a_i$'lerin en küçük ortak katı olsun. $t > 0$ için $z_i \mapsto t^{m/a_i}z_i$ dönüşümü $f$'yi $t^m$ ile çarpar. Dolayısıyla $f = 0$ kümesini kendisine gönderir. Norm $t$ ile büyür ve türevi $0$ değildir. Dolayısıyla $|z| = 1$ küresi $f = 0$ ile transversal kesişir ve halka, boyutu $7$ olan kapalı bir manifolddur.

*İki olgu.* Küçük $\delta \neq 0$ için $F = \{ f = \delta, |z| \leq 1 \}$ kümesi kompakt, paralelleştirilebilir, 3-bağlantılı bir 8-manifolddur ve sınırı halkaya difeomorftur. Brieskorn, bu üsler için halkanın bir homotopi küresi olduğunu gösterir. İmzayı da hesaplar: ortak bir işaret farkıyla $\sigma(F) = n_+ - n_-$ olur. Burada $n_+$, $0 < i_l < a_l$ olan ve $s = \sum i_l/a_l$ toplamı modulo $2$ olarak $0$ ile $1$ arasında bulunan bütün $(i_1, \dots, i_5)$'lerin sayısıdır; $n_-$ ise $s$'nin modulo $2$ olarak $1$ ile $2$ arasında bulunduğu beşlilerin sayısıdır.

*Sayım.* $a = (6r - 1, 3, 2, 2, 2)$ olsun. O zaman $s = \frac32 + \frac{i}{3} + x$ olur; burada $i \in \{1, 2\}$ ve $x = \frac{l}{6r - 1}$, $0 < l < 6r - 1$'dir. $i = 1$ için $s$ sayısı modulo $2$ olarak $0$ ile $1$ arasındadır ancak ve ancak $x > \frac16$ ise. Bu, $l \geq r$ demektir ve böyle $5r - 1$ tane $l$ vardır. $i = 2$ için koşul $x < \frac56$'dır ve $x \mapsto 1 - x$ ile yine $5r - 1$ buluruz. Dolayısıyla $n_+ = 10r - 2$ olur. $2(6r - 2)$ terim vardır ve $n_- = 2r - 2$ olur. Böylece $\sigma(F) = \pm 8r$.

*Sınıf.* $F$ paralelleştirilebilirdir, dolayısıyla $p_1 = 0$ olur. @eq:exot-eells-kuiper gereğince $28\mu = \mp 4 \cdot 8r/32 = \mp r$ olur. $r = 1, \dots, 28$ için bunlar modulo $28$ bütün sayılardır. @thm:exot-eells-kuiper gereğince halkalar $\Theta_7$'nin bütün elemanlarını temsil eder. $r = 28$ için standart küreyi elde ederiz.
:::

::: solution exr:exot-gromoll-meyer
Bu, Gromoll ve Meyer'in bir teoremidir [@gromollmeyer1974]. Bölümün bir manifold olduğunu gösterir, gerisini betimleriz.

*Etki serbesttir.* $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ olsun. O zaman $q \cdot A = \begin{pmatrix} qa\bar{q} & qb \\ qc\bar{q} & qd \end{pmatrix}$ olur. $A$'nın sütunlarının uzunluğu $1$'dir, dolayısıyla $b$ ve $d$'nin ikisi birden $0$ değildir. $q \cdot A = A$ ise $qb = b$ ve $qd = d$, dolayısıyla $q = 1$ olur. $S^3$ grubu kompakttır. Dolayısıyla $\Sigma$ bölümü, boyutu $\dim Sp(2) - 3 = 10 - 3 = 7$ olan pürüzsüz bir manifolddur.

*Eğrilik.* $Sp(2)$, her iki yandan değişmez bir metriği olan kompakt bir gruptur. Kesit eğriliği, ortonormal $X$ ve $Y$ için $\frac14|[X, Y]|^2 \geq 0$'dır. $S^3$ grubu izometrilerle etki eder. Dolayısıyla bölümün, izdüşümün yörüngelere dik vektörlerin uzunluklarını koruduğu bir metriği vardır. O'Neill'in bir formülü gereğince bölümün eğriliği en az yukarıda karşılık gelen düzlemin eğriliği kadardır. Dolayısıyla hiçbir yerde negatif değildir.

*Hangi manifold?* Makalede $\Sigma$, Milnor'un $S^4$ üzerindeki, $\ell$ sayısı $0$ olmayan demetlerinden biriyle özdeşleştirilir. O zaman @thm:exot-seven-spheres egzotik olduğunu gösterir. Bu kısmı ispatlamıyoruz.
:::

::: solution exr:exot-boundary-orders
$4 \cdot 25 - 1 = 99$ olduğundan `BoundaryOrders(25)` çağrısını yaparız. Listenin $24$ elemanı vardır. İlk dokuzu @sec:exot-computing kısmındaki tablodadır. Diğerlerinden bazıları şunlardır:

| $k$ | boyut | $bP_{4k}$'nin mertebesi | basamak sayısı |
| --- | ------- | ------------------------------------ | ----- |
| 11 | 43 | 341653284209033216 | 18 |
| 12 | 47 | 8316321134799694594048 | 22 |
| 13 | 51 | 740764429532373450752 | 21 |
| 24 | 95 | 55552840215877228416487781563639526990270253279022678016 | 56 |
| 25 | 99 | 6275595633711632555934157060425864943527467403792351232 | 55 |

Dolayısıyla $99$ boyutundaki mertebenin $55$ basamağı vardır. Mertebeler $k$ ile birlikte artmaz: $95$ boyutundaki mertebe daha büyüktür.

*Bir asal.* Mertebeyi $2^{2k-2} \cdot (2^{2k-1} - 1) \cdot c$ olarak yazın; burada $c$ paydır. $2^{2k-1} - 1$ çarpanı tektir ve $1$'den büyüktür. Dolayısıyla mertebe, $2$'nin bir kuvveti ile bir asalın çarpımıdır ancak ve ancak $2^{2k-1} - 1$ bir asal ve $c$, $2$'nin bir kuvveti ise. $2k - 1 \leq 49$ için $2^{2k-1} - 1$ sayısı ancak ve ancak $2k - 1 = 3, 5, 7, 13, 17, 19, 31$ ise, yani $k = 2, 3, 4, 7, 9, 10, 16$ ise asaldır. Bu $k$ değerleri için paylar şunlardır:
$$ 1, \ 2, \ 1, \ 2, \ 87734, \ 174611, \ 7709321041217 . $$
Son üçü $2$'nin kuvveti değildir. Dolayısıyla cevap $k = 2, 3, 4, 7$'dir ve mertebeler $4 \cdot 7$, $32 \cdot 31$, $64 \cdot 127$ ve $8192 \cdot 8191$'dir. Program, her mertebeyi içindeki $2$ kuvvetine bölüp kalanını `ProbablyPrime` ile test ettiğinde aynı listeyi bulur. Asal olmayan bir sayı için bu test yalnızca küçük bir olasılıkla yanılabilir.
:::

::: solution exr:exot-lean-values
$(k^2 - 1) \bmod 7$ sayısı yalnızca $k \bmod 7$'ye bağlıdır. Dolayısıyla sonsuz küme, yedi kalanın listesine iner. `omega` taktiği bunlardan birinin ortaya çıktığını ispatlar, `simp` de her durumu hesaplar.

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (_hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  have h : k % 7 = 0 ∨ k % 7 = 1 ∨ k % 7 = 2 ∨ k % 7 = 3 ∨
      k % 7 = 4 ∨ k % 7 = 5 ∨ k % 7 = 6 := by omega
  rcases h with h | h | h | h | h | h | h <;>
    simp [pow_two, Int.sub_emod, Int.mul_emod, h]

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  intro r hr
  simp only [Finset.mem_insert, Finset.mem_singleton] at hr
  rcases hr with rfl | rfl | rfl | rfl
  · exact ⟨1, ⟨0, by norm_num⟩, by norm_num⟩
  · exact ⟨3, ⟨1, by norm_num⟩, by norm_num⟩
  · exact ⟨5, ⟨2, by norm_num⟩, by norm_num⟩
  · exact ⟨7, ⟨3, by norm_num⟩, by norm_num⟩

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  omega

#check @CartanMatrix.E₈_det
```

$k$'nin tek olduğu varsayımı kullanılmaz, bu yüzden adı `_` işaretiyle başlar. Bu bir rastlantı değildir: $k$ ve $k + 7$'nin modulo $7$ kalanları aynıdır ve bunlardan biri tektir. İkinci teorem, $k = 1, 3, 5, 7$ için dört değerin hepsinin ortaya çıktığını gösterir. Üçüncüsü $p_2 = 45 \cdot 8/7$'nin bir tam sayı olmadığını söyler. Bu, borulama için son adımdır.

Borulama matrisinin determinantı da Mathlib'de vardır. `#check @CartanMatrix.E₈_det` satırı bir teorem yazdırır: $E_8$'in Cartan matrisinin determinantı $1$'dir. O matriste her ayrıt için bizim $1$'imizin yerinde $-1$ vardır. Ağacın köşelerini iki renkle, her ayrıtta her iki renk de bulunacak şekilde boyayın. Bir rengin bütün satırlarının ve sütunlarının işaretini değiştirin. O zaman her ayrıt elemanının işareti bir kez değişir, köşegen aynı kalır ve determinant aynıdır.
:::

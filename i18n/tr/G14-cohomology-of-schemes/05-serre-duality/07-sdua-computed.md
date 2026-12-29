---
title: "Dualleyici demetin hesabı"
source: content/G14-cohomology-of-schemes/05-serre-duality/07-sdua-computed.md
source_hash: "fc295f5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koszul kompleksi ve duali

$X$'i bir düzenli dizi kestiğinde $\omega^\circ_X = \mathcal{E}xt^r(\mathcal{O}_X, \omega_P)$ formülü açık hâle gelir. $f_1, \dots, f_r$ bir $A$ halkasının elemanları ve $B = A/(f_1, \dots, f_r)$ olsun. $r = 2$ için Koszul kompleksi ve onun $N$ değerli duali şunlardır:
$$ A \xrightarrow{(-f_2, f_1)} A^2 \xrightarrow{(f_1, f_2)} A , \qquad N \xrightarrow{(f_1, f_2)} N^2 \xrightarrow{(-f_2, f_1)} N . $$ {#eq:sdua-koszul-two}
Soldaki son koçekirdek $B$, sağdaki son koçekirdek $N/(f_1, f_2)N$'dir (@fig:sdua-koszul). Demek ki $\operatorname{Ext}^2_A(B, N)$, $N/IN$'dir. Ama bu izomorfizma $f_1, f_2$ seçimine bağlıdır. Nasıl bağlı olduğunu sıradaki lemma söyler.

::: figure fig:sdua-koszul {fig=g14-sdua-koszul width=0.95}
Ortasında $e_1, e_2$ tabanı bulunan, $f_1, f_2$'nin Koszul kompleksi ve onun $N$ değerli duali. İki kompleksin biçimi aynıdır, ama ters yönlerde okunurlar. Ortadan geçen her yolun, işareti öteki olan bir eşi vardır.
:::

::: lemma lem:sdua-conormal (Ext ve konormal modül) {lean="none: not in Mathlib at the pinned version"}
$A$ bir Noether halkası, $f_1, \dots, f_r \in A$ elemanlarının $K(f)$ Koszul kompleksi pozitif derecelerde tam, $I = (f_1, \dots, f_r)$ ve $B = A/I$ olsun.

1. $I/I^2$ $B$-modülü, tabanı $\bar f_1, \dots, \bar f_r$ olan bir serbest modüldür.
2. Her $N$ $A$-modülü için şu izomorfizma vardır:
$$ \operatorname{Ext}^r_A(B, N) \cong \operatorname{Hom}_B\bigl(\Lambda^r(I/I^2), N/IN\bigr) . $$ {#eq:sdua-conormal}
$u : K_r(f) = Ae_{1 \cdots r} \to N$'nin sınıfını, $IN$ modülünde $\bar f_1 \wedge \cdots \wedge \bar f_r \mapsto u(e_{1 \cdots r})$ olan homomorfizmaya gönderir. Yalnızca $I$'ya bağlıdır, $f_1, \dots, f_r$ üreteçlerine bağlı değildir. $i > r$ için $\operatorname{Ext}^i_A(B, N) = 0$'dır.
:::

::: proof

1. $\bar f_i$'ler $I/I^2$'yi üretir. $\sum_i a_if_i \in I^2$ olsun. O zaman $b_i \in I$ ile $\sum_i a_if_i = \sum_i b_if_i$'dir. Demek ki $(a_i - b_i)_i$, $K_1(f)$'de bir çevrimdir ve $K_2(f)$'nin bir elemanının görüntüsüdür. $K_2(f) \to K_1(f)$ matrisinin elemanları $0$ ya da $\pm f_j$'dir, dolayısıyla $a_i - b_i \in I$ ve $a_i \in I$'dır.
2. $K(f)$ kompleksi, $B$'nin uzunluğu $r$ olan bir serbest çözülümüdür, dolayısıyla $\operatorname{Ext}^i_A(B, N)$, $\operatorname{Hom}_A(K(f), N)$'nin kohomolojisidir. $i > r$ için bu $0$'dır. @eq:exto-koszul-d gereğince diferansiyel $e_{1 \cdots r}$'yi, taban elemanlarının $\pm f_j$ katsayılı bir toplamına gönderir. Demek ki $\operatorname{Hom}(K_{r-1}(f), N)$'nin $\operatorname{Hom}(K_r(f), N) = N$'deki görüntüsü $IN$'dir. 1. maddeyle birlikte bu, izomorfizmayı verir. Şimdi $g_1, \dots, g_r$, $I$'nın aynı özelliği taşıyan başka üreteçleri ve $g_j = \sum_l c_{jl}f_l$ olsun. $e'_j \mapsto \sum_l c_{jl}e_l$ olan $K_1(g) \to K_1(f)$ dönüşümü ve onun dış kuvvetleri, $B$'nin özdeşliği üzerinde bir $K(g) \to K(f)$ kompleks morfizması oluşturur. $r$ derecesinde $e'_{1 \cdots r}$'yi $\det(c)e_{1 \cdots r}$'ye gönderir (@prop:talg-det-top). Demek ki $u$'nun sınıfı $g$ için, $u'(e'_{1 \cdots r}) = \det(c)u(e_{1 \cdots r})$ olan $u'$ ile verilir. $\Lambda^r(I/I^2)$'de $\bar g_1 \wedge \cdots \wedge \bar g_r = \det(\bar c)\bar f_1 \wedge \cdots \wedge \bar f_r$'dir. Demek ki $u$ ile $u'$ aynı homomorfizmayı tanımlar.
:::

## Yerel tam kesişimler

$P = \mathbb{P}^N_k$'nin, ideal demeti $\mathcal{I}$ olan kapalı bir $X$ alt şemasında her $x \in X$ için $\mathcal{I}_x \subset \mathcal{O}_{P, x}$ ideali, uzunluğu $r$ olan bir düzenli diziyle üretiliyorsa $X$'e koboyutu $r$ olan bir **yerel tam kesişim** (local complete intersection) denir.

::: theorem thm:sdua-local-complete-intersection (Bir yerel tam kesişimin dualleyici demeti) {lean="none: not in Mathlib at the pinned version"}
$k$ bir cisim ve $X$, $P = \mathbb{P}^N_k$'nin, koboyutu $r$ olan bir yerel tam kesişim olan boş olmayan bir kapalı alt şeması olsun; ideal demeti $\mathcal{I}$ olsun. O zaman $X$ Cohen-Macaulay'dir, bütün bileşenlerinin boyutu $N - r$'dir, $\mathcal{I}/\mathcal{I}^2$ demeti $X$ üzerinde rankı $r$ olan yerel serbest bir demettir ve
$$ \omega^\circ_X \cong \det(\mathcal{I}/\mathcal{I}^2)^\vee \otimes \omega_P|_X . $$ {#eq:sdua-lci}
Özel olarak $\omega^\circ_X$ tersinirdir ve $X$ üzerinde dualite bütün derecelerde geçerlidir.
:::

::: proof
$X$'in kapalı bir $x$ noktasında $\mathcal{O}_{X, x}$ halkası, boyutu $N$ olan bir düzenli yerel halkanın, uzunluğu $r$ olan bir düzenli diziye göre bölüm halkasıdır. Demek ki @prop:sdua-cm-rules gereğince boyutu $N - r$ olan bir Cohen-Macaulay halkasıdır. @thm:sdua-duality teoreminin ispatındaki gibi bu, ilk iki iddiayı, dolayısıyla $\omega^\circ_X = \mathcal{E}xt^r(\mathcal{O}_X, \omega_P)$ eşitliğini ve bütün derecelerde dualiteyi verir.

$x \in X$ olsun. $x$'in $P$'de öyle bir $U = \operatorname{Spec} A$ afin açık komşuluğu ve öyle $f_1, \dots, f_r \in \mathcal{I}(U)$ elemanları vardır ki filizleri, $\mathcal{I}_x$'i üreten bir düzenli dizidir. $K(f)$'nin homoloji modülleri sonlu üreteçlidir ve pozitif derecelerde $x$'teki sapları @thm:exto-koszul-regular gereğince $0$'dır. Demek ki $U$'yu küçülttükten sonra $K(f)$ pozitif derecelerde tamdır ve $f_1, \dots, f_r$, $I = \mathcal{I}(U)$'yu üretir. $N = \omega_P(U)$ olsun. @prop:sdua-ext-affine gereğince $\omega^\circ_X$ demeti $X \cap U$ üzerinde $\operatorname{Ext}^r_A(A/I, N)$'ye aittir. @lem:sdua-conormal gereğince bu $\operatorname{Hom}(\Lambda^r(I/I^2), N/IN)$'dir ve $I/I^2$, rankı $r$ olan bir serbest modüldür. İzomorfizma $f_i$'lere bağlı değildir ve daha küçük açık kümelerle uyumludur. Demek ki yerel izomorfizmalar @eq:sdua-lci izomorfizmasına yapışır.
:::

::: example ex:sdua-complete-intersection (Tam kesişimler)
$X \subset \mathbb{P}^N_k$, $f_1, \dots, f_r$ formlarıyla verilen, tipi $(d_1, \dots, d_r)$ olan bir tam kesişim olsun. Boyut $r$ kadar düştüğü için $X$'in her noktasında yerel denklemler bir düzenli dizidir. $f_j$'lerin sınıfları $\mathcal{I}/\mathcal{I}^2 \cong \bigoplus_j \mathcal{O}_X(-d_j)$'yi verir. Demek ki
$$ \omega^\circ_X \cong \mathcal{O}_X(d_1 + \cdots + d_r - N - 1) . $$ {#eq:sdua-complete-intersection}
$r = 1$ için bu, @eq:sdua-hypersurface izomorfizmasıdır. $\mathbb{P}^3$'teki iki kuadrik için $\omega^\circ_X \cong \mathcal{O}_X$'i, dualite de $h^1(\mathcal{O}_X) = h^0(\mathcal{O}_X) = 1$'i verir.

Bir $C$ burulmuş kübiğinin tam kesişim olmadığını (@ex:cpsp-twisted-cubic) yeniden, bu kez dereceyi kullanmadan buluruz. Burada $C \cong \mathbb{P}^1$'dir ve onun üzerinde $\mathcal{O}_C(1) = \mathcal{O}(3)$'tür. $C$ bir tam kesişim olsaydı $\omega_C = \mathcal{O}(-2)$ bir $\mathcal{O}(3e)$ olurdu. Ama $3$, $-2$'yi bölmez. $\omega^\circ_C = \omega_C$ olduğunu kullandık; bu, sıradaki sonucumuzdur.
:::

::: corollary cor:sdua-smooth (Pürüzsüz şemalar) {lean="none: not in Mathlib at the pinned version"}
$X$, $P = \mathbb{P}^N_k$'nin, $k$ üzerinde göreli boyutu $n$ olan pürüzsüz ve boş olmayan bir kapalı alt şeması, ideal demeti $\mathcal{I}$ olsun. O zaman $X$, koboyutu $r = N - n$ olan bir yerel tam kesişimdir,
$$ 0 \to \mathcal{I}/\mathcal{I}^2 \to \Omega_P|_X \to \Omega_X \to 0 $$ {#eq:sdua-conormal-sequence}
dizisi tamdır ve $\omega^\circ_X \cong \omega_X$'tir. Demek ki sonlu ranklı her $\mathcal{E}$ yerel serbest demeti ve bütün $i$'ler için bir $H^i(X, \mathcal{E}^\vee \otimes \omega_X) \cong H^{n-i}(X, \mathcal{E})^\vee$ izomorfizması vardır.
:::

::: proof
@prop:smo-sheaf-rules gereğince dizi, belki sol ucu dışında, tamdır. $\Omega_P|_X$ ve $\Omega_X$ demetleri, rankları $N$ ve $n$ olan yerel serbest demetlerdir (@prop:smo-locally-free). Demek ki $\Omega_P|_X \to \Omega_X$'in $\mathcal{M}$ çekirdeği, rankı $r$ olan yerel serbest bir demettir ve $\mathcal{I}/\mathcal{I}^2 \to \mathcal{M}$ örtendir.

$x$, $X$'in kapalı bir noktası olsun. $df_1, \dots, df_r$, $\mathcal{M}_x$'in bir tabanı olacak biçimde $f_1, \dots, f_r \in \mathcal{I}_x$ seçin. $Z$, $x$'in $P$'deki küçük bir komşuluğunun $f_1 = \cdots = f_r = 0$ kapalı alt şeması olsun. Demek ki $x$'in yakınında $X \subseteq Z$'dir. $\mathcal{M}$ yerel olarak bir direkt toplanan olduğundan $df_i$'ler, $\Omega_P$'nin $x$'teki lifinde doğrusal bağımsızdır. Demek ki $\Omega_Z$'nin $x$'teki lifinin boyutu $N - r = n$'dir. @prop:hsam-parameters-exist gereğince $\dim\mathcal{O}_{Z, x} \geq N - r = n$'dir. Bu nedenle @thm:smo-regular teoreminde eşitlik geçerlidir ve $Z$, $x$'te göreli boyutu $n$ olan pürüzsüz bir şemadır. Demek ki $\mathcal{O}_{Z, x}$, boyutu $n$ olan bir düzenli halkadır, dolayısıyla bir tamlık bölgesidir. $\mathcal{O}_{X, x}$ halkası onun bir bölüm halkasıdır ve $X$ için @thm:smo-regular gereğince onun da boyutu $n$'dir. Bir tamlık bölgesinin $0$'dan farklı bir ideale göre bölüm halkasının boyutu daha küçüktür. Demek ki $\mathcal{O}_{X, x} = \mathcal{O}_{Z, x}$ ve $\mathcal{I}_x = (f_1, \dots, f_r)$'dir. @prop:sdua-cm-rules önermesinin 3. maddesi gereğince $f_1, \dots, f_r$ bir düzenli dizidir. $X$'in öteki noktalarındaki yerel halkalar, kapalı noktalardakilerin yerelleştirmeleridir ve bölüm halkası $0$ olmadığı sürece bir düzenli dizi yerelleştirme altında düzenli kalır. Demek ki $X$ bir yerel tam kesişimdir.

$\mathcal{I}/\mathcal{I}^2 \to \mathcal{M}$ dönüşümü, $x$'teki $\bar f_i$ tabanını $df_i$ tabanına gönderir. Demek ki bir izomorfizmadır ve dizi tamdır. @lem:smo-det gereğince $\omega_P|_X \cong \det(\mathcal{I}/\mathcal{I}^2) \otimes \omega_X$'tir. @eq:sdua-lci ile birlikte bu, $\omega_X \cong \omega^\circ_X$'i verir. Son iddia @eq:sdua-serre izomorfizmasıdır.
:::

::: corollary cor:sdua-hodge-symmetry (Hodge sayılarının simetrisi) {lean="none: not in Mathlib at the pinned version"}
$X$, bir $k$ cismi üzerinde, göreli boyutu $n$ olan pürüzsüz bir projektif şema ve $\Omega^p_X = \Lambda^p\Omega_X$ olsun. Bütün $p, q \in \{0, \dots, n\}$ için $H^q(X, \Omega^p_X)$ ve $H^{n-q}(X, \Omega^{n-p}_X)$ uzayları birbirinin dualidir. Özel olarak $h^q(\Omega^p_X) = h^{n-q}(\Omega^{n-p}_X)$'tir.
:::

::: proof
$\Omega^p_X \otimes \Omega^{n-p}_X \to \Omega^n_X = \omega_X$ çarpımı mükemmeldir. Gerçekten $\eta_1, \dots, \eta_n$, $\Omega_X$'in bir yerel tabanı, $S$ ve $T$ de $|S| = p$ ve $|T| = n - p$ olan indis kümeleri olsun. O zaman $T$, $S$'nin tümleyeni ise $\eta_S \wedge \eta_T$ çarpımı $\pm\eta_1 \wedge \cdots \wedge \eta_n$'dir, değilse $0$'dır. Demek ki $\Omega^{n-p}_X \cong (\Omega^p_X)^\vee \otimes \omega_X$'tir. Şimdi @cor:sdua-smooth sonucunu $\mathcal{E} = \Omega^p_X$'e uygulayın.
:::

$\mathbb{P}^n$ için bu, @thm:cpsp-bott teoremindeki tablonun bir simetrisidir. Pürüzsüz bir $C$ eğrisi için $h^1(\mathcal{O}_C) = h^0(\omega_C)$ ve $h^1(\omega_C) = h^0(\mathcal{O}_C)$ olduğunu söyler.

## Sonlu morfizmalar

Dualleyici demet, sonlu bir morfizma boyunca yukarı da taşınabilir. Bunun için bir gömme gerekmez.

::: proposition prop:sdua-finite (Sonlu morfizmalar) {lean="none: not in Mathlib at the pinned version"}
$f : X \to Y$, boyutları aynı $n$ olan boş olmayan projektif şemalar arasında, $k$ üzerinde sonlu bir morfizma olsun. $\omega^\circ_X$, $X$ üzerinde, $f_\ast\mathcal{O}_X$ üzerindeki modüller olarak
$$ f_\ast\omega^\circ_X = \mathcal{H}om_Y(f_\ast\mathcal{O}_X, \omega^\circ_Y) $$ {#eq:sdua-finite}
eşitliğini sağlayan koherent demet, $e : f_\ast\omega^\circ_X \to \omega^\circ_Y$, $\varphi \mapsto \varphi(1)$ değerlendirmesi ve $H^n(X, \omega^\circ_X) = H^n(Y, f_\ast\omega^\circ_X)$ üzerinde $\operatorname{tr}_X = \operatorname{tr}_Y \circ e_\ast$ olsun. O zaman $(\omega^\circ_X, \operatorname{tr}_X)$, $X$'in bir dualleyici demetidir.
:::

::: proof
$\operatorname{Spec} A \subseteq Y$ afin, $\operatorname{Spec} B$ de onun ters görüntüsü olsun; $B$, $A$ üzerinde sonludur. $N$, $\omega^\circ_Y$'nin $A$-modülü olsun. $\operatorname{Hom}_A(B, N)$ $B$-modülü $A$ üzerinde sonlu üreteçlidir. Bu modüller yerelleştirmeyle uyumludur, dolayısıyla $\omega^\circ_X$ koherent demetini verirler. Bir $M$ $B$-modülü için $\varphi \mapsto (m \mapsto \varphi(m)(1))$ ile verilen $\operatorname{Hom}_B(M, \operatorname{Hom}_A(B, N)) \to \operatorname{Hom}_A(M, N)$ dönüşümü birebir örtendir: tersi, $\psi$'yi $m \mapsto (b \mapsto \psi(bm))$'ye gönderir. Bu birebir örten dönüşümler birbirine yapışır. Demek ki $X$ üzerindeki her $\mathcal{F}$ koherent demeti için
$$ \operatorname{Hom}_X(\mathcal{F}, \omega^\circ_X) \to \operatorname{Hom}_Y(f_\ast\mathcal{F}, \omega^\circ_Y) , \qquad \varphi \mapsto e \circ f_\ast\varphi , $$
dönüşümü birebir örtendir. @cor:cech-affine-morphism gereğince $H^n(X, \mathcal{F}) = H^n(Y, f_\ast\mathcal{F})$'dir. $Y$ ve $f_\ast\mathcal{F}$ için eşleme $(\varphi, \beta) \mapsto \operatorname{tr}_Y(e_\ast(\varphi_\ast\beta)) = \operatorname{tr}_X(\varphi_\ast\beta)$'dır. Bu eşleme mükemmeldir, dolayısıyla $(\omega^\circ_X, \operatorname{tr}_X)$ bir dualleyici demettir.
:::

::: example ex:sdua-node-cusp (Bir düğüm ve bir sivri nokta üzerinde formlar)
$C \subset \mathbb{P}^2_k$, $x_2 = 1$ haritasında yazılmış $y^2 + xy = x^3$ (orijin $Q$'da bir düğüm) ve $y^2 = x^3$ ($Q$'da bir sivri nokta) kübiklerinden biri olsun. @eq:sdua-hypersurface gereğince $\omega^\circ_C \cong \mathcal{O}_C$'dir. Demek ki $\omega^\circ_C$'yi her yerde üreten bir $s$ kesiti vardır. $s$'nin, normalleştirme üzerinde, $Q$'nun üstünde kutbu olan bir rasyonel form olduğunu gösteririz.

$t = y/x$ olsun. Bu, $\mathbb{P}^1$'in bir koordinatıdır ve $Q$ dışında izomorfizma olan sonlu bir $\pi : \mathbb{P}^1 \to C$ morfizması verir: düğüm için $x = t^2 + t$, sivri nokta için $x = t^2$'dir. Halkalar şunlardır:
$$ k[x, y] = k + (t^2 + t)k[t] = \{a \in k[t] : a(0) = a(-1)\} \qquad \text{ve} \qquad k + t^2k[t] = \{a : a'(0) = 0\} . $$
$c = t^2 + t$ ya da $c = t^2$ olsun. İki durumda da $\{a \in k[t] : ak[t] \subseteq k[x, y]\} = ck[t]$'dir.

@prop:sdua-finite ve teklik gereğince, $\omega^\circ_C$'ye giden $e$ değerlendirmesiyle, $\pi_\ast\Omega_{\mathbb{P}^1} = \mathcal{H}om_C(\pi_\ast\mathcal{O}, \omega^\circ_C)$'dir. $\pi_\ast\mathcal{O}$'dan $\omega^\circ_C \cong \mathcal{O}_C$'ye giden bir $\varphi$ homomorfizması, $K$ fonksiyon cisminin bir elemanıyla çarpmadır; dolayısıyla $e$ birebirdir ve $Q$ dışında bir izomorfizmadır. Jenerik noktada $e$, $\omega^\circ_C$'yi $\mathbb{P}^1$ üzerindeki rasyonel formların $\Omega_K$ uzayıyla özdeşleştirir. Demek ki $s$ bir rasyonel formdur. $Q$ dışında sıfırı ve kutbu yoktur. $Q$'nun yakınında $e$'nin görüntüsü, $a k[t] \subseteq k[x, y]$ olan $as$'lerden oluşur, dolayısıyla $\Omega_{\mathbb{P}^1}$, $Q$'nun üstündeki noktaların yakınında $cs$ ile üretilir. $\mathbb{P}^1$ üzerinde kutupları tam olarak bunlar olan ve sıfırı olmayan bir form, sabit çarpan farkıyla, şudur:
$$ s = \frac{dt}{t(t + 1)} \quad \text{düğüm için,} \qquad s = \frac{dt}{t^2} \quad \text{sivri nokta için.} $$ {#eq:sdua-node-cusp}
Şimdi $a$, $Q$'nun üstündeki noktalarda düzenli olsun. $as$ formunun düğüm üzerinde $t = 0$ ve $t = -1$'deki rezidüleri $a(0)$ ve $-a(-1)$'dir, sivri nokta üzerinde $t = 0$'daki rezidüsü ise $a'(0)$'dır. Demek ki $\omega^\circ_C$'nin $Q$'daki sapı şudur:

- düğüm için, $Q$'nun üstündeki iki noktada en çok basit kutupları olan ve rezidüleri birbirinin ters işaretlisi olan formlar;
- sivri nokta için, $Q$'nun üstündeki noktada mertebesi en çok $2$ olan bir kutbu bulunan ve rezidüsü $0$ olan formlar.
:::

İki durumda da $Q$'nun üstündeki rezidülerin toplamı $0$'dır. Rezidülerin neden ortaya çıktığını sıradaki kısım açıklar.

::: check chk:sdua-computed

1. Hangi $(d_1, \dots, d_r)$ tipleri için $\mathbb{P}^4_k$'deki bir tam kesişim eğrisi, $\omega^\circ \cong \mathcal{O}$ olan bir eğridir?
2. $X$, $\mathbb{P}^3_k$'de, derecesi $4$ olan pürüzsüz bir yüzey olsun. $\omega_X$, $h^2(\mathcal{O}_X)$ ve $h^1(\mathcal{O}_X)$'i bulun.
3. $f : \mathbb{P}^1_k \to \mathbb{P}^1_k$, $z \mapsto z^2$ olsun. $f_\ast\mathcal{O} \cong \mathcal{O} \oplus \mathcal{O}(-1)$'dir. @eq:sdua-finite eşitliğini, $f_\ast\mathcal{O}(-2)$'nin toplananlarının dereceleri üzerinde kontrol edin.
:::

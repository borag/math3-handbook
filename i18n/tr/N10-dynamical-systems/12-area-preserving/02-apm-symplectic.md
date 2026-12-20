---
title: Simplektik matrisler
source: content/N10-dynamical-systems/12-area-preserving/02-apm-symplectic.md
source_hash: "7bdfa1dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:apm-standard ile verilen $T_K$ dönüşümünün türevi şudur:
$$ DT_K(\theta, r) = \begin{pmatrix} 1 + K\cos\theta & 1 \\ K\cos\theta & 1 \end{pmatrix} , \qquad \det DT_K = 1 , \qquad \operatorname{tr} DT_K = 2 + K\cos\theta . $$ {#eq:apm-jacobian}
Determinant sabittir ama iz noktadan noktaya değişir. Bir sabit noktada iz, yakındaki yörüngelerin nasıl hareket edeceğini belirler.

::: proposition prop:apm-standard-fixed (Standart dönüşümün sabit noktaları)
$0 < K < 2\pi$ olsun. $\mathbb{S} \times \mathbb{S}$ simidi üzerinde $T_K$ dönüşümünün tam iki sabit noktası vardır: $(0, 0)$ ve $(\pi, 0)$. Bu noktalarda $DT_K$ dönüşümünün izleri $2 + K$ ve $2 - K$'dir.
:::

::: proof
Bir sabit nokta için $2\pi$ modülünde $r + K\sin\theta \equiv r$ ve $\theta + r + K\sin\theta \equiv \theta$ olmalıdır. İkinci koşul, birinciyle birlikte, $r \equiv 0$ verir. O zaman $K\sin\theta$, $2\pi$'nin bir katıdır. $|K\sin\theta| < 2\pi$ olduğu için bu, $\sin\theta = 0$ demektir. İzler, $\cos 0 = 1$ ve $\cos\pi = -1$ ile @eq:apm-jacobian eşitliğinden gelir.
:::

@fig:apm-trace, bu türevler olarak ortaya çıkan, determinantı $1$ olan üç doğrusal dönüşümün yörüngelerini gösteriyor.

::: figure fig:apm-trace {fig=n10-apm-trace panels=3 width=1.0}
$M = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrislerinin yörüngeleri: bunlar $T_K$ dönüşümünün türevleridir; sırasıyla $K = 1$ için $(\pi, 0)$ noktasında, $K = 0$ için herhangi bir noktada ve $K = 1$ için $(0, 0)$ noktasında. (a)~Yörüngeler $x^2 - xy + y^2 = c$ elipsleri çevresinde sekerek ilerler, bir tur altı adımdır. (b)~$y = c$ doğruları boyunca hareket ederler. (c)~$x^2 - xy - y^2 = c$ hiperbolleri boyunca koşarlar: bir özvektör boyunca içeri, öbürü boyunca dışarı.
:::

::: definition def:apm-symplectic-matrix (Simplektik matris)
Gerçek $2m \times 2m$ bir $M$ matrisi için $M^{\mathsf T} J M = J$ ise, yani her $\mathbf{u}$ ve $\mathbf{w}$ için $\omega(M\mathbf{u}, M\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$ ise $M$'ye **simplektik matris** (symplectic matrix) denir.
:::

Simplektik matrisler A2'deki [simplektik grup]{.idx}u oluşturur: $M$ ve $N$ matrisleri $\omega$'yı koruyorsa $MN$ ve $M^{-1}$ de korur. @thm:form-symplectic-basis gereğince, dejenere olmayan her alterne formun, matrisinin $J$ olduğu bir tabanı vardır. Bu yüzden koşul, taban değişimi farkıyla $\omega$ seçimine bağlı değildir. @lem:apm-flow-omega, bir Hamilton akışının türevlerinin simplektik olduğunu söyler.

Düzlemde koşul determinanttır. $2 \times 2$ bir $M$ matrisi için $M^{\mathsf T} J M$ matrisi çarpık simetriktir ve satır $1$, sütun $2$ konumundaki elemanı $\omega(M\mathbf{e}_1, M\mathbf{e}_2) = \det M$'dir. Böylece $M^{\mathsf T} J M = (\det M) J$ olur ve $M$ ancak ve ancak $\det M = 1$ ise simplektiktir. Düzlemin bir dönüşümü, ancak ve ancak türevi her noktada simplektik ise alanı korur. $2m \ge 4$ boyutunda koşul, $\det M = 1$ koşulundan daha güçlüdür: @eq:apm-omega içindeki $m$ işaretli alanın toplamının korunduğunu söyler.

::: theorem thm:apm-eigenvalues (Simplektik matrislerin özdeğerleri)
$M$, $2m \times 2m$ simplektik bir matris olsun.

1. $\det M = \pm 1$ ve $M^{-1} = J^{-1} M^{\mathsf T} J$ olur, dolayısıyla $M^{-1}$ matrisi $M^{\mathsf T}$ matrisine benzerdir.
2. $\lambda$, $M$'nin bir özdeğeri ise $1/\lambda$, $\bar\lambda$ ve $1/\bar\lambda$ da aynı katlılıkla özdeğerdir.
3. $m = 1$ için, $t = \operatorname{tr} M$ olmak üzere, özdeğerler $\lambda^2 - t\lambda + 1$ polinomunun kökleridir ve çarpımları $1$'dir.
:::

::: proof
$m = 1$ için: $2 \times 2$ bir matrisin karakteristik polinomu $\lambda^2 - t\lambda + \det M$'dir ve $\det M = 1$'dir. Kökleri $\lambda_1, \lambda_2$ için $\lambda_1 \lambda_2 = 1$ olur. Katsayılar gerçek olduğundan kökler ya gerçektir ya da bir eşlenik çifttir. $m \ge 2$ durumu @exr:apm-eigenvalues-proof alıştırmasıdır.
:::

$\det M$ değeri aslında her $m$ için $1$'dir [@arnold1989]; buna ihtiyacımız yok.

::: definition def:apm-elliptic (Eliptik, parabolik ve hiperbolik sabit noktalar)
$\mathbf{p}$, alan koruyan bir $f$ dönüşümünün sabit noktası olsun ve $t = \operatorname{tr} Df(\mathbf{p})$ olsun. $|t| < 2$ ise $\mathbf{p}$ noktasına **eliptik sabit nokta** (elliptic fixed point) denir. $|t| = 2$ ise parabolik sabit nokta, $|t| > 2$ ise hiperbolik sabit nokta denir. $n$ periyotlu bir periyodik nokta, $f^n$ dönüşümünün sabit noktasının tipindedir.
:::

Adlar, $M = Df(\mathbf{p})$ doğrusal dönüşümünün değişmez eğrilerinden gelir; bunları @fig:apm-trace gösteriyor.

::: proposition prop:apm-trace (İz tipi belirler)
$M$, $\det M = 1$ olan gerçek $2 \times 2$ bir matris olsun ve $t = \operatorname{tr} M$ olsun. $Q(\mathbf{x}) = \omega(\mathbf{x}, M\mathbf{x})$ kuadratik formu $Q(M\mathbf{x}) = Q(\mathbf{x})$ eşitliğini sağlar ve diskriminantı $t^2 - 4$'tür.

1. $|t| < 2$ ise özdeğerler $e^{\pm i\beta}$'dır; burada $\cos\beta = t/2$ ve $0 < \beta < \pi$'dir. $Q$ belirlidir ve yörüngeler $Q = c$ elipsleri üzerinde bulunur.
2. $|t| = 2$ ise tek özdeğer $t/2 = \pm 1$'dir ve $Q$, işaret farkıyla bir doğrusal formun karesidir ya da $0$'dır.
3. $|t| > 2$ ise özdeğerler gerçektir: $\lambda$ ve $1/\lambda$, $|\lambda| > 1$. $Q$ belirsizdir ve yörüngeler $Q = c$ hiperbolleri üzerinde bulunur.
:::

::: proof
$2 \times 2$ matrisler için $\omega(M\mathbf{u}, M\mathbf{w}) = \det M \, \omega(\mathbf{u}, \mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$ olur. Böylece $Q(M\mathbf{x}) = \omega(M\mathbf{x}, M(M\mathbf{x})) = \omega(\mathbf{x}, M\mathbf{x}) = Q(\mathbf{x})$ bulunur. $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ için $Q(x, y) = c x^2 + (d - a) xy - b y^2$ olur ve diskriminantı $(d - a)^2 + 4bc = (a + d)^2 - 4(ad - bc) = t^2 - 4$'tür. Diskriminantı negatif olan form belirlidir, pozitif olan form iki bağımsız doğrusal formun çarpımıdır, diskriminantı $0$ olan form ise bir karenin $\pm$ katıdır ya da $0$'dır. Özdeğerler @thm:apm-eigenvalues teoreminin 3. maddesinden gelir.
:::

@fig:apm-trace içindeki üç matris için $Q$ sırasıyla $-(x^2 - xy + y^2)$, $-y^2$ ve $x^2 - xy - y^2$'dir. Birincide $t = 1$ ve $\beta = \pi/3$ olduğundan altı adım bir tur eder. Üçüncünün özdeğerleri $(3 \pm \sqrt5)/2$'dir. Alan koruyan bir dönüşümün hiperbolik sabit noktası, @def:hgr-hyperbolic-fixed-point anlamında her zaman bir eyerdir, hiçbir zaman bir çukur ya da kaynak değildir. $t < -2$ olduğunda özdeğerler negatiftir ve noktanın yakınındaki yörüngeler bir yandan öbür yana atlar.

::: pitfall pit:apm-linear-type
Tip, türev hakkında bir ifadedir. Hiperbolik bir nokta, @thm:hgr-hartman-grobman gereğince $f$ için de eyer olarak kalır. Eliptik bir nokta $Df(\mathbf{p})$ için bir merkezdir, ama yüksek mertebeden terimler $f$'nin yörüngelerinin uzaklaşmasına yol açabilir. @sec:apm-recurrence kısmı buna geri döner.
:::

::: check chk:apm-symplectic
1. $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$ simplektik midir? Tipi nedir?
2. $t = 0$ olan simplektik bir $2 \times 2$ matrisin $M^4 = I$ eşitliğini sağladığını gösterin.
3. $J$ matrisinin kendisinin simplektik olduğunu gösterin ve $m = 1$ için özdeğerlerini bulun.
:::

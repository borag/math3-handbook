---
title: "Tipler ve dualite"
source: content/G8-riemannian-geometry/11-symmetric-spaces/06-rsym-duality.md
source_hash: "2779fbd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S^2$ ve $\mathbb{H}^2$ uzaylarının cebiri, değişen tek bir işaret dışında aynıdır. Bu, genel bir örüntüdür.

Bir $\mathfrak{g}$ Lie cebiri için $B(X, Y) = \operatorname{tr}(\operatorname{ad} X \operatorname{ad} Y)$ onun Killing formu olsun. Simetriktir. $\mathfrak{g}$'nin her $\alpha$ otomorfizması onu korur, çünkü $\operatorname{ad}(\alpha X) = \alpha \operatorname{ad} X \, \alpha^{-1}$'dir. Ayrıca
$$ B([X, Y], Z) = B(X, [Y, Z]) . $$ {#eq:rsym-invariant}

$U \in \mathfrak{k}$ ve $[U, \mathfrak{p}] = 0$ koşulları $U = 0$ veriyorsa $(G, K)$ çiftine *efektif* deyin. @prop:rsym-converse önermesinin çifti efektiftir: $[U, \mathfrak{p}] = 0$ ise $\exp(tU)$, $\mathfrak{p}$ üzerinde $\mathrm{Ad}(\exp tU) = 1$ türeviyle $o$'yu sabit bırakır; dolayısıyla $M$'nin birim dönüşümüdür ve $U = 0$'dır.

::: lemma lem:rsym-killing (Bir çiftin Killing formu)
$(G, K)$ efektif bir simetrik çift olsun. O zaman $B(\mathfrak{k}, \mathfrak{p}) = 0$'dır ve $U \in \mathfrak{k}$, $U \ne 0$ için $B(U, U) < 0$'dır. $M = G/K$ üzerinde $G$'nin koruduğu her metrik için
$$ \operatorname{Ric}(X, Y) = -\tfrac{1}{2} B(X, Y) \qquad (X, Y \in \mathfrak{p}) . $$ {#eq:rsym-ricci}
:::

::: proof
$\theta$ dönüşümü $B$'yi korur, dolayısıyla $U \in \mathfrak{k}$ ve $X \in \mathfrak{p}$ için $B(U, X) = B(U, -X) = 0$'dır. Kompakt $K$ grubu üzerinden bir ortalamayla, $\mathfrak{g}$ üzerinde $\mathrm{Ad}(K)$'nin koruduğu bir iç çarpım vardır. $U \in \mathfrak{k}$ için $\operatorname{ad} U$ dönüşümü ona göre çarpık simetriktir. Demek ki $B(U, U) = \operatorname{tr}(\operatorname{ad} U)^2 = -|\operatorname{ad} U|^2 \le 0$'dır. Bu $0$ ise $\operatorname{ad} U = 0$ ve $U = 0$'dır.

@eq:rsym-curvature gereğince $R(X, Y)Y = -[[X, Y], Y] = -(\operatorname{ad} Y)^2 X$'tir. Demek ki $\operatorname{Ric}(Y, Y) = -\operatorname{tr} \big( (\operatorname{ad} Y)^2|_{\mathfrak{p}} \big)$'dir. $\operatorname{ad} Y$ dönüşümü $\mathfrak{k}$ ile $\mathfrak{p}$'nin yerini değiştirir. $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ olduğundan karesinin $\mathfrak{k}$ üzerindeki izi ile $\mathfrak{p}$ üzerindeki izi aynıdır. Demek ki $B(Y, Y) = -2\operatorname{Ric}(Y, Y)$'dir. İki form da simetriktir.
:::

::: definition def:rsym-types (Tipler)
Bir simetrik uzaya, $\operatorname{Ric}$ pozitif tanımlı ise *kompakt tipten*, $\operatorname{Ric}$ negatif tanımlı ise *kompakt olmayan tipten*, $R = 0$ ise *düz tipten* denir.
:::

::: theorem thm:rsym-types (Eğriliğin işareti)
$(G, K)$ efektif bir simetrik çift olsun ve $M = G/K$'nin, $G$'nin koruduğu bir metriği olsun.

1. $M$ kompakt tipten ise bütün kesit eğrilikleri $\ge 0$'dır, $M$ kompakttır ve $\pi_1(M)$ sonludur.
2. $M$ kompakt olmayan tipten ise bütün kesit eğrilikleri $\le 0$'dır ve $\exp_o \colon T_oM \to M$ bir difeomorfizmadır. Demek ki $M$ bir Hadamard manifoldudur.

İki durumda da $X, Y \in \mathfrak{p}$ vektörlerinin düzleminin eğriliği ancak ve ancak $[X, Y] = 0$ ise $0$'dır.
:::

*Plan:* $\mathfrak{p}$'yi, üzerlerinde metriğin $B$'nin bir katı olduğu parçalara ayırın ve bu parçaların birbiriyle değişmeli olduğunu gösterin.

::: proof
*Eğriliğin işareti.* $\mathfrak{p}$ üzerinde, simetrik bir $A$ dönüşümüyle $B(X, Y) = \langle AX, Y \rangle$ olsun. @eq:rsym-ricci gereğince $A$'nın $\lambda_1, \lambda_2, \dots$ özdeğerlerinin hepsi kompakt tip için negatif, kompakt olmayan tip için pozitiftir. $\mathfrak{p}_i$'ler özuzaylar olsun. $U \in \mathfrak{k}$ için $\mathfrak{p}$ üzerindeki $\operatorname{ad} U$ dönüşümü metriğe göre ve $B$'ye göre çarpık simetriktir. Demek ki $A$ ile değişmelidir ve her $\mathfrak{p}_i$'yi korur. $i \ne j$ ile $X \in \mathfrak{p}_i$ ve $Y \in \mathfrak{p}_j$ olsun ve $U = [X, Y]$ olsun. O zaman $B(U, U) = B(X, [Y, U]) = 0$'dır, çünkü $[Y, U] \in \mathfrak{p}_j$, $B$'ye göre $\mathfrak{p}_i$'ye ortogonaldir. Demek ki @lem:rsym-killing gereğince $U = 0$'dır.

Şimdi $X_i, Y_i \in \mathfrak{p}_i$ ile $X = \sum X_i$ ve $Y = \sum Y_i$ olsun ve $U_i = [X_i, Y_i]$ olsun. O zaman $[X, Y] = \sum U_i$'dir ve Jacobi özdeşliği gereğince $i \ne j$ için $[U_i, Y_j] = 0$'dır. Demek ki
$$ \langle R(X, Y)Y, X \rangle = -\sum_i \langle [U_i, Y_i], X_i \rangle = -\sum_i \frac{B([U_i, Y_i], X_i)}{\lambda_i} = \sum_i \frac{B(U_i, U_i)}{\lambda_i} . $$ {#eq:rsym-norm}
$B(U_i, U_i) \le 0$ olduğundan bu, kompakt tip için $\ge 0$, kompakt olmayan tip için $\le 0$'dır. Yalnızca bütün $U_i$'ler $0$ ise $0$'dır ve o zaman $[X, Y] = 0$'dır. Tersine, @eq:rsym-curvature gereğince $[X, Y] = 0$, eğriliği $0$ verir.

*Madde 1.* Uzay homojendir, dolayısıyla ortak bir $c$ sabitiyle $\operatorname{Ric} \ge c > 0$'dır. @thm:svar-bonnet-myers gereğince $M$ kompakttır ve @cor:svar-finite-group gereğince $\pi_1(M)$ sonludur.

*Madde 2.* @thm:chad-cartan-hadamard gereğince $\exp_o$ bir örtüdür. Demek ki $\exp_o(X) = o$ iken $X = 0$ olduğunu göstermek yeter. $\exp_o(X) = \exp(X)o$'dur, dolayısıyla $k = \exp X \in K$ ve $\sigma(k) = k$'dir. Bu, $\exp(-X) = \exp(X)$ demektir, dolayısıyla $\exp(2X) = e$ ve $e^{2\operatorname{ad} X} = 1$'dir. $-B(U, \theta V)$ formu $\mathfrak{g}$ üzerinde bir iç çarpımdır, çünkü $B$, $\mathfrak{k}$ üzerinde negatif ve $\mathfrak{p}$ üzerinde pozitiftir. Ona göre $\operatorname{ad} X$ simetriktir, çünkü @eq:rsym-invariant, $-B([X, U], \theta V) = B(U, [X, \theta V]) = -B(U, \theta[X, V])$ verir. $e^{2\operatorname{ad} X} = 1$ olan simetrik bir dönüşüm $0$'dır. Demek ki $B(X, X) = 0$ ve $X = 0$'dır.
:::

$\mathfrak{p}$ üzerinde metrik $\langle \, , \rangle = \mp B$ ise @eq:rsym-norm, ortonormal $X, Y$ için, $\mathfrak{k}$ üzerinde $-B$'nin normuyla $K(X, Y) = \pm |[X, Y]|^2$ olduğunu söyler.

## Dual çift

$\mathfrak{g} \otimes \mathbb{C}$ karmaşık Lie cebirinin içinde $\mathfrak{g}^* = \mathfrak{k} \oplus i\mathfrak{p}$ gerçek alt uzayını ele alın. @eq:rsym-brackets gereğince parantez altında kapalıdır. Özel olarak $X, Y \in \mathfrak{p}$ için $[iX, iY] = -[X, Y] \in \mathfrak{k}$'dir.

::: definition def:rsym-dual (Dual çiftler)
$\mathfrak{g}^*$'dan $G^*$'ın Lie cebiri üzerine, $\mathfrak{k}$'yi $\mathfrak{k}^*$'a ve $i\mathfrak{p}$'yi $\mathfrak{p}^*$'a götüren bir izomorfizma varsa $(G, K)$ ve $(G^*, K^*)$ simetrik çiftlerine *dual* denir. Bu bağıntıya **simetrik uzayların dualitesi** (duality of symmetric spaces) denir.
:::

::: proposition prop:rsym-dual (Dualin eğriliği)
$(G, K)$ ve $(G^*, K^*)$, $K^*$ bağlantılı olmak üzere dual olsun. $\mathfrak{p}$'nin iç çarpımını $X \mapsto iX$ ile $\mathfrak{p}^* = i\mathfrak{p}$'ye taşıyın. Bu, $G^*/K^*$ üzerinde $G^*$'ın koruduğu bir metrik verir ve
$$ R^*(iX, iY)iZ = -i \, R(X, Y)Z , \qquad \langle R^*(iX, iY)iY, iX \rangle = -\langle R(X, Y)Y, X \rangle . $$
Demek ki dualite kompakt tip ile kompakt olmayan tipin yerini değiştirir.
:::

::: proof
$U \in \mathfrak{k}$ için $\operatorname{ad} U$ dönüşümü $\mathfrak{p}$ üzerinde çarpık simetriktir, dolayısıyla $i\mathfrak{p}$ üzerinde de çarpık simetriktir. Demek ki $\mathrm{Ad}(\exp U)$ iç çarpımı korur ve bu elemanlar bağlantılı $K^*$ grubunu üretir (@lem:lgp-generated). @eq:rsym-curvature gereğince $R^*(iX, iY)iZ = -[[iX, iY], iZ] = i[[X, Y], Z] = -iR(X, Y)Z$'dir.
:::

::: example ex:rsym-sphere-dual (Küre ve hiperbolik uzay)
$S^n = \mathrm{SO}(n + 1)/\mathrm{SO}(n)$ için $\mathfrak{p}$'nin elemanları, $v \in \mathbb{R}^n$ ile $X = \begin{pmatrix} 0 & -v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$'dir. $\operatorname{diag}(i, 1, \dots, 1)$ ile eşleme $iX$'i $\begin{pmatrix} 0 & v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$'ye götürür ve $\mathfrak{k}$'yi korur. Bunlar, $-x_0^2 + x_1^2 + \dots + x_n^2$'yi koruyan grubun $\mathfrak{so}(1, n)$ Lie cebirinin elemanlarıdır. Demek ki $S^n$'nin duali $\mathbb{H}^n$'dir. $|v| = 1$ için $\exp(tX)o$ eğrileri, @fig:rsym-duality içindeki gibi, $(\cos t, v\sin t)$ ve $(\cosh t, v\sinh t)$'dir.
:::

::: figure fig:rsym-duality {fig=g8-rsym-duality width=1.0}
$o$ noktasının yörüngeleri olarak dual uzaylar: (a) $\mathrm{SO}(3)$ altında küre, (b) $\mathrm{SO}(1, 2)$'nin bileşeni altında hiperboloit. Mavi eğriler $\exp(tX)o$ jeodezikleridir; üzerlerinde her $0.5$ birim uzunluktan sonra bir nokta vardır. Çemberler, ortak $K = \mathrm{SO}(2)$ grubunun, yarıçapları $\sin r$ ve $\sinh r$ olan yörüngeleridir.
:::

::: pitfall pit:rsym-dual-spaces (Dual çiftler dual uzaylar değildir)
$S^n$'nin ve $\mathbb{R}P^n$'nin çiftlerinin Lie cebirleri aynıdır, dolayısıyla $\mathbb{H}^n$ ikisinin de dualidir. Lie cebiri bir uzayı yalnızca örtüler farkıyla belirler. Bu bölümün örneklerinde Lie cebiri $\mathfrak{g}^*$ olan bir grup, bir matris grubudur. Genel durumda bu grup, Lie'nin, bu kitabın gereksinmediği bir teoremi gereğince vardır.
:::

## Çarpım olarak ayrılma

::: proposition prop:rsym-splitting (Üç çarpan)
Her basit bağlantılı $M$ simetrik uzayı bir $M_0 \times M_+ \times M_-$ çarpımına izometriktir. Burada $M_0$, $k \ge 0$ ile bir $\mathbb{R}^k$'dir. $M_+$ çarpanı kompakt tipten basit bağlantılı bir simetrik uzay ya da bir noktadır; $M_-$ ise kompakt olmayan tipten böyle bir uzay ya da bir noktadır.
:::

::: proof
$\dim M \ge 1$ olsun ve @prop:rsym-converse önermesinin efektif çiftiyle $M = G/K$ yazın. $T_oM = V_0 \oplus V_+ \oplus V_-$, $\operatorname{Ric}$'in sıfır, pozitif ve negatif özdeğerlere ait özuzaylarının toplamı olsun. @thm:rsym-types teoreminin ispatındaki gibi, bu üç uzay birbiriyle değişmelidir ve $\operatorname{ad} \mathfrak{k}$ her birini korur. $X, Y \in V_0$ ve $U = [X, Y]$ için $\operatorname{Ric}(X, \cdot) = 0$'dan $B(U, U) = B(X, [Y, U]) = 0$ elde ederiz, dolayısıyla $U = 0$'dır. Demek ki bileşenleri $X_a, Y_a, Z_a \in V_a$ olan vektörler için
$$ R(X, Y)Z = R(X_+, Y_+)Z_+ + R(X_-, Y_-)Z_- , $$ {#eq:rsym-split}
burada değerler $V_+$ ve $V_-$'dedir.

*Çarpanlar.* $a \in \{0, +, -\}$ olsun ve $\iota_a$, $V_a$ üzerinde $1$, öbür ikisi üzerinde $-1$ olsun. @eq:rsym-split gereğince eğriliği korur. @thm:rsym-global gereğince $M$'nin, $\Phi_a(o) = o$ olan ve türevi $\iota_a$ olan bir $\Phi_a$ izometrisi vardır. $N_a$, sabit noktalarının kümesinde $o$'nun bileşeni olsun. @prop:rgeo-fixed-set gereğince $N_a$, $T_oN_a = V_a$ olan kapalı ve tamamen jeodezik bir altmanifolddur. Demek ki $N_a$ tamdır ve eğrilik tensörü $R$'nin kısıtlamasıdır. Bu tensör paraleldir, dolayısıyla $N_a$ yerel simetriktir.

*Çarpım.* $M_a$, örtüyü yerel izometri yapan metrikle, $N_a$'nın evrensel örtüsü olsun. $M_0 \times M_+ \times M_-$ çarpımı tam, basit bağlantılı ve yerel simetriktir. $o$'nun üzerindeki noktada eğriliği @eq:rsym-split ile verilir. Demek ki @thm:rsym-global gereğince $M$'ye izometriktir. Aynı teorem her $M_a$'nın bir simetrik uzay ve düz $M_0$'ın $\mathbb{R}^k$ olduğunu gösterir. $M_\pm$'nin Ricci eğriliği bir noktada pozitif ya da negatif tanımlıdır, dolayısıyla her yerde öyledir.
:::

de Rham teoremi her tam ve basit bağlantılı manifoldu, kendileri çarpım olmayan çarpanlara ayırır [@kobayashinomizu1963]. Bu kitap onu ne ispatlar ne de kullanır.

::: check chk:rsym-duality
1. $S^2 \times \mathbb{H}^2$ hangi tiptendir? @prop:rsym-splitting önermesindeki çarpanları nelerdir?
2. Düz bir uzayın duali nedir?
3. $\mathbb{C}P^n$'nin $(\mathrm{U}(n + 1), \mathrm{U}(1) \times \mathrm{U}(n))$ çifti neden efektif değildir?
:::

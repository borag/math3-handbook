---
title: "Çözümler"
source: content/A10-homological-algebra/13-total-derived-functors/solutions.md
source_hash: "44256752"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tdrf-opening
1. $[1, 2] = P_2$'den çıkan bir dönüşüm, $2$ köşesindeki uzayın bir elemanıdır. Dolayısıyla boyut $[1, 2]$, $[1, 3]$, $[2, 2]$ ve $[2, 3]$ için $1$, $[1, 1]$ ve $[3, 3]$ için $0$'dır.
2. Evet, çünkü $P_j$ projektiftir. Bir $f$ homomorfizmasını $f(e_{jj})$ belirler, dolayısıyla $\operatorname{Hom}_R(P_j, M) = M_j$'dir.
3. Her $P_i$'nin $1$ köşesinde boyutu $1$ olan bir uzayı vardır. Dolayısıyla orada birinci terimin boyutu $\dim M_2 + \dim M_3$, ikinci teriminki $\dim M_1 + \dim M_2 + \dim M_3$'tür. Fark $\dim M_1$'dir.
:::

::: answer chk:tdrf-universal
1. Verdier bölümünün özelliği gereğince $F = \bar{F}Q$'dur. O zaman $\mathbf{R}F = \bar{F}$ ve $\eta = 1$'dir, çünkü $F \to GQ$ ve $\bar{F} \to G$ doğal dönüşümleri aynıdır.
2. Çözülüm, $\mathbb{Z}/4$ çekirdek olmak üzere $\mathbb{Q}/\mathbb{Z} \xrightarrow{4} \mathbb{Q}/\mathbb{Z}$'dir. Dolayısıyla $\mathbf{R}F(\mathbb{Z}/4)$, $0$ ve $1$ derecelerindeki $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$'dir.
3. $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$ kompleksi asikliktir. $F$ ondan, $\mathsf{D}(\mathbb{Z})$'de $0$ olmayan $0 \to 0 \to \mathbb{Z}/2$'yi yapar.
:::

::: answer chk:tdrf-composites
1. Bütün kompleksler $G$'ye uyarlanmış bir sınıftır, dolayısıyla varsayım $F$'ye uyarlanmış her sınıf için sağlanır. Ayrıca $\mathbf{R}G = G$'dir, dolayısıyla $\mathbf{R}(GF) \cong G \circ \mathbf{R}F$'dir.
2. Yalnızca $0$ ve $1$ satırları vardır, dolayısıyla yalnızca $d_2\colon E_2^{a,1} \to E_2^{a+2,0}$'lar $0$'dan farklı olabilir. Dizi şudur:
$$ \dots \to R^nG(H^0(B)) \to H^n(\mathbf{R}G(B)) \to R^{n-1}G(H^1(B)) \xrightarrow{d_2} R^{n+1}G(H^0(B)) \to \dots $$
3. $B$, $0$ derecesindeki $\mathbb{Z}/2$'dir. Dolayısıyla $E_2^{a,0} = \operatorname{Ext}^a(\mathbb{Z}/2, \mathbb{Z}/2)$'dir; bu, $a = 0$ ve $a = 1$ için $\mathbb{Z}/2$'dir ve öteki bütün terimler $0$'dır. Bunlar aynı zamanda $H^a(\mathbf{R}G(\mathbb{Z}/2))$ gruplarıdır.
:::

::: answer chk:tdrf-hom-tensor
1. $0$ ve $1$ derecelerindeki $\mathbb{Z}/6 \xrightarrow{-4} \mathbb{Z}/6$ kompleksidir. Çekirdeğin ve koçekirdeğin mertebesi $2$'dir, dolayısıyla $\mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$'dir.
2. $-1$ ve $0$ derecelerindeki $P = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$ ile $P \otimes C$ kompleksi, $d(a, b) = (-da, na + db)$ ile $C[1] \oplus C$'dir. Bu, $n\colon C \to C$'nin konisidir.
3. O zaman $|m| = 0$'dır ve işaret yoktur.
:::

::: answer chk:tdrf-duality
1. $(P[1])^\vee \cong P^\vee[-1]$.
2. @eq:tdrf-evaluation izomorfizmasını kullanın. $P^\vee \otimes_R -$ funktörü direkt toplamları korur.
3. $R$ injektif bir $R$-modüldür (@thm:injf-baer), dolayısıyla dual, $0$ derecesindeki $\operatorname{Hom}_R(\mathbb{Z}/2, R) \cong \mathbb{Z}/2$'dir. $\operatorname{ev}$ dönüşümü modüllerin bir izomorfizmasıdır. Kompleks mükemmel değildir. Bütün dönüşümleri $2$ olan serbest çözülüm, her $n \geq 0$ için $\operatorname{Tor}_n^R(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$ verir; mükemmel bir kompleks için ise bu gruplar büyük $n$ için $0$'dır.
:::

::: answer chk:tdrf-sheaves
1. $i_\ast$ funktörü iki yandan tamdır, dolayısıyla $\mathbf{R}i_\ast = i_\ast$'dir. O zaman @eq:tdrf-leray, $H^n(X, i_\ast\mathcal{F}) \cong H^n(Z, \mathcal{F})$ olduğunu söyler.
2. Hayır. Parçalansaydı $H^1(S^1, p_\ast\mathbb{Z}) = \mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}/2$ olurdu.
3. $f^{-1}\mathbb{Z} = \mathbb{Z}$ olduğundan sol taraf $\operatorname{Hom}(\mathbb{Z}[-n], \mathcal{F}) = H^n(X, \mathcal{F})$'dir. Sağ taraf $H^n(Y, \mathbf{R}f_\ast\mathcal{F})$'dir. Bu, @eq:tdrf-leray izomorfizmasıdır.
:::

::: answer chk:tdrf-tilting
1. Evet, $R$ çözülümü ve $0 \to R \to R \to 0$ dizisiyle. Bir endomorfizma $x \mapsto xs$'dir, dolayısıyla $S = R$'dir.
2. $0 \to P_1 \to P_2 \to [2, 2] \to 0$ dizisi parçalanmaz. Dolayısıyla $\operatorname{Ext}^1_R([2, 2], [1, 1]) \neq 0$'dır ve 2. koşul sağlanmaz.
3. Boyutları $(1, 1, 0)$ olan modüldür. $P_3$, $T$'nin bir direkt toplam terimi olduğundan $\Phi(P_3)$, $\Phi(T) = S$'nin bir direkt toplam terimidir, dolayısıyla projektiftir.
:::

::: answer chk:tdrf-beyond
1. $\varepsilon'$, $\mathbb{Z} \oplus \mathbb{Z}[1] \to \mathbb{Z} \xrightarrow{\varepsilon} \mathbb{Z}[1] \to \mathbb{Z} \oplus \mathbb{Z}[1]$ bileşkesi olsun. $1$ ve $1 + \varepsilon'$'yü alın.
2. $d(f) = 0$ olan $0$ dereceli $f$ morfizmaları. İkisinin farkı $d(s)$ olduğunda aynı morfizmayı verirler.
3. $\mathbb{Z}[1]$ bir demet değildir. $\mathbb{Z} \to \mathbb{Z}[1]$ morfizmaları $H^1$'deki sınıflardır ve böyle sınıflar küçük kümeler üzerinde $0$'dır.
:::

## Alıştırmalar

::: solution exr:tdrf-integers
$0$ derecesindeki $\mathbb{Z}$ kompleksi sınırlı ve serbesttir, dolayısıyla K-projektiftir. @prop:tdrf-rhom gereğince $\operatorname{Hom}^\bullet(\mathbb{Z}, C)$ ile hesaplayabiliriz. $f \mapsto f(1)$ dönüşümü onun $n$ derecesindeki terimini $C^n$ ile özdeşleştirir. Diferansiyeli $f \mapsto d_C f$'dir, çünkü $\mathbb{Z}$'nin diferansiyeli $0$'dır. Dolayısıyla kompleks $C$'dir.
:::

::: solution exr:tdrf-coprime
$\mathbb{Z}/2$'nin $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ çözülümüyle iki kompleks, dönüşümleri $2$ ve $-2$ olan $\mathbb{Z}/3 \to \mathbb{Z}/3$'tür. Bu dönüşümler izomorfizmadır, dolayısıyla iki kompleks de asikliktir.
:::

::: solution exr:tdrf-exact
1\. koşul $L = A$ ile sağlanır. $F$ funktörü iki yandan tamdır, dolayısıyla $H^n(F(L)) = F(H^n(L))$'dir ve her asiklik $L$ için $F(L)$ asikliktir. Bu, 2. koşuldur. $s = 1$ ile @thm:tdrf-existence gereğince $\mathbf{R}F(A) = F(A)$, yani her derecede $F$'dir ve $\eta = 1$'dir.
:::

::: solution exr:tdrf-dual-free
$R$ K-projektiftir, dolayısıyla dual, $0$ derecesindeki $\operatorname{Hom}_R(R^n, R)$'dir. Bir $\xi$ homomorfizmasını $\xi(e_1), \dots, \xi(e_n)$ değerleri belirler ve $r$ bunları sağdan çarpar. Dolayısıyla dual, $R^n$ sağ modülüdür. $Re$ için $\xi \mapsto \xi(e)$ dönüşümü $eR$ sağ modülüne bir izomorfizmadır, çünkü $\xi(e) = \xi(ee) = e\xi(e)$'dir ve $eR$'nin her $y$ elemanı $\xi(x) = xy$'yi verir.
:::

::: solution exr:tdrf-rational
$\mathbb{Q}$ düzdür, dolayısıyla $\mathbb{Q} \otimes -$ iki yandan tamdır ve @exr:tdrf-exact gereğince türetilmiş funktörü $\mathbb{Q} \otimes C$'dir. @eq:tdrf-balance gereğince bu $\mathbb{Q} \otimes^{\mathbf{L}} C$'dir. İki yandan tam bir funktörün kohomolojisi $\mathbb{Q} \otimes H^i(C)$'dir. Dönüşüm $\mathsf{D}(\mathbb{Z})$'de ancak ve ancak bütün $H^i(C) \to \mathbb{Q} \otimes H^i(C)$ dönüşümleri birebir örten ise bir izomorfizmadır. Bu, bütün $H^i(C)$ gruplarının $\mathbb{Q}$ üzerinde vektör uzayı olduğunu söyler.
:::

::: solution exr:tdrf-profinite
$\mathbb{Z}$'nin $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ injektif çözülümünü kullanın. $\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Q}) = 0$'dır, çünkü $\mathbb{Q}/\mathbb{Z}$'nin bütün elemanlarının mertebesi sonludur. Dolayısıyla kompleks, $1$ derecesindeki $\operatorname{Hom}(\mathbb{Q}/\mathbb{Z}, \mathbb{Q}/\mathbb{Z})$'dir. $\mathbb{Q}/\mathbb{Z}$, $nx = 0$ olan $x$ elemanlarının $C_n$ alt gruplarının birleşimidir ve $C_n$, mertebesi $n$ olan devirli bir gruptur. Bir endomorfizma her $C_n$'yi kendisine gönderir ve orada bir $a_n \in \mathbb{Z}/n$ ile çarpmadır. $m \mid n$ olmak üzere $C_m \subset C_n$ için koşul, $a_n$'nin $a_m$'ye gitmesidir. Dolayısıyla endomorfizmalar $\widehat{\mathbb{Z}}$ limitidir.
:::

::: solution exr:tdrf-adjoint-check
$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ çözülümüyle $\mathbf{L}F(\mathbb{Z}/2) = \mathbb{Z}/2 \oplus \mathbb{Z}/2[1]$ ve $\mathbf{R}G(\mathbb{Z}/2) = \mathbb{Z}/2 \oplus \mathbb{Z}/2[-1]$ elde ederiz. $E^n = \operatorname{Hom}_{\mathsf{D}(\mathbb{Z})}(\mathbb{Z}/2, \mathbb{Z}/2[n])$ yazın. Bu, $n = 0$ ve $n = 1$ için $\mathbb{Z}/2$, aksi durumda $0$'dır. $B = \mathbb{Z}/2$ için sol taraf $E^0 \oplus E^{-1} = \mathbb{Z}/2$'dir ve sağ taraf da $E^0 \oplus E^{-1}$'dir. $B = \mathbb{Z}/2[1]$ için iki taraf da, mertebesi $4$ olan $E^1 \oplus E^0$'dır.
:::

::: solution exr:tdrf-base-change
*Madde 1.* @thm:tdrf-adjunction teoreminde $M$, bir $(S, R)$-çift modül olarak $S$ olsun. $S$ kendi üzerinde serbest olduğundan $\mathbf{R}\operatorname{Hom}_S(S, P) = \operatorname{Hom}^\bullet_S(S, P)$, $R$-modüllerin bir kompleksi olarak $P$'dir. Sonlu üreteçli projektif bir $P^i$ modülü için $S \otimes_R P^i$ $S$-modülü sonlu üreteçli ve projektiftir. Dolayısıyla mükemmel kompleksler mükemmel komplekslere gider.

*Madde 2.* $Q \to A$, $Q$, $R$ üzerinde K-projektif olmak üzere bir kuazi izomorfizma olsun. $S$-modüllerin asiklik bir $X$ kompleksi için $\operatorname{Hom}^\bullet_S(S \otimes_R Q, X) = \operatorname{Hom}^\bullet_R(Q, X)$ asikliktir. Dolayısıyla $S \otimes_R Q$, $S$ üzerinde K-projektiftir. Dolayısıyla sol taraf $M \otimes_S (S \otimes_R Q) = M \otimes_R Q$'dur ve bu, sağ taraftır.

*Madde 3.* $E \to N$, $E$, $S$ üzerinde K-projektif olmak üzere bir kuazi izomorfizma, $Q \to E$ de $Q$, $R$ üzerinde K-projektif olmak üzere bir kuazi izomorfizma olsun. Sağ taraf $S' \otimes_S E = R' \otimes_R E$, sol taraf $R' \otimes_R Q$'dur. Dolayısıyla $R'$-doğrusal bir $R' \otimes_R Q \to R' \otimes_R E$ dönüşümü vardır ve bunun bir kuazi izomorfizma olduğunu gösteririz. $L \to R'$, $R'$ $R$-modülünün serbest bir çözülümü olsun.
$$ \begin{array}{ccc} L \otimes_R Q & \to & L \otimes_R E \\ \downarrow & & \downarrow \\ R' \otimes_R Q & \to & R' \otimes_R E \end{array} $$
karesinde üst dönüşüm ve sol dönüşüm kuazi izomorfizmalardır, çünkü $L$ ve $Q$ K-projektiftir (@lem:tdrf-flat). Sağ dönüşüm $(L \otimes_R S) \otimes_S E \to S' \otimes_S E$'dir. $L \otimes_R S$ kompleksinin kohomolojisi $\operatorname{Tor}^R_i(R', S)$'dir, dolayısıyla varsayım gereğince $L \otimes_R S \to S'$ bir kuazi izomorfizmadır. $E$, $S$ üzerinde K-projektiftir, dolayısıyla sağ dönüşüm de bir kuazi izomorfizmadır. Dolayısıyla alt dönüşüm de öyledir.
:::

::: solution exr:tdrf-progenerator
$R^n$ sonlu ranklı serbest bir modüldür, dolayısıyla 1. ve 2. koşullar sağlanır. Birinci içerme bir $0 \to R \to R^n \to R^{n-1} \to 0$ tam dizisi verir ve $R^{n-1}$, $R^n$'nin bir direkt toplam terimidir. Bu, 3. koşuldur. $R^n$'nin elemanlarını satır olarak yazın. Endomorfizmalar, $n \times n$ boyutlu $s$ matrisleriyle $x \mapsto xs$ dönüşümleridir ve $S = \operatorname{End}(R^n)^{\mathrm{op}}$, $\mathrm{M}_n(R)$ matris halkasıdır. $R^n$ projektif olduğundan $\Phi(X) = \operatorname{Hom}^\bullet_R(R^n, X) = X^n$, yani elemanları $X$'te olan sütunlardır. Bu, her derecede uygulanan Morita denkliğidir.
:::

::: solution exr:tdrf-k0
Bir denklik direkt toplamları korur, dolayısıyla kompakt nesneleri kompakt nesnelere gönderir. @thm:dcat-perfect gereğince bunlar mükemmel komplekslerdir. Dolayısıyla mükemmel komplekslerin üçgenlenmiş kategorilerinin bir denkliğine kısıtlanır ve bunların $K_0$ grupları izomorftur.

$R$, $n$ basit modülü olan sonlu boyutlu bir cebir olsun. $n$ ayrışmaz projektif modülü $P_1, \dots, P_n$ vardır ve her sonlu üreteçli projektif modül, biricik katlılıklarla bunların bir toplamıdır. Böyle modüllerin sınırlı bir $X$ kompleksi için $\chi(X) \in \mathbb{Z}^n$, $X^i$ terimlerinin katlılıklarının alterne toplamı olsun. Büzülebilir bir kompleks, $P \xrightarrow{1} P$ komplekslerinin bir toplamıdır, dolayısıyla $\chi$ onun üzerinde $0$'dır. $f\colon X \to Y$ bir homotopi denkliği ise konisi büzülebilirdir, dolayısıyla $\chi(X) = \chi(Y)$'dir. Aynı biçimde $\chi$ bir koninin üçgeni üzerinde toplamsaldır. Dolayısıyla $\chi$, $K_0$'dan $\mathbb{Z}^n$'ye bir homomorfizmadır ve $[P_i]$'yi $i$ numaralı taban vektörüne gönderir. $[P_i]$ sınıfları $K_0$'ı üretir, çünkü sınırlı bir kompleks terimlerinden konilerle kurulur. Dolayısıyla $\chi$ bir izomorfizmadır.
:::

::: solution exr:tdrf-center
$E = \operatorname{End}_R(T)$ olsun, dolayısıyla bir sol $E$-modül bir sağ $S$-modüldür. $\operatorname{add} T$'deki $T'$ için $\operatorname{Hom}_R(T', T)$ $E$-modülü sonlu üreteçli ve projektiftir, çünkü bu $T' = T$ için geçerlidir. Doğal
$$ T' \to \operatorname{Hom}_E(\operatorname{Hom}_R(T', T), T), \qquad x \mapsto (f \mapsto f(x)) $$
dönüşümü $T' = T$ için bir izomorfizmadır, dolayısıyla $\operatorname{add} T$'deki bütün $T'$'ler için de öyledir.

3\. koşulun dizisindeki bütün modüller ve onun bütün $Z$ çekirdekleri için, $i > 0$ olduğunda $\operatorname{Ext}^i_R(Z, T) = 0$'dır. Bu, sağdan sola doğru çıkar. Dolayısıyla $\operatorname{Hom}_R(-, T)$ dizinin tamlığını korur. Özel olarak, $T = \operatorname{Hom}_R(R, T)$ olmak üzere $\operatorname{Hom}_R(T^1, T) \to \operatorname{Hom}_R(T^0, T) \to T \to 0$ tamdır. Şimdi $\operatorname{Hom}_E(-, T)$'yi uygulayın. Bu, $0 \to \operatorname{Hom}_E(T, T) \to T^0 \to T^1$ tam dizisini verir. $T^0 \to T^1$'in çekirdeği $R$'dir. Dolayısıyla $T$'nin her $E$-doğrusal endomorfizması, yalnız bir $r \in R$ için $x \mapsto rx$'tir.

$T$'nin $R$ üzerinde ve $S$ üzerinde doğrusal olan endomorfizmaları bir $C$ halkası oluşturur. Bunlar, $R$ ile değişmeli olan $x \mapsto rx$ dönüşümleridir, dolayısıyla $C$, $R$'nin merkezidir. Bunlar aynı zamanda $E$'nin, $E$ ile değişmeli olan elemanlarıdır, dolayısıyla $C$, $E$'nin merkezidir; bu da $S$'nin merkezidir.
:::

::: solution exr:tdrf-five
$0 \to P_{i-1} \to P_j \to [i, j] \to 0$ dizisi $\operatorname{Ext}^1_R([i, j], X) = \operatorname{coker}(X_j \to X_{i-1})$ verir. $X = [i', j']$ için bu ancak ve ancak $i' \leq i - 1 \leq j'$ ve $X_j = 0$ ise $0$ değildir. İkinci koşul $j' < j$ olduğunu söyler, çünkü $i' \leq j$ geçerlidir.

Dolayısıyla $\operatorname{Ext}^1_R(M, N) \neq 0$ yalnızca şu $(M, N)$ çiftleri için geçerlidir:

- $M = [2, 2]$ ve $N = [1, 1]$;
- $M = [2, 3]$ ve $N = [1, 1]$ ya da $[1, 2]$;
- $M = [3, 3]$ ve $N = [1, 2]$ ya da $[2, 2]$.

$[1, 3]$ modülü hiçbir çiftte değildir. Öteki beş modül için on çiftten beşi kalır ve bunlar bir beşgen oluşturur: $[1, 1]$, $[1, 2]$, $[2, 2]$, $[2, 3]$, $[3, 3]$ ve yeniden $[1, 1]$. Dolayısıyla 2. koşulu sağlayan, farklı modüllerin bir toplamının en çok üç toplam terimi vardır. @exr:tdrf-k0 gereğince bir eğme modülüne üç tane gerekir, çünkü $S$'nin basit modüllerinin sayısı $T$'nin farklı toplam terimlerinin sayısı kadardır. Dolayısıyla $T$, $[1, 3]$ ile beşgenin komşu iki köşesidir. Beş toplamın hepsi, $R$'nin $T$'de eksik olan toplam terimleri için aşağıdaki diziler gereğince 3. koşulu sağlar. $\operatorname{Hom}_R([i, j], [i', j'])$'nün boyutları $i \leq i' \leq j \leq j'$ için $1$, aksi durumda $0$'dır.

| Komşular | Diziler | $\operatorname{End}_R(T)$ |
|---|---|---|
| $[1,1]$, $[1,2]$ | yok | boyut $6$, bileşkesi sıfırdan farklı bir sıra |
| $[1,2]$, $[2,2]$ | $[1,1] \to [1,2] \to [2,2]$ | boyut $5$, $[1,2]$'den çıkan iki ok |
| $[2,2]$, $[2,3]$ | $[1,1] \to [1,3] \to [2,3]$ ve $[1,2] \to [1,3] \oplus [2,2] \to [2,3]$ | boyut $5$, $[2,3]$'e giren iki ok |
| $[2,3]$, $[3,3]$ | $[1,1] \to [1,3] \to [2,3]$ ve $[1,2] \to [1,3] \to [3,3]$ | boyut $6$, bileşkesi sıfırdan farklı bir sıra |
| $[3,3]$, $[1,1]$ | $[1,2] \to [1,3] \to [3,3]$ | boyut $5$, bileşkesi $0$ olan bir sıra |

Son satır @ex:tdrf-tilting içindeki modüldür.
:::

::: solution exr:tdrf-duality-groups
Sonlu üreteçli bir grubun, sonlu ranklı iki serbest grupla bir çözülümü vardır, dolayısıyla mükemmel bir komplekstir. @thm:dcat-hereditary gereğince $C$, $H^i(C)[-i]$ komplekslerinin direkt toplamıdır. Bunların yalnızca sonlu sayıdası $0$'dan farklıdır, dolayısıyla $C$ mükemmeldir ve @thm:tdrf-perfect-dual gereğince $C \cong C^{\vee\vee}$'dir.

$H[-i]$'nin duali $\mathbf{R}\operatorname{Hom}(H, \mathbb{Z})[i]$'dir. Kohomolojisi $-i$ derecesinde $\operatorname{Hom}(H, \mathbb{Z})$, $1 - i$ derecesinde $\operatorname{Ext}^1(H, \mathbb{Z})$'dir. Dolayısıyla $n$ derecesi birinci grubu $i = -n$'den, ikincisini $i = 1 - n$'den alır.
:::

::: solution exr:tdrf-global-dimension
$\mathcal{F}(R)$, ipucundaki $X$ nesnelerinin sınıfı olsun. $P = R$ için koşul, $X$'in kohomolojisinin toplam boyutunun sonlu olduğunu söyler. Bu sağlanıyorsa koşul bütün mükemmel $P$'ler için sağlanır, çünkü $P$, $R$'den sonlu sayıda kaydırma, koni ve direkt toplam terimiyle kurulur. Türetilmiş bir denklik mükemmel kompleksleri korur (@thm:dcat-perfect), dolayısıyla $\mathcal{F}(R)$'yi $\mathcal{F}(S)$'ye gönderir.

$\operatorname{gl.dim} R$'nin ancak ve ancak $\mathcal{F}(R)$'deki bütün $X$ ve $Y$ için $\operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n])$ uzayı bütün büyük $n$'ler için $0$ ise sonlu olduğunu ileri sürüyoruz. İkinci koşul denklik altında değişmez, dolayısıyla bu iddia sonucu verir.

$\operatorname{gl.dim} R = d$ sonlu ise $X$ ve $Y$, $\mathcal{F}(R)$'de olsun. Kesmeyle, kaydırılmış modüllerden sonlu sayıda koniyle kurulurlar. Modüller için $n > d$ olduğunda $\operatorname{Hom}(M, N[n]) = \operatorname{Ext}^n_R(M, N) = 0$'dır. Dolayısıyla koşul sağlanır. Karşıtı için $X = Y$, basit modüllerin direkt toplamı olsun. O zaman bir $d$ için, $n > d$ olduğunda $\operatorname{Ext}^n_R(X, X) = 0$'dır. Sonlu boyutlu her $N$ modülünün, katmanları basit olan sonlu bir filtrasyonu vardır. Dolayısıyla sonlu boyutlu bütün $M$ ve $N$ için $\operatorname{Ext}^{d+1}_R(M, N) = 0$'dır. $P_\bullet \to M$ sonlu üreteçli projektif modüllerle bir çözülüm olsun ve $0 \to N \to P_d \to K \to 0$ onun $d$ derecesindeki parçası olsun; burada $K$, $P_{d-1}$'deki ($d = 0$ ise $M$'deki) görüntüdür. O zaman $\operatorname{Ext}^1_R(K, N) \cong \operatorname{Ext}^{d+1}_R(M, N) = 0$'dır. Dolayısıyla dizi parçalanır, $K$ projektiftir ve $\operatorname{pd} M \leq d$'dir. @thm:exto-cyclic-test gereğince global boyut en çok $d$'dir.
:::

::: solution exr:tdrf-broue
$k$, karakteristiği $2$ olan cebirsel kapalı bir cisim olsun. $k$ üzerindeki bir grup cebirinin basit modüllerinin sayısı, mertebesi tek sayı olan elemanların eşlenik sınıflarının sayısıdır.

$A_4$ grubunun, mertebesi $4$ olan $V$ normal alt grubu vardır. Normal bir $2$-alt grup, $2$ karakteristiğinde her basit modül üzerinde $1$ olarak etki eder. Dolayısıyla basit modüller, mertebesi $3$ olan devirli $A_4/V$ grubununkilerdir. Boyutu $1$ olan üç tane vardır. $V$'nin $A_4$'teki merkezleyicisi $V$'dir. Normal bir $2$-alt grup kendi merkezleyicisini içerdiğinde, $2$ karakteristiğindeki bir grup cebirinin yalnızca bir bloğu vardır.

$A_5$ grubunun, mertebesi tek sayı olan elemanlarının dört sınıfı vardır: birim eleman, mertebesi $3$ olan elemanlar ve mertebesi $5$ olan iki sınıf. Dolayısıyla dört basit modül vardır. $A_5$, $\mathrm{SL}_2(\mathbb{F}_4)$'e izomorftur ve bunların boyutları $1$, $2$, $2$ ve $4$'tür. Boyutu $4$ olan projektiftir, çünkü $4$, $60$ olan grup mertebesindeki tam $2$ kuvvetidir. Dolayısıyla kendi başına bir bloktur. Derecesi $3$ olan adi karakterlerin kısıtlaması $1 + 2$'dir, dolayısıyla boyutu $2$ olan iki modül esas bloktadır. Bu bloğun üç basit modülü vardır.

@exr:tdrf-k0 alıştırmasının gerektirdiği gibi, iki bloğun da $K_0$ grubu $\mathbb{Z}^3$'tür. $p = 2$ ve bu grup için sanı bilinen bir teoremdir. Anılan makalede sanı ve daha fazla örnek vardır.
:::

::: solution exr:tdrf-two-enhancements
$F$'nin $0$'dan farklı her homojen elemanı, $a \in K^\times$ olmak üzere $at^m$'dir, dolayısıyla tersinirdir. Bir cisim üzerindeki gibi, aralarında doğrusal bağıntı olmayan homojen elemanların maksimal bir kümesi bir tabandır. Dolayısıyla her dereceli modül serbesttir. $t$ ile çarpma $F[n] \cong F$ verir, dolayısıyla $\mathcal{T}$, $n$ periyodik derecede, sonlu ranklı dereceli $K$-vektör uzaylarının kategorisidir. Bu bir Abel kategorisidir ve bütün kısa tam diziler parçalanır.

Üçgenlenmiş bir yapıda $f\colon X \to Y$ olsun. $X = \ker f \oplus X'$ ve $Y = f(X) \oplus Y'$ yazın. $f$'nin üçgeni; $\ker f \to 0$'ın, $X' \to f(X)$ izomorfizmasının ve $0 \to Y'$'nün üçgenlerinin toplamıdır. TR1 ve TR2 gereğince bu üçünü kaydırma belirler. Dolayısıyla seçkin üçgenlerin sınıfı her üçgenlenmiş yapıda aynıdır.

İki zenginleştirmede de $F$'nin endomorfizmalarının kompleksi, kohomolojisi $F$ dereceli cebiri olan bir dg cebiridir, çünkü $\operatorname{Hom}_{\mathcal{T}}(F, F[m])$, $F$'nin $m$ derecesindeki parçasıdır. Fark, bir dg cebirinin kohomolojisi üzerinde bıraktığı yüksek çarpımlardadır. Makalenin örneğinde bir cebirin böyle çarpımı yoktur, ötekinin ise seçimlerin hiçbir değişikliğinin kaldırmadığı, $n + 2$ çarpanlı bir çarpımı vardır. Bunun için $K$ büyük olmalıdır. Makale, $K = k(x_1, \dots, x_{n+1})$ rasyonel fonksiyonlar cismini alır.
:::

::: solution exr:tdrf-dimensions
Program `examples/A10/tdrf` içindedir. $R$ üzerinde $i \geq 2$ olan bütün $\operatorname{Ext}^i$ grupları $0$'dır. $\operatorname{Hom}$ ve $\operatorname{Ext}^1$'in boyutları @exr:tdrf-five alıştırmasındakilerdir, dolayısıyla $\operatorname{Hom} \neq 0$ olan $15$ çift ve $\operatorname{Ext}^1 \neq 0$ olan $5$ çift vardır. $T$'nin $[1, 1]$, $[1, 3]$, $[3, 3]$ toplam terimleri için bütün $\operatorname{Ext}^1$ grupları $0$'dır. $R/ke_{13}$ üzerinde program ek olarak $\operatorname{Ext}^2(S_3, S_1) = k$'yi bulur ve $2$ derecesinde başka hiçbir grup bulmaz.
:::

::: solution exr:tdrf-lean
```lean
import Mathlib

open CategoryTheory

variable {C D H : Type*} [Category C] [Category D] [Category H]

theorem right_derived_unique {F : C ⥤ H} {L : C ⥤ D} (W : MorphismProperty C)
    [L.IsLocalization W] (RF RF' : D ⥤ H) (α : F ⟶ L ⋙ RF) (β : F ⟶ L ⋙ RF')
    [RF.IsRightDerivedFunctor α W] [RF'.IsRightDerivedFunctor β W] :
    Nonempty (RF ≅ RF') :=
  ⟨Functor.rightDerivedUnique RF RF' α β W⟩
```
Sınıf, $\alpha$'nın `RF`'yi, $F$'nin `L` yerelleştirme funktörü boyunca sol Kan genişlemesi yaptığını söyler. İzomorfizma, evrensel özelliğin verdiğidir.
:::

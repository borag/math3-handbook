---
title: "Çözümler"
source: content/A10-homological-algebra/04-derived-functors/solutions.md
source_hash: "892c2753"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drvf-opening
1. $sa = -a$ olan elemanlar $(u, -u)$'lardır. $a' = (x, y)$ için $sa' - a' = (y - x, x - y)$'dir ve bu, onların hepsini verir. Demek ki $T^1(A) = 0$'dır.
2. $sa = -a$ olsun ve $a'$, $2a' = -a$ olan eleman olsun. O zaman $2(sa' - a') = a + a = 2a$'dır, dolayısıyla $sa' - a' = a$'dır.
:::

::: answer chk:drvf-derived
1. $R^1F(M) \cong M/2M = 0$'dır. Ayrıca $M$ injektiftir.
2. $0 \to P_1 \to P_0 \to M \to 0$ serbest gruplarla tam olsun. $2$ ile çarpma için yılan lemması gereğince $P_1/2P_1 \to P_0/2P_0$'ın çekirdeği $\{m \in M : 2m = 0\}$'dır. Demek ki bu $L_1G(M)$'dir ve $i \geq 2$ için $L_iG = 0$'dır.
3. $F$ onu bir kısa tam diziye gönderir.
:::

::: answer chk:drvf-universal
1. İki yandan tam bir funktörün türetilmiş funktörleri $0$ olduğundan, @cor:drvf-universal gereğince yalnızca her $i > 0$ için $T^i = 0$ olanı.
2. Kompleks $\mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \cdots$'dur. Demek ki gruplar $0$ derecesinde $\mathbb{Z}$, tek sayı olan derecelerde $0$, $2$'den başlayarak çift sayı olan derecelerde $\mathbb{Z}/2$'dir.
3. Yalnızca $S^i(B) \to S^i(C) \to S^{i+1}(A)$ bileşkesi $0$ olmalıdır. Tamlık $T$ için kullanılır.
:::

::: answer chk:drvf-acyclic
1. $M = 2M$ olanlar; örneğin $3$ ile bölünebilir olmayan $\mathbb{Z}[1/2]$.
2. $2$ ile çarpma örten olduğundan sağdaki iki terim de asikliktir. $F$, $0 \to \mathbb{Z}/2$'yi verir. Demek ki $R^1F(\mathbb{Z}) = \mathbb{Z}/2$'dir ve öteki gruplar $0$'dır.
3. İspat, $Z^i(C) = 0$ olan bir yerden başlar. $\mathbb{Z}/4$ üzerindeki $\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \cdots$ ve $F = \operatorname{Hom}(\mathbb{Z}/2, -)$ için terimler injektiftir ve $F(C)$'nin terimleri $\mathbb{Z}/2$, bütün dönüşümleri $0$'dır.
:::

::: answer chk:drvf-lim
1. Bütün dönüşümler izomorfizmadır, dolayısıyla $\lim = \mathbb{Q}$ ve $R^1\lim = 0$'dır.
2. Hayır. Her $n$ için $x_n = 8x_{n+3} = 0$'dır.
3. Her $n$ için $x_n = -1$.
:::

::: answer chk:drvf-sheaf
1. $\mathcal{G}/\mathcal{F}$'nin her global kesiti, $\mathcal{G}$'nin bir global kesitinin görüntüsüdür.
2. $0$'dır. $U$ üzerinde esas logaritma, $z$'nin sürekli bir logaritmasıdır ve $\delta$ kısıtlamayla değişmelidir.
3. Bir kesit, yalnızca $x$'teki filizi $0$ ise $x$'in yakınında $0$'dır. $\underline{\mathbb{Z}}$'nin $1$ sabit kesiti hiçbir noktanın yakınında $0$ değildir.
:::

::: answer chk:drvf-flasque
1. Hayır. $(0, 1) \cup (2, 3)$ üzerinde, ilk aralıkta $0$ ve ikincisinde $1$ olan kesit genişlemez.
2. $U \cap V = \varnothing$'nin grupları $0$'dır. Demek ki her $i$ için $H^i(X, \mathcal{F}) \cong H^i(U, \mathcal{F}) \oplus H^i(V, \mathcal{F})$'dir.
3. $Z$'nin sınır noktalarında $i_\ast\mathcal{G}$'nin saplarının $0$ olması gerekmez ve $i_\ast$'ın iki yandan tam olması gerekmez.
:::

::: answer chk:drvf-circle
1. Lebesgue sayısında. Bu sayı sonlu sayıda parçaya bir kesme verir, dolayısıyla tümevarım sona erer.
2. Kesişim, kesişmeyen iki açık yayın birleşimidir ve bir açık yay bir açık aralığa homeomorftur. Demek ki $H^0(U \cap V, A) = A \oplus A$'dır ve dizi kapalı yaylarınkiyle aynıdır. $H^1(S^1, A) \cong A$'dır.
3. Doğru parçalarından ikisi bir aralık oluşturur. Üçüncüsü onunla bir noktada kesişir. @prop:drvf-mayer-vietoris-closed ve $L_{k+1}$ için verilen argüman gereğince $H^0(X, A) = A$'dır ve öteki bütün gruplar $0$'dır.
:::

## Alıştırmalar

::: solution exr:drvf-exact
$F(\mathbb{Q}) = \mathbb{Q}$ ve $F(\mathbb{Q}/\mathbb{Z}) = 0$'dır. Demek ki $R^0F(\mathbb{Z}) = \mathbb{Q} = F(\mathbb{Z})$'dir ve öteki bütün $R^iF(\mathbb{Z})$'ler $0$'dır. $\mathbb{Q}$ düz olduğundan funktör iki yandan tamdır ve iki yandan tam bir funktör için $F(I)$, $F(A)$'nın bir çözülümüdür.
:::

::: solution exr:drvf-injective
1. $0$ derecesinde $I$ olan kompleks, $I$'nın bir injektif çözülümüdür. Demek ki $R^0F(I) = F(I)$'dır ve $i > 0$ için $R^iF(I) = 0$'dır.
2. $R^iF$ toplamsaldır, dolayısıyla $R^iF(A)$, $R^iF(A \oplus A') = 0$'ın bir direkt toplam terimidir.
:::

::: solution exr:drvf-constant-tower
Dönüşümler $1$ iken limit $M$'dir ve dönüşümler örten olduğundan $R^1\lim = 0$'dır. Dönüşümler $0$ iken $\Delta$, $\prod M_n$'nin birim dönüşümüdür. Demek ki iki grup da $0$'dır.
:::

::: solution exr:drvf-flasque-sections
1. $\mathcal{F}(X) \to \mathcal{F}(V) \to \mathcal{F}(U)$ bileşkesi örtendir, dolayısıyla ikinci dönüşüm de örtendir.
2. Demet koşulu gereğince $U \cup V$ üzerinde ikisini de genişleten bir kesit vardır. $\mathcal{F}$ gevşek olduğundan bu kesit $X$'e genişler.
:::

::: solution exr:drvf-hom
$F(M) = \{m \in M : nm = 0\} \oplus M$'dir. İkinci toplam terimi $M$'nin iki yandan tam bir funktörüdür ve türetilmiş funktörler $F$'de toplamsaldır. İlk toplam terimi için, $2$'nin yerine $n$ ile, @ex:drvf-two-torsion örneğindeki gibi akıl yürütürüz. Demek ki $R^1F(M) \cong M/nM$'dir ve $i \geq 2$ için $R^iF(M) = 0$'dır.
:::

::: solution exr:drvf-shifting
$C^0 = A$ olsun, $0 < j < n$ için $C^j$, $Q^{j-1} \to Q^j$'nin görüntüsü olsun ve $C^n = C$ olsun. O zaman $0 \leq j < n$ için $0 \to C^j \to Q^j \to C^{j+1} \to 0$ tamdır. @eq:drvf-long dizisinde $i \geq 1$ olan $R^iF(Q^j)$ terimleri $0$'dır. Demek ki $i \geq 1$ için $R^iF(C^{j+1}) \cong R^{i+1}F(C^j)$'dir. $n$ adımdan sonra $R^iF(C) \cong R^{i+n}F(A)$ olur. $n - 1$ adımdan sonra $R^nF(A) \cong R^1F(C^{n-1})$ olur ve bu, $F(Q^{n-1}) \to F(C)$'nin koçekirdeğidir.
:::

::: solution exr:drvf-mittag-leffler
$M'_n$, bütün büyük $k$'ler için $M_k \to M_n$'nin görüntüsü olsun. Hem $n$ hem $n + 1$ için büyük olan bir $k$ alın. O zaman $M_k \to M'_{n+1} \to M'_n$ örtendir, dolayısıyla $M'$ kulesinin dönüşümleri örtendir ve @thm:drvf-lim gereğince $R^1\lim M'_n = 0$'dır.

$N_n = M_n/M'_n$ olsun. Her $n$ için $N_k \to N_n$ dönüşümü bütün büyük $k$'ler için $0$'dır. Verilen $y$ için $x_n$, $y_n, y_{n+1}, y_{n+2}, \dots$'nin $N_n$'deki görüntülerinin toplamı olsun. Toplam sonludur ve $x_n - f_n(x_{n+1}) = y_n$'dir. Demek ki $R^1\lim N_n = 0$'dır. Şimdi @eq:drvf-lim-sequence gereğince $R^1\lim M'_n \to R^1\lim M_n \to R^1\lim N_n$ tamdır, dolayısıyla $R^1\lim M_n = 0$'dır.
:::

::: solution exr:drvf-skyscraper
$X$'ten $U$'ya kısıtlama, $x \in U$ ise $E$'nin birim dönüşümü, değilse $E \to 0$ dönüşümüdür. İkisi de örtendir. Demek ki $H^0(X, x_\ast E) = E$'dir ve $i > 0$ için $H^i(X, x_\ast E) = 0$'dır. $x$'in kapalı olduğunu kullanmadık.
:::

::: solution exr:drvf-irreducible
Boş olmayan bir $U$ açık kümesi bağlantılıdır, çünkü boş olmayan ve kesişmeyen iki açık kümenin birleşimi değildir. Demek ki $U$ üzerindeki yerel sabit bir fonksiyon sabittir, $\underline{A}(U) = A$'dır ve $X$'ten $U$'ya kısıtlama birim dönüşümdür. $U = \varnothing$ için hedef $0$'dır. Demek ki $H^0(X, A) = A$'dır ve $i > 0$ için $H^i(X, A) = 0$'dır.
:::

::: solution exr:drvf-discrete
@prop:shv-discrete gereğince $\mathcal{F}(X) = \prod_x \mathcal{F}_x$'tir. Bu, $\mathcal{F}$'nin iki yandan tam bir funktörüdür. Demek ki $H^0(X, \mathcal{F}) = \prod_x \mathcal{F}_x$'tir ve öteki gruplar $0$'dır.
:::

::: solution exr:drvf-figure-eight
$Z_1$ ve $Z_2$ çemberler olsun. Kapalıdırlar ve bir $p$ noktasında kesişirler. $H^0(Z_1, \mathbb{Z}) \oplus H^0(Z_2, \mathbb{Z}) \to H^0(\{p\}, \mathbb{Z})$ dönüşümü $(x, y) \mapsto x - y$'dir. Örtendir ve çekirdeği $\mathbb{Z}$'dir. Demek ki @eq:drvf-mayer-vietoris-closed ve @prop:drvf-circle gereğince $H^0(X, \mathbb{Z}) = \mathbb{Z}$ ve $H^1(X, \mathbb{Z}) \cong \mathbb{Z}^2$'dir, $i \geq 2$ için de $H^i(X, \mathbb{Z}) = 0$'dır. $n$ çember için çemberleri birer birer ekleyin. Aynı argüman $H^1 \cong \mathbb{Z}^n$ verir.
:::

::: solution exr:drvf-finite-dimensional
1. $M_n$'deki görüntüler, sonlu boyutlu bir uzayın alt uzaylarının azalan bir zincirini oluşturur, dolayısıyla zincir bir yerden sonra sabittir. @prop:drvf-mittag-leffler önermesini kullanın.
2. 1\. madde gereğince $R^1\lim H^{i-1}(C_n) = 0$'dır. @eq:drvf-milnor dizisini kullanın.
3. $V$'nin tabanı $e_0, e_1, \dots$ olsun ve $M_n$, $j \geq n$ olan $e_j$'lerin gerdiği uzay olsun; dönüşümler içermeler olsun. $0 \to M_n \to V \to V/M_n \to 0$ dizisi $R^1\lim M_n$'nin $V \to \lim V/M_n$'nin koçekirdeği olduğunu gösterir. Limit bütün sonsuz $\sum c_je_j$ toplamlarından, $V$ ise sonlu olanlardan oluşur.
:::

::: solution exr:drvf-extension-by-zero
1. İkinci dönüşüm saplar üzerinde örtendir: $x \in Z$'de $\mathcal{F}_x$'in birim dönüşümüdür ve $x \in U$'da hedefi $0$'dır. Demek ki çekirdeğin sapı $x \in U$ için $\mathcal{F}_x$, $x \in Z$ için $0$'dır.
2. @prop:drvf-closed ile dizi $\cdots \to H^n(X, j_!(\mathcal{F}|_U)) \to H^n(X, \mathcal{F}) \to H^n(Z, \mathcal{F}) \to H^{n+1}(X, j_!(\mathcal{F}|_U)) \to \cdots$'dur.
3. Burada $Z = \{0, 1\}$'dir ve dizi $\mathbb{Z} \to \mathbb{Z}^2 \to H^1(X, j_!(\mathcal{F}|_U)) \to H^1([0, 1], \mathbb{Z}) = 0$'ı içerir; burada ilk dönüşüm $x \mapsto (x, x)$'tir. Demek ki grup $\mathbb{Z}$'dir. Ama @thm:drvf-interval gereğince $H^1(U, \mathbb{Z}) = 0$'dır. $j_!$ funktörü kohomolojiyi korumaz.
:::

::: solution exr:drvf-products
$A_j \to I_j$ injektif çözülümler olsun. İnjektif nesnelerin bir çarpımı injektiftir ve çarpımlar tamlığı korur, dolayısıyla $\prod A_j \to \prod I_j$ bir injektif çözülümdür. Demek ki çarpımlar $\mathcal{B}$'de tamlığı koruduğundan $R^iF(\prod A_j) = H^i(\prod F(I_j)) = \prod H^i(F(I_j))$'dir. $\mathcal{A}$'da çarpımlar tamlığı korumuyorsa $\prod I_j$'nin bir çözülüm olması gerekmez.
:::

::: solution exr:drvf-countable
1. $M_{n+k}$'nin $G = M_n$'deki $A_k$ görüntülerinin sabitleşmediği bir $n$ vardır. $k \mapsto M_{n+k}$ kulesinin $\lim$'i ve $R^1\lim$'i $M$'ninkilerle aynıdır, çünkü eksik kalan sonlu sayıda $x_j$'yi sonradan seçebiliriz. Bu kuleden $A$ kulesine örten bir dönüşüm vardır. $R^2\lim = 0$ olduğundan $R^1\lim$ örten dönüşümleri korur.
2. $G$ sabit kulesi için $R^1\lim = 0$'dır. Demek ki $0 \to A_k \to G \to G/A_k \to 0$ için @eq:drvf-lim-sequence koçekirdeği verir. $G/A_{k+1} \to G/A_k$ dönüşümleri örtendir ve sonsuz tanesinin çekirdeği $0$'dan farklıdır. Demek ki sonsuz sayıda adımda, limitin bir elemanının sıradaki bileşeni için en az iki seçim vardır ve $\lim G/A_k$ sayılamazdır. $G$'nin görüntüsü sayılabilirdir. Demek ki koçekirdek sayılamazdır. Koşul sağlanıyorsa @prop:drvf-mittag-leffler önermesini kullanın.
3. $(g_n)$, $(x_n)$ üzerinde $g_n x_n f_n(g_{n+1})^{-1}$ ile etki etsin. Yörüngeler, taban noktası olan bir küme oluşturur. 1\. madde, bu kümenin örten dönüşümleri korumasını gerektirir; bu elle kontrol edilir. 2\. maddede $A_k$ alt gruplarının normal olması gerekmez, dolayısıyla yan kümelerin $G/A_k$ kümeleriyle ve $G$'nin bunların limiti üzerindeki etkisiyle çalışılır. Sayma argümanı geçerli kalır.
:::

::: solution exr:drvf-directed
1. $m$ en büyük eleman ise $\lim M = M_m$'dir ve bu, $M$'nin iki yandan tam bir funktörüdür.
2. Tamlık her konumda ayrı ayrı test edildiğinden kısıtlama iki yandan tamdır ve limiti korur. Bir $N$ kulesi için $(LN)_i = N_{n(i)}$ olsun; burada $n(i)$, $i \leq i_n$ olan en küçük $n$'dir. $i \leq i'$ için $n(i) \leq n(i')$'dir ve bu, dönüşümleri verir. Bir $LN \to M$ morfizması, $N$'den $M$'nin kısıtlamasına giden bir morfizmayla aynı şeydir: $N_{n(i)}$'yi $M_{i_{n(i)}}$'ye, sonra $M_i$'ye gönderin. Demek ki $L$, kısıtlamanın sol eşleniğidir ve iki yandan tamdır. @prop:resl-adjoint gereğince kısıtlama injektif sistemleri korur. @prop:drvf-exact-composite gereğince $I$ üzerindeki $R^i\lim$, kısıtlanmış kulenin $R^i\lim$'idir ve bu, @thm:drvf-lim gereğince $i \geq 2$ için $0$'dır.
3. $\aleph_n$, $I$'nın her elemanı kendi elemanlarından birinin altında olan bir alt kümenin en küçük büyüklüğü olsun. Makalenin A teoremi, sıfırdan farklı her halka üzerinde, bir modül sistemi için $R^i\lim$'in $0$ olmadığı son derecenin $n + 1$ olduğunu söyler. 2\. madde $n = 0$ durumudur. Bu büyüklük sürekliliğin büyüklüğü ise yanıt, sürekliliğin kardinaller arasındaki yerine bağlıdır ve alışılmış aksiyomlar bunu belirlemez. Raporunuz, makalenin $n + 1$ derecesine ulaşan bir sistemi nasıl bulduğunu söylemelidir.
:::

::: solution exr:drvf-compute-finite
Bir demet yalnızca açık kümelerin kısmi sıralamasına bağlıdır. İki noktanın açık komşulukları aynı ise bunlardan birini çıkarmak bu sıralamayı değiştirmez. Demek ki farklı noktaların farklı $U_x$ kümeleri olduğunu varsayabiliriz. $1$, $2$, $3$ ve $4$ noktalı kısmi sıralamaların sayısı, izomorfizma farkıyla, sırasıyla $1$, $2$, $5$ ve $16$'dır. `TestSmallSpaces` testi bunları listeler. Bunlardan yalnızca birinin, pozitif dereceli ve $0$ olmayan bir grubu vardır: @ex:drvf-finite-circle örneğindeki, $H^1 = \mathbb{F}_2$ olan çember. Bütün durumlarda $\dim H^0$, bağlantılı bileşenlerin sayısıdır.
:::

::: solution exr:drvf-lean-zero
Mathlib'de bu izomorfizma vardır.

```lean
import Mathlib

open CategoryTheory

example {C D : Type*} [Category C] [Category D] [Abelian C] [Abelian D]
    [EnoughInjectives C] (F : C ⥤ D) [F.Additive]
    [Limits.PreservesFiniteLimits F] :
    Nonempty (F.rightDerived 0 ≅ F) :=
  ⟨F.rightDerivedZeroIsoSelf⟩
```
:::

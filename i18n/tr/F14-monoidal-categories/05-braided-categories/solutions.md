---
title: Çözümler
source: content/F14-monoidal-categories/05-braided-categories/solutions.md
source_hash: "cbbec948"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:brcr-opening
1. Üstteki çaprazlamada $A$'nın ipi, alttaki çaprazlamada $B$'nin ipi öndedir.
2. Altı çift vardır ve her çift sırasını bir kez değiştirir. İşaret $(-1)^6 = 1$'dir.
3. Altı. Bir yer değiştirme yalnızca bir çiftin sırasını değiştirir ve altı çiftin hepsi sırasını değiştirmelidir.
:::

::: answer chk:brcr-braidings
1. $I \otimes I$'nın birim morfizmasıdır. @prop:brcr-unit gereğince $\lambda_I \circ \sigma_{I, I} = \rho_I$'dır ve $\lambda_I = \rho_I$ olur.
2. İki. Bir bikarakter $\chi(1, 1)$ ile belirlenir ve $\chi(1, 1)^2 = \chi(1, 0) = 1$ olur. Demek ki $\chi(1, 1) = \pm 1$'dir. $\chi(1, 1)^2 = 1$ olduğundan her ikisi de simetridir.
3. $S_3$ grubu değişmeli değildir. Demek ki @prop:brcr-bicharacters içindeki madde 1, örgü olmadığını söyler.
:::

::: answer chk:brcr-braid-group
1. Önce $s_2$ harfi etki eder. Demek ki $1 \mapsto 1 \mapsto 2$, $2 \mapsto 3 \mapsto 3$ ve $3 \mapsto 2 \mapsto 1$ olur ve $\pi(s_1 s_2) = (1\ 2\ 3)$'tür. 3 numaralı yerden gelen ip her iki çaprazlamada da alttadır.
2. $s_1^2 \cdot x_1 = s_1 \cdot x_2 = x_2^{-1} x_1 x_2$ olur. $s_1^2 \cdot x_2 = s_1 \cdot (x_2^{-1} x_1 x_2)$ ise $(x_2^{-1} x_1^{-1} x_2) \, x_2 \, (x_2^{-1} x_1 x_2) = x_2^{-1} x_1^{-1} x_2 x_1 x_2$'dir. $n = 2$ için bu tam burgudur ve $X = x_1 x_2$ ile her iki sonuç $X^{-1} x_i X$'tir.
3. Yalnızca $b = 1$. $b = s_1^k$, $x_1$'i sabit bıraksın. $X = x_1 x_2$'yi de sabit bırakır, dolayısıyla $x_2$'yi ve bütün $F_2$'yi sabit bırakır. O zaman $s_1^{2k}$ de aşikâr etki eder ve $X^k$, $x_1$ ile değişmelidir. Bir serbest grupta bu yalnızca $k = 0$ için geçerlidir.
:::

::: answer chk:brcr-symmetric-group
1. $j = 3$ ve $k = 1$ ile ispatın dördüncü durumu gereğince $s_3 p_1 = s_3 s_1 s_2 s_3 = s_1 s_3 s_2 s_3 = s_1 s_2 s_3 s_2 = p_1 s_2$ olur. Demek ki $h = s_2$'dir.
2. Burada $p_1 = s_1 s_2$, $p_2 = s_2$ ve $p_3 = 1$'dir. Altı eleman $s_1 s_2$, $s_1 s_2 s_1$, $s_2$, $s_2 s_1$, $1$ ve $s_1$'dir.
:::

::: answer chk:brcr-coherence
1. @eq:brcr-block gereğince $\beta_{2, 2} = (\beta_{1, 2} \otimes 1)(1 \otimes \beta_{1, 2}) = s_2 s_1 \, s_3 s_2$'dir. Permütasyon $1 \mapsto 3$, $2 \mapsto 4$, $3 \mapsto 1$, $4 \mapsto 2$'dir.
2. $a \, b$ için permütasyon aşikâr olmalıdır, dolayısıyla bunlar $s_1^2$'nin kuvvetleridir. $a \, a$ için bunlar $B_2$'nin bütün elemanlarıdır.
3. Ancak ve ancak $\sigma_{B, A} \circ \sigma_{A, B} = 1$ ise. İp örgüleri $s_1$ ve $s_1^{-1}$'dir. Simetrik bir kategoride her zaman eşittirler.
:::

::: answer chk:brcr-symmetric
1. $xy = -yx$ olduğundan $xyx = -y x x = -y x^2$ olur. $x$'in paritesi tek olduğundan $x^2 = -x^2$, dolayısıyla $x^2 = 0$ olur.
2. $\lambda_I$ çarpımıyla $I$ birim nesnesidir. Bir $I \to M$ monoid morfizması birimi korur, dolayısıyla $\eta_M$'dir.
3. Yalnızca $M \otimes N$'nin değişmeli olduğunun ispatında. Öbür adımlar, $M$ ve $N$ için bir monoidin yasalarını ve $P$'nin değişmeli olmasını kullanır.
:::

::: answer chk:brcr-copy
1. $p = 0$ ve $p = 1$ için. Kopya $(p, 0, 0, 1 - p)$, iki para ise $(p^2, p(1 - p), p(1 - p), (1 - p)^2)$ verir. Bunlar ancak ve ancak $p(1 - p) = 0$ ise aynıdır.
2. Her iki doğallık eşitliğini de. $f(e_1) = e_1 + e_2$ olsun. O zaman $\Delta(f(e_1)) = e_1 \otimes e_1 + e_2 \otimes e_2$ olur, ama $f(e_1) \otimes f(e_1)$'de $e_1 \otimes e_2$ ve $e_2 \otimes e_1$ terimleri de vardır. Ayrıca $\varepsilon(f(e_1)) = 1 + 1$'dir, ama $\varepsilon(e_1) = 1$'dir.
3. Evet. @thm:brcr-fox içindeki ispat yalnızca $\operatorname{del}$'in doğallığını ve $\operatorname{del}_I = 1$ eşitliğini kullanır.
:::

::: answer chk:brcr-center
1. İki yerde. $\delta_X$ dönüşümleri $X$'e göre doğaldır, çünkü $\gamma_X$ ve $\gamma'_X$ öyledir. Örgünün merkezin bir morfizması olduğunun ispatı, $\gamma$'nın $\gamma'_X \colon Z' \otimes X \to X \otimes Z'$ morfizması için doğallığını kullanır.
2. $g = 1$ için @eq:brcr-crossed koşulu boştur. Demek ki $V$, $G$'nin bir doğrusal etkisi olan bir vektör uzayı, yani $G$'nin bir temsilidir.
3. Önce $\sigma(v \otimes w) = w \otimes h^{-1} v$ olur. $G$ değişmeli olduğundan $h^{-1} v$'nin derecesi $g$'dir. Demek ki ikinci adım $h^{-1} v \otimes g^{-1} w$ verir.
:::

## Alıştırmalar

::: solution exr:brcr-four-braids
Bir $p$ permütasyonunu $p(1), p(2), p(3), p(4)$ listesi olarak yazarız ve önce son harf etki eder.

- $s_1 s_2 s_3$'ün üs toplamı 3, permütasyonu $2, 3, 4, 1$'dir.
- $s_1 s_2^{-1} s_1 s_2^{-1}$'in üs toplamı 0'dır. $s_1 s_2^{-1}$'in permütasyonu $2, 3, 1, 4$, bunun karesi $3, 1, 2, 4$'tür.
- $s_2^2$'nin üs toplamı 2, permütasyonu $1, 2, 3, 4$'tür.
- $s_1 s_3^{-1} s_2$'nin üs toplamı 1'dir. $1 \mapsto 1 \mapsto 1 \mapsto 2$, $2 \mapsto 3 \mapsto 4 \mapsto 4$, $3 \mapsto 2 \mapsto 2 \mapsto 1$ ve $4 \mapsto 4 \mapsto 3 \mapsto 3$ elde ederiz. Permütasyon $2, 4, 1, 3$'tür.
:::

::: solution exr:brcr-unit-strict
Katı bir kategoride $I \otimes I = I$'dır. $A$, $I$, $I$ için birinci altıgen $\sigma_{A, I} = (1_I \otimes \sigma_{A, I}) \circ (\sigma_{A, I} \otimes 1_I) = \sigma_{A, I} \circ \sigma_{A, I}$'dır. Bir örgü tersinirdir, dolayısıyla $\sigma_{A, I} = 1_A$ olur.
:::

::: solution exr:brcr-klein-signs
$x$ ve $y$ üreteçler olsun. Bir bikarakter $\chi(x, x)$, $\chi(x, y)$, $\chi(y, x)$ ve $\chi(y, y)$ dört değeriyle belirlenir. Dört işaretin her seçimi mümkündür: $a = x^{i} y^{j}$ ve $b = x^{k} y^{l}$ ise $\chi(x, x)^{ik} \chi(x, y)^{il} \chi(y, x)^{jk} \chi(y, y)^{jl}$ çarpımı yalnızca üslerin 2 modülüne göre değerlerine bağlıdır ve @eq:brcr-bicharacter eşitliklerini sağlar. Demek ki $2^4 = 16$ tane vardır. Ancak ve ancak bütün $a, b$ için $\chi(a, b) \, \chi(b, a) = 1$ ise bir simetri elde ederiz. İşaretler için bu $\chi(a, b) = \chi(b, a)$ der, yani $\chi(x, y) = \chi(y, x)$. Bunlardan $2^3 = 8$ tane vardır.
:::

::: solution exr:brcr-conjugate
Örgü bağıntısı $(s_1 s_2) s_1 = s_2 (s_1 s_2)$'dir. Demek ki $(s_1 s_2) \, s_1 \, (s_1 s_2)^{-1} = s_2$ olur.
:::

::: solution exr:brcr-inverse-braiding
$\bar\sigma_{A, B} \colon A \otimes B \to B \otimes A$ dönüşümleri izomorfizmadır. $\sigma_{B, A}$ ve $\sigma_{B', A'}$ için @eq:brcr-natural doğallık eşitliğinin tersini alırsak $\bar\sigma$ için olanı elde ederiz. $B$, $C$, $A$ için ikinci altıgenin tersi şudur:
$$ \bar\sigma_{A, B \otimes C} = \sigma_{B \otimes C, A}^{-1} = \bigl( (\sigma_{B, A} \otimes 1_C) \circ (1_B \otimes \sigma_{C, A}) \bigr)^{-1} = (1_B \otimes \bar\sigma_{A, C}) \circ (\bar\sigma_{A, B} \otimes 1_C) . $$
Bu, $\bar\sigma$ için birinci altıgendir. Aynı şekilde $\sigma$ için birinci altıgen, $\bar\sigma$ için ikincisini verir. $\bar\sigma_{A, B} = \sigma_{A, B}$ eşitliği $\sigma_{B, A} \circ \sigma_{A, B} = 1$ der. Bu, simetrinin tanımıdır.
:::

::: solution exr:brcr-abelianized
$Q$, $B_n$'nin en büyük değişmeli bölüm grubu olsun. $Q$ içinde $s_i s_{i + 1} s_i = s_{i + 1} s_i s_{i + 1}$ örgü bağıntısı $s_i = s_{i + 1}$ verir. Demek ki $Q$ bir tek $s$ elemanıyla, bütün $s_i$'lerin görüntüsüyle üretilir. $e \colon B_n \to \mathbb{Z}$ üs toplamı değişmeli bir gruba gider, dolayısıyla $s^k \mapsto k$ olan bir $Q \to \mathbb{Z}$ homomorfizması verir. Bu bir izomorfizmadır.
:::

::: solution exr:brcr-pure-three
Bir çekirdek normaldir ve $\pi(s_1^2) = \pi(s_2^2) = 1$'dir. Demek ki üç eleman da $N$'dedir. @eq:brcr-sl2 ile $\operatorname{SL}_2(\mathbb{Z})$ içindeki görüntüleri şunlardır:
$$ P^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} , \qquad Q^2 = \begin{pmatrix} 1 & 0 \\ -2 & 1 \end{pmatrix} , \qquad Q P^2 Q^{-1} = \begin{pmatrix} 3 & 2 \\ -2 & -1 \end{pmatrix} . $$
Demek ki farklıdırlar. $N$'nin indeksi, $S_3$ görüntüsünün mertebesidir, yani 6'dır.
:::

::: solution exr:brcr-two-three
$a = s_1 s_2 s_1 = s_2 s_1 s_2$'dir. Demek ki $a^2 = (s_1 s_2 s_1)(s_2 s_1 s_2) = (s_1 s_2)^3 = b^3$ olur. Bu eleman $a$ ile ve $b$ ile değişmelidir. $s_1 = b^{-1} a$ ve $s_2 = s_1^{-1} b = a^{-1} b^2$ olduğundan $a$ ve $b$ elemanları $B_3$'ü üretir. Demek ki $a^2$ merkezîdir.

$\Gamma = \langle a, b \mid a^2 = b^3 \rangle$ olsun. Hesap, @thm:pres-dyck gereğince bir $\Gamma \to B_3$ homomorfizması verir. $\Gamma$ içinde $t_1 = b^{-1} a$ ve $t_2 = a^{-1} b^2$ alın. O zaman $t_1 t_2 = b^{-1} b^2 = b$ olur, dolayısıyla $t_1 t_2 t_1 = b \, b^{-1} a = a$ ve $t_2 t_1 t_2 = a^{-1} b^2 \, b = a^{-1} b^3 = a$ olur. Demek ki $s_i \mapsto t_i$ olan bir $B_3 \to \Gamma$ homomorfizması vardır. Her iki bileşke üreteçleri sabit bırakır, dolayısıyla iki grup izomorftur.
:::

::: solution exr:brcr-opposite
$\sigma = \sigma_{M, M}$ ve $\mu' = \mu \circ \sigma$ yazın. Doğallık gereğince $\sigma \circ (\mu \otimes 1) = (1 \otimes \mu) \circ \sigma_{M \otimes M, M}$ ve $\sigma \circ (1 \otimes \mu) = (\mu \otimes 1) \circ \sigma_{M, M \otimes M}$ olur. Altıgenler, sağdaki iki örgüyü $\sigma_1 = \sigma \otimes 1$ ve $\sigma_2 = 1 \otimes \sigma$'nın çarpımları olarak yazar. Demek ki
$$ \mu' \circ (\mu' \otimes 1) = \mu \circ (1 \otimes \mu) \circ \sigma_1 \sigma_2 \sigma_1 , \qquad \mu' \circ (1 \otimes \mu') = \mu \circ (\mu \otimes 1) \circ \sigma_2 \sigma_1 \sigma_2 . $$
olur. Bunlar, $\mu$ için birleşme yasası ve @thm:brcr-yang-baxter gereğince eşittir. Birim için, doğallık ve @prop:brcr-unit gereğince $\sigma \circ (\eta \otimes 1) = 1 \otimes \eta$ olur. Demek ki $\mu' \circ (\eta \otimes 1) = \mu \circ (1 \otimes \eta) = 1$'dir ve öbür taraf benzerdir. $\sigma^{-1}$ için, aynı sonucu @exr:brcr-inverse-braiding içindeki $\bar\sigma$ örgüsü için kullanın.
:::

::: solution exr:brcr-super-tensor
$e = x \otimes 1$ ve $f = 1 \otimes x$ olsun. O zaman $e^2 = f^2 = 1$ olur. @eq:brcr-tensor-monoid gereğince $e f = x \otimes x$ ve, $x$, $x$'in ötesine geçtiği için, $f e = - x \otimes x$ olur. Demek ki $A \otimes A$'nın tabanı $1, e, f, ef$, bağıntıları $e^2 = f^2 = 1$ ve $fe = -ef$'dir. Şu matrisler
$$ E = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} , \qquad F = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \qquad E F = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} $$
aynı bağıntıları sağlar. Demek ki $e \mapsto E$, $f \mapsto F$ bir $A \otimes A \to M_2(K)$ cebir homomorfizması verir. $1, E, F, EF$ matrisleri, $2 \neq 0$ olduğundan doğrusal bağımsızdır. Demek ki bu bir izomorfizmadır.

Takasla $e$ ve $f$ birbiriyle değişmelidir ve değişmeli bir cebir elde ederiz. Çin kalan teoremi gereğince, derecelenmesi olmayan bir cebir olarak $A \cong K \times K$ olur, dolayısıyla sonuç, bileşen bileşen çarpımla $K^4$'tür.
:::

::: solution exr:brcr-deterministic
$f \colon X \to Y$ bir morfizma olsun. $\operatorname{copy}_Y \circ f$'nin $x$ ve $(y, y')$ için elemanı, $y = y'$ ise $f(y \mid x)$, değilse 0'dır. $(f \otimes f) \circ \operatorname{copy}_X$'in elemanı $f(y \mid x) \, f(y' \mid x)$'tir. Bunlar aynıysa $y \neq y'$ için $f(y \mid x) \, f(y' \mid x) = 0$ olur. Demek ki her $x$ için en çok bir $f(y \mid x)$ elemanı 0 değildir. Toplam 1'dir, dolayısıyla tam olarak bir eleman 1'dir. Demek ki $f$ kümeler arasındaki bir dönüşümdür. Tersine, bir dönüşüm için $1 \cdot 1 = 1$ ve $0 \cdot 0 = 0$ olduğundan iki eleman aynıdır.
:::

::: solution exr:brcr-lean
`h` terimi, $Y$ ile $Z$'nin örgüsü için doğallıktır. Altıgen, `h`'nin iki tarafını yeniden yazar. Sonra son birleştiriciyle bileşke alırız ve `simpa`, birbirini götüren birleştiricileri kaldırır.

```lean
import Mathlib.CategoryTheory.Monoidal.Braided.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [BraidedCategory C] (X Y Z : C) :
    (α_ X Y Z).inv ≫ (β_ X Y).hom ▷ Z ≫ (α_ Y X Z).hom ≫ Y ◁ (β_ X Z).hom ≫
      (α_ Y Z X).inv ≫ (β_ Y Z).hom ▷ X ≫ (α_ Z Y X).hom =
    X ◁ (β_ Y Z).hom ≫ (α_ X Z Y).inv ≫ (β_ X Z).hom ▷ Y ≫ (α_ Z X Y).hom ≫
      Z ◁ (β_ X Y).hom := by
  have h : (β_ X (Y ⊗ Z)).hom ≫ (β_ Y Z).hom ▷ X =
      X ◁ (β_ Y Z).hom ≫ (β_ X (Z ⊗ Y)).hom :=
    (BraidedCategory.braiding_naturality_right X (β_ Y Z).hom).symm
  rw [BraidedCategory.braiding_tensor_right_hom,
    BraidedCategory.braiding_tensor_right_hom] at h
  have k := congrArg (· ≫ (α_ Z Y X).hom) h
  simpa using k
```
:::

::: solution exr:brcr-center-count
$D_4$'ü bir karenin köşelerinin permütasyonlarının grubu olarak, $Q_8$'i ise sekiz elemanı üzerindeki soldan çarpması ile verin. Her iki grubun da beş sınıfı vardır: $1$, bir merkezî $z$ elemanı ve iki elemanlı üç sınıf (@prop:ctab-d4-q8). $1$ ve $z$ için merkezleyen bütün gruptur ve 5 indirgenemez temsili vardır. Öbür sınıfların her biri için merkezleyenin mertebesi $8 / 2 = 4$'tür, dolayısıyla değişmelidir ve 4 indirgenemez temsili vardır. Toplam $5 + 5 + 4 + 4 + 4 = 22$'dir ve program her ikisi için aynı sayıyı bulur.
:::

::: solution exr:brcr-weighted-flip
1. Her iki taraf $e_i \otimes e_j \otimes e_k$'yi $e_k \otimes e_j \otimes e_i$'nin bir katına gönderir. Her iki tarafta her çift sırasını bir kez, kendi çarpanıyla değiştirir. Demek ki çarpan her iki durumda da $q_{ij} \, q_{ik} \, q_{jk}$'dir. $c^2(e_i \otimes e_j) = q_{ij} \, q_{ji} \, e_i \otimes e_j$ olur. Demek ki ancak ve ancak $q_{11}$ ve $q_{22}$, $\pm 1$ ise ve $q_{12} \, q_{21} = 1$ ise $c^2 = 1$ olur.
2. Tabanı $g_1, g_2$ olan $G = \mathbb{Z}^2$'yi alın. $\chi(g_i, g_j) = q_{ij}$ olan tam olarak bir $\chi$ bikarakteri vardır: $\chi(\sum_i a_i g_i, \sum_j b_j g_j) = \prod_{i, j} q_{ij}^{a_i b_j}$. $e_i$'nin derecesi $g_i$ olsun. O zaman @eq:brcr-chi gereğince $c = \sigma_{V, V}$ olur. Demek ki madde 1 aynı zamanda @thm:brcr-yang-baxter teoreminin bir durumudur.
:::

::: solution exr:brcr-quadratic
1. Bir denklik basit nesneleri korur. Demek ki $\mathbb{Z}/3$'ün bir $\varphi$ birebir örten dönüşümü için $F(K_a) \cong K_{\varphi(a)}$ olur. $F(K_a) \otimes F(K_b) \cong F(K_a \otimes K_b) \cong F(K_{a + b})$ olduğundan $\varphi$ bir otomorfizmadır. $K_a \otimes K_a$ üzerinde $\sigma$ dönüşümü, birim dönüşümün $\chi(a, a)$ katıdır. $F$ doğrusal olduğundan $F(\sigma) = \chi(a, a) \cdot 1$ olur. $F(K_a) \otimes F(K_a)$ üzerinde örgü $\chi'(\varphi(a), \varphi(a)) \cdot 1$'dir. Şimdi $A = B = K_a$ için @eq:brcr-braided-functor, $\chi(a, a) = \chi'(\varphi(a), \varphi(a))$ verir.
2. Otomorfizmalar $\varphi(a) = a$ ve $\varphi(a) = -a$'dır ve $\chi'(-a, -a) = \chi'(a, a)$ olur. Demek ki $\chi(1, 1) = \chi'(1, 1)$'dir. Üç örgünün değerleri $1$, $\zeta$ ve $\zeta^2$'dir; bunlar farklıdır.

$a \mapsto \chi(a, a)$ fonksiyonu grup üzerinde bir kuadratik formdur. Çözüm, bunun örgülü denklik altında değişmediğini gösterir.
:::

::: solution exr:brcr-center-double
$\sigma_{A, X}$ dönüşümleri $X$'e göre doğaldır ve tersinirdir; @eq:brcr-half ise birinci altıgendir. Demek ki $(A, \sigma_{A, -})$ merkezin bir nesnesidir. $\sigma$'nın birinci değişkendeki doğallığı gereğince $\mathcal{C}$'nin her $f \colon A \to B$ morfizması @eq:brcr-center-morphism koşulunu sağlar. Demek ki funktör tamdır ve $f$'yi koruduğu için sadıktır. Tensör çarpımı için @eq:brcr-center-tensor, $\delta_X = (\sigma_{A, X} \otimes 1_B) \circ (1_A \otimes \sigma_{B, X})$ verir ve bu, ikinci altıgen gereğince $\sigma_{A \otimes B, X}$'tir. Demek ki funktör, yapı dönüşümleri birim morfizmalar olmak üzere, monoidaldir. İki görüntünün örgüsü $\sigma_{A, B}$'dir, dolayısıyla funktör $\sigma$ için örgülüdür.

@exr:brcr-inverse-braiding gereğince $\bar\sigma_{A, X} = \sigma_{X, A}^{-1}$ de bir örgüdür. İkinci funktör, $\bar\sigma$ için birinci funktördür, dolayısıyla aynı özellikleri vardır ve $\mathcal{C}$'nin $\bar\sigma$ örgüsü için örgülüdür.
:::

::: solution exr:brcr-faithful
1. $B_2$'nin bir elemanı $b = s_1^k$'dir. $b$, $F_2$'nin bütün elemanlarını sabit bırakıyorsa $b^2 = s_1^{2k}$ de sabit bırakır. Burada $s_1^2$ tam burgudur ve @prop:brcr-artin-action gereğince, $X = x_1 x_2$ olmak üzere, $x \mapsto X^{-1} x X$ ile etki eder. Demek ki $X^k$, $x_1$ ve $x_2$ üzerindeki serbest grupta $x_1$ ile değişmelidir. $k > 0$ için $x_1 X^k$ ve $X^k x_1$ kelimeleri indirgenmiştir ve farklıdır, çünkü ikinci harf birinci kelimede $x_1$, ikincisinde $x_2$'dir. $k < 0$ için tersleri alın. Demek ki $k = 0$ olur.
2. Bir program $1 + 2 + 4 + \dots + 64 = 127$ sözcüğü listeler. Biri öbürüne bir $s_1 s_2 s_1 \leftrightarrow s_2 s_1 s_2$ adımıyla dönüşüyorsa iki sözcüğü birleştirir. $0, 1, \dots, 6$ uzunlukları için $1, 2, 4, 7, 12, 20, 33$ sınıf, toplam 79 sınıf bulur. Bir sınıftaki sözcükler $B_3$ içinde eşittir. Sonra her sınıfın bir sözcüğü için $b \cdot x_1$, $b \cdot x_2$, $b \cdot x_3$ indirgenmiş kelimelerini hesaplar ve 79 farklı etki bulur. Demek ki etkisi aynı olan iki sözcük aynı sınıftadır ve $B_3$ içinde eşittir. `braids` paketinin `TestPositive` testi bunu yapar.
:::

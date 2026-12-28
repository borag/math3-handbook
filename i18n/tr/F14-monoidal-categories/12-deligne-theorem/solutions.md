---
title: Çözümler
source: content/F14-monoidal-categories/12-deligne-theorem/solutions.md
source_hash: "7b736099"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dlgn-opening
1. $\frac{1}{2}(-2)(-1) = 1$ ve $\frac{1}{2}(-2)(-3) = 3$. Paritesi tek olan iki taban vektörü bulunan bir süper uzayın bu sayıları vardır.
2. $k \geq 4$ için; çarpım da aynı $k$'ler için $t - 3$ çarpanını içerir.
3. İkisi de $1_X$'tir: $v_i \mapsto v_i \otimes v_i \mapsto v_i$ ve $v_j \mapsto \sum_i v_i \otimes v_j \mapsto v_j$.
:::

::: answer chk:dlgn-permutations
1. Devirler $(1 \ 3)$, $(2 \ 5 \ 4)$ ve $(6)$'dır, dolayısıyla iz $t^3$'tür.
2. $t$'dir. $J_2 J_3 = (1 \ 2)(1 \ 3) + (1 \ 2)(2 \ 3)$ çarpımının iki 3-devirdeki katsayısı da 1'dir ve başka çarpan yalnızca $t + J_1 = t$'dir.
3. Adım 2'de, endomorfizmaların bir tensör çarpımının izi için.
:::

::: answer chk:dlgn-schur
1. İçerikler $0, 1, -1, 0$, kanca uzunlukları $3, 2, 2, 1$'dir. Demek ki boyut $\frac{1}{12} t^2 (t^2 - 1)$'dir. $t \in \{0, 1, -1\}$ için $0$'dır.
2. Çıkarılan kutunun içeriği $1$ ya da $-1$'dir ve bunlar özdeğerlerdir. Bu şekildeki bir tabloidi ikinci satırındaki sayı verir. Onları $[3], [2], [1]$ olarak yazarız. O zaman $e_{12|3} = [3] - [1]$ ve $e_{13|2} = [2] - [1]$ olur. $J_3 = (1 \ 3) + (2 \ 3)$ ile $J_3 e_{13|2} = e_{13|2}$ ve $J_3 e_{12|3} = - e_{12|3} + e_{13|2}$ elde ederiz. $-1$ için özvektör $2 e_{12|3} - e_{13|2}$'dir.
3. Yalnızca $(2, 2)$. $(2, 2)$ kutusu $\lambda$'da olmalıdır.
:::

::: answer chk:dlgn-growth
1. $1 + 3 + 2 + 3 + 1 = 10$'dur ve $\sqrt{24} < 5$'tir.
2. $n = 6$ için sayı $76 > 2^6 = 64$'tür. Demek ki 6 kutulu bir $\lambda$ için ve onu içeren her diyagram için $S_\lambda(X) = 0$ olur. $n \leq 5$ için sayılar en çok $2^n$'dir ve hiçbir şey elde etmeyiz.
3. $S_{(2, 2)}(X)$'in boyutu $0$'dır, dolayısıyla $\dim X \in \{0, 1, -1\}$ olur. Üçü de ortaya çıkar: $1|1$ boyutlu bir süper uzay, bir doğru ve paritesi tek olan bir doğru.
:::

::: answer chk:dlgn-theorem
1. Sonlu boyutlu uzayların kategorisi: $\varepsilon = 1$'dir ve paritesi tek olan hiçbir vektör yoktur. $\mathbb{Z}/4$ için paritesi tek olan doğrular, üretecin üzerlerinde $i$ ve $-i$ olarak etki ettiği iki doğrudur.
2. $D(Dv \otimes w) = (-1)^{\lvert v \rvert + 1} Dv \otimes Dw$ ve $D((-1)^{\lvert v \rvert} v \otimes Dw) = (-1)^{\lvert v \rvert} Dv \otimes Dw$ olur. Toplam $0$'dır. İşaret olmasaydı $2 \, Dv \otimes Dw$ olurdu.
3. Tensör üreteci dışında hepsini. @thm:tnag-integers gereğince bu kategorinin grubu $\mathbb{G}_a \times D(K^\times)$'dir. $K^\times$ sonlu üreteçli olmadığından bu grup cebirsel değildir, dolayısıyla @prop:tnag-algebraic gereğince hiçbir tensör üreteci yoktur. Teoremin 2. ve 3. koşulları da geçerlidir.
:::

::: answer chk:dlgn-partitions
1. 5 tane vardır; bunlar 3 noktanın bölüntüleridir. $n = 2$ için funktör, 3 bloklu tek $x_\pi$'yi sıfırlar.
2. Birinci $b$'nin alt bloğu ile ikincisinin üst bloğu kaybolan bir bileşen oluşturur. Demek ki $b \circ b = t b$'dir. $t \neq 0$ için $\frac{1}{t} b$ katı bir idempotenttir. $t = 0$ için sıfırdan farklı hiçbir katı idempotent değildir.
3. Funktör sadık değildir, dolayısıyla $\dim \operatorname{End}(X^{\otimes n}) \leq N^{2n}$ sınırı geçersiz olur. İspat sadıklığı @thm:dlgn-generic içindeki yarı basitlikten alır ve bu teorem $t = 3$'ü kapsamaz.
:::

::: answer chk:dlgn-negligible
1. Bu, $R \subseteq \mathcal{N}(X, X)$'i verir. Demek ki bölümün endomorfizma cebirleri, yarı basit $A / R$ cebirlerinin bölümleridir. Madde 3 bunu bir kez daha kullanır.
2. $f(1) = x - 1$ olsun. $g((x - 1) v) = (x - 1) g(v) = 0$ olduğundan bir $g \colon J_2 \to J_1$ morfizması $x - 1$ üzerinde $0$'dır. Demek ki bütün $g$'ler için $g f = 0$ olur. Funktör iki yandan tam değildir: $0 \to J_1 \to J_2 \to J_1 \to 0$ tam dizisi, iki dönüşümü de $0$ olan bir diziye gider, ama $L_1 \neq 0$'dır.
3. $J_4 \otimes J_4 \cong J_1 \oplus J_5^3$'tür, dolayısıyla $L_4 \otimes L_4 \cong I$ olur. Boyut $4 = -1$'dir ve $p = 3$ ispatındaki gibi $L_4 \otimes L_4$'ün simetrisi $-1$'dir. Demek ki $L_4$, paritesi tek olan doğru gibi davranır.
:::

## Alıştırmalar

::: solution exr:dlgn-shapes-of-three
@ex:dlgn-three-factors gereğince boyutlar $\frac{4 \cdot 5 \cdot 6}{6} = 20$, $\frac{4 \cdot 5 \cdot 3}{3} = 20$ ve $\frac{4 \cdot 3 \cdot 2}{6} = 4$'tür. Kontrol şudur: $20 + 2 \cdot 20 + 4 = 64 = 4^3$.
:::

::: solution exr:dlgn-powers-of-a-cycle
Yerleri, $c$, $i \mapsto i + 1$ olacak biçimde $\mathbb{Z}/n$ ile numaralayın. O zaman $c^k$, $i \mapsto i + k$'dir. Devirleri, $\mathbb{Z}/n$'nin $k$ tarafından üretilen alt grubunun yan kümeleridir ve bunların sayısı $\gcd(n, k)$'dir. @prop:dlgn-cycles gereğince iz $t^{\gcd(n, k)}$'dir.
:::

::: solution exr:dlgn-composites
$\sigma_1$ için 2 ve 3 orta noktaları, dış noktası olmayan bir bileşendir. Demek ki $\sigma_1 \circ \pi = t \, \{1, 1'\}\{2\}$ olur. $\sigma_2$ için 1 orta noktası 1 üst noktasıyla, 2 ve 3 orta noktaları da alt noktayla birleşir. Hiçbir şey kaybolmaz ve $\sigma_2 \circ \pi = \{1\}\{2\}\{1'\}$ olur.
:::

::: solution exr:dlgn-rectangle
$(p + 1, q + 1)$ kutusunu içeren bir diyagram, $p + 1$ satırlı ve $q + 1$ sütunlu dikdörtgenin tümünü içerir. Demek ki en küçüğü $(p + 1)(q + 1)$ kutulu bu dikdörtgendir. $2|1$ için $(2, 2, 2)$'dir. Bir kutu daha ekleyince $(3, 2, 2)$ ve $(2, 2, 2, 1)$ elde ederiz.
:::

::: solution exr:dlgn-sum-of-dimensions
@eq:dlgn-schur-decomposition formülünün iki yanının boyutunu alın. İz direkt toplamlar üzerinde toplamsaldır, dolayısıyla sağ yanın boyutu $\sum_\lambda f^\lambda \dim S_\lambda(X)$'tir. Sol yanınki @prop:rgpv-trace-rules gereğince $t^n$'dir.

@eq:dlgn-dimension gereğince iki yan da $t$'nin polinomlarıdır. Bir $t = d$ doğal sayısı için $K^d$ uzayı bunların eşit olduğunu gösterir. $K$ sonsuz olduğundan polinom olarak da eşittirler. $\dim S_\lambda$ içinde $t^n$'nin katsayısı, kanca uzunluğu formülü gereğince $1 / \prod h(i, j) = f^\lambda / n!$'dir. Demek ki $\sum_\lambda (f^\lambda)^2 / n! = 1$ olur.
:::

::: solution exr:dlgn-square-of-a-sum
$Z = X \oplus Y$'nin simetrisi doğaldır. $Z \otimes Z = X \otimes X \oplus Y \otimes Y \oplus (X \otimes Y \oplus Y \otimes X)$ üzerinde bu simetri, ilk iki parçada $\sigma_{X, X}$ ve $\sigma_{Y, Y}$'dir, üçüncü parçada ise elemanları $\sigma_{X, Y}$ ve $\sigma_{Y, X}$ olan $\tau$ takasıdır. $\frac{1}{2}(1 + \sigma)$'nın ilk iki parçadaki görüntüsü $S^2 X$ ve $S^2 Y$'dir. Üçüncü parçada şunları alın:
$$ \iota = \begin{pmatrix} 1 \\ \sigma_{X, Y} \end{pmatrix} \colon X \otimes Y \to X \otimes Y \oplus Y \otimes X , \qquad \pi = \tfrac{1}{2} (1, \sigma_{Y, X}) . $$
$\sigma_{Y, X} \sigma_{X, Y} = 1$ olduğundan $\pi \iota = 1$ ve $\iota \pi = \frac{1}{2}(1 + \tau)$ olur. Demek ki oradaki görüntü $X \otimes Y$'dir. $s$ ve $t$ boyutları için bu şudur:
$$ \tfrac{1}{2} (s + t)(s + t + 1) = \tfrac{1}{2} s(s + 1) + \tfrac{1}{2} t(t + 1) + s t . $$
:::

::: solution exr:dlgn-transpose
$\lambda$'nın $(i, j)$ kutusu, $\lambda'$'nün $(j, i)$ kutusudur. Kanca uzunluğu aynıdır, içerik ise işaret değiştirir. Demek ki
$$ \prod_{\lambda} \frac{- t + c}{h} = \prod_{\lambda'} \frac{- t - c}{h} = (-1)^{\lvert \lambda \rvert} \prod_{\lambda'} \frac{t + c}{h} . $$
$t = d$ alınırsa, boyutu $-d$ olan nesne, $0|d$ boyutlu bir $V$ süper uzayı olabilir. O zaman $S_\lambda(V)$ ve $S_{\lambda'}(K^d)$'nin boyutları $(-1)^{\lvert \lambda \rvert}$ işareti farkıyla aynıdır. $V^{\otimes n}$'nin bütün vektörlerinin derecesi 2 modülüne göre $n$'dir, dolayısıyla taban vektörlerinin sayısı aynıdır. @cor:dlgn-rows gereğince ancak ve ancak $\lambda$'nın en çok $d$ sütunu varsa $S_\lambda(V) \neq 0$ olur. Bu, Berele ve Regev'in $p = 0$ için kuralıdır.
:::

::: solution exr:dlgn-golden
$d = \dim X$ olsun. Boyut $\otimes$ üzerinde çarpımsal, toplamlar üzerinde toplamsaldır, dolayısıyla $d^2 = 1 + d$ olur. $L_3$ için $d = 3$'tür ve karakteristik 5'te $9 = 4$'tür.

Karakteristik 0'da bu denklemin tam sayılarda çözümü yoktur: $d(d - 1) = 1$, $d$'nin 1'in bir böleni olmasını gerektirir; $d = 1$ ve $d = -1$ ise $0$ ve $2$ verir. Demek ki $d$ bir tam sayı değildir. @cor:dlgn-integer gereğince $X$'in büyümesi ılımlı değildir. Ama @cor:dlgn-fusion sonucundan sonra gördüğümüz gibi bir simetrik füzyon kategorisinde bütün nesnelerin büyümesi ılımlıdır.
:::

::: solution exr:dlgn-two-points
@ex:dlgn-standard gereğince bu cebir $K[e] / (e^2 - t e)$'dir.

$t = 1$ için $K[e] / (e^2 - e) \cong K \times K$'dir. Demek ki $\dim X' = 0$ ve $\operatorname{End}(X') = K$ olmak üzere $X \cong I \oplus X'$ olur. @thm:dlgn-semisimplification içindeki madde 3 gereğince $X'$, $0$ olur ve $X$, $I$ olur. $\operatorname{Rep}_K(S_1)$'de bu, $K^1$ doğrusudur. $F$ funktörü izleri koruduğundan ve nilpotent matrislerin izi 0 olduğundan teorem uygulanabilir.

$t = 0$ için $K[e] / (e^2)$'dir; bu, $K$ ile bir nilpotent idealin toplamıdır. Demek ki $X$ ayrışmazdır, $\dim X = 0$'dır ve $X$, $0$ olur. $\operatorname{Rep}_K(S_0)$'da bu, $K^0$ uzayıdır.
:::

::: solution exr:dlgn-six-points
*Bölüntülerle.* @thm:dlgn-partition-functor gereğince boyut, 6 noktanın en çok 3 bloklu bölüntülerinin sayısıdır. Bir bloklu 1 tane vardır. İki bloklu $2^5 - 1 = 31$ tane vardır. Üç bloklular için 3 renge giden örten dönüşümleri sayar ve $3!$'ye böleriz: $(3^6 - 3 \cdot 2^6 + 3) / 6 = 540 / 6 = 90$. Toplam $122$'dir.

*Karakterle.* $\chi(w)$ değeri sabit noktaların sayısıdır: birim eleman için 3, üç transpozisyon için 1 ve iki 3-devir için 0. Dönüşümlerin uzayı $V^{\otimes 3} \otimes (V^{\otimes 3})^*$'dır ve $\chi$ gerçek değerli olduğundan karakteri $\chi^6$'dır. Değişmez parçanın boyutu $\frac{1}{6}(3^6 + 3 \cdot 1 + 0) = 122$'dir.
:::

::: solution exr:dlgn-lean
İzi $b_i \otimes b_j$ tabanında hesaplarız. Sadeleştirici onu $i = j$ olan ikililerin sayısına indirger.

```lean
import Mathlib.LinearAlgebra.Trace
import Mathlib.LinearAlgebra.TensorProduct.Basis
import Mathlib.LinearAlgebra.Dimension.Free
import Mathlib.LinearAlgebra.FiniteDimensional.Basic

open TensorProduct

example {K M : Type*} [Field K] [AddCommGroup M] [Module K M] [FiniteDimensional K M] :
    LinearMap.trace K (M ⊗[K] M) (TensorProduct.comm K M M).toLinearMap =
      Module.finrank K M := by
  classical
  let b := Module.finBasis K M
  rw [LinearMap.trace_eq_matrix_trace K (b.tensorProduct b), Matrix.trace]
  simp [LinearMap.toMatrix_apply, Fintype.sum_prod_type, Finsupp.single_apply]
```
:::

::: solution exr:dlgn-super-negligible
$f \colon V \to W$, süper uzayların $f \neq 0$ olan bir morfizması olsun. Dereceleri korur, dolayısıyla $f(v) \neq 0$ olan homojen bir $v$ vardır ve $f(v)$'nin derecesi aynıdır. $W$'nin, $f(v)$'yi içeren ve homojen vektörlerden oluşan bir tabanını seçin. $g \colon W \to V$, $f(v)$'yi $v$'ye, öbür taban vektörlerini $0$'a göndersin. O zaman $g$ dereceleri korur ve $g f$'nin rankı 1'dir; $g f(v) = v$'dir. $v$'nin derecesindeki uzay üzerindeki izi $1$, öbürü üzerindeki izi $0$'dır. Demek ki $\operatorname{tr}(g f) = \pm 1 \neq 0$ olur.

$F$ funktörü dualleri ve simetriyi korur, dolayısıyla izleri korur. $F(f) = 0$ ise bütün $g$'ler için $\operatorname{tr}(g f) = \operatorname{tr}(F(g) F(f)) = 0$ olur.

$F$ tamsa karşıtı doğrudur: o zaman her $F(Y) \to F(X)$ morfizması bir $F(g)$'dir, dolayısıyla $F(f)$ ihmal edilebilirdir ve bu nedenle $0$'dır. Genel olarak yanlıştır. Karakteristik $p$'de $\operatorname{Rep}_K(\mathbb{Z}/p)$'den uzaylara giden unutkan funktörü alın. @sec:dlgn-negligible kısmının son sınamasındaki $J_1 \to J_2$ morfizması ihmal edilebilirdir ve funktör sadıktır.
:::

::: solution exr:dlgn-killed-powers
$\operatorname{Rep}(S_t)$'de hiçbiri $0$ değildir. @prop:dlgn-no-fibre içindeki madde 2'nin ispatı bunu her $t$ için gösterir: $k$ noktanın permütasyonları doğrusal bağımsız diyagramlardır, dolayısıyla $P \colon K[S_k] \to \operatorname{End}(X^{\otimes k})$ birebirdir ve $\lambda \vdash k$ için $P(e_\lambda) \neq 0$ olur.

$t = n$ için bölüm, @ex:dlgn-natural-quotient gereğince $\operatorname{Rep}_K(S_n)$'dir ve $X$, $K^n$'ye gider. Funktör Schur funktörlerini korur. Demek ki @cor:dlgn-rows gereğince tam olarak $n$'den çok satırlı $S_\lambda(X)$'ler $0$ olur.

Hiçbir çelişki yoktur. Önermenin madde 2'si, bir nesnenin büyümesini ve Schur funktörlerini bir ve aynı Abel kategorisinde karşılaştırır. Bölümde $\operatorname{length}(X^{\otimes k}) \leq n^k$'dir ve bazı $S_\lambda(X)$'ler $0$'dır. Bölümden önce büyüme hakkında hiçbir şey bilmiyoruz: $t = n$ için $\operatorname{Rep}(S_t)$'nin bir Abel kategorisi olduğunu göstermedik. Bir Abel kategorisiyse $X$'in büyümesi orada ılımlı değildir.
:::

::: solution exr:dlgn-temperley-lieb-one
$n$ nesnesini $K$ uzayına, her diyagramı $1$ sayısına gönderin. Kapalı bir çemberin değeri $\delta = 1$'dir, dolayısıyla bu, bileşkeyi korur. $\otimes$'yi de korur. Uzaylara giden, $F(\sum_i a_i D_i) = \sum_i a_i$ olan, $K$-doğrusal, güçlü monoidal bir $F$ funktörü elde ederiz. Kapalı bir diyagram $\delta$'nın bir kuvvetidir, dolayısıyla değeri $1$'dir ve $n$'den $m$'ye bütün $D$ ve $m$'den $n$'ye bütün $D'$ diyagramları için $\operatorname{tr}(D' D) = 1$ olur.

$f = \sum_i a_i D_i$, $n$'den $m$'ye gitsin. $n$'den $m$'ye bir diyagram varsa $m$'den $n$'ye de bir diyagram vardır: onun yansıması. Demek ki her $D'$ için $\operatorname{tr}(D' f) = \sum_i a_i$ olur ve $f$ ancak ve ancak $\sum_i a_i = 0$ ise ihmal edilebilirdir.

Bölümde $n$'den $m$'ye bütün diyagramlar eşittir. Demek ki $\operatorname{Hom}(n, m)$, $n - m$ çift sayı ise $K$, aksi hâlde $0$'dır. Özel olarak, bir üst ve bir alt dönüşten oluşan $U$ diyagramı için $1 - U$ ihmal edilebilirdir ve $X \otimes X \cong I$ olur. Bileşke ve $\otimes$, skalerlerin çarpmasıdır. Sonlu direkt toplamları eklersek, alışılmış birleştiriciyle, sonlu boyutlu $\mathbb{Z}/2$-dereceli uzayları elde ederiz.
:::

::: solution exr:dlgn-verlinde-products
*$J_p$ ile çarpım.* Burada $J_p = K[\mathbb{Z}/p]$ düzenli temsildir. Bir $V$ temsili için $v \otimes h \mapsto h^{-1} v \otimes h$ dönüşümü, $V \otimes K[\mathbb{Z}/p]$'den, $\mathbb{Z}/p$'nin yalnızca ikinci çarpan üzerinde etki ettiği aynı uzaya bir izomorfizmadır: $g v \otimes g h$, $h^{-1} v \otimes g h$'ye gider. Demek ki $J_2 \otimes J_p$, $J_p$'nin iki kopyasının toplamıdır.

*Özyineleme.* Tabanı $[L_1], \dots, [L_{p - 1}]$ olan serbest Abel grubunda bütün $k \in \mathbb{Z}$ için $[L_k]$'yi $[L_0] = [L_p] = 0$, $[L_{-k}] = - [L_k]$ ve $[L_{k + 2p}] = [L_k]$ ile tanımlarız. Demek ki $[L_{2p - k}] = - [L_k]$ olur. Sınıfların $\otimes$ ile verilen çarpımı değişmelidir. @lem:dlgn-jordan-two gereğince $1 \leq k < p$ için
$$ [L_2][L_k] = [L_{k - 1}] + [L_{k + 1}] $$
olur. $k = 0$ ve $k = p$ için iki yan da $0$'dır; öbür $k$'ler işaret ve periyot kurallarından çıkar. $1 \leq r < p$ ve bütün $s$'ler için şunu iddia ediyoruz:
$$ [L_r][L_s] = \sum_{j = 0}^{r - 1} [L_{s - r + 1 + 2j}] . $$
Bu, $r = 1$ için geçerlidir, $r = 2$ için de son formüldür. $r \geq 2$ için $[L_{r + 1}] = [L_2][L_r] - [L_{r - 1}]$ eşitliğini kullanın. $[L_2][L_r][L_s]$ çarpımı, $s - 1$ ve $s + 1$ için olan terimlerin toplamıdır. Bunlar, 2'lik adımlarla, indisleri $s - r, \dots, s + r - 2$ ve $s - r + 2, \dots, s + r$ olan terimlerdir. $[L_{r - 1}][L_s]$'nin $s - r + 2, \dots, s + r - 2$ indislerini çıkarırız ve $s - r, s - r + 2, \dots, s + r$ kalır.

*Terimlerin birbirini götürmesi.* $r \leq s$ olsun. İndisler $s - r + 1 \geq 1$'den $s + r - 1$'e gider. $s + r - 1 < p$ ise hiçbir şey birbirini götürmez ve $r$ terim vardır. Aksi hâlde bir $k > p$ indisi, paritesi aynı olan $2p - k$ indisini götürür ve $[L_p] = 0$'dır. En büyük indis $s + r - 1$'dir, dolayısıyla $2p - s - r + 1$'den başlayan indisler birbirini götürür. $s - r + 1$'den $2p - s - r - 1$'e kadar olan terimler kalır ve bunlar $p - s$ terimdir. Demek ki terimlerin sayısı $\min(r, p - s)$'dir. $r \leq s$ ve $p - s \leq p - r$ olduğundan bu $m$'dir. Katsayılar basit toplam terimlerinin sayılarıdır, dolayısıyla sınıfların eşitliği izomorfizmayı verir.
:::

::: solution exr:dlgn-jucys-murphy
*Madde 1.* $T_i$, $S_i$'nin transpozisyonlarının toplamı olsun. O zaman $J_i = T_i - T_{i - 1}$'dir. $T_i$ elemanı $S_i$ ile değişmelidir, dolayısıyla $j \leq i$ için $T_j$ ile değişmelidir. Demek ki bütün $T_i$'ler, bu nedenle $J_i$'ler de birbirleriyle değişmelidir.

*Madde 2.* $n$ üzerinde tümevarımla. $n = 1$ için bir tablo vardır ve $J_1 = 0$'dır. $n > 1$ olsun. @sec:dlgn-schur gereğince $K$ üzerinde de geçerli olan dallanma kuralını (@thm:ytab-branching) kullanırız. $S^\lambda$'nın $S_{n - 1}$'e kısıtlanışı, $\lambda$'dan bir köşe kutusu çıkararak elde ettiğimiz her $\mu$ için $S^\mu$'nün bir kopyasının direkt toplamıdır. @lem:dlgn-contents gereğince $J_n$, $S^\mu$ üzerinde bu kutunun içeriği olarak etki eder. Tümevarım gereğince $S^\mu$'nün, şekli $\mu$ olan $T'$ standart tabloları için bir $(v_{T'})$ tabanı vardır. $T'$'ye $n$ sayısını taşıyan kutuyu ekleriz ve sonuca $T$ deriz. $n$ bir köşe kutusunda olduğundan, şekli $\lambda$ olan her standart tablo tam olarak bir $(\mu, T')$ ikilisinden gelir. $v_T = v_{T'}$ koyarız. $i < n$ için $J_i \in K[S_{n - 1}]$'dir ve $J_i v_T = c_{T'}(i) v_T = c_T(i) v_T$ olur.

*Madde 3.* $T$'nin $1, \dots, i$ kutuları bir $\lambda_i$ diyagramı oluşturur. İçeriklerin $\lambda_i$'yi belirlediğini tümevarımla gösteririz. $i$ kutusu $\lambda_{i - 1}$'e eklenir. Bir kutu yalnızca bir köşegenin sonuna eklenebilir: $(a, b)$ kutusu ancak köşegenindeki bütün öbür $(a - k, b - k)$ kutuları diyagramdaysa ve $(a, b)$ diyagramda değilse eklenebilir. Demek ki her köşegende eklenebilecek en çok bir kutu vardır. $c_T(i)$ içeriği köşegenin numarasıdır ve böylece kutuyu belirler.

Buna göre ortak özdeğerler farklı $T$'ler için, iki farklı şekil için de, farklıdır. $J_i$'ler bütün $S^\lambda$'ların tabanlarını skaler farkıyla bulur.
:::

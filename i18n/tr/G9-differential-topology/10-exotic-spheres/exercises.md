---
title: Alıştırmalar
source: content/G9-differential-topology/10-exotic-spheres/exercises.md
source_hash: "48747ccb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:exot-zero-bundle {level=1}
$M_{0,0} \cong S^4 \times S^3$ olduğunu gösterin ve homoloji gruplarını Künneth teoremiyle yazın. Bunları @prop:exot-homology-sphere ile karşılaştırın. Başka hangi $M_{h,j}$ manifoldlarının homoloji grupları aynıdır?
:::

::: exercise exr:exot-seven-values {level=1}
$\ell(M_{h,1-h})$ sayısını $h = 1, 2, \dots, 7$ için hesaplayın. Bu $h$ değerlerinden hangileri için bu sayı manifoldun egzotik olduğunu ispatlar?
:::

::: exercise exr:exot-chain-determinant {level=1}
$TS^4$'ün disk demetinin $m$ kopyasını, $m$ köşeli bir zincir boyunca borulayın. Kesişim formunun matrisinin determinantının $m + 1$ olduğunu gösterin. Sınırın $H_3$ grubu hangi gruptur?
:::

::: exercise exr:exot-standard-classes {level=1}
$28\mu(M_{h,1-h}) = 0$ eşitliğinin ancak ve ancak $h$ sayısı $56$ modülüne göre $0$, $1$, $8$ ya da $49$ ise sağlandığını gösterin. $M_{h,1-h}$ manifoldunun $S^7$'ye difeomorf olduğu en küçük $h > 1$ sayısını bulun.
:::

::: exercise exr:exot-mirror-bundle {level=2}
1. Birinci haritadaki $(u, v) \mapsto (\bar{u}, v)$ dönüşümünün, yönlendirmeyi ters çeviren bir $M_{h,j} \to M_{-h,-j}$ difeomorfizmasına genişlediğini gösterin. Yönlendirme, her iki manifoldda da birinci haritanın $u$ ve $v$ koordinatlarından gelir.
2. Aynısını $(u, v) \mapsto (u, \bar{v})$ ile yapın. Hedef nedir?
3. $M_{h,1-h}$ ile $M_{1-h,h}$ manifoldlarının yönlendirme korunarak difeomorf olduğu sonucuna varın. Bunu $\ell$ sayısıyla karşılaştırın.
:::

::: exercise exr:exot-euler-number {level=2}
$e = h + j > 0$ olsun ve $c_1, \dots, c_e$ birbirinden farklı gerçek sayılar olsun. Şunu tanımlayalım:
$$ v = s(u) = \frac{(\bar{u} - c_1) \cdots (\bar{u} - c_e)}{(1 + |u|^2)^{e/2}} . $$

1. $s$'nin, $E_{h,j}$ demetinin bütün $S^4$ üzerinde pürüzsüz bir kesitine genişlediğini gösterin. $u' = 0$ noktasında sıfırı olmadığını gösterin.
2. Sıfırlarını ve her sıfırın işaretini bulun. $E_{h,j}$ demetinin Euler sayısının $\pm e$ olduğunu gösterin. İşaret nedir?
3. $e < 0$ için ve $e = 0$ için birer kesit bulun.
:::

::: exercise exr:exot-tree-boundary {level=2}
$W$, $S^m$ üzerindeki disk demetlerinin bir ağaç boyunca borulaması olsun; köşelerde rankı $m$ olan keyfî yönlendirilmiş vektör demetleri bulunsun, $m \geq 3$. $\partial W$'nin basit bağlantılı olduğunu van Kampen teoremiyle gösterin. Dual kulpları kullanmayın. $m = 2$ için hangi adım başarısız olur? Bir örnek verin.

*İpucu.* $\partial W$'yi, disklerin sınırları üzerindeki $S^{m-1} \times S^{m-1}$ çarpımları boyunca kesin.
:::

::: exercise exr:exot-times-line {level=2}
$\Sigma$, boyutu $7$ olan bir egzotik küre olsun. $\Sigma \times \mathbb{R}$'nin $S^7 \times \mathbb{R}$'ye homeomorf olduğunu ama difeomorf olmadığını gösterin.

*İpucu.* $F$'nin bir difeomorfizma olduğunu varsayın. $F(\Sigma \times 0)$ ile uzaktaki bir $S^7 \times a$ küresi arasında kalan parçaya bakın.
:::

::: exercise exr:exot-codimension-one {level=2}
$\Sigma$, boyutu $n \geq 5$ olan bir homotopi küresi olsun. Aşağıdakilerin denk olduğunu gösterin.

1. $\Sigma$, $S^n$'ye difeomorftur.
2. $\Sigma$, bir noktanın homolojisine sahip kompakt ve basit bağlantılı bir manifoldun sınırıdır.
3. $\Sigma$, $S^{n+1}$'in bir altmanifolduna difeomorftur.

Demek ki boyutu $n \geq 5$ olan hiçbir egzotik küre $\mathbb{R}^{n+1}$ içinde bir hiperyüzey değildir.
:::

::: exercise exr:exot-other-functions {level=3}
1. $h + j = -1$ olsun. $f = \operatorname{Re}(v)/\sqrt{1 + |u|^2}$ fonksiyonunun $M_{h,j}$ üzerinde pürüzsüz bir fonksiyon olduğunu @exr:exot-mirror-bundle alıştırmasını kullanmadan gösterin. $u'' = v'u'$ koordinatını kullanın. Kritik noktalarını, kritik değerlerini ve indeksleri bulun.
2. $h + j = 1$ olsun. $g = \operatorname{Re}(v')/\sqrt{1 + |u'|^2}$ fonksiyonunun da $M_{h,j}$ üzerinde kritik noktalarının sayısı tam olarak iki olan pürüzsüz bir fonksiyon olduğunu ve her iki kritik noktanın yozlaşmamış olduğunu gösterin. Bu noktalar nerededir?
:::

::: exercise exr:exot-e8-minors {level=3}
$T_q$, bir orta köşesi ve uzunlukları $1$, $2$ ve $q$ olan üç kolu bulunan ağaç olsun. $A_q$ onun matrisi olsun; köşegende $2$, her ayrıt için de $1$ bulunsun. Buna göre $T_4$, $E_8$ çizgesidir.

1. Köşeleri, birinci kolun tek köşesi sonuncu olacak şekilde numaralandırın. Baş asal minörlerin $2, 3, \dots, q + 4$ ve sonda $\det A_q = 5 - q$ olduğunu gösterin.
2. $E_8$'in pozitif tanımlı olduğu, dolayısıyla imzasının $8$ olduğu sonucuna yeniden varın.
3. $TS^4$'ün disk demetinin kopyalarını $T_6$ boyunca borulayın. Sınırın bir homotopi küresi olduğunu gösterin ve $\ell$ sayısını hesaplayın. @thm:exot-eells-kuiper gereğince bu, $\Theta_7$ içindeki hangi yönlendirilmiş sınıftır?
:::

::: exercise exr:exot-seven-classes {level=3}
Yalnızca $\ell$'yi, bağlantılı toplamları ve Milnor'un demetlerinden birini kullanın.

1. Boyutu $7$ olan en az yedi yönlendirilmiş homotopi küresi bulunduğunu, öyle ki bunların hiçbir ikisinin yönlendirme korunarak difeomorf olmadığını gösterin.
2. $S^7$ topolojik manifoldunun en az dört pürüzsüz yapısı bulunduğunu, öyle ki bu dört manifoldun hiçbir ikisinin difeomorf olmadığını gösterin.
:::

::: exercise exr:exot-minus-point {level=3}
$\Sigma$, boyutu $n \geq 6$ olan bir homotopi küresi ve $p \in \Sigma$ olsun. $\Sigma \setminus \{p\}$'nin $\mathbb{R}^n$'ye difeomorf olduğunu gösterin. Demek ki boyutu $7$ olan bir egzotik küre, bir nokta eklenmiş $\mathbb{R}^7$'dir. O hâlde egzotik olan nedir?
:::

::: exercise exr:exot-mapping-class {level=3}
$G$, $S^6$'nın yönlendirmeyi koruyan bütün difeomorfizmalarının izotopi farkıyla oluşturduğu grup olsun.

1. $\varphi \mapsto [\Sigma_\varphi]$'nin $G$'den $\Theta_7$'ye iyi tanımlı bir dönüşüm olduğunu gösterin.
2. $\Sigma_\varphi \# \Sigma_\psi \cong \Sigma_{\psi\varphi}$ olduğunu gösterin. Demek ki bu dönüşüm bir homomorfizmadır.
3. Örten olduğunu gösterin. Çekirdeğini hangi difeomorfizmalar temsil eder?

*Madde 2 için ipucu.* $\Sigma_\varphi$'nin ikinci diskini ve $\Sigma_\psi$'nin birinci diskini çıkarın.
:::

::: exercise exr:exot-brieskorn {level=4 source=brieskorn1966}
@eq:exot-brieskorn ile verilen $\Sigma(6r - 1, 3, 2, 2, 2)$ linklerinin, $r = 1, \dots, 28$ için, homotopi küreleri olduğunu ve $\Theta_7$'nin $28$ elemanını temsil ettiğini gösterin.
:::

::: exercise exr:exot-gromoll-meyer {level=4 source=gromollmeyer1974}
$Sp(2)$, $A\bar{A}^{T} = I$ koşulunu sağlayan bütün kuaterniyonik $2 \times 2$ $A$ matrislerinin grubu olsun. $S^3$ grubu onun üzerinde şöyle etki eder:
$$ q \cdot A = \begin{pmatrix} q & 0 \\ 0 & q \end{pmatrix} A \begin{pmatrix} \bar{q} & 0 \\ 0 & 1 \end{pmatrix} . $$
Bölümün, boyutu $7$ olan bir egzotik küre olduğunu ve kesit eğriliği hiçbir yerde negatif olmayan bir metriğinin bulunduğunu gösterin.
:::

::: exercise exr:exot-boundary-orders {level=2 compute=true}
@sec:exot-computing kısmındaki tabloyu genişletin. $bP_{4k}$'nin mertebesini bütün $4k - 1 \leq 99$ boyutları için hesaplayın. Bu $k$ değerlerinden hangileri için mertebe, $2$'nin bir kuvveti ile bir asalın çarpımıdır? Boyut $99$ iken mertebe kaç basamaklıdır?
:::

::: exercise exr:exot-lean-values {level=2 lean=true}
Her tek $k$ tam sayısı için $k^2 - 1$'in $7$ modülüne göre $0$, $1$, $3$ ya da $6$ olduğunu ve $45 \cdot 8$'in $7$'ye bölünmediğini Lean'de ispatlayın. Sonsuz bir $k$ tam sayıları kümesi önce sonlu bir listeye dönüşmelidir. Bunu nasıl yaparsınız?

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  sorry

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  sorry

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  sorry
```
:::

## Konuşalım

- Bir $M_{2,-1} \to S^7$ homeomorfizması vardır. Böyle hiçbir dönüşümün, tersi de pürüzsüz olan pürüzsüz bir dönüşüm olmamasının nasıl mümkün olduğunu bir arkadaşınıza açıklayın. “Köşe” resmi nerede yardımcı olur, nerede yanıltıcıdır?
- Milnor egzotik küreleri başka bir şey ararken buldu. $H^4 = \mathbb{Z}$ olan 8 boyutlu manifoldları anlamak istiyordu. Bu bölümün hangi adımında ilk soruyu hâlâ görebilirsiniz?
- Bir manifoldun egzotik olduğunun ispatı, $W$ bilindikten sonra kısadır. Yalnızca $M$'yi değil, $W$'yi de bilmemiz neden bu kadar önemlidir?
- $n = 12$ için bir pürüzsüz küre vardır, $n = 11$ için ise $992$ tane vardır. Farkı $\Theta_n$'nin hangi parçası yaratır?

*Proje.* Köşelerinde çift sayılar bulunan bir ağacı girdi olarak alan bir program yazın. Program, borulama matrisinin determinantını ve imzasını hesaplar. Determinant $\pm 1$ ise sınırın $\Theta_7$ içindeki sınıfını da hesaplar. Bunun için $S^4$ üzerinde başka Euler sayıları olan demetlere ve onların $p_1$ sınıflarına ihtiyacınız vardır. Hangi $E_{h,j}$ demetleri için $p_1 = 0$ olur? $28$ sınıftan olabildiğince çoğu için en küçük ağaçları bulun.

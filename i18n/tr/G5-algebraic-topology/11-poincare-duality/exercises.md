---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/11-poincare-duality/exercises.md
source_hash: "b378771f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pdual-torus-form {level=1}
$\alpha$, $\beta$, $H^1(T)$'nin @prop:cup-surfaces önermesindeki tabanı olsun; o zaman $Q_T$'nin matrisi $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$'dır. $Q_T(2 \alpha + \beta, \alpha + \beta)$ ve $Q_T(\alpha + \beta, \alpha + \beta)$'yı hesaplayın. $Q_T$'nin $\alpha + \beta$, $\beta$ tabanındaki matrisini bulun ve determinantının $1$ olduğunu kontrol edin.
:::

::: exercise exr:pdual-three-manifold {level=1}
$M$ kapalı, bağlantılı ve yönlendirilebilir bir $3$-manifold olsun. $H_1(M) \cong \mathbb{Z}^2$ olduğunu varsayın. Bütün $k$'ler için $H_k(M)$ ve $H^k(M)$'yi bulun. Sonra aynısını $H_1(M) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$ iken yapın.
:::

::: exercise exr:pdual-cpn-betti {level=1}
$\mathbb{C}P^2$ ve $\mathbb{C}P^3$'ün Betti sayılarını @prop:cell-cpn önermesinden yazın ve @cor:pdual-betti-symmetry sonucundaki simetriyi kontrol edin. Bütün $n$'ler için $\chi(\mathbb{C}P^n)$'yi hesaplayın.
:::

::: exercise exr:pdual-lean-det {level=1 lean=true}
Simidin kesişim formunun matrisinin determinantının $1$ olduğunu Lean'de ispatlayın. `Matrix.det_fin_two_of`'u kullanın.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  sorry
```
:::

::: lean exr:pdual-lean-det
:::

::: exercise exr:pdual-rp2 {level=2}
$H_\bullet(\mathbb{R}P^2) = \mathbb{Z}, \mathbb{Z}/2, 0$'ı ve @prop:coh-rpn önermesini kullanarak, $k = 0$ için ve $k = 2$ için $H^k(\mathbb{R}P^2) \not\cong H_{2-k}(\mathbb{R}P^2)$ olduğunu gösterin. Sonra katsayıları $\mathbb{Z}/2$'de olan grupları hesaplayın ve @thm:pdual-closed teoremini her derecede kontrol edin.
:::

::: exercise exr:pdual-odd-euler {level=2}
$\chi$'yi, $\mathbb{R}P^3$ için, $L(m, r)$ mercek uzayı için ve $1$, $3$, $3$ ve $1$ hücreli bir CW yapısı olan $T^3$ $3$-simidi için hesaplayın. Sonra $\chi \ne 0$ olan kapalı bir $4$-manifold ve $\chi = 0$ olan bir tane verin. @prop:pdual-odd-euler ispatı $n = 4$ için neden başarısız olur?
:::

::: exercise exr:pdual-cp2-ring {level=2}
@prop:pdual-cpn önermesinin sonucunu $n = 2$ için doğrudan ispatlayın: $x^2$'nin $H^4(\mathbb{C}P^2)$'yi ürettiğini gösterin. Sonra $f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$, $f^* x = d x$ olan bir dönüşüm olsun. $f^* (x^2) = d^2 x^2$ olduğunu ve $f$'nin derecesinin $d^2$ olduğunu gösterin. Hiçbir $\mathbb{C}P^2 \to \mathbb{C}P^2$ dönüşümünün derecesinin $-1$ olmadığı sonucunu çıkarın.
:::

::: exercise exr:pdual-z2-class {level=2}
$\mathbb{R}P^2$'nin Kısım 11.1'deki $6$ köşeli üçgenlemesini alın. $10$ üçgeninin toplamının $\mathbb{Z}/2$ katsayılarıyla bir çevrim olduğunu ve $\mathbb{Z}$ üzerinde hiçbir işaret seçimiyle bir çevrim olmadığını gösterin. Bu toplamın neden, $\mathbb{Z}/2$ katsayılarıyla, @thm:pdual-fundamental-class teoremindeki temel sınıf olduğunu açıklayın. Aynısını, iki üçgenli bir Delta kompleksi olarak Klein şişesi için yapın.
:::

::: exercise exr:pdual-noncompact {level=2}
$M$, kompakt olmayan bağlantılı bir $n$-manifold olsun. Her $R$ halkası için $H_n(M; R) = 0$ olduğunu gösterin: $M$ $R$-yönlendirilmiş iken @thm:pdual-duality ile, genel durumda @lem:pdual-compact ile. Sonra @thm:pdual-duality teoremini kullanarak $M = S^1 \times \mathbb{R}$ ve $M = M_g \setminus \{ x \}$ için $H^k_c(M; \mathbb{Z})$'yi, açık Möbius şeridi için $H^k_c(M; \mathbb{Z}/2)$'yi bulun.
:::

::: exercise exr:pdual-pairing-compute {level=2 compute=true}
`examples/G5/duality` içindeki `DualComplex`, `FundamentalClass` ve `Pairing` fonksiyonlarını $7$ köşeli simit için ve ondan `ConnectedSum` ile kurulan, cinsi $2$ ve $3$ olan yüzeyler için kullanın. Her biri için dual kompleksin hücre sayılarını ve $H^1$ üzerindeki eşleşmenin matrisini determinantıyla birlikte yazdırın. Her matrisin, determinantı $\pm 1$ olan çarpık simetrik bir matris olduğunu ve $\mathbb{R}P^2$'nin $2$ modülündeki matrisinin $(1)$ olduğunu kontrol edin. İkinci toplamdan önce köşeleri, cinsi $2$ olan yüzeyin yine $\{ 0, 1, 3 \}$ üçgeni olacak biçimde yeniden numaralayın.
:::

::: exercise exr:pdual-top-homology-proof {level=3}
Kısım 11.3, @thm:pdual-top-homology teoremini @lem:pdual-compact lemmasından ispatlar ve 3. maddeyi iki satırda ele alır. Madde 3'ü ayrıntılı olarak ispatlayın. Önce $k = n$ için $H_k(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$ olduğunu, öteki durumlarda bu grubun $0$ olduğunu ve her manifoldun tek bir $\mathbb{Z}/2$-yönlendirmesi olduğunu gösterin. Sonra @lem:pdual-compact ispatını $\mathbb{Z}$ yerine $\mathbb{Z}/2$ ile baştan sona izleyin ve yönlendirmenin hangi adımda kullanıldığını söyleyin.
:::

::: exercise exr:pdual-cap-cup-proof {level=3}
@prop:pdual-cap-cup önermesini kozincirler düzeyinde ispatlayın. Uygun boyutlu her $\sigma$ tekil simpleksi için $f_\# (f^\# \varphi \frown \sigma) = \varphi \frown f_\# \sigma$, $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$ ve $(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$ olduğunu gösterin.
:::

::: exercise exr:pdual-duality-rn {level=3}
@thm:pdual-duality teoremini $M = \mathbb{R}^n$ için ve her dışbükey açık $U \subseteq \mathbb{R}^n$ kümesi için doğrudan ispatlayın. Kapalı yuvarların ya da kompakt ve dışbükey kümelerin kofinal ailesini, @lem:pdual-convex lemmasını ve @eq:pdual-cap-top eşitliğini kullanın. $U$'nun yönlendirmesi tersine çevrildiğinde $R$'nin hangi tersinir elemanı ortaya çıkar?
:::

::: exercise exr:pdual-cp2-sum {level=3}
Kapalı, bağlantılı ve yönlendirilmiş $M$ ve $N$ $4$-manifoldları için $H^2(M \# N) \cong H^2(M) \oplus H^2(N)$ olduğunu ve $Q_{M \# N}$'nin, $Q_M$ ve $Q_N$'nin ortogonal toplamı olduğunu gösterin. İki parçanın yapıştırıldığı küreyi çökerten $M \# N \to M \vee N$ dönüşümünü ve @prop:cup-wedge önermesini kullanın. Sonra @thm:cup-kunneth ile $Q_{S^2 \times S^2}$'nin matrisinin $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$ olduğunu gösterin. $\mathbb{C}P^2 \# \mathbb{C}P^2$ ve $S^2 \times S^2$'nin homotopi tipinin aynı olmadığını gösterin. Aynısını, imzaları aynı olan $S^2 \times S^2$ ve $\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$ için yapın; burada üst çizgi yönlendirmeyi tersine çevirir.
:::

::: exercise exr:pdual-degree-one {level=3}
$f \colon M \to N$, $f_* [M] = [N]$ olan, kapalı, bağlantılı ve yönlendirilmiş $n$-manifoldların bir dönüşümü olsun. Her $a \in H^k(N)$ için $f_*(f^* a \frown [M]) = a \frown [N]$ olduğunu gösterin. Her $k$ için $f_* \colon H_k(M) \to H_k(N)$'nin örten ve $f^* \colon H^k(N) \to H^k(M)$'nin birebir olduğu sonucunu çıkarın. $f_* [S^2] = [T]$ olan bir $S^2 \to T$ dönüşümü olmadığını gösterin.
:::

::: exercise exr:pdual-hc-mv {level=3}
$H^k_c(S^1 \times \mathbb{R}; \mathbb{Z})$'yi, $S^1 \times [-r, r]$ kofinal ailesini kullanarak, @def:pdual-compact-supports tanımından hesaplayın. Sonucu @exr:pdual-noncompact ile karşılaştırın. Sonra $H^k_c$'nin homotopi denkliği altında değişmez olmadığını ve bir has dönüşümün, yani kompakt kümelerin ters görüntüleri kompakt olan bir dönüşümün, $H^k_c$ üzerinde dönüşümler indüklediğini gösterin.
:::

::: exercise exr:pdual-poincare1899b {level=4 source=poincare1899b}
Poincaré birinci ekinde, Heegaard'ın 1895 tarihli dualiteye itirazını dual hücrelerle yanıtladı. $\mathcal{K}$, her $k$-simpleksin dual hücresi $n - k$ boyutlu bir hücre olan, üçgenlenmiş, kapalı ve yönlendirilebilir bir $n$-manifold olsun. Dual hücrelerin hücresel zincir kompleksinin, $k$ derecesi $n - k$'ye gönderilerek ve uygun işaretlerle, @prop:pdual-dual-surface önermesinin $n = 2$ için gösterdiği gibi, $\mathcal{K}$'nin simpleksel kozincir kompleksine izomorf olduğunu gösterin. $H_{n-k}(M) \cong H^k(M)$'yi ve Betti sayılarının ve burulmanın simetrisini çıkarın. $\mathbb{R}P^2$ için hangi varsayım sağlanmaz ve $\mathbb{Z}/2$ ile geriye ne kalır?
:::

::: exercise exr:pdual-lefschetz1926 {level=4 source=lefschetz1926}
Lefschetz, genel konumda bulunan, tümler boyutlu iki çevrimin kesişim sayısını, kesiştikleri noktalar üzerinden işaretlerin bir toplamı olarak tanımladı. $\mathbb{R}^2 / \mathbb{Z}^2$ simidi üzerinde $c_1$ ve $c_2$, $\gcd(p, q) = \gcd(r, s) = 1$ ve $p s - q r \ne 0$ olmak üzere, $0$'dan $(p, q)$ ve $(r, s)$ yönlerinde geçen doğruların görüntüleri olsun. Bunların, hepsi aynı işaretli, tam olarak $|p s - q r|$ noktada kesiştiğini gösterin. $a_1$ ve $a_2$, $H^1(T)$'nin $a_i \frown [T] = [c_i]$ olan sınıfları olsun. $Q_T(a_1, a_2) = \pm (p s - q r)$ olduğunu, dolayısıyla kesişim sayısının, uzlaşımların belirlediği bir işaret farkıyla, kesişim formu olduğunu gösterin.
:::

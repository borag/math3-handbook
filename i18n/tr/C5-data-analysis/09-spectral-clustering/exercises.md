---
title: "Alıştırmalar"
source: content/C5-data-analysis/09-spectral-clustering/exercises.md
source_hash: "741d4f32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spc-path-laplacian {level=1}
$P_4$, köşeleri 1, 2, 3, 4 ve ayrıtları $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$ olan, bütün ağırlıkları 1 olan yol olsun. $D$, $L$ ve $L_{\mathrm{sym}}$'yi yazın. $L_{\mathrm{sym}}$'nin özdeğerlerinin $0$, $\frac12$, $\frac32$ ve $2$ olduğunu gösterin ve her biri için $L_{\mathrm{rw}}$'nin bir özvektörünü verin.
:::

::: exercise exr:spc-conductance-hand {level=1}
@fig:spc-cuts içindeki çizgede 0-4 köşeleri soldaki $K_5$'i, 5-9 köşeleri sağdakini oluşturur ve köşe 10 yapraktır. $\{10\}$ yaprağının, sağdaki $\{5, \dots, 9\}$ grubunun ve $\{0, 1, 2, 3, 4\}$ kümesinin iletkenliğini bulun. $\lambda_2(L_{\mathrm{sym}}) = 0.1390$ verildiğine göre her değerin $\lambda_2 / 2$'nin üstünde olduğunu kontrol edin.
:::

::: exercise exr:spc-star {level=1}
$K_{1, m}$, $m \ge 2$ yaprağa birleştirilmiş bir merkezi olan yıldız olsun. $L_{\mathrm{sym}}$'nin özdeğerlerinin $0$, katlılığı $m - 1$ olan $1$ ve $2$ olduğunu gösterin. Yıldızın iletkenliğini bulun.
:::

::: exercise exr:spc-incidence {level=2}
@prop:spc-quadratic-forms önermesinin ikinci bir ispatını verin. Her $e = \{i, j\}$ ayrıtına bir yön verin ve $B$, satırları ayrıtlarla indislenen, @def:lap-incidence tanımındaki geliş matrisi olsun. $\Omega$, ayrıt ağırlıklarının köşegen matrisi olsun. @prop:lap-incidence önermesindeki gibi $L = B^{\mathsf T} \Omega B$ olduğunu gösterin ve kuadratik formu okuyun.
:::

::: exercise exr:spc-gershgorin {level=2}
@prop:spc-spectrum-range önermesinin ikinci bir ispatını verin. $L_{\mathrm{rw}}$'nin Gershgorin disklerinin (@thm:man-gershgorin) hepsinin merkezinin 1 ve yarıçapının 1 olduğunu gösterin ve $L_{\mathrm{rw}}$'nin gerçek özdeğerlerinin $[0, 2]$ içinde olduğu sonucuna varın. $L$'nin diskleri hangileridir ve hangi sınırı verirler?
:::

::: exercise exr:spc-d-inner {level=2}
$\langle x, y \rangle_D = x^{\mathsf T} D y$ olsun. $\langle L_{\mathrm{rw}} x, y \rangle_D = \langle x, L_{\mathrm{rw}} y \rangle_D$ olduğunu gösterin. @thm:spc-laplacians teoreminin 2. maddesini başka bir yoldan çıkarın: $L_{\mathrm{rw}}$'nin özdeğerleri gerçektir ve $\langle \cdot, \cdot \rangle_D$ için ortonormal olan özvektörlerden oluşan bir tabanı vardır.
:::

::: exercise exr:spc-bipartite {level=2}
2'nin, ancak ve ancak çizgenin bir bağlantılı bileşeni iki parçalı ise $L_{\mathrm{sym}}$'nin bir özdeğeri olduğunu gösterin. Karşıtı için @prop:spc-spectrum-range ispatındaki $(a - b)^2 \le 2 a^2 + 2 b^2$ eşitsizliğinde eşitlik durumunu kullanın.
:::

::: exercise exr:spc-kway-ratio {level=3}
Bir $A_1, \dots, A_k$ bölüntüsü için $H$, @sec:spc-cuts kısmındaki, $i \in A_j$ için $h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$ olan matris olsun.

1. $H^{\mathsf T} H = I_k$ ve $\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$ olduğunu gösterin.
2. $-L$ için @eq:eym-trace-max eşitliğini kullanarak, sütunları ortonormal olan her $H$ için $\operatorname{tr}(H^{\mathsf T} L H)$'nin en az $L$'nin $\lambda_1 + \dots + \lambda_k$ toplamı olduğunu, eşitliğin özvektörlerde sağlandığını gösterin.
3. $k$ kümeye her bölüntü için $\operatorname{RatioCut}$'ın en az $L$'nin $\lambda_2 + \dots + \lambda_k$ toplamı olduğu sonucuna varın.
:::

::: exercise exr:spc-kway-ncut {level=3}
@exr:spc-kway-ratio alıştırmasını normalleştirilmiş kesim için, $h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$ ve $T = D^{1/2} H$ ile yineleyin. $\operatorname{Ncut}(A_1, \dots, A_k)$'nin en az $L_{\mathrm{sym}}$'nin $\lambda_2 + \dots + \lambda_k$ toplamı olduğunu ve gevşetilmiş en iyi çözümün @alg:spc-njw algoritmasındaki $U$ matrisi olduğunu gösterin.
:::

::: exercise exr:spc-perturbation-rows {level=3}
$Z$ ve $\hat U$, sütunları ortonormal olan $n \times k$ boyutlu matrisler olsun ve $Z^{\mathsf T} \hat U = P \cos \Theta \, R^{\mathsf T}$, @def:ept-canonical-angles tanımındaki gibi bir tekil değer ayrışımı olsun.

1. $Q = P R^{\mathsf T}$ ile $\lVert \hat U - Z Q \rVert_F^2 = 2 \sum_i (1 - \cos \theta_i) \le 2 \sum_i \sin^2 \theta_i$ olduğunu gösterin.
2. @thm:spc-perturbation koşullarında $\lVert \hat U - Z Q \rVert_F \le \sqrt{2k} \, \lVert E \rVert / \delta$ olduğu sonucunu çıkarın.
3. $\hat U$'nun en çok $2 k \lVert E \rVert^2 / (\delta^2 r^2)$ satırının, $Z Q$'nun karşılık gelen satırlarından $r$ ya da daha fazla uzaklıkta olduğunu gösterin.
:::

::: exercise exr:spc-cheeger-tight {level=3}
1. $Q_d$ hiperküpü için $\lambda_2(L_{\mathrm{sym}}) = 2/d$ olduğunu ve köşelerin, birinci koordinatı sabit olan yarısından oluşan bir kümenin iletkenliğinin $1/d$ olduğunu gösterin. @thm:spc-cheeger teoreminden $\varphi(Q_d) = 1/d$ olduğu, dolayısıyla teoremin sol tarafına ulaşıldığı sonucunu çıkarın.
2. $n$ çift sayı olmak üzere $C_n$ döngüsü için $\lambda_2(L_{\mathrm{sym}}) = 1 - \cos(2 \pi / n)$ ve $\varphi(C_n) = 2 / n$ olduğunu gösterin. $n \to \infty$ iken $\varphi(C_n) / \sqrt{2 \lambda_2} \to 1 / \pi$ olduğunu gösterin.
:::

::: exercise exr:spc-ncut-assoc {level=4 source=shimalik2000}
Shi ve Malik, bir $V = A \cup B$ ayrımı için normalleştirilmiş birlikteliği $\operatorname{Nassoc}(A, B) = w(A, A) / \operatorname{vol} A + w(B, B) / \operatorname{vol} B$ olarak tanımlar. $\operatorname{Ncut}(A, B) = 2 - \operatorname{Nassoc}(A, B)$ olduğunu gösterin. Demek ki normalleştirilmiş kesim grupları aynı anda hem birbirinden uzak hem de kendi içinde sıkı yapar. Aynısı oran kesimi için doğru mudur?
:::

::: exercise exr:spc-ncut-walk {level=4 source=vonluxburg2007}
$X_0, X_1$, matrisi $P = D^{-1} W$ olan ve $\pi_i = d_i / \operatorname{vol} V$ dağılımından başlatılan rastgele yürüyüşün iki adımı olsun. $\pi$'nin durağan olduğunu ve şu eşitliğin geçerli olduğunu gösterin:
$$ \operatorname{Ncut}(A, \bar A) = \Pr(X_1 \in \bar A \mid X_0 \in A) + \Pr(X_1 \in A \mid X_0 \in \bar A) . $$
Demek ki normalleştirilmiş kesimi küçük olan bir ayrım, yürüyüşün seyrek olarak terk ettiği bir küme çiftidir. $\varphi(A)$'yı aynı yolla ifade edin.
:::

::: exercise exr:spc-karate-lanczos {level=2 compute=true}
Karate kulübü için $L_{\mathrm{sym}}$'nin Fiedler vektörünü hem tam yeniden ortogonalleştirmeli Lanczos yöntemiyle hem de yoğun bir özdeğer çözücüyle hesaplayın ve bir işaret seçiminden sonra bunları karşılaştırın. İşarete göre ayrımın ve en iyi tarama kümesinin iki yanındaki üyeleri listeleyin ve tarama kümesinin iletkenliğini bulun. Kaç Lanczos adımı $\lambda_2$'yi $10^{-10}$ doğrulukla verir?
:::

::: exercise exr:spc-moons-graph {level=2 compute=true}
@sec:spc-algorithm kısmındaki 200 simüle hilal noktasını (tohum 20261901) alın. @alg:spc-njw algoritmasını $k = 3, \dots, 15$ için $k$-en yakın komşu çizgesinde, aynı $k$'ler için karşılıklı çizgede ve $\sigma = 0.05, 0.1, \dots, 0.4$ için Gauss çizgesinde çalıştırın. Düzeltilmiş Rand indeksini parametreye karşı çizin ve biçimini her çizgenin bileşen sayısıyla açıklayın.
:::

::: exercise exr:spc-digits-variants {level=2 compute=true}
@sec:spc-graphs kısmındaki rakamlar çizgesinde @alg:spc-njw algoritmasını iki çeşitlemesiyle karşılaştırın: ölçeklemesiz $D^{-1/2} U$'nun satırları (Shi ve Malik) ve $L$'nin özvektörleri. Sonra komşuların sayısını 5'ten 20'ye kadar değiştirin. Her birinin düzeltilmiş Rand indeksini ve 1 rakamlarını tutan kümeleri bildirin.
:::

::: exercise exr:spc-blobs-gap {level=2 compute=true}
@fig:spc-spectrum içindeki üç simüle grup için $L_{\mathrm{sym}}$'nin $\lambda_4 - \lambda_3$ farkını 0.1'den 4'e kadar $\sigma$'ya karşı çizin. Özdeğer boşluğu kuralı hangi $\sigma$'lar için $k = 3$'ü seçer? Bunu, grupların standart sapmasını 0.7'den 1.2'ye çıkararak yineleyin.
:::

::: exercise exr:spc-lean-ones {level=2 lean=true}
Lean'de, Mathlib ile, basit bir çizgenin Laplasyeni `SimpleGraph.lapMatrix`'tir ve `SimpleGraph.lapMatrix_mulVec_apply'`, $L f$'nin $i$. satırının $\sum_{j \sim i} (f_i - f_j)$ olduğunu söyler. Bu çizgeler için @thm:spc-laplacians teoreminin 3. maddesini ispatlayın: $L \mathbf{1} = 0$. Mathlib'de bu sonuç `SimpleGraph.lapMatrix_mulVec_one_eq_zero` adıyla vardır; onu satır formülünden ispatlayın.

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  sorry
```
:::

::: lean exr:spc-lean-ones
:::

## Konuşalım

- Karate kulübünün üyeleri 11 bağ kesti, spektral ayrımlar ise 10 bağ keser. Üyeler kötü mü seçti, yoksa bağların çizgesi onların önem verdiği bir şeyi mi kaçırıyor?
- Spektral kümeleme halkaları bulur, çünkü çizge yalnızca yakın noktaları birleştirir. “Yakın”ı kim seçer ve yanıtın ne kadarına bu seçim karar verir?
- Özdeğer boşluğu kuralı rakamlarda başarısız olur. Grupların sayısını önceden isteyen bir yönteme güvenir miydiniz ve etiketsiz veri için bu sayıyı nasıl seçerdiniz?

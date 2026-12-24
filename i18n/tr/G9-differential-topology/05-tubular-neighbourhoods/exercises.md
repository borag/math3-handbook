---
title: Alıştırmalar
source: content/G9-differential-topology/05-tubular-neighbourhoods/exercises.md
source_hash: "e1715940"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tubn-circle-tube {level=1}
$S$, bir $P \subset \mathbb{R}^3$ düzleminde yarıçapı $r > 0$ olan bir çember olsun ve $S$'nin $v$ normal vektörleri için $E(z, v) = z + v$ olsun.

1. $S$'yi $P$'nin bir altmanifoldu olarak ele alın. Hangi $c > 0$ değerleri için $E$, uzunluğu $c$'den küçük olan normal vektörler üzerinde birebirdir? En büyük $c$ için görüntüyü betimleyin.
2. Aynısını $\mathbb{R}^3$'ün bir altmanifoldu olarak $S$ için yapın.
3. $P$'nin ve $\mathbb{R}^3$'ün hangi noktaları $S$'nin böyle hiçbir tüpünde değildir?
:::

::: exercise exr:tubn-pullback-normal {level=1}
$f \colon M \to N$ sınırı olmayan manifoldlar arasında pürüzsüz bir dönüşüm, $Z \subseteq N$ bir altmanifold olsun, $f \pitchfork Z$ olsun ve $S = f^{-1}(Z)$ boş olmasın.

1. $\nu_S$ normal demetinin, $\nu_Z$'nin $f|_S \colon S \to Z$ altındaki geri çekmesine izomorf olduğunu gösterin.
2. Bir regüler değerin seviye kümesinin aşikâr bir normal demeti olduğu sonucunu çıkarın.
3. $C \subset S^2$, $S^2$ üzerinde tek bir $g = 0$ denklemiyle verilen bir kapalı eğri olsun ve $\operatorname{grad} g$, $C$ boyunca $S^2$'ye normal olmasın. $\nu_C$'nin aşikâr olduğunu gösterin. Bu, $S^2$ içindeki her kapalı eğri için neden geçerlidir?
:::

::: exercise exr:tubn-klein-annulus {level=1}
$K$, @ex:tubn-klein-curves içindeki Klein şişesi ve $A \subset K$, $x = 0$ doğrusunun görüntüsü olsun. $C \subset K$, $A$'ya transversal olan bir kapalı eğri olsun. $C$'nin şeridinin ancak ve ancak $C$ ile $A$'nın ortak noktalarının sayısı çift ise bir dairesel halka olduğunu gösterin. Örnekteki dört eğriyi kontrol edin.
:::

::: exercise exr:tubn-move-point {level=1}
$p, q \in \mathbb{R}^n$ farklı noktalar ve $B$ her ikisini de içeren bir açık yuvar olsun.

1. Akışı, desteği $B$ içinde olan ve $\Phi_1(p) = q$ koşulunu sağlayan bir $\Phi$ çevreleyen uzay izotopisi olan bir vektör alanı yazın.
2. $\lambda \colon \mathbb{R}^n \to [0, 1]$ kompakt destekli ve pürüzsüz olsun, $\lambda(p) = 1$ olsun ve bir $c < 1$ sabitiyle $|\operatorname{grad} \lambda| \cdot |q - p| \leq c$ olsun. $\Phi_t(y) = y + h(t)\lambda(y)(q - p)$ dönüşümünün $p$'den $q$'ya bir çevreleyen uzay izotopisi olduğunu gösterin. Burada $h$ bir basamak fonksiyonudur.
3. $|q - p| < R$ ise, desteği $p$ merkezli $R$ yarıçaplı $B$ yuvarı içinde olan, madde 2'deki gibi bir $\lambda$ fonksiyonunun var olduğunu gösterin.
:::

::: exercise exr:tubn-double-mobius {level=2}
$X$ kapalı Möbius şeridi, yani $\mathbb{R} \times [-1, 1]$'in $(x, v) \mapsto (x + 1, -v)$ ile bölümü olsun.

1. $X$'in çiftlenmişinin @ex:tubn-klein-curves içindeki $K$ Klein şişesine difeomorf olduğunu gösterin. $K$'nin hangi eğrileri iki özdür ve hangi eğri dikiştir?
2. Bir açık diski çıkarılmış Möbius şeridinin çiftlenmişi hangi yüzeydir?
:::

::: exercise exr:tubn-double-bounds {level=2}
$X$ sınırı olan kompakt bir manifold olsun.

1. $\kappa$, $\partial X$'in bir yakası olsun. Tam olarak $\partial X$ üzerinde $0$ olan ve küçük $s$ için $b(\kappa(y, s)) = s$ koşulunu sağlayan pürüzsüz bir $b \colon X \to [0, \infty)$ fonksiyonunun var olduğunu gösterin.
2. $X' = \{ (x, s) \in X \times \mathbb{R} : s^2 \leq b(x) \}$ olsun. $X'$'nün, sınırı $s^2 = b(x)$ kümesi olan kompakt bir manifold olduğunu gösterin. Köşe yoktur.
3. $X'$'nün sınırının $D(X)$ çiftlenmişine difeomorf olduğunu gösterin. Demek ki kompakt bir manifoldun her çiftlenmişi, kompakt bir manifoldun sınırıdır.
4. $S^n$'nin, simidin ve Klein şişesinin birer sınır olduğu sonucunu çıkarın.
:::

::: exercise exr:tubn-hopf-boundary {level=3}
$X$, boyutu $n \geq 1$ olan, sınırı olan kompakt bir manifold olsun. $V$ de $X$ üzerinde, $\partial X$'in her noktasında dışarıyı gösteren ve sonlu sayıda sıfırı olan sürekli bir vektör alanı olsun. Poincaré ve Hopf'un teoremi şunu söyler:
$$ \sum_{V(p) = \mathbf{0}} \operatorname{ind}_p(V) = \chi(X) . $$ {#eq:tubn-hopf-boundary}

1. Çiftlenmiş için $\chi(D(X)) = 2\chi(X) - \chi(\partial X)$ olduğunu gösterin.
2. @eq:tubn-hopf-boundary eşitliğini çift $n$ için ispatlayın. $X$'in bir kopyası üzerinde $V$'yi, öbürü üzerinde $-V$'yi ve @thm:oint-poincare-hopf sonucunu kullanın.
3. Eşitliği tek $n$ için, @exr:tubn-double-bounds alıştırmasındaki $X'$ manifoldu ve büyük bir $c$ için $(V(x), cs)$ alanı ile ispatlayın.
4. Teoremi $D^n$ için kontrol edin. $V$ içeriyi gösterirse toplam nedir?
:::

::: exercise exr:tubn-euler-sum {level=2}
$M$ ve $N$, boyutu $n \geq 2$ olan, sınırı olmayan, yönlendirilebilir olan ya da olmayan kompakt bağlantılı manifoldlar olsun.

1. $\chi(M \# N) = \chi(M) + \chi(N) - \chi(S^n)$ olduğunu gösterin.
2. $\chi$'yi $k$ tane $\mathbb{R}P^2$ kopyasının bağlantılı toplamı için ve $k$ tane $\mathbb{C}P^2$ kopyasının toplamı için hesaplayın.
3. Her $m$ tam sayısı için, $\chi = m$ olan, sınırı olmayan kompakt bağlantılı bir 4-manifoldun var olduğunu gösterin.
:::

::: exercise exr:tubn-collar-field {level=2}
@thm:tubn-collar içindeki madde 1'i, sınırı kompakt olan bir $X$ manifoldu için ikinci bir yolla ispatlayın.

1. Bir birimin ayrışımı ile $X$ üzerinde, $\partial X$'in her noktasında içeriyi gösteren pürüzsüz bir $V$ alanı kurun.
2. Öyle bir $\varepsilon > 0$ olduğunu gösterin ki her $y \in \partial X$ için $V$'nin $X$ içinde $y$'den başlayan bir $\theta_s(y)$, $0 \leq s < \varepsilon$, integral eğrisi vardır ve $\theta$ pürüzsüzdür.
3. Küçük $\varepsilon'$ için $\kappa(y, s) = \theta_{\varepsilon' s}(y)$ dönüşümünün bir yaka olduğunu gösterin.
:::

::: exercise exr:tubn-proper-diffeo {level=2}
1. Has bir $p \colon \mathbb{R}^n \to \mathbb{R}^n$ batırmasının bir difeomorfizma olduğunu gösterin.
2. $n > m \geq 1$ olmak üzere has bir $\mathbb{R}^n \to \mathbb{R}^m$ batırmasının var olmadığını gösterin. İpucu: bir $F$ lifi $\mathbb{R}^n$ içinde büzülebilirdir. Bu büzülmeyi bir $p^{-1}(Q) \cong F \times Q$ kümesinin içine taşıyın.
3. Birebir olmayan bir $\mathbb{R}^2 \to \mathbb{R}^2$ batırması bulun.
:::

::: exercise exr:tubn-two-discs {level=2}
1. $S^1$'in her $\varphi$ difeomorfizmasının, difeomorfizmalar üzerinden, özdeşliğe ya da $w \mapsto \bar{w}$ yansımasına izotop olduğunu gösterin.
2. $\Sigma$, $D^2$'nin iki kopyasını $S^1$'in bir difeomorfizmasıyla yapıştırmanın sonucu olsun. $\Sigma$'nın $S^2$'ye difeomorf olduğunu gösterin.
3. $S^1$'in her difeomorfizmasının $D^2$'nin bir difeomorfizmasına genişlediğini gösterin.
:::

::: exercise exr:tubn-one-form {level=3}
$M$ sınırı olmayan kompakt bağlantılı bir manifold ve $\alpha$, $M$ üzerinde sıfırı olmayan kapalı bir $1$-form olsun. $M$ içindeki her $\gamma$ kapalı eğrisi için $\int_\gamma \alpha$'nın bir tam sayı olduğunu varsayın.

1. $f^*(dt) = \alpha$ olan bir $f \colon M \to \mathbb{R}/\mathbb{Z}$ liflenmesinin var olduğunu gösterin.
2. İntegraller, $d \geq 1$ olmak üzere bir $d\mathbb{Z}$ grubu oluşturur. $f$'nin liflerinin tam olarak $d$ bileşeni olduğunu gösterin.
3. $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerindeki $\alpha = 2\,dx + 4\,dy$ için $f$'yi, $d$'yi ve lifleri bulun.
:::

::: exercise exr:tubn-homology-spheres {level=3}
Burada *homoloji küresi*, $S^n$'nin homoloji gruplarına sahip olan, sınırı olmayan, kompakt, bağlantılı, yönlendirilmiş bir $n$-manifolddur. $M$ ve $N$ sınırı olmayan, kompakt, bağlantılı, yönlendirilmiş $n$-manifoldlar olsun, $n \geq 3$.

1. $M \# N$'nin ancak ve ancak $M$ ve $N$ homoloji küreleri ise bir homoloji küresi olduğunu gösterin.
2. $\pi_1(M \# N)$'nin, $\pi_1(M)$ ile $\pi_1(N)$'nin serbest çarpımı olduğunu gösterin.
3. $G$ grubu sonlu olan ve aşikâr olmayan bir $P$ homoloji 3-küresinin var olduğunu varsayın. (Poincaré $120$ elemanlı bir tane bulmuştur.) Hiçbir ikisi birbirine homeomorf olmayan sonsuz sayıda homoloji 3-küresi olduğunu gösterin. İpucu: $G$'ye giden homomorfizmaları sayın.
:::

::: exercise exr:tubn-mapping-tori {level=3}
$f$, sınırı olmayan bir $M$ manifoldunun bir difeomorfizması olsun. $f$'nin *dönüşüm simidi* $T_f$, $M \times \mathbb{R}$'nin $(x, s) \mapsto (f^{k}(x), s - k)$, $k \in \mathbb{Z}$, dönüşümleriyle bölümüdür.

1. $T_f$'nin bir manifold olduğunu ve $(x, s) \mapsto s$'nin, lifleri $M$'ye difeomorf olan bir $T_f \to \mathbb{R}/\mathbb{Z}$ lif demeti verdiğini gösterin.
2. $f$ ve $g$, $M$'nin difeomorfizmaları üzerinden izotop olsun. $T_f$ ile $T_g$'nin difeomorf olduğunu gösterin.
3. $S^1$'in difeomorfizmalarının dönüşüm simitleri hangi yüzeylerdir?
4. $M$ kompakt olsun ve $p \colon E \to \mathbb{R}/\mathbb{Z}$, bir lifi $M$'ye difeomorf olan has bir batırma olsun. $E$'nin, $M$'nin bir dönüşüm simidi olduğunu gösterin.
:::

::: exercise exr:tubn-rn-isotopic {level=3}
1. $\mathbb{R}^n$'nin, $n \geq 1$, yön koruyan her $f$ difeomorfizmasının, difeomorfizmalar üzerinden, özdeşliğe izotop olduğunu gösterin.
2. $f(x) = x + \mathbf{e}_1$ ötelemesi için böyle hiçbir izotopinin kompakt destekli olmadığını, ama her $B$ yuvarı için $B$ üzerinde $f$ ile aynı olan kompakt destekli bir çevreleyen uzay izotopisinin var olduğunu gösterin.
3. Madde 2'yi, madde 1'deki gibi her $f$ için ispatlayın: her $B$ yuvarı için, kompakt destekli ve $B$ üzerinde $\Phi_1 = f$ olan bir $\Phi$ çevreleyen uzay izotopisi vardır.
:::

::: exercise exr:tubn-tischler {level=4 source=tischler1970}
$M$ sınırı olmayan kompakt bağlantılı bir manifold olsun. Aşağıdaki önermelerin denk olduğunu gösterin.

1. $M$'den çembere bir batırma vardır, yani $M$ çember üzerinde bir lif demetidir.
2. $M$ üzerinde sıfırı olmayan kapalı bir $1$-form vardır.

İpucu: sıfırı olmayan bir kapalı form, küçük bir değişiklikten sonra da sıfırsız kalır. Onu, kapalı eğriler üzerindeki integralleri rasyonel olacak şekilde değiştirin ve @exr:tubn-one-form alıştırmasını kullanın.
:::

::: exercise exr:tubn-reach-curves {level=2 compute=true}
On eğrinin her biri üzerinde, $t \in [0, 2\pi]$ parametresinin eşit adımlarında $2000$ nokta alın. Eğriler şunlardır: yarı eksenleri $(1, 1)$, $(2, 1)$, $(3, 1)$ ve $(3, 2)$ olan elipsler, kutupsal koordinatlarda $r = 1 + a \cos(kt)$ ile verilen, $(a, k) = (0.1, 3), (0.3, 2), (0.2, 5)$ olan düzlem eğrileri ve şu simit düğümleri:
$$ \bigl( (2 + \cos qt) \cos pt, \ (2 + \cos qt) \sin pt, \ \sin qt \bigr) , \qquad (p, q) = (2, 3), (2, 5), (3, 5) . $$ {#eq:tubn-knots}

1. Her eğri için @alg:tubn-reach çıktısını ve $1/\kappa$ sayısını hesaplayın. Hangi eğrilerde belirleyici olan bir darboğazdır?
2. $r = 1 + a \cos(kt)$ eğrisinin $t = 0$ ve $t = \pi/k$ noktalarındaki eğriliğini elle hesaplayın. Bu parametreler neden eğriliğin kritik noktalarıdır? Üç $(a, k)$ ikilisi için büyük olan değeri programla karşılaştırın.
3. $(2, 1)$ elipsini $20$ ve $200$ noktayla tekrarlayın. Hata, nokta sayısına nasıl bağlıdır?
:::

::: exercise exr:tubn-lean-flow {level=3 lean=true}
$E$, $\mathbb{R}$ üzerinde bir normlu uzay olsun ve $V_t$, $E$ üzerinde, bütün $t$ değerleri için aynı $K$ sabitiyle Lipschitz olan, zamana bağlı bir alan olsun. Her $a$ zamanı ve her $x$ noktası için, $y' = V_t(y)$ denkleminin $\Phi(a, a, x) = x$ koşulunu sağlayan bir $t \mapsto \Phi(a, t, x)$ çözümünün bütün zamanlar için verildiğini varsayın. Her $t$ için $x \mapsto \Phi(0, t, x)$ dönüşümünün birebir örten olduğunu Lean'de ispatlayın. Mathlib'deki teklik teoremi `ODE_solution_unique_univ` adını taşır.

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  sorry
```
:::

## Konuşalım

- Bir kupanın üzerine çizdiğiniz kapalı bir eğrinin çevresinden kâğıt bir şerit geçirin: bir kez gövdenin çevresinden, bir kez de kulpun içinden. Hangi şeritleri elde edersiniz ve kupada Möbius şeridi veren bir kapalı eğri var mıdır? Odanızda böyle bir eğriyi nerede bulabilirsiniz?
- Bir ipteki düğüm, bir nokta gibi görünene kadar sıkılabilir. Bu neden düz bir ipe bir izotopi değildir? @fig:tubn-microscope içindeki mikroskop ne gösteriyor?
- İki kişi bir yerküreden birer disk kesip çıkarıyor, biri kuzey kutbunun yakınından, öbürü ekvatorun üzerinden, ve disklerden biri yıldız biçiminde. Geriye kalanların “aynı” olduğunu onlara nasıl açıklardınız? Tam olarak ne aynıdır, ne değildir?
- Bir kare yuvarlak hâle getirilebilir. Bu, köşelerin önemli olmadığı anlamına mı gelir? Karenin, pürüzsüz yapının unuttuğu bir özelliğini ve koruduğu bir özelliğini söyleyin.

*Proje.* Düzlemdeki bir kapalı eğriyi @alg:tubn-flow ile hareket ettiren ve bir kare ızgaranın nasıl birlikte taşındığını çizen bir program yazın; eğriyi ve hareketi siz seçin. Sonra eğrinin, hareketin ortasında kendi içinden geçmesini sağlayın. Alana ne olur, ızgaraya ne olur? Bunu @thm:tubn-isotopy-extension varsayımlarıyla karşılaştırın.

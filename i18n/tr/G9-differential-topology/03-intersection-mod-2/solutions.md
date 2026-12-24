---
title: Çözümler
source: content/G9-differential-topology/03-intersection-mod-2/solutions.md
source_hash: "a03eb2e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mint-opening
1. Eğriler kapalıdır, bu yüzden yalnızca kesişmeler varsa kesişmelerin sayısı çifttir. Ya biri yanlış saymıştır, ya bir buluşma noktası eğrilerin birbirine değdiği bir noktadır, ya da üçgenin bir köşesi çembere bir yandan değmektedir.
2. $T_i$ üçgenleri ve $\mathbf{o}$ noktası düzlemde bulunur ve sınırların toplamı $P$'dir. Simit üzerinde son üçgen kapanmaz: paralel boyunca bir turdan sonra $\mathbf{o}$ noktası farklı bir yükseltmeye geçmiştir.
3. Büyüyen $x$ yönündeki her kesişme bir tur ekler, bu yüzden üç kez dolanır. $2$ modülüne göre sayı $1$'dir, bu yüzden meridyenden ayrılacak şekilde hareket ettirilemez.
:::

::: answer chk:mint-number
1. $3 \cdot 2 - 5 \cdot 1 = 1$, bu yüzden sayı $1$'dir ve düz ilmekler bir kez kesişir.
2. $Z$ kümesi kapalıdır ve $f$ onunla yalnızca $\mathbf{u} = \mathbf{p}$ için buluşur; orada teğet yönler farklıdır. Böylece $I_2(f, Z) = 1$ olur ve @thm:mint-boundary gereğince $f$ diske genişlemez. $S^1 \times \mathbb{R}$ manifoldu kompakt değildir ve bunun bir önemi yoktur.
3. $L$'nin sınırı $\partial H$'den okunur. $\partial H$ yalnızca $g_0$ ve $g_1$'e yakın olsaydı, sayım başka dönüşümlerin nokta sayılarını verirdi; oysa iddia $g_0$ ve $g_1$ hakkındadır.
:::

::: answer chk:mint-degree
1. $y$'yi ekvator üzerinde, $\varphi = 0$ olacak şekilde alın. İki ters görüntüsünün yakınında $f$ pürüzsüzdür ve türevi tersinirdir. Böylece $\deg_2 f \equiv 2 \equiv 0$. Dönüşüm kutuplarda pürüzsüz değildir, ama $f$'nin kendisiyle sayabiliriz, çünkü ters görüntülerin yakınında pürüzsüzdür.
2. Hayır. Büzülebilir bir uzay yollarla bağlantılıdır: büzülme her noktayı aynı noktaya taşır.
3. $M \cdot \{p\} = 1$ sayısı hâlâ doğrudur. Ama $\{p\} \times N$ bir noktadır ve boyutu pozitif değildir. $M \times \{q\} = M$'nin içermesi bir kürenin özdeşliğidir ve sabit bir dönüşüme homotop değildir.
:::

::: answer chk:mint-self
1. Hayır. Diskte ve biraz ötesinde çemberin yanında ilerleyen ve onunla buluşmayan bir eğri vardır, örneğin biraz daha büyük bir çember. Böylece $C \cdot C = 0$ olur ve $C$ iki yanlıdır.
2. Hayır. Transversal iseler ortak noktaların sayısı @prop:mint-bezout gereğince tektir, çünkü $3 \cdot 3 = 9$.
3. $0 \leq t \leq 4\pi$ için $t \mapsto [t, 1]$ eğrisini alın. Bu eğri iki turdan sonra kapanır ve özle buluşmaz, çünkü $v = 1 \neq 0$. Eğri boyunca $\partial/\partial v$ alanı iki turdan sonra işaretini korur, bu yüzden eğri iki yanlıdır. Eğri $E_1$ içinde bir diski sınırlasaydı, sabit bir ilmeğe homotop olurdu. Ama öze izdüşümü $z \mapsto z^2$'dir ve bunun $\pi_1(S^1) = \mathbb{Z}$ içindeki sınıfı $2$'dir. Demek ki sabit bir dönüşüme homotop değildir.
:::

::: answer chk:mint-separation
1. $z \mapsto z^2$ dönüşümünün derecesi $2$ modülüne göre $0$'dır, bu yüzden $\mathbf{0}$ noktasında $W_2 = 0$ olur. Ama $\mathbf{0}$ sınırlı bileşende bulunur. Demek ki $W_2 = 0$, bir noktanın dışarıda olduğunu söylemez.
2. Hayır. @prop:mint-sphere gereğince bir ilmek ile simidin sayısı $0$'dır.
3. “En az iki” adımı. $L$'yi bir kez kesen bir ilmek vardır, ama $\mathbb{R}P^2$ basit bağlantılı değildir, bu yüzden ilmeğin sabit bir dönüşüme homotop olması gerekmez. “En çok iki” adımı geçerlidir.
:::

::: answer chk:mint-borsuk-ulam
1. Birincisi @thm:mint-odd-map gereğince yoktur. İkincisi vardır: ekvatorun içermesi.
2. Yeryüzünün, antipodal dönüşümüyle birlikte, topoloji anlamında bir küre olduğunu, sıcaklık ile hava basıncının da yerin sürekli fonksiyonları olduğunu varsayarız. O zaman iddia, @cor:mint-common-zero içindeki 3. maddenin $n = 2$ hâlidir.
3. $\varphi$'nin türevi bir sıfırda $0$ ise $\varphi$'nin orada işaret değiştirmesi gerekmez. Örneğin $\varphi$, $1$'den aşağı inip $0$'a değebilir, yükselebilir ve sonra $0$'dan geçerek $-1$'e gidebilir. Bu iki sıfır verir.
:::

::: answer chk:mint-computing
1. Ağ kapalı değildir, bu yüzden @prop:mint-mesh uygulanamaz. Ama ışın $(1, 0, 0)$'a yakın bir yönde çıkar. Açık üstten geçmez, bu yüzden cevap kapalı küpteki ile aynıdır. Açık yüz, büyüyen $x$ tarafındaki yüz ise her iç noktadan çıkan ışın onun içinden geçer ve “dışarıda” cevabı yanlıştır.
2. Hiçbiri. Her ayrıt öncekinin iki katı sayıda üçgene aittir, bu yüzden liste kapalı bir ağdır. Her ışın çift sayıda üçgenle buluşur.
3. $\mathbf{n} = (0 \cdot 1 - 0 \cdot 0, \ 0 \cdot 2 - 1 \cdot 1, \ 0) = (0, -1, 0)$, bu yüzden işaret $-\varepsilon$'un işaretidir, yani $-1$'dir.
:::

## Alıştırmalar

::: solution exr:mint-great-circles
1. Çemberlerin $E_1 \neq E_2$ düzlemleri $\mathbf{0}$'dan geçen bir doğruda kesişir ve bu doğru $S^2$'yi iki antipodal noktada, $\pm\mathbf{u}$ noktalarında keser. $C_i$'nin $\mathbf{u}$ noktasındaki teğet doğrusu $E_i \cap \mathbf{u}^\perp$'dir. Bu iki doğru farklıdır, çünkü $E_i$, $\mathbf{u}$ ve bu doğru tarafından gerilir. Böylece çemberler transversaldir ve $C_1 \cdot C_2 = 0$. Bir büyük çember bir dönmeyle bir başkasına homotoptur, bu yüzden $C_1 \cdot C_1 = C_1 \cdot C_2 = 0$ da olur.
2. $\mathbf{u}$ ve $-\mathbf{u}$ noktaları $\mathbb{R}P^2$'nin aynı noktasıdır. Bu yüzden iki doğru bir kez buluşur ve sayı $1$'dir. @prop:mint-sphere yalnızca $S^2$'den söz eder. $\mathbb{R}P^2$'de ispatı işlemez, çünkü bir noktası çıkarılmış $\mathbb{R}P^2$ bir Möbius şerididir ve büzülebilir değildir.
:::

::: solution exr:mint-circle-plane
$E$ söz konusu düzlem, $F$ de çemberin düzlemi olsun. $F = E$ ise bütün noktalar ortaktır. $F$ ve $E$ paralel ve farklı ise ortak nokta yoktur. Diğer durumda $F \cap E$, $F$ içinde bir doğrudur ve çember onunla $0$, $1$ ya da $2$ noktada buluşur. Çember bir ortak noktada $E$'ye ancak ve ancak oradaki teğet doğrusu $E$ içinde bulunmuyorsa transversaldir. Teğet doğru $F$ içinde bulunur, bu yüzden bu koşul onun $F \cap E$ doğrusu olmadığını söyler. Demek ki çember ve düzlem ancak ve ancak $0$ ya da $2$ ortak noktaları varsa transversaldir. Bu, örnekle uyuşur: transversal bir sayı çifttir. Bir ortak nokta durumunda çember düzleme değer ve küçük bir hareket $0$ ya da $2$ nokta verir.
:::

::: solution exr:mint-torus-self
1. @prop:mint-torus-loops içindeki formül $2 \cdot 1 - 1 \cdot 2 = 0$ verir. $f(t) = t(2, 1)$ olsun ve onu $(0, \frac14)$ kadar kaydırın. İki eğrinin bir ortak noktası, bir $r$ gerçek sayısı için $r(2, 1) + (0, \frac14) \in \mathbb{Z}^2$ verirdi. O zaman $2r = k$ bir tam sayıdır ve $r + \frac14 = \frac{2k + 1}{4}$ de bir tam sayıdır. Ama $2k + 1$ tektir. Demek ki kaydırılmış eğri $f$ ile buluşmaz.
2. Aynı formül gereğince sayı, $2$ modülüne göre $2d - c$'dir. Demek ki sayı ancak ve ancak $c$ tek ise $1$'dir.
3. $(a, b)$ sınıfından bir ilmeğin $(1, 0)$ ile sayısı $-b \equiv b$, $(0, 1)$ ile sayısı $a$'dır. Her ikisi $2$ modülüne göre $0$ ise $a$ ve $b$ çifttir. Bu durumda $ad - bc$ bütün $c$ ve $d$ için çifttir. Demek ki bunlar tam da $a$ ve $b$'nin çift olduğu ilmeklerdir.
:::

::: solution exr:mint-two-colours
*Kural.* $\mathbf{y}$ noktasını $W_2(f, \mathbf{y}) = 1$ ise kırmızıya, $0$ ise maviye boyayın. @prop:mint-winding gereğince bu, her bölge üzerinde sabittir.

*İspat.* $\mathbf{p}$, bir yayın kesişme olmayan bir noktası olsun. $\mathbf{p}$'nin yakınında $f$'nin görüntüsü bir pürüzsüz $\alpha$ yayıdır. Bunun nedeni, $\mathbf{p}$'nin $f$ altında yalnız bir $x_0$ ters görüntüsünün olması, $f' \neq \mathbf{0}$ olması ve çemberin geri kalanının görüntüsünün $\mathbf{p}$'yi içermeyen kompakt bir küme olmasıdır. $\mathbf{p}$'nin çevresinde, $\alpha$'nın iki parçaya ayırdığı küçük bir $D$ diski seçin. Parçalardan birinde öyle bir $\mathbf{y}$ noktası seçin ki $\mathbf{y}$'den $\mathbf{p}$'ye giden doğru parçası $\alpha$'yı $\mathbf{p}$'de kessin ve teğet boyunca olmasın. $\mathbf{p} - \mathbf{y}$ yönüne yakın bütün $\mathbf{v}$ yönleri için $\mathbf{y}$'den çıkan ışın $\alpha \cap D$ ile bir kez ve transversal olarak buluşur. @prop:mint-winding içindeki 2. madde gereğince $\mathbf{v}$'yi, $R$ ışını $f$'ye transversal olacak şekilde seçebiliriz. $\mathbf{y}'$, $R \cap D$'nin $\alpha$'nın öbür tarafındaki bir noktası olsun. $\mathbf{y}'$ noktasından $\mathbf{v}$ yönünde çıkan $R'$ ışını $R$'nin bir parçasıdır, bu yüzden $f$'ye transversaldir ve kesişme sayısı tam olarak bir eksiktir. Böylece $W_2(f, \mathbf{y}') \neq W_2(f, \mathbf{y})$. $\mathbf{y}$ ve $\mathbf{y}'$ noktalarının bölgeleri, $\mathbf{p}$'de yay boyunca uzanan iki bölgedir.
:::

::: solution exr:mint-lean-parity
1. Varsayım altında bir köşenin derecesi ancak ve ancak tek ise $1$'dir ve Mathlib, tek dereceli köşelerin sayısının çift olduğunu bilir. Bu, @prop:pou-one-manifolds ifadesinin ayrık biçimidir: dereceleri $1$ ve $2$ olan bir çizge yollardan ve döngülerden oluşur.
2. Hiçbir sol uç nokta bir sağ uç nokta değildir: $a_i = b_j$ ise nokta her iki aralıkta bulunur, bu yüzden $i = j$ olur ve bu $a_i < b_i$ ile çelişir. Aynı şekilde $a_i$'ler birbirinden farklıdır, $b_i$'ler de öyledir. Böylece $n + n$ uç nokta vardır.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  classical
  have key : (Finset.univ.filter fun v => G.degree v = 1)
      = Finset.univ.filter fun v => Odd (G.degree v) := by
    ext v
    rcases h v with hv | hv <;> simp [hv]
  rw [key]
  exact G.even_card_odd_degree_vertices

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  have ha i : a i ∈ Set.Icc (a i) (b i) := ⟨le_refl _, (hab i).le⟩
  have hb i : b i ∈ Set.Icc (a i) (b i) := ⟨(hab i).le, le_refl _⟩
  have eq_of {i j : Fin n} {x : ℝ} (hi : x ∈ Set.Icc (a i) (b i))
      (hj : x ∈ Set.Icc (a j) (b j)) : i = j := by
    by_contra hne
    exact Set.disjoint_left.mp (hd hne) hi hj
  have inja : Function.Injective a := fun i j h => eq_of (ha i) (h ▸ ha j)
  have injb : Function.Injective b := fun i j h => eq_of (hb i) (h ▸ hb j)
  have hdis : Disjoint (Finset.univ.image a) (Finset.univ.image b) := by
    rw [Finset.disjoint_left]
    intro x hxa hxb
    obtain ⟨i, -, rfl⟩ := Finset.mem_image.mp hxa
    obtain ⟨j, -, hj⟩ := Finset.mem_image.mp hxb
    have hij : j = i := eq_of (hb j) (hj ▸ ha i)
    subst hij
    exact absurd hj (hab j).ne'
  rw [Finset.card_union_of_disjoint hdis, Finset.card_image_of_injective _ inja,
    Finset.card_image_of_injective _ injb]
  exact ⟨_, rfl⟩
```
:::

::: solution exr:mint-homotopy-point
1. @lem:pou-stack gereğince, $g_0$ ve $g_1$ için, $y$'nin öyle bir açık $V$ komşuluğu vardır ki her $z \in V$ her iki dönüşümün regüler değeridir ve $\# g_i^{-1}(z) = \# g_i^{-1}(y)$. @cor:trnv-smooth-homotopy gereğince $g_0$'dan $g_1$'e pürüzsüz bir $G \colon X \times [0, 1] \to N$ homotopisi vardır. Sard teoremi gereğince $G$'nin regüler değeri olan bir $z \in V$ vardır. Bu nokta, $g_0$ ve $g_1$'den oluşan $\partial G$'nin de regüler değeridir. @thm:trnv-preimage-boundary gereğince $G^{-1}(z)$, sınır noktaları $g_0^{-1}(z)$ ve $g_1^{-1}(z)$'nin noktaları olan, $1$ boyutlu kompakt bir manifolddur. Böylece $\# g_0^{-1}(y) + \# g_1^{-1}(y) = \# g_0^{-1}(z) + \# g_1^{-1}(z)$ çifttir.
2. $G(\theta, t) = (4t - 2)\sin\theta$ olsun. O zaman $g_0 = -2\sin\theta$ ve $g_1 = 2\sin\theta$ fonksiyonlarının basit sıfırları $0$ ve $\pi$'dir. Ama $G^{-1}(0)$, $t = \frac12$ çemberi ile $\theta = 0$ ve $\theta = \pi$ doğru parçalarının birleşimidir. $(0, \frac12)$ yakınında bu bir haçtır ve haç bir manifold değildir: merkezin küçük bağlantılı bir komşuluğunun, merkez çıkarılınca, iki değil dört bileşeni vardır.
:::

::: solution exr:mint-core-complement
1. $E_1$ içinde $[t, v] = [t + 2\pi, -v]$ olur. Böylece özün dışındaki her nokta $v > 0$ olan bir $[t, v]$'dir: $v < 0$ ise öbür adı kullanın. $\mathbb{R} \times (0, \infty)$ kümesi bağlantılıdır ve sürekli $(t, v) \mapsto [t, v]$ dönüşümü altındaki görüntüsü tümleyenin tamamıdır.
2. @prop:mint-one-sided gereğince $C$'nin, $C$ öz olacak şekilde $E_1$'e difeomorf olan bir açık $U$ komşuluğu vardır. Böylece $U \setminus C$, 1. madde gereğince bağlantılıdır. $D$, $N \setminus C$'nin bir bileşeni olsun. $D$'nin kapanışı $C$ ile buluşur, çünkü aksi hâlde $D$, $N$ içinde açık ve kapalı olurdu. Demek ki $D$, açık $U$ kümesiyle ve dolayısıyla $U \setminus C$ ile buluşur. $U \setminus C$ bağlantılı olduğundan $U \setminus C \subset D$. Bu her bileşen için geçerlidir ve farklı bileşenler ayrıktır. Demek ki yalnız bir bileşen vardır.
:::

::: solution exr:mint-mobius-sphere
1. $\gamma$, $C$'nin $2\pi$ periyotlu bir parametrelemesi olsun ve $S^3$ üzerinde bir metrik seçin. $C$ boyunca üç doğru demeti vardır: $TC$ teğet demeti, $C$'nin $S$ içindeki $\nu$ normal demeti ve $S$'nin $S^3$ içindeki normal demetinin $\lambda$ kısıtlaması. Bunların toplamı $TS^3$'ün kısıtlamasıdır. $S^3$'ün bir yönlendirmesini seçin. $\mathbf{n}(t)$ ve $\mathbf{m}(t)$, $\nu$ ve $\lambda$ içinde $\gamma(t)$ noktasındaki sürekli birim vektörler olsun. $\gamma'(t), \mathbf{n}(t), \mathbf{m}(t)$ tabanı yönlendirmesini korur. Bir turdan sonra $\gamma'$ kendisine geri döner, $\mathbf{n}$ ise $-\mathbf{n}$ olur, çünkü $C$ tek yanlıdır. Böylece $\mathbf{m}(t + 2\pi) = -\mathbf{m}(t)$.

@lem:trnv-compact-tube gereğince bir $c > 0$ ve $S$'nin $c$'den kısa normal vektörlerinden $S$'nin bir komşuluğu üzerine bir $e$ difeomorfizması vardır. Şu ilmek
$$ \beta(t) = e \left( \tfrac{c}{2} \cos (t/2) \, \mathbf{m}(t) \right) $$
iyi tanımlıdır, çünkü her iki çarpan bir turdan sonra işaret değiştirir. $S$ ile yalnızca $\cos(t/2) = 0$ için, yani bir periyotta bir kez, $t = \pi$'de buluşur. Orada $S$'ye transversaldir, çünkü $\cos (t/2)$'nin türevi $-\frac12$'dir. Böylece $I_2(\beta, S) = 1$. Bu, @prop:mint-sphere ile çelişir.

2. Şöyle tanımlayalım:
$$ F(t, \varphi) = \left( e^{it}, \ \cos\varphi \, \mathbf{e}_3 + \sin\varphi \, (\cos (t/2)\,\mathbf{e}_1 + \sin (t/2)\,\mathbf{e}_2) \right) \in S^1 \times S^2 . $$
O zaman $F(t, \varphi + 2\pi) = F(t, \varphi)$ ve $F(t + 2\pi, -\varphi) = F(t, \varphi)$. $F(t, \varphi) = F(t', \varphi')$ olsun. O zaman $t' = t + 2\pi k$ olur ve ikinci bileşenler $\cos\varphi' = \cos\varphi$ ve $(-1)^k \sin\varphi' = \sin\varphi$ verir. Böylece $(t', \varphi')$, $(t, \varphi)$'den bu iki hareketle elde edilir. $x = \varphi/2\pi$ ve $y = t/2\pi$ ile bu hareketler @ex:covr-klein içindeki $a$ ve $b$ dönüşümleridir. Böylece $F$, Klein şişesinin birebir bir dönüşümünü verir. Bu bir daldırmadır: $\varphi$'ye göre türev $S^2$'ye teğet bir birim vektördür ve $t$'ye göre türevin $S^1$ yönünde bir bileşeni vardır. Klein şişesi kompakttır, bu yüzden $F$ bir gömmedir. @thm:mint-separation ile bir çelişki yoktur, çünkü $S^1 \times S^2$ basit bağlantılı değildir.
:::

::: solution exr:mint-loops
1. @prop:mint-symmetry gereğince $f$ ve $g$'nin yerlerini değiştirebiliriz. O hâlde $f$'nin sabit bir dönüşüme homotop olduğunu varsayalım. Bir homotopi yardımıyla $g$ pürüzsüz olsun. $g$'nin görüntüsü $N$ içinde sıfır ölçülüdür. Böylece $f$, $q$ değeri $g(S^1)$ içinde olmayan sabit bir dönüşüme de homotoptur: sabiti, küçük bağlantılı bir komşuluktaki bir yol boyunca taşıyın. O zaman $f$ ve $g$'nin görüntüleri ayrıktır, $f \times g$ köşegenle buluşmaz ve $I_2(f, g) = 0$.
2. $q(z) = z^2$ olsun ve $f$'nin $h \circ q$'ya homotop olduğunu varsayalım. $\Phi \colon S^1 \times S^1 \to N \times N$ pürüzsüz, $\Delta$'ya transversal ve $h \times g$'ye homotop olsun. $Q(z, w) = (z^2, w)$ dönüşümü, $S^1 \times S^1$'in her noktanın iki ters görüntüsünün olduğu bir yerel difeomorfizmasıdır. Böylece $\Phi \circ Q$, $\Delta$'ya transversaldir ve $\Delta$ üzerinde $2 \cdot \# \Phi^{-1}(\Delta)$ noktası vardır. Bu dönüşüm $(h \times g) \circ Q = (h \circ q) \times g$'ye, dolayısıyla $f \times g$'ye homotoptur. Buradan $I_2(f, g) = 0$ çıkar ve bu varsayımla çelişir.
:::

::: solution exr:mint-no-antipode
Bir $t \in [0, 1]$ için $(1 - t)f(\mathbf{x}) + t\mathbf{x} = \mathbf{0}$ olduğunu varsayalım. O zaman $(1 - t)f(\mathbf{x}) = -t\mathbf{x}$ olur ve uzunluklar $1 - t = t$ verir. Böylece $f(\mathbf{x}) = -\mathbf{x}$ olur, bu ise dışlanmıştır. Dolayısıyla şu dönüşüm
$$ H(\mathbf{x}, t) = \frac{(1 - t)f(\mathbf{x}) + t\mathbf{x}}{|(1 - t)f(\mathbf{x}) + t\mathbf{x}|} $$
$f$'den özdeşliğe bir homotopidir ve $\deg_2 f = \deg_2 \operatorname{id} = 1$.

Karşıtı yanlıştır. $n = 1$ için $f(z) = z^3$ dönüşümünün derecesi $1$'dir ve $f(i) = -i$.
:::

::: solution exr:mint-antipodal
Antipodal $\alpha$ dönüşümü bir difeomorfizmadır. Böylece her nokta, tek bir ters görüntüsü olan bir regüler değerdir ve $\deg_2 \alpha = 1$. Sabit bir dönüşümün derecesi @lem:mint-constant gereğince $0$'dır, bu yüzden $\alpha$ sabit bir dönüşüme homotop değildir.

$\deg_2 f = 0$ olsun. Bütün $\mathbf{x}$'ler için $f(\mathbf{x}) \neq -\mathbf{x}$ ise @exr:mint-no-antipode gereğince $\deg_2 f = 1$ olur, bu bir çelişkidir. Bütün $\mathbf{x}$'ler için $f(\mathbf{x}) \neq \mathbf{x}$ ise $\alpha \circ f$, bütün $\mathbf{x}$'ler için $\alpha(f(\mathbf{x})) \neq -\mathbf{x}$ koşulunu sağlar. Böylece $\alpha \circ f$ özdeşliğe homotoptur ve $f = \alpha \circ \alpha \circ f$, $\alpha$'ya homotoptur. O zaman $\deg_2 f = 1$ olur, bu da yine bir çelişkidir.
:::

::: solution exr:mint-square-root
$q(z) = z^m$ olsun. Önce $\deg_2 (q \circ s) = \deg_2 q \cdot \deg_2 s$ olduğunu gösterelim. Bir homotopi yardımıyla $s$ pürüzsüz olsun ve $y$, $q \circ s$'nin bir regüler değeri olsun. $q$ dönüşümü bir yerel difeomorfizmadır ve $q^{-1}(y)$'nin $m$ noktası vardır: $w_1, \dots, w_m$. Zincir kuralı gereğince her $w_j$, $s$'nin bir regüler değeridir. Böylece $q \circ s$'nin $y$ üzerindeki noktalarının sayısı $\sum_j \# s^{-1}(w_j) \equiv m \deg_2 s$'dir.

$q \circ s = \operatorname{id}$ ise $1 = \deg_2 \operatorname{id} \equiv m \deg_2 s$. Çift $m$ için bu olanaksızdır. $m = 3$ için yalnızca $\deg_2 s = 1$ elde ederiz ve bu bir çelişki değildir. $2$ modülüne göre derece, çember üzerinde bir küpkökü dışlayamaz. Tam sayı değerli derece bunu yapar, çünkü $1 = 3 \deg s$ denkleminin tam sayı çözümü yoktur.
:::

::: solution exr:mint-ray-torus
1. `examples/G9/intersection` programı, rastgele noktaların bir seçimi için ve $2^{-16}$ birimindeki koordinatlarla şu sayıları verir.

| ağ | üçgenler | $\delta$ | ağ: içeride | $T$'ye en çok $\delta$ uzaklıkta | farklı cevaplar | bunların en büyük uzaklığı |
| --- | --- | --- | --- | --- | --- | --- |
| $12 \times 6$ | 144 | 0.3770 | 3113 | 5536 | 852 | 0.2134 |
| $24 \times 12$ | 576 | 0.0943 | 3743 | 1552 | 208 | 0.0556 |
| $48 \times 24$ | 2304 | 0.0236 | 3933 | 364 | 63 | 0.0125 |

Farklı cevapların hepsi $T$'ye yakın noktalara aittir. Ağın her iki sayısı iki katına çıkarılırsa $\delta$, $4$'e bölünür ve en büyük uzaklık da neredeyse aynı çarpanla azalır.

2. $f(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ açılarla parametreleme olsun; $f_M$ de $(u, v)$ düzlemindeki her üçgen üzerinde afin olan ve köşelerde $f$ ile aynı değeri alan dönüşüm olsun. Dikdörtgenlerin kenarları $h = 2\pi/n$ ve $l = 2\pi/k$'dir. İddiamız şudur:
$$ |f_M - f| \leq \delta = \tfrac18 (3h^2 + 2hl + l^2) . $$
İkinci türevler $|f_{uu}| \leq 3$, $|f_{uv}| \leq 1$ ve $|f_{vv}| \leq 1$ eşitsizliklerini sağlar. $\mathbf{q} = \sum \lambda_i \mathbf{q}_i$, köşeleri $\mathbf{q}_i$ olan bir üçgenin bir noktası olsun; burada $\lambda_i \geq 0$, $\sum \lambda_i = 1$. $\mathbf{q}_i - \mathbf{q} = (\xi_i, \eta_i)$ olsun. $\mathbf{q}$ noktasında Taylor formülü $f(\mathbf{q}_i)$'yi en çok $\frac12 (3\xi_i^2 + 2|\xi_i\eta_i| + \eta_i^2)$ hatayla verir. Doğrusal terimler, $\lambda_i$ ağırlıklı toplamda birbirini götürür. $\mathbf{q}_i$'lerin birinci koordinatları, aralarındaki uzaklık $h$ olan iki değer alır, bu yüzden bir $\lambda$ ile $\sum \lambda_i \xi_i^2 = \lambda(1 - \lambda)h^2 \leq h^2/4$. Aynı şekilde $\sum \lambda_i\eta_i^2 \leq l^2/4$ olur ve Cauchy ile Schwarz'ın eşitsizliği $\sum \lambda_i|\xi_i\eta_i| \leq hl/4$ verir. Bu, iddiayı ispatlar. Program köşeleri $2^{-16}$ birimine yuvarlar ve bu, $\delta$'ya $2^{-16}$'dan azını ekler.

$\mathbf{y}$'nin $T$'ye uzaklığı $\delta$'dan büyük olsun. O zaman $f(u, v)$'den $f_M(u, v)$'ye giden hiçbir doğru parçası $\mathbf{y}$'yi içermez. Böylece $f$ ve $f_M$, $\mathbb{R}^3 \setminus \{\mathbf{y}\}$ içinde homotoptur ve $W_2(f, \mathbf{y}) = W_2(f_M, \mathbf{y})$. İkinci sayı, @prop:mint-mesh gereğince ışın testinin cevabıdır. Birincisi $T$'nin içinde $1$, dışında $0$'dır. Çünkü dışarısı, tümleyenin sınırsız bileşenidir. $\sqrt{x^2 + y^2} = 2$, $z = 0$ olan bir iç noktadan çıkan düşey ışın $T$'yi bir kez ve transversal olarak keser, içerisi de bağlantılıdır. Demek ki iki cevap $\mathbf{y}$'de aynıdır.
:::

::: solution exr:mint-diagonal-euler
*Sıfırların sayısı olarak kesişim sayısı.* $\Delta$'nın $M \times M$ içindeki normal demeti $TM$'ye izomorftur: $T_pM \oplus T_pM$'den $T_pM$ üzerine $(u, w) \mapsto w - u$ dönüşümünün çekirdeği $T_{(p,p)}\Delta$'dır. @lem:mint-sections gereğince $\Delta \cdot \Delta$, $M$ üzerindeki her sürekli $s$ vektör alanı için $I_2(s, B_0)$ sayısıdır.

*Boyut 1.* $M$'nin her bileşeni bir çemberdir ve sıfırı olmayan bir vektör alanı vardır. Böylece $\Delta \cdot \Delta = 0$ ve $\chi(M) = 0$.

*Yalıtılmış sıfırlar.* $\dim M = 2$ olsun ve $s$, sonlu sayıda sıfırı olan sürekli bir vektör alanı olsun. Bir $p$ sıfırının çevresindeki bir haritada alan, kapalı bir $D$ diski üzerinde, yegâne sıfırı $p$ olan sürekli bir $s \colon D \to \mathbb{R}^2$ dönüşümüdür. $D' \subset D$, $p$'nin çevresinde daha küçük bir disk olsun ve $m > 0$, $|s|$'nin $D'$'nün içinin dışındaki minimumu olsun. $|g - s| < m$ olan ve $\mathbf{0}$'ı regüler değer kabul eden pürüzsüz bir $g \colon D \to \mathbb{R}^2$ vardır: $s$'ye yaklaşın ve küçük bir regüler değeri çıkarın. $\rho$, $D'$ üzerinde $1$ ve $\partial D$ yakınında $0$ olan sürekli bir fonksiyon olsun. $D$ içinde $s$'nin yerine $s + \rho(g - s)$ koyun. Bunun $D'$ dışında sıfırı yoktur, çünkü orada $|g - s| < m \leq |s|$. $D'$ içinde bu alan $g$'dir ve yalnızca yozlaşmamış sıfırları vardır. @prop:mint-winding içindeki 3. madde gereğince bunların sayısı $W_2(g|_{\partial D'}, \mathbf{0}) = W_2(s|_{\partial D'}, \mathbf{0})$'a denktir. Bu, $s/|s|$'nin $\partial D'$ üzerindeki ve ayrıca $p$'nin çevresindeki her daha küçük çember üzerindeki derecesidir. Böylece $\Delta \cdot \Delta$, bu derecelerin $s$'nin bütün sıfırları üzerinden toplamıdır.

*Alan.* @thm:pou-triangulation gereğince $M$'nin $V$ köşeli, $E$ ayrıtlı ve $F$ üçgenli bir pürüzsüz üçgenlemesi vardır. $\sigma = b_0^2 + b_1^2 + b_2^2$ ve $\dot b_i = b_i(b_i - \sigma)$ olsun. $\dot b_i$'lerin toplamı $\sigma - \sigma = 0$'dır, bu yüzden bu, üçgen üzerinde bir vektör alanıdır. $b_2 = 0$ kenarında $\dot b_2 = 0$ olur, bu yüzden alan kenara teğettir ve yalnızca $b_0$ ile $b_1$'e bağlıdır. Dolayısıyla iki üçgenin alanları ortak ayrıtlarında aynıdır ve $M$ üzerinde sürekli bir $s$ vektör alanı verirler. Bir sıfırda, $0$ olmayan bütün $b_i$'ler $\sigma$'ya eşittir. Böylece sıfırlar köşeler, ayrıtların orta noktaları ve üçgenlerin merkezleridir.

*Merkezler.* $b_i = \frac13$ noktasında $\dot b_i$'nin türevi $\delta b_i (b_i - \sigma) + b_i(\delta b_i - 2 \sum_j b_j \delta b_j) = \frac13 \delta b_i$'dir, çünkü $\sum_j \delta b_j = 0$. Bu tersinirdir, bu yüzden derece $1$'dir.

*Köşeler.* $b_0 = 1$ yakınında, daha yüksek mertebeden terimler farkıyla, $\dot b_1 = -b_1 + \dots$ ve $\dot b_2 = -b_2 + \dots$ olur. $M$'nin $\mathbf{0}$ köşesi çevresindeki bir haritasında, köşedeki her üçgen, düz bir üçgenin diferansiyeli birebir olan bir dönüşüm altındaki görüntüsüdür. Böylece her üçgende $s(\mathbf{x}) = -\mathbf{x} + o(|\mathbf{x}|)$. Küçük bir çember üzerinde $s$ hiçbir zaman $\mathbf{x}$'in pozitif bir katı değildir. Böylece $s/|s|$ antipodal dönüşüme homotoptur ve derecesi $1$'dir.

*Orta noktalar.* $b_2 = 0$ ve $b_0 = b_1 = \frac12$ olsun. $d = b_0 - b_1$ ile doğrusal kısım $\dot d = \frac12 d$ ve $\dot b_2 = -\frac12 b_2$'dir. $M$'nin, ayrıtın $x$ ekseni ve orta noktanın $\mathbf{0}$ olduğu bir haritasını alın. Üst yarı düzlemde doğrusal kısmın, özdeğeri $\frac12$ olan $\mathbf{e}_1$ özvektörü ve açık üst yarı düzlemde, özdeğeri $-\frac12$ olan bir $\mathbf{u}$ özvektörü vardır. Böylece bu $L$ doğrusal dönüşümü açık üst yarı düzlemi açık alt yarı düzlemin üzerine gönderir. Alt yarı düzlemdeki her yön, üst yarı düzlemdeki tek bir yönden gelir. Aynı şekilde alt yarı düzlem üst yarı düzlemin üzerine gider. Her iki doğrusal dönüşüm $x$ ekseni üzerinde aynıdır. Böylece küçük bir çember üzerinde $L$'nin yönü, $x$ ekseninin dışındaki her değeri tam olarak bir kez alır ve orada regülerdir. Derece $1$'dir. Daha yüksek mertebeden terimler küçük bir çember üzerinde dereceyi değiştirmez, çünkü bir $c > 0$ ile $|L(\mathbf{x})| \geq c|\mathbf{x}|$.

Böylece $\Delta \cdot \Delta \equiv V + E + F \equiv V - E + F = \chi(M) \pmod 2$. İspat bir yönlendirme kullanmadı ve birden çok bileşeni olan yüzeyleri de kapsar.
:::

::: solution exr:mint-projective-boundary
$n$ çift olsun ve $W$'nin $\partial W = \mathbb{R}P^n$ olan kompakt bir manifold olduğunu varsayalım. Boyutu $n + 1$'dir. $D$, $W$'nin $W_1$ ve $W_2$ kopyalarının, sınır boyunca özdeşlikle yapıştırılmış birleşimi olsun.

*$D$ kapalı bir manifolddur.* $\varphi$, $W$'nin bir sınır noktası yakınında, değerleri $x_1 \geq 0$ yarı uzayında olan bir haritası olsun. $W_1$ üzerinde $\varphi$'yi, $W_2$ üzerinde ise $\varphi$'yi ve ardından $x_1 \mapsto -x_1$'i kullanın. İki dönüşüm sınır üzerinde aynıdır ve birlikte $\mathbb{R}^{n+1}$'in açık bir alt kümesi üzerine bir homeomorfizma oluştururlar. Böylece $D$, sınırı olmayan kompakt bir topolojik manifolddur.

*$D$'nin Euler karakteristiği.* Sınırın $W$ içinde bir yakası, yani $\partial W \times [0, 1)$'e homeomorf bir açık komşuluğu vardır. Bir yaka elde etmek için, birimin bir ayrışımını kullanarak $W$ üzerinde, $\partial W$ boyunca içeriye bakan bir vektör alanı oluşturun. Kompakt $\partial W$'nin noktalarından başlayarak bu alan boyunca kısa bir süre ilerleyin. Böylece $W_1$, $W_2$ ve $W_1 \cap W_2 = \partial W$, @thm:exc-mayer-vietoris içindeki 2. maddede olduğu gibi açık kümelerin deformasyon retraktlarıdır. $H_k(W; \mathbb{Z}/2)$ grupları sonludur, çünkü $D$'yi $W_1$ üzerine katlamak bir retraksiyondur ve bu yüzden bu gruplar sonlu $H_k(D; \mathbb{Z}/2)$ gruplarının direkt toplam bileşenleridir. Tam Mayer-Vietoris dizisindeki boyutların alterne toplamı $0$'dır, bu yüzden şu elde edilir:
$$ \chi(D) = 2\chi(W) - \chi(\mathbb{R}P^n) . $$
Şimdi $D$, boyutu $n + 1$, yani bir tek sayı olan kapalı bir manifolddur, bu yüzden @prop:pdual-odd-euler gereğince $\chi(D) = 0$. Dolayısıyla $\chi(\mathbb{R}P^n)$ çifttir. Ama $\mathbb{R}P^n$'nin her $0, \dots, n$ boyutunda bir hücresi vardır (@prop:cell-rpn), bu yüzden çift $n$ için $\chi(\mathbb{R}P^n) = 1$. Bu bir çelişkidir.

*$n = 1$ ve $n = 3$.* $\mathbb{R}P^1$ bir çemberdir, yani $D^2$'nin sınırıdır. $\mathbb{R}P^3$ de bir sınırdır. $SO(3)$ grubuna difeomorftur ve bu grup $S^2$'nin birim teğet vektörlerinin kümesidir: sütunları $\mathbf{a}, \mathbf{b}, \mathbf{c}$ olan bir dönme, $\mathbf{b}$ vektörünün $\mathbf{a}$ noktasında alınmasına karşılık gelir. Böylece $\mathbb{R}P^3$, $S^2$'nin uzunluğu en çok $1$ olan bütün teğet vektörlerinden oluşan kompakt manifoldun sınırıdır.
:::

::: solution exr:mint-odd-polynomial
1. $d$ tek ve $a_d \neq 0$ olmak üzere $q(x) = a_d x^d + \dots + a_0$ olsun. $p(x, z) = z^d q(x/z) = a_d x^d + a_{d-1}x^{d-1}z + \dots + a_0 z^d$ alın; bu, iki değişkenli, $d$ dereceli homojen bir polinomdur. $q$'nun gerçek kökü olmadığını varsayalım. O zaman $p$'nin $\mathbb{R}P^1$ içinde sıfırı yoktur: $z \neq 0$ için $p(x, z) = z^d q(x/z) \neq 0$ ve $x \neq 0$ için $p(x, 0) = a_d x^d \neq 0$ olur. Böylece @prop:mint-bezout içindeki koşul sağlanır, çünkü kontrol edilecek ortak sıfır yoktur. Önerme, sıfırların sayısı olan $0$'ın $d$'ye denk olduğunu söyler, ama $d$ tektir.

2. $p_i(x_1, \dots, x_n, z) = z^{d_i} q_i(x_1/z, \dots, x_n/z)$ olsun. $z = 0$ için bu, $q_i$'nin en yüksek dereceli homojen kısmıdır. Varsayım gereğince bu kısımların $\mathbf{0}$ dışında ortak sıfırı yoktur, bu yüzden $p_1, \dots, p_n$'nin $\mathbb{R}P^n$ içinde $z = 0$ olan ortak sıfırı yoktur. $q_1, \dots, q_n$'nin $\mathbb{R}^n$ içinde ortak sıfırı olmasaydı, $p_1, \dots, p_n$'nin de $\mathbb{R}P^n$ içinde ortak sıfırı olmazdı. O zaman @prop:mint-bezout gereğince $0 \equiv d_1 \cdots d_n$ olurdu, ama bu çarpım tektir.

3. $n = 2$ için $q_1 = x$ ve $q_2 = x + 1$ alın. Dereceler $1$'dir ve ortak sıfır yoktur. En yüksek dereceli kısımların her ikisi $x$'tir ve ortak sıfırları $(0, 1)$'dir. İki doğru paraleldir ve sonsuzda buluşurlar.
:::

::: solution exr:mint-lusternik
1. Önermeyi $n \geq 1$ olmak üzere $S^n$ için ispatlayalım: kapalı kümelerle $S^n = F_1 \cup \dots \cup F_{n+1}$ ise bir $F_i$ iki antipodal nokta içerir. $F_i = \emptyset$ ise $d_i = 1$ alın, diğer durumda $d_i(\mathbf{x})$, $\mathbf{x}$'in $F_i$'ye uzaklığı olsun. $d_i$ fonksiyonları süreklidir ve $d_i(\mathbf{x}) = 0$ eşitliği ancak ve ancak $\mathbf{x} \in F_i$ ise geçerlidir, çünkü $F_i$ kapalıdır. $n$ tane $d_i(\mathbf{x}) - d_i(-\mathbf{x})$, $i = 1, \dots, n$, fonksiyonunun her biri tek fonksiyondur. @cor:mint-common-zero gereğince öyle bir $\mathbf{x}$ vardır ki $d_i(\mathbf{x}) = d_i(-\mathbf{x})$ eşitliği $i \leq n$ için sağlanır. Bu sayılardan biri $0$ ise $\mathbf{x}$ ve $-\mathbf{x}$'in her ikisi $F_i$ içinde bulunur. Hiçbiri $0$ değilse ne $\mathbf{x}$ ne de $-\mathbf{x}$, $F_1 \cup \dots \cup F_n$ içinde bulunur. Böylece her ikisi $F_{n+1}$ içinde bulunur. $n = 2$ için bu, üç küme hakkındaki iddiadır.

2. Merkezi $\mathbf{0}$ olan bir düzgün dörtyüzlü alın ve dört kapalı yüzünü $\mathbf{0}$'dan $S^2$'ye izdüşürün. Görüntüler kapalıdır ve $S^2$'yi örter. Bir yüz, $c > 0$ olan bir $\mathbf{a} \cdot \mathbf{x} = c$ düzleminde bulunur, bu yüzden izdüşümü $\mathbf{a} \cdot \mathbf{x} > 0$ açık yarım küresinde bulunur ve bu yarım küre hiçbir antipodal nokta çifti içermez.
:::

::: solution exr:mint-necklace
*Boncukların içinden geçen kesimler.* Kolyenin $N$ boncuğu olsun. $k$ numaralı boncuk $[k - 1, k]$ aralığıdır ve $C_i \subset [0, N]$, $i$ rengindeki boncukların birleşimidir; uzunluğu bir çift sayı olan $a_i$'dir. $\mathbf{x} = (x_0, \dots, x_m) \in S^m$ için $[0, N]$ aralığını soldan sağa, uzunlukları $N x_0^2, \dots, N x_m^2$ olan $I_0, \dots, I_m$ aralıklarına bölün. $x_j > 0$ ise $I_j$'yi birinci hırsız, $x_j < 0$ ise ikinci hırsız alır. Şöyle tanımlayalım:
$$ f_i(\mathbf{x}) = \sum_{j = 0}^{m} \operatorname{sign}(x_j) \, |I_j \cap C_i| , \qquad i = 1, \dots, m , $$
burada $|\cdot|$ uzunluktur ve $\operatorname{sign}(0) = 0$. $I_j$'nin uçları $\mathbf{x}$'e sürekli olarak bağlıdır, bu yüzden $|I_j \cap C_i|$ süreklidir. $x_j \to 0$ iken $0$'a yaklaşır, bu yüzden $f_i$ de süreklidir. $-\mathbf{x}$ noktası aynı aralıkları, sahipleri yer değiştirmiş olarak verir, bu yüzden $f_i$ tek fonksiyondur. @cor:mint-common-zero gereğince $f_1 = \dots = f_m = 0$ olan bir $\mathbf{x}$ vardır. Böylece her iki hırsız her renkten $a_i/2$ uzunluğunu en çok $m$ kesimle alır.

*Boncukların arasından geçen kesimler.* En çok $m$ kesimli bütün adil paylaşımları ele alın; burada kesim, sahibin değiştiği bir noktadır. Boncukların içindeki kesimlerin sayısı en az olan bir paylaşım seçin. Bu sayının $0$ olmadığını varsayalım ve $t$, $i$ renginde bir boncuğun içindeki bir kesim olsun. Birinci hırsızda bu renkten bir tam sayı olan $a_i/2$ uzunluğu vardır. $i$ rengindeki, içinde kesim olmayan boncuklar bir tam sayı verir. $t$, $i$ renginde bir boncuğun içindeki yegâne kesim olsaydı, bu boncuk tam sayı olmayan bir uzunluk verirdi. Demek ki $i$ renginde bir boncuğun, belki aynı boncuğun, içinde ikinci bir $t'$ kesimi vardır.

$t$'yi $1$ hızıyla sağa hareket ettirin; $t'$'yü de $1$ hızıyla, birinci hırsızın $i$ rengindeki uzunluğunun sabit kaldığı yönde hareket ettirin. Her iki kesim kendi boncuğunun içinde kaldıkça öbür renkler değişmez. İki kesimden biri boncuğunun bir ucuna geldiğinde ya da başka bir kesimle buluştuğunda durun. Birinci durumda boncukların içinde daha az kesim vardır. İkinci durumda iki kesim arasındaki aralık yok olmuştur ve komşularının sahibi aynıdır. Böylece iki kesim yok olur ve boncukların içinde yine daha az kesim vardır. Paylaşım hâlâ adildir. Bu, seçimle çelişir. Demek ki bütün kesimler boncukların arasındadır.
:::

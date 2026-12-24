---
title: Alıştırmalar
source: content/G9-differential-topology/07-handle-decompositions/exercises.md
source_hash: "6754605d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hndl-annulus-mobius {level=1}
1. $S^1 \times [0, 1]$ dairesel halkası için ve Möbius şeridi için en az sayıda kulp içeren kulp ayrışımları bulun.
2. Dairesel halkanın bir sınır çemberine göre bağıl ve her iki çembere göre bağıl olan bu tür ayrışımlarını bulun.
:::

::: exercise exr:hndl-extreme-index {level=1}
$0$ indeksli bir kulbun ve $n$ indeksli bir kulbun yapıştırma küresini ve kuşak küresini betimleyin. Her iki durumda üst sınırın bileşenlerinin sayısına ne olur? $n = 1$ için özel olan nedir?
:::

::: exercise exr:hndl-count {level=1}
$c_\lambda$, bir ayrışımdaki kulpların sayıları olsun.

1. Kapalı bağlantılı bir 3-manifoldun bir 0-kulplu, beş 1-kulplu ve bir 3-kulplu bir ayrışımı var. Kaç tane 2-kulp vardır?
2. Kapalı bir 4-manifoldun bir 0-kulplu, $2$ indeksli $b$ kulplu ve bir 4-kulplu bir ayrışımı var. $\chi$ sayısını ve bütün homoloji gruplarını bulun.
3. Cinsi $g$ olan kapalı yönlendirilmiş bir yüzeyin kulplarının en az sayısı kaçtır?
:::

::: exercise exr:hndl-dual-projective {level=1}
$\mathbb{R}P^2$'nin $0$, $1$, $2$ indekslerinin her birinden bir kulp içeren ayrışımını alın.

1. Dual ayrışımı ve matrislerini betimleyin.
2. Matrisleri @eq:hndl-dual-matrix eşitliğinde yerine koyun. Formül neden geçerli olmaz? Hangi katsayılar için geçerlidir?
:::

::: exercise exr:hndl-sphere-product {level=2}
$p, q \geq 1$ olsun.

1. $S^p \times S^q$ için indeksleri $0$, $p$, $q$ ve $p + q$ olan dört kulplu bir ayrışım bulun. Ortadaki iki kulbun yapıştırma küreleri nelerdir ve bunlar 0-kulbun $S^{p+q-1}$ sınırında nasıl durur?
2. Bu ayrışımın bütün $D_\lambda$ matrislerinin $0$ olduğunu gösterin ve homolojiyi bulun.
:::

::: exercise exr:hndl-torus-slope {level=2}
$V = S^1 \times D^2$ dolu simidine, $\partial V$ simidi üzerinde $V$ boyunca $p \geq 0$ kez ve meridyenin çevresinde $q$ kez dolanan düz bir eğri boyunca bir 2-kulp yapıştırın; burada $p$ ile $q$ aralarında asaldır. Sonuca $W$ deyin.

1. $\partial W$'nin bir küre olduğunu gösterin.
2. $\pi_1(W)$ ve $H_2(W)$ gruplarını hesaplayın.
3. $p = 1$ için $W$'nin bir yuvar olduğunu gösterin. $p = 0$ için ve $p \geq 2$ için $W$'yi kapalı bir manifold yardımıyla betimleyin.
:::

::: exercise exr:hndl-surface-one-disc {level=2}
@prop:hndl-one-zero-handle önermesini kapalı bağlantılı yüzeyler için metne bakmadan ispatlayın. Her adım için bir resim çizin: başka bir diske giden bir şeridi olan bir disk, bütün disklerin ve şeritlerin çizgesi ve aynısının yukarıdan hâli.
:::

::: exercise exr:hndl-simply-connected {level=2}
1. Temel grubu aşikâr olan kapalı bağlantılı bir yüzeyin $S^2$'ye difeomorf olduğunu @thm:hndl-surfaces ile gösterin.
2. $F$, sınırı boş olmayan kompakt bağlantılı bir yüzey olsun ve $\pi_1(F)$ aşikâr olsun. $F$'nin $D^2$'ye difeomorf olduğunu gösterin.
:::

::: exercise exr:hndl-boundary-sum {level=2}
$W$ ve $W'$, sınırı olan kompakt bağlantılı yönlendirilmiş $4k$-manifoldlar olsun, $k \geq 1$. $W \natural W'$ sınır bağlantılı toplamının kesişim formunun $Q_W \oplus Q_{W'}$ ortogonal toplamı olduğunu ve $\sigma(W \natural W') = \sigma(W) + \sigma(W')$ olduğunu gösterin. Hangi çatılı kenet $W_L \natural W_{L'}$ manifoldunu verir?
:::

::: exercise exr:hndl-free-group {level=2}
1. Boyutu $n \geq 2$ olan kompakt bağlantılı bir $W$ manifoldunun bir 0-kulplu ve $1$ indeksli $g$ kulplu bir ayrışımı var. $\pi_1(W)$'nin $g$ üreteçli serbest bir grup olduğunu gösterin.
2. $T^2 \times [0, 1]$ kalın simidinin ve kapalı 3-manifoldların bu türden bir ayrışımının olmadığını gösterin.
:::

::: exercise exr:hndl-lens-sum {level=2}
$M = L(p, q) \# L(p', q')$ olsun, burada $p, p' \geq 2$.

1. $M$'nin bir 0-kulplu ve bir 3-kulplu bir ayrışımını, bu ayrışımın matrislerini ve homolojisini bulun.
2. $p = 2$ ve $p' = 3$ olsun. $D_2$'yi elemanları $1$ ve $6$ olan bir matrise dönüştüren, @eq:hndl-slide-action ile verilen türden sütun ve satır işlemlerinin bir listesini bulun. $M$'nin homolojisini $L(6, 1)$'in homolojisiyle karşılaştırın.
3. $M$ ile $L(6, 1)$ homotopi denk midir?
:::

::: exercise exr:hndl-heegaard-genus {level=3}
1. Yönlendirilmiş olsun ya da olmasın, her kapalı bağlantılı 3-manifold için $\chi = 0$ olduğunu gösterin. Onu bölen bir yüzey kullanın.
2. $M$'nin cinsi $g$ olan bir Heegaard ayrışımı olsun. $\pi_1(M)$'nin $g$ tane üreteci olduğunu gösterin. Demek ki $T^3$ simidi için $g \geq 3$ olur.
3. $T^3$'ün cinsi $3$ olan bir Heegaard ayrışımını bulun.
:::

::: exercise exr:hndl-hopf-attaching {level=3}
$p_2 = [0, 0, 1] \in \mathbb{C}P^2$ olsun ve $W$, $\mathbb{C}P^2$'den $p_2$ çevresindeki küçük bir açık yuvar çıkarılınca kalan manifold olsun.

1. $\mathbb{C}P^1 = \{ z_2 = 0 \}$ doğrusunun $W$'nin bir deformasyon retraktı olduğunu gösterin. 4-kulbun yapıştırma dönüşümünün, ardından retraksiyon uygulandığında, $h \colon S^3 \to \mathbb{C}P^1$, $h(z_0, z_1) = [z_0, z_1]$ Hopf dönüşümü olduğunu gösterin.
2. 2-kulbun @eq:hndl-unknot-framing eşitliğindeki $\varphi_1$ yapıştırma dönüşümüne, $y$ sabit tutularak $\varphi_1(z, y)$'ye bakın. Bu çemberlerin $h$'nin lifleri olduğunu gösterin. Demek ki $h$'nin herhangi iki lifi bir kez kenetlenmiştir.
3. $h$'nin sabit bir dönüşüme homotop olmadığını gösterin.
:::

::: exercise exr:hndl-surgery-product {level=3}
$p \geq 0$ ve $q \geq 1$ olsun ve $S^p \times D^q \subset S^{p+q}$, $S^p \subset \mathbb{R}^{p+1} \times 0$ küresinin standart tüpü olsun.

1. Bunun üzerinde yapılan cerrahinin $S^{p+1} \times S^{q-1}$ verdiğini gösterin.
2. Cerrahinin izine $S^{p+q} \times 0$ boyunca bir yuvar yapıştırın. Bu hangi manifolddur?
3. $A \colon S^p \to \mathrm{SO}(q)$ pürüzsüz olsun ve $(x, y) \mapsto (x, A(x)y)$ çatılamasını kullanın. Cerrahinin sonucunun, $S^{p+1}$ üzerinde lifi $S^{q-1}$ olan bir demetin toplam uzayı olduğunu gösterin.
:::

::: exercise exr:hndl-unimodular {level=3}
1. Her simetrik $Q$ tam sayı matrisinin çatılı bir kenedin kenetlenme matrisi olduğunu gösterin.
2. Hangi $Q$ için 4-manifoldun sınırı $S^3$'ün homolojisine sahiptir? İki satırlı bu tür bütün matrisleri bulun.
3. Her sonlu devirli grup için, $H_1(\partial W_L)$ bu grup olacak şekilde, kenetlenme sayısı $1$ ve çatılamaları $n_1$, $n_2$ olan iki bileşenli çatılı bir kenet bulun.
:::

::: exercise exr:hndl-poincare-sphere {level=4 source=gompfstipsicz1999}
$M = \partial W$, @ex:hndl-e8 örneğindeki 4-manifoldun sınırı olsun. $P$, üç açık diski çıkarılmış bir $S^2$ küresi olsun.

1. $M$'nin, $P \times S^1$ ile üç dolu simidin, $T_1$, $T_2$, $T_3$'ün birleşimi olduğunu gösterin. $t = x \times S^1$ çemberinin sınıfının $H_1(T_1)$, $H_1(T_2)$ ve $H_1(T_3)$ içinde sırasıyla bir üretecin $\pm 2$, $\pm 3$ ve $\pm 5$ katı olduğunu gösterin.
2. $M$'nin cinsi $2$ olan bir Heegaard ayrışımını bulun. ($T_1$ ile $T_2$'yi bir tüple birleştirin.)
3. $\pi_1(M)$'den $A_5$ alterne grubuna örten bir homomorfizma olduğunu gösterin. Demek ki $M$, $S^3$'ün homolojisine sahiptir ama $S^3$'e homotopi denk değildir.
:::

::: exercise exr:hndl-random-links {level=2 compute=true}
Dört satırlı ve elemanları $-s$ ile $s$ arasında olan $100$ rastgele simetrik matris seçin. @exr:hndl-unimodular gereğince bunların her biri dört bileşenli çatılı bir kenede aittir.

1. Her matris için sınırın $H_1$ grubunu @alg:hndl-homology ile hesaplayın. Her sonlu grubun mertebesini determinantla kontrol edin.
2. $s = 1$ ve $s = 3$ için sonlu grupları ve aşikâr grupları sayın. $s = 1$ için bütün matrisler içindeki kesin payı da hesaplayın. Büyük $s$ için ne beklersiniz?
:::

::: exercise exr:hndl-lean-matrices {level=2 lean=true}
Lean'de iki cebirsel olguyu ispatlayın. Bir $A$ tam sayı matrisinin determinantı $\pm 1$ ise her tam sayı vektörü, bir $w$ tam sayı vektörü için $Aw$ biçimindedir, dolayısıyla koçekirdek $0$'dır. $\mathbb{Q}$ üzerinde sonlu boyutlu vektör uzaylarının sonlu bir kompleksi için boyutların alterne toplamı, homolojinin boyutlarının alterne toplamına eşittir. Kodda `C (k + 1)` uzayı $k$ yerinde durur, kompleks $n$ yerinde biter ve iki uçtaki dönüşümler $0$'dır.

```lean
example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  sorry

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Matrisler bana manifold hakkında her şeyi söyler.” Bu bölümün hangi örnekleri bunun yanlış olduğunu gösterir? Matrisler size ne söyler ve yalnızca resimlerde olan nedir?
- Uzun bir kâğıt şerit kesin, ona birkaç tam dönüş yaptırın ve uçlarını yapıştırın. Kenar boyunca uzanan bir iplikle dönüş sayısını nasıl ölçebilirsiniz? Bu sayının bir çatılamayla ne ilgisi vardır?
- Bir kil topunuz, birkaç kil çubuğunuz ve birkaç kil levhanız var. İçi boş bir simidi hangi sırayla yapardınız ve bir çömlekçi onu hangi sırayla yapar? İkisini, kulpların indekslerine göre sırasıyla karşılaştırın.

*Proje.* Küçük bir ev ya da bir makine parçası seçin ve yüzeyini, kulpları olan bir cismin sınırı olarak betimleyin. Cismin 0-kulplarını, 1-kulplarını ve 2-kulplarını sayın ve her sınır yüzeyinin cinsini bu sayılardan hesaplayın. Sonra matrisleri yazın, @sec:hndl-computing kısmındaki programı çalıştırın ve homolojiyi gördüğünüzle karşılaştırın.

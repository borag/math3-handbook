---
title: Alıştırmalar
source: content/G9-differential-topology/08-cobordism/exercises.md
source_hash: "135033d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cobd-three-two {level=1}
Üç çemberden iki çembere yönlü bir kobordizm olan bağlantılı, kompakt, yönlendirilmiş bir yüzey çizin. Euler karakteristiği kaçtır? Üç çemberden iki çembere bütün bağlantılı yönlü kobordizmlerin Euler karakteristikleri hangi sayılardır?
:::

::: exercise exr:cobd-zero {level=1}
$M$, işaretleri $+, +, +, -$ olan dört nokta, $M'$ de işaretleri $+, +$ olan iki nokta olsun.

(a) $\Omega_0 = \mathbb{Z}$ içinde $[M]$ ve $[M']$ sınıflarını bulun.

(b) $M$'den $M'$'ne, kapalı bileşeni olmayan yönlü bir $W$ kobordizmi aralıkların bir birleşimidir. Bunların kaçının her iki ucu $M$'dedir, kaçı $M$'den $M'$'ne gider ve kaçının her iki ucu $M'$'ndedir?

(c) Aynısını $M' = M$ için yapın. Bu kez iki cevap vardır.
:::

::: exercise exr:cobd-sphere-two {level=1}
$n \geq 1$ olsun. Difeomorf olmayan ve her ikisinin de sınırı $S^n$ olan iki kompakt, bağlantılı, yönlendirilmiş manifold bulun. Bunlardan sonsuz sayıda var mıdır?
:::

::: exercise exr:cobd-sphere-signature {level=1}
$k \geq 1$ için $\sigma(S^{4k}) = 0$ olduğunu iki yoldan gösterin: tanımdan ve @thm:cobd-signature yardımıyla. Aynısını $S^{2k} \times S^{2k}$ için yapın.
:::

::: exercise exr:cobd-one {level=2}
(a) Kompakt 1-manifoldların sınıflandırılmasından $\mathfrak{N}_1 = 0$ ve $\Omega_1 = 0$ sonuçlarını çıkarın.

(b) $S^1$'den $S^1$'e bütün bağlantılı kobordizmleri difeomorfizma farkıyla bulun. Kapalı yüzeylerin sınıflandırılmasını kullanın. Bunların hangileri yönlendirilebilir? Hangisinin Euler karakteristiği en büyüktür?
:::

::: exercise exr:cobd-handlebody {level=2}
$V_g$, $1$ indeksli $g$ tane yönlendirilebilir kulp eklenmiş $D^3$ yuvarı olsun. $\partial V_g$'nin bağlantılı ve yönlendirilebilir olduğunu ve $\chi = 2 - 2g$ olduğunu gösterin. Her bağlantılı kapalı yönlendirilmiş yüzeyin böyle bir manifoldun sınırı olduğu sonucuna varın.
:::

::: exercise exr:cobd-rp-odd {level=2}
(a) $M$, üzerinde $\tau \circ \tau = \mathrm{id}$ olan sabit noktasız bir $\tau$ difeomorfizması bulunan kapalı bir manifold olsun. $M$'nin bir sınır olduğunu gösterin.

(b) $\mathbb{R}P^{2k-1}$ üzerinde böyle bir $\tau$ bulun. *İpucu:* $\mathbb{R}^{2k}$ uzayı $\mathbb{C}^k$'dir.
:::

::: exercise exr:cobd-double {level=2}
@prop:cobd-euler içindeki ilk iddiayı @eq:hndl-euler-boundary olmadan ispatlayın. $M = \partial W$ olsun, $\dim M$ çift olsun ve $W$'nin çiftlenmişini (@def:tubn-double) kullanın.
:::

::: exercise exr:cobd-sum-signature {level=2}
(a) $k \geq 1$ olmak üzere, $4k$ boyutlu bağlantılı, kapalı, yönlendirilmiş manifoldlar için $\sigma(M \mathbin{\#} N) = \sigma(M) + \sigma(N)$ olduğunu gösterin.

(b) $b \geq 0$ ve $s$ tam sayılar olsun. $\dim H^2(M; \mathbb{R}) = b$ ve $\sigma(M) = s$ olan bağlantılı, kapalı, yönlendirilmiş bir 4-manifoldun ancak ve ancak $|s| \leq b$ ve $2$ modülüne göre $s \equiv b$ ise var olduğunu gösterin.
:::

::: exercise exr:cobd-cp-signature {level=2}
$\mathbb{C}P^2 \times \mathbb{C}P^2$ ve $\mathbb{C}P^4$ manifoldlarının $H^4$ üzerindeki formlarının matrislerini yazın ve her iki imzayı matrislerden bulun. Sonra @thm:cobd-signature içindeki madde 3 ile karşılaştırın. İmza, $\mathbb{C}P^2 \times \mathbb{C}P^2 \sqcup (-\mathbb{C}P^4)$ hakkında hangi sonuca izin verir, hangisine izin vermez?
:::

::: exercise exr:cobd-cube {level=2}
$f \colon S^2 \to S^2$, $f(\infty) = \infty$ olmak üzere $z \mapsto z^3$ dönüşümü olsun.

(a) $\mathbb{C} = T_1S^2$'nin $b = (1, i)$ tabanı için çatılı $f^{-1}(1)$ kümesini bulun. Bu kümeyi çizin.

(b) Şimdi $w = e^{is}$ değeri, her $w$'de $(1, i)$ tabanıyla, çemberin çevresini bir kez dolansın, $0 \leq s \leq 2\pi$. Bu, $f^{-1}(1)$'den $f^{-1}(1)$'e çatılı bir kobordizm verir. Bileşenlerini betimleyin. Çatı bu bileşenler boyunca nasıl hareket eder?
:::

::: exercise exr:cobd-sphere-bundle {level=3}
$E \to B$, kapalı bir manifold üzerinde, rankı $r \geq 1$ olan ve liflerinde pürüzsüz bir uzunluk bulunan pürüzsüz bir vektör demeti olsun. $S(E)$, uzunluğu $1$ olan vektörlerin manifoldu olsun.

(a) $S(E)$'nin bir sınır olduğunu gösterin.

(b) Her kapalı manifoldun birim teğet demetinin bir sınır olduğu sonucunu çıkarın. $S^2$ için hangi 3-manifoldu elde edersiniz?

(c) $M \to B$, kapalı bir manifoldun iki katlı bir örtüsü olsun. $M \cong S(E)$ olan bir $E$ doğru demeti bulun. (a) şıkkındaki manifoldu @exr:cobd-rp-odd alıştırmasındaki manifoldla karşılaştırın.
:::

::: exercise exr:cobd-points {level=3 source=milnor1965}
$M$, boyutu $n \geq 2$ olan bağlantılı kapalı bir manifold olsun. Koboyutu $n$ olan çatılı altmanifoldları, yani her noktasında teğet uzayın bir tabanı verilmiş sonlu nokta kümelerini ele alın.

(a) $x$ ve $y$ noktalar, $c$ de $x$'ten $y$'ye bir yol olsun. $x$'teki bir tabanın $c$ boyunca $y$'deki bir tabana nasıl taşındığını ve bunun iki çatılı nokta arasında çatılı bir kobordizm verdiğini gösterin. Çatılı kobordizm farkıyla sonuç yalnızca tabanın yönlendirmesine bağlıdır.

(b) Bir haritadaki iki noktanın, tabanlarının haritadaki yönlendirmeleri zıtsa, birlikte bir sınır oluşturduğunu gösterin.

(c) $M$ yönlendirilmiş olsun. Çatılı kobordizm sınıflarının, işaretlerin toplamı yoluyla $\mathbb{Z}$ olduğu sonucunu çıkarın. Buna göre derece yoluyla $\pi_n(S^n) = \mathbb{Z}$ olur.

(d) $M$ yönlendirilemez olsun. Tam olarak iki sınıf olduğunu gösterin.
:::

::: exercise exr:cobd-mapping-torus {level=3}
(a) $M$ kapalı yönlendirilmiş bir manifold olsun. $M \times S^1$'in kompakt bir manifoldun yönlendirilmiş sınırı olduğunu gösterin.

(b) $F$, $4k - 1$ boyutlu kapalı yönlendirilmiş bir manifold, $\varphi \colon F \to F$ de yön koruyan bir difeomorfizma olsun. *Dönüşüm simidi* $T_\varphi$, $(1, x)$ noktası $(0, \varphi(x))$ noktasına yapıştırılmış $[0, 1] \times F$'dir. $\sigma(T_\varphi) = 0$ olduğunu gösterin. *İpucu:* $L$, $\Delta \colon H^{2k-1}(F; \mathbb{R}) \to H^{2k}(T_\varphi; \mathbb{R})$ sınır dönüşümünün görüntüsü olsun ve @lem:cobd-half lemmasını kullanın.
:::

::: exercise exr:cobd-rp4 {level=3}
$n$ boyutlu kapalı bir $M$ manifoldu için $w_1(M) \in H^1(M; \mathbb{Z}/2)$, bir ilmek üzerindeki değeri ancak ve ancak ilmek yönlendirmeyi tersine çeviriyorsa $1$ olan sınıf olsun.

(a) $M$ bir sınır ise $\langle w_1(M)^n, [M] \rangle \in \mathbb{Z}/2$ sayısının $0$ olduğunu gösterin. Buna göre bu sayı bir kobordizm değişmezidir.

(b) $w_1(M \times N) = w_1(M) \times 1 + 1 \times w_1(N)$ olduğunu kullanabilirsiniz. Sayıyı $\mathbb{R}P^4$ ve $\mathbb{R}P^2 \times \mathbb{R}P^2$ için hesaplayın. $\mathfrak{N}_4$'ün en az dört elemanı olduğu sonucuna varın.
:::

::: exercise exr:cobd-arf {level=4 source=pontryagin1959}
Bu alıştırma, $n \geq 4$ için $\pi_{n+2}(S^n) \cong \mathbb{Z}/2$ olduğunu gösterir. $(S, v)$, $S^{n+2}$ içinde çatılı kapalı bir yüzey olsun. $S$ içindeki ayrık gömülü çemberlerin sonlu bir $C$ birleşimi için $\nu_C$, $C$'nin $S$ içindeki bir normal alanı olsun. O zaman $(v, \nu_C)$, $C$'nin $S^{n+2}$ içindeki bir çatısıdır. $q(C) \in \mathbb{Z}/2$, bunun @eq:cobd-delta ile verilen $\delta$ sayısı olsun.

(a) $C$, $S$'nin kompakt bir $F$ bölgesinin sınırı ise $q(C) = 0$ olduğunu gösterin.

(b) $C$ ve $C'$, $S$ içinde transversal olsun. Her kesişme noktasını, çemberlerin yönleri uyuşacak şekilde pürüzsüzleştirin. Sonuçta elde edilen $C''$ için $q(C'') = q(C) + q(C') + \#(C \cap C')$ olduğunu gösterin. $q$'nun $H_1(S; \mathbb{Z}/2)$ üzerinde $q(x + y) = q(x) + q(y) + x \cdot y$ eşitliğini sağlayan bir fonksiyon olduğu sonucunu çıkarın.

(c) $S$ bağlantılı olsun ve $C \subset S$, $S$'yi ayırmayan ve $q(C) = 0$ olan bir çember olsun. $S$'nin, $C$ boyunca cerrahiyle elde ettiğimiz yüzeye çatılı kobordant olduğunu gösterin. Bu yüzeyin cinsi $1$ eksiktir.

(d) Her çatılı yüzeyin ya $\emptyset$'ye ya da sıfırdan farklı üç sınıfın hepsinde $q = 1$ olan bir simide çatılı kobordant olduğunu gösterin. Buna göre en çok iki eleman vardır.

(e) $e_1, f_1, \dots, e_g, f_g$, $H_1(S; \mathbb{Z}/2)$'nin $e_i \cdot f_i = 1$ ve diğer bütün çarpımları $0$ olan bir tabanı olsun. *Arf değişmezi* $\sum_i q(e_i) q(f_i)$ toplamıdır [@arf1941]. Bunun tabana bağlı olmadığını kullanabilirsiniz. Çatılı bir kobordizm altında değişmediğini gösterin. *İpucu:* kobordizmi seviyelere kesin.

(f) Çatıları, diskin $u_0$ çatısından bir tam dönüş fazla yapan iki çember alın. Çarpımlarının, Arf değişmezi $1$ olan çatılı bir simit olduğunu gösterin.
:::

::: exercise exr:cobd-even {level=2 compute=true}
$E_8$, $-E_8$ ve $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ kopyalarının, son formun en az bir kopyasını içeren ortogonal toplamlarıyla başlayın. Tabanı 100 rastgele kaydırmayla değiştirin ($i$ taban vektörünün yerine, onun $j$ taban vektörüyle toplamını ya da farkını koyun). Sonuç, elemanları tam sayı, köşegen elemanları çift ve determinantı $\pm 1$ olan bir formdur.

(a) Böyle 1000 formun imzasını @alg:cobd-signature ile matrislerden hesaplayın. $8$ modülüne göre hangi kalanlar ortaya çıkar?

(b) Aynısını $(1)$ ve $(-1)$ formlarının toplamları için yapın. Farklı olan nedir?
:::

::: exercise exr:cobd-lean {level=2 lean=true}
Bu, Lean'de @lem:cobd-half lemmasıdır. Form $P$ üzerinde pozitif, $N$ üzerinde negatiftir ve $V$ bunların direkt toplamıdır. $L$ alt uzayı izotropiktir ve boyutu, bütün uzayın boyutunun yarısıdır. $P$ ve $N$'nin aynı boyutta olduğunu gösterin. Formun simetrisi nerede kullanılır?

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

theorem half_isotropic {V : Type*} [AddCommGroup V] [Module ℝ V]
    [FiniteDimensional ℝ V] (B : LinearMap.BilinForm ℝ V)
    (L P N : Submodule ℝ V) (hL : ∀ x ∈ L, ∀ y ∈ L, B x y = 0)
    (hdim : 2 * finrank ℝ L = finrank ℝ V)
    (hP : ∀ x ∈ P, x ≠ 0 → 0 < B x x) (hN : ∀ x ∈ N, x ≠ 0 → B x x < 0)
    (h : IsCompl P N) : finrank ℝ P = finrank ℝ N := by
  sorry
```
:::

## Konuşalım

- İki kişi kapalı yüzeyleri sınıflandırıyor. Biri difeomorfizmaları, öbürü kobordizmi kullanıyor. Her biri ne öğrenir ve hangi listeyi kullanmak daha kolaydır?
- Boş küme burada her boyutta bir manifolddur. Bölümün hangi önermelerini o olmadan söylemek daha zor olurdu?
- İmza, herhangi bir $W$ olmadan, bir manifold için tanımlanır. Neden sınırı $M$ olan bütün kompakt $W$'ler hakkında bir şey bilir?

*Proje.* Uzun bir kâğıt şeritten ya da bir kemerden yapılmış aşikâr bir çember seçin ve bir kenarını itilmiş $U^+$ eğrisi olarak işaretleyin. Şeridi kapatmadan önce ona $0$, $1$, $2$ ve $4$ yarım dönüş verin. Hangi yarım dönüş sayıları için kenar bir çatı tanımlar? İki kenarın kenetlenme sayısını bir diyagramdan sayın ve @thm:cobd-hopf-classes içindeki madde 1 ile karşılaştırın. Sonra kemeri deneyin: bir ucunu sabitleyin, iki tam dönüş yaptırın ve öbür ucu döndürmeden dolaştırarak bu dönüşleri çözün. Bu, bir tam dönüşle de olur mu? Bu, bölümün hangi önermesini gösterir?

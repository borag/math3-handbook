---
title: Çözümler
source: content/F14-monoidal-categories/08-coends-day-convolution/solutions.md
source_hash: "c4d1a549"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cody-opening
1. Dört. Şimdi $(x g, y) \sim (x, y)$'dir, dolayısıyla bir sınıf, $X$'in bir yörüngesi ile $Y$'nin bir elemanıdır ve bunlardan $2 \cdot 2$ tane vardır.
2. $(x, h) \sim (x h, 1)$ olur, dolayısıyla her sınıf böyle bir ikili içerir. $(x, h) \mapsto x h$ dönüşümü sınıflar üzerinde sabittir, dolayısıyla $(x, 1) \sim (x', 1)$, $x = x'$ verir.
3. Hiçbirini. Sonuç, $W(c) \times F(c)$ kümelerinin ayrık birleşimidir.
:::

::: answer chk:cody-ends
1. $T(c, c)$ nesnelerinin çarpımı ve koçarpımı. Hiçbir koşul yoktur.
2. $T$ funktörü, $G$'nin birbiriyle değişmeli bir sol ve bir sağ etkisi olan bir $S$ kümesidir. İki $S \to \prod_{g \in G} S$ dönüşümü $s \mapsto (g s)_g$ ve $s \mapsto (s g)_g$'dir. Uç, bütün $g$ için $g s = s g$ olan bütün $s$'lerin kümesidir.
3. $S(b, b')$'ye giden bir morfizmanın $w_a^{b, b'}$'ler ile bileşkeleriyle belirlendiğini söyleyen cümlede. $u$'nun bir kama olduğunu böyle görürüz.
:::

::: answer chk:cody-co-yoneda
1. $1 \to 0$ morfizması yoktur, dolayısıyla ikililer $(1, p)$, $(1, q)$ ve $(1, r)$'dir ve hiçbir şey özdeşleştirilmez. Kouç $F(0)$'dır.
2. $(1_a, h s)$ ikilisi.
3. Kural 1 gereğince küme $\int_x \mathsf{Set}(\mathcal{C}(x, a), S)$'dir. $\mathcal{C}^{\mathrm{op}}$ üzerindeki, değeri $S$ olan sabit funktör için kural 4 gereğince bu $S$'dir. Demek ki kouçtan $S$'ye dönüşümler, bir noktadan $S$'ye dönüşümlerle aynı şeydir ve kural 6 gereğince kouç bir noktadır.
:::

::: answer chk:cody-tensor
1. $w \in W(1)$ ve $x \in F(0)$ için birinci kümedeki $(w f, x)$ ile ikincideki $(w, f x)$'i özdeşleştirin.
2. $\operatorname{tr}(g f) = 3 + 8 = 11$. $f g$ matrisinin satırları $(3, 4)$ ve $(6, 8)$, izi $3 + 8 = 11$'dir.
3. Matris birimlerinden bütün $h$'lere geçtiği yerde ve $v_K(\delta_{ij}) = \delta_{ij} z$ eşitliğinde.
:::

::: answer chk:cody-profunctors
1. $\mathcal{C}$ üzerinde bir $P$ ön demeti ve bir $Q \colon \mathcal{C} \to \mathsf{Set}$ funktörü. Bileşke, çarpanların sırası farkıyla, $P \otimes_{\mathcal{C}} Q$ kümesidir.
2. $G$'nin bir sol etkisi ve $H$'nin bir sağ etkisi olan, bu etkileri birbiriyle değişmeli bir küme.
3. Bir. $g \colon u \to v$, $q \in Q(x, u)$ ve $p \in P(v, 1)$ olsun. O zaman $g q \otimes p = q \otimes p g$ olur, dolayısıyla $u$ üzerinden giden yol ile $v$ üzerinden giden yol aynı elemandır.
:::

::: answer chk:cody-karoubi
1. Koşul $d \circ 1_A \circ d = 1_A$'dır ve sol taraf $d$'dir.
2. $r e = r s r = r$ ve $e s = s$ olur, dolayısıyla $r \colon (A, e) \to (B, 1)$ ve $s \colon (B, 1) \to (A, e)$ morfizmadır. Bileşkeleri $s r = e$ ve $r s = 1$, yani iki nesnenin birim morfizmalarıdır.
3. İzomorfizma farkıyla $\mathsf{B}G$'dir, çünkü bir grupta $e^2 = e$, $e = 1$ verir.
:::

::: answer chk:cody-day
1. $(0, 3, 1, 6, 2)$.
2. $J$'nin tek elemanı $0$ derecesinde, $\mathsf{y}(n)$'nin tek elemanı $n$ derecesindedir. Madde 4, $\mathsf{y}(m) * \mathsf{y}(n) \cong \mathsf{y}(m + n)$ olduğunu söyler. Kuvvet serileri için bu, $t^m t^n = t^{m + n}$'dir.
3. $2^n$. Bir eleman, $U$'nun bir $S$ alt kümesidir.
:::

::: answer chk:cody-universal
1. $3^4 = 81$; bunlar uzunluğu $4$ olan sözcüklerdir.
2. $j_x \otimes j_y$ dönüşümlerinin bir koucun yapı dönüşümleri olduğu ifadesi için. Bu, $\widehat\varphi$'yi ve aksiyomlarda üreteçler üzerindeki testi verir. $L(V) \otimes L(W)$ için yeniden kullanılır.
3. İki taraf, $L(V) \otimes L(W)$ ve $L(V * W)$, $V$'ye ve $W$'ye göre kolimitleri korur ve her ön demet, temsil edilebilir ön demetlerin bir kolimitidir. Temsil edilebilir ön demetler için yapı dönüşümü varsayım gereğince bir izomorfizmadır, dolayısıyla hepsi için öyledir. Birim $\mathsf{y}(I)$'dır.
:::

## Alıştırmalar

::: solution exr:cody-constant
$f \colon c \to c'$ için $T(f, c)$ dönüşümü bir birim morfizmadır ve $T(c', f) = D(f)$'dir. Demek ki kokama koşulu $v_c = v_{c'} \circ D(f)$'dir ve bir kokama, $D$ üzerinde bir kokonidir. Kama koşulu $D(f) \circ w_c = w_{c'}$'dür ve bir kama, $D$ üzerinde bir konidir. Evrensel olanlar kolimit ve limittir.
:::

::: solution exr:cody-end-hom
@prop:kan-end-nat gereğince uç, $F \to G$ doğal dönüşümlerinin kümesidir. Bunlar, $f u(x) = v(f x)$ olan $u \colon \{p, q, r\} \to \{1, 2, 3\}$ ve $v \colon \{s, t\} \to \{m, n\}$ dönüşüm ikilileridir. Önce $v(s)$'yi seçin. $u(p), u(q)$ için $v(s) = m$ üzerinde $2^2$ seçim, $v(s) = n$ üzerinde bir seçim vardır. $u(r)$ için $v(t) = m$ üzerinde $2$ seçim, $n$ üzerinde bir seçim vardır. Toplam $(4 + 1)(2 + 1) = 15$ eleman vardır.
:::

::: solution exr:cody-cauchy-product
1. $(1, 3, 3, 4, 6, 3)$. Bir kontrol: toplam $20 = 4 \cdot 5$'tir.
2. $(0, 3)$ ikilisi $1 \cdot 3$ eleman verir, $(1, 2)$ hiç vermez ve $(2, 1)$, $1 \cdot 1$ eleman verir. Toplam $4$ tane vardır.
:::

::: solution exr:cody-idempotents
Dört dönüşümden, iki noktanın yerini değiştiren idempotent değildir. Birim dönüşüm ve iki sabit dönüşüm $k_1$ ve $k_2$ idempotenttir. Demek ki zarfın nesneleri $(\ast, 1)$, $(\ast, k_1)$ ve $(\ast, k_2)$'dir. $k_i k_j = k_i$'den, $k_2 \colon (\ast, k_1) \to (\ast, k_2)$ ile öbür yöndeki $k_1$'in birbirinin tersi olduğunu görürüz. Zarf, bütün dönüşümlerle $\{1, 2\}$ ve $\{1\}$ kümelerinin kategorisine denktir, çünkü $k_1$ bir nokta üzerinden parçalanır.
:::

::: solution exr:cody-ring-tensor
$T$'den değişmeli bir $Z$ grubuna bir kokama, bütün $r$'ler için $v(m r \otimes n) = v(m \otimes r n)$ olan bir $v \colon M \otimes_{\mathbb{Z}} N \to Z$ homomorfizmasıdır. Bu, dengeli bir $M \times N \to Z$ dönüşümüyle aynı şeydir (@def:tnsm-balanced-map). @thm:tnsm-universal gereğince bu, bir $M \otimes_R N \to Z$ homomorfizmasıyla aynı şeydir. Demek ki $M \otimes_R N$, bölüm dönüşümüyle birlikte, koucun evrensel özelliğini taşır.
:::

::: solution exr:cody-loops-group
1. Burada $T(x', x) = F(x) \times \mathcal{C}(x', x)$'tir. $f \in G$ ve $(s, l) \in X \times G$ için kouç $T(f, x)(s, l) = (s, l f)$ ile $T(x', f)(s, l) = (f s, f l)$'yi özdeşleştirir. $k = l f$ alın. O zaman $(s, k) \sim (f s, f k f^{-1})$ olur ve bütün özdeşleştirmeler bunlardır.
2. $G$'nin eşlenik sınıflarının kümesidir. $S_3$ için $3$ tane vardır.
3. Grup değişmelidir, dolayısıyla $G$ yalnızca birinci çarpan üzerinde etki eder. $X$ üzerinde $2$ yörünge, dolayısıyla $2 \cdot 2 = 4$ eleman vardır.
:::

::: solution exr:cody-matrices
$A$'dan $B$'ye bir profunktör, koşulsuz bir $P(b, a)$ kümeleri ailesi, yani satırları $B$ ve sütunları $A$ olan bir matristir. Bileşkenin elemanları $\coprod_b Q(c, b) \times P(b, a)$'dır; bu, kümelerin koçarpımları ve çarpımlarıyla yapılan matris çarpımıdır.

$P$'nin bir sağ eşleniği olsun. $P$'nin, bir $a$ elemanının $\mathsf{1} \to A$ profunktörüyle bileşkesini alın; bunun @prop:cody-representable gereğince bir sağ eşleniği vardır. Funktörlerdeki gibi, sol eşleniklerin bileşkesi sol eşleniktir, dolayısıyla $P(-, a)$ sütunu, $\mathsf{1}$'den $B$'ye, sağ eşleniği olan bir profunktördür. $B$'nin idempotentleri yalnızca birim morfizmalardır, dolayısıyla @prop:cody-cauchy gereğince sütun, bir $b$ için $B(-, b)$'dir. Demek ki her sütunda tek elemanlı tam olarak bir küme vardır ve öbür bütün kümeler boştur: bir $F$ dönüşümü için $P \cong F_*$ olur. Tersine, her $F_*$'ın bir sağ eşleniği vardır.
:::

::: solution exr:cody-projective
$R^n$ modülü, $e(R^n)$ ile $(1 - e)(R^n)$'nin doğrudan toplamıdır. Demek ki $e(R^n)$ projektif ve sonlu üreteçlidir.

Bir $f \colon (R^m, d) \to (R^n, e)$ morfizması için $f = e f$'dir, dolayısıyla $f$ bir $d(R^m) \to e(R^n)$ dönüşümüne kısıtlanır. Bu bir funktördür. Sadıktır, çünkü $f = f d$, $d(R^m)$ üzerindeki değerleriyle belirlenir. Tamdır: $h \colon d(R^m) \to e(R^n)$ için $f(x) = h(d x)$ dönüşümü $e f d = f$ eşitliğini sağlar ve kısıtlaması $h$'dir. @thm:proj-equivalent gereğince sonlu üreteçli projektif bir modül bir $R^n$'nin doğrudan toplananıdır, dolayısıyla bir idempotentin görüntüsüdür. Şimdi @thm:eqv-criterion teoremini kullanın.
:::

::: solution exr:cody-double-dual
@prop:kan-end-nat ve $U = V^*$ için birebir örten fonksiyon gereğince doğal dönüşümler şunlardır:
$$ \int_V \operatorname{Hom}_K(V, \operatorname{Hom}_K(V^*, K)) \cong \int_V \operatorname{Hom}_K(V^*, V^*) . $$
Uzaylar kategorisi büyüktür, ama @prop:kan-end-nat ispatı yine geçerlidir, çünkü şimdi göstereceğimiz gibi doğal dönüşümler bir küme oluşturur. Sağ taraf, $\operatorname{Hom}_K(-, K)$ funktöründen kendisine, bileşenleri doğrusal olan doğal dönüşümlerden oluşur. Yoneda lemması gereğince bu funktörün her doğal dönüşümü, bir $t \colon K \to K$ doğrusal dönüşümü, yani bir $t$ skaleri için $g \mapsto t \circ g$'dir ve bu bileşenler doğrusaldır. Demek ki küme $K$'dir. $t = 1$ için $V^*$'ın birim dönüşümünü elde ederiz. Buna $v \mapsto (g \mapsto g(v))$, yani @thm:fnt-double-dual içindeki dönüşüm karşılık gelir. Öbürlerinin hepsi onun katlarıdır.
:::

::: solution exr:cody-unit
$$ \begin{aligned} (J * F)(c) &= \int^{a, b} \mathcal{A}(a \otimes b, c) \times \mathcal{A}(I, a) \times F(b) \cong \int^b \Bigl( \int^a \mathcal{A}(a \otimes b, c) \times \mathcal{A}(I, a) \Bigr) \times F(b) \\ &\cong \int^b \mathcal{A}(I \otimes b, c) \times F(b) \cong \int^b \mathcal{A}(b, c) \times F(b) \cong F(c) . \end{aligned} $$
Adımlar şunlardır: kural 3 ile birlikte kural 2, $a \mapsto \mathcal{A}(a \otimes b, c)$ ön demeti için @eq:cody-co-yoneda-presheaf biçimindeki kural 4, $\lambda_b$ izomorfizması için kural 5 ve kural 4. $c = I \otimes b$ için $1_I * x$ elemanı $(1_{I \otimes b}, 1_I, x)$'in sınıfıdır. Önce $(1_{I \otimes b}, x)$'e, sonra $(\lambda_b^{-1}, x)$'e, sonra da $\lambda_b^{-1} x$'e gider.
:::

::: solution exr:cody-compute
`species` paketinin `Coend` fonksiyonu bunu, her ikili için bir ebeveyn saklayan bir listeyle yapar. Birinci örneğin $3$ sınıfı, tek oklu örneğin $2$ sınıfı vardır. Kural $(g^{-1} x, y) \sim (x, g y)$ olur, dolayısıyla $(x, y) \sim (g x, g y)$'dir ve sınıflar, $S_4$'ün alt küme ikilileri üzerindeki yörüngeleridir. $3$ tane vardır: kesişimin $2$, $1$, $0$ büyüklüklerinin her biri için bir tane.
:::

::: solution exr:cody-lean
```lean
import Mathlib.CategoryTheory.Types.Basic
open CategoryTheory

example {C : Type*} [Category C] (F : C ⥤ Type*) (a : C) {Z : Type*}
    (v : ∀ x, (x ⟶ a) → F.obj x → Z)
    (hv : ∀ x y (g : x ⟶ y) (h : y ⟶ a) (s : F.obj x),
      v x (g ≫ h) s = v y h (F.map g s)) :
    ∃! u : F.obj a → Z, ∀ x (h : x ⟶ a) (s : F.obj x),
      u (F.map h s) = v x h s := by
  refine ⟨v a (𝟙 a), fun x h s => ?_, fun u hu => funext fun s => ?_⟩
  · simpa using (hv x a h (𝟙 a) s).symm
  · simpa using hu a (𝟙 a) s
```

Anonim kurucunun birinci parçası $u = v_{a, 1}$'dir. İkinci ve üçüncü parçalar, @thm:cody-co-yoneda ispatındaki varlık ve tekliktir.
:::

::: solution exr:cody-rooted-trees
1. $r$, $U$ üzerindeki bir köklü ağacın kökü olsun. $r$'yi ve ayrıtlarını kaldırın. Geri kalan, bağlantılı parçalara ayrılır ve her parçada $r$'ye bağlı olan köşe bir köktür. Bu, $U \setminus \{r\}$ üzerinde bir ormandır. Tersine, yeni bir $r$ noktasını bir ormanın bütün köklerine bağlayın. İki adım birbirinin tersidir ve etiketlerin değişmesine saygı gösterir. @eq:cody-species gereğince, $\{r\}$ ile $U \setminus \{r\}$ üzerindeki bir ormandan oluşan bir ikili, $(X * E(T))(U)$'nun bir elemanıdır.
2. Madde 1, $t_n = n f_{n - 1}$ verir. $n \ge 1$ için bir ormanın $n$ noktasını içeren bloğuna bakın. $k$ noktası varsa onun için $\binom{n - 1}{k - 1}$ seçim vardır. Demek ki
$$ f_n = \sum_{k = 1}^{n} \binom{n - 1}{k - 1} \, t_k \, f_{n - k} , \qquad f_0 = 1 . $$
Bu, $t_1 = 1$ ve $f_1 = 1$ verir. Sonra $t_2 = 2$ ve $f_2 = 1 + 2 = 3$ olur. Ardından $t_3 = 9$ ve $f_3 = 3 + 2 \cdot 2 \cdot 1 + 9 = 16$ olur. Son olarak $t_4 = 4 \cdot 16 = 64$'tür.
:::

::: solution exr:cody-morita
$P = \Phi(R)$ alın. $r \in R$ için soldan çarpma $l_r \colon R \to R$, sağ modüllerin bir dönüşümüdür ve $r p = \Phi(l_r)(p)$, $P$'yi bir çift modül yapar. $m \in M$ için $h_m \colon R \to M$, $r \mapsto m r$ olsun. Şu dönüşüm
$$ \theta_M \colon M \otimes_R P \to \Phi(M) , \qquad m \otimes p \mapsto \Phi(h_m)(p) , $$
iyi tanımlıdır, çünkü $h_{m r} = h_m \circ l_r$'dir ve $M$'ye göre doğaldır. Bu, @prop:cody-tensor-hom içindeki genişlemenin toplamsal biçimidir. $M = R$ için bir izomorfizmadır. Her iki taraf doğrudan toplamları ve koçekirdekleri korur; $\Phi$ bir denklik olduğu için korur. Her $M$, serbest modüller arasındaki bir dönüşümün koçekirdeğidir, dolayısıyla $\theta_M$ her $M$ için bir izomorfizmadır. Aynı biçimde $Q = \Psi(S)$ ile $\Psi \cong - \otimes_S Q$ olur.

Şimdi $M$'ye göre doğal olarak $M \cong \Psi(\Phi(M)) \cong M \otimes_R (P \otimes_S Q)$ olur. $M = R$ için bu, sağ modüllerin bir $R \cong P \otimes_S Q$ izomorfizmasıdır. $l_r$ dönüşümleri için doğaldır, dolayısıyla çift modüllerin bir izomorfizmasıdır. Öbür izomorfizma $\Phi \circ \Psi$'den bulunur.
:::

::: solution exr:cody-graded-hom
1. Bir $V * W \to Z$ dönüşümü, bütün $a$ ve $b$ için $V_a \otimes W_b \to Z_{a b}$ dönüşümlerinin bir ailesidir. Demek ki
$$ \operatorname{Hom}(V * W, Z) = \prod_{a, b} \operatorname{Hom}(V_a \otimes W_b, Z_{a b}) \cong \prod_a \operatorname{Hom} \Bigl( V_a, \prod_b \operatorname{Hom}(W_b, Z_{a b}) \Bigr) . $$
Buna göre $[W, Z]_a = \prod_b \operatorname{Hom}(W_b, Z_{a b})$ olur. Öbür yan için $V$'yi sabit tutun. $V * -$'nin sağ eşleniğinin $b$ derecesindeki parçası $\prod_a \operatorname{Hom}(V_a, Z_{a b})$'dir.
2. Sonlu bir grup için çarpım bir doğrudan toplamdır. Sonlu boyutta $\operatorname{Hom}(W_b, Z_{a b}) \cong Z_{a b} \otimes W_b^*$ olur (@thm:hadj-dual-tensor). $c = a b$ ve $d = b^{-1}$ alın. O zaman $c d = a$ ve $W_b^* = (W^{\vee})_d$ olur, dolayısıyla $b$ üzerinden toplam $(Z * W^{\vee})_a$'dır.
:::

::: hint exr:cody-monoidal-adjunction
Eşleniklik @prop:cody-tensor-hom önermesidir ve $\widehat{F}$ güçlü monoidaldir. @thm:mnct-adjoint gereğince güçlü bir monoidal funktörün sağ eşleniği gevşek monoidaldir ve birim ile kobirim monoidaldir. Yapı dönüşümünü bulmak için, $u \colon F(a) \to Z$ ve $v \colon F(b) \to Z'$ olmak üzere $u * v$'yi oradaki tanım boyunca izleyin. Sonuç şudur:
$$ N(Z) * N(Z') \to N(Z \otimes Z') , \qquad u * v \mapsto (u \otimes v) \circ \varphi_{a, b}^{-1} , $$
$J \to N(I)$ birimi de $1_I$'yı $\varphi_0^{-1}$'e gönderir. Bu formüller için aksiyomları, @thm:cody-day içindeki gibi, üreteçler üzerinde de kontrol edebilirsiniz.
:::

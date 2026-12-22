---
title: "Çözümler"
source: content/F6-category-theory/10-monoidal-closed/solutions.md
source_hash: "9b5bbf76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcc-opening
1. $f \colon V \to W$ doğrusal olsun. O zaman $f(\lambda(c \otimes v)) = f(c v) = c f(v) = \lambda((1_K \otimes f)(c \otimes v))$ olur. Saf tensörler $K \otimes V$'yi gerer, dolayısıyla $f \circ \lambda_V = \lambda_W \circ (1_K \otimes f)$'dir.
2. Takas $e_1 \otimes e_1$ ve $e_2 \otimes e_2$'yi sabit bırakır, $e_1 \otimes e_2$ ile $e_2 \otimes e_1$'in yerlerini değiştirir. Matrisinin satırları $(1, 0, 0, 0)$, $(0, 0, 1, 0)$, $(0, 1, 0, 0)$ ve $(0, 0, 0, 1)$'dir.
3. $F(X) = X + 1$ ve $G(X) = X \times \{0, 1\}$ alın. $|X| = n$ sonlu ise $|G(F(X))| = 2 n + 2$ ve $|F(G(X))| = 2 n + 1$ olur, dolayısıyla iki funktör hiçbir sonlu kümede izomorf değildir.
:::

::: answer chk:mcc-monoidal
1. $\alpha((a, b), c) = (a, (b, c))$, $\lambda(\ast, a) = a$ ve $\rho(a, \ast) = a$. $((a, \ast), b)$ üzerinde @eq:mcc-triangle eşitliğinin sol tarafı önce $(a, (\ast, b))$, sonra $(a, b)$ verir; sağ taraf da $(a, b)$ verir.
2. $A \otimes B = \begin{pmatrix} 1 B & 2 B \end{pmatrix}$, satırları $(0, 1, 0, 2)$ ve $(1, 0, 2, 0)$ olan $2 \times 4$ boyutlu matristir. Demek ki $4 = 2 \cdot 2$'den $2 = 1 \cdot 2$'ye bir morfizmadır.
3. Ayrık bir kategorinin başka morfizması olmadığından üçü de birim morfizmadır: $1_{a b c}$, $1_a$ ve $1_a$.
:::

::: answer chk:mcc-coherence
1. Beş nesnenin $\frac{1}{5} \binom{8}{4} = 14$ parantezlemesi vardır. Uzun yol $((W X) Y) Z$, $(W (X Y)) Z$, $W ((X Y) Z)$ ve $W (X (Y Z))$ köşelerinden geçer.
2. Sol taraf $(a \otimes c) \otimes b$'yi önce $a \otimes (c \otimes b)$'ye, sonra $a \otimes c b$'ye gönderir. Sağ taraf onu $c a \otimes b$'ye gönderir. İkisi de $c (a \otimes b)$'ye eşittir.
3. $(F, \varphi, \varphi_0)$ ve $(G, \psi, \psi_0)$ gevşek olsun ve $\chi_{A, B} = G(\varphi_{A, B}) \circ \psi_{F(A), F(B)}$ ile $\chi_0 = G(\varphi_0) \circ \psi_0$ alın. O zaman $\chi$ doğaldır. $\chi$'nin birleşme yasasında, $\psi$'nin doğallığıyla $G(\varphi_{A, B}) \otimes 1$'i $\psi$'nin ötesine taşıyın, $F$'nin yasasına $G$'yi uygulayın, sonra $G$'nin yasasını kullanın ve $\psi$'yi geri taşıyın. Birim yasaları da aynı biçimde çıkar.
:::

::: answer chk:mcc-braided
1. Sol taraf $((a, b), c)$'yi sırayla $(a, (b, c))$, $((b, c), a)$ ve $(b, (c, a))$'ya gönderir. Sağ taraf onu sırayla $((b, a), c)$, $(b, (a, c))$ ve $(b, (c, a))$'ya gönderir.
2. $\sigma(u \otimes v) = v \otimes u$, $\sigma(v \otimes w) = - w \otimes v$ ve $u \otimes w$'nin derecesi tek sayı olduğundan $\sigma(v \otimes (u \otimes w)) = - (u \otimes w) \otimes v$.
3. $\sigma_{1, A}(\ast, a) = (a, \ast)$ ve $\rho_A^{-1}(\lambda_A(\ast, a)) = \rho_A^{-1}(a) = (a, \ast)$.
:::

::: answer chk:mcc-monoid-objects
1. @thm:mcc-monoid-objects gereğince bunlar $\{e, x\}$ monoidleridir. Ya $x^2 = e$ olur ve $\mathbb{Z}/2$'yi verir, ya da $x^2 = x$ olur ve çarpmaya göre $\{1, 0\}$'ı verir. Demek ki izomorfizma farkıyla iki tane vardır.
2. $K^{(M)}$'nin tabanı $e_1, e_x$'tir ve $e_1 e_1 = e_1$, $e_1 e_x = e_x e_1 = e_x$, $e_x e_x = e_1$ olur. Bu, $\mathbb{Z}/2$'nin grup cebiridir ve $K[t]/(t^2 - 1)$'e izomorftur.
3. $T(\mu_X)$, $(2, \mu_X(2, (1, b))) = (2, (0, b))$ verir, sonra $\mu_X$, $(2, b)$ verir.
:::

::: answer chk:mcc-closed
1. $\varphi(h)(u)$, $v \mapsto u_1 v_1 + u_2 v_2$ doğrusal formudur; dual tabanda bu $u_1 e_1^\ast + u_2 e_2^\ast$'dır. Demek ki $\varphi(h)$'nin matrisi birim matristir.
2. $\hat{f}(0) = (0, 1)$, $\hat{f}(1) = (1, 2)$ ve $\hat{f}(2) = (2, 0)$.
3. $U \Rightarrow \varnothing$, $(-\infty, 0]$'ın içi, yani $(-\infty, 0)$ kümesidir. $U$ ile birleşimi $\mathbb{R} \setminus \{0\}$'dır, dolayısıyla $a \vee \neg a = 1$ yasası geçersizdir.
:::

::: answer chk:mcc-lambda
1. $y : B, x : A$ bağlamında $\langle x, y \rangle$ terimi $\langle \pi_2, \pi_1 \rangle \colon [B] \times [A] \to [A] \times [B]$'dir ve cevap onun devriğidir. $\mathsf{Set}$'te bu, $y$'yi $x \mapsto (x, y)$ fonksiyonuna gönderir.
2. $[\operatorname{fst} \langle x, y \rangle] = \pi_1 \circ \langle \pi_1, \pi_2 \rangle = \pi_1 = [x]$.
3. $b \wedge a \le a$ olduğundan tip, dört seçimin hepsi için $a \Rightarrow (b \Rightarrow a) = 1$ verir. Terim, tek $1 \to 1$ morfizmasıdır.
:::

## Alıştırmalar

::: solution exr:mcc-set-sum
$(A + B) + C$'nin elemanları $(0, (0, a))$, $(0, (1, b))$ ve $(1, c)$'dir ve $\alpha$ bunları sırasıyla $(0, a)$, $(1, (0, b))$ ve $(1, (1, c))$'ye gönderir. Birimleyiciler $\lambda(1, a) = a$ ve $\rho(0, a) = a$'dır. Bunlar @sec:mcc-monoidal kısmındaki ikinci örneğin koçarpım dönüşümleridir, dolayısıyla beşgen geçerlidir. $(A + \varnothing) + B$'nin elemanları $(0, (0, a))$ ve $(1, b)$'dir. @eq:mcc-triangle eşitliğinin iki tarafı da bunları $(0, a)$ ve $(1, b)$'ye gönderir.
:::

::: solution exr:mcc-set-monoid
Maksimum birleşmelidir ve $\max(0, a) = \max(a, 0) = a$'dır, dolayısıyla üç eşitlik de geçerlidir. Minimum için $\min(0, 1) = 0 \ne 1$ olur, dolayısıyla birinci birim yasası bozulur. Minimumun birimi $2$'dir.
:::

::: solution exr:mcc-set-hom
$g \mapsto g(\ast)$, birebir örten bir $B^1 \to B$ fonksiyonudur. Tek bir $A \to 1$ fonksiyonu ve tek bir $\varnothing \to B$ fonksiyonu vardır. $B^A$'nın $3^2 = 9$ elemanı vardır ve $\operatorname{ev}(g, 1) = g(1) = 0$'dır.
:::

::: solution exr:mcc-discrete
Morfizmalar üzerinde $1_m \otimes 1_n = 1_{m n}$ olur, dolayısıyla $\otimes$ bir funktördür. $(m n) p = m (n p)$ ve $e m = m = m e$ olduğundan birleştirici ve birimleyiciler birim morfizmalar olabilir ve o zaman beşgen ve üçgen geçerlidir. Bir örgü için bir $m n \to n m$ morfizması gerekir; bu yalnızca $m n = n m$ olduğunda vardır ve o zaman birim morfizmadır. Demek ki bir örgü, ancak ve ancak $M$ değişmeli ise vardır. Bütün bileşenleri birim morfizmalardır, dolayısıyla tektir ve altıgenler geçerlidir.
:::

::: solution exr:mcc-set-pentagon
$f$, $g$ ve $h$ fonksiyonları için hem $(f \times (g \times h)) \circ \alpha$ hem $\alpha \circ ((f \times g) \times h)$, $((a, b), c)$'yi $(f(a), (g(b), h(c)))$'ye gönderir. $\beta$ doğal olsun. Tek elemanlı üç kümede tek bir fonksiyon vardır, dolayısıyla $\beta_{1, 1, 1} = \alpha_{1, 1, 1}$'dir. $a \in A$, $b \in B$ ve $c \in C$ için $a, b, c$, $1$'den çıkan fonksiyonları da göstersin. Doğallık şunu verir:
$$ \beta_{A, B, C}((a, b), c) = (a \times (b \times c))(\beta_{1, 1, 1}((\ast, \ast), \ast)) = (a, (b, c)) . $$
@eq:mcc-pentagon eşitliğinin iki tarafı da $((- \times -) \times -) \times -$'den $- \times (- \times (- \times -))$'ye doğal dönüşümlerdir ve aynı akıl yürütme yalnızca bir tane olduğunu gösterir.
:::

::: solution exr:mcc-matrix-algebra
Matris çarpımı çift doğrusaldır, dolayısıyla @thm:tp-universal gereğince bir $\mu$ doğrusal dönüşümü verir; $j = k$ olduğunda $\mu(E_{ij} \otimes E_{kl}) = E_{il}$, aksi durumda $0$'dır. Birim $\eta(c) = c (E_{11} + E_{22})$'dir. O zaman $\mu(\eta(1) \otimes E_{kl}) = E_{kk} E_{kl} = E_{kl} = \lambda(1 \otimes E_{kl})$ olur ve sağ birim yasası da aynıdır.
:::

::: solution exr:mcc-cat-ccc
$\theta \colon F \Rightarrow F'$ ve $u \colon a \to a'$ için $\operatorname{ev}(F, a) = F(a)$ ve $\operatorname{ev}(\theta, u) = \theta_{a'} \circ F(u) = F'(u) \circ \theta_a$ alın. Bu, $\theta$'nın $u$ ile yatay bileşkesidir; burada $u$, tek noktalı kategoriden çıkan funktörler arasında bir doğal dönüşüm olarak okunur. Demek ki $\operatorname{ev}$, @thm:fnt-interchange gereğince bileşkeleri korur. $F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$ için $\hat{F}(x) = F(x, -)$ alın ve $v \colon x \to x'$ için $\hat{F}(v)$'nin bileşenleri $F(v, 1_a)$ olsun. O zaman $\operatorname{ev} \circ (\hat{F} \times 1) = F$ olur ve bu eşitlik $\hat{F}$'yi nesneler ve morfizmalar üzerinde belirler.
:::

::: solution exr:mcc-sign-unique
$V_i \otimes W_j$ üzerinde $\sigma$ dönüşümü takasın $c^{i j}$ katıdır ve $c \ne 0$'dır, dolayısıyla bir izomorfizmadır. Morfizmalar dereceleri koruduğundan doğaldır. Birinci altıgende, çarpanları homojen olan $(a \otimes b) \otimes c$ üzerinde sol taraf $c^{|a| \, |b \otimes c|}$ katsayısını, sağ taraf $c^{|a| |b|} c^{|a| |c|}$ katsayısını verir. Derecesi tek sayı olan üç vektör için $|b \otimes c| = 0$ olur, dolayısıyla katsayılar $1$ ve $c^2$'dir. Tersine, $c^2 = 1$ ise $c^k$ yalnızca $2$ modülünde $k$'ye bağlıdır, dolayısıyla iki altıgen de geçerlidir. Demek ki $c = 1$ takası, $c = -1$ işaret kuralını verir.
:::

::: solution exr:mcc-zero-initial
@eq:mcc-closed gereğince $\mathcal{C}(0 \times X, Y) \cong \mathcal{C}(0, Y^X)$ olur ve bunun tek bir elemanı vardır, dolayısıyla $0 \times X$ bir başlangıç nesnesidir. $f \colon X \to 0$ olsun. O zaman $\pi_1 \circ \langle 1_X, f \rangle = 1_X$'tir. $X \times 0 \cong 0 \times X$ nesnesi bir başlangıç nesnesidir, dolayısıyla $\langle 1_X, f \rangle \circ \pi_1 = 1_{X \times 0}$ olur. Demek ki $X$ bir başlangıç nesnesidir ve $f$, başlangıç nesneleri arasında bir morfizma, yani bir izomorfizmadır.
:::

::: solution exr:mcc-prove-vect-closed
$e_i$, $f_k$ ve $g_l$ tabanlarını alın. $h$'nin $H$ matrisinin $e_i \otimes f_k$'deki sütunu $h(e_i \otimes f_k)$'nin koordinatlarını tutar, dolayısıyla $H$, $p \times m n$ boyutludur. $\operatorname{Hom}(V, W)$ uzayının tabanı $E_{lk}$ matris birimleridir, dolayısıyla boyutu $p n$'dir. $\varphi(h)(e_i)$'nin $E_{lk}$'deki koordinatı, $h(e_i \otimes f_k)$'nin $g_l$'deki koordinatıdır. Demek ki $\varphi(h)$'nin matrisi $p n \times m$ boyutludur ve $\varphi$, $H$'nin $p m n$ elemanının her birini bir yere taşır. Bu, birebir örten bir fonksiyondur. Doğallık, @thm:mcc-vect-closed ispatındaki hesaptır.
:::

::: solution exr:mcc-prove-set-ccc
$\operatorname{ev}(\hat{f}(x), a) = \hat{f}(x)(a) = f(x, a)$ olur, dolayısıyla @eq:mcc-transpose geçerlidir. $g \colon X \to B^A$, $\operatorname{ev} \circ (g \times 1_A) = f$'yi sağlıyorsa, bütün $a$'lar için $g(x)(a) = f(x, a)$ olur, dolayısıyla her $x$ için $g(x) = \hat{f}(x)$'tir.
:::

::: solution exr:mcc-prove-presheaf
$y$ funktörü ve bileşke, $G^F$'yi bir ön demet yapar. $u \colon c' \to c$ için $\theta$'nın doğallığı $(1_c, s)$'yi $(u, F(u) s)$'ye gönderir, dolayısıyla $G(u)(\theta_c(1_c, s)) = \theta_{c'}(u, F(u) s) = \operatorname{ev}_{c'}(G^F(u)(\theta), F(u) s)$ olur ve $\operatorname{ev}$ doğaldır. Yoneda lemması gereğince $\widetilde{X(u) x} = \tilde{x} \circ y(u)$'dur, bu da $\hat{h}$'yi doğal yapar; $\check{g}$ de bir bileşke olarak doğaldır. O zaman $\check{\hat{h}}_c(x, s) = h_c(\tilde{x}_c(1_c), s) = h_c(x, s)$ olur. Öteki sırada, $v \colon d \to c$ noktasında, $g$'nin doğallığı gereğince şu olur:
$$ \hat{\check{g}}_c(x)_d(v, s) = g_d(X(v) x)_d(1_d, s) = g_c(x)_d(v, s) , $$
$0 \to 1$ kategorisi için $y(1)$ ön demeti son nesnedir ve $y(0)(1) = \varnothing$'dir. Demek ki $G^F(1)$, $F \Rightarrow G$ doğal dönüşümlerinin kümesidir, $G^F(0)$, $F(0) \to G(0)$ fonksiyonlarının kümesidir ve kısıtlama $\theta$'yı $\theta_0$'a gönderir.
:::

::: solution exr:mcc-prove-monads
$\theta$'nın kendisiyle tensör çarpımı yatay bileşkedir: $(\theta \ast \theta)_X = T'(\theta_X) \circ \theta_{T(X)}$ (@def:fnt-horizontal). Demek ki $\theta \circ \mu = \mu' \circ (\theta \otimes \theta)$ ve $\theta \circ \eta = \eta'$ koşulları her $X$'te ifade edildiği gibi okunur. Bir $k \colon M \to N$ homomorfizması için $\theta_X(m, x) = (k(m), x)$ olsun. Birinci koşulun iki tarafı da $(m, (n, x))$'i $(k(m) k(n), x) = (k(m n), x)$'e gönderir ve $\theta_X(e, x) = (k(e), x) = (e', x)$ olur.
:::

::: solution exr:mcc-prove-distributive
Eşlenikliği, $A + B$'nin evrensel özelliğini ve yeniden eşlenikliği kullanın:
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A + B, X^C) \cong \mathcal{C}(A, X^C) \times \mathcal{C}(B, X^C) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) . $$
Son küme $\mathcal{C}((A \times C) + (B \times C), X)$'tir. @eq:adj-natural gereğince $\hat{h} \circ i_1$'in devriği $h \circ (i_1 \times 1_C)$'dir. Demek ki bileşke, $d$ önermedeki morfizma olmak üzere, $h$'yi $h \circ d$'ye gönderir. $d$ ile bileşke almakla verilen doğal bir birebir örten fonksiyon, @cor:yon-iso sonucunun duali gereğince $d$'yi bir izomorfizma yapar. $0$ için $\mathcal{C}(0 \times C, X) \cong \mathcal{C}(0, X^C)$'nin tek bir elemanı vardır.
:::

::: solution exr:mcc-coherence
$n$ değişkenli bir $W$ kelimesi için $N(W)$, $W$'nin $P \otimes Q$ çarpanları üzerinden, $P$'deki değişken sayılarının toplamı olsun. Bir $(A \otimes B) \otimes C \to A \otimes (B \otimes C)$ adımı, $N$'yi $A$'daki değişken sayısı kadar küçültür. Sağdan parantezli $R$ kelimesi en küçük değer olan $n - 1$'i alır ve bu değeri alan tek kelimedir. Demek ki adımlardan oluşan her yol, en çok $N(W) - n + 1$ adımdan sonra $R$'de biter.

$N(W)$ üzerinde tümevarım kullanın. İki yol $s_1 \colon W \to W_1$ ve $s_2 \colon W \to W_2$ adımlarıyla başlasın. $s_1$ ve $s_2$ ayrık çarpanlar üzerinde etki ediyorsa her birini ötekinden sonra uygulayın; $\otimes$ bir funktör olduğu için iki kare de değişmelidir. Bir adım, ötekinin bütün olarak taşıdığı bir çarpanın içinde etki ediyorsa kareyi $\alpha$'nın doğallığı verir. Aksi durumda iki adım bir $((A \otimes B) \otimes C) \otimes D$ çarpanı üzerinde örtüşür ve beşgen iki yolu kapatır. Bütün durumlarda, $W_1$'den ve $W_2$'den kendisine değişmeli bir diyagram oluşturan yollar giden bir $V$ kelimesi vardır. Tümevarımla $W_1$'den $R$'ye giden bütün yollar uyuşur; $W_2$'den ve $V$'den gidenler de öyledir. Demek ki verilen iki yol uyuşur.

$c_W \colon W \to R$ bu ortak morfizma olsun. Her $s \colon W \to W'$ adımı için $c_{W'} \circ s = c_W$ olur. Demek ki bir $W \to W'$ biçimsel morfizması, yani adımların ve terslerinin bir bileşkesi, $c_{W'}^{-1} \circ c_W$'ye eşittir.
:::

::: solution exr:mcc-lambek-scott
$x : A \vdash t : B$ ile $y : B \vdash s : C$'nin bileşkesini yerine koymayla, $s[t / y]$ olarak alın; birim, değişkendir. Yerine koyma birleşmelidir, dolayısıyla $\mathcal{T}$ bir kategoridir. $1$ tipi, $1$ tipindeki her terimin $\langle\rangle$ olduğu kuralı gereğince son nesnedir. $A \times B$ çarpımının izdüşümleri $\operatorname{fst} x$ ve $\operatorname{snd} x$'tir; ikili kurma, $\operatorname{fst}$ ve $\operatorname{snd}$ kuralları gereğince vardır ve $\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$ gereğince tektir. Değerlendirme $z : (A \to B) \times A \vdash (\operatorname{fst} z) (\operatorname{snd} z) : B$'dir. $z : X \times A \vdash t : B$'nin devriği $\lambda a. t[\langle x, a \rangle / z]$'dir. $\beta$ kuralı @eq:mcc-transpose eşitliğini, $\eta$ kuralı tekliği verir.

Yorum, @sec:mcc-lambda kısmındaki yerine koyma kuralı gereğince bir funktördür ve @prop:mcc-beta-eta gereğince eşitliklere uyar. $\Phi \colon \mathcal{T} \to \mathcal{C}$ yapıyı korusun ve temel tiplerde $[-]$ ile uyuşsun. O zaman bütün tiplerde uyuşur. Her terim değişkenlerden ikililerle, izdüşümlerle, uygulamalarla ve soyutlamalarla kurulur; @eq:mcc-interpretation bunları $\pi_i$, $\langle -, - \rangle$, $\operatorname{ev}$ ve devriklerle yazar. $\Phi$ bunların hepsini korur, dolayısıyla $t$ üzerinde tümevarımla $\Phi(t) = [t]$'dir.
:::

::: solution exr:mcc-compute
Rasyonel aritmetik kesindir, dolayısıyla kontrollerde yuvarlama hatası yoktur. `Assoc`, @fig:mcc-pentagon içindeki gibi, bütün dereceli uzaylarda birim matrisler verir. Kronecker çarpımı birleşmelidir, dolayısıyla doğallığın iki tarafı da $a \otimes b \otimes c$'ye eşittir. `Natural`, @sec:mcc-opening kısmının öngördüğü gibi, bütün rastgele seçimler için doğru döndürür. `Pentagon`, @sec:mcc-monoidal gereğince, `Hexagons` da @prop:mcc-graded-symmetric gereğince doğru döndürür. En çok $3$ elemanlı kümeler için `AllMaps`, $|Z|^{|X| |Y|}$ fonksiyon listeler ve `Curry` bunları $(|Z|^{|Y|})^{|X|}$ tane $X \to Z^Y$ fonksiyonuna birebir örten olarak gönderir. $|X| = |Y| = |Z| = 3$ için iki sayı da $3^9 = 19683$'tür.
:::

::: solution exr:mcc-lean
Bir eşlenikliğin birebir örten fonksiyonu `homEquiv`'dir:

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) :=
  (ihom.adjunction A).homEquiv X Y
```

`ihom.adjunction A`'nın kobirimi, $A \otimes [A, Y]$'den $Y$'ye giden `ihom.ev A`'dır.
:::

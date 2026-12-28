---
title: Çözümler
source: content/F14-monoidal-categories/11-tannakian-categories/solutions.md
source_hash: "1d4ba8cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tnag-opening
1. $\Delta(b) = a \otimes b + b \otimes d$'dir, dolayısıyla toplam $S(a) b + S(b) d = db - bd = 0 = \varepsilon(b)$ olur.
2. Altı tane vardır: $\mathbb{F}_2$ üzerinde determinantı 1 olan bir matris tersinir bir matristir ve bunlardan $3 \cdot 2$ tane vardır. $e^2 = 0$ olduğundan $1 + eN$'nin determinantı $1 + e \operatorname{tr}(N)$'dir. Demek ki koşul $\operatorname{tr}(N) = 0$'dır.
3. $t = 1$ ve $t = -1$. $t = -1$'in ailesi, $V_n$ üzerinde $(-1)^n$'dir.
:::

::: answer chk:tnag-group-schemes
1. Bu, $t \mapsto t^2$'dir. Cebir dönüşümünün görüntüsü $K[x^2, x^{-2}]$'dir ve $x$'i içermez. Demek ki bir kapalı gömme değildir.
2. $\varphi \colon \mathcal{O}(G') \to \mathcal{O}(G)$, $f$'nin dönüşümü olsun. Bir $g$ noktası ancak ve ancak $g \circ \varphi = \eta \circ \varepsilon'$ ise, yani $g$, $\varphi(\ker \varepsilon')$ üzerinde $0$ ise çekirdektedir. Demek ki çekirdek, $\mathcal{O}(G)$'nin bu kümenin idealine göre bölümüyle temsil edilir. $\mathcal{O}(G)$'nin bir bölümüyle temsil edilen bir alt grup funktörü bir kapalı alt gruptur.
3. Ancak ve ancak $K$, 1'in $n$ tane farklı $n$. dereceden kökünü içeriyorsa. O zaman $x^n - 1$ farklı doğrusal çarpanların bir çarpımıdır, $\mathcal{O}(\mu_n) \cong K^n$ olur ve $K$ üzerindeki $n$ nokta devirli bir grup oluşturur. Tersine sabit grubun $K$ üzerinde $n$ noktası vardır.
:::

::: answer chk:tnag-representations
1. Evet. $x^2$ ve $x^{-3}$ katsayıları ve onların tersleri $x = (x^2)^2 x^{-3}$'ü üretir. $e_2$ olmadan yalnızca $K[x^2, x^{-2}]$ elde ederiz ve temsil sadık değildir.
2. $\mathcal{O}(G)$'dedir. Bu nokta $1_A$'dır, yani $\mathcal{O}(G)$'nin birim dönüşümüdür.
:::

::: answer chk:tnag-coalgebra
1. $P \subseteq K^2$ için $K^2$'nin birim dönüşümü ancak $P = K^2$ ise $\omega(P) = P \otimes K^2$'nin içindedir. Demek ki $P_K = K^2$ ve $A_K = M_2(K)$'dir. $\langle K \rangle$ bütün kategori olduğundan $B$, $\Delta(c_{ij}) = \sum_k c_{ik} \otimes c_{kj}$ ile, $M_2(K)$'nin duali olan 4 boyutlu kocebirdir.
2. Her derece için grup benzeri bir taban elemanıyla, bir kocebir olarak $K[\mathbb{Z}]$ grup cebiri.
:::

::: answer chk:tnag-main-theorem
1. $d_i d_j = \binom{i + j}{i} d_{i + j}$'den $d_1^p = p! \, d_p = 0$ elde ederiz. Ama $d_1 \neq 0$'dır ve $\mathcal{O}(\mathbb{G}_a) = K[x]$'in 0 dışında nilpotent elemanı yoktur.
2. Yalnızca adım 4. Dualler olmadan bir monoidal aile tersinir olmayabilir ve $B$ bir değişmeli bicebirdir. İspattan önce, $\omega$'nın değerlerinin sonlu boyutlu olduğunu da dualler verir; @thm:tnag-coalgebra buna ihtiyaç duyar.
:::

::: answer chk:tnag-dictionary
1. $\varphi$ dönüşümü $\varepsilon \colon \mathcal{O}(G) \to K$'dir. Örtendir, dolayısıyla $f$ bir kapalı gömmedir ve madde 2 gereğince her vektör uzayı bir temsilin uzayının bir alt bölümüdür. Yalnızca $\mathcal{O}(G) = K$, yani $G = 1$ ise birebirdir. Bütün öbür $G$'ler için madde 3 gereğince, alt temsil olmayan bir alt uzayı bulunan bir temsil vardır.
2. 6 ile aralarında asal olan $n$'ler için. Katsayı $x^n$'dir ve $x^n$ ile $x^{-n}$, ancak ve ancak $n$, $\mathbb{Z}/6$'yı üretiyorsa $K[\mathbb{Z}/6]$'yı üretir.
:::

::: answer chk:tnag-examples
1. $T_s = 3$, $T_u = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ ve $\log T_u = \begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$.
2. $M_i = M^i / i!$ içinde ve $\exp$ ile $\log$ serilerinde; bunlarda bütün pozitif tam sayılara bölme yapılır. Karakteristik $p$'de $T^{p^k} = 1 + (T - 1)^{p^k}$ olur ve $p^k \geq \dim V$ ise bu $1$'dir.
3. $D(\mathbb{Z}/2) = \mu_2$ grubu. Karakteristiği 2 olan her cisim üzerinde bir noktası vardır ve cebirinin boyutu 2'dir.
:::

::: answer chk:tnag-tannakian
1. $V^n$ üzerinde $i$ ve $J$ dönüşümleri $i^2 = J^2 = -1$ ve $iJ = -Ji$ eşitliklerini sağlar. Demek ki $V^n$, $\mathbb{H}$ üzerinde bir vektör uzayıdır, gerçek boyutu 4'ün bir katıdır ve karmaşık boyutu çift sayıdır.
2. $0$'dır, çünkü $\mathbb{C}$ üzerindeki lif funktörü $\Lambda^3 \mathbb{C}^2 = 0$ verir ve bu funktör sadıktır.
3. $\dim L = -1$'dir, çünkü $L \otimes L^*$ üzerindeki simetri $-1$'dir. Bir lif funktörü $\dim L$'yi bir uzayın boyutuna gönderir; bu ise karakteristik 0'da $-1$ değildir.
:::

## Alıştırmalar

::: solution exr:tnag-product
Çarpım grubu için $x$ ilkel, $y$ grup benzeridir: $\Delta(x) = x \otimes 1 + 1 \otimes x$, $\Delta(y) = y \otimes y$, $\varepsilon(x) = 0$, $\varepsilon(y) = 1$, $S(x) = -x$, $S(y) = y^{-1}$. İkinci işlem için $x(gh) = x(g) + y(g) x(h)$ olur. Demek ki $\Delta(x) = x \otimes 1 + y \otimes x$'tir, $\Delta(y)$ ve $\varepsilon$ ise önceki gibidir. $(r, t)$'nin tersi $(-t^{-1} r, t^{-1})$'dir, dolayısıyla $S(x) = -y^{-1} x$ ve $S(y) = y^{-1}$ olur.
:::

::: solution exr:tnag-gm-gm
@thm:tnag-hopf gereğince bir homomorfizma, bir $\varphi \colon K[x, x^{-1}] \to K[x, x^{-1}]$ Hopf cebiri homomorfizmasıdır. Onu, grup benzeri olan $\varphi(x)$ belirler. @prop:hpfm-grouplike gereğince $K[\mathbb{Z}]$ grup cebirinin grup benzeri elemanları $x^n$'lerdir. Bunların her biri tersinirdir ve bir Hopf cebiri homomorfizması verir. Demek ki homomorfizmalar $t \mapsto t^n$'lerdir ve farklı $n$'ler farklı dönüşümler verir. $\varphi$'nin görüntüsü $K[x^n, x^{-n}]$'dir. Bu, yalnızca $n = 1$ ve $n = -1$ için bütün cebirdir.
:::

::: solution exr:tnag-mu-real
$\mathbb{R}$ üzerinde noktalar $r^n = 1$ olan gerçek $r$'lerdir: $n$ tek sayı ise yalnızca $1$, $n$ çift sayı ise $1$ ve $-1$. $\mathbb{R}[e]$ üzerinde $(a + be)^n = a^n + n a^{n - 1} b e$ olur. Bu, ancak ve ancak $a^n = 1$ ve $n a^{n - 1} b = 0$ ise $1$'dir. $a \neq 0$ olduğundan bu $b = 0$ verir. Demek ki, $\mathbb{F}_3[e]$ üzerindeki $\mu_3$'ün tersine, yeni nokta yoktur.
:::

::: solution exr:tnag-ga-gm
Grup benzeri bir $f$ elemanı $S(f) f = \varepsilon(f) = 1$ eşitliğini sağlar, dolayısıyla $K[x]$'in bir tersinir elemanıdır. $K[x]$'in tersinir elemanları sıfırdan farklı sabitlerdir ve $\varepsilon(f) = 1$, $f = 1$ verir. Bir $\mathbb{G}_a \to \mathbb{G}_m$ homomorfizması, $x \in K[x, x^{-1}]$'in grup benzeri olan görüntüsüyle verilir. Demek ki yalnızca aşikâr homomorfizma vardır.
:::

::: solution exr:tnag-mu-reps
$\rho(v) = \sum_i E_i(v) \otimes x^i$ ve $\Delta(x^i) = x^i \otimes x^i$'dir. $(\rho \otimes 1) \rho = (1 \otimes \Delta) \rho$ yasası $\sum_{i, j} E_j E_i (v) \otimes x^j \otimes x^i = \sum_i E_i(v) \otimes x^i \otimes x^i$ demektir. Demek ki $E_i E_i = E_i$ ve $j \neq i$ için $E_j E_i = 0$ olur. $(1 \otimes \varepsilon) \rho = 1$ yasası $\sum_i E_i = 1$ demektir. Demek ki $V$, $E_i(V)$ uzaylarının direkt toplamıdır. $\mathcal{O}(\mu_n)$'nin $x^i$ tabanı her cisim üzerinde vardır ve katsayıları bu tabanda karşılaştırırız. Bir birim kök, yalnızca $E_i$'ler $K$ üzerindeki noktaların etkisinden elde edilmek istenirse gereklidir.
:::

::: solution exr:tnag-ga-ga
Bir homomorfizma, $x$'in görüntüsü olan bir $f \in K[x]$ ilkel elemanıyla verilir. Demek ki $f(x + y) = f(x) + f(y)$ olan $f = \sum_n a_n x^n$'leri arıyoruz. $0 < i < n$ için $x^i y^{n - i}$'nin katsayısı $\binom{n}{i} a_n = 0$ verir, $x = y = 0$ ise $a_0 = 0$ verir.

Karakteristik 0'da bütün $n \geq 2$ için $a_n = 0$ elde ederiz. Demek ki homomorfizmalar, $c \in K$ olmak üzere $r \mapsto cr$'dir. Karakteristik $p$'de, $m$ ile $p$ aralarında asal olmak üzere $n = p^k m$ olsun. $m > 1$ ise $(x + y)^n = (x^{p^k} + y^{p^k})^m$'nin, katsayısı $0$ olmayan $m \, x^{p^k} y^{n - p^k}$ terimi vardır. Demek ki $a_n = 0$ olur. $n = p^k$ için $x^n$ elemanı ilkeldir. Demek ki homomorfizmalar, sonlu sayıda $c_k \in K$ ile $r \mapsto \sum_k c_k r^{p^k}$'dir.
:::

::: solution exr:tnag-alpha-reps
$\rho(v) = \sum_{i = 0}^{p - 1} M_i(v) \otimes x^i$ yazın. @eq:tnag-additive-comodule için olduğu gibi $M_0 = 1$ elde ederiz ve $x^p = 0$ olmak üzere, $i, j < p$ için $x^i \otimes x^j$'nin katsayılarını karşılaştırırız. Demek ki $i + j < p$ için $M_i M_j = \binom{i + j}{i} M_{i + j}$ ve $i + j \geq p$ için $M_i M_j = 0$ olur. $i < p$ olan $i!$ sayıları tersinirdir, dolayısıyla $N = M_1$ için $M_i = N^i / i!$ olur. O zaman $N^p = (p - 1)! \, M_1 M_{p - 1} = 0$'dır. Tersine $N^p = 0$ ve $M_i = N^i / i!$ olsun. Birinci eşitlikler binom katsayılarının özdeşlikleri olarak geçerlidir ve $i + j \geq p$ için çarpım $N^p$'yi içerir. Karakteristik 0'da $\mathbb{G}_a$ grubu, @thm:tnag-integers ispatının adım 1'i gereğince nilpotent dönüşümleri verir.
:::

::: solution exr:tnag-filtered
$V = (K, 0)$ ve $W = (K, K)$ olsun ve $f \colon V \to W$, $K$'nin birim dönüşümü olsun. Bu bir morfizmadır. $f h = 0$ ise doğrusal dönüşüm olarak $h = 0$ olur, dolayısıyla $f$ bir monomorfizmadır ve aynı biçimde bir epimorfizmadır. Ama $f$ bir izomorfizma değildir, çünkü $K$'nin birim dönüşümü $K$'yi $0$'a göndermez. Bir Abel kategorisinde hem monomorfizma hem epimorfizma olan her morfizma bir izomorfizmadır. Demek ki kategori bir Abel kategorisi değildir. Teorem bir Abel kategorisi ister, dolayısıyla burada hiçbir şey söylemez.
:::

::: solution exr:tnag-finite-order
$f^m = 1$ olsun. $x^m - 1$ polinomunun $K$ içinde $m$ tane farklı kökü vardır, dolayısıyla $V$, üzerlerinde $f$'nin bir $\zeta$ birim kökü olduğu uzayların direkt toplamıdır. $\Gamma \subset K^\times$ bütün birim köklerin grubu olsun. Demek ki $V$, $\Gamma$-dereceli bir uzaydır. Tersine, sonlu boyutlu $\Gamma$-dereceli bir uzay, mertebesi sonlu bir $f$ verir. Morfizmalar ve tensör çarpımları uyuşur, çünkü $f \otimes f'$, $V_\zeta \otimes W_{\zeta'}$ üzerinde $\zeta \zeta'$'dür. @prop:tnag-graded gereğince grup $D(\Gamma)$'dır. Cebirsel değildir, çünkü $\Gamma$ sonlu üreteçli değildir: sonlu sayıda birim kök sonlu bir grup üretir, $\Gamma$ ise sonsuzdur.
:::

::: solution exr:tnag-gm-generators
@prop:tnag-algebraic gereğince bu, ancak ve ancak $x^{n_i}$ katsayıları ve onların tersleri $K[x, x^{-1}]$'i üretiyorsa geçerlidir. Bunlar, $\mathbb{Z}$'nin $n_i$'lerin ürettiği alt grubunun grup cebirini üretir. Demek ki koşul, bu alt grubun $\mathbb{Z}$ olması, yani $n_i$'lerin en büyük ortak böleninin 1 olmasıdır.
:::

::: solution exr:tnag-lean
`liftMulEquiv` denkliği, $\mathbb{Z}$ çarpmayla yazılmak üzere, $\mathbb{Z} \to R$ monoid homomorfizmalarına gider. Böyle bir homomorfizmanın değerleri tersinir elemanlardır ve homomorfizma bir tek tersinir elemanla verilir.

```lean
import Mathlib.RingTheory.Bialgebra.MonoidAlgebra
import Mathlib.Algebra.Polynomial.Laurent

open LaurentPolynomial

noncomputable example {K R : Type*} [Field K] [CommRing R] [Algebra K R] :
    WithConv (K[T;T⁻¹] →ₐ[K] R) ≃* Rˣ :=
  (AddMonoidAlgebra.liftMulEquiv K R ℤ).symm.trans
    { toFun := fun f => (zpowersHom Rˣ).symm f.toHomUnits
      invFun := fun u => (Units.coeHom R).comp (zpowersHom Rˣ u)
      left_inv := fun f => by ext; simp
      right_inv := fun u => by ext; simp
      map_mul' := fun f g => by ext; simp }
```
:::

::: solution exr:tnag-dimension-two
$H$ böyle bir cebir olsun ve $x$, $\ker \varepsilon$'u gersin; böylece $1, x$ bir tabandır. $\ker \varepsilon$ bir ideal olduğundan, $a \in K$ olmak üzere $x^2 = ax$ olur. Kobirim yasaları, $b \in K$ olmak üzere, $\Delta(x) = x \otimes 1 + 1 \otimes x + b \, x \otimes x$ verir. Bu, kobirleşme yasasını sağlar: $b \neq 0$ ise her iki yan $b^{-1} \bigl( (1 + bx) \otimes (1 + bx) \otimes (1 + bx) - 1 \bigr)$'dir, $b = 0$ ise $x$ ilkeldir.

*$a$ ve $b$ üzerindeki koşul.* Karakteristik 2'de toplamların kareleri karelerin toplamlarıdır. Demek ki $\Delta(x)^2 = a (x \otimes 1 + 1 \otimes x) + a^2 b^2 \, x \otimes x$ ve $\Delta(ax) = a (x \otimes 1 + 1 \otimes x) + ab \, x \otimes x$ olur. Buna göre $a^2 b^2 = ab$'dir ve $ab$, $0$ ya da $1$'dir. $\varepsilon \circ S = \varepsilon$ olduğundan antipot için $S(x) = cx$'tir. $S * 1_H = \eta \circ \varepsilon$ yasası $x$'te $cx + x + abc \, x = 0$, yani $c (1 + ab) = 1$ der. Demek ki $ab = 1$ olanaksızdır ve $ab = 0$'dır. Tersine $ab = 0$ için $c = 1$ alır ve bir Hopf cebiri elde ederiz.

*Üç durum.* $t \in K^\times$ olmak üzere $y = tx$ elemanı $y^2 = (ta) y$ ve $\Delta(y) = y \otimes 1 + 1 \otimes y + (b / t) \, y \otimes y$ eşitliklerini sağlar. Demek ki üç durumdan birine ulaşabiliriz.

- $a = 1$, $b = 0$: $x$ ilkel olmak üzere $H = K[x]/(x^2 - x)$. $K$ üzerindeki noktalar, toplamayla, $0$ ve $1$'dir ve $H \cong K \times K$ olur. Bu, $\mathbb{Z}/2$ sabit grubudur.
- $a = 0$, $b = 1$: $g = 1 + x$ ile $\Delta(g) = g \otimes g$ ve $g^2 = 1 + x^2 = 1$ elde ederiz. Bu, $\mu_2$'dir.
- $a = b = 0$: bu, $\alpha_2$'dir.

Bunlar izomorf değildir. Birinci cebirin 0 dışında nilpotent elemanı yoktur, öbür ikisinde ise $x^2 = 0$'dır. $\mu_2$'nin Hopf cebirinin grup benzeri $g \neq 1$ elemanı vardır. $\alpha_2$'ninkinde bir $1 + tx$ elemanı yalnızca $t^2 \, x \otimes x = 0$ ise grup benzeridir, dolayısıyla $t = 0$'dır.
:::

::: solution exr:tnag-integers-real
$\omega$, $\mathbb{Z}$'nin gerçek temsilleri üzerindeki unutkan funktör, $\omega_{\mathbb{C}}$ de karmaşık $W$ temsilleri üzerindeki unutkan funktör olsun. $W$ temsilinin altında yatan bir gerçek temsil vardır, dolayısıyla $\theta \in G(\mathbb{R})$ gerçek doğrusal bir $\theta_W$ dönüşümü verir. $i$ ile çarpma, gerçek temsillerin bir morfizmasıdır. Demek ki $\theta_W$ karmaşık doğrusaldır. $\theta_W$ ailesi doğaldır. $\mathbb{C}$ üzerindeki tensör çarpımını korur, çünkü $W \otimes_{\mathbb{C}} W'$, $W \otimes_{\mathbb{R}} W'$'nün bir alt temsile göre bölümüdür. $\mathbb{C} = \mathbb{R} \oplus \mathbb{R}$ birimi üzerinde birim dönüşümdür. $\mathbb{C}$ üzerinde @thm:tnag-integers gereğince bu, $r \in \mathbb{C}$ ve $\chi \colon \mathbb{C}^\times \to \mathbb{C}^\times$ olan bir $(r, \chi)$ ikilisinin etkisidir.

*Koşul.* $\overline{W}$, $z * w = \bar{z} w$ çarpımıyla $W$ uzayı olsun. Altında yatan gerçek temsil aynıdır, dolayısıyla $\theta_{\overline{W}} = \theta_W$ olur. $T = \lambda$ olan $W = \mathbb{C}$ için $T$'nin $\overline{W}$ içindeki özdeğeri $\bar{\lambda}$'dır. Demek ki $\theta_{\overline{W}}$, $\overline{W}$ içinde $\chi(\bar{\lambda})$ ile çarpmadır; bu da $W$ içinde $\overline{\chi(\bar{\lambda})}$ ile çarpmadır. Buna göre $\chi(\lambda) = \overline{\chi(\bar{\lambda})}$ olur. $W = \mathbb{C}^2$ üzerindeki $T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ için $M = \log T$ dönüşümü $\overline{W}$ üzerinde aynıdır ve $\exp(rM) = \exp(\bar{r} M)$, $r = \bar{r}$ verir.

*Karşıtı.* $r$ gerçek olsun ve $\chi$ koşulu sağlasın. Bir $V$ gerçek temsili için $\theta$, $(r, \chi)$'nin $W = V \otimes_{\mathbb{R}} \mathbb{C}$ üzerindeki etkisi olsun. $W$'nin $\kappa$ karmaşık eşlenik alması $T$ ile değişmelidir, dolayısıyla $W_\lambda$'yı $W_{\bar{\lambda}}$'ya gönderir ve $M$ ile değişmelidir. Koşul gereğince $\theta$ ile değişmelidir. Demek ki $\theta$, $V$'nin gerçek doğrusal bir $\theta_V$ dönüşümünden gelir. Bu dönüşümler doğaldır ve tensör çarpımlarını korur, çünkü bu, $\mathbb{C}$'ye genişletmeden sonra geçerlidir. Demek ki $G(\mathbb{R})$'nin bir noktasını elde ederiz.

İki kuruluş birbirinin tersidir. $G(\mathbb{R})$'nin bir $\theta$ noktası, $V \otimes \mathbb{C} = V \oplus iV$ gerçek temsili üzerinde $\theta_V \otimes 1$ olarak etki eder. $(r, \chi)$ ile başlarsak karmaşık bir $W$ üzerindeki aile yine $(r, \chi)$'nin etkisidir: $w \otimes z \mapsto zw$ olan $W \otimes_{\mathbb{R}} \mathbb{C} \to W$ dönüşümü karmaşık temsillerin bir morfizmasıdır. Her iki kuruluş da çarpımları korur.
:::

::: solution exr:tnag-base-change
$\iota$ morfizması karmaşık doğrusaldır, dereceleri korur ve $J$ ile değişmelidir. $V'$ ve $V''$, $V$'nin, üzerlerinde $\iota$'nın $i$ ve $-i$ olduğu alt uzayları olsun. O zaman dereceli uzaylar olarak $V = V' \oplus V''$ olur. $v \in V'$ için $\iota(Jv) = J(\iota v) = J(iv) = -i \, Jv$ olur. Demek ki $J$, $V'$'nü $V''$'ne ve aynı biçimde $V''$'nü $V'$'ne gönderir. $J$ birebir örten olduğundan $J \colon V' \to V''$ birebir örtendir.

*$V \mapsto V'$ funktörü bir denkliktir.* Bir $h$ morfizması $\iota$ ile değişmelidir, dolayısıyla $h' \colon V' \to W'$ ve $h'' \colon V'' \to W''$ dönüşümlerinden oluşan bir ikilidir. $J$ ile ancak ve ancak $h'' = J h' J^{-1}$ ise değişmelidir. $h''$ için bu formül her $h'$ için karmaşık doğrusal bir dönüşüm verir. $V''$ üzerindeki $J h'' = h' J$ eşitliği bundan çıkar, çünkü her iki tarafta da $J^2 = (-1)^n$'dir. Demek ki funktör tam sadıktır. Dereceli bir $U$ uzayı için $\overline{U}$, $z * u = \bar{z} u$ çarpımıyla $U$ uzayı olsun. $V = U \oplus \overline{U}$ alın; $U$ üzerinde $\iota = i$, $\overline{U}$ üzerinde $-i$, $n$ derecesinde de $J(u, u') = ((-1)^n u', u)$ olsun. Bu $J$ eşlenik doğrusaldır ve $J^2 = (-1)^n$ olur. Demek ki $V$, $V' = U$ olan bir nesnedir.

*$X \oplus X$ nesnesi.* $(-y, x) = (ix, iy)$ olan bir $(x, y)$ vektörü $(x, -ix)$'tir. Demek ki $V'$, 1 derecesinde bir karmaşık düzlemdir. Endomorfizmaları $M_2(\mathbb{C})$ matris cebiridir. Bunlar, $X \oplus X$'in $\iota$ ile değişmeli olan endomorfizmaları, yani $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C}$'dir. $\mathbb{C}$'ye genişletmeden sonra düzlem, 1 dereceli iki doğrunun toplamıdır ve lif funktörünün eksik olmasının nedeni ortadan kalkmıştır.
:::

::: solution exr:tnag-unipotent
*2'den 1'e.* $V \neq 0$ sonlu boyutlu ve $V_r = \{ v : \rho(v) \in V \otimes C_r \}$ olsun. $C_r$'ler artar ve birleşimleri $A$'dır, dolayısıyla büyük $r$'ler için $V_r = V$ olur. $r$, $V_r \neq 0$ olan en küçük sayı olsun. $r \geq 1$ olduğunu varsayalım ve $v \in V_r$ olsun. $\pi \colon A \to A / C_{r - 1}$ izdüşüm olsun. $\Delta(C_r) \subseteq \sum_i C_i \otimes C_{r - i}$ içinde, $i \geq 1$ olan terimler $1 \otimes \pi$ altında $0$'a gider. Demek ki
$$ (\rho \otimes \pi) \rho(v) = (1 \otimes 1 \otimes \pi)(1 \otimes \Delta) \rho(v) \in V \otimes C_0 \otimes A / C_{r - 1} . $$
$a_k$'ler doğrusal bağımsız olmak üzere $(1 \otimes \pi) \rho(v) = \sum_k v_k \otimes a_k$ yazın. O zaman $\rho(v_k) \in V \otimes C_0$ olur, dolayısıyla $v_k \in V_0 = 0$'dır. Buna göre $(1 \otimes \pi) \rho(v) = 0$ ve $v \in V_{r - 1} = 0$ olur. Bu bir çelişkidir, dolayısıyla $V_0 \neq 0$'dır. $v \in V_0$ için $\rho(v) = w \otimes 1$ olur ve kobirim $w = v$ verir.

*1'den 2'ye.* $A^*$ dual uzayı, $(fg)(a) = \sum f(a_1) g(a_2)$ ile bir cebirdir ve her komodül üzerinde $f v = \sum v_0 f(v_1)$ ile etki eder. $1 \in A$ grup benzeri olduğundan $f \mapsto f(1)$ bir $A^* \to K$ cebir homomorfizmasıdır. $I$ bunun çekirdeği, yani bir ideal ve $I^0 = A^*$ olsun. Şunu tanımlayın:
$$ C_r = \{ a \in A : f(a) = 0 \text{, şunların her biri için: } f \in I^{r + 1} \} . $$
O zaman $C_0 = K$ ve $C_r \subseteq C_{r + 1}$ olur.

Birleşim $A$'dır. $a \in A$ olsun ve $U \subseteq A$, $a$'yı içeren sonlu boyutlu bir alt komodül olsun. $U$ ve bölümleri için madde 1 gereğince, alt komodüllerin öyle bir $0 = U_0 \subset U_1 \subset \dots \subset U_n = U$ zinciri vardır ki her $U_k / U_{k - 1}$, $\rho(v) = v \otimes 1$ olan bir doğrudur. Böyle bir doğru üzerinde $f$, $f(1)$ olarak etki eder. Demek ki $I U_k \subseteq U_{k - 1}$ ve $I^n U = 0$ olur. $f \in I^n$ için bu $\sum a_1 f(a_2) = 0$ verir. $\varepsilon$'u uygular ve $f(a) = 0$ elde ederiz. Demek ki $a \in C_{n - 1}$ olur.

Koçarpım. $a \in C_r$ olsun. @thm:rphf-finiteness gereğince $a$ ve $1$, sonlu boyutlu bir $D$ alt kocebirinin içindedir. $A^* \to D^*$ kısıtlaması örten bir cebir homomorfizmasıdır. $I$'yı $I_D = \{ f \in D^* : f(1) = 0 \}$'ın üzerine gönderir, çünkü $D$ üzerindeki bir form $A$'ya genişler. Demek ki $I^k$'yi $I_D^k$'nin üzerine gönderir ve $D_k = C_k \cap D$, üzerinde $I_D^{k + 1}$'in $0$ olduğu $d \in D$ elemanlarının kümesidir. Sonlu boyutta bu, $D_k$ üzerinde $0$ olan formların tam olarak $I_D^{k + 1}$ olduğunu söyler. $D_{-1} = 0$ alın.

$D$'nin, her $D_k$'nin bir tabanını içeren bir tabanını seçin. Bir $b$ taban vektörünün düzeyi, $b \in D_k$ olan en küçük $k$ ya da $\infty$ olsun. $b^*$ dual taban vektörü, $b$'nin düzeyinden büyük olmayan her $k$ için $D_{k - 1}$ üzerinde $0$'dır. Demek ki bu $k$'ler için $b^* \in I_D^k$ olur. Şimdi $\Delta(a) = \sum t_{bc} \, b \otimes c$ olsun. $b$ ve $c$'nin düzeylerinin toplamı en az $r + 1$ ise, bu düzeylerden büyük olmayan ve $k + l = r + 1$ sağlayan $k$ ve $l$ vardır. O zaman $b^* c^* \in I_D^{r + 1}$ ve $t_{bc} = (b^* c^*)(a) = 0$ olur. Demek ki $\Delta(a)$, düzeylerinin toplamı en çok $r$ olan $b \otimes c$ terimlerinin bir toplamıdır ve $\sum_i C_i \otimes C_{r - i}$'nin içindedir.

*Toplamsal grup.* Karakteristik 0'da $K[x]$ üzerindeki bir $f$ formu, $f_n = f(x^n) / n!$ sayılarının dizisidir ve çarpım $(fg)_n = \sum_i f_i g_{n - i}$'dir. Demek ki $f = \sum_n f_n t^n$ ile $A^* = K[[t]]$ ve $I = (t)$ olur. Buna göre $C_r$, derecesi en çok $r$ olan polinomların uzayıdır.
:::

---
title: Çözümler
source: content/F14-monoidal-categories/10-tannaka-finite-groups/solutions.md
source_hash: "d792849d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tnfg-opening
1. Eleman $K$ üzerinde $3 + 5 = 8$ ile, $L$ üzerinde $3 - 5 = -2$ ile etki eder. Demek ki $(8, -2)$ ikilisidir.
2. Aşikâr olmayan indirgenemez temsili bulunmayan aşikâr grup için ve ailenin $g$'nin etkisi olduğu $\mathbb{Z}/2$ için. Öbür gruplar için $G$'nin bir elemanı değildir. Bir tensör otomorfizması olsaydı, @thm:tnfg-tannaka gereğince, $g^2 = 1$ olan ve aşikâr olmayan bütün indirgenemez $V$'ler üzerinde $-1$ olan merkezî bir $g$ olurdu. O zaman bu $\chi$'ler için $\chi(g) = -\chi(1)$ ve düzenli temsil için $0 = \sum_\chi \chi(1) \chi(g) = 1 - (\lvert G \rvert - 1)$ olur. Buna göre $\lvert G \rvert = 2$'dir.
:::

::: answer chk:tnfg-endomorphisms
1. $\theta_V \otimes \theta_W$ ailesine $(g_1 + g_2) \otimes (g_1 + g_2)$, $\theta_{V \otimes W}$'ye ise $g_1 \otimes g_1 + g_2 \otimes g_2$ karşılık gelir. Bunlar farklıdır, dolayısıyla @eq:tnfg-tensor sağlanmaz.
2. $\dim K[S_3] = 6$'dır. $\mathbb{C}$ üzerinde doğal bir aile; $K$ için bir sayının, $L$ için bir sayının ve $V$ için bir $2 \times 2$ matrisin herhangi bir seçimidir ve $1 + 1 + 4 = 6$'dır.
:::

::: answer chk:tnfg-theorem
1. $\Delta(a) = \sum_g a_g \, g \otimes g$ ve $a \otimes a = \sum_{g, h} a_g a_h \, g \otimes h$'dir. Demek ki $g \neq h$ için $a_g a_h = 0$, ayrıca $a_g^2 = a_g$ ve $\sum_g a_g = 1$ olur. Her $a_g$, $0$ ya da $1$'dir, en çok biri $1$'dir ve toplam gereğince tam olarak biri $1$'dir.
2. $g$'nin $K^G$ üzerindeki etkisidir: $f$ fonksiyonu $x \mapsto f(xg)$'ye gider.
:::

::: answer chk:tnfg-homomorphisms
1. $\eta_V(v) = gv$. Bu bir $V \to f^* V$ temsil dönüşümüdür, çünkü $g(xv) = (g x g^{-1})(gv)$'dir. Bir elemanın etkisi olduğundan doğal ve monoidaldir.
2. $-1$'li doğru üzerinde birim dönüşüm olarak etki eden elemanlar $0$ ve $2$'dir. Demek ki $N = \{0, 2\}$ olur.
:::

::: answer chk:tnfg-recognition
1. İzomorfizma farkıyla $\omega(V) = V \otimes K^2 = \operatorname{Hom}(K^2, V)$'dir. Yoneda lemması gereğince doğal endomorfizmalar $2 \times 2$ matrislerdir, dolayısıyla $\operatorname{End}(\omega) \cong M_2(K)$ olur. Bu funktör güçlü monoidal olamaz: $\omega(K)$ uzayının boyutu 2'dir ve bu uzay $K$ birimine izomorf değildir.
2. Cebirsel kapalı olmayı: Adım 4'te, $eA$'nın bölümünün $K$ olduğu yerde. Karakteristiğin 0 olmasını: Adım 1'de, @lem:tnfg-primitive yoluyla.
:::

::: answer chk:tnfg-fibre-functors
1. $d > 0$ için, çünkü o zaman $d = c^2$'nin bir çözümü vardır. İzomorfizma farkıyla iki tane vardır: $\omega_1$ ve $\omega_{-1}$.
2. $B$'nin değişmeli olması için. $M_2(K)$ matris cebirinin gösterdiği gibi, değişmeli olmayan bir $B \neq 0$ cebirinin $K$'ye bir homomorfizması olmayabilir.
:::

::: answer chk:tnfg-link-compact
1. $\theta$, $t^2 = 1$ olmak üzere, $L_n$ üzerinde $t^n$'dir. Demek ki $t = \pm 1$'dir ve $L_3$ üzerindeki değer $t^3 = t = \pm 1$ olur.
2. $t^n = 1$ olan $t$'lerin grubu; bu yine $\mathbb{Z}/n$'dir. Burada $L_n$, $L_0$ aşikâr doğrusuna izomorftur.
:::

## Alıştırmalar

::: solution exr:tnfg-cyclic-three
$g$ üreteç ve $\zeta = e^{2 \pi i / 3}$ olsun. Her temsil, üzerlerinde $g$'nin $1, \zeta, \zeta^2$ ile etki ettiği $L_0, L_1, L_2$ doğrularının bir toplamıdır. Doğal bir aile bir $(t_0, t_1, t_2)$ sayı üçlüsüdür ve bileşke, bileşen bileşen çarpımdır. Demek ki $\operatorname{End}(\omega) \cong \mathbb{C}^3$ olur. $(1, 0, 0)$ üçlüsü değişmez vektörler üzerine izdüşümdür, yani $\frac{1}{3}(1 + g + g^2)$ elemanıdır. $L_1 \otimes L_1 \cong L_2$ ve $L_1 \otimes L_2 \cong L_0$ gereğince tensör otomorfizmaları, $t^3 = 1$ olan $(1, t, t^2)$ üçlüleridir; hepsi üç tanedir.
:::

::: solution exr:tnfg-klein
İndirgenemez temsiller, iki üretecin işaretlerine göre $K, L, L', L \otimes L'$ olmak üzere dört doğrudur. $\theta$, $L$ üzerinde $b$ ve $L'$ üzerinde $b'$ olsun. O zaman $L \otimes L'$ üzerinde $b b'$ ve $K$ üzerinde $1$'dir. $L \otimes L \cong K$ ve $L' \otimes L' \cong K$ olduğundan $b^2 = b'^2 = 1$ elde ederiz. Bu koşullar yeterlidir, çünkü doğrulardan ikisinin her tensör çarpımı için koşul bunlardan çıkar. Dört $(\pm 1, \pm 1)$ çözümü, dört elemanın etkileridir.
:::

::: solution exr:tnfg-trivial
$f^*$ funktörü $V$'yi, üzerinde $H$'nin aşikâr olarak etki ettiği $V$ uzayına gönderir. Ancak ve ancak $f$ örten ise, yani ancak ve ancak $G = 1$ ise tamdır. Bu, $H$'ye bağlı değildir. Ancak ve ancak $H = 1$ ise her $W$, bir $f^* V$'nin bir bölümüdür: aşikâr bir temsilin bir bölümü aşikârdır ve $K[H]$ yalnızca $H = 1$ için aşikârdır.
:::

::: solution exr:tnfg-modular
1. $K[G] = K[g]/(g^p - 1)$'dir ve karakteristik $p$'de $g^p - 1 = (g - 1)^p$ olur. $g = 1 + x$ ile $\Delta(x) = g \otimes g - 1 \otimes 1 = (1 + x) \otimes (1 + x) - 1 \otimes 1 = x \otimes 1 + 1 \otimes x + x \otimes x$ elde ederiz.
2. $\varepsilon(x) = 0$ olduğundan $\varepsilon(a) = 1$ koşulu $\alpha = 1$ verir. O zaman $\Delta(a) = 1 \otimes 1 + \beta (x \otimes 1 + 1 \otimes x + x \otimes x)$ ve $a \otimes a = 1 \otimes 1 + \beta (x \otimes 1 + 1 \otimes x) + \beta^2 \, x \otimes x$ olur. Demek ki $\beta^2 = \beta$'dır ve $\beta = 0$ ya da $\beta = 1$ olur. Bunlar $a = 1$ ve $a = 1 + x = g$'dir.
:::

::: solution exr:tnfg-not-natural
$\theta_K = 1$'dir ve $\theta_V \otimes \theta_W$, $\dim(V) \dim(W) = \dim(V \otimes W)$ sayısıdır. Demek ki @eq:tnfg-tensor sağlanır. $f(1) = (1, 0)$ olan $f \colon K \to K \oplus K$ dönüşümü için $\theta_{K \oplus K} \circ f$ dönüşümü $2f$, $f \circ \theta_K$ ise $f$'dir. Demek ki @eq:tnfg-natural sağlanmaz.
:::

::: solution exr:tnfg-center
Birim funktörün bir $\theta$ doğal endomorfizması, $\omega$'nın, her $\theta_V$'nin bir temsil dönüşümü olduğu bir doğal endomorfizmasıdır. @thm:tnfg-end gereğince bir $a \in K[G]$'nin etkisidir. $\theta_{K[G]}$ bir temsil dönüşümü ise bütün $g$ için $ga = g \, \theta_{K[G]}(1) = \theta_{K[G]}(g) = ag$ olur, dolayısıyla $a$, $K[G]$'nin merkezindedir. Tersine merkezdeki bir elemanın etkisi $G$ ile değişmelidir. Demek ki doğal endomorfizmalar $K[G]$'nin merkezidir. @thm:tnfg-tannaka gereğince monoidal olanlar merkezdeki grup benzeri elemanlardır ve bunlar $G$ ile değişmeli olan $g \in G$'lerdir.
:::

::: solution exr:tnfg-minus-one
@prop:tnfg-twisted içindeki madde 3 gereğince bu cebir $K[y]/(y^2 + 1)$'dir. $K = \mathbb{Q}$ için bu, $\mathbb{Q}(i)$ cismidir. $K = \mathbb{C}$ için, $y \mapsto (i, -i)$ ile, $\mathbb{C} \times \mathbb{C}$'dir. $\mathbb{C}$ üzerinde $-1 = i^2$'dir, dolayısıyla madde 2 gereğince $\omega_{-1} \cong \omega$ olur. $\mathbb{Q}$ üzerinde $-1$ sayısı bir kare değildir, dolayısıyla ikisi izomorf değildir.
:::

::: solution exr:tnfg-abelianization
Bir doğru bir $G \to \mathbb{C}^\times$ homomorfizmasıdır ve $\otimes$, homomorfizmaları çarpar. İki doğru, ancak ve ancak homomorfizmaları eşit ise izomorftur. Dual doğru terstir. Demek ki sınıflar $\operatorname{Hom}(G, \mathbb{C}^\times)$ grubunu oluşturur ve bu, sonlu $A = G/[G, G]$ Abel grubu için $\operatorname{Hom}(A, \mathbb{C}^\times)$'dır. $A = \mathbb{Z}/n_1 \times \dots \times \mathbb{Z}/n_r$ için bir homomorfizma, her $i$ için bir $n_i$. dereceden birim kökün seçimidir, dolayısıyla bu grup $A$'ya izomorftur. $S_3$ için doğrular $K$ ve $L$'dir ve $\mathbb{Z}/2$ elde ederiz.
:::

::: solution exr:tnfg-count
@thm:tnfg-homomorphisms içindeki madde 2 gereğince bu funktörler $f \colon \mathbb{Z}/2 \to S_3$ homomorfizmalarıdır. Üretecin görüntüsü, $s^2 = 1$ olan bir $s$ elemanıdır: birim eleman ya da üç transpozisyondan biri. Demek ki 4 tane vardır. Madde 3 gereğince bunlardan ikisi, ancak ve ancak elemanlar eşlenik ise izomorftur. Üç transpozisyon eşleniktir, dolayısıyla izomorfizma farkıyla 2 tane vardır.
:::

::: solution exr:tnfg-alpha-p
$a$ grup benzeri olsun. $y^p = 0$ olduğundan $\sum_i a_i y^i$'nin $p$. kuvveti $a_0^p$'dir ve $a_0 = \varepsilon(a) = 1$'dir. Demek ki $a^p = 1$ olur. $a \neq 1$ olduğunu varsayın. O zaman $1, a, \dots, a^{p - 1}$, $p$ tane farklı grup benzeri elemandır ve doğrusal bağımsızdır (@prop:hpfm-grouplike). Demek ki bir taban oluştururlar ve Hopf cebiri olarak $H = K[\mathbb{Z}/p]$ olur. Şimdi $y = \sum_i c_i a^i$ ilkeldir, dolayısıyla $\sum_i c_i \, a^i \otimes a^i = \sum_i c_i (a^i \otimes 1 + 1 \otimes a^i)$ olur. $i \neq 0$ için $a^i \otimes 1$ terimi yalnızca sağ yandadır, dolayısıyla $c_i = 0$'dır. O zaman $c_0 = 2 c_0$, buna göre $c_0 = 0$ ve $y = 0$ olur. Bu yanlıştır, dolayısıyla $a = 1$'dir.
:::

::: solution exr:tnfg-infinite
$f \colon V \to W$ bir temsil dönüşümü olsun. $(T - \lambda)^n v = 0$ ise $(T - \lambda)^n f(v) = 0$ olur, dolayısıyla $f(V_\lambda) \subseteq W_\lambda$'dır ve $\theta$ doğaldır. $V_\lambda \otimes W_\mu$ üzerinde
$$ T \otimes T - \lambda \mu = (T - \lambda) \otimes T + \lambda \otimes (T - \mu) . $$
İki terim nilpotenttir ve değişmelidir, dolayısıyla toplamları nilpotenttir. Buna göre $V_\lambda \otimes W_\mu \subseteq (V \otimes W)_{\lambda \mu}$ ve $\theta_{V \otimes W} = \theta_V \otimes \theta_W$ olur. Ayrıca $\theta_K = 1$'dir ve $\lambda \neq 0$ olduğundan $\theta_V$ tersinirdir.

$\theta$, $n$'nin $T^n$ etkisi olsun. $T = \lambda$ olan doğrular üzerinde bu, bütün $\lambda \in K^\times$ için $\lambda^n = \lambda$ olduğunu söyler. $K$ cismi sonsuzdur, dolayısıyla $n = 1$'dir. Ama boyutu 2 olan bir $T$ Jordan bloğu için $\theta_V = \lambda \neq T$'dir.
:::

::: solution exr:tnfg-determines
$\omega_H \circ F$ funktörü $K$-doğrusal, iki yandan tam ve güçlü monoidaldir ve takasları korur. Demek ki simetrik bir lif funktörüdür ve @thm:tnfg-unique gereğince bir $\omega_H \circ F \cong \omega_G$ monoidal izomorfizması vardır. @thm:tnfg-homomorphisms gereğince bir $f \colon H \to G$ homomorfizması için $F \cong f^*$ elde ederiz. $F$ bir denklik olduğundan $f^*$ tamdır ve her $W$, bir $f^* V$'ye izomorftur. @prop:tnfg-injective-surjective gereğince $f$ örten ve birebirdir.
:::

::: solution exr:tnfg-lean
Birinci teorem, grup benzeri elemanların `MonoidAlgebra.of`'un görüntüsü olduğunu söyler. İkinci boşluk, üç izomorfizmanın bir bileşkesidir.

```lean
import Mathlib.RepresentationTheory.Tannaka
import Mathlib.RingTheory.Bialgebra.MonoidAlgebra

open CategoryTheory TannakaDuality
universe u

example {K G : Type*} [Field K] [Group G] (a : MonoidAlgebra K G)
    (h : IsGroupLikeElem K a) : ∃ g, MonoidAlgebra.of K G g = a :=
  MonoidAlgebra.isGroupLikeElem_iff_mem_range_of.1 h

noncomputable example {K G H : Type u} [Field K]
    [Group G] [Finite G] [Group H] [Finite H]
    (e : Aut (FiniteGroup.forget K G) ≃* Aut (FiniteGroup.forget K H)) :
    G ≃* H :=
  ((FiniteGroup.equiv K G).trans e).trans (FiniteGroup.equiv K H).symm
```
:::

::: solution exr:tnfg-subcategories
Bir temsil, ancak ve ancak $N$ ve $N'$ birim dönüşüm olarak etki ediyorsa, yani ancak ve ancak $N N'$ alt grubu böyle etki ediyorsa her iki kategoridedir. Buna göre $\mathcal{D}_N \cap \mathcal{D}_{N'} = \mathcal{D}_{N N'}$ olur.

Her ikisini içeren en küçük kategori, bir $M$ normal alt grubu için $\mathcal{D}_M$'dir. $\mathcal{D}_N \subseteq \mathcal{D}_M$ olduğundan $M$ grubu $K[G/N]$ üzerinde birim dönüşüm olarak etki eder, dolayısıyla $M \subseteq N$ olur. Aynı biçimde $M \subseteq N'$ olur. Demek ki $M \subseteq N \cap N'$'dür. $\mathcal{D}_{N \cap N'}$ kategorisi her iki kategoriyi içerir, dolayısıyla $\mathcal{D}_M \subseteq \mathcal{D}_{N \cap N'}$ ve buna göre $N \cap N' \subseteq M$ olur. Demek ki $M = N \cap N'$'dür.
:::

::: solution exr:tnfg-faithful
$\mathcal{D}$, $n \geq 0$ olmak üzere $V^{\otimes n}$ kuvvetlerinin sonlu bir direkt toplamının bir alt temsiline izomorf olan temsillerin tam alt kategorisi olsun. $V^{\otimes 0} = K$'yi içerir ve alt nesneler ile sonlu direkt toplamlar altında kapalıdır. Tensör çarpımları altında kapalıdır, çünkü iki alt uzayın bir tensör çarpımı, tensör çarpımının bir alt uzayıdır ve $V^{\otimes m} \otimes V^{\otimes n} = V^{\otimes (m + n)}$'dir. $V$ üzerinde yalnızca $1$ birim dönüşüm olarak etki eder, dolayısıyla @prop:tnfg-normal gereğince $\mathcal{D} = \operatorname{Rep}_K(G)$ olur.

$W$ indirgenemez ve $W \to \bigoplus_i V^{\otimes n_i}$ birebir bir temsil dönüşümü olsun. Bileşenlerinden biri olan bir $W \to V^{\otimes n_i}$ sıfır değildir. Çekirdeği $W$'nin bir alt temsilidir ve $W$ değildir, dolayısıyla $0$'dır.
:::

::: solution exr:tnfg-g-sets
$K^X$ cebiri $K$'nin kopyalarının bir çarpımıdır. Tersine $B$, cebir olarak $K^n$'ye izomorf olsun. $X$, $B \to K$ cebir homomorfizmalarının kümesi olsun. Bunlardan $n$ tane vardır ve $b \mapsto (x(b))_{x \in X}$ bir $B \to K^X$ izomorfizmasıdır. Grup $X$ üzerinde $(gx)(b) = x(g^{-1} b)$ ile etki eder ve o zaman $b \mapsto (x(b))_x$ etkiyi korur. Demek ki $K^X$ cebirleri, izomorfizma farkıyla, cebir olarak bir $K^n$'ye izomorf olan $B$'lerdir. $K$ cebirsel kapalı olduğundan bunlar, 0 dışında nilpotent elemanı olmayan sonlu boyutlu değişmeli cebirlerdir.

$\operatorname{Rep}_K(G)$'deki cebirlerin bir $K^Y \to K^X$ homomorfizması, $K^X$'in bir $x$ noktasını $K^Y$'nin bir noktasına gönderir. Demek ki tek bir $u \colon X \to Y$ dönüşümü için $f \mapsto f \circ u$'dur ve $u$ etkiyi korur. Sonlu $G$-kümeleri, bu cebirlerin karşıt kategorisini oluşturur.
:::

::: solution exr:tnfg-sweedler
$H$ cebirinin, $g^2 = 1$, $x^2 = 0$ ve $gx = -xg$ olmak üzere $1, g, x, gx$ tabanı vardır. $e_\pm = \frac{1}{2}(1 \pm g)$ olsun. Bunlar $e_+ + e_- = 1$ olan idempotentlerdir, dolayısıyla $H = H e_+ \oplus H e_-$ olur. $g e_\pm = \pm e_\pm$ olduğundan $P_\pm = H e_\pm$ modülünün tabanı $e_\pm$, $x e_\pm$'dir. $g$ elemanı $e_\pm$ üzerinde $\pm 1$ ile, $x e_\pm$ üzerinde $\mp 1$ ile etki eder. $U \neq 0$, $P_\pm$'nin bir alt modülü olsun. $U$, $e_\pm$'deki parçası sıfırdan farklı olan bir vektör içeriyorsa $x$, $x e_\pm \in U$ verir. Aksi durumda $U$, $x e_\pm$'nin doğrusudur. Demek ki $x e_\pm$, sıfırdan farklı her alt modüldedir ve $P_\pm$ ayrışmazdır.

@cor:tnfg-end-algebra gereğince $\omega$'nın doğal bir endomorfizması bir $a \in H$ elemanıdır ve @thm:tnfg-tannaka ispatındaki gibi, ancak ve ancak $a$ grup benzeri ise monoidaldir. $a = \alpha + \beta g + \gamma x + \delta gx$ olsun. $1, g$'nin gerdiği uzay ile $x, gx$'in gerdiği uzay, $H$'nin, $\Delta$'nın koruduğu bir derecelenmesini verir. $a \otimes a$'nın, ikinci uzayın kendisiyle çarpımındaki parçası $(\gamma x + \delta gx) \otimes (\gamma x + \delta gx)$'tir ve $\Delta(x)$ ile $\Delta(gx)$'in derecesi 1 olduğundan $\Delta(a)$'nın böyle bir parçası yoktur. Demek ki $\gamma = \delta = 0$'dır ve $a$, $K[\mathbb{Z}/2]$'de grup benzeridir. Buna göre $a = 1$ ya da $a = g$ olur.

Unutkan funktörleri koruyan bir denklik, $\operatorname{End}(\omega)$ cebirlerinin bir izomorfizmasını verir ve bu cebirler $H$ ile $K[G]$'dir. Denklik monoidal ise izomorfizma, @eq:tnfg-coproduct gereğince koçarpımları korur. Bu olanaksızdır, çünkü $K[G]$ kodeğişmelidir, $H$ ise değildir.
:::

::: solution exr:tnfg-all-fibre
$\omega'$, yapısı $\varphi'$, $\varphi'_0$ olan bir lif funktörü ve $w_0 = \varphi'_0(1)$ olsun. $\mu \colon L \otimes L \to K$, $1 \otimes 1 \mapsto 1$ olan izomorfizma olsun. O zaman $\omega'(L) \otimes \omega'(L) \cong \omega'(K) \cong K$'dir, dolayısıyla $\omega'(L)$ bir doğrudur. $l \neq 0$ bu doğruda olsun. O zaman bir $d \in K^\times$ için $\omega'(\mu) \varphi'(l \otimes l) = d \, w_0$ olur. Bir $v \in V_+$ vektörü $1 \mapsto v$ olan bir $c_v \colon K \to V$ dönüşümünü, bir $v \in V_-$ vektörü ise $1 \mapsto v$ olan $c_v \colon L \to V$ dönüşümünü verir. $\eta_V \colon V \to \omega'(V)$, $v$'yi, $v \in V_+$ için $\omega'(c_v)(w_0)$'a, $v \in V_-$ için $\omega'(c_v)(l)$'ye gönderen doğrusal dönüşüm olsun. $V$'ye göre doğaldır. $K$ ve $L$ için birebir örtendir, buna göre bütün $V$'ler için de öyledir. $v \in V_-$ ve $w \in W_-$ olsun. O zaman $c_v \otimes c_w = c_{v \otimes w} \circ \mu$'dür, dolayısıyla
$$ \varphi'(\eta(v) \otimes \eta(w)) = \omega'(c_v \otimes c_w) \varphi'(l \otimes l) = \omega'(c_{v \otimes w})(d \, w_0) = \eta(d \, v \otimes w) . $$
$v$ ya da $w$ bir artı parçada ise $\mu$'nün yerine $\lambda$ ya da $\rho$ kullanırız ve @eq:mnct-lax-unit $1$ çarpanını verir. Demek ki $\eta \colon \omega_d \Rightarrow \omega'$ bir monoidal izomorfizmadır.
:::

::: solution exr:tnfg-quaternions
$b(i, j; k, l) = (-1)^{jk}$ çarpanı $(i, j)$'ye göre ve $(k, l)$'ye göre çarpımsaldır. Demek ki indisleri $(i, j)$, $(k, l)$, $(m, n)$ olan vektörler için @eq:mnct-lax-assoc eşitliğinin her iki yanında $(-1)^{jk + jm + lm}$ çarpanı vardır. Vektörlerden birinin indisi $(0, 0)$ ise çarpan $1$'dir. Demek ki $\omega'$ güçlü monoidaldir. $\omega$ gibi $K$-doğrusal ve iki yandan tamdır.

$x, y \in K^G$, indisleri $(1, 0)$ ve $(0, 1)$ olan karakterler olsun. Dört $1, x, y, xy$ karakteri $K^G$'nin bir tabanıdır. $\omega'(K^G)$'de çarpımlar $x \cdot x = 1$, $y \cdot y = 1$, $x \cdot y = xy$ ve $y \cdot x = -xy$'dir. Şu matrisler
$$ x \mapsto \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} , \qquad y \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} $$
aynı kuralları sağlar ve $1$ ve $xy$ ile birlikte $M_2(K)$'nin bir tabanıdır. Demek ki $\omega'(K^G) \cong M_2(K)$ olur. Bu cebirden $K$'ye bir homomorfizma $xy = -yx$'i $\chi(x) \chi(y) = -\chi(x) \chi(y)$'ye gönderirdi. Demek ki $\chi(x) \chi(y) = 0$ olurdu, ama $\chi(x)^2 = \chi(y)^2 = 1$'dir. Böyle bir homomorfizma yoktur ve @prop:tnfg-points gereğince $\omega' \not\cong \omega$ olur.
:::

::: solution exr:tnfg-cyclic-fibre
$\zeta$ bu birim kök olsun. O zaman $n$, karakteristiğe bölünmez ve her $V$ temsili, $i \in \{0, \dots, n - 1\}$ için, üzerlerinde üretecin $\zeta^i$ ile etki ettiği $V_i$ parçalarının toplamıdır. $L$, $\zeta$'lı doğru olsun. $1^{\otimes n} \mapsto 1$ eşitliği bir $\mu \colon L^{\otimes n} \to K$ izomorfizması verir. Aşağıda, birkaç çarpan için $\varphi'$, $\varphi'$ dönüşümlerinin bir bileşkesidir ve @eq:mnct-lax-assoc gereğince parantezlerin bir rolü yoktur.

*$\omega'$'nden bir sınıfa.* $\omega'$ bir lif funktörü ve $w_0 = \varphi'_0(1)$ olsun. @exr:tnfg-all-fibre içindeki gibi $\omega'(L)$ uzayı bir doğrudur. Onun içindeki $l \neq 0$ için, $d \in K^\times$ olmak üzere $\omega'(\mu) \varphi'(l \otimes \dots \otimes l) = d \, w_0$ olur. Başka bir $cl$ vektörü $c^n d$ verir. Demek ki $d$'nin $(K^\times)^n$ modülündeki sınıfı yalnızca $\omega'$'ne bağlıdır. Bir $\omega' \cong \omega''$ monoidal izomorfizması $l$'yi, $\omega''(L)$'nin aynı $d$'li bir vektörüne gönderir. Demek ki izomorf funktörlerin sınıfları aynıdır.

*Her sınıf ortaya çıkar.* $d \in K^\times$ için $\omega_d$; $v \in V_i$, $w \in W_j$ olmak üzere $i + j < n$ ise $\varphi(v \otimes w) = v \otimes w$, $i + j \geq n$ ise $\varphi(v \otimes w) = d \, v \otimes w$ ile unutkan funktör olsun. İndisleri $i, j, k$ olan üç vektörün bir çarpımında her iki parantezleme de $d^m$ verir; burada $m$, $n$'nin $i + j + k$'nin içine kaç kez sığdığıdır. Demek ki $\omega_d$ bir lif funktörüdür. $n$ tane $l = 1 \in L$ çarpanının çarpımında yalnızca son adımda bir $d$ çarpanı vardır. Demek ki sınıfı $d$'nin sınıfıdır.

*Sınıf belirler.* $\omega'$'nün sınıfı $d$'nin sınıfı olsun ve bu $d$'yi veren bir $l$ seçin. Bir $v \in V_i$ vektörü $1 \mapsto v$ olan bir $c_v \colon L^{\otimes i} \to V$ dönüşümü verir. $\eta_V(v)$, $i$ çarpanla $\omega'(c_v) \varphi'(l \otimes \dots \otimes l)$ ve $i = 0$ için $\omega'(c_v) w_0$ olsun. Bu, $V$'ye göre doğaldır ve her $L^{\otimes i}$ doğrusu için, buna göre bütün $V$'ler için bir izomorfizmadır. $v \in V_i$ ve $w \in W_j$ olsun. $i + j < n$ ise $c_v \otimes c_w = c_{v \otimes w}$ ve $\varphi'(\eta(v) \otimes \eta(w)) = \eta(v \otimes w)$ olur. $i + j \geq n$ ise $c_v \otimes c_w = c_{v \otimes w} \circ (\mu \otimes 1)$ olur ve $d$ çarpanını elde ederiz. Demek ki $\eta \colon \omega_d \Rightarrow \omega'$ bir monoidal izomorfizmadır.

*Cebir.* $y \in K^{\mathbb{Z}/n}$, $y(a) = \zeta^a$ fonksiyonu olsun. O zaman $1, y, \dots, y^{n - 1}$ bir tabandır ve $\omega_d(K^{\mathbb{Z}/n})$'de $y$'nin $n$. kuvveti $d$'dir. Demek ki cebir $K[y]/(y^n - d)$'dir. Bu, lif funktörlerinin torsorlara karşılık geldiği [@delignemilne1982] içindeki Kısım 3 ile uyuşur.
:::

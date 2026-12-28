---
title: Genel formül
source: content/N5-complex-analysis/04-integral-formula/07-cif-general.md
source_hash: "691ada34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, Cauchy teoremini çevrimler için verdi (@thm:cint-general) ve ispatı bu bölüme bıraktı. Aşağıdaki ispat Dixon'a aittir [@dixon1971]. İspat yalnızca diskteki formülü, Morera teoremini ve Liouville teoremini kullanır ve çevrimler için integral formülünü de aynı anda ispatlar.

## Teoremin ifadesi

@eq:cint-cycle eşitliğinden hatırlayalım: bir $\Gamma$ çevrimi, kapalı parçalı pürüzsüz eğrilerin biçimsel toplamıdır ve integral ile indis onun eğrileri üzerinden toplanır. Teoremin koşulu, $\Gamma$'nın $U$ dışındaki hiçbir noktanın etrafında dolanmamasıdır. @fig:cif-cycle, iki delikli bir bölgedeki bir çevrimi gösteriyor.

::: figure fig:cif-cycle {fig=n5-cif-cycle width=0.55}
$U$ bölgesi, $|z| < 2.5$ diskinden (kesikli çizgi), gri çizilen, yarıçapı $0.3$ olan iki kapalı diskin çıkarılmasıyla elde edilir. $\Gamma = C(0, 2) - C(-1, 0.6) - C(1, 0.6)$ çevrimi büyük çember boyunca saat yönünün tersine, iki küçük çember boyunca saat yönünde dolanır. İndisi gölgeli kümede $1$'dir, küçük çemberlerin içinde ve büyük çemberin dışında $0$'dır. Bu yüzden $U$ dışındaki her noktada $0$'dır.
:::

::: theorem thm:cif-general-formula (Çevrimler için Cauchy teoremi ve formülü) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the formula of Cauchy"}
$U$ açık olsun ve $\Gamma$, $U$ içinde bir çevrim olsun. Her $a \notin U$ için $n(\Gamma, a) = 0$ olsun. O zaman $U$ üzerinde holomorf her $f$ için
$$ n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta \quad (z \in U \setminus \Gamma^*), \qquad \oint_\Gamma f(\zeta) \, d\zeta = 0 . $$ {#eq:cif-general}
:::

@fig:cif-cycle içindeki çevrimi ve gölgeli kümeden bir $z$ noktasını alın. Formül, $f(z)$'nin büyük çember üzerindeki integralden iki küçük çember üzerindeki integrallerin çıkarılmasıyla elde edildiğini söyler. Her integralde ağırlık $1/(\zeta - z)$'dir. Bir diskteki $C(a, r)$ çemberi için bu, yine @thm:cif-integral-formula olur.

## Dixon'ın ispatı

İspat için iki değişkenli bir fonksiyon gerekir. $f$, $U$ üzerinde holomorf olsun ve $g$'yi $U \times U$ üzerinde şöyle tanımlayın:
$$ g(\zeta, z) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z, z) = f'(z) . $$

::: lemma lem:cif-difference-quotient (Fark bölümü süreklidir) {lean="none: this library has only that the quotient is holomorphic in one variable, not that it is continuous in both"}
$g$ fonksiyonu $U \times U$ üzerinde süreklidir. Sabit her $\zeta \in U$ için $z \mapsto g(\zeta, z)$ fonksiyonu $U$ üzerinde holomorftur.
:::

::: proof
$\zeta = z$ köşegeni dışında $g$, sürekli fonksiyonların bir bölümüdür. $z_0 \in U$ alın ve $D(z_0, \delta) \subseteq U$ olsun. Bu diskteki $\zeta, z$ için $[z, \zeta]$ doğru parçası diskin içinde kalır ve orada $f$, $f'$'nin bir ilkelidir. Bu yüzden $\zeta \neq z$ için şu eşitlik geçerlidir:
$$ g(\zeta, z) = \frac{1}{\zeta - z} \int_{[z, \zeta]} f'(w) \, dw = \int_0^1 f'\big(z + t(\zeta - z)\big) \, dt , $$
Sağ taraf $\zeta = z$ iken de $f'(z)$'ye eşittir. $f'$ fonksiyonu @cor:cif-smooth gereğince süreklidir ve $z_0$ çevresindeki daha küçük bir kapalı diskte düzgün süreklidir. Bu yüzden $(\zeta, z) \to (z_0, z_0)$ iken integral $f'(z_0)$'a yakınsar. Sabit $\zeta$ için $z \mapsto g(\zeta, z)$ fonksiyonu $U \setminus \{\zeta\}$ üzerinde holomorftur ve $\zeta$'da süreklidir. Bu yüzden tek bir istisnai noktaya izin veren Goursat teoremi (@thm:cint-goursat) ve @thm:cif-morera gereğince $U$ üzerinde holomorftur.
:::

::: proof
(@thm:cif-general-formula teoreminin ispatı.) $z \in U$ için şunu tanımlayın:
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta . $$
$z \in U \setminus \Gamma^*$ için indisin tanımı şunu verir:
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta - n(\Gamma, z) f(z) , $$ {#eq:cif-dixon-h}
Bu yüzden @eq:cif-general formülü, $U \setminus \Gamma^*$ üzerinde $h = 0$ olduğunu söyler. $h$'nin, sonsuzda $0$'a yakınsayan sınırlı bir tam fonksiyonun kısıtlaması olduğunu göstereceğiz.

Adım 1: $h$, $U$ üzerinde holomorftur. $\Gamma$'nın her eğrisini $\gamma \colon [\alpha, \beta] \to U$ biçiminde pürüzsüz parçalara bölün. Her parçada $g(\gamma(t), z) \gamma'(t)$ integrandı, @lem:cif-difference-quotient gereğince $(t, z)$'ye göre sürekli ve $z$'ye göre holomorftur. Bu yüzden @prop:cif-integral-holomorphic her parçaya uygulanır ve $h$, $U$ üzerinde holomorftur.

Adım 2: bir genişletme. $V = \{ z \in \mathbb{C} \setminus \Gamma^* : n(\Gamma, z) = 0 \}$ olsun. $V$ açıktır, çünkü indis, $\mathbb{C} \setminus \Gamma^*$ açık kümesinin bileşenleri üzerinde sabittir (@thm:cint-index-integer). Varsayım gereğince $V$, $U$ dışındaki her noktayı içerir. Böylece $U \cup V = \mathbb{C}$ olur. $V$ üzerinde şunu tanımlayın:
$$ h_1(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
Bu fonksiyon yine @prop:cif-integral-holomorphic gereğince $V$ üzerinde holomorftur. $U \cap V$ üzerinde indis $0$'dır, bu yüzden @eq:cif-dixon-h gereğince orada $h = h_1$ olur. Böylece $U$ üzerinde $h$'ye, $V$ üzerinde $h_1$'e eşit olan $\varphi$ fonksiyonu iyi tanımlıdır ve bir tam fonksiyondur.

Adım 3: $\varphi$ fonksiyonu $0$'dır. $V$ kümesi $\mathbb{C} \setminus \Gamma^*$'nın sınırsız bileşenini içerir. Dolayısıyla bir $\rho$ için $|z| > \rho$ olan her $z$'yi içerir. Böyle $z$ için uzunluk kestirimi şunu verir:
$$ |\varphi(z)| = |h_1(z)| \le \frac{L(\Gamma) \max_{\Gamma^*} |f|}{2\pi \, \operatorname{dist}(z, \Gamma^*)} \to 0 \quad (|z| \to \infty) , $$
Burada $L(\Gamma)$, $\Gamma$'nın eğrilerinin uzunluklarının toplamıdır. Böylece $\varphi$ büyük bir diskin dışında sınırlıdır ve o kapalı diskte süreklilikten dolayı sınırlıdır. @thm:cif-liouville gereğince $\varphi$ sabittir ve sonsuzdaki limiti $0$'dır. Bu yüzden $U$ üzerinde $h = 0$ olur ve formül geçerlidir.

Teorem için $z \in U \setminus \Gamma^*$ sabitleyin. Böyle bir nokta vardır, çünkü $U$ açıktır ve $\Gamma^*$ izi hiçbir disk içermez. Formülü, $z$'de sıfır olan $F(\zeta) = (\zeta - z) f(\zeta)$ fonksiyonuna uygulayın:
$$ 0 = n(\Gamma, z) F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{F(\zeta)}{\zeta - z} \, d\zeta = \frac{1}{2\pi i} \oint_\Gamma f(\zeta) \, d\zeta . $$
:::

İspat, indisi yalnızca iki olgu üzerinden kullanır: indis bir tam sayıdır ve bileşenler üzerinde sabittir; ayrıca sınırsız bileşende $0$'dır. İspat için homotopiye gerek yoktur ve bölgenin topolojisinden indis koşulunun ötesinde bir şey gerekmez.

## İki özel durum

$U$ içindeki her kapalı $\gamma$ eğrisi sıfır-homotopik ise @thm:cint-homotopy gereğince $a \notin U$ için $n(\gamma, a) = 0$ olur ve formül $U$ içindeki her kapalı eğri için geçerlidir. $A = \{ r < |z - c| < R \}$ dairesel halkası ve $r < \rho_1 < \rho_2 < R$ için $C(c, \rho_2) - C(c, \rho_1)$ çevrimi, @sec:cint-general kısmında gösterildiği gibi koşulu sağlar. Bu yüzden $\rho_1 < |z - c| < \rho_2$ için şu eşitlik geçerlidir:
$$ f(z) = \frac{1}{2\pi i} \oint_{C(c, \rho_2)} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C(c, \rho_1)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-annulus}
Bölüm 5, @thm:cif-analytic içindeki gibi, iki integrali $z - c$ ve $1/(z - c)$ kuvvetlerine açar ve $f$'nin Laurent serisini bulur.

::: check chk:cif-general
1. @fig:cif-cycle içindeki bölgede $\Gamma' = C(0, 2) - C(-1, 0.6)$ olsun. Her $a \notin U$ için $n(\Gamma', a) = 0$ mıdır? $f(z) = 1/(z - 1)$ için @eq:cif-general eşitliğinde ne bozulur?
2. $f$, $\mathbb{C} \setminus \{0\}$ üzerinde holomorf olsun. @thm:cif-general-formula teoremini kullanarak $\oint_{C(0, 1)} f = \oint_{C(0, 5)} f$ olduğunu gösterin.
3. @thm:cif-general-formula teoreminin ispatı, $a \notin U$ için $n(\Gamma, a) = 0$ koşulunu nerede kullanır?
:::

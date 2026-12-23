---
title: "Ankastre bir levha"
source: content/N11-elliptic-equations/03-weak-solutions/08-ewk-plate.md
source_hash: "abd7ca0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dördüncü mertebeden bir denklem

Yöntem denklemin mertebesine bağlı değildir. Bir $U \subset \mathbb{R}^2$ bölgesi üzerindeki ince, yatay bir levha bir $f$ yükü altında eğilir. Küçük $u$ çökmeleri için toplam enerji, bir çarpan farkıyla, $\frac12 \int_U |\Delta u|^2 \, dx - \int_U fu \, dx$'tir. Bunun minimumu için denklem **biharmonik denklem**dir (biharmonic equation):
$$ \Delta^2 u = \Delta(\Delta u) = f . $$ {#eq:ewk-biharmonic}
Kenar ankastreyse $\partial U$ üzerinde $u = 0$ ve $\frac{\partial u}{\partial \nu} = 0$'dır. Bu koşulların uzayı $H_0^2(U)$, yani $C_c^\infty(U)$'nun $H^2(U)$ içindeki kapanışıdır.

Form $\int_U \Delta u \, \Delta v \, dx$'tir. Koersif midir? Laplasyen, ikinci türevlerin yalnızca bir bileşimidir. Ama kenarda sıfır olan fonksiyonlar için onların hepsini denetler. $|D^2 u|^2 = \sum_{i,j} |\partial_{ij} u|^2$ olsun.

::: lemma lem:ewk-hessian (İkinci türevler ve Laplasyen)
Herhangi bir açık $U \subseteq \mathbb{R}^n$ ile, $u \in H_0^2(U)$ için $\int_U |D^2 u|^2 \, dx = \int_U |\Delta u|^2 \, dx$'tir.
:::

::: proof
$u \in C_c^\infty(U)$ için iki kez kısmi integrasyon yapın:
$$ \int_U \partial_{ij} u \, \partial_{ij} u \, dx = -\int_U \partial_i u \, \partial_{ijj} u \, dx = \int_U \partial_{ii} u \, \partial_{jj} u \, dx . $$
$i$ ve $j$ üzerinden toplayın. İki taraf da $H^2(U)$'da süreklidir, dolayısıyla eşitlik her $u \in H_0^2(U)$ için geçerlidir.
:::

::: proposition prop:ewk-plate (Ankastre levha)
$U \subset \mathbb{R}^n$ sınırlı ve açık olsun. Her $f \in L^2(U)$ için şunu sağlayan yalnız bir $u \in H_0^2(U)$ vardır:
$$ \int_U \Delta u \, \Delta v \, dx = \int_U f v \, dx \qquad \text{şu fonksiyonların her biri için: } v \in H_0^2(U) . $$ {#eq:ewk-plate}
$\lVert u \rVert_{H^2(U)} \le C \lVert f \rVert$'dir; burada $C$ yalnızca $d$'ye bağlıdır. $u$ fonksiyonu, $\frac12 \int_U |\Delta v|^2 \, dx - \int_U f v \, dx$'in $H_0^2(U)$ üzerindeki biricik minimumudur.
:::

::: proof
$u \in H_0^2(U)$ olsun. O zaman $u$ ve bütün $\partial_i u$'lar $H_0^1(U)$'dadır. @prop:psv-poincare gereğince $\lVert \partial_i u \rVert \le \frac d\pi \lVert \nabla \partial_i u \rVert$'dur, dolayısıyla $\lVert \nabla u \rVert \le \frac d\pi \lVert D^2 u \rVert$ ve $\lVert u \rVert \le \frac{d^2}{\pi^2} \lVert D^2 u \rVert$'dur. @lem:ewk-hessian ile
$$ \lVert u \rVert_{H^2(U)}^2 \le \Big( 1 + \frac{d^2}{\pi^2} + \frac{d^4}{\pi^4} \Big) \int_U |\Delta u|^2 \, dx . $$
Demek ki form $H_0^2(U)$ üzerinde koersiftir. Lax-Milgram teoremi $u$'yu ve kestirimi verir. Form simetriktir, dolayısıyla minimum hakkındaki iddia @prop:ewk-minimum önermesindeki gibi çıkar.
:::

$U$ bir Lipschitz bölgesiyse $u$'nun ve birinci türevlerinin izi $0$'dır. Demek ki iki sınır koşulu da izler anlamında sağlanır.

::: example ex:ewk-beam (Bir kiriş)
$1$ boyutta denklem $u'''' = f$, yani bir kirişin denklemidir. $(0, 1)$ üzerinde $f = 1$ ve ankastre uçlar için $u = \frac{x^2 (1 - x)^2}{24}$'tür. En büyük çökme $u(\frac12) = \frac{1}{384}$'tür.

Kiriş uçlarında yalnızca mesnetlerin üzerinde duruyorsa uzay $H^2(0, 1) \cap H_0^1(0, 1)$'dir. O zaman bu uzaydaki her $v$ için $\int_0^1 u'' v'' \, dx = \int_0^1 v \, dx$ olması bir doğal sınır koşulu verir: iki uçta da $u'' = 0$'dır, çünkü $v'$ orada serbesttir. Çözüm, $u(\frac12) = \frac{5}{384}$ ile $u = \frac{x - 2x^3 + x^4}{24}$'tür. Ankastre bağlantı kirişin rijitliğini beş katına çıkarır (@fig:ewk-plate).
:::

::: figure fig:ewk-plate {fig=n11-ewk-plate width=0.95}
$f = 1$ yükü altındaki bir levhanın bir şeridi, kesit olarak. Çökme aşağı yöndedir ve ölçekli çizilmemiştir. (a) İki ucu da ankastre: $u(\frac12) = \frac{1}{384}$. Noktalar, $u'' = 0$ olan yerleri işaretler. (b) İki ucu da mesnetli: $u(\frac12) = \frac{5}{384}$ ve uçlarda $u'' = 0$'dır.
:::

Kenarı mesnetli ya da serbest olan bir levha için enerjinin seçimi önemlidir. $|\Delta u|^2$ ve $|D^2 u|^2$'nin integralleri $H^2(U) \cap H_0^1(U)$ üzerinde genel olarak farklıdır ve iki enerjinin doğal koşulları farklıdır. Hangisinin geçerli olduğunu, malzemenin bir sabiti olan Poisson oranı belirler (@exr:ewk-poisson-ratio).

::: check chk:ewk-plate
1. $u = x^2 - y^2$ için birim disk üzerinde $\int |D^2 u|^2$ ve $\int |\Delta u|^2$'yi hesaplayın. Bu, @lem:ewk-hessian ile neden çelişmez?
2. @ex:ewk-beam örneğindeki ankastre kirişte $u'' = 0$ olan noktalar nerededir?
3. $n = 2$ ve ankastre bir levha için sağ tarafta $\ell(v) = v(x_0)$ fonksiyoneline izin var mıdır? Bölüm 2'deki bir gömmeyi kullanın.
:::

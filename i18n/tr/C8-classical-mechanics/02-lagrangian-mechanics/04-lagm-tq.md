---
title: "TQ üzerinde Lagranjiyen sistemler"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/04-lagm-tq.md
source_hash: "3d0ab6fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:lagm-equations kısmında $Q$ manifoldu $\mathbb{R}^d$'nin içindeydi ve $L$ kütlelerden ve kuvvetlerden geliyordu. Denklemler ikisini de kullanmaz. Onlar için bir $Q$ manifoldu ile konumların ve hız vektörlerinin bir fonksiyonu, yani @def:tgt-tangent-bundle tanımındaki $TQ = \{(p, v) : p \in Q, \, v \in T_pQ\}$ [[tangent-bundle|teğet demeti]] üzerinde bir fonksiyon gerekir [@arnold1989, §19].

## Tanım

::: definition def:lagm-lagrangian (Lagranjiyen)
$Q$ pürüzsüz bir manifold olsun. Pürüzsüz bir $L \colon TQ \to \mathbb{R}$ fonksiyonuna $Q$ üzerinde bir **Lagranjiyen** (Lagrangian) denir. Zamana bağlı bir Lagranjiyen, $J$ açık bir aralık olmak üzere, pürüzsüz bir $L \colon TQ \times J \to \mathbb{R}$ fonksiyonudur.
:::

::: lean def:lagm-lagrangian
:::

$Q$'nun bir $q = (q^i)$ haritası $TQ$'nun $(q, v) = (q^1, \dots, q^n, v^1, \dots, v^n)$ doğal haritasını verir (@eq:tgt-natural-chart). Bu haritada $L$, $2n + 1$ sayının bir $L(q, v, t)$ fonksiyonudur. $Q$'daki pürüzsüz bir $\gamma$ eğrisinin $TQ$'daki yükseltmesi $t \mapsto (\gamma(t), \gamma'(t))$'dir ve koordinatları $(q(t), q'(t))$'dir.

::: definition def:lagm-lagrangian-system (Lagranjiyen sistem)
Bir $Q$ manifoldu ile $Q$ üzerindeki bir $L$ Lagranjiyeninin $(Q, L)$ ikilisine **Lagranjiyen sistem** (Lagrangian system) denir. Sistemin bir hareketi, $Q$'da, rastladığı her haritada @eq:lagm-lagrange Lagrange denklemlerini sağlayan pürüzsüz bir eğridir.
:::

::: lean def:lagm-lagrangian-system
:::

::: pitfall pit:lagm-partial (İki tür türev)
$\partial L/\partial q^i$ ve $\partial L/\partial v^i$'de $q$ ve $v$ harfleri $TQ$'nun bağımsız koordinatlarıdır. Önce kısmi türevleri alın. Sonra $v = q'(t)$ koyun, sonra da eğri boyunca $d/dt$'yi alın. $L = q^2 v$ için iki taraf $\frac{d}{dt}(q^2) = 2qq'$ ve $2qq'$'dür, dolayısıyla her eğri bir harekettir.
:::

::: definition def:lagm-natural-system (Doğal mekanik sistem)
$g$, $Q$ üzerinde bir [[riemannian-metric|Riemann metriği]] (@def:tlie-riemannian-metric) ve $U \colon Q \to \mathbb{R}$ pürüzsüz olsun. Lagranjiyeni
$$ L(p, v) = T - U = \tfrac12 \langle v, v \rangle_g - U(p) , \qquad L(q, v) = \tfrac12\sum_{i,j} g_{ij}(q)v^i v^j - U(q) , $$ {#eq:lagm-natural}
olan Lagranjiyen sisteme, kinetik enerjisi $T = \frac12\lvert v\rvert_g^2$ ve potansiyel enerjisi $U$ olan bir **doğal mekanik sistem** (natural mechanical system) denir.
:::

::: lean def:lagm-natural-system
:::

Hareket etmeyen holonom bir kısıtı ve bir $U(\mathbf{x})$ potansiyelinden gelen kuvvetleri olan bir noktalar sistemi bu türdendir. $\mathbf{v}, \mathbf{w} \in T_{\mathbf{x}}Q$ için $\langle\mathbf{v}, \mathbf{w}\rangle_g = \mathbf{v} \cdot m\mathbf{w}$ alın. Bütün kütleler pozitif olduğundan bu pozitif tanımlıdır ve $g_{ij} = \partial\mathbf{X}/\partial q^i \cdot m \, \partial\mathbf{X}/\partial q^j$'dir. Demek ki kinetik enerji konfigürasyon uzayı üzerinde bir metriktir ve kütleler geometrinin parçasıdır. Küresel sarkaç için @eq:lagm-spherical-l, birim kürenin metriğinin $m\ell^2$ katını verir. Bir doğal sistemin Lagrange denklemleri şunlardır:
$$ \sum_j g_{ij}\,(q^j)'' + \sum_{j,k}\Bigl( \frac{\partial g_{ij}}{\partial q^k} - \frac12\frac{\partial g_{jk}}{\partial q^i} \Bigr)(q^j)'(q^k)' = -\frac{\partial U}{\partial q^i} . $$ {#eq:lagm-natural-equations}

## Harita önemli değildir

Hareketin tanımı, denklemleri her haritada ister. Bir sonraki teorem, her noktanın yakınında bir haritanın yettiğini gösterir.

::: theorem thm:lagm-coordinate-free (İki haritada Lagrange denklemleri)
$q$ ve $\tilde{q} = \tau(q)$, geçiş dönüşümü $\tau$ olmak üzere, $Q$'nun iki haritasının koordinatları olsun; $L(q, v, t)$ ve $\tilde{L}(\tilde{q}, \tilde{v}, t)$ de iki doğal haritada aynı Lagranjiyen olsun. Ortak tanım kümesindeki pürüzsüz bir eğri için, eğri boyunca
$$ \mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} , \qquad \tilde{\mathcal{E}}_j = \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} - \frac{\partial\tilde{L}}{\partial\tilde{q}^j} $$
olsun. O zaman
$$ \mathcal{E}_i = \sum_{j=1}^n \frac{\partial\tilde{q}^j}{\partial q^i} \, \tilde{\mathcal{E}}_j , \qquad i = 1, \dots, n . $$ {#eq:lagm-covector}
Demek ki eğri, Lagrange denklemlerini bir haritada ancak ve ancak öteki haritada sağlıyorsa sağlar.
:::

::: lean thm:lagm-coordinate-free
:::

Zincir kuralı (@thm:tgt-chain-rule) gereğince $L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$'dir. İspat bu formülün türevini alır; bunu @exr:lagm-coordinate-free alıştırmasında siz yaparsınız. $D\tau$ matrisi tersinir olduğundan son cümle @eq:lagm-covector eşitliğinden çıkar. @eq:lagm-covector kuralı, bir kovektörün @eq:tgt-covector-change kuralıdır. Demek ki her eğri boyunca $\mathcal{E}_i$ sayıları $Q$ üzerinde bir kovektörün bileşenleridir; bu kovektör, bilinen kuvvetlerle eylemsizlik kuvvetinin toplamının eksi işaretlisidir.

Newton denklemlerinin bu özelliği yoktur. Kutupsal koordinatlarda $r'' = 0$, serbest bir noktanın denklemi değildir. $\frac12 m(r'^2 + r^2\theta'^2)$ serbest Lagranjiyeni, doğru ek terimle, $r'' = r\theta'^2$ verir.

## Bir vektör alanı olarak denklemler

$t$'ye bağlı olmayan bir $L$'nin Lagrange denklemlerinde $d/dt$ türevini hesaplayın:
$$ \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial v^j}(q^j)'' = \frac{\partial L}{\partial q^i} - \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial q^j}(q^j)' . $$ {#eq:lagm-expanded}
$W(q, v) = (\partial^2 L/\partial v^i \partial v^j)$ matrisi tersinir olduğunda denklemleri ivmelere göre çözebiliriz.

::: proposition prop:lagm-second-order-field ($TQ$ üzerinde bir vektör alanı) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$L$, $Q$ üzerinde $t$'ye bağlı olmayan bir Lagranjiyen olsun ve $W$, $TQ$'nun her noktasında, o noktadaki bir doğal haritada, tersinir olsun. $TQ$ üzerinde, integral eğrileri $(Q, L)$'nin hareketlerinin yükseltmeleri olan tam olarak bir pürüzsüz $Z$ vektör alanı vardır. Bir doğal haritada
$$ Z = \sum_{i=1}^n v^i\frac{\partial}{\partial q^i} + \sum_{i=1}^n a^i(q, v)\frac{\partial}{\partial v^i} , $$ {#eq:lagm-second-order}
burada $a = (a^i)$, $\sum_j W_{ij}a^j = \partial L/\partial q^i - \sum_j (\partial^2 L/\partial v^i\partial q^j)v^j$ sistemini çözer. Her $(p, v) \in TQ$ için, $\gamma(0) = p$ ve $\gamma'(0) = v$ olan tam olarak bir maksimal hareket vardır.
:::

::: proof
İki doğal haritada $L(q, v) = \tilde{L}(\tau(q), D\tau(q)v)$'dir, dolayısıyla $W = D\tau^{\mathsf T}\,\tilde{W}\,D\tau$'dur ve varsayım haritaya bağlı değildir. Cramer kuralı gereğince $a(q, v)$ pürüzsüzdür. Demek ki @eq:lagm-second-order her doğal haritanın tanım kümesinde pürüzsüz bir alan tanımlar. Bu alanın integral eğrileri $(q^i)' = v^i$ ve $(v^i)' = a^i(q, v)$'yi sağlar. Birinci denklemler eğrinin $q(t)$'nin yükseltmesi olduğunu söyler, ikinciler ise @eq:lagm-expanded denklemleridir. Demek ki haritadaki integral eğrileri, haritadaki hareketlerin yükseltmeleridir.

İki doğal harita $(p, v)$'yi içersin. $\gamma$, birinci haritada $(p, v)$'den geçen hareket olsun. @thm:lagm-coordinate-free gereğince ikinci haritada da bir harekettir. Demek ki yükseltmesi her iki alanın da bir integral eğrisidir ve $(p, v)$'de ikisinin de değeri $\frac{d}{dt}(\gamma, \gamma')$'dür. Alanlar ortak tanım kümesinde aynıdır ve birlikte $TQ$ üzerinde bir $Z$ alanı oluşturur. Bu alan biriciktir, çünkü her noktadan geçen integral eğrisi bellidir. Son ifade, $Z$ için @thm:vff-integral-curves teoremidir.
:::

@eq:lagm-second-order biçimindeki bir alan ikinci mertebeden bir vektör alanıdır: $(p, v)$'de $Q$'ya izdüşümü $v$'dir. Bir doğal sistem için $W = (g_{ij})$ pozitif tanımlıdır, dolayısıyla önerme geçerlidir. O zaman başlangıçtaki konum ve hız vektörü hareketi belirler. Çift sarkaç için
$$ W = \begin{pmatrix} 2 & \cos\Delta \\ \cos\Delta & 1 \end{pmatrix} , \qquad \det W = 2 - \cos^2\Delta \ge 1 . $$ {#eq:lagm-double-matrix}
@pit:lagm-partial içindeki $L = q^2 v$ için $W = 0$'dır ve başlangıç değerleri hiçbir şeyi belirlemez. $L$, $t$'ye bağlı olduğunda aynı adım, sağ tarafında $t$ bulunan bir sistem verir ve @thm:exu-picard-lindelof biricik hareketi verir.

::: check chk:lagm-tq
1. Çift sarkacın kinetik enerjisinin $g$ metriğini, $m\ell^2 = 1$ ile, $\theta_1, \theta_2$ koordinatlarında bulun.
2. $Q = \mathbb{R}$ ve $L = \frac14 v^4$ için $W$ nerede tersinirdir? Hareketleri bulun.
3. Bir nokta doğru üzerinde serbestçe hareket ediyor. Lagranjiyenini $x = e^s$ olan $s$ koordinatında yazın ve $s$'nin denklemini $x'' = 0$ ile kontrol edin.
:::

---
title: "Model denklemler"
source: content/N9-partial-differential-equations/01-examples-classification/02-pcl-models.md
source_hash: "58ef610b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin merkezinde dört denklem durur. Her biri bir denge yasasından ve akı için bir yasadan gelir.

## Denge yasası

Bir nicelik, $U \subseteq \mathbb{R}^3$ açık kümesine $u(x, t)$ yoğunluğuyla, yani birim hacim başına bir miktarla yayılmıştır. $\mathbf{F}(x, t)$ akısı bir vektör alanıdır: birim zamanda, birim normali $\nu$ olan birim alandan $\mathbf{F} \cdot \nu$ kadar miktar geçer. Bir kaynak, birim hacim ve birim zaman başına $f(x, t)$ miktarını üretir. Denge yasası her kapalı $Q \subseteq U$ kutusu için geçerlidir. $Q$'daki miktar yalnızca $\partial Q$'dan geçen akışla ve kaynakla değişir:
$$ \frac{d}{dt} \int_Q u \, dx = - \int_{\partial Q} \mathbf{F} \cdot \nu \, dS + \int_Q f \, dx . $$ {#eq:pcl-balance}
Burada $\nu$ dışa doğru normaldir, dolayısıyla $\mathbf{F} \cdot \nu > 0$ bir kayıp demektir (@fig:pcl-balance).

::: figure fig:pcl-balance {fig=n9-pcl-balance width=0.7}
$x$ ekseni boyunca bir $F$ akısı için, $x$'ten $x + h$'ye uzanan bir kutudaki denge. Soldan $F(x)$ girer, sağdan $F(x + h)$ çıkar ve kaynak $f$ ekler.
:::

::: proposition prop:pcl-balance (Bir denge yasasının diferansiyel biçimi) {lean="none: Mathlib has the divergence theorem only for boxes in Fin n to R, not for a vector field F(x, t) with a time derivative under the integral over all boxes"}
$J$ bir açık aralık olsun. $u$ ve $u_t$, $U \times J$ üzerinde sürekli, $f$ sürekli, $\mathbf{F}(\cdot, t)$ $U$ üzerinde $C^1$ sınıfından ve $\operatorname{div} \mathbf{F}$, $U \times J$ üzerinde sürekli olsun. O zaman @eq:pcl-balance bütün kapalı $Q \subseteq U$ kutuları ve bütün $t \in J$ için ancak ve ancak şu koşulla sağlanır:
$$ u_t + \operatorname{div} \mathbf{F} = f \qquad \text{şu kümede: } U \times J . $$ {#eq:pcl-balance-pde}
:::

::: proof
Bir $Q$ kutusu ve bir $t \in J$ alın. $Q \times [t - \eta, t + \eta] \subseteq U \times J$ kompakt kümesi üzerinde $u_t$ fonksiyonu düzgün süreklidir. Ortalama değer teoremi gereğince $u$'nun $t$'ye göre fark bölümleri $Q$ üzerinde $u_t$'ye düzgün yakınsar. Demek ki $\frac{d}{dt} \int_Q u \, dx = \int_Q u_t \, dx$ olur. @thm:gauss-general gereğince $\int_{\partial Q} \mathbf{F} \cdot \nu \, dS = \int_Q \operatorname{div} \mathbf{F} \, dx$'tir. Demek ki @eq:pcl-balance, $\int_Q (u_t + \operatorname{div} \mathbf{F} - f) \, dx = 0$ ifadesidir. @eq:pcl-balance-pde sağlanıyorsa bu doğrudur. Tersine, integrant süreklidir ve her kutu üzerindeki integrali $0$'dır, dolayısıyla @lem:sg-zero-integral gereğince integrant $0$'dır.
:::

İspat her $n$ boyutunda geçerlidir ve Bölüm 3, $\mathbb{R}^n$'de diverjans teoremini ifade eder. $n = 1$ için ispat yalnızca $\int_a^b F_x \, dx = F(b) - F(a)$ eşitliğini kullanır. $f = 0$ ile @eq:pcl-balance-pde denklemi [[continuity-equation]] olur. Akıyı ikinci bir yasa vermelidir.

## Akı için dört yasa

Taşımada, bir akışkan niceliği sabit $b \in \mathbb{R}^n$ hız vektörüyle taşır. O zaman $\mathbf{F} = u b$'dir ve şu elde edilir:
$$ u_t + b \cdot \nabla u = 0 . $$ {#eq:pcl-transport}
$g \in C^1(\mathbb{R}^n)$ için $u(x, t) = g(x - bt)$ fonksiyonu, zincir kuralı gereğince bu denklemi çözer. Biçim ilerler ve değişmez.

Isı için $T(x, t)$ bir sıcaklık olsun. Birim hacim başına ısı $\kappa T$'dir; burada $\kappa > 0$, malzemenin bir sabitidir. Fourier yasası, ısının sıcaktan soğuğa, sıcaklığın eğimiyle orantılı olarak aktığını söyler: $\lambda > 0$ sabit olmak üzere $\mathbf{F} = -\lambda \nabla T$ [@fourier1822]. $\operatorname{div} \nabla T = \Delta T$ olduğundan denge yasası $\kappa T_t = \lambda \Delta T$ verir. $k = \lambda/\kappa$ ve $u = T$ ile bu, [[heat-equation]] olur:
$$ u_t = k \, \Delta u . $$ {#eq:pcl-heat}

Dalgalar için, bir telin birim uzunluk başına kütlesi $\rho$ ve gerilimi $\tau$ olsun; ikisi de sabittir. $u(x, t)$ telin küçük yer değiştirmesidir. Dengedeki nicelik, yoğunluğu $\rho u_t$ olan momentumdur. Eğim küçük olduğu sürece, telin $x$'in sağındaki parçası solundaki parçayı $\tau u_x(x, t)$ düşey kuvvetiyle çeker. Demek ki momentumun sağa doğru akısı $-\tau u_x$'tir ve denge yasası $\rho u_{tt} = \tau u_{xx}$ verir. $c = \sqrt{\tau/\rho}$ ile bu, $u_{tt} = c^2 u_{xx}$ olur. Bir zarın akısı $-\tau \nabla u$'dur ve $n$ değişkende [[wave-equation|dalga denklemi]] şudur:
$$ u_{tt} = c^2 \Delta u . $$ {#eq:pcl-wave}

Dengede, zamanla değişmeyen bir sıcaklık şu Laplace denklemini sağlar:
$$ \Delta u = 0 , $$ {#eq:pcl-laplace}
ve bu denklemin çözümleri [[harmonic-function|harmonik fonksiyonlar]]dır. Zamanla değişmeyen bir $f$ kaynağıyla denklem, $k = 1$ için, $-\Delta u = f$ Poisson denklemidir.

Fizikten gelen bu sözler denklemleri akla getirir. Bu ciltteki hiçbir ispat onları kullanmaz.

::: example ex:pcl-models-check (Model denklemlerin çözümleri)
Düzlemde $x^2 - y^2$ ve $e^x \cos y$ harmoniktir: ikinci türevler $2$ ile $-2$ ve $e^x \cos y$ ile $-e^x \cos y$'dir. Her $a \in \mathbb{R}$ için $e^{-k a^2 t} \sin ax$ fonksiyonu $u_t = k u_{xx}$ denklemini çözer, çünkü iki taraf da $-k a^2 u$'dur. $\sin(ax) \cos(act)$ fonksiyonu $u_{tt} = c^2 u_{xx}$ denklemini çözer, çünkü iki taraf da $-a^2 c^2 u$'dur. Demek ki bir sinüs, ısı denkleminde $|a|$ büyüdükçe daha hızlı olmak üzere $0$'a yakınsar, dalga denkleminde ise her zaman salınır.
:::

## Denklemlerin bir haritası

Üç ad daha sık geçer. $u_t + u u_x = 0$ Burgers denklemi, hızı bilinmeyenin kendisi olan bir taşıma denklemidir ve Bölüm 10 çözümlerinin kırılabildiğini gösterir. $\Delta^2 u = \Delta(\Delta u)$ olmak üzere $u_{tt} + \Delta^2 u = 0$ levha denkleminin mertebesi $4$'tür. $i u_t + \Delta u = 0$ Schrödinger denkleminin karmaşık çözümleri vardır ve $|u|^2$ bir olasılığın yoğunluğudur. @fig:pcl-map içindeki resim denklemleri bir araya getiriyor.

::: figure fig:pcl-map {fig=n9-pcl-map width=0.95}
Bu kısmın denklemleri. Satırlar mertebeyi, sütunlar Kısım 1.3'teki tipi verir. Üç tip, mertebesi 2 olan gerçek denklemler içindir, dolayısıyla son sütunda ötekiler bulunur.
:::

::: check chk:pcl-models
1. Bir nehir bir tuzu $b$ hız vektörüyle taşıyor ve tuz ayrıca $-k \nabla u$ akısıyla yayılıyor. $u$ yoğunluğu hangi denklemi sağlar?
2. Hangi $a$ ve $b$ sayıları için $e^{at} \sin bx$, $u_t = 3 u_{xx}$ denklemini çözer?
3. Denge yasasında $\mathbf{F} \cdot \nu$'lü terimin önünde neden eksi işareti vardır?
:::

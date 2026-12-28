---
title: "Polyak-Łojasiewicz eşitsizliği"
source: content/C4-optimization/12-nonconvex/02-ncvx-pl.md
source_hash: "76e070ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'daki doğrusal hız, kuvvetli dışbükeyliği yalnızca tek bir eşitsizlik, @eq:cvxf-pl, aracılığıyla kullandı. Bu kısım o eşitsizliği varsayım olarak alır. Eşitsizlik, dışbükey olmayan bazı fonksiyonlar için de geçerlidir.

## Eşitsizlik

::: definition def:ncvx-pl (Polyak-Łojasiewicz eşitsizliği)
$f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilir ve alttan sınırlı olsun, $f_{\inf} = \inf f$ ve $\mu > 0$ olsun. Aşağıdaki koşul sağlanıyorsa $f$ fonksiyonu $\mu$ sabitiyle **Polyak-Łojasiewicz eşitsizliği**ni (Polyak-Łojasiewicz inequality) sağlar:
$$ \frac12 \lVert \nabla f(x) \rVert^2 \ge \mu \big( f(x) - f_{\inf} \big) \qquad \text{şu noktaların her biri için: } x . $$ {#eq:ncvx-pl}
:::

::: lean def:ncvx-pl
:::

Ona PL eşitsizliği de deriz. Özel olarak her kritik nokta global bir minimum noktasıdır: $\nabla f(x) = 0$ ise $f(x) = f_{\inf}$ olur. Minimum noktası tek olmayabilir ve $f$ dışbükey olmayabilir.

::: proposition prop:ncvx-strongly-convex-pl (Kuvvetli dışbükey fonksiyonlar)
Türevlenebilir ve $\mu$-kuvvetli dışbükey (@def:cvxf-strongly-convex) bir fonksiyon PL eşitsizliğini $\mu$ sabitiyle sağlar.
:::

::: proof
Bu @eq:cvxf-pl eşitsizliğidir. Sabit bir $x$ için @eq:cvxf-strong-lower eşitsizliğinin sağ tarafı $y$'nin kuadratik bir fonksiyonudur; en küçük değerini $y = x - \nabla f(x)/\mu$ noktasında alır ve bu değer $f(x) - \lVert \nabla f(x) \rVert^2/(2\mu)$'dür. Dolayısıyla her $y$ için $f(y)$ en az bu değerdir ve $f_{\inf}$ de öyledir.
:::

::: lean prop:ncvx-strongly-convex-pl
:::

## Dışbükey olmayan bir fonksiyon

::: proposition prop:ncvx-pl-example (PL eşitsizliğini sağlayan, dışbükey olmayan bir fonksiyon) {lean="none: the PL bound for this function needs a careful estimate of trigonometric terms that is long in Lean"}
$\mathbb{R}$ üzerinde $f(x) = x^2 + 3 \sin^2 x$ fonksiyonu $L = 8$ ile L-pürüzsüzdür ve dışbükey değildir. PL eşitsizliğini $\mu = \frac{1}{32}$ sabitiyle sağlar.
:::

Burada $f'(x) = 2x + 3 \sin 2x$ ve $f''(x) = 2 + 6 \cos 2x$'tir. Dolayısıyla $-4 \le f'' \le 8$, yani $\lvert f'' \rvert \le 8$ olur ve ortalama değer teoremi gereğince $f'$ 8-Lipschitz'dir, yani $L = 8$'dir. $f''(\pi/2) = -4$ olduğundan $f$ dışbükey değildir. İnfimum $f(0) = 0$'dır. PL eşitsizliğinin ispat planında iki sınır vardır; ayrıntılar @exr:ncvx-pl-example alıştırmasında istenir.

1. $\lvert \sin x \rvert \le \lvert x \rvert$ olduğundan $f(x) \le 4x^2$'dir.
2. Türev $\lvert f'(x) \rvert \ge \lvert x \rvert/2$ eşitsizliğini sağlar. Bunu üç aralıkta kontrol edin: $\sin 2x$'in $x$ ile aynı işaretli olduğu $\lvert x \rvert \le \pi/2$; $\lvert f'(x) \rvert \ge 3\pi - 4\lvert x \rvert$ olan $\pi/2 \le \lvert x \rvert \le 2$; ve $\lvert f'(x) \rvert \ge 2 \lvert x \rvert - 3$ olan $\lvert x \rvert \ge 2$.

İkisi birlikte $\frac12 f'(x)^2 \ge x^2/8 \ge f(x)/32$ verir.

$\frac{1}{32}$ sabiti güvenlidir ama küçüktür. @fig:ncvx-pl içindeki resim $f'(x)^2/(2f(x))$ oranını çizer; bu oranın en küçük değeri en iyi sabittir. Bu değer $x = \pm 2.2017$'de yaklaşık $0.1755$'tir, yani @exr:gdes-pl-nonconvex alıştırmasının sayısal olarak bulduğu değerdir.

::: figure fig:ncvx-pl {fig=c4-ncvx-pl width=1}
Dışbükey olmayan ve PL eşitsizliğini sağlayan bir fonksiyon. (a) $f(x) = x^2 + 3 \sin^2 x$ fonksiyonunun $[-4, 4]$ üzerindeki grafiği. $f''(x) = 2 + 6 \cos 2x$ fonksiyonu, grafiğin aşağı büküldüğü $\pm \pi/2$ yakınında negatiftir, ama tek kritik nokta $0$'dır. (b) $f'(x)^2/(2f(x))$ oranı, logaritmik bir eksende. $0$'da $8$'e yakınsar ve en küçük değeri olan $0.1755$'i $x = \pm 2.2017$'de alır. $\mu$ sabitiyle PL eşitsizliği ancak ve ancak oran $\mu$'nün üstünde kalıyorsa sağlanır. Kesikli çizgi, @prop:ncvx-pl-example önermesindeki $\frac{1}{32}$ sabitidir.
:::

## Doğrusal hız

::: theorem thm:ncvx-pl-linear (PL eşitsizliği altında doğrusal hız)
$f$ L-pürüzsüz olsun ve PL eşitsizliğini $\mu$ sabitiyle sağlasın. $t = 1/L$ adımlı gradyan inişi şunu sağlar:
$$ f(x_k) - f_{\inf} \le \Big( 1 - \frac{\mu}{L} \Big)^k \big( f(x_0) - f_{\inf} \big) . $$ {#eq:ncvx-pl-linear}
Yinelemeler $f$'nin bir $\bar x$ global minimum noktasına yakınsar ve $q = \sqrt{1 - \mu/L}$ ile bir $C$ sabiti için $\lVert x_k - \bar x \rVert \le C q^k$ olur.
:::

::: lean thm:ncvx-pl-linear
:::

İspatın planı şöyledir. Ayrıntılar ve $C$ sabiti @exr:ncvx-pl-linear-proof alıştırmasında istenir.

1. @eq:cvxf-sufficient-decrease gereğince $f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2$ olur. PL eşitsizliği son terimi $-\frac{\mu}{L} (f(x_k) - f_{\inf})$ ile üstten sınırlar. Bir adım için $1 - \mu/L$ çarpanını elde etmek üzere $f_{\inf}$'i çıkarın.
2. Bir adımın uzunluğu $\lVert x_{k+1} - x_k \rVert = \lVert \nabla f(x_k) \rVert / L$'dir. Aynı azalma sınırı gereğince bu en çok $\sqrt{2(f(x_k) - f_{\inf})/L}$'dir ve madde 1 gereğince en çok $q^k$'nin bir sabit katıdır.
3. Uzunluklar yakınsak bir geometrik serinin terimleriyle sınırlıdır, dolayısıyla $(x_k)$ bir Cauchy dizisidir. Süreklilikten $\bar x$ limiti için $f(\bar x) = f_{\inf}$ olur ve serinin kuyruğu $\lVert x_k - \bar x \rVert$'yi sınırlar.

Adım 1, Polyak'ın 1963'te gözlemlediği gibi [@polyak1963], kuvvetli dışbükeyliğin yerinde @eq:cvxf-pl ile @thm:gdes-strong-rate teoreminin ispatıdır. Adım 3 yenidir, çünkü minimum noktaları bir küme oluşturabilir ve limit başlangıca bağlıdır.

## Tam ranklı olmayan en küçük kareler

PL eşitsizliği, matrisin rankı ne olursa olsun, en küçük kareler için sağlanır; kuvvetli dışbükeylik ise tam sütun rankı gerektirir (@prop:gdes-least-squares-constants).

::: proposition prop:ncvx-least-squares-pl (En küçük kareler PL eşitsizliğini sağlar) {lean="none: the constants need singular values of matrices, which Mathlib does not link to smoothness or the PL inequality"}
$A$, rankı $r$ ve tekil değerleri $\sigma_1 \ge \dots \ge \sigma_r > 0$ olan, sıfırdan farklı bir $m \times n$ matris, $b \in \mathbb{R}^m$ ve $f(x) = \frac12 \lVert Ax - b \rVert^2$ olsun. O zaman $f$, $L = \sigma_1^2$ ile L-pürüzsüzdür ve PL eşitsizliğini $\mu = \sigma_r^2$ sabitiyle sağlar. $1/\sigma_1^2$ adımlı gradyan inişinin hızı, $\mu/L = (\sigma_r/\sigma_1)^2$ ile @eq:ncvx-pl-linear hızıdır.
:::

::: proof
$L$'nin değeri @prop:gdes-least-squares-constants önermesinden gelir. $x^*$ bir minimum noktası ve $r^* = Ax^* - b$ onun artığı olsun; normal denklemler gereğince $A^{\mathsf T} r^* = 0$'dır. Herhangi bir $x$ için $u = A(x - x^*)$ alın. O zaman $Ax - b = u + r^*$ ve $\langle u, r^* \rangle = \langle x - x^*, A^{\mathsf T} r^* \rangle = 0$'dır, dolayısıyla
$$ f(x) - f(x^*) = \frac12 \lVert u + r^* \rVert^2 - \frac12 \lVert r^* \rVert^2 = \frac12 \lVert u \rVert^2 , \qquad \nabla f(x) = A^{\mathsf T}(u + r^*) = A^{\mathsf T} u . $$
[[svd|Tekil değer ayrışımı]]nı $A = \sum_{i \le r} \sigma_i u_i v_i^{\mathsf T}$ olarak yazın. $u$ vektörü $A$'nın, $u_1, \dots, u_r$ ile gerilen görüntüsündedir, dolayısıyla $u = \sum_{i \le r} c_i u_i$ ve $A^{\mathsf T} u = \sum_{i \le r} \sigma_i c_i v_i$ olur. Bu yüzden $\lVert A^{\mathsf T} u \rVert^2 = \sum_i \sigma_i^2 c_i^2 \ge \sigma_r^2 \lVert u \rVert^2$ ve
$$ \frac12 \lVert \nabla f(x) \rVert^2 \ge \frac{\sigma_r^2}{2} \lVert u \rVert^2 = \sigma_r^2 \big( f(x) - f(x^*) \big) . $$
Hız @thm:ncvx-pl-linear teoreminden çıkar.
:::

$r < n$ olduğunda minimum noktaları $n - r$ boyutlu bir afin küme oluşturur ve $f$ bu küme boyunca düzdür, dolayısıyla $f$ kuvvetli dışbükey değildir. Her adım $x$'i $A^{\mathsf T}$'nin görüntüsündeki bir vektör kadar hareket ettirir, bu yüzden limit $x_0$'a en yakın minimum noktasıdır. @sec:gdes-least-squares kısmının tekil değer ayrışımından bulduğu gibi, $x_0 = 0$'dan başlanınca bu, $A^+$ [[pseudoinverse|sözde ters]]iyle $A^+ b$'dir.

## Łojasiewicz eşitsizliği

PL eşitsizliği $f(x) = x^4$ için geçersizdir: $f'(x)^2/(2f(x)) = 8x^2$ oranı minimum noktasında $0$'a yakınsar. Yine de $f'(x) = 4x^3$ hâlâ değere bağlıdır: $\lvert f(x) \rvert^{3/4} = \lvert x \rvert^3 = \frac14 \lvert f'(x) \rvert$. S. Łojasiewicz 1963'te, bu türden bir bağın gerçek bir [[analytic-function|analitik fonksiyon]]un her $\bar x$ kritik noktasının yakınında geçerli olduğunu ispatladı [@lojasiewicz1963]. Şunu sağlayan bir $\theta \in [\frac12, 1)$ üssü, bir $C > 0$ sabiti ve $\bar x$'in bir $U$ komşuluğu vardır:
$$ \lvert f(x) - f(\bar x) \rvert^{\theta} \le C \lVert \nabla f(x) \rVert \qquad \text{şu noktaların her biri için: } x \in U . $$ {#eq:ncvx-lojasiewicz}
PL eşitsizliği, $U = \mathbb{R}^n$ ile $\theta = \frac12$ durumudur. $x^4$ için üs $\theta = \frac34$'tür.

K. Kurdyka 1998'de eşitsizliği, o-minimal bir yapıda tanımlanabilen fonksiyonlara genişletti; bunların arasında, grafikleri sonlu sayıda polinom denklemi ve eşitsizliğiyle tanımlanan yarı cebirsel fonksiyonlar vardır [@kurdyka1998]. Onun biçimi, kuvvetin yerine $\psi(0) = 0$ ve $\psi' > 0$ olan içbükey bir $\psi$ fonksiyonu koyar ve $\bar x$ yakınında, $f(x) > f(\bar x)$ olan yerlerde $\lVert \nabla (\psi \circ (f - f(\bar x)))(x) \rVert \ge 1$ olmasını ister. Buna **Kurdyka-Łojasiewicz eşitsizliği** (Kurdyka-Łojasiewicz inequality) ya da KL eşitsizliği denir. $\psi(s) = C s^{1 - \theta}/(1 - \theta)$ ile bu @eq:ncvx-lojasiewicz eşitsizliğidir.

Eşitsizlik, yinelemelerin tek bir noktaya yakınsadığını ispatlamak için olağan araçtır. Absil, Mahony ve Andrews 2005'te şunu ispatladı: $f$ L-pürüzsüz ve gerçek analitikse ve $t \in (0, 2/L)$ adımlı gradyan inişinin yinelemelerinin bir yığılma noktası varsa, yinelemeler ona yakınsar [@absil2005]. İspat, yukarıdaki adım 2'de olduğu gibi, yolun uzunluğunu @eq:ncvx-lojasiewicz ile sınırlar. @sec:ncvx-stationary kısmındaki şapkaları pürüzsüzdür ama analitik değildir.

::: check chk:ncvx-pl
$\mathbb{R}^2$ üzerinde $f(x) = \frac12 (x_1 + x_2 - 2)^2$ olsun. Minimum noktalarını bulun ve kuvvetli dışbükey olmadığını gösterin. $L$'yi ve PL sabitini @prop:ncvx-least-squares-pl önermesinden bulun. $x_0 = (3, 0)$ noktasından $t = 1/L$ ile gradyan inişinin bir adımını çalıştırın. Nereye gider ve bu, minimum noktaları doğrusunun $x_0$'a en yakın noktası mıdır?
:::

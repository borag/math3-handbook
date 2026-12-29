---
title: "Levi koşulu"
source: content/N15-several-complex-variables/04-pseudoconvexity/07-plsh-levi.md
source_hash: "ec72d134"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüz bir sınırda sözde dışbükeyliği ikinci türevlerden okuyabiliriz. Kısım 4.1'deki $c$ sayısına dönüyoruz.

::: definition def:plsh-defining (Sınırın tanımlayıcı fonksiyonu) {lean="none: not in Mathlib"}
$\Omega \subsetneq \mathbb{C}^n$ açık, $p \in \partial\Omega$ ve $k \ge 2$ olsun. $p$'nin bir $U$ açık komşuluğu üzerindeki gerçek bir $\rho \in C^k(U)$ fonksiyonu şunu sağlıyorsa, $p$ yakınında **sınırın tanımlayıcı fonksiyonu**dur (defining function of the boundary):
$$ \Omega \cap U = \{ z \in U : \rho(z) < 0 \} \qquad \text{ve} \qquad d\rho \ne 0 \text{, şu kümenin her noktasında: } U . $$ {#eq:plsh-defining}
Her $p \in \partial\Omega$ için böyle bir fonksiyon varsa $\Omega$'nın *sınırı $C^k$ sınıfındandır*. $\rho_j = \partial_j \rho$ yazın. Bir $w \in \mathbb{C}^n$ vektörü şunu sağlıyorsa $p$'de bir *karmaşık teğet vektördür*:
$$ \sum_{j=1}^n \rho_j(p) \, w_j = 0 . $$ {#eq:plsh-tangent}
:::

$d\rho \ne 0$ olduğundan $\partial\Omega \cap U = \{ \rho = 0 \}$'dır. Karmaşık teğet vektörler, boyutu $n - 1$ olan bir karmaşık altuzay oluşturur. $\partial\Omega$'nın $p$'deki gerçek teğet uzayının boyutu $2n - 1$'dir ve karmaşık teğet vektörler, hem $w$'nin hem $iw$'nin bu uzayda olduğu $w$'lerdir.

::: lemma lem:plsh-change (Tanımlayıcı fonksiyonun değiştirilmesi) {lean="none: not in Mathlib"}
$\rho$ ve $\tilde\rho$, $p$ yakınında sınırın tanımlayıcı fonksiyonları olsun. O zaman, her $j$ için $\tilde\rho_j(p) = h \rho_j(p)$ olan ve şunu sağlayan bir $h > 0$ sayısı vardır:
$$ L_{\tilde\rho}(p; w) = h \, L_\rho(p; w) \qquad \text{her karmaşık teğet vektör } w \text{ için, nokta: } p . $$ {#eq:plsh-change}
:::

::: proof
@thm:inverse-function ve @rem:inv-ck gereğince $p$ yakınında, $s = \rho$ olan, $C^2$ sınıfından gerçek $(x, s)$ koordinatları vardır. Bu koordinatlarda $\tilde\rho(x, 0) = 0$'dır. Demek ki, $C^1$ sınıfından olan $h(x, s) = \int_0^1 \partial_s \tilde\rho(x, \theta s) \, d\theta$ ile, $\tilde\rho = h \rho$'dur. $d\tilde\rho \ne 0$ olduğundan ve iki fonksiyon da aynı yanda negatif olduğundan $p$'de $h > 0$'dır. $\bar\partial_k \tilde\rho = h \, \bar\partial_k \rho + \rho \, \bar\partial_k h$'dir. $\bar\partial_k h$ fonksiyonu süreklidir ve $\rho(p) = 0$'dır, dolayısıyla son çarpımın $p$'deki türevi $\partial_j \rho(p) \, \bar\partial_k h(p)$'dir. Bu yüzden $p$'de şu geçerlidir:
$$ \tilde\rho_{j \bar k} = h \rho_{j \bar k} + \partial_j h \, \bar\partial_k \rho + \partial_j \rho \, \bar\partial_k h . $$
$w_j \bar w_k$ ile çarpın ve toplamı alın. @eq:plsh-tangent gereğince son iki terim 0 verir.
:::

$p$'deki bütün $w$ karmaşık teğet vektörleri için $L_\rho(p; w) \ge 0$ ise $\Omega$'nın $p$'de *Levi koşulunu* sağladığını söyleriz. Lemma gereğince hangi $\rho$'yu aldığımızın önemi yoktur. @eq:plsh-model bölgesi için 0'daki teğet vektörler $(s, 0)$'dır ve oradaki Levi formu $c \lvert s \rvert^2$'dir. $\alpha$ sayısı ortaya çıkmaz. @fig:plsh-levi iki işareti gösterir.

::: figure fig:plsh-levi {fig=n15-plsh-levi width=0.95 panels=2}
$\operatorname{Im} w = 0$ için, $\lvert z \rvert$ ve $\operatorname{Re} w$ düzleminde $\operatorname{Re} w + c \lvert z \rvert^2 < 0$ bölgesi. Yatay doğru parçaları, $w$'si sabit olan disklerdir. Solda: $c = 1$. 0 sınır noktasından geçen disk dışarıdadır. Sağda: $c = -1$. Bölgedeki diskler, sınır çemberleri içeride kalırken, yukarı doğru 0 noktasına hareket eder.
:::

## Uzaklık fonksiyonu sınırın yakınında pürüzsüzdür

::: lemma lem:plsh-distance (İşaretli uzaklık) {lean="none: not in Mathlib"}
$\Omega \subsetneq \mathbb{C}^n$ açık kümesinin sınırı, $k \ge 2$ ile, $C^k$ sınıfından olsun. $s(z)$, $z \notin \Omega$ ise $z$'nin $\partial\Omega$'ya uzaklığı, $z \in \Omega$ ise bu uzaklığın eksi işaretlisi olsun. O zaman bir $W \supseteq \partial\Omega$ açık kümesi için $s \in C^k(W)$'dir ve $s$'nin gradyanının uzunluğu $W$ üzerinde 1'dir. Demek ki $s$, her $p \in \partial\Omega$ yakınında sınırın tanımlayıcı fonksiyonudur ve $\Omega \cap W$ üzerinde $d_\Omega = -s$'dir.
:::

::: proof
$\nu(q)$, $q \in \partial\Omega$'daki dış birim normal vektör, yani $\rho$'nun gradyanının uzunluğuna bölünmüşü olsun. $C^{k-1}$ sınıfındandır. $p \in \partial\Omega$ yakınında $x(u)$, $u \in \mathbb{R}^{2n-1}$, $\partial\Omega$'nın $C^k$ sınıfından bir parametrelemesi olsun.
$$ \Phi(u, \sigma) = x(u) + \sigma \, \nu(x(u)) $$ {#eq:plsh-normal-map}
dönüşümü $C^{k-1}$ sınıfındandır ve türevi $\sigma = 0$ için tersinirdir. @thm:inverse-function ve @rem:inv-ck gereğince $p$ yakınında, $C^{k-1}$ sınıfından bir $z \mapsto (u(z), \sigma(z))$ tersi vardır. $z$, $p$'nin yakınında olsun ve $q$, $\partial\Omega$'nın $z$'ye uzaklığı en küçük olan bir noktası olsun. O zaman $\lvert q - p \rvert \le 2 \lvert z - p \rvert$'dir, dolayısıyla $u(p)$'nin yakınındaki bir $u$ ile $q = x(u)$'dur. $\lvert z - x(u) \rvert^2$ fonksiyonunun orada bir minimumu vardır, dolayısıyla $z - q$ teğet uzaya diktir. Bu yüzden $\lvert \sigma \rvert = \lvert z - q \rvert$ ile $z = \Phi(u, \sigma)$'dır. $\sigma$'nın işareti $\rho$'nun işaretidir, çünkü $\rho$, $\nu$ boyunca artar. Demek ki $p$ yakınında $s = \sigma$'dır ve $s$, $C^{k-1}$ sınıfındandır.

Bir türev kaybettik ve onu gradyandan geri alırız. $s$ fonksiyonu yakın noktalar için $\lvert s(z) - s(z') \rvert \le \lvert z - z' \rvert$'yi sağlar, çünkü $\Omega$'dan tümleyene giden bir doğru parçası $\partial\Omega$ ile kesişir. Demek ki gradyanının uzunluğu en çok 1'dir. $\nu$ birim vektörü yönündeki $\sigma \mapsto \Phi(u, \sigma)$ doğrusu boyunca $s$'nin türevi 1'dir. Bu yüzden $s$'nin $z$'deki gradyanı $\nu(x(u(z)))$'dir. Bu, $z$'ye göre $C^{k-1}$ sınıfındandır, dolayısıyla $s$, $C^k$ sınıfındandır.
:::

## Teorem

::: theorem thm:plsh-levi (Levi koşulu) {lean="none: not in Mathlib"}
$\Omega \subsetneq \mathbb{C}^n$, sınırlı olsun ya da olmasın, sınırı $C^2$ sınıfından olan bir açık küme olsun. O zaman $\Omega$, ancak ve ancak her $p \in \partial\Omega$ için ve $p$ yakınında sınırın bir (dolayısıyla her) $\rho$ tanımlayıcı fonksiyonu için şu geçerliyse sözde dışbükeydir:
$$ \sum_{j, k = 1}^n \rho_{j \bar k}(p) \, w_j \bar w_k \ge 0 \qquad \text{şunların hepsi için: } w \in \mathbb{C}^n \text{, koşul: } \sum_{j=1}^n \rho_j(p) \, w_j = 0 . $$ {#eq:plsh-levi-condition}
:::

Bir yön bir limittir: $z \to p$ noktalarında $-\log d_\Omega$'nın Levi formu. Öteki yönde koşul yalnızca $\partial\Omega$ üzerinde geçerlidir ve içerideki noktalarda bir eşitsizliğe ihtiyacımız vardır. Eşitsizlik $z$'de sağlanmıyorsa, $z$'den geçen, üzerinde eşitsizliğin sağlanmadığı küçük diski alır ve onu en yakın sınır noktasına giden bir vektör kadar hareket ettiririz. Yeni disk $\partial\Omega$'ya içeriden değer ve Levi koşulu bunu yasaklar.

::: proof
$W$ ve $s$, @lem:plsh-distance lemmasındaki gibi olsun. @lem:plsh-change gereğince her $p$'de $\rho = s$ kullanabiliriz.

**Sözde dışbükeylik koşulu gerektirir.** @thm:plsh-pseudoconvex gereğince $-\log(-s) = -\log d_\Omega$, $\Omega \cap W$ üzerinde çoklu alt harmoniktir. @eq:plsh-levi-chi gereğince $z \in \Omega \cap W$ ve $w \in \mathbb{C}^n$ için şu geçerlidir:
$$ \frac{1}{d_\Omega(z)} \, L_s(z; w) + \frac{1}{d_\Omega(z)^2} \, \Bigl\lvert \sum_j s_j(z) \, w_j \Bigr\rvert^2 \ge 0 . $$ {#eq:plsh-log-distance}
$w$, $p$'de bir karmaşık teğet vektör olsun. $p$ yakınındaki $z \in \Omega$ için $w(z)$, $w$'nin, $\sum_j s_j(z) w_j' = 0$ olan bütün $w'$'lerin uzayına dik izdüşümü olsun. O zaman @eq:plsh-log-distance gereğince $L_s(z; w(z)) \ge 0$'dır. $z \to p$ iken $w(z) \to w$'dir ve bu yüzden $L_s(p; w) \ge 0$'dır.

**Koşul sözde dışbükeyliği gerektirir.** @cor:plsh-local sonucunun 1. maddesi gereğince, $-\log d_\Omega$'nın $\Omega \cap W$ üzerinde çoklu alt harmonik olması yeter. Öyle olmadığını varsayın. @prop:plsh-levi-form gereğince, $c = \partial_\tau \bar\partial_\tau \log d_\Omega(z + \tau w)$ sayısı $\tau = 0$'da pozitif olacak biçimde $z \in \Omega \cap W$ ve $w \in \mathbb{C}^n$ vardır. Taylor formülü (@thm:taylor-second-order-rn) şunu sağlayan $A, B \in \mathbb{C}$ sayıları verir:
$$ \log d_\Omega(z + \tau w) = \log d_\Omega(z) + \operatorname{Re}(A \tau + B \tau^2) + c \lvert \tau \rvert^2 + o(\lvert \tau \rvert^2) . $$ {#eq:plsh-taylor}
$z_0 \in \partial\Omega$, $\lvert z_0 - z \rvert = d_\Omega(z)$ olan bir nokta olsun ve şunu koyun:
$$ \gamma(\tau) = z + \tau w + (z_0 - z) \, e^{A \tau + B \tau^2} . $$ {#eq:plsh-touching}
Bu, $\tau$'ya göre holomorftur ve $\gamma(0) = z_0$'dır. $z + \tau w$ noktasının tümleyene uzaklığı $d_\Omega(z + \tau w)$'dir ve $\gamma(\tau)$'nun bu noktaya uzaklığı $d_\Omega(z) \, \lvert e^{A \tau + B \tau^2} \rvert$'dir. @eq:plsh-taylor gereğince birinci sayı, ikincinin $e^{c \lvert \tau \rvert^2 + o(\lvert \tau \rvert^2)}$ katıdır. Demek ki $c' = \frac12 c \, d_\Omega(z) > 0$ ile, her küçük $\tau \ne 0$ için $\gamma(\tau) \in \Omega$ ve $d_\Omega(\gamma(\tau)) \ge c' \lvert \tau \rvert^2$'dir. $g(\tau) = s(\gamma(\tau))$ fonksiyonu 0 yakınında $C^2$ sınıfındandır, $g(0) = 0$ ve $g(\tau) \le -c' \lvert \tau \rvert^2$'dir. 0'da bir maksimumu vardır, dolayısıyla $\partial_\tau g(0) = \sum_j s_j(z_0) \gamma_j'(0) = 0$'dır. Bu yüzden $\gamma'(0)$, $z_0$'da bir karmaşık teğet vektördür. $g$'nin küçük çemberler üzerindeki ortalamaları $\partial_\tau \bar\partial_\tau g(0) \le -c'$ verir. @eq:plsh-levi-map gereğince bu sayı $L_s(z_0; \gamma'(0))$'dır ve Levi koşulu gereğince $\ge 0$'dır. Bu bir çelişkidir.
:::

::: example ex:plsh-spheres (İki yanından bir küre)
$\lvert z \rvert < R$ yuvarı için, $L_\rho = \lvert w \rvert^2$ olan $\rho = \lvert z \rvert^2 - R^2$'yi alın. Koşul geçerlidir ve form $w \ne 0$ için pozitiftir. Dışın, $\lvert z \rvert > R$'nin, tanımlayıcı fonksiyonu $R^2 - \lvert z \rvert^2$, formu $-\lvert w \rvert^2$'dir. $n \ge 2$ için $w \ne 0$ olan karmaşık teğet vektörler vardır, dolayısıyla koşul her noktada yanlıştır. Bu, kabuğun iç küresi için Kısım 4.1'deki sonuçtur. $n = 1$ için tek karmaşık teğet vektör 0'dır, dolayısıyla koşul boştur ve $\mathbb{C}$'de $C^2$ sınıfından her sınır için geçerlidir.
:::

## Güçlü sözde dışbükey noktalar

::: definition def:plsh-strong (Güçlü sözde dışbükey) {lean="none: not in Mathlib"}
$\Omega$'nın sınırı $p \in \partial\Omega$ yakınında $C^2$ sınıfından olsun. $p$'deki bütün $w \ne 0$ karmaşık teğet vektörleri için $L_\rho(p; w) > 0$ ise $p$ noktası *güçlü sözde dışbükeydir*. Sınırı $C^2$ sınıfından olan ve bütün sınır noktaları güçlü sözde dışbükey olan sınırlı bir açık kümeye **güçlü sözde dışbükey bölge** (strongly pseudoconvex domain) denir.
:::

@lem:plsh-change gereğince bu, $\rho$'ya bağlı değildir ve @thm:plsh-levi gereğince güçlü sözde dışbükey bir bölge sözde dışbükeydir. Sözde dışbükey bir bölgenin sınırı $C^2$ sınıfındansa, güçlü sözde dışbükey olmayan sınır noktalarına *zayıf sözde dışbükey* ya da *zayıf noktalar* denir.

::: lemma lem:plsh-strong (Kesin çoklu alt harmonik bir tanımlayıcı fonksiyon) {lean="none: not in Mathlib"}
$\Omega$'nın sınırı, $k \ge 2$ ile, $C^k$ sınıfından olsun.

1. $p \in \partial\Omega$ güçlü sözde dışbükeyse ve $\rho$, $p$ yakınında bir tanımlayıcı fonksiyonsa, her büyük $A$ için $\rho + A \rho^2$ fonksiyonu, $p$ yakınında, Levi formu $p$ yakınında pozitif tanımlı olan bir tanımlayıcı fonksiyondur.
2. $\Omega$ güçlü sözde dışbükey bir bölgeyse, $\partial\Omega$'nın bir $W$ komşuluğu ile, $W$ üzerinde kesin çoklu alt harmonik olan ve her sınır noktasının yakınında tanımlayıcı fonksiyon olan bir $\rho \in C^k(W)$ fonksiyonu vardır.
:::

::: proof
*Madde 1.* $p$ yakınında $\rho + A \rho^2 = \rho (1 + A \rho)$ fonksiyonunun işareti $\rho$'nun işaretidir. @eq:plsh-levi-chi gereğince $p$'deki Levi formu $L_\rho(p; w) + 2A \, \lvert \sum_j \rho_j(p) w_j \rvert^2$'dir. $\lvert w \rvert = 1$ ve $L_\rho(p; w) \le 0$ olan bütün $w$'lerin kompakt kümesi üzerinde ikinci terimin pozitif bir minimumu vardır, çünkü bu $w$'ler karmaşık teğet vektör değildir. Demek ki form her büyük $A$ için pozitif tanımlıdır; o zaman $p$ yakınındaki bütün noktalarda da öyledir.

*Madde 2.* @lem:plsh-distance lemmasından $\rho = s$ alın ve akıl yürütmeyi $p \in \partial\Omega$, $\lvert w \rvert = 1$ ve $L_s(p; w) \le 0$ olan bütün $(p, w)$'lerin kompakt kümesi üzerinde yineleyin.
:::

::: proposition prop:plsh-narasimhan (Başka koordinatlarda dışbükey) {lean="none: not in Mathlib"}
$p \in \partial\Omega$ güçlü sözde dışbükey bir nokta olsun. O zaman $p$'nin bir $U$ açık komşuluğu, $U$'dan bir $B$ yuvarına biholomorf bir $\Psi$ dönüşümü ve gerçek Hesse matrisleri pozitif tanımlı olan gerçek bir $\tilde\rho \in C^2(B)$ fonksiyonu vardır ve bunlar için $\Psi(\Omega \cap U) = \{ \zeta \in B : \tilde\rho(\zeta) < 0 \}$'dır. Özel olarak $\Psi(\Omega \cap U)$ dışbükeydir.
:::

::: proof
$p = 0$ olsun ve lemmanın 1. maddesindeki gibi bir $\rho$ tanımlayıcı fonksiyonu alın. 0'daki Taylor formülü şudur:
$$ \rho(z) = \operatorname{Re} \Bigl( 2 \sum_j \rho_j z_j + \sum_{j, k} \rho_{jk} z_j z_k \Bigr) + L_\rho(0; z) + o(\lvert z \rvert^2) , $$ {#eq:plsh-second-order}
burada $\rho_j = \partial_j \rho(0)$ ve $\rho_{jk} = \partial_j \partial_k \rho(0)$'dır. $\rho_1 \ne 0$ olduğunu varsayabiliriz. $\zeta_1$, büyük parantezin içindeki holomorf polinom olsun ve $j \ge 2$ için $\zeta_j = z_j$ olsun. Bu $\Psi$ dönüşümünün 0'daki karmaşık türevinin determinantı $2 \rho_1 \ne 0$'dır. @thm:hsev-inverse gereğince $\Psi$, 0 yakınında biholomorftur. $M$, $\Psi^{-1}$'in 0'daki türevi olsun. O zaman $\tilde\rho = \rho \circ \Psi^{-1}$, $\tilde\rho(\zeta) = \operatorname{Re} \zeta_1 + L_\rho(0; M \zeta) + o(\lvert \zeta \rvert^2)$'yi sağlar. Demek ki $\tilde\rho$'nun 0'daki Hesse matrisi, pozitif tanımlı olan $2 L_\rho(0; M \zeta)$ gerçek kuadratik formunun matrisidir. Süreklilik gereğince 0'ın çevresindeki küçük bir $B$ yuvarı üzerinde pozitif tanımlıdır. @prop:ext-convex-hessian gereğince $\tilde\rho$, $B$ üzerinde dışbükeydir. $U = \Psi^{-1}(B)$ olsun.
:::

::: example ex:plsh-ellipsoid (Zayıf noktaları olan bir elipsoit)
$\rho = \lvert z \rvert^2 + \lvert w \rvert^4 - 1$ ile $E = \{ (z, w) \in \mathbb{C}^2 : \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ olsun. Bir $(s, t)$ vektörü için Levi formu $\lvert s \rvert^2 + 4 \lvert w \rvert^2 \lvert t \rvert^2 \ge 0$'dır, dolayısıyla $E$ sözde dışbükeydir. Bir sınır noktasındaki karmaşık teğet vektörler şunu sağlar:
$$ \bar z s + 2 \lvert w \rvert^2 \bar w t = 0 , \qquad \text{dolayısıyla} \quad (s, t) = \lambda \, (-2 \lvert w \rvert^2 \bar w , \bar z) . $$
$x = \lvert w \rvert^2$ olsun; böylece $\lvert z \rvert^2 = 1 - x^2$ olur. $\lambda = 1$ için form $4x^3 + 4x(1 - x^2) = 4x$'tir ve uzunluğun karesi $1 - x^2 + 4x^3$'tür. Demek ki birim vektörlerde şu geçerlidir:
$$ L_\rho = \frac{4x}{1 - x^2 + 4x^3} , \qquad 0 \le x \le 1 . $$ {#eq:plsh-ellipsoid}
Bu, ancak ve ancak $x = 0$ için 0'dır. $\lvert z \rvert = 1$ olan $(z, 0)$ noktaları güçlü sözde dışbükey değildir, öteki bütün sınır noktaları ise öyledir. @fig:plsh-ellipsoid içindeki resme bakın.
:::

::: figure fig:plsh-ellipsoid {fig=n15-plsh-ellipsoid width=0.95 panels=2}
Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde $\lvert z \rvert^2 + \lvert w \rvert^4 < 1$ bölgesi. İşaretli nokta zayıf noktaların çemberini temsil eder. Sağda: $x = \lvert w \rvert^2$'nin bir fonksiyonu olarak, birim karmaşık teğet vektörlerdeki Levi formu. $x = 0$'da 0, $x = 1$'de 1'dir ve $x = 0.545$ yakınında yaklaşık 1.614 olan bir maksimumu vardır.
:::

::: example ex:plsh-triangle (Pürüzsüz sınırı olmayan bir bölge)
@eq:dhol-triangle Hartogs üçgeni, $T$, bir holomorfluk bölgesidir, dolayısıyla sözde dışbükeydir. Ama 0 yakınında $C^1$ sınıfından hiçbir gerçek $\rho$ fonksiyonu $T \cap U = \{ \rho < 0 \}$ ve $d\rho(0) \ne 0$'ı sağlamaz. Sağlasaydı $d\rho(0) h < 0$ olan bir $h$ olurdu. O zaman küçük $\epsilon > 0$ için $\epsilon h \in T$ olurdu ve $T = -T$ olduğundan $-\epsilon h \in T$ de olurdu. Ama $d\rho(0)(-h) > 0$, $-\epsilon h \notin T$ verir. Demek ki @thm:plsh-levi, $T$'ye uygulanamaz.
:::

## İspatsız iki sonuç

Zayıf bir noktada @prop:plsh-narasimhan geçerli olmayabilir. Kohn ve Nirenberg 1973'te bir örneği inceledi [@kohnnirenberg1973]. Kolář'ın biçiminde [@kolar2007] örnek şudur:
$$ D = \Bigl\{ (z, w) \in \mathbb{C}^2 : \operatorname{Im} w > \lvert z \rvert^8 + \tfrac{15}{7} \lvert z \rvert^2 \operatorname{Re} z^6 \Bigr\} . $$ {#eq:plsh-kohn-nirenberg}
Teğet vektörlerdeki Levi formu $\bigl( 16 \lvert z \rvert^6 + 15 \operatorname{Re} z^6 \bigr) \lvert s \rvert^2 \ge \lvert z \rvert^6 \lvert s \rvert^2$'dir, dolayısıyla $D$ sözde dışbükeydir ve yalnızca $z = 0$ olan noktalar zayıftır. *Yalnızca ifade*: 0 yakınında holomorf olan ve sıfır kümesi $\overline D$ ile yalnızca 0 noktasında kesişen bir $h$ fonksiyonu yoktur. Demek ki hiçbir biholomorf koordinat değişikliği $D$'yi 0 yakınında kesin dışbükey yapmaz.

İkinci sonuç globaldir. @thm:plsh-exhaustion gereğince her sözde dışbükey bölgenin, sınırda $\infty$'a giden kesin çoklu alt harmonik bir fonksiyonu vardır. *Yalnızca ifade*: $\Omega$ sınırlı ve sözde dışbükey olsun ve sınırı $C^2$ sınıfından olsun. O zaman $\Omega$ üzerinde $\rho < 0$ olan ve sınırın tamamının yakınında tanımlayıcı fonksiyon olan bir $\rho$ fonksiyonu ile, $-(-\rho)^\eta$, $\Omega$ üzerinde kesin çoklu alt harmonik olacak biçimde, $0 < \eta < 1$ olan bir $\eta$ vardır. Bu, sınırda değeri 0 olan sınırlı bir tüketmedir. Bunu 1977'de Diederich ve Fornaess ispatladı [@diederichfornaess1977]. Bu kitapta hiçbir şey bu iki sonuca dayanmaz.

::: check chk:plsh-levi
1. $\mathbb{C}^2$'deki kürenin $(1, 0)$ noktasındaki karmaşık teğet vektörlerini bulun ve bunları Kısım 4.1'deki doğruyla karşılaştırın.
2. @thm:plsh-levi teoreminin ispatında, sınırın yalnızca $C^1$ sınıfından değil, $C^2$ sınıfından olduğunu nerede kullanırız?
3. $\Omega \subset \mathbb{C}^2$, $\operatorname{Re} w < 0$ ile verilsin. Sözde dışbükey midir? Sınır noktaları güçlü sözde dışbükey midir?
:::

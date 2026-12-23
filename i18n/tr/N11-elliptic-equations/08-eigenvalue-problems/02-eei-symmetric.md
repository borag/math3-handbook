---
title: "Simetrik operatörler"
source: content/N11-elliptic-equations/08-eigenvalue-problems/02-eei-symmetric.md
source_hash: "604651d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Spektral teorem iş başında

$U \subset \mathbb{R}^n$ sınırlı, açık ve boş olmayan bir küme olsun. $A$ *simetrik* olsun ve @eq:ewk-elliptic koşulunu sağlasın, $c$ sınırlı ve ölçülebilir olsun ve $\rho$, $0 < \rho_0 \le \rho \le \rho_1$ ile ölçülebilir olsun. Şöyle yazarız:
$$ a(u, v) = \int_U \big( A \nabla u \cdot \nabla v + c \, u v \big) \, dx , \qquad \langle u, v \rangle_\rho = \int_U \rho \, u v \, dx . $$ {#eq:eei-forms}
$H_0^1(U)$'da şunu sağlayan bir $u \ne 0$ fonksiyonu varsa $\lambda$ sayısı bir *özdeğer*dir:
$$ a(u, v) = \lambda \, \langle u, v \rangle_\rho \qquad \text{şunların hepsi için: } v \in H_0^1(U) . $$ {#eq:eei-weak}
Bu $u$ bir özfonksiyondur. $-\operatorname{div}(A \nabla u) + cu = \lambda \rho u$'nun bir zayıf çözümüdür. $cu$ terimi hiçbir zorluk çıkarmaz ve @sec:eei-stable kısmında ona ihtiyacımız vardır.

::: theorem thm:eei-spectrum (Simetrik bir operatörün özfonksiyonları)
$U$, $A$, $c$ ve $\rho$ yukarıdaki gibi olsun.

1. Özdeğerler, $\lambda_k \to \infty$ olan bir $\lambda_1 \le \lambda_2 \le \cdots$ dizisi oluşturur ve bu dizide her biri, özuzayının sonlu boyutu kaçsa o kadar kez yer alır. $\lambda_k$'ler için, $j \ne k$ ise $\langle \varphi_j, \varphi_k \rangle_\rho = 0$ ve $\langle \varphi_k, \varphi_k \rangle_\rho = 1$ olan $\varphi_k$ özfonksiyonları vardır. Bunlar $L^2(U)$'da tamdır.
2. $u = \sum_k c_k \varphi_k \in L^2(U)$ olsun. O zaman ancak ve ancak $\sum_k |\lambda_k| c_k^2 < \infty$ ise $u \in H_0^1(U)$'dur. Bu durumda $a(u, u) = \sum_k \lambda_k c_k^2$'dir ve seri $H^1(U)$'da yakınsar.
3. Her $k \ge 1$ için
$$ \lambda_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{a(u, u)}{\langle u, u \rangle_\rho} , $$ {#eq:eei-minmax}
burada $E$, $H_0^1(U)$'nun $k$ boyutlu alt uzaylarını dolaşır. Minimuma, $\varphi_1, \dots, \varphi_k$'nin gerdiği uzayda ulaşılır.
:::

::: proof
*Kaydırma.* $K = \frac{1}{\rho_0} \sup c_-$ olsun. $c$ yerine $c + K \rho \ge 0$ koyarsak $a(u, u)$, $K \langle u, u \rangle_\rho$ kadar büyür. Özfonksiyonlar aynı kalır ve her özdeğer $K$ kadar büyür. Bütün iddialar, ancak ve ancak eski problem için doğruysa yeni problem için doğrudur. 2. madde için $\sum_k c_k^2 < \infty$ olduğuna dikkat edin. Demek ki $c \ge 0$ olsun.

*Operatör.* @prop:psv-poincare gereğince $a$ biçimi $H_0^1(U)$ üzerinde bir iç çarpımdır ve normu $H^1(U)$'nun normuna denktir. $u \in L^2(U)$ için $Gu \in H_0^1(U)$, bütün $v \in H_0^1(U)$ için $a(Gu, v) = \langle u, v \rangle_\rho$'nun zayıf çözümü olsun (@thm:ewk-existence). $G$, $L^2(U)$'dan $H_0^1(U)$'ya sınırlıdır. $T$, onun $a$ iç çarpımlı $H = H_0^1(U)$ Hilbert uzayına kısıtlaması olsun. $T$ kompakttır, çünkü $H_0^1(U) \to L^2(U)$ kompakttır (@thm:esm-rellich-kondrachov). Öz-eşleniktir, çünkü $a(Tu, v) = \langle u, v \rangle_\rho$, $u$ ve $v$'ye göre simetriktir. $u \ne 0$ için $a(Tu, u) = \langle u, u \rangle_\rho > 0$'dır, dolayısıyla $T$'nin bütün özdeğerleri pozitiftir ve $\ker T = \{0\}$'dır.

*Madde 1.* $H$, $L^2(U)$'nun $n + 1$ kopyasının çarpımının bir alt uzayı olarak, ayrılabilirdir. @cor:cst-eigenbasis gereğince, $T$'nin $\tau_1 \ge \tau_2 \ge \cdots > 0$ özdeğerli özvektörlerinden oluşan tam bir $w_1, w_2, \dots$ ortonormal sistemi vardır. $H$ sonsuz boyutlu olduğundan sistem sonsuzdur ve $\tau_k \to 0$'dır. Tanım gereğince $T w = \tau w$, bütün $v$'ler için $\langle w, v \rangle_\rho = \tau \, a(w, v)$ demektir. Demek ki $w$, $\lambda = \frac1\tau$ için bir özfonksiyondur ve hepsini bu yolla elde ederiz. $\lambda_k = \frac{1}{\tau_k}$ ve $\varphi_k = \sqrt{\lambda_k} \, w_k$ olsun. O zaman
$$ \langle \varphi_j, \varphi_k \rangle_\rho = \sqrt{\lambda_j \lambda_k} \, \tau_j \, a(w_j, w_k) , $$
ve bu, $j = k$ için $1$, aksi hâlde $0$'dır. $\varphi_k$'lerin gerdiği uzay $H_0^1(U)$'da, bu uzay da $L^2(U)$'da yoğundur. $\langle \cdot, \cdot \rangle_\rho$'nun normu $L^2(U)$'nun normuna denktir. Demek ki $\varphi_k$'ler tamdır.

*Madde 2.* $u \in H_0^1(U)$ olsun. O zaman $H$'de $d_k = a(u, w_k)$ ile $u = \sum_k d_k w_k$'dir ve $a(u, u) = \sum_k d_k^2$'dir. Seri $L^2(U)$'da da yakınsar, dolayısıyla $c_k \sqrt{\lambda_k} = d_k$'dir. Bu, $\sum_k \lambda_k c_k^2 = a(u, u)$ verir. Tersine, $\sum_k \lambda_k c_k^2 < \infty$ ise $\sum_k \sqrt{\lambda_k} \, c_k w_k$, $H$'de yakınsar. Limiti $H_0^1(U)$'dadır ve $u$'dur, çünkü seri $L^2(U)$'da $u$'ya yakınsar.

*Madde 3.* $T$'nin $H$'deki Rayleigh bölümü $\langle u, u \rangle_\rho / a(u, u)$'dur. @thm:cst-min-max gereğince $\tau_k$, bunun $E$ üzerindeki minimumunun $E$'ler üzerinden maksimumudur ve $w_1, \dots, w_k$'nin gerdiği uzay buna ulaşır. Çarpmaya göre terslerini alın.
:::

İspat, @thm:psv-eigenfunctions teoreminin ispatıdır. İçindeki hiçbir şey $A$'nın ya da $\partial U$'nun pürüzsüz olduğunu kullanmaz.

## Hangi tonlar alçalır?

@eq:eei-minmax formülü iki problemi, hiçbirini çözmeden karşılaştırır.

::: corollary cor:eei-monotone (Özdeğerlerin karşılaştırılması)
1. $\rho$ ve $U$ aynı olmak üzere, bütün $\xi$'ler için $A \xi \cdot \xi \le \tilde A \xi \cdot \xi$ ve hemen her yerde $c \le \tilde c$ olsun. O zaman bütün $k$'ler için $\lambda_k \le \tilde \lambda_k$'dir.
2. $A$, $c$ ve $U$ aynı olmak üzere, $c \ge 0$ ve $\rho \le \tilde \rho$ olsun. O zaman bütün $k$'ler için $\lambda_k \ge \tilde \lambda_k$'dir.
3. $A$, $c$ ve $\rho$ aynı olmak üzere, $\tilde U \subseteq U$ açık ve boş olmayan bir küme olsun. O zaman bütün $k$'ler için $\lambda_k(U) \le \lambda_k(\tilde U)$'dur.
:::

::: proof
1\. ve 2. maddelerde @eq:eei-minmax içindeki oran her $u$ için aynı yönde değişir, dolayısıyla $E$ üzerindeki maksimumlar ve onların minimumu da öyle değişir. 2. maddede $a(u, u) \ge 0$ olduğunu kullanırız. 3. maddede $H_0^1(\tilde U)$'nun, $0$ ile genişletilmiş bir fonksiyonu, aynı integrallerle $H_0^1(U)$'dadır. Demek ki $U$'nun daha çok $E$ uzayı vardır ve minimumu daha büyük değildir.
:::

Daha sert ya da daha küçük davulların tonları daha tiz, daha ağır davullarınki daha pestir. Cevap yalnız birincisi için değil her ton için geçerlidir. $c = 0$ için $\lambda_k^0$, $U$'da $-\Delta$'nın özdeğerleri olsun. Sonuç ve $a_0 |\xi|^2 \le A \xi \cdot \xi \le a_1 |\xi|^2$ şunu verir:
$$ \frac{a_0}{\rho_1} \, \lambda_k^0 \le \lambda_k \le \frac{a_1}{\rho_0} \, \lambda_k^0 . $$ {#eq:eei-two-sided}
$\partial U$ sıfır ölçülü bir kümeyse Weyl yasası (@thm:psv-weyl), $\lambda_k$'nin $k^{2/n}$'nin bir pozitif katı ile bir başka pozitif katı arasında olduğunu gösterir. Aynı biçimde, aynı $U$ üzerinde aynı $\rho$ ile iki operatör için $(1 - \varepsilon) A \xi \cdot \xi \le \tilde A \xi \cdot \xi \le (1 + \varepsilon) A \xi \cdot \xi$ ve $c = \tilde c = 0$ ise bütün özdeğerleri $1 \pm \varepsilon$ çarpanı farkıyla aynıdır. Demek ki özdeğerler, katsayıların pürüzlü olduğu yerde bile kararlıdır.

::: example ex:eei-stiff (Yarılardan biri sertleşir)
$U = (0, 1)$, $\rho = 1$ olsun ve sol yarıda $A = 1$, sağ yarıda $A = \kappa$ olsun. @fig:eei-monotone ilk üç özdeğeri gösteriyor. 1. madde gereğince $\kappa$ ile artarlar. $\kappa = 1$ için $9.870$, $39.48$ ve $88.83$'tür. $\kappa \to \infty$ için sağ yarı, $x = 1$'de sabitlenmiş katı bir çubuk olur. Sol yarı $x = \frac12$'de sabit bir uç hisseder ve $\lambda_k \to 4 k^2 \pi^2$, yani $(0, \frac12)$'nin özdeğerleridir. 3. madde gereğince bu sayılar bütün $\kappa$'lar için üst sınırdır.
:::

::: figure fig:eei-monotone {fig=n11-eei-monotone width=0.85}
$(0, \frac12)$ üzerinde $A = 1$ ve $(\frac12, 1)$ üzerinde $A = \kappa$ olmak üzere, $(0, 1)$ üzerinde $-(A u')' = \lambda u$'nun ilk üç özdeğeri, logaritmik ölçeklerde $\kappa$'ya karşı. Kesikli doğrular $\kappa \to \infty$ için $4 \pi^2$, $16 \pi^2$ ve $36 \pi^2$ limitleridir.
:::

## Pürüzsüz veriler

N9, $-\Delta$'nın özfonksiyonlarının $U$'nun içinde pürüzsüz olduğunu ispatladı ve sınırı bu cilde bıraktı.

::: proposition prop:eei-regularity (Pürüzsüz özfonksiyonlar)
$u$, @eq:eei-weak içindeki gibi bir özfonksiyon olsun.

1. $A$, $c$ ve $\rho$, $U$'da $C^\infty$ sınıfındansa, sıfır ölçülü bir kümede değiştirildikten sonra, $u \in C^\infty(U)$'dur.
2. Ayrıca $\partial U$, $C^\infty$ sınıfındansa ve $A$, $c$ ve $\rho$, $C^\infty(\bar U)$'daysa $u \in C^\infty(\bar U)$'dur ve $\partial U$ üzerinde $u = 0$'dır.
:::

::: proof
$u \in H_0^1(U)$ fonksiyonu $-\operatorname{div}(A \nabla u) + (c - \lambda \rho) u = 0$'ın bir zayıf çözümüdür. $0$ sağ tarafı pürüzsüzdür. Demek ki 1. madde @thm:edq-interior-smooth teoremi, 2. madde @cor:edq-smooth sonucudur. Sınır değeri @thm:esb-trace-kernel gereğince $0$'dır.
:::

Hüner, $\lambda \rho u$'yu sol tarafa koymaktır. Bölüm 4'ün teoremleri son katsayının işaretini sormaz. $A$ sıçrarsa $\nabla u$ da sıçrayabilir ve Bölüm 9 geriye ne kaldığını gösterir: özfonksiyonlar bütün sınırlı $A$'lar için Hölder süreklidir.

$\lambda_1$ basit midir? Bağlantılı bir kümede $-\Delta$ için, @prop:psv-first gereğince, basittir. Bağlantılı bir kümede aynısı bu kısmın her operatörü için doğrudur (@exr:eei-simple).

::: check chk:eei-symmetric
1. @thm:eei-spectrum teoreminin ispatı, $A$'nın simetrik olduğunu nerede kullanır?
2. $U$ bir disk, $A = I$ ve $c = 0$ olsun. Küçük bir delikte $\rho = 1$ yerine $\rho = 100$ koyuyoruz. Yeni $\lambda_1$ için, her delik için geçerli sınırlar verin.
3. @cor:eei-monotone sonucunun 2. maddesi neden $c \ge 0$ gerektirir? Sabit $c$ ve $\rho$ fonksiyonlarıyla bir örnek verin.
4. $(0, 1)^2$ karesinin sınırı pürüzsüz değildir. Özfonksiyonları kapanış üzerinde pürüzsüz müdür?
:::

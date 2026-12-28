---
title: "Min-maks ilkesi"
source: content/N12-spectral-theory/09-min-max/02-mmax-principle.md
source_hash: "4194c7df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $A$, $\mathcal{H}$'de öz-eşleniktir ve $m$ ile alttan sınırlıdır; kapalı formu $Q(A)$ üzerindeki $q$'dur. $k \ge 1$ için şöyle olsun:
$$ \mu_k(A) = \inf_{L} \, \sup \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in L , \ u \ne 0 \Big\} , $$ {#eq:mmax-mu}
burada $L$, $Q(A)$'nın $k$ boyutlu alt uzaylarını dolaşır ve böyle bir alt uzay yoksa $\mu_k(A) = \infty$'dur. $\Sigma = \inf \sigma_{ess}(A)$ olsun; $\sigma_{ess}(A) = \emptyset$ ise $\Sigma = \infty$ olsun.

@thm:qfrm-representation teoreminin 3. maddesi ve @prop:spub-integral gereğince $q(u) = \int (t - m) \, d\mu_u(t) + m \lVert u \rVert^2$'dir, yani
$$ q(u) = \int t \, d\mu_u(t) \qquad (u \in Q(A)) . $$ {#eq:mmax-form-measure}
$\mu_u(\Omega) = \lVert E(\Omega) u \rVert^2$ olduğundan bu, $t \in \mathbb{R}$ için iki eşitsizlik verir. $u \in \operatorname{ran} E((-\infty, t])$ ise $\mu_u$, $[m, t]$ üzerinde taşınır, dolayısıyla $\int s^2 \, d\mu_u(s) < \infty$, $u \in D(A)$ ve $q(u) \le t \lVert u \rVert^2$'dir. $u \in Q(A)$ ve $E((-\infty, t)) u = 0$ ise $\mu_u$, $[t, \infty)$ üzerinde taşınır ve $q(u) \ge t \lVert u \rVert^2$'dir.

@def:essp-essential gereğince $\Sigma$'nın altında yalnızca sonlu katlılıklı yalıtılmış özdeğerler vardır. Her $t < \Sigma$ için bunların yalnızca sonlu tanesi $t$'nin altındadır, çünkü $[m, t]$'deki bir yığılma noktası, @prop:essp-characterization önermesinin 3. maddesi gereğince $\sigma_{ess}(A)$'da olurdu. Demek ki onları artan sırada, katlılıklarıyla sıralarız:
$$ \lambda_1 \le \lambda_2 \le \cdots < \Sigma , $$ {#eq:mmax-list}
bu, sonlu ya da sonsuz bir listedir. $t < \Sigma$ için $E((-\infty, t])$, $\le t$ olan özdeğerlerin özizdüşümlerinin toplamıdır (@prop:spub-spectrum-support önermesinin 2. maddesi), dolayısıyla rankı, $\lambda_j \le t$ olan $j$'lerin sayısıdır; $E((-\infty, t))$'ninki de $\lambda_j < t$ olanların sayısıdır.

::: theorem thm:mmax-min-max (Min-maks ilkesi)
$A$, öz-eşlenik ve alttan sınırlı olsun, listesi @eq:mmax-list olsun. Her $k \ge 1$ için:

1. listenin en az $k$ terimi varsa $\mu_k(A) = \lambda_k$'dir ve @eq:mmax-mu içindeki infimuma, $\lambda_1, \ldots, \lambda_k$ için $k$ ortonormal özvektörün gerdiği uzayda ulaşılır;
2. listenin $k$'den az terimi varsa $\mu_k(A) = \Sigma$'dır.

Demek ki $\mu_1(A) \le \mu_2(A) \le \cdots$, $\mu_1(A) = \inf \sigma(A)$'dır ve $k \to \infty$ iken $\mu_k(A) \to \Sigma$'dır.
:::

::: proof
*İki sınır.* $t \in \mathbb{R}$ olsun. $\operatorname{ran} E((-\infty, t])$'nin boyutu en az $k$ ise onun $k$ boyutlu bir $L$ alt uzayını alın. O zaman $L \subset D(A) \subset Q(A)$ ve $L$ üzerinde $q(u) \le t \lVert u \rVert^2$'dir, dolayısıyla $\mu_k(A) \le t$'dir. $\operatorname{ran} E((-\infty, t))$'nin boyutu $k$'den küçükse, $L \subset Q(A)$'nın boyutu $k$ olsun. $L$'den bu görüntüye giden $u \mapsto E((-\infty, t)) u$ doğrusal dönüşümünün sıfırdan farklı bir çekirdeği vardır, dolayısıyla bir $u \in L$, $u \ne 0$ için $E((-\infty, t)) u = 0$ ve $q(u) \ge t \lVert u \rVert^2$'dir. Demek ki böyle her $L$ üzerindeki supremum en az $t$'dir ve $\mu_k(A) \ge t$'dir.

*Madde 1.* $t = \lambda_k$ olsun. $E((-\infty, \lambda_k])$'nin rankı en az $k$'dir ve $E((-\infty, \lambda_k))$'nin rankı en çok $k - 1$'dir, çünkü $\lambda_k$'nin altında yalnızca $\lambda_1, \ldots, \lambda_{k-1}$ bulunabilir. İki sınır $\mu_k(A) = \lambda_k$ verir. Özvektörlerin gerdiği $L$ uzayında $u = \sum_j c_j e_j$ için $q(u) = \sum_j \lambda_j |c_j|^2 \le \lambda_k \lVert u \rVert^2$'dir, dolayısıyla $L$ üzerindeki supremum $\lambda_k$'dir.

*Madde 2.* Listenin $K < k$ terimi olsun. $t < \Sigma$ için $E((-\infty, t))$'nin rankı en çok $K$'dir, dolayısıyla $\mu_k(A) \ge t$ ve $\mu_k(A) \ge \Sigma$'dır. $\Sigma < \infty$ ise $\Sigma \in \sigma_{ess}(A)$'dır, çünkü bu küme kapalıdır. $t > \Sigma$ ve $\varepsilon = t - \Sigma$ için $(\Sigma - \varepsilon, \Sigma + \varepsilon)$ aralığı $(-\infty, t]$'nin içindedir ve @prop:essp-characterization önermesinin 2. maddesi gereğince $E((\Sigma - \varepsilon, \Sigma + \varepsilon))$'un rankı sonsuzdur. Demek ki $\mu_k(A) \le t$ ve $\mu_k(A) \le \Sigma$'dır.

*Geri kalanı.* $\lambda_k$'ler artar ve $\Sigma$'nın altında kalır, dolayısıyla $\mu_k$'ler artar. Liste boşsa $\sigma(A) \subset [\Sigma, \infty)$ ve $\mu_1 = \Sigma = \inf \sigma(A)$'dır; değilse $\mu_1 = \lambda_1 = \inf \sigma(A)$'dır. Liste sonluysa büyük $k$ için $\mu_k = \Sigma$'dır. Sonsuzsa, yukarıda gösterildiği gibi, her $t < \Sigma$ için yalnızca sonlu sayıda $\lambda_j$, $t$'nin altındadır. Demek ki büyük $k$ için $\lambda_k \ge t$'dir ve $\lambda_k \to \Sigma$'dır; $\Sigma = \infty$ iken de böyledir.
:::

Buna **yarı sınırlı operatörler için min-maks ilkesi** (min-max principle for semibounded operators) denir. Kompakt durumda bu, @thm:cst-min-max teoremidir: kompakt öz-eşlenik bir $T$ için ilkeyi $-T$'ye uygulayın; $\sigma_{ess}(-T) \subset \{0\}$'dır ve $\mu_k(-T)$'ler, $T$'nin işareti değiştirilmiş pozitif özdeğerleridir ya da $0$'dır. Sonlu boyutta bu, @thm:man-courant-fischer teoremidir. @eq:mmax-mu formülünde özvektörlerin adı geçmez: $Q(A)$'daki doğrusal bağımsız herhangi $k$ fonksiyon $\mu_k(A)$'yı üstten sınırlar ve $\mu_k(A) < \Sigma$, $A$'nın $\Sigma$'nın altında en az $k$ özdeğeri olduğu anlamına gelir (@fig:mmax-principle).

::: figure fig:mmax-principle {fig=n12-mmax-principle width=0.95}
$A = -\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$'in min-maks değerleri. (a) Spektrum: $-4$ ve $-1$ özdeğerleri ve $[0, \infty)$ esas spektrumu. (b) $k$'ye karşı $\mu_k(A)$: $\mu_1 = -4$ ve $\mu_2 = -1$ özdeğerdir ve her $k \ge 3$ için $\mu_k = \Sigma = 0$'dır.
:::

Kompakt destekli pürüzsüz fonksiyonlar, form tanım kümesinin tamamından daha kolay deneme fonksiyonlarıdır ve formun herhangi bir öz tanım kümesi iş görür.

::: proposition prop:mmax-core (Formun bir öz tanım kümesi üzerinde min-maks)
$C$, $q$ formunun bir öz tanım kümesi olsun. O zaman her $k \ge 1$ için
$$ \mu_k(A) = \inf_{L \subset C, \ \dim L = k} \, \sup \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in L , \ u \ne 0 \Big\} . $$
:::

::: proof
Sağ tarafa $\mu_k^C$ diyelim. $C \subset Q(A)$ olduğundan $\mu_k^C \ge \mu_k(A)$'dır. Tersine, $L \subset Q(A)$'nın boyutu $k$, bir ortonormal tabanı $u_1, \ldots, u_k$ ve @eq:mmax-mu içindeki supremumu $s$ olsun. $\delta > 0$ için, @def:qfrm-closed tanımındaki form normunda $\lVert v_j - u_j \rVert_q < \delta$ olan $v_j \in C$ seçin. $|c| = 1$ olan $c \in \mathbb{C}^k$ için $u = \sum_j c_j u_j$ ve $v = \sum_j c_j v_j$ olsun. O zaman $\lVert u \rVert = 1$'dir ve Cauchy-Schwarz gereğince $\lVert v - u \rVert \le \lVert v - u \rVert_q \le \sqrt{k} \, \delta$'dır. Demek ki $\delta < k^{-1/2}$ için $v \ne 0$'dır ve $v_j$'ler, $C$'nin $k$ boyutlu bir $L'$ alt uzayını gerer. $M = \max_j \lVert u_j \rVert_q$ ile $\lVert u \rVert_q \le \sqrt k M$'dir ve
$$ \big| \lVert v \rVert_q^2 - \lVert u \rVert_q^2 \big| \le \sqrt k \, \delta \big( 2\sqrt k M + \sqrt k \, \delta \big) , \qquad \big| \lVert v \rVert^2 - 1 \big| \le \sqrt k \, \delta \big( 2 + \sqrt k \, \delta \big) . $$
$q(w) = \lVert w \rVert_q^2 - (1 - m) \lVert w \rVert^2$ olduğundan $q(v) / \lVert v \rVert^2$ oranı, $\delta \to 0$ iken, $c$'ye göre düzgün olarak $q(u) \le s$'ye yakınsar. $\varepsilon > 0$ olsun. Küçük $\delta$ için $L'$ üzerindeki supremum en çok $s + \varepsilon$'dur ve $\mu_k^C \le s + \varepsilon$'dur. $L$ üzerinden infimum almak ve $\varepsilon \to 0$ yapmak $\mu_k^C \le \mu_k(A)$ verir.
:::

@thm:qfrm-representation teoreminin 2. maddesi gereğince $C = D(A)$, formun bir öz tanım kümesidir ve o zaman $q(u) = \langle u, A u \rangle$'dur. Demek ki deneme fonksiyonları, @ex:mmax-gaussian örneğinde hidrojen için olduğu gibi, $D(A)$'dan alınabilir. $-\Delta_U$ için $C_c^\infty(U)$ kümesi, @def:qfrm-dirichlet-laplacian gereğince formun bir öz tanım kümesidir. Formun öz tanım kümesi olmayan yoğun bir alt uzay başka sayılar verebilir (@exr:mmax-core).

::: check chk:mmax-principle
1. $A$, $L^2(0, 1)$ üzerinde $x$ ile çarpma olsun. $\Sigma$'yı ve bütün $\mu_k(A)$'ları bulun ve @eq:mmax-mu içindeki infimuma hiçbir zaman ulaşılmadığını gösterin.
2. $A$'nın rezolventi kompakt olsun. $\mu_k(A) \to \infty$ olduğunu gösterin.
:::

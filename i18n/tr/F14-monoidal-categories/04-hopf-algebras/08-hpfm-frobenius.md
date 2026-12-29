---
title: Sonlu dualite ve Frobenius cebirleri
source: content/F14-monoidal-categories/04-hopf-algebras/08-hpfm-frobenius.md
source_hash: "3f8d1f55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grup üzerindeki fonksiyonların $K^G$ cebiri, $K[G]$'nin dual uzayıdır: $G$ üzerinde bir fonksiyon, $K[G]$ üzerinde bir doğrusal formdur. Çarpımı $K[G]$'nin koçarpımından, koçarpımı ise çarpımdan gelir. Sonlu boyutlu her Hopf cebirinin böyle bir eşi var mıdır?

## Dual Hopf cebiri

$H$, [[dual-space|dual uzayı]] $H^*$ olan sonlu boyutlu bir Hopf cebiri olsun. $f, f' \in H^*$ için $f \otimes f'$, $H \otimes H$ üzerindeki $x \otimes y \mapsto f(x) f'(y)$ formu olsun. Bu, $H^* \otimes H^*$ ile $(H \otimes H)^*$'ı özdeşleştirir, çünkü dual tabanların bir çarpımını dual bir tabana gönderir.

::: theorem thm:hpfm-dual (Bir Hopf cebirinin duali)
$H$ sonlu boyutlu bir Hopf cebiri olsun. O zaman $H^*$; çarpımı, koçarpımı ve antipodu
$$ (f f')(x) = \sum f(x_1) f'(x_2) , \qquad \Delta(f)(x \otimes y) = f(xy) , \qquad S(f) = f \circ S , $$ {#eq:hpfm-dual}
birimi $\varepsilon$ ve kobirimi $f \mapsto f(1)$ olan bir Hopf cebiridir. $H \to H^{**}$ değerlendirmesi bir Hopf cebiri izomorfizmasıdır. $H^*$, ancak ve ancak $H$ kodeğişmeli ise değişmelidir.
:::

::: proof
$H^* \otimes H^* \otimes H^*$'ın iki elemanı, bütün $x \otimes y \otimes z$'ler üzerindeki değerleri aynıysa eşittir. Bu yüzden her aksiyomun değerlerine bakarız. $\Delta(f) = \sum f_1 \otimes f_2$ ise @eq:hpfm-dual, $f(xy) = \sum f_1(x) f_2(y)$ olduğunu söyler.

- *Cebir.* Çarpım, $\operatorname{Hom}(H, K)$'nin birimi $\varepsilon$ olan evrişimidir (@prop:hpfm-convolution).
- *Kocebir.* Kobirleşme yasasının her iki yanının değeri $f(xyz)$'dir. Kobirim yasaları $\sum f_1(1) f_2(x) = f(1x) = f(x)$ ve $\sum f_1(x) f_2(1) = f(x)$'tir.
- *Bicebir.* $H$'nin aksiyomları gereğince $\Delta(f f')$'nün $x \otimes y$ üzerindeki değeri şudur:
$$ \begin{aligned} (f f')(xy) &= \sum f(x_1 y_1) f'(x_2 y_2) = \sum f_1(x_1) f_2(y_1) f'_1(x_2) f'_2(y_2) \\ &= \sum (f_1 f'_1)(x) \, (f_2 f'_2)(y) , \end{aligned} $$
ve bu, $\Delta(f) \Delta(f')$'nün değeridir. $\varepsilon(xy) = \varepsilon(x) \varepsilon(y)$ eşitliği, $H^*$'ın $\varepsilon$ biriminin grup benzeri olduğunu söyler. $(f f')(1) = f(1) f'(1)$ ve $\varepsilon(1) = 1$ olduğundan kobirim çarpımları ve birimleri korur.
- *Antipot.* $\sum S(f_1) f_2$'nin $x$ üzerindeki değeri $\sum f_1(S(x_1)) f_2(x_2) = f\bigl( \sum S(x_1) x_2 \bigr) = \varepsilon(x) f(1)$'dir. Bu, $f$'nin kobirimi çarpı birimdir. Öbür eşitlik aynıdır.

Değerlendirme $x$'i $f \mapsto f(x)$ formuna gönderir ve sonlu boyutta birebir örtendir. $x$ ve $y$'nin görüntülerinin çarpımı $f$'yi $\sum f_1(x) f_2(y) = f(xy)$'ye gönderir. $x$'in görüntüsünün koçarpımı $f \otimes f'$'yü $(f f')(x) = \sum f(x_1) f'(x_2)$'ye gönderir. $1$'in görüntüsü $f \mapsto f(1)$'dir, yani $H^*$'ın kobirimi, dolayısıyla $H^{**}$'ın birimidir. $H^{**}$'ın kobirimi, $H^*$'ın $\varepsilon$ birimindeki değerdir ve $x$'in görüntüsü için bu $\varepsilon(x)$'tir. Demek ki değerlendirme bir bicebir dönüşümüdür ve @thm:hpfm-antipode gereğince $S$'yi korur.

$H$ kodeğişmeli ise @eq:hpfm-dual gereğince $f f' = f' f$ olur. Tersine, $H^*$ değişmeli olsun. O zaman bütün $f$ ve $f'$ için $f \otimes f'$'nün $\Delta(x)$ ve $\sigma(\Delta(x))$ üzerindeki değerleri aynıdır, dolayısıyla bu ikisi eşittir.
:::

$H = K[G]$ için @ex:hpfm-antipodes örneğindeki $K^G$ Hopf cebirini elde ederiz. Bazı gruplar için dual yine bir grup cebiridir. Bu, @sec:hpfm-opening kısmındaki $\mathbb{C}^4$ ile olan izomorfizmayı açıklar.

::: proposition prop:hpfm-fourier (Sonlu bir Abel grubunun karakterleri)
$G$, $|G|$ tane farklı $G \to K^\times$ homomorfizması olan sonlu bir Abel grubu olsun. Bunlar, fonksiyonların çarpımı altında bir $\widehat{G}$ grubu oluşturur. Şu dönüşüm
$$ K[G] \to K^{\widehat{G}} , \qquad g \mapsto (\chi \mapsto \chi(g)) , $$
bir Hopf cebiri izomorfizmasıdır; $\chi \mapsto \chi$ olan $K[\widehat{G}] \to K^G$ doğrusal dönüşümü de öyledir.
:::

::: proof
$f \in K^G$ olsun. O zaman $\Delta(f) = f \otimes f$, $f(gh) = f(g) f(h)$ demektir ve kobirim koşulu $f(1) = 1$'dir. Demek ki $K^G$'nin grup benzeri elemanları $G \to K^\times$ homomorfizmalarıdır. @prop:hpfm-grouplike gereğince bunlar bağımsızdır. Bunlardan $|G| = \dim K^G$ tane vardır, dolayısıyla $\widehat{G}$, $K^G$'nin bir tabanıdır. $K[\widehat{G}] \to K^G$ dönüşümü birebir örtendir ve çarpımları korur. $\chi$ her iki tarafta da grup benzeri olduğundan koçarpımları ve kobirimleri de korur. Demek ki bir Hopf cebiri izomorfizmasıdır. Onun duali, $(K^G)^* \cong K[G]$'den $K[\widehat{G}]^* = K^{\widehat{G}}$'ye bir izomorfizmadır ve $g$'yi $\chi \mapsto \chi(g)$ fonksiyonuna gönderir.
:::

$\mathbb{C}$ üzerinde $\mathbb{Z}/4$ için bu, @sec:hpfm-opening kısmındaki $F$ dönüşümüdür. $K^{\widehat{G}}$ cebiri yalnızca $|G|$ sayısına bağlıdır. $\widehat{G}$ grubu onun koçarpımı için gerekir.

## Kendi duali olan cebirler

Matris cebirinin, çarpıma bir bicebirdeki gibi uymayan bir $\Delta(e_{ij}) = \sum_k e_{ik} \otimes e_{kj}$ koçarpımı vardır. Başka bir biçimde uyar mı? $a, b \in M_n(K)$ için $\Delta(ab) = a \Delta(b) = \Delta(a) b$ olduğu bulunur; burada $a(u \otimes v) b = au \otimes vb$'dir. Bu kısmın geri kalanının konusu budur.

::: definition def:hpfm-frobenius (Frobenius cebiri)
Bir **Frobenius cebiri** (Frobenius algebra), çekirdeği 0 dışında hiçbir sol ideal içermeyen bir $\tau \colon A \to K$ doğrusal formu olan sonlu boyutlu bir $A$ cebiridir.
:::

$A^*$ dual uzayı, $(af)(x) = f(xa)$ ile $A$ üzerinde bir sol modüldür. Bir $\Phi \colon A \to A^*$ modül dönüşümü $\tau = \Phi(1)$ ile belirlenir, çünkü $\Phi(a) = a \tau$, $x \mapsto \tau(xa)$ formudur.

::: theorem thm:hpfm-frobenius (Bir Frobenius cebirinin üç betimlemesi)
$A$ sonlu boyutlu bir cebir ve $\tau \colon A \to K$ bir doğrusal form olsun. Aşağıdakiler denktir.

1. $\tau$'nun çekirdeği 0 dışında hiçbir sol ideal içermez.
2. $a \mapsto a \tau$ olan $A \to A^*$ modül dönüşümü bir izomorfizmadır.
3. $A$ üzerinde, kobirimi $\tau$ olan ve bütün $a, b \in A$ için $\Delta(ab) = a \Delta(b) = \Delta(a) b$ eşitliğini sağlayan bir $\Delta$ koçarpımı vardır.
:::

::: proof
*1 ve 2 denktir.* Bir $a$ elemanı, ancak ve ancak bütün $x$'ler için $\tau(xa) = 0$ ise, yani $Aa$ sol ideali $\ker \tau$ içinde ise $a \mapsto a \tau$'nun çekirdeğindedir. Demek ki 1, dönüşümün birebir olduğunu söyler. $\dim A = \dim A^*$ olduğundan bu, birebir örten demektir.

*3'ten 1'e.* $\Delta(1) = \sum_i u_i \otimes v_i$ olsun ve $a$, $\tau(L) = 0$ olan bir $L$ sol idealinde olsun. O zaman $\Delta(a) = \Delta(1) a = \sum_i u_i \otimes v_i a$ olur. Kobirim yasası gereğince $a = \sum_i u_i \tau(v_i a)$'dır. Bu 0'dır, çünkü $v_i a \in L$'dir.

*2'den 3'e.* $(x, y) \mapsto \tau(xy)$ çift doğrusal formunun şu özelliği vardır: bütün $x$'ler için $\tau(xy) = 0$ eşitliğini yalnızca $y = 0$ sağlar. Demek ki form dejenere değildir. $A$'nın bir $v_1, \dots, v_n$ tabanını ve $\tau(v_i u_j) = \delta_{ij}$ olan $u_1, \dots, u_n$ tabanını alın. Bütün $a \in A$ için
$$ a = \sum_i u_i \, \tau(v_i a) , \qquad a = \sum_i \tau(a u_i) \, v_i , $$ {#eq:hpfm-dual-bases}
olur, çünkü birinci eşitlik $a = u_j$ için, ikincisi ise $a = v_j$ için geçerlidir. $c = \sum_i u_i \otimes v_i$ olsun. $ac = ca$ olduğunu iddia ediyoruz. Birinci formülü $a u_i$ için, sonra ikincisini $v_j a$ için kullanın:
$$ ac = \sum_i a u_i \otimes v_i = \sum_{i, j} u_j \, \tau(v_j a u_i) \otimes v_i = \sum_j u_j \otimes v_j a = ca . $$
$\Delta(a) = ac = ca$ olarak tanımlayın. O zaman $\Delta(ab) = a(bc) = a \Delta(b)$ ve $\Delta(ab) = (ca) b = \Delta(a) b$ olur. Kobirim yasaları @eq:hpfm-dual-bases eşitlikleridir. Kobirleşme yasasında her iki yan, birinci çarpan üzerinde soldan $a$ ile çarpmayı koruyan bir dönüşümdür. Dolayısıyla onları 1'de karşılaştırmak yeterlidir:
$$ \sum_i \Delta(u_i) \otimes v_i = \sum_i c u_i \otimes v_i = \sum_{i, j} u_j \otimes v_j u_i \otimes v_i = \sum_j u_j \otimes v_j c = \sum_j u_j \otimes \Delta(v_j) . $$
:::

@fig:hpfm-frobenius içinde iki eşitlik, bir tek şeklin üç resmidir.

::: figure fig:hpfm-frobenius {fig=f14-hpfm-frobenius width=0.95}
Frobenius yasası $a \Delta(b) = \Delta(ab) = \Delta(a) b$. Bir koçarpım ile bir çarpım arasındaki bir ip bir yandan öbür yana kayabilir. Üç resmin hepsinde, üstte iki ucu ve altta iki ucu olan aynı bağlantılı şekil vardır.
:::

::: example ex:hpfm-frobenius (Üç Frobenius cebiri)
1. *Matrisler.* $\tau$, $M_n(K)$ üzerindeki iz olsun. $v_{ij} = e_{ij}$ ve $u_{ij} = e_{ji}$ tabanları $\tau(v_{ij} u_{kl}) = \delta_{ik} \delta_{jl}$ eşitliğini sağlar. Demek ki $c = \sum_{i, j} e_{ji} \otimes e_{ij}$ ve $\Delta(e_{ij}) = e_{ij} c = \sum_k e_{ik} \otimes e_{kj}$ olur. $n \ge 2$ için iz çarpımları korumaz, çünkü $\tau(e_{12} e_{21}) = 1$ ve $\tau(e_{12}) = 0$'dır. Dolayısıyla bu bir bicebir değildir.
2. *Grup cebirleri.* $g = 1$ için $\tau(g) = 1$, $g \neq 1$ için $\tau(g) = 0$ olsun. $g^{-1}$ tabanı $g$ tabanının dualidir ve $\Delta(h) = \sum_g h g^{-1} \otimes g$ olur. Bu, $h \otimes h$ koçarpımı değildir.
3. *Kesilmiş polinomlar.* $A = K[x]/(x^n)$ olsun ve $\tau$, $x^{n - 1}$'in katsayısını versin. Sıfırdan farklı bir ideal $x^{n - 1}$'i içerir, dolayısıyla koşul 1 sağlanır. Burada $\Delta(1) = \sum_i x^i \otimes x^{n - 1 - i}$'dir. $n = 2$ için bu, $\tau(a + bx) = b$ ile $\Delta(1) = x \otimes 1 + 1 \otimes x$'tir ve $\mu(\Delta(1)) = 2x$ olur.
:::

Her cebirin bu türden olduğu doğru değildir. $A = K[x, y]/(x^2, xy, y^2)$ içinde $x$ ve $y$'nin gerdiği düzlemin her alt uzayı bir idealdir. Boyutu 3 olan $A$ uzayında bir doğrusal formun çekirdeğinin boyutu en az 2'dir, dolayısıyla çekirdek bu düzlemle sıfırdan farklı bir idealde kesişir.

Koşul 3'ün aksiyomları yine resimlerdir, dolayısıyla bir *Frobenius monoidi*, simetri olmadan her monoidal kategoride anlamlıdır. Sonlu boyutlu her Hopf cebiri aynı zamanda bir Frobenius cebiridir ve Bölüm 9 bunu ispatlar.

::: check chk:hpfm-frobenius
1. $K[x]/(x^3)$ üzerindeki $\tau$ için $1, x, x^2$'nin dual tabanı nedir?
2. $K[x]/(x^2)$ üzerindeki $\tau(a + bx) = a$ formu bir Frobenius formu mudur?
3. $G$, $S_3$ simetrik grubu ve $K = \mathbb{C}$ ise hangi $x \in K^G$ için $\Delta(x) = x \otimes x$ olur?
:::

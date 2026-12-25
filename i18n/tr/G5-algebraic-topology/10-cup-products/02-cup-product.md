---
title: "Kup çarpımı"
source: content/G5-algebraic-topology/10-cup-products/02-cup-product.md
source_hash: "325eaecb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım boyunca $R$, $\mathbb{Z}$, $\mathbb{Z}/2$ ya da bir cisim gibi, birim elemanı $1$ olan değişmeli bir halkadır. Değerleri $R$'de olan kozincirler, @def:coh-cohomology tanımının $R$ değişmeli grubu için verdiği kozincirlerdir.

## Ön yüzler ve arka yüzler

$\sigma \colon \Delta^n \to X$ bir tekil simpleks olsun ve $\Delta^n$'nin $e_i$ köşesi için $v_i$ yazın. $0 \le i_0 < \cdots < i_k \le n$ indisleri için
$$ \sigma | [v_{i_0}, \ldots, v_{i_k}] = \sigma \circ [e_{i_0}, \ldots, e_{i_k}] , $$
Kısım 6.3'teki $[e_{i_0}, \ldots, e_{i_k}] \colon \Delta^k \to \Delta^n$ afin dönüşümüyle, bir tekil $k$-simpleks olsun. $n = p + q$ için $\sigma$'nın ön $p$-yüzü $\sigma | [v_0, \ldots, v_p]$, arka $q$-yüzü $\sigma | [v_p, \ldots, v_{p+q}]$'dur. $v_p$ köşesi ikisinde de vardır (@fig:cup-front-back).

::: definition def:cup-cup (Kup çarpımı) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
$\varphi \in C^p(X; R)$ ve $\psi \in C^q(X; R)$ olsun. $\varphi \smile \psi \in C^{p+q}(X; R)$ **kup çarpımı** (cup product), her $\sigma$ tekil $(p+q)$-simpleksi için
$$ (\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) $$ {#eq:cup-cup}
olan kozincirdir; çarpım $R$'de alınır. Bir $X$ Delta kompleksi için aynı formül simpleksel kozincirlerin kup çarpımını tanımlar. Orada $x \in X_{p+q}$'nun ön yüzü $d_{p+1} \cdots d_{p+q} x$, arka yüzü ise $d_0^{\, p} x$, yani $p$ kez uygulanan $d_0$ yüzüdür.
:::

::: figure fig:cup-front-back {fig=g5-cup-front-back width=0.85}
Köşeleri $v_0$, $v_1$, $v_2$ olan bir $\sigma$ $2$-simpleksi üzerinde iki $1$-kozincirin kup çarpımı. $[v_0, v_1]$ ön yüzü $\alpha$'ya, $[v_1, v_2]$ arka yüzü $\beta$'ya girer ve $(\alpha \smile \beta)(\sigma) = \alpha([v_0, v_1]) \, \beta([v_1, v_2])$'dir. Üçüncü ayrıt $[v_0, v_2]$ kullanılmaz.
:::

$p = q = 0$ için formül, noktalar üzerindeki fonksiyonların noktasal çarpımıdır. Her noktadaki değeri $1$ olan $1$ $0$-kozinciri bir birim elemandır: $(1 \smile \varphi)(\sigma) = 1 \cdot \varphi(\sigma)$ ve ayrıca $\varphi \smile 1 = \varphi$'dir. Çarpım $R$ üzerinde çift doğrusaldır. Kozincirler üzerinde birleşmelidir, çünkü $((\varphi \smile \psi) \smile \omega)(\sigma)$ ve $(\varphi \smile (\psi \smile \omega))(\sigma)$'nın ikisi de şuna eşittir:
$$ \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \omega(\sigma | [v_{p+q}, \ldots, v_{p+q+s}]) . $$
Kozincirler üzerinde değişmeli değildir: $1$-kozincirler için $\varphi \smile \psi$, $\varphi$'yi birinci ayrıt üzerinde ve $\psi$'yi ikinci ayrıt üzerinde okur, $\psi \smile \varphi$ ise onları ters sırada okur.

## Leibniz formülü

@eq:coh-coboundary ile verilen kosınır $\delta \varphi = \varphi \circ \partial$'dır, dolayısıyla $(\delta \varphi)(\sigma) = \sum_i (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{n}])$'dir; burada şapka, $v_i$'nin atlandığı anlamına gelir.

::: proposition prop:cup-leibniz (Leibniz formülü) {lean="none: the statement uses singular cochains, which Mathlib does not have"}
$\varphi \in C^p(X; R)$ ve $\psi \in C^q(X; R)$ için
$$ \delta (\varphi \smile \psi) = \delta \varphi \smile \psi + (-1)^p \, \varphi \smile \delta \psi . $$ {#eq:cup-leibniz}
Aynısı bir Delta kompleksi üzerindeki simpleksel kozincirler için de geçerlidir.
:::

::: proof
$\sigma$, $p + q + 1$ boyutlu bir tekil simpleks olsun. @eq:cup-cup gereğince
$$ (\delta \varphi \smile \psi)(\sigma) = \sum_{i=0}^{p+1} (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+1}]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}]) , $$
$$ (-1)^p (\varphi \smile \delta \psi)(\sigma) = \sum_{i=p}^{p+q+1} (-1)^i \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, \hat{v}_i, \ldots, v_{p+q+1}]) . $$
İkinci satırda $(-1)^p (-1)^{i-p}$ işareti $(-1)^i$'dir. Birinci toplamın $i = p + 1$ terimi ve ikinci toplamın $i = p$ terimi, ters işaretlerle $\pm \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}])$'dir, dolayısıyla birbirini götürür. Birinci toplamdaki $i \le p$ terimleri ön yüzün bir köşesini atlar. İkinci toplamdaki $i \ge p + 1$ terimleri arka yüzün bir köşesini atlar. Bunların hepsi birlikte $\sum_{i=0}^{p+q+1} (-1)^i (\varphi \smile \psi)(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+q+1}])$, yani $\delta(\varphi \smile \psi)(\sigma)$'dır. Bir Delta kompleksi için ispat, $d_i$ yüz dönüşümleriyle aynı hesaptır.
:::

$\varphi$ ve $\psi$ koçevrim ise @eq:cup-leibniz $\delta(\varphi \smile \psi) = 0$ verir, dolayısıyla iki koçevrimin çarpımı bir koçevrimdir. $\varphi$ bir koçevrim ve $\psi = \delta \eta$ ise $\varphi \smile \delta \eta = \pm \delta(\varphi \smile \eta)$ bir kosınırdır. Aynı biçimde, bir $\psi$ koçevrimi için $\delta \eta \smile \psi = \delta(\eta \smile \psi)$'dir. Demek ki $\varphi \smile \psi$'nin sınıfı yalnızca $\varphi$ ve $\psi$'nin sınıflarına bağlıdır ve
$$ [\varphi] \smile [\psi] = [\varphi \smile \psi] $$
iyi tanımlı bir $H^p(X; R) \times H^q(X; R) \to H^{p+q}(X; R)$ çarpımıdır.

## Kohomoloji halkası

Bir dereceli halka, değişmeli grupların bir direkt toplamı olan ve $A^p A^q \subseteq A^{p+q}$ koşulunu sağlayan bir $A = \bigoplus_{n \ge 0} A^n$ halkasıdır. $A^n$'nin elemanları $n$ dereceli homojen elemanlardır ve $|a| = n$ yazarız.

::: definition def:cup-ring (Kohomoloji halkası) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
Bir $X$ uzayının, katsayıları $R$'de olan **kohomoloji halkası** (cohomology ring), sınıfların kup çarpımını çift doğrusal olarak genişleten çarpımla,
$$ H^*(X; R) = \bigoplus_{n \ge 0} H^n(X; R) , $$
dereceli halkasıdır. Birim elemanı olan bir $A$ dereceli halkası, her $a \in A^p$ ve $b \in A^q$ için $a b = (-1)^{p q} \, b a$ ise bir **dereceli değişmeli halka**dır (graded commutative ring).
:::

Bir $(X, A)$ çifti için $H^*(X, A; R)$ bağıl halkası aynı biçimde oluşturulur. Dereceli halkaların bir homomorfizması dereceleri, toplamları, çarpımları ve birim elemanı korur. $\mathbb{Z}$ üzerinde $H^*(X) = H^*(X; \mathbb{Z})$ yazarız. Bir vektör uzayının $\Lambda V$ dış cebiri (@def:wedge-exterior-algebra), @prop:wedge-product-rules önermesinin 2. maddesi gereğince dereceli değişmelidir. $x$'in derecesi çift olmak üzere bir $R[x]$ polinom halkası dereceli değişmelidir; $x$'in derecesi ne olursa olsun $\mathbb{Z}/2[x]$ de öyledir.

::: theorem thm:cup-properties (Kup çarpımının özellikleri) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$R$, birim elemanı $1$ olan değişmeli bir halka olsun.

1. *Halka.* $H^*(X; R)$, birim elemanı $1$ kozincirinin sınıfı olan birleşmeli bir halkadır ve çarpım $R$ üzerinde çift doğrusaldır.
2. *Doğallık.* Bir $f \colon X \to Y$ dönüşümü, dereceli halkaların bir $f^* \colon H^*(Y; R) \to H^*(X; R)$ homomorfizmasını verir, dolayısıyla $f^*(a \smile b) = f^* a \smile f^* b$'dir. Homotop dönüşümler aynı homomorfizmayı, bir homotopi denkliği ise bir halka izomorfizması verir.
3. *Delta kompleksleri.* Bir $X$ Delta kompleksi için, @prop:coh-cellular önermesindeki $\theta^* \colon H^*(|X|; R) \to H^*_\Delta(X; R)$ izomorfizması kup çarpımlarını korur.
4. *Katsayılar.* $\mathbb{Z} \to \mathbb{Z}/2$ gibi bir $R \to S$ halka homomorfizması, dereceli halkaların bir $H^*(X; R) \to H^*(X; S)$ homomorfizmasını verir.
:::

::: proof
1. Yukarıdaki kozincir özdeşlikleri koçevrimler için geçerlidir ve sınıflara geçer.
2. $X$'in bir $\sigma$ tekil simpleksi için $(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$'dir ve aynısı arka yüz için de geçerlidir. Demek ki kozincirler üzerinde $f^\sharp(\varphi \smile \psi) = f^\sharp \varphi \smile f^\sharp \psi$ ve $f^\sharp 1 = 1$'dir. @thm:coh-cohomology-axioms teoreminin 1. maddesi homotop dönüşümler için $f^* = g^*$ verir. $g$, $f$'nin bir homotopi tersi ise $f^* g^*$ ve $g^* f^*$ birim dönüşümlerdir.
3. $\theta$ dönüşümü bir $x \in X_n$ simpleksini onun $\sigma_x$ karakteristik dönüşümüne gönderir. $[e_0, \ldots, e_p]$ ön yüz içerme dönüşümü $\delta_n \circ \cdots \circ \delta_{p+1}$'dir ve $\sigma_x \circ \delta_i = \sigma_{d_i x}$'tir (@def:shom-delta-complex). Demek ki $\sigma_x$'in ön $p$-yüzü, $y = d_{p+1} \cdots d_n x$ olmak üzere, $\sigma_y$'dir. Aynı biçimde arka yüz $\sigma_{d_0^{\, p} x}$'tir. O hâlde $\theta^\sharp(\varphi \smile \psi) = \theta^\sharp \varphi \smile \theta^\sharp \psi$'dir.
4. Bir kozincirin değerlerinin homomorfizmayla bileşkesini almak, $\delta$ ile ve @eq:cup-cup içindeki çarpımlarla değişmelidir.
:::

Madde 2 gereğince, halkaları izomorf olmayan iki uzay homotopi denk değildir. Madde 3, @eq:cup-cup formülünü, sonlu bir Delta kompleksi üzerinde sonlu bir tabloya dönüştürür.

## Dereceli değişmelilik

Sınıfların çarpımı işaret farkıyla değişmelidir. İspat her simpleksi tersten okur. Bir $\sigma$ tekil $n$-simpleksi için $\bar{\sigma} = \sigma | [v_n, v_{n-1}, \ldots, v_0]$, köşeleri ters sırada olan simpleks olsun ve şöyle alın:
$$ \varepsilon_n = (-1)^{n(n+1)/2} , \qquad \kappa(\sigma) = \varepsilon_n \, \bar{\sigma} . $$ {#eq:cup-reverse}
$\varepsilon_n$ işareti, $n + 1$ harfi ters sıraya koyan permütasyonun işaretidir; bu permütasyon, komşuların $n(n+1)/2$ transpozisyonunun bir çarpımıdır.

::: theorem thm:cup-commutative (Dereceli değişmelilik) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$a \in H^p(X; R)$ ve $b \in H^q(X; R)$ için
$$ a \smile b = (-1)^{p q} \, b \smile a . $$
Demek ki $H^*(X; R)$ dereceli değişmeli bir halkadır. Aynısı $H^*(X, A; R)$ için de geçerlidir.
:::

::: proof
Planın dört adımı vardır.

1. @eq:cup-reverse ile verilen $\kappa$ dönüşümü bir $C_\bullet(X) \to C_\bullet(X)$ zincir dönüşümüdür.
2. $\kappa$ birim dönüşüme zincir homotoptur.
3. Kozincirler üzerinde $\kappa^\sharp \varphi \smile \kappa^\sharp \psi = (-1)^{p q} \kappa^\sharp (\psi \smile \varphi)$'dir.
4. Adım 2 ve 3 teoremi verir.

*Adım 1.* $\bar{\sigma}$'nın $i$ numaralı köşesini atlayan yüzü $v_{n-i}$'yi atlar. Demek ki $\partial \kappa \sigma = \varepsilon_n \sum_i (-1)^i \, \sigma | [v_n, \ldots, \hat{v}_{n-i}, \ldots, v_0]$'dır. Ayrıca $\kappa \partial \sigma = \varepsilon_{n-1} \sum_j (-1)^j \, \sigma | [v_n, \ldots, \hat{v}_j, \ldots, v_0]$'dır. $j = n - i$ alındığında iki toplam terim terim aynıdır, çünkü $\varepsilon_n = (-1)^n \varepsilon_{n-1}$ ve $(-1)^{i} = (-1)^{n} (-1)^{n-i}$'dir.

*Adım 2.* $\partial D + D \partial = \kappa - 1$ olan $D \colon C_n(X) \to C_{n+1}(X)$ dönüşümlerini $n$ üzerinde tümevarımla kuruyoruz. Bunlar doğaldır: her $f$ dönüşümü için $f_\sharp D = D f_\sharp$'dir. $0$ derecesinde $\kappa = 1$ ve $D = 0$'dır. $n \ge 1$ olsun ve $D$, $n$'nin altındaki derecelerde kurulmuş olsun. $\iota \colon \Delta^n \to \Delta^n$, $\Delta^n$'nin bir tekil simpleksi olan birim dönüşüm olsun ve $c = \kappa \iota - \iota - D \partial \iota$ olsun. O zaman $\partial c = \kappa \partial \iota - \partial \iota - (\kappa \partial \iota - \partial \iota - D \partial \partial \iota) = 0$'dır. $\Delta^n$ simpleksi büzülebilirdir, dolayısıyla $H_n(\Delta^n) = 0$'dır (@cor:shom-contractible) ve bir $b \in C_{n+1}(\Delta^n)$ için $c = \partial b$'dir. $D \iota = b$ ve her $\sigma \colon \Delta^n \to X$ için $D \sigma = \sigma_\sharp b$ alın. $\sigma = \sigma_\sharp \iota$ olduğundan ve $\kappa$, $\partial$ ve eski $D$, $\sigma_\sharp$ ile değişmeli olduğundan
$$ \partial D \sigma = \sigma_\sharp c = \kappa \sigma - \sigma - D \partial \sigma . $$

*Adım 3.* Tersine çevrilmiş $\overline{\sigma}$ simpleksinin ön $q$-yüzü $\sigma | [v_{p+q}, \ldots, v_p]$, arka $p$-yüzü $\sigma | [v_p, \ldots, v_0]$'dır. Demek ki
$$ (\kappa^\sharp \varphi \smile \kappa^\sharp \psi)(\sigma) = \varepsilon_p \varepsilon_q \, \varphi(\sigma | [v_p, \ldots, v_0]) \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) , $$
$$ \kappa^\sharp (\psi \smile \varphi)(\sigma) = \varepsilon_{p+q} \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) \, \varphi(\sigma | [v_p, \ldots, v_0]) . $$
$R$ değişmeli ve $(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$ olduğundan ikisi $(-1)^{p q}$ işareti farkıyla aynıdır.

*Adım 4.* Adım 2 ve @lem:coh-dual lemmasının 1. maddesi gereğince kohomoloji üzerinde $\kappa^* = 1$'dir. $a = [\varphi]$ ve $b = [\psi]$ olsun. O zaman Adım 3, $a \smile b = \kappa^* a \smile \kappa^* b = (-1)^{p q} \kappa^* (b \smile a) = (-1)^{p q} \, b \smile a$ verir. $\kappa$ ve $D$ dönüşümleri $A$'nın zincirlerini $A$'nın zincirlerine gönderir, dolayısıyla aynı ispat bir çift için de işler.
:::

Derecesi tek sayı olan bir $a$ sınıfı için teorem $a \smile a = - a \smile a$ verir, dolayısıyla $2 (a \smile a) = 0$'dır. $\mathbb{Z}$ üzerinde ve $H^{2p}(X)$ serbestken bu, $a \smile a = 0$ olmasını zorunlu kılar. $2$ modülünde işaret kaybolur ve Kısım 10.3, $1$ dereceli bir $a$ için $a \smile a \ne 0$ olabileceğini gösterir.

## Bağıl çarpımlar

$\varphi$ bir $A$ alt uzayının simpleksleri üzerinde $0$ ise $\varphi \smile \psi$ de öyledir, çünkü $A$'daki bir simpleksin ön yüzü $A$'dadır. Demek ki kup çarpımı şu çarpımları verir:
$$ H^p(X, A; R) \times H^q(X; R) \to H^{p+q}(X, A; R) , \qquad H^p(X; R) \times H^q(X, A; R) \to H^{p+q}(X, A; R) . $$
Daha genel olarak, $A$ ve $B$, $X$'in açık alt kümeleri olsun; $\varphi$, $A$'nın simpleksleri üzerinde, $\psi$ ise $B$'ninkiler üzerinde $0$ olsun. O zaman $\varphi \smile \psi$, $C_\bullet(A) + C_\bullet(B)$ üzerinde $0$'dır. $C_\bullet(A) + C_\bullet(B)$'den $C_\bullet(A \cup B)$'ye içerme dönüşümü, $A \cup B$'nin $\{ A, B \}$ açık örtüsü için @prop:exc-small-chains gereğince, homoloji üzerinde izomorfizmalar indükler. Beş lemması ve @cor:coh-quasi-iso gereğince, $C_\bullet(A) + C_\bullet(B)$ üzerinde $0$ olan kozincirlerin kohomolojisi $H^*(X, A \cup B; R)$'dir. Bu, bağıl kup çarpımını verir:
$$ H^p(X, A; R) \times H^q(X, B; R) \to H^{p+q}(X, A \cup B; R) . $$ {#eq:cup-relative}
Bu çarpım üçlülerin dönüşümleri için doğaldır ve @thm:coh-cohomology-axioms teoremindeki $j^*$ dönüşümlerinden sonra mutlak çarpımla aynıdır. Bir CW kompleksinin $A$ ve $B$ alt kompleksleri için de @eq:cup-relative çarpımı vardır, çünkü bunların, üzerlerine deformasyon retraksiyonları olan açık komşulukları vardır [@hatcher2002, Kısım 3.2].

::: check chk:cup-product
1. $\varphi$ ve $\psi$ $1$-kozincirler olsun. Bir $\sigma$ $2$-simpleksi için $(\varphi \smile \psi)(\sigma)$ ve $(\psi \smile \varphi)(\sigma)$'yı yazın ve değerlerin farklı olduğu, $\mathbb{R}^2$'de bir $\sigma$ ile $\varphi$ ve $\psi$ bulun.
2. @eq:cup-leibniz formülünü bir $1$-simpleks üzerindeki iki $0$-kozincir için kontrol edin.
3. $n = 0, 1, 2, 3, 4$ için $\varepsilon_n$'yi hesaplayın ve $p = q = 1$ için $\varepsilon_{p+q} = (-1)^{p q} \varepsilon_p \varepsilon_q$ olduğunu kontrol edin.
:::

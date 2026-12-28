---
title: Monoidler ve modülleri
source: content/F14-monoidal-categories/04-hopf-algebras/02-hpfm-monoids.md
source_hash: "82d90232"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $(M, \mu, \eta)$ [[monoid-object|monoid nesnesinin]] bir $\mu \colon M \otimes M \to M$ çarpımı ve bir $\eta \colon I \to M$ birimi vardır (@def:mcc-monoid-object). Kümelerde bu bir monoid, Abel gruplarında bir halka, vektör uzaylarında ise bir cebirdir (@thm:mcc-monoid-objects). Bir monoid kümeler üzerinde, bir halka modüller üzerinde etki eder. Ortak tanım nedir?

## Modüller

Bölüm boyunca, @cor:mlch-diagrams izin verdiği gibi, formüllerde $\alpha$, $\lambda$ ve $\rho$ dönüşümlerini yazmıyoruz. Buna göre $\mu \circ (\mu \otimes 1) = \mu \circ (1 \otimes \mu)$ birleşme yasasıdır, $\mu \circ (\eta \otimes 1) = 1 = \mu \circ (1 \otimes \eta)$ ise birim yasalarıdır. @fig:hpfm-monoid-axioms bunları resim olarak gösteriyor.

::: figure fig:hpfm-monoid-axioms {fig=f14-hpfm-monoid-axioms width=0.95}
Üstte: bir monoidin birleşme yasası ve birim yasaları. İki ipin buluştuğu bir nokta $\mu$, bir ipin ucundaki bir halka $\eta$'dır. Altta: bir komonoidin yasaları (@sec:hpfm-coalgebras), baş aşağı çevrilmiş aynı resimlerdir.
:::

::: definition def:hpfm-module (Bir monoid nesnesi üzerinde modül)
$(M, \mu, \eta)$, bir $\mathcal{C}$ monoidal kategorisinin bir monoid nesnesi olsun. $M$ üzerinde bir sol modül, yani sol taraftan bir **monoid nesnesi üzerinde modül** (module over a monoid object), $\mathcal{C}$'nin bir $X$ nesnesi ile *etki* denen bir $a \colon M \otimes X \to X$ morfizmasından oluşur; öyle ki
$$ a \circ (\mu \otimes 1_X) = a \circ (1_M \otimes a) , \qquad a \circ (\eta \otimes 1_X) = 1_X . $$ {#eq:hpfm-module}
Bir $f \colon (X, a) \to (Y, b)$ modül morfizması, $f \circ a = b \circ (1_M \otimes f)$ olan bir $f \colon X \to Y$ morfizmasıdır. Modüller $\mathsf{Mod}_M(\mathcal{C})$ kategorisini oluşturur.
:::

Kümelerde iki yasa $(mn) x = m(nx)$ ve $1x = x$ diye okunur, dolayısıyla $M$ üzerinde bir modül, $M$'nin bir etkisi olan bir kümedir. Abel gruplarında bir $R$ halkası üzerinde bir modül bir sol $R$-modülüdür, vektör uzaylarında ise $K[G]$ üzerinde bir modül $G$'nin bir temsilidir. Her $X$ nesnesi için bir $M \otimes X$ serbest modülü vardır.

::: proposition prop:hpfm-free-module (Serbest modüller)
$M$ bir monoid nesnesi, $X$ de $\mathcal{C}$'nin bir nesnesi olsun. O zaman $(M \otimes X, \, \mu \otimes 1_X)$ bir modüldür. Her $(Y, b)$ modülü ve $\mathcal{C}$'deki her $f \colon X \to Y$ morfizması için $\hat{f} \circ (\eta \otimes 1_X) = f$ olan tam olarak bir $\hat{f} \colon M \otimes X \to Y$ modül morfizması vardır ve bu, $\hat{f} = b \circ (1_M \otimes f)$'dir.
:::

::: proof
$\mu \otimes 1_X$ için @eq:hpfm-module içindeki iki yasa, sağda $X$ ipi olmak üzere, $M$'nin birleşme yasası ve birinci birim yasasıdır. $\hat{f} = b \circ (1 \otimes f)$ morfizması bir modül morfizmasıdır, çünkü
$$ \hat{f} \circ (\mu \otimes 1_X) = b \circ (\mu \otimes 1_Y) \circ (1 \otimes 1 \otimes f) = b \circ (1 \otimes b) \circ (1 \otimes 1 \otimes f) = b \circ (1 \otimes \hat{f}) . $$
Birinci adım bir yer değiştirmedir, ikincisi ise $(Y, b)$'nin yasasıdır. Ayrıca $\hat{f} \circ (\eta \otimes 1_X) = b \circ (\eta \otimes 1_Y) \circ f = f$ olur.

Şimdi $h$, $h \circ (\eta \otimes 1_X) = f$ olan herhangi bir modül morfizması olsun. İkinci birim yasası gereğince $1_{M \otimes X} = (\mu \otimes 1_X) \circ (1 \otimes \eta \otimes 1_X)$'dir. Buna göre
$$ h = h \circ (\mu \otimes 1_X) \circ (1 \otimes \eta \otimes 1_X) = b \circ (1 \otimes h) \circ (1 \otimes \eta \otimes 1_X) = b \circ (1 \otimes f) . $$
:::

F6'da bu, başka bir biçimdedir. $T(X) = M \otimes X$ funktörü bir [[monad|monaddır]] ve @eq:hpfm-module, $(X, a)$'nın $T$'nin bir cebiri olduğunu söyler (@def:mnd-algebra). O zaman önerme, serbest cebirler üzerine olan @thm:mnd-eilenberg-moore teoremidir.

## Funktörler monoidleri monoidlere gönderir

Grup cebiri, kümelerdeki monoidlerden vektör uzaylarındaki monoidlere geçer. Sonraki önerme böyle bütün geçişleri kapsar.

::: proposition prop:hpfm-lax-monoid (Gevşek funktörler monoidleri ve modülleri korur)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ gevşek bir monoidal funktör, $(M, \mu, \eta)$, $\mathcal{C}$'nin bir monoid nesnesi, $(X, a)$ da $M$ üzerinde bir modül olsun.

1. $F(M)$, $F(\mu) \circ \varphi_{M, M}$ çarpımı ve $F(\eta) \circ \varphi_0$ birimiyle bir monoid nesnesidir.
2. $F(X)$, $F(a) \circ \varphi_{M, X}$ etkisiyle $F(M)$ üzerinde bir modüldür.
3. $f$ bir monoid nesnesi morfizması ya da $M$ üzerindeki modüllerin bir morfizması ise $F(f)$ de öyledir.
:::

::: proof
Madde 2'nin yasalarını ispatlıyoruz. Madde 1'inkiler $X = M$, $a = \mu$ durumu ile, birincinin ayna görüntüsü olan ikinci birim yasasıdır. @eq:hpfm-module içindeki birinci yasa geçerlidir, çünkü
$$ \begin{aligned} F(a) \circ \varphi_{M, X} \circ (F(\mu) \varphi_{M, M} \otimes 1) &= F(a) \circ F(\mu \otimes 1_X) \circ \varphi_{M \otimes M, X} \circ (\varphi_{M, M} \otimes 1) \\ &= F(a) \circ F(1_M \otimes a) \circ \varphi_{M, M \otimes X} \circ (1 \otimes \varphi_{M, X}) \\ &= F(a) \circ \varphi_{M, X} \circ (1 \otimes F(a) \varphi_{M, X}) . \end{aligned} $$
Birinci ve son adım $\varphi$'nin doğal olmasını kullanır. Ortadaki adım $X$'in yasasını ve gevşek bir funktörün birinci aksiyomunu kullanır (@def:mcc-monoidal-functor). Birim için, doğallık, $X$'in birim yasası ve $F$'nin birim aksiyomu gereğince
$$ F(a) \circ \varphi_{M, X} \circ (F(\eta) \varphi_0 \otimes 1) = F(a \circ (\eta \otimes 1_X)) \circ \varphi_{I, X} \circ (\varphi_0 \otimes 1) = 1_{F(X)} , $$
olur. Madde 3 için $f \colon (X, a) \to (Y, b)$ bir modül morfizması olsun. O zaman $F(f) \circ F(a) \circ \varphi_{M, X} = F(b) \circ F(1 \otimes f) \circ \varphi_{M, X} = F(b) \circ \varphi_{M, Y} \circ (1 \otimes F(f))$ olur. Monoid nesneleri için $1 \otimes f$ yerine $f \otimes f$ koyun ve $F(f) \circ F(\eta) \circ \varphi_0 = F(\eta') \circ \varphi_0$ olduğuna dikkat edin.
:::

::: example ex:hpfm-lax-monoid (İki funktör)
1. Serbest vektör uzayı funktörü $X \mapsto K^{(X)}$ güçlü monoidaldir (@prop:mcc-free-strong). Bir $M$ monoidini, $e_m e_n = e_{mn}$ olan $K[M] = K^{(M)}$ monoid cebirine, $M$'nin bir etkisi olan bir kümeyi de $K[M]$ üzerinde bir modüle gönderir. $e_m$ taban vektörü için $m$ yazarız.
2. Bir $G$ grubu için $\operatorname{Rep}_K(G)$'den vektör uzaylarına giden $V \mapsto V^G$ funktörü gevşek monoidaldir, çünkü $v$ ve $w$ değişmez ise $v \otimes w$ de değişmezdir. Dolayısıyla $G$ sonlu boyutlu bir cebir üzerinde otomorfizmalarla etki ediyorsa değişmez elemanlar bir cebir oluşturur.
:::

## Evrensel monoid

$\mu$ ve $\eta$'dan kaç tane $M^{\otimes 3} \to M^{\otimes 2}$ morfizması kurabiliriz? Yasalar bazı resimlerin eşit olduğunu söyler. Şimdi yalnızca bu resimlerin eşit olduğu bir kategori buluyoruz.

$\mathsf{Ord}$, nesneleri $n = 0, 1, 2, \dots$ olan kategori olsun; burada $n$, sıralı $\{1, \dots, n\}$ kümesini gösterir. Bir $f \colon m \to n$ morfizması sırayı koruyan bir dönüşümdür: $i \le j$ ise $f(i) \le f(j)$. $f \colon m \to n$ ve $f' \colon m' \to n'$ için $f \oplus f' \colon m + m' \to n + n'$, ilk $m$ eleman üzerinde $f$, öbürleri üzerinde ise $n$ kadar kaydırılmış $f'$ olsun. Bu, $\mathsf{Ord}$'u birim nesnesi 0 olan katı bir monoidal kategori yapar.

Her $n$ için tam olarak bir $n \to 1$ dönüşümü vardır. Dolayısıyla 1 nesnesi, $2 \to 1$ ve $0 \to 1$ ile bir monoid nesnesidir: her yasa 1'e giden iki dönüşümü karşılaştırır. Bir $f \colon m \to n$ dönüşümü, $f^{-1}(1), \dots, f^{-1}(n)$ kümelerinin, $k_1 + \dots + k_n = m$ olan $k_1, \dots, k_n \ge 0$ büyüklükleriyle verilir, çünkü bu kümeler birbiri ardına sıralanır.

::: example ex:hpfm-four-maps (3'ten 2'ye dört dönüşüm)
Büyüklükler $(3, 0)$, $(2, 1)$, $(1, 2)$ ve $(0, 3)$'tür. Ağaç olarak, her $j$ değeri $k_j$ yapraklı bir köktür:
$$ \mu_3 \otimes \eta , \qquad \mu \otimes 1 , \qquad 1 \otimes \mu , \qquad \eta \otimes \mu_3 , \qquad \text{burada } \mu_3 = \mu \circ (\mu \otimes 1) . $$
Bir monoidde bunlar $(x, y, z)$'yi $(xyz, 1)$, $(xy, z)$, $(x, yz)$ ve $(1, xyz)$'ye gönderir.
:::

Bir $M$ monoid nesnesinde $\mu_0 = \eta$ ve $\mu_{k + 1} = \mu \circ (\mu_k \otimes 1_M)$ olsun. Buna göre $\mu_k \colon M^{\otimes k} \to M$, $k$ çarpanı çarpar; $\mu_1 = 1_M$ ve $\mu_2 = \mu$'dür.

::: lemma lem:hpfm-associativity (Çarpımların çarpımları)
$k_1, \dots, k_n \ge 0$ ve $k = k_1 + \dots + k_n$ için $\mu_n \circ (\mu_{k_1} \otimes \dots \otimes \mu_{k_n}) = \mu_k$ olur.
:::

::: proof
Önce $n = 2$ olsun. $\mu \circ (\mu_j \otimes \mu_k) = \mu_{j + k}$ olduğunu $k$ üzerinde tümevarımla ispatlarız. $k = 0$ için sol yan $\mu \circ (1 \otimes \eta) \circ \mu_j = \mu_j$'dir. Tümevarım adımı için
$$ \mu \circ (\mu_j \otimes \mu_{k + 1}) = \mu \circ (1 \otimes \mu) \circ (\mu_j \otimes \mu_k \otimes 1) = \mu \circ (\mu \otimes 1) \circ (\mu_j \otimes \mu_k \otimes 1) = \mu \circ (\mu_{j + k} \otimes 1) = \mu_{j + k + 1} . $$
Şimdi $n$ üzerinde tümevarım kullanırız. $n = 0$ için her iki yan $\eta$'dır. Tümevarım adımı için $k' = k_1 + \dots + k_n$ olsun. $\mu_{n + 1} = \mu \circ (\mu_n \otimes 1)$ olduğundan, $n + 1$ için sol yan, varsayım gereğince $\mu \circ (\mu_{k'} \otimes \mu_{k_{n + 1}})$'dir ve bu, $n = 2$ durumu gereğince $\mu_{k' + k_{n + 1}}$'dir.
:::

::: theorem thm:hpfm-universal-monoid (Evrensel monoid)
$(M, \mu, \eta)$, katı bir $\mathcal{C}$ monoidal kategorisinin bir monoid nesnesi olsun. 1 nesnesini $M$'ye, $2 \to 1$ dönüşümünü $\mu$'ye ve $0 \to 1$ dönüşümünü $\eta$'ya gönderen tam olarak bir $E \colon \mathsf{Ord} \to \mathcal{C}$ katı monoidal funktörü vardır. $f \colon m \to n$'nin büyüklükleri $k_1, \dots, k_n$ ise
$$ E(f) = \mu_{k_1} \otimes \mu_{k_2} \otimes \dots \otimes \mu_{k_n} . $$ {#eq:hpfm-universal}
:::

::: proof
*Biriciklik.* $E$ böyle bir funktör olsun. $\mathsf{Ord}$ içindeki 1 monoid nesnesinin $\mu_k$ morfizması bir $k \to 1$ dönüşümüdür, dolayısıyla tek $k \to 1$ dönüşümüdür. Büyüklükleri $k_1, \dots, k_n$ olan bir $f$ dönüşümü, böyle dönüşümlerin $\mu_{k_1} \oplus \dots \oplus \mu_{k_n}$ toplamıdır. Katı bir monoidal funktör $\otimes$'i ve bileşkeyi korur, dolayısıyla $\mathsf{Ord}$'daki $\mu_k$'yi $\mathcal{C}$'deki $\mu_k$'ye gönderir ve @eq:hpfm-universal çıkar.

*Varlık.* $E(n) = M^{\otimes n}$ olsun ve $E(f)$'yi @eq:hpfm-universal ile tanımlayın. $n$'nin birim morfizmasının büyüklükleri $1, \dots, 1$'dir, dolayısıyla $E(1_n) = 1$ olur. $f \oplus f'$'nin büyüklükleri, $f$'ninkiler ve onların ardından $f'$'ninkilerdir, dolayısıyla $E(f \oplus f') = E(f) \otimes E(f')$ olur. $2 \to 1$ ve $0 \to 1$ üzerindeki değerler $\mu$ ve $\eta$'dır. Şimdi $f \colon m \to n$'nin büyüklükleri $k_1, \dots, k_n$, $g \colon n \to p$'nin büyüklükleri $l_1, \dots, l_p$ olsun. $(g \circ f)^{-1}(1)$ kümesi $f^{-1}(1), \dots, f^{-1}(l_1)$'in birleşimidir, dolayısıyla büyüklüğü $k_1 + \dots + k_{l_1}$'dir. $E(g) \circ E(f)$'nin 1 numaralı çarpanı şudur:
$$ \mu_{l_1} \circ (\mu_{k_1} \otimes \dots \otimes \mu_{k_{l_1}}) = \mu_{k_1 + \dots + k_{l_1}} $$
Buradaki eşitlik @lem:hpfm-associativity lemmasıdır. Öbür çarpanlar, büyüklüklerin sonraki gruplarıyla aynı biçimdedir. Demek ki $E(g) \circ E(f) = E(g \circ f)$ olur.
:::

$\mathcal{C}$ katı değilse teoremi denk bir katı kategoride uygulayın (@thm:mlch-strictification). Dönüş yolu güçlü monoidaldir (@thm:mnct-equivalence). Bu, güçlü bir $\mathsf{Ord} \to \mathcal{C}$ monoidal funktörü verir.

Böylece $\mu$ ve $\eta$'dan kurulan bir resim $\mathsf{Ord}$'daki bir dönüşümün görüntüsüdür ve bu dönüşümü, her ipi yukarıdan aşağıya izleyerek okuruz. İki resim, ancak ve ancak aynı dönüşümü verirlerse bütün monoidlerde eşittir. Demek ki $\mu$ ve $\eta$'dan tam olarak dört $M^{\otimes 3} \to M^{\otimes 2}$ morfizması kurulabilir: @ex:hpfm-four-maps örneğindekiler. Özel bir monoidde bu dördünden bazıları eşit olabilir.

Bir normal biçim de vardır. Her $f \colon m \to n$, tam olarak bir yolla, bir örten $m \to r$ dönüşümü ile onun ardından gelen bir birebir $r \to n$ dönüşümüdür; burada $r$, $f$'nin değerlerinin sayısıdır. @fig:hpfm-ordinals içindeki gibi, örten dönüşüm çarpımlardan, birebir dönüşüm ise birimlerden oluşur. Demek ki bir monoidin her resmi, önce bütün çarpımlar, en son bütün birimler gelecek şekilde yeniden çizilebilir.

::: figure fig:hpfm-ordinals {fig=f14-hpfm-ordinals width=0.95}
Büyüklükleri $(2, 0, 3, 0)$ olan $f \colon 5 \to 4$ dönüşümü. Solda: oklarla dönüşüm. Ortada: örten bir $5 \to 2$ dönüşümü ve ardından birebir bir $2 \to 4$ dönüşümü olarak aynı dönüşüm. Sağda: ip diyagramı. Bütün çarpımlar bütün birimlerin üstünde durur.
:::

::: check chk:hpfm-monoids
1. Kümelerde tek elemanlı monoid üzerinde bir modül nedir?
2. $\mu \circ (\mu \otimes 1) \circ (1 \otimes \eta \otimes 1)$ resminin yanında bir $\mu$ çarpımı bulunan resme $\mathsf{Ord}$'daki hangi $4 \to 2$ dönüşümü karşılık gelir?
3. $\mathsf{Ord}$'da kaç $n \to 1$ morfizması ve kaç $1 \to n$ morfizması vardır?
:::

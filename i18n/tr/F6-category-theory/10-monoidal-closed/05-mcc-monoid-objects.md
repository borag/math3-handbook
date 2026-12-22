---
title: "Monoid nesneleri"
source: content/F6-category-theory/10-monoidal-closed/05-mcc-monoid-objects.md
source_hash: "400bea91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım monoidal bir kategoride monoidi tanımlar. Monoidler, halkalar, cebirler, topolojik monoidler ve Bölüm 8'in monadları birer örnektir.

## Tanım

Bir $M$ [[monoid|monoidinin]] aksiyomları (@def:cat-monoid), fonksiyonlar arasındaki eşitliklerdir: çarpma bir $\mu \colon M \times M \to M$ fonksiyonudur, birim bir $\eta \colon 1 \to M$ fonksiyonudur ve birleşme özelliği, iki $(M \times M) \times M \to M$ fonksiyonunun uyuştuğunu söyler. Bu eşitlikler her monoidal kategoride anlamlıdır.

::: definition def:mcc-monoid-object (Monoid nesnesi)
$\mathcal{C}$ monoidal bir kategori olsun. $\mathcal{C}$'nin bir $(M, \mu, \eta)$ **monoid nesnesi** (monoid object), bir $M$ nesnesi ile şu koşulları sağlayan $\mu \colon M \otimes M \to M$ ve $\eta \colon I \to M$ morfizmalarından oluşur:
$$ \mu \circ (\mu \otimes 1_M) = \mu \circ (1_M \otimes \mu) \circ \alpha_{M, M, M} , \qquad \mu \circ (\eta \otimes 1_M) = \lambda_M , \qquad \mu \circ (1_M \otimes \eta) = \rho_M . $$
Monoid nesnelerinin bir $f \colon (M, \mu, \eta) \to (N, \mu', \eta')$ morfizması, $f \circ \mu = \mu' \circ (f \otimes f)$ ve $f \circ \eta = \eta'$ olan bir $f \colon M \to N$ morfizmasıdır.
:::

::: lean def:mcc-monoid-object
:::

Birinci eşitlik, @fig:mcc-monoid-object ile gösterildiği gibi, birleşme yasasıdır; öteki ikisi birim yasalarıdır. Simetrik bir monoidal kategoride, $\mu \circ \sigma_{M, M} = \mu$ olduğunda bir monoid nesnesi değişmelidir.

::: figure fig:mcc-monoid-object {fig=f6-mcc-monoid-object width=0.95}
Bir monoid nesnesinin birleşme diyagramı ve $(\mathsf{Ab}, \otimes, \mathbb{Z})$'de bir monoid nesnesi olarak $\mathbb{Z}/6$ halkası. Solda: çarpması $\mu \colon M \otimes M \to M$ olan bir $M$ monoid nesnesi için, $M \otimes M$ yerine $M M$ yazılarak, $(M M) M$'den $M$'ye giden iki yol eşittir. $\eta \colon I \to M$ birimi, birimleyicilerle iki eşitlik daha sağlar. Sağda: $\mathbb{Z}/6$'nın çarpım tablosu. $(a, b) \mapsto a b$ dönüşümü çift doğrusaldır, dolayısıyla bir $\mu \colon \mathbb{Z}/6 \otimes \mathbb{Z}/6 \to \mathbb{Z}/6$ homomorfizmasıdır ve birim $\eta(1) = 1$'dir. Program çift doğrusallığı, birleşme özelliğini ve birim yasalarını bütün elemanlarda kontrol eder. Ayrıca $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$ formülüyle $\mathbb{Z}/6 \otimes \mathbb{Z}/6$'nın altı elemanı olduğunu ve $1 \otimes 1$ üretecinin mertebesinin $6$ olduğunu kontrol eder.
:::

::: theorem thm:mcc-monoid-objects (Dört kategoride monoid nesneleri)
1. $(\mathsf{Set}, \times, 1)$'in monoid nesneleri monoidlerdir.
2. $(\mathsf{Ab}, \otimes, \mathbb{Z})$'nin monoid nesneleri halkalardır.
3. $(\mathsf{Vect}_K, \otimes, K)$'nin monoid nesneleri $K$ üzerindeki cebirlerdir.
4. $(\mathsf{Top}, \times, 1)$'in monoid nesneleri topolojik monoidler, yani çarpması sürekli olan monoidlerdir.

Her durumda monoid nesnelerinin morfizmaları homomorfizmalardır; 4. maddede sürekli olanlardır.
:::

::: proof
1. Bir $\mu \colon M \times M \to M$ fonksiyonu ikili bir işlemdir ve bir $\eta \colon 1 \to M$ fonksiyonu bir $e = \eta(\ast)$ elemanıdır. $((a, b), c)$ elemanı üzerinde @def:mcc-monoid-object tanımındaki birleşme yasası $(a b) c = a (b c)$ diye okunur. $(\ast, a)$ üzerinde birinci birim yasası $e a = a$ diye okunur, ikincisi de $a e = a$ verir. Demek ki bir monoid nesnesi bir monoiddir. $f$ üzerindeki iki koşul $f(a b) = f(a) f(b)$ ve $f(e) = e'$ der.
2. Değişmeli grupların tensör çarpımının evrensel özelliği gereğince bir $\mu \colon M \otimes M \to M$ homomorfizması, iki değişkende de toplamsal olan bir $M \times M \to M$ dönüşümüdür, yani toplama üzerine iki yandan da dağılan bir çarpmadır. Bir $\eta \colon \mathbb{Z} \to M$ homomorfizması $1_M = \eta(1)$ elemanıyla verilir. Birleşme yasası $(a \otimes b) \otimes c$ üreteçleri üzerinde ancak ve ancak çarpma birleşmeli ise geçerlidir. Birinci birim yasası $1 \otimes a$ üzerinde $1_M a = a$ diye okunur ve iki değişkende toplamsallık gereğince her $n \otimes a$ üzerinde geçerlidir. Demek ki monoid nesneleri birimli halkalardır ve morfizmalar halka homomorfizmalarıdır.
3. $K$ üzerindeki çift doğrusal dönüşümlerle yapılan aynı akıl yürütme, $M$ üzerinde birleşmeli ve çift doğrusal olan, birimi $1_M = \eta(1)$ olan bir çarpma verir. Bu, $K$ üzerinde bir cebirdir.
4. Madde 1'in akıl yürütmesi geçerlidir. Noktadan çıkan bir dönüşüm süreklidir, dolayısıyla tek yeni koşul $\mu$'nün sürekli olmasıdır.
:::

::: lean thm:mcc-monoid-objects
:::

Değişmeli monoid nesneleri; değişmeli monoidler, değişmeli halkalar ve değişmeli cebirlerdir. $\mathbb{Z}/6 \otimes \mathbb{Z}/6$, üreteci $1 \otimes 1$ olan devirli bir grup olduğundan, $\mathbb{Z}/6$ grubu üzerindeki bir halka yapısı $k = \mu(1 \otimes 1)$ ile verilir ve $k$ bir tersinir eleman olmalıdır. @fig:mcc-monoid-object içindeki resim $k = 1$ durumunu gösterir.

Gevşek bir $(F, \varphi, \varphi_0)$ monoidal funktörü, aksiyomların kontrolünün gösterdiği gibi, bir $(M, \mu, \eta)$ monoid nesnesini $(F(M), F(\mu) \circ \varphi_{M, M}, F(\eta) \circ \varphi_0)$ monoid nesnesine gönderir. Üç örnek aşağıdadır.

1. @prop:mcc-free-strong önermesindeki serbest vektör uzayı funktörü, bir $M$ monoidini $e_m e_n = e_{m n}$ olan $K^{(M)}$ cebirine gönderir. Bir $G$ grubu için bu, $G$'nin grup cebiridir.
2. $\mathsf{Vect}_K \to \mathsf{Set}$ unutkan funktörü, $K$ üzerindeki bir cebiri onun çarpımsal monoidine gönderir.
3. @sec:mcc-coherence kısmındaki güçlü monoidal $M \mapsto M \times -$ funktörü, bir $M$ monoidini $\mathsf{Set}$'in endofunktörlerindeki bir monoid nesnesine, yani bir monada gönderir.

## Monoid nesnesi olarak monadlar

$[\mathcal{C}, \mathcal{C}]$ endofunktörleri, $F \otimes G = F \circ G$ ile katı bir monoidal kategori oluşturur (@sec:mcc-monoidal). Orada bir monoid nesnesi, $\mu \colon T \circ T \Rightarrow T$ ve $\eta \colon 1_{\mathcal{C}} \Rightarrow T$ doğal dönüşümleri olan bir $T \colon \mathcal{C} \to \mathcal{C}$ funktörüdür.

::: theorem thm:mcc-endofunctor-monads (Monadlar monoid nesneleridir)
$\mathcal{C}$ bir kategori olsun. Bir $(T, \eta, \mu)$ üçlüsü, ancak ve ancak $(T, \mu, \eta)$, $([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$'nin bir monoid nesnesi ise $\mathcal{C}$ üzerinde bir monaddır (@def:mnd-monad).
:::

::: proof
Monoidal kategori katıdır, dolayısıyla $\alpha$, $\lambda$ ve $\rho$ birim morfizmalardır. Morfizmaların çarpımı yatay bileşkedir: $\theta \colon F \Rightarrow F'$ ve $\psi \colon G \Rightarrow G'$ için $(\theta \ast \psi)_X = F'(\psi_X) \circ \theta_{G(X)}$ olur (@def:fnt-horizontal). Demek ki
$$ (\mu \otimes 1_T)_X = T(1_{T(X)}) \circ \mu_{T(X)} = \mu_{T(X)} , \qquad (1_T \otimes \mu)_X = T(\mu_X) . $$
Aynı biçimde $(\eta \otimes 1_T)_X = \eta_{T(X)}$ ve $(1_T \otimes \eta)_X = T(\eta_X)$ olur. $X$ nesnesinde @def:mcc-monoid-object tanımının üç eşitliği şunlara dönüşür:
$$ \mu_X \circ \mu_{T(X)} = \mu_X \circ T(\mu_X) , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} , \qquad \mu_X \circ T(\eta_X) = 1_{T(X)} , $$
ve bunlar @def:mnd-monad tanımının yasalarıdır. İki doğal dönüşüm, bileşenleri eşit olduğunda eşittir, dolayısıyla iki koşul kümesi uyuşur.
:::

::: lean thm:mcc-endofunctor-monads
:::

“Bir monad, endofunktörler kategorisinde bir monoiddir” sözünün anlamı budur. @fig:mcc-endofunctors içindeki resim, yukarıdaki üçüncü örneğin verdiği, bir $M$ monoidinin $T = M \times -$ monadı için birleşme yasasını izler. Bu monadın çarpması $\mu_X(m, (n, x)) = (m n, x)$, birimi $\eta_X(x) = (e, x)$'tir.

::: figure fig:mcc-endofunctors {fig=f6-mcc-endofunctors width=0.95}
Bir monad, bileşkeyle endofunktörlerde bir monoid nesnesidir; burada bir $M$ monoidinin $T = M \times -$ monadı için gösterilmiştir. Solda: $\mu \colon T T \to T$'nin bir monoid nesnesi olarak birleşme özelliği; burada $T T$, $T \circ T$ bileşkesidir. $\mu \otimes 1_T$ morfizması $\mu T$ yatay bileşkesidir, $1_T \otimes \mu$ ise $T \mu$'dür. Sağda: toplamaya göre $M = \mathbb{Z}/3$ için $\mathsf{Set}$ üzerindeki $T = M \times -$ monadı, $X = \{a, b\}$ kümesinde. $T T T(X)$'in $(1, (2, (0, a)))$ elemanı iki yolda da $(0, a)$'ya gider. Program iki yolu $T T T(X)$'in $54$ elemanının hepsinde, birim yasalarını da $\eta(x) = (0, x)$ ile kontrol eder. Ayrıca $\{0, 1, 2\}$ üzerindeki $3^9$ ikili işlemin hepsini dolaşır. Monad yasaları bunların tam olarak $11$ tanesi için geçerlidir; bunlar, birimi $0$ olan birleşmeli işlemlerdir.
:::

Şeklin son kontrolü karşıtını küçük bir durumda gösterir. Bölüm 8'in liste monadı da bir monoid nesnesidir ve çarpması, listelerden oluşan bir listeyi düzleştirir.

::: check chk:mcc-monoid-objects
1. $(\mathsf{Set}, \times, 1)$'in, nesnesi iki elemanlı bir küme olan bütün monoid nesnelerini izomorfizma farkıyla bulun.
2. $x^2 = 1$ olan $M = \{1, x\}$ monoidi için $K^{(M)}$ cebirini yazın ve taban üzerindeki çarpmasını bulun.
3. $M = \mathbb{Z}/3$ olan $T = M \times -$ monadı için $\mu_X \circ T(\mu_X)$'i $(2, (2, (1, b)))$ elemanı üzerinde hesaplayın.
:::

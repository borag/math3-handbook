---
title: Temel teorem
source: content/A5-galois-theory/06-galois-fundamental-theorem/04-ftgt-fundamental.md
source_hash: "168b1dde"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün parçalar artık yerinde. Grubu $G$ olan bir $L/K$ Galois genişlemesi için, @sec:ftgt-fixed kısmındaki, $G$'nin alt grupları ile $L/K$'nın ara cisimleri arasındaki iki dönüşüm birbirinin tersidir. Bu dönüşüm çiftine **Galois eşlemesi** (Galois correspondence) denir.

## Teoremin ifadesi

Önce $G$'nin bir elemanıyla eşlemenin cisimleri nasıl hareket ettirdiğini kaydedelim. Bu lemma kendi başına da işe yarar.

::: proposition prop:ftgt-conjugate-fields (Eşlenik cisimler ve eşlenik alt gruplar)
$L/K$ bir Galois genişlemesi ve grubu $G$ olsun. $E$ bir ara cisim, $H$ de $G$'nin bir alt grubu olsun ve $\sigma \in G$ alın. Bu durumda
$$ \operatorname{Gal}(L/\sigma(E)) = \sigma\operatorname{Gal}(L/E)\sigma^{-1}, \qquad L^{\sigma H\sigma^{-1}} = \sigma(L^H) . $$
:::

::: proof
$\tau \in G$ olsun. $\tau$, $a \in E$ olan her $\sigma(a)$ elemanını ancak ve ancak $\sigma^{-1}\tau\sigma$ her $a \in E$ elemanını sabit bırakıyorsa sabit bırakır. Bu da $\sigma^{-1}\tau\sigma \in \operatorname{Gal}(L/E)$ olmasıyla, yani $\tau \in \sigma\operatorname{Gal}(L/E)\sigma^{-1}$ olmasıyla denktir. İkinci eşitlik için, $\sigma h\sigma^{-1}$ elemanı $b \in L$ elemanını ancak ve ancak $h$, $\sigma^{-1}(b)$ elemanını sabit bırakıyorsa sabit bırakır. Böylece $b$, $\sigma H\sigma^{-1}$ grubunun tüm elemanlarınca ancak ve ancak $\sigma^{-1}(b) \in L^H$ ise, yani $b \in \sigma(L^H)$ ise sabit kalır.
:::

::: lean prop:ftgt-conjugate-fields
:::

Demek ki $\operatorname{Gal}(L/E)$ ile eşlenik olan alt gruplar (A3, @def:hom-conjugation), $E$'nin eşlenik cisimleri olan $\sigma(E)$ cisimlerine karşılık gelir. İşte teorem.

::: theorem thm:ftgt-fundamental (Galois teorisinin temel teoremi)
$L/K$ sonlu bir Galois genişlemesi ve grubu $G = \operatorname{Gal}(L/K)$ olsun.

1. $H \mapsto L^H$ ve $E \mapsto \operatorname{Gal}(L/E)$ dönüşümleri, $G$'nin $H$ alt grupları ile $L/K$'nın $E$ ara cisimleri arasında birbirinin tersi olan birebir örten dönüşümlerdir. Bu dönüşümler kapsamayı ters çevirir.
2. Her $E$ ara cismi için $[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$ ve $[E : K] = [G : \operatorname{Gal}(L/E)]$ olur.
3. $E/K$, ancak ve ancak $\operatorname{Gal}(L/E)$, $G$'nin bir normal alt grubu ise bir Galois genişlemesidir. Bu durumda $\sigma \mapsto \sigma|_E$ kısıtlaması, çekirdeği $\operatorname{Gal}(L/E)$ olan örten bir $G \to \operatorname{Gal}(E/K)$ homomorfizmasıdır. Dolayısıyla
$$ \operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E) . $$
:::

::: proof
1. $E$ bir ara cisim olsun. @prop:ftgt-galois-over-intermediate gereğince $L/E$ Galois'dır. Bu yüzden $L/E$ için @thm:ftgt-galois-equiv teoremindeki (d) koşulu $L^{\operatorname{Gal}(L/E)} = E$ verir. $H$, $G$'nin bir alt grubu olsun. $H$ sonludur ve @thm:ftgt-artin teoreminin 2. maddesi $\operatorname{Gal}(L/L^H) = H$ verir. Böylece iki dönüşüm birbirinin tersidir. İkisinin de kapsamayı ters çevirdiğini @sec:ftgt-fixed kısmında görmüştük.

2. $L/E$ Galois olduğundan (c) koşulu $\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$ verir. Kule yasası ve Lagrange teoremiyle (A3, @thm:cos-lagrange),
$$ [E : K] = \frac{[L : K]}{[L : E]} = \frac{\lvert G\rvert}{\lvert\operatorname{Gal}(L/E)\rvert} = [G : \operatorname{Gal}(L/E)] . $$

3. $H = \operatorname{Gal}(L/E)$ olsun. Önce $E/K$'nın Galois olduğunu varsayalım ve $\sigma \in G$ alalım. $a \in E$ için $\sigma(a)$, $m_a$ polinomunun bir köküdür ve $E/K$ normal olduğundan tüm kökleri $E$ içindedir. Böylece $\sigma(E) \subseteq E$ olur ve ikisinin $K$ üzerindeki dereceleri aynı olduğundan $\sigma(E) = E$ çıkar. @prop:ftgt-conjugate-fields gereğince $\sigma H\sigma^{-1} = \operatorname{Gal}(L/\sigma(E)) = H$. Demek ki $H$ normaldir.

Tersine, $H$ normal olsun ve $\sigma \in G$ alalım. @prop:ftgt-conjugate-fields gereğince $\sigma(E) = \sigma(L^H) = L^{\sigma H\sigma^{-1}} = L^H = E$ olur. $a \in E$ olsun. @prop:ftgt-orbit-minpoly gereğince $m_a$, birbirinden farklı $\sigma(a)$ değerleri üzerinden $x - \sigma(a)$ çarpanlarının çarpımıdır ve bu değerlerin hepsi $E$ içindedir. Böylece $m_a$ polinomu $E$ üzerinde farklı köklerle parçalanır. Dolayısıyla $E/K$ normal ve ayrılabilirdir.

Her iki durumda da her $\sigma \in G$ için $\sigma(E) = E$ olur, yani $\sigma|_E$ kısıtlaması $\operatorname{Gal}(E/K)$ içindedir. Kısıtlama bileşkeyi korur, dolayısıyla bir $G \to \operatorname{Gal}(E/K)$ homomorfizmasıdır. Çekirdeği, $E$'yi sabit bırakan $\sigma$ elemanlarının kümesidir, yani $H$'dir. Birinci izomorfizma teoremiyle (A3, @thm:hom-first-isomorphism) görüntünün mertebesi $\lvert G\rvert/\lvert H\rvert = [E : K]$ olur. $E/K$ Galois olduğundan $\lvert\operatorname{Gal}(E/K)\rvert = [E : K]$ de geçerlidir. Bu yüzden kısıtlama örtendir ve $\operatorname{Gal}(E/K) \cong G/H$ olur.
:::

::: lean thm:ftgt-fundamental
:::

Teorem, ara cisimlerin kafesini, $G$'nin [[subgroup-lattice|alt grup kafesinin]] (A3, @def:cos-subgroup-lattice) baş aşağı çevrilmiş hâline dönüştürür. Aşikâr grup $L$'ye, $G$ ise $K$'ya gider. $K$ üzerinde derecesi $d$ olan bir cisim, indeksi $d$ olan bir alt gruba gider. Bir cisim zincirindeki $d$ dereceli bir adım, alt grup zincirinde $d$ indeksli bir adım olur.

## Bölüm grubu

Madde 3 en açık biçimde bir örnekte görülür. $L = \mathbb{Q}(\theta, \omega)$ alın, burada $\theta = \sqrt[3]{2}$, $G = S_3$ ve $E = \mathbb{Q}(\omega)$ olsun. $\rho$ otomorfizması $\omega$'yı sabit bırakır, dolayısıyla $\operatorname{Gal}(L/E) = \langle\rho\rangle = A_3$ olur. Bu, çift permütasyonlardan oluşan alterne gruptur. İndeksi 2 olduğundan normaldir ve $E/\mathbb{Q}$, $x^2 + x + 1$ polinomunun parçalanma cismi olarak Galois'dır. $E$'ye kısıtlama, $A_3$'ün üç elemanını birim dönüşüme, üç yansıma olan $\kappa, \rho\kappa, \rho^2\kappa$ elemanlarını ise $\mathbb{Q}(\omega)$ üzerinde karmaşık eşlenik almaya gönderir (@fig:ftgt-quotient).

::: figure fig:ftgt-quotient {fig=a5-ftgt-quotient width=0.8}
$S_3 = \operatorname{Gal}(\mathbb{Q}(\theta, \omega)/\mathbb{Q})$ grubundan $\mathbb{Q}(\omega)$'ya kısıtlama. $A_3 = \{1, \rho, \rho^2\}$ yan kümesi $\omega$'yı sabit bırakır ve birim dönüşüme gider. $\kappa A_3$ yan kümesi $\omega$'yı $\omega^2$'ye gönderir ve karmaşık eşlenik almaya gider. Çekirdek $A_3 = \operatorname{Gal}(L/\mathbb{Q}(\omega))$'dir.
:::

Şimdi $E = \mathbb{Q}(\theta)$ alın. @ex:ftgt-fixed-kappa gereğince $\operatorname{Gal}(L/E) = \langle\kappa\rangle$ olur. Bu alt grup normal değildir: $\rho\kappa\rho^{-1} = \rho^2\kappa$. Dolayısıyla $\mathbb{Q}(\theta)/\mathbb{Q}$ Galois değildir ve bunu zaten biliyorduk. @prop:ftgt-conjugate-fields daha fazlasını söyler. Eşlenik alt grup $\langle\rho^2\kappa\rangle$, $\rho(\mathbb{Q}(\theta)) = \mathbb{Q}(\omega\theta)$ cismine karşılık gelir. Mertebesi 2 olan üç alt grup eşleniktir ve üç kübik cisim $\mathbb{Q}(\theta)$, $\mathbb{Q}(\omega\theta)$, $\mathbb{Q}(\omega^2\theta)$ de eşleniktir. Bunlar birbirinden farklı, ama $\mathbb{Q}$ üzerinde izomorf cisimlerdir ve her biri $x^3 - 2$ polinomunun bir kökü tarafından üretilir.

::: example ex:ftgt-abelian (Değişmeli gruplar)
$G$ değişmeli ise her alt grup normaldir. Bu yüzden $L/K$'nın her ara cismi $K$ üzerinde Galois'dır ve grubu $G$'nin bir bölüm grubudur. Bu durum, $G = V_4$ olan $\mathbb{Q}(\sqrt 2, \sqrt 3)$ için, $G$ devirli olan sonlu cisimler için ve $G \cong (\mathbb{Z}/7)^\times$ olan $\mathbb{Q}(\zeta_7)$ için geçerlidir. Örneğin $\operatorname{Gal}(\mathbb{Q}(\sqrt{-7})/\mathbb{Q}) \cong (\mathbb{Z}/7)^\times/\{1, 2, 4\}$ olur ve mertebesi 2'dir.
:::

## En büyük ortak alt sınır ve en küçük ortak üst sınır

Eşleme kapsamayı ters çevirir, dolayısıyla bir kafesin iki işleminin yerini değiştirir. $E_1, E_2$ ara cisimleri için ikisinin de içinde kalan en büyük cisim $E_1 \cap E_2$, ikisini de içeren en küçük cisim ise bileşik cisim $E_1E_2$'dir (@def:fext-compositum). Alt gruplar için işlemler $H_1 \cap H_2$ ve ikisinin ürettiği alt grup olan $\langle H_1, H_2\rangle$'dir. $H_i = \operatorname{Gal}(L/E_i)$ ile,
$$ \operatorname{Gal}(L/E_1E_2) = H_1 \cap H_2, \qquad \operatorname{Gal}(L/E_1 \cap E_2) = \langle H_1, H_2\rangle . $$
Birincisi için, bir otomorfizma $E_1E_2$'yi ancak ve ancak $E_1$'i ve $E_2$'yi sabit bırakıyorsa sabit bırakır, çünkü $E_1E_2$ bu ikisi tarafından üretilir. İkincisi için, $E_1 \cap E_2$ ikisinin de içinde kalan en büyük cisimdir. Madde 1 gereğince bu cisim, her iki $H_i$ alt grubunu da içeren en küçük alt gruba karşılık gelir.

Örneğin $\mathbb{Q}(\theta, \omega)$ içinde $\mathbb{Q}(\theta)$ ve $\mathbb{Q}(\omega)$ cisimlerinin grupları $\langle\kappa\rangle$ ve $\langle\rho\rangle$'dur. Bunların kesişimi $\{1\}$'dir ve ikisi $S_3$'ü üretir. Dolayısıyla $\mathbb{Q}(\theta)\mathbb{Q}(\omega) = L$ ve $\mathbb{Q}(\theta) \cap \mathbb{Q}(\omega) = \mathbb{Q}$ olur.

::: pitfall pit:ftgt-needs-galois (Eşleme bir Galois genişlemesi ister)
Galois olmayan bir genişleme için iki dönüşüm birbirinin tersi olan birebir örten dönüşümler değildir. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ genişlemesinin $\mathbb{Q}$ ve $\mathbb{Q}(\sqrt[3]{2})$ olmak üzere iki ara cismi vardır, ama grubu aşikârdır ve tek bir alt grubu vardır. Çare, normal kapanışa geçmektir; burada bu $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cismidir. O zaman $\mathbb{Q}(\sqrt[3]{2})$'nin cisimleri, bu cismin içinde yer alan cisimlerdir ve $\langle\kappa\rangle$'yı içeren alt gruplarla eşleşir.
:::

::: check chk:ftgt-fundamental
1. Grubu $S_3$ olan bir Galois genişlemesinin kaç ara cismi vardır ve bunlardan kaçı taban cisim üzerinde Galois'dır?
2. $L/K$ derecesi 12 olan bir Galois genişlemesi ve $E$, $K$ üzerinde derecesi 3 olan bir ara cisim olsun. $\lvert\operatorname{Gal}(L/E)\rvert$ kaçtır?
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6)$ ve $\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 6)$ cisimlerini alt gruplardan hesaplayın.
:::

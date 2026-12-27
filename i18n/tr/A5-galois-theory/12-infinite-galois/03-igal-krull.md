---
title: Sonsuz Galois grupları ve Krull topolojisi
source: content/A5-galois-theory/12-infinite-galois/03-igal-krull.md
source_hash: "84fe6468"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\overline{\mathbb{F}}_p$ için otomorfizmalar sonlu alt cisimlerden okunmuştu. Bu kısım aynısını normal ve ayrılabilir olan her cebirsel genişleme için yapar. Ayrıca Galois grubuna temel teoremin ihtiyaç duyduğu topolojiyi verir.

## Ters limit olarak Galois grupları

Sonlu olsun ya da olmasın, normal (@def:sepn-normal) ve ayrılabilir olan bir $L/K$ cebirsel genişlemesine Galois denir. Bu, $L/K$'nin sonlu olması koşulu olmadan @def:ftgt-galois-extension tanımıdır. $\operatorname{Aut}(L/K)$ için $\operatorname{Gal}(L/K)$ yazarız. $\overline{\mathbb{F}}_p/\mathbb{F}_p$, $\mathbb{Q}(\zeta_{p^k} : k \geq 1)/\mathbb{Q}$ ve $\overline{\mathbb{Q}}/\mathbb{Q}$ (@ex:fext-algebraic-numbers) genişlemeleri Galois genişlemesidir. Burada $\zeta_{p^k} = e^{2\pi i/p^k}$ alınır.

::: proposition prop:igal-finite-pieces (Sonlu Galois parçaları)
$L/K$ Galois olsun ve $\mathcal{E}$, $E/K$ sonlu Galois olan ara cisimler $E$'nin kümesi olsun.

1. Her $\alpha \in L$ bir $E \in \mathcal{E}$ içinde yer alır.
2. $E, E' \in \mathcal{E}$ ise $EE'$ bileşik cismi $\mathcal{E}$ içindedir.
3. Her $\sigma \in \operatorname{Gal}(L/K)$, her $E \in \mathcal{E}$ cismini kendisi üzerine gönderir.
:::

::: proof
1. $L/K$ ayrılabilir ve normal olduğundan $m_\alpha$ minimal polinomu ayrılabilirdir ve $L$ üzerinde parçalanır. $E$, bu polinomun köklerinin $K$ üzerinde ürettiği cisim olsun. Bu cisim ayrılabilir bir polinomun parçalanma cismidir, dolayısıyla @thm:ftgt-galois-equiv gereğince $E \in \mathcal{E}$.

2. Bu, @prop:ftgt-compositum önermesinin 2. maddesidir.

3. $E$'yi bir $f \in K[x]$ polinomunun parçalanma cismi olarak yazın. O zaman $\sigma$, $f$'nin $L$ içindeki köklerini permüte eder, dolayısıyla $\sigma(E) \subseteq E$. Sonlu boyutlu $E$ uzayından kendisine giden birebir $K$-doğrusal dönüşüm örtendir.
:::

::: lean prop:igal-finite-pieces
:::

Madde 3 gereğince kısıtlama, her $E \in \mathcal{E}$ için bir $\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$ homomorfizması verir. $\mathcal{E}$'yi kapsamayla sıralayın. Madde 2 gereğince bu bir yönlendirilmiş kümedir ve $E \subseteq E'$ için kısıtlama $\operatorname{Gal}(E'/K) \to \operatorname{Gal}(E/K)$ dönüşümlerini verir.

::: theorem thm:igal-galois-limit (Ters limit olarak Galois grubu)
$L/K$ Galois olsun. Kısıtlama şu izomorfizmayı verir:
$$ \operatorname{Gal}(L/K) \to \varprojlim_{E \in \mathcal{E}} \operatorname{Gal}(E/K) . $$
Dolayısıyla $\operatorname{Gal}(L/K)$ bir profinit gruptur.
:::

::: proof
$\sigma|_E$ kısıtlamaları uyumludur ve kısıtlama çarpımı korur. Her $\sigma|_E$ birim dönüşüm ise @prop:igal-finite-pieces önermesinin 1. maddesi gereğince $\sigma$, $L$'yi sabit bırakır.

$(\sigma_E)$ uyumlu bir aile olsun. $\alpha \in L$ için $\alpha \in E$ olan bir $E$ seçin ve $\sigma(\alpha) = \sigma_E(\alpha)$ olarak tanımlayın. Ayrıca $\alpha \in E'$ ise $\sigma_{EE'}$ hem $\sigma_E$'ye hem $\sigma_{E'}$'ye kısıtlanır, dolayısıyla iki seçim aynıdır. Herhangi iki eleman ortak bir $E$ içinde yer alır ve orada $\sigma_E$ bir cisim otomorfizmasıdır. Böylece $\sigma$, $K$'yi sabit bırakan bir homomorfizmadır ve $(\sigma_E^{-1})$ ailesi onun tersini verir.
:::

::: lean thm:igal-galois-limit
:::

$\overline{\mathbb{F}}_p$ için $\mathcal{E}$ içindeki cisimler $\mathbb{F}_{p^n}$'lerdir ve bu durumda @thm:igal-galois-fp elde edilir.

## Otomorfizmaları genişletmek

Temel teorem daha fazlasını ister: sonlu bir parçanın her otomorfizması $L$'ye genişlemelidir. Bunu $L$ sayılabilir olduğunda ispatlıyoruz. Bu, @sec:igal-absolute kısmındaki genel $K^{\mathrm{sep}}$ dışında bu bölümdeki her genişlemeyi kapsar. Sayılabilir bir cismin cebirsel genişlemesi sayılabilirdir, çünkü sayılabilir çoklukta polinom vardır ve her birinin sonlu sayıda kökü vardır (@prop:card-countable-union).

::: proposition prop:igal-extend (Gömmeleri genişletmek)
$L/K$ Galois olsun, $L$ sayılabilir olsun ve $F$ bir ara cisim olsun. $K$'yi sabit bırakan her $\rho \colon F \to L$ homomorfizması, $L$'nin bir otomorfizmasına genişler.
:::

::: proof
$L$'nin elemanlarını $\alpha_1, \alpha_2, \dots$ olarak listeleyin. $M_n$, $K$ üzerinde $m_{\alpha_1}\cdots m_{\alpha_n}$ polinomunun köklerinin ürettiği cisim olsun. O zaman $M_1 \subseteq M_2 \subseteq \cdots$ cisimleri $K$ üzerinde sonlu Galois'dır ve birleşimleri $L$'dir.

$\rho$'yu önce $FM_1$'e, sonra $FM_2$'ye ve böyle devam ederek genişletiriz; her adım bir öncekini genişletir. $\tau$, $F \subseteq A$ olan bir $A$ cisminde tanımlı olsun ve $\beta \in L$ olsun. $\beta$'nın $A$ üzerindeki minimal polinomu $g$, $m_\beta$'yı böler. Dolayısıyla $g^\tau$, $m_\beta^\tau = m_\beta$'yı böler ve bunun kökleri $L$ içindedir. $g^\tau$'nun $L$ içinde bir $\beta'$ kökünü seçin. @thm:splf-extension gereğince $\tau$, $\beta \mapsto \beta'$ olacak biçimde $A(\beta)$'ya genişler. $M_n$'nin sonlu sayıdaki üreteçlerini sırayla eklemek, $\tau$'yu $FM_{n-1}$'den $FM_n$'ye taşır.

Bu dönüşümlerin birleşimi, $K$'yi sabit bırakan bir $\sigma \colon L \to L$ homomorfizmasıdır. @prop:igal-finite-pieces önermesinin 3. maddesindeki gibi her $M_n$'yi $M_n$ içine, dolayısıyla $M_n$ üzerine eşler. Böylece $\sigma$ örtendir.
:::

::: lean prop:igal-extend
:::

Sayılamaz bir $L$ için aynı ispat, tümevarım yerine Zorn lemması (@thm:fld-zorn) ile yürür. @thm:aclo-uniqueness teoreminin 1. maddesi bu akıl yürütmeyi verir. $F = E \in \mathcal{E}$ alındığında önerme, $\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$ kısıtlamasının örten olduğunu söyler.

## Krull topolojisi

$G = \operatorname{Gal}(L/K)$ olsun. $E \in \mathcal{E}$ için $N_E = \operatorname{Gal}(L/E)$ yazın; bu, $E$'ye kısıtlamanın çekirdeğidir. Bu bir normal alt gruptur ve kısıtlama örten olduğunda $G/N_E \cong \operatorname{Gal}(E/K)$ grubunun mertebesi $[E : K]$'dır.

::: definition def:igal-krull (Krull topolojisi)
$L/K$, grubu $G$ olan bir Galois genişlemesi olsun. $U \subseteq G$ alt kümesi, her $\sigma \in U$ için $\sigma N_E \subseteq U$ olacak şekilde bir $E \in \mathcal{E}$ varsa **Krull topolojisi** (Krull topology) bakımından açıktır. Tümleyeni açık olan alt küme kapalıdır. $A \subseteq G$ kümesinin kapanışı $\overline{A}$, her $\sigma N_E$ kümesinin $A$ ile kesiştiği $\sigma$'ların kümesidir.
:::

::: lean def:igal-krull
:::

$\sigma N_E$ kümeleri, $E$ üzerinde $\sigma$ ile örtüşen elemanlardır. Yani $\sigma$, ancak ve ancak her sonlu $E$ parçasında $A$'nın bir elemanı $\sigma$ ile örtüşüyorsa $A$'nın kapanışındadır. Bir $H$ alt grubu için bu şöyle yazılır:
$$ \overline{H} = \{\sigma \in G : \sigma|_E \in H|_E \text{ şu değerlerin her biri için: } E \in \mathcal{E}\} , $$
burada $H|_E$, $H$'nin $\operatorname{Gal}(E/K)$ içindeki görüntüsüdür. $\overline{H} = H$ ise alt grup kapalıdır. @prop:igal-finite-pieces önermesinin 2. maddesi gereğince $N_E \cap N_{E'} = N_{EE'}$ olur ve bu, açık kümelerin bir topoloji oluşturmasını sağlar.

::: proposition prop:igal-closed-open (Açık ve kapalı alt gruplar)
$L/K$, grubu $G$ olan bir Galois genişlemesi olsun ve $H$ bir alt grup olsun.

1. $\overline{H}$, $H$'yi içeren bir alt gruptur ve $\overline{\overline{H}} = \overline{H}$. $H \subseteq H'$ ise $\overline{H} \subseteq \overline{H'}$.
2. $K$ üzerinde sonlu olsun ya da olmasın, her $F$ ara cismi için $\operatorname{Gal}(L/F)$ kapalıdır.
3. $H$, ancak ve ancak bir $N_E$'yi içeriyorsa açıktır. Açık bir alt grup kapalıdır ve indeksi sonludur.
4. Sonlu indeksli kapalı bir alt grup açıktır.
:::

::: proof
1. $\sigma|_E, \tau|_E \in H|_E$ ise $(\sigma\tau^{-1})|_E \in H|_E$. $\sigma \in \overline{\overline{H}}$ ve $E \in \mathcal{E}$ ise $E$ üzerinde $\sigma$ ile örtüşen bir $\tau \in \overline{H}$ vardır ve $E$ üzerinde $\tau$ ile örtüşen bir $h \in H$ vardır. Son iddia formülden çıkar.

2. $\sigma \in \overline{\operatorname{Gal}(L/F)}$ ve $\alpha \in F$ olsun. $\alpha \in E$ olan bir $E \in \mathcal{E}$ ve $\tau|_E = \sigma|_E$ olan bir $\tau \in \operatorname{Gal}(L/F)$ alın. O zaman $\sigma(\alpha) = \tau(\alpha) = \alpha$.

3. Açık bir $H$, $1$'i içerir, dolayısıyla bir $N_E$'yi içerir. Tersine, $N_E \subseteq H$ ise her $\sigma \in H$ için $\sigma N_E \subseteq H$. $H$'nin indeksi en çok $N_E$'nin indeksi kadardır ve bu da en çok $\lvert\operatorname{Gal}(E/K)\rvert$'dir. $\sigma \in \overline{H}$ ise $E$ üzerinde $\sigma$ ile örtüşen bir $h \in H$ vardır, dolayısıyla $\sigma \in hN_E \subseteq H$.

4. $\sigma_1 H, \dots, \sigma_r H$, $H$ dışındaki yan kümeler olsun ve $\tau \in H$ olsun. O zaman $\sigma_i^{-1}\tau \notin H = \overline{H}$. Dolayısıyla her $i$ için $\sigma_i^{-1}\tau N_{E_i}$ kümesi $H$ ile kesişmeyecek biçimde bir $E_i$ vardır, yani $\tau N_{E_i}$ kümesi $\sigma_i H$ ile kesişmez. $E = E_1\cdots E_r$ ile $\tau N_E$ kümesi hiçbir $\sigma_i H$ ile kesişmez, dolayısıyla $\tau N_E \subseteq H$.
:::

::: lean prop:igal-closed-open
:::

## Profinit tam sayıların açık alt grupları

$L = \overline{\mathbb{F}}_p$ alın; burada $G \cong \widehat{\mathbb{Z}}$ olur. $N_{\mathbb{F}_{p^n}}$ çekirdeği, $a_n = 0$ olan ailelerin kümesidir. Bu, $n$'nin katlarından oluşan $n\widehat{\mathbb{Z}}$ kümesidir (@exr:igal-finite-index). Dolayısıyla açık alt gruplar, bir $n\widehat{\mathbb{Z}}$'yi içeren alt gruplardır ve temel açık kümeler $a + n\widehat{\mathbb{Z}}$ yan kümeleridir.

Yan kümeler, $n$ bölünebilirlik bakımından büyüdükçe iç içe geçer. 2-adik kısım için @fig:igal-cosets içindeki gibi iç içe geçerler. $2^k\mathbb{Z}_2$'nin her yan kümesi, $2^{k+1}\mathbb{Z}_2$'nin iki yan kümesine ayrılır ve bir eleman, bu yan kümelerden küçülen bir zincirin tek ortak noktasıdır.

::: figure fig:igal-cosets {fig=a5-igal-cosets width=0.95}
$\mathbb{Z}_2$ içinde $k = 0, \dots, 4$ için $2^k\mathbb{Z}_2$ yan kümeleri, iç içe çubuklar olarak çizilmiştir. Her çubuk $2^k$ modülündeki kalanıyla etiketlenmiştir ve iki yükseltme için iki çubuğa ayrılır. Vurgulanan $0, 1, 3, 3, 11$ çubukları $1/3$ elemanına doğru küçülür.
:::

$\langle\operatorname{Fr}\rangle = \{\operatorname{Fr}^k : k \in \mathbb{Z}\}$ alt grubu kapalı değildir. Her $(a_n)$ ailesi ve her $n$ düzeyi için $\operatorname{Fr}^{a_n}$ kuvveti, $\mathbb{F}_{p^n}$ üzerinde aileyle örtüşür. Dolayısıyla $\overline{\langle\operatorname{Fr}\rangle} = G$, ama @ex:igal-not-power gereğince $\langle\operatorname{Fr}\rangle \neq G$. Kapanışı $G$ olan alt gruba yoğun denir. Yani $\operatorname{Fr}$, $G$'nin bir topolojik üretecidir: ürettiği grubun kapanışı $G$'dir.

::: check chk:igal-krull
1. $L = \overline{\mathbb{F}}_p$ olsun. $G$'nin hangi elemanları $\operatorname{Fr}\,N_{\mathbb{F}_{p^6}}$ açık kümesindedir? Bunların 2, 3 ve 6. düzeylerdeki ailelerini verin.
2. $\widehat{\mathbb{Z}}$'nin $\{0\}$ alt grubu açık mıdır? Kapalı mıdır?
3. $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ kısıtlamasının çekirdeğinin indeksi neden tam olarak $n$'dir?
:::

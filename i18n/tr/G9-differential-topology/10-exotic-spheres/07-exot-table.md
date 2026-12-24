---
title: Bilinenler
source: content/G9-differential-topology/10-exotic-spheres/07-exot-table.md
source_hash: "04bbe1e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım sonuçları ispatsız olarak ifade eder. Bu sonuçlar birlikte, bir kürenin kaç pürüzsüz yapısı olduğu sorusunu birçok boyutta cevaplar. İspatların büyük bölümünde asıl işi homotopi teorisi yapar: $\Theta_n$ grubu, küreler arası dönüşümlerin gruplarıyla karşılaştırılır.

## Sonlu sayıda

Teğet demeti aşikâr olan bir manifolda *paralelleştirilebilir* denir. $n + 1$ boyutlu kompakt paralelleştirilebilir bir manifoldun sınırı olan bütün homotopi kürelerinin sınıflarının kümesi $bP_{n+1} \subseteq \Theta_n$ olsun.

::: theorem thm:exot-kervaire-milnor (Kervaire ve Milnor, ifade) {lean="none: Mathlib has no cobordism relation and no stable homotopy groups"}
1. $\Theta_n$, $n \geq 4$ için sonlu bir gruptur.
2. $bP_{n+1}$, $\Theta_n$ grubunun sonlu devirli bir alt grubudur. Çift $n$ için $0$'dır. $n + 1 = 4k + 2$ için bir ya da iki elemanı vardır.
3. $k \geq 2$ olsun. O zaman $bP_{4k}$, $TS^{2k}$ demetinin disk demetlerinin $E_8$ boyunca borulamasının sınırı tarafından üretilir ve mertebesi şudur:
$$ |bP_{4k}| = 2^{2k-2} \bigl( 2^{2k-1} - 1 \bigr) \cdot \text{şunun payı: } \frac{4 |B_{2k}|}{k} . $$ {#eq:exot-bp-order}
:::

[@kervairemilnor1963] makalesi madde 1 ile 2'yi ve madde 3'ün büyük bölümünü içerir. Madde 3'teki son çarpan, kürelerin kararlı homotopi gruplarına giden bir $J$ homomorfizmasının görüntüsünden gelir. Madde 3'teki son biçim, bu görüntü üzerine daha sonra yapılan çalışmaları kullanır ve onu Wang ile Xu'nun Teorem 1.7'sinden alıyoruz [@wangxu2017]. @sec:exot-plumbing kısmındaki $W$ manifoldu paralelleştirilebilirdir, bu yüzden $\Sigma_E$, $bP_8$ grubunu üretir.

*Bernoulli sayıları.* Burada $B_2 = \frac16$, $B_4 = -\frac1{30}$, $B_6 = \frac1{42}$, $B_8 = -\frac1{30}$ ve $B_{10} = \frac5{66}$ olur. Bazı kitaplar yalnızca $0$ olmayan sayıları numaralar ve işaretleri yazmaz. O zaman bizim $|B_{2k}|$ sayımız onların $B_k$ sayısıdır.

::: example ex:exot-bp-orders (İlk dört mertebe)
$k = 2$ için $4|B_4|/2 = \frac1{15}$ olur ve pay $1$'dir. Demek ki $|bP_8| = 4 \cdot 7 = 28$. $k = 3$ için $4|B_6|/3 = \frac{2}{63}$ ve $|bP_{12}| = 16 \cdot 31 \cdot 2 = 992$ olur. $k = 4$ için $4|B_8|/4 = \frac1{30}$ ve $|bP_{16}| = 64 \cdot 127 = 8128$ olur. $k = 5$ için $4|B_{10}|/5 = \frac{2}{33}$ ve $|bP_{20}| = 256 \cdot 511 \cdot 2 = 261632$ olur.
:::

$\Theta_n$ grubunun öbür parçası, yani $\Theta_n/bP_{n+1}$ bölümü, kürelerin kararlı homotopi gruplarından gelir. Tablo her iki parçayı gösterir [@kervairemilnor1963; @isaksenwangxu2023]. @fig:exot-orders çarpımı gösterir.

| $n$ | $\Theta_n$ grubunun mertebesi | $bP_{n+1}$ grubunun mertebesi | bölümün mertebesi |
| --- | --- | --- | --- |
| 5 | 1 | 1 | 1 |
| 6 | 1 | 1 | 1 |
| 7 | 28 | 28 | 1 |
| 8 | 2 | 1 | 2 |
| 9 | 8 | 2 | 4 |
| 10 | 6 | 1 | 6 |
| 11 | 992 | 992 | 1 |
| 12 | 1 | 1 | 1 |
| 13 | 3 | 1 | 3 |
| 14 | 2 | 1 | 2 |
| 15 | 16 256 | 8128 | 2 |
| 16 | 2 | 1 | 2 |
| 17 | 16 | 2 | 8 |
| 18 | 16 | 1 | 16 |
| 19 | 523 264 | 261 632 | 2 |
| 20 | 24 | 1 | 24 |

::: figure fig:exot-orders {fig=g9-exot-orders width=1.0}
$\Theta_n$ grubunun $n = 5, \dots, 20$ için mertebesi, logaritmik ölçekte. Her sütunun koyu parçası $bP_{n+1}$, açık renkli parçası bölümdür. $7$ ve $11$ boyutlarında her homotopi küresi paralelleştirilebilir bir manifoldu sınırlar. $15$ ve $19$ boyutlarında bunların tam yarısı böyledir.
:::

$n \geq 5$ için $\Theta_n$ grubunun mertebesi, yönlendirmeyi koruyan difeomorfizmalar farkıyla yönlendirilmiş homotopi kürelerinin sayısıdır. Yönlendirmeyi unutursak $\Sigma$ ile $-\Sigma$'yı bir sayarız. $7$ boyutunda grup, mertebesi $28$ olan devirli gruptur. $0$ ve $14$ elemanlarının her biri kendi tersidir, öbür $26$ eleman ise $13$ çift oluşturur. Demek ki $S^7$ topolojik manifoldunun difeomorfizmalar farkıyla $15$ pürüzsüz yapısı vardır ve bunların $14$'ü egzotiktir.

## 7 boyutunun tamamı

$\ell$ sayısı $28$ sınıf üzerinde yalnızca $7$ değer alır. Eells ve Kuiper daha ince bir sayı buldu [@eellskuiper1962]. Bir $W$ manifoldu bağlantılıysa ve $\pi_1(W)$, $\pi_2(W)$ ve $\pi_3(W)$ grupları $0$ ise $W$'ye *3-bağlantılı* denir. Bütün $W_{h,j}$ manifoldları ve 4-kürelerin borulamaları 3-bağlantılıdır.

::: theorem thm:exot-eells-kuiper (Eells ve Kuiper, ifade) {lean="none: Mathlib has no characteristic classes of vector bundles"}
$\Sigma$, $7$ boyutlu yönlendirilmiş bir homotopi küresi olsun. $\Sigma$, kompakt, yönlendirilmiş, 3-bağlantılı bir $W$ 8-manifoldunun sınırıdır. Şu sayı
$$ \mu(\Sigma) = \frac{p_1^2[W] - 4\sigma(W)}{2^7 \cdot 7} \in \mathbb{Q}/\mathbb{Z} $$ {#eq:exot-eells-kuiper}
$W$'ye bağlı değildir ve $28\mu(\Sigma)$, mod $28$ bir tam sayıdır. $28\mu \colon \Theta_7 \to \mathbb{Z}/28$ dönüşümü bir izomorfizmadır.
:::

Demek ki iki homotopi 7-küresi, ancak ve ancak aynı $\mu$ değerine sahipse yönlendirme korunarak difeomorftur. $M_{h,1-h}$ için $p_1^2 = 4k^2$ ve $\sigma = 1$ olur, burada $k = 2h - 1$. Buradan şunu elde ederiz:
$$ 28 \, \mu(M_{h,1-h}) = \frac{4k^2 - 4}{32} = \frac{k^2 - 1}{8} = \frac{h(h-1)}{2} \bmod 28 . $$ {#eq:exot-mu-bundle}
Borulama için $28\mu(\Sigma_E) = -32/32 = -1$ olur. Demek ki, @thm:exot-kervaire-milnor teoreminin 3. maddesinin söylediği gibi, $\Sigma_E$ bir üreteçtir.

*$\ell$ ile ilişki.* $32 \cdot 28\mu = p_1^2 - 4\sigma$ eşitliği vardır. Bu, mod $7$ şöyledir: $4 \cdot 28\mu \equiv p_1^2 - 4\sigma$. $2$ ile çarpın: $28\mu \equiv 2p_1^2 - 8\sigma \equiv \ell$. Demek ki $\ell$, mod $7$ alınan $28\mu$ sayısıdır.

::: example ex:exot-sixteen (Hangi küreler demettir?)
Bütün $h$ tam sayıları için $h(h-1)/2$ sayıları mod $28$ şunlardır:
$$ 0, 1, 3, 6, 7, 8, 10, 13, 14, 15, 17, 20, 21, 22, 24, 27 . $$ {#eq:exot-sixteen}
Bunlar $16$ değerdir. Demek ki $28$ yönlendirilmiş sınıfın $16$ tanesi $M_{h,1-h}$ küre demetleridir: standart küre ve $27$ egzotik kürenin $15$ tanesi. Ters yönlendirmelerle dört yeni değer gelir: $4$, $11$, $18$ ve $25$. Demek ki yönlendirme olmadan $15$ pürüzsüz yapının $11$ tanesi böyle demetlerdir. $27 = -1$ sayısı ortaya çıkar, örneğin $h = 11$ için, çünkü $55 = 2 \cdot 28 - 1$. Demek ki $\Sigma_E$, Milnor'un demetlerinden biridir: $M_{11,-10}$.
:::

Crowley ve Escher bütün $M_{h,j}$ manifoldlarını, $h + j \neq \pm 1$ olanları da içerecek şekilde sınıflandırır [@crowleyescher2003].

## Denklemler

Karmaşık bir polinom ikinci bir tür formül verir. $a_i \geq 2$ üsleriyle $f = z_1^{a_1} + \dots + z_5^{a_5}$ olsun. $\mathbb{C}^5$ içindeki $f = 0$ kümesinin orijinde bir tekil noktası vardır. Bu noktanın *bağı* şudur:
$$ \Sigma(a_1, \dots, a_5) = \{ z \in \mathbb{C}^5 : f(z) = 0 , \ |z| = 1 \} , $$ {#eq:exot-brieskorn}
bu, $7$ boyutlu pürüzsüz bir manifolddur. Brieskorn, böyle bir bağın ne zaman bir homotopi küresi olduğunu ve hangi sınıfta bulunduğunu buldu [@brieskorn1966]. $r = 1, \dots, 28$ olmak üzere 28 tane $\Sigma(6r - 1, 3, 2, 2, 2)$ bağı, $\Theta_7$ grubunun $28$ elemanının hepsini temsil eder. @exr:exot-brieskorn daha fazlasını sorar.

Demek ki egzotik bir küre, iki kısa denklemin çözüm kümesi olabilir. Gromoll ve Meyer bunlardan birini bir matris grubunun bölümü olarak betimledi; böylece bu kürenin, kesit eğriliği hiçbir yerde negatif olmayan bir metriği vardır [@gromollmeyer1974].

## Egzotik küresi olmayan boyutlar

Tabloda $n = 5$, $6$ ve $12$ için değer $1$'dir. Hangi boyutlarda küre üzerinde yalnız bir pürüzsüz yapı vardır?

::: theorem thm:exot-wang-xu (Wang ve Xu, ifade) {lean="none: Mathlib has no stable homotopy groups of spheres"}
$n$ tek sayı olmak üzere, $S^n$'ye homeomorf her manifoldun $S^n$'ye difeomorf olduğu $n$ boyutları tamı tamına $1$, $3$, $5$ ve $61$'dir.
:::

İspat [@wangxu2017] içindedir. $61$ durumu, kararlı homotopi gruplarının uzun bir hesabını gerektirir. Çift $n > 4$ boyutları için bilinen örnekler $6$, $12$ ve $56$'dır ve başka örnek olmadığı bir sanıdır [@isaksenwangxu2023].

*Kervaire'in sorusu.* @thm:exot-kervaire-milnor teoreminin 2. maddesindeki $bP_{4k+2}$ grubunun, ancak ve ancak belirli bir değişmez $4k + 2$ boyutlu bir çatılı manifold üzerinde $1$ değerini alıyorsa tek bir elemanı vardır. Bu, $2$, $6$, $14$, $30$ ve $62$ boyutlarında olur. Hill, Hopkins ve Ravenel bunun en çok bir boyutta daha, $126$ boyutunda olabileceğini ispatladı [@hillhopkinsravenel2016]. Bu son durum için Lin, Wang ve Xu'nun, bunun gerçekten olduğuna dair 2024 tarihli bir ön baskıda bir ispatı vardır [@linwangxu2024].

*4 boyutu.* Egzotik bir 4-küre olup olmadığına karar veren hakemli bir ispat bilinmiyor (notlara bakın). Bu bölümün yöntemleri bu konuda hiçbir şey söylemez. Bir homotopi 4-küresi $S^4$'e homeomorftur [@freedman1982] ve $\Theta_4 = 0$ içinde $0$'ı temsil eder. Bir difeomorfizmaya giden son adım eksiktir.

::: check chk:exot-table
1. @eq:exot-bp-order eşitliğinden $|bP_{12}|$ mertebesini hesaplayın.
2. $1 \leq h \leq 4$ olan $M_{h,1-h}$ kürelerinden hangileri $S^7$'ye difeomorftur?
3. $\ell(M_{7,-6}) = 0$. $M_{7,-6}$ egzotik midir?
4. $\Theta_7$ içinde $[M_{3,-2}]$ sınıfını $[M_{2,-1}]$ sınıfının bir katı olarak ifade edin.
:::

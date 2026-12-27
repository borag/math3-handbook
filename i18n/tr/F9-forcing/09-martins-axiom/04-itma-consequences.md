---
title: Ağaçlar, çarpımlar ve kodlar
source: content/F9-forcing/09-martins-axiom/04-itma-consequences.md
source_hash: "4b9ddd21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aksiyomun üç sonucu daha kümeler teorisinin kendisine aittir. İlk ikisi, $\mathbf{V} = \mathbf{L}$ ise var olan nesneleri dışlar. Üçüncüsü kardinallerin kuvvetlerini hesaplar.

## Suslin doğrusu yoktur

Kısım 3.7'de ◊ ilkesi bir Suslin ağacı, dolayısıyla bir Suslin doğrusu verdi. Böyle bir ağacın kendisi ccc özelliğini taşıyan bir kısmi sıralı kümedir ve bu onun sonu olur.

::: theorem thm:itma-suslin (MA ve Suslin hipotezi)
$\mathrm{MA}(\aleph_1)$ doğruysa Suslin doğrusu yoktur. Dolayısıyla Suslin hipotezi doğrudur.
:::

::: proof
Bir Suslin doğrusunun var olduğunu varsayalım. @thm:gchl-suslin-line gereğince bir Suslin ağacı vardır ve @lem:gchl-normal-tree gereğince normal bir Suslin ağacı $T$ vardır. Onu baş aşağı çevirelim: $\mathbb{P}_T$, üzerinde şu sıralama bulunan $T$ kümesi olsun: $s \le t$ ancak ve ancak $s = t$ ise ya da ağaçta $s$, $t$'nin üstündeyse. Kök en büyük koşuldur. İki düğümün ortak bir genişlemesi ancak ve ancak bu düğümler ağaçta karşılaştırılabilir ise vardır. Çünkü verilen bir düğümün altındaki düğümler bir zincir oluşturur. Dolayısıyla kısmi sıralı kümenin bir antizinciri ağacın bir antizinciridir ve $\mathbb{P}_T$ ccc özelliğini taşır.

$\alpha < \omega_1$ için $D_\alpha$, yüksekliği en az $\alpha$ olan düğümlerin kümesi olsun. $T$ normal olduğundan, her düğümün daha yüksek her düzeyde üstünde bir düğüm vardır (@def:gchl-normal-tree). Dolayısıyla $D_\alpha$ yoğundur. $\mathrm{MA}(\aleph_1)$ gereğince bu $\aleph_1$ kümenin hepsiyle kesişen bir $G$ filtresi vardır. $G$'nin herhangi iki elemanı bağdaşır, dolayısıyla $G$, $T$ içinde bir zincirdir. $G$'nin istenildiği kadar büyük sayılabilir yükseklikte düğümleri vardır, dolayısıyla $G$ sayılamazdır. Ama bir Suslin ağacının sayılamaz zinciri yoktur. Bu bir çelişkidir.
:::

## Birçok bağdaşan koşul

ccc özelliğini taşıyan bir kısmi sıralı kümedeki sayılamaz bir küme, bağdaşan iki koşul içerir. $\mathrm{MA}(\aleph_1)$ altında ise ikişer ikişer bağdaşan sayılamaz sayıda koşul içerir. Verilen koşullardan sayılamaz sayıda koşul içeren bir filtre istiyoruz. Bunun için doğru yerden başlamamız gerekir: aileyle bağını hiç yitirmeyen bir koşulun altından.

::: lemma lem:itma-often (Bağdaşır kalan bir koşul)
$\mathbb{P}$ ccc özelliğini taşısın ve $(p_\alpha)_{\alpha < \omega_1}$ bir koşul ailesi olsun. O zaman öyle bir $\beta < \omega_1$ vardır ki her $q \le p_\beta$, sayılamaz sayıda $\alpha$ için $p_\alpha$ ile bağdaşır.
:::

::: proof
Böyle bir $\beta$ olmadığını varsayalım. O zaman her $\beta < \omega_1$ için, yalnızca sayılabilir sayıda $\alpha$ için $p_\alpha$ ile bağdaşan bir $q_\beta \le p_\beta$ vardır. Dolayısıyla öyle bir $h(\beta) < \omega_1$ vardır ki şu sağlanır:
$$ q_\beta \perp p_\alpha \quad \text{her ordinal için: } \alpha \ge h(\beta) . $$ {#eq:itma-lost}
$\xi < \omega_1$ için $\beta_\xi$ ordinallerini özyinelemeyle seçelim: $\beta_\xi$, her $\eta < \xi$ için en az $h(\beta_\eta)$ olan en küçük ordinal olsun. Bu sayılabilir bir ordinaldir. $\eta < \xi$ olsun. @eq:itma-lost gereğince $q_{\beta_\eta}$, $p_{\beta_\xi}$ ile, dolayısıyla daha güçlü olan $q_{\beta_\xi}$ koşuluyla bağdaşmaz. O hâlde $\xi < \omega_1$ olmak üzere $q_{\beta_\xi}$ koşullarının herhangi ikisi bağdaşmaz. Ayrıca bunlar ikişer ikişer farklıdır, çünkü bir koşul kendisiyle bağdaşır. Dolayısıyla sayılamaz bir antizincir oluştururlar. Bu, ccc ile çelişir.
:::

::: lemma lem:itma-knaster (Sayılamaz sayıda bağdaşan koşul)
$\mathrm{MA}(\aleph_1)$ doğru olsun. $\mathbb{P}$ ccc özelliğini taşısın ve $(p_\alpha)_{\alpha < \omega_1}$ bir koşul ailesi olsun. O zaman $\mathbb{P}$ üzerinde bir $G$ filtresi ve sayılamaz bir $K \subseteq \omega_1$ vardır ki bütün $\alpha \in K$ için $p_\alpha \in G$ olur. Özel olarak, $\alpha \in K$ olmak üzere $p_\alpha$ koşulları ikişer ikişer bağdaşır.
:::

::: proof
$\beta$'yı @lem:itma-often içindeki gibi alalım ve $\mathbb{Q} = \{q \in \mathbb{P} : q \le p_\beta\}$ olsun; en büyük koşulu $p_\beta$'dır. $\mathbb{Q}$'nun iki elemanının ortak bir genişlemesi $\mathbb{Q}$'dadır. Dolayısıyla $\mathbb{Q}$ ccc özelliğini taşır. $\gamma < \omega_1$ için şu kümeyi tanımlayalım:
$$ D_\gamma = \{q \in \mathbb{Q} : q \le p_\alpha \text{ en az bir ordinal için: } \alpha \ge \gamma\} . $$
Her $q \in \mathbb{Q}$, en az bir $\alpha \ge \gamma$ için $p_\alpha$ ile bağdaşır ve ortak bir genişleme $D_\gamma$'dadır. Dolayısıyla $D_\gamma$, $\mathbb{Q}$'da yoğundur. $\mathrm{MA}(\aleph_1)$ gereğince $\mathbb{Q}$ üzerinde her $D_\gamma$ ile kesişen bir $H$ filtresi vardır. $G$, $\mathbb{P}$'nin, $H$'nin en az bir elemanının üstünde olan bütün koşullarının kümesi olsun. Bu, $\mathbb{P}$ üzerinde bir filtredir. $K = \{\alpha : p_\alpha \in G\}$ kümesi her $\gamma < \omega_1$ için bir $\alpha \ge \gamma$ ordinali içerir, dolayısıyla sayılamazdır.
:::

Bu, Kısım 7.6'da verilen bir sözü tutar: $\mathrm{MA}(\aleph_1)$ altında ccc özelliğini taşıyan her kısmi sıralı küme Knaster özelliğini taşır (@def:pcar-knaster). Dolayısıyla böyle iki kısmi sıralı kümenin çarpımı güvenlidir.

::: theorem thm:itma-product (MA ve çarpımlar)
$\mathrm{MA}(\aleph_1)$ doğru olsun. $\mathbb{P}$ ve $\mathbb{Q}$ ccc özelliğini taşıyorsa $\mathbb{P} \times \mathbb{Q}$ da ccc özelliğini taşır.
:::

::: proof
$\alpha < \omega_1$ olmak üzere $(p_\alpha, q_\alpha)$, çarpımın koşulları olsun. Bunlardan ikisinin bağdaştığını gösterelim. @lem:itma-knaster gereğince öyle bir sayılamaz $K \subseteq \omega_1$ vardır ki $\alpha \in K$ olmak üzere $p_\alpha$ koşulları ikişer ikişer bağdaşır. $\mathbb{Q}$ ccc özelliğini taşıdığından, $K$'de öyle $\alpha \ne \beta$ vardır ki $q_\alpha$ ile $q_\beta$ bağdaşır. ($q_\alpha = q_\beta$ ise bu yine doğrudur.) Dolayısıyla $(p_\alpha, q_\alpha)$ ile $(p_\beta, q_\beta)$ bağdaşır.
:::

MA olmadan bu geçerli olmayabilir. $T$ normal bir Suslin ağacıysa $\mathbb{P}_T \times \mathbb{P}_T$ ccc özelliğini taşımaz (@prop:pcar-suslin-square). Dolayısıyla teorem, @thm:itma-suslin için ikinci bir ispat verir.

## Hemen hemen ayrık kümeler

Büyüklüğü $\aleph_1$ olan bir kümenin kaç alt kümesi vardır? $2^{\aleph_1}$ alt kümesi vardır ve bu en az $2^{\aleph_0}$'dır. $\mathrm{MA}(\aleph_1)$ altında bu iki sayının eşit olduğunu göstereceğiz. Bunun için $\omega_1$'in her alt kümesini $\omega$'nın *tek* bir alt kümesiyle kodlarız. Kod, doğal sayılardan oluşan ve birbirleriyle pek az kesişen sonsuz kümelerin bir ailesini kullanır.

::: definition def:itma-almost-disjoint (Hemen hemen ayrık aile)
$C$ sayılabilir bir küme olsun. $C$'nin sonsuz alt kümelerinden oluşan bir $\mathcal{A}$ kümesinde bütün $A \ne B$ için $A \cap B$ sonluysa, $\mathcal{A}$ kümesine $C$ üzerinde bir **hemen hemen ayrık aile** (almost disjoint family) denir.
:::

Sayılabilir bir kümenin ikişer ikişer *ayrık*, boş olmayan alt kümelerinden oluşan bir aile sayılabilirdir. Hemen hemen ayrık bir aile ise çok daha büyük olabilir.

::: lemma lem:itma-branches (İkili ağacın dalları)
$\omega$ üzerinde büyüklüğü $2^{\aleph_0}$ olan hemen hemen ayrık bir aile vardır.
:::

::: proof
$C = 2^{<\omega}$, sıfırlardan ve birlerden oluşan bütün sonlu dizilerin kümesi olsun. $x \in 2^\omega$ için şunu tanımlayalım:
$$ A_x = \{x \restriction n : n \in \omega\} , $$
bu, $x$'in ikili ağaçta oluşturduğu daldır. Bu dal sonsuzdur. $x \ne y$ olsun ve $k$, $x(k) \ne y(k)$ olan ilk yer olsun. O zaman $x \restriction n = y \restriction n$ ancak ve ancak $n \le k$ ise sağlanır. Dolayısıyla $A_x \cap A_y$ kümesinin tam olarak $k + 1$ elemanı vardır. $C$ kümesi sayılabilirdir ve $C$'den $\omega$'ya birebir örten bir fonksiyon aileyi $\omega$'ya taşır.
:::

@fig:itma-almost-disjoint bu ailenin iki üyesini gösteriyor.

::: figure fig:itma-almost-disjoint {fig=f9-itma-almost-disjoint width=0.9}
İkili ağacın iki dalı. $\emptyset$, $0$ ve $01$ olmak üzere üç ortak düğümleri vardır. İki dizinin farklılaştığı ilk yerden sonra ortak düğümleri yoktur.
:::

Şimdi $\mathcal{A}$, $C$ üzerinde hemen hemen ayrık bir aile ve $X \subseteq C$ olsun. $X$ kümesi aileyi iki parçaya ayırır: $X$'in sonlu bir kümede kesiştiği üyeler ve ötekiler. Dolayısıyla $X$, $\mathcal{A}$'nın şu alt kümesi için bir koddur:
$$ \mathcal{A}_X = \{A \in \mathcal{A} : A \cap X \text{ sonludur}\} $$ {#eq:itma-code}

::: example ex:itma-ones (Elle bir kod)
$\mathcal{A}$ bütün $A_x$ dallarının ailesi, $X$ de son terimi $1$ olan sonlu dizilerin kümesi olsun. Bir $x \restriction (n + 1)$ düğümü ancak ve ancak $x(n) = 1$ ise $X$'tedir. Dolayısıyla $A_x \cap X$ ancak ve ancak $x$'teki birlerin sayısı sonluysa sonludur. Tek bir $X$ kümesi, $2^{\aleph_0}$ dal arasından sayılabilir bir dal kümesini kodlar. @fig:itma-coding içinde en soldaki dal $X$ ile hiçbir yerde kesişmez, en sağdaki dal ise ikinci düğümden itibaren $X$'in içindedir.
:::

::: figure fig:itma-coding {fig=f9-itma-coding width=0.95}
$1$ ile biten düğümlerin $X$ kümesi, içi dolu karelerle çizilmiştir. $000\dots$ dizisinin dalı $X$ ile kesişmez, $1000\dots$ dizisinin dalı ise onunla bir kez kesişir. $0101\dots$ ve $111\dots$ dizilerinin dalları $X$ ile sonsuz kez kesişir.
:::

$\mathcal{A}$'nın hangi alt kümelerinin bir kodu vardır? $\mathcal{A}$'nın $2^{\aleph_0}$ üyesi varsa kodu olmayan alt kümeler de vardır: yalnızca $2^{\aleph_0}$ tane $X$ kümesi vardır ve $\mathcal{A}$'nın alt kümeleri bundan fazladır. Daha küçük aileler için MA her alt kümeye bir kod verir.

::: theorem thm:itma-almost-disjoint (Hemen hemen ayrık kodlama)
Sonsuz bir $\kappa$ kardinali için $\mathrm{MA}(\kappa)$ doğru olsun.

1. $\mathcal{A}$, $\omega$ üzerinde $|\mathcal{A}| \le \kappa$ olan hemen hemen ayrık bir aile ve $\mathcal{B} \subseteq \mathcal{A}$ olsun. O zaman öyle bir $X \subseteq \omega$ kümesi vardır ki her $A \in \mathcal{B}$ için $X \cap A$ sonlu, her $A \in \mathcal{A} \setminus \mathcal{B}$ için $X \cap A$ sonsuzdur.
2. $2^\kappa = 2^{\aleph_0}$.
:::

::: proof
*Madde 1.* Bir koşul bir $(s, F)$ ikilisidir; burada $s$, $\omega$'nın sonlu bir alt kümesi, $F$ de $\mathcal{B}$'nin sonlu bir alt kümesidir. $s$ kümesi $X$'in bir parçasıdır. $F$ kümesi bir sözdür: $X$'in hiçbir yeni elemanı $F$'nin bir üyesinde olmayacaktır. Buna göre $(s', F') \le (s, F)$ olması için koşul şu olsun:
$$ s \subseteq s', \qquad F \subseteq F', \qquad (s' \setminus s) \cap B = \emptyset \text{ her küme için: } B \in F . $$
Bu, yansıyan ve geçişken bir bağıntıdır ve $(\emptyset, \emptyset)$ en büyük koşuldur.

*ccc.* $(s, F \cup F')$ koşulu $(s, F)$ ve $(s, F')$ koşullarını genişletir. Yalnızca sayılabilir sayıda sonlu $s$ kümesi vardır. Dolayısıyla kısmi sıralı küme ccc özelliğini taşır.

*Yoğun kümeler.* $B \in \mathcal{B}$ için $D_B$, $B \in F$ olan $(s, F)$ koşullarının kümesi olsun. Bu küme yoğundur, çünkü $(s, F \cup \{B\}) \le (s, F)$ olur. $A \in \mathcal{A} \setminus \mathcal{B}$ ve $n \in \omega$ için $E_{A, n}$, $s \cap A$ kümesinin $n$'den büyük bir elemanı olan $(s, F)$ koşullarının kümesi olsun. Bu küme de yoğundur. $(s, F)$ verilsin. Sonlu sayıdaki $B \in F$ kümelerinin her biri için $A \cap B$ sonludur, çünkü $A \ne B$ olur. Dolayısıyla sonsuz $A$ kümesinin, hiçbir $B \in F$ içinde olmayan ve $s$'de de olmayan bir $k > n$ elemanı vardır. O zaman $(s \cup \{k\}, F) \le (s, F)$ koşulu $E_{A, n}$ içindedir.

*Kod.* Bunlar en çok $\kappa$ tane yoğun kümedir. $G$ bunların hepsiyle kesişen bir filtre, $X$ de $(s, F) \in G$ olan bütün $s$ kümelerinin birleşimi olsun. $A \in \mathcal{A} \setminus \mathcal{B}$ ise $E_{A, n}$ kümeleri nedeniyle $X \cap A$ sonsuzdur. $B \in \mathcal{B}$ olsun. $B \in F$ olan bir $(s, F) \in G$ vardır. İddiamız $X \cap B \subseteq s$ olduğudur. $k \in X \cap B$ olsun, diyelim ki $(s', F') \in G$ olmak üzere $k \in s'$. $(s'', F'') \in G$, $(s, F)$ ve $(s', F')$ koşullarının ortak bir genişlemesi olsun. O zaman $k \in s''$ olur. $B \in F$ olduğundan $s'' \setminus s$ kümesinin hiçbir elemanı $B$'de değildir. Dolayısıyla $k \in s$ olur.

*Madde 2.* @prop:itma-bounds gereğince $\kappa < 2^{\aleph_0}$ olur. Dolayısıyla @lem:itma-branches gereğince $\omega$ üzerinde tam olarak $\kappa$ üyesi olan hemen hemen ayrık bir $\mathcal{A}$ ailesi vardır. Madde 1 gereğince @eq:itma-code ile verilen $X \mapsto \mathcal{A}_X$ fonksiyonu $\mathcal{P}(\omega)$'dan $\mathcal{P}(\mathcal{A})$'ya *örten*dir. Dolayısıyla $2^\kappa \le 2^{\aleph_0}$ olur. Öteki yön $\aleph_0 \le \kappa$ olmasıdır.
:::

::: corollary cor:itma-regular (MA altında süreklilik)
$\mathrm{MA}$ doğru olsun. O zaman her sonsuz $\kappa < 2^{\aleph_0}$ kardinali için $2^\kappa = 2^{\aleph_0}$ olur ve $2^{\aleph_0}$ düzenli bir kardinaldir.
:::

::: proof
Birinci kısım teoremin kendisidir. $\kappa = \operatorname{cf}(2^{\aleph_0})$ olsun ve $\kappa < 2^{\aleph_0}$ olduğunu varsayalım. O zaman $2^\kappa = 2^{\aleph_0}$, dolayısıyla $\operatorname{cf}(2^\kappa) = \operatorname{cf}(2^{\aleph_0}) = \kappa$ olur. Ama @cor:cof-cof-power gereğince $\operatorname{cf}(2^\kappa) > \kappa$ olur. Bu bir çelişkidir.
:::

Dolayısıyla MA, Kısım 6.5'teki yöntemin izin verdiği $2^{\aleph_0} = \aleph_{\omega_1}$ değerini dışlar.

::: pitfall
$\mathcal{A}$'nın her $\mathcal{B}$ alt kümesi için bir kısmi sıralı küme vardır ve MA'nın bir kez kullanılması bir kod verir. Hiçbir zaman bütün $\mathcal{B}$ alt kümeleri için aynı anda işe yarayan bir filtre istemeyiz.
:::

::: check chk:itma-consequences
1. @thm:itma-almost-disjoint içindeki kısmi sıralı kümede $B_0 \in \mathcal{B}$ çift sayıların kümesi olsun. $(\{1\}, \{B_0\})$ ile $(\{1, 4\}, \emptyset)$ bağdaşır mı? İkincisinin yerine $(\{1, 3\}, \emptyset)$ alınırsa ne olur?
2. $x = 0011000\dots$ ve $y = 0010111\dots$ için $A_x \cap A_y$ kümesinin kaç elemanı vardır?
3. @thm:itma-suslin için verilen ispat, $T$'nin normal olduğunu nerede kullanır?
4. $\mathrm{MA}(\aleph_1)$ doğru olsun. $\operatorname{Fn}(\omega_1, \omega_1)$ içindeki $\aleph_1$ koşuldan oluşan her aile, ikişer ikişer bağdaşan sayılamaz sayıda koşul içerir mi?
:::

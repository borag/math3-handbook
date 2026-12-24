---
title: "Yapı ağacı"
source: content/G17-geometric-group-theory/05-ends-of-groups/07-gend-tree.md
source_hash: "1dc8a180"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi iç içe kesimlerden bir ağaç kuruyoruz. Her kesim bir ayrıt olur. Zor olan kısım köşeleri bulmaktır.

$\mathcal{E}$, bir $X$ çizgesinin kesimlerinden oluşan, boş olmayan ve şu üç özelliği taşıyan bir küme olsun.

1. $C \in \mathcal{E}$ ise $C^* \in \mathcal{E}$ olur.
2. $\mathcal{E}$ içindeki herhangi iki kesim iç içedir.
3. $C, D \in \mathcal{E}$ için $C \subseteq E \subseteq D$ koşulunu sağlayan yalnızca sonlu sayıda $E \in \mathcal{E}$ vardır.

$X$'in dar kesimlerinden oluşan bir küme üçüncü özelliği her zaman taşır. $C$'nin bir köşesinden $D^*$ kümesinin bir köşesine giden bir yol alın. $C \subseteq E \subseteq D$ ise yol, $\partial E$ kümesinin bir ayrıtını içerir. @lem:gend-finitely-many gereğince böyle $E$'lerin sayısı sonludur.

$C$'yi, $C$ tarafının içini gösteren bir ok olarak, $C^*$ kesimini de aynı ayrıtın ters yönlü oku olarak düşünürüz. İki ok $C$ ve $D$ ne zaman aynı köşeyi gösterir? O zaman her biri öbürüne doğru bakar, yani $C^* \subseteq D$ olur, ve aralarında hiçbir ayrıt yoktur (@fig:gend-tree).

::: figure fig:gend-tree {fig=g17-gend-tree width=0.95}
Kesimlerden ağaca. Solda: okları aynı bölgenin içini gösteren, iç içe üç kesim $C, D, E$. $C^*$, $D^*$ ve $E^*$ kümeleri ayrıktır ve başka hiçbir kesim bunların herhangi ikisini birbirinden ayırmaz. Sağda: bu üç kesim, ortak bir köşesi olan üç ayrıttır.
:::

::: definition def:gend-structure-tree (Yapı ağacı)
$C, D \in \mathcal{E}$ için, $C = D$ ise ya da $C^* \subsetneq D$ ise ve $C^* \subsetneq E \subsetneq D$ koşulunu sağlayan hiçbir $E \in \mathcal{E}$ yoksa $C \approx D$ olsun. Bir sonraki önermeye göre bu bir denklik bağıntısıdır. $[C]$, $C$'nin sınıfı olsun. Köşeleri bu sınıflar olan $T(\mathcal{E})$ çizgesine **yapı ağacı** (structure tree) denir. Her $\{ C, C^* \}$ ikilisi için bir ayrıtı vardır ve bu ayrıt $[C^*]$ ile $[C]$ köşelerini birleştirir.
:::

::: proposition prop:gend-structure-tree (Yapı ağacı bir ağaçtır)
$\approx$ bağıntısı $\mathcal{E}$ üzerinde bir denklik bağıntısıdır ve $T(\mathcal{E})$ bir ağaçtır.
:::

::: proof
*Simetri.* $C^* \subsetneq D$ ise $D^* \subsetneq C$ olur ve $C^* \subsetneq E \subsetneq D$ ile $D^* \subsetneq E^* \subsetneq C$ aynı şeydir. Bu yüzden $C \approx D$, $D \approx C$ sonucunu verir.

*Geçişkenlik.* $C \approx D \approx E$ birbirinden farklı üç kesim olsun. O hâlde $C^* \subsetneq D$ ve $E^* \subsetneq D$ olur. Önce $C^* \subsetneq E$ olduğunu gösterelim. $C$ ile $E$'nin köşe bölgelerinden biri boştur.

- $C \cap E = \emptyset$ ise $C \subseteq E^* \subseteq D$ olur. $C^* \subseteq D$ ile birlikte bu, $D = V$ verir; bu ise yanlıştır.
- $C^* \cap E = \emptyset$ ise $C^* \subseteq E^* \subsetneq D$ olur. $C^*$ ile $D$ arasında hiçbir şey yoktur, bu yüzden $E^* = C^*$ ve $E = C$ olur; bu ise yanlıştır. $C \cap E^* = \emptyset$ durumu da aynıdır.
- Demek ki $C^* \cap E^* = \emptyset$, yani $C^* \subseteq E$ olur. $C^* = E$ ise $C = E^* \subseteq D$ ve yine $D = V$ olur.

Şimdi bir $F \in \mathcal{E}$ kesiminin $C^* \subsetneq F \subsetneq E$ koşulunu sağladığını varsayalım. $F$ ile $D$'nin köşe bölgelerinden biri boştur.

- $F \subseteq D$ ise $C^* \subsetneq F \subseteq D$, $F = D$ verir. O hâlde $D \subseteq E$ ve $E^* \subseteq D \subseteq E$ olur; bu ise yanlıştır. $D \subseteq F$ ise yine $E^* \subseteq D \subseteq F \subseteq E$ olur.
- $F$ ve $D$ kümelerinin her ikisi de $C^* \neq \emptyset$ kümesini içerir, bu yüzden ayrık değildirler.
- $F^* \subseteq D$ ise $E^* \subsetneq F^* \subseteq D$ olur. $E^*$ ile $D$ arasında hiçbir şey yoktur, bu yüzden $F^* = D$ olur. Ama $C^*$ hem $F$'nin hem $D$'nin içindedir, bu bir çelişkidir.

Demek ki $C \approx E$ olur.

*İlmek yoktur.* $C^* \approx C$ ise $C^* = C$ ya da $C \subsetneq C$ olur. İkisi de yanlıştır. Bu yüzden her ayrıtın iki farklı uç noktası vardır.

*Bağlantılıdır.* Her köşe bir ayrıtın uç noktasıdır, bu yüzden iki ayrıtı birleştiririz. Kesimler iç içe olduğundan, iki ayrıtın $C, D$ adlarını $C \subseteq D$ olacak şekilde seçebiliriz. Özellik 3 gereğince $\mathcal{E}$ içinde, inceltilemeyen bir $C = E_0 \subsetneq E_1 \subsetneq \cdots \subsetneq E_n = D$ zinciri vardır. O zaman her $i$ için $E_i^* \approx E_{i+1}$ olur. Bu yüzden $E_i$ kesiminin ayrıtı, $[E_i^*] = [E_{i+1}]$ uç noktasını $E_{i+1}$ kesiminin ayrıtıyla paylaşır.

*Kapalı yol yoktur.* Bir yol $C_1, C_2, \dots, C_n$ ayrıtlarından geçsin; her birini yolun yönünde bir ok olarak alalım. Yol hemen geri dönmesin, yani $C_{i+1} \neq C_i^*$ olsun. $C_i$ oku $C_{i+1}$ okunun başladığı yerde biter, bu yüzden $C_i \approx C_{i+1}^*$ ve $C_i \neq C_{i+1}^*$ olur. Tanım gereğince $C_i^* \subsetneq C_{i+1}^*$, yani $C_{i+1} \subsetneq C_i$ olur. Demek ki $C_1 \supsetneq C_2 \supsetneq \cdots \supsetneq C_n$. Yol bir devre olsaydı, bir kez daha dolanıp $C_1 \supsetneq C_1$ elde edebilirdik.
:::

$X$'in $g\mathcal{E} = \mathcal{E}$ koşulunu sağlayan bir $g$ otomorfizması, $T(\mathcal{E})$ üzerinde $g[C] = [gC]$ ile etki eder. Bir ayrıtın uç noktalarını değiş tokuş ediyorsa o ayrıtı *ters çevirir*. Hiçbir eleman bir ayrıtı ters çevirmiyorsa grup *ters çevirme olmadan* etki eder.

::: theorem thm:gend-structure-tree (Birden fazla ucu olan gruplar ağaçlar üzerinde etki eder)
$G$, birden fazla ucu olan sonlu üreteçli bir grup olsun. O zaman $G$ bir ağaç üzerinde ters çevirme olmadan öyle etki eder ki bütün ayrıtlar tek bir yörünge oluşturur, her ayrıtın sabitleyeni sonludur ve hiçbir köşe $G$ tarafından sabit bırakılmaz.
:::

::: proof
$X$, $G$'nin sonlu bir üreteç kümesine göre basit Cayley çizgesi olsun. @prop:gend-cuts-ends ve @thm:gend-nested gereğince bir $A \in \mathcal{M}$ kesimi seçelim. Şöyle tanımlayalım:
$$ \mathcal{E} = \{ gA : g \in G \} \cup \{ gA^* : g \in G \} . $$
Bu, $\mathcal{M}$'nin bir alt kümesidir. Bu yüzden kesimleri dar ve iç içedir ve $\mathcal{E}$ üç özelliği taşır. Grup $T = T(\mathcal{E})$ ağacı üzerinde etki eder ve bütün ayrıtlar tek bir yörünge oluşturur.

*Sabitleyenler.* $g$, $\{ A, A^* \}$ ayrıtını kendisine götürüyorsa $g \, \partial A = \partial A$ olur ve $g$, $\partial A$ kümesinin ayrıtlarının uç noktalarından oluşan sonlu kümeyi permüte eder. $G$, $X$'in köşeleri üzerinde serbest etki ettiğinden, bir $x$ noktası ile görüntüsü $gx$ birlikte $g$'yi belirler. Bu yüzden sabitleyen sonludur. Öbür sabitleyenler onun eşlenikleridir.

*Her taraf daha küçük kesimler içerir.* Her $C \in \mathcal{E}$ için $D \subsetneq C$ olan bir $D \in \mathcal{E}$ bulunduğunu iddia ediyoruz. Bunu $A$ ve $A^*$ için göstermek yeterlidir, çünkü her $C$ bu ikisinden birinin ötelemesidir. $1$'i ve $\partial A$ kümesinin bütün ayrıtlarının uç noktalarını içeren sonlu ve bağlantılı bir $K$ kümesi seçelim. $A$ kümesi sonsuzdur, bu yüzden @lem:gend-translates gereğince $gK \subseteq A$ olan bir $g \in G$ vardır. O zaman $\partial(gA)$ kümesinin bütün ayrıtları $A$'nın köşeleri arasındaki ayrıtlardır. $A^*$ kümesi bağlantılıdır ve bunların hiçbirini içermez, bu yüzden $gA$ içinde ya da $gA^*$ içinde kalır. Demek ki $gA^*, gA$ kesimlerinden biri $A$'nın içindedir. Ona $D$ diyelim. Sınır ayrıtları $A$'nın dışına çıkmaz, bu yüzden $D \neq A$ olur. $A^*$ için $hK \subseteq A^*$ olan bir $h$ kullanırız.

*$T$'nin sabit köşesi yoktur.* $G$'nin, $T$'nin $v$ köşesini sabit bıraktığını varsayalım. Bir ayrıtın uç noktası $v$'dir. Bütün ayrıtlar tek bir yörünge oluşturur ve $v$ sabittir, bu yüzden her ayrıtın bir uç noktası $v$'dir. $[C^*] = v$ olan bir $C \in \mathcal{E}$ ve $D \subsetneq C$ olan bir $D \in \mathcal{E}$ seçelim. Özellik 3 gereğince $D$'yi, $\mathcal{E}$'nin hiçbir kesimi kesin olarak $D$ ile $C$ arasında kalmayacak şekilde seçebiliriz. O zaman $D^* \approx C$, dolayısıyla $[D^*] = [C] \neq v$ olur. $D$'nin ayrıtının da bir uç noktası $v$'dir, bu yüzden $[D] = v$ olur. $C$'nin ve $D$'nin ayrıtları $T$ ağacının aynı iki köşesini birleştirir, bu yüzden aynı ayrıttırlar ve $D = C$ ya da $D = C^*$ olur. Bu, $D \subsetneq C$ ile çelişir.

*Ters çevirmeler.* Bir $g$ elemanı $hA$'nın ayrıtını ters çeviriyorsa $g(hA) = hA^*$ olur ve $h^{-1}gh$, $A$'yı $A^*$ kümesine götürür. $A$'yı $A^*$ kümesine götüren hiçbir eleman yoksa $G$, $T$ üzerinde ters çevirme olmadan etki eder ve ispat biter.

Bir elemanın $A$'yı $A^*$ kümesine götürdüğünü varsayalım. O zaman $\mathcal{E} = \{ gA : g \in G \}$ olur. $T'$, her ayrıtın ortasına yeni bir köşe koyduğumuzda $T$'den elde ettiğimiz ağaç olsun. $T'$ ağacının ayrıtları, $T$'nin ayrıtlarının yarılarıdır. $[C]$ köşesinde biten yarı $C$ kesimine aittir, bu yüzden $T'$ ağacının ayrıtları $\mathcal{E}$ içindeki kesimlere karşılık gelir ve tek bir yörünge oluşturur. Bir yarıyı koruyan eleman bütün ayrıtı da korur, bu yüzden sabitleyenler sonludur. Hiçbir eleman eski bir köşe ile yeni bir köşeyi değiş tokuş etmez, bu yüzden ters çevirme yoktur. Gördüğümüz gibi, eski bir köşe $G$ tarafından sabit bırakılmaz. $G$ yeni bir köşeyi sabit bıraksaydı $T$'nin bir ayrıtını korurdu. Ama bir ayrıtın sabitleyeni sonludur, $G$ ise sonsuzdur.
:::

Son iddia önemlidir, çünkü her grup bir yıldız üzerinde etki eder ve yıldızın merkezini sabit bırakır. Bölüm 6, $G$'nin köşe sabitleyenlerinden, bir ayrıtın sonlu sabitleyeni boyunca nasıl yapıştırıldığını etkiden okur. Bu, Stallings teoremidir. @fig:gend-nested bir örnek gösterir.

::: figure fig:gend-nested {fig=g17-gend-nested width=0.95}
$\mathbb{Z}/2 * \mathbb{Z}/3$ grubu. Solda: $c$-ayrıtlarından geçen dar kesimlerle birlikte Cayley çizgesi. Sağda: $T'$ ağacı. Her üçgen, derecesi $3$ olan bir köşe verir ve her $c$-ayrıtı, derecesi $2$ olan yeni bir köşe verir.
:::

::: example ex:gend-trees (Üç yapı ağacı)
**$\mathbb{Z}/2 * \mathbb{Z}/3$.** Dar kesimler $c$-ayrıtlarının taraflarıdır ve tek bir yörünge oluştururlar. $C$ bir üçgenin içini göstersin. O zaman $C \approx D$ ancak ve ancak $D$ aynı üçgenin içini gösteriyorsa doğrudur. Bu yüzden $T$'nin köşeleri üçgenlerdir ve her birinin derecesi $3$'tür. $c$ elemanı bir ayrıtın $1$ ve $c$ uç noktalarını, dolayısıyla iki tarafı değiş tokuş eder. Dereceleri $2$ ve $3$ olan $T'$ ağacına ihtiyacımız vardır (@fig:gend-nested). Köşelerinin sabitleyenleri $\langle c \rangle$ ve $\langle u \rangle$ alt gruplarının eşlenikleridir, ayrıtların sabitleyenleri ise aşikârdır.

**Merdiven.** $\mathbb{Z} \times \mathbb{Z}/2$ için $\{ x \geq n \}$ kesimleri ve tümleyenleri bir doğru verir. Grup ötelemelerle etki eder ve her ayrıtın ve her köşenin sabitleyeni $\mathbb{Z}/2$ çarpanıdır.

**Serbest grup.** $F_2$ grubunun bütün dar kesimleri birlikte yine $T_4$ ağacını verir, ama ayrıtların iki yörüngesi vardır. Teoremdeki kuruluş bir yörünge alır, örneğin $a$-ayrıtlarındaki kesimleri. $g$'den $ga$'ya giden bir $C$ oku, $ga$'dan $b$-ayrıtları boyunca ulaşabileceğiniz bütün köşelerin oluşturduğu bağlantılı kümenin içini gösterir. Bu yüzden $T$'nin köşeleri $g\langle b \rangle$ doğrularıdır ve her doğru bir noktaya büzülür. Doğrunun her noktasında bir $a$-ayrıtı biter ve bir $a$-ayrıtı başlar, bu yüzden $T$'nin dereceleri sonsuzdur. $\langle b \rangle$ köşesinin sabitleyeni $\langle b \rangle$ alt grubudur, ayrıtların sabitleyenleri ise aşikârdır.
:::

Demek ki Cayley çizgesi yerel sonlu olduğu hâlde ağacın yerel sonlu olması gerekmez.

::: check chk:gend-tree
1. $\mathcal{E}$, $\mathbb{Z}$'nin $\{ x \geq n \}$ kesimlerinden ve bunların tümleyenlerinden oluşsun. Hangi kesimler $\{ x \geq 0 \}$ kesiminin sınıfına aittir?
2. $D_\infty$ grubunun, mertebesi $2$ olan $c, c'$ üreteçleri vardır. Cayley çizgesi bir doğrudur. $A$ bir $c$-ayrıtının bir tarafı ise $T'$ ağacının dereceleri nelerdir?
3. Sonlu bir grubun bir ağaç üzerindeki etkisi neden hiçbir zaman @thm:gend-structure-tree içindeki gibi değildir?
:::

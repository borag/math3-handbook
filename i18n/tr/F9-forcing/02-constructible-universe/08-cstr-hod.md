---
title: Ordinallerle tanımlanabilen kümeler
source: content/F9-forcing/02-constructible-universe/08-cstr-hod.md
source_hash: "6e0af438"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

ZF'nin bir modelinin içinde seçim aksiyomunun bir modelini elde etmenin ikinci bir yolu var mıdır? Seçim aksiyomu her küme için bir iyi sıralama ister. Ordinallerin ise baştan beri bir iyi sıralaması vardır. Öyleyse ordinallerle adlandırılabilen kümeleri toplayalım. $A$'nın her elemanının bir adı varsa ve adların bir iyi sıralaması varsa, $A$'nın da bir iyi sıralaması vardır.

$\omega_1$ sayısının bir adı vardır: “sayılabilir olmayan en küçük ordinal”. $\mathcal{P}(\omega)$ kümesinin, $\omega + 5$ parametresiyle $V_{\omega + 5}$ kümesinin ve “$x = \gamma$” adı ve $\gamma$ parametresiyle her $\gamma$ ordinalinin de bir adı vardır. Bir ad, parametreleri sonlu sayıda ordinal olan bir formüldür ve $\mathbf{V}$ içinde tek bir küme için doğrudur.

## Bütün adlar için bir formül

Burada bir güçlük vardır. “Yalnız $x$ için doğru olan bir $\varphi$ formülü vardır” cümlesini kümeler teorisinin dilinde söyleyemeyiz, çünkü yine Tarski'nin teoremi gereğince $\mathbf{V}$ içinde doğruluk tanımlanabilir değildir. Ama bir $V_\beta$ kümesinde doğruluk, kümeler arasında bir bağıntıdır. Bu yüzden yalnızca, en az bir $V_\beta$ içinde işe yarayan adlara bakarız.

::: definition def:cstr-od (Ordinal tanımlanabilir, HOD)
$x$ bir küme olsun. En az bir $\beta$ ordinali, bir formülün en az bir $\varphi$ kodu ve en az bir $\gamma_1, \dots, \gamma_k < \beta$ ordinal seçimi için $x$, $V_\beta$ kümesinin aşağıdaki koşulu sağlayan biricik elemanıysa, $x$'e **ordinal tanımlanabilir küme** (ordinal definable set) denir:
$$ (V_\beta, \in) \models \varphi[x, \gamma_1, \dots, \gamma_k] . $$ {#eq:cstr-od}
Bu kümelerin sınıfını $\mathrm{OD}$ ile gösteririz. $x$ ve $\operatorname{TC}(x)$ kümesinin bütün elemanları ordinal tanımlanabilir ise $x$ kümesine **kalıtsal ordinal tanımlanabilir küme** (hereditarily ordinal definable set) denir. Bu kümelerin sınıfını $\mathbf{HOD}$ ile gösteririz.
:::

Her iki sınıf da parametresiz formüllerle verilir. Sıradaki lemma, hiçbir şeyin kaybolmadığını gösterir.

::: lemma lem:cstr-od-meaning (V içindeki adlar)
$\varphi(x, z_1, \dots, z_k)$ bir formül olsun. ZF şunu ispatlar: $\gamma_1, \dots, \gamma_k$ ordinal ise ve $x$, $\varphi(x, \gamma_1, \dots, \gamma_k)$ koşulunu sağlayan biricik küme ise, $x \in \mathrm{OD}$ olur.
:::

::: proof
Yansıma ilkesi (@thm:cum-reflection) gereğince, $x, \gamma_1, \dots, \gamma_k \in V_\beta$ olan ve $V_\beta$ kümesinin $\varphi$'yi yansıttığı bir $\beta$ limit ordinali vardır. $y \in V_\beta$ olsun. O zaman $(V_\beta, \in) \models \varphi[y, \bar{\gamma}]$, $\varphi(y, \bar{\gamma})$ ile denktir ve bu yalnızca $y = x$ için sağlanır.
:::

Öbür yönde, @eq:cstr-od ifadesinin kendisi kümeler teorisinin bir formülüdür. Bu formül $x$'i $\mathbf{V}$ içinde $\beta$ ve $\gamma_1, \dots, \gamma_k$ ordinalleriyle ve $\varphi$ koduyla adlandırır. Kod, $V_\omega$ içinde bir kümedir, bu yüzden bir $n$ sayısı için $d(n)$'dir ve $n$ de bir ordinaldir.

## Bütün ordinal tanımlanabilir kümelerin bir listesi

Ordinallerin sonlu dizilerini sıralarız. Önce en büyük terimleri, sonra uzunlukları, sonra da soldan sağa terimleri karşılaştırırız. Örneğin
$$ (3, 1) < (0, 5) < (5, 0) < (0, 0, 5) < (\omega) . $$
Boş dizi en başta gelir. Bu bir iyi sıralamadır. Gerçekten de, dizilerden oluşan boş olmayan bir sınıfta önce maksimumu en küçük olanları, sonra bunlardan uzunluğu en küçük olanları alırız. Sonra en küçük birinci terimi, en küçük ikinci terimi alırız ve böyle devam ederiz. Her $\mu$ ordinali için, maksimumu en çok $\mu$ olan diziler bir küme oluşturur. Bu yüzden verilen bir diziden önce gelen diziler bir küme oluşturur ve bütün dizileri ordinallerle numaralayabiliriz. $s_\xi$, numarası $\xi$ olan dizi olsun.

$s_\xi = (\beta, n, \gamma_1, \dots, \gamma_k)$, $n < \omega$ ve kod $d(n) = \varphi$ olsun ve tek bir $x \in V_\beta$ elemanının @eq:cstr-od koşulunu sağladığını varsayalım. O zaman $E(\xi) = x$ olsun. Bütün öbür durumlarda $E(\xi) = \emptyset$ olsun. Böylece $E$, ordinaller üzerinde parametresiz bir formülle verilen bir sınıf fonksiyonudur ve şu sağlanır:
$$ \mathrm{OD} = \{E(\xi) : \xi \in \mathbf{Ord}\} . $$ {#eq:cstr-list}
Burada $\emptyset$ ordinal tanımlanabilirdir, bu yüzden ikinci durum yeni bir şey eklemez.

::: theorem thm:cstr-hod (HOD, ZFC'nin bir modelidir)
ZF, $\mathbf{HOD}$ sınıfının bir iç model olduğunu ve seçim aksiyomunun $\mathbf{HOD}$ içinde doğru olduğunu ispatlar.
:::

Bu bir şemadır: ZFC'nin her aksiyomu için bir teorem vardır.

@fig:cstr-hod bu modelin nerede durduğunu gösterir.

::: figure fig:cstr-hod {fig=f9-cstr-hod width=0.95}
Üç sınıf: $\mathbf{L} \subseteq \mathbf{HOD} \subseteq \mathbf{V}$. ZFC, iki kapsamadan birinin eşitlik olup olmadığına karar vermez. Sağdaki tablo nelerin mümkün olduğunu gösterir.
:::

::: proof
*Bir test.* Bir $x$ kümesi ancak ve ancak $x \in \mathrm{OD}$ ve $x \subseteq \mathbf{HOD}$ ise $\mathbf{HOD}$ içindedir, çünkü $\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$ olur. Bu yüzden $\mathbf{HOD}$ geçişkendir. Bir $\gamma$ ordinali $\mathrm{OD}$ içindedir ve elemanları ordinaldir. Buna göre tümevarımla $\mathbf{Ord} \subseteq \mathbf{HOD}$ olur.

*Yararlı bir eleman.* Her $\beta$ ordinali için $H_\beta = V_\beta \cap \mathbf{HOD}$ kümesi $\mathbf{HOD}$ içindedir. Bu küme $\mathbf{HOD}$ sınıfının bir alt kümesidir ve $\beta$ parametresiyle “$x = V_\beta \cap \mathbf{HOD}$” formülü tarafından adlandırılır.

@prop:absm-axiom-tests içindeki testleri kullanırız. Genişleme ve temel aksiyomları doğrudur ve $\omega \in \mathbf{HOD}$ olur.

*Çiftleme, birleşim, kuvvet kümesi ve yerine koyma.* Her durumda, $\mathbf{HOD}$ sınıfının belirli elemanlarını içeren bir $\mathbf{HOD}$ elemanına ihtiyacımız vardır. Çiftleme için bunlar $a$ ve $b$'dir. Birleşim için $\bigcup A$ kümesinin elemanları, kuvvet kümesi için $\mathcal{P}(A) \cap \mathbf{HOD}$ kümesinin elemanlarıdır. Yerine koyma için bunlar, bir formülün $A$'nın $x$ elemanları için verdiği $y \in \mathbf{HOD}$ değerleridir. Her durumda bunlar $\mathbf{V}$ içinde bir küme oluşturur, bu yüzden rankları sınırlıdır ve hepsi en az bir $\beta$ için $H_\beta$ içindedir.

*Ayırma.* $A, p_1, \dots, p_m \in \mathbf{HOD}$ ve $S = \{x \in A : \varphi^{\mathbf{HOD}}(x, p_1, \dots, p_m)\}$ olsun. O zaman $S \subseteq A \subseteq \mathbf{HOD}$ olur. $A$ ve $p_1, \dots, p_m$ kümeleri $\mathrm{OD}$ içindedir, bu yüzden bazı ordinaller için $A = E(\xi_0)$ ve $p_i = E(\xi_i)$ olur. O zaman $S$, şu koşulu sağlayan biricik $y$ kümesidir:
$$ \forall x\ \bigl(x \in y \leftrightarrow x \in E(\xi_0) \wedge \varphi^{\mathbf{HOD}}(x, E(\xi_1), \dots, E(\xi_m))\bigr) . $$
Bu, parametreleri $\xi_0, \dots, \xi_m$ olan bir formüldür, çünkü $\mathbf{HOD}$ ve $E$ parametresiz formüllerle verilir. Bu yüzden @lem:cstr-od-meaning gereğince $S \in \mathrm{OD}$, test gereğince de $S \in \mathbf{HOD}$ olur.

*Seçim.* $A \in \mathbf{HOD}$ olsun. $x \in A$ için $\nu(x)$, $E(\xi) = x$ koşulunu sağlayan en küçük $\xi$ ordinali olsun. Bu ordinal vardır, çünkü $x \in \mathrm{OD}$ olur. $\nu = \{(x, \nu(x)) : x \in A\}$ fonksiyonu birebirdir. Elemanları $\mathbf{HOD}$ elemanlarının ikilileridir, bu yüzden $\mathbf{HOD}$ içindedir. $A = E(\xi_0)$ ile $\nu$'yü $\xi_0$ ordinalinden adlandırabiliriz. Bu yüzden $\nu \in \mathrm{OD}$ ve $\nu \in \mathbf{HOD}$ olur. $\mathbf{HOD}$ içinde $\nu$, $A$'dan ordinallere birebir bir fonksiyondur ve $A$'nın bir iyi sıralamasını verir. Böylece $\mathbf{HOD}$ içindeki her kümenin $\mathbf{HOD}$ içinde bir iyi sıralaması vardır ve @thm:cho-equivalence gereğince seçim aksiyomu orada doğrudur.
:::

Bu, seçim aksiyomunun ZF'ye göre tutarlı olduğunun ikinci bir ispatını verir: @thm:absm-relative-consistency teoremini $\mathbf{HOD}$ sınıfıyla kullanırız. İspat mutlaklığa, aşamalara ya da yeni bir hiyerarşi için yansımaya ihtiyaç duymaz. Kısadır ve tek bir fikirle yürür. Bedeli, $\mathbf{HOD}$ hakkında $\mathbf{L}$ hakkında bildiğimizden daha az şey bilmemizdir. Bu ispat bize $\mathbf{HOD}$ içinde $\mathcal{P}(\omega)$ kümesinin büyüklüğü hakkında hiçbir şey söylemez.

::: example ex:cstr-hod-reals (Gerçek sayılar kümesi)
$\mathbb{R} = \mathcal{P}(\omega)$ kümesi hiçbir parametre olmadan ordinal tanımlanabilirdir. Bu küme $\mathbf{HOD}$ içinde midir? Test gereğince bu, ancak ve ancak her gerçek sayı ordinal tanımlanabilir ise sağlanır. $\mathbf{HOD}$ içindeki gerçek sayıların bir iyi sıralaması vardır ve bu sıralama tanımlanabilirdir: $\nu(x)$ ile $\nu(y)$'yi karşılaştırın. Bu yüzden $\mathbb{R} \in \mathbf{HOD}$ olması, $\mathbb{R}$'nin tanımlanabilir bir iyi sıralaması olmasını gerektirir.

Ordinalleri bırakıp parametresiz bir adı olan kümeleri istersek, bunu bir tek formül olarak yazamayız. Bir formülün bunu ZF'nin her modelinde yaptığını varsayalım. Yalnızca sayılabilir sayıda ad vardır. Bu yüzden sayılamaz sayıda ordinali olan bir modelde bazı ordinallerin adı yoktur. O zaman bunların en küçüğünün bir adı olurdu.
:::

## Kapsamalar hakkında bilinenler

$\mathbf{HOD}$ bir iç modeldir, bu yüzden @thm:cstr-minimal gereğince $\mathbf{L} \subseteq \mathbf{HOD}$ olur. $\mathbf{V} = \mathbf{L}$ ise üç sınıfın hepsi eşittir. Öbür durumlar zorlama gerektirir ve burada onları yalnızca ifade ediyoruz.

- $\mathbf{L} = \mathbf{HOD} \ne \mathbf{V}$ mümkündür. Homojen bir zorlamayla elde edilen ve $\mathbf{HOD}$ sınıfının hâlâ $\mathbf{L}$ olduğu $\mathbf{L}[G]$ genişlemeleri vardır [@fuchshamkinsreitz2015]. Böyle bir genişlemede ordinalli hiçbir formül yeni bir ordinaller kümesi seçemez.
- $\mathbf{L} \ne \mathbf{HOD} = \mathbf{V}$ mümkündür. Her kümeyi $\kappa \mapsto 2^\kappa$ fonksiyonunun değerlerine yazabiliriz, böylece küme ordinallerden bir ad alır. Bir ispat [@fuchshamkinsreitz2015] içindedir ve fikir [@mcaloon1971] çalışmasına dayanır.

Demek ki “$\mathbf{V} = \mathbf{HOD}$” cümlesine ZFC karar vermez. ZF bu cümleyle birlikte seçim aksiyomunu ispatlar ve $E$ fonksiyonu $\mathbf{V}$'nin tanımlanabilir bir iyi sıralamasını bile verir. $\mathbf{V} = \mathbf{L}$ cümlesi $\mathbf{L}$ içinde doğrudur. $\mathbf{V} = \mathbf{HOD}$ cümlesi $\mathbf{HOD}$ içinde doğru mudur? @exr:cstr-hod-hod, $\mathbf{L}$ için verilen ispatın nerede bozulduğunu sorar.

Bu cildin Kısım 6.8'i $\mathbf{HOD}$ fikrini yeni bir yerde kullanır. Orada kümeler ordinallerle ve yeni gerçek sayıların hepsiyle değil, bazılarıyla adlandırılır ve bu kümelerin oluşturduğu modelde seçim aksiyomu sağlanmaz.

::: check chk:cstr-hod
1. Asal sayılar kümesi gibi, sonlu bir betimlemesi olan her gerçek sayı neden $\mathbf{HOD}$ içindedir?
2. $x, y \in \mathrm{OD}$ olsun. $\{x, y\}$ ve $x \cup y$ kümelerinin $\mathrm{OD}$ içinde olduğunu gösterin. $x$'in her elemanı $\mathrm{OD}$ içinde midir?
3. $(2)$, $(0, 2)$, $(1, 1)$, $(2, 0)$ ve $(0, 0, 1)$ dizilerini sıralayın.
4. @lem:cstr-od-meaning için verilen ispat neden bir tek teorem değil de her formül için bir teorem verir?
:::

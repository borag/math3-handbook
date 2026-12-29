---
title: "Sıralama özelliği"
source: content/F8-model-theory/12-stability-forking/02-stbl-order-property.md
source_hash: "750a3f9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabit bir $n$ için “$\varphi$'nin uzunluğu $n$ olan bir merdiveni vardır” ifadesi $\mathcal{L}$'nin tek bir cümlesidir. Bu cümle, sonlu bir koşul listesini sağlayan $x_1, \dots, x_n, y_1, \dots, y_n$ sıralılarının bulunduğunu söyler. $T$ teorisi tamdır, dolayısıyla bu cümle ya $T$'nin bütün modellerinde doğrudur ya da hiçbirinde doğru değildir. Demek ki bir sonraki tanım modele bağlı değildir.

::: definition def:stbl-order-property (Sıralama özelliği ve kararlı formüller)
$\varphi(x, y)$ formülünün her $n$ için $T$'nin bir modelinde uzunluğu $n$ olan bir merdiveni varsa, bu formül $T$ içinde **sıralama özelliği** (order property) taşır. Sıralama özelliği taşımayan bir formüle **kararlı formül** (stable formula) denir.
:::

Demek ki bir formül ancak ve ancak merdivenlerinin bir sınırı varsa kararlıdır. Sınır farklı formüller için farklı olabilir. Kısım 12.1'deki örnekler, eşitliğin, bir denklik bağıntısının ve bir cisim üzerindeki her polinom denkleminin kararlı olduğunu, $(\mathbb{Z}, <)$ içindeki $x < y$'nin ise sıralama özelliği taşıdığını söyler.

::: example ex:stbl-random-graph-order (Rastgele çizge kararlı değildir)
$E(x, y)$ rastgele çizgenin ayrıt bağıntısı olsun. $n$ tane farklı $b_1, \dots, b_n$ köşesi seçin. Genişletme özelliği (@def:frai-extension-property) gereğince her $i$ için, $b_{i+1}, \dots, b_n$'ye bağlı olan ve $b_1, \dots, b_i$'nin hiçbirine bağlı olmayan bir $a_i$ köşesi vardır. Bu, uzunluğu $n$ olan bir merdivendir. Demek ki ayrıt bağıntısı sıralama özelliği taşır. Rastgele çizgenin hiçbir formülü, sonsuz bir köşe kümesi üzerinde bir doğrusal sıralama tanımlamaz; bunu Kısım 12.8 gösterir. “Sıralama özelliği” adı tanımlanabilir bir sıralamadan değil, formülün tablosundan söz eder.
:::

Kompaktlık gereğince sonlu merdivenlerden, istediğimiz her sıralama boyunca, sonsuz merdivenlere geçebiliriz.

::: lemma lem:stbl-staircases (Sonsuz merdivenler)
$\varphi(x, y)$, $T$ içinde sıralama özelliği taşısın, $\mathfrak{M} \models T$ olsun ve $(I, <)$ bir doğrusal sıralama olsun. O zaman $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesi ve $i \in I$ için $\mathfrak{N}$ içinde öyle $a_i, b_i$ sıralıları vardır ki bütün $i, j \in I$ için
$$ \mathfrak{N} \models \varphi(a_i, b_j) \quad \text{ancak ve ancak} \quad i < j . $$
Bunları, $a_i b_i$ sıralılarının dizisi $\emptyset$ üzerinde ayırt edilemez olacak biçimde seçebiliriz. Tersine, bir modelde $I = \mathbb{N}$ için böyle sıralılar varsa $\varphi$ sıralama özelliği taşır.
:::

::: proof
Karşıt doğrudan çıkar, çünkü ilk $n$ ikili, uzunluğu $n$ olan bir merdiven oluşturur. Birinci iddia için kompaktlığın dört adımından geçeriz.

*Adım 1, yeni semboller.* $M$'nin elemanlarının adlarını ve $i \in I$ olmak üzere $c_i$ ve $d_i$ sıralılarının bileşenleri için yeni sabitleri alın.

*Adım 2, cümleler.* $\Sigma$, $\mathfrak{M}$'nin elemanter diyagramından, $i < j$ için $\varphi(c_i, d_j)$ cümlelerinden ve $i \geq j$ için $\neg \varphi(c_i, d_j)$ cümlelerinden oluşsun.

*Adım 3, sonlu bir parça.* $\Sigma$'nın sonlu bir parçası, yeni sabitleri sonlu sayıda indis için kullanır; bunlar $i_1 < \dots < i_n$ olsun.

*Adım 4, sonlu parçanın bir modeli.* $T$ tam olduğundan $\varphi$ formülünün $\mathfrak{M}$'nin kendisinde uzunluğu $n$ olan bir merdiveni vardır. $c_{i_k}$ ve $d_{i_k}$'yi bu merdivenin $k$ numaralı sıralılarıyla, öbür yeni sabitleri istediğiniz gibi yorumlayın. Demek ki sonlu parçanın bir modeli vardır.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır ve bu model, adlar farkıyla, $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesidir (@prop:mstr-diagram).

Ayırt edilemez dizi için, önce bir $\mathfrak{N}$ elemanter genişlemesinde $\mathbb{N}$ sıralaması için $a_n b_n$ sıralılarını alın. Bütün $n$'ler için $\neg \varphi(a_n, b_n)$ formülü doğrudur ve bütün $m < n$ için $\varphi(a_m, b_n)$ ve $\neg \varphi(a_n, b_m)$ formülleri doğrudur. Şimdi @thm:cpct-indiscernibles teoremini $\mathfrak{N}$'ye, $(a_n b_n)$ dizisine ve $I$ sıralamasına uygulayın. Bu teoremin ispatı, sabit tek bir uzunluktaki sıralılar için de işler. Teorem, $i \in I$ için $a'_i b'_i$ sıralılarından oluşan ayırt edilemez bir dizi verir ve bu dizi için aynısı $I$ içindeki bütün $i$'ler ve bütün $i < j$'ler için doğrudur.
:::

Bir sonraki önerme kararlı formüllerin kurallarını toplar. $\varphi(x, y)$ için $\varphi^*(y, x)$ *karşıt* formül olsun. Bu aynı formüldür, ama şimdi $y$ nesnenin, $x$ parametrenin yerini tutar.

::: proposition prop:stbl-boolean (Kararlı formüllerin kuralları)
$\varphi(x, y)$ ve $\psi(x, z)$ formüller olsun.

1. $\varphi^*(y, x)$'in uzunluğu $n$ olan bir merdiveni ancak ve ancak $\varphi(x, y)$'nin böyle bir merdiveni varsa vardır. Demek ki $\varphi^*$ ancak ve ancak $\varphi$ kararlıysa kararlıdır.
2. $\neg \varphi$'nin uzunluğu $n + 1$ olan bir merdiveni varsa $\varphi$'nin uzunluğu $n$ olan bir merdiveni vardır. Demek ki $\neg \varphi$ ancak ve ancak $\varphi$ kararlıysa kararlıdır.
3. $\varphi(x, y)$ ve $\psi(x, z)$ kararlıysa, nesnesi $x$ ve parametresi $(y, z)$ olmak üzere $\varphi(x, y) \vee \psi(x, z)$ ve $\varphi(x, y) \wedge \psi(x, z)$ de kararlıdır.
:::

::: proof
1. $a_1, \dots, a_n$ ve $b_1, \dots, b_n$, $\varphi$ için bir merdiven olsun. İki sırayı da sondan okuyun: $c_i = b_{n+1-i}$ ve $d_j = a_{n+1-j}$ olsun. O zaman $\varphi^*(c_i, d_j)$, $\varphi(a_{n+1-j}, b_{n+1-i})$ der. Bu, ancak ve ancak $n + 1 - j < n + 1 - i$ ise, yani ancak ve ancak $i < j$ ise doğrudur. $\varphi^*$'ın karşıtı $\varphi$'dir, dolayısıyla karşıt yön çıkar.

2. $a_1, \dots, a_{n+1}$ ve $b_1, \dots, b_{n+1}$, $\neg \varphi$ için bir merdiven olsun. Demek ki $\varphi(a_i, b_j)$ ancak ve ancak $j \leq i$ ise doğrudur. $i, j \leq n$ için $c_i = a_{n+1-i}$ ve $d_j = b_{n+2-j}$ olsun. O zaman $\varphi(c_i, d_j)$ ancak ve ancak $n + 2 - j \leq n + 1 - i$ ise, yani ancak ve ancak $i < j$ ise doğrudur. $\neg \varphi$ sıralama özelliği taşıyorsa $\varphi$ de taşır. Karşıt, $\varphi$ yerine $\neg \varphi$ için aynı ifadedir.

3. $\varphi(x, y) \vee \psi(x, z)$'nin sıralama özelliği taşıdığını varsayalım. @lem:stbl-staircases gereğince $i \in \mathbb{N}$ için öyle $a_i$ ve $b_i c_i$ sıralıları vardır ki $\varphi(a_i, b_j) \vee \psi(a_i, c_j)$ ancak ve ancak $i < j$ ise doğrudur. $i < j$ olan $\{i, j\}$ kümesini, $\varphi(a_i, b_j)$ doğruysa kırmızıya, aksi hâlde maviye boyayın. Maviyse $\psi(a_i, c_j)$ doğrudur. @thm:cpct-infinite-ramsey gereğince, bütün ikililerinin rengi aynı olan sonsuz bir $H \subseteq \mathbb{N}$ kümesi vardır. Bu renk kırmızı olsun. $i \geq j$ olan $i, j \in H$ için $\varphi(a_i, b_j) \vee \psi(a_i, c_j)$ formülü yanlıştır, $\varphi(a_i, b_j)$ de yanlıştır. Demek ki $i, j \in H$ için $\varphi(a_i, b_j)$ formülü ancak ve ancak $i < j$ ise doğrudur ve $\varphi$ sıralama özelliği taşır. Renk maviyse aynı biçimde $\psi$ sıralama özelliği taşır. Bu, iki durumda da bir çelişkidir.

$\varphi \wedge \psi$ formülü $\neg (\neg \varphi \vee \neg \psi)$'ye denktir. Demek ki 2. madde ve “ya da” durumu gereğince kararlıdır.
:::

Madde 3'teki sınır Ramsey teoreminden gelir, dolayısıyla $\varphi$ ve $\psi$ için olan sınırlardan çok daha büyük olabilir.

İki küçük hamle sürekli kullanılır. Birincisi, geçmeyen değişkenler ekleyin: $\varphi(x, y)$ kararlıysa $(y, z)$ parametresiyle de kararlıdır. İkincisi, bazı parametreleri sabit tutun. $\varphi(x, (y, z))$ kararlıysa ve $c$, bir $\mathfrak{M}$ modelinde bir sıralıysa $\varphi(x, y, c)$'nin de $\mathfrak{M}$ içinde uzun merdivenleri yoktur. Çünkü $a_i, b_j$ onun için bir merdivense $a_i, b_j c$, $\varphi(x, (y, z))$ için bir merdivendir.

::: definition def:stbl-stable-theory (Kararlı teori)
$T$ tam teorisi, her $\varphi(x, y)$ formülü, serbest değişkenlerinin $x$ ve $y$ sıralılarına bütün ayrılışları için, $T$ içinde kararlıysa bir **kararlı teori**dir (stable theory).
:::

::: corollary cor:stbl-first-stable (İlk kararlı teoriler)
Boş dildeki sonsuz kümelerin teorisi, bir $K$ cismi üzerindeki sonsuz vektör uzaylarının teorisi ve verilen bir karakteristikteki cebirsel kapalı cisimlerin teorisi kararlıdır.
:::

::: proof
Bu teoriler tamdır ve niceleyicileri eler (@thm:qelm-examples, @thm:acfm-elimination, @cor:acfm-complete). Demek ki her $\varphi(x, y)$ formülü, $x$ ile $y$'nin değişkenlerindeki atomik formüllerin bir Boole birleşimine denktir. @prop:stbl-boolean gereğince her atomik formülün kararlı olması yeterlidir.

Sonsuz kümeler için bir atomik formül iki değişken arasındaki bir denklemdir. Vektör uzayları için doğrusal bir denklemdir. Terimleri, $g(x)$, $x$'in bileşenlerinin ve $h(y)$, $y$'nin bileşenlerinin birer birleşimi olacak biçimde toplayabiliriz. İkisi de ya $g(x) = h(y)$ biçimindedir ya da yalnızca $x$ ya da yalnızca $y$ üzerinde bir koşuldur. @ex:stbl-first-staircases örneğindeki gibi, bir $g(x) = h(y)$ denkleminin uzunluğu $3$ olan bir merdiveni yoktur: $g(a_1) = h(b_2)$, $g(a_1) = h(b_3)$ ve $g(a_2) = h(b_3)$'ten $g(a_2) = h(b_2)$ çıkar. Yalnızca $x$ üzerindeki bir koşulun uzunluğu $2$ olan bir merdiveni yoktur, çünkü $a_1$'in onu $b_2$ için sağlaması, $b_1$ için ise sağlamaması gerekirdi. Aynısı $a_1$, $a_2$ ve $b_2$ sıralısıyla $y$ için de geçerlidir. Cisimler için bir atomik formül, asal halka üzerinde bir polinom denklemidir ve @prop:stbl-polynomial sınırı verir.
:::

Demek ki hiçbir formül, $\mathbb{C}$ cisminde sonsuz bir kümeyi sıralamaz. İspatın elemeye ihtiyacı vardır; bunu Kısım 12.1'de $\mathbb{R}$ üzerindeki niceleyicili formül gösterir.

Nesne ile parametreye ayrılış önemlidir.

::: example ex:stbl-splitting (Aynı formül, başka bir ayrılış)
$(\mathbb{Z}, <)$ içinde $\varphi$, $x < z$ formülü olsun ve geçmeyen bir $y$ değişkeni ekleyin. $(x, z)$ nesnesi ve $y$ parametresiyle kararlıdır, çünkü yalnızca nesne üzerinde bir koşuldur. $x$ nesnesi ve $(z, y)$ parametresiyle sıralama özelliği taşır. Bu nedenle kararlı teori tanımı bütün ayrılışlardan söz eder.
:::

::: check chk:stbl-order-property

1. $\varphi(x, y)$ bütün ikililer için doğru olsun. Merdivenlerinin uzunluğu nedir ve $\neg \varphi$'nin merdivenlerinin uzunluğu nedir?
2. Sonsuz bir kümede $x = y$'nin en uzun merdiveninin uzunluğu $2$'dir. @prop:stbl-boolean önermesinin 2. maddesi $x \neq y$ hakkında ne söyler ve doğrusu nedir?
3. $\varphi(x, y)$ bir formül olsun; $f$, $z$ sıralıları üzerinde, değerleri $y$ sıralıları olan tanımlanabilir bir fonksiyon olsun. $\varphi(x, y)$ kararlıysa $\varphi(x, f(z))$'nin de kararlı olduğunu gösterin.
:::

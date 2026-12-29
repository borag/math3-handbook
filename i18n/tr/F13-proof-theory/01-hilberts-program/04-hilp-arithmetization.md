---
title: PRA ispatlardan söz eder
source: content/F13-proof-theory/01-hilberts-program/04-hilp-arithmetization.md
source_hash: "6a09517d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PRA}$ sayılar hakkında bir teoridir. Bir teorinin tutarlılığı ise ispatlar hakkında bir önermedir. İkisini buluşturmak için Gödel'in F2'deki fikrini kullanırız: Bir ispat sonlu bir nesnedir, dolayısıyla bir sayı olabilir. O zaman bir ispatı denetleyen fonksiyon sayılar üzerinde bir fonksiyondur ve $\mathsf{PRA}$'nın bunun için bir sembolü vardır.

## İspatları denetleyen bir fonksiyon

F2, aritmetiğin her $A$ formülüne bir $\ulcorner A \urcorner$ sayısı ve her türetime bir sayı verir (@def:inc-godel-number). Aynı kodlamayı başka diller için de kullanırız. $\mathsf{PRA}$'da olduğu gibi bir dilin sonsuz sayıda fonksiyon sembolü varsa, her sembol için bir koda ihtiyacımız vardır. $\mathsf{PRA}$ için, @sec:prec-diagonal kısmındaki gibi, tanımın kodunu alırız. Bir nesnenin sayısına onun *kodu* deriz.

$T$, aksiyomları $\alpha(0), \alpha(1), \alpha(2), \dots$ listesiyle verilen bir teori olsun. Burada $\alpha$ ilkel özyinelemeli bir fonksiyondur ve $\alpha(n)$ bir aksiyomun kodudur. $T$'de bir *ispat*, doğal çıkarımda bir türetimle (@def:fnd-derivable) her açık varsayımın $\alpha(0), \dots, \alpha(n)$ aksiyomlarından biri olduğu bir $n$ sayısının birlikte oluşturduğu nesnedir. $\mathsf{PRA}$ ve $\mathsf{PA}$'nın böyle bir listesi vardır. $n$'nin bir aksiyomun kodu olup olmadığına ilkel özyinelemeli bir kontrol karar verir. $n$ böyle bir kodsa $\alpha(n) = n$ olsun, değilse $\alpha(n)$ sabit bir aksiyom olsun.
$$ \mathrm{Prf}_T(p, a) = \begin{cases} 1 & p \text{ sayısı } T \text{'de bir ispatı kodluyorsa} \\ & \text{ve } a \text{ onun son formülünün koduysa,} \\ 0 & \text{aksi hâlde} \end{cases} $$ {#eq:hilp-prf}
fonksiyonu ilkel özyinelemelidir. Bir ağacı denetlemek için son kural, sonra onun üstündeki daha küçük ağaçlar denetlenir. Bunların kodları daha küçük sayılardır, bu yüzden bu bir değerler geçmişi özyinelemesidir (@prop:prec-course-of-values). Denetlemedeki bütün aramalar sınırlıdır (@thm:prec-closure). F2, bir formül için $\mathrm{Prf}_T$ yazar. Burada bu, bu denetlemeyi yazıya dökünce elde edilen tanım için $\mathsf{PRA}$'nın bir fonksiyon sembolüdür. $\mathrm{Prf}_T(p, a) = \bar{1}$ formülü için de $\mathrm{Prf}_T(p, a)$ yazarız.

$\mathsf{PRA}$ içinde artık iki tür sayı terimi vardır. $\bar{n}$, sabit bir $n$ sayısının sayı terimidir. Bir $x$ değişkeni için, $\operatorname{num}(0) = \ulcorner 0 \urcorner$ olan $\operatorname{num}(x)$ fonksiyonu, $x$ tane $S$ sembolü içeren sayı teriminin kodunu verir. $A(x)$ bir formülse $\ulcorner A(\dot{x}) \urcorner$, $x = n$ için $A(\bar{n})$'nin kodunu veren $x$ fonksiyonudur. Bu fonksiyon ilkel özyinelemelidir, çünkü sabit bir dizgide değişkenin yerine $\operatorname{num}(x)$ koyar. Nokta, $x$ harfinin değil $x$'in değerinin yerine konduğunu söyler. @fig:hilp-levels bir türetimi, onun kodunu ve $\mathsf{PRA}$'nın bu kod hakkında bir önermesini gösterir.

::: figure fig:hilp-levels {fig=f13-hilp-levels width=1.0}
Üç düzey. Solda bir ispat, kökünde $A$ olan bir formüller ağacı vardır. Ortada onun kodu, bir $p$ sayısı vardır. Sağda bu sayı hakkında bir formül vardır: $p$ ve $\ulcorner A \urcorner$ için denetlemenin değeri 1'dir. Bu formül $\mathsf{PRA}$'nın bir eşitliğidir, bu yüzden onun da $\mathsf{PRA}$'da bir ispatı olabilir ve sağa giden yol yeniden başlayabilir.
:::

## PRA hesaplar

Önce dışarıda kalırız. İlkel özyinelemeli bir fonksiyonun bir değeri varsa $\mathsf{PRA}$ bu eşitliği ispatlar.

::: lemma lem:hilp-computes ($\mathsf{PRA}$ doğru değerleri ispatlar) {lean="none: Mathlib has no theory PRA"}
$f$, $k$ argümanlı bir fonksiyon sembolü ve $f(n_1, \dots, n_k) = m$ olsun. O zaman $\mathsf{PRA} \vdash f(\bar{n}_1, \dots, \bar{n}_k) = \bar{m}$. Dolayısıyla $\mathsf{PRA}$, doğru olan her kapalı niceleyicisiz formülü ispatlar ve yanlış olan her birini çürütür.
:::

::: proof
$f$'nin tanımı üzerinde tümevarım kullanırız. Başlangıç fonksiyonları için eşitlik bir aksiyomun örneğidir. Bir bileşke için $\mathsf{PRA}$, hipotez gereğince $f_i(\bar{n}) = \bar{m}_i$ ve $g(\bar{m}_1, \dots, \bar{m}_l) = \bar{m}$ değerlerini ispatlar ve tanımlayıcı eşitlik bunları birleştirir. $f$ ve $g$'den özyinelemeyle elde edilen bir $h$ için $h(\bar{n}, \bar{j}) = \overline{h(n, j)}$ eşitliğini sırayla $j = 0, 1, 2, \dots$ için ispatlarız. $j = 0$ durumu $f$'yi kullanır. $j$'den $j + 1$'e giden adım $j$'deki değeri, $g$'nin bir değerini ve ikinci tanımlayıcı eşitliği kullanır.

Son iddia için $m \ne n$ olsun. $\mathsf{PRA}$'nın birinci aksiyomu $\bar{m} = \bar{n}$ eşitliğini çürütür: Bir yan 0 olana kadar iki yandan birer $S$ kaldırır. Terim üzerinde tümevarımla, her kapalı terim kendi değerinin sayı terimine eşittir. Böylece her kapalı eşitlik ispatlanır ya da çürütülür ve bağlaçlar bundan çıkar.
:::

Bu ispat bir reçetedir. $n_1, \dots, n_k$ sayılarını alır ve bir ispat yazar. @sec:hilp-computing kısmındaki `Prove` programı onu izler ve ihtiyaç duyduğu her değer için bir satır yazar. $2 + 2 = 4$ için 10 satır, $6 \cdot 7 = 42$ için 212 satır ve $2^{10} = 1024$ için 8368 satır vardır. Reçetenin kendisi de ilkel özyinelemeli bir fonksiyondur. Bu yüzden $\mathsf{PRA}$'ya reçetenin iş görüp görmediğini sorabiliriz.

## PRA hesapladığını bilir

İspatlar üzerinde iki işleme ihtiyacımız var. Biri, $A \rightarrow B$'nin bir ispatıyla $A$'nın bir ispatını birleştirir. Öbürü, bir teoremde sayı terimlerini yerine koyar.

::: lemma lem:hilp-operations (İspatlar üzerinde iki işlem) {lean="none: Mathlib has no arithmetization of proofs"}
$T$, dili $0$ ve $S$'yi içeren ve aksiyomlarının ilkel özyinelemeli bir listesi olan bir teori olsun.

1. Şu özelliği taşıyan bir $\operatorname{mp}$ fonksiyonu vardır ve $\mathsf{PRA}$ bu özelliği ispatlar. $p$, öncülü $a$ ve sonucu $b$ olan bir koşullu önermenin $T$'de bir ispatı, $q$ da $a$'nın $T$'de bir ispatı olsun. O zaman $\operatorname{mp}(p, q)$, $b$'nin $T$'de bir ispatıdır.
2. $T$'nin her $A(x_1, \dots, x_k)$ teoremi için şunu sağlayan bir $\operatorname{inst}_A$ fonksiyonu vardır:
$$ \mathsf{PRA} \vdash \mathrm{Prf}_T \bigl( \operatorname{inst}_A(\vec{x}), \ulcorner A(\dot{x}_1, \dots, \dot{x}_k) \urcorner \bigr) . $$
:::

::: proof

1. $\operatorname{mp}(p, q)$ iki ağacı yan yana koyar, ${\to}\mathrm{E}$ kuralıyla altlarına sonucu yazar ve aksiyomlar için iki sınırın büyüğünü alır. Yeni ağacın denetlenmesi, son adımın kuralın bir örneği olup olmadığını ve daha küçük iki ağacın denetlemeden geçip geçmediğini sorar. Bu, $\mathrm{Prf}_T$'yi tanımlayan özyinelemedir, bu yüzden $\mathsf{PRA}$ bunu ispatlar. Aksiyomlar için daha büyük bir sınırın zararı yoktur.
2. $\forall x_1 \cdots \forall x_k \, A$'nın $T$'de bir ispatını alın. Bu, sabit bir nesnedir. $\operatorname{inst}_A(\vec{x})$, bu ispata $\operatorname{num}(x_1), \dots, \operatorname{num}(x_k)$ terimleri için ${\forall}\mathrm{E}$ kuralıyla $k$ adım daha eklenmiş hâlinin kodu olsun. Sabit parçanın denetlenmesinin değeri @lem:hilp-computes gereğince 1'dir. Son $k$ adımın denetlenmesi, yalnızca sayı terimleri farklı olan dizgileri karşılaştırır. Bunun için $\mathsf{PRA}$, $\operatorname{num}(x)$'in bir kapalı terimin kodu olduğunu $x$ üzerinde tümevarımla ispatlar.
:::

::: theorem thm:hilp-provable-completeness ($\mathsf{PRA}$ hesapladığını ispatlar) {lean="none: Mathlib has no arithmetization of proofs"}
$\mathsf{PRA}$'nın her $f$ fonksiyon sembolü için, aynı argümanlara sahip öyle bir $p_f$ fonksiyon sembolü vardır ki
$$ \mathsf{PRA} \vdash \; y = f(\vec{x}) \rightarrow \mathrm{Prf}_{\mathsf{PRA}} \bigl( p_f(\vec{x}), \ulcorner f(\dot{\vec{x}}) = \dot{y} \urcorner \bigr) . $$ {#eq:hilp-provable-completeness}
:::

Sözle: $\mathsf{PRA}$, $f$ için $\vec{x}$'teki doğru eşitliğin $\mathsf{PRA}$'da bir ispatı olduğunu bütün $\vec{x}$ değerleri için aynı anda ispatlar. Önceki lemma, tek tek her sayı demeti için $\mathsf{PRA}$ hakkında bir önermeydi. Bu teorem ise $\mathsf{PRA}$'nın içinde, değişkenli tek bir önermedir.

::: proof
İspat, @lem:hilp-computes içindeki gibi, $f$'nin tanımı üzerinde bir tümevarımdır. Her durumda $p_f$'yi @lem:hilp-operations içindeki işlemlerden yazar ve iş gördüğünü $\mathsf{PRA}$'da kontrol ederiz. Birden çok oku olan formüllerde $A \rightarrow B \rightarrow C$ ifadesini $A \rightarrow (B \rightarrow C)$ olarak okuyun.

*Başlangıç fonksiyonları.* $\operatorname{zero}(x) = 0$ formülü $\mathsf{PRA}$'nın bir $A(x)$ teoremidir, bu yüzden $p_f(x) = \operatorname{inst}_A(x)$ iş görür. Aynısı bir izdüşüm için de geçerlidir. Ardıl için $A(x)$ olarak $\operatorname{succ}(x) = S(x)$ alın. $S(\bar{n})$'nin kodu, $n + 1$'in sayı teriminin kodudur. Yani $\mathsf{PRA}$, $\operatorname{num}(S(x))$'in, $\operatorname{num}(x)$'e uygulanan $S$'nin kodu olduğunu ispatlar. Demek ki $y = S(x)$ için $\ulcorner A(\dot{x}) \urcorner$, $\operatorname{succ}(\dot{x}) = \dot{y}$'nin kodudur.

*Bileşke.* $h(\vec{x}) = g(f_1(\vec{x}), \dots, f_l(\vec{x}))$ olsun. Şu formül
$$ A(\vec{x}, y_1, \dots, y_l, z): \quad f_1(\vec{x}) = y_1 \rightarrow \cdots \rightarrow f_l(\vec{x}) = y_l \rightarrow g(y_1, \dots, y_l) = z \rightarrow h(\vec{x}) = z $$
$\mathsf{PRA}$'nın bir teoremidir. $\mathsf{PRA}$ içinde, verilmiş bir $\vec{x}$ ile çalışın. $y_i = f_i(\vec{x})$ ve $z = g(y_1, \dots, y_l) = h(\vec{x})$ olsun. O zaman $\operatorname{inst}_A(\vec{x}, \vec{y}, z)$, $A$'nın bu sayı terimlerindeki örneğinin bir ispatıdır. $f_1, \dots, f_l$ ve $g$ için hipotez gereğince bu örneğin $l + 1$ öncülünün de ispatları elimizdedir: $p_{f_i}(\vec{x})$ ve $p_g(\vec{y})$. $\operatorname{mp}$'yi $l + 1$ kez kullanın. Sonuç, elimizdeki fonksiyonların bir bileşkesi olan $p_h(\vec{x})$'tir.

*Özyineleme.* $h(\vec{x}, 0) = f(\vec{x})$ ve $h(\vec{x}, S(y)) = g(\vec{x}, y, h(\vec{x}, y))$ olsun. $\mathsf{PRA}$ şu iki formülü ispatlar:
$$ \begin{aligned} A(\vec{x}, z): \quad & f(\vec{x}) = z \rightarrow h(\vec{x}, 0) = z , \\ B(\vec{x}, y, w, z): \quad & h(\vec{x}, y) = w \rightarrow g(\vec{x}, y, w) = z \rightarrow h(\vec{x}, S(y)) = z . \end{aligned} $$
$p_h$'yi $y$ üzerinde özyinelemeyle tanımlarız. $p_h(\vec{x}, 0)$ değeri, $\operatorname{inst}_A(\vec{x}, f(\vec{x}))$ ile $p_f(\vec{x})$'i $\operatorname{mp}$ ile birleştirir. $p_h(\vec{x}, S(y))$ değeri ise $B$'nin $\vec{x}$, $y$, $w = h(\vec{x}, y)$ ve $z = h(\vec{x}, S(y))$'deki örneğini önce $p_h(\vec{x}, y)$ ile, sonra $p_g(\vec{x}, y, w)$ ile birleştirir. Bu bir ilkel özyinelemedir, dolayısıyla $p_h$'nin bir sembolü vardır.

Geriye, $z = h(\vec{x}, y)$ için $p_h(\vec{x}, y)$'nin $h(\dot{\vec{x}}, \dot{y}) = \dot{z}$'nin bir ispatı olduğunu $\mathsf{PRA}$'da ispatlamak kalır. Sabit bir $\vec{x}$ için bu, ilkel özyinelemeli fonksiyonların değerleri arasında bir $E(y)$ eşitliğidir, bu yüzden $y$ üzerinde tümevarıma izin vardır. $E(0)$, $f$ için hipotezden, $E(S(y))$ ise $E(y)$'den ve $g$ için hipotezden çıkar. Bir $a$ sayısıyla başlayan özyinelemede $y = 0$ için $h(0) = \bar{a}$ aksiyomu vardır ve adım aynıdır.
:::

Burada iki tümevarım iş başındadır ve bunlar farklı yerlerdedir. $f$'nin tanımı üzerindeki tümevarım bizimdir. Her $f$ için $\mathsf{PRA}$'nın bir teoremini verir ve $\mathsf{PRA}$'nın bütün $f$'ler için tek bir teoremi yoktur. $y$ üzerindeki tümevarım ise $\mathsf{PRA}$'nın içindedir ve formülünde niceleyici yoktur.

## PRA'yı içeren teoriler

Teoremi $\mathsf{PA}$ gibi başka teoriler için de kullanmak isteriz. $\mathsf{PA}$'nın dilinde kuvvet fonksiyonu için bir sembol yoktur. Ama bütün hesaplanabilir fonksiyonların grafiklerini tanımlayan formüller vardır (@prop:ginc-graph) ve böylece çeviri yapılabilir.

::: definition def:hilp-contains-pra (PRA'yı içeren bir teori) {lean="none: Mathlib has no theory PRA"}
$T$, dili $0$ ve $S$'yi içeren bir teori olsun. $\mathsf{PRA}$'nın her $A$ formülüne $T$'nin aynı serbest değişkenli bir $A^{\circ}$ formülünü veren ve şunları sağlayan bir çeviri varsa $T$, $\mathsf{PRA}$'yı *içerir* deriz:

1. $\bot^{\circ}$, $\bot$'dir, $(A \rightarrow B)^{\circ}$, $A^{\circ} \rightarrow B^{\circ}$'dir ve her $n$ sayısı için $A(\bar{n})^{\circ}$, $A^{\circ}(\bar{n})$'dir; $A^{\circ}$'nin kodu $A$'nın kodunun ilkel özyinelemeli bir fonksiyonudur ve $\mathsf{PRA}$ bu olguları ispatlar;
2. $\mathsf{PRA}$'nın her $A$ teoremi için $T \vdash A^{\circ}$.
:::

$\neg A$'yı $A \rightarrow \bot$ olarak okuruz, bu yüzden çeviri değillemeyi de korur. $\mathsf{PRA}$'nın bütün sembolleri $T$'nin dilindeyse ve $T$, $\mathsf{PRA}$'nın aksiyomlarını ispatlıyorsa $A^{\circ} = A$ alın. $\mathsf{PA}$ için bir $f(s_1, \dots, s_k) = u$ eşitliğinin yerine $f$'nin grafiğinin $s_1, \dots, s_k, u$'daki $\Sigma_1$ formülünü koyun ve $+$ ya da $\cdot$ içeren bir eşitliği olduğu gibi bırakın. Bir fonksiyon sembolü bir başkasının içinde duruyorsa, önce içteki değere yeni bir değişkenle ad verin. $0$ ve $S$ sembolleri olduğu gibi kalır, dolayısıyla sayı terimleri parçalanmaz. Birinci koşul, formüllerin kuruluş biçiminden dolayı sağlanır. İkincisi, $\mathsf{PA}$'nın, çevrilmiş formüller için $\mathsf{PRA}$'nın tanımlayıcı eşitliklerini ve tümevarımını ispatladığını söyler. Bu, Gödel'in $\beta$ fonksiyonuyla ilgili bir olgudur ve Kısım 8.3 onu $\mathsf{PA}$'nın küçük bir parçası için ispatlar. O zamana kadar onu yalnızca ifade edilmiş bir olgu olarak kullanırız.

$T$, $\mathsf{PRA}$'yı içersin ve aksiyomlarının ilkel özyinelemeli bir listesi olsun. $\mathsf{PRA}$'nın bir $A$ cümlesi için şu yazımları kullanırız:
$$ \Box_T A \quad \text{şunun yerine: } \quad \exists p \; \mathrm{Prf}_T \bigl( p, \overline{\ulcorner A^{\circ} \urcorner} \bigr) , \qquad \text{ve} \qquad \mathrm{Con}_T = \neg \Box_T \bot . $$ {#eq:hilp-box}
Demek ki $\Box_T A$, $\mathsf{PRA}$'nın “$T$, $A$'yı ispatlar” diyen bir $\Sigma_1$ cümlesidir. F2'nin $\mathrm{Prov}_T(\overline{\ulcorner A^{\circ} \urcorner})$ cümlesinin rolünü oynar. $\mathrm{Con}_T$ bir $\Pi_1$ cümlesine denktir. $\bot$'nin yerine $0 = 1$ de kullanabiliriz, çünkü $T$, $0 = 1$'i çürütür ve $\mathsf{PRA}$ bu tek ispatı bilir.

::: corollary cor:hilp-derivability ($\mathsf{PRA}$'da türetilebilirlik koşulları) {lean="none: Mathlib has no arithmetization of proofs"}
$T$, $\mathsf{PRA}$'yı içeren ve aksiyomlarının ilkel özyinelemeli bir listesi olan bir teori olsun. $\mathsf{PRA}$'nın bütün $A$ ve $B$ cümleleri için:

1. $T \vdash A^{\circ}$ ise $\mathsf{PRA} \vdash \Box_T A$;
2. $\mathsf{PRA} \vdash \Box_T (A \rightarrow B) \rightarrow (\Box_T A \rightarrow \Box_T B)$;
3. $\mathsf{PRA} \vdash \Box_T A \rightarrow \Box_T \Box_T A$.

Ayrıca $\mathsf{PRA}$'nın her niceleyicisiz $C(\vec{x})$ formülü için
$$ \mathsf{PRA} \vdash C(\vec{x}) \rightarrow \exists p \; \mathrm{Prf}_T \bigl( p, \ulcorner C^{\circ}(\dot{\vec{x}}) \urcorner \bigr) . $$ {#eq:hilp-sigma-complete}
:::

::: proof

1. $A^{\circ}$'nin $T$'deki bir ispatının bir $m$ kodu vardır ve $\mathrm{Prf}_T(\bar{m}, \overline{\ulcorner A^{\circ} \urcorner})$ doğru bir kapalı eşitliktir. $\mathsf{PRA}$ onu @lem:hilp-computes gereğince ispatlar.

2. $(A \rightarrow B)^{\circ}$, $A^{\circ} \rightarrow B^{\circ}$ olduğundan bu, @lem:hilp-operations lemmasının 1. maddesidir.

@eq:hilp-sigma-complete ifadesini madde 3'ten önce ispatlarız. @thm:hilp-provable-completeness ispatına geri dönün. Bir $f$ fonksiyonu için ispat, $\mathsf{PRA}$'nın sonlu sayıda $A$ teoremini, bunların sayı terimlerindeki örneklerini ve $\operatorname{mp}$'yi kullanır. $A^{\circ}$ çevirileri $T$'nin teoremleridir ve @def:hilp-contains-pra tanımının 1. koşulu gereğince bunların örnekleri, örneklerin çevirileridir. Dolayısıyla aynı kuruluş bir $p^T_f$ fonksiyonu verir ve $\mathsf{PRA}$, $y = f(\vec{x})$ için $p^T_f(\vec{x})$'in, $f(\dot{\vec{x}}) = \dot{y}$'nin çevirisinin $T$'de bir ispatı olduğunu ispatlar. @lem:hilp-indicator içindeki $f = \chi_C$'yi alın. $\mathsf{PRA}$ içinde çalışın ve $C(\vec{x})$'i varsayın. O zaman $\chi_C(\vec{x}) = \bar{1}$ olur, dolayısıyla $T$, $\chi_C(\dot{\vec{x}}) = \bar{1}$'in çevirisini ispatlar. $\chi_C(\vec{x}) = \bar{1} \rightarrow C(\vec{x})$ formülü $\mathsf{PRA}$'nın bir teoremidir. Çevirisinin bir örneği ve $\operatorname{mp}$, $C^{\circ}(\dot{\vec{x}})$'in $T$'de bir ispatını verir.

3. $a = \ulcorner A^{\circ} \urcorner$ olsun ve $C(p)$, $\mathrm{Prf}_T(p, \bar{a})$ formülü olsun. $\mathsf{PRA}$ içinde çalışın ve $C(p)$'yi varsayın. @eq:hilp-sigma-complete gereğince $T$, $C(\dot{p})$'nin çevirisini ispatlar. $C(p) \rightarrow \Box_T A$ formülü, $\exists$ kuralı gereğince $\mathsf{PRA}$'nın bir teoremidir. Çevirisinin bir örneği ve $\operatorname{mp}$, $(\Box_T A)^{\circ}$'nin $T$'de bir ispatını verir. Dolayısıyla $\Box_T \Box_T A$.
:::

F5'te bu koşullar $\mathsf{PA}$'yı içeren teoriler için bulunur (@prop:ginc-derivability) ve ikincisi ile üçüncüsü kaynaklardan alınır. Şimdi üçü de ispatlanmıştır ve zayıf $\mathsf{PRA}$ teorisinde sağlanırlar. Sonraki kısımdaki akıl yürütmeyi sonlucu bir matematikçi kontrol edebilir.

::: pitfall pit:hilp-reflection (Bir ispatı bilmek ve ona sahip olmak)
Üçüncü koşulun karşıtı listede yoktur, $\Box_T A \rightarrow A$ da yoktur. $\mathsf{PRA}$, “$T$, $A$'yı ispatlar” önermesini ispatlıyorsa $A$'nın $T$'de bir ispatı gerçekten vardır, çünkü $\mathsf{PRA}$ yalnızca doğru cümleleri ispatlar. Ama $T$'nin içinde $\Box_T A \rightarrow A$ koşullu önermesi yeni bir iddiadır. Löb teoremi (@thm:ginc-lob) gereğince $\mathsf{PA}$ bunu yalnızca $\mathsf{PA}$'da $A$'nın kendisi ispatlanabildiğinde ispatlar.
:::

::: check chk:hilp-arithmetization

1. $\overline{\ulcorner A(x) \urcorner}$ ile $\ulcorner A(\dot{x}) \urcorner$ arasındaki fark nedir?
2. @thm:hilp-provable-completeness ispatındaki $E(y)$ tümevarım formülü ispatlardan söz eder. Neden niceleyicisi yoktur?
3. Üç koşuldan hangisi @thm:hilp-provable-completeness teoremine ihtiyaç duyar, hangisi yalnızca @lem:hilp-computes lemmasına ihtiyaç duyar?
:::

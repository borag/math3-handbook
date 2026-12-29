---
title: Homojen ve evrensel modeller
source: content/F8-model-theory/07-types-saturation/06-mtyp-homogeneous.md
source_hash: "74e3175c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doygun modellerin iki özelliği daha vardır. Onların içine kısmi elemanter dönüşümler daha büyük tanım kümelerine genişler, dolayısıyla teorilerinin daha küçük her modelinin bir kopyasını içerirler. Bu kısım, aynı tam teorinin aynı büyüklükteki iki doygun modelinin izomorf olduğunu ve doygunluğun bu iki özelliğin toplamı olduğunu ispatlar.

## Kısmi elemanter dönüşümleri genişletmek

Bölüm 1 bir kısmi elemanter dönüşümü genişletti, ama hedef yapının büyümesi gerekiyordu (@thm:mstr-extend-map). Hedef yapı yeterince doygunsa büyümesi gerekmez.

::: lemma lem:mtyp-extend-one (Bir eleman daha)
$\mathfrak{N}$ $\kappa$-doygun ve $f \colon A \to N$, $\mathfrak{M}$'den $\mathfrak{N}$'ye, $\lvert A \rvert < \kappa$ olan bir kısmi elemanter dönüşüm olsun. O zaman her $b \in M$ için, $f \cup \{(b, c)\}$ kısmi elemanter olacak biçimde bir $c \in N$ vardır.
:::

::: proof
$b \in A$ ise $c = f(b)$ alın. Aksi hâlde $p = \operatorname{tp}^{\mathfrak{M}}(b/A)$ olsun ve $f(p)$, $\varphi(x, y)$ bir $\mathcal{L}$-formülü ve $a$, $A$ içinde bir sıralı olmak üzere, $\varphi(x, a) \in p$ olan $\varphi(x, f(a))$ formüllerinin kümesi olsun. $f(p)$'nin sonlu bir parçası $p$'nin sonlu sayıda üyesinden gelir; bunların tümel evetlemesi bir $\varphi(x, a) \in p$'dir. O zaman $\mathfrak{M} \models \exists x \, \varphi(x, a)$ olur, dolayısıyla $f$ kısmi elemanter olduğundan $\mathfrak{N} \models \exists x \, \varphi(x, f(a))$ olur. Demek ki $f(p)$, $f(A)$ üzerinde bir kısmi tiptir. Tamdır, çünkü $p$ her $\varphi$ için $\varphi(x, a)$'yı ya da $\neg \varphi(x, a)$'yı içerir. $\lvert f(A) \rvert < \kappa$ olduğundan bir $c \in N$, $f(p)$'yi gerçekler. Şimdi $\psi(x, a)$, $b$ ve $A$ içindeki bir $a$ sıralısı hakkında bir formül olsun. O zaman $\mathfrak{M} \models \psi(b, a)$, ancak ve ancak $\psi(x, a) \in p$ ise, bu ancak ve ancak $\psi(x, f(a)) \in f(p)$ ise, bu da ancak ve ancak $\mathfrak{N} \models \psi(c, f(a))$ ise geçerlidir. Demek ki $f \cup \{(b, c)\}$ kısmi elemanterdir.
:::

::: lemma lem:mtyp-extend-many (Bütün bir küme)
$\mathfrak{N}$ $\kappa$-doygun, $f \colon A \to N$, $\mathfrak{M}$'den $\mathfrak{N}$'ye, $\lvert A \rvert < \kappa$ olan bir kısmi elemanter dönüşüm ve $A \subseteq B \subseteq M$, $\lvert B \rvert \leq \kappa$ olsun. O zaman $f$, bir $g \colon B \to N$ kısmi elemanter dönüşümüne genişler. $\lvert M \rvert \leq \kappa$ ise $f$, $\mathfrak{M}$'nin $\mathfrak{N}$ içine bir elemanter gömmesine genişler.
:::

::: proof
$B \setminus A$'yı, $\mu \leq \kappa$ olmak üzere $(b_\alpha)_{\alpha < \mu}$ olarak listeleyin. $\alpha \leq \mu$ üzerinde özyinelemeyle, tanım kümesi $A \cup \{b_\beta : \beta < \alpha\}$ olan ve her biri öncekileri genişleten $f_\alpha$ kısmi elemanter dönüşümlerini tanımlarız. $f_0 = f$ olsun. $\alpha < \mu$ için $f_\alpha$'nın tanım kümesinin büyüklüğü en çok $\lvert A \rvert + \lvert \alpha \rvert < \kappa$'dır, dolayısıyla @lem:mtyp-extend-one $f_{\alpha + 1}$'i verir. Bir $\alpha$ limitinde $f_\alpha$ önceki dönüşümlerin birleşimi olsun. Kısmi elemanterdir, çünkü tanım kümesinin her sonlu sıralısı önceki dönüşümlerden birinin tanım kümesi içindedir. O zaman $g = f_\mu$ olur. Tanım kümesi $M$ olan bir kısmi elemanter dönüşüm bir elemanter gömmedir.
:::

## Homojen ve evrensel modeller

::: definition def:mtyp-homogeneous (Homojen ve evrensel modeller)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı ve $\kappa$ sonsuz bir kardinal olsun.

1. $\mathfrak{M}$'den $\mathfrak{M}$'ye, $\lvert A \rvert < \kappa$ olan her $f \colon A \to M$ kısmi elemanter dönüşümü ve her $b \in M$ için, $f \cup \{(b, c)\}$ kısmi elemanter olacak biçimde bir $c \in M$ varsa $\mathfrak{M}$ *$\kappa$-homojendir*. Bu, $\lvert A \rvert < \lvert M \rvert$ olan böyle her $f$ için geçerliyse $\mathfrak{M}$ bir **homojen model**dir (homogeneous model).
2. $\lvert N \rvert \leq \lvert M \rvert$ olan her $\mathfrak{N} \equiv \mathfrak{M}$ $\mathcal{L}$-yapısının $\mathfrak{M}$ içine bir elemanter gömmesi varsa $\mathfrak{M}$ bir **evrensel model**dir (universal model).
:::

::: pitfall pit:mtyp-two-homogeneous (Homojenin iki anlamı)
Bölüm 9, sonlu üreteçli alt yapıları arasındaki her izomorfizma bir otomorfizmaya genişleyen bir yapıya ultrahomojen der. Bazı kitaplar buna homojen der. O kavram niceleyicisiz formülleri koruyan dönüşümlerden, bizimki ise bütün formülleri koruyan dönüşümlerden söz eder. Niceleyici elemenin olduğu, yalnızca bağıntı sembolleri bulunan bir dilde, sonlu tanım kümeleri için iki dönüşüm türü aynıdır. Başka teoriler için iki kavram farklı olabilir.
:::

Homojen bir modelden kendisine, tanım kümesi modelden küçük olan bir kısmi elemanter dönüşüm, uzunluğu $\lvert M \rvert$ olan bir ileri geri yöntemiyle, bir otomorfizmaya genişler.

::: proposition prop:mtyp-homogeneous-automorphism (Homojen bir modelin otomorfizmaları)
$\mathfrak{M}$ sonsuz bir homojen model ve $f \colon A \to M$, $\mathfrak{M}$'den $\mathfrak{M}$'ye, $\lvert A \rvert < \lvert M \rvert$ olan bir kısmi elemanter dönüşüm olsun. O zaman $f$, $\mathfrak{M}$'nin bir otomorfizmasına genişler.
:::

::: proof
$\lambda = \lvert M \rvert$ olsun ve $M$'yi $(m_\alpha)_{\alpha < \lambda}$ olarak listeleyin. Özyinelemeyle, $\alpha \leq \lambda$ için, her biri öncekileri genişleten ve $\operatorname{dom} f_\alpha$'sı $A$'dan ve her $\beta < \alpha$ için en çok iki elemandan daha oluşan $f_\alpha$ kısmi elemanter dönüşümlerini tanımlarız. $f_0 = f$ olsun ve limitlerde birleşim alın. $\alpha < \lambda$ olmak üzere $f_\alpha$ verildiğinde tanım kümesinin büyüklüğü $\lambda$'dan küçüktür: $\lambda = \aleph_0$ ise sonludur, aksi hâlde büyüklüğü en çok $\lvert A \rvert + \lvert \alpha \rvert + \aleph_0 < \lambda$'dır. Homojenlik $f_\alpha$'yı, tanım kümesinde $m_\alpha$ bulunan bir $h$ dönüşümüne genişletir. $h^{-1}$ tersi, $\mathfrak{M}$'den $\mathfrak{M}$'ye, tanım kümesinin büyüklüğü $\lambda$'dan küçük olan bir kısmi elemanter dönüşümdür. Homojenlik onu, tanım kümesinde $m_\alpha$ bulunan bir $k$ dönüşümüne genişletir. $f_{\alpha + 1} = k^{-1}$ olsun. $f_\alpha$'yı genişletir ve $m_\alpha$ hem tanım kümesinin hem de görüntüsünün içindedir. $f_\lambda$ dönüşümü $M$'den $M$ üzerine kısmi elemanterdir, dolayısıyla bir otomorfizmadır.
:::

::: theorem thm:mtyp-homogeneous-universal (Doygun, homojen ve evrensel demektir)
$\mathfrak{M}$, $\lvert M \rvert \geq \lvert \mathcal{L} \rvert$ olan bir $\mathcal{L}$-yapısı olsun. O zaman $\mathfrak{M}$, ancak ve ancak homojen ve evrenselse doygundur.
:::

::: proof
$\lambda = \lvert M \rvert$ olsun. $\lvert \mathcal{L} \rvert$ sonsuz olduğundan $\lambda$ sonsuzdur.

*Doygunsa homojen ve evrenseldir.* Homojenlik, $\mathfrak{N} = \mathfrak{M}$ ve $\kappa = \lambda$ ile @lem:mtyp-extend-one lemmasıdır. $\mathfrak{N} \equiv \mathfrak{M}$ ve $\lvert N \rvert \leq \lambda$ olsun. Boş dönüşüm $\mathfrak{N}$'den $\mathfrak{M}$'ye kısmi elemanterdir ve @lem:mtyp-extend-many, $A = \emptyset$, $B = N$ ve $\kappa = \lambda$ ile, $\mathfrak{N}$'nin $\mathfrak{M}$ içine bir elemanter gömmesini verir.

*Homojen ve evrenselse doygundur.* $A \subseteq M$, $\lvert A \rvert < \lambda$ ve $p \in S_1(A)$ olsun. @prop:mtyp-realize gereğince $\mathfrak{M}$'nin bir $\mathfrak{N}'$ elemanter genişlemesindeki bir $c$, $p$'yi gerçekler. $\lvert A \cup \{c\} \rvert + \lvert \mathcal{L} \rvert \leq \lambda \leq \lvert N' \rvert$ olduğundan @thm:mstr-downward, $A \cup \{c\} \subseteq N$ ve $\lvert N \rvert = \lambda$ olan bir $\mathfrak{N} \preccurlyeq \mathfrak{N}'$ verir. O zaman $\mathfrak{N} \equiv \mathfrak{N}' \equiv \mathfrak{M}$ olur, dolayısıyla evrensellik bir $g \colon \mathfrak{N} \to \mathfrak{M}$ elemanter gömmesi verir. $A$ içindeki bir $a$ sıralısı için şu geçerlidir:
$$ \mathfrak{M} \models \varphi(a) \iff \mathfrak{N}' \models \varphi(a) \iff \mathfrak{N} \models \varphi(a) \iff \mathfrak{M} \models \varphi(g(a)) . $$
Demek ki $g(A)$ üzerindeki $h \colon g(a) \mapsto a$, $\mathfrak{M}$'den $\mathfrak{M}$'ye kısmi elemanterdir ve $\lvert g(A) \rvert < \lambda$ olur. Homojenlik, $h \cup \{(g(c), d)\}$ kısmi elemanter olacak biçimde bir $d \in M$ verir. $\varphi(x, a) \in p$ olsun. O zaman $\mathfrak{N} \models \varphi(c, a)$, dolayısıyla $\mathfrak{M} \models \varphi(g(c), g(a))$, dolayısıyla $\mathfrak{M} \models \varphi(d, a)$ olur. Demek ki $d$, $p$'yi gerçekler.
:::

## Doygun modeller tektir

::: theorem thm:mtyp-saturated-unique (Doygun modellerin tekliği)
$\mathfrak{M}$ ve $\mathfrak{N}$, $\mathfrak{M} \equiv \mathfrak{N}$ ve $\lvert M \rvert = \lvert N \rvert$ olan sonsuz doygun modeller olsun. O zaman $\mathfrak{M} \cong \mathfrak{N}$ olur. Ayrıca $\mathfrak{M}$'den $\mathfrak{N}$'ye, $\lvert A \rvert < \lvert M \rvert$ olan her $f \colon A \to N$ kısmi elemanter dönüşümü bir izomorfizmaya genişler.
:::

::: proof
@prop:mtyp-homogeneous-automorphism ispatı iki yapıyla da işler. $M$'yi $(m_\alpha)_{\alpha < \lambda}$, $N$'yi $(n_\alpha)_{\alpha < \lambda}$ olarak listeleyin. $\alpha$ adımında, hedef yapı $\mathfrak{N}$ olmak üzere @lem:mtyp-extend-one ile $f_\alpha$'yı $m_\alpha$'ya genişletin. Sonra, $\mathfrak{N}$'den $\mathfrak{M}$'ye bir kısmi elemanter dönüşüm olan tersini, hedef yapı $\mathfrak{M}$ olmak üzere aynı lemmayla $n_\alpha$'ya genişletin ve yeniden tersini alın. Birleşim $M$'den $N$ üzerine bir kısmi elemanter dönüşümdür, dolayısıyla bir izomorfizmadır. Birinci kısım için, $\mathfrak{M} \equiv \mathfrak{N}$ olduğundan kısmi elemanter olan boş dönüşümle başlayın.
:::

Bu, @thm:ulpr-isomorphic-ch teoreminin nedenini açıklar. Süreklilik hipotezi altında oradaki iki ultrakuvvetin $\aleph_1$ elemanı vardır, @thm:ulpr-countable-saturation gereğince $\aleph_1$-doygundurlar ve aynı cümleleri sağlarlar. Demek ki ikisi de $\aleph_1$ büyüklüğünde doygundur ve izomorftur. @fig:mtyp-back-forth ileri geri yönteminin ilk adımlarını gösterir.

::: figure fig:mtyp-back-forth {fig=f8-mtyp-back-forth width=0.9}
İki doygun model arasında ileri geri yönteminin üç adımı. Bir ileri adım $\mathfrak{M}$'nin sıradaki elemanını alır ve $\mathfrak{N}$ içinde, onun tipinin görüntüsünü gerçekleyen bir karşılık bulur. Bir geri adım aynısını $\mathfrak{N}$'den yapar. Resim sonlu aşamaları gösterir; gerçek kurma $\lvert M \rvert$ adımdan oluşur ve limitlerde birleşim alır.
:::

## Sayılabilir homojen modeller

Sayılabilir modellerde, boş küme üzerindeki tipler homojen modelleri belirler.

::: proposition prop:mtyp-homogeneous-unique (Sayılabilir homojen modeller)
$\mathfrak{M}$ ve $\mathfrak{N}$ sayılabilir homojen modeller olsun. Her $n \geq 1$ için $a \in M^n$ sıralılarının $\operatorname{tp}(a)$ tiplerinin tam olarak $b \in N^n$ sıralılarının $\operatorname{tp}(b)$ tipleri olduğunu varsayalım. O zaman $\mathfrak{M} \cong \mathfrak{N}$ olur.
:::

::: proof
*Sonlu durum.* $m_i$'lerin hepsi farklı olmak üzere $M = \{m_1, \dots, m_k\}$ olsun. $m = (m_1, \dots, m_k)$'nin tipi $\forall y \, (y = x_1 \vee \dots \vee y = x_k)$ formülünü içerir ve $\mathfrak{N}$ içinde bir $b$ ile gerçeklenir. O zaman $N = \{b_1, \dots, b_k\}$ olur ve $m_i \mapsto b_i$, $M$'den $N$ üzerine bir kısmi elemanter dönüşümdür, dolayısıyla bir izomorfizmadır. $N$ sonluysa aynı biçimde $M$ sonludur.

*Sonsuz durum.* Sonlu sıralılar arasındaki bir $a \mapsto b$ dönüşümü, ancak ve ancak $\operatorname{tp}(a) = \operatorname{tp}(b)$ ise $\mathfrak{M}$'den $\mathfrak{N}$'ye kısmi elemanterdir. Boş dönüşüm kısmi elemanterdir: $\mathfrak{M}$ içinde doğru olan bir cümle her $\operatorname{tp}(a)$'nın içindedir ve bu tipler $\mathfrak{N}$ içinde gerçeklenir.

*İleri.* $\operatorname{tp}(a) = \operatorname{tp}(b)$ ve $c \in M$ olsun. $N$ içinde bir $(b', d')$, $\operatorname{tp}(a, c)$'yi gerçekler. O zaman $\operatorname{tp}(b') = \operatorname{tp}(a) = \operatorname{tp}(b)$ olur, dolayısıyla $b' \mapsto b$, $\mathfrak{N}$'den $\mathfrak{N}$'ye, tanım kümesi sonlu olan bir kısmi elemanter dönüşümdür. $\mathfrak{N}$ homojen olduğundan bu dönüşüm bir $d \in N$ için $d' \mapsto d$'ye genişler. O zaman $\operatorname{tp}(b, d) = \operatorname{tp}(b', d') = \operatorname{tp}(a, c)$ olur.

*Geri.* Varsayım $\mathfrak{M}$ ve $\mathfrak{N}$'ye göre simetriktir, dolayısıyla $\mathfrak{M}$'nin homojenliğiyle aynı akıl yürütme, dönüşümü, görüntüsünde $N$'nin verilen bir elemanı bulunacak biçimde genişletir.

$M$'yi ve $N$'yi listeleyin ve ileri ile geriyi sırayla, henüz ele alınmamış ilk elemana uygulayın. Sonlu dönüşümlerin birleşimi $M$'den $N$ üzerine kısmi elemanterdir, dolayısıyla bir izomorfizmadır.
:::

Varsayım yalnızca $\emptyset$ üzerindeki tipleri ister ve Bölüm 8 bunları sayar.

::: check chk:mtyp-homogeneous

1. Boş dilde her sonsuz kümenin bir homojen model olduğunu gösterin.
2. @thm:mtyp-homogeneous-universal ispatında neden büyüklüğü en çok $\lvert M \rvert$ olan bir $\mathfrak{N}$ alırız?
3. $\mathfrak{M} = (\mathbb{Q}, <)$ ve $f \colon \{0, 1\} \to \mathbb{Q}$, $f(0) = 5$ ve $f(1) = 7$ olsun. $f$ kısmi elemanter midir? Onu $\frac{1}{2}$'ye ve $3$'e genişletin.
:::

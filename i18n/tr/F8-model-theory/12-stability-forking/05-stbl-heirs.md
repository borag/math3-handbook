---
title: "Mirasçılar ve komirasçılar"
source: content/F8-model-theory/12-stability-forking/05-stbl-heirs.md
source_hash: "dc62bda7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p$, bir $\mathfrak{M}$ modeli üzerinde bir tip olsun ve $B$ daha büyük bir küme olsun. $p$ tipinin $B$ üzerinde bir tam tipe en az bir genişlemesi, sık sık da birçok genişlemesi vardır. Yeni hiçbir şey eklemeyen bir genişleme var mıdır? Bu kısım iki cevap verir ve bunların kararlı bir teoride aynı olduğunu gösterir.

Bundan sonra $T$'nin $\mathbb{U}$ büyük modelinde çalışırız (@def:mtyp-big-model). Bütün sıralılar ve bütün küçük kümeler $\mathbb{U}$ içindedir ve bir $\mathfrak{M}$ modeli $\mathbb{U}$'nun küçük bir elemanter alt yapısıdır. İki sıralının küçük bir $A$ kümesi üzerindeki tipleri, ancak ve ancak $\mathbb{U}$'nun $A$'nın her elemanını sabit bırakan bir otomorfizması birini öbürüne götürüyorsa aynıdır (@thm:mtyp-automorphisms). $\mathbb{U} \models \varphi(a)$ yerine $\models \varphi(a)$ yazarız; $b$'nin bileşenleriyle birlikte $M$ kümesi için de $Mb$ yazarız.

::: definition def:stbl-heir (Mirasçılar ve komirasçılar)
$\mathfrak{M}$ bir model, $M \subseteq B$, $p \in S_n(M)$ ve $p \subseteq q$ olmak üzere $q \in S_n(B)$ olsun.

1. Her $\varphi(x, y)$ $\mathcal{L}(M)$-formülü ve $B$ içinde $\varphi(x, b) \in q$ olan her $b$ sıralısı için, $M$ içinde $\varphi(x, b') \in p$ olan bir $b'$ sıralısı varsa, $q$ tipine $p$'nin bir **mirasçı**sı (heir) denir.
2. $q$ içindeki her formülün $M$ içinde bir çözümü varsa, $q$ tipine $p$'nin bir **komirasçı**sı (coheir) denir.
:::

Bir mirasçıda yeni türden bir formül yoktur. $x$ ve yeni bir $b$ sıralısı hakkında bir şey söylüyorsa, $p$ aynı şeyi $x$ ve eski bir sıralı hakkında zaten söyler. Bir komirasçı $M$'ye yakındır. Söylediği her şey, $M$'nin bir sıralısı için doğrudur. Bu iki düşünce birbirinin ayna görüntüsüdür.

::: lemma lem:stbl-duality (Mirasçılar ve komirasçılar dualdir)
$a$ ve $b$ sıralılar ve $\mathfrak{M}$ bir model olsun. O zaman $\operatorname{tp}(a / Mb)$, ancak ve ancak $\operatorname{tp}(b / Ma)$, $\operatorname{tp}(b / M)$'nin bir komirasçısıysa $\operatorname{tp}(a / M)$'nin bir mirasçısıdır.
:::

::: proof
Birinci ifade şunu söyler: $\models \varphi(a, b)$ olan her $\varphi(x, y)$ $\mathcal{L}(M)$-formülü için $M$ içinde $\models \varphi(a, b')$ olan bir $b'$ sıralısı vardır. İkinci ifade, $b$ için doğru olan her $\varphi(a, y)$ formülünün $M$ içinde bir çözümü olduğunu söyler. Bu aynı şeydir.
:::

::: example ex:stbl-heir-order (Yoğun bir sıralamada ikisi farklıdır)
$\mathfrak{M} = (\mathbb{Q}, <)$ olsun ve $p$, bütün rasyonel sayılardan büyük bir elemanın tipi olsun. $b$ böyle bir eleman ve $B = \mathbb{Q} \cup \{b\}$ olsun. @prop:mtyp-cuts gereğince $p$ tipinin $B$'ye üç genişlemesi vardır: $x = b$ ya da $x > b$ ya da $x$ bütün rasyonel sayılardan büyük olmak üzere $x < b$.

$x > b$ olan genişleme bir mirasçıdır. $\varphi(x, b)$ formülleri, yeterince büyük bütün $x$'ler için geçerli olanlardır. Bu, $b$ üzerinde $p$ tipine ait bir koşuldur, dolayısıyla bir $b' \in \mathbb{Q}$ da onu sağlar. Bir komirasçı değildir, çünkü $x > b$'nin $\mathbb{Q}$ içinde çözümü yoktur.

$x < b$ olan genişleme bir komirasçıdır. @prop:mtyp-cuts ve kompaktlık gereğince, içindeki bir formül, bir $c$ rasyonel sayısı için $c < x < b$ olan bütün $x$'ler için doğrudur. Demek ki rasyonel bir çözümü vardır. Bir mirasçı değildir: $x < b$'yi içerir, ama $p$ hiçbir $b'$ rasyonel sayısı için $x < b'$'yü içermez. Üçüncü genişleme $x = b$ ikisi de değildir. @fig:stbl-heir doğruyu gösterir.
:::

::: figure fig:stbl-heir {fig=f8-stbl-heir width=0.85}
$\mathbb{Q}$'nun üstündeki bir elemanın tipi ve onu gerçekleyen yeni bir $b$ elemanı. Mirasçı $x$'i $b$'nin sağına, komirasçı $b$'nin soluna ve yine $\mathbb{Q}$'nun üstüne koyar. Resimdeki uzaklıkların bir anlamı yoktur.
:::

Komirasçılar her teoride vardır. Tanımlanabilir tiplerin mirasçıları için bir formül vardır.

::: lemma lem:stbl-definable-heir (Komirasçılar vardır ve tanımlanabilir bir tipin tek mirasçısı vardır)
$\mathfrak{M}$ bir model, $p \in S_n(M)$ ve $M \subseteq B$ olsun.

1. $p$ tipinin $B$ üzerinde bir komirasçısı vardır.
2. $p$ tanımlanabilirse $B$ üzerinde tam olarak bir mirasçısı vardır. Bu mirasçı, $\varphi$ bir $\mathcal{L}$-formülü ve $b$, $B$ içinde olmak üzere, $\models d_p \varphi(b)$ olan $\varphi(x, b)$ formüllerinden oluşur.
:::

::: proof
1. $\Sigma$, $p$'den ve $\psi$, $M$ içinde çözümü olmayan bir $\mathcal{L}(B)$-formülü olmak üzere bütün $\neg \psi$'lerden oluşsun. $\Sigma$'nın sonlu bir parçası, tümel evetlemelerinin $\mathfrak{M}$ modelinde bir $m$ çözümü olan $p$ formüllerinden ve bazı $\neg \psi_i$'lerden oluşur. $m$ sıralısı bunları da sağlar. Demek ki $\Sigma$ bir $q \in S_n(B)$'nin içindedir. $q$ içindeki bir $\psi$ formülünün $M$ içinde çözümü olmasaydı $\neg \psi$, $q$ içinde olurdu. Demek ki $q$ bir komirasçıdır.

2. $q$ bu formüllerin kümesi olsun.

*$q$ kümesi bir tiptir.* $\varphi_1(x, b), \dots, \varphi_k(x, b)$, $q$ içinde olsun. Hepsi için tek bir $b$ sıralısı kullanabiliriz. $\models d_p \varphi_1(m) \wedge \dots \wedge d_p \varphi_k(m)$ olan $M$ içindeki bütün $m$'ler için $\varphi_i(x, m)$ formülleri $p$ içindedir, dolayısıyla ortak bir çözümleri vardır. Demek ki
$$ \forall y \, \Big( \bigwedge_{i \leq k} d_p \varphi_i(y) \to \exists x \bigwedge_{i \leq k} \varphi_i(x, y) \Big) $$
cümlesi $\mathfrak{M}$ içinde ve $\mathbb{U}$ içinde doğrudur. Demek ki $\varphi_i(x, b)$'lerin ortak bir çözümü vardır. Aynı biçimde $\mathfrak{M}$, $\forall y \, (d_p \varphi(y) \vee d_p (\neg \varphi)(y))$'yi sağlar. Demek ki $q$, her $\varphi$ ve $b$ için $\varphi(x, b)$ ya da $\neg \varphi(x, b)$'yi içerir. $B$ üzerinde bir tam tiptir ve $p$'yi içerir.

*Bir mirasçıdır.* $\varphi(x, y)$ bir $\mathcal{L}(M)$-formülü olsun. Onu, bir $\varphi_0$ $\mathcal{L}$-formülü ve $M$ içinde bir $m$ ile $\varphi_0(x, y, m)$ olarak yazarız. $\varphi_0(x, b, m) \in q$ ise $\models d_p \varphi_0(b, m)$ olur. Demek ki $\exists y \, d_p \varphi_0(y, m)$, $\mathbb{U}$ içinde ve $\mathfrak{M}$ içinde doğrudur. Bu, $M$ içinde $\varphi_0(x, b', m) \in p$ olan bir $b'$ verir.

*Tek mirasçıdır.* $q'$, $p$'nin bir mirasçısı ve $\varphi(x, b) \in q'$ olsun. $d_p \varphi(b)$ yanlış olsaydı $\varphi(x, b) \wedge \neg d_p \varphi(b)$ formülü $q'$ içinde olurdu. O zaman $M$ içindeki bir $b'$ için $\varphi(x, b') \wedge \neg d_p \varphi(b')$ formülü $p$ içinde olurdu. Bu, $d_p \varphi$'nin tanımıyla çelişir. Demek ki $q' \subseteq q$'dur ve bu özelliği olan iki tam tip eşittir.
:::

## Tanımların simetrisi

$p(x)$ ve $q(y)$ aynı model üzerinde iki tip olsun. $d_p \varphi(y)$ tanımı $y$ ile ilgili bir sorudur ve onu $q$ cevaplar. $d_q \varphi^*(x)$ tanımı $x$ ile ilgili bir sorudur ve onu $p$ cevaplar. Bir sonraki lemma iki cevabın aynı olduğunu söyler. İspatı, modelin içinde elle bir merdiven kurar.

::: lemma lem:stbl-harrington (Harrington lemması)
$\varphi(x, y)$ kararlı bir formül, $\mathfrak{M}$ bir model olsun ve $p(x)$ ile $q(y)$, $M$ üzerinde tam tipler olsun. $\delta(y)$ ve $\varepsilon(x)$ öyle $\mathcal{L}(M)$-formülleri olsun ki $M$ içindeki bütün $a$ ve $b$ sıralıları için
$$ \varphi(x, b) \in p \iff \models \delta(b), \qquad \varphi(a, y) \in q \iff \models \varepsilon(a) . $$
O zaman $\delta(y) \in q$ ancak ve ancak $\varepsilon(x) \in p$ ise geçerlidir.
:::

::: proof
$\delta \in q$ ve $\varepsilon \notin p$ olduğunu varsayalım. $M$ içinde $b_0, a_0, b_1, a_1, \dots$ sıralılarını bu sırayla seçeriz.

$i < n$ için $a_i, b_i$, $\models \neg \varepsilon(a_i)$ ve $\models \delta(b_i)$ olacak biçimde verilmiş olsun. O zaman her $i < n$ için $\neg \varphi(a_i, y) \in q$'dur, ayrıca $\delta(y) \in q$'dur. Bu sonlu sayıda formülün $M$ içinde ortak bir $b_n$ çözümü vardır. Demek ki
$$ \models \delta(b_n) \quad \text{ve} \quad \models \neg \varphi(a_i, b_n) \text{ şunlar için: } i < n . $$
Şimdi her $j \leq n$ için $\varphi(x, b_j) \in p$'dir, ayrıca $\neg \varepsilon(x) \in p$'dir. $M$ içindeki $a_n$ ortak bir çözüm olsun. Demek ki
$$ \models \neg \varepsilon(a_n) \quad \text{ve} \quad \models \varphi(a_n, b_j) \text{ şunlar için: } j \leq n . $$
Sonunda $\varphi(a_i, b_j)$, $i < j$ ise yanlış, $j \leq i$ ise doğrudur. Demek ki $a_i, b_i$'ler $\neg \varphi$ için sonsuz bir merdiven oluşturur. @prop:stbl-boolean önermesinin 2. maddesi gereğince $\varphi$ kararlı değildir; bu bir çelişkidir.

$\delta \notin q$ ve $\varepsilon \in p$ ise aynı akıl yürütmeyi $\neg \varphi$ kararlı formülü için $\neg \delta$ ve $\neg \varepsilon$ tanımlarıyla kullanın.
:::

::: theorem thm:stbl-unique-heir (Mirasçı, komirasçıdır)
$T$ kararlı, $\mathfrak{M}$ bir model, $p \in S_n(M)$ ve $M \subseteq B$ olsun. O zaman $p$'nin $B$ üzerinde tam olarak bir mirasçısı ve $B$ üzerinde tam olarak bir komirasçısı vardır ve bu ikisi aynı tiptir. Bu tip, $b$, $B$ içinde ve $\models d_p \varphi(b)$ olmak üzere $\varphi(x, b)$ formüllerinden oluşur.
:::

::: proof
$p$ tipi @thm:stbl-stable-theories gereğince tanımlanabilirdir, dolayısıyla tam olarak bir $q$ mirasçısı vardır ve $q$ verilen biçimdedir. @lem:stbl-definable-heir lemmasının 1. maddesi gereğince $p$ tipinin bir komirasçısı vardır. $q'$, $p$'nin $B$ üzerindeki herhangi bir komirasçısı olsun ve $a$, $q'$'yü gerçeklesin. $\varphi$ bir $\mathcal{L}$-formülü olmak üzere $\varphi(x, b) \in q'$ olsun. $\models d_p \varphi(b)$ olduğunu gösteririz.

$r = \operatorname{tp}(b / M)$ olsun. $\operatorname{tp}(a / Mb)$, $p$'nin bir komirasçısı olduğundan $\operatorname{tp}(b / Ma)$ tipi $r$'nin bir mirasçısıdır (@lem:stbl-duality). Bu tip $\varphi(a, y)$'yi içerir. Demek ki, $r$ tipi ve $\varphi^*$ karşıt formülü için @lem:stbl-definable-heir lemmasının 2. maddesi gereğince, $\models d_r \varphi^*(a)$ olur. Bu, $d_r \varphi^* \in p$ demektir. Şimdi @lem:stbl-harrington lemmasını $p$ ve $r$'ye uygulayın. Bu, $d_p \varphi \in r$ verir, dolayısıyla $\models d_p \varphi(b)$ olur.

Demek ki $q' \subseteq q$'dur ve ikisi de tam olduğundan $q' = q$'dur.
:::

Demek ki kararlı bir teoride, bir model üzerindeki bir tipin, daha büyük her kümeye yeni hiçbir şey eklemeyen tek bir genişlemesi vardır. Bu özellik kararlı teorileri de belirler: mirasçılar ile komirasçıların aynı olduğu bir teori kararlıdır [@casanovas2007, Sonuç 7.15]. Bu karşıtı kullanmayız.

::: pitfall pit:stbl-heir-model
Teorem bir model üzerindeki tiplerden söz eder. Başka kümeler üzerinde geçerli olmayabilir. $E$, ikisi de sonsuz olan iki sınıflı bir denklik bağıntısı olsun. Bütün elemanların $\emptyset$ üzerindeki tipi aynıdır. Bir model üzerinde, her sınıf için bir tane olmak üzere, yeni elemanların iki tipi vardır. Bir otomorfizma bunların yerlerini değiştirir, dolayısıyla hiçbiri öbüründen daha iyi değildir. Başka kümeler üzerinde neyin doğru olduğunu Kısım 12.7 söyler.
:::

::: check chk:stbl-heirs

1. $\mathfrak{M}$ boş dilde sonsuz bir küme, $p$ yeni bir elemanın tipi ve $b \notin M$ olsun. $p$'nin $Mb$ üzerindeki mirasçısını bulun ve bunun bir komirasçı olduğunu kontrol edin.
2. @thm:stbl-unique-heir teoreminin ispatında hangi adım, yalnızca $p$'nin tanımlanabilir olmasını değil, $\varphi$'nin kararlı olmasını kullanır?
3. $\mathfrak{M} \preccurlyeq \mathfrak{N}$ modeller, $N \subseteq B$ olsun; $q \in S_n(N)$, $p \in S_n(M)$'nin bir mirasçısı ve $q' \in S_n(B)$, $q$'nun bir mirasçısı olsun. $q'$'nün $p$'nin bir mirasçısı olduğunu gösterin.
:::

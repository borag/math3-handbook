---
title: "Elemanlar için ne korunur"
source: content/T2-algebraic-number-theory/03-ideal-factorization/06-idfn-elements.md
source_hash: "cfa5dd1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi ideallerden sayılara geri dönüyoruz. $K$'nin bir $\alpha$ tam sayısının iki ayrılışı ne kadar farklı olabilir? $(\alpha)$ idealinin asallara tek bir ayrılışı vardır ve asalların nasıl birleşip sayı oluşturduğunu sınıf grubu belirler.

## Ayrılışlar gruplamalardır

Sıfırdan farklı olan ve birim olmayan her $\alpha \in \mathcal{O}_K$, [[irreducible-element|indirgenemez elemanların]] bir çarpımıdır. $\alpha$ indirgenemez değilse, $\lvert\operatorname{N}(\beta)\rvert$ ve $\lvert\operatorname{N}(\gamma)\rvert$, $\lvert\operatorname{N}(\alpha)\rvert$'dan küçük ve $1$'den büyük olmak üzere $\alpha = \beta\gamma$'dır ve norm üzerinde tümevarım ispatı bitirir. Şöyle olsun:
$$ (\alpha) = \mathfrak{p}_1\mathfrak{p}_2 \cdots \mathfrak{p}_r . $$ {#eq:idfn-element}
$\alpha$'nın bir böleni, $\mathfrak{p}_i$'lerden bazılarının bir çarpımını üretir. Demek ki $\alpha$'nın bir ayrılışı, $\mathfrak{p}_1, \dots, \mathfrak{p}_r$'yi, çarpımı esas olan gruplara, bir grubun daha küçük hiçbir parçasının çarpımı esas olmayacak biçimde ayırmanın bir yoludur. Bunun üç sonucu vardır.

- $\alpha$ ancak ve ancak $r \geq 1$ ise ve $\mathfrak{p}_i$'lerin en az birini içeren ama hepsini içermeyen hiçbir çarpım esas değilse indirgenemezdir.
- $\alpha$'nın, birim çarpanları ve sıra farkıyla, indirgenemez elemanlara yalnızca sonlu sayıda ayrılışı vardır.
- $\alpha$ ancak ve ancak $(\alpha)$ bir asal ideal ise, yani $r = 1$ ise bir asal elemandır.

A7, @prop:dede-class-trivial gereğince $\mathcal{O}_K$ ancak ve ancak her ideal esas ise, yani $\operatorname{Cl}(K)$ aşikâr ise bir [[unique-factorization-domain|tek türlü çarpanlama bölgesidir]].

::: example ex:idfn-no-gcd (En büyük ortak bölen yok)
$\mathbb{Z}[\sqrt{-5}]$ içinde $6$ ve $2\alpha = 2 + 2\sqrt{-5}$ sayılarının $2$ ve $\alpha = 1 + \sqrt{-5}$ ortak bölenleri vardır. Bir en büyük ortak bölen ikisine de bölünürdü, dolayısıyla normu $\operatorname{N}(2) = 4$'ün ve $\operatorname{N}(\alpha) = 6$'nın bir katı olurdu. Normu $\operatorname{N}(6) = 36$'yı ve $\operatorname{N}(2\alpha) = 24$'ü de bölerdi. Demek ki norm $12$ olurdu, ama $a^2 + 5b^2 = 12$'nin çözümü yoktur. İdeallerin en büyük ortak böleni vardır: normu $12$ olan $(6, 2\alpha) = \mathfrak{p}_2(\alpha) = \mathfrak{p}_2^2\mathfrak{p}_3$.
:::

## İki sınıf: uzunluk korunur

::: definition def:idfn-half-factorial (Yarı faktöriyel bölge)
İki özelliği olan bir tamlık bölgesine **yarı faktöriyel bölge** (half-factorial domain) denir. Sıfırdan farklı olan ve birim olmayan her eleman indirgenemez elemanların bir çarpımıdır. Bir elemanın böyle herhangi iki ayrılışındaki çarpanların sayısı aynıdır.
:::

::: lean def:idfn-half-factorial
:::

Birimler çarpan olarak sayılmaz. Her tek türlü çarpanlama bölgesi yarı faktöriyeldir. Çarpanların sayısı, ayrılışın uzunluğudur.

::: theorem thm:idfn-carlitz (En çok iki sınıf) {lean="none: the theorem of Carlitz needs a full count of the irreducible factors through the class group, which Mathlib does not have"}
$\operatorname{Cl}(K)$'nin en çok iki elemanı varsa $\mathcal{O}_K$ bir yarı faktöriyel bölgedir. Sınıf grubunun mertebesi $2$ ise ve @eq:idfn-element ayrılışında, üsleriyle birlikte sayıldığında, $a$ tane esas ve $b$ tane esas olmayan asal varsa, $\alpha$'nın her ayrılışının uzunluğu $a + b/2$'dir.
:::

::: proof
$\operatorname{Cl}(K)$ aşikâr ise $\mathcal{O}_K$ bir tek türlü çarpanlama bölgesidir. $\operatorname{Cl}(K)$'nin mertebesi $2$ olsun. O zaman esas olmayan iki asalın her çarpımı esastır.

$\pi$ indirgenemez olsun ve $(\pi)$, $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ asallarının çarpımı olsun. Burada $r \geq 1$'dir. Bunlardan biri esas, diyelim ki $\mathfrak{p}_i = (\gamma)$ ise, $\gamma$, $\pi$'yi böler ve bir birim değildir. Demek ki $(\pi) = (\gamma)$ ve $r = 1$ olur. Hiçbiri esas değilse $r \geq 2$'dir, çünkü $(\pi)$ esastır. $\mathfrak{p}_1\mathfrak{p}_2$ çarpımı esastır, dolayısıyla $r = 2$ olur. Demek ki $(\pi)$ ya esas bir asal ya da esas olmayan iki asalın bir çarpımıdır.

Şimdi indirgenemez $\pi_i$'lerle $\alpha = \pi_1 \cdots \pi_k$ olsun. @eq:idfn-element içindeki her esas asal tek bir $\pi_i$ çarpanını kullanır, esas olmayanlar ise çiftler hâlinde kullanılır. Demek ki $k = a + b/2$ olur ve bu sayı yalnızca $\alpha$'ya bağlıdır.
:::

@fig:idfn-lengths, $\mathbb{Z}[\sqrt{-5}]$ içinde $6$'nın ve $21$'in ayrılışlarını çizer.

::: figure fig:idfn-lengths {fig=t2-idfn-lengths width=0.9}
Solda: $\mathbb{Z}[\sqrt{-5}]$ içinde $(6)$'nın dört asal çarpanı. Sağda: $(21)$'in dört asal çarpanı; burada $\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$'tir. Buradaki asalların hiçbiri esas değildir ve her ayrıt, uçlarının çarpımının üreteci olan bir indirgenemez sayıdır. Bir ayrılış, birlikte dört çarpanın hepsine değen, aynı çizgi biçimiyle çizilmiş bir ayrıt çiftidir. Bütün ayrılışların uzunluğu $2$'dir.
:::

Sağ taraf şu üç ayrılışı gösterir:
$$ 21 = 3 \cdot 7 = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) = (4 + \sqrt{-5})(4 - \sqrt{-5}) . $$ {#eq:idfn-21}
$\mathbb{Z}[\sqrt{-26}]$ içinde $27$ sayısının, uzunlukları $3$ ve $2$ olan ayrılışları vardır. Demek ki teorem, $\mathbb{Q}(\sqrt{-26})$'nın ikiden çok sınıfı olduğunu bir kez daha gösterir.

Teoremin karşıtı da doğrudur. Carlitz 1960'ta, $\mathcal{O}_K$'nin ancak ve ancak $\operatorname{Cl}(K)$'nin en çok iki elemanı varsa yarı faktöriyel olduğunu ispatladı [@carlitz1960]. @exr:idfn-carlitz-converse bunu iki olgudan ispatlar: Bölüm 6'nın gösterdiği gibi $\operatorname{Cl}(K)$ grubu sonludur ve her sınıf $K$'nin bir asalını içerir. İkinci olgu her sayı cismi için geçerlidir, ama onu burada ispatlamıyoruz.

## Modüller bir ideal farkıyla korunur

Sonlu üreteçli, burulmasız bir değişmeli grup serbesttir. $\mathcal{O}_K$ üzerinde bu, bir ideal farkıyla doğrudur. $M \neq 0$, sonlu üreteçli, burulmasız bir $\mathcal{O}_K$-modülü olsun. A7, @prop:dede-torsion-free gereğince projektiftir. A6, @thm:proj-steinitz teoreminin ifade ettiği ve A7, @thm:dede-steinitz teoreminin ispatladığı Steinitz teoremi gereğince
$$ M \cong \mathcal{O}_K^{r-1} \oplus \mathfrak{a} $$ {#eq:idfn-steinitz}
olan bir $r \geq 1$ ve sıfırdan farklı bir $\mathfrak{a}$ ideali vardır. $r$ sayısını ve $[\mathfrak{a}]$ sınıfını $M$ belirler ve bunlar da $M$'yi izomorfizma farkıyla belirler. Demek ki $M$ ancak ve ancak $[\mathfrak{a}] = 1$ ise serbesttir ve böyle modüllerin hepsi ancak ve ancak $\operatorname{Cl}(K)$ aşikâr ise serbesttir.

::: example ex:idfn-modules (Daha büyük bir cismin tam sayıları)
$K \subseteq L$ sayı cisimleri ve $r = [L : K]$ olsun. $\mathcal{O}_L$ halkası sonlu üreteçli, burulmasız bir $\mathcal{O}_K$-modülüdür, dolayısıyla $\mathcal{O}_L \cong \mathcal{O}_K^{r-1} \oplus \mathfrak{a}$ olur. $\mathcal{O}_K$'nin her ideali esas ise, $\mathbb{Z}$ üzerinde olduğu gibi, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanı vardır. Genel olarak bunu $[\mathfrak{a}]$ sınıfı belirler.

Bir toplam, parçaları serbest olmadığında da serbest olabilir. Steinitz teoreminin birinci maddesi gereğince, $\mathfrak{p}_2$ esas olmadığı hâlde, $\mathbb{Z}[\sqrt{-5}]$ içinde $\mathfrak{p}_2 \oplus \mathfrak{p}_2 \cong \mathcal{O}_K \oplus \mathfrak{p}_2^2 = \mathcal{O}_K \oplus (2) \cong \mathcal{O}_K^2$ olur.
:::

::: check chk:idfn-elements
1. $30$'un $\mathbb{Z}[\sqrt{-5}]$ içinde indirgenemez elemanlara her ayrılışının uzunluğu kaçtır?
2. $2$, $\mathbb{Z}[\sqrt{-26}]$'nın bir asal elemanı mıdır? İndirgenemez midir?
3. $\mathbb{Z}[\sqrt{-5}]$-modülleri olan $\mathfrak{p}_2 \oplus \mathfrak{p}_3$ ve $\mathbb{Z}[\sqrt{-5}] \oplus \mathfrak{p}_2$'den hangileri serbesttir?
:::

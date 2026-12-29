---
title: "Otomorfizma grupları ve ultrahomojen çizgelerin sınıflandırılması"
source: content/F8-model-theory/09-fraisse-limits/08-frai-automorphisms.md
source_hash: "5803d3c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ultrahomojen bir yapının çok sayıda otomorfizması vardır: sonlu alt yapılar arasındaki her izomorfizma bir otomorfizmaya genişler. Bu kısım bir limitin otomorfizma grubuna, sayılabilir bütün ultrahomojen çizgelerin listesine ve limitleri dinamikle birleştiren bir teoreme bakar.

## Yörüngeler

$\mathfrak{M}$ bir yapı olsun. $\operatorname{Aut}(\mathfrak{M})$ grubu $M$'nin sıralı $n$-lileri üzerinde etki eder ve bu etkinin bir yörüngesi, bir $a$ sıralısı için $\{g(a) : g \in \operatorname{Aut}(\mathfrak{M})\}$ kümesidir. Bir $a = (a_1, \dots, a_n)$ sıralısının *niceleyicisiz tipi*, $\mathfrak{M} \models \varphi(a)$ olan niceleyicisiz $\varphi(x_1, \dots, x_n)$ formüllerinin kümesidir.

::: proposition prop:frai-orbits (Bir limitin yörüngeleri)
$\mathfrak{M}$, bir bağıntı dilinde ultrahomojen olsun. $M$'nin $a$ ve $b$ sıralı $n$-lileri, ancak ve ancak niceleyicisiz tipleri aynıysa $\operatorname{Aut}(\mathfrak{M})$'nin aynı yörüngesindedir. Dil sonluysa her $n$ için $M^n$ üzerinde sonlu sayıda yörünge vardır.
:::

::: proof
Bir otomorfizma bütün formülleri korur, dolayısıyla aynı yörüngedeki sıralıların tipi aynıdır. Tersine, $a$ ile $b$'nin niceleyicisiz tipi aynı olsun. O zaman ancak ve ancak $b_i = b_j$ ise $a_i = a_j$ olur, dolayısıyla $a_i \mapsto b_i$, sonlu $\{a_1, \dots, a_n\}$ ve $\{b_1, \dots, b_n\}$ kümeleri arasında iyi tanımlı, birebir örten bir dönüşümdür. Her atomik formülü korur, dolayısıyla bu kümeler üzerindeki alt yapılar arasında bir izomorfizmadır. Ultrahomojenlik onu $g(a) = b$ olan bir $g$ otomorfizmasına genişletir.

Niceleyicisiz bir tipi, içerdiği $x_1, \dots, x_n$ değişkenli atomik formüller belirler. Sonlu bir bağıntı dilinde bu değişkenlerle sonlu sayıda atomik formül vardır, dolayısıyla sonlu sayıda tip ve sonlu sayıda yörünge vardır.
:::

Sonlu bir bağıntı dilinde sonsuz bir $\mathfrak{M}$ Fraïssé limiti için, Ryll-Nardzewski teoremi (@thm:omty-ryll-nardzewski) şimdi $\mathfrak{M}$'nin teorisinin $\aleph_0$-kategorik olduğunun ikinci bir ispatını verir. $\mathfrak{R}$ için, farklı köşelerden oluşan ikililer üzerinde iki yörünge vardır: ayrıtlar ve ayrıt olmayan çiftler; her biri iki sırasıyla birlikte alınır.

Bazı limitlerde otomorfizmaları açıkça yazabiliriz.

::: proposition prop:frai-extend-automorphism (Rasyonel sayıların otomorfizmaları)
$k \geq 1$ olmak üzere $a_1 < \cdots < a_k$ ve $b_1 < \cdots < b_k$ rasyonel sayılar olsun. $g \colon \mathbb{Q} \to \mathbb{Q}$'yu şöyle tanımlayın: $x \leq a_1$ için $g(x) = x + (b_1 - a_1)$, $x \geq a_k$ için $g(x) = x + (b_k - a_k)$ ve arada
$$ g(x) = b_i + \frac{b_{i+1} - b_i}{a_{i+1} - a_i} \, (x - a_i) \quad \text{şunlar için: } a_i \leq x \leq a_{i+1} . $$
O zaman $g$, $(\mathbb{Q}, <)$'nun her $i$ için $g(a_i) = b_i$ olan bir otomorfizmasıdır.
:::

::: proof
Her $a_i$'de, geçerli olan formüller $b_i$ değerini verir, dolayısıyla $g$ iyi tanımlıdır. $g$ her parçada, rasyonel bir $\lambda > 0$ ve rasyonel bir $\beta$ ile $x \mapsto \lambda x + \beta$'dır. Böyle bir dönüşüm kesin artandır ve rasyonel sayıları rasyonel sayılara gönderir; tersi olan $y \mapsto (y - \beta)/\lambda$ aynı biçimdedir. $g$'nin parçaları, $\mathbb{Q}$ ile kesişimleri alınmak üzere, $(-\infty, a_1]$, $[a_i, a_{i+1}]$ ve $[a_k, \infty)$'u sırasıyla $(-\infty, b_1]$, $[b_i, b_{i+1}]$ ve $[b_k, \infty)$ üzerine götürür. Bu kümeler $\mathbb{Q}$'yu örter ve yalnızca uç noktalarda kesişir. Demek ki $g$, $\mathbb{Q}$'dan kendisine kesin artan, birebir örten bir dönüşümdür.
:::

Bu, $(\mathbb{Q}, <)$'nun ultrahomojen olduğunun, ileri geri yöntemi kullanmayan ikinci bir ispatıdır. $\mathfrak{R}$ için ispatımız genişletme özelliğinden geçer.

## Ultrahomojen çizgeler

Hangi sayılabilir çizgeler ultrahomojendir? Bazılarını şimdiden biliyoruz. @thm:frai-random-graph gereğince $\mathfrak{R}$ çizgesi bunlardan biridir. @prop:frai-henson gereğince, $n \geq 3$ için $\mathfrak{H}_n$ Henson çizgeleri limittir, dolayısıyla ultrahomojendir. $m$ ve $r$ pozitif tam sayılar ya da $\aleph_0$ olmak üzere $m K_r$, her birinin $r$ köşesi olan $m$ tam çizgenin ayrık birleşimi olsun. $m K_r$'nin sonlu üretilmiş alt çizgeleri arasındaki bir izomorfizma “aynı tam parçadadır” bağıntısını korur ve bir otomorfizmaya genişler. Kesiştiği her parçayı, verilen dönüşümü genişleten birebir örten bir dönüşümle, görüntülerin parçası üzerine götürün. Sonra öbür parçaları birbirinin üzerine götürün; bunlardan iki yanda eşit sayıda vardır. Ultrahomojen bir çizgenin tümleyeni ultrahomojendir, çünkü sonlu alt yapıları arasındaki izomorfizmalar aynıdır.

::: theorem thm:frai-lachlan-woodrow (Sayılabilir ultrahomojen çizgeler)
Her sayılabilir sonsuz ultrahomojen çizge şu çizgelerden birine izomorftur: $\mathfrak{R}$ rastgele çizgesi; $n \geq 3$ olan bir $\mathfrak{H}_n$ Henson çizgesi; $m$'si ya da $r$'si $\aleph_0$'a eşit olan bir $m K_r$ çizgesi; bunlardan birinin tümleyeni.
:::

Bu teoremi ispatlamayız; [@lachlanwoodrow1980] makalesine bakın. @thm:frai-fraisse gereğince ultrahomojen sayılabilir bir çizge yaşının limitidir, dolayısıyla soru yaşlar hakkındadır. Lachlan ve Woodrow'un ana sonucu, sayılabilir sonsuz iki ultrahomojen çizgeyi karşılaştırır. İkisinin içine aynı tam çizgeler, aynı ayrıtsız çizgeler ve ek iki küçük çizgeden aynıları gömülüyorsa bu çizgeler izomorftur. Sonlu ultrahomojen çizgeler; $m$ ve $r$ sonlu olmak üzere $m K_r$ çizgeleri, bunların tümleyenleri, $5$ köşeli döngü ve $3 \times 3$ karelik bir tahtada kalenin hamlelerinin çizgesidir [@hubicka2019]. Bu son çizgede iki kare aynı satırda ya da aynı sütundaysa bağlıdır. Yönlü çizgeler için liste daha uzundur: Cherlin sayılabilir bütün ultrahomojen yönlü çizgeleri buldu [@cherlin1998]; bölümün sonundaki bir alıştırma bunlardan $2^{\aleph_0}$ tane olduğunu gösterir.

## Topoloji ve Ramsey özelliği

$\mathfrak{M}$ sayılabilir olsun. $\operatorname{Aut}(\mathfrak{M})$ üzerinde noktasal yakınsaklık topolojisini kullanırız. $g \in \operatorname{Aut}(\mathfrak{M})$ ve sonlu bir $F \subseteq M$ kümesi için, $F$ üzerinde $g$ ile uyuşan otomorfizmaların kümesi temel bir açık kümedir. Bu topolojiyle bileşke ve ters alma süreklidir. Bir $G$ topolojik grubunun bir *akış*ı, $G$'nin boş olmayan kompakt bir Hausdorff uzayı üzerinde sürekli bir etkisidir. $G$ grubunun her akışının sabit bir noktası, yani $G$'nin her elemanının kendisine gönderdiği bir nokta varsa $G$ *aşırı amenabl*dır.

$\mathcal{K}$, izomorfizma altında kapalı, sonlu yapılardan oluşan bir sınıf olsun. $\mathcal{K}$ içindeki $\mathfrak{A}$ ve $\mathfrak{C}$ için, $\mathfrak{A}$'nın $\mathfrak{C}$ içindeki bir *kopya*sı, $\mathfrak{C}$'nin $\mathfrak{A}$'ya izomorf bir alt yapısıdır. $\mathcal{K}$ içindeki bütün $\mathfrak{A} \subseteq \mathfrak{B}$ ve her $r \geq 2$ için şu özelliği taşıyan bir $\mathfrak{C} \in \mathcal{K}$ varsa $\mathcal{K}$ sınıfının *Ramsey özelliği* vardır. $\mathfrak{A}$'nın $\mathfrak{C}$ içindeki kopyalarının $r$ renkle her renklendirmesi için, $\mathfrak{B}$'nin $\mathfrak{C}$ içinde öyle bir kopyası vardır ki $\mathfrak{A}$'nın bu kopya içindeki bütün kopyaları aynı renktedir.

::: theorem thm:frai-kpt (Kechris, Pestov ve Todorcevic)
$\mathcal{L}$, ikili bir $<$ sembolü olan sayılabilir bir bağıntı dili olsun. $\mathcal{K}$, sonlu $\mathcal{L}$-yapılarının, $<$ bağıntısı bir doğrusal sıralama olan ve istenildiği kadar büyük sonlu üyeleri bulunan bir Fraïssé sınıfı ve $\mathfrak{M}$ onun limiti olsun. O zaman $\operatorname{Aut}(\mathfrak{M})$, ancak ve ancak $\mathcal{K}$'nin Ramsey özelliği varsa aşırı amenabldır.
:::

Bu teoremi ispatlamayız; [@kechrispestovtodorcevic2005] makalesine bakın. Sonlu doğrusal sıralamalar için, $a$ elemanlı bir sıralamanın bir $\mathfrak{C}$ sıralaması içindeki bir kopyası, $C$'nin $a$ elemanlı bir alt kümesidir, çünkü böyle her alt küme tam olarak bir sıralama taşır. Demek ki Ramsey özelliği, kümeler için sonlu Ramsey teoremidir ve teorem $\operatorname{Aut}(\mathbb{Q}, <)$'nun aşırı amenabl olduğunu gösterir. Aynı makalenin bildirdiği gibi, $\mathbb{Q}$ hakkındaki bu olguyu daha önce Pestov göstermişti [@kechrispestovtodorcevic2005].

::: check chk:frai-automorphisms

1. $\operatorname{Aut}(\mathbb{Q}, <)$'nun $\mathbb{Q}^2$ üzerinde kaç yörüngesi vardır?
2. @prop:frai-extend-automorphism $k = 2$, $a = (0, 1)$ ve $b = (0, 3)$ için hangi otomorfizmayı verir; $x = 1/2$ noktasındaki ve $x = 2$ noktasındaki değerleri nedir?
3. Altı köşeli $2 K_3$ çizgesi ultrahomojen midir? Üç köşeli yol ultrahomojen midir?

:::

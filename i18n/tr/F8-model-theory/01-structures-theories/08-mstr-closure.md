---
title: Bir kümenin belirlediği elemanlar
source: content/F8-model-theory/01-structures-theories/08-mstr-closure.md
source_hash: "5a61e2a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir vektör uzayında $a$ ve $b$ vektörleri $a + b$'yi belirler. Karmaşık sayılar cisminde 2 sayısı $\{\sqrt{2}, -\sqrt{2}\}$ ikilisini belirler, ama iki kökü birbirinden ayırt etmez. Bu kısım bu örneklerden iki kavram çıkarır.

## İki kapanış

::: definition def:mstr-closure (Tanımlanabilir kapanış ve cebirsel kapanış)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı ve $A \subseteq M$ olsun.

1. $\{b\}$ kümesi $A$ üzerinde tanımlanabilirse $b \in M$ elemanı *$A$ üzerinde tanımlanabilirdir*. Bu elemanların $\operatorname{dcl}(A)$ kümesine $A$'nın **tanımlanabilir kapanış**ı (definable closure) denir.
2. $b \in M$ elemanı $A$ üzerinde tanımlanabilen sonlu bir kümenin içindeyse *$A$ üzerinde cebirseldir*. Bu elemanların $\operatorname{acl}(A)$ kümesi $A$'nın $\mathfrak{M}$ içindeki cebirsel kapanışıdır. Cisimlerin başka bir cebirsel kapanışı olduğundan, bu kavramın tam adı **yapıda cebirsel kapanış**tır (algebraic closure in a structure).
:::

Demek ki ancak ve ancak, $\varphi(x, a)$'nın $\mathfrak{M}$ içinde tam olarak $k$ çözümü olacak ve $b$ bunlardan biri olacak biçimde $A$ üzerinde bir $\varphi(x, a)$ formülü ve bir $k$ sayısı varsa $b \in \operatorname{acl}(A)$ olur. $k = 1$ için $\operatorname{dcl}(A)$'yı elde ederiz. Yapının adını belirtmek için $\operatorname{dcl}^{\mathfrak{M}}$ ve $\operatorname{acl}^{\mathfrak{M}}$ yazarız.

::: example ex:mstr-closure-z (Tam sayılar üzerinde ardıl fonksiyonu)
$S(n) = n + 1$ ve $\mathfrak{M} = (\mathbb{Z}, S)$ olsun. $n \geq 0$ sayısı, $n$ tane $S$ harfiyle, $S(S(\cdots S(0) \cdots))$'dır; $-n$ de $S(S(\cdots S(x) \cdots)) = 0$ olan tek $x$'tir. Demek ki $\operatorname{dcl}(\{0\}) = \operatorname{acl}(\{0\}) = \mathbb{Z}$ olur. Ama $\operatorname{acl}(\emptyset) = \emptyset$ olur. Gerçekten de 1 birimlik kaydırma bir otomorfizmadır, dolayısıyla parametresiz tanımlanabilen bir küme iki yöndeki kaydırma altında kapalıdır. Böyle bir küme ya boştur ya da bütün $\mathbb{Z}$'dir, yani elemanı olan sonlu bir küme değildir.
:::

::: example ex:mstr-closure-field (Kapanışlar arasında bir fark)
$(\mathbb{C}, +, \cdot)$ içinde $i$ sayısı, iki çözümü olan $x^2 + 1 = 0$ denkleminin bir çözümüdür. Demek ki $i \in \operatorname{acl}(\emptyset)$. Karmaşık eşlenik alma, $i$'yi yerinden oynatan bir otomorfizmadır. Demek ki $\{i\}$ parametresiz tanımlanabilir değildir ve $i \notin \operatorname{dcl}(\emptyset)$ olur. Bölüm 5, cebirsel kapalı bir cisimde $\operatorname{acl}(A)$'nın, $A$'nın ürettiği cismin cisimler anlamındaki cebirsel kapanışı olduğunu gösterir.
:::

::: pitfall pit:mstr-finite-acl (Sonlu yapılar)
Sonlu bir yapıda $\operatorname{acl}(\emptyset) = M$ olur, çünkü $M$, $x = x$'in tanımladığı sonlu bir kümedir. Demek ki cebirsel kapanış yalnızca sonsuz yapılarda işe yarar.
:::

## Kurallar

::: proposition prop:mstr-closure-rules (Kapanışlar için kurallar)
$A, B \subseteq M$ olsun ve $\operatorname{cl}$, $\mathfrak{M}$ içindeki $\operatorname{dcl}$ ve $\operatorname{acl}$'den biri olsun.

1. $A \subseteq \operatorname{dcl}(A) \subseteq \operatorname{acl}(A)$.
2. $A \subseteq B$ ise $\operatorname{cl}(A) \subseteq \operatorname{cl}(B)$.
3. $b \in \operatorname{cl}(A)$ ise sonlu bir $A_0 \subseteq A$ kümesi için $b \in \operatorname{cl}(A_0)$.
4. $\operatorname{cl}(\operatorname{cl}(A)) = \operatorname{cl}(A)$.
5. $\lvert \operatorname{acl}(A) \rvert \leq \lvert A \rvert + \lvert \mathcal{L} \rvert$.
:::

::: proof
1. $x = a$ formülü $\{a\}$'yı tanımlar. Tek elemanlı bir küme sonludur.

2. $A$ üzerinde bir formül, $B$ üzerinde bir formüldür.

3. Bir formül yalnızca sonlu sayıda parametre içerir. $A_0$ bunların kümesi olsun.

4. $b \in \operatorname{cl}(\operatorname{cl}(A))$ olsun. $\varphi(x, c)$'nin tam olarak $k$ çözümü olacak ve $b$ bunlardan biri olacak biçimde, $c = (c_1, \dots, c_m)$ $\operatorname{cl}(A)$ içinde olmak üzere bir $\varphi(x, c)$ formülü ve bir $k$ sayısı vardır. Her $i$ için, sonlu sayıdaki çözümleri arasında $c_i$ de bulunan, $A$ üzerinde bir $\psi_i(y_i)$ formülü seçin. $\operatorname{cl} = \operatorname{dcl}$ ise $k = 1$ olsun ve $c_i$, $\psi_i$'nin tek çözümü olsun. $\delta(y)$, $\varphi(z, y)$'nin tam olarak $k$ tane $z$ çözümü olduğunu söyleyen bir $\mathcal{L}$-formülü olsun ve $\chi(x)$ şu formül olsun:
   $$ \exists y_1 \cdots \exists y_m \, \bigl( \psi_1(y_1) \wedge \dots \wedge \psi_m(y_m) \wedge \delta(y) \wedge \varphi(x, y) \bigr) . $$
   Bu, $A$ üzerinde bir formüldür ve $b$, $y = c$ ile, bir çözümdür. Yalnızca sonlu sayıda $y$ sıralısı bütün $\psi_i$'leri sağlar ve bunların her biri en çok $k$ tane $x$ çözümü verir. Demek ki $\chi$'nin sonlu sayıda çözümü vardır ve $b \in \operatorname{acl}(A)$ olur. $\operatorname{dcl}$ durumunda olanaklı tek $y$ $c$'dir ve $b$ tek çözümdür. Öbür kapsama kural 1'dir.

5. $A$ üzerinde en çok $\lvert A \rvert + \lvert \mathcal{L} \rvert$ formül vardır. Her biri bir küme tanımlar. Bunların arasındaki bütün sonlu kümelerin birleşiminin en çok $(\lvert A \rvert + \lvert \mathcal{L} \rvert) \cdot \aleph_0 = \lvert A \rvert + \lvert \mathcal{L} \rvert$ elemanı vardır.
:::

Kural 4'ün ispatında $\delta(y)$ parçası gereklidir. $c$'nin yerine başka bir $y$ sıralısı için $\varphi(x, y)$ formülünün sonsuz sayıda çözümü olabilirdi.

Kural 3'e *sonlu karakter* denir. Kapanışları otomorfizmalarla hesaplamamızı sağlar: $\mathfrak{M}$'nin bir otomorfizması $A$'nın her elemanını sabit bırakıyorsa $A$ üzerinde tanımlanabilen her kümeyi kendi üzerine götürür (@thm:dfn-automorphism). Sonsuz bir $A$ için böyle otomorfizmalar yetmeyecek kadar az olabilir; o zaman önce $A$'nın sonlu bir parçasına ineriz.

::: example ex:mstr-closure-geometry (Kümeler ve vektör uzayları)
*Sonsuz bir küme.* Burada her $A$ için $\operatorname{acl}(A) = \operatorname{dcl}(A) = A$ olur. $b \notin A$ olsun ve $A_0 \subseteq A$ sonlu olsun. Her $c \in M \setminus A_0$ için $b$ ile $c$'nin yerlerini değiştiren dönüşüm, $A_0$'ın her noktasını sabit bırakan bir otomorfizmadır. Demek ki $A_0$ üzerinde tanımlanabilen ve $b$'yi içeren bir küme, sonsuz $M \setminus A_0$ kümesinin tamamını içerir. Dolayısıyla $b \notin \operatorname{acl}(A_0)$. Sonlu karakter gereğince $b \notin \operatorname{acl}(A)$ olur.

*Bir $K$ cismi üzerinde sonsuz bir $V$ vektör uzayı.* Burada $\operatorname{acl}(A) = \operatorname{dcl}(A) = \operatorname{span}(A)$ olur. $A$'nın elemanlarının bir doğrusal bileşimi bir terimin değeridir, dolayısıyla $\operatorname{span}(A) \subseteq \operatorname{dcl}(A)$. $b \notin \operatorname{span}(A)$, $A_0 \subseteq A$ sonlu ve $W = \operatorname{span}(A_0)$ olsun. $v \in V \setminus W$ olsun. $W$'nin bir tabanını ve $b$ vektörünü $V$'nin bir tabanına, $W$'nin aynı tabanını ve $v$'yi de $V$'nin bir tabanına genişletin. $W$ sonlu boyutlu olduğundan iki durumda eşit sayıda vektör eklenmiştir. Demek ki $V$'nin, $W$'nin her noktasını sabit bırakan ve $b$'yi $v$'ye götüren bir otomorfizması vardır. Böylece $A_0$ üzerinde tanımlanabilen ve $b$'yi içeren bir küme $V \setminus W$'yi içerir. Bu küme sonsuzdur: $K$ sonsuzsa bütün $\lambda \neq 0$ için $\lambda b$'yi içerir, $K$ sonluysa $W$ sonlu, $V$ sonsuzdur. Demek ki $b \notin \operatorname{acl}(A_0)$ ve sonlu karakter gereğince $b \notin \operatorname{acl}(A)$ olur.
:::

@fig:mstr-closure iki noktanın üç yapıdaki kapanışını gösterir.

::: figure fig:mstr-closure {fig=f8-mstr-closure width=0.95}
Dolu $a$ ve $b$ noktalarının cebirsel kapanışı. Solda: sonsuz bir kümede başka noktası yoktur. Ortada: $\mathbb{F}_3$ üzerinde bir vektör uzayında, doğrusal bağımsız $a$ ve $b$ için, $\lambda a + \mu b$ biçimindeki 9 vektörün düzlemidir. Sağda: $(\mathbb{Z}, S)$ içinde bütün zincirdir. İlk iki yapı sonsuzdur ve yalnızca bazı noktalar çizilmiştir.
:::

## Daha büyük modeller

Bir elemanter genişlemenin yeni noktaları, eski bir kümenin kapanışına hiçbir zaman girmez.

::: proposition prop:mstr-closure-extension (Bir elemanter genişlemede kapanışlar)
$\mathfrak{M} \preccurlyeq \mathfrak{N}$ ve $A \subseteq M$ olsun. O zaman
$$ \operatorname{dcl}^{\mathfrak{N}}(A) = \operatorname{dcl}^{\mathfrak{M}}(A) \qquad \text{ve} \qquad \operatorname{acl}^{\mathfrak{N}}(A) = \operatorname{acl}^{\mathfrak{M}}(A) . $$
Özel olarak $\mathfrak{N}$'nin, $A$'yı içeren her elemanter alt yapısı $\operatorname{acl}^{\mathfrak{N}}(A)$'yı içerir.
:::

::: proof
$\varphi(x, a)$, $A$ üzerinde bir formül ve $k \in \mathbb{N}$ olsun. “$\varphi(x, a)$ formülünün tam olarak $k$ çözümü vardır”, parametreleri $M$ içinde olan bir cümledir, dolayısıyla $\mathfrak{M}$ içinde ancak ve ancak $\mathfrak{N}$ içinde doğruysa doğrudur. Doğru olduğunu varsayalım. $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olduğundan $\mathfrak{M}$ içindeki her çözüm $\mathfrak{N}$ içinde bir çözümdür. İki çözüm kümesinin de $k$ elemanı vardır, dolayısıyla eşittirler. Demek ki $A$ üzerinde tanımlanabilen sonlu kümeler $\mathfrak{M}$ ve $\mathfrak{N}$ içinde aynıdır. Bunların hepsinin birleşimi cebirsel kapanış, tek elemanlı olanların birleşimi ise tanımlanabilir kapanıştır.
:::

Demek ki gerçek cebirsel sayılar, gerçek sayılar cisminin her elemanter alt yapısındadır; @ex:mstr-countable-reals örneği buydu. Çünkü bu sayılar $\operatorname{dcl}(\emptyset)$ içindedir.

::: remark rem:mstr-extend-dcl (Kısmi dönüşümler ve tanımlanabilir kapanış)
$\mathfrak{M}$'den $\mathfrak{N}$'ye bir $f \colon A \to N$ kısmi elemanter dönüşümü, tam olarak bir yolla, bir $\operatorname{dcl}(A) \to N$ kısmi elemanter dönüşümüne genişler. $b$, $\varphi(x, a)$'nın tek çözümüyse $\varphi(x, f(a))$'nın $\mathfrak{N}$ içinde tam olarak bir çözümü vardır ve $b$ oraya gitmek zorundadır. Bu dönüşüm kısmi elemanterdir: bir $\theta(b, a')$ formülü ancak ve ancak $\exists x \, (\varphi(x, a) \wedge \theta(x, a'))$ doğruysa doğrudur ve $f$ bunu korur. Birkaç $b$ elemanı da aynı biçimde ele alınır.
:::

::: check chk:mstr-closure
1. $(\mathbb{Q}, +, \cdot)$ cisminde $\operatorname{dcl}(\{2\})$ nedir?
2. $(\mathbb{Z}, <)$ sıralamasında $\operatorname{acl}(\{0, 5\})$'i bulun.
3. Sonsuz bir kümenin bir otomorfizması, belki $b$ dışında, bütün noktaları sabit bırakıyor. $b$'ye ne yapar? Örnek neden böyle dönüşümler kullanmaz?
:::

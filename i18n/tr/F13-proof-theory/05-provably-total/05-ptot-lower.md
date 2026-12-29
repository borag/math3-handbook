---
title: $\mathsf{PA}$ onların tam olduğunu ispatlar
source: content/F13-proof-theory/05-provably-total/05-ptot-lower.md
source_hash: "d3f1a7bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F_{\omega^\omega}(5)$, hiçbir makinenin asla yazdıramayacağı bir sayıdır. $\mathsf{PA}$ bu sayının var olduğunu ve her $n$ için $F_{\omega^\omega}(n)$'nin var olduğunu ispatlayabilir mi? Bu kısım, $\omega^\omega$ yerine her $\alpha < \varepsilon_0$ için bunu yapabildiğini gösterir. Önce “$F_\alpha(n) = y$” diyen bir formüle ihtiyacımız vardır.

## Bir formül olarak grafik

$F_\alpha$'nın tanımı ordinaller boyunca bir özyinelemedir ve bir aritmetik formülü kendisine gönderme yapamaz. Ama bir formül sonlu bir hesaplamadan söz edebilir. Önceki kısmın yürüyüşleri böyle hesaplamalardır ve adımları basittir.

$\mathsf{PRA}$'da kodlar sayılardır; $a[n]$ elemanı, toplam ve kuvvet de fonksiyon sembolleridir (@prop:onot-arithmetization). @eq:ptot-hardy-step kuralı bir $(a, n)$ durumundan sonraki durumu verir. Kural $(0, n)$ durumlarını olduğu gibi bıraksın. Bu, ikililer üzerinde ilkel özyinelemeli bir fonksiyondur, yinelemesi de öyledir. Dolayısıyla öyle $\operatorname{cd}$ ve $\operatorname{nb}$ fonksiyon sembolleri vardır ki
$$ \bigl( \operatorname{cd}(a, n, i), \; \operatorname{nb}(a, n, i) \bigr) \quad \text{ikilisi şu durumdur: } i \text{ adım sonrası, başlangıç } (a, n) . $$ {#eq:ptot-states}
Örneğin @ex:ptot-hardy-walk içindeki yürüyüşte $\operatorname{cd}(\omega^2, 1, 4) = \omega$ ve $\operatorname{nb}(\omega^2, 1, 4) = 3$'tür. Şimdi şu kısaltmaları kullanırız:
$$ \begin{aligned} H_a(n) = y \quad &\text{şunun kısaltmasıdır:} \quad \exists i \, \bigl( \operatorname{cd}(a, n, i) = 0 \wedge \operatorname{nb}(a, n, i) = y \bigr) , \\ F_a(n) = y \quad &\text{şunun kısaltmasıdır:} \quad H_{\hat{\omega}^a}(n) = y . \end{aligned} $$ {#eq:ptot-graph}
Burada $\hat{\omega}^a$, $\omega$'nın $a$ üslü kuvvetinin kodudur. Bunlar iki formüldür ve $a$ bunların içinde bir değişkendir. Demek ki bir formül bütün $F_a$ fonksiyonlarından birden söz eder. @thm:ptot-hardy teoreminin 2. maddesi gereğince bu formül tam olarak doğru değerler için doğrudur.

Bir teori, bir formülün ne söylemek için yazıldığını bilmez. Formülün beklediğimiz özellikleri taşıdığını ispatlaması gerekir.

::: lemma lem:ptot-graph ($\mathsf{PRA}$'nın hiyerarşi hakkında bildikleri) {lean="none: Mathlib has no theory PRA"}
$\mathsf{PRA}$ bütün $a, b$ kodları ve bütün $n, y, z$ sayıları için şunları ispatlar:

1. $H_a(n) = y$ ve $H_a(n) = z$ ise $y = z$ olur;
2. $H_0(n) = n$ ve $H_{a + 1}(n) = y \leftrightarrow H_a(n + 1) = y$; $a$ bir limitse de $H_a(n) = y \leftrightarrow H_{a[n]}(n) = y$;
3. $b + a$ normalse $H_{b + a}(n) = y \leftrightarrow \exists z \, \bigl( H_a(n) = z \wedge H_b(z) = y \bigr)$;
4. $F_0(n) = n + 1$; $a$ bir limitse $F_a(n) = y \leftrightarrow F_{a[n]}(n) = y$. Ayrıca ancak ve ancak aşağıdaki iki özelliği taşıyan $z_0, \dots, z_{n + 1}$ ve $i_0, \dots, i_n$ dizileri varsa $F_{a + 1}(n) = y$ olur. $z_0 = n$ ve $z_{n + 1} = y$'dir. Her $j \le n$ için $(\hat{\omega}^a, z_j)$'den başlayan yürüyüş, tam olarak $i_j$ adım sonra, $z_{j + 1}$ sayısıyla 0 koduna varır.
:::

::: proof

1. 0 koduna ulaşılınca durum artık değişmez. Bu yüzden $i \le j$ olmak üzere kod $i$ adım sonra da $j$ adım sonra da 0 ise, $j$ üzerinde tümevarımla, sayılar eşittir.
2. $(a, n)$'den $i + 1$ adım sonraki durum, $(a, n)$'nin sonraki durumundan $i$ adım sonraki durumdur. Bu, $i$ üzerinde bir tümevarımdır. Üç iddia, kodların üç türüdür.
3. Bir adım bir kodun yalnızca son terimini değiştirir. Bu yüzden $(a, n)$'den başlayan yürüyüş 0'a ulaşmadığı sürece $(b + a, n)$'den başlayan yürüyüşün sayıları aynıdır ve kodlarının önünde $b$ vardır:
$$ \operatorname{cd}(b + a, n, i) = b + \operatorname{cd}(a, n, i) , \qquad \operatorname{nb}(b + a, n, i) = \operatorname{nb}(a, n, i) . $$
Bu, $i$ üzerinde bir tümevarımdır. İlk yürüyüş $(0, z)$'ye vardığında ikincisi $(b, z)$'dedir ve oradan devam eder.

4. İlk iki iddia, $\hat{\omega}^0 = 1$ için ve $\hat{\omega}^a$ limiti için 2. maddedir. Üçüncüsü için: $\hat{\omega}^{a + 1}$'den başlayan yürüyüş, $\hat{\omega}^a$'nın $n + 1$ kopyasına gider. 3. maddeyi kopyalara birbiri ardına uygulayın. Bir yönde, sınırlı bir arama $z_j$ ve $i_j$ sayılarını $(\hat{\omega}^{a + 1}, n)$'den başlayan yürüyüşte bulur. Öbür yönde, $j$ üzerinde tümevarımla, bu yürüyüşün $1 + i_0 + \dots + i_{j - 1}$ adım sonra $z_j$ sayısıyla $\hat{\omega}^a$'nın $n + 1 - j$ kopyasında olduğunu gösterin. Bu, niceleyicisiz bir formüldür. $i_j$ sayıları ifadenin parçasıdır, çünkü genel olarak $\mathsf{PRA}$ onları, var olduklarını söyleyen $n + 1$ ayrı iddiadan toplayamaz.
:::

Buradaki bütün tümevarımlar niceleyicisiz formüller içindir. Demek ki $\mathsf{PRA}$ fonksiyonların değerlerinin birbirine nasıl bağlı olduğunu bilir. Bilmediği şey, değerlerin var olduğudur.

## Sonlu ötesi tümevarımla varlık

$D(a)$ şu formül olsun:
$$ D(a) \; = \; \forall n \, \exists i \; \operatorname{cd}(a, n, i) = 0 . $$ {#eq:ptot-ends}
Sözle söylersek, Hardy'nin $a$ kodundan başlayan yürüyüşü, hangi sayıyla başlarsa başlasın biter. Demek ki $D(a)$, $H_a$'nın tam olduğunu, $D(\hat{\omega}^a)$ da $F_a$'nın tam olduğunu söyler.

::: theorem thm:ptot-fast-total ($\mathsf{PA}$, $F_\alpha$'nın tam olduğunu ispatlar) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\varepsilon_0$'dan küçük her $\alpha$ kodu için $\mathsf{PA} \vdash D(\bar{\alpha})$ ve $\mathsf{PA} \vdash D(\hat{\omega}^{\bar\alpha})$. Demek ki $H_\alpha$ ve $F_\alpha$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır.
:::

::: proof
*$D$ ilerleyicidir.* $\mathsf{PA}$ içinde çalışırız. $a$, bütün $b \prec a$ için $D(b)$'nin geçerli olduğu bir kod olsun. $D(a)$'yı gösteririz; bunun için $n$ verilsin.

- $a = 0$ ise $i = 0$ iş görür.
- $a = b + 1$ ise sonraki durum $(b, n + 1)$'dir. $n + 1$ sayısı için $D(b)$ gereğince oradan başlayan yürüyüş, bir $i$ sayısı için, $i$ adım sonra biter. Demek ki $(a, n)$'den başlayan yürüyüş $i + 1$ adım sonra biter.
- $a$ bir limitse sonraki durum, $a[n] \prec a$ olmak üzere $(a[n], n)$'dir. $n$ sayısı için $D(a[n])$ gereğince yürüyüş yine biter.

Demek ki @def:onot-ti-schema anlamında $\mathsf{PA} \vdash \mathrm{Prog}(D)$.

*Tümevarım.* $\beta$ bir kod olsun. @thm:gent-lower gereğince $\mathsf{PA} \vdash \mathrm{TI}(\beta + 1, D)$. Bu iki teorem birlikte, bütün $x \prec \beta + 1$ için $D(x)$'i ve böylece $D(\bar{\beta})$'yı verir. $\beta = \alpha$ ve $\beta = \omega^\alpha$ alın.

*Bir program.* $R(n, i)$, $\operatorname{cd}(\hat{\omega}^{\bar\alpha}, n, i) = 0$ formülü olsun ve $u(n, i) = \operatorname{nb}(\hat{\omega}^{\bar\alpha}, n, i)$ olsun. @lem:ptot-search lemmasının $e$ programı, kod 0 olana kadar yürür ve sayıyı yazdırır. @thm:ptot-hardy gereğince $F_\alpha$'yı hesaplar. Lemma ve ispatın ilk kısmı gereğince $\mathsf{PA} \vdash \mathrm{Tot}(\bar{e})$. $H_\alpha$ için $\hat{\omega}^{\bar\alpha}$ yerine $\bar\alpha$ alın.
:::

Asıl iş nerededir? $D(a)$ formülü bütün $\alpha$ için aynıdır ve kısadır: bir $\forall$ ve bir $\exists$. $D$'nin ilerleyici olduğunun ispatı birkaç satırdır. Asıl iş $\mathrm{TI}(\beta + 1, D)$'dedir. Bunun Bölüm 4'teki ispatı $D$'nin yerine önce $D'$ sıçramasını, sonra $D''$'yü koyar ve böyle devam eder. Her sıçrama tümevarım formülüne niceleyiciler ekler. Daha yüksek bir kuvvet kulesi olan bir $\alpha$ için daha çok sıçrama gerekir. Demek ki her $\alpha$ için bir ispat vardır ve bu ispatlardaki niceleyiciler için ortak bir sınır yoktur. $\forall a \, D(a)$ cümlesinin bir ispatını elde etmeyiz ve @sec:ptot-classification kısmında hiç olmadığını göreceğiz.

## Aynı şey, kodlar olmadan

Küçük $\alpha$'lar için bu ispatlar elle yazılabilir. Bunlar sıçramanın ne yaptığını gösterir.

::: example ex:ptot-omega-by-hand ($F_\omega$ tamdır)
$B(k)$, “$F_k$ tamdır” formülü olsun, yani sonlu bir kod için $k$ değişkeniyle $\forall n \, \exists y \; F_k(n) = y$. $\mathsf{PA}$ içinde çalışır ve @lem:ptot-graph lemmasını kullanırız.

$F_0(n) = n + 1$ olduğundan $B(0)$ geçerlidir. $B(k)$'yi varsayalım ve $n$ verilsin. $j$ üzerinde tümevarımla, $z_0 = n$, $z_{j + 1} = F_k(z_j)$ dizisinin, elemanları arasındaki adım sayılarıyla birlikte, $j$ yerine kadar var olduğunu gösteririz. $j = 0$ için vardır. $z_j$ varsa $z_j$ girdisi için $B(k)$, $z_{j + 1}$'i ve adım sayısını verir. $j = n + 1$ için lemmanın 4. maddesiyle $F_{k + 1}(n)$'yi elde ederiz. Demek ki $B(k + 1)$ geçerlidir.

Tümevarımla $B(k)$ bütün $k$ için geçerlidir. $\omega[n] = n + 1$ olduğundan, $B(n + 1)$ gereğince $F_\omega(n) = F_{n + 1}(n)$ vardır. Demek ki $\mathsf{PA}$, $F_\omega$'nın tam olduğunu ispatlar.
:::

Dıştaki tümevarım, $\exists$'nin önünde $\forall$ olmak üzere iki niceleyicisi olan $B(k)$ formülü içindir. Adımın içinde $B(k)$, önceden bilinmeyen $z_0, z_1, \dots$ girdileri için kullanılır. Yalnızca, $\theta$ sınırlı olmak üzere $\exists y \, \theta$ biçimindeki formüller için tümevarımı olan bir teori, Bölüm 8'de göreceğimiz gibi bunu yapamaz.

Peki $F_{\omega \cdot 2}$? $B(a)$, herhangi bir $a$ kodu için, $F_a$'nın tam olduğunu söylesin. Yukarıdaki ispat, 0 ya da bir limit olan her $a$ kodu için şunu gösterir:
$$ \text{eğer } B(a) , \text{ o zaman } B(a + k) \text{, şunlar için: bütün } k , \text{ ve böylece } B(a + \omega) . $$
İki kullanım $B(\omega \cdot 2)$'yi verir. Bu cümleyle $k$ üzerinde bir tümevarım, bütün $k$ için $B(\omega \cdot k)$'yi ve böylece $B(\omega^2)$'yi verir. Şimdi şu cümleye bakın:
$$ C(k) \; = \; \forall a \, \bigl( B(a) \rightarrow B(a + \omega^k) \bigr) , $$
burada $a$, $a + \omega^k$'nin normal olduğu kodları dolaşır. $C(0)$ ardıl adımıdır. $C(k)$ geçerliyse onun $n + 1$ kullanımı $a$'dan $a + \omega^k \cdot (n + 1)$'e götürür ve bu $C(k + 1)$'i verir. Demek ki bütün $C(k)$'ler geçerlidir ve $a = 0$ ile $B(\omega^\omega)$'yı elde ederiz.

$C(k)$ formülü, $B$ özelliğini taşıyan bütün $a$'lardan söz eder. Bu, biraz daha basit bir formül için @eq:gent-jump eşitliğindeki Gentzen sıçramasıdır. Bir sıçrama sınırı $\omega$'dan $\omega^\omega$'ya, bir sonraki de $\omega^{\omega^\omega}$'ya yükseltir.

::: check chk:ptot-lower

1. “$F_a(n) = y$” formülünün $a$ değişkeni vardır. $\forall a \, \forall n \, \exists y \; F_a(n) = y$ cümlesini $\mathsf{PA}$ içinde @thm:ptot-fast-total teoreminin argümanıyla ispatlamak neden yine de olanaksızdır?
2. $F_{\omega^2}$'nin tam olduğunun ispatında sonlu ötesi tümevarım hangi formül için ve hangi ordinale kadar kullanılır?
3. @lem:ptot-graph lemmasının 1. maddesi en çok bir değer olduğunu söyler. En az bir değer olduğunu hangi ifade söyler?
:::

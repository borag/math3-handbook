---
title: Delil olarak sayılar
source: content/F13-proof-theory/07-dialectica/03-dial-realizability.md
source_hash: "3b52504b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:dial-even içindeki $E$ cümlesi için delil nedir? Her $x$ için bize bir taraf, “çift” ya da “tek”, ve yarısı olan bir $y$ sayısı söylemelidir. Bir program bunu yapabilir. 1945'te Kleene bunu sözcüğün tam anlamıyla aldı: delil bir sayıdır, “her” için ve “ise” için delil de bir programın numarasıdır.

## Tanım

$\langle a, b \rangle$ bir sayı ikilisinin kodu, $(c)_0$ ve $(c)_1$ de $c$'nin iki parçası olsun; hepsi ilkel özyinelemeli fonksiyonlarla verilir. F5'teki gibi $\varphi_e$, $e$ numaralı programın hesapladığı kısmi fonksiyondur. “$\varphi_e(a)$, $B$'yi gerçekler” ifadesi, $\varphi_e(a)$'nın tanımlı olduğu iddiasını da içerir.

::: definition def:dial-realizability (Gerçeklenebilirlik) {lean="none: planned in math3-lean on Nat.Partrec.Code"}
$A$, $\mathsf{HA}$'nın dilinde bir cümle ve $e$ bir sayı olsun. “$e$, $A$'yı *gerçekler*” bağıntısı, sembollerle $e \mathrel{\mathbf{r}} A$, $A$'daki bağlaçların ve niceleyicilerin sayısı üzerinde özyinelemeyle tanımlanır ve verdiği kavrama **gerçeklenebilirlik** (realizability) denir.

1. $t = u$ eşitliği doğruysa $e \mathrel{\mathbf{r}} (t = u)$; $e \mathrel{\mathbf{r}} \bot$ ise hiçbir $e$ için sağlanmaz.
2. $(e)_0 \mathrel{\mathbf{r}} A$ ve $(e)_1 \mathrel{\mathbf{r}} B$ ise $e \mathrel{\mathbf{r}} (A \wedge B)$.
3. $(e)_0 = 0$ ve $(e)_1 \mathrel{\mathbf{r}} A$ ise ya da $(e)_0 \ne 0$ ve $(e)_1 \mathrel{\mathbf{r}} B$ ise $e \mathrel{\mathbf{r}} (A \vee B)$.
4. $a \mathrel{\mathbf{r}} A$ olan her $a$ sayısı için $\varphi_e(a)$ sayısı $B$'yi gerçekliyorsa $e \mathrel{\mathbf{r}} (A \rightarrow B)$.
5. Her $n$ sayısı için $\varphi_e(n)$ sayısı $A(\bar{n})$'yi gerçekliyorsa $e \mathrel{\mathbf{r}} \forall x \, A(x)$.
6. $n = (e)_0$ için $(e)_1 \mathrel{\mathbf{r}} A(\bar{n})$ ise $e \mathrel{\mathbf{r}} \exists x \, A(x)$.

Bütün $\vec{n}$'ler için $g(\vec{n})$, $A(\bar{n}_1, \dots, \bar{n}_k)$'yi gerçekleyecek biçimde hesaplanabilir bir tam $g \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonu varsa bir $A(x_1, \dots, x_k)$ formülü *gerçeklenir*. Bir cümle için bu, onu gerçekleyen bir sayının bulunduğu anlamına gelir.
:::

Bir $\neg A$ cümlesi $A \rightarrow \bot$'dir. Madde 4, hiçbir sayı $A$'yı gerçeklemiyorsa $e$'nin $\neg A$'yı gerçeklediğini söyler ve o zaman bunu *her* $e$ sayısı yapar. Demek ki bir değillemenin gerçekleyicisi hiçbir bilgi taşımaz. Bu, @ex:dial-even-negative içinde gördüğümüze uyar.

::: example ex:dial-even-realizer (“Çift ya da tek” için bir program)
Madde 5, $x$'i alıp $\exists y \, (x = 2y) \vee \exists y \, (x = 2y + 1)$'in bir gerçekleyicisini veren bir program ister. Madde 3 ve 6 gereğince çıktı $\langle s, \langle y, c \rangle \rangle$ biçimindedir. Burada $s$ taraftır, $y$ tanıktır ve $c$ doğru bir eşitliği gerçekler, dolayısıyla $c = 0$ iş görür. $\operatorname{rem}(x)$, $x$'in 2'ye bölümünden kalan, $\operatorname{half}(x)$ de bu bölmenin bölümü olsun. Şu eşitliği sağlayan her $e$ programı
$$ \varphi_e(x) = \bigl\langle \operatorname{rem}(x), \langle \operatorname{half}(x), 0 \rangle \bigr\rangle $$
$E$'yi gerçekler. $x = 7$ için $\langle 1, \langle 3, 0 \rangle \rangle$ verir: 7 sayısı tektir ve $7 = 2 \cdot 3 + 1$.
:::

@fig:dial-realizability maddeleri daha sonra gelecek iki okumayla karşılaştırır.

::: figure fig:dial-realizability {fig=f13-dial-realizability width=1.0}
Bu bölümün üç okumasında, her tür formül için delil. İkinci sütun bu kısma aittir. Üçüncü sütunda (@sec:dial-modified) delilin bir tipi vardır. Son sütunda (@sec:dial-interpretation) her iddianın bir tanığı ve bir itirazı vardır.
:::

## Her ispat bir program verir

$\mathsf{HA}$ içindeki bir türetimin bir gerçekleyici içerdiğini göstermek istiyoruz. Bunun için değişkenli programlar yazmamız gerekir. $t(\vec{n}, a)$ hesaplanabilir bir kısmi fonksiyon olsun. s-m-n teoremi (@thm:halt-smn) gereğince $\vec{n}$'nin, $\Lambda a . \, t(\vec{n}, a)$ diye yazdığımız ve şunu sağlayan hesaplanabilir bir tam fonksiyonu vardır:
$$ \varphi_{\Lambda a . \, t(\vec{n}, a)}(a) \simeq t(\vec{n}, a) . $$
Bu, $\vec{n}$'nin sabitlendiği programın numarasıdır. $\simeq$ sembolü, ya iki yanın da tanımsız olduğunu ya da ikisinin de tanımlı ve eşit olduğunu söyler.

::: theorem thm:dial-realizability (Heyting aritmetiğinin teoremleri gerçeklenir) {lean="none: Mathlib has no intuitionistic arithmetic"}
$A_1, \dots, A_m \vdash_{\mathsf{HA}} B$ olsun ve $\vec{x}$, $A_1, \dots, A_m$ ve $B$'nin bütün serbest değişkenlerini içeren bir değişken listesi olsun. O zaman şu özelliği olan, hesaplanabilir bir kısmi $t(\vec{n}, \vec{a})$ fonksiyonu vardır: $i = 1, \dots, m$ için $a_i \mathrel{\mathbf{r}} A_i(\bar{\vec{n}})$ ise $t(\vec{n}, \vec{a})$ tanımlıdır ve $B(\bar{\vec{n}})$'yi gerçekler.

Özel olarak $\mathsf{HA}$'nın her teoremi gerçeklenir.
:::

::: proof
Önce terimlerle ilgili bir açıklama. Kapalı bir $t$ teriminin değeri $n$ ise $A(t)$ ve $A(\bar{n})$'nin gerçekleyicileri aynıdır. Bu, $A$ üzerinde tümevarımla çıkar, çünkü madde 1 yalnızca değerlere bakar.

Şimdi türetim üzerinde tümevarım kullanırız. Açık varsayımların gerçekleyicileri için $\vec{a}$ yazar, bir rolü olmadığı yerlerde $\vec{n}$'yi yazmayız. Bir kuralın bir öncülünde $\vec{x}$'te bulunmayan serbest değişkenler olabilir. Onlara 0 değerini veririz. Hipotez, öncüller için $t$, $t_1$, $t_2$ fonksiyonlarını sağlar.

- *$A_i$ varsayımı.* $t(\vec{a}) = a_i$ alın.
- *$\wedge$ kuralları.* Giriş için $\langle t_1, t_2 \rangle$ alın. İki eleme için $(t)_0$ ve $(t)_1$ alın.
- *$\vee$ kuralları.* Girişler için $\langle 0, t \rangle$ ve $\langle 1, t \rangle$ alın. Eleme için $t$ $A \vee B$ öncülüne, $t_1(\vec{a}, b)$ $C$'nin $A$'dan türetimine, $t_2(\vec{a}, b)$ de $B$'den türetimine ait olsun. $t(\vec{a})$'yı hesaplayın. Birinci parçası 0 ise $t_1(\vec{a}, (t)_1)$'i hesaplayın. Değilse $t_2(\vec{a}, (t)_1)$'i hesaplayın. İkisinden yalnızca biri hesaplanır, çünkü öbürü tanımsız olabilir.
- *$\rightarrow$ kuralları.* $t_1(\vec{a}, b)$, $B$'nin $A$ açık varsayımından ve başka varsayımlardan bir türetimine aitse $A \rightarrow B$ için $\Lambda b . \, t_1(\vec{a}, b)$'yi alın. Eleme için $\varphi_{t_1(\vec{a})}(t_2(\vec{a}))$'yı alın. Madde 4 bunun tanımlı olduğunu söyler.
- *$\bot$ kuralı.* Bütün $a_i$'ler formüllerini gerçekliyorsa hipotez gereğince $t(\vec{a})$, $\bot$'yi gerçekler. Hiçbir sayı bunu yapmaz. Demek ki böyle $\vec{a}$ yoktur ve 0 sabitini alabiliriz.
- *$\forall$ kuralları.* $t_1(\vec{n}, n, \vec{a})$, $x$'in değeri $n$ olmak üzere $A(x)$'e aitse $\Lambda n . \, t_1(\vec{n}, n, \vec{a})$'yı alın. Bu her $n$ için doğrudur, çünkü $x$ açık varsayımlarda serbest değildir. $s$ terimiyle eleme için, $s(\vec{n})$ $s$'nin değeri olmak üzere, $\varphi_{t(\vec{a})}(s(\vec{n}))$'yi alın ve terimlerle ilgili açıklamayı kullanın.
- *$\exists$ kuralları.* $t$, $A(s)$'ye aitse $\langle s(\vec{n}), t \rangle$'yi alın. Eleme için $t$ $\exists x \, A(x)$'e, $t_1(n, \vec{a}, b)$ de $C$'nin $A(x)$'ten türetimine ait olsun. $t_1((t)_0, \vec{a}, (t)_1)$'i alın.
- *Eşitlik kuralları.* $s = s$ için 0 alın. $t_1$ $s = s'$'ye, $t_2$ $A(s)$'ye aitse $t_2$'yi alın: eşitlik doğrudur, dolayısıyla $A(s)$ ve $A(s')$'nin gerçekleyicileri aynıdır.
- *Aksiyomlar.* Tanımlayıcı eşitlikler doğrudur ve 0 onları gerçekler. Öbür iki aksiyom, $P$ bir eşitlik olmak üzere $P \rightarrow Q$ biçimindedir ve $P$ doğru olduğunda her sayı $Q$'yu gerçekler. Demek ki $\Lambda a . \, 0$ onları gerçekler.
- *Tümevarım.* $t_1(\vec{a})$ $A(0)$'a, $t_2(n, \vec{a}, b)$ de $A(S(x))$'in $A(x)$'ten türetimine ait olsun. Şöyle tanımlayalım:
$$ r(0, \vec{a}) = t_1(\vec{a}) , \qquad r(n + 1, \vec{a}) \simeq t_2(n, \vec{a}, r(n, \vec{a})) . $$ {#eq:dial-realizer-induction}
Bu fonksiyon kısmi ve hesaplanabilirdir. $\vec{a}$ gerçekleyicilerse, $n$ üzerinde tümevarımla, her $n$ için $r(n, \vec{a})$ tanımlıdır ve $A(\bar{n})$'yi gerçekler. $A(s)$ sonucu için $r(s(\vec{n}), \vec{a})$'yı alın.

Açık varsayımı olmayan bir $B(\vec{x})$ teoremi için $t(\vec{n})$ fonksiyonu tamdır ve $B$'nin gerçeklendiğini gösterir.
:::

İspat bir tablodur. Mantığın her kuralı bir programlama dilinin bir yapı taşına gider: bir ikili, bir dallanma, bir fonksiyon çağrısı ve tümevarım için bir döngü. Bu, Curry-Howard eşlemesidir (F7, Bölüm 3), bu kez aritmetik için.

::: corollary cor:dial-church-rule (Church kuralı) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\forall x \, \exists y \, A(x, y)$, $\mathsf{HA}$'nın ispatladığı bir cümle olsun. O zaman her $n$ için $g(n)$, $A(\bar{n}, \overline{f(n)})$'yi gerçekleyecek biçimde hesaplanabilir tam $f$ ve $g$ fonksiyonları vardır. $A$ niceleyicisizse $A(\bar{n}, \overline{f(n)})$ her $n$ için doğrudur.
:::

::: proof
$e$ cümleyi gerçeklesin. Her $n$ için $c = \varphi_e(n)$ sayısı tanımlıdır ve $(c)_1$, $y = (c)_0$ olmak üzere $A(\bar{n}, \bar{y})$'yi gerçekler. Demek ki $f(n) = (\varphi_e(n))_0$ ve $g(n) = (\varphi_e(n))_1$, istediğimiz fonksiyonlardır. $A$ niceleyicisizse, gerçeklenen bir $A(\bar{n}, \bar{y})$ cümlesi doğrudur. Yanlış olsaydı $\mathsf{HA}$ değillemesini bir hesaplamayla ispatlardı (@lem:hilp-computes) ve değillemesi gerçeklenirdi. İki gerçekleyici birlikte $\bot$'nin bir gerçekleyicisini verirdi.
:::

Church kuralı çoğu zaman daha fazlasını söyler: $e$'nin her $x$ için iyi bir $y$ bulduğunu $\mathsf{HA}$'nın kendisinin ispatladığı bir $e$ programı vardır. Bunun olağan ispatı, gerçeklenebilirliğin doğrulukla birleştirilmiş, $\mathsf{HA}$ içinde biçimselleştirilmiş bir biçimini kullanır.

$\mathsf{HA}$ yerine $\mathsf{PA}$ konursa sonuç yanlıştır. $\mathsf{PA}$, her $e$ programı için “$y = 0$ ve $e$, $e$ girdisinde durur ya da $y = 1$ ve $e$, $e$ girdisinde durmaz” koşulunu sağlayan bir $y$ olduğunu ispatlar. Bu cümle için hesaplanabilir bir $f$ durma problemine karar verirdi.

## Heyting aritmetiğinin ispatlamadığı

$H(e)$, $\exists s \, \mathrm{Run}(e, e, s)$ formülü olsun. $e$ programının $e$ girdisinde durduğunu söyler (Kısım 5.2).

::: corollary cor:dial-no-excluded-middle (Üçüncü hâlin olmazlığı geçerli değildir) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\mathsf{HA}$, $D = \forall e \, \bigl( H(e) \vee \neg H(e) \bigr)$ cümlesini ispatlamaz. Ama $\mathsf{PA}$ onu ispatlar. Ayrıca $\neg D$ aksiyomuyla birlikte $\mathsf{HA}$ tutarlıdır.
:::

::: proof
Bir $d$ sayısının $D$'yi gerçeklediğini varsayalım. O zaman her $e$ için $c = \varphi_d(e)$ sayısı tanımlıdır. $(c)_0 = 0$ ise $(c)_1$, $H(\bar{e})$'yi gerçekler. Demek ki onun birinci parçası $s$, $\mathrm{Run}(e, e, s)$'yi doğru yapar ve $e$, $e$ girdisinde durur. $(c)_0 \ne 0$ ise $(c)_1$, $\neg H(\bar{e})$'yi gerçekler, dolayısıyla hiçbir sayı $H(\bar{e})$'yi gerçeklemez. $e$, $e$ girdisinde dursaydı $\mathrm{Run}(e, e, s)$ bir $s$ için doğru olurdu. Doğru ve niceleyicisiz bir cümle olarak $\mathsf{HA}$'nın bir teoremidir, bu yüzden bir $a$ gerçekleyicisi vardır ve $\langle s, a \rangle$, $H(\bar{e})$'yi gerçeklerdi. Demek ki $e$, $e$ girdisinde durmaz. $e \mapsto (\varphi_d(e))_0$'ın durma problemine karar verdiğini görürüz; bu, @thm:halt-halting ile çelişir.

Demek ki hiçbir sayı $D$'yi gerçeklemez ve @thm:dial-realizability gereğince $\mathsf{HA}$, $D$'yi ispatlamaz. Madde 4 gereğince her sayı $\neg D$'yi gerçekler. $\neg D \vdash_{\mathsf{HA}} \bot$ olsaydı teorem $\bot$'nin bir gerçekleyicisini verirdi. Dolayısıyla $\neg D$ ile birlikte $\mathsf{HA}$ tutarlıdır.
:::

::: pitfall pit:dial-realized-true (Gerçeklenmek doğru olmakla aynı değildir)
$\neg D$ cümlesi gerçeklenir ve sayılar içinde yanlıştır. Demek ki “gerçeklenir” sözü “doğrudur” demek değildir. “Bütün delillerin hesaplanabilir olması gerekirse doğrudur” demektir. $\rightarrow$, $\neg$ ve $\forall$ içermeyen cümleler için ikisi uyuşur. İkisini birden istiyorsanız madde 4'ü değiştirin: $A \rightarrow B$'nin bir gerçekleyicisi yukarıdaki gibi olmalı ve ayrıca $A \rightarrow B$ doğru olmalıdır. @exr:dial-disjunction-property, $\mathsf{HA}$'nın $A \rightarrow B$'yi ispatlaması gereken daha güçlü bir biçimi kullanır.
:::

::: check chk:dial-realizability

1. $\forall x \, \exists y \, (y = x \cdot x)$'in bir gerçekleyicisini betimleyin.
2. $A$ yanlış bir eşitlik olsun. Hangi sayılar $A \rightarrow B$'yi gerçekler? Cevabı hangi madde verir?
3. @thm:dial-realizability ispatı, bir fonksiyonun kısmi olabilmesini nerede kullanır?
:::

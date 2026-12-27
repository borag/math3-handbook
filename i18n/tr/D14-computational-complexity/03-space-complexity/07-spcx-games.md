---
title: Oyunlar
source: content/D14-computational-complexity/03-space-complexity/07-spcx-games.md
source_hash: "68add64d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Niceleyicili bir formül bir oyundur. E ve A adlı iki oyuncu, değişkenlere $x_1, x_2, \dots, x_n$ sırasıyla değer verir. $\exists$ taşıyan her değişkenin değerini E oyuncusu, $\forall$ taşıyan her değişkenin değerini A oyuncusu seçer. Sonunda $\varphi$ doğruysa E kazanır, $\varphi$ yanlışsa A kazanır.

Bir oyuncu, öbür oyuncunun bütün hamlelerine karşı kazanabiliyorsa bu oyuncunun *bir kazanma planı vardır*. E'nin ancak ve ancak formül doğru ise bir kazanma planı vardır. $n = 0$ için bu, oyunun kuralıdır. $\exists x_1$ için E, ancak ve ancak $x_1$'in en az bir değeri E'nin kazanabileceği bir oyun bırakıyor ise kazanabilir. $\forall x_1$ için her iki değer de böyle bir oyun bırakmalıdır. Böylece iddia, $n$ üzerinde tümevarımla elde edilir. Diğer bütün durumlarda A'nın bir kazanma planı vardır.

$\forall x \, \exists y \, (x \neq y)$ formülünde önce A oyuncusu oynar, E öbür değerle cevap verir ve kazanır. $\exists y \, \forall x \, (x \neq y)$ formülünde önce E oyuncusu oynamak zorundadır, sonra A, $x = y$ ile kazanır.

Demek ki böyle bir oyunu kimin kazanabileceği sorusu, @thm:spcx-tqbf gereğince PSPACE-tamdır.

## Coğrafya

Bir çocuk oyununda oyunculardan biri bir yer adı söyler. Sonraki ad, bir önceki adın son harfiyle başlamalıdır: Hanoi, İstanbul, London, Nairobi. Hiçbir ad iki kez kullanılamaz. Ad bulamayan ilk oyuncu kaybeder.

::: definition def:spcx-geography (Genelleştirilmiş coğrafya oyunu) {lean="none: Mathlib has no such game"}
$G$ sonlu bir yönlü çizge ve $s$ bir köşe olsun. $s$ üzerinde bir taş durur ve $s$ *ziyaret edilmiştir*. I ve II adlı iki oyuncu sırayla oynar ve I başlar. Bir hamle, taşı bir ayrıt boyunca henüz ziyaret edilmemiş bir köşeye götürür ve bu köşe artık ziyaret edilmiş olur. Hamle yapamayan oyuncu kaybeder. I oyuncusunun bir kazanma planının olduğu bütün $\langle G, s \rangle$ girdilerinin kümesine [[generalized-geography|**genelleştirilmiş coğrafya oyunu**]] (generalized geography) denir.
:::

::: theorem thm:spcx-geography (Coğrafya oyunu PSPACE-tamdır) {lean="none: Mathlib has no space classes"}
Genelleştirilmiş coğrafya oyunu PSPACE-tamdır.
:::

İspat, @fig:spcx-geography içindeki gibi, bir formülü bir çizgeye dönüştürür. Her değişken için bir elmas vardır ve bir yanın seçimi bir değerin seçimidir.

::: figure fig:spcx-geography {fig=d14-spcx-geography width=1}
$\exists z \, \forall x \, \exists y \, (x \vee y) \wedge (\neg x \vee \neg y)$ için çizge. Her elmasta üst yol $1$ değerini, alt yol $0$ değerini verir. Beyaz bir köşede I, gri bir köşede II oynar. Her literalden, onun doğruluğuna karşılık gelen köşeye geri dönen bir ayrıt çıkar. Koyu ayrıtlar, II oyuncusunun $x = 1$ seçtiği ve I oyuncusunun $y = 0$ ile cevap verdiği bir oyundur.
:::

::: proof
*$\mathrm{PSPACE}$ içindedir.* Bir makine, sırası gelen oyuncunun bir kazanma planı olup olmadığını özyinelemeyle bulur. Taşın gidebileceği her köşeyi dener. Her biri için aynı soruyu öbür oyuncu için sorar. Sonrasında öbür oyuncunun kazanma planının olmadığı en az bir hamle varsa cevap evettir. Bir oyunda en çok $G$'nin köşe sayısı kadar hamle vardır. Bu yüzden makine, o andaki oyunun köşelerinin listesini tutar ve bu liste, sabit bir çarpan farkıyla, girdiden uzun değildir.

*Bir formülün çizgesi.* @cor:spcx-tqbf-cnf gereğince $\exists x_1 \, \forall x_2 \dots \exists x_n \, \varphi$ ile başlarız; burada $n$ tektir ve $K_1, \dots, K_r$ tümcelerinin her birinde bir ile üç arası literal vardır. Çizgenin köşeleri ve ayrıtları şunlardır.

- Her $x_i$ değişkeni için bir *elmas*: $a_i, t_i, f_i, b_i$ köşeleri ve $a_i \to t_i$, $a_i \to f_i$, $t_i \to b_i$, $f_i \to b_i$ ayrıtları. $i < n$ için bir $b_i \to a_{i+1}$ ayrıtı vardır.
- $b_n \to c$ ayrıtıyla birlikte bir $c$ köşesi ve her $K_j$ tümcesi için, $c \to c_j$ ayrıtıyla birlikte bir $c_j$ köşesi.
- Her $K_j$ tümcesindeki her literal için, $c_j \to \ell$ ayrıtıyla birlikte, yalnız ona ait bir $\ell$ köşesi. Literal $x_i$ ise bir $\ell \to t_i$ ayrıtı vardır. Literal $\neg x_i$ ise bir $\ell \to f_i$ ayrıtı vardır.

Başlangıç $s = a_1$ köşesidir. Hiçbir iki ayrıtın hem başlangıcı hem bitişi aynı değildir, çünkü her tümcedeki her literalin kendi köşesi vardır.

*Sıra hangi oyuncuda?* $a_i$'den $a_{i+1}$'e üç ayrıt vardır. Bu yüzden $a_1$'de I, $a_2$'de II, $a_3$'te I oynar ve bu böyle sürer: $a_i$'de, $x_i$'nin niceleyicisi $\exists$ ise I, $\forall$ ise II oynar. $t_i$ ve $f_i$'de sıra öbür oyuncudadır ve onun yalnız bir hamlesi vardır: $b_i$'ye gitmek. $b_i$'de sıra yine $a_i$'nin oyuncusundadır ve yine yalnız bir hamle vardır. $n$ tek olduğundan $a_n$ ve $b_n$'de I, $c$'de II oynar. Sonra her $c_j$'de I, her $\ell$ literalinde II oynar.

*Oyunun sonu.* Oyunun ilk kısmı değerleri belirler: taş $t_i$'den geçerse $x_i = 1$, $f_i$'den geçerse $x_i = 0$ koyun. Bu kısımda $c$'ye kadar bütün köşeler yenidir, bu yüzden orada hiçbir oyuncu kaybetmez. Sonra II bir $K_j$ tümcesi seçer, I de $K_j$'nin bir $\ell$ literalini seçer. $\ell$'nin $x_i$ olduğunu varsayalım. $\neg x_i$ durumu, $t_i$ yerine $f_i$ konarak aynıdır.

- $\ell$ doğruysa $x_i = 1$'dir ve $t_i$ ziyaret edilmiştir. Bu, $\ell$'den çıkan bir ayrıtın götürdüğü tek köşedir. Bu yüzden II hamle yapamaz ve I kazanır.
- $\ell$ yanlışsa $t_i$ ziyaret edilmemiştir ve II oraya gider. $t_i$'den çıkan tek ayrıt $b_i$'ye gider ve $b_i$ ziyaret edilmiştir. Bu yüzden I hamle yapamaz ve II kazanır.

Demek ki değerler belirlendikten sonra I, ancak ve ancak her tümcenin doğru bir literali var ise kazanabilir; bu da $\varphi$'nin doğru olması demektir. Bu kısmın ilk bölümü gereğince, I oyuncusunun ancak ve ancak formül doğru ise bir kazanma planı vardır.

Çizgenin en çok $4n + 1 + 4r$ köşesi vardır ve bir makine onu polinom zamanda yazar.
:::

::: example ex:spcx-geography (İki değişkenli formül)
$\forall x \, \exists y \, (x \neq y)$ formülüne doğru biçimi vermek için, hiçbir tümcede geçmeyen bir $z$ değişkeniyle, öne $\exists z$ koyarız. İki tümce $x \vee y$ ve $\neg x \vee \neg y$'dir. Böylece @fig:spcx-geography içindeki çizgede $12$ köşeli $3$ elmas, sonra $c$, iki tümce ve dört literal, toplam $19$ köşe vardır. Çizgenin $25$ ayrıtı vardır.

II oyuncusunun $x = 1$ seçtiğini varsayalım. O zaman I, $y = 0$ seçer. $c$'de II, $x \vee y$ tümcesini alabilir. I, $x$ literalini alır; bunun ayrıtı $x$'in $t$ köşesine gider, bu köşe ziyaret edilmiştir ve II kaybeder. II, $\neg x \vee \neg y$ tümcesini alırsa I, $\neg y$ literalini alır. Bütün oyunları arayan bir program, I oyuncusunun bir kazanma planı olduğunu doğrular.
:::

Tahta oyunlarında $n \times n$ kareli tahtalara bakılır ve verilen bir konumdan hangi oyuncunun kazanabileceği sorulur. D. Lichtenstein ve M. Sipser, bu problemin Go oyunu için PSPACE-zor olduğunu ispatladı [@lichtensteinsipser1980]. Büyük tahtalarda satrançta bir oyun üstel uzunlukta olabilir. A. S. Fraenkel ve D. Lichtenstein, problemin EXP-tam olduğunu ispatladı [@fraenkellichtenstein1981]. Demek ki @cor:tihi-p-exp gereğince hiçbir algoritma onu polinom zamanda çözmez. Bu iki sonucu ispatlamıyoruz.

::: check chk:spcx-games
1. Bir çizgenin yalnızca $s \to u$, $u \to v$ ve $s \to v$ ayrıtları var. Hangi oyuncu kazanır?
2. İspatta, $K_j$ içindeki bir $x_i$ literali $c_j$'den doğrudan $t_i$'ye bir ayrıt verirse ne ters gider?
3. İspattaki oyuncular $c$'de neden doğru sırada olmalıdır ve normal biçimin hangi kısmı bunu sağlar?
:::

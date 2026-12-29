---
title: Daha çok niceleyicili formüller
source: content/F13-proof-theory/02-cuts-and-herbrand/05-focl-skolem.md
source_hash: "32fded72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İçinde en az bir kişi bulunan bir barda öyle bir kişi vardır ki o kişi içiyorsa herkes içiyordur. F2 bu cümleyi türetti (@prop:fnd-drinker). Prenex biçimi
$$ \exists x \, \forall y \, (D(x) \to D(y)), $$
cümlesidir. @thm:focl-herbrand bunun hakkında hiçbir şey söylemez, çünkü ilk niceleyicinin arkasında bir evrensel niceleyici durur. $x$ için yine de sonlu bir aday listesi var mıdır?

## Fonksiyonları olan bir rakip

Cümleyi bir oyun olarak okuyun. Siz bir $x$ kişisi söylersiniz. Sonra bir rakip bir $y$ kişisi söyler ve $x$ içiyor, $y$ içmiyorsa rakip kazanır. Rakibin cevabı sizin seçiminize bağlı olabilir, yani $x$'in bir $f$ fonksiyonudur. Cümle, hiçbir $f$ fonksiyonu bütün seçimlerinize karşı kazanmıyorsa, yani her $f$ için $\exists x \, (D(x) \to D(f(x)))$ doğruysa doğrudur. Bu son cümlede yalnızca varlıksal niceleyici vardır.

::: definition def:focl-herbrand-form (Herbrand normal biçimi) {lean="none: Mathlib has no Herbrand normal form"}
$A$, matrisi $M$ olan $Q_1 x_1 \dots Q_n x_n \, M$ prenex cümlesi olsun. $Q_j = \forall$ olan her $j$ için yeni bir $f_j$ fonksiyon sembolü alın. Argümanları, $i < j$ ve $Q_i = \exists$ koşullarını sağlayan $x_i$ değişkenleridir. Böyle değişken yoksa $f_j$ yeni bir sabittir. $M$'de böyle her $x_j$'nin yerine argümanlarıyla birlikte $f_j$'yi koyun ve sonuca $M^H$ deyin. $A$'nın $A^H$ **Herbrand normal biçimi** (Herbrand normal form), önünde $A$'nın $\exists x_i$ niceleyicileri bulunan $M^H$ cümlesidir. Bir $\Gamma$ prenex cümleler kümesi için $\Gamma^H$, farklı cümleler için farklı yeni semboller alınarak, bunların Herbrand normal biçimlerinin kümesidir.
:::

Örneğin $(\forall x \, \exists y \, \forall z \, R(x, y, z))^H$, yeni bir $a$ sabiti ve yeni bir $f$ sembolüyle $\exists y \, R(a, y, f(y))$'dir. İçici cümlesinin [[herbrand-normal-form|Herbrand normal biçimi]] $\exists x \, (D(x) \to D(f(x)))$'tir. Bu, $P$ yerine $D$ ile @ex:focl-two-terms içindeki cümledir. Geçerlidir ve iki terime ihtiyacı vardır.

::: theorem thm:focl-herbrand-general (Her cümle için Herbrand teoremi) {lean="none: Herbrand's theorem is not in Mathlib"}
$\Gamma$ sonlu bir prenex cümleler kümesi olsun. $\Gamma^H$'nin dilini, hiç sabiti yoksa bir sabit ekleyerek alın. Şunlar denktir:

1. $\Gamma$ türetilebilir.
2. $\Gamma^H$ türetilebilir.
3. $\Gamma^H$'nin matrislerinin, birlikte geçerli olan sonlu sayıda kapalı örneği vardır.
:::

Her formülün denk bir prenex formülü vardır (@thm:fol-prenex), dolayısıyla teorem bütün cümleleri kapsar. 1'in 2'yi, 2'nin 3'ü ve 3'ün 1'i verdiğini gösteririz.

::: proof
*1'den 2'ye.* $\Gamma$'daki her $A$ için $\neg A, A^H$'yi türetmek yeter. O zaman $A$ cümleleri üzerindeki kesmeler, $\Gamma$'daki her $A$'nın yerine $A^H$'yi koyar. $A$, $Q_1 x_1 \dots Q_n x_n \, M$ olsun. $Q_i = \exists$ olan $i$'ler için yeni $z_i$ değişkenleri alın. $A_j$, $i \leq j$ olan her $x_i$'nin değiştirildiği $Q_{j+1} x_{j+1} \dots Q_n x_n \, M$ formülü olsun: $Q_i = \exists$ ise $x_i$'nin yerine $z_i$, $Q_i = \forall$ ise $z_k$ argümanlarıyla $f_i$ konur. $A_j^H$, önünde $i > j$ için $\exists x_i$ niceleyicileri bulunan ve öbür $x_i$ değişkenlerinin yerinde $z_i$ olan $M^H$ matrisi olsun. $j = n, n-1, \dots, 0$ için $\neg A_j, A_j^H$'yi türetiriz.

$j = n$ için sekuent $\neg B, B$ biçimindedir ve onu @lem:focl-identity türetir. Şimdi $j \geq 1$ olmak üzere $\neg A_j, A_j^H$ türetilmiş olsun. $Q_j = \exists$ ise $z_j$ terimiyle $\exists$ kuralı $\neg A_j, A_{j-1}^H$'yi çıkarır. O zaman $z_j$ ikinci formülde artık serbest değildir ve $\forall$ kuralı $\neg A_{j-1}, A_{j-1}^H$'yi çıkarır. $Q_j = \forall$ ise $A_j^H$ ve $A_{j-1}^H$ aynıdır. $\neg A_{j-1}$ formülü $\exists x_j$ ile başlar ve $f_j(\dots)$ terimiyle $\exists$ kuralı onu $\neg A_j$'den çıkarır. $j = 0$ için elimizde $\neg A, A^H$ vardır.

*2'den 3'e.* $\Gamma^H$'deki bütün formüller yalnızca $\exists$ niceleyicisini içerir. @thm:focl-cut-elimination ve @lem:focl-instances gereğince matrislerinin örneklerinden oluşan sonlu bir küme geçerlidir. Serbest değişkenlerin yerini bir sabit alır.

*3'ten 1'e.* $\Gamma$'nın türetilebilir olmadığını varsayalım. @cor:focl-complete gereğince $\Gamma$'daki bütün $A$'ların yanlış olduğu bir yapı vardır. O zaman $\neg A$ doğrudur ve $\neg A$'da, $A$'da $\exists x_i$ olan yerde $\forall x_i$, $\forall x_j$ olan yerde $\exists x_j$ vardır. Dolayısıyla $f_j$ sembolleri için, önceki $x_i$'lerin her seçimine cevap veren fonksiyonlar seçebiliriz: Bu değerlerle $\neg M^H$, $x_i$'lerin bütün değerleri için doğrudur. Bu fonksiyonları alan yapıda $\Gamma^H$'nin matrislerinin her örneği yanlıştır. Bu, 3 ile çelişir.
:::

3'ten 1'e giden ispat bir yapıdan geçer ve fonksiyonlar seçer. $\Gamma$'nın bir türetimini vermez. Aşağıdaki ispat verir.

::: proposition prop:focl-herbrand-finite (Sonlu araçlarla geri dönüş) {lean="none: Herbrand's theorem is not in Mathlib"}
$\Gamma$, $=$ sembolü içermeyen sonlu bir prenex cümleler kümesi olsun. $\Gamma^H$'nin matrislerinin birlikte geçerli olan kapalı örneklerinden bir program $\Gamma$'nın kesmesiz bir türetimini hesaplar.
:::

Önce içiciye bakalım. Geçerli örnekler $D(c) \to D(f(c))$ ve $D(f(c)) \to D(f(f(c)))$'dir. $f$ sembolü gitmelidir, çünkü $\Gamma$'da geçmez. $f(c)$ terimi yerine bir $a$ değişkeni, $f(f(c))$ yerine bir $b$ değişkeni yazar ve niceleyicileri içeriden başlayarak geri koyarız. $S$ içici cümlesi olsun.

| Sekuent, yukarıdan aşağıya | Adım |
| --- | --- |
| $D(c) \to D(a), \ D(a) \to D(b)$ | niceleyicisiz geçerli |
| $D(c) \to D(a), \ \forall y \, (D(a) \to D(y))$ | her, $b$ özdeğişkeniyle |
| $D(c) \to D(a), \ S$ | vardır, $a$ terimiyle |
| $\forall y \, (D(c) \to D(y)), \ S$ | her, $a$ özdeğişkeniyle |
| $S$ | vardır, $c$ terimiyle |

Sıra önemlidir. $a$ değişkeni ikinci formülde geçer, bu yüzden $a$'nın adımı beklemek zorundadır. $b$ değişkeni daha büyük terimin yerini tutar ve önce gidebilir.

::: proof
$I$ verilen örnekler kümesi olsun. Yeni $f_j$ sembollerinden biriyle başlayan kapalı bir terim bir *Herbrand terimi*dir. Her $s$ Herbrand terimi için farklı bir $v_s$ değişkeni seçin. Kapalı bir $t$ terimi için $t^\circ$, $t$'deki her en büyük $s$ Herbrand teriminin yerine $v_s$ konunca elde edilen terim olsun. $I$'nın bütün formüllerinde aynısını yapın. $I^\circ$ sonucu da geçerlidir: @lem:focl-axioms lemmasının (c) sonucu gereğince, $=$ sembolü içermeyen formüllerde geçerlilik yalnızca hangi atomların eşit olduğuna bağlıdır ve eşit atomlar eşit kalır.

$I$'daki bir örnek, $\Gamma$'daki bir $A = Q_1 x_1 \dots Q_n x_n \, M$ cümlesine ve $Q_i = \exists$ olan $x_i$'ler için kapalı $t_i$ terimlerine aittir. $Q_j = \forall$ için, argümanları $i < j$ koşulunu sağlayan $t_i$'lerden oluşan $f_j(\dots)$ terimine $s_j$ deriz. $0 \leq k \leq n$ için, düzeyi $k$ olan *kısmi örnek*, $i \leq k$ olan her $x_i$'nin yerinde $t_i^\circ$ ya da $v_{s_i}$ bulunan $Q_{k+1} x_{k+1} \dots Q_n x_n \, M$'dir. $n$ düzeyi $I^\circ$'nin formüllerini, $0$ düzeyi $A$'yı verir.

@lem:focl-quantifier-free gereğince bir türetimi olan geçerli $I^\circ$ sekuentiyle başlarız. Düzeyi $k \geq 1$ olan bir kısmi örnek bulunduğu sürece, bunlardan birinde bir düzey aşağı ineriz.

- $Q_k = \exists$ olan bir tane varsa onu alın ve $t_k^\circ$ terimiyle $\exists$ kuralını kullanın.
- Yoksa, kalan, düzeyi $k \geq 1$ olan bütün kısmi örnekler için $Q_k = \forall$'dır. $s_k$ teriminin sembol sayısı en büyük olan bir tane, bunların arasından da $k$'si en büyük olan bir tane alın. $v_{s_k}$ özdeğişkeniyle $\forall$ kuralını kullanın.

$s = s_k$ olmak üzere $v_{s}$'nin adımdan sonra serbest olmadığını göstermeliyiz. $v_s$'nin, terimleri $t'_i$ ve $s'_i$ olan bir $A'$ cümlesinin, düzeyi $k'$ olan bir kısmi örneğinde serbest olduğunu varsayalım. Bu ya başka bir kısmi örnektir ya da düzeyi $k' = k - 1$ olan yeni örnektir. $v_s$ iki yolla gelmiş olabilir.

Birincisi, $s$, $i \leq k'$ ve $Q'_i = \exists$ olmak üzere $t'_i$'nin bir parçası olabilir. Yeni örnek için $t_i$, $s$'nin bir argümanıdır, dolayısıyla $s$ onun bir parçası değildir. Başka bir örnek için $Q'_{k'} = \forall$'dır, dolayısıyla $i < k'$ ve $t'_i$, $s'_{k'}$'nin bir argümanıdır. O zaman, seçimimize aykırı olarak, $s'_{k'}$'nin sembolleri $s$'ninkilerden çoktur.

İkincisi, $s$, $i \leq k'$ olmak üzere $s'_i$'ye eşit olabilir. Farklı yerlerin sembolleri farklıdır, dolayısıyla $A' = A$ ve $i = k$'dir, argümanlar da eşittir. Yeni örnek dışlanır, çünkü orada $i \leq k - 1$'dir. Başka bir örnek için $k \leq k'$'dir. $s_k$'nin bütün argümanları $s'_{k'}$'nin argümanlarıdır, dolayısıyla $s'_{k'}$'de en az $s$'deki kadar sembol vardır. Seçimimiz gereğince $k' = k$. Ama o zaman iki kısmi örneğin bütün yerlerdeki terimleri aynıdır, yani ikisi aynı örnektir.

Demek ki her adım doğrudur. Düzeyler iner ve sonunda bütün formüller $\Gamma$'dadır. Zayıflatma, $\Gamma$'nın eksik formüllerini ekler.
:::

$=$ sembolü varken terimlerin yerine değişken koymak başarısız olabilir. Örneğin $f$ yeni bir sembol olsun. O zaman $c \neq d, f(c) = f(d)$ bir aksiyomdur, ama $c \neq d, a = b$ değildir. Bu yüzden sonlu bir ispat daha çok iş ister. Klasik teorilerde Skolemleştirme için bkz. [@avigad2022, Kısım 7.5].

## Aramanın hesaplanabilir sınırı yoktur

::: proposition prop:focl-no-bound (Terimler için hesaplanabilir bir sınır yoktur) {lean="none: this undecidability result is not in Mathlib"}
$A$ niceleyicisiz olsun. $\exists \vec x \, A$ cümlesi için bir *derinlik sınırı*, şu özelliği taşıyan bir $N$ sayısıdır: $\exists \vec x \, A$ geçerliyse $A$'nın, derinliği en çok $N$ olan terimlerle sonlu sayıda kapalı örneği birlikte geçerlidir. Hiçbir program böyle her cümle için bir derinlik sınırı hesaplamaz.
:::

::: proof
Böyle bir programın bulunduğunu varsayalım. $\varphi$, @thm:henk-church teoreminin sonlu dilinde bir cümle olsun. $\varphi$'nin bir prenex biçimini ve onun $\exists \vec x \, A$ Herbrand normal biçimini hesaplayın ve program $N$'yi versin. Derinliği en çok $N$ olan sonlu sayıda kapalı terim vardır. $A$'nın bu terimlerle bütün örneklerinin birlikte geçerli olup olmadığını @lem:focl-quantifier-free ile test edin. @thm:focl-herbrand-general gereğince cevap ancak ve ancak $\varphi$ geçerliyse “evet”tir. Dolayısıyla bir program bu dilin hangi cümlelerinin geçerli olduğuna karar verirdi ve @thm:henk-church bunu dışlar.
:::

## Skolem fonksiyonları

Herbrand normal biçimi, ispatlamak istediğimiz bir cümle içindir. Bir aksiyom için aynı fikrin yönü terstir. $\forall x \, \exists y \, R(x, y)$ aksiyomu her $x$ için bir $y$ nesnesinin sözünü verir. Ona $f(x)$ adını verebilir ve aksiyom yerine $\forall x \, R(x, f(x))$'i kullanabiliriz. Bu aksiyom evrenseldir, dolayısıyla @thm:focl-herbrand uygulanır. Ama yeni aksiyom eskisinden fazlasını söyler. $R$ hakkında daha çok şey ispatlayabilir mi?

::: definition def:focl-skolemization (Skolemleştirme) {lean="none: Mathlib has Skolem functions for all formulas of a language at once, but not for one formula"}
$\exists y \, \varphi$, bir $\mathcal{L}$ dilinin, serbest değişkenleri $\vec x$ olan bir formülü olsun. Onun için bir *Skolem fonksiyon sembolü*, argümanları $\vec x$ olan yeni bir $f_\varphi$ fonksiyon sembolüdür. Bunun *Skolem aksiyomu* şu cümledir:
$$ \forall \vec x \, \bigl( \exists y \, \varphi(\vec x, y) \to \varphi(\vec x, f_\varphi(\vec x)) \bigr). $$
$T$, $\mathcal{L}$'de bir teori olsun. $\mathcal{L}_0 = \mathcal{L}$ alın. $\mathcal{L}_{i+1}$, $\mathcal{L}_i$'nin henüz Skolem fonksiyon sembolü olmayan her $\exists y \, \varphi$ formülü için bir tane eklenmiş $\mathcal{L}_i$ olsun. $T$'nin $T^S$ **Skolemleştirme**si (Skolemization), $\mathcal{L}_i$ dillerinin birleşiminde, bütün bu sembollerin Skolem aksiyomları eklenmiş $T$'dir.
:::

F2'de bir Skolem fonksiyonu, bir yapı üzerinde bir fonksiyondu (@def:lsk-skolem-function). Burada $f_\varphi$ bir semboldür ve ne yaptığını bir aksiyom söyler. $\mathcal{L}_i$ dillerine ihtiyaç vardır, çünkü $f_\varphi$ içeren bir formülün kendi varlıksal niceleyicileri olabilir. $T^S$'de her formül niceleyicisiz bir formüle denktir: $\exists y \, \varphi$, $\varphi(\vec x, f_\varphi(\vec x))$'e denktir ve içeriden dışarıya doğru gidilir.

::: theorem thm:focl-skolem-conservative (Skolem fonksiyonları korunumludur) {lean="none: Mathlib has Skolem functions, but not this statement on theories"}
$T$, $\mathcal{L}$'de bir teori olsun.

1. Tek bir Skolem aksiyomu eklenmiş $T$ teorisi, $T$'nin korunumlu bir genişlemesidir (@def:hilp-conservative).
2. $T^S$ teorisi, $T$'nin korunumlu bir genişlemesidir.

Demek ki $\mathcal{L}$'nin, büyük teorinin ispatladığı her cümlesi $T$'nin bir teoremidir.
:::

::: proof
$\mathfrak{M}$, $T$'nin bir modeli olsun. Onu, ne evreni ne $\mathcal{L}$'nin sembollerini değiştirerek, büyük teorinin bir modeli yaparız.

Madde 1 için formül $\exists y \, \varphi(\vec x, y)$ olsun. Elemanlardan oluşan her $\vec m$ demeti için $f_\varphi(\vec m)$ olarak, varsa $\varphi(\vec m, b)$'nin doğru olduğu bir $b$ elemanını, yoksa herhangi bir elemanı seçin. Evren boş olmadığından bu yapılabilir. Skolem aksiyomu doğrudur. Madde 2 için bunu $\mathcal{L}_1$'in bütün yeni sembolleri için, sonra $\mathcal{L}_2$'ninkiler için yapar ve böyle sürdürürüz. Bütün seçimleri seçim aksiyomu yapar.

Şimdi büyük teori $\mathcal{L}$'nin bir $\psi$ cümlesini ispatlasın. Sağlamlık gereğince (@thm:fnd-soundness) $\psi$ genişletilmiş yapıda doğrudur ve $\psi$'de yeni sembol bulunmadığından $\mathfrak{M}$'de de doğrudur. Bu, $T$'nin her $\mathfrak{M}$ modeli için geçerlidir. Tamlık gereğince (@prop:henk-any-language) $T$, $\psi$'yi ispatlar.
:::

Bu ispat modellerden geçer. $\psi$'nin $T$'de bir ispatının var olduğunu gösterir ve verilen bir ispatı böyle bir ispata dönüştürmez. Bir durumda bunu da yapabiliriz. Bir $A$ prenex cümlesi için $A^S$ *Skolem biçimi* $\neg ((\neg A)^H)$ olsun. Her $\exists$ değişkeninin yerine, ondan önceki $\forall$ değişkenlerinin bir fonksiyonunu koyar ve bir evrensel cümledir. $T$, aksiyomları prenex olan bir teori, $\psi$ de prenex olsun ve $=$ geçmesin. Aksiyomların Skolem biçimlerinin $\psi$'yi ispatladığını varsayalım. O zaman $(\neg A)^H$ formüllerinden ve $\psi$'den oluşan bir sekuent türetilebilir ve @thm:focl-herbrand-general teoreminde 1'den 3'e giden adımlarla hepsinin Herbrand normal biçimleri için örnekler vardır. @prop:focl-herbrand-finite, $\neg A$ formüllerinin ve $\psi$'nin bir türetimini yapar ve bu, $\psi$'nin $T$'den bir ispatıdır. Bütün adımlar türetimler üzerinde sonlu işlemlerdir.

::: pitfall pit:focl-skolem-schema (Aksiyom şemaları büyümez)
$T^S$'de $T$'nin aksiyomları oldukları gibi kalır. $T$'nin, $\mathcal{L}$'nin her formülü için bir aksiyom veren bir şeması varsa Skolem sembollü formüller şemadan aksiyom almaz. Bu, değiştirme şeması bulunan ZF'de fark yaratır. Değiştirmenin Skolem sembollü formüller için de geçerli olduğunu varsayalım. Boş olmayan kümelerden oluşan bir $u$ kümesi için, $\exists y \, (y \in x)$'in $f$ sembolü her $x \in u$'nun bir elemanını verir ve değiştirme $(x, f(x))$ ikililerinin kümesini oluşturur. Bu, seçim aksiyomudur. Ama ZF tutarlıysa onu ispatlamaz [@cohen1963]. Demek ki bu daha büyük teori ZF üzerinde korunumlu değildir.
:::

::: check chk:focl-skolem
1. $\forall x \, \exists y \, \forall z \, \exists w \, R(x, y, z, w)$'nin Herbrand normal biçimini verin.
2. İçici tablosunda iki “her” adımının yerlerini değiştirin. O zaman hangi adım yanlış olur?
3. $\exists y \, \varphi$'nin Skolem aksiyomu, $\exists y \, \varphi$'nin bütün $\vec x$'ler için yanlış olduğu bir yapıda doğrudur. Neden?
4. @thm:focl-skolem-conservative teoreminin hangi kısmının burada türetimleri değiştiren bir ispatı vardır ve hangi koşullar altında?
:::

---
title: Valiant teoremi
source: content/D14-computational-complexity/07-counting-complexity/03-shrp-valiant.md
source_hash: "eadba6be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

L. G. Valiant 1979'da permanentın $\mathrm{\#P}$ içindeki her fonksiyon kadar zor olduğunu ispatladı [@valiant1979]. Bu kısım bunu tam sayı elemanlar için, @sec:shrp-zero-one ise $0$ ve $1$ elemanları için ispatlar.

::: theorem thm:shrp-valiant (Valiant, tam sayı elemanlar) {lean="none: Mathlib has the permanent, but no reductions in polynomial time"}
$\varphi$, $n$ değişkenli ve her biri üç literalli $m \geq 1$ tümceli bir formül olsun ve $s$ onu sağlayan atamaların sayısı olsun. En çok $19m + n$ satırlı, elemanları $\{-1, 0, 1, 2, 3\}$ içinde olan ve
$$ \operatorname{perm} M_\varphi = 4^{3m} \, s . $$ {#eq:shrp-valiant}
eşitliğini sağlayan bir $M_\varphi$ kare matrisi polinom zamanda hesaplanabilir. Demek ki tam sayı matrislerin permanentı #P-zordur.
:::

Bu teoremde bir tümce bir literali iki kez ya da bir değişkeni ve onun değillemesini içerebilir. Böylece $x \vee y \vee y$ iki literalli bir tümcenin yerini tutabilir. $n$ sayısı, hiçbir tümcede geçmeyenler de dahil bütün değişkenleri sayar.

@prop:shrp-covers gereğince, döngü örtülerinin toplam ağırlığı $4^{3m} s$ olan yönlü bir çizgeye ihtiyacımız vardır.

1. Bir değişkenin çizgesinin tam olarak iki döngü örtüsü vardır: “doğru” ve “yanlış”.
2. Bir tümcenin çizgesinin, her literal için bir tane olmak üzere üç özel yayı vardır. Üçünün birden seçilmesi dışında, özel yayların her seçimi için bir döngü örtüsü vardır.
3. Bir kavşak, bir tümcenin özel bir yayını bir değişkenin bir yayına bağlar. Toplam ağırlıkta yalnızca bu iki yaydan tam olarak birini kullanan örtüler sayılır ve kavşak onların ağırlığını $4$ ile çarpar.
4. Demek ki sayılan bir örtü bir atamadır ve kullandığı özel yaylar yanlış literallere aittir. Hiçbir tümcenin üç yanlış literali olamaz.

## Değişkenler ve tümceler

$x$ literali $\varphi$ içinde $p$ yerde, $\neg x$ ise $q$ yerde geçsin. Bir tümce $x$'i iki kez içeriyorsa bunlar iki yerdir. $x$'in *değişken çizgesinin* bir taban köşesi ve bu köşeden geçen iki döngüsü vardır (@fig:shrp-variable). *Doğru döngüsünün*, $x$'in her yeri için bir tane olmak üzere $p$ yayı vardır. *Yanlış döngüsünün*, $\neg x$'in her yeri için bir tane olmak üzere $q$ yayı vardır. Taban dışındaki bütün köşelerin ilmekleri vardır. $p = 0$ ise doğru döngüsü, tabanda hiçbir yere ait olmayan bir ilmektir ve aynısı $q = 0$ için de geçerlidir. $p = 1$ için döngü yine tabanda bir ilmektir, ama o yere aittir.

::: figure fig:shrp-variable {fig=d14-shrp-variable width=1}
$p = 3$ ve $q = 2$ olan bir değişkenin çizgesi ve iki döngü örtüsü. Tabanın ilmeği yoktur.
:::

::: lemma lem:shrp-variable (İki örtü) {lean="none: a small graph; the proof is one paragraph"}
Bir değişken çizgesinin tam olarak iki döngü örtüsü vardır. Biri, doğru döngüsünden ve yanlış döngüsü üzerindeki ilmeklerden, öbürü ise yanlış döngüsünden ve doğru döngüsü üzerindeki ilmeklerden oluşur.
:::

::: proof
Örtü, tabandan çıkan bir yay içerir. Bu, doğru döngüsünün ilk yayı olsun. Döngünün tek bir yayı olmadıkça bu yayın sonu taban değildir, bu yüzden bu son köşe ilmeğini kullanmaz ve örtü döngünün bir sonraki yayını içerir. Bu, tabana ulaşılana kadar sürer. Artık yanlış döngüsü üzerindeki bir köşeye tabandan ulaşılamaz. Böylece bunların birincisi ilmeğini kullanır, sonra ikincisi, ve böyle devam eder. Döngülerin yerleri değiştirildiğinde de aynısı geçerlidir.
:::

*Tümce çizgesinin* köşeleri $1, 2, 3$ ve bir merkez olan $4$'tür. İç yayları $1 \to 2$ ve $2 \to 1$ ile $i = 1, 2, 3$ için $i \to 4$ ve $4 \to i$ yaylarıdır. Ayrıca üç dış yay vardır: $1$'den $2$'ye $e_1$, $2$'den $3$'e $e_2$ ve $3$'ten $1$'e $e_3$ (@fig:shrp-clause).

::: figure fig:shrp-clause {fig=d14-shrp-clause width=0.95}
Solda: iç yayları siyah ve üç dış yayı renkli olarak bir tümcenin çizgesi. Sağda: $e_2$'yi içeren ve başka dış yay içermeyen tek döngü örtüsü.
:::

::: lemma lem:shrp-clause (Biri dışında her seçim) {lean="none: a table with eight rows for a graph with four vertices"}
$F \neq \{e_1, e_2, e_3\}$ olan her $F \subseteq \{e_1, e_2, e_3\}$ kümesi için, tümce çizgesinin dış yayları $F$ içindekiler olan tam olarak bir döngü örtüsü vardır. Üçünü birden içeren örtü yoktur.
:::

::: proof
Bir örtü üç dış yayı da içeriyorsa, bunlar $1, 2, 3$'ten geçen bir döngü oluşturur. O zaman merkezin bir ilmeği olmalıdır, ama yoktur. Öbür yedi kümenin tablosu @exr:shrp-clause-table alıştırmasıdır. Bir durumu, $F = \{e_2\}$ durumunu gösteriyoruz. $3$ köşesine $2$'den $e_2$ ile ulaşılır. Onun tek iç yayı $4$'e gider. $1$ köşesinden $1 \to 2$ ya da $1 \to 4$ ile çıkılmalıdır. Ama $4$'e zaten $3$'ten ulaşılmıştır, bu yüzden bu yay $1 \to 2$'dir ve $4 \to 1$ döngüyü kapatır.
:::

Bütün değişken çizgelerini ve bütün tümce çizgelerini bir arada alırız ve bu çizgeye $G_0$ deriz. $\varphi$ içindeki $3m$ yerin her biri $G_0$'da bir yay çifti verir: tümcesinin bir $e$ dış yayı ve değişkeninin bir $f$ yayı. Hiçbir yay iki çifte ait değildir.

::: lemma lem:shrp-good-covers (Atamalar örtülerdir) {lean="none: a bijection between assignments and covers of a graph from a formula"}
$G_0$'ın, her çiftin tam olarak bir yayını içeren döngü örtülerinin sayısı $s$'dir.
:::

::: proof
$C$ böyle bir örtü olsun. @lem:shrp-variable gereğince her değişkenin doğru döngüsünü ya da yanlış döngüsünü içerir. Bu, bir atama tanımlar. Bir yerin $f$ yayı ancak ve ancak bu yerdeki literal doğruysa $C$ içindedir. Demek ki $C$, $e$ dış yayını ancak ve ancak literal yanlışsa içerir. @lem:shrp-clause gereğince hiçbir tümcenin üç yanlış literali yoktur, dolayısıyla atama $\varphi$'yi sağlar. Tersine, sağlayan bir atama örtüyü değişken çizgelerinde belirler, böylece kullanılan dış yayları da belirler. Her tümcede bunlar üçünün hepsi değildir, bu yüzden örtüyü sürdürmenin tam olarak bir yolu vardır.
:::

## Kavşak

Şimdi her çiftin yerine, köşeleri $1, 2, 3, 4$ ve ağırlıkları aşağıdaki gibi olan bir çizge koyarız:
$$ X = \begin{pmatrix} 0 & 1 & -1 & -1 \\ 1 & -1 & 1 & 1 \\ 0 & 1 & 1 & 2 \\ 0 & 1 & 3 & 0 \end{pmatrix} . $$ {#eq:shrp-junction}
Çift, $u$'dan $u'$'ne giden $e$ ile $v$'den $v'$'ne giden $f$'den oluşsun. İki yayı da çıkarın. $e$ yerine $u \to 1$ ve $4 \to u'$ yaylarını, $f$ yerine de $v \to 4$ ve $1 \to v'$ yaylarını ekleyin; hepsinin ağırlığı $1$'dir (@fig:shrp-junction). Böylece $e$'nin yolu kavşağa $1$'den girer ve $4$'ten çıkar, $f$'nin yolu ise öbür yönde gider.

::: figure fig:shrp-junction {fig=d14-shrp-junction width=0.95}
İki yayın yerinde bir kavşak. Birinci yolun yayları renklidir, ikinci yolunkiler kesiklidir. Sayılar $X$ içindeki ağırlıklardır.
:::

Bir döngü örtüsü dışarıdaki hangi yayları kullanabilir? $I \subseteq \{1, 4\}$, kavşağın köşelerinden örtünün dışarıdan girdiklerinin kümesi, $O \subseteq \{1, 4\}$ de örtünün dışarıya çıktığı köşelerin kümesi olsun. $O$ içindeki köşelerin çıkan yayı, $I$ içindeki köşelerin de giren yayı bellidir. Böylece örtü, kavşağın içinde, $O$ içinde olmayan her satırda ve $I$ içinde olmayan her sütunda $X$'in bir elemanını seçer. Bu seçimlerin toplam ağırlığı, $X$'ten $O$ içindeki satırların ve $I$ içindeki sütunların çıkarılmasıyla elde edilen $X(O; I)$ matrisinin permanentıdır. $|O| \neq |I|$ ise böyle bir seçim yoktur. Altı durum kalır:

| Örtünün yaptığı | $O$ | $I$ | $\operatorname{perm} X(O; I)$ |
| --- | --- | --- | --- |
| dışarıdaki yayları kullanmaz | $\emptyset$ | $\emptyset$ | $0$ |
| $e$'nin yolunu kullanır | $\{4\}$ | $\{1\}$ | $4$ |
| $f$'nin yolunu kullanır | $\{1\}$ | $\{4\}$ | $4$ |
| $u$'dan $v'$'ne gider | $\{1\}$ | $\{1\}$ | $0$ |
| $v$'den $u'$'ne gider | $\{4\}$ | $\{4\}$ | $0$ |
| dışarıdaki dört yayın hepsini kullanır | $\{1, 4\}$ | $\{1, 4\}$ | $0$ |

::: example ex:shrp-junction (Altı koşuldan ikisi)
$e$'nin yolu için $4$ satırını ve $1$ sütununu çıkarın ve birinci satıra göre açın:
$$ \operatorname{perm} \begin{pmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ 1 & 1 & 2 \end{pmatrix} = 1 \cdot (2 + 1) - 1 \cdot (-2 + 1) - 1 \cdot (-1 + 1) = 3 + 1 - 0 = 4 . $$
Dışarıdaki dört yayın hepsi kullanılıyorsa $2$ ve $3$ satırları ile sütunları kalır ve $\operatorname{perm} \begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix} = -1 + 1 = 0$ olur.
:::

::: pitfall pit:shrp-junction-weight (Kötü örtüler vardır)
Kavşak kötü durumları yasaklamaz. $u$'dan $v'$'ne giden bazı örtülerin ağırlıkları $0$'dan farklıdır. Yalnızca bu ağırlıkların toplamı $0$'dır.
:::

## Bütün kavşaklar bir arada

::: proof {of=thm:shrp-valiant}
$G$, $3m$ değiştirmenin hepsi yapıldıktan sonra $G_0$ çizgesi olsun. $G$'nin bir yayı kavşaklardan birinin içinde değilse ona dışarıdaki yay deriz. $G$'nin döngü örtülerini, dışarıdaki yaylarının $E$ kümesine göre sınıflandırın. $E$, kavşakların dışındaki her köşenin $E$ içindeki tam olarak bir yayın başı ve tam olarak bir yayın sonu olduğu bir küme olsun. $j$ numaralı kavşakta $E$, $O_j$ ve $I_j$ kümelerini belirler. Farklı kavşakların içindeki seçimler birbirine bağlı değildir ve dışarıdaki bütün yayların ağırlığı $1$'dir. Demek ki kümesi $E$ olan örtülerin toplam ağırlığı şudur:
$$ \prod_{j=1}^{3m} \operatorname{perm} X(O_j; I_j) , $$
burada $|O_j| \neq |I_j|$ olan bir çarpan $0$'dır. Tabloya göre, en az bir kavşak $e$'nin ya da $f$'nin yoluyla kullanılmıyorsa bu değer $0$'dır. Aksi hâlde $4^{3m}$'dir.

İkinci türden $E$ kümeleri, $G_0$'ın her çiftin tam olarak bir yayını içeren örtülerine birebir karşılık gelir. $u \to 1$ ve $4 \to u'$ yerine $e$'yi, $v \to 4$ ve $1 \to v'$ yerine de $f$'yi koyun. @lem:shrp-good-covers gereğince bunlardan $s$ tane vardır. Demek ki $G$'nin bütün döngü örtülerinin toplam ağırlığı $4^{3m} s$'dir. @prop:shrp-covers gereğince bu, $G$'nin $M_\varphi$ matrisinin permanentıdır.

*Büyüklük.* Kavşaklarda $4 \cdot 3m$, tümce çizgelerinde $4m$ köşe vardır. Bir değişken çizgesinin $1 + \max(p - 1, 0) + \max(q - 1, 0) \leq 1 + p + q$ köşesi vardır. $p + q$'nun bütün değişkenler üzerindeki toplamı $3m$'dir, dolayısıyla $G$'nin en çok $12m + 4m + 3m + n = 19m + n$ köşesi vardır.

*Elemanlar.* Kavşakların dışındaki iki farklı köşe arasında en çok bir yay vardır ve kavşak dışında $2$ elemanı yalnızca hiçbir tümcede bulunmayan bir değişken için ortaya çıkar: tabanının iki ilmeği vardır. Öbür bütün elemanlar $0$, $1$ ya da $X$'in elemanlarıdır.

*Zorluk.* $f \in \mathrm{\#P}$ olsun. @thm:shrp-sharp-sat gereğince $x$'ten, sağlayan $f(x)$ ataması ve üç literalli $m \geq 1$ tümcesi olan bir $\varphi$ formülü hesaplarız. $\operatorname{perm} M_\varphi$ için bir soru ve $4^{3m}$ ile bir bölme $f(x)$'i verir.
:::

::: example ex:shrp-valiant-small (Bir tümce ve iki tümce)
$x_1 \vee x_2 \vee x_3$ formülü için $m = 1$ ve $s = 7$'dir. Her değişken için $p = 1$ ve $q = 0$'dır, dolayısıyla çizgesi tek bir köşedir. Matrisin $12 + 4 + 3 = 19$ satırı vardır ve permanentı $4^3 \cdot 7 = 448$'dir.

$(x_1 \vee x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2 \vee x_3)$ formülü sekiz atamanın ikisi için yanlıştır: birinci tümce $0, 0, 0$ için, ikincisi $1, 1, 0$ için. $x_3$ değişkeni için $p = 2$'dir, dolayısıyla çizgesinin iki köşesi vardır. Matrisin $24 + 8 + 4 = 36$ satırı vardır ve permanentı $4^6 \cdot 6 = 24\,576$'dır.
:::

Bir formül sağlanabilir değilse matrisinin permanentı $0$'dır. Demek ki tam sayı matrisler için “$\operatorname{perm} M = 0$ mıdır?” sorusu bile $\mathrm{3SAT}$'ın tümleyeni kadar zordur.

::: check chk:shrp-valiant
1. Kuruluş, tek değişkeni $x_1$ olan $x_1 \vee x_1 \vee x_1$ formülü için ne verir? $p$'yi, $q$'yu, satır sayısını ve permanentı bulun.
2. @thm:shrp-valiant ispatında permanentın yerini neden determinant alamaz?
3. $\operatorname{perm} X$ değerini birinci sütuna göre bir açılımla hesaplayın.
:::

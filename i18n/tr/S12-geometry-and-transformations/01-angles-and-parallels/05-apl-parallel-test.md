---
title: Paralel doğrular için test
source: content/S12-geometry-and-transformations/01-angles-and-parallels/05-apl-parallel-test.md
source_hash: "9c4bd77a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son kısım paralel doğrulardan eşit açılara gitti. Şimdi ters yöne gidiyoruz. Bir marangoz iki doğruyu sonsuza kadar izleyip kesişip kesişmediklerine bakamaz ama iki açıyı ölçebilir. İç ters açılar eşitse doğrular paralel midir?

## Test

::: theorem thm:apl-parallel-test (Paralel doğrular için test)
Bir kesen, birbirinden farklı iki doğruyu keser. İki iç ters açı eşitse bu iki doğru paraleldir.
:::

İspat bir yarım dönüş kullanır. Yarım dönüş, $180^\circ$ kadar bir dönüştür. Düzlemin hareketlerinden biridir (@fig:s12-front-moves) ve Bölüm 4 onu inceler. Burada $M$ noktası etrafındaki yarım dönüş hakkında üç bilgiye ihtiyacımız var. Yarım dönüş her doğruyu bir doğruya götürür ve her açının ölçüsünü korur. Her $X$ noktasını, $M$'nin $XX'$ doğru parçasının orta noktası olduğu $X'$ noktasına götürür. Yani $M$'den geçen bir doğrunun noktası o doğru üzerinde kalır, doğrunun bir tarafındaki nokta ise öbür tarafa geçer.

::: proof
$t$ keseni, $l$ doğrusunu $A$'da ve $m$ doğrusunu $B$'de kessin ve iç ters açılar eşit olsun. Öbür iç ters açı çifti bu ikisinin bütünleridir, bu yüzden onlar da eşittir.

$l$ ve $m$ doğrularının @fig:apl-half-turn içindeki gibi bir $P$ noktasında kesiştiğini varsayalım. $P$ noktası $t$ üzerinde değildir, çünkü $l$, $t$ ile yalnızca $A$'da, $m$ ise $t$ ile yalnızca $B$'de kesişir ve $A$ ile $B$ farklıdır. $A$'daki açının $P$ tarafında olduğu iç ters açı çiftini alın. $M$, $AB$ doğru parçasının orta noktası olsun ve bütün şekli $M$ etrafında yarım tur döndürün.

Dönüş $A$'yı $B$'ye, $B$'yi $A$'ya götürür, bu yüzden $t$'yi kendi üzerine götürür. $A$'dan $P$'ye giden ışını, $t$'nin öbür tarafında $B$'den çıkan bir ışına götürür ve bu ışın $BA$ ile aynı açıyı yapar. $B$'deki iç ters açı aynı ölçüdedir ve aynı taraftadır, bu yüzden @sec:apl-crossing içindeki açıölçer bilgisine göre yeni ışın $m$'nin bir ışınıdır. Yani dönüş $l$'yi $m$ üzerine götürür. Aynı biçimde $m$'yi $l$ üzerine götürür.

$P$ noktası $l$ üzerinde ve $m$ üzerindedir. Bu yüzden dönüş onu $m$ üzerinde ve $l$ üzerinde olan bir $P'$ noktasına götürür. $P'$ noktası $t$'nin öbür tarafındadır, bu yüzden $P$ değildir. O zaman birbirinden farklı $l$ ve $m$ doğrularının $P$ ve $P'$ olmak üzere iki ortak noktası olur. Bu olamaz, çünkü iki farklı noktadan yalnızca bir doğru geçer. Demek ki $l$ ve $m$ doğrularının ortak noktası yoktur ve paraleldirler.
:::

::: figure fig:apl-half-turn {fig=s12-apl-half-turn width=0.9}
$l$ ve $m$ doğruları $P$'de kesişseydi, $M$ etrafındaki yarım dönüş $l$ ile $m$'yi birbiriyle değiştirir ve $P$'yi ikinci bir ortak nokta olan $P'$'ye götürürdü. Şekil, olamayacak bir durumu gösteriyor.
:::

Bu, olmayana ergi yoluyla ispattır. Doğruların kesiştiğini varsaydık ve olamayacak bir sonuca ulaştık, bu yüzden varsayım yanlıştır.

::: corollary cor:apl-test-forms (İki test daha)
Bir kesen, birbirinden farklı iki doğruyu keser. İki yöndeş açı eşitse ya da iki karşı durumlu açının toplamı $180^\circ$ ise bu iki doğru paraleldir.
:::

::: proof
İki yöndeş açı eşit olsun, ikisi de $x$ olsun. Bunlardan biri iki doğrunun dışında kalır. Ona ters açı olan açı da $x$'tir. Bu açı doğruların arasında, kesenin öbür tarafında yer alır, bu yüzden çiftin öbür açısına iç terstir. Yani iki iç ters açı eşittir ve test paralel doğruları verir.

Şimdi iki karşı durumlu açı $y$ ve $180^\circ - y$ olsun. $y$'nin bulunduğu kesişimde, doğruların arasındaki öbür açı $180^\circ - y$'dir, çünkü bu iki açı bir doğru üzerindedir. Bu açı, öbür kesişimdeki $180^\circ - y$ açısına iç terstir. Yine test paralel doğruları verir.
:::

Temel bilgi ile test birbirinin karşıtıdır. Temel bilgi paralel doğrulardan eşit açılara gider, test ise eşit açılardan paralel doğrulara gider. “Eğer” ile “o zaman” yer değiştirmiş bir önermeye, o önermenin karşıtı denir. Doğru bir önermenin karşıtı yanlış olabilir, bu yüzden testin kendi ispatına ihtiyacı vardı.

## Bir noktadan geçen tek bir paralel

::: theorem thm:apl-one-parallel (Bir noktadan geçen tek paralel)
$l$ bir doğru olsun ve $P$, $l$ üzerinde olmayan bir nokta olsun. O zaman $P$'den geçen ve $l$'ye paralel olan tam olarak bir doğru vardır.
:::

::: proof
@fig:apl-one-parallel içindeki gibi $l$ üzerinde bir $A$ noktası seçin ve $t$, $P$ ile $A$'dan geçen doğru olsun. $x$, $t$'nin $A$'da $l$ ile yaptığı açılardan biri olsun.

Bir paralel vardır. Açıölçer bilgisine göre, $P$'den çıkan ve $t$ ile yöndeş konumda $x$ açısını yapan bir ışın vardır. $m$ bu ışının doğrusu olsun. $m$ doğrusu $l$ değildir, çünkü $P$, $m$ üzerindedir ve $l$ üzerinde değildir. $m$ ile $l$'nin yöndeş açıları eşittir, bu yüzden @cor:apl-test-forms uyarınca $m$, $l$'ye paraleldir.

Yalnızca bir paralel vardır. $n$, $P$'den geçen ve $l$'ye paralel olan bir doğru olsun. O zaman $n$, $t$ değildir, çünkü $t$, $l$ ile $A$'da kesişir. Yani $t$, $l$ ile $n$'nin kesenidir. Temel bilgiye göre $n$'nin $P$'deki yöndeş konumdaki açısı $x$'tir. Açıölçer bilgisine göre $P$'den çıkan ve $t$'nin bu tarafında $t$ ile $x$ açısını yapan yalnızca bir ışın vardır. Bu yüzden $n$ ve $m$ bu ışını paylaşır ve $n = m$ olur.
:::

::: figure fig:apl-one-parallel {fig=s12-apl-one-parallel width=0.85}
$P$'den geçen $m$ doğrusu, $t$ ile $l$'nin yaptığı yöndeş açı $x$'in aynısını yapar, bu yüzden $m \parallel l$. $P$'den geçen başka her $n$ doğrusu farklı bir açı yapar ve $l$ ile kesişir.
:::

@fig:apl-slide içindeki gönye, ispattaki $m$ doğrusunu çizer: cetveli $t$ boyunca koyun, gönyeyi $A$'dan $P$'ye kaydırın ve çizin. Bölüm 3'te aynı paraleli cetvel ve pergelle çizeceksiniz.

## Dikmeler ve paraleller

::: corollary cor:apl-two-perpendiculars (Bir doğruya iki dikme)
Aynı doğruya dik olan, birbirinden farklı iki doğru paraleldir.
:::

::: proof
$m$ ve $n$, @fig:apl-perps (a)'daki gibi $l$'ye dik olan farklı doğrular olsun. Bunlar $l$'yi aynı noktada kesmez, çünkü $l$ üzerindeki bir noktada $l$'ye yalnızca bir dikme çizilebilir (@prop:apl-one-perpendicular). Yani $l$, $m$ ile $n$'nin kesenidir. İki kesişimdeki yöndeş açıları ikisi de $90^\circ$'dir, bu yüzden @cor:apl-test-forms uyarınca $m \parallel n$.
:::

::: figure fig:apl-perps {fig=s12-apl-perps width=0.95}
(a) $l$'ye dik olan iki doğru paraleldir. (b) $P$'den $l$'ye inen dikme, $l$ üzerindeki bir $A$ noktasındaki $k$ dikmesine $P$'den çizilen paraleldir. (c) $a$ ve $b$ doğruları $P$'de kesişseydi, $P$'den $c$'ye iki paralel olurdu.
:::

$m$ doğrusu $l$ doğrusuna dik olduğunda $m \perp l$ yazarız.

::: proposition prop:apl-one-perpendicular-through (Bir noktadan geçen tek dikme)
$l$ bir doğru ve $P$ bir nokta olsun. $P$'den geçen ve $l$'ye dik olan tam olarak bir doğru vardır.
:::

::: proof
$P$, $l$ üzerindeyse bunu @prop:apl-one-perpendicular verir. $P$, $l$ üzerinde olmayan bir nokta olsun.

Bir dikme vardır. @fig:apl-perps (b)'deki gibi $l$ üzerinde bir $A$ noktası ve $l$'ye $A$'da dik olan $k$'yı seçin. $P$, $k$ üzerindeyse aradığımız doğru $k$'dır. Değilse $m$, @thm:apl-one-parallel uyarınca $P$'den $k$'ya çizilen paralel olsun. $A$ noktası $k$ üzerindedir, bu yüzden $m$ üzerinde değildir. $l$, $m$ ile kesişmeseydi, $l$ ve $k$ ikisi de $m$'ye paralel olan ve $A$'dan geçen iki farklı doğru olurdu ve @thm:apl-one-parallel bunun olamayacağını söyler. Demek ki $l$, $m$'yi keser ve $l$, $k$ ile $m$'nin kesenidir. Temel bilgiye göre $m$'nin $l$ ile yaptığı açı yöndeş açı olan $90^\circ$'dir, yani $m \perp l$.

Yalnızca bir tane vardır. $P$'den geçen ve $l$'ye dik olan iki farklı doğru @cor:apl-two-perpendiculars uyarınca paralel olurdu. Ama onlar $P$'de kesişir ve paralel doğrular hiç kesişmez.
:::

İspat genel bir bilgi gösterir: iki paralel doğrudan birini kesen bir doğru öbürünü de keser. Kesmeseydi, aynı noktadan öbür doğruya iki paralel olurdu.

::: corollary cor:apl-parallel-transitive (Bir doğruya iki paralel)
$a \parallel c$ ve $b \parallel c$ ise ve $a$ ile $b$ farklı doğrularsa $a \parallel b$.
:::

::: proof
$a$ ve $b$ doğrularının @fig:apl-perps (c)'deki gibi bir $P$ noktasında kesiştiğini varsayalım. $P$ noktası $c$ üzerinde değildir, çünkü $a$, $c$ ile kesişmez. O zaman $a$ ve $b$, $P$'den geçen ve $c$'ye paralel olan iki farklı doğru olur. Bu @thm:apl-one-parallel uyarınca olamaz. Demek ki $a$ ve $b$ kesişmez ve $a \parallel b$.
:::

## Paralel doğrular arasında kırık bir yol

::: example ex:apl-zigzag (Bir kırılmadaki açı)
@fig:apl-zigzag içinde $l \parallel m$ ve $P$ noktası bunların arasında yer alıyor. $PC$ doğru parçası $C$'de $l$ ile $40^\circ$, $PE$ doğru parçası $E$'de $m$ ile $30^\circ$ yapıyor. $\angle CPE$ açısını bulun.

Şekilde $P$'den geçen bir kesen yok, bu yüzden bir doğru çizeriz. $k$, @thm:apl-one-parallel uyarınca $P$'den geçen ve $l$'ye paralel olan doğru olsun. @cor:apl-parallel-transitive uyarınca $k$, $m$'ye de paraleldir. $PC$ doğrusu $l$ ile $k$'nın kesenidir ve $PC$ ile $k$ arasındaki $P$'deki açı, $C$'deki $40^\circ$'lik açıya iç terstir. Yani @thm:apl-alternate uyarınca o da $40^\circ$'dir. Aynı biçimde $k$ ile $PE$ arasındaki $P$'deki açı, $E$'deki $30^\circ$'lik açıya iç terstir, bu yüzden $30^\circ$'dir. Bu iki açı birlikte $\angle CPE$'yi oluşturur, yani $\angle CPE = 40^\circ + 30^\circ = 70^\circ$.
:::

::: figure fig:apl-zigzag {fig=s12-apl-zigzag width=0.6}
İki paralel doğru arasında kırık bir yol. $P$'den geçen kesikli $k$ doğrusu $l$ ve $m$'ye paraleldir ve $P$'deki açıyı $40^\circ$ ile $30^\circ$'ye böler.
:::

Sorunun vermediği ve çözen kişinin çizdiği $k$ gibi bir doğruya yardımcı doğru denir. Bölüm 2, her üçgenin açılarının toplamının $180^\circ$ olduğunu ispatlamak için aynı türden bir yardımcı doğru kullanır.

::: check chk:apl-parallel-test
1. Bir kesen, iki doğruyla $57^\circ$ ve $57^\circ$'lik iç ters açılar yapıyor. Doğrular paralel mi? Hangi sonucu kullanırsınız?
2. Bir kesen, iki doğruyla $88^\circ$ ve $93^\circ$'lik karşı durumlu açılar yapıyor. Doğrular paralel mi? Kesenin hangi tarafında kesişirler?
3. “Bir şekil kareyse dört dik açısı vardır.” cümlesinin karşıtını yazın. Karşıtı doğru mu?
4. @fig:apl-zigzag içinde $C$ ve $E$'deki açılar $55^\circ$ ve $25^\circ$ oluyor. $\angle CPE$'yi bulun.
:::

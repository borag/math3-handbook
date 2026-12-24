---
title: Aralıklar
source: content/D14-computational-complexity/01-time-hierarchy/07-tihi-gap.md
source_hash: "f46fd077"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Saat olmadan hiyerarşi teoremi yanlıştır. Öyle hesaplanabilir $t$ sınırları vardır ki $2^{t(n)}$ zamanı, $t(n)$ zamanından daha fazla kümeye karar vermez. Bu sonuç, onu 1964 ve 1972 yıllarında birbirinden bağımsız olarak bulan B. A. Trakhtenbrot [@trakhtenbrot1964] ile A. Borodin'e [@borodin1972] atfedilir.

Sabit bir $n$ uzunluğu için, ilk $n$ makineye $n$ uzunluğundaki bütün kelimeler üzerinde bakın. Bunlar $n \, 2^n$ çalıştırmadır ve her birinin durduğu en çok bir zaman vardır. Sonlu sayıda zaman büyük aralıklar bırakır ve $t(n)$'yi bir aralığın sol ucuna koyarız.

::: theorem thm:tihi-gap (Aralık teoremi) {lean="none: Mathlib has no list of running times"}
$r \colon \mathbb{N} \to \mathbb{N}$ hesaplanabilir olsun ve $r(m) \geq m$ sağlansın. Öyle hesaplanabilir bir $t$ fonksiyonu vardır ki $t(n) \geq n + 1$ olur ve her $M$ makinesi için, sonlu sayıda kelime dışında bütün $x$ kelimelerinde şu özellik sağlanır. $M$, $x$ üzerinde $r(t(|x|))$ adım içinde duruyorsa, $x$ üzerinde $t(|x|)$ adım içinde durur. Bu teoreme [[gap-theorem-complexity|**Borodin aralık teoremi**]] (gap theorem of Borodin) denir.
:::

::: proof
$n$'yi sabit tutalım ve $a_0 = n + 1$ ile $a_{j+1} = r(a_j) + 1$ sayılarını tanımlayalım. Bu sayılar artar, çünkü $r(a_j) \geq a_j$. $j \geq 0$ için $I_j = \{ s : a_j < s \leq r(a_j) \}$ aralıkları ayrıktır ve bazıları boş olabilir. $M_1, \dots, M_n$ makinelerinden hiçbiri $n$ uzunluğundaki bir kelime üzerinde, $s \in I_j$ olmak üzere, tam $s$ adım sonra durmuyorsa $I_j$'ye *serbest* diyelim. $n$ makine ve $2^n$ kelime vardır. Bu yüzden en çok $n \, 2^n$ aralık serbest değildir ve $I_0, \dots, I_{n 2^n}$ aralıklarından en az biri serbesttir. $I_j$'nin serbest olduğu en küçük $j$ için $t(n) = a_j$ olsun.

*$t$ fonksiyonu hesaplanabilirdir.* $I_j$'yi test etmek için $M_1, \dots, M_n$ makinelerini $n$ uzunluğundaki bütün kelimeler üzerinde $r(a_j)$ adım çalıştırın.

*$t$ fonksiyonu istenen özelliği taşır.* $M = M_i$ olsun ve $x$, uzunluğu $n \geq i$ olan bir kelime olsun. O zaman $M$, $x$ üzerinde $t(n) < s \leq r(t(n))$ olan hiçbir $s$ için $s$ adım sonra durmaz. Yalnızca $i$'den kısa olan sonlu sayıda kelime dışarıda kalır.
:::

@fig:tihi-gap bir $n$ için $t(n)$'nin seçimini gösteriyor.

::: figure fig:tihi-gap {fig=d14-tihi-gap width=0.95}
$n = 3$ ve $r(m) = 2^m$ için ilk üç aralık. Eksen, adım sayısının logaritmasının logaritmasını gösterir. Noktalar, @ex:tihi-gap içindeki üç makinenin $3$ uzunluğundaki kelimeler üzerinde durduğu zamanlardır. Üçüncü aralık hiç nokta içermez, bu yüzden $t(3)$ onun sol ucudur.
:::

::: example ex:tihi-gap ($r(m) = 2^m$ için bir aralık)
$n = 3$ olsun. Kendi listemizin ilk üç makinesi hemen reddeder, bu yüzden onların yerine başka üç makine alın. Bunlar $3$ uzunluğundaki sekiz kelime üzerinde ya hiç durmasın ya da $4$, $13$ veya $64$ adım sonra dursun. İlk aralık $5$'ten $2^4 = 16$'ya kadar gider ve $13$'ü içerir, bu yüzden serbest değildir. Sonraki aralık $a_1 = 17$'den sonra başlar, $2^{17} = 131\,072$'de biter ve $64$'ü içerir. Üçüncüsü $a_2 = 131\,073$'ten sonra başlar ve $2^{131073}$'te biter. Bütün durma zamanları daha küçüktür, bu yüzden bu aralık serbesttir ve $t(3) = 131\,073$ olur.
:::

$t$, teoremin $r(m) = m \, 2^m$ için verdiği fonksiyon olsun. Bir makine $A$'ya $c \, 2^{t(n)}$ zamanda karar veriyorsa, bu zaman $n \geq c$ için en çok $r(t(n))$'dir. Bu yüzden makine, sonlu bir kümenin dışında en çok $t(n)$ adıma ihtiyaç duyar ve bu küme için bir tabloyla şunu elde ederiz:
$$ \mathrm{DTIME}(t) = \mathrm{DTIME}(2^t) . $$ {#eq:tihi-gap-classes}
Ama $t(n) \log t(n) = o(2^{t(n)})$. Bu yüzden $2^t$ zaman kurulabilir olsaydı, @thm:tihi-time-hierarchy iki sınıfın farklı olduğunu söylerdi. Demek ki $2^t$ zaman kurulabilir değildir ve hiyerarşi teoreminin bu koşula ihtiyacı vardır.

M. Blum 1967'de, bir kümenin en iyi bir makinesinin olmasının gerekmediğini, sabit tutulan herhangi bir hesaplanabilir fonksiyon farkıyla bile gerekmediğini buldu [@blum1967]. *Blum hızlanma teoremi*ni ispatsız ifade ediyoruz. Azalmayan her hesaplanabilir $r$ fonksiyonu için, en iyi makinesi olmayan karar verilebilir bir $A$ kümesi vardır. $A$'ya karar veren her $M$ makinesi için başka bir $M'$ makinesi, sonlu sayıda $x$ dışında bütün $x$'ler için $r(t'(x)) \leq t(x)$ olacak şekilde $A$'ya karar verir. Burada $t(x)$ ve $t'(x)$, $M$ ve $M'$ makinelerinin $x$ üzerindeki adım sayılarıdır. Bu yüzden bir kümenin ihtiyaç duyduğu “zaman”dan her zaman söz edilemez, ama kümenin verilen bir sınıfta olup olmadığını her zaman sorabiliriz.

::: check chk:tihi-gap
1. $n = 2$ ve $r(m) = m^2$ için hangi $I_0, I_1, I_2$ aralıklarını elde ederiz?
2. @ex:tihi-gap içinde durma zamanları $4$, $100$ ve $200\,000$ olsun. Şimdi $t(3)$ kaçtır?
3. Teorem neden sonlu sayıda istisnaya izin verir?
:::

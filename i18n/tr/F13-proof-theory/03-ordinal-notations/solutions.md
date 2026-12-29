---
title: Çözümler
source: content/F13-proof-theory/03-ordinal-notations/solutions.md
source_hash: "e418921a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:onot-opening

1. $M_2(2) = 1 + 2 \cdot (1 + 2 \cdot 1) = 7$.
2. Evet. İlk hamle düzeyi 0 olan 99 kutu koyar. Sonra 99 hamle daha gelir.
3. Hayır. Oyuncu tekrar tekrar düzeyi 1 olan bir kutuyu kaldırıp düzeyi 1 olan bir kutu koyabilir. Örnekte artık $c_i$ sayısının azalması gerekmez, çünkü hamle düzeyi $i$ olan kutuları geri koyabilir.
:::

::: answer chk:onot-codes

1. $\omega^{\omega^{\omega^0} + \omega^0} + \omega^0 + \omega^0$.
2. Yalnızca ikincisi. $\omega + \omega^2$ ifadesinde üsler artar. $\omega^{\omega + \omega^2}$ ifadesinde üs kod değildir.
3. $\omega^{\omega + 1}$ daha büyüktür. Algoritma birinci yerde karar verir, çünkü $\omega < \omega + 1$'dir. 7 çarpanının ve geri kalanın hiçbir rolü yoktur.
4. $j \ge i$ için $a_j \le a_i$ olmasını gerektirir. Bu olmasaydı $a$'nın sonraki bir terimi $\omega^{o(b_i)}$'den büyük olabilirdi. $a = 1 + \omega^2$ ve $b = \omega$ için birinci üsler $0 < 1$'dir, bu yüzden tanıma göre $a < b$ olur, ama $a$'nın değeri $\omega^2$'dir.
:::

::: answer chk:onot-natural-sum

1. Doğal toplam $\omega^3 \cdot 2 + \omega + 2$'dir. Olağan toplamlar $(\omega^3 + \omega) + (\omega^3 + 2) = \omega^3 \cdot 2 + 2$ ve $(\omega^3 + 2) + (\omega^3 + \omega) = \omega^3 \cdot 2 + \omega$'dır.
2. Evet, @prop:onot-natural-sum içindeki madde 2 gereğince. İspatı iki yana $m_\alpha(\xi)$ sayısını ekler ve $\alpha$'nın ne kadar büyük olduğu önemli değildir.
3. Böyle kodlar vardır. $\alpha = \beta = \omega + 1$ alın. O zaman $\alpha + \beta = \beta + \alpha = \omega \cdot 2 + 1$ olur, çünkü birinci toplananın 1'i soğurulur. Doğal toplam $\omega \cdot 2 + 2$'dir.
:::

::: answer chk:onot-norm

1. $N(\omega \cdot 2) = 4$'tür, bu yüzden ilk üç terimin her birinin normu 5'tir. Toplam $15 + 2 + 4 = 21$ eder.
2. $3$ sayısı üç dallı bir köktür. $\omega + 1$, uzunluğu 2 olan bir yolu ve bir dalı daha olan bir köktür. $\omega^2$, ikiye ayrılan bir dalı olan bir köktür. $\omega^\omega$, uzunluğu 3 olan bir yoldur.
3. Hayır. $1 + \omega = \omega$'nın normu 2'dir, $N(1) + N(\omega) = 3$'tür.
:::

::: answer chk:onot-fundamental

1. $\omega^{\omega^2} + \omega^4$ ve $\omega^{\omega^2 + \omega \cdot 2}$.
2. Bunlar $0, 1, 2, 3, \omega$ ve $\omega + 1$'dir. Yürüyüş $\omega^2$'den $\omega \cdot 4$'e gider ve daha sonra $\omega + 4$'e gelir. Oradan sonra $\omega + 3, \omega + 2, \omega + 1, \omega, 4, 3, 2, 1, 0$ diye sürer. Altı kodun hepsi yürüyüşün üzerindedir.
3. İki kez kullanılır. Yürüyüş, bir iyi sıralamada azaldığı için sonludur. Yürüyüş ayrıca $\beta$'nın üstünde olmayan $0$'da biter. Bu yüzden yürüyüşün $\beta$'nın üstünde olmayan bir ilk kodu vardır ve madde 2 onun $\beta$ olduğunu gösterir.
:::

::: answer chk:onot-arithmetic

1. Birinci bileşen 3'tür, yani $2$ kodunun numarasıdır. Geri kalan 1'dir, yani $1$ kodunun numarasıdır. Demek ki ifade $\omega^2 + 1$'dir.
2. $k$ sınırıyla $\forall x$, $\forall y$ ve $\forall z$ niceleyicileri vardır. Sınırlı niceleyicili bir formül $\mathsf{PRA}$ içinde, bir fonksiyon sembolü içeren bir denkleme denktir (@lem:hilp-indicator ve ondan sonraki metin) ve $\mathsf{PRA}$'da denklemler için tümevarım vardır.
3. Hayır. Sınırsız $\forall i$ ve $\exists j$ niceleyicileri vardır. Lemmada $D$ için $\mathsf{PRA}$'nın hiçbir tümevarımı kullanılmaz. $T$ teorisine $\mathrm{TI}(\varepsilon_0, D)$ aksiyomu eklenir.
4. Her $\alpha$ için başka bir ispat vardır ve ispatlar gittikçe uzar. $\mathrm{TI}(\varepsilon_0, A)$'nın bir ispatı, aynı anda bütün kodlar için geçerli, sonlu bir ispat olurdu.
:::

::: answer chk:onot-pathological

1. $7 \sqsubset 6 \sqsubset 5 \sqsubset 4 \sqsubset 0 \sqsubset 1 \sqsubset 2 \sqsubset 3$.
2. İspat, $\mathsf{PRA}$'nın içinde durumlara ayrılır: Söz konusu sayılar iyidir ya da kötüdür. Her durum iddiayı verir. $\mathsf{PRA}$'nın yalnızca durumlardan birinin geçerli olduğunu bilmesi gerekir, hangisi olduğunu bilmesi gerekmez.
3. $\mathrm{Con}_{\mathsf{ZFC}}$'yi gerektirir. $\mathsf{ZFC}$ tutarlıysa tip $\omega$'dır. Tutarlı değilse sıralama bir iyi sıralama değildir.
:::

::: answer chk:onot-multisets

1. $6$ kutusunun yerine $\{2, 3\}$, $\{2, 2\}$ ya da $\{3, 3\}$ konabilir. Bir $2$ ya da $3$ kutusunun yerine $\{1, 1\}$, bir $1$ kutusunun yerine hiçbir şey konabilir. Bu yüzden $2$ ve $3$'ün her biri en çok $1 + 2 = 3$ hamleye, $6$ ise en çok $1 + 3 + 3 = 7$ hamleye yol açar. Böyle bir oyun $\{6\}$, $\{2, 3\}$, $\{1, 1, 3\}$, $\{1, 3\}$, $\{3\}$, $\{1, 1\}$, $\{1\}$, $\emptyset$'dir.
2. Tam sayılar iyi temelli değildir. $\{0\}, \{-1\}, \{-2\}, \dots$ oyunu bitmez.
3. Adım 1'in ikinci durumunda. Yeni elemanlar birer birer eklenir ve sonlu sayıda adımdan sonra hepsi oradadır. Sonsuz sayıda yeni elemanla teorem yanlıştır: $1$'in yerine $0$'ın sonsuz sayıda kopyasını koyun.
:::

::: answer chk:onot-computing

1. Beş çağrı vardır. Birinci çağrı, birinci üsler olan $2$ ile $2$'nin karşılaştırılmasını ister. Bu ikinci çağrı, iki kez $0$ ile $0$'ı karşılaştırır. Sonra birinci çağrı, ikinci üsler olan $0$ ile $1$'i karşılaştırır. Bu son çağrı uzunluklara göre karar verir ve sonuç $-1$'dir.
2. İki toplam gerektirir, olağan toplamı kullanan çarpım da gerektirir. Norm ve adım gerektirmez.
3. $\omega + 2$'nin üsleri $1, 0, 0$'dır. Birincisi $\omega^{1 + 1} = \omega^2$ verir ve ötekilerin her biri $\omega + 1$ ekler. Demek ki sonuç $\omega^2 + (\omega + 1) + (\omega + 1) = \omega^2 + \omega \cdot 2 + 1$'dir.
:::

## Alıştırmalar

::: solution exr:onot-level-three
@eq:onot-moves gereğince $0, 1, 2, 3$ düzeylerinin sayıları $1, 3, 7$ ve $15$'tir. Demek ki 15 hamle vardır. İlk durumlar şunlardır:
$$ \begin{gathered} \omega^3, \quad \omega^2 \cdot 2, \quad \omega^2 + \omega \cdot 2, \quad \omega^2 + \omega + 2, \quad \omega^2 + \omega + 1, \\ \omega^2 + \omega, \quad \omega^2 + 2, \quad \omega^2 + 1, \quad \omega^2, \quad \omega \cdot 2 . \end{gathered} $$
:::

::: solution exr:onot-sort
$\omega^5 \cdot 9 + \omega^4 < \omega^\omega < \omega^\omega + \omega^5 < \omega^\omega \cdot 2 < \omega^{\omega + 3} \cdot 2 < \omega^{\omega \cdot 2}$. Birinci üsler $5$, $\omega$ (üç kez), $\omega + 3$ ve $\omega \cdot 2$'dir. Birinci üssü $\omega$ olan üç kod için geri kalan karar verir: $0 < \omega^5 < \omega^\omega$.
:::

::: solution exr:onot-add
$\alpha \oplus \beta = \omega^{\omega + 1} \cdot 3 + \omega^3 + \omega^2 \cdot 2 + \omega + 3$. $\alpha + \beta$ için $\alpha$'nın $\omega^{\omega + 1}$'in altındaki terimleri soğurulur, bu yüzden $\alpha + \beta = \omega^{\omega + 1} \cdot 3 + \omega^3 + \omega$. Aynı biçimde $\beta + \alpha = \omega^{\omega + 1} \cdot 3 + \omega^2 \cdot 2 + 3$.
:::

::: solution exr:onot-tower-norm
$N(\omega^{\omega^\omega}) = 4$ ve $N(\omega^2) = 3$'tür, bu yüzden norm 7'dir. Ağaç, iki dallı bir köktür. Birinci dal dört köşeli bir yoldur. İkincisi, üstünde iki yaprak bulunan bir köşedir. Normu 7 olan en büyük kod, kısa yazılışlar kullanılmadan yazılan yedi $\omega$ sembolünün kulesidir; en küçüğü $7$ sayısıdır.

Genel iddianın nedeni, $n$ üzerinde tümevarımla şudur. Normu $n$ olan bir kodun üslerinin normu en çok $n - 1$'dir. Hipotez gereğince birinci üs en çok $n - 1$ sembollü kuledir, çünkü daha kısa kuleler daha küçüktür. Bu kuleye eşitse başka terim yoktur. $n$ sayısı en küçük koddur, çünkü sayılar arasında normu $n$ olan yalnızca $n$'dir ve normu $n$ olan başka her kod sonsuzdur.
:::

::: solution exr:onot-sum-below
$\alpha + \beta$ ile $\alpha \oplus \beta$ içindeki sayıları karşılaştırın. @eq:onot-ordinary-sum gereğince $\alpha + \beta$ toplamında $\beta$'nın bütün terimleri ve $\alpha$'nın bazı terimleri bulunur. Bu yüzden her $\xi$ için $m_{\alpha + \beta}(\xi) \le m_{\alpha \oplus \beta}(\xi)$ olur. Bütün sayılar aynıysa kodlar eşittir. Değilse sayıların farklı olduğu en büyük $\xi$'de $\alpha + \beta$'nınki daha küçüktür ve @lem:onot-count gereğince $\alpha + \beta < \alpha \oplus \beta$ olur.

İkinci iddia $\beta = 0$ için açıktır. $\beta \ne 0$ olsun ve $\gamma$, $\alpha$'nın soğurulmayan kısmı olsun. Demek ki $\alpha + \beta$'nın üsleri, $\gamma_j \ge \beta_1$ olmak üzere $\gamma_1, \dots, \gamma_i, \beta_1, \dots, \beta_l$'dir. Her $j \le l$ yerinde bu listenin en az $\beta_j$ olan bir üssü vardır: Bu ya bir $\gamma_j \ge \beta_1 \ge \beta_j$'dir ya da $\beta_{j - i} \ge \beta_j$'dir. Liste en az $\beta$'nın listesi kadar uzundur. Demek ki @def:onot-code gereğince $\beta \le \alpha + \beta$.
:::

::: solution exr:onot-sums-equal
@eq:onot-ordinary-sum gereğince $\alpha + \beta$ toplamının $i + l$ terimi vardır; burada $i$, $\alpha_j \ge \beta_1$ olan üslerin sayısıdır. Doğal toplamın $k + l$ terimi vardır. İkisi eşitse $i = k$, dolayısıyla $\alpha_k \ge \beta_1$ olur. $\alpha_k \ge \beta_1$ ise hiçbir terim soğurulmaz ve $\alpha_1, \dots, \alpha_k, \beta_1, \dots, \beta_l$ listesi zaten sıralıdır. Demek ki toplamlar eşittir.

$\beta + \alpha$ da doğal toplama eşitse $\beta_l \ge \alpha_1$ olur. Birlikte $\alpha_1 \ge \alpha_k \ge \beta_1 \ge \beta_l \ge \alpha_1$ elde edilir. Demek ki bütün üsler eşittir, $\alpha = \omega^\xi \cdot k$ ve $\beta = \omega^\xi \cdot l$ olur. Bu durumda üçü de $\omega^\xi \cdot (k + l)$'dir.
:::

::: solution exr:onot-natural-product

1. $\omega + 1$'in üsleri $1$ ve $0$'dır. Bunların ikişer ikişer toplamları $2, 1, 1, 0$'dır. Demek ki $(\omega + 1) \otimes (\omega + 1) = \omega^2 + \omega \cdot 2 + 1$. Olağan çarpım $(\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$'dir.
2. $\alpha_i \oplus \beta_j = \beta_j \oplus \alpha_i$'dir, bu yüzden iki çarpımın üsleri aynıdır. İkinci yasa için, $\beta \oplus \gamma$'nın üsleri $\beta$'nınkiler ile $\gamma$'nınkilerdir ve birlikte sayılırlar. Demek ki iki yanda da üsler, bütün $\alpha_i \oplus \beta_j$'ler ve bütün $\alpha_i \oplus \gamma_j$'lerdir.
3. $\xi$, $\beta$ ve $\gamma$'daki sayıları farklı olan en büyük üs olsun. @lem:onot-count gereğince $\gamma$'da daha çok geçer. $\sigma$, $\beta$'nın üsleri en az $\xi$ olan bütün terimlerinin kodu olsun. O zaman $\beta = \sigma \oplus \beta'$ ve $\gamma = \sigma \oplus \omega^\xi \oplus \gamma'$ olur; burada $\beta'$'nın bütün üsleri $\xi$'nin altındadır. $\alpha \otimes \beta'$'nın üsleri, @prop:onot-natural-sum içindeki madde 2 gereğince $\alpha_i \oplus \beta'_j < \alpha_1 \oplus \xi$ koşulunu sağlar. Bu yüzden $\alpha \otimes \beta' < \omega^{\alpha_1 \oplus \xi} \le \alpha \otimes \omega^\xi$. Bu alıştırmanın 2. maddesi ve @prop:onot-natural-sum gereğince
$$ \alpha \otimes \beta = (\alpha \otimes \sigma) \oplus (\alpha \otimes \beta') < (\alpha \otimes \sigma) \oplus (\alpha \otimes \omega^\xi) \le \alpha \otimes \gamma . $$
:::

::: solution exr:onot-number-exponents

1. $0$ kodu $\omega^\omega$'nın altındadır. Bir $\alpha \ne 0$ kodu, @prop:onot-natural-sum içindeki madde 4'te olduğu gibi, ancak ve ancak birinci üssü $\omega$'nın altındaysa $\omega^\omega$'nın altındadır. $\omega$'nın altındaki kodlar doğal sayılardır ve öbür üsler birinciden büyük değildir. @thm:onot-order-type gereğince $\omega^\omega$'nın altındaki kodların değerleri, aynı sırada, $\omega^\omega$'nın altındaki ordinallerdir. Demek ki tipleri $\omega^\omega$'dır.
2. Birinci üs $m$ olduğunda kümede $\omega^m < \omega^m + 1 < \omega^m + \omega < \dots < \omega^m + \omega^m$ kodları vardır. Bunlar $m + 2$ koddur ve hepsi birinci üssü $m + 1$ olan kodlardan önce gelir. Demek ki kümede her koddan küçük yalnızca sonlu sayıda kod vardır. Küme sonsuzdur. Tipi $\omega$'dır.
:::

::: solution exr:onot-finite-splits
Bir kod, sayılarıyla belirlenir. @eq:onot-count-sum gereğince $\beta \oplus \gamma = \alpha$ eşitliği, her $\xi$ için $m_\beta(\xi) + m_\gamma(\xi) = m_\alpha(\xi)$ demektir. Demek ki $m_\beta(\xi)$, $0$'dan $m_\alpha(\xi)$'ye kadar herhangi bir sayı olabilir ve $m_\gamma(\xi)$'yi belirler. İkililerin sayısı, $\alpha$'nın $\xi$ üsleri üzerinden bütün $m_\alpha(\xi) + 1$ sayılarının çarpımıdır. $\omega^2 + \omega \cdot 3 + 1$ için $2 \cdot 4 \cdot 2 = 16$'dır. Olağan toplam için iddia yanlıştır, çünkü her $n$ sayısı için $n + \omega = \omega$'dır.
:::

::: solution exr:onot-other-choice

1. $n = 3$ ve $\beta = \omega^2$ olsun. O zaman $N(\beta) = 3$'tür, ama dizinin 3 yerindeki elemanı $\omega \cdot 2 < \omega^2$'dir. Demek ki madde 2 geçersizdir. $\omega^\omega$'dan 3 sayısıyla yürüyüş ilk adımında $\omega \cdot 2$'ye gider. $\omega^2$'nin üzerinden atlamıştır ve ona hiç uğramaz. Demek ki madde 3 geçersizdir.
2. $\lambda$ bir limit olsun. @prop:onot-trees içindeki madde 3 gereğince yalnızca sonlu sayıda $\beta < \lambda$ kodu için $N(\beta) \le n$'dir. $\lambda$ dizinin supremumu olduğundan bunların her biri en az bir $\lambda[m]$'nin altındadır. Dizi arttığı için ortak bir $m$ yeri hepsi için uygundur. $g_\lambda(0)$, $n = 0$ için böyle bir yer olsun ve $g_\lambda(n + 1)$, $n + 1$ için $g_\lambda(n)$'den büyük de olan böyle bir yer olsun. Yeni diziler madde 1 ve 2'yi sağlar. Metindeki madde 3 ispatı yalnızca madde 1 ile 2'yi ve iyi sıralamayı kullanır, bu yüzden madde 3 de geçerlidir.
:::

::: solution exr:onot-norm-sums
Norm, geçtikleri sayıda sayılan bütün $\omega^\xi$ terimleri üzerinden $1 + N(\xi)$ sayılarının toplamıdır. Doğal toplam iki kodun bütün terimlerini korur, bu yüzden normlar toplanır. Olağan toplam, $\alpha$'nın soğurulan terimlerini kaybeder. Kaybolan her terimin normu en az 1'dir. Demek ki $N(\alpha + \beta) \le N(\alpha) + N(\beta)$ olur ve eşitlik ancak ve ancak hiçbir terim kaybolmuyorsa geçerlidir. @exr:onot-sums-equal gereğince bu, $\alpha + \beta = \alpha \oplus \beta$ durumudur. Son soru için $\alpha = 3000$ ve $\beta = \omega^\omega$ alın. O zaman $\alpha < \beta$, $N(\alpha) = 3000$ ve $N(\beta) = 3$ olur.
:::

::: solution exr:onot-walks

1. Tek adımı ele almak yeterlidir. $\gamma + \xi$'nin son terimi $\xi \ne 0$'ın son terimidir, bu yüzden adım $\gamma + \xi[n]$ verir. $\xi[n] < \xi$ olduğundan birinci üssü $\xi$'nin birinci üssünün üstünde değildir. Demek ki yeni toplam aynı özelliği taşır ve argüman yeniden kullanılabilir.
2. Yine tek adım yeterlidir. $\xi$ bir limitse $\omega^\xi[n] = \omega^{\xi[n]}$ bir adımdır. $\xi = \eta + 1$ olsun. $\omega^\xi$'den atılan adım $\omega^\eta \cdot (n + 1)$ verir. @lem:onot-norm-step içindeki madde 3 gereğince $\omega^\eta \to_n 0$. Bu yüzden madde 1 gereğince $j \ge 1$ için $\omega^\eta \cdot (j + 1) \to_n \omega^\eta \cdot j$ olur ve böyle $n$ yürüyüşten sonra $\omega^\eta$'ya geliriz.
3. $N(\lambda)$ üzerinde tümevarım kullanırız. $\lambda = \gamma + \omega^\delta$ olsun. Madde 1 gereğince $\omega^\delta[n + 1] \to_{n + 1} \omega^\delta[n]$ olduğunu göstermek yeterlidir. $\delta = \eta + 1$ ise bu, $\omega^\eta \cdot (n + 2) \to_{n + 1} \omega^\eta \cdot (n + 1)$ demektir ve bunu madde 2'de gördük. $\delta$ bir limitse hipotez gereğince $\delta[n + 1] \to_{n + 1} \delta[n]$ olur ve madde 2 iddiayı verir.
4. Bunu $n$ ile yürüyüşün her adımı için gösteririz. Bir ardıldan atılan adım sayıya bağlı değildir. Bir $\lambda$ limiti için madde 3 gereğince $\lambda \to_{n + 1} \lambda[n + 1] \to_{n + 1} \lambda[n]$ olur. Demek ki $n + 1$ ile yürüyüş, $n$ ile yürüyüşün her koduna birbiri ardından uğrar.
:::

::: solution exr:onot-count-codes
Sayılar 719, 1842, 4766 ve 12 486'dır. Paketin `Count` fonksiyonu @eq:onot-trees eşitliğini kullanır. Önce normu $0$ olan üsleri, sonra normu $1$ olanları ele alır ve böyle sürer. Her $m \le n$ için, normu $m$ olan ve yalnızca o ana kadar ele alınan üsleri kullanan kodların sayısını tutar. Bunun için liste gerekmez. Normu 100 olan kodların sayısı 45 basamaklıdır. Bu kadar çok kodun bir listesini yapmak olanaksızdır.
:::

::: solution exr:onot-lean-compare
Aşağıdaki dosya Lean 4 ve Mathlib ile kontrol edildi ve içinde `sorry` yoktur. Bir ifade, @eq:onot-order-pra içindeki gibi birinci üssü ve geri kalanı olarak saklanır. Bu yüzden @alg:onot-compare içindeki iki adımın işini de bir özyineleme yapar. `Ordering` üzerindeki `then` işlemi, birinci cevap `eq` değilse onu, `eq` ise ikinci cevabı döndürür.

```lean
import Mathlib.Data.Ordering.Basic
import Mathlib.Tactic.Cases

/-- `zero` is `0`, and `cons a u` is `ω ^ a + u`: an expression as the list of its exponents. -/
inductive Expr
  | zero : Expr
  | cons : Expr → Expr → Expr
  deriving DecidableEq

namespace Expr

/-- The comparison: the first exponents decide, then the rest. -/
def cmp : Expr → Expr → Ordering
  | zero, zero => .eq
  | zero, cons _ _ => .lt
  | cons _ _, zero => .gt
  | cons a u, cons b v => (cmp a b).then (cmp u v)

/-- An expression is a code if the exponents are codes and do not go up. -/
def isCode : Expr → Bool
  | zero => true
  | cons a zero => a.isCode
  | cons a (cons b v) => a.isCode && (cons b v).isCode && cmp b a != .gt

def one : Expr := cons zero zero
def two : Expr := cons zero one
def three : Expr := cons zero two
/-- `ω ^ 2 + 1` -/
def e : Expr := cons two one
/-- `ω ^ (ω ^ 2 + 1) + ω ^ 3` -/
def left : Expr := cons e (cons three zero)
/-- `ω ^ (ω ^ 2 + 1) + ω ^ 2 * 5` -/
def right : Expr :=
  cons e (cons two (cons two (cons two (cons two (cons two zero)))))

example : left.isCode = true ∧ right.isCode = true := by decide
example : cmp right left = .lt := by decide
/-- `1 + ω` is no code. -/
example : (cons zero (cons one zero)).isCode = false := by decide

theorem cmp_eq (a b : Expr) : cmp a b = .eq ↔ a = b := by
  induction a generalizing b with
  | zero => cases b <;> simp [cmp]
  | cons a u iha ihu => cases b <;> simp [cmp, Ordering.then_eq_eq, iha, ihu]

theorem cmp_swap (a b : Expr) : (cmp a b).swap = cmp b a := by
  induction a generalizing b with
  | zero => cases b <;> rfl
  | cons a u iha ihu => cases b <;> simp [cmp, Ordering.swap_then, iha, ihu]

end Expr
```
:::

::: solution exr:onot-two-power

1. $2^{\omega + 5} = \omega^{\omega^0} \cdot 2^5 = \omega \cdot 32$. $\omega \cdot 32$ için 32 tane $1$ üssü vardır ve her biri $1^- = 0$ verir, bu yüzden $\alpha' = 32$ ve $2^{\omega \cdot 32} = \omega^{32}$ olur. $\omega^2 + \omega \cdot 3 + 1$ için $\alpha' = \omega + 3$ elde ederiz, dolayısıyla kuvvet $\omega^{\omega + 3} \cdot 2$'dir. $\omega^\omega + \omega \cdot 2$ için $\omega$ üssü aynı kalır, bu yüzden $\alpha' = \omega^\omega + 2$'dir ve kuvvet $\omega^{\omega^\omega + 2}$'dir.
2. $2^\alpha$ kodunun, hepsi $\omega^{\alpha'}$ olan $2^n$ terimi vardır. İki kopyanın doğal toplamında böyle $2^{n + 1}$ terim bulunur. $\alpha + 1$ kodunun $\alpha_i$ üsleri aynıdır ve sayısı $n + 1$'dir. Demek ki bu, $2^{\alpha + 1}$'dir.
3. $1 \le \xi < \zeta$ ise $\xi^- < \zeta^-$ olur. Bu, iki sayı için ve iki sonsuz üs için açıktır. $\xi$ bir sayıysa ve $\zeta$ değilse $\xi^-$ bir sayıdır, $\zeta^- = \zeta$ ise sonsuzdur. Demek ki bütün $\xi^-$'lerin listelerini karşılaştırmak, $\xi$ üslerinin listelerini karşılaştırmakla aynı cevabı verir. $\alpha^\circ$ ve $\beta^\circ$, en az 1 olan üsleri içermek üzere $\alpha = \alpha^\circ + n$ ve $\beta = \beta^\circ + m$ yazın. $\alpha < \beta$ olsun. $\alpha^\circ = \beta^\circ$ ise $n < m$ olur. İki kuvvette aynı terim $2^n$ ve $2^m$ kez bulunur ve $2^n < 2^m$'dir. $\alpha^\circ \ne \beta^\circ$ ise $\alpha^\circ < \beta^\circ$ olur, çünkü $\omega^0$ terimleri sonda durur ve en küçük terimlerdir. Demek ki $\alpha' < \beta'$. Birinci üsler karar verir ve $2^\alpha < 2^\beta$ olur.
4. Bu maddede bütün semboller ordinaller üzerindeki işlemlerdir. $\xi \ge 1$ için $1 + \xi^- = \xi$ olur. Ayrıca $2^\omega$, $n < \omega$ olan bütün $2^n$'lerin supremumudur, bu yüzden $2^\omega = \omega$. @prop:oar-exp-laws gereğince
$$ 2^{\omega^\xi} = 2^{\omega^{1 + \xi^-}} = 2^{\omega \cdot \omega^{\xi^-}} = (2^\omega)^{\omega^{\xi^-}} = \omega^{\omega^{\xi^-}} . $$
Üssü bir toplam olan bir kuvvet, kuvvetlerin çarpımıdır. Demek ki $2^{o(\alpha)}$, $\omega^{\omega^{\alpha_1^-}}, \dots, \omega^{\omega^{\alpha_k^-}}$ ile $2^n$'nin çarpımıdır. Bu da $\omega^{\alpha'} \cdot 2^n$'dir.
5. $\alpha$'nın numarasını $2^\alpha$'nın numarasına götüren fonksiyon, @prop:onot-arithmetization içindeki özyinelemeler ve sayılar üzerindeki $2^n$ fonksiyonu gereğince ilkel özyinelemelidir. $\mathsf{PRA}$, madde 2 ve 3'ü bütün kodlar için ispatlar. Yukarıdaki ispatlar, sayılar ve birinci bileşenler kullanan, listeler üzerinde tümevarımlardır. Madde 4 ordinallerden söz eder. $\mathsf{PRA}$ onu söyleyemez ve Bölüm 4'ün ona $\mathsf{PRA}$ içinde ihtiyacı yoktur.
:::

::: solution exr:onot-no-next
$2e$ çift sayısı $P_e$ programını temsil edecek. $P_e$, $e$ girdisinde durursa $2e$'den sonraki eleman, adım sayısını tutan bir tek sayı olacak. Durmazsa sonraki eleman, böyle bir şey göstermeyen bir sayı olacak.

$\pi$, @eq:rgm-pairing içindeki eşleme fonksiyonu olsun. Her tek sayı, tam olarak bir $(e, t)$ ikilisi için $s = \pi(e, t)$ olmak üzere $2s + 1$'dir. Her sayıya, bir sayı ikilisi olan bir anahtar verin:

- $2e$'nin anahtarı $(e, 0)$'dır;
- $P_e$, $e$ girdisinde tam olarak $t$ adımdan sonra duruyorsa $2 \pi(e, t) + 1$'in anahtarı $(e, 1)$'dir;
- öbür bütün durumlarda $2s + 1$'in anahtarı $(s, 2)$'dir.

Anahtarlar hesaplanabilirdir, çünkü $P_e$, $t$ adım çalıştırılabilir. İki sayının anahtarı hiçbir zaman aynı değildir: Bir program, en çok bir tane $t$ sayısı için tam olarak $t$ adımdan sonra durur. $x$'in anahtarı, önce birinci bileşene, sonra ikincisine göre, $y$'nin anahtarından önce geliyorsa $x \sqsubset y$ olsun. Bu, hesaplanabilir bir doğrusal sıralamadır. Her $e$ için, birinci bileşeni $e$ olan en az bir, en çok üç anahtar vardır. Demek ki sıralamanın sonsuz sayıda elemanı vardır ve her elemandan önce yalnızca sonlu sayıda eleman gelir. Tip $\omega$'dır.

Bir programın sonraki elemanı bulduğunu varsayalım. $e$ verilsin. Program $2e$'den sonraki $y$ elemanını hesaplar, biz de $y$'nin anahtarını hesaplarız. $P_e$, $e$'de durursa bir sayının anahtarı $(e, 1)$'dir ve bu sayı $y$'dir. Durmazsa $y$'nin anahtarı $(e, 1)$ değildir. Demek ki $K$ kümesine karar verebilirdik ve bu, @thm:halt-halting ile çelişir.
:::

::: solution exr:onot-computable-types

1. $(D, \sqsubset)$'nin tipi $\alpha$ olsun ve $\beta < \alpha$ olsun. $\alpha$ ile izomorfizma, bir $a \in D$ elemanını $\beta$'ya gönderir. Demek ki $D_a = \{x \in D : x \sqsubset a\}$ kümesinin tipi $\beta$'dır. $D_a$ kümesi karar verilebilirdir, çünkü $a$ sabit bir sayıdır.
2. $D$, kodların numaralarının kümesi olsun ve sıralama $\prec$ olsun. @prop:onot-arithmetization gereğince ikisi de ilkel özyinelemelidir ve @thm:onot-order-type gereğince tip $\varepsilon_0$'dır. Bir büyük tip için sıralamayı kaydırın: $D^+ = \{x + 1 : x \in D\} \cup \{0\}$ olsun, $x + 1$ sayılarını $x$ sayıları gibi sıralayın ve $0$ en büyük eleman olsun. Bu, tipi $\varepsilon_0 + 1$ olan hesaplanabilir bir iyi sıralamadır.
3. Hesaplanabilir bir iyi sıralama iki programla verilir ve yalnızca sayılabilir çoklukta program ikilisi vardır. Demek ki yalnızca sayılabilir çoklukta tip vardır. Sayılamaz çoklukta sayılabilir ordinal vardır (@sec:wo-countable). Demek ki sayılabilir ordinallerin en az biri tip değildir. $\delta$ bunların en küçüğü olsun. Boş kümenin tipi 0'dır, bu yüzden $\delta \ne 0$. $\delta = \eta + 1$ olsaydı $\eta$ bir tip olurdu ve madde 2'deki kuruluş $\eta + 1$ tipini verirdi. Demek ki $\delta$ bir limittir. Madde 1 gereğince tipler, tam olarak $\delta$'nın altındaki ordinallerdir.
:::

::: solution exr:onot-descent-back

1. $i \ge s$ olsun. $M_i$ ve $M_{i + 1}$ listelerinin ilk $p - 1$ bileşeni ortaktır. $M_i$'nin başka bileşeni olmasaydı $M_{i + 1}$'in başlangıcı olurdu, dolayısıyla $M_i \le M_{i + 1}$ olurdu. Bu yanlıştır. Demek ki $i \ge s$ olan her $M_i$'nin $p$ yerinde bir $x_i$ bileşeni vardır. $M_{i + 1} < M_i$'den $x_{i + 1} \le x_i$ elde ederiz. Bileşenler tekrar tekrar değiştiği için sonsuz sayıda $i$ için $x_{i + 1} < x_i$ olur. Diziyi baştan sona izleyin ve kendinden öncekinden küçük olan her bileşeni yazın. Bu dizi $L$ içinde azalır. Kâhini $(M_i)$ ve $L$'nin sıralaması olan bir program onu hesaplar.
2. $p$ üzerinde tümevarım kullanırız. Tümevarım hipotezi gereğince ilk $p - 1$ bileşen, bir aşamadan başlayarak $c_1, \dots, c_{p - 1}$'dir. Madde 1'deki gibi, o andan sonra listelerin $p$ yerinde bir bileşeni vardır. Bu bileşen tekrar tekrar değişseydi madde 1'in durumunda olurduk. Demek ki bir aşamadan başlayarak sabit bir $c_p$ sayısıdır. Dizi şöyle tanımlanır:
$$ c_p = x \; \leftrightarrow \; \exists s \, \forall i \ge s \; \bigl( M_i \text{'nin en az } p \text{ bileşeni vardır ve yeri } p \text{ olan bileşen: } x \bigr) . $$
Bu, $(M_i)$ dizisini parametre olarak alan bir aritmetik formülüdür, dolayısıyla aritmetiksel kavrama gereğince $c$ vardır.
3. $M_i$'nin $l$ bileşeni olsun. Madde 2 gereğince $M_j$'nin $c_1, \dots, c_{l + 1}$ ile başladığı bir $j > i$ vardır. $M_j < M_i$'dir. $M_i$, $l$ yerinin hepsinde $c$ ile aynı olsaydı $M_j$'nin başlangıcı olurdu ve $M_i < M_j$ olurdu. Demek ki $M_i$ ile $c$'nin farklı olduğu bir ilk $q_i \le l$ yeri vardır. Bu, $M_i$ ile $M_j$'nin farklı olduğu ilk yerdir de. $M_j < M_i$ olduğundan $M_i$'nin bileşeni daha büyüktür. Her $p$ için $M_i$'nin ilk $p$ bileşeni bir aşamadan başlayarak $c$'ninkilerdir, bu yüzden o andan sonra $q_i > p$ olur.
4. Her $M_j$'nin bileşenleri artmaz, bu yüzden $c_1 \ge c_2 \ge \dots$ $q = q_i \ge 2$ olsun. $M_i$'nin $q - 1$ yerindeki bileşeni $c_{q - 1}$'dir; $q$ yerindeki bileşeni ise $c_q$'dan büyük ve en çok $c_{q - 1}$'dir. Demek ki $c_{q - 1} > c_q$. Madde 3 gereğince bu, sonsuz sayıda $q$ yeri için geçerlidir. $c$'nin kendinden öncekinden küçük olan elemanları, $L$ içinde azalan bir dizi oluşturur.
5. Madde 4'teki dizi, $c$'den ve $L$'nin sıralamasından hesaplanır. $p$ yerindeki bileşenler $c_p$'ye yakınsar, bu yüzden $c$, $(M_i)$ kâhiniyle limitte hesaplanabilirdir. Bu kâhinle limit lemması (@thm:ahier-limit) gereğince $c$, $(M_i)$'nin Turing sıçramasından hesaplanabilir. Demek ki bir Turing sıçraması yeterlidir. İspat, aritmetiksel kavramayla şunu gösterir: $\omega^X$'in sonsuza kadar azalan bir dizisi varsa $X$'in de vardır. Bu, “$X$ bir iyi sıralamaysa $\omega^X$ bir iyi sıralamadır” önermesidir; burada iyi sıralama, böyle bir dizisi olmayan bir doğrusal sıralamadır. Hirst, zayıf bir taban teori üzerinde bu önermenin aritmetiksel kavramaya denk olduğunu gösterir [@hirst1994]. Demek ki Turing sıçramasından kaçınılamaz. Öbür yönün ispatı Bölüm 11'dedir.
:::

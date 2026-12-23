---
title: "Bir köşegen yöntemi"
source: content/F5-computability/03-primitive-recursion/07-prec-diagonal.md
source_hash: "b86c5528"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ackermann-Péter fonksiyonu, ilkel özyinelemeli fonksiyonların dışına büyüme hızıyla çıkar. İkinci bir çıkış yolu daha vardır ve hiç eşitsizlik gerektirmez: terimleri numaralayın ve köşegeni değiştirin. Bu yöntem kısadır ve cildin sonraki her bölümünde yeniden karşımıza çıkar.

## Terimleri numaralamak

Bir terim sonlu bir ağaçtır, bu yüzden @prop:prec-coding içindeki dizi kodlarıyla bir sayıya kodlanabilir. $t$ teriminin kodu $[t]$ olsun:

- $[\operatorname{zero}] = \operatorname{code}(0)$ ve $[\operatorname{succ}] = \operatorname{code}(1)$;
- $[\operatorname{proj}^k_i] = \operatorname{code}(2, k, i)$;
- $[g \circ (f_1, \dots, f_l)] = \operatorname{code}(3, [g], [f_1], \dots, [f_l])$;
- $[\operatorname{Rec}(f, g)] = \operatorname{code}(4, [f], [g])$ ve $[\operatorname{Rec}(a, g)] = \operatorname{code}(5, a, [g])$.

Bir kod elemanlarını belirlediği için farklı terimlerin kodları farklıdır. Her sayı bir terimin kodu değildir: $0$ boş diziyi kodlar, $\operatorname{code}(2, 1, 3)$ var olmayan bir $\operatorname{proj}^1_3$ izdüşümü olurdu ve $\operatorname{code}(4, [\operatorname{zero}], [\operatorname{zero}])$ aritesi yanlış olan bir adım içerir. Bir $e$ sayısının bir terimi kodlayıp kodlamadığına ve bu terimin aritesine, Go fonksiyonu `Decode`'un yaptığı gibi, $e$'yi çözüp parçalarını kontrol ederek karar verilebilir. Bir kodun her elemanı kodun kendisinden küçüktür, bu yüzden kontrol kendini yalnızca daha küçük sayılarla çağırır ve biter. Aritesi $1$ olan terimlerin ilk kodları şunlardır:
$$ [\operatorname{zero}] = 1, \quad [\operatorname{succ}] = 2, \quad [\operatorname{proj}^1_1] = 76, \quad [\operatorname{zero} \circ \operatorname{zero}] = 88, $$
ardından $\operatorname{succ} \circ \operatorname{zero}$, $\operatorname{zero} \circ \operatorname{succ}$ ve $\operatorname{succ} \circ \operatorname{succ}$ için $150$, $297$ ve $462$ gelir. Sekizinci terim $\operatorname{proj}^1_1 \circ \operatorname{zero}$ olup kodu $4\,769\,413$'tür. Kodlar bir terimin derinliğiyle hızla büyür: @prop:prec-arithmetic içindeki $\operatorname{add}$ teriminin kodu $196$ basamaklıdır.

$f_0, f_1, f_2, \dots$ aritesi $1$ olan terimler olsun ve kodlarının sırasıyla dizilsin. $f_e$ ile terimin gösterdiği fonksiyonu da gösterin. Tek değişkenli her ilkel özyinelemeli fonksiyon bir $e$ için $f_e$'dir, hatta sonsuz çoklukta $e$ için. @def:prec-primitive-recursive gereğince aritesi $1$ olan bir $t$ terimi vardır ve $\operatorname{proj}^1_1 \circ t$, $\operatorname{proj}^1_1 \circ (\operatorname{proj}^1_1 \circ t)$, $\dots$ aynı fonksiyonun başka terimleridir.

::: theorem thm:prec-diagonal (Köşegen fonksiyonu) {lean="none: the statement uses a numbering of the primitive recursive definitions, which Mathlib does not have"}
$d(e) = f_e(e) + 1$ fonksiyonu tamdır ve hesaplanabilirdir, ama ilkel özyinelemeli değildir.
:::

::: proof
*İlkel özyinelemeli değildir.* $d$ ilkel özyinelemeli olsaydı bir $e$ için $d = f_e$ olurdu. $e$ argümanında bu, $f_e(e) + 1 = d(e) = f_e(e)$ verir ve bu yanlıştır.

*Tamdır ve hesaplanabilirdir.* $d(e)$'yi hesaplamak için önce $f_e$'nin kodunu bulun: $c = 0, 1, 2, \dots$ sayılarını sırayla çözün ve aritesi $1$ olan terimleri kodlayanları, sayı $e + 1$'e ulaşana kadar sayın. Arama biter, çünkü $\operatorname{succ}, \operatorname{succ} \circ \operatorname{succ}, \dots$ aritesi $1$ olan sonsuz çoklukta terimdir. Sonra terimi @alg:prec-eval ile $e$'de değerlendirin ve $1$ ekleyin. Her adım hesaplanabilirdir: çözme @prop:prec-coding içindeki fonksiyonları kullanır ve kodlanmış bir terimin kodlanmış bir argüman listesinde değerlendirilmesi alt terimler üzerinde bir özyinelemedir. @prop:prec-ackermann-computable ispatındaki gibi, bir makro program bu özyinelemeyi, bekleyen görevlerin bir yığınını bir yazmaçta kod olarak tutarak yürütebilir. Her görev bir alt terimin argümanlarıyla birlikte kodudur ve değerlendirme biter, çünkü her terim sonlu bir ağaçtır ve her özyineleme $y$'yi sabit bir sınıra kadar sayar. Yani $d$ hesaplanabilirdir ve her $e$ için tanımlıdır.
:::

@fig:prec-diagonal ilk yedi satırı gösteriyor. Her satırdaki değerler listedeki bir fonksiyonun değerleridir ve $d$, $e$ sütununda $e$ satırından farklıdır.

::: figure fig:prec-diagonal {fig=f5-prec-diagonal width=1.0}
Aritesi $1$ olan ilk yedi terim için, kodlarının sırasıyla, ve $x = 0, \dots, 6$ için $f_e(x)$ tablosu. Köşegen hücreler renklidir ve değerleri $0, 2, 2, 0, 1, 0, 8$'dir. Son satır $d(x) = f_x(x) + 1$, yani $1, 3, 3, 1, 2, 1, 9$'dur ve her $e$ satırından $e$ sütununda farklıdır. Tablonun tamamında tek değişkenli her ilkel özyinelemeli fonksiyon için bir satır vardır ve $d$ bunların hiçbirinde yoktur.
:::

Go paketindeki `TestDiagonal` testi sayıları sırayla çözer, $d(e) \ne f_e(e)$ olduğunu kontrol eder ve $x \le 3$ için değerleri kaydeder. Resmi çizen program $x = 4, 5, 6$ sütunlarını hesaplar.

## Yöntemin gösterdiği

İspat, $f_0, f_1, \dots$ listesi hakkında iki şey kullandı: her $f_e$ tamdır ve $(e, x) \mapsto f_e(x)$ fonksiyonu hesaplanabilirdir. Bu iki özelliğe sahip her liste aynı biçimde köşegenleştirilebilir. Buradan şunlar çıkar:

1. *Hesaplanabilir hiçbir tam fonksiyon listesi, hesaplanabilir tam fonksiyonların hepsini birden içermez.* $(e, x) \mapsto g_e(x)$ tam ve hesaplanabilirse $x \mapsto g_x(x) + 1$ de tam ve hesaplanabilirdir ve her $g_e$'den farklıdır.
2. *Değerlendirici ilkel özyinelemeli değildir.* $E(e, x) = f_e(x)$ fonksiyonu tamdır ve hesaplanabilirdir. İlkel özyinelemeli olsaydı $d(x) = \operatorname{succ}(E(x, x))$ de öyle olurdu.

Yukarıdaki 2. madde, ilkel özyinelemeli fonksiyonların hesaplanabilir tam fonksiyonların hepsi olmadığının ikinci bir ispatıdır. @thm:prec-ackermann-not-pr ile verilen ispat boşluğun nerede olduğunu daha fazla söyler: mesele büyümedir ve tek bir iç içe özyineleme $A$ için bu boşluğu kapatır. 1. madde ise hiçbir boşluk kapatma işleminin işi bitirmeyeceğini söyler. $A$'yı başlangıç fonksiyonlarına ekleyin, köşegen yöntemi daha büyük sınıfa uygulanır. Hesaplanabilir herhangi bir tam fonksiyon listesi ekleyin, yine uygulanır.

Çıkış yolu tamlıktan vazgeçmektir. Yazmaç programları kodlarıyla listelenebilir ve evrensel bir program $e$. programı $x$ üzerinde çalıştırabilir. Bu liste için köşegen yöntemi bir çelişki vermez. $x$ girdisinde $x$. programı $x$ üzerinde çalıştıran ve $1$ ekleyen program da listededir, diyelim $e$ numarasıyla. $e$ girdisinde kendini $e$ üzerinde çalıştırır ve tek çıkış yolu sonsuza kadar çalışmasıdır: o zaman eşitliğin iki tarafı da tanımsızdır ve karşılaştırılacak bir şey kalmaz. Bölüm 4 kurallara sınırsız bir $\mu$ araması ekler ve onun verdiği fonksiyonlar kısmidir. Bölüm 6, bir programın durup durmadığına karar verilemeyeceğini gösterir. Listenin eksiksiz olmasının bedeli budur.

::: check chk:prec-diagonal
1. $\operatorname{cons}(a, z) = 1 + \pi(a, z)$ ve @eq:rgm-pairing ile $[\operatorname{proj}^1_1] = \operatorname{code}(2, 1, 1) = 76$ olduğunu kontrol edin.
2. $f_7 = \operatorname{proj}^1_1 \circ \operatorname{zero}$ olmak üzere $d(7)$'yi hesaplayın.
3. $A(n, n)$ fonksiyonu tamdır ve hesaplanabilirdir. @thm:prec-diagonal içindeki yöntem neden bu fonksiyonun hesaplanabilir her tam fonksiyondan farklı olduğunu göstermez?
:::

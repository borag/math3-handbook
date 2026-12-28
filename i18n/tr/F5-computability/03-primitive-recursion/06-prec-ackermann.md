---
title: "Ackermann-Péter fonksiyonu"
source: content/F5-computability/03-primitive-recursion/06-prec-ackermann.md
source_hash: "e1fed403"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplama ardılı yineler, çarpma toplamayı yineler, kuvvet de çarpmayı yineler. Merdivenin her basamağı yeni bir ilkel özyinelemedir. Merdivenin basamağını argüman olarak alan bir fonksiyon hepsini birden tırmanır ve artık ilkel özyinelemeli değildir. @fig:prec-opening ile gösterilen fonksiyon budur.

::: definition def:prec-ackermann (Ackermann-Péter fonksiyonu)
Şöyle verilen $A \colon \mathbb{N}^2 \to \mathbb{N}$ fonksiyonuna **Ackermann-Péter fonksiyonu** (Ackermann-Péter function) denir:
$$ A(0, n) = n + 1, \qquad A(m + 1, 0) = A(m, 1), \qquad A(m + 1, n + 1) = A(m, A(m + 1, n)). $$ {#eq:prec-ackermann}
:::

::: lean def:prec-ackermann
:::

Bu denklemler bir fonksiyon tanımlar. İkilileri sözlük sırasıyla sıralayın: $m' < m$ ise ya da $m' = m$ ve $n' < n$ ise $(m', n') < (m, n)$ olsun. Her denklem $A(m, n)$ değerini daha küçük ikililerdeki değerlerden verir: $(m, 1)$ ve $(m, A(m + 1, n))$ ikilileri $(m + 1, \cdot)$ ikililerinin altındadır, $(m + 1, n)$ ikilisi de $(m + 1, n + 1)$ ikilisinin altındadır. $\mathbb{N}^2$ üzerindeki sözlük sırasında sonsuz azalan zincir yoktur. Bu yüzden bu sıra boyunca tümevarım, @eq:prec-ackermann denklemlerini sağlayan tek bir fonksiyon olduğunu ispatlar. Özyineleme *iç içedir*: dıştaki çağrının ikinci argümanı fonksiyonun bir değeridir.

## Satırlar

$m$'yi sabitleyin ve $n \mapsto A(m, n)$ satırına $A_m$ deyin. Son iki denklemden, $n$ üzerinde tümevarımla şu elde edilir:
$$ A(m + 1, n) = A_m^{(n + 1)}(1), $$ {#eq:prec-ackermann-iterate}
yani $A_m$ satırı $1$'e $n + 1$ kez uygulanır. Demek ki her satır kendinden önceki satırı yineler. $A_0(n) = n + 1$ olduğundan $A(1, n) = 1 + (n + 1) = n + 2$ bulunur. Sonra $A(2, n)$, $1$'e $n + 1$ kez $2$ eklemektir, yani $A(2, n) = 2n + 3$. Aynı biçimde $A(3, n) = 2^{n + 3} - 3$ olur ve $A(4, n)$, $n + 3$ tane ikiden oluşan kuvvet kulesinin $3$ eksiğidir (@exr:prec-row-three, @exr:prec-ackermann-rows). @fig:prec-growth satırları $\log_2$ ölçeğinde çizer.

::: figure fig:prec-growth {fig=f5-prec-growth width=1.0}
$m = 0, 1, 2, 3$ ve $n \le 12$ için $n \mapsto A(m, n)$ satırları, $\log_2 A(m, n)$ ölçeğinde. İlk üç satır her adımda en çok $2$ artar ve $2^5$'in altında kalır. $m = 3$ satırı, $2^{n + 3} - 3$, bir doğruya yakındır. $m = 4$ satırında içi boş $A(4, 0) = 13$ ve $A(4, 1) = 65\,533$ noktaları vardır. Ok, sayfanın çok ötesindeki bir sonraki değeri, $2^{65\,536} - 3$ değerini gösterir.
:::

## Yığınlı bir program

@eq:prec-ackermann denklemleri, Go fonksiyonu `Ack`'ın yaptığı gibi özyinelemeli bir fonksiyonla çalıştırılabilir. Özyinelemenin neyi sakladığını görmek için onu açık bir sayı yığınıyla değiştirin. Yığının tepesindeki bir $m, n$ ikilisi, henüz hesaplanmamış $A(m, n)$ değerinin yerine geçer.

::: algorithm alg:prec-ackermann (Yığınla Ackermann-Péter)
Girdi: $m, n \in \mathbb{N}$. Çıktı: $A(m, n)$.

1. yığın $m, n$ olsun, $n$ tepede
2. yığında en az iki sayı varken: tepedeki iki sayıyı çekin, $m'$ alta, $n'$ üste olsun, ve
   - $m' = 0$ ise $n' + 1$ koyun;
   - $m' > 0$ ve $n' = 0$ ise önce $m' - 1$, sonra $1$ koyun;
   - $m' > 0$ ve $n' > 0$ ise sırayla $m' - 1$, $m'$, $n' - 1$ koyun
3. yığında kalan tek sayıyı döndürün
:::

Üç durum üç denkleme karşılık gelir. Sonuncusu, $A(m', n' - 1)$ değerini beklemek için $m' - 1$ koyar. Bu değeri üstündeki $m', n' - 1$ ikilisi hesaplar. Paketin `AckStack` fonksiyonu bunu yapar:

```go file=examples/F5/prec/ackermann.go region=stack
// AckStack computes A(m, n) with an explicit stack (alg:prec-ackermann).
// The stack starts as m, n. Each step pops the top two numbers m', n' and
// pushes n' + 1 when m' = 0, the pair m' - 1, 1 when n' = 0, and the triple
// m' - 1, m', n' - 1 otherwise. The run ends when one number is left. If
// show is not nil, it is called with the stack before each step and at the end.
func AckStack(m, n int, show func([]int)) (value, steps, height int) {
    s := []int{m, n}
    for len(s) > 1 {
        if show != nil {
            show(s)
        }
        height = max(height, len(s))
        a, b := s[len(s)-2], s[len(s)-1]
        s = s[:len(s)-2]
        switch {
        case a == 0:
            s = append(s, b+1)
        case b == 0:
            s = append(s, a-1, 1)
        default:
            s = append(s, a-1, a, b-1)
        }
        steps++
    }
    if show != nil {
        show(s)
    }
    return s[0], steps, height
}
```

@fig:prec-ackermann-stack, $2, 1$ girdisi için çalışmayı gösterir. Çalışma $14$ adım sürer ve yığın $5$ sayıya kadar büyür.

::: figure fig:prec-ackermann-stack {fig=f5-prec-ackermann-stack width=1.0}
@alg:prec-ackermann yığını, $2, 1$ girdisi için; her $t = 0, \dots, 14$ adımı için bir sütun, yığının tabanı altta, bir sonraki adımın çektiği iki sayı renkli. İlk adımlar $1, 2, 0$ ve $1, 1, 1$ yığınlarını verir. Yığın $9$ ve $10$. adımlarda en yüksektir, $5$ sayı; $14$. adımda yalnızca $A(2, 1) = 5$ tutar.
:::

::: proposition prop:prec-ackermann-computable (Ackermann-Péter fonksiyonu hesaplanabilirdir)
1. Her $s$ sayı listesi ve tüm $m, n$ için, @alg:prec-ackermann algoritmasının $s, m, n$ yığınından başlayan çalışması, yolda $s$'yi değiştirmeden $s, A(m, n)$ yığınına ulaşır. Özel olarak, $m, n$ girdisinde $A(m, n)$ ile durur.
2. $A$ tam ve hesaplanabilir bir fonksiyondur.
:::

::: proof
1. Sözlük sırasında $(m, n)$ üzerinde tümevarımla. $m = 0$ ise bir adım $s, n + 1$ verir. $m > 0$ ve $n = 0$ ise bir adım $s, m - 1, 1$ verir. $(m - 1, 1) < (m, 0)$ olduğundan tümevarıma göre çalışma sonra $s, A(m - 1, 1) = s, A(m, 0)$ yığınına ulaşır. $m, n > 0$ ise bir adım $s, m - 1, m, n - 1$ verir. Altında $s, m - 1$ listesi olan $(m, n - 1)$ ikilisi için tümevarımla çalışma $s, m - 1, A(m, n - 1)$ yığınına ulaşır. $(m, n)$'nin altındaki $(m - 1, A(m, n - 1))$ için tümevarımla çalışma sonra $s, A(m - 1, A(m, n - 1)) = s, A(m, n)$ yığınına ulaşır. Hiçbir durumda çalışma $s$'ye dokunmaz, çünkü yalnızca $s$'nin üstüne koyduğu sayıları çeker.
2. $A$ tanımı gereği tamdır. Bir yazmaç programı, tepesinde $a_k$ olan $a_1, \dots, a_k$ yığınını, @prop:prec-coding içindeki $\operatorname{code}(a_k, \dots, a_1)$ sayısı olarak, tepe önce gelecek biçimde tek bir yazmaçta tutabilir. O zaman çekmek $\operatorname{hd}$ ve $\operatorname{tl}$'dir, $a$ koymak $z \mapsto \operatorname{cons}(a, z)$'dir, iki sayı olup olmadığının testi $\operatorname{lh}(z) \ge 2$'dir. Bunlar @prop:prec-coding ve @thm:prec-computable ile hesaplanabilirdir. Böylece @alg:prec-ackermann döngülü bir makro programdır ve @prop:rgm-macro onu bir yazmaç programına çevirir. 1. madde gereğince bu program $A$'yı hesaplar.
:::

::: lean prop:prec-ackermann-computable
:::

Bu programın döngüsünün kaç tur döneceği önceden bilinmez ve $A$ ile birlikte büyür. Bir adım yığındaki en büyük sayıyı en çok $1$ artırır, bu yüzden çalışma en az $A(m, n) - \max(m, n)$ adım sürer (@exr:prec-compute). Adım sayısına $N(m, n)$ deyin. 1. maddenin ispatından şunlar çıkar:
$$ N(0, n) = 1, \qquad N(m + 1, 0) = 1 + N(m, 1), \qquad N(m + 1, n + 1) = 1 + N(m + 1, n) + N(m, A(m + 1, n)). $$
Böylece $N(1, n) = 2n + 2$ olur ve $m = 2$ ile $m = 3$ satırları şöyle başlar:

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $N(2, n)$ | $5$ | $14$ | $27$ | $44$ | $65$ | $90$ |
| $N(3, n)$ | $15$ | $106$ | $541$ | $2432$ | $10\,307$ | $42\,438$ |

Bu çalışmalarda en yüksek yığın $A(m, n)$ sayı tutar; örneğin $A(2, 1)$ için $5$, $A(3, 5)$ için $253$. $A(4, 1) = 65\,533$ için çalışma $2\,862\,984\,010$ adım sürer. `AckSteps` fonksiyonu $N$'yi özyinelemeyle hesaplar ve `TestAckermann` testi onu `AckStack` ile karşılaştırır.

## Büyüme

$A$'nın ilkel özyinelemeli olmadığının ispatı büyümeyi karşılaştırır. Birkaç eşitsizliğe ihtiyaç vardır ve her biri kısa bir tümevarımdır.

::: proposition prop:prec-ackermann-monotone (Monotonluk)
Tüm $m, n$ için:

1. $A(m, n) > n$;
2. $A(m, n + 1) > A(m, n)$;
3. $A(m + 1, n) \ge A(m, n + 1)$;
4. $A(m + 1, n) > A(m, n)$ ve $A(m, 0) \ge m + 1$;
5. tüm $m_1, m_2$ için, $K = \max(m_1, m_2)$ olmak üzere, $A(m_1, A(m_2, n)) < A(K + 2, n)$.

2\. ve 4. maddeler gereğince, $m \le m'$ ve $n \le n'$ olduğunda $A(m, n) \le A(m', n')$ olur.
:::

::: proof
1. $m$ üzerinde ve her $m$ için $n$ üzerinde tümevarımla. $A(0, n) = n + 1 > n$. $A(m + 1, 0) = A(m, 1) > 1 > 0$. $A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n) > n$, yani $A(m + 1, n + 1) \ge n + 2$.
2. $A(0, n + 1) = n + 2 > n + 1$. 1. madde gereğince $A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n)$.
3. $n$ üzerinde tümevarımla. $n = 0$ için iki taraf da $A(m, 1)$'dir. $n + 1$ için: tümevarımla $A(m + 1, n) \ge A(m, n + 1) > n + 1$, yani $A(m + 1, n) \ge n + 2$. O zaman 2. madde gereğince $A(m + 1, n + 1) = A(m, A(m + 1, n)) \ge A(m, n + 2)$.
4. 3\. ve 2. maddeler gereğince $A(m + 1, n) \ge A(m, n + 1) > A(m, n)$. Demek ki $A(m, 0)$, $A(0, 0) = 1$'den başlayarak $m$ ile kesin olarak artar ve $A(m, 0) \ge m + 1$ olur.
5. İfadeden sonraki açıklamaya göre $A(m_1, A(m_2, n)) \le A(K, A(K, n))$. 4. madde gereğince $A(K, n) < A(K + 1, n)$, yani 2. madde gereğince $A(K, A(K, n)) < A(K, A(K + 1, n)) = A(K + 1, n + 1)$. 3. madde gereğince $A(K + 1, n + 1) \le A(K + 2, n)$.
:::

::: lean prop:prec-ackermann-monotone
:::

::: theorem thm:prec-ackermann-dominates (Ackermann-Péter baskındır) {lean="none: Mathlib has the bound by the Ackermann-Péter function only for functions of one argument"}
Her ilkel özyinelemeli $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonu için, öyle bir $m$ sayısı vardır ki tüm $x \in \mathbb{N}^k$ değerlerinde $f(x) < A(m, \max x)$ olur.
:::

::: proof
Terimler üzerinde tümevarımla. Tüm $x$ için $f(x) < A(m, \max x)$ olduğunda $m$'ye $f$ için bir *sınır* deyin. $m$ bir sınırsa, @prop:prec-ackermann-monotone önermesinin 4. maddesi gereğince her $m' \ge m$ de bir sınırdır. Aşağıda geçen maddeler bu önermenin maddeleridir; $A(1, n) = n + 2$ ve $A(2, n) = 2n + 3$ satırları @eq:prec-ackermann-iterate satırlarıdır.

*Başlangıç fonksiyonları.* $\operatorname{zero}(x) = 0 < A(0, x)$, $\operatorname{succ}(x) = x + 1 < x + 2 = A(1, x)$ ve $\operatorname{proj}^k_i(x) = x_i \le \max x < A(0, \max x)$.

*Bileşke.* $h = g \circ (f_1, \dots, f_l)$ olsun ve $K$, $g, f_1, \dots, f_l$ fonksiyonlarının her birinin bir sınırına eşit ya da ondan büyük olsun. $y = (f_1(x), \dots, f_l(x))$ olsun. O zaman $\max y < A(K, \max x)$, yani 2. madde gereğince şu olur:
$$ h(x) = g(y) < A(K, \max y) < A(K, A(K, \max x)) < A(K + 2, \max x), $$
son adım 5. madde gereğincedir. Demek ki $K + 2$, $h$ için bir sınırdır.

*Özyineleme.* $h = \operatorname{Rec}(f, g)$ olsun ve $M$, hem $f$'nin hem $g$'nin birer sınırına eşit ya da onlardan büyük olsun. $s = \max x$ yazın. $y$ üzerinde tümevarımla şunu gösteririz:
$$ h(x, y) < A(M + 1, s + y). $$ {#eq:prec-dominate-step}
$y = 0$ için $h(x, 0) = f(x) < A(M, s) \le A(M + 1, s)$. Adım için, $g$'nin $x$, $y$ ve $h(x, y)$ argümanlarının hepsi $A(M + 1, s + y)$'den küçüktür: ilk ikisi en çok $s + y$ kadardır ve bu sayı 1. madde gereğince daha küçüktür, üçüncüsü de tümevarımla. Bu yüzden 2. madde gereğince şu olur:
$$ \begin{aligned} h(x, y + 1) &= g(x, y, h(x, y)) < A(M, \max(s, y, h(x, y))) \\ &< A(M, A(M + 1, s + y)) = A(M + 1, s + y + 1). \end{aligned} $$
Şimdi $t = \max(x, y) = \max(s, y)$ olsun. O zaman $s + y \le 2t < A(2, t)$. $K = \max(M + 1, 2)$ ile @eq:prec-dominate-step ve 2. ile 5. maddeler şunu verir:
$$ h(x, y) < A(M + 1, A(2, t)) \le A(K, A(K, t)) < A(K + 2, t). $$
Demek ki $K + 2$, $h$ için bir sınırdır.

$h = \operatorname{Rec}(a, g)$ için, $M$ hem $g$'nin bir sınırına eşit ya da ondan büyük olsun hem de $M \ge a$ olsun. O zaman tüm $y$ için $h(y) < A(M + 1, y)$ olur: $y = 0$ için 4. madde gereğince $h(0) = a < a + 1 \le A(a, 0) \le A(M + 1, 0)$; ve $y < A(M + 1, y)$ olduğundan (1. madde) $h(y + 1) = g(y, h(y)) < A(M, \max(y, h(y))) < A(M, A(M + 1, y)) = A(M + 1, y + 1)$. Demek ki $M + 1$, $h$ için bir sınırdır.
:::

@fig:prec-domination teoremin faktöriyel üzerindeki işleyişini gösterir. $m = 3$ satırı $n!$'in üstünde yalnızca $n = 5$'e kadar kalır, $m = 4$ satırı ise her $n$ için üstünde kalır.

::: figure fig:prec-domination {fig=f5-prec-domination width=1.0}
Faktöriyel ve $A$'nın iki satırı, $\log_2$ ölçeğinde. Faktöriyel $n \le 5$ için $A(3, n) = 2^{n + 3} - 3$ satırının altındadır ve $n = 6$'dan itibaren üstündedir; orada $6! = 720 > A(3, 6) = 509$. $m = 4$ satırı $A(4, 0) = 13$ ve $A(4, 1) = 65\,533$ ile başlar ve $A(4, 2) = 2^{65\,536} - 3$ değeri $12!$'in üstünde ve çok ötesindedir. @thm:prec-ackermann-dominates teoremi, her $n$ için $n!$'in üstünde kalan bir satır olduğunu garanti eder.
:::

::: theorem thm:prec-ackermann-not-pr (Ackermann-Péter ilkel özyinelemeli değildir)
$n \mapsto A(n, n)$ fonksiyonu ilkel özyinelemeli değildir, $A$ da değildir. İkisi de tamdır ve hesaplanabilirdir.
:::

::: proof
$d(n) = A(n, n)$ fonksiyonunun ilkel özyinelemeli olduğunu varsayın. @thm:prec-ackermann-dominates teoremine göre öyle bir $m$ vardır ki tüm $n$ için $d(n) < A(m, n)$ olur. $n = m$ noktasında bu $A(m, m) < A(m, m)$ der ve bu yanlıştır. $A$ ilkel özyinelemeli olsaydı, $d = A \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)$ de öyle olurdu. İkisi de @prop:prec-ackermann-computable önermesiyle hesaplanabilirdir.
:::

::: lean thm:prec-ackermann-not-pr
:::

Demek ki ilkel özyinelemeli fonksiyonlar, hesaplanabilir tam fonksiyonların hepsi değildir. @thm:prec-loop teoremine göre hiçbir LOOP programı, derinliği ne olursa olsun, $A$'yı hesaplamaz: @alg:prec-ackermann programı, başlarken kaç tur döneceği bilinmeyen bir döngüye ihtiyaç duyar.

## Bağlantı: D12'deki birleştir-bul yapısı

D12, birleştir-bul yapısını $A_0(j) = j + 1$ ve $A_k(j) = A_{k - 1}^{(j + 1)}(j)$ ile kendi fonksiyonuyla çözümledi (@def:dsu-ackermann) ve F5'in böyle bir fonksiyonun hesaplanabilir ama ilkel özyinelemeli olmadığını göstereceğine söz verdi. Onun özyinelemesi @eq:prec-ackermann-iterate biçimindedir, ama yinelemeyi $1$'den değil $j$'den başlatır.

İki fonksiyon birbirine yakındır. Bu paragrafta D12'nin fonksiyonuna $A'_k$ deyin. Tüm $k$ ve tüm $j \ge 1$ için $A(k, j) \le A'_k(j)$ olduğunu ileri sürüyoruz. $k = 0$ için ikisi de $j + 1$'dir. İddianın $k$ için doğru olduğunu varsayın. D12, $A'_k$ fonksiyonunun artan olduğunu ispatladı (@prop:dsu-ackermann-values), buradaki $A_k$ satırı da @prop:prec-ackermann-monotone ile artandır. $j \ge 1$ için
$$ A(k + 1, j) = A_k^{(j + 1)}(1) \le A_k^{(j + 1)}(j) \le {A'_k}^{(j + 1)}(j) = A'_{k + 1}(j). $$
İlk adım $A_k$'nın artan olmasını kullanır. İkinci adım yinelemeleri her uygulamada tek tek karşılaştırır: $a \le b$ ve $a \ge 1$ ise $A_k(a) \le A'_k(a) \le A'_k(b)$ olur.

Böylece $k \ge 1$ için $A'_k(k) \ge A(k, k)$ olur ve D12'nin $k \mapsto A'_k(k)$ köşegeni de ilkel özyinelemeli değildir. Öyle olsaydı @thm:prec-ackermann-dominates teoremi, tüm $n$ için $A'_n(n) < A(m, n)$ olacak şekilde bir $m \ge 1$ verirdi ve $n = m$ noktasında $A(m, m) \le A'_m(m) < A(m, m)$ olurdu. Aynı köşegen yöntemi, $A(n, n)$ kadar hızlı ya da daha hızlı büyüyen her fonksiyon için geçerlidir. Böyle bir fonksiyonun tersi, D12'deki $\alpha$ tersiyle aynı nedenle yavaş büyür: $A(4, 4) \ge A(4, 2) = 2^{65\,536} - 3$ olduğundan, $A(k, k) \ge n$ koşulunu sağlayan en küçük $k$, $n \le 2^{65\,536} - 3$ olan her $n$ için en çok $4$'tür.

::: check chk:prec-ackermann
1. $A(1, 2)$ ve $A(2, 2)$ değerlerini @eq:prec-ackermann denklemlerinden hesaplayın ve satırlarla kontrol edin.
2. @alg:prec-ackermann algoritmasının $1, 2$ girdisindeki yığınlarını yazın. Çalışma kaç adım sürer?
3. @thm:prec-ackermann-dominates teoreminin ispatında, $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$ için teorem hangi sınırı verir? Daha küçük bir sınır doğru mudur?
:::

---
title: "Kopan zincirler ve daha güçlü adımlar"
source: content/S20-sequences-and-series/08-proof-by-induction/05-dmn-pitfalls.md
source_hash: "a70d66f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tümevarımla ispat iki parçaya da ihtiyaç duyar. Bu kısım, parçalardan biri eksik ya da yanlış olduğunda neyin ters gittiğini gösterir. Sonra adımın daha güçlü bir biçimini verir ve iki örnek sunar: asal çarpanlar ve Fibonacci sayıları.

## Başlangıcı olmayan bir adım

$P(n)$, “$n^2 + n$ tek sayıdır” önermesi olsun. Adım işler. $n^2 + n$ tek sayı ise
$$ (n + 1)^2 + (n + 1) = (n^2 + n) + 2(n + 1) $$
sayısı tek sayı ile çift sayının toplamıdır, yani tek sayıdır. Ama $P(1)$ “2 tek sayıdır” der ve bu yanlıştır. Gerçekte $n^2 + n = n(n + 1)$ her zaman çifttir, çünkü ardışık iki sayıdan biri çifttir. Bu, @fig:dmn-dominoes içindeki resmin (b) parçasıdır: sıra hazırdır ama hiçbir domino devrilmez.

Ters hata, adımı olmayan bir başlangıçtır. @sec:dmn-patterns kısmındaki Euler'in $n^2 + n + 41$ ifadesinin 40 doğru durumu vardır ama adımı yoktur ve devrilme $n = 40$'ta durur.

## Bütün atlar aynı renktedir

İşte ünlü bir yanlış ispat; at grupları @fig:dmn-horses içindeki resimdedir. Devamını okumadan önce hatayı bulun.

“İddia: $n \ge 1$ attan oluşan her grupta bütün atlar aynı renktedir. Başlangıç adımı: bir attan oluşan grubun tek bir rengi vardır. Tümevarım adımı: iddianın $n$ attan oluşan gruplar için doğru olduğunu varsayın ve $n + 1$ attan oluşan bir grup alın. Son atı çıkarın: tümevarım hipotezine göre ilk $n$ atın tek bir rengi vardır. İlk atı çıkarın: son $n$ atın da tek bir rengi vardır. Ortadaki atlar iki gruba da aittir, bu yüzden iki renk aynıdır ve $n + 1$ atın hepsi tek bir renktedir.”

::: figure fig:dmn-horses {fig=s20-dmn-horses width=1}
(a) $n + 1 = 5$ at için ilk dört at ile son dört at ortadaki üç atı paylaşır, bu yüzden iki renk aynıdır. (b) $n + 1 = 2$ at için ilk grup ile son grubun ortak atı yoktur ve bu akıl yürütme çöker.
:::

::: pitfall pit:dmn-horses (Adım her n için işlemelidir)
Adım, iki grupta da bulunan bir at kullanır. @fig:dmn-horses içindeki (b) resmi, $n = 1$ için böyle bir atın olmadığını gösterir: gruplar birinci at ve ikinci attır. Bu yüzden $P(1)$, $P(2)$'yi gerektirmez ve zincir ilk okta kopar. Bir tümevarım adımı, başlangıç değerinden itibaren her $n$ için, en küçük $n$ için de işlemelidir.
:::

## Daha güçlü bir adım

Bazen $P(n + 1)$, $P(n)$'den çıkmaz ama daha önceki önermelerden çıkar. Örneğin $360 = 8 \cdot 45$ olur. 360'ı asal çarpanlarına ayırmak için 8'i ve 45'i ayırırız ve bunlar 359'dan çok uzaktır.

::: theorem thm:dmn-strong (Daha önceki bütün durumlarla tümevarım)
Her $n \ge m$ doğal sayısı için $P(n)$ bir açık önerme olsun. $P(m)$'nin doğru olduğunu ve her $n \ge m$ için $P(m), P(m + 1), \dots, P(n)$ önermelerinin hepsi doğruysa $P(n + 1)$'in de doğru olduğunu varsayın. O zaman her $n \ge m$ için $P(n)$ doğrudur.
:::

::: proof
$Q(n)$, “$P(m), P(m + 1), \dots, P(n)$ önermelerinin hepsi doğrudur” önermesi olsun. O zaman $Q(m)$, $P(m)$'dir ve doğrudur. $Q(n)$ doğruysa varsayıma göre $P(n + 1)$ doğrudur, dolayısıyla $Q(n + 1)$ de doğrudur. @thm:dmn-from-m gereğince $Q(n)$ her $n \ge m$ için doğrudur, $P(n)$ de öyle.
:::

Bu biçime güçlü tümevarım denir. İspatladığı şey bakımından daha güçlü değildir ama hipotezi kullanılacak daha fazla şey verir.

::: proposition prop:dmn-primes (Her sayı asalların çarpımıdır)
$n \ge 2$ olan her doğal sayı bir [[prime-number|asal sayıdır]] ya da asalların çarpımıdır.
:::

::: proof
@thm:dmn-strong teoremini $m = 2$ ile kullanırız. Başlangıç adımı: 2 asaldır. Adım: 2'den $n$'ye kadar her sayının asal ya da asalların çarpımı olduğunu varsayın ve $n + 1$'e bakın. $n + 1$ asalsa işimiz biter. Değilse $n + 1 = ab$ olur ve $a$ ile $b$, 2 ile $n$ arasında doğal sayılardır. Hipoteze göre $a$ ve $b$ asal ya da asalların çarpımıdır, bu yüzden $ab$ de asalların çarpımıdır.
:::

@fig:dmn-primes ispatı bir ağaç olarak gösteriyor. Asal olmayan her sayı iki küçük çarpana ayrılır ve yapraklar asallardır. Bu, [[factorization-into-primes|asal çarpanlara ayrılışın]] var olduğunu ispatlar. Bu ayrılışın tek olması daha zor bir teoremdir ve F1 İspatlar cildinde ispatlanır.

::: figure fig:dmn-primes {fig=s20-dmn-primes width=0.55}
$360$ için bir çarpan ağacı. Sayı $8 \cdot 45$ olarak ayrılır, sonra $8 = 2 \cdot 4$, $4 = 2 \cdot 2$ ve $45 = 5 \cdot 9$, $9 = 3 \cdot 3$ olur. Yapraklar $360 = 2 \cdot 2 \cdot 2 \cdot 3 \cdot 3 \cdot 5$ eşitliğini verir.
:::

## İki başlangıç adımı: Fibonacci sayıları

Bölüm 7'deki [[fibonacci-sequence|Fibonacci dizisi]], $F_1 = 1$, $F_2 = 1$ ve $F_{n + 2} = F_{n + 1} + F_n$ [[recursive-rule|indirgeme bağıntısı]] ile verilir (@def:rcs-fibonacci). Her terim kendinden önceki iki terime bağlıdır. Bu yüzden $F_n$ hakkındaki bir ispat çoğu zaman $n = 1$ ve $n = 2$ için iki başlangıç adımına ve $P(n + 2)$'yi ispatlamak için $P(n)$ ile $P(n + 1)$'i kullanan bir tümevarım adımına ihtiyaç duyar. Bu, @thm:dmn-strong teoreminin özel bir durumudur.

Bölüm 7 tümevarımı adını koymadan zaten kullanmıştı. @prop:rcs-same-start önermesinin ispatı bir tümevarım ispatıdır: başlangıç adımı $a_1 = b_1$, tümevarım adımı ise “$a_n = b_n$ ise $a_{n + 1} = b_{n + 1}$”dir. @sec:dmn-sums kule bulmacasını bu gözle okudu. @thm:rcs-binet teoremindeki Binet formülünün ispatı iki başlangıç adımlı bir tümevarımdır. Başlangıç adımları $G_1 = F_1$ ve $G_2 = F_2$, tümevarım adımı ise $G_{n + 2} = G_{n + 1} + G_n = F_{n + 1} + F_n = F_{n + 2}$'dir.

Bölüm 7 Cassini özdeşliğini bir tabloda kontrol etti ve ispatı bu bölüme bıraktı (@thm:rcs-cassini). $F_0 = 0$ ile ispat şöyledir.

::: theorem thm:dmn-cassini (Cassini özdeşliği)
$n \ge 1$ olan her doğal sayı için $F_{n + 1} F_{n - 1} - F_n^2 = (-1)^n$.
:::

::: proof
Başlangıç adımı. $n = 1$ için $F_2 F_0 - F_1^2 = 1 \cdot 0 - 1 = -1$.

Tümevarım adımı. Bir $n \ge 1$ için $F_{n + 1} F_{n - 1} - F_n^2 = (-1)^n$ olduğunu varsayalım. $F_{n + 2} F_n - F_{n + 1}^2 = (-1)^{n + 1}$ olduğunu göstermeliyiz. $F_{n + 2}$ yerine $F_{n + 1} + F_n$ yazın:
$$ F_{n + 2} F_n - F_{n + 1}^2 = F_{n + 1} F_n + F_n^2 - F_{n + 1}^2 = F_n^2 - F_{n + 1}(F_{n + 1} - F_n). $$
Kurala göre $F_{n + 1} - F_n = F_{n - 1}$ olur. Böylece sol taraf, tümevarım hipotezine göre $F_n^2 - F_{n + 1} F_{n - 1} = -(-1)^n = (-1)^{n + 1}$ olur.

Tümevarımla özdeşlik her $n \ge 1$ için doğrudur.
:::

Adım, $n$ için olan ifadeyi $n + 1$ için olan ifadeye dönüştürür ve bu sırada işaret tersine döner. Bölüm 7'deki tabloda işaretin değişmesinin nedeni budur.

::: check chk:dmn-pitfalls
1. $P(n)$, “$n = n + 1$” önermesi olsun. $P(n)$'nin $P(n + 1)$'i gerektirdiğini gösterin. $P(n)$ neden yanlıştır?
2. Atlarla ilgili ispatta adım hangi $n$ için işe yarar?
3. 84 için bir çarpan ağacı çizin.
4. Cassini özdeşliğini $n = 9$ için $F_8 = 21$, $F_9 = 34$ ve $F_{10} = 55$ ile kontrol edin.
:::

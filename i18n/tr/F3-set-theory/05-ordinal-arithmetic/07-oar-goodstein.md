---
title: Goodstein teoremi
source: content/F3-set-theory/05-ordinal-arithmetic/07-oar-goodstein.md
source_hash: "73dad47e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümün açılışındaki sayılara geri döner. Bu sayıların kuralı yalnızca doğal sayıları kullanır, ama bu sayıların $0$'a ulaştığının ispatı $\varepsilon_0$'dan küçük ordinalleri kullanır.

## Kalıtsal yazım

Bir $b \ge 2$ doğal sayısı sabitleyin. $n$ sayısını *kalıtsal $b$ tabanlı yazımla* yazmak için, önce onu $b$ tabanında $n = b^{e_1} \cdot d_1 + \dots + b^{e_k} \cdot d_k$ biçiminde yazın; burada $e_1 > \dots > e_k$ olur ve $d_i$ basamakları $0 < d_i < b$ koşulunu sağlar. Sonra her $e_i$ üssünü de aynı biçimde kalıtsal $b$ tabanlı yazımla yazın. Üsler $n$'den küçüktür, çünkü $e < b^e \le n$, bu yüzden süreç biter. Örneğin 2 tabanında,

$$
35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1 .
$$

Bu yazım üzerinde iki işlem etki eder. *Artırma* $B_b(n)$, her $b$ yerine $b + 1$ koyar ve değeri hesaplar. *Ordinal* $o_b(n)$, her $b$ yerine $\omega$ koyar:

$$
B_2(35) = 3^{3^3 + 1} + 3 + 1 , \qquad o_2(35) = \omega^{\omega^\omega + 1} + \omega + 1 .
$$

Sembollerle, $B_b(0) = o_b(0) = 0$ ve yukarıdaki gibi yazılmış $n$ için,

$$
B_b(n) = \sum_i (b + 1)^{B_b(e_i)} \cdot d_i , \qquad o_b(n) = \sum_i \omega^{o_b(e_i)} \cdot d_i .
$$ {#eq:oar-bump}

@fig:oar-hereditary-base içindeki resim, 35'in artırılmasını tek bir ağaç üzerinde etiketlerin değişmesi olarak gösterir.

::: figure fig:oar-hereditary-base {fig=f3-oar-hereditary-base width=0.95}
2 tabanından 3 tabanına artırma. $35 = 2^{2^2 + 1} + 2 + 1$ sayısının kalıtsal 2 tabanlı yazımının ağacı aynı kalır; yalnızca her düğümdeki taban değişir. 2 tabanıyla okunursa ağaç 35'tir. 3 tabanıyla okunursa $3^{28} + 4$ olur, yaklaşık $2.3 \cdot 10^{13}$. $\omega$ ile okunursa $\omega^{\omega^\omega + 1} + \omega + 1$ ordinalidir.
:::

::: lemma lem:oar-hereditary (Bir yazımın ordinali)
$b \ge 2$ olsun.

1. $m < n$ ise $o_b(m) < o_b(n)$ ve $B_b(m) < B_b(n)$ olur.
2. $B_b(n)$ sayısının kalıtsal $(b + 1)$ tabanlı yazımı, $n$'nin yazımında $b$ yerine $b + 1$ konularak elde edilir. Yani $o_{b + 1}(B_b(n)) = o_b(n)$.
:::

::: proof
1. $n$ üzerinde güçlü tümevarım kullanırız. $n$'nin $b$ tabanlı yazımı, @def:oar-normal-form anlamında $b$ tabanlı normal biçimidir ve @prop:oar-normal-compare ispatı her $b \ge 2$ tabanında işler. Bu yüzden ancak ve ancak $m$ ve $n$'nin yazımları o önermenin iki durumundan birini sağlıyorsa $m < n$ olur. Tümevarım hipotezi gereğince $o_b$ ve $B_b$, $n$'den küçük olan üslerin sırasını korur. Bu yüzden $m$ ve $n$'nin @eq:oar-bump biçimleri, $\omega$ tabanında ve $b + 1$ tabanında aynı durumu sağlar. Basamakları $b < b + 1 < \omega$ değerlerinin altında olduğu için bu biçimler normal biçimlerdir ve @prop:oar-normal-compare iddiayı verir.
2. Madde 1 gereğince @eq:oar-bump içindeki $B_b(e_i)$ üsleri kesin azalır ve $d_i$ basamakları $b + 1$'in altındadır. Bu yüzden toplam, $B_b(n)$'nin $(b + 1)$ tabanlı normal biçimidir. $n$ üzerinde tümevarımla, her $B_b(e_i)$ üssünün yazımı, $e_i$'nin yazımında $b$ yerine $b + 1$ konularak elde edilir. Tabanları $\omega$ olarak okumak $o_{b + 1}(B_b(n)) = o_b(n)$ verir.
:::

## Goodstein dizileri

::: definition def:oar-goodstein (Goodstein dizisi)
Bir $n$ doğal sayısının *Goodstein dizisi* $g_0, g_1, g_2, \dots$ dizisidir; burada $g_0 = n$ ve

$$
g_{k + 1} = \begin{cases} B_{k + 2}(g_k) - 1 & \text{eğer } g_k > 0, \\ 0 & \text{eğer } g_k = 0. \end{cases}
$$

Yani $k$. terim $k + 2$ tabanında yazılır, $k + 3$ tabanına artırılır ve bir eksiltilir.
:::

::: example ex:oar-goodstein (İki dizi)
1. $n = 3$ için: 2 tabanında $3 = 2 + 1$. Artırma $3 + 1 = 4$ verir, yani $g_1 = 3$. 3 tabanında $3 = 3^1$ olur ve bu $4$'e artırılır, yani $g_2 = 3$. 4 tabanında $3$ tek basamaklıdır ve dizi $3, 2, 1, 0$ diye devam eder. Böylece dizi $3, 3, 3, 2, 1, 0$ olur ve 5 adımda $0$'a ulaşır. Ordinaller $\omega + 1$, $\omega$, $3$, $2$, $1$, $0$'dır.
2. $n = 4$ için: $4 = 2^2$ ve ordinali $\omega^\omega$'dır. Sonra $g_1 = 3^3 - 1 = 26 = 3^2 \cdot 2 + 3 \cdot 2 + 2$ olur ve ordinali $\omega^2 \cdot 2 + \omega \cdot 2 + 2$'dir. Sonraki terimler $41 = 4^2 \cdot 2 + 4 \cdot 2 + 1$, $60 = 5^2 \cdot 2 + 5 \cdot 2$, $83 = 6^2 \cdot 2 + 6 + 5$ ve $109 = 7^2 \cdot 2 + 7 + 4$'tür. Bunların ordinalleri $\omega^2 \cdot 2 + \omega \cdot 2 + 1$, $\omega^2 \cdot 2 + \omega \cdot 2$, $\omega^2 \cdot 2 + \omega + 5$ ve $\omega^2 \cdot 2 + \omega + 4$'tür ve her adımda düşer.
:::

::: theorem thm:oar-goodstein (Goodstein teoremi)
Her Goodstein dizisi $0$'a ulaşır.
:::

::: proof
$o_k = o_{k + 2}(g_k)$ olsun; bu, $k$. terimin kendi tabanında okunan ordinalidir. Her $o_k$ sonlu bir ağaçtır, bu yüzden @prop:oar-epsilon-zero gereğince $o_k < \varepsilon_0$ olur. $g_k > 0$ olsun ve $b = k + 2$ alalım. O zaman $g_{k + 1} = B_b(g_k) - 1 < B_b(g_k)$ olur, bu yüzden @lem:oar-hereditary gereğince şu olur:

$$
o_{k + 1} = o_{b + 1}(g_{k + 1}) < o_{b + 1}(B_b(g_k)) = o_b(g_k) = o_k .
$$

Yani terimler pozitif olduğu sürece ordinaller kesin azalır. Kesin azalan bir ordinal dizisi, @prop:wo-basic-facts gereğince sonludur. Bu yüzden bir $g_k$ terimi $0$ olur.
:::

Artırma sayıları büyütür ama ağacı değiştirmez. Sonra eksiltme ağacı biraz alçaltır ve ağaçlar iyi sıralıdır. $n = 4$ için sayılar uzun süre büyür: $0$'a eşit olan ilk terim $k = 3 \cdot 2^{402653211} - 3$ olan $g_k$ terimidir [@oeisa056193]. @fig:oar-goodstein-growth içindeki resim başlangıcı gösterir.

::: figure fig:oar-goodstein-growth {fig=f3-oar-goodstein-growth width=0.9}
4'ün Goodstein dizisinin ilk 40 terimi, logaritmik ölçekte. Terimler bu adımların her birinde artar. Dizi tepe noktasına resmin çok ötesinde ulaşır ve ancak sonra $0$'a düşer.
:::

::: algorithm alg:oar-goodstein (Goodstein adımı)
1. girdi: bir $g > 0$ terimi ve onun $b$ tabanı
2. $g$'yi kalıtsal $b$ tabanında bir $T$ ağacı olarak yazın
3. $T$'yi, $b$ yerine $b + 1$ koyarak hesaplayın; değere $h$ deyin
4. $h - 1$ değerini, yani $b + 1$ tabanındaki sonraki terimi, döndürün
:::

Go fonksiyonu `GoodsteinStep`, ağacı paketin biçiminde $o_b(g)$ ordinalini döndüren `Hereditary` ile kurar ve onu `Eval` ile $b + 1$ tabanında hesaplar. Değerler hızla büyür, bu yüzden `math/big` paketinin `*big.Int` tipindedir:

```go file=examples/F3/cnf/cnf.go region=goodstein
if n.Sign() == 0 {
    return new(big.Int)
}
bumped := Eval(Hereditary(n, b), big.NewInt(b+1))
return bumped.Sub(bumped, big.NewInt(1))
```

Testler, 3'ün dizisinin $3, 3, 3, 2, 1, 0$ olduğunu, 4'ün dizisinin $4, 26, 41, 60, 83, 109$ ile başladığını ve `Hereditary(g, b)` ordinallerinin 3, 4 ve 5'in dizileri boyunca kesin düştüğünü kontrol eder.

## Peano aritmetiğinin ispatlayamadığı şey

Goodstein teoreminin ifadesi yalnızca doğal sayılarla ilgilidir: her $n$ için $g_k = 0$ olan bir $k$ vardır. Kirby ve Paris 1982'de bu ifadenin, doğal sayıların tümevarımlı birinci mertebeden teorisi olan Peano aritmetiğinde ispatlanamayacağını ispatladı [@kirby1982]. Bu sonucu yalnızca belirtiyoruz, ispatlamıyoruz; F2 birinci mertebeden teorileri ve modellerini ele alır. Bu yüzden teoremin her ispatı, $\mathbb{N}$ üzerindeki tümevarımın ötesinde bir şey kullanmak zorundadır. Yukarıdaki ispat, $\varepsilon_0$'dan küçük ordinallerin iyi sıralamasını kullanır.

::: check chk:oar-goodstein
1. $100$ sayısını kalıtsal $3$ tabanlı yazımla yazın ve $o_3(100)$ ile $B_3(100)$ değerlerini verin.
2. $2$'nin Goodstein dizisini, her terimin ordinaliyle birlikte hesaplayın.
3. 4'ün dizisinde $g_3 = 60$ teriminin ordinali, bir limit olan $\omega^2 \cdot 2 + \omega \cdot 2$ ordinalidir. $g_4$ sayısının 6 tabanındaki yazımı nedir ve yazımın hangi basamağı $\omega$ teriminin yerini aldı?
:::

---
title: "İlkel karakterler"
source: content/T3-analytic-number-theory/04-characters-l-functions/03-anch-primitive-characters.md
source_hash: "b517b895"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1, 5, 7, 11$'de değerleri $1, -1, 1, -1$ olan, $12$ modülündeki karakter, $3$ modülündeki $\chi(2) = -1$ olan karakterdir ve $12$ modülü yalnızca çift sayılarda sıfırlar ekler. Gauss toplamları ve $L(s, \chi)$ için formüller ancak böyle eklemeler olmadan temizdir.

## İndüklenmiş karakterler

$d$, $q$'yu bölsün ve $\psi$, $d$ modülünde bir karakter olsun.
$$ \chi(n) = \begin{cases} \psi(n) & \text{eğer } \gcd(n, q) = 1 , \\ 0 & \text{diğer durumlarda} \end{cases} $$
fonksiyonu $q$ modülünde bir karakterdir. Buna $\psi$'nin **q modülüne göre indüklenmiş karakter**i (induced character modulo q) denir ve $\psi$'nin $\chi$'yi *indüklediğini* söyleriz.

::: lemma lem:anch-induced (Bir karakterin ne zaman indüklenmiş olduğu)
$d \mid q$ ve $\chi$, $q$ modülünde bir karakter olsun. $d$ modülündeki bir karakter $\chi$'yi ancak ve ancak şu koşul sağlanırsa indükler:
$$ \chi(n) = 1 \quad \text{şu koşullu bütün } n \text{ için: } \gcd(n, q) = 1 \text{ ve } n \equiv 1 \pmod d . $$ {#eq:anch-induced-test}
$d$ modülündeki bu karakter biriciktir.
:::

::: proof
$\psi$, $\chi$'yi indüklüyorsa böyle $n$'ler için $\chi(n) = \psi(n) = \psi(1) = 1$'dir.

Şimdi @eq:anch-induced-test koşulunu varsayın. $d$ modülünde $\gcd(n, d) = 1$ olan her $n$ sınıfı, $q$ ile aralarında asal bir sayı içerir. Bunun için $r$, $q$'yu bölen ama ne $d$'yi ne de $n$'yi bölen asalların çarpımı olsun ve $m = n + dr$ alın. $q$'nun bir $p$ asal çarpanı, $n$ ve $dr$ sayılarından tam olarak birini böler. Demek ki $p \nmid m$ ve $\gcd(m, q) = 1$ olur.

$\psi(n) = \chi(m)$ alın. Bu, $m$'nin seçimine bağlı değildir. $m'$ başka bir seçimse $u$, $q$ modülünde $m' \equiv mu$'nun bir çözümü olsun. O zaman $u$, $q$ ile aralarında asaldır ve $d$ modülünde $u \equiv 1$'dir, dolayısıyla $\chi(u) = 1$ ve $\chi(m') = \chi(m)$ olur. $\gcd(n, d) > 1$ için $\psi(n) = 0$ ile $d$ modülünde bir karakter elde ederiz, çünkü iki seçimin çarpımı çarpım için bir seçimdir. Bu karakter $\chi$'yi indükler. $\chi$'yi indükleyen başka herhangi bir karakterin $m$'deki değeri aynıdır.
:::

::: example ex:anch-induced-twelve (İki test)
$12$ modülündeki $1, -1, 1, -1$ karakteri, $3$ modülünde $n \equiv 1$ olan $1$ ve $7$ sınıflarının ikisinde de $1$'dir, dolayısıyla $3$ modülünden indüklenmiştir. $1, -1, -1, 1$ karakteri $7 \equiv 1 \pmod 6$'da ve $5 \equiv 1 \pmod 4$'te $-1$'dir. Demek ki ne $6$'dan, ne $4$'ten, ne de bunların bölenlerinden indüklenmiştir.
:::

## Kondüktör

::: theorem thm:anch-primitive (Bir karakterin ardındaki ilkel karakter)
$\chi$, $q \ge 1$ modülünde bir karakter olsun.

1. $\chi$, $d$ ve $d'$ modüllerinden indüklenmişse $\gcd(d, d')$ modülünden de indüklenmiştir.
2. $\chi$'nin indüklendiği en küçük bir $f$ modülü vardır. Bu modül ötekilerin hepsini böler.
3. $f$ modülünde $\chi$'yi indükleyen $\chi^*$ karakteri biriciktir ve $f$'nin hiçbir has böleninden indüklenmiş değildir.
:::

::: proof
Madde 1 için $e = \gcd(d, d')$ olsun ve $n$, $q$ ile aralarında asal ve $e$ modülünde $n \equiv 1$ olsun. @lem:anch-induced gereğince $\chi(n) = 1$ olduğunu göstermeliyiz. $e$, $n - 1$'i böldüğünden $dx \equiv n - 1 \pmod{d'}$ olan bir $x$ tam sayısı vardır. $m = 1 + dx$ alın. O zaman $m \equiv 1 \pmod d$ ve $m \equiv n \pmod{d'}$ olur. Demek ki $m$, $d$ ile ve $d'$ ile, dolayısıyla bunların $q$'yu bölen $l$ en küçük ortak katıyla aralarında asaldır. @lem:anch-induced ispatının ilk adımı gereğince $m$'nin $l$ modülündeki sınıfı, $q$ ile aralarında asal bir sayı içerir ve $m$ olarak bunu alırız. İki denklik yine geçerlidir. Birincisi $\chi(m) = 1$ verir. $u$, $q$ modülünde $n \equiv mu$'nun bir çözümü olsun. İkincisi $d'$ modülünde $u \equiv 1$ verir, dolayısıyla $\chi(u) = 1$'dir. Demek ki $\chi(n) = \chi(m) \chi(u) = 1$ olur.

Madde 2 için $f$, $\chi$'nin indüklendiği bütün modüllerin en büyük ortak böleni olsun ve 1. maddeyi kullanın. Madde 3'teki biriciklik @lem:anch-induced içindedir. $\chi^*$'ı indükleyen bir karakter $\chi$'yi de indükler, dolayısıyla modülü $f$'den küçük değildir.
:::

$f$ sayısına, $\chi$ için, **karakterin kondüktörü** (conductor of a character) denir. Kondüktörü modülüne eşit olan bir karaktere **ilkel karakter** (primitive character) denir. $q$ modülündeki esas karakterin kondüktörü $1$'dir, dolayısıyla esas karakter yalnızca $q = 1$ için ilkeldir. Her zaman $\chi^*(-1) = \chi(-1)$'dir.

::: example ex:anch-conductors (Kondüktörler)
@ex:anch-five-eight-twelve örneğindeki sırayla kondüktörler $5$ modülünde $1, 5, 5, 5$, sonra $8$ modülünde $1, 4, 8, 8$ ve $12$ modülünde $1, 3, 4, 12$'dir.
:::

::: pitfall pit:anch-period (Kondüktör ve en küçük periyot)
$6$ modülündeki esas karakter $1, 0, 0, 0, 1, 0$'dır. En küçük periyodu $6$, ama kondüktörü $1$'dir.
:::

## Çarpımlar ve sayma

::: lemma lem:anch-conductor-product (Bir çarpımın kondüktörü)
$\gcd(q_1, q_2) = 1$ olsun ve $\chi_1$ ve $\chi_2$, $q_1$ ve $q_2$ modüllerinde, kondüktörleri $f_1$ ve $f_2$ olan karakterler olsun. O zaman $\chi_1\chi_2$'nin kondüktörü $f_1 f_2$'dir. Demek ki $\chi_1\chi_2$ ancak ve ancak iki çarpan da ilkelse ilkeldir.
:::

::: proof
$f_1 f_2$ modülündeki $\chi_1^* \chi_2^*$ karakteri $\chi_1 \chi_2$'yi indükler. Demek ki $f$ kondüktörü $f_1 f_2$'yi böler ve $d_1 \mid f_1$ ve $d_2 \mid f_2$ ile $f = d_1 d_2$ olur. $n$, $q_1$ ile aralarında asal ve $d_1$ modülünde $n \equiv 1$ olsun; $n' \equiv n \pmod{q_1}$ ve $n' \equiv 1 \pmod{q_2}$ olsun. O zaman $d_1 d_2$ modülünde $n' \equiv 1$'dir, dolayısıyla $\chi_1(n) = (\chi_1\chi_2)(n') = 1$ olur. @lem:anch-induced gereğince $\chi_1$, $d_1$'den indüklenmiştir ve $f_1 \mid d_1$'dir. Aynı yolla $f_2 \mid d_2$ olur.
:::

::: proposition prop:anch-primitive-count (İlkel karakterlerin sayısı)
$\varphi^*(q)$, $q$ modülündeki ilkel karakterlerin sayısı olsun. O zaman her $q \ge 1$ için $\sum_{d \mid q} \varphi^*(d) = \varphi(q)$'dur ve
$$ \varphi^*(q) = q \prod_{p \mid q, \, p^2 \nmid q} \Big( 1 - \frac2p \Big) \prod_{p^2 \mid q} \Big( 1 - \frac1p \Big)^2 . $$ {#eq:anch-primitive-count}
Demek ki bir $p$ asalı için $\varphi^*(p) = p - 2$'dir ve $\varphi^*(q) = 0$ olması ancak ve ancak $q \equiv 2 \pmod 4$ iken doğrudur.
:::

::: proof
$q$ modülündeki karakterler, modülü $q$'yu bölen ilkel karakterlere karşılık gelir. Birinci formül budur. İkincisi Möbius ters çevirmesiyle çıkar (@exr:anch-primitive-count). Bir $1 - \frac2p$ çarpanı yalnızca $p = 2$ için $0$'dır.
:::

@fig:anch-conductor, $q = 24$ durumunu gösteriyor. Modülü $q \le 100$ olan $3044$ karakter vardır ve bunların $1816$'sı ilkeldir.

::: figure fig:anch-conductor {fig=t3-anch-conductor width=0.75}
$24$'ün bölenleri; $\frac{d'}{d}$ asal ise $d$ ile $d'$ arasında bir çizgi vardır. Her $d$ böleninin altındaki sayı, $d$ modülündeki ilkel karakterlerin sayısıdır. Bu sayıların hepsinin toplamı $\varphi(24) = 8$'dir.
:::

::: check chk:anch-primitive-characters
1. $15$ modülündeki bir karakter için $\chi(11) = 1$ ve $\chi(7) = -1$'dir. Kondüktörü $3$ olabilir mi? $5$ olabilir mi?
2. $35$ modülündeki $\chi$ ilkel olsun. $\chi^2$ ve $\bar\chi$ her zaman $35$ modülünde ilkel midir?
:::

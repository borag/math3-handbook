---
title: Denklikler
source: content/F1-proofs/09-primes-congruences/04-congruences.md
source_hash: "13540287"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bugün salı. 100 gün sonra haftanın hangi günü olur? Takvime ihtiyacınız yok. Her 7 gün salıyı geri getirir ve $100 = 14 \cdot 7 + 2$ olduğu için 100 gün sonra salıdan 2 gün sonradır: perşembe. Yalnızca 100'ün 7'ye bölümünden kalan önemlidir. Bölüm 6 bu fikre $n$ modülünde denklik adını verdi ve bunun bir denklik bağıntısı olduğunu gösterdi (@ex:rel-congruence). Bu kısım onu bir hesaplama aracına dönüştürür.

## Denklik ve kalanlar

::: definition def:congruence (n modülünde denklik)
$n \geq 1$ olsun. $n \mid a - b$ ise $a$ ve $b$ tam sayılarına $n$ modülünde **denk** (congruent) denir. Bunu $a \equiv b \pmod{n}$ diye yazarız.
:::

::: lean def:congruence
:::

Böylece $100 \equiv 2 \pmod{7}$ olur, çünkü $100 - 2 = 98 = 7 \cdot 14$. Ayrıca $-1 \equiv 6 \pmod{7}$ ve $10 \equiv 1 \pmod{9}$. Her tam sayı, 1 modülünde diğer her tam sayıya denktir. İki sayı, ikisi de çift veya ikisi de tek olduğunda 2 modülünde denktir. Aşağıdaki önerme, denkliğin “aynı kalan” ile aynı şey olduğunu söyler. Haftanın günlerinde kullandığınız biçim budur.

::: proposition prop:pc-same-remainder (Denklik aynı kalan demektir)
$n \geq 1$ olsun. O zaman ancak ve ancak $a \bmod n = b \bmod n$ ise $a \equiv b \pmod{n}$ olur. Özellikle her tam sayı, $0, 1, \dots, n - 1$ sayılarından tek birine, yani kendi kalanına denktir.
:::

::: proof
$0 \leq r, r' < n$ olmak üzere $a = qn + r$ ve $b = q'n + r'$ yazın (@thm:division-algorithm). O zaman $a - b = (q - q')n + (r - r')$ olur. $r = r'$ ise $n \mid a - b$ olur. Tersine, $n \mid a - b$ ise $n \mid r - r'$ olur. Ama $-n < r - r' < n$ ve bu aralıkta $n$'nin 0'dan başka katı yoktur, bu yüzden $r = r'$ olur.
:::

::: lean prop:pc-same-remainder
:::

::: definition def:residue-class (Kalan sınıfları)
$n \geq 1$ olsun. Bir $a$ tam sayısının $n$ modülündeki **kalan sınıfı** (residue class) şu kümedir:
$$ [a] = \{ b \in \mathbb{Z} : b \equiv a \pmod{n} \} = \{ \dots, a - 2n, a - n, a, a + n, a + 2n, \dots \} . $$
:::

::: lean def:residue-class
:::

Kalan sınıfları, $n$ modülünde denkliğin denklik sınıflarıdır (@def:equivalence-class). @prop:pc-same-remainder gereğince bunlardan tam olarak $n$ tane vardır: $[0], [1], \dots, [n - 1]$. Bunlar, @ex:rel-integers-mod-n içindeki $\mathbb{Z}_n$ kümesini oluşturur. 7 modülünde $[2]$ sınıfı $\{\dots, -12, -5, 2, 9, 16, \dots\}$ kümesidir: 0. gün salı iken perşembeye denk gelen bütün günler.

## Denkliklerle aritmetik

Toplamlarda, çarpımlarda ve kuvvetlerde bir sayıyı ona denk olan bir sayıyla değiştirebilirsiniz. Bölüm 6 bunu toplamlar ve çarpımlar için kontrol etti (@ex:rel-addition-mod-n). Burada kuvvetler de ekleniyor.

::: proposition prop:pc-congruence-arithmetic (Denkliklerin kuralları)
$a \equiv a' \pmod{n}$ ve $b \equiv b' \pmod{n}$ olsun. O zaman

1. $a + b \equiv a' + b' \pmod{n}$;
2. $ab \equiv a'b' \pmod{n}$;
3. her $k \in \mathbb{N}$ için $a^k \equiv a'^k \pmod{n}$.
:::

::: proof
$a - a' = ns$ ve $b - b' = nt$ yazın.

1. $(a + b) - (a' + b') = n(s + t)$.
2. $ab - a'b' = a(b - b') + (a - a')b' = n(at + sb')$.
3. $k$ üzerinden tümevarımla. $k = 0$ için iki taraf da 1'dir. $a^k \equiv a'^k$ ise 2. maddeyi bu denkliğe ve $a \equiv a'$ denkliğine uygulamak $a^{k+1} \equiv a'^{k+1}$ verir.
:::

::: lean prop:pc-congruence-arithmetic
:::

Bu kurallarla her adımda indirgeme yapabilir ve sayıları küçük tutabilirsiniz.

::: example ex:pc-last-digit (Son basamak)
$7^{100}$ sayısının son basamağı nedir? Son basamak, 10 modülündeki kalandır. 7'nin kuvvetlerini 10 modülünde hesaplayın: $7^1 \equiv 7$, $7^2 = 49 \equiv 9$, $7^3 \equiv 9 \cdot 7 = 63 \equiv 3$ ve $7^4 \equiv 3 \cdot 7 = 21 \equiv 1$. Böylece $7^{100} = (7^4)^{25} \equiv 1^{25} = 1 \pmod{10}$ olur ve son basamak 1'dir. $7^{100}$ sayısı 85 basamaklıdır ve onu hiç yazmadık.
:::

::: example ex:pc-powers-of-three (3'ün kuvvetleri, 7 modülünde)
3'ün 7 modülündeki kuvvetleri $1, 3, 2, 6, 4, 5$ olur, sonra $3^6 \equiv 1$ olduğu için tekrar eder. @fig:clock-mod-7 bunları 7 saatlik bir saat üzerinde çiziyor. $100 = 16 \cdot 6 + 4$ olduğundan $3^{100} = (3^6)^{16} \cdot 3^4 \equiv 3^4 \equiv 4 \pmod{7}$ buluruz.
:::

::: figure fig:clock-mod-7 {fig=f1-clock-mod-7 width=0.45}
7 modülündeki tam sayılar bir saat üzerinde. Oklar, 1, 3, 2, 6, 4 ve 5 olan $3^0, 3^1, \dots, 3^5$ kuvvetlerini birleştirir. $3^6 \equiv 1 \pmod{7}$ olduğu için bir sonraki adım yürüyüşü 1'e geri getirir. Sıfırdan farklı her saat yürüyüşün üzerindedir.
:::

::: example ex:pc-casting-out-nines (9 için test)
$10 \equiv 1 \pmod{9}$ olduğundan her $k$ için $10^k \equiv 1 \pmod{9}$ olur. Bu yüzden ondalık basamakları $d_k \dots d_0$ olan bir sayı (@def:base-representation) şunu sağlar:
$$ d_k 10^k + \dots + d_1 10 + d_0 \equiv d_k + \dots + d_1 + d_0 \pmod{9} . $$
Bir sayı, 9 modülünde basamaklarının toplamına denktir. Örneğin $2026 \equiv 2 + 0 + 2 + 6 = 10 \equiv 1 \pmod{9}$ ve gerçekten $2026 = 9 \cdot 225 + 1$. Özellikle ancak ve ancak 9, $n$'nin basamakları toplamını bölüyorsa $9 \mid n$ olur.
:::

::: pitfall pit:pc-no-division
Denklikler toplanabilir ve çarpılabilir ama bölünemez. $2 \cdot 3 \equiv 2 \cdot 0 \pmod{6}$ denkliğinden 2'yi sadeleştiremezsiniz: $3 \not\equiv 0 \pmod{6}$. @sec:fermat-euler kısmı, $n$ ile aralarında asal olan bir çarpanı sadeleştirebileceğinizi gösterir. Üsler de $n$ modülünde indirgenemez: $2^{10} = 1024 \equiv 2 \pmod{7}$ ama $10 \equiv 3 \pmod{7}$ olduğu hâlde $2^{3} = 8 \equiv 1 \pmod{7}$. 7 modülünde üsler, @sec:fermat-euler kısmında açıklandığı gibi 6 modülünde indirgenir.
:::

::: check chk:pc-congruences
1. Bunlardan hangileri doğrudur: $39 \equiv 4 \pmod{7}$, $-3 \equiv 11 \pmod{7}$, $100 \equiv 1 \pmod{11}$?
2. $2^{20}$ sayısının 7'ye bölümünden kalanı bulun.
3. $3^{2026}$ sayısının son basamağını bulun.
4. Her $n$ tam sayısı için $n^2 \equiv 0$ veya $n^2 \equiv 1 \pmod{4}$ olduğunu ispatlayın.
:::

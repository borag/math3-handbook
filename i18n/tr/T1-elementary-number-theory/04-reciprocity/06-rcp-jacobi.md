---
title: Jacobi sembolü
source: content/T1-elementary-number-theory/04-reciprocity/06-rcp-jacobi.md
source_hash: "b6ecd50e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:rcp-statement içindeki yöntem, her adımda üstteki sayıyı çarpanlarına ayırır. Yüzlerce basamaklı sayılar için bu mümkün değildir. Sembolün Jacobi tarafından genişletilmesi çarpanlara ayırmayı ortadan kaldırır: yasa asal olmasalar da tek sayı olan üst ve alt sayılar için de geçerlidir, bu yüzden çarpanlara ayırmadan çevirebiliriz.

::: definition def:rcp-jacobi
$n$ tek sayı olan pozitif bir tam sayı olsun ve asal çarpanlarına $n = p_1 p_2 \cdots p_r$ biçiminde ayrılsın; her asal çarpan, $n$'yi kaç kez bölüyorsa o kadar kez yazılır. Bir $a$ tam sayısı için şu Legendre sembolleri çarpımına **Jacobi sembolü** (Jacobi symbol) denir:
$$
\left(\frac{a}{n}\right) = \left(\frac{a}{p_1}\right) \left(\frac{a}{p_2}\right) \cdots \left(\frac{a}{p_r}\right),
$$
burada $\left(\frac{a}{1}\right) = 1$ alınır.
:::

::: lean def:rcp-jacobi
:::

$n$ asal ise bu, Legendre sembolüdür. Örneğin $\left(\frac{2}{15}\right) = \left(\frac{2}{3}\right)\left(\frac{2}{5}\right) = (-1)(-1) = 1$.

::: pitfall pit:rcp-jacobi-not-square (Jacobi sembolü 1 olan sayı kare olmayabilir)
$\left(\frac{a}{n}\right) = -1$ ise $a$, bir $p_i$ modülünde karesel kalan olmayandır, bu yüzden $n$ modülünde kare değildir. Ama $\left(\frac{a}{n}\right) = 1$ olması $a$'yı kare yapmaz. 15 modülünde tersinir elemanların kareleri 1 ve 4'tür, bu yüzden $\left(\frac{2}{15}\right) = 1$ olsa da 2, 15 modülünde kare değildir. İki eksi işareti birbirini götürür.
:::

## Kurallar

$u$ ve $v$ tek sayıları hakkındaki iki olgu, kuralları asallardan bütün tek sayılara taşır:
$$
\frac{uv - 1}{2} \equiv \frac{u - 1}{2} + \frac{v - 1}{2}, \qquad \frac{u^2 v^2 - 1}{8} \equiv \frac{u^2 - 1}{8} + \frac{v^2 - 1}{8} \pmod 2.
$$
Birincisi için $(uv - 1) - (u - 1) - (v - 1) = (u - 1)(v - 1)$ sayısı 4'e bölünür. İkincisi için $(u^2 - 1)(v^2 - 1)$ sayısı $8 \cdot 8$'e bölünür. Tümevarımla, 2 modülünde $\frac{n - 1}{2} \equiv \sum_i \frac{p_i - 1}{2}$ ve $\frac{n^2 - 1}{8} \equiv \sum_i \frac{p_i^2 - 1}{8}$ olur.

::: proposition prop:rcp-jacobi-rules (Jacobi sembolü için kurallar)
$m$ ve $n$ tek sayı olan pozitif tam sayılar, $a$ ve $b$ tam sayılar olsun.

1. $\left(\frac{a}{n}\right)$ yalnızca $a$'nın $n$ modülündeki sınıfına bağlıdır. $\gcd(a, n) > 1$ ise 0, aksi hâlde $\pm 1$'dir.
2. $\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$ ve $\left(\frac{a}{mn}\right) = \left(\frac{a}{m}\right)\left(\frac{a}{n}\right)$.
3. $\left(\frac{-1}{n}\right) = (-1)^{(n-1)/2}$ ve $\left(\frac{2}{n}\right) = (-1)^{(n^2-1)/8}$.
:::

::: proof
Madde 1 ve madde 2, her Legendre sembolü için geçerli olan aynı kurallardan ve tanımdan çıkar. Madde 3 için @thm:qres-supplements ve birinci olgu gereğince $\left(\frac{-1}{n}\right) = \prod_i (-1)^{(p_i-1)/2} = (-1)^{\sum_i (p_i - 1)/2} = (-1)^{(n-1)/2}$ olur. İkinci olgu, 2 için formülü aynı biçimde verir.
:::

::: lean prop:rcp-jacobi-rules
:::

::: theorem thm:rcp-jacobi-reciprocity (Jacobi sembolü için karşılıklılık)
$m$ ve $n$, $\gcd(m, n) = 1$ koşulunu sağlayan ve tek sayı olan pozitif tam sayılar olsun. O zaman şu eşitlik sağlanır:
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = (-1)^{\frac{m-1}{2} \cdot \frac{n-1}{2}}.
$$
:::

::: proof
$p_i$ ve $q_j$ asal olmak üzere $m = p_1 \cdots p_r$ ve $n = q_1 \cdots q_s$ yazalım; bütün $i$, $j$ için $p_i \neq q_j$'dir. @prop:rcp-jacobi-rules içindeki 2. madde ve @thm:rcp-reciprocity gereğince şu eşitlik sağlanır:
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = \prod_{i,j} \left(\frac{p_i}{q_j}\right)\left(\frac{q_j}{p_i}\right) = (-1)^{E}, \qquad E = \sum_{i,j} \frac{p_i - 1}{2} \cdot \frac{q_j - 1}{2} = \Bigl(\sum_i \frac{p_i - 1}{2}\Bigr) \Bigl(\sum_j \frac{q_j - 1}{2}\Bigr).
$$
Birinci olgu gereğince $E \equiv \frac{m-1}{2} \cdot \frac{n-1}{2} \pmod 2$ olur.
:::

::: lean thm:rcp-jacobi-reciprocity
:::

## Algoritma

Bu kurallarla bir Jacobi sembolü, en büyük ortak bölen gibi hesaplanır: indirgeyin, 2 çarpanlarını çıkarın ve çevirin.

::: algorithm alg:rcp-jacobi (Karşılıklılıkla Jacobi sembolü)
1. girdi: tek sayı olan bir $n > 0$ ve bir $a$ tam sayısı
2. $a = a \bmod n$ ve $t = 1$ olsun
3. $a \neq 0$ olduğu sürece:
4. | $a$ çift olduğu sürece $a$ yerine $a/2$ alın ve $n \equiv 3$ ya da $5 \pmod 8$ ise $t$'nin işaretini değiştirin
5. | $a$ ile $n$'nin yerlerini değiştirin; ikisi de $\equiv 3 \pmod 4$ ise $t$'nin işaretini değiştirin
6. | $a$ yerine $a \bmod n$ alın
7. $n = 1$ ise $t$'yi, değilse 0'ı döndürün
:::

Adım 4, $\left(\frac{2}{n}\right)$ sembolünü, adım 5 @thm:rcp-jacobi-reciprocity teoremini, adım 6 ise @prop:rcp-jacobi-rules içindeki 1. maddeyi kullanır. Döngü bittiğinde $n$, girdideki $a$ ve $n$ için $\gcd(a, n)$ değerine eşittir. Bu yüzden cevap ancak ve ancak bu değer 1 değilse 0'dır. Alttaki sayı iki turda en az yarı yarıya azalır. $n$ bir turun başındaki alt sayı, $a'$ da üst sayının 2 çarpanları çıkarılınca kalan kısmı olsun. Bu turdan sonra alt sayı $a'$, üst sayı $n \bmod a'$ olur. Sonraki turdan sonra alt sayı en çok $n \bmod a'$ olur. Bu sayı $a'$'dan küçüktür ve en çok $n - a'$'dır, dolayısıyla $n/2$'den küçüktür. Böylece algoritma, Öklid algoritması gibi yaklaşık $2 \log_2 n$ tur ister. `qres` paketi algoritmayı gerçekler.

```go file=examples/T1/qres/jacobi.go region=jacobi
    a %= n
    t := 1
    for a != 0 {
        for a%2 == 0 {
            a /= 2
            if r := n % 8; r == 3 || r == 5 {
                t = -t // (2/n) = -1
            }
        }
        a, n = n, a // reciprocity
        if a%4 == 3 && n%4 == 3 {
            t = -t
        }
        a %= n
    }
    if n == 1 {
        return t
    }
    return 0 // gcd(a, n) > 1
```

::: example ex:rcp-jacobi-1001
9907 asal ve $1001 = 7 \cdot 11 \cdot 13$ olmak üzere $\left(\frac{1001}{9907}\right)$ değerini hesaplayın. Bu çarpanlara ayırmayı hiç kullanmayız. $1001 \equiv 1 \pmod 4$ olduğu için çevirin: $\left(\frac{9907}{1001}\right) = \left(\frac{898}{1001}\right)$. Sonra $898 = 2 \cdot 449$ ve $1001 \equiv 1 \pmod 8$ olduğundan bu, $\left(\frac{449}{1001}\right)$ olur. Sonraki çevirmeler önce $449$ ile $1001$'in, sonra $103$ ile $449$'un, sonra $37$ ile $103$'ün, sonra $29$ ile $37$'nin yerini değiştirir. Her çiftte sayılardan en az biri $\equiv 1 \pmod 4$ olduğu için işaret değişmez:
$$
\left(\frac{449}{1001}\right) = \left(\frac{103}{449}\right) = \left(\frac{37}{103}\right) = \left(\frac{29}{37}\right) = \left(\frac{8}{29}\right) = \left(\frac{2}{29}\right)^3 = -1,
$$
çünkü $29 \equiv 5 \pmod 8$'dir. Yani 1001, 9907 modülünde kare değildir. @fig:rcp-jacobi-steps içindeki resim, adımları aynı çift için Öklid algoritmasıyla karşılaştırır.
:::

::: figure fig:rcp-jacobi-steps {fig=t1-rcp-jacobi-steps width=0.9}
Solda: $\left(\frac{1001}{9907}\right)$ için @alg:rcp-jacobi ikilileri ve her adımdan sonra $t$ işareti. Sağda: $\gcd(9907, 1001)$ için Öklid algoritması. İkisi de aynı türden birkaç adım atar.
:::

Jacobi sembolü, Bölüm 11'in aracıdır: $n$ asal ise Euler ölçütü $a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n$ verir. Bileşik $n$ sayılarının çoğu için bu denklik birçok $a$ için bozulur. Solovay-Strassen testi budur.

::: check chk:rcp-jacobi
1. $\left(\frac{21}{55}\right)$ değerini kurallarla ve $55 = 5 \cdot 11$ ile tanımdan hesaplayın.
2. $\left(\frac{2}{21}\right)$ değerini hesaplayın. 2, 21 modülünde kare midir?
3. Bir Jacobi sembolünün alt sayısı neden pozitif bir tek sayı olmalıdır?
:::

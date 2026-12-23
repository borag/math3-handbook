---
title: "q modülünde karakterler"
source: content/T3-analytic-number-theory/04-characters-l-functions/02-anch-characters.md
source_hash: "e4f31b72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:anch-character (q modülünde karakter)
$q \ge 1$ olsun. $q$ modülünde bir Dirichlet karakteri, ya da $q$ modülünde bir karakter, şu koşulları sağlayan bir $\chi \colon \mathbb{Z} \to \mathbb{C}$ fonksiyonudur:

1. bütün $m$ ve $n$'ler için $\chi(mn) = \chi(m) \chi(n)$;
2. bütün $n$'ler için $\chi(n + q) = \chi(n)$;
3. $\chi(n) \neq 0$ olması ancak ve ancak $\gcd(n, q) = 1$ iken doğrudur.
:::

$q$ modülündeki **esas karakter** (principal character) $\chi_0$, $\gcd(n, q) = 1$ olan her $n$'de $1$, öteki $n$'lerde $0$'dır. $q = 1$ için bu, biricik karakterdir ve her tam sayıda $1$'dir.

::: remark rem:anch-names (Öteki ciltler)
N8 de Dirichlet karakterlerini ele alır, A5'te ise genel olarak grupların karakterleri vardır. Bu kitap, gereksindiğini ilkel köklerden ispatlar.
:::

$\chi(1) = \chi(1)^2 \neq 0$'dan $\chi(1) = 1$ elde ederiz. $\gcd(n, q) = 1$ ise $q$ modülünde $n^{\varphi(q)} \equiv 1$'dir, dolayısıyla $\chi(n)^{\varphi(q)} = 1$ ve $|\chi(n)| = 1$ olur. $\bar\chi$ eşleniği de bir karakterdir ve bu $n$'ler için $\bar\chi(n) = \chi(n)^{-1}$'dir. $q$ modülündeki iki karakterin çarpımı $q$ modülünde bir karakterdir. Son olarak $\chi(-1)^2 = 1$'dir. $\chi(-1) = 1$ ise $\chi$ *çift* karakterdir, $\chi(-1) = -1$ ise $\chi$ *tek* karakterdir.

## Kaç tane karakter vardır

::: theorem thm:anch-count (Karakterlerin sayısı)
$q \ge 1$ olsun.

1. $q$ modülünde tam olarak $\varphi(q)$ karakter vardır.
2. $\gcd(a, q) = 1$ ve $a \not\equiv 1 \pmod q$ ise $q$ modülünde $\chi(a) \neq 1$ olan bir $\chi$ karakteri vardır.
3. $\gcd(q_1, q_2) = 1$ ile $q = q_1 q_2$ olsun. $q$ modülündeki karakterler, $q_1$ modülündeki bir $\chi_1$ karakteri ile $q_2$ modülündeki bir $\chi_2$ karakterinin $\chi_1 \chi_2$ çarpımlarıdır ve $\chi$, $\chi_1$ ile $\chi_2$'yi belirler.
:::

::: proof
*Adım 1: ilkel kökü olan asal kuvvetleri.* $q = 1$ için teorem açıktır. $q$ ya $2$, ya $4$ ya da $2$'den farklı bir asalın kuvveti olsun. O zaman $q$'nun bir $g$ ilkel kökü vardır (@prop:ord-lift-prime-power). $\omega = \chi(g)$ sayısı $\chi$'yi belirler ve $\omega^{\varphi(q)} = 1$'dir. Şimdi $\omega$, $\omega^{\varphi(q)} = 1$ olan $\varphi(q)$ karmaşık sayıdan herhangi biri olsun. $\gcd(n, q) = 1$ ise $\chi(n) = \omega^{\operatorname{ind}_g(n)}$, değilse $\chi(n) = 0$ alın. @prop:ord-index-rules gereğince bu bir karakterdir. Demek ki 1. madde geçerlidir. $0 < j < \varphi(q)$ ile $a \equiv g^j$ ise $\omega = e(\frac{1}{\varphi(q)})$ seçimi $\chi(a) = e(\frac{j}{\varphi(q)}) \neq 1$ verir.

*Adım 2: 2'nin kuvvetleri.* $k \ge 3$ ile $q = 2^k$ olsun. @prop:ord-two-power gereğince her $n$ tek sayısı, $0 \le i < 2$ ve $0 \le j < 2^{k - 2}$ olmak üzere $(-1)^i 5^j$ sayılarından tam olarak birine denktir. Bir çarpımda $i$ üsleri $2$ modülünde, $j$ üsleri $2^{k - 2}$ modülünde toplanır. Adım 1'deki gibi, karakterler şu fonksiyonlardır:
$$ \chi\big( (-1)^i 5^j \big) = \varepsilon^i \omega^j , \qquad \varepsilon = \pm 1 , \quad \omega^{2^{k - 2}} = 1 . $$ {#eq:anch-two-power}
Bunların sayısı $2 \cdot 2^{k - 2} = \varphi(2^k)$'dir. $a \not\equiv 1$ için $i = 1$ ise $\varepsilon = -1$ ve $\omega = 1$ alın. $i = 0$ ve $j > 0$ ise $\omega = e(2^{2 - k})$ alın.

*Adım 3: çarpımlar.* $q = q_1 q_2$, 3. maddedeki gibi olsun. $\gcd(n, q) = 1$ olması ancak ve ancak $n$ hem $q_1$ hem $q_2$ ile aralarında asal iken doğrudur, dolayısıyla $\chi_1 \chi_2$, $q$ modülünde bir karakterdir. Şimdi $\chi$, $q$ modülünde bir karakter olsun. $q_1$ ile aralarında asal olan $n$ için $n'$, $n' \equiv n \pmod{q_1}$ ve $n' \equiv 1 \pmod{q_2}$'nin bir çözümü olsun. @thm:zn-crt-map gereğince bu çözüm vardır ve $q$ modülünde biriciktir. $\chi = \chi_1 \chi_2$ ise $\chi_1(n) = \chi_1(n') \chi_2(n') = \chi(n')$ olur. Demek ki $\chi_1$ biriciktir ve $\chi_2$ de öyledir. Varlık için, $n'' \equiv 1 \pmod{q_1}$ ve $n'' \equiv n \pmod{q_2}$ olmak üzere $\chi_1(n) = \chi(n')$ ve $\chi_2(n) = \chi(n'')$ tanımlayın. İkisi de karakterdir. $q$ modülünde $n'n'' \equiv n$ olduğundan $\chi = \chi_1 \chi_2$ elde ederiz.

*Adım 4: bütün modüller.* Madde 3 gereğince karakterlerin sayıları çarpılır, $\varphi$ de öyle. Bu, 1. maddeyi verir. $q$ modülünde $a \not\equiv 1$ ise, $q$'daki asal kuvvetlerinden birinin modülünde $a \not\equiv 1$'dir. Bu asal kuvveti için $\chi_1(a) \neq 1$ olan bir karakter, geri kalanı için de esas karakteri alın.
:::

İspat bir formül verir. $m_1, \dots, m_r$, $q$'daki asal kuvvetleri için $\varphi(p^k)$ sayıları olsun; burada $k \ge 3$ olan $2^k$, $2$ ve $2^{k - 2}$ olmak üzere iki sayı verir. $q$ ile aralarında asal olan her $n$'nin, her $m_i$ modülünde bir $\operatorname{ind}_i(n)$ indeksi vardır. Karakterler şunlardır:
$$ \chi(n) = e\Big( \frac{j_1 \operatorname{ind}_1(n)}{m_1} + \cdots + \frac{j_r \operatorname{ind}_r(n)}{m_r} \Big) , \qquad 0 \le j_i < m_i . $$ {#eq:anch-index-form}

::: example ex:anch-five-eight-twelve (5, 8 ve 12 modülünde dörder karakter)
Kısım 4.1'in tablosunda $5$ modülündeki dört karakter vardır. $8$ modülünde tersinir elemanlar $1$, $3 \equiv -5$, $5$ ve $7 \equiv -1$'dir ve @eq:anch-two-power şunu verir:

| $8$ modülünde $n$ | $1$ | $3$ | $5$ | $7$ |
|---|---|---|---|---|
| $\varepsilon = 1$, $\omega = 1$ | $1$ | $1$ | $1$ | $1$ |
| $\varepsilon = -1$, $\omega = 1$ | $1$ | $-1$ | $1$ | $-1$ |
| $\varepsilon = 1$, $\omega = -1$ | $1$ | $-1$ | $-1$ | $1$ |
| $\varepsilon = -1$, $\omega = -1$ | $1$ | $1$ | $-1$ | $-1$ |

$12 = 3 \cdot 4$ modülünde karakterler çarpımlardır. $5, 7, 11$'deki değerleri $1, 1, 1$ ve $-1, 1, -1$ ($3$'ten), $1, -1, -1$ ($4$'ten) ve $-1, -1, 1$'dir (çarpım). $8$ ve $12$ modülünde bütün değerler gerçektir, çünkü her tersinir $n$ için $n^2 \equiv 1$'dir (@fig:anch-table).
:::

::: figure fig:anch-table {fig=t3-anch-table width=0.95}
$5$ modülündeki (solda) ve $8$ modülündeki (sağda) karakterler. Her ok, birim çember üzerindeki $\chi(n)$ değeridir, bir nokta ise $0$ değeridir. Satırlar, iki tablonun sırasıyla karakterlerdir.
:::

## Ortogonallik

::: theorem thm:anch-orthogonality (Karakterlerin ortogonalliği)
$q \ge 1$, $\chi$ ve $\psi$, $q$ modülünde karakterler, $a$ ve $n$ de $\gcd(a, q) = 1$ olan tam sayılar olsun. O zaman
$$ \sum_{n \bmod q} \chi(n) \overline{\psi(n)} = \begin{cases} \varphi(q) & \text{eğer } \chi = \psi , \\ 0 & \text{eğer } \chi \neq \psi , \end{cases} $$ {#eq:anch-orthogonality-n}
$$ \sum_{\chi} \overline{\chi(a)} \, \chi(n) = \begin{cases} \varphi(q) & \text{eğer } n \equiv a \pmod q , \\ 0 & \text{diğer durumlarda.} \end{cases} $$ {#eq:anch-orthogonality-chi}
:::

::: proof
@eq:anch-orthogonality-n için: $\chi\bar\psi$ karakterinin esas karakter olması ancak ve ancak $\chi = \psi$ iken doğrudur. Bu yüzden $\psi = \chi_0$ ve $S = \sum_n \chi(n)$ olsun. $\chi = \chi_0$ ise $S = \varphi(q)$'dur. $\chi \neq \chi_0$ ise $q$ ile aralarında asal ve $\chi(b) \neq 1$ olan bir $b$ vardır. $n$ bütün sınıfları dolaşırken $bn$ de dolaşır. Demek ki $\chi(b) S = \sum_n \chi(bn) = S$ ve $S = 0$ olur.

@eq:anch-orthogonality-chi için, $q$ modülünde $aa' \equiv 1$ olan bir $a'$ seçin. O zaman $\overline{\chi(a)} \chi(n) = \chi(a'n)$'dir ve $a'n \equiv 1$ olması ancak ve ancak $n \equiv a$ iken doğrudur. Bu yüzden $a = 1$ ve $S = \sum_\chi \chi(n)$ olsun. $n \equiv 1$ ise $\varphi(q)$ terimin hepsi $1$'dir. $\gcd(n, q) > 1$ ise bütün terimler $0$'dır. Öteki durumlarda @thm:anch-count, $\psi(n) \neq 1$ olan bir $\psi$ karakteri verir. $\chi$ bütün karakterleri dolaşırken $\psi\chi$ de dolaşır. Demek ki $\psi(n) S = S$ ve $S = 0$ olur.
:::

@eq:anch-orthogonality-n için bir tablonun iki satırını çarpın (@fig:anch-orthogonality).

::: figure fig:anch-orthogonality {fig=t3-anch-orthogonality width=0.9}
Solda: $7$ modülünde $\chi_j(3^k) = e(\frac{jk}{6})$ olan altı karakterin tablosu. Sütunlar $3$'ün kuvvetleridir ve her hücre, değerin yönünü gösterir. Sağda: $\chi_1$ ve $\bar\chi_3$ satırları, çizginin altında da çarpımları. Altı yönün toplamı $0$'dır.
:::

İkinci bağıntı Bölüm 5'in aracıdır. Toplamları mutlak yakınsak olan her $c_n$ dizisi ve $\gcd(a, q) = 1$ için
$$ \sum_{n \equiv a \, (q)} c_n = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_n c_n \chi(n) . $$ {#eq:anch-class-sum}

$\chi \neq \chi_0$ için tam bir periyot üzerinden toplam $0$'dır, dolayısıyla yalnızca sondaki eksik periyot sayılır:
$$ \Big| \sum_{M < n \le M + N} \chi(n) \Big| \le \varphi(q) < q \qquad (\chi \neq \chi_0, \text{ bütün tam sayılar } M \text{ ve } N \ge 0). $$ {#eq:anch-trivial-sum}

::: check chk:anch-characters
1. $24$ modülünde kaç karakter vardır ve bunların alabileceği değerler nelerdir?
2. $n = 2$ ve $n = 4$ için, $5$ modülündeki karakterler üzerinden $\sum_\chi \chi(n)^2$'yi bulun.
:::

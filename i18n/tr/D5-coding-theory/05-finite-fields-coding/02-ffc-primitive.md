---
title: "İlkel polinomlar ve logaritmalar"
source: content/D5-coding-theory/05-finite-fields-coding/02-ffc-primitive.md
source_hash: "41ddb070"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:ffc-bytes örneğindeki iki cisimde de $\texttt{02}$ baytı $x$'in sınıfıdır. Karekodların cisminde bu elemanın 255 kuvveti vardır, AES'in cisminde ise yalnızca 51.

## İlkel polinomlar

::: definition def:ffc-primitive-polynomial (Sonlu cisim üzerinde ilkel polinom)
$\mathbb{F}_q$ üzerinde, derecesi $m \ge 1$ olan bir **sonlu cisim üzerinde ilkel polinom** (primitive polynomial over a finite field), $\mathbb{F}_{q^m}^\times$ grubunun bir üretecinin $\mathbb{F}_q$ üzerindeki minimal polinomudur.
:::

::: lean def:ffc-primitive-polynomial
:::

Böyle bir $f$ polinomu moniktir ve indirgenemezdir, ayrıca $f(0) \ne 0$'dır. Derecesi $m$'dir, çünkü bir $g$ üretecinin kuvvetleri $\mathbb{F}_{q^m}^\times$'i doldurur. $x$'in $\mathbb{F}_q[x]/(f)$'deki sınıfı bir [[multiplicative-generator|üreteçtir]], çünkü $x \mapsto g$, $\mathbb{F}_{q^m}$ ile bir izomorfizma verir. (A4'te ilkel, içeriği 1 demektir ve bu başka bir kavramdır.)

::: theorem thm:ffc-primitive-count (İlkel polinomların sayısı)
$\mathbb{F}_q$ üzerinde derecesi $m$ olan $\varphi(q^m - 1)/m$ ilkel polinom vardır.
:::

::: proof
$g$ bir üreteç olsun. @eq:ffc-minpoly gereğince minimal polinomunun kökleri, onun birbirinden farklı $m$ eşleniği $g^{q^i}$'dir. $\gcd(q^i, q^m - 1) = 1$ olduğu için bunların her biri bir üreteçtir. Demek ki $\varphi(q^m - 1)$ üreteç, $m$ eşlenikten oluşan sınıflara ayrılır; derecesi $m$ olan her ilkel polinom için bir sınıf vardır.
:::

::: lean thm:ffc-primitive-count
:::

$q = 2$ ve $m = 1$ için ilkel polinom yalnızca $x + 1$'dir. Baytlar için $\varphi(255) = 2 \cdot 4 \cdot 16 = 128$'dir, dolayısıyla $\mathbb{F}_2$ üzerinde derecesi 8 olan 30 indirgenemez polinomun 16'sı ilkeldir (@fig:ffc-primitive).

::: figure fig:ffc-primitive {fig=d5-ffc-primitive width=1}
$\mathbb{F}_2$ üzerinde derecesi $m$ olan indirgenemez polinomların (içi boş) ve ilkel polinomların (dolu) sayıları, logaritmik ölçekte. $2^m - 1$'in asal olduğu $m = 2, 3, 5, 7$ için iki sayı eşittir. $m = 11$ için 186 ve 176'dır, çünkü $2^{11} - 1 = 23 \cdot 89$'dur.
:::

::: proposition prop:ffc-primitive-test (İlkel polinomlar için bir test)
$f \in \mathbb{F}_q[x]$, derecesi $m \ge 1$ olan monik bir polinom ve $N = q^m - 1$ olsun. O zaman $f$, ancak ve ancak şu iki koşul sağlanırsa ilkeldir:

1. $x^N \equiv 1 \pmod f$ ve
2. $N$'yi bölen her $\ell$ asalı için $x^{N/\ell} \not\equiv 1 \pmod f$.
:::

::: proof
$f$ ilkelse, $x$'in $\mathbb{F}_q[x]/(f)$'deki sınıfı mertebesi $N$ olan bir üreteçtir ve iki koşul da sağlanır.

Tersine, koşullar sağlansın ve $R = \mathbb{F}_q[x]/(f)$ olsun. $x$'in sınıfı $R$'nin tersinir bir elemanıdır; mertebesi $N$'yi böler, ama hiçbir $N/\ell$'yi bölmez. Demek ki mertebe $N$'dir ve $1, x, \dots, x^{N-1}$ birbirinden farklı $N$ tersinir elemandır. $R$'nin $q^m = N + 1$ elemanı olduğu için $R$'nin sıfırdan farklı her elemanı tersinirdir. Demek ki $R$, $q^m$ elemanlı bir cisimdir, $f$ indirgenemezdir ve $f$, $x$ üretecinin minimal polinomudur.
:::

::: lean prop:ffc-primitive-test
:::

Test, $f$'nin indirgenemez olduğunu varsaymaz. Onu ispatlar. $f(0) = 0$ olduğunda 1. koşul sağlanmaz, çünkü o zaman $x$, $f$ modülünde tersinir değildir.

::: algorithm alg:ffc-primitive-test (Bir polinom ilkel midir?)
1. girdi: derecesi $m \ge 1$ olan monik bir $f \in \mathbb{F}_q[x]$ ve $N = q^m - 1$'i bölen asallar
2. $f(0) = 0$ ise: “yanlış” döndürün
3. $x^N \bmod f \ne 1$ ise: “yanlış” döndürün
4. $N$'yi bölen her $\ell$ asalı için:
5. | $x^{N/\ell} \bmod f = 1$ ise: “yanlış” döndürün
6. “doğru” döndürün
:::

Yinelenen kare alma her kuvveti, $f$ modülünde en çok $2 \log_2 N$ çarpımla bulur.

::: example ex:ffc-aes-qr (Baytlar için iki polinom)
Burada $N = 255 = 3 \cdot 5 \cdot 17$'dir, dolayısıyla test $x^{85}$, $x^{51}$ ve $x^{15}$'e bakar. $x^8 + x^4 + x^3 + x + 1$ modülünde program $x^{51} = 1$ bulur. Demek ki bu polinom ilkel değildir ve $x$'in mertebesi 51'dir, çünkü $x^3$ ve $x^{17}$, 1 değildir. Karekodların polinomu testi geçer, dolayısıyla ilkeldir.
:::

## Logaritma tabloları

$g$, $\mathbb{F}_q^\times$'in bir üreteci olsun. $a \ne 0$ için [[discrete-logarithm-field|ayrık logaritma]] $\operatorname{ind}_g(a)$, $g^k = a$ ve $0 \le k < q - 1$ olan $k$ üssüdür (@def:ffld-generator). O zaman sıfırdan farklı $a$ ve $b$ için $ab = g^{\operatorname{ind}_g(a) + \operatorname{ind}_g(b)}$ olur. 0 elemanının logaritması yoktur, dolayısıyla o ayrı bir durumdur.

::: algorithm alg:ffc-tables (Tablolarla çarpma)
1. girdi: $q$ elemanlı bir cisim ve bir $g$ üreteci
2. $a \leftarrow 1$
3. $k = 0, \dots, q - 2$ için:
4. | $\mathrm{exp}[k] \leftarrow a$, $\mathrm{exp}[k + q - 1] \leftarrow a$, $\mathrm{log}[a] \leftarrow k$
5. | $a \leftarrow a g$
6. $a$ ile $b$'nin çarpımı, $a = 0$ ya da $b = 0$ ise $0$, değilse $\mathrm{exp}[\mathrm{log}[a] + \mathrm{log}[b]]$'dir
:::

::: lean alg:ffc-tables
:::

```go file=examples/D5/gf/gf.go region=tables
f.log[0] = -1 // 0 has no logarithm
a := 1
for k := range n {
    f.exp[k], f.exp[k+n] = a, a // twice, so that a sum of two logarithms needs no reduction
    f.log[a] = k
    a = f.slowMul(a, g)
}
```

Tabloların maliyeti, bir kereliğine $q - 1$ yavaş çarpımdır. Sonra bir çarpım, tam sayıların bir toplamasını ve tabloya üç kez bakmayı gerektirir.

## Logaritmaların toplamları

Elemanlar logaritmalarıyla saklanıyorsa bir tablo daha toplamları verir.

::: definition def:ffc-zech (Zech logaritması)
$g$, $\mathbb{F}_q^\times$'in bir üreteci ve $i$, $q - 1$ modülünde $g^i \ne -1$ olan bir kalan olsun. **Zech logaritması** (Zech logarithm) $Z(i)$, $q - 1$ modülünde $g^{Z(i)} = 1 + g^i$ olan kalandır.
:::

::: lean def:ffc-zech
:::

Zech logaritması olmayan tam olarak bir kalan vardır. $q$ tek sayıysa bu kalan $(q - 1)/2$'dir, çünkü $-1$, mertebesi 2 olan elemandır. $q$ çift sayıysa $0$'dır, çünkü $-1 = 1$'dir. $g^j \ne -g^i$ için şunu elde ederiz:
$$ g^i + g^j = g^i (1 + g^{j-i}) = g^{i + Z(j - i)} . $$ {#eq:ffc-zech-sum}

::: example ex:ffc-zech (Sekiz elemanlı cismin Zech logaritmaları)
$\mathbb{F}_8$'de $g^3 = g + 1$ olsun. O zaman $Z(1), \dots, Z(6)$ sırasıyla $3, 6, 1, 5, 4, 2$'dir. Örneğin $1 + g^2 = g^6$'dır, dolayısıyla $Z(2) = 6$ ve $Z(6) = 2$'dir. @eq:ffc-zech-sum gereğince $g^2 + g^6 = g^{2 + Z(4)} = g^7 = 1$'dir.
:::

## Periyodu en uzun olan kaydırma yazmaçları

A5, $\mathbb{F}_2$ üzerindeki bir polinomun yazmacını tanımladı. $\mathbb{F}_q$ üzerinde $f = x^m + f_{m-1} x^{m-1} + \dots + f_0$'ın yazmacında, $\mathbb{F}_q$'nun elemanlarını tutan $m$ hücre vardır. @def:ffld-lfsr tanımındaki gibi, bir $(s_0, \dots, s_{m-1})$ durumu, $s_0 + s_1 x + \dots + s_{m-1} x^{m-1}$'in $f$ modülündeki sınıfıdır. Bir adım onu $x$ ile çarpar. Demek ki yeni $0$. hücre $-f_0 s_{m-1}$, yeni $i \ge 1$ hücresi $s_{i-1} - f_i s_{m-1}$'dir. Bir durumun periyodu, onu geri getiren ve en az 1 olan en küçük adım sayısıdır. @fig:ffc-lfsr bir yazmacı ve onun en uzun döngüsünü gösterir.

::: theorem thm:ffc-lfsr-primitive (Periyodu en uzun olan yazmaçlar) {lean="none: needs the order of a polynomial as the period of every state of its register; the proof is long"}
$f \in \mathbb{F}_q[x]$, derecesi $m \ge 1$ olan ve $f(0) \ne 0$ olan monik bir polinom olsun. Şunlar denktir:

1. $f$ ilkeldir;
2. yazmacın sıfırdan farklı her durumunun periyodu $q^m - 1$'dir;
3. yazmacın sıfırdan farklı en az bir durumunun periyodu $q^m - 1$'dir.
:::

::: proof
$R = \mathbb{F}_q[x]/(f)$ ve $N = q^m - 1$ olsun. $f$ ilkelse $R$ bir cisimdir ve $x$'in mertebesi $N$'dir. $s \ne 0$ için $x^k s = s$ denklemi $x^k = 1$ demektir, dolayısıyla periyot $N$'dir. 2. madde 3. maddeyi gerektirir.

Bir $s \ne 0$ durumunun periyodu $N$ olsun. $f(0) \ne 0$ olduğu için $x$'in sınıfı tersinirdir, dolayısıyla $x^k s$ durumları sıfırdan farklıdır. $0 \le k < N$ için bunlar birbirinden farklıdır. Demek ki bunlar $R$'nin sıfırdan farklı $N$ elemanının hepsidir ve biri $1$'dir. O hâlde $s$ tersinirdir ve $x^k s = s$ ancak ve ancak $x^k = 1$ ise sağlanır. Demek ki $x$'in mertebesi $N$'dir ve @prop:ffc-primitive-test gereğince $f$ ilkeldir.
:::

::: figure fig:ffc-lfsr {fig=d5-ffc-lfsr width=1}
$x^4 + x + 1$'in yazmacı ve sıfırdan farklı 15 durumunun, $s_0 s_1 s_2 s_3$ biçiminde yazılmış döngüsü. $1000$'dan $k$ adım sonraki durum $\alpha^k$'dır.
:::

Her adımda bir hücreyi ya da hücrelerin sabit bir doğrusal bileşimini okuyun. $R$'de $x^m = -f_{m-1} x^{m-1} - \dots - f_0$ olduğu için, okunan değerlerin $u_0, u_1, \dots$ dizisi şunu sağlar:
$$ u_{t+m} = -f_{m-1} u_{t+m-1} - \dots - f_1 u_{t+1} - f_0 u_t \qquad (t \ge 0) . $$ {#eq:ffc-recurrence}
Demek ki indirgeme bağıntısına ait olan, ters çevrilmiş biçimi değil, $f$'nin kendisidir. Bölüm 8 indirgeme bağıntılarını ters çevrilmiş $x^m f(1/x)$ polinomuyla yazar ve @exr:ffc-reciprocal ikisini karşılaştırır.

::: check chk:ffc-primitive
1. $\mathbb{F}_2$ üzerinde derecesi 4 olan kaç ilkel polinom vardır? Derecesi 4 olan hangi indirgenemez polinom ilkel değildir?
2. $\mathbb{F}_9$'da $Z(i)$ hangi $i$ kalanı için tanımsızdır?
3. $\mathbb{F}_2$ üzerindeki $x^2 + 1$ polinomu için $f(0) \ne 0$'dır. Sıfırdan farklı üç durumunun periyotları nedir?
:::

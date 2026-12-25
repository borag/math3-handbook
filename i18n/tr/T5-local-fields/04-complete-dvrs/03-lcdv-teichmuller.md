---
title: "Teichmüller temsilcileri"
source: content/T5-local-fields/04-complete-dvrs/03-lcdv-teichmuller.md
source_hash: "f2a0e13b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:lcdv-powers-of-two içindeki $2^{5^n}$ kuvvetleri yakınsadı. Bunun nedeni her adımdaki küçük bir kazançtır.

::: lemma lem:lcdv-congruence ($p$-inci kuvvet bir denkliği iyileştirir)
$k$'nin karakteristiği $p > 0$ olsun ve $x, y \in \mathcal{O}_K$, bir $n \geq 1$ için $x \equiv y \pmod{\pi^n}$ koşulunu sağlasın. O zaman bütün $s \geq 0$ için $x^{p^s} \equiv y^{p^s} \pmod{\pi^{n + s}}$ olur.
:::

::: proof
$s = 1$ durumunu ele almak yeterlidir. $x = y + \pi^nz$ yazın. $x^p$ için binom formülünde, $1 \leq i \leq p - 1$ olmak üzere $(\pi^nz)^i$ içeren terimlerin $p$'ye bölünen bir katsayısı vardır, dolayısıyla bunlar $\pi^{n + 1}$'e bölünür. Son terim $\pi^{pn}$'ye bölünür ve $pn \geq n + 1$'dir.
:::

::: lean lem:lcdv-congruence
:::

Bir $b \in k$ elemanının iki yükseltmesi farklıysa bunların $p^n$-inci kuvvetleri birbirine yakındır. Bu, yükseltmenin seçimini ortadan kaldırır. Bedeli, sınıfın da $p^n$-inci kuvvetinin alınmasıdır, dolayısıyla $k$'deki bir $p^n$-inci kökten başlamamız gerekir. Karakteristiği $p$ olan bir $k$ cismi, ancak ve ancak her $a \in k$'nin $k$'de bir $p$-inci kökü varsa [[perfect-field|mükemmeldir]]. Kök biriciktir ve $p^n$-inci kök için $a^{1/p^n}$ yazıyoruz. Her sonlu cisim mükemmeldir.

::: theorem thm:lcdv-teichmuller (Çarpımsal temsilciler)
$k$ mükemmel ve karakteristiği $p > 0$ olsun.

1. $a \mapsto [a]$ ile yazılan ve bütün $a, b \in k$ için $[a]$'nın $a$ sınıfında olduğu ve $[ab] = [a][b]$ olduğu tam olarak bir $k \to \mathcal{O}_K$ dönüşümü vardır.
2. $x_n \in \mathcal{O}_K$, $a^{1/p^n}$'nin sınıfındaki herhangi bir elemansa şu geçerlidir:
$$ x_n^{p^n} \equiv [a] \pmod{\pi^{n + 1}} , \qquad [a] = \lim_{n \to \infty} x_n^{p^n} . $$ {#eq:lcdv-teichmuller}
3. Bir $x \in \mathcal{O}_K$ elemanı, ancak ve ancak $x$ her $n$ için $\mathcal{O}_K$'de bir $p^n$-inci kuvvetse $[a]$ biçimindedir.
4. $K$'nin karakteristiği $p$ ise ayrıca $[a + b] = [a] + [b]$ olur.
:::

::: proof
Önce $[a]$'yı kuruyor, sonra özelliklerini okuyoruz. Her $n$ için $a^{1/p^n}$'nin sınıfında bir $x_n$ seçin. $x_{n + 1}^p$ ve $x_n$ elemanları aynı sınıftadır, dolayısıyla @lem:lcdv-congruence, $s = n$ ile, şunu verir:
$$ x_{n + 1}^{p^{n + 1}} \equiv x_n^{p^n} \pmod{\pi^{n + 1}} . $$
Demek ki $x_n^{p^n}$ dizisi yakınsar ve $[a]$ limiti $\pi^{n + 1}$ modülünde $x_n^{p^n}$'ye denktir. $n = 0$ için bu, $[a]$'nın $x_0$'ın sınıfında, yani $a$'da olduğunu söyler. $x_n'$ başka bir seçimse $x_n' \equiv x_n \pmod \pi$ ve $x_n'^{p^n} \equiv x_n^{p^n} \pmod{\pi^{n + 1}}$ olur. Demek ki limit seçime bağlı değildir ve madde 2 geçerlidir.

$y_n$, $b^{1/p^n}$'nin sınıfındaysa $x_ny_n$, $(ab)^{1/p^n}$'nin sınıfındadır. Limit $[ab] = [a][b]$ verir. $K$'nin karakteristiği $p$ ise $(x_n + y_n)^{p^n} = x_n^{p^n} + y_n^{p^n}$'dir ve limit 4. maddeyi verir.

$s: k \to \mathcal{O}_K$, 1. maddedeki gibi bir dönüşüm olsun. O zaman $s(a) = s(a^{1/p^n})^{p^n}$'dir ve $s(a^{1/p^n})$, $x_n$ için olanaklı bir seçimdir. Demek ki bütün $n$'ler için $s(a) \equiv [a] \pmod{\pi^{n + 1}}$ ve $s(a) = [a]$ olur.

Madde 3 için, $[a] = [a^{1/p^n}]^{p^n}$'dir. Tersine, her $n$ için $y_n \in \mathcal{O}_K$ ile $x = y_n^{p^n}$ olsun ve $a$, $x$'in sınıfı olsun. O zaman $y_n$, $a^{1/p^n}$'nin sınıfındadır. Madde 2 gereğince sabit $x$ dizisinin limiti $[a]$'dır.
:::

::: lean thm:lcdv-teichmuller
:::

$[a]$ elemanına $a$'nın **Teichmüller temsilcisi** (Teichmüller representative) denir. $[0] = 0$ ve $[1] = 1$'dir. Demek ki $[a]$ elemanları, $0$'ı içeren bir temsilciler kümesidir ve @thm:lcmp-expansion uygulanır: her $x \in \mathcal{O}_K$ şu biçimde bir toplamdır:
$$ x = \sum_{i \geq 0} [a_i]\pi^i , \qquad a_i \in k , $$ {#eq:lcdv-teichmuller-digits}
ve böyle tam olarak bir $a_0, a_1, a_2, \ldots$ dizisi vardır.

::: corollary cor:lcdv-teichmuller-finite (Sonlu kalan sınıfı cisimleri) {lean="none: the proof needs the limit of the powers x to the q to the n, which this library has not stated yet"}
$k$, $q$ elemanlı sonlu bir cisim olsun. O zaman $a \neq 0$ olan $[a]$'lar, $K$'deki, mertebesi $p$ ile aralarında asal olan $q - 1$ birim köktür. $a$ sınıfındaki her $x \in \mathcal{O}_K$ için $[a] = \lim x^{q^n}$ olur.
:::

::: proof
$a \neq 0$ için $[a]^{q - 1} = [a^{q - 1}] = 1$'dir. $q - 1$ tane $[a]$ elemanı farklıdır, dolayısıyla @prop:lhen-roots-of-unity gereğince mertebesi $p$ ile aralarında asal olan bütün birim kökler bunlardır. $q = p^f$ ile $a^{1/q^n} = a$'dır, dolayısıyla $x$, teoremin 2. maddesindeki $x_{fn}$ için olanaklı bir seçimdir.
:::

@fig:lcdv-teichmuller, $\mathbb{Z}_5$'teki dört $[1], [2], [3], [4]$ temsilcisini gösterir. Disklerin ağacında bunların her biri sonsuz bir yoldur.

::: figure fig:lcdv-teichmuller {fig=t5-lcdv-teichmuller width=0.95}
$\mathbb{Z}_5$'teki dört dördüncü birim kök, $5$, $25$ ve $125$ modüllerindeki kalan sınıflarının ağacında. $5$ modülünde $2$'nin sınıfı, $25$ modülünde $7$ ve $125$ modülünde $57$ olan $[2]$'yi içerir. $[4] = -1$ için bütün basamaklar $4$'tür.
:::

::: example ex:lcdv-teichmuller-two ($\mathbb{Z}_5$'teki $[2]$ sayısı)
Teoremin 2. maddesi $2^{5^n} \equiv [2] \pmod{5^{n + 1}}$ olduğunu söyler. Demek ki @eq:lcdv-powers-of-two içindeki beşinci sayı şunu verir:
$$ [2] \equiv 2057 = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 \pmod{5^5} . $$
$[2]^2 = [4]$ ve $[4] = -1$ olduğundan bu, $-1$'in bir kareköküdür. Test olarak, $2057^2 + 1 = 4231250 = 5^5 \cdot 1354$'tür. Öteki kök $[3] = [-1][2] = -[2]$'dir.
:::

::: example ex:lcdv-digits-of-two (Yeni basamaklarla 2 sayısı)
$\mathbb{Z}_5$'te $2 = \sum [a_i]5^i$ yazıyoruz. İlk basamak $a_0 = 2$'dir ve şu geçerlidir:
$$ 2 - [2] \equiv 2 - 2057 = -5 \cdot 411 \pmod{5^5} . $$
Şimdi $-411 \equiv 4 \pmod 5$'tir, dolayısıyla $a_1 = 4$ olur. $[4] = -1$ ile kalan $-411 + 1 = -5 \cdot 82$'dir ve $-82 \equiv 3 \pmod 5$'tir, dolayısıyla $a_2 = 3$ olur. Sonraki kalan $-82 - [3] = -82 + [2] \equiv 1975 \pmod{5^3}$'tür ve $1975 = 5^2 \cdot 79$'dur. Demek ki $a_3 = 0$'dır. $2$ tam sayısının burada sonsuz sayıda basamağı vardır: $2 = [2] + [4]5 + [3]5^2 + [0]5^3 + [4]5^4 + \cdots$ Gerçekten, sonlu bir toplam $i = [2]$ ile $\mathbb{Z}[i]$'dedir. İlk basamak $i$ olduğundan gerçek kısmı $5$'e bölünür, dolayısıyla $2$ değildir.
:::

::: pitfall pit:lcdv-teichmuller-sum (Basamaklar toplamları korumaz)
$\mathbb{Z}_5$'te $[1] + [1] = 2$'dir ve $2 \neq [2]$'dir. Demek ki iki @eq:lcdv-teichmuller-digits serisinin toplamında elde oluşur. Karakteristik $0$'da hiçbir temsilci seçimi bunu önlemez. Toplamlar korunsaydı $1$'in bir $x$ temsilcisi $px = 0$ koşulunu sağlardı ve bu, $x = 0$ olmasını zorunlu kılar. $\pi = p$ için eldeler polinomlarla verilir ve Bölüm 9 onları bulur.
:::

::: check chk:lcdv-teichmuller
1. $\mathbb{Z}_7$'de $49$ modülünde $[2]$ ve $[3]$'ü, $2^7$ ve $3^7$'den hesaplayın.
2. $\mathbb{F}_9((t))$'nin hangi elemanları $[a]$ biçimindedir?
3. $k = \mathbb{F}_p(s)$ ve $K = k((t))$ olsun; bu $k$ mükemmel değildir. @thm:lcdv-teichmuller teoreminin 2. maddesi hangi $a \in k$ için hâlâ anlamlıdır?
:::

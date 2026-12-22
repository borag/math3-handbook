---
title: "$5^n$ modülünde $-1$ sayısının karekökleri"
source: content/A7-commutative-algebra/08-completion-artin-rees/01-acmp-opening.md
source_hash: "f6d13357"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karesi $-1$ olan bir tam sayı yoktur, ama $5$ modülünde iki tane vardır: $2^2 = 4 \equiv -1$ ve $3^2 = 9 \equiv -1$. $25$ modülünde ne olur? Bir $x$ çözümü $5$ modülünde $2$ ya da $3$'tür. $x = 2 + 5s$ koyun. O zaman
$$ x^2 + 1 = 5 + 20s + 25s^2 \equiv 5(1 + 4s) \pmod{25} , $$
dolayısıyla $1 + 4s \equiv 0 \pmod 5$ olur ve $s = 1$, $x = 7$ verir. Aynı biçimde $7 + 25s$, $s = 2$ için denklemi $125$ modülünde çözer, $57 + 125s$ ise $s = 1$ için $625$ modülünde çözer. Şunu elde ederiz:
$$ 2^2 + 1 = 5 , \qquad 7^2 + 1 = 2 \cdot 5^2 , \qquad 57^2 + 1 = 26 \cdot 5^3 , \qquad 182^2 + 1 = 53 \cdot 5^4 . $$ {#eq:acmp-four-squares}

Her adımda $s$ için $5$ modülünde tek bir seçim vardır, çünkü $s$ için olan denklem, katsayısı $2x \not\equiv 0 \pmod 5$ olan doğrusal bir denklemdir. Demek ki $5$ modülündeki $2$ kalan sınıfı, @fig:acmp-opening içindeki kalan sınıfları ağacında bir yol başlatır. $3$ kalan sınıfı öteki $3, 18, 68, 443, \dots$ yolunu, birincinin negatiflerini başlatır.

## Bir dizi yerine tek bir nesne

$2, 7, 57, 182$ tam sayıları bir çözümün yaklaşımlarıdır. Hiçbir tam sayı kesin çözüm değildir, ama kalan sınıflarının bütün dizisi çözüm olarak iş görebilir. Bütün şu dizileri alın:
$$ (x_1, x_2, x_3, \dots) , \qquad x_n \in \mathbb{Z}/5^n , \qquad x_{n+1} \equiv x_n \pmod{5^n} , $$ {#eq:acmp-compatible}
ve onları terim terim toplayıp çarpın. Bu, 5-adik tam sayıların $\mathbb{Z}_5$ halkasını, yani A5'in Galois grupları için kullandığı, $\mathbb{Z}/5^n$ halkalarının ters limitini verir (@def:igal-inverse-limit). Bir $a$ tam sayısı, kalan sınıflarının sabit dizisidir. $i = (2, 7, 57, 182, \dots)$ dizisi $\mathbb{Z}_5$ içinde $i^2 = -1$ eşitliğini sağlar.

Aynı kuruluş polinomlar için de işler. $k[x]$ içinde $1 - x$ elemanının tersi yoktur, ama
$$ (1 - x)(1 + x + x^2 + \dots + x^{n-1}) = 1 - x^n $$
elemanı $x^n$ modülünde $1$'dir. Bu toplamların uyumlu dizisi, $k[[x]]$ içindeki $1 + x + x^2 + \cdots$ kuvvet serisidir. $(5)$'in yerini $(x)$ ideali alır.

Bu bölüm bunu herhangi bir $A$ halkası, herhangi bir $I$ ideali ve herhangi bir $M$ modülü için yapar. @sec:acmp-topology, “$I$'nın yüksek bir kuvveti modülünde yakın” sözünü bir topolojiye dönüştürür, @sec:acmp-completion ise eksik limitleri ekler. Noether halkaları için kuruluş iyi davranır. @sec:acmp-artin-rees kısmındaki Artin-Rees lemması, tamlamanın tam dizileri koruduğunu (@sec:acmp-exact) ve yolda hangi elemanların kaybolduğunu (@sec:acmp-krull-intersection) gösterir. Tamlama yine bir Noether halkasıdır (@sec:acmp-noetherian). @sec:acmp-hensel kökleri, burada elle yaptığımız gibi, Newton yöntemiyle kaldırır. @fig:acmp-map sonuçların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:acmp-map {fig=a7-acmp-map width=0.85}
Bölümün adımları. Artin-Rees lemması, bir Noether halkası üzerindeki sonlu üreteçli modüller için, tam dizilerin korunmasını ve Krull kesişim teoremini verir.
:::

::: check chk:acmp-opening
1. Yolu sürdürün: $(182 + 625s)^2 + 1 \equiv 0 \pmod{5^5}$ olan $s$'yi bulun.
2. $x^2 \equiv -1 \pmod 4$ denkliğinin çözümü olmadığını gösterin. $p = 2$ için kaldırmanın hangi adımı bozulur?
3. $\mathbb{Z}_5$'in, karesi $5$ olan bir elemanı var mıdır? $25$ modülünde bakın.
:::

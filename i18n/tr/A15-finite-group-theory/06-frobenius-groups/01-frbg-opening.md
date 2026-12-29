---
title: "İki yolla hareket ettirilen dokuz nokta"
source: content/A15-finite-group-theory/06-frobenius-groups/01-frbg-opening.md
source_hash: "2389485b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:frbg-opening içindeki dokuz nokta, $i^2 = -1$ olmak üzere $\mathbb{F}_9 = \{s + ti : s, t \in \mathbb{F}_3\}$ cisminin elemanlarıdır. Sıfırdan farklı sekiz elemanı, $1 + i$'nin ürettiği devirli bir grup oluşturur. Bunların dördü karedir: $1$, $-1$, $i$ ve $-i$. Öteki dördü $\pm 1 \pm i$'dir.

## İki dönüşüm grubu

Birinci grup iyi bilinir. $a \ne 0$ olan bütün $x \mapsto ax + b$ dönüşümlerinden oluşur. İkinci grupta dönüşümün biçimi $a$'ya bağlıdır.

$$
\begin{aligned} G_1 &= \{x \mapsto ax + b : a, b \in \mathbb{F}_9, \ a \ne 0\}, \\ G_2 &= \{x \mapsto ax + b : a \text{ bir kare}\} \cup \{x \mapsto ax^3 + b : a \text{ kare değil}\} . \end{aligned}
$$ {#eq:frbg-two-groups}

$G_2$'de de $a$ sayısı 0 değildir. Küp alma cismin bir otomorfizmasıdır, çünkü karakteristik 3'te $(x + y)^3 = x^3 + y^3$'tür. Ayrıca bütün $x$'ler için $x^9 = x$'tir.

$G_2$ bileşke altında kapalı mıdır? İkinci biçimden iki dönüşümün bileşkesini alın:
$$
c(ax^3 + b)^3 + d = ca^3x^9 + cb^3 + d = (ca^3)x + (cb^3 + d) .
$$
$a$ ve $c$ kare değilse $ca^3$ bir karedir ve sonuç birinci biçimdendir. Aynı biçimde, birinci biçimden bir dönüşüm ile ikinci biçimden bir dönüşümün bileşkesi ikinci biçimdendir. Demek ki $G_2$, bileşke altında kapalı olan sonlu bir permütasyon kümesidir ve bir gruptur. İki grubun da $8 \cdot 9 = 72$ elemanı vardır.

## İki grubun ortak yanı

Farklı iki $x_1, x_2$ noktası ve farklı iki $y_1, y_2$ noktası alın. Grubun kaç elemanı $x_1$'i $y_1$'e ve $x_2$'yi $y_2$'ye gönderir? $u = x_1 - x_2$ ve $v = y_1 - y_2$ alın.

$G_1$'de $v = au$ gerekir. Demek ki $a = v/u$, sonra $b = y_1 - ax_1$'dir. Böyle tam olarak bir dönüşüm vardır. $G_2$'de, $a$ bir kare olmak üzere $v = au$ ya da $a$ kare olmamak üzere $v = au^3$ gerekir. $v/u$ ve $v/u^3$ sayıları birbirinden yalnızca $u^2$ kare çarpanıyla ayrılır. Demek ki ikisi de karedir ya da ikisi de değildir. Kare iseler yalnızca birinci biçim, değilseler yalnızca ikinci biçim olanaklıdır. Yine tam olarak bir dönüşüm vardır.

Demek ki iki grubun her birinde, farklı noktalardan oluşan verilmiş bir sıralı ikiliyi verilmiş başka bir ikiliye tam olarak bir eleman götürür.

## Ayrıldıkları yer

0 noktasını sabit bırakan elemanlara bakın. $G_1$'de bunlar $x \mapsto ax$ dönüşümleridir. Mertebesi 8 olan ve $x \mapsto (1 + i)x$ ile üretilen devirli bir grup oluştururlar. $G_2$'de bunlar, $a$ kare olmak üzere $x \mapsto ax$ ve öteki $a$'lar için $x \mapsto ax^3$ dönüşümleridir. İkinci türden bir dönüşümün karesi $x \mapsto a \cdot a^3x = a^4x$'tir. $a$ kare olmadığından $a^4 = -1$'dir. Demek ki ikinci türden dört dönüşümün hepsinin mertebesi 4'tür. $x \mapsto \pm ix$ dönüşümlerinin mertebesi de 4'tür ve yalnızca $x \mapsto -x$'in mertebesi 2'dir. Grubun mertebesi 2 olan bir, mertebesi 4 olan altı elemanı vardır, dolayısıyla $Q_8$ kuaterniyon grubudur.

@fig:frbg-opening iki sabitleyenin de üreteçlerini gösterir. $G_1$ ve $G_2$ grupları izomorf değildir. Birincisinin mertebesi 8 olan elemanları vardır, ikincisinin yoktur.

## Sabit noktası olmayan dönüşümler

Dokuz noktanın hepsini hangi dönüşümler yerinden oynatır? $b \ne 0$ olan $x \mapsto x + b$ ötelemeleri. Birim dönüşümden başka bütün öteki dönüşümlerin tam olarak bir sabit noktası vardır. $a \ne 1$ olan $x \mapsto ax + b$ için bu nokta $b/(1 - a)$'dır. $x \mapsto ax^3 + b$ için denklem $x - ax^3 = b$'dir. Sol taraf $x$'e göre toplamsaldır. Bir $x \ne 0$ için 0 ise $ax^2 = 1$'dir ve $a$ bir kare olurdu. Demek ki $x \mapsto x - ax^3$ dönüşümü dokuz nokta üzerinde birebirdir, dolayısıyla örtendir. Tam olarak bir çözüm vardır.

Sayım iki grupta da aynıdır.

| Elemanın türü | Sayı |
| --- | --- |
| birim eleman | 1 |
| sabit noktası yok | 8 |
| tam olarak bir sabit noktası var | $9 \cdot 7 = 63$ |

Dokuz nokta vardır ve bunların her birini 1'den farklı yedi eleman sabit bırakır. İki grupta da sabit noktası olmayan elemanlar birim elemanla birlikte bir alt grup oluşturur; bu, ötelemelerin grubudur.

Bu, formüllerin bir rastlantısı mıdır? İki permütasyon bütün noktaları yerinden oynatıyorsa çarpımlarının bir sabit noktası olabilir. Dört nokta üzerinde $S_4$'te, iki ayrık transpozisyonun üç çarpımı ve altı 4-devir bütün noktaları yerinden oynatır. Birim elemanla birlikte bunlar 10 elemandır. $S_4$'ün hiçbir alt grubunun mertebesi 10 değildir, çünkü 10, 24'ü bölmez.

$G_1$ ve $G_2$'de farklı olan nedir? Orada iki noktayı yalnızca birim eleman sabit bırakır. Bu koşul yeter. İki noktayı yalnızca birim elemanın sabit bıraktığı sonlu ve geçişli bir grupta, sabit noktası olmayan elemanlar birim elemanla birlikte bir alt grup oluşturur. Bu, A8'deki Frobenius teoremidir (@thm:bpq-frobenius-kernel). Karakterleri kullanır ve bu bölümün başlangıç noktasıdır.

## Üç soru

$N$ ötelemelerin alt grubu, $H$ de 0'ın sabitleyeni olsun. Bölümün soruları genel olarak böyle ikililer hakkındadır.

1. $H$ olarak hangi gruplar ortaya çıkabilir? Devirli bir grup ve bir kuaterniyon grubu gördük (Kısım 6.4).
2. $N$ olarak hangi gruplar ortaya çıkabilir? Örneğimizde $N$ değişmelidir (Kısım 6.6).
3. Her biri farklı iki noktadan oluşan herhangi iki sıralı ikili alın. Hangi gruplarda birinci ikiliyi ikinciye her zaman tam olarak bir eleman götürür (Kısım 6.7)?

::: check chk:frbg-opening
1. $x \mapsto (1 + i)x^3 + 1$ dönüşümünün sabit noktasını bulun.
2. $G_1$ ve $G_2$'nin ortak elemanları hangileridir? Kaç tanedirler?
3. $D_n$, $n \ge 3$ köşeli bir düzgün çokgenin köşeleri üzerinde etki etsin. Hangi $n$ için sabit köşesi olmayan elemanlar birim elemanla birlikte bir alt grup oluşturur?
:::

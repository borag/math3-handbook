---
title: "RM(r, m) kodları"
source: content/D5-coding-theory/09-reed-muller/02-rmc-definition.md
source_hash: "d272311f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rmc-rm (Reed-Muller kodu)
$0 \le r \le m$ olsun. Uzunluğu $2^m$ olan ve indirgenmiş polinomunun derecesi en çok $r$ olan bütün kelimelerin kümesine, mertebesi $r$ olan **Reed-Muller kodu** (Reed-Muller code) denir ve bu kod $\operatorname{RM}(r, m)$ ile gösterilir. Ayrıca $\operatorname{RM}(-1, m) = \{0\}$ deriz.
:::

::: lean def:rmc-rm
:::

Derecesi en çok $r$ olan iki indirgenmiş polinomun toplamı, derecesi en çok $r$ olan bir indirgenmiş polinomdur, dolayısıyla bu bir doğrusal koddur. (Sıfır polinomu burada her $r$ için sayılır.) Noktaların sırası @eq:rmc-order ile verilen sıradır. Başka bir sıra denk bir kod verir (@def:lcod-equivalent). Bu bölümde, başka bir bölümden bir kod için “o koddur” demek, konumların sırası farkıyla eşit demektir.

::: theorem thm:rmc-dimension (Boyut)
$0 \le r \le m$ için $\operatorname{RM}(r, m)$ kodunun uzunluğu $2^m$, boyutu şudur:
$$ k = \sum_{i=0}^{r} \binom{m}{i} . $$ {#eq:rmc-dimension}
:::

::: proof
$|S| \le r$ olan $x_S$ tek terimlilerinin kelimeleri kodu gerer. @prop:rmc-polynomials önermesindeki teklik gereğince bunların aşikâr olmayan hiçbir toplamı sıfır kelimesi değildir, dolayısıyla bağımsızdırlar. $|S| = i$ olan $\binom{m}{i}$ tane $S$ kümesi vardır.
:::

::: lean thm:rmc-dimension
:::

Demek ki $\operatorname{RM}(1, 5)$'in boyutu $1 + 5 = 6$'dır. Bu, açılıştaki koddur.

## Zincirin uçları

Sabit bir $m$ için $\operatorname{RM}(0, m) \subset \dots \subset \operatorname{RM}(m, m)$ kodları bir zincir oluşturur. Birincisinde yalnızca sabit fonksiyonlar vardır, dolayısıyla o, uzunluğu $2^m$ olan tekrar kodudur. Sonuncusu uzayın tamamıdır. Ondan bir önceki için bütün harflerin toplamı gerekir.

::: lemma lem:rmc-sum (Bütün değerlerin toplamı)
$c$, $\sum_S a_S x_S$ indirgenmiş polinomunun kelimesi olsun. O zaman
$$ \sum_{x \in \mathbb{F}_2^m} c(x) = a_{\{1, \dots, m\}} . $$ {#eq:rmc-sum}
:::

::: proof
$x_S$'nin kelimesinde $2^{m - |S|}$ tane 1 harfi vardır. Bu sayı yalnızca $|S| = m$ için tek sayıdır. Demek ki $\mathbb{F}_2$'de toplama yalnızca $x_1 x_2 \cdots x_m$ tek terimlisi katkı verir.
:::

::: lean lem:rmc-sum
:::

Bir kelimenin ağırlığı ancak ve ancak harflerinin toplamı 0 ise çift sayıdır. Demek ki $m \ge 1$ için $\operatorname{RM}(m - 1, m)$ kodu çift ağırlık kodudur.

@fig:rmc-params, $m \le 6$ için parametreleri listeler. Sonraki kısım $d = 2^{m-r}$ uzaklıklarını ispatlar.

::: figure fig:rmc-params {fig=d5-rmc-params width=1}
$m \le 6$ için $\operatorname{RM}(r, m)$'nin $[n, k, d]$ parametreleri. Gölgeli hücreler: açılıştaki kodu da içeren, $r = 1$ olan kodlar.
:::

## Hızlı bir kodlayıcı

@eq:rmc-polynomial polinomunun $x$'teki değeri, $\{i : x_i = 1\}$ kümesinin içinde kalan bütün $S$'ler üzerinden $a_S$ katsayılarının toplamıdır. Katsayıları, uzunluğu $2^m$ olan bir listeye aynı sırayla yazarız: $a_S$, 1 harfleri $S$'deki konumlarda olan noktada durur. O zaman her değişken için bir geçiş bütün değerleri bulur.

::: algorithm alg:rmc-encode (Katsayılardan değerler)
1. girdi: $2^m$ katsayının $c$ listesi
2. $i = 1, \dots, m$ için:
3. | $x_i = 1$ olan her $x$ noktası için: $c(x) \leftarrow c(x) + c(x + e_i)$
4. çıktı: değerlerin listesi olan $c$
:::

Burada $e_i$, $i$ yerinde bir tek 1 bulunan noktadır. $x_i$ geçişi, $x_i$ çarpanı olan terimleri, bu çarpanın 1 olduğu noktalarda ekler. Her geçişte $2^{m-1}$ toplama vardır, dolayısıyla hepsinde $m 2^{m-1}$ toplama vardır.

Her geçiş kendisini geri alır ve geçişler herhangi bir sırayla yapılabilir. Demek ki algoritma kendisinin tersidir: değerlerden katsayıları bulur. Programda bu, `Encode` fonksiyonudur.

::: check chk:rmc-definition
1. $\operatorname{RM}(2, 6)$'nın boyutunu ve oranını bulun.
2. $00010001$ kelimesi $\operatorname{RM}(1, 3)$'te midir?
3. $m = 5$ için @alg:rmc-encode kaç toplama gerektirir?
:::

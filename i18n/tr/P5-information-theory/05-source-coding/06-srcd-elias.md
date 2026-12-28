---
title: Sıralama gerektirmeyen bir kod
source: content/P5-information-theory/05-source-coding/06-srcd-elias.md
source_hash: "00befb88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Huffman algoritmasının bütün olasılıklara aynı anda ihtiyacı vardır ve onları sıralar. Kraft eşitsizliğinin ispatı uzunlukları sıralar. Sıralama gerektirmeyen bir kod vardır. Bir harfin kelimesini harfin alfabedeki yerinden bulur ve bu fikir aritmetik kodlara götürür.

$\mathcal{X}$, sabit bir sırası olan sonlu bir alfabe olsun. Birim aralığı bu sırayla, her harf için bir tane olmak üzere parçalara bölün. $x$ harfinin parçası şudur:
$$ I(x) = \big[ F(x), \; F(x) + p(x) \big) , \qquad F(x) = \sum_{a < x} p(a) . $$ {#eq:srcd-piece}
$F(x)$ sayısı, $x$'ten önceki bütün harflerin olasılıklarının toplamıdır. Parçaların ortak noktası yoktur ve birlikte $[0, 1)$'i oluştururlar. $p(x) = 0$ olan harflerin parçası boştur.

Bir kelimenin aralığı, kelime yeterince uzunsa $I(x)$'in içine sığar. Parçanın orta noktasını alın ve basamak listesini yeterince basamaktan sonra kesin.

::: theorem thm:srcd-elias (Shannon-Fano-Elias kodu) {lean="none: not in Mathlib"}
$p(x) > 0$ olan her $x$ harfi için $m_x = F(x) + \frac12 p(x)$, harfin parçasının orta noktası olsun. $c(x)$, $m_x$'in ikili basamaklarından ilk
$$ \ell_x = \Big\lceil \log \frac1{p(x)} \Big\rceil + 1 $$
tanesinin oluşturduğu kelime olsun. O zaman $J(c(x)) \subseteq I(x)$ olur. Kod bir önek kodudur ve sırayı korur: $x < y$ ise sözlük sırasında $c(x)$, $c(y)$'den önce gelir. Ortalama uzunluğu $L < H(X) + 2$ eşitsizliğini sağlar.
:::

::: proof
$z = 0.c(x)$ olsun. Basamakları kesip attığımız için $z \le m_x < z + 2^{-\ell_x}$ olur. $\ell_x$'in seçimi $2^{-\ell_x} \le \frac12 p(x)$ verir. Bu yüzden
$$ z > m_x - 2^{-\ell_x} \ge m_x - \tfrac12 p(x) = F(x) , \qquad z + 2^{-\ell_x} \le m_x + \tfrac12 p(x) = F(x) + p(x) . $$
olur. Demek ki $J(c(x)) = [z, z + 2^{-\ell_x}) \subseteq I(x)$'tir. Parçaların ortak noktası yoktur, bu yüzden @lem:srcd-intervals gereğince hiçbir kelime bir başkasının öneki değildir. $x < y$ için $J(c(x))$ aralığı $J(c(y))$'nin solundadır. İki kelimenin farklı olduğu ilk basamakta $c(x)$'in basamağı daha küçüktür, çünkü sayısı daha küçüktür. $\ell_x < \log \frac1{p(x)} + 2$'nin ortalaması $H(X) + 2$'den küçüktür.
:::

Buna **Shannon-Fano-Elias kodu** (Shannon-Fano-Elias code) denir. Uzunlukları Shannon kodununkilerden bir fazladır. Bu basamak sıranın bedelidir: o olmadan $\lceil \log(1/p(x)) \rceil$ uzunluğundaki kelimeler sıralanmış bir liste gerektirir.

::: example ex:srcd-elias (Yine beş harf)
$a, b, c, d, e$ sırasıyla orta noktalar 0.2, 0.5, 0.7, 0.85 ve 0.95'tir. Uzunluklar 3, 4, 4, 5, 5'tir. Kelimeler 001, 1000, 1011, 11011 ve 11110'dır. Ortalama 3.8'dir ve bu, 3 olan sabit uzunluktan daha kötüdür. @fig:srcd-elias orta noktaları gösteriyor.
:::

::: figure fig:srcd-elias {fig=p5-srcd-elias width=0.9}
Beş harfin Shannon-Fano-Elias kodu. Bir merdiven basamağının yüksekliği, harfinin olasılığıdır. Nokta, merdiven basamağının ortasıdır ve kalın şerit, kod kelimesinin aralığıdır. Her şerit kendi merdiven basamağının içindedir.
:::

Tek harfler için kod kötüdür. Değeri, her alfabe için, $n$ uzunluğundaki bütün kelimelerin alfabesi için de, öteki kelimelerin bir listesi olmadan işe yaramasıdır. Bütün blok için iki basamak, harf başına $\frac2n$ basamaktır. Programın yalnızca $F(x^n)$ sayısına ihtiyacı vardır. Sonraki kısım bu sayıyı hesaplar.

::: check chk:srcd-elias
1. $(\frac12, \frac14, \frac14)$ dağılımı için kodu hesaplayın. Hangi kelimeler kısaltılabilir?
2. İspat neden parçanın sol ucunu değil de orta noktasını alır?
:::

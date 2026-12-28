---
title: Öbekler ve işaretçiler
source: content/P5-information-theory/06-universal-coding/05-lziv-parsing.md
source_hash: "e2ef32f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bağlamlı bir tahmin edici, birinin seçtiği bir $k$ mertebesi gerektirir. Şimdi hiçbir model olmadan yeniden başlıyoruz. Ziv ve Lempel'in fikri, entropisi küçük olan bir metnin kendini tekrarlamasıdır. Bu yüzden gördüğümüz bütün parçaları saklar ve sonraki parçayı eski bir parçayı gösteren bir işaretçiyle betimleriz [@zivlempel1978].

::: definition def:lziv-parsing (Lempel-Ziv ayrıştırması) {lean="none: not in Mathlib"}
$x^n$, $\mathcal{X}$ alfabesi üzerinde bir kelime olsun. **Lempel-Ziv ayrıştırması** (Lempel-Ziv parsing) onu soldan başlayarak öbeklere böler. Her öbek, bulunulan yerde başlayan ve daha önceki bir öbek olmayan en kısa kelimedir. Metnin geriye kalanının kendisi daha önceki bir öbekse o, son öbektir. Öbeklerin sayısı $c(x^n)$'dir.
:::

Yeni bir öbeğin son harfini çıkarın. Kalan kelime daha kısadır, bu yüzden daha önceki bir öbek ya da boş kelimedir. Demek ki her yeni öbek, eski bir öbek ve bir yeni harftir. Boş kelimeye 0 numarasını veririz ve öbekler sıralarıyla $1, 2, \ldots$ numaralarını alır.

::: example ex:lziv-parse (On üç bit)
1011010100010 metninin öbekleri şunlardır:
$$ 1 \mid 0 \mid 11 \mid 01 \mid 010 \mid 00 \mid 10 . $$
Üçüncü öbek 1 olamaz, çünkü 1 zaten 1 numaralı öbektir; bu yüzden 11'dir. Beşincisi, 4 numaralı öbek olan 01 ile başlar ve bir harf daha alır. Eski bir numara ile yeni bir harfin çiftleri olarak öbekler şöyledir:
$$ (0, 1), (0, 0), (1, 1), (2, 1), (4, 0), (2, 0), (1, 0) . $$
@fig:lziv-tree onları bir ağaç olarak gösteriyor. Bir öbek kökten başlayan bir yoldur ve her yeni öbek bir düğüm ekler.
:::

::: figure fig:lziv-tree {fig=p5-lziv-tree panels=3 width=1.0}
1011010100010'ın öbeklerinin ağacı; iki, dört ve yedi öbekten sonra. Sola bir adım 0, sağa bir adım 1 okur. Bir düğümdeki sayı, öbeğinin numarasıdır. Sonraki öbeği bulmak için metnin harfleriyle, bir adım eksik kalana kadar kökten aşağı yürüyün ve bu adımı ekleyin.
:::

```go file=examples/P5/universal/universal.go region=parse
// Phrase is an old phrase, given by its number, and one new letter. The empty
// phrase has the number 0. The last phrase of a text can be an old phrase
// without a new letter, and then Letter is -1.
type Phrase struct{ Old, Letter int }

// Parse cuts the text x into phrases.
func Parse(x []int) []Phrase {
    type edge struct{ node, letter int }
    tree := map[edge]int{}
    var phrases []Phrase
    at := 0 // the number of the old phrase that we have read so far
    for _, a := range x {
        if next, ok := tree[edge{at, a}]; ok {
            at = next
            continue
        }
        phrases = append(phrases, Phrase{at, a})
        tree[edge{at, a}] = len(phrases)
        at = 0
    }
    if at > 0 {
        phrases = append(phrases, Phrase{at, -1})
    }
    return phrases
}
```

Program her harf için ağaçta bir adım atar, bu yüzden süresi $n$ gibi büyür.

## Kod kelimesi

$j$ numaralı öbek $0, 1, \ldots, j - 1$ numaralarından birini gösterir. İşaretçiyi $\lceil \log j \rceil$ bitle, yeni harfi ise $\lceil \log m \rceil$ bitle yazarız; burada $m \ge 2$, $\mathcal{X}$'teki harflerin sayısıdır. Okuyucu $j$'yi bilir, çünkü öbekleri saymıştır. Demek ki sonra kaç bit geldiğini bilir. Birinci öbeğin işaretçi biti yoktur.

Son öbek, yeni harfi olmayan eski bir öbek olabilir. Okuyucu $n$'yi bilsin. Eski öbeği kopyalar, metnin $n$ harfi olduğunu görür ve durur. Demek ki bu durum için bir işarete ihtiyacımız yoktur. Okuyucu $n$'yi bilmiyorsa önce $n$'yi göndeririz. @sec:lziv-recurrence, $n$ için yaklaşık $\log n + 2 \log \log n$ bitlik bir kod kelimesi verir.

$L(x^n)$ kod kelimesinin bit sayısı olsun. $c = c(x^n)$ ile, her $j \le c$ için $\lceil \log j \rceil < \log c + 1$'dir, bu yüzden şu geçerlidir:
$$ L(x^n) \le c \, \big( \log c + 1 + \lceil \log m \rceil \big) . $$ {#eq:lziv-length}

@ex:lziv-parse içinde işaretçiler $0 + 1 + 2 + 2 + 3 + 3 + 3 = 14$ bit, harfler 7 bit gerektirir. Demek ki 13 bit, 21 bit olur. Kısa bir metnin maliyeti çoğu zaman tasarrufundan fazladır. Kod, harflerin çoğu, uzunluğu maliyetinden büyük olan öbeklerdeyken kazanır. @fig:lziv-parsing bunu daha uzun bir metin için gösteriyor.

::: figure fig:lziv-parsing {fig=p5-lziv-parsing width=1.0}
1 gösterme olasılığı 0.1 olan bir madenî paranın 300 atışının ayrıştırması. Her blok bir öbektir ve yüksekliği harflerinin sayısıdır. Çizgi, öbeğin tuttuğu bitlerin sayısıdır. Son öbek eski bir öbektir: 0000. Çoğu sıfırlardan oluşan uzun bloklar kısaların bedelini karşılar: 300 harf 265 bit gerektirir.
:::

Okuyucu aynı öbek listesini kurar. $j$ numaralı öbek, metnin zaten yazmış olduğu bir parçasıdır, bu yüzden yalnızca onun iki ucunu saklar.

```go file=examples/P5/universal/universal.go region=decode
// Decode reads the code word of a text with n letters over an alphabet of m
// letters. It returns the text and the number of the bits that it has read.
func Decode(in []byte, n, m int) ([]int, int) {
    read, x := 0, []int{}
    next := func(size int) (v int) {
        for ; size > 0; size-- {
            v = 2*v + int(in[read])
            read++
        }
        return v
    }
    starts, ends := []int{0}, []int{0} // phrase j is x[starts[j]:ends[j]]
    for len(x) < n {
        old := next(CeilLog(len(starts)))
        starts = append(starts, len(x))
        x = append(x, x[starts[old]:ends[old]]...)
        if len(x) < n {
            x = append(x, next(CeilLog(m)))
        }
        ends = append(ends, len(x))
    }
    return x, read
}
```

Kod kelimesi her yerde sonra kaç bit geldiğini söyler. Demek ki sabit bir $n$ için hiçbir kod kelimesi bir başkasının öneki değildir ve kod bir önek kodudur. @def:srcd-uniquely-decodable gereğince tek türlü çözülebilir.

## Kaç öbek vardır

@eq:lziv-length gereğince maliyet yaklaşık $c \log c$'dir. $c$ ne kadar büyük olabilir? Sonuncusu dışında bütün öbekler farklı kelimelerdir. Tek harfli yalnızca $m$ kelime, iki harfli yalnızca $m^2$ kelime vardır. Demek ki birçok öbek uzun olmak zorundadır ve uzun öbekler metni tüketir.

::: lemma lem:lziv-phrase-count (Öbeklerin sayısı) {lean="none: not in Mathlib"}
$m \ge 2$, $n > m^4$ ve $u = \log_m n$ olsun. Her $x^n$ kelimesi için
$$ c(x^n) \le (1 + \delta_n) \frac nu , \qquad 1 + \delta_n = \frac u{u - 2 \log_m u} + \frac 2u + \frac un , $$ {#eq:lziv-phrase-count}
olur ve $n \to \infty$ için $\delta_n \to 0$'dır.
:::

::: proof
$k \ge 0$ bir tam sayı olsun. 1 ile $k$ arasında harfi olan $m + m^2 + \cdots + m^k < 2 m^k$ kelime vardır. Demek ki sonuncusu dışındaki öbeklerden, en çok $k$ harfi olanların sayısı $2 m^k$'den azdır. Öteki bütün öbeklerin $k$'den çok harfi vardır. Birlikte en çok $n$ harfleri vardır, bu yüzden sayıları en çok $\frac n{k + 1}$'dir. Son öbek için 1 ile şu elde edilir:
$$ c(x^n) \le \frac n{k + 1} + 2 m^k + 1 . $$ {#eq:lziv-count-k}

$v = u - 2 \log_m u$ olsun ve $k = \lfloor v \rfloor$ alın. $v > 0$ olması gerekir. $u - 2 \log u$ sayısı $u = 4$'te 0'dır ve ondan sonra artar, çünkü $1 - \frac{2 \log e}u$ türevi $u \ge 4$ için pozitiftir. $m \ge 2$ için $\log_m u \le \log u$'dur ve $u > 4$'tür. Demek ki $v > 0$'dır. Şimdi $k + 1 > v$ ve $m^k \le m^v = \frac n{u^2}$'dir. Demek ki
$$ c(x^n) \le \frac nv + \frac{2n}{u^2} + 1 = \frac nu \Big( \frac uv + \frac2u + \frac un \Big) . $$
olur. $n \to \infty$ iken $u \to \infty$, $\frac{\log_m u}u \to 0$ ve $\frac un \to 0$ olur. Demek ki $\delta_n \to 0$'dır.
:::

Bitler için lemma, $n = 10^5$ ile $c \le 12\,488$ verir. Gerçek maksimum 8951'dir. Bu, önce tek harfli bütün kelimeleri, sonra iki harfli bütün kelimeleri ve böyle devam ederek sıralayan bir metne aittir. $\delta_n$ sayıları 0'a yavaş gider: $1 + \delta_n$, $n = 10^5$ için 2.07, $n = 10^6$ için 1.86'dır.

Her öbeğin bir harfi olduğundan $c \le n$ ve $\log c \le \log n = u \log m$'dir. Demek ki lemma gereğince, $n > m^4$ için
$$ \frac{c(x^n) \log c(x^n)}n \le (1 + \delta_n) \log m . $$ {#eq:lziv-worst}
olur. Limitte hiçbir metin harf başına $\log m$ bitten fazla tutmaz ve bu, kodsuz ödediğimiz bedeldir. Üç metin aradaki genişliği gösterir.

- 65 535'e kadar, art arda yazılmış $1, 10, 11, 100, \ldots$ ikili sayılarının 983 041 biti vardır. Her sayı kendi başına bir öbektir. Kod kelimesinin 1 048 560 biti vardır, bu yüzden metin %6.7 uzar.
- Bir milyon sıfırın öbekleri $0, 00, 000, \ldots$'dır; toplam 1414 öbek vardır ve sonuncusu eskidir. Kod kelimesinin 14 920 biti vardır.
- Olasılığı 0.1 olan bir madenî paranın bir milyon atışının 36 679 öbeği vardır ve kod kelimesi harf başına 0.558 bit tutar. Entropi 0.469'dur. Bu bölümdeki her rastgele metin, SplitMix64 üretecinin tohumu 1 olan bir çalıştırılmasıdır. Başka bir tohum başka sayılar verir ve kısa metinler için fark küçük değildir.

::: pitfall pit:lziv-family (Birçok program, bir ad)
“Lempel-Ziv” bir ailenin adıdır. Bu kısımdaki ayrıştırma 1978 yöntemidir. 1977 yönteminde öbek listesi yoktur. O, metnin bir penceresindeki daha önceki herhangi bir yeri gösterir [@zivlempel1977] ve @sec:lziv-recurrence bu fikri inceler. Welch, 1978 yöntemini hiçbir yeni harf gönderilmeyecek biçimde değiştirdi [@welch1984]. Aşağıdaki teoremler tam olarak @def:lziv-parsing tanımındaki biçim hakkındadır.
:::

::: check chk:lziv-parsing
1. 0010111010'ı öbeklere bölün ve çiftleri yazın.
2. 26 harf üzerindeki bir metnin 200 öbeği vardır. 200 numaralı öbeğin çifti kaç bit tutar?
3. Her metin için neden $c(x^n) \ge \sqrt{2n} - 1$'dir?
:::

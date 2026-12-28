---
title: "Hadamard kodları ve hızlı dönüşüm"
source: content/D5-coding-theory/09-reed-muller/06-rmc-hadamard.md
source_hash: "0f7c2d38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 1 olan kodların, elemanları 1 ve $-1$ olan matrislerle ikinci bir betimlemesi vardır ve bu, hızlı bir çözücü verir.

## Satırları ortogonal olan matrisler

Mertebesi $N$ olan bir Hadamard matrisi, elemanları 1 ve $-1$ olan ve $H H^{\mathsf T} = N I$ eşitliğini sağlayan $N \times N$'lik bir $H$ matrisidir. Demek ki farklı herhangi iki satır ortogonaldir: konumların yarısında aynıdırlar.

Sylvester'ın kuruluşu mertebeyi iki katına çıkarır. $H_0 = (1)$ olsun ve $H_{m+1}$ şöyle tanımlansın:
$$ H_{m+1} = \begin{pmatrix} H_m & H_m \\ H_m & -H_m \end{pmatrix} . $$ {#eq:rmc-sylvester}
$H_m$'nin satırlarını ve sütunlarını, bizim sıramızla, $\mathbb{F}_2^m$'nin noktalarıyla numaralayın. O zaman $a$ satırındaki ve $x$ sütunundaki eleman şudur:
$$ (-1)^{a \cdot x} , \qquad a \cdot x = a_1 x_1 + \dots + a_m x_m \in \mathbb{F}_2 . $$ {#eq:rmc-character}
Gerçekten de işaret yalnızca son blokta, $a_{m+1} = x_{m+1} = 1$ olduğu yerde değişir. İki $a \ne a'$ satırı, $(a - a') \cdot x = 0$ olan noktalarda aynıdır. Bunlar bütün noktaların yarısıdır, dolayısıyla $H_m$, mertebesi $2^m$ olan bir Hadamard matrisidir (@fig:rmc-hadamard).

::: figure fig:rmc-hadamard {fig=d5-rmc-hadamard width=0.6}
Mertebesi 16 olan $H_4$ Sylvester matrisi. Koyu bir hücre $-1$'dir. @eq:rmc-sylvester matrisinin dört bloğunu iki uzun çizgi ayırır ve son blok ötekilerin ters işaretlisidir.
:::

Başka mertebeler de vardır. $N \ge 3$ ise $N$, 4'ün bir katıdır. Bunu görmek için üç $h, h', h''$ satırını alın. Ortogonallik gereğince $(h_j + h'_j)(h_j + h''_j)$'nin $j$ üzerinden toplamı $\sum_j h_j^2 = N$'dir ve her terim 0 ya da 4'tür. Paley, $p \equiv 3 \pmod 4$ olan bir $p$ asalı için, $p$ modülündeki karelerden, mertebesi $p + 1$ olan bir Hadamard matrisi kurdu [@paley1933]. 2'nin bir kuvveti olmayan ilk mertebe, $p = 11$'den gelen 12'dir.

1 yerine 0 ve $-1$ yerine 1 yazın. O zaman $H$'nin ve $-H$'nin satırları, uzunluğu $N$ olan $2N$ ikili kelime olur. Farklı ikisinin uzaklığı $N/2$ ya da $N$'dir. $N = 2d$ ile bu, uzunluğu $2d$ ve uzaklığı $d$ olan $4d$ kelime verir ve @prop:cbd-plotkin-2d daha çoğunun olamayacağını söyler. Demek ki mertebesi $2d$ olan bir Hadamard matrisi var olduğunda $A_2(2d, d) = 4d$'dir. $N \ge 4$ için $d$ sayısı çift sayıdır. Bu, @ex:cbd-plotkin-equality örneğinin haber verdiği eşitliktir.

## Hadamard kodu

::: definition def:rmc-hadamard-code (Hadamard kodu)
$m \ge 1$ olsun. Her $a \in \mathbb{F}_2^m$ için $(a \cdot x)_{x \in \mathbb{F}_2^m}$ kelimelerinden oluşan ikili koda, boyutu $m$ olan **Hadamard kodu** (Hadamard code) denir.
:::

::: lean def:rmc-hadamard-code
:::

Kelimeleri, 0 ve 1 ile yazılmış $H_m$ satırlarıdır. Bu bir $[2^m, m, 2^{m-1}]$ kodudur ve sıfırdan farklı bütün kelimelerin ağırlığı $2^{m-1}$'dir. $x = 0$'daki harf her zaman 0'dır. Bu harf olmadan kod, $m \ge 2$ için, Bölüm 3'ün simpleks kodudur; o kod da @thm:cbd-plotkin teoremindeki eşitliği sağlar. Bazı kitaplar Hadamard kodu adını, tümleyenleri de içeren $\operatorname{RM}(1, m)$'ye verir.

::: proposition prop:rmc-first-order-weights (Mertebesi 1 olanların ağırlıkları)
$m \ge 1$ olsun. $\operatorname{RM}(1, m)$ kodu, $a \in \mathbb{F}_2^m$ ve $b \in \mathbb{F}_2$ olmak üzere $a \cdot x + b$ kelimelerinden oluşur. Ağırlığı 0 olan bir tek kelimesi, ağırlığı $2^m$ olan bir tek kelimesi ve ağırlığı $2^{m-1}$ olan $2^{m+1} - 2$ kelimesi vardır.
:::

::: proof
Derecesi en çok 1 olan indirgenmiş bir polinom $a_1 x_1 + \dots + a_m x_m + b$'dir. $a = 0$ için kelime sabittir ve ağırlığı 0 ya da $2^m$'dir. $a_i = 1$ olsun. Noktalar $x, x + e_i$ ikililerini oluşturur ve her ikilideki iki değer farklıdır. Demek ki ağırlık $2^{m-1}$'dir.
:::

::: lean prop:rmc-first-order-weights
:::

$m = 5$ için bu sayılar 1, 62 ve 1'dir. Kelimeler $H_m$ ve $-H_m$'nin satırlarıdır, dolayısıyla sayıları bu uzunluk ve uzaklık için olabilecek en büyük sayıdır.

## Dönüşüm

$y$ alınan bir kelime olsun. $\operatorname{RM}(1, m)$'nin en yakın kelimesini bulmak için, $y$ ile her bir $a \cdot x$ kelimesinin uyuştuğu konumların sayısını, bütün bu kelimeler için bir seferde buluruz.

::: definition def:rmc-wht (Walsh-Hadamard dönüşümü)
$F \colon \mathbb{F}_2^m \to \mathbb{R}$ olsun. $F$'nin [Walsh-Hadamard dönüşümü]{.idx}, şu eşitlikle verilen $\widehat{F} \colon \mathbb{F}_2^m \to \mathbb{R}$ fonksiyonudur:
$$ \widehat{F}(a) = \sum_{x \in \mathbb{F}_2^m} F(x) (-1)^{a \cdot x} . $$ {#eq:rmc-wht}
:::

::: lean def:rmc-wht
:::

$F$'yi $2^m$ sayılık bir sütun olarak yazarsak $\widehat{F} = H_m F$ olur. $H_m$ matrisi simetriktir, dolayısıyla $H_m^2 = 2^m I$'dır. Demek ki $\widehat{F}$'nin dönüşümü $2^m F$'dir ve karelerin toplamı $2^m$ katına çıkar:
$$ \sum_{a} \widehat{F}(a)^2 = F^{\mathsf T} H_m^{\mathsf T} H_m F = 2^m \sum_x F(x)^2 . $$ {#eq:rmc-parseval}

::: proposition prop:rmc-nearest-affine (En yakın kelime)
$y$, uzunluğu $2^m$ olan bir ikili kelime ve $F(x) = (-1)^{y(x)}$ olsun. $y$'nin $a \cdot x + b$ kelimesine uzaklığı şudur:
$$ \tfrac{1}{2} \bigl( 2^m - (-1)^b \, \widehat{F}(a) \bigr) . $$ {#eq:rmc-nearest}
Demek ki $\operatorname{RM}(1, m)$'nin en yakın kelimeleri, $|\widehat{F}(a)|$'nın en büyük olduğu kelimelerdir; $\widehat{F}(a) > 0$ ise $b = 0$ ve $\widehat{F}(a) < 0$ ise $b = 1$'dir.
:::

::: proof
$(-1)^b \widehat{F}(a)$ sayısı, $(-1)^{y(x) + a \cdot x + b}$'nin bütün $x$'ler üzerinden toplamıdır. İki kelimenin aynı olduğu bir konum 1 ekler, farklı olduğu bir konum $-1$ ekler. $D$ konumda farklıysalar toplam $2^m - 2D$'dir. Buradan $D$'yi bulun. Uzaklık, $(-1)^b \widehat{F}(a)$ en büyük olduğunda en küçüktür. @eq:rmc-parseval gereğince $\widehat{F}(a)$'ların en az biri 0'dan farklıdır, dolayısıyla bu en büyük değer $\max |\widehat{F}(a)| > 0$'dır.
:::

::: lean prop:rmc-nearest-affine
:::

$|\widehat{F}(a)|$'nın en büyük değeri birden çok $a$ için ortaya çıkarsa birden çok en yakın kelime vardır ve çözücünün birini seçmesi gerekir.

## Hızlı dönüşüm

@eq:rmc-wht dönüşümünün doğrudan hesabı, her $a$ için $2^m - 1$ toplama ya da çıkarma gerektirir, dolayısıyla hepsinde $2^m (2^m - 1)$ tane gerekir. @eq:rmc-sylvester gereğince önce $F$'nin iki yarısını dönüştürüp sonra bunları bir katman daha ile birleştirebiliriz.

::: algorithm alg:rmc-fht (Hızlı Walsh-Hadamard dönüşümü)
1. girdi: $2^m$ sayılık bir $F$ listesi
2. $i = 1, \dots, m$ için:
3. | $x_i = 0$ olan her $x$ noktası için: $(F(x), F(x + e_i)) \leftarrow (F(x) + F(x + e_i), \; F(x) - F(x + e_i))$
4. çıktı: $F$
:::

```go file=examples/D5/reedmuller/reedmuller.go region=fht
for h := 1; h < len(F); h *= 2 {
    for x := range F {
        if x&h == 0 {
            F[x], F[x+h] = F[x]+F[x+h], F[x]-F[x+h]
            count += 2
        }
    }
}
```

::: theorem thm:rmc-fht (Hızlı dönüşüm) {lean="none: needs an invariant of the rounds of the fast transform and a count of its operations; the proof is long"}
$2^m$ sayılık bir $F$ listesi için @alg:rmc-fht $\widehat{F}$'yi döndürür. $m 2^m$ toplama ve çıkarma kullanır.
:::

::: proof
$i$ üzerinde tümevarımla, $x_i$ geçişinden sonra $(a_1, \dots, a_i, x_{i+1}, \dots, x_m)$ yerindeki sayı şudur:
$$ \sum_{x_1, \dots, x_i \in \mathbb{F}_2} F(x_1, \dots, x_m) (-1)^{a_1 x_1 + \dots + a_i x_i} . $$
İlk geçişten önce bu $F$'dir. $x_i$ geçişinde bir ikilinin iki sayısında $x_i = 0$ ve $x_i = 1$'dir ve öteki yerler aynıdır. $a_i = 0$ için yeni sayı onların toplamı, $a_i = 1$ için farkıdır. Bu, $x_i$ üzerinden $(-1)^{a_i x_i}$ işaretiyle alınan toplamdır. $i = m$ için $a$'daki sayı $\widehat{F}(a)$'dır.

Her geçişte, her biri bir toplama ve bir çıkarma yapan $2^{m-1}$ ikili vardır. $m$ geçiş $m 2^m$ işlem gerektirir.
:::

@fig:rmc-butterfly, $m = 3$ için üç geçişi gösterir. Hızlı Fourier dönüşümü de aynı yolla kurulur.

::: figure fig:rmc-butterfly {fig=d5-rmc-butterfly width=0.95}
$m = 3$ için hızlı dönüşüm. Her katman sayıları ikişer ikişer birleştirir. Kesikli bir çizgi eksi işaretiyle girer. Girdi, $y = 00011110$ kelimesinin $(-1)^{y(x)}$ listesidir.
:::

::: example ex:rmc-decode ($\operatorname{RM}(1, 5)$'te yedi hata)
$1 + x_1 + x_3$ kelimesini gönderin ve numaraları $1, 6, 11, 14, 19, 24, 30$ olan noktalardaki harfler yanlış olsun. Alınan kelimenin dönüşümü $5 \cdot 32 = 160$ işlem tutar; doğrudan toplamlar ise $32 \cdot 31 = 992$ işlem tutar. Sonuç @fig:rmc-decode içindedir. $a = (1, 0, 1, 0, 0)$'daki değer $-18$'dir ve ötekilerin hepsi $-10$ ile 10 arasındadır. Demek ki $b = 1$'dir ve uzaklık $(32 - 18)/2 = 7$'dir. Çözücü $x_1 + x_3 + 1$ döndürür.

En çok 7 hata, gönderilen $a$'da her zaman büyüklüğü en az $32 - 14 = 18$ olan bir değer, öteki bütün noktalarda da büyüklüğü en çok 14 olan değerler bırakır.
:::

::: figure fig:rmc-decode {fig=d5-rmc-decode width=1}
@ex:rmc-decode örneğindeki alınan kelimenin, @eq:rmc-order ile numaralanmış 32 $a$ noktasındaki dönüşümü. 5 numaradaki değer $-18$'dir. Gölgeli bant $-14$'ten 14'e kadar olan aralıktır; 7 hata için öteki bütün değerlerin bu aralıkta bulunması gerekir.
:::

Yer istasyonu bu adımları donanımla yaptı. Hızlı dönüşümün makinesine, tasarımcısının adıyla, Green makinesi denirdi [@massey1992]. Gerçek alıcı önce her bite ayrı ayrı karar vermiyordu. $F$ listesi olarak ölçülen sinyal değerlerini kullanıyordu.

## İki harften bir bit

Bir Hadamard kod kelimesinin iletisindeki bir $a_i$ bitini bulmak için iki harf yeter:
$$ a \cdot x + a \cdot (x + e_i) = a_i \quad \text{şu değerlerin her biri için: } x . $$ {#eq:rmc-two-letters}

::: proposition prop:rmc-local (İki harfle yerel çözme)
$m \ge 1$, $a \in \mathbb{F}_2^m$ ve $0 \le \delta \le 1$ olsun. $y$, $(a \cdot x)_x$ kelimesinden en çok $\delta 2^m$ konumda farklı olsun. $x \in \mathbb{F}_2^m$'yi düzgün dağılımla seçin. O zaman en az $1 - 2 \delta$ olasılıkla $y(x) + y(x + e_i) = a_i$ olur.
:::

::: proof
$x$ noktası düzgün dağılımlıdır, dolayısıyla $y(x)$ en çok $\delta$ olasılıkla yanlıştır. $x + e_i$ noktası da düzgün dağılımlıdır, dolayısıyla $y(x + e_i)$ en çok $\delta$ olasılıkla yanlıştır. İki olay bağımsız değildir, ama en az birinin gerçekleşme olasılığı en çok $2 \delta$ toplamıdır. Hiçbiri gerçekleşmezse @eq:rmc-two-letters $a_i$'yi verir.
:::

::: lean prop:rmc-local
:::

$\delta < 1/4$ için bu, yazı tura atmaktan iyidir ve onu tekrarlayıp çoğunluğu alabiliriz. Okunan harflerin sayısı $m$'ye bağlı değildir. Bedeli $m/2^m$ oranıdır.

## Bir grup üzerinde dalgalar {#sec:rmc-link-n8 link=N8}

N8 aynı [[walsh-hadamard-transform|dönüşümü]] $\mathbb{F}_2^m$ grubu üzerinde inceler ve @thm:rmc-fht teoremini matrisin blok biçimiyle ispatlar (@prop:fagr-walsh). $(-1)^{a \cdot x}$ işaretleri bu grubun dalgalarıdır.

## Dengeli işaretler {#sec:rmc-link-d4 link=D4}

D4 aynı matrislere [[hadamard-matrix|Hadamard matrisleri]] der (@def:dsc-hadamard). Orada bunlar, iki renkli her boyaması dengesiz olan küme aileleri verir. 4'ün her katının böyle bir matrisin mertebesi olup olmadığı açık bir sorudur.

::: check chk:rmc-hadamard
1. $m = 2$ ile $y = 0010$ olsun. $(-1)^y$'nin dönüşümünü hesaplayın. $y$'nin $\operatorname{RM}(1, 2)$'de kaç en yakın kelimesi vardır?
2. $\operatorname{RM}(1, 6)$ kaç hatayı düzeltir ve o zaman gönderilen $a$'da $|\widehat{F}(a)|$ en az kaçtır?
3. Hadamard kodunun bir kelimesinin harflerinin $\%10$'u yanlıştır. @prop:rmc-local ne söyler?
:::

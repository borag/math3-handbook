---
title: "Devirli kod olarak Reed-Solomon kodları"
source: content/D5-coding-theory/07-reed-solomon-bch/03-rsb-cyclic.md
source_hash: "fdba8e82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $q \ge 3$, $n = q - 1$'dir ve $\alpha$, $\mathbb{F}_q^\times$ grubunun bir üretecidir. Noktalar $\alpha_i = \alpha^{i-1}$'dir, dolayısıyla sıfırdan farklı bütün elemanlar geçer. Bölüm 6'daki gibi konumları 0'dan başlayarak numaralarız ve bir $f$ iletisinin kod kelimesi, $0 \le i < n$ için $c_i = f(\alpha^i)$'dir. Bu, $f$'nin kendisinin dönüşümüdür (@def:ffc-fourier). İkinci bir dönüşüm katsayıları ters sırada geri getirir.

::: theorem thm:rsb-cyclic-rs (Reed-Solomon kodları devirlidir) {lean="none: needs the zeros of the codeword polynomials at the powers of a primitive element and a count of dimensions; the proof is long"}
$q \ge 3$, $n = q - 1$ ve $1 \le k < n$ olsun. Noktaları $1, \alpha, \dots, \alpha^{n-1}$ olan $\operatorname{RS}_q[n, k]$ kodu, üreteç polinomu aşağıdaki polinom olan devirli koddur:
$$ g(x) = \prod_{j=1}^{n-k} (x - \alpha^j) . $$ {#eq:rsb-cyclic-g}
:::

::: proof
$l \ge k$ için $f_l = 0$ olmak üzere $f = f_0 + \dots + f_{n-1} x^{n-1}$ ve $c_i = f(\alpha^i)$ olsun. $c$'nin dönüşümü şudur:
$$ C_j = \sum_{i=0}^{n-1} f(\alpha^i) \, \alpha^{ij} = \sum_{l=0}^{n-1} f_l \sum_{i=0}^{n-1} \alpha^{i(l + j)} = n f_{-j} , $$ {#eq:rsb-spectrum}
burada $-j$ indisi $n$ modülünde okunur. $l + j \equiv 0 \pmod n$ ise içteki toplam $n$'dir. Aksi durumda, @thm:ffc-fourier-inverse içindeki gibi, değeri 0 olan bir geometrik toplamdır. $1 \le j \le n - k$ için $-j$ indisi $n - j \ge k$ indisini gösterir, dolayısıyla $C_j = 0$'dır.

$T = \{1, \dots, n - k\}$ olsun. $\alpha \in \mathbb{F}_q$ olduğu için her siklotomik yan kümenin tek bir elemanı vardır ve $T$, $g$'nin devirli kodunun tanımlayıcı kümesidir. @thm:cycc-zeros gereğince bu kod $c$'yi içerir ve boyutu $n - (n - k) = k$'dir. Reed-Solomon kodunun boyutu da aynıdır, dolayısıyla iki kod eşittir.
:::

$\mathbb{F}_q$'da $n = q - 1$ sayısı $-1$'dir, dolayısıyla @eq:rsb-spectrum eşitliği $C_j = -f_{-j}$ olduğunu söyler. Karakteristik 2'de işaret kaybolur (@fig:rsb-spectrum).

::: figure fig:rsb-spectrum {fig=d5-rsb-spectrum width=1}
$\mathbb{F}_{16}$ üzerinde 5 katsayılı bir $f$ kelimesi, onun $\operatorname{RS}_{16}[15, 5]$'teki $c$ kod kelimesi ve $c$'nin $C$ dönüşümü. Bir $e$ sayısı $\alpha^e$ elemanını gösterir, boş bir hücre 0'dır. Dönüşüm $1, \dots, 10$ konumlarının onunda da 0'dır. Öteki hücrelerde ileti ters sırada durur.
:::

## İki kodlayıcı

::: algorithm alg:rsb-encode-cyclic (Üreteç polinomuyla kodlama)
1. girdi: $\mathbb{F}_q^\times$ grubunun bir $\alpha$ üreteci ve $1 \le k < n = q - 1$ olmak üzere bir $m_0, \dots, m_{k-1}$ iletisi
2. $g \leftarrow \prod_{j=1}^{n-k} (x - \alpha^j)$
3. @alg:cycc-encode algoritmasının yazmacıyla $\rho \leftarrow x^{n-k} m(x) \bmod g(x)$
4. çıktı: $x^{n-k} m(x) - \rho(x)$
:::

@prop:cycc-encoding gereğince çıktının son $k$ harfi iletidir. Sabit bir $k$ için yazmaç $k(n - k)$ çarpma yapar.

::: example ex:rsb-two (Bir ileti, iki kod kelimesi)
$\operatorname{RS}_{16}[15, 5]$'i ve $m = 1 + x^3$ iletisini, yani $10010$'ı alın. @alg:rsb-encode $1 + \alpha^{3i}$ değerlerini verir. Bunlar 5 periyoduyla yinelenir:
$$ 0, \ \alpha^{14}, \ \alpha^{13}, \ \alpha^7, \ \alpha^{11}, \ 0, \ \alpha^{14}, \ \dots $$
@alg:rsb-encode-cyclic ise şu kelimeyi verir:
$$ \alpha^5, \ \alpha^9, \ \alpha^3, \ \alpha^6, \ \alpha^{13}, \ \alpha^2, \ \alpha^{12}, \ \alpha^3, \ \alpha^4, \ \alpha^9, \ 1, \ 0, \ 0, \ 1, \ 0 . $$
İki kelime de koddadır, ama farklıdırlar. İki kodlayıcı bir iletiyi farklı kod kelimelerine gönderir. Bütün kod kelimelerinin kümesi aynıdır.
:::

`TestTwoEncoders` bunu, en çok 16 elemanlı dokuz cisim, her $k < n$ ve 40 rastgele ileti için kontrol eder. Değerlerin dönüşümünün sıfırları arasında $1, \dots, n - k$ vardır. Sistematik kelime, interpolasyon yapılınca, derecesi $k$'den küçük bir polinom verir.

::: check chk:rsb-cyclic
1. $q = 5$ ve $\alpha = 2$ için $\operatorname{RS}_5[4, 2]$'nin üreteç polinomunun çarpımını açın.
2. @fig:rsb-spectrum içinde $C$'nin hangi elemanı $f_4$ katsayısıdır?
3. Noktaları arasında 0 da bulunan $\operatorname{RS}_q[q, k]$ neden @thm:rsb-cyclic-rs kapsamında değildir?
:::

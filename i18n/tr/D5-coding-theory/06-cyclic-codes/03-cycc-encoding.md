---
title: "Bölmeyle kodlama"
source: content/D5-coding-theory/06-cyclic-codes/03-cycc-encoding.md
source_hash: "acad764c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m(x) g(x)$ çarpımı bir $m$ iletisini kodlar, ama onu gizler. Bölme ise iletiyi içeren bir kod kelimesi verir.

## Sonda duran ileti

::: proposition prop:cycc-encoding (Bölmeyle kodlama)
$C$, uzunluğu $n$, boyutu $k \ge 1$ ve üreteç polinomu, derecesi $r = n - k$ olan $g$ olan devirli bir kod olsun. $m = m_0 + \dots + m_{k-1} x^{k-1}$ bir ileti olsun. O zaman
$$ c(x) = x^r m(x) - \bigl( x^r m(x) \bmod g(x) \bigr) $$
bir kod kelimesidir ve son $k$ harfi $m_0, \dots, m_{k-1}$ olan başka kod kelimesi yoktur.
:::

::: proof
$\rho = x^r m \bmod g$ olsun (@thm:pring-division). O zaman $g$, derecesi $n$'den küçük olan $x^r m - \rho$'yu böler, dolayısıyla $c$ bir kod kelimesidir. $\rho$ polinomu 0'dır ya da derecesi $r$'den küçüktür. Demek ki $r, \dots, n - 1$ konumlarında ileti vardır. Son $k$ harfi aynı olan iki kod kelimesinin farkının derecesi $r$'den küçüktür ya da bu fark 0'dır. $g$ onu böldüğü için fark 0'dır.
:::

::: lean prop:cycc-encoding
:::

::: example ex:cycc-encode (Dört bitlik bir ileti)
$g = 1 + x + x^3$ ve ileti $1011$ olsun, yani $m = 1 + x^2 + x^3$. $g$ modülünde $x^3 = 1 + x$, $x^5 = 1 + x + x^2$ ve $x^6 = 1 + x^2$'dir. Demek ki $x^3 m = x^3 + x^5 + x^6$'nın kalanı 1'dir ve kod kelimesi $1001011$'dir.
:::

## Yazmaç

Kalanı, iletiyi de okuyan bir [[linear-feedback-shift-register|doğrusal geri beslemeli kaydırma yazmacı]] hesaplar. Durumu, derecesi $r$'den küçük bir $s$ polinomudur.

::: algorithm alg:cycc-encode (Kaydırma yazmacıyla kodlama)
1. girdi: $x^n - 1$'i bölen, derecesi $r \ge 1$ olan monik bir $g$ ve $k = n - r$ olmak üzere $m_0, \dots, m_{k-1}$ iletisi
2. $j = 0, \dots, r - 1$ için $s_j \leftarrow 0$
3. $i = k - 1, \dots, 0$ için:
4. | $t \leftarrow m_i + s_{r-1}$
5. | $j = r - 1, \dots, 1$ için $s_j \leftarrow s_{j-1} - t g_j$ ve $s_0 \leftarrow - t g_0$
6. $(-s_0, \dots, -s_{r-1}, m_0, \dots, m_{k-1})$ kod kelimesini döndürün
:::

$i$ adımından sonra durum, $x^r (m_i + m_{i+1} x + \dots + m_{k-1} x^{k-1-i})$'nin $g$ modülündeki kalanıdır. Bir sonraki adım $P$ toplamının yerine $xP + m_i$'yi koyar. $x^r P \equiv s$ ile, $g$ modülünde
$$ x^r (xP + m_i) \equiv x s + m_i x^r = s_0 x + \dots + s_{r-2} x^{r-1} + (s_{r-1} + m_i) x^r , $$
ve $x^r \equiv - (g_0 + \dots + g_{r-1} x^{r-1})$ olur. Bu, 4. ve 5. satırların kuralıdır, dolayısıyla algoritma doğrudur.

`examples/D5/cyclic` içindeki `Encode` fonksiyonu aynı işi yapar. $q = 2$ için devrede $r$ hücre ve en çok $r$ XOR kapısı vardır ve devre her ileti biti için bir adım atar (@fig:cycc-encoder). Girdi 0 olduğunda bu, A5'teki yazmaçtır (@def:ffld-lfsr).

::: figure fig:cycc-encoder {fig=d5-cycc-encoder width=0.95}
$g = 1 + x + x^3$ için yazmaç (solda) ve @ex:cycc-encode örneğindeki $1011$ iletisi için durumları (sağda). Bitler $m_3$'ten $m_0$'a doğru girer. Son durum $100$, denetim bitlerini verir.
:::

## Sendrom bir kalandır

$1 \le r = \deg g$ olsun. @thm:cycc-generator gereğince $y \bmod g = 0$ olan $y$ kelimeleri kod kelimeleridir. $y \mapsto y \bmod g$ dönüşümü doğrusaldır ve derecesi $r$'den küçük polinomların üzerine örtendir. Koordinatlarla bu, $H$'nin $i$. sütununda $x^i \bmod g$'nin katsayıları bulunmak üzere $y \mapsto H y^{\mathsf T}$ dönüşümüdür. İlk $r$ sütun birim matrisi oluşturur, dolayısıyla $H$ bir parite denetim matrisidir ve $y \bmod g$, $y$'nin [[syndrome|sendromudur]] (@def:lcod-syndrome).

Demek ki alıcı da sendromu bir bölmeyle bulur. $g = 1 + x + x^3$ için $H$ matrisi @eq:cycc-seven-h içindeki matristir.

## Hata patlamaları

Diskteki bir çizik, birbirine yakın harfleri değiştirir.

::: definition def:cycc-burst (Hata patlaması)
$e \ne 0$, uzunluğu $n$ olan ve konumları bir çember üzerinde duran bir kelime olsun. $e$'nin bir **hata patlaması** (burst of errors) olarak uzunluğu, $n$ modülünde okunan ardışık $b$ konumdan oluşan bir $i, i + 1, \dots, i + b - 1$ dizisinin $e$'nin sıfırdan farklı bütün harflerini içerdiği en küçük $b$'dir.
:::

::: lean def:cycc-burst
:::

Konumlar $n - 1$'den 0'a geçtiğinde buna devirli hata patlaması da deriz (@fig:cycc-burst).

::: figure fig:cycc-burst {fig=d5-cycc-burst width=0.6}
Uzunluğu 15 olan ve 13, 14 ve 2 konumlarında sıfırdan farklı harfleri bulunan bir kelime. Bu, 13, 14, 0, 1, 2 konumlarında uzunluğu 5 olan bir patlamadır. $g = 1 + x + x^4$ olan ikili kod, uzunluğu en çok 4 olan her patlamayı saptar.
:::

::: proposition prop:cycc-burst (Devirli kodlar patlamaları saptar) {lean="none: needs the cyclic shifts that move a burst to the front together with the degree of the generator polynomial; the proof is long"}
$C$ devirli bir $[n, k]_q$ kodu olsun. Sıfırdan farklı hiçbir kod kelimesi, uzunluğu en çok $n - k$ olan bir patlama değildir. Demek ki $C$, uzunluğu en çok $n - k$ olan her hata patlamasını saptar. $1 \le k < n$ ise bir kod kelimesi, uzunluğu $n - k + 1$ olan bir patlamadır.
:::

::: proof
$e$, $i$ konumunda başlayan ve uzunluğu $b \le n - k$ olan bir patlama olsun. $R_n$'de, derecesi en çok $b - 1$ olan bir $f \ne 0$ polinomu için $e = x^i f(x)$'tir. $x$'in sınıfı tersinirdir, çünkü $x \cdot x^{n-1} = 1$'dir. $e \in C$ ise $f = x^{-i} e \in C$ olur ve @thm:cycc-generator gereğince $g$, $f$'yi böler. Ama $\deg f \le n - k - 1 < \deg g$ ve $f \ne 0$'dır. Bu bir çelişkidir. Demek ki $e \notin C$.

$c \in C$ gönderilirse alınan $c + e$ kelimesi o zaman $C$'de değildir ve alıcı hatayı görür.

$1 \le k < n$ için $g$ kelimesinin sıfırdan farklı bütün harfleri $0, \dots, n - k$ konumlarındadır. Demek ki bir patlama olarak uzunluğu en çok $n - k + 1$'dir ve ilk iddia gereğince tam olarak budur.
:::

Daha uzun bir patlama ne sıklıkta gözden kaçar? $r = n - k \ge 1$ ve $k \ge 1$ olsun. Ardışık $r + 1$ konumu sabitleyin ve yalnızca orada sıfırdan farklı harfleri olan, iki uçta da sıfırdan farklı harf bulunan kelimelere bakın. Bunlardan $(q - 1)^2 q^{r-1}$ tane vardır. Aralarındaki kod kelimeleri, $g$'nin bir kaydırılmışının sıfırdan farklı $q - 1$ katıdır. Demek ki gözden kaçanların kesri $1/((q - 1) q^{r-1})$'dir. $q = 2$ ve $r = 32$ için bu $2^{-31}$'dir.

## Devirli artıklık denetimleri

Ağlar, diskler ve dosya biçimleri bir bloğa, derecesi $r$ olan sabit bir $g$ ile bölmenin kalanı olarak hesaplanan $r$ denetim biti ekler. Buna devirli artıklık denetimi ya da CRC (cyclic redundancy check) denir. $x$'in $g$ modülündeki mertebesi $n$ ise, $L \le n$ harfli doğru bloklar, uzunluğu $n$ olan devirli bir kodun $n - L$ konumda kısaltılmış hâlini oluşturur (@def:hgol-shortened). $g(0) \ne 0$ olduğunda ve her $L$ için, $f \ne 0$ ve $\deg f < r$ ise $g$, $x^i f$'yi bölmez. Demek ki uzunluğu en çok $r$ olan ve bloğun sonundan başına geçmeyen her patlama saptanır.

::: example ex:cycc-crc (32 bitlik bir denetim)
Ağ üzerindeki diskler için iSCSI protokolü, derecesi 32 ve katsayıları, en yüksek kuvvet başta olmak üzere, 16 tabanında $\texttt{11EDC6F41}$ olan bir $g$ kullanır. `TestCRC` testi, $x + 1$'in $g$'yi böldüğünü ve $x$'in $g$ modülündeki mertebesinin $2^{31} - 1$ olduğunu gösterir. Demek ki tek sayıda hata her zaman saptanır. En çok $2^{31} - 1$ bitlik bir blokta iki hata saptanır, çünkü $g$, $x^i + x^j$'yi bölmez.
:::

Uygulamada yazmaç çoğu zaman 0'dan farklı bir değerle başlar ve denetim bitleri terslenir. Sabit bir uzunluk için bu, bütün kod kelimelerine sabit bir kelime ekler, dolayısıyla aynı hatalar saptanır.

::: check chk:cycc-encoding
1. $0001$ iletisini $g = 1 + x + x^3$ ile kodlayın.
2. $g = 1 + x + x^3$ iken $1111011$ kelimesi ulaşıyor. Sendromunu ve onu açıklayan bir bitlik hatayı bulun.
3. Uzunluğu 7 olan $e$ kelimesinin sıfırdan farklı harfleri yalnızca 0 ve 3 konumlarındadır. Bir patlama olarak uzunluğu kaçtır?
:::

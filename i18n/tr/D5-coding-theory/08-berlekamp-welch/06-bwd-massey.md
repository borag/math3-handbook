---
title: "Berlekamp-Massey algoritması"
source: content/D5-coding-theory/08-berlekamp-welch/06-bwd-massey.md
source_hash: "961c543a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:bwd-recurrence denklemleri, sendromları üreten bir [[linear-feedback-shift-register|kaydırma yazmacını]] betimler. Bu kısım, herhangi bir sonlu dizi için en kısa bir yazmaç bulur.

## Doğrusal karmaşıklık

$F$ bir cisim ve $s_0, \dots, s_{M-1} \in F$ olsun. $L \ge 0$ ve $C(x) = 1 + c_1 x + \dots + c_L x^L$, $F$ üzerinde bir polinom olsun. Aşağıdaki koşul sağlanıyorsa, uzunluğu $L$ ve bağlantı polinomu $C$ olan yazmaç diziyi üretir deriz:
$$ s_j + c_1 s_{j-1} + \dots + c_L s_{j-L} = 0 \qquad (L \le j < M) . $$ {#eq:bwd-register}
İlk $L$ terim başlangıç durumudur ve serbesttir. $c_L$ sayısı 0 olabilir, dolayısıyla $C$'nin derecesi $L$'den küçük olabilir.

::: definition def:bwd-linear-complexity (Doğrusal karmaşıklık)
Sonlu bir $s_0, \dots, s_{M-1}$ dizisinin **doğrusal karmaşıklık** (linear complexity) değeri, diziyi uzunluğu $L$ olan bir yazmacın ürettiği en küçük $L \ge 0$'dır.
:::

::: lean def:bwd-linear-complexity
:::

Demek ki $0 \le L \le M$'dir. Yalnızca bütün terimleri 0 olan bir dizi için $L = 0$'dır. $0, 0, 0, 1$ dizisi için $L = 4$'tür: $L \le 3$ için $j = 3$ denklemi $1 = 0$ derdi.

Geri besleme polinomu $m$. dereceden $f$ olan bir yazmacın @eq:ffc-recurrence indirgeme bağıntısı, $c_l = f_{m-l}$ ile bu biçimdedir. Demek ki $C(x) = x^m f(1/x)$, katsayıları ters sırada yazılmış polinomdur. $f = x^4 + x + 1$ için bu, $C = 1 + x^3 + x^4$'tür (@fig:bwd-lfsr).

::: figure fig:bwd-lfsr {fig=d5-bwd-lfsr width=0.9}
$x^4 + x + 1$'in $100010011010111 \dots$ dizisi için en kısa yazmaç. Burada $L = 4$ ve $C = 1 + x^3 + x^4$'tür: her terim, kendisinden 3 ve 4 yer önceki terimlerin toplamıdır.
:::

Periyodik bir dizi için Kısım 5.5, indirgeme bağıntısını bütün $j$ tam sayılarında ister. Aşağıdaki ispat iki kavramı birbirine bağlar.

::: proof
(Blahut teoremi, @prop:ffc-blahut.) $v \in F^n$'nin sıfırdan farklı harfleri $v_{i_1}, \dots, v_{i_w}$ olsun ve $X_l = \alpha^{i_l}$ olsun. Bütün $j$ tam sayıları için dönüşüm $V_j = \sum_l v_{i_l} X_l^j$'dir. Herhangi bir $C(x) = 1 + c_1 x + \dots + c_L x^L$ için
$$ V_j + c_1 V_{j-1} + \dots + c_L V_{j-L} = \sum_{l=1}^{w} v_{i_l} \, C(X_l^{-1}) \, X_l^j . $$ {#eq:bwd-blahut}
$C = \prod_l (1 - X_l x)$ için sağ taraf her $j$ için 0'dır, dolayısıyla karmaşıklık en çok $w$'dir. Tersine, sol taraf $j$'nin ardışık $w$ değeri için 0 olsun. Bu $j$'ler için $X_l^j$'lerin matrisi, bir Vandermonde matrisi ile tersinir bir köşegen matrisin çarpımıdır. Demek ki her $l$ için $v_{i_l} C(X_l^{-1}) = 0$'dır ve $C$'nin birbirinden farklı $w$ sıfırı, $X_l^{-1}$'ler vardır. $C \ne 0$ olduğu için $L \ge w$ elde ederiz.
:::

İkinci yarı yalnızca ardışık $w$ denklem gerektirir. Demek ki $V$'nin ardışık $M \ge 2w$ teriminin doğrusal karmaşıklığı da $w$'dir: $L < w$ için @eq:bwd-register ardışık $M - L > w$ denklem verir.

## Karmaşıklık nasıl büyür

::: proposition prop:bwd-massey-length (Bozulan bir yazmaç) {lean="none: the module has no theory of the linear complexity of a finite sequence; the proof with two registers is long"}
Uzunluğu $L$ olan bir yazmacın $s_0, \dots, s_{M-1}$'i ürettiğini, ama $s_0, \dots, s_M$'yi üretmediğini varsayın. O zaman $s_0, \dots, s_M$'yi üreten her yazmacın uzunluğu en az $M + 1 - L$'dir.
:::

::: proof
Birinci yazmaç $j = M$'de bozulur, dolayısıyla $L \le M$'dir. $C$ onun polinomu olsun. Uzunluğu $L' \le M - L$ ve katsayıları $c'_l$ olan bir yazmacın $s_0, \dots, s_M$'yi ürettiğini varsayın. İkinci yazmacı $j = M$'de, birinciyi $j = M - l \ge L$'de ve ikinciyi yeniden $j = M - m \ge L'$'de kullanırız:
$$ s_M = -\sum_{l=1}^{L'} c'_l s_{M-l} = \sum_{l=1}^{L'} \sum_{m=1}^{L} c'_l c_m s_{M-l-m} = -\sum_{m=1}^{L} c_m s_{M-m} . $$
Demek ki birinci yazmaç $M$'de bozulmaz; bu bir çelişkidir.
:::

::: proposition prop:bwd-lc-determined (Teklik) {lean="none: rests on prop:bwd-massey-length"}
1. $s_0, \dots, s_{M-1}$'in doğrusal karmaşıklığı $L$ ve $2L \le M$ olsun. O zaman diziyi, uzunluğu $L$ olan yalnızca bir yazmaç üretir.
2. Uzunluğu aynı olan iki dizinin doğrusal karmaşıklığı en çok $L$ ise ve ilk $2L$ terimleri uyuşuyorsa diziler eşittir.
:::

::: proof
1\. madde için, $C \ne C'$'nün ikisinin de uzunluğu $L$ olan yazmaçlara ait olduğunu varsayın. Denklemlerini birbirinden çıkarın. $l$, $c_l \ne c'_l$ olan en küçük indisse $c_l - c'_l$'ye bölebiliriz. Bu, $s_0, \dots, s_{M-1-l}$'yi üreten, uzunluğu $L - l < L$ olan bir yazmaç verir. Bu yazmaç bütün diziyi üretmez, dolayısıyla ilk kez bir $M' \ge M - l$ indisinde bozulur. @prop:bwd-massey-length gereğince $L \ge M' + 1 - (L - l) \ge M + 1 - L$'dir. Demek ki $2L > M$'dir; bu bir çelişkidir.

2\. madde için, $u$ ve $v$ dizilerinin ilk kez $M \ge 2L$ indisinde farklı olduğunu varsayın. Uzunluğu $L$ olan bir yazmaç $u$'yu üretir. Bu yazmaç $v_0, \dots, v_{M-1}$'i üretir, ama $v_M$'de bozulur. Demek ki $v$'nin karmaşıklığı en az $M + 1 - L > L$'dir; bu bir çelişkidir.
:::

$2L > M$ için birden çok yazmaç vardır. $\mathbb{F}_2$ üzerindeki $1, 1, 0$ dizisi için $L = 2$'dir. Hem $C = 1$ hem $C = 1 + x + x^2$ işler.

## Algoritma

Terimleri birer birer okuyan ve yazmacı bozulduğunda onaran algoritmaya **Berlekamp-Massey algoritması** (Berlekamp-Massey algorithm) denir. 4. satırdaki $d$ sayısı bozulmayı ölçer ve ona uyuşmazlık deriz.

::: algorithm alg:bwd-massey (Berlekamp ve Massey)
1. girdi: $s_0, \dots, s_{M-1}$
2. $C \leftarrow 1$, $L \leftarrow 0$, $B \leftarrow 1$, $b \leftarrow 1$, $m \leftarrow 1$
3. $j = 0, \dots, M - 1$ için:
4. | $d \leftarrow s_j + c_1 s_{j-1} + \dots + c_L s_{j-L}$
5. | $d = 0$ ise: $m \leftarrow m + 1$
6. | değilse ve $2L > j$ ise: $C \leftarrow C - (d/b) x^m B$ ve $m \leftarrow m + 1$
7. | değilse: $(C, B) \leftarrow (C - (d/b) x^m B, \, C)$, $L \leftarrow j + 1 - L$, $b \leftarrow d$, $m \leftarrow 1$
8. $L$ ve $C$ çıktısını verin
:::

::: theorem thm:bwd-massey (Berlekamp ve Massey) {lean="none: rests on prop:bwd-massey-length"}
1. @alg:bwd-massey algoritmasının her $j$ adımından sonra, uzunluğu $L$ ve polinomu $C$ olan yazmaç, $s_0, \dots, s_j$ için en kısa bir yazmaçtır.
2. $s$, $w \le t$ hatalı bir kelimenin $S_1, \dots, S_{2t}$ sendromlarının dizisiyse, çıktı $L = w$ ve $C = \Lambda$'dır.
:::

::: proof
Bütün terimler 0 olduğu sürece $C = 1$ ve $L = 0$ doğrudur. $s_j$, sıfırdan farklı ilk terim olsun. O zaman $d = s_j$, $m = j + 1$'dir ve 7. satır $L = j + 1$ ve $C = 1 - s_j x^{j+1}$ verir. Bu yazmacın sağlaması gereken bir denklem yoktur. Uzunluğu 0 olan yazmaç $j$'de bozulduğu için, @prop:bwd-massey-length gereğince en kısadır.

Şimdi daha sonraki bir $j$ adımını ele alın ve $C$, $L$ bu adımdan önce doğru olsun. $j' < j$, $L$'nin son değiştiği adım olsun. O zaman $B$, o adımdan önceki polinomdur. $s_0, \dots, s_{j'-1}$'i üreten ve $j'$'de $b$ uyuşmazlığıyla bozulan, uzunluğu bir $L_B$ olan bir yazmaca aittir. Ayrıca $L = j' + 1 - L_B$ ve $m = j - j'$'dür. $d = 0$ ise yazmaç $s_j$'yi de üretir ve en kısa olarak kalır. $d \ne 0$ olsun. Yeni polinom $C - (d/b) x^{j-j'} B$'dir. Onu $\max(L, \, j - j' + L_B) = \max(L, \, j + 1 - L)$ uzunluğuyla kullanırız. Bir $i$ indisindeki @eq:bwd-register toplamı, $C$'nin $i$'deki toplamından $B$'nin $i - (j - j')$'deki toplamının $d/b$ katının çıkarılmasıdır. $i < j$ için ikisi de 0'dır. $i = j$ için bunlar $d$ ve $(d/b) \cdot b$'dir ve farkları 0'dır. Demek ki yeni yazmaç $s_0, \dots, s_j$'yi üretir. @prop:bwd-massey-length gereğince ve $L$ önceki karmaşıklık olduğu için, daha kısa hiçbir yazmaç üretmez. $2L > j$ için maksimum $L$'dir ve 6. satır doğrudur. $2L \le j$ için maksimum $j + 1 - L > L$'dir. O zaman 7. satır eski $C$, $L$, $d$ ve $j$'yi yeni $B$, $L_B$, $b$ ve $j'$ olarak saklar.

2\. madde için: sendromlar, $e$'nin dönüşümünün $V_1, \dots, V_{2t}$ değerleridir ve $2t \ge 2w$'dir. @eq:bwd-blahut eşitliğinden sonraki açıklama gereğince doğrusal karmaşıklıkları $w$'dir. @eq:bwd-recurrence gereğince onları, uzunluğu $w$ ve polinomu $\Lambda$ olan yazmaç üretir. @prop:bwd-lc-determined gereğince böyle başka bir yazmaç yoktur.
:::

$j$ adımı en çok $2L + 2 \le 2j + 2$ çarpım ve bir ters alma gerektirir. Demek ki algoritma $O(M^2)$ işlem, sendromlar için $O(t^2)$ işlem alır.

::: example ex:bwd-massey (Süregelen örnek)
$\mathbb{F}_7$ üzerinde $1, 1, 2, 2$ için adımlar şunlardır:

| $j$ | $s_j$ | $d$ | $L$ | $C$ |
| --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 1 | $1 + 6x$ |
| 1 | 1 | 0 | 1 | $1 + 6x$ |
| 2 | 2 | 1 | 2 | $1 + 6x + 6x^2$ |
| 3 | 2 | 6 | 2 | $1 + 5x^2$ |

Son satır $L = 2$ ve $C = \Lambda$'dır.
:::

Karmaşıklık $j$ adımında değiştiğinde yeni değer $j + 1 - L$'dir. Demek ki eski ve yeni değerin ortalaması $(j + 1)/2$'dir ve $L$'nin grafiği $M/2$ doğrusunun çevresinde bir merdivendir (@fig:bwd-massey). @exr:bwd-count alıştırmasında, verilmiş bir $L$ için dizileri sayarsınız.

::: figure fig:bwd-massey {fig=d5-bwd-massey width=0.95}
$M = 1, \dots, 30$ için, $\pi - 3$'ün iki tabanındaki ilk $M$ basamağının $L$ doğrusal karmaşıklığı. Kesikli çizgi $M/2$'dir.
:::

Çözücü, sıfırları aramadan ve Forney formülü olmadan da bitebilir. $\Lambda$ polinomlu indirgeme bağıntısı, $S_1, \dots, S_{2t}$'yi bütün $e(\alpha^j)$ değerlerine sürdürür. Sonra ters dönüşüm (@thm:ffc-fourier-inverse) $e$'yi verir (@exr:bwd-transform).

## Dört çözücünün karşılaştırılması

`TestDecoders`, $\operatorname{RS}_{256}[255, 223]$'ün 1000 rastgele kod kelimesini, her birinde 16 rastgele hatayla gönderir. Dört çözücü de her seferinde gönderilen kelimeyi döndürür. @fig:bwd-counts yapılan işi sayar.

::: figure fig:bwd-counts {fig=d5-bwd-counts width=0.9}
$q = 16, 32, \dots, 256$ ve $n = q - 1$ için, $\operatorname{RS}_q[n, n - 2t]$'nin $t = q/16$ hatalı bir kelimesi için $\mathbb{F}_q$'da yapılan çarpma ve ters alma sayısı. Üstteki çizgi Berlekamp-Welch çözücüsüdür. Ortadaki çizgi, sendromlu çözücünün tamamıdır; bunun üç biçimi arasındaki fark $\%6$'dan azdır. Alttaki çizgiler yalnızca yer polinomunun aranmasını sayar.
:::

$n = 255$ için Berlekamp-Welch çözücüsü yaklaşık $5.75$ milyon işlem alır. Sendromlu bir çözücü, çoğu sendromlar için olmak üzere, yaklaşık $23\,000$ işlem alır. Yer polinomu matrisle 1768, Öklid algoritmasıyla 1104 ve kaydırma yazmacıyla 577 işlem gerektirir. 16 hata varken ilk matris zaten tersinirdir; bu, @alg:bwd-pgz için en iyi durumdur. Bunlar, her uzunlukta bir kelime için bir programın sayımlarıdır.

::: check chk:bwd-massey
1. $\mathbb{F}_2$ üzerinde $1, 1, 1, 1$'in ve $1, 0, 0, 0$'ın doğrusal karmaşıklığını, en kısa bir yazmaçla birlikte bulun.
2. 20 terimli bir dizi için $L = 7$'dir ve bir sonraki terim yazmacı bozar. Yeni karmaşıklık nedir?
3. $w \le t$ olsun. $C = \Lambda$ olduğunun kesinleşmesi için algoritmaya kaç sendrom gerekir?
:::

---
title: "Hamming kodları"
source: content/D5-coding-theory/03-hamming-golay/02-hgol-hamming.md
source_hash: "9a249d7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[7, 4]$ kodunun denetim matrisinin sütunları, $\mathbb{F}_2^3$'ün sıfırdan farklı bütün vektörleridir. Bu düşünceyi herhangi bir sonlu cisme genişletiyoruz. Hiçbir sütun sıfır değilse ve hiçbir sütun bir başkasının katı değilse, bir kod için $d \ge 3$ olur (@thm:lcod-columns). Demek ki birbirinin katı olan vektörlerin her kümesinden bir vektör alabiliriz.

## Her doğru için bir sütun

$\mathbb{F}_q^r$'nin sıfırdan farklı iki vektöründen biri ötekinin katıysa bu vektörlere orantılı deyin. Bu, sıfırdan farklı $q^r - 1$ vektörü, her birinde $q - 1$ vektör olan sınıflara ayırır. Bir sınıf, 0'dan geçen bir doğrunun 0 noktası çıkarılmış hâlidir. Demek ki $(q^r - 1)/(q - 1)$ sınıf vardır.

::: definition def:hgol-hamming (Hamming kodu)
$r \ge 2$ olsun. $H$, sütunları $\mathbb{F}_q^r$'nin sıfırdan farklı orantılı vektörlerinin her sınıfından alınmış birer vektör olan bir $r \times n$ matris olsun; burada $n = (q^r - 1)/(q - 1)$'dir. $\{ x \in \mathbb{F}_q^n : H x^{\mathsf T} = 0 \}$ koduna, $\mathbb{F}_q$ üzerinde fazlalığı $r$ olan $\operatorname{Ham}(r, q)$ **Hamming kodu** (Hamming code) denir.
:::

::: lean def:hgol-hamming
:::

Tanım bir seçim bırakır: sütunların sırası ve her sınıftaki vektör. Başka bir seçim, konumların sırasını değiştirir ve onları sıfırdan farklı skalerlerle çarpar, dolayısıyla denk bir kod verir (@def:lcod-equivalent). $r = 1$ için matris $n = 1$ ile $[\, a \,]$, kod da $\{0\}$ olurdu. Bu durumu dışarıda bırakıyoruz.

::: theorem thm:hgol-hamming-perfect (Hamming kodları mükemmeldir) {lean="none: the dimension, the distance and the ball count of a check matrix with one column for each projective point; the proof is long"}
$r \ge 2$ ve $n = (q^r - 1)/(q - 1)$ olsun. $\operatorname{Ham}(r, q)$ kodu bir $[n, n - r, 3]_q$ kodudur ve 1 yarıçapıyla mükemmeldir.
:::

::: proof
*Boyut.* $H$'nin sütunları, $\mathbb{F}_q^r$'nin her birim vektörünün bir katını içerir; dolayısıyla $H$'nin rankı $r$'dir ve kodun boyutu $n - r$'dir. Burada $n - r \ge 1$'dir, çünkü $r \ge 2$ için $n = 1 + q + \dots + q^{r-1} \ge r + 1$ olur.

*Uzaklık.* Hiçbir sütun sıfır değildir ve hiçbir sütun bir başkasının katı değildir, dolayısıyla @thm:lcod-columns gereğince $d \ge 3$. İki $h_1$ ve $h_2$ sütunu alın. $h_1$ ile $h_2$ bağımsız olduğu için $h_1 + h_2$ vektörü sıfır değildir ve ne $h_1$'in ne de $h_2$'nin katıdır. Demek ki üçüncü bir sütunun $a h_j$ katıdır. $h_1$, $h_2$, $h_j$ sütunları bağımlıdır ve $d = 3$'tür.

*Mükemmellik.* 1 yarıçaplı bir yuvarda $1 + n(q - 1) = 1 + (q^r - 1) = q^r$ kelime vardır. Kodun $q^{n-r}$ kelimesi vardır ve $q^{n-r} \cdot q^r = q^n$'dir. Bu, $t = 1$ ile @eq:hgol-perfect-count eşitliğidir.
:::

| $r$ | $q = 2$ | $q = 3$ | $q = 4$ | $q = 5$ |
| --- | --- | --- | --- | --- |
| 2 | $[3, 1]$ | $[4, 2]$ | $[5, 3]$ | $[6, 4]$ |
| 3 | $[7, 4]$ | $[13, 10]$ | $[21, 18]$ | $[31, 28]$ |
| 4 | $[15, 11]$ | $[40, 36]$ | $[85, 81]$ | $[156, 152]$ |

Bu kodların hepsinde $d = 3$'tür. $r$ büyüdükçe $1 - r/n$ oranı 1'e yakınsar, ama kod yalnızca bir hatayı düzeltir. $\operatorname{Ham}(2, 2)$ kodu, uzunluğu 3 olan tekrar kodudur, dolayısıyla aynı zamanda bir aşikâr mükemmel koddur. $\operatorname{Ham}(2, 3)$ kodu, @eq:lcod-tetracode-check ile verilen denetim matrisi gereğince, @ex:lcod-first örneğindeki tetrakoddur.

## Ağırlığı 3 olan kelimeler

$q = 2$ için ağırlığı 3 olan bir kelime, toplamı 0 olan üç sütunluk bir kümedir. Herhangi iki sütunun toplamı üçüncü bir sütundur. Demek ki her konum ikilisi, ağırlığı 3 olan tek bir kelimede bulunur. $n(n-1)/2$ ikili vardır ve her kelimede bunların 3'ü bulunur, dolayısıyla $\operatorname{Ham}(r, 2)$ kodunun ağırlığı 3 olan $n(n - 1)/6$ kelimesi vardır. $n = 7$ için bu sayı 7'dir (@fig:hgol-lines).

::: figure fig:hgol-lines {fig=d5-hgol-lines width=0.62}
$\mathbb{F}_2^3$'ün sıfırdan farklı yedi vektörü ve toplamı sıfır olan yedi üçlü; altı doğru parçası ve bir çember olarak çizilmiştir. Her üçlü, $[7, 4]$ kodunun ağırlığı 3 olan bir kelimesindeki 1'lerin konumlarını verir.
:::

## Tablosuz çözme

Yan küme liderleri tablosunun (@alg:lcod-syndrome-table) $q^r$ elemanı vardır. Bir Hamming kodu için onu saklamamız gerekmez.

::: proposition prop:hgol-hamming-decode (Bir Hamming kodunu çözmek)
$H$, sütunları $h_1, \dots, h_n$ olan, $\operatorname{Ham}(r, q)$ kodunun denetim matrisi olsun. $y \in \mathbb{F}_q^n$'nin sendromu $s = H y^{\mathsf T}$ olsun.

1. $s = 0$ ise $y$ bir kod kelimesidir.
2. $s \ne 0$ ise $a \ne 0$ ve $s = a h_j$ olan tek bir $j$ konumu ve tek bir $a \in \mathbb{F}_q$ vardır. $y - a e_j$ kelimesi, $y$'ye uzaklığı en çok 1 olan bir kod kelimesidir ve böyle başka bir kod kelimesi yoktur.
:::

::: proof
1\. madde kodun tanımıdır. $s \ne 0$ olsun. $s$ vektörü tek bir sınıftadır ve bu sınıfta tek bir $h_j$ sütunu vardır. Demek ki $a \ne 0$ ile $s = a h_j$ olur ve $h_j \ne 0$ olduğu için başka bir $a$ yoktur. $y - a e_j$ kelimesinin sendromu $s - a h_j = 0$'dır, dolayısıyla bu kelime 1 uzaklığında bir kod kelimesidir. $y$'ye uzaklığı en çok 1 olan iki kod kelimesinin birbirine uzaklığı en çok 2 olurdu, oysa $d = 3$'tür.
:::

::: lean prop:hgol-hamming-decode
:::

Geriye $j$'yi $s$'den arama yapmadan bulmak kalır. Sıfırdan farklı son elemanı 1 olan sütunları seçeriz ve onları, en düşük basamak üstte olmak üzere, $q$ tabanında gösterdikleri sayıya göre sıralarız. $q = 2$ için bu, A1'in matrisidir. $q = 3$ ve $r = 2$ için sütunlar $10$, $01$, $11$ ve $21$'dir. Algoritma, $0, \dots, q - 1$ harflerinin basamak olduğu $q$ asal sayıları içindir. Başka cisimler için önce elemanları numaralayın.

::: algorithm alg:hgol-hamming (Hamming kodunun çözücüsü)
Girdi: $q$ asal ve $H$'nin sütunları yukarıdaki gibi sıralı olmak üzere bir $y \in \mathbb{F}_q^n$ kelimesi. Çıktı: $d(y, c) \le 1$ olan $c$ kod kelimesi.

1. elemanları yukarıdan aşağıya $s_0, \dots, s_{r-1}$ olan $s = H y^{\mathsf T}$'yi hesaplayın
2. $s = 0$ ise $y$'yi döndürün
3. $m$, $s_m \ne 0$ olan en büyük indis ve $a = s_m$ olsun
4. $a^{-1} s_i$, $\{0, \dots, q - 1\}$ içinde alınmak üzere $v = \sum_{i < m} (a^{-1} s_i) \, q^i$ olsun
5. $j = (q^m - 1)/(q - 1) + v + 1$ olsun
6. $y_j$'den $a$'yı çıkarın ve sonucu döndürün
:::

$h_j = a^{-1} s$ sütununun sıfırdan farklı son elemanı $m$ indisindedir. Sıfırdan farklı son elemanı daha küçük bir $i$ indisinde olan sütunlar önce gelir ve her $i$ için bunlardan $q^i$ tane vardır. Bunlar birlikte $1 + q + \dots + q^{m-1} = (q^m - 1)/(q - 1)$ sütundur. $m$ indisinin üstündeki elemanlar $v$'nin basamaklarıdır, dolayısıyla $m$ değeri aynı olan $v$ sütun $h_j$'den önce gelir. Bu, 5. adımı ispatlar. $q = 2$ için $j = 2^m + v$ verir; bu, $s$'nin ikilik tabanda gösterdiği sayıdır.

```go file=examples/D5/golay/golay.go region=hamming
m := len(s) - 1
for m >= 0 && s[m] == 0 {
    m--
}
if m < 0 {
    return 0, 0 // the syndrome is zero
}
a = s[m] // the column has a 1 here
b := Inverse(a, p)
j = 1
for i, power := 0, 1; i < m; i, power = i+1, power*p {
    j += power + s[i]*b%p*power
}
return j, a
```

Sendrom en çok $rn$ çarpma gerektirir. Sendrom bilindikten sonra bu program parçası hatayı yaklaşık $r$ adımda bulur ve hiçbir tablo saklanmaz.

::: example ex:hgol-ternary-decode (Üçlü bir kelimede bir hata)
Sütunları $10$, $01$, $11$, $21$ olan $\operatorname{Ham}(2, 3)$ kodunu ve $y = 1111$ kelimesini alın. Sendrom $(1 + 0 + 1 + 2, \ 0 + 1 + 1 + 1) = (1, 0)$'dır. Demek ki $m = 0$, $a = 1$, $v = 0$ ve $j = 1$. Sonuç $0111$'dir. $r = 3$ ve $s = 202$ sendromu için $m = 2$ ve $a = 2$ buluruz, dolayısıyla $a^{-1} s = 101$ ve $v = 1$'dir. Konum $j = 4 + 1 + 1 = 6$'dır ve oradaki harf 2 fazladır.
:::

::: pitfall pit:hgol-two-errors (İki hata üç olur)
Bir $c$ kod kelimesinin iki harfi değişsin. Çözücü, $y$'ye uzaklığı en çok 1 olan bir $c'$ kod kelimesi döndürür; $y$'nin $c$'ye uzaklığı ise 2'dir. Demek ki $c' \ne c$ ve $d(c, c') = 3$. Çözücü bir hatayı gidermemiştir. Bir hata eklemiştir.
:::

::: check chk:hgol-hamming
1. $\operatorname{Ham}(2, 7)$ ve $\operatorname{Ham}(5, 2)$ kodlarının parametrelerini ve her biri için 1 yarıçaplı bir yuvardaki kelimelerin sayısını bulun.
2. Uzunluğu 15 olan ikili kodun ağırlığı 3 olan kaç kelimesi vardır?
3. $2010$ kelimesini $\operatorname{Ham}(2, 3)$ kodu ve $10$, $01$, $11$, $21$ sütunlarıyla çözün.
:::

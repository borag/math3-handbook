---
title: Periyotlar
source: content/D12-algorithms/10-strings/05-str-periods.md
source_hash: "4282f770"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Periyotlar ve kenarlıklar

abcabcab gibi bir kelime 3 adımla tekrarlanır. Her harf, üç yer ilerisindeki harfe, o yer kelimenin içinde kaldıkça eşittir. Bu adım kelimenin bir periyodudur.

::: definition def:str-period (Periyot)
$w$, uzunluğu $n$ olan bir kelime olsun ve $p \ge 1$ olsun. $0 \le i < n - p$ koşulunu sağlayan her $i$ için $w_i = w_{i+p}$ ise $p$ sayısına $w$'nin bir **periyot** (period) değeri denir.
:::

::: lean def:str-period
:::

$p \ge n$ olan her sayı bir periyottur, çünkü koşul bu durumda boştur. abcabcab kelimesinin periyotları 3, 6, 8 ve daha büyük her sayıdır. Bir periyot kelimenin uzunluğunu bölmeyebilir: abcabcab, abc'nin bir kuvveti değildir. Periyotlar, öbür taraftan bakılan kenarlıklardır.

::: proposition prop:str-period-border (Periyotlar ve kenarlıklar)
$w$, uzunluğu $n$ olan bir kelime olsun ve $1 \le p \le n$ olsun. $p$ sayısı ancak ve ancak $w[p:]$ kelimesi $w$'nin bir kenarlığıysa, yani $w$'nin $n - p$ uzunluğunda bir kenarlığı varsa $w$'nin bir periyodudur. Buna göre $w$ kelimesinin $n$'ye kadar olan periyotları, $k \in \pi^*(n)$ için $n - k$ sayılarıdır. Burada $\pi$, $w$ kelimesinin önek fonksiyonudur. En küçük periyot $n - \pi(n)$'dir.
:::

::: proof
Her $i < n - p$ için $w_i = w_{i+p}$ koşulu, $w[0:n-p] = w[p:n]$ demektir. Bu kelime $w$'nin bir sonekidir ve ancak ve ancak koşul sağlanıyorsa $w$'nin bir önekidir. $p \ge 1$ olduğu için bu önek özdür. Geri kalanı, $w = w[0:n]$ kelimesinin kenarlık uzunluklarını $\pi^*(n)$ olarak veren @prop:str-border-chain sonucundan çıkar.
:::

::: lean prop:str-period-border
:::

Go dilindeki `Periods` fonksiyonu $\pi(n), \pi(\pi(n)), \dots$ zinciri boyunca iner ve $n - \pi(n) < n - \pi(\pi(n)) < \dots < n$ periyotlarını döndürür. abcabcab için önek fonksiyonu $\pi(8) = 5$, $\pi(5) = 2$ ve $\pi(2) = 0$ verir, bu yüzden periyotlar 3, 6 ve 8'dir. En küçük periyot, kuvvetlerle ilgili bir soruyu da yanıtlar. Bir $w$ kelimesi ancak ve ancak en küçük $r$ periyodu $n$'yi bölüyorsa ve $r < n$ ise $k \ge 2$ olmak üzere bir $u^k$ kuvvetidir (@exr:str-all-periods).

## İki periyot

$w$ kelimesinin $p$ ve $q$ periyotları varsa, $\gcd(p, q)$ periyodu da var mıdır? Uzun kelimelerde vardır, kısa kelimelerde olmayabilir. Uzunluğu 6 olan abaaba kelimesinin 3 ve 5 periyotları vardır ama 1 periyodu yoktur. Sonraki teorem, böyle kelimelerin en büyük uzunluğunun 6 olduğunu gösterir.

::: theorem thm:str-fine-wilf (Fine ve Wilf)
$w$, uzunluğu $n$ olan ve $p$ ile $q$ periyotları olan bir kelime olsun. $n \ge p + q - \gcd(p, q)$ ise $\gcd(p, q)$, $w$ kelimesinin bir periyodudur.
:::

::: lean thm:str-fine-wilf
:::

Bu sonuca **Fine ve Wilf teoremi** (theorem of Fine and Wilf) denir. İspat Öklid algoritmasını izler. $(p, q)$ çiftini $(p - q, q)$ ile, kelimeyi de daha kısa bir kelimeyle değiştirir ve bunu iki periyot eşit olana kadar sürdürür.

::: proof
$p + q$ üzerinden tümevarım kullanırız. $p = q$ ise ispatlanacak bir şey yoktur. Değilse $q < p$ olsun ve $d = \gcd(p, q)$ olsun; Öklid algoritmasının bir adımındaki gibi bu sayı $\gcd(p - q, q)$ sayısına da eşittir.

İlk olarak, $u = w[q:]$ sonekinin $q$ ve $p - q$ periyotları vardır. $q$ periyodu her faktöre geçer. Öbürü için $0 \le i < |u| - (p - q) = n - p$ olsun. O zaman $i + q < i + p < n$ olur ve $w$ kelimesinin iki periyodu $w_{q+i} = w_i = w_{p+i}$ verir. Yani $u_i = u_{i+p-q}$ olur. $u$ kelimesinin uzunluğu $n - q \ge p - d = (p - q) + q - d$ sayısıdır. Tümevarımla $u$ kelimesinin $d$ periyodu vardır.

İkinci olarak, periyodu $w$'ye taşırız. $d$, $p - q > 0$ sayısını böldüğünden $p - q \ge d$ olur, dolayısıyla $|u| = n - q \ge p - d \ge q$ elde edilir. $q$ periyodu sayesinde her $w_j$ harfi, $r = j \bmod q$ olmak üzere $w_{q+r} = u_r$ harfine eşittir, çünkü $q + r < 2q \le n$ olur. Şimdi $j + d < n$ olsun ve $r$ ile $r'$, $j$ ile $j + d$ sayılarının $q$ modülündeki kalanları olsun. O zaman $r' - r$ sayısı $d$ ya da $d - q$ olur. $d$, $q$'yu böldüğü için bu iki durumda da $d$'nin bir katıdır. $r$ ve $r'$ sayılarının ikisi de $q \le |u|$ değerinden küçüktür ve $u$ kelimesinin $d$ periyodu vardır. Böylece $w_j = u_r = u_{r'} = w_{j+d}$ olur.
:::

$p + q - \gcd(p, q)$ sınırı keskindir. @fig:str-fine-wilf içindeki resim bunun nedenini $w$'nin konumları üzerindeki bir çizgeyle gösterir. İki konum da varsa $i$ ile $i + 3$ konumlarını ve $i$ ile $i + 5$ konumlarını birleştirin. Bir kelimenin ancak ve ancak bu çizgenin her bağlantılı parçası üzerinde sabitse 3 ve 5 periyotları vardır. $n = 6$ için iki parça vardır, bu yüzden kelime iki harf kullanabilir. $n = 7$ için çizge bağlantılıdır ve kelime yalnızca bir harf kullanır. @exr:str-fine-wilf-sharp alıştırması $p = q + 1$ için böyle örnekler kurar.

::: figure fig:str-fine-wilf {fig=d12-str-fine-wilf width=0.9}
Bir kelimenin konumları, 3 periyodu için düz yaylarla, 5 periyodu için kesikli yaylarla birleştirilmiş. (a) $n = 6$ için vurgu renginde gösterilen 1 ve 4 konumları kendi başına bir parça oluşturur ve abaaba kelimesinin iki periyodu da vardır. (b) $n = 7$ için 1'den 6'ya giden yay parçaları birleştirir, bu yüzden iki periyot da bütün harflerin eşit olmasını zorunlu kılar.
:::

Teorem, yeterince uzun bir kelimede birbirine uyan iki periyodun tek bir periyottan geldiğini söyler. Çok tekrar içeren kelimeler için temel bir araçtır. Bir metinde $p$'nin aralarında $d < |p|$ uzaklık bulunan iki geçişi, $p$'ye $d$ periyodunu verir. Teoremle birlikte bu, bir örüntünün geçişlerinin birbirine ne kadar sık yığılabileceğini sınırlar (@exr:str-all-periods).

::: check chk:str-periods
1. aabaab ve abaababaab kelimelerinin bütün periyotlarını önek fonksiyonuyla bulun.
2. abaaba kelimesinin 3 ve 5 periyotları olduğunu kontrol edin. Teoremdeki sınırı sağlamaz: hangi sınır ve ne kadar farkla?
3. Uzunluğu 10 olan bir kelimenin 4 ve 6 periyotları vardır. Hangi periyodu olmak zorundadır?
:::

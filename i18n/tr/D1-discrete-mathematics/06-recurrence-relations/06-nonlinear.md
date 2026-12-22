---
title: Doğrusal olmayan indirgeme bağıntıları
source: content/D1-discrete-mathematics/06-recurrence-relations/06-nonlinear.md
source_hash: "42ead142"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Saymada ve algoritmaların incelenmesinde karşımıza çıkan birçok indirgeme bağıntısı sabit katsayılı doğrusal değildir. Bunlar için genel bir yöntem yoktur. Bu kısım sık sık işe yarayan üç fikri gösterir: kural doğrusal olacak biçimde diziyi değiştirmek, indisi değiştirmek ve ilk terimlerden yapılan bir tahmine güvenmemek.

## Dizinin değiştirilmesi

::: example ex:rec-squaring (Kare alma)
$a_0 = 2$ ve $a_{n+1} = a_n^2$ olsun. Terimler $2, 4, 16, 256, 65\,536, \dots$ olur ve her $r^n$ kuvvetinden çok daha hızlı büyürler. $b_n = \log_2 a_n$ olsun. O zaman $b_{n+1} = 2 b_n$ ve $b_0 = 1$ olur, yani $b_n = 2^n$ ve $a_n = 2^{2^n}$ bulunur.
:::

::: example ex:rec-reciprocal (Çarpmaya göre ters)
$a_0 = 1$ ve $a_{n+1} = \frac{a_n}{1 + a_n}$ olsun. Terimler $1, \frac12, \frac13, \frac14, \dots$ olur ve bu bir formül düşündürür. $b_n = 1/a_n$ dönüşümü formülü ispatlar: $b_{n+1} = \frac{1 + a_n}{a_n} = b_n + 1$, yani $b_n = n + 1$ ve $a_n = \frac{1}{n+1}$ olur. Terimler hiçbir zaman sıfır olmaz, çünkü tümevarımla her $a_n$ pozitiftir; bu yüzden $b_n$ tanımlıdır.
:::

Her iki örnekte de terimlerin bir fonksiyonu doğrusal bir kurala uyar. Böyle bir fonksiyonu bulmak deneyim işidir. @exr:rec-squaring-lucas alıştırması, doğru değişikliğin altın oranı kullandığı üçüncü bir örnek verir.

## İndisin değiştirilmesi

Bazı algoritmalar $n$ büyüklüğünde bir problemi, $n/2$ büyüklüğünde iki problemi çözerek ve cevapları birleştirerek çözer. Birleştirerek sıralama bir örnektir: bir listenin her yarısını sıralayın ve sıralı iki yarıyı en çok $n$ adımda birleştirin. $M(n)$, $n$ elemanlı bir liste için adım sayısıysa, $n$ 2'nin bir kuvveti olduğunda şu olur:
$$ M(n) = 2 M(n/2) + n , \qquad M(1) = 0 , $$
ama bu, bu bölümdeki anlamıyla bir indirgeme bağıntısı değildir, çünkü $M(n)$, $M(n - 1)$'e değil $M(n/2)$'ye bağlıdır.

::: example ex:rec-merge (Böl ve yönet)
$n = 2^j$ ve $m_j = M(2^j)$ olsun. O zaman $j$'ye göre doğrusal bir kural olan $m_j = 2 m_{j-1} + 2^j$ ve $m_0 = 0$ elde edilir. $2^j$ fazladan terimi için $s = 2$ olur ve bu, $x - 2$ polinomunun katlılığı 1 olan bir köküdür; bu yüzden @prop:rec-particular önermesi $c j 2^j$ denemeyi söyler. Kural $c j 2^j = 2c(j - 1) 2^{j-1} + 2^j$ ister, yani $c = 1$ olur. O zaman $m_j = (b + j) 2^j$ olur ve $m_0 = 0$ koşulu $b = 0$ verir. Böylece şu olur:
$$ M(n) = n \log_2 n \qquad \text{şu değerler için: } n = 1, 2, 4, 8, \dots $$
:::

Bu tür algoritmaların genel $T(n) = a T(n/b) + f(n)$ kuralı ve onun yalnızca $b$'nin kuvvetleri için değil bütün $n$ için çözümü Bölüm 16'nın konusudur.

## Çok terimli kurallar

Şimdiye kadarki kurallar sabit sayıda adım geriye uzanır. Bazı kurallar ise önceki bütün terimleri kullanır. Bölüm 7'deki Catalan sayıları, çarpımların bir toplamı olan şu kurala uyar:
$$ C_0 = 1 , \qquad C_{n+1} = C_0 C_n + C_1 C_{n-1} + \dots + C_n C_0 , $$
ve ilk terimler $1, 1, 2, 5, 14, 42$ olur. Dizide yapılacak hiçbir değişiklik bu kuralı doğrusal yapmaz, ama bir üreteç fonksiyon onu çözer ve Bölüm 7 $C_n = \frac{1}{n+1} \binom{2n}{n}$ sonucunu bulur. Bölüm 5'teki düzensiz sıralamalar için $D_n = (n - 1)(D_{n-1} + D_{n-2})$ gibi katsayıları $n$'ye bağlı olan indirgeme bağıntıları da başka araçlar gerektirir; Bölüm 7 bu bağıntıyı bir üstel üreteç fonksiyonla ele alır.

## Tahminler

Bir indirgeme bağıntısını tahminle çözmek için ilk terimleri hesaplarız, bir formül tahmin ederiz ve onu tümevarımla ispatlarız. Sıradaki örneğin gösterdiği gibi, ispat adımı isteğe bağlı değildir.

::: pitfall pit:rec-guess
Bir çember üzerine $n$ nokta koyun, bu noktaların herhangi ikisini bir kirişle birleştirin ve noktaları, içeride hiçbir üç kiriş aynı noktadan geçmeyecek biçimde seçin. Kirişler diski kaç bölgeye ayırır? $n = 1, 2, 3, 4, 5$ için sayılar $1, 2, 4, 8, 16$ olur ve $2^{n-1}$ tahmini çekicidir. Ama $n = 6$ için 31 bölge vardır. Doğru sayı $1 + \binom{n}{2} + \binom{n}{4}$ olur ve bu, $2^{n-1}$ ile yalnızca $n \le 5$ için uyuşur. Birkaç terim bir formülü asla ispatlamaz; bir indirgeme bağıntısı ya da her terimi açıklayan bir sayım ispatlar.
:::

::: check chk:rec-nonlinear
1. $a_0 = 2$ olmak üzere $a_{n+1} = a_n^3$ bağıntısını çözün.
2. $b_n = 1/a_n$ dönüşümünü kullanarak $a_0 = 1$ olmak üzere $a_{n+1} = \frac{a_n}{1 + 2a_n}$ bağıntısını çözün.
3. $n$ 2'nin bir kuvveti olmak üzere $M(1) = 0$ ile $M(n) = 2M(n/2) + 1$ bağıntısını çözün.
:::

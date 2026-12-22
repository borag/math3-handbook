---
title: Alıştırmalar
source: content/D1-discrete-mathematics/01-counting/exercises.md
source_hash: "0b763669"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cnt-plates {level=1}
Bir ülke, 3 harf ve ardından 3 basamaktan oluşan plakalar üretiyor. I ve O harflerini kullanmıyor, çünkü 1 ve 0'a benziyorlar.

1. Kaç plaka vardır?
2. İlk basamak 0 olamıyorsa kaç plaka vardır?
3. Kaç plakada üç harf de aynıdır?
:::

::: exercise exr:cnt-passwords {level=1}
Bir parola, a'dan z'ye harfler ve 0'dan 9'a basamaklardan oluşan 36 simge üzerinde bir kelimedir.

1. Uzunluğu 6 olan kaç parola vardır?
2. Bunların kaçı en az bir basamak içerir?
3. Uzunluğu 6, 7 ya da 8 olan kaç parola vardır?
:::

::: exercise exr:cnt-menu {level=1}
Bir lokantada 4 başlangıç, 6 ana yemek ve 3 tatlı var.

1. Bir yemek, başlangıçlı ya da başlangıçsız, tatlılı ya da tatlısız bir ana yemektir. Kaç yemek vardır?
2. Biri ana yemek olan, tam iki çeşitten oluşan kaç yemek vardır?
3. Her adımda hangi kuralı kullandınız?
:::

::: exercise exr:cnt-functions-small {level=1}
1. $[3]$ kümesinden $\{a, b\}$ kümesine giden bütün fonksiyonları uzunluğu 3 olan kelimeler olarak yazın.
2. Bunların kaçı hem $a$ hem $b$ değerini alır?
3. $[2]$ kümesinden $[3]$ kümesine giden fonksiyonlardan kaçı iki farklı değer alır? Bunları @fig:function-arrows içindeki gibi çizin.
:::

::: exercise exr:cnt-bits {level=1}
Uzunluğu 8 olan ikili kelimelerden şunları sayın:

1. 1 ile başlayıp 1 ile bitenler;
2. tek bir 1 içerenler;
3. soldan sağa ve sağdan sola okunuşu aynı olanlar.
:::

::: exercise exr:cnt-divisors {level=2}
$n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}$ olsun. Burada $p_i$ farklı asal sayılar ve $a_i \ge 1$ üslerdir.

1. $n$'nin pozitif bölenlerinin sayısının $d(n) = (a_1 + 1)(a_2 + 1) \cdots (a_k + 1)$ olduğunu gösterin. Kullandığınız birebir eşlemeyi açıkça belirtin.
2. $d(360)$ değerini hesaplayın.
3. $d(n) = 12$ olan en küçük $n$ sayısını bulun.
:::

::: exercise exr:cnt-even-subsets {level=2}
1. @prop:cnt-even-odd önermesini bu kez $n$ üzerinden tümevarımla yeniden ispatlayın.
2. $n \ge 1$ için $[n]$ kümesinin alt kümelerinin tam yarısının eleman toplamının çift olduğunu gösterin. (Boş kümenin toplamı 0'dır.)
:::

::: exercise exr:cnt-distinct-digits-four {level=2}
Dört basamaklı sayılardan (1000'den 9999'a kadar) şunları sayın:

1. dört basamağı da farklı olanlar;
2. dört basamağı da farklı ve çift olanlar;
3. dört basamağı da farklı olan ve basamaklarından biri 7 olanlar.
:::

::: exercise exr:cnt-handshake-parity {level=2}
1. 10 kişiyi yuvarlak bir masanın $0, 1, \dots, 9$ numaralı yerlerine oturtun. Her $i$ kişisi, $i + 1$, $i - 1$ ve $i + 5$ numaralı yerlerdeki kişilerle el sıkışıyor. Yer numaraları 10'a göre alınıyor. Her kişinin tam 3 el sıktığını gösterin.
2. Hangi $n \ge 1$ için $n$ kişi, her biri tam 3 el sıkacak biçimde el sıkışabilir? Cevabınızı ispatlayın.
:::

::: exercise exr:cnt-divisor-sum {level=2}
$\sigma(k)$, $k$'nin pozitif bölenlerinin toplamı olsun. İki yoldan sayarak şu eşitliği gösterin:
$$ \sigma(1) + \sigma(2) + \dots + \sigma(n) = \sum_{j=1}^{n} j \Bigl\lfloor \frac{n}{j} \Bigr\rfloor , $$
ve formülü $n = 6$ için kontrol edin.
:::

::: exercise exr:cnt-committee-pairs {level=2}
9 üyeli bir kulübün, her biri 3 üyeli 12 komitesi var ve her üye ikilisi tek bir komitede birlikte yer alıyor.

1. Her üyenin aynı sayıda, yani $r$ komitede yer aldığını gösterin ve $r$ değerini bulun. (İpucu: bir üye seçin ve o üyenin başka bir üyeyle oluşturduğu ikilileri sayın.)
2. Üye ikililerinin sayısını iki yoldan kontrol edin: bunlardan $9 \cdot 8 / 2 = 36$ tane vardır ve her komite bunlardan 3 tanesini içerir.
:::

::: exercise exr:cnt-sum-k-subsets {level=3}
$s(n, k)$, $[n]$ kümesinin $k$ elemanlı alt kümelerinin sayısı olsun. $x \in S \subseteq [n]$ koşulunu sağlayan $(x, S)$ ikililerini iki yoldan sayarak şu eşitliği ispatlayın:
$$ \sum_{k=0}^{n} k \, s(n, k) = n \, 2^{n-1} $$
:::

::: exercise exr:cnt-onto-two {level=3}
1. $m \ge 1$ için $[m]$ kümesinden $\{a, b\}$ kümesine giden $2^m - 2$ örten fonksiyon olduğunu gösterin.
2. $[m]$ kümesinden $\{a, b, c\}$ kümesine giden fonksiyonlardan kaçı tam iki değer alır?
3. Toplama ilkesini ve madde 1 ile 2'yi kullanarak $[m]$ kümesinden $\{a, b, c\}$ kümesine giden örten fonksiyonların sayısını bulun.
:::

::: exercise exr:cnt-subset-pairs {level=3}
$A \subseteq B \subseteq [n]$ koşulunu sağlayan $(A, B)$ ikililerinin sayısının $3^n$ olduğunu gösterin. (İpucu: her elemana üç etiketten birini verin.) $[n]$ kümesinin alt kümelerinden $A \cap B = \varnothing$ olan kaç $(A, B)$ ikilisi vardır?
:::

::: exercise exr:cnt-brute-force {level=3 compute=true}
@alg:cnt-enumerate-words yöntemiyle $[m]$ kümesinden $[n]$ kümesine giden bütün fonksiyonları listeleyen bir program yazın. Her $m, n \le 6$ için fonksiyonları, $n$ farklı değer alan fonksiyonları ve $m$ farklı değer alan fonksiyonları sayın. Birinci sayıyı @thm:count-functions ile, ikinci sayıyı ise $n = 2$ ve $n = 3$ için @exr:cnt-onto-two cevabınızla karşılaştırın. `examples/D1/enumerate` paketinde, başlangıç için `Functions(m, n)` fonksiyonu vardır.
:::

::: exercise exr:cnt-product-rule-lean {level=3 lean=true}
Mathlib ile Lean'de `Fintype.card α`, sonlu bir `α` tipinin eleman sayısıdır ve `α × β` ikililerin tipidir. `Fintype.card_prod` teoremi `Fintype.card (α × β) = Fintype.card α * Fintype.card β` der.

1. Üç sonlu tip `α`, `β`, `γ` için çarpma ilkesini ifade edin ve `Fintype.card_prod` teoremini iki kez kullanarak ispatlayın.
2. `Fintype.card_fun` teoremi, fonksiyonların `α → β` tipinin `Fintype.card β ^ Fintype.card α` elemanı olduğunu söyler. Bunu kullanarak @thm:count-functions teoremini `Fin m → Fin n` için ifade edin ve `simp` ile ispatlayın.
:::

::: lean exr:cnt-product-rule-lean
:::

::: exercise exr:cnt-permutation-matrices {level=4 source=anand1966}
$a_r(n)$, her satırında ve her sütununda tam $r$ tane 1 bulunan, 0 ve 1'lerden oluşan $n \times n$ tabloların sayısı olsun.

1. $a_1(n) = n!$ olduğunu, yani $[n]$ kümesinin birebir örten fonksiyonlarının sayısı olduğunu gösterin.
2. $a_2(1) = 0$, $a_2(2) = 1$ ve $a_2(3) = 6$ olduğunu gösterin.
3. $a_2(0) = 1$ alarak şu eşitliği ispatlayın:
$$ a_2(n) = \frac{n(n-1)}{2} \bigl( 2 a_2(n-1) + (n-1) a_2(n-2) \bigr) \qquad (n \ge 2) . $$
(İpucu: ilk satırı çıkarın ve bu satırda 1'lerin bulunduğu iki sütunu tek bir sütunda toplayın. Bu yeni sütunun elemanlarına bakın.)
4. $a_2(4)$, $a_2(5)$ ve $a_2(6)$ değerlerini hesaplayın.
:::

## Konuşalım

- $2^3 = 8$ sayısının hem üç elemanlı bir kümenin alt kümelerini hem de uzunluğu 3 olan ikili kelimeleri neden saydığını bir arkadaşınıza açıklayın. @fig:subsets-bits içindeki resmi kullanın.
- Telefon numaraları, posta kodları ya da bir kilidin şifreleri gibi günlük hayattan bir sayım bulun. Hangi kuralı kullandığını ve neyi unuttuğunu tartışın.
- Açılışta kaç kombin olduğu sorulmuştu. Bazı gömlekler bazı pantolonlara uymazsa neyin değişeceğini bir arkadaşınızla tartışın.
- Eşleme yoluyla ispat, hesapla ispattan daha mı iyidir? @sec:double-counting kısmındaki çift ve tek alt kümeleri örnek alarak tartışın.
- @ex:cnt-soccer-ball örneğine bakın ve aynı sayımı bir zar, bir piramit ve her iki ucunda birer altıgen bulunan bir prizma üzerinde deneyin.

---
title: Çözümler
source: content/D1-discrete-mathematics/01-counting/solutions.md
source_hash: "ee1a57e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnt-meaning
1. $k \mapsto k - 36$ dönüşümü, aralıktan $[177]$ kümesi üzerine birebir örten bir fonksiyondur. Bu yüzden $213 - 37 + 1 = 177$ tam sayı vardır.
2. Katlar, $6j \le 500$ koşulunu sağlayan $6j$ sayılarıdır, yani $j \le 83$. Dolayısıyla 83 tane vardır.
3. $[50]$ kümesinden 1'den 99'a kadar olan tek sayılara giden $k \mapsto 2k - 1$ dönüşümü ve onun tersi $m \mapsto (m + 1)/2$.
:::

::: answer chk:cnt-sum
1. Toplama ilkesine göre $5 + 7 + 3 = 15$ yol vardır.
2. Kareleri kenarlarına göre sayın: $16 + 9 + 4 + 1 = 30$.
3. $[60]$ içinde 4'ün 15 katı vardır, bu yüzden $60 - 15 = 45$ tam sayı 4'ün katı değildir.
:::

::: answer chk:cnt-product
1. $26 \cdot 26 \cdot 10^4 = 6\,760\,000$.
2. Her basamak 1, 3, 5, 7, 9 değerlerinden biridir, bu yüzden böyle $5^3 = 125$ tam sayı vardır.
3. $10 \cdot 9 \cdot 8$ sayımı ilk basamağın 0 olmasına izin verir ve böyle kelimeler üç basamaklı tam sayı değildir. İlk basamağın 9 seçeneği vardır (1'den 9'a kadar), ikincinin 9 (ilk basamak dışındaki herhangi bir basamak), üçüncünün 8. Böylece sayı $9 \cdot 9 \cdot 8 = 648$ olur.
:::

::: answer chk:cnt-functions
1. 3 elemanlı kümeden 4 elemanlı kümeye $4^3 = 64$, ters yönde $3^4 = 81$ fonksiyon vardır.
2. Bunlar $\{2, 3, 4, 5\}$ kümesinin alt kümeleridir, yani $2^4 = 16$ tanedir.
3. Ortadaki üç harf serbesttir, bu yüzden $3^3 = 27$ kelime vardır.
:::

::: answer chk:cnt-double
1. Öğrencinin dersin içinde olduğu (öğrenci, ders) ikililerini sayın. Öğrencilere göre $30 \cdot 3 = 90$, derslere göre $18c$ ikili vardır. Bu yüzden $c = 5$ ders vardır.
2. Tümleyen fonksiyonu $S \mapsto [n] \setminus S$ işe yarar. Bu fonksiyon 2 elemanlı bir alt kümeyi $(n-2)$ elemanlı bir alt kümeye götürür ve kendi tersidir.
3. $10 + 5 + 3 + 2 + 2 + 1 + 1 + 1 + 1 + 1 = 27$.
:::

::: answer chk:cnt-handshake
1. 6 kişinin her biri 5 el sıkar, yani $2\lvert H \rvert = 6 \cdot 5 = 30$ ve 15 el sıkışma vardır.
2. Hayır. $1 + 1 + 2 + 2 + 2 + 2 + 1 = 11$ toplamı tek sayıdır ve @eq:cnt-handshake bu toplamın çift sayı olması gerektiğini söyler.
3. Ayrıtın yüzün üzerinde olduğu (yüz, ayrıt) ikililerini sayın. Yüzlere göre $3f$, ayrıtlara göre $2 \cdot 12 = 24$ ikili vardır. Bu yüzden $f = 8$; bu cisim sekizyüzlüdür.
:::

## Alıştırmalar

::: solution exr:cnt-plates
1. Kullanılacak 24 harf vardır, bu yüzden $24^3 \cdot 10^3 = 13\,824\,000$ plaka vardır.
2. $24^3 \cdot 9 \cdot 10 \cdot 10 = 12\,441\,600$.
3. Harf 24 seçenekten biridir ve basamaklar serbesttir: $24 \cdot 10^3 = 24\,000$.
:::

::: solution exr:cnt-passwords
1. $36^6 = 2\,176\,782\,336$.
2. Tümleyen kuralına göre $36^6 - 26^6 = 2\,176\,782\,336 - 308\,915\,776 = 1\,867\,866\,560$.
3. Toplama ilkesine göre $36^6 + 36^7 + 36^8 = 2\,901\,650\,853\,888$.
:::

::: solution exr:cnt-menu
1. Başlangıç yemeği 4 seçenekten biridir ya da hiç alınmaz, yani 5 seçenek vardır. Ana yemeğin 6 seçeneği vardır. Tatlı 3 seçenekten biridir ya da hiç alınmaz, yani 4 seçenek vardır. Çarpma ilkesi $5 \cdot 6 \cdot 4 = 120$ yemek verir.
2. Bir ana yemek ve bir başlangıç yemeği $6 \cdot 4 = 24$ yemek, bir ana yemek ve bir tatlı $6 \cdot 3 = 18$ yemek verir. Toplama ilkesi 42 verir.
3. Madde 1 çarpma ilkesini kullanır ve “hiçbiri”ni bir seçenek daha sayar. Madde 2 her durumda çarpma ilkesini, ayrık olan iki durum için toplama ilkesini kullanır.
:::

::: solution exr:cnt-functions-small
1. $aaa$, $aab$, $aba$, $abb$, $baa$, $bab$, $bba$, $bbb$.
2. $aaa$ ve $bbb$ dışındakilerin hepsi, yani 6 tane.
3. 1'deki değerin 3 seçeneği, 2'deki değerin 2 seçeneği vardır, bu yüzden 6 fonksiyon vardır. Bunlar 12, 13, 21, 23, 31 ve 32 kelimeleridir.
:::

::: solution exr:cnt-bits
1. Ortadaki 6 harf serbesttir: $2^6 = 64$.
2. 1, 8 yerden birindedir: 8.
3. İlk 4 harf kelimeyi belirler ve serbesttir: $2^4 = 16$.
:::

::: solution exr:cnt-divisors
1. Tek türlü çarpanlara ayırmaya göre (F1, Bölüm 9), $n$'nin pozitif bir böleni $0 \le b_i \le a_i$ olmak üzere $p_1^{b_1} \cdots p_k^{b_k}$ biçimindedir. Bölenden $(b_1, \dots, b_k)$ kelimesine giden dönüşüm, $\{0, \dots, a_1\} \times \dots \times \{0, \dots, a_k\}$ kümesi üzerine birebir örten bir fonksiyondur ve çarpma ilkesi bu kümeyi sayar.
2. $360 = 2^3 \cdot 3^2 \cdot 5$, bu yüzden $d(360) = 4 \cdot 3 \cdot 2 = 24$.
3. 12'yi 2'den küçük olmayan çarpanların çarpımı olarak yazmanın yolları $12$, $6 \cdot 2$, $4 \cdot 3$ ve $3 \cdot 2 \cdot 2$'dir ve bunlar $11$; $5, 1$; $3, 2$; $2, 1, 1$ üslerini verir. Bu biçimlere sahip en küçük sayılar $2^{11}$, $2^5 \cdot 3 = 96$, $2^3 \cdot 3^2 = 72$ ve $2^2 \cdot 3 \cdot 5 = 60$'tır. Dolayısıyla $n = 60$.
:::

::: solution exr:cnt-even-subsets
1. $n = 1$ için $\varnothing$ çifttir ve $\{1\}$ tektir. $[n]$ kümesinin çift büyüklükte $2^{n-1}$ ve tek büyüklükte $2^{n-1}$ alt kümesi olduğunu varsayın. $[n + 1]$ kümesinin çift büyüklükteki bir alt kümesi, ya $[n]$ kümesinin çift büyüklükteki bir alt kümesidir ya da $[n]$ kümesinin tek büyüklükteki bir alt kümesine $n + 1$ eklenmiş hâlidir. Bu iki durum ayrıktır, bu yüzden $[n + 1]$ kümesinin çift büyüklükte $2^{n-1} + 2^{n-1} = 2^n$ alt kümesi vardır ve geri kalan $2^{n+1} - 2^n = 2^n$ alt kümenin büyüklüğü tek sayıdır.
2. @prop:cnt-even-odd içindeki $t$ dönüşümü toplama 1 ekler ya da toplamdan 1 çıkarır, bu yüzden toplamın tek ya da çift oluşunu değiştirir. Önermenin ispatındaki gibi, $t$ toplamı çift olan alt kümeleri toplamı tek olan alt kümelerle eşler.
:::

::: solution exr:cnt-distinct-digits-four
1. @ex:cnt-distinct-digits içindeki gibi $9 \cdot 9 \cdot 8 \cdot 7 = 4536$.
2. Son basamağa göre ayırın. Son basamak 0 ise diğerleri $9 \cdot 8 \cdot 7 = 504$ verir. Son basamak 2, 4, 6 ya da 8 ise ilk basamağın 8 seçeneği vardır (0 olamaz, son basamak olamaz), sonra $8 \cdot 7$: $4 \cdot 8 \cdot 8 \cdot 7 = 1792$. Toplam 2296'dır.
3. 7 içermeyenlerde ilk basamağın 8 seçeneği, diğerlerinin $8 \cdot 7 \cdot 6$ seçeneği vardır, yani 2688. Tümleyen kuralına göre $4536 - 2688 = 1848$.
:::

::: solution exr:cnt-handshake-parity
1. 10 modülünde $i + 1$, $i - 1$, $i + 5$ sayıları birbirinden ve $i$'den farklıdır. Kural simetriktir: $j = i + 1$ ancak ve ancak $i = j - 1$ ise, $j = i + 5$ de ancak ve ancak $i = j + 5$ ise geçerlidir, çünkü $10 = 5 + 5$. Bu yüzden el sıkışmalar iyi tanımlıdır ve her kişinin el sıkıştığı kişiler tam olarak adı geçen üç kişidir.
2. Ancak ve ancak $n \ge 4$ çiftse. $n$ kişinin her biri 3 el sıkıyorsa $3n$ toplamı @prop:handshake-count gereğince çifttir, bu yüzden $n$ çifttir ve her kişinin 3 başka kişiye ihtiyacı olduğundan $n \ge 4$. Tersine, $n = 2m \ge 4$ için kişileri $0, \dots, n - 1$ yerlerine oturtun ve $i$ kişisi $n$ modülünde $i + 1$, $i - 1$ ve $i + m$ ile el sıksın. Madde 1'deki gibi bunlar üç farklı kişidir, çünkü $m \ne 1$ ve $n \ne 2$.
:::

::: solution exr:cnt-divisor-sum
$R$, $[n] \times [n]$ içinde $j$'nin $k$'yi böldüğü $(k, j)$ ikililerinin kümesi olsun ve $R$ üzerinde $j$ değerlerini toplayın. Satırlara göre, $k$ satırı $\sigma(k)$ verir. Sütunlara göre, $j$ sütununda $\lfloor n/j \rfloor$ ikili vardır ve her birinin değeri $j$'dir. @thm:double-counting ispatı, değerlerin toplamları için de sayılarda olduğu gibi çalışır. $n = 6$ için: $1 + 3 + 4 + 7 + 6 + 12 = 33$ ve $6 + 2 \cdot 3 + 3 \cdot 2 + 4 + 5 + 6 = 33$.
:::

::: solution exr:cnt-committee-pairs
1. Bir $x$ üyesini sabitleyin ve $y \ne x$ olmak üzere hem $x$'in hem $y$'nin komitede olduğu ($y$, komite) ikililerini sayın. $y$'ye göre: diğer 8 üyenin her biri $x$ ile tek bir komiteyi paylaşır, bu yüzden 8 ikili vardır. Komitelere göre: $x$'in $r$ komitesinin her biri 2 başka üye içerir, bu yüzden $2r$ ikili vardır. Böylece her üye için $r = 4$. Kontrol olarak, (üye, komite) ikililerinin sayısı $9 \cdot 4 = 36 = 12 \cdot 3$'tür.
2. Her komite 3 üye ikilisi içerir ve her ikili tek bir komitede yer alır, bu yüzden $12 \cdot 3 = 36$ ikili vardır ve $9 \cdot 8 / 2 = 36$.
:::

::: solution exr:cnt-sum-k-subsets
$x \in S \subseteq [n]$ olan $(x, S)$ ikililerini sayın. Sabit bir $S$ için $x$'in $\lvert S \rvert$ seçeneği vardır, bu yüzden sayı $\sum_S \lvert S \rvert = \sum_k k \, s(n, k)$ olur. Sabit bir $x$ için, $x$'i içeren $S$ kümeleri $S \mapsto S \setminus \{x\}$ dönüşümüyle $[n] \setminus \{x\}$ kümesinin alt kümeleriyle birebir eşlenir, bu yüzden bunlardan $2^{n-1}$ tane vardır ve sayı $n \, 2^{n-1}$ olur.
:::

::: solution exr:cnt-onto-two
1. $\{a, b\}$ kümesine $2^m$ fonksiyon vardır ve bunlardan tam 2 tanesi örten değildir: iki sabit fonksiyon. Bu yüzden $2^m - 2$.
2. Değerler kümesi $\{a, b\}$, $\{a, c\}$ ya da $\{b, c\}$ olur ve her küme için o kümeye örten $2^m - 2$ fonksiyon vardır. Bu yüzden $3(2^m - 2)$.
3. $\{a, b, c\}$ kümesine giden bir fonksiyon bir, iki ya da üç değer alır. 3 sabit fonksiyon vardır, bu yüzden $3^m - 3 - 3(2^m - 2) = 3^m - 3 \cdot 2^m + 3$ fonksiyon örtendir. $m = 3$ için bu $27 - 24 + 3 = 6$ eder. Genel sayıyı Bölüm 5 bulur.
:::

::: solution exr:cnt-subset-pairs
$[n]$ kümesinin her elemanına “$A$ içinde”, “$B$ içinde ama $A$ içinde değil” ya da “$B$ içinde değil” etiketini verin. Bu, $A \subseteq B$ ikililerinden üç etiketli $n$ uzunluğundaki kelimeler üzerine birebir eşlemedir, bu yüzden $3^n$ ikili vardır. Ayrık ikililer için “$A$ içinde”, “$B$ içinde” ve “hiçbirinde” etiketlerini kullanın: yine $3^n$.
:::

::: solution exr:cnt-brute-force
Her $m$ ve $n$ için `Functions(m, n)` üzerinde dolaşın ve her fonksiyonun farklı değerlerini, örneğin bir küme ile sayın. İlk sayı $n^m$'dir. $n$ değer alan fonksiyonların sayısı, @exr:cnt-onto-two içindeki gibi, $n = 2$ için $2^m - 2$ ve $n = 3$ için $3^m - 3 \cdot 2^m + 3$'tür. $m$ değer alanların sayısı $m > n$ için 0'dır, $m \le n$ için ise Bölüm 2'nin ispatladığı $n(n-1) \cdots (n - m + 1)$'dir.
:::

::: solution exr:cnt-product-rule-lean
1. `α × β × γ` tipi `α × (β × γ)` tipidir, bu yüzden `Fintype.card_prod` iki kez kullanılınca `Fintype.card α * (Fintype.card β * Fintype.card γ)` elde edilir ve `Nat.mul_assoc` bunu ifadenin biçimine çevirir.

```lean
example (α β γ : Type) [Fintype α] [Fintype β] [Fintype γ] :
    Fintype.card (α × β × γ) =
      Fintype.card α * Fintype.card β * Fintype.card γ := by
  rw [Fintype.card_prod, Fintype.card_prod, Nat.mul_assoc]
```

2. `Fintype.card_fun` ve `Fintype.card_fin` sol tarafı `n ^ m` biçimine çevirir.

```lean
example (m n : Nat) : Fintype.card (Fin m → Fin n) = n ^ m := by
  simp [Fintype.card_fun]
```
:::

::: solution exr:cnt-permutation-matrices
1. Tabloyu, $i$ satırını bu satırdaki tek 1'in sütununa götüren fonksiyona gönderin. Her sütunda bir tane 1 vardır, bu yüzden fonksiyon $[n]$ kümesinin birebir örten bir fonksiyonudur ve her birebir örten fonksiyon tek bir tablo verir.
2. $n = 1$ için tek satırın tek bir elemanı vardır, bu yüzden iki tane 1 tutamaz. $n = 2$ için dört elemanın hepsi 1'dir. $n = 3$ için her satırda ve her sütunda tek bir 0 vardır, bu yüzden 0'lar madde 1'deki türden bir tablo oluşturur ve bunlardan $3! = 6$ tane vardır.
3. İlk satırın birleri $j < k$ sütunlarındadır ve $n(n-1)/2$ seçenek vardır. İlk satırı kaldırın ve $j$ ile $k$ sütunlarını toplamlarıyla değiştirin. Yeni tabloda $n - 1$ satır ve $n - 1$ sütun vardır. Her satırın toplamı 2'dir, her sütunun toplamı da öyledir: $j$ ve $k$ sütunlarının her biri ilk satırın 1'ini kaybetti, bu yüzden toplamları olan yeni sütunun toplamı $1 + 1 = 2$ olur. İki durum vardır. Yeni sütunda bir satırda 2 varsa, o satırda başka 1 yoktur ve geri kalan, toplamları 2 olan $n - 2$ boyutlu bir tablodur. Satırın $n - 1$ seçeneği vardır, bu yüzden bu durum $(n - 1) a_2(n - 2)$ tablo verir ve her biri $n$ boyutlu bir tablodan gelir. Yeni sütunda iki tane 1 varsa, yeni tablo toplamları 2 olan 0 ve 1'lerden oluşan bir tablodur. Bu tablo $n$ boyutlu tam 2 tablodan gelir: iki satırdan birinin 1'i $j$ sütunundaydı, diğerinin 1'i $k$ sütunundaydı. Böylece $a_2(n) = \frac{n(n-1)}{2}(2 a_2(n - 1) + (n - 1) a_2(n - 2))$.
4. $a_2(4) = 6 (2 \cdot 6 + 3 \cdot 1) = 90$, $a_2(5) = 10(2 \cdot 90 + 4 \cdot 6) = 2040$ ve $a_2(6) = 15(2 \cdot 2040 + 5 \cdot 90) = 67\,950$. Bütün tabloların bilgisayarla sayımı $n \le 5$ için bununla uyuşur.
:::

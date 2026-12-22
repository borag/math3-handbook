---
title: Örten fonksiyonlar
source: content/D1-discrete-mathematics/05-inclusion-exclusion/04-surjections.md
source_hash: "365a9584"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 bir $n$ elemanlı kümeden bir $k$ elemanlı kümeye giden bütün fonksiyonları, Bölüm 2 de bunların birebir olanlarını saydı. [[surjective|Örten]] fonksiyonlar, yani hedef kümenin tamamını değer olarak alan fonksiyonlar açık kalmıştı: on iki katlı yol tablosunda onların hücresi bu bölümü gösteriyordu. İçerme ve dışlama bu hücreyi doldurur.

## Örten fonksiyon sayıları

Bir $X$ kümesinden bir $Y$ kümesine giden örten fonksiyonların sayısı yalnızca $\lvert X \rvert$ ve $\lvert Y \rvert$ sayılarına bağlıdır: birebir örten $X \to [n]$ ve $Y \to [k]$ fonksiyonları, her örten $X \to Y$ fonksiyonunu örten bir $[n] \to [k]$ fonksiyonuna, bu fonksiyonu da geri ona dönüştürür. Bu yüzden $[n]$ kümesinden $[k]$ kümesine giden örten fonksiyonları saymak yeterlidir.

::: definition def:surjection-count (Örten fonksiyon sayısı)
$n, k \ge 0$ tam sayıları için **örten fonksiyon sayısı** (surjection number) $\operatorname{Sur}(n, k)$, $[n]$ kümesinden $[k]$ kümesine giden örten fonksiyonların sayısıdır.
:::

::: lean def:surjection-count
:::

$[3]$ kümesinden $[2]$ kümesine giden bir fonksiyon sabit olmadıkça örtendir, bu yüzden $\operatorname{Sur}(3, 2) = 2^3 - 2 = 6$ olur. $n < k$ ise $[n]$ üzerinde tanımlı bir fonksiyon en çok $n$ değer alır, bu yüzden $\operatorname{Sur}(n, k) = 0$ olur. $[n]$ kümesinden $[n]$ kümesine giden örten bir fonksiyon birebir örtendir, bu yüzden $\operatorname{Sur}(n, n) = n!$ olur. Ayrıca boş fonksiyon sayesinde $\operatorname{Sur}(0, 0) = 1$, $n \ge 1$ için ise $\operatorname{Sur}(n, 0) = 0$ olur.

::: theorem thm:surjection-count (Örten fonksiyonları saymak)
$n, k \ge 0$ tam sayıları için
$$ \operatorname{Sur}(n, k) = \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$ {#eq:ie-surjections}
:::

::: proof
$U$, $[n]$ kümesinden $[k]$ kümesine giden bütün fonksiyonların kümesi olsun. @thm:count-functions gereğince bunların sayısı $k^n$ olur. $i \in [k]$ için $A_i$, $i$ değerini almayan fonksiyonların kümesi olsun. Bir fonksiyon, ancak ve ancak $A_i$ kümelerinin hiçbirinde değilse örtendir. $J \subseteq [k]$ için $A_J$ içindeki fonksiyonlar $J$'deki değerlerin hiçbirini almaz, yani bunlar $[n]$ kümesinden $[k] \setminus J$ kümesine giden fonksiyonlardır ve $\lvert A_J \rvert = (k - \lvert J \rvert)^n$ olur. Bu sayı yalnızca $\lvert J \rvert$ sayısına bağlıdır, bu yüzden @cor:ie-symmetric sonucu @eq:ie-surjections eşitliğini verir.
:::

::: lean thm:surjection-count
:::

Dört topu hiçbir kutu boş kalmayacak biçimde üç kutuya koymanın yollarının sayısı için @eq:ie-surjections, $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$ verir. $1 \le k \le n \le 5$ için $\operatorname{Sur}(n, k)$'nin ilk değerleri aşağıdadır.

| | $k = 1$ | $k = 2$ | $k = 3$ | $k = 4$ | $k = 5$ |
| --- | --- | --- | --- | --- | --- |
| $n = 1$ | 1 | | | | |
| $n = 2$ | 1 | 2 | | | |
| $n = 3$ | 1 | 6 | 6 | | |
| $n = 4$ | 1 | 14 | 36 | 24 | |
| $n = 5$ | 1 | 30 | 150 | 240 | 120 |

Teoremin $n < k$ ve $n = k$ durumları, toplamların kendisinden görülmesi zor iki özdeşlik verir.

::: corollary cor:ie-surjection-identities (İki özdeşlik)
$k \ge 1$ ve $0 \le n < k$ tam sayıları için
$$ \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n = 0 , \qquad \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^k = k! . $$
:::

::: lean cor:ie-surjection-identities
:::

$k = 3$ için ikinci özdeşlik $27 - 3 \cdot 8 + 3 \cdot 1 - 0 = 6$ olur.

## İkinci tür Stirling sayıları

$[n]$ kümesinden $[k]$ kümesine giden örten bir $f$ fonksiyonu, $[n]$ kümesini her biri boş olmayan $f^{-1}(1), \dots, f^{-1}(k)$ bloklarına ayırır. Bölüm 2'deki on iki katlı yolda bu, farklı toplar ve farklı kutular, her kutuda en az bir top hücresidir. Kutuların adlarını unutursak yalnızca ayrılış kalır: $[n]$'nin boş olmayan $k$ bloğa bir bölüntüsü. Böyle bölüntülerin sayısı, Bölüm 8'in incelediği ikinci tür Stirling sayısı $S(n, k)$'dir (@def:stirling-second).

::: proposition prop:ie-stirling-formula ($S(n, k)$ için bir formül)
$n, k \ge 0$ tam sayıları için $\operatorname{Sur}(n, k) = k! \, S(n, k)$ olur, dolayısıyla
$$ S(n, k) = \frac{1}{k!} \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$
:::

::: proof
Her örten $f$ fonksiyonunu $[n]$ kümesinin $\{ f^{-1}(1), \dots, f^{-1}(k) \}$ bölüntüsüne gönderin. Boş olmayan $k$ bloğa her bölüntü tam $k!$ örten fonksiyondan gelir: $k$ bloğa $1, \dots, k$ adlarını vermenin her yolu için bir tane (bloklar kümesinden $[k]$ kümesine birebir örten bir fonksiyon, @thm:count-permutations). Bölme kuralı (@prop:sel-division-rule) $\operatorname{Sur}(n, k) = k! \, S(n, k)$ verir. Sonra @eq:ie-surjections eşitliğini kullanın.
:::

::: lean prop:ie-stirling-formula
:::

$n = 4$, $k = 3$ durumunu @fig:ie-surjections içindeki resim gösterir: her biri $3! = 6$ yolla adlandırılan altı bölüntü 36 örten fonksiyonu verir.

::: figure fig:ie-surjections {fig=d1-surjection-boxes width=0.8}
$1, 2, 3, 4$ toplarının boş olmayan üç bloğa altı bölüntüsü; her birinde bir blokta iki top vardır. Yani $S(4, 3) = 6$ olur ve blokları $a$, $b$, $c$ diye $3!$ yolla adlandırmak $\operatorname{Sur}(4, 3) = 36$ verir.
:::

::: example ex:ie-toys (Üç çocuğa oyuncaklar)
Altı farklı oyuncak üç çocuğa, her çocuğa en az bir oyuncak düşecek biçimde verilecek. Bir dağıtım planı, oyuncaklardan çocuklara giden örten bir fonksiyondur, bu yüzden plan sayısı şudur:
$$ \operatorname{Sur}(6, 3) = 3^6 - 3 \cdot 2^6 + 3 \cdot 1^6 = 729 - 192 + 3 = 540 $$
Oyuncaklar bunun yerine üç sade torbaya, hiçbir torba boş kalmayacak ve torbalar birbirinden ayırt edilmeyecek biçimde konulursa $S(6, 3) = 540 / 6 = 90$ yol vardır.
:::

::: example ex:ie-two-blocks (İki blok)
$k = 2$ için formül, $n \ge 1$ olmak üzere $S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$ verir. Doğrudan bir sayım da aynı sonucu verir: $[n]$ kümesinin iki bloğa bir bölüntüsü, $n$ elemanını içermeyen $B$ bloğuyla belirlenir ve $B$, $[n - 1]$ kümesinin boş olmayan herhangi bir alt kümesi olabilir; bu da $2^{n-1} - 1$ seçenek verir.
:::

@prop:ie-stirling-formula önermesindeki formülde işaretler ve bir bölme vardır, bu yüzden formül, $S(n, k)$'nin negatif olmayan bir tam sayı olduğunu görmenin iyi bir yolu değildir. Bölüm 8, $S(n, k)$ için yalnızca toplama içeren bir indirgeme bağıntısı ve değerlerinin bir tablosunu verir.

::: check chk:ie-surjections
1. $\operatorname{Sur}(4, 2)$ değerini @eq:ie-surjections ile hesaplayın ve doğrudan bir sayımla kontrol edin.
2. $\operatorname{Sur}(5, 3)$ ve $S(5, 3)$ değerlerini hesaplayın.
3. 5 kişi, Kırmızı, Yeşil ve Mavi adlı boş olmayan 3 takıma kaç yolla ayrılabilir?
:::

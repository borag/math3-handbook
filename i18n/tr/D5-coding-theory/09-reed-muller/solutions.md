---
title: "Çözümler"
source: content/D5-coding-theory/09-reed-muller/solutions.md
source_hash: "b3271446"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmc-opening
1. Noktalar sırayla $00, 10, 01, 11$'dir, dolayısıyla kelime $x_1 + x_2$'dir.
2. $2^{32}$ fonksiyon vardır ve bunların 64'ü resimdeki kelimelerdendir.
3. $2^{5-3} = 4$ noktada.
:::

::: answer chk:rmc-definition
1. $k = 1 + 6 + 15 = 22$'dir ve oran $22/64 = 11/32$'dir.
2. Hayır. 1 harfleri 110 ve 111 noktalarındadır, dolayısıyla kelime $x_1 x_2$'dir ve derecesi 2'dir.
3. $5 \cdot 2^4 = 80$.
:::

::: answer chk:rmc-plotkin
1. $k = 1 + 7 + 21 + 35 = 64$'tür, dolayısıyla $[128, 64, 16]$. Kod öz-dualdir, çünkü $7 = 2 \cdot 3 + 1$'dir.
2. $[48, 13, 16]$, çünkü $\min(2 \cdot 8, 24) = 16$'dır.
3. $\operatorname{RM}(r, 4)$'ün dual kodu $\operatorname{RM}(3 - r, 4)$'tür, dolayısıyla $r \le 3 - r$. Bunlar $\operatorname{RM}(0, 4)$ ve $\operatorname{RM}(1, 4)$'tür; sıfır kodu $\operatorname{RM}(-1, 4)$ de böyledir.
:::

::: answer chk:rmc-zeros
1. 49 nokta arasında en çok $3 \cdot 7 = 21$ sıfırı vardır.
2. $4 = 1 \cdot 3 + 1$'dir, dolayısıyla $a = b = 1$ ve $d = (4 - 1) \cdot 4^0 = 3$.
3. $x_1^2 - x_1$ polinomu sıfır değildir, ama $\{0, 1\}^m$'nin bütün noktalarında 0'dır.
:::

::: answer chk:rmc-majority
1. Her $x_i$'nin, her biri 2 nokta kullanan 8 oyu vardır. Teorem $2^{4-1-1} - 1 = 3$ hataya izin verir.
2. $x_1 x_2$, $x_1 x_3$ ve $x_1 x_4$ terimleri bulunabilir. O zaman $\{b, b + e_1\}$ üzerindeki toplam $b$'ye bağlıdır ve @prop:rmc-votes uygulanamaz.
3. $S = \{1, 2\}$ için 4 oy vardır. Farklı karelerdeki iki hata, örneğin numaraları 0 ve 4 olan noktalar, bunların ikisini bozar.
:::

::: answer chk:rmc-hadamard
1. $F = (1, 1, -1, 1)$ ve $\widehat{F} = (2, -2, 2, 2)$'dir. Dört değerin hepsinin büyüklüğü 2'dir, dolayısıyla $(4 - 2)/2 = 1$ uzaklığında dört en yakın kelime vardır.
2. Uzaklık 32'dir, dolayısıyla 15 hatayı düzeltir. O zaman büyüklük en az $64 - 30 = 34$'tür.
3. İki harf, iletinin seçilmiş bir bitini en az $0.8$ olasılıkla verir.
:::

::: answer chk:rmc-limits
1. $9 = 2 \cdot 4 + 1$'dir, dolayısıyla oran $1/2$'dir. Göreli uzaklık $2^{-4} = 1/16$'dır.
2. Bütün $R < 0.6$ için.
3. @eq:rmc-parseval gereğince karelerin toplamı $4^m$'dir ve böyle her kare en az $4^m/16$'dır. Demek ki en çok 16 tane vardır.
:::

## Alıştırmalar

::: solution exr:rmc-dim-24
$k = 1 + 4 + 6 = 11$ ve $d = 4$'tür, dolayısıyla $[16, 11, 4]$; bu kod 1 hatayı düzeltir. $\operatorname{RM}(1, 4)$ dual kodu $[16, 5, 8]$'dir ve 3 hatayı düzeltir.
:::

::: solution exr:rmc-extended-743
$1, x_1, x_2, x_3$ tek terimlilerinin satırları $11111111$, $01010101$, $00110011$ ve $00001111$'dir. Örnekteki kod $11111111$, $00011110$, $00101101$ ve $01001011$'i içerir ve bu dört kelime bağımsızdır. Son üçünü sekiz konumun $x_1, x_2, x_3$ koordinatları olarak okuyun. Bu, hepsi farklı olan $000, 001, 010, 100, 111, 110, 101, 011$ noktalarını verir. Demek ki noktaların bu sırası $\operatorname{RM}(1, 3)$'ü örnekteki koda dönüştürür.
:::

::: solution exr:rmc-transform-and
$(1, 1, 1, -1)$ listesi önce $(2, 0, 0, 2)$, sonra $(2, 2, 2, -2)$ olur. Bütün büyüklükler 2'dir, dolayısıyla 1 uzaklığında dört en yakın kelime vardır: $0$, $x_1$, $x_2$ ve $x_1 + x_2 + 1$ kelimeleri.
:::

::: solution exr:rmc-hadamard-12
Farklı iki satırın uzaklığı 6'dır; bir satır ile başka bir satırın ters işaretlisinin uzaklığı da 6'dır. Bir satır ile kendi ters işaretlisinin uzaklığı 12'dir. Demek ki 24 kelimenin uzaklığı $d = 6$, uzunluğu $2d$'dir ve @prop:cbd-plotkin-2d gereğince en çok $4d = 24$ tane vardır. 12 satırın ilk harfi her zaman 0'dır. O olmadan, uzunluğu 11 ve uzaklığı 6 olan 12 kelime elde ederiz. @thm:cbd-plotkin gereğince en çok $6/(6 - 11/2) = 12$ tane vardır.
:::

::: solution exr:rmc-dim-q
$\prod_i (1 - (x_i - b_i)^{q-1})$ fonksiyonu $b$'de 1, öteki bütün noktalarda 0'dır ve her değişkendeki derecesi $q - 1$'dir. Demek ki $\mathbb{F}_q^m$ üzerindeki her fonksiyon, verilen türden bir polinomdur. $q^{q^m}$ fonksiyon ve o kadar da polinom vardır, dolayısıyla her fonksiyon tek bir polinomdan gelir.

Demek ki boyut, bileşenleri $\{0, \dots, q - 1\}$'de ve toplamı en çok $r$ olan üs vektörlerinin sayısıdır. $q = 3$ ve $m = 2$ için bu, $r = 2$'de 6'dır. $r = 3$ için $(2, 1)$ ve $(1, 2)$ vektörleri yenidir, bu da 8 verir.
:::

::: solution exr:rmc-uuv-dual
$(a - b) \cdot u + b \cdot (u + v) = a \cdot u + b \cdot v$ çarpımı 0'dır, dolayısıyla bu kelimeler dual koddadır. $(a, b) \mapsto (a - b, b)$ dönüşümü birebirdir, dolayısıyla bunlar boyutu $(n - k_1) + (n - k_2)$ olan bir uzay oluşturur. Bu, dual kodun boyutudur.

$r = m$ için dual kod $\{0\}$'dır ve $r = 0$ için çift ağırlık kodudur. $1 \le r \le m - 1$ olsun. Tümevarım varsayımı gereğince $a$, $\operatorname{RM}(m - r - 2, m - 1)$'i ve $b$, $\operatorname{RM}(m - r - 1, m - 1)$'i tarar ve birinci kod ikincinin içindedir. $u = a + b$ olsun. Kelimeler $(u, u + a)$'dır ve $u$ da $\operatorname{RM}(m - r - 1, m - 1)$'i tarar. $r \le m - 2$ için bu, @prop:rmc-recursion gereğince $\operatorname{RM}(m - r - 1, m)$'dir. $r = m - 1$ için $a = 0$ ve $u$ sabittir, bu da $\operatorname{RM}(0, m)$'yi verir.
:::

::: solution exr:rmc-flats
$b + V$ kümesi $r$ bağımsız doğrusal denklemle verilir. Her birini, $\ell_i$'nin derecesi 1 olmak üzere, $\ell_i(x) = 1$ biçiminde yazın. Kelime $\ell_1 \cdots \ell_r$'nin kelimesidir, dolayısıyla $\operatorname{RM}(r, m)$'dedir. Ağırlığı en küçük uzaklık olan $2^{m-r}$'dir.

Her $V$'nin $2^r$ ötelenmişi vardır. $\operatorname{RM}(2, 4)$ için boyutu 2 olan 35 alt uzay vardır, bu da 140 kelime verir. $\operatorname{RM}(2, 5)$ için boyutu 3 olan 155 alt uzay vardır, bu da 620 kelime verir.

$r = 1$ için ağırlığı $2^{m-1}$ olan bir kelime $a \ne 0$ ile $a \cdot x + b$'dir ve $a \cdot x = 0$ alt uzayının bir ötelenmişi üzerinde 1'dir. $r = m - 1$ için ağırlık 2'dir ve iki $p \ne p'$ noktası $p + \{0, p + p'\}$ kümesini oluşturur.
:::

::: solution exr:rmc-grid
$m$ üzerinde tümevarım kullanın. $m = 1$ için polinomun en çok $d_1$ kökü vardır. $m \ge 2$ ve $h_t \ne 0$ ve $t \le d_m$ olmak üzere $f = \sum_{j \le t} h_j x_m^j$ olsun. Tümevarım varsayımı gereğince $h_t$, $\prod_{i < m} (|A_i| - d_i)$ ya da daha çok $x'$ noktasında sıfırdan farklıdır. Bunların her biri için $f(x', x_m)$'nin derecesi $t$'dir, dolayısıyla $|A_m| - d_m$ ya da daha çok $x_m \in A_m$ değeri için sıfırdan farklıdır.

$\mathbb{F}_5$ üzerindeki $x_1^2 x_2^2$ için bu, $3 \cdot 3 = 9$ ya da daha çok nokta verir. $d = 4$ ile önerme en çok 20 sıfır, dolayısıyla 5 ya da daha çok nokta verir. Gerçek sayı 16'dır.
:::

::: solution exr:rmc-bent
@eq:rmc-parseval gereğince $2^m$ tane $\widehat{F}(a)^2$ karesinin toplamı $4^m$'dir. Demek ki bunlardan biri en az $2^m$'dir ve $|\widehat{F}(a)| \ge 2^{m/2}$ olur. O zaman @eq:rmc-nearest $2^{m-1} - 2^{m/2-1}$ ya da daha küçük bir uzaklık verir.

$x_1 x_2 + x_3 x_4$ için @eq:rmc-wht toplamı, $(x_1, x_2)$ üzerinden bir toplam ile $(x_3, x_4)$ üzerinden bir toplamın çarpımıdır. @exr:rmc-transform-and gereğince her çarpan $2$ ya da $-2$'dir. Demek ki bütün $\widehat{F}(a)$'lar $4$ ya da $-4$'tür ve uzaklık $(16 - 4)/2 = 6 = 2^3 - 2$'dir.
:::

::: solution exr:rmc-lean
```lean
import Mathlib.Algebra.MvPolynomial.SchwartzZippel

open MvPolynomial Finset

theorem card_zeros_le {F : Type*} [Field F] [Fintype F] [DecidableEq F] {m : ℕ}
    {f : MvPolynomial (Fin m) F} (hf : f ≠ 0) :
    #{x : Fin m → F | eval x f = 0} * Fintype.card F ≤
      f.totalDegree * Fintype.card F ^ m := by
  have h := schwartz_zippel_totalDegree hf (univ : Finset F)
  have hq : (0 : ℚ≥0) < Fintype.card F := by exact_mod_cast Fintype.card_pos
  rw [Fintype.piFinset_univ, card_univ, div_le_div_iff₀ (pow_pos hq m) hq] at h
  exact_mod_cast h
```
Soldaki $|F|$ çarpanı, $m = 0$ için negatif olan $m - 1$ üssünden kaçınır. Bu durumda $f$ sıfırdan farklı bir sabittir ve iki taraf da 0'dır.
:::

::: solution exr:rmc-cyclic
1. $Mx + b$'nin her koordinatı, $x$'in derecesi en çok 1 olan bir polinomudur. Demek ki derecesi en çok $r$ olan bir tek terimli, böyle en çok $r$ çarpanın bir çarpımı olur. $x_i^2 = x_i$ indirgemesinden sonra derecesi yine en çok $r$'dir.
2. $\alpha$ ile çarpma, $\mathbb{F}_2^m$'nin tersinir bir doğrusal dönüşümüdür. Madde 1 gereğince $x \mapsto c(\alpha x)$ kelimesi koddadır. $\alpha^{2^m - 1} = 1$ olduğu için $1, \alpha, \dots$'daki harfleri $c(\alpha), c(\alpha^2), \dots, c(1)$'dir. Bu bir devirli kaydırmadır.
3. @prop:rmc-extended-hamming önermesinin ispatı gereğince, 0'daki harfi atılmış kelimeler, $\sum_{j} c(\alpha^j) \alpha^j = 0$ olan bütün $c$'lerdir. Demek ki bir kelime ancak ve ancak polinomunun kökleri arasında $\alpha$ varsa koddadır. Sıfırlar $\alpha$ ve onun $\alpha^2, \alpha^4, \dots, \alpha^{2^{m-1}}$ eşlenikleridir.
:::

::: solution exr:rmc-vote-erasures
$|S| = j \le r$ olsun ve daha büyük kümelerin bütün katsayılarının doğru olduğunu varsayın. $2^{m-j} \ge 2^{m-r}$ oy vardır. En çok $s$ tanesi kullanılmaz, dolayısıyla $2^{m-r} - s > 2e$ ya da daha çok oy kullanılır. Bunların en çok $e$ tanesi yanlıştır, bu da yarıdan azdır. Demek ki çoğunluk $a_S$'dir. @thm:rmc-majority teoreminin ispatındaki gibi sonraki dereceyle devam edin. Çıkarma yaptığımızda silinmiş harfler silinmiş kalır.
:::

::: solution exr:rmc-beyond
$c$, $x_1 \cdots x_r$'nin kelimesi olsun; bunda $2^{m-r}$ tane 1 harfi vardır. $y$'de bu konumların yarısında 1, başka her yerde 0 bulunsun. O zaman $y$'nin hem $0$'a hem $c$'ye uzaklığı $2^{m-r-1}$'dir. Bir çözücü $y$ için bir tek kelime döndürür, dolayısıyla ikisinden biri için başarısız olur.

$r = 0$ için $c$ kelimesi sabit 1'dir ve $y$'deki 1 harflerinin sayısı 0 harflerinin sayısına eşittir. Her harf $a_{\varnothing}$ için bir oydur, dolayısıyla oy eşitliği vardır ve algoritma 0 döndürür.
:::

::: solution exr:rmc-local-r
$x \in \mathbb{F}_2^m$'yi düzgün dağılımla seçin. $y$'nin, $S$'nin dışında $x$ ile aynı olan noktalardaki $2^r$ harfini toplayın. Hata yoksa @prop:rmc-votes gereğince toplam $a_S$'dir. Okuduğumuz her nokta düzgün dağılımlıdır, dolayısıyla harfi en çok $\delta$ olasılıkla yanlıştır. Demek ki en az bir harf en çok $2^r \delta$ olasılıkla yanlıştır.

Bu, $\delta < 2^{-r-1}$ için, yani $2^{m-r-1}$'den az hata için yazı tura atmaktan iyidir. Bu, @thm:rmc-majority teoremindeki sınırın aynısıdır.
:::

::: solution exr:rmc-compute
@thm:rmc-distance gereğince uzaklık 16'dır, dolayısıyla 7 hata her zaman düzeltilir ve çözücünün bir hatası programın bir kusuru olurdu. Çalıştırmamız 7 hata için hiçbir yanlış sonuç vermedi. Eşitlik durumunda, büyüklüğü en büyük olan ilk $a$ alındığında, öteki sayımlar şunlardır:

| hata | yanlış sonuç | eşitlik |
| --- | --- | --- |
| 8 | 375 | 737 |
| 9 | 2435 | 4207 |
| 10 | 6603 | 7778 |

Bunlar bir tek çalıştırmanın sayımlarıdır ve başka bir üreteç başka sayılar verir.
:::

::: hint exr:rmc-paper
1. $g$ kelimesi bir kod kelimesidir. Birinci iddia için en küçük uzaklığı kullanın. İkincisi için, gönderilen kelimede en çok $2^{m-r-1} - 1$ hata olduğunu varsayın ve @thm:rmc-majority teoremini kullanın.
2. $w$ harfin toplamı $w - 1$ toplama gerektirir. Derecesi 2 olan, her birinin 4 harflik 8 oyu bulunan 10 katsayı ve derecesi 1 olan, her birinin 2 harflik 16 oyu bulunan 5 katsayı vardır. Bu, $240 + 80 = 320$ verir.
3. Betimlemeyi @prop:rmc-votes ile, eşitlik kuralını @alg:rmc-majority ile karşılaştırın.
:::

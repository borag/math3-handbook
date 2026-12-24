---
title: Çözümler
source: content/D1-discrete-mathematics/02-permutations-combinations/solutions.md
source_hash: "95fb053a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sel-arrangements
1. {başkan, sekreter} kümesinden 10 üyeye birebir bir fonksiyon: $10^{\underline{2}} = 10 \cdot 9 = 90$ yol.
2. $6^{\underline{3}} = 6 \cdot 5 \cdot 4 = 120$, 6 nesneden 3'ünün dizilimleri. Ayrıca $7!/4! = 7 \cdot 6 \cdot 5 = 210 = 7^{\underline{3}}$, 7 nesneden 3'ünün dizilimleri.
3. Son artış 1. yerdeki $1 < 4$ artışıdır. 1'den büyük son eleman 4. yerdeki 2'dir. Yer değiştirme 2431 verir, kuyruğun ters çevrilmesi 2134 verir.
:::

::: answer chk:sel-selections
1. $\binom{8}{3} = \frac{8 \cdot 7 \cdot 6}{6} = 56$ ve $\binom{8}{5} = 56$ da aynıdır: tümleyen, 3 elemanlı alt kümelerden $[8]$'in 5 elemanlı alt kümelerine birebir örten bir fonksiyondur.
2. Bir pizza, 9 malzemenin 3 elemanlı bir alt kümesidir, bu yüzden $\binom{9}{3} = 84$ pizza vardır.
3. $\binom{6}{3} = 20$.
:::

::: answer chk:sel-repetition
1. 4 çeşit madenî para üzerinde bir 5-çoklu küme: $\binom{4 + 5 - 1}{5} = \binom{8}{3} = 56$ yol.
2. @cor:sel-positive gereğince $\binom{6}{2} = 15$.
3. 1\. çeşit için yıldız yok, 2. çeşit için iki, 3. çeşit için dört, 4. çeşit için hiç: $\mid \star \star \mid \star \star \star \star \mid$.
:::

::: answer chk:sel-multinomial
1. LEVEL kelimesinde iki L, iki E ve bir V var, bu yüzden $\frac{5!}{2! \, 2! \, 1!} = 30$ anagram vardır.
2. $\binom{6}{2, 3, 1} = \frac{720}{2 \cdot 6 \cdot 1} = 60$.
3. 9 farklı nesnenin her birinde 3 nesne olacak biçimde 3 etiketli kutuya yerleştirilmesi: $\binom{9}{3, 3, 3} = \frac{9!}{3! \, 3! \, 3!} = 1680$.
:::

::: answer chk:sel-circular
1. $7! = 5040$.
2. İspat, her nesnenin $n$ döndürülmüş hâlinin farklı olmasını ister. Bir oturma düzeninde bu doğrudur, çünkü sabit bir kişi $n$ farklı koltuğa gider. 0000 kelimesinde bütün döndürmeler aynı kelimeyi verir, 0101 kelimesinde ise yalnızca iki farklı kelime çıkar.
3. 000, 001, 011 ve 111, yani 4 kolye. Sınıfların büyüklükleri 1, 3, 3 ve 1'dir.
:::

::: answer chk:sel-twelvefold
1. Farklı toplar (mektuplar), farklı kutular (posta kutuları), her kutuda en az bir tane: $3! \, S(4, 3)$. 4 mektubun boş olmayan 3 bloğa bölünmesinde bir blok 2 elemanlıdır, bu yüzden $S(4, 3) = \binom{4}{2} = 6$ ve sayı 36'dır.
2. Özdeş toplar (madenî paralar), farklı kutular (kişiler), herhangi bir yerleştirme: $\binom{3 + 8 - 1}{8} = \binom{10}{2} = 45$.
3. Özdeş toplar ve kutular, kutu başına en çok bir tane: $[4 \le 4] = 1$.
:::

## Alıştırmalar

::: solution exr:sel-club
1. $12^{\underline{3}} = 12 \cdot 11 \cdot 10 = 1320$.
2. $\binom{12}{3} = 1320 / 6 = 220$.
3. Önce komiteyi, sonra başkanını seçin: $220 \cdot 3 = 660$. Ya da önce başkanı, sonra diğer 11 kişiden 2'sini seçin: $12 \cdot \binom{11}{2} = 12 \cdot 55 = 660$.
:::

::: solution exr:sel-seatings
1. $6! = 720$.
2. Ayşe ile Eren'i tek bir blok olarak birleştirin. 5 blok bir sırada $5! = 120$ yolla dizilir, bloktaki ikisi 2 sırayla oturur, toplam 240 yol.
3. @prop:sel-round-table gereğince $5! = 120$.
:::

::: solution exr:sel-anagrams
1. BANANA kelimesinde bir B, üç A ve iki N var: $\frac{6!}{1! \, 3! \, 2!} = 60$.
2. LETTER kelimesinde bir L, iki E, iki T ve bir R var: $\frac{6!}{2! \, 2!} = 180$.
3. B'den sonra ANANA'nın anagramları gelir: $\frac{5!}{3! \, 2!} = 10$.
:::

::: solution exr:sel-poker
1. Dörtlünün değerini 13 yolla, beşinci kartı da diğer 48 karttan seçin: $13 \cdot 48 = 624$.
2. Üçlünün değerini (13 yol) ve onun 4 takımından 3'ünü ($\binom{4}{3} = 4$), sonra çiftin değerini (12 yol) ve onun takımlarından 2'sini ($\binom{4}{2} = 6$) seçin: $13 \cdot 4 \cdot 12 \cdot 6 = 3744$.
3. Full, çünkü $3744 > 624$. Üçlünün ve çiftin değerleri farklı roller oynar: üç papaz ve iki beşli, üç beşli ve iki papazla aynı değildir. Bu yüzden 13 ile ve 12 ile çarparız, $\binom{13}{2}$ kullanmayız.
:::

::: solution exr:sel-paths-through
1. @prop:sel-lattice-paths gereğince $\binom{10}{4} = 210$.
2. $(3, 2)$ noktasından geçen bir yol, $(3, 2)$ noktasına giden, 3 E ve 2 N adımlı bir yol ile $(3, 2)$ noktasından $(6, 4)$ noktasına giden, 3 E ve 2 N adımlı bir yolun art arda gelmesidir. Çarpma ilkesi $\binom{5}{2} \binom{5}{2} = 100$ verir.
3. $210 - 100 = 110$.
:::

::: solution exr:sel-nonneg-solutions
1. $\binom{4 + 10 - 1}{3} = \binom{13}{3} = 286$.
2. @cor:sel-positive gereğince $\binom{9}{3} = 84$.
3. $x_1 \ge 3$ olan çözümler, $y_1 = x_1 - 3$ ile, $y_1 + x_2 + x_3 + x_4 = 7$ denkleminin negatif olmayan çözümlerine karşılık gelir ve bunların sayısı $\binom{10}{3} = 120$'dir. Dolayısıyla $286 - 120 = 166$ çözümde $x_1 \le 2$ olur.
:::

::: solution exr:sel-dice
1. Bir yüz: 6 sonuç. İki yüz: iki kez gelen yüzü (6 yol) ve diğer yüzü (5 yol) seçin, 30 sonuç. Üç yüz: $\binom{6}{3} = 20$ sonuç. Gerçekten de $6 + 30 + 20 = 56$.
2. Tek yüzlü bir sonuç 1 renkli atıştan gelir. 1, 1, 2 gibi bir sonuç 3 renkli atıştan gelir: 2'yi gösteren zarın her olası rengi için bir tane. Üç yüzlü bir sonuç $3! = 6$ atıştan gelir.
3. $6 \cdot 1 + 30 \cdot 3 + 20 \cdot 6 = 6 + 90 + 120 = 216$.
:::

::: solution exr:sel-couples
Önce dört erkeği, döndürmeyle elde edilen düzenleri aynı sayarak oturtun: @prop:sel-round-table gereğince $3! = 6$ yol. Bu, masayı sabitler, bu yüzden erkeklerin arasındaki dört boşluk artık farklı koltuklardır ve dört kadın bunları $4! = 24$ yolla doldurur. Cevap $6 \cdot 24 = 144$'tür.
:::

::: solution exr:sel-chair-identity
$X$, $n$ kişiden $k$ kişilik bir komite ve üyeleri arasından bir başkandan oluşan (komite, başkan) ikililerinin kümesi olsun. Önce komiteyi, sonra başkanı seçin: $\lvert X \rvert = \binom{n}{k} \cdot k$. Önce $n$ kişi arasından başkanı, sonra diğer $k - 1$ üyeyi geri kalan $n - 1$ kişi arasından seçin: $\lvert X \rvert = n \binom{n - 1}{k - 1}$. İki sayım eşittir.
:::

::: solution exr:sel-no-consecutive
1. 135, 136, 137, 146, 147, 157, 246, 247, 257, 357, on alt küme.
2. $a_{i+1} \ge a_i + 2$ olduğundan $b_{i+1} = a_{i+1} - i \ge a_i + 2 - i = b_i + 1$ olur, yani $b_i$ artandır. Ayrıca $b_1 = a_1 \ge 1$ ve $b_k = a_k - k + 1 \le n - k + 1$. Dolayısıyla $\{b_1, \dots, b_k\}$, $[n - k + 1]$'in $k$ elemanlı bir alt kümesidir. Ters fonksiyon, $[n - k + 1]$'in $k$ elemanlı bir $\{b_1 < \dots < b_k\}$ alt kümesini $\{b_i + i - 1\}$ kümesine gönderir. Bu kümenin elemanları $a_{i+1} - a_i = b_{i+1} - b_i + 1 \ge 2$ ve $a_k \le n$ koşullarını sağlar, bu yüzden ardışık iki eleman içermez ve iki fonksiyon birbirini geri alır.
3. Madde 2 ve @thm:count-combinations gereğince $\binom{n - k + 1}{k}$. $n = 7$ ve $k = 3$ için bu, madde 1'deki gibi $\binom{5}{3} = 10$'dur.
:::

::: solution exr:sel-multiset-shift
$c_i = a_i + i - 1$ olsun. $a_{i+1} \ge a_i$ olduğundan $c_{i+1} = a_{i+1} + i \ge a_i + i = c_i + 1$ olur, yani $c_i$ değerleri farklı ve artandır. Ayrıca $1 \le c_1$ ve $c_k \le n + k - 1$. Dolayısıyla görüntü, $[n + k - 1]$'in $k$ elemanlı bir alt kümesidir. Tersine, $[n + k - 1]$'in $k$ elemanlı bir $c_1 < \dots < c_k$ alt kümesi için $a_i = c_i - i + 1$ alın. O zaman $a_{i+1} - a_i = c_{i+1} - c_i - 1 \ge 0$, $a_1 \ge 1$ ve $a_k \le n$ olur, yani $a_1 \le \dots \le a_k$, $[n]$ üzerinde bir $k$-çoklu kümedir. İki fonksiyon birbirini geri alır, bu yüzden $k$-çoklu kümelerin sayısı $\binom{n + k - 1}{k}$'dir.
:::

::: solution exr:sel-multinomial-recurrence
1. $W$, her $i$ için $k_i$ tane $a_i$ içeren kelimelerin kümesi olsun. $W$'yi ilk harfe göre ayırın. $a_i$ ile başlayan kelimeler, $a_i$ ve onu izleyen, $k_i - 1$ tane $a_i$ ile her $j \ne i$ için $k_j$ tane $a_j$ içeren $n - 1$ uzunluğunda bir kelimeden oluşur. @thm:multinomial-count gereğince bunların sayısı $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$'dir. Toplama ilkesi özdeşliği verir.
2. $k_i = 0$ ise hiçbir kelime $a_i$ ile başlamaz, bu yüzden $i$ terimi atılmalıdır. Negatif bileşenli bir multinom katsayısının 0 olduğu kabul edilirse, özdeşlik, toplamı $n \ge 1$ olan her $k_i \ge 0$ için geçerlidir.
3. Burada $k = (k_1, \dots, k_m)$ bir üs listesidir ve $x^k = x_1^{k_1} \cdots x_m^{k_m}$. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun ve $s = x_1 + \cdots + x_m$ alın. Tümevarımla $s^{n-1}$, toplamı $n - 1$ olan $j$ listeleri üzerinden $\binom{n-1}{j_1, \dots, j_m} x^{j}$ terimlerinin toplamıdır, burada $x^{j} = x_1^{j_1} \cdots x_m^{j_m}$. $s$ ile çarpın. Toplamı $n$ olan bir $k$ listesi için $x^k$ terimi, $x^{j} x_i$ çarpımından ancak ve ancak $j$, $k$'nin $k_i$ bileşeni 1 azaltılmış hâli ise doğar. Bu yüzden $s^n$ içindeki $x^k$ katsayısı, $k_i \ge 1$ olan $i$ üzerinden $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$ toplamıdır ve bu, madde 1 ve 2 gereğince $\binom{n}{k_1, \dots, k_m}$'ye eşittir.
:::

::: solution exr:sel-rooks
1. Her satırda tek bir kale bulunur ve $i$. satırın kalesi $\sigma(i)$ sütunundadır, burada $\sigma$, $[8]$'in bir permütasyonudur. Dolayısıyla $8! = 40\,320$ yol vardır.
2. Birinci yol: $k$ satırı $\binom{n}{k}$ yolla, $k$ sütunu $\binom{n}{k}$ yolla seçin, sonra seçilen satırlardan seçilen sütunlara birebir örten bir fonksiyonu $k!$ yolla seçin. İkinci yol: $k$ satırı seçin, sonra en üst satırdan başlayarak, seçilen satırlardan $n$ sütuna birebir bir fonksiyonu $n^{\underline{k}}$ yolla seçin. İkisi aynı sonucu verir, çünkü @thm:count-combinations gereğince $\binom{n}{k} k! = n^{\underline{k}}$ olur. Örneğin $4 \times 4$ bir tahtada 3 kale $16 \cdot 6 = 4 \cdot 24 = 96$ yolla yerleştirilir.
:::

::: solution exr:sel-lex-rank
1. 1 ya da 2 ile başlayan permütasyonlar 1'den 12'ye kadar olan yerleri alır. 3 ile başlayanlar arasında kuyruklar sırayla 124, 142, 214 ve böyle devam eder, bu yüzden 3142, $12 + 2 = 14$. yerdedir.
2. Program 51342 yazdırır.
3. Her ilk harf, art arda gelen $(n - 1)!$ permütasyonluk bir blok başlatır, çünkü kuyruklar diğer $n - 1$ harfin permütasyonlarıdır. Bu yüzden $r$. yer, 0'dan başlayarak sayılan $\lfloor (r - 1)/(n - 1)! \rfloor$ numaralı blokta bulunur. $n = 5$ ve $r = 100$ için: $99 = 4 \cdot 24 + 3$, yani ilk harf 5'tir ve kuyruk, $\{1, 2, 3, 4\}$ permütasyonları listesinde $3 + 1 = 4$. yerdedir. Sonra $3 = 0 \cdot 6 + 3$ ile 1 gelir, $3 = 1 \cdot 2 + 1$ ile $\{2, 3, 4\}$ içinden ikinci harf olan 3 gelir, $1 = 1 \cdot 1 + 0$ ile $\{2, 4\}$ içinden ikinci harf olan 4 gelir ve 2 kalır. Permütasyon 51342'dir.
:::

::: solution exr:sel-injections-lean
```lean
import Mathlib

example : Fintype.card (Fin 3 ↪ Fin 8) = 336 := by
  rw [Fintype.card_embedding_eq, Fintype.card_fin, Fintype.card_fin]
  rfl

theorem card_injections (k n : ℕ) :
    Fintype.card (Fin k ↪ Fin n) = n.descFactorial k := by
  simp [Fintype.card_embedding_eq]
```
İlk ispatta yeniden yazmalar hedefi `Nat.descFactorial 8 3 = 336` biçimine getirir ve Lean bunu hesaplayarak kontrol eder.
:::

::: solution exr:sel-burnside
1. $t_r(w) = v$ ise $t_{r - r_0}(w) = t_{-r_0}(t_r(w)) = t_{-r_0}(v) = w$ olur, çünkü $t_{-r_0}$, $t_{r_0}$'ı geri alır. Ters yön de aynı biçimde gösterilir. Dolayısıyla $w$'yi $v$'ye götüren döndürmeler, $t_s(w) = w$ olan $r_0 + s$ döndürmeleridir ve bunların sayısı $\operatorname{st}(w)$'dir. $n$ döndürme, verdikleri $t_r(w)$ kelimesine göre ayrılır, bu kelime $C$'nin $\lvert C \rvert$ kelimesi üzerinde dolaşır ve her kelimeye $\operatorname{st}(w)$ döndürme düşer. Dolayısıyla $n = \lvert C \rvert \operatorname{st}(w)$.
2. $P$, $t_r(w) = w$ olan $(r, w)$ ikililerinin kümesi olsun. $r$'ye göre saymak $\lvert P \rvert = \sum_r \operatorname{fix}(r)$ verir. $w$'ye göre saymak $\lvert P \rvert = \sum_w \operatorname{st}(w) = \sum_w n / \lvert C_w \rvert$ verir, burada $C_w$, $w$'nin kolyesidir. Kelimeleri kolyeye göre gruplayın: bir $C$ kolyesi $\lvert C \rvert \cdot n / \lvert C \rvert = n$ katkı yapar. Dolayısıyla $\lvert P \rvert = n N$, burada $N$ kolye sayısıdır ve $N = \frac1n \sum_r \operatorname{fix}(r)$.
3. $g = \gcd(r, n)$ olsun. Her $i$ için $w_{i+r} = w_i$ koşulu, $j - i$ farkı mod $n$ olarak $r$'nin bir katı olduğunda $w_i = w_j$ olmasını gerektirir. $r$'nin mod $n$ katları, Bézout özdeşliği (F1 Bölüm 8) ile tam olarak $g$'nin mod $n$ katlarıdır. Dolayısıyla kelime, yerlerin mod $g$ olan $g$ sınıfının her birinde sabit olmalıdır ve orada herhangi bir renk alabilir. Böylece $\operatorname{fix}(r) = k^g$.
4. $n = 4$ için: $\frac14 (2^4 + 2^1 + 2^2 + 2^1) = \frac{24}{4} = 6$, @fig:necklace-rotations içindeki gibi. $n = 6$ için: $\frac16 (2^6 + 2 + 2^2 + 2^3 + 2^2 + 2) = \frac{84}{6} = 14$.
5. $r = 0$ için $\operatorname{fix}(0) = k^p$. $1 \le r < p$ için $\gcd(r, p) = 1$ ve $\operatorname{fix}(r) = k$. Dolayısıyla $\frac1p \bigl(k^p + (p - 1) k\bigr) = \frac{k^p - k}{p} + k$ kolye vardır. Bu sayı bir tam sayıdır, yani $p$, $k^p - k$ sayısını böler. Bu, sayarak ispatlanmış Fermat'nın küçük teoremidir.
:::

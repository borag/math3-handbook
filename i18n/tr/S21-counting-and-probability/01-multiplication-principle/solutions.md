---
title: Çözümler
source: content/S21-counting-and-probability/01-multiplication-principle/solutions.md
source_hash: "f8abf5e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mpr-lists
1. 56, 57, 58, 65, 67, 68, 75, 76, 78, 85, 86, 87. 12 sayı vardır: 3 sayılık 4 grup.
2. TTT, TTY, TYT, TYY, YTT, YTY, YYT, YYY.
3. İki sonuç var: AAA ve BBB.
:::

::: answer chk:mpr-product
1. $5 \cdot 4 \cdot 3 = 60$.
2. $10^4 = 10\,000$ şifre vardır. Dört rakamı da farklı olan şifreler $10 \cdot 9 \cdot 8 \cdot 7 = 5040$ tanedir.
3. Başkan için 25 seçenek vardır ve her başkan için başkan yardımcısının 24 seçeneği vardır. Bu yüzden $25 \cdot 24 = 600$ yol vardır.
4. AA ve BB'den sonra ağaç durur, AB ve BA'dan sonra ise iki dal daha çıkar. Üçüncü oyundaki seçenek sayısı ilk iki oyuna bağlıdır.
:::

::: answer chk:mpr-addition
1. Her kitap tek bir türdendir, bu yüzden $6 + 4 + 5 = 15$ yol vardır.
2. $B$ üzerinden artık $3 \cdot 3 = 9$ güzergâh vardır. 2 doğrudan güzergâhla birlikte 11 olur.
3. İlk rakam için 1'den 9'a kadar 9 seçenek, ikinci rakam için ilk rakamdan başka herhangi bir rakam olduğundan 9 seçenek vardır. Bu yüzden 81 sayı vardır. Ayrıca 10'dan 99'a kadar 90 sayı vardır ve bunların 9'unda rakamlar eşittir, yani $90 - 9 = 81$.
4. Son rakam 1, 3, 5, 7 ya da 9'dur: 5 seçenek. İlk rakam 0 değildir ve son rakam da değildir: 8 seçenek. Ortadaki rakam: 8 seçenek. Bu yüzden $5 \cdot 8 \cdot 8 = 320$ sayı vardır. Burada durumlara ayırmak gerekmez, çünkü son rakam hiçbir zaman 0 değildir.
:::

::: answer chk:mpr-words
1. $3^5 = 243$.
2. $10^6 = 1\,000\,000$ ve $26^6 = 308\,915\,776$.
3. $\{\ \}$ kümesi HH'yi, $\{1\}$ kümesi EH'yi, $\{2\}$ kümesi HE'yi, $\{1, 2\}$ kümesi de EE'yi verir.
4. $1024 = 2^{10}$ olduğundan kümenin 10 elemanı vardır.
:::

## Alıştırmalar

::: solution exr:mpr-list-coins
$6 \cdot 6 = 36$ çıktı vardır. Önce kırmızı zar yazılırsa: $(1, 4)$, $(2, 3)$, $(3, 2)$, $(4, 1)$.
:::

::: solution exr:mpr-menu
Sos adımında $3 + 1 = 4$ seçenek vardır, bu yüzden $4 \cdot 6 \cdot 4 = 96$ sandviç vardır.
:::

::: solution exr:mpr-quiz
Her soruda 2 seçenek vardır, bu yüzden $2^{10} = 1024$ yol vardır. Boş bırakma da olursa her soruda 3 seçenek vardır ve $3^{10} = 59\,049$ yol olur.
:::

::: solution exr:mpr-officers
$12 \cdot 11 \cdot 10 = 1320$.
:::

::: solution exr:mpr-strings-count
(a) $5^4 = 625$. (b) $5 \cdot 4 \cdot 3 \cdot 2 = 120$. (c) İlk ve son harflerin her biri için 2 seçenek, ortadaki iki harfin her biri için 5 seçenek vardır: $2 \cdot 5 \cdot 5 \cdot 2 = 100$.
:::

::: solution exr:mpr-subsets-count
$2^6 = 64$ alt küme vardır. 1'i içeren bir alt küme, 2'den 6'ya kadar olan elemanlar arasındaki seçimiyle belirlenir, bu yüzden bunlardan $2^5 = 32$ tane vardır. 1'i de 2'yi de içermeyen bir alt küme $\{3, 4, 5, 6\}$ kümesinin bir alt kümesidir, bu yüzden $2^4 = 16$ tane vardır.
:::

::: solution exr:mpr-odd-even
Dört rakamı da farklı olanlar: $9 \cdot 9 \cdot 8 \cdot 7 = 4536$. Çift olup son rakamı 0 olanlar: $9 \cdot 8 \cdot 7 = 504$. Çift olup son rakamı 2, 4, 6 ya da 8 olanlar: son rakam için 4 seçenek, ilk rakam için 8, sonra ikinci rakam için 8 ve üçüncü rakam için 7 seçenek vardır, yani $4 \cdot 8 \cdot 8 \cdot 7 = 1792$. Toplam $504 + 1792 = 2296$.
:::

::: solution exr:mpr-routes
Bir yönde $4 \cdot 3 + 2 = 14$ güzergâh vardır, bu yüzden $14 \cdot 14 = 196$ gidiş dönüş vardır. Hiçbir yol iki kez kullanılmıyorsa: gidiş $Q$ üzerinden ise (12 güzergâh), dönüşte $3 \cdot 2 + 2 = 8$ güzergâh vardır. Gidiş doğrudan ise (2 güzergâh), dönüşte $4 \cdot 3 + 1 = 13$ güzergâh vardır. Bu yüzden $12 \cdot 8 + 2 \cdot 13 = 122$ gidiş dönüş vardır.
:::

::: solution exr:mpr-divisors-count
(a) $4 \cdot 3 \cdot 2 = 24$. (b) $10^6 = 2^6 \cdot 5^6$ sayısının $7 \cdot 7 = 49$ böleni vardır. 360'ın tek sayı olan bir böleninde 2 çarpanı yoktur, yani $3^b \cdot 5^c$ biçimindedir ve bunlardan $3 \cdot 2 = 6$ tane vardır.
:::

::: solution exr:mpr-flags
İlk şerit için 4 seçenek, ikinci şerit için 3 seçenek (birincinin rengi olmasın), üçüncü şerit için 3 seçenek (ikincinin rengi olmasın) vardır. Bu yüzden $4 \cdot 3 \cdot 3 = 36$ bayrak vardır. Üç rengin de farklı olduğu bayraklar $4 \cdot 3 \cdot 2 = 24$ tanedir.
:::

::: solution exr:mpr-plates-safe
$26^3 \cdot 10^3 = 17\,576\,000$, yani yeterlidir. 3 harf ve 2 rakamla yalnızca $1\,757\,600$ plaka olur, bu yüzden 3 harfe 3 rakam gerekir. 3 rakam ve 2 harfle $676\,000$ plaka, 3 harfle $17\,576\,000$ plaka olur, bu yüzden 3 rakama 3 harf gerekir.
:::

::: solution exr:mpr-at-least-one
$10^5$ dizgi vardır ve bunların $9^5 = 59\,049$ tanesinde 7 yoktur. Her dizgide ya hiç 7 yoktur ya da en az bir 7 vardır, bu yüzden $100\,000 - 59\,049 = 40\,951$ dizgide en az bir 7 vardır.
:::

::: hint exr:mpr-palindromes
Beş rakamlı bir palindrom, ilk üç rakamıyla belirlenir.
:::

::: solution exr:mpr-palindromes
$abcba$ palindromu $a$, $b$ ve $c$ ile belirlenir ve $a$ sıfır değildir. Bu yüzden $9 \cdot 10 \cdot 10 = 900$ palindrom vardır. Altı rakamlı $abccba$ palindromu da $a$, $b$ ve $c$ ile belirlenir, bu yüzden yine 900 palindrom vardır.
:::

::: hint exr:mpr-dominoes
Her domino taşını küçük sayı önce gelecek biçimde yazın. Her küçük sayı için taşları sayın.
:::

::: solution exr:mpr-dominoes
Bir domino taşını $a \le b$ olacak biçimde $(a, b)$ diye yazın. $a = 0$ için $b$'nin 7 seçeneği vardır, $a = 1$ için 6 seçeneği vardır ve böyle devam ederek $a = 6$ için 1 seçeneğe iner. Her taş bu durumlardan tek birindedir, bu yüzden $7 + 6 + 5 + 4 + 3 + 2 + 1 = 28$ taş vardır.
:::

::: hint exr:mpr-rectangles
Bir dikdörtgen, üst ve alt doğruları ile sol ve sağ doğrularıyla belirlenir.
:::

::: solution exr:mpr-rectangles
Üst doğruyu ve alt doğruyu seçin. Birbirinden farklı iki doğrunun sıralı ikilisi olarak bu $6 \cdot 5 = 30$ seçenek verir ve her doğru çifti, her sırayla bir kez olmak üzere iki kez gelir. Bu yüzden 15 yatay doğru çifti vardır ve aynı biçimde 15 düşey doğru çifti vardır. İki çiftin her seçimi tek bir dikdörtgen verir, bu yüzden $15 \cdot 15 = 225$ dikdörtgen vardır.
:::

::: hint exr:mpr-pairs-of-subsets
$A$'nın bir elemanına bakın. Nerede olabilir?
:::

::: solution exr:mpr-pairs-of-subsets
$A$'nın her $x$ elemanı için tam 3 seçenek vardır: $x$, $B$'dedir (dolayısıyla $C$'dedir de), ya da $x$, $C$'dedir ve $B$'de değildir, ya da $x$, $C$'de değildir. $n$ elemanın seçimleri $B$ ve $C$'yi belirler ve her seçim listesi bir ikili verir. Bu yüzden $3^n$ ikili vardır. $n = 1$ için ikililer $(\{\ \}, \{\ \})$, $(\{\ \}, \{1\})$ ve $(\{1\}, \{1\})$ olur: 3 tane vardır. $n = 2$ için liste 9 ikiliden oluşur.
:::

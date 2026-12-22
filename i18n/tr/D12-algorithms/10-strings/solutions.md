---
title: Çözümler
source: content/D12-algorithms/10-strings/solutions.md
source_hash: "0a9e0495"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:str-naive
1. Önekler $\varepsilon$, a, ab, aba, abab; sonekler $\varepsilon$, b, ab, bab, abab. Boş olmayan faktörler a, b, ab, ba, aba, bab ve abab'dır; yani boş olmayan 7 farklı faktör vardır.
2. 0, 1 ve 2 kaydırmalarının her biri 3 karşılaştırma yapar ve üçüncü harfte başarısız olur. 3 kaydırması 3 karşılaştırma yapar ve aab'yi bulur. Toplam 12'dir.
3. Sınır $\frac{4}{3}(10^6 - 20 + 1) \approx 1\,333\,308$ karşılaştırmadır; bu, metnin her harfi için yaklaşık 1.33 eder.
:::

::: answer chk:str-rabin-karp
1. 7 modülünde Horner kuralıyla: $3$, sonra $31 \bmod 7 = 3$, sonra $34 \bmod 7 = 6$, sonra $61 \bmod 7 = 5$. Yani $h_{10}(\text{3141}) = 5$ ve gerçekten $3141 = 7 \cdot 448 + 5$.
2. Burada $c = 10^2 \bmod 11 = 1$. Kural $(10(6 - 1 \cdot 1) + 8) \bmod 11 = 58 \bmod 11 = 3$ verir; gerçekten $828 = 11 \cdot 75 + 3$.
3. Teoremdeki olasılık rastgele taban üzerinden alınır. Sabit bir taban için rakip, birçok pencerenin parmak izi $p$'ninkiyle aynı olduğu ama kendisi $p$'den farklı olduğu bir metin seçebilir. Bunların her biri yanlış bir eşleşmedir ve eşleyici yaklaşık $nm$ karşılaştırma yapabilir.
:::

::: answer chk:str-prefix-function
1. aabaaab'nin kenarlıkları aab ve $\varepsilon$'dur. abcabcab'nin kenarlıkları abcab, ab ve $\varepsilon$'dur.
2. $\pi = (0, 1, 0, 1, 2, 3, 4, 5, 2)$. $q = 9$ için $k = 5$ değeri $\pi(5) = 2$'ye düşer, çünkü $p_5 = \text{b} \ne \text{a}$; sonra $p_2 = \text{b}$ yine başarısız olur; $\pi(2) = 1$'e düşer ve $p_1 = \text{a}$ eşleşir.
3. $\pi(q) = q - 1$, çünkü $a^{q-1}$, $a^q$'nun en uzun kenarlığıdır. $p_k \ne p_{q-1}$ testi her zaman yanlıştır, bu yüzden 3. satırdaki döngü hiç çalışmaz.
:::

::: answer chk:str-kmp
1. Burada $\pi = (0, 0, 1)$. a, b, a harflerinden sonra durum 1, 2, 3 olur. Eşleyici 0'ı bildirir ve $q = \pi(3) = 1$ olur. b ve a'dan sonra durum 2, sonra 3 olur ve 2'yi bildirir. Geçişler 0 ve 2'dir ve üst üste binerler.
2. 1 kaydırmasını atlar. 1 kaydırmasında bir geçiş için $t[1:5] = p[0:4]$, yani ababa'nın 4 uzunluğunda bir kenarlığı gerekirdi. Ama $\pi(5) = 3$ ve gerçekten $t[1:5] = \text{baba} \ne \text{abab}$.
3. $\delta(5, a) = 1$, çünkü a, ababaa'nın $p$'nin öneki olan en uzun sonekidir. $\delta(5, b) = 4$, ababab'ın abab sonekinden gelir. $\delta(5, c) = 6$, bir adım ileridir.
:::

::: answer chk:str-periods
1. aabaab için $\pi(6) = 3$ ve $\pi(3) = 0$, yani periyotlar 3 ve 6'dır. abaababaab için $\pi = (0, 0, 1, 1, 2, 3, 2, 3, 4, 5)$, yani $\pi(10) = 5$, $\pi(5) = 2$ ve $\pi(2) = 0$. Periyotlar 5, 8 ve 10'dur.
2. abaaba'nın kenarlıkları aba ve a'dır, uzunlukları 3 ve 1'dir, yani 3 ve 5 periyottur. Teorem $n \ge 3 + 5 - 1 = 7$ koşulunu ister ve $n = 6$ bunu 1 farkla sağlamaz. Kelimenin 1 periyodu yoktur.
3. Burada $10 \ge 4 + 6 - 2 = 8$ olduğundan kelimenin $\gcd(4, 6) = 2$ periyodu vardır.
:::

::: answer chk:str-suffix-array
1. Sıralanmış sonekler aab, ab, abaab, b, baab'dır, yani $\mathrm{sa} = (2, 3, 0, 4, 1)$.
2. Başlangıçta dört rank da eşittir. $k = 1$ turu 0, 1, 2 konumları için $(1, 1)$, 3 için $(1, 0)$ çiftlerini verir; böylece 3 konumu 1 rankını, diğerleri 2 rankını alır. $k = 2$ turu 0'dan 3'e konumlar için $(2, 2)$, $(2, 1)$, $(2, 0)$, $(1, 0)$ çiftlerini verir ve ranklar 4, 3, 2, 1 olur. Hepsi farklıdır, yani iki tur yeterlidir ve $\mathrm{sa} = (3, 2, 1, 0)$ olur.
3. Sıralanmış sonekler a, ana, anana, banana, na, nana'dır. İlk arama $\ell = 1$'de durur, çünkü a, an'den küçüktür, ana ise değildir. İkincisi $h = 3$'te, banana'da durur. Blok $[1, 3)$'tür ve geçişler $\mathrm{sa}[1] = 3$ ve $\mathrm{sa}[2] = 1$'dir.
:::

::: answer chk:str-lcp
1. $\mathrm{sa} = (2, 3, 0, 4, 1)$ ile komşular aab ve ab, ab ve abaab, abaab ve b, b ve baab'dır. Yani $\mathrm{lcp} = (0, 1, 2, 0, 1)$ ve tekrarlanan en uzun faktör ab'dir.
2. $a^n$'nin faktörleri $a, a^2, \dots, a^n$'dir, yani $n$ tanedir. Sonek dizisi $(n - 1, n - 2, \dots, 0)$'dır ve $\mathrm{lcp} = (0, 1, \dots, n - 1)$ olur. Formül $n(n + 1)/2 - n(n - 1)/2 = n$ verir.
3. $h(i) = 1$ için $h(i + 1) \ge 0$ iddiası doğrudur, yani ispatlanacak bir şey yoktur. Argüman orada zaten tutmazdı: $s[j:]$ tek bir harfse $s[j+1:]$ boştur ve dizideki soneklerden biri değildir. $h(i) \ge 2$ için $s[j+1:]$ sonekinin en az bir harfi vardır, bu yüzden dizide $s[i+1:]$'den önce yer alır ve $\mathrm{rank}[i + 1] > 0$ olur.
:::

## Alıştırmalar

::: solution exr:str-pi-hand
$\pi = (0, 0, 0, 1, 2, 0, 1, 2, 3, 4, 5, 3)$. $\pi(12) = 3$ değeri bütün örüntünün abc kenarlığından gelir. 18 harflik abcabdabcabdabcabc metninde eşleyici örüntüyü 6 kaydırmasında bir kez bulur. 19 harf karşılaştırması yapar; bu, $2n = 36$ sınırının içindedir. 11 konumundaki d harfindeki uyuşmazlık $q$'yu 11'den $\pi(11) = 5$'e gönderir. Sonra d, $p_5$ ile eşleşir ve son 6 harf eşleşmeyi tamamlar.
:::

::: solution exr:str-sa-hand
Sıralanmış sonekler a, abra, abracadabra, acadabra, adabra, bra, bracadabra, cadabra, dabra, ra, racadabra'dır. Yani
$$ \mathrm{sa} = (10, 7, 0, 3, 5, 8, 1, 4, 6, 9, 2), \qquad \mathrm{lcp} = (0, 1, 4, 1, 1, 0, 3, 0, 0, 0, 2) . $$
En büyük eleman olan 4, abra ve abracadabra'ya aittir, yani abra tekrarlanan en uzun faktördür. lcp değerlerinin toplamı 12'dir, yani boş olmayan $66 - 12 = 54$ farklı faktör vardır.
:::

::: solution exr:str-rk-hand
Örüntü için $h(35) = 35 \bmod 7 = 0$ olur. 0 kaydırmasından başlayan pencereler 14, 41, 14, 42, 21, 13, 35, 56, 62, 23, 37, 73, 30'dur. Parmak izleri 0, 6, 0, 0, 0, 6, 0, 0, 6, 2, 2, 3, 2'dir. 0 parmak izi 0, 2, 3, 4, 6 ve 7 kaydırmalarında görülür. 6 kaydırması geçiştir; 0, 2, 3, 4 ve 7 kaydırmaları yanlış eşleşmelerdir. Hepsi 7'nin katıdır ve 35 de öyledir. 7 modülü iki basamaklı pencereler için çok küçüktür ve daha büyük bir asal bu yanlış eşleşmeleri ortadan kaldırır.
:::

::: solution exr:str-shortest-border
$v$, $u$'nun boş olmayan bir kenarlığı olsun. O zaman $v$, $u$'nun ve dolayısıyla $w$'nin bir önekidir; aynı zamanda $u$'nun ve dolayısıyla $w$'nin bir sonekidir. Böylece $v$, $w$'nin $u$'dan kısa, boş olmayan bir kenarlığıdır ve bu $u$ seçimiyle çelişir.

$2|u| > n$ olduğunu varsayın. O zaman $u$'nun $w$'nin başındaki ve sonundaki kopyaları çakışır ve $u$'nun $n - |u| < |u|$ periyodu vardır. @prop:str-period-border gereğince $u$'nun $|u| - (n - |u|) = 2|u| - n > 0$ uzunluğunda bir kenarlığı vardır; bunu ilk kısım dışlar. Yani $2|u| \le n$ olur. $w = \text{abab}$ için boş olmayan en kısa kenarlık ab'dir ve $2 \cdot 2 = 4 = n$.
:::

::: solution exr:str-pi-changes
$k = \pi(q + 1) > 0$ olsun. $p[0:q+1]$'in $k$ uzunluğundaki kenarlığının son harfini çıkarın. Sonuç, $p[0:q]$'nun $k - 1$ uzunluğunda bir kenarlığıdır, yani $k - 1 \le \pi(q)$ olur.

Böylece her $\pi(q + 1) - \pi(q) > 0$ artışı 1'e eşittir ve artışların toplamı en çok $m - 1$'dir. Ayrıca $\pi(m) - \pi(1) = R - F$ olur; burada $R$ artışların toplamı, $F$ düşüşlerin toplamıdır. $\pi(1) = 0$ ve $\pi(m) \ge 0$ olduğundan $F \le R \le m - 1 < m$ olur. O zaman $|\pi(q + 1) - \pi(q)|$ toplamı $R + F \le 2(m - 1) < 2m$ olur.
:::

::: solution exr:str-all-periods
(a) abaabaab'nin önek fonksiyonu $(0, 0, 1, 1, 2, 3, 4, 5)$'tir. $\pi(8) = 5$, $\pi(5) = 2$, $\pi(2) = 0$ zinciri 3, 6 ve 8 periyotlarını verir.

(b) $r < n$ ve $r$, $n$'yi bölüyorsa $u = w[0:r]$ olsun. $r$ periyodu $w = u^{n/r}$ eşitliğini verir ve $n/r \ge 2$'dir. Tersine $k \ge 2$ olmak üzere $w = u^k$ olsun ve $d = |u|$ olsun. O zaman $d$ bir periyottur ve $n \ge 2d \ge r + d$ olur. @thm:str-fine-wilf gereğince $\gcd(r, d)$ bir periyottur, bu yüzden $r$ en küçük periyot olduğundan $\gcd(r, d) = r$. Yani $r$, $n$'yi bölen $d$'yi böler ve $r \le d < n$.

(c) $d = s' - s$ olsun. $0 \le i < |p| - d$ için $s + i + d$ ve $s' + i$ konumlarının ikisi de $s'$'deki geçişin içindedir, yani $p_{i+d} = t_{s+i+d} = t_{s'+i} = p_i$. Böylece $d$, $p$'nin bir periyodudur.

(d) (c) şıkkı gereğince $d = s' - s$, $p$'nin bir periyodudur. $|p| \ge d + r \ge d + r - \gcd(d, r)$ olduğundan @thm:str-fine-wilf $\gcd(d, r)$ periyodunu verir. Bu periyot en çok $r$'dir, yani $r$'ye eşittir ve $r$, $d$'yi böler.
:::

::: solution exr:str-wildcard
(a) $m_1 = |p'|$ olsun. @alg:str-kmp algoritmasıyla $p'$'nin geçişlerinin $A$ kümesini ve $p''$'nin geçişlerinin $B$ kümesini bulun ve onları doğruluk değerlerinden oluşan iki dizide işaretleyin. $s \le n - m$ kaydırması, ancak ve ancak $s \in A$ ve $s + m_1 + 1 \in B$ ise $p$'nin bir geçişidir. Boş bir $p'$ ya da $p''$ her kaydırmada geçer. Bu $O(n + m)$ adım alır.

(b) $W$, $p$ içindeki ? konumlarının kümesi olsun ve $H(s) = \sum_{j \notin W} t_{s+j} \, b^{m-1-j} \bmod q$ olsun. O zaman $H(s) = F(s) - \sum_{j \in W} t_{s+j} \, b^{m-1-j} \bmod q$ olur; burada $F(s)$ bütün pencerenin parmak izidir. @alg:str-rabin-karp içindeki yuvarlanma kuralı $F$'yi $O(1)$ adımda günceller. $j \in W$ için $b^{m-1-j}$ kuvvetleri bir kez hesaplanır ve $W$ üzerindeki toplam her pencere için $|W|$ adım alır. Sabit sayıda ? için bu $O(1)$'dir. @thm:str-rabin-karp ispatı $W$ dışındaki konumlara uygulanır, yani $(m - 1)/q$ sınırı hâlâ geçerlidir.
:::

::: solution exr:str-distinct-abab
Sıralanmış sonekler ab, abab, b, bab'dır, yani $\mathrm{sa} = (2, 0, 3, 1)$ ve $\mathrm{lcp} = (0, 2, 0, 1)$. Formül $10 - 3 = 7$ verir. Faktörler @chk:str-naive içindeki gibi a, ab, aba, abab, b, ba, bab'dır.
:::

::: solution exr:str-fine-wilf-sharp
(a) $q < p$ ve $n \ge p + q$ olsun ve $0 \le i < n - (p - q)$ olsun. $i + p < n$ ise, önce $p$ periyoduyla sonra $q$ periyoduyla, $w_i = w_{i+p} = w_{i+p-q}$ olur. Aksi hâlde $i \ge n - p \ge q$ olur ve $i - q + p < n$ olduğundan, önce $q$ periyoduyla sonra $p$ periyoduyla, $w_i = w_{i-q} = w_{i-q+p}$ olur. Böylece $p - q$ bir periyottur. Kelimenin artık $q$ ve $p - q$ periyotları vardır ve $n \ge p + q > q + (p - q)$ olur. Adımı Öklid algoritmasının çıkarmalı biçimindeki gibi yineleyin. Periyot çifti $(\gcd(p, q), \gcd(p, q))$ çiftine ulaşır, yani $\gcd(p, q)$ bir periyottur.

(b) $w = a^{q-1} b \, a^{q-1}$ olsun; uzunluğu $2q - 1 = p + q - \gcd(p, q) - 1$'dir. $q$ periyodu $i \le q - 2$ için $w_i$ ile $w_{i+q}$'yu, $p$ periyodu $i \le q - 3$ için $w_i$ ile $w_{i+q+1}$'i karşılaştırır. Bu çiftlerin hiçbiri b'nin $q - 1$ konumunu içermez, yani hepsi a çiftleridir. Böylece $p$ ve $q$ periyottur. $q \ge 2$ olduğundan kelime hem a hem b içerir, yani 1 bir periyot değildir.
:::

::: solution exr:str-lcp-range
$u = s[\mathrm{sa}[i]:]$ ve $v = s[\mathrm{sa}[j]:]$ olsun ve $L$ bu minimum olsun. $i$'den $j$'ye bütün komşular ilk $L$ harflerini paylaşıyorsa, $i$'den $j$'ye bütün sonekler aynı $L$ harfle başlar, yani $\operatorname{lcp}(u, v) \ge L$ olur. Tersine $x$, $u$ ve $v$'nin ortak öneki olsun. Sıralamada $u$ ile $v$ arasındaki her sonek $x$ ile başlar, yani her komşu çift $x$'i paylaşır ve $L \ge |x|$ olur.

Bir $x$ faktörü ancak ve ancak $\mathrm{sa}[i], \dots, \mathrm{sa}[i + k - 1]$ gibi ardışık $k$ elemanın sonekleri $x$ ile başlıyorsa en az $k$ kez geçer. İlk kısım gereğince bu ancak ve ancak $\min\{\mathrm{lcp}[i + 1], \dots, \mathrm{lcp}[i + k - 1]\} \ge |x|$ ise doğrudur. Yani $k \ge 2$ için cevap, bu minimumun $i$ üzerindeki maksimumudur ve faktör, en iyi bir $i$ için $\mathrm{sa}[i]$'de başlar. Her pencere $k - 1$ adım alır, yani bütün tarama $O(nk)$ adım alır.
:::

::: solution exr:str-rk-false
(a) $a = 0$ ve $b = 1$ ile $h_b(\text{baa}) = b^2 \bmod 11$ ve $h_b(\text{aab}) = 1$ olur. $b^2 \equiv 1 \pmod{11}$ denkleminin kökleri $b = 1$ ve $b = 10$'dur. Yani olasılık $2/11 = (m - 1)/q$'dur ve sınıra ulaşılır.

(b) $q > nm^2$ iken @thm:str-rabin-karp içindeki sınırın ikinci terimi $(n - m + 1)(m - 1)m/q < nm^2/q < 1$'dir. Yani beklenen karşılaştırma sayısı $mk + 1$'den azdır.

(c) Çıktı, ancak ve ancak en az bir yanlış eşleşme varsa yanlıştır. Markov eşitsizliği gereğince bunun olasılığı en çok yanlış eşleşmelerin beklenen sayısı kadardır. Yani en çok $(n - m + 1)(m - 1)/q$ olur.
:::

::: solution exr:str-min-rotation
$0 \le i < n$ için $(ww)[i:i+n]$ faktörü, $w[i:]$ ve ardından ikinci kopyanın ilk $i$ harfidir, yani $w[i:] \, w[0:i]$ kelimesidir. $ww$'nin sonek dizisini $O(n \log n)$ adımda kurun ve dizinin $i < n$ olan ilk $i$ elemanını alın. Bunun sonekinin $n$'den fazla harfi vardır ve ilk $n$ harfi bir dönmedir. Bir $j < n$ için $(ww)[i:] < (ww)[j:]$ ise iki sonekin ilk $n$ harfi arasında $\le$ bağıntısı vardır. Yani $i$'deki dönme en küçüklerden biridir.
:::

::: solution exr:str-common-substring
$s = x\#y$ olsun. $y$'de başlayan bir sonekte $\#$ yoktur. Yani $x$'te başlayan bir sonek ile $y$'de başlayan bir sonekin ortak önekinde $\#$ yoktur. Bu önek $y$'nin bir faktörüdür ve $\#$'den önce kaldığı için $x$'in de bir faktörüdür. Tersine ortak bir $z$ faktörü $x$'te ve $y$'de geçer ve bu konumlardaki iki sonek $z$ ile başlar. Yani en uzun ortak faktör, iki kısımdan alınan sonek çiftlerinin en büyük lcp değeridir.

Sonek dizisinin $i < j$ elemanlarındaki böyle bir çifti alın. $i$ ile $j$ arasında bir yerde farklı kısımlardan gelen iki komşu vardır. @exr:str-lcp-range alıştırması gereğince bunların lcp değeri en az çiftin lcp değeri kadardır. Yani komşulara bakmak yeterlidir. $N = |x| + |y| + 1$ ile $\mathrm{sa}$'yı $O(N \log N)$ adımda, sonra @alg:str-kasai ile $\mathrm{lcp}$'yi kurun ve komşuları tarayın.
:::

::: solution exr:str-kmp-paper
Yalın önek fonksiyonuyla tek bir harf $m - 1$ bağa yol açabilir; $p = a^{m-1} b$ örüntüsünde bir c harfinde olduğu gibi. Makale fonksiyonu inceltir: $p_k = p_q$ olduğunda $k$'ye giden bağı atlar, çünkü bu karşılaştırma yine başarısız olmak zorundadır. Bu değişiklikle tek bir harfteki bağ sayısı $m$'ye göre logaritmik olur. En kötü duruma Fibonacci kelimeleri ulaşır. Doğrudan bir sayım, $m = F_k$ harfli $f_k$ üzerinde tek bir harfin $k - 3$ bağa yol açabildiğini gösterir; bu, $\varphi = (1 + \sqrt 5)/2$ ile yaklaşık $\log_\varphi m$'dir. Toplam, @thm:str-kmp içindeki gibi hâlâ en çok $2n$'dir. İnceltme toplamı değil, tek bir harfteki gecikmeyi sınırlar.
:::

::: solution exr:str-fine-wilf-paper
$w$'nin periyotları $p$ ve $q$, uzunluğu $n \ge p + q - \gcd(p, q)$ olsun. $w$'yi $p$ periyotlu bir $f$ dizisine ve $q$ periyotlu bir $g$ dizisine genişletin. Bunlar $w$'nin $n$ teriminde uyuşur, yani makaledeki biçim $f = g$ verir. O zaman $f$'nin $p$ ve $q$ periyotları vardır, bu yüzden $\gcd(p, q)$ periyodu da vardır; $w$'nin de öyle.

Tersine $f$ ve $g$'nin $p$ ve $q$ periyotları olsun ve $n = p + q - \gcd(p, q)$ terimlik bir blokta uyuşsunlar. Bloktaki kelimenin $p$ ve $q$ periyotları vardır, yani @thm:str-fine-wilf gereğince $d = \gcd(p, q)$ periyodu vardır. Blok, $f$'nin ardışık $p$ terimini içerir ve $d$, $p$'yi böler, yani $f$'nin $d$ periyodu vardır. Aynı biçimde $g$'nin de $d$ periyodu vardır. $f$ ve $g$ ardışık $d$ terimde uyuştuğundan $f = g$ olur. Gerçek değişkenli fonksiyonlarla karşılaştırma, makaleden sonra okura bırakılmıştır.
:::

::: solution exr:str-manber-paper
$L$ ve $R$, $p$'nin aralığın sol ve sağ ucundaki soneklerle ortak öneklerinin uzunlukları olsun. Aralarındaki her sonek, @exr:str-lcp-range alıştırmasındaki argüman gereğince, sol ucun ilk $\min(L, R)$ harfiyle başlar. Bu harfler aynı zamanda $p$'nin ilk harfleridir. Yani $p$'nin orta sonekle karşılaştırılması $\min(L, R)$ konumundan başlayabilir. $L$ ve $R$ farklıysa bu tek başına $O(m + \log n)$ adım vermez. Makale, her aralığın ortasındaki sonekin iki uçla lcp değerini saklar ve yalnızca bu lcp $L$ ile $R$'nin büyüğüne eşit olduğunda karşılaştırır. O zaman $p$'nin her harfi en çok bir kez eşleşir ve her yoklama $O(1)$ başka adım ekler.
:::

::: solution exr:str-kasai-paper
En az iki kez geçen $\ell$ uzunluğunda bir faktör, komşular arasındaki her lcp değerinin en az $\ell$ olduğu, en az iki ardışık sonekten oluşan maksimal bir bloğun ortak önekidir. Yani $\ell$ için sayı, $\mathrm{lcp}[i] \ge \ell$ olan ardışık $i \ge 1$ indislerinden oluşan maksimal koşuların sayısıdır. Bir koşu ancak ve ancak $\mathrm{lcp}[i - 1] < \ell \le \mathrm{lcp}[i]$ ise $i$'de başlar. Böylece her $i \ge 1$, $\ell = \mathrm{lcp}[i - 1] + 1, \dots, \mathrm{lcp}[i]$ sayılarına 1 ekler. Bir fark dizisi bu aralıkları $O(n)$ adımda toplar. Makalede koşular sonek ağacının iç düğümleridir ve bir yığıt onları yapraklardan yukarı doğru dolaşır.
:::

::: solution exr:str-karp-rabin-paper
Pencere ve örüntü, $X, Y < 2^k$ olmak üzere $b$ tabanında $X \ne Y$ sayıları olsun. Asal sayı $|X - Y|$'yi bölerse yanlış bir eşleşme olur. Bu sayının en çok $k$ farklı asal böleni vardır. Asal, sayısı yaklaşık $M/\ln M$ olan $M$'ye kadarki asallar arasından düzgün seçilirse yanlış eşleşme olasılığı en çok yaklaşık $k \ln M / M$'dir. @thm:str-rabin-karp içinde asal sabittir ve taban rastgeledir; derecesi en çok $m - 1$ olan bir polinomun en çok $m - 1$ kökü vardır. İki sınır da “kötü seçimlerin sayısı bölü seçimlerin sayısı” biçimindedir. Onlarınki asal bölenleri, bizimki kökleri sayar.
:::

::: solution exr:str-doubling-compute
Bir sunucuda rastgele metin `SuffixArray` ile yaklaşık 7 saniye, `sort.Slice` ile 1.3 saniye ve `suffixarray.New` ile 0.17 saniye sürdü. Tekrarlanan en uzun faktörü 21 harfliydi, bu yüzden ikiye katlama $2k = 32$ turundan sonra, 5 turda durdu. İki rastgele sonek yaklaşık $\log_4 n \approx 10$ harften sonra ayrılır, bu yüzden `sort.Slice` her karşılaştırmada az harf okur. İkiye katlamadaki sayarak sıralamalar dizileri yerellikten yoksun bir sırayla okur ve bu daha pahalıya gelir.

$a^{10^6}$ için en uzun tekrar $n - 1$ harftir, yani ikiye katlama 20 tur gerektirir. Bu 2.6 saniye sürdü, çünkü bellek erişimi bu kez sıralıdır. `suffixarray.New` 0.03 saniye sürdü. `sort.Slice` her biri yaklaşık $3 \cdot 10^5$ harflik yaklaşık $2 \cdot 10^7$ karşılaştırma yapar, toplamda $10^{12}$ civarında harf. @sec:str-suffix-array kısmında olduğu gibi bu fazlasıyla yavaştır. Kütüphane yöntemi iki metinde de $O(n)$ adım alır.
:::

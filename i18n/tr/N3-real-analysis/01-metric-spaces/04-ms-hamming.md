---
title: Dizgiler ve kodlar
source: content/N3-real-analysis/01-metric-spaces/04-ms-hamming.md
source_hash: "ca05058a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\Sigma$ alfabesi üzerinde $n$ uzunluğunda bir kelime, $\Sigma$'dan $n$ harften oluşan $u = u_1 u_2 \dots u_n$ listesidir. Alfabe, İngilizcenin 26 harfi, DNA'nın dört bazı olan A, C, G ve T ya da 0 ve 1 bitleri olabilir. Bir yazım denetleyicisi, bir yazım hatasına en yakın sözlük sözcüğünü arar. Bir iletinin alıcısı, gürültülü bir kelimeye en yakın kod kelimesini arar. İkisinin de kelimeler arasında bir uzaklığa ihtiyacı vardır.

## Hamming uzaklığı

::: definition def:ms-hamming-distance (Hamming uzaklığı)
$\Sigma^n$, $\Sigma$ alfabesi üzerinde $n$ uzunluğundaki kelimelerin kümesi olsun. $\Sigma^n$ içindeki iki $u$ ve $v$ kelimesinin **Hamming uzaklığı** (Hamming distance), farklı oldukları yerlerin sayısıdır:
$$ d_H(u, v) = \#\{ i : 1 \le i \le n, \ u_i \ne v_i \} . $$
:::

::: lean def:ms-hamming-distance
:::

Örneğin $d_H(\mathtt{karolin}, \mathtt{kathrin}) = 3$, çünkü iki kelime 3, 4 ve 5. yerlerde farklıdır. Ayrıca $d_H(\mathtt{1011101}, \mathtt{1001001}) = 2$. Hamming uzaklığı $\Sigma^n$ üzerinde bir metriktir. En az 0'dır ve yalnızca kelimeler her yerde aynıysa 0'dır. Simetriktir. Üçgen eşitsizliği için üç kelime alın: $u$, $v$ ve $w$. Bir $i$ yerinde $u_i \ne w_i$ ise $u_i \ne v_i$ ya da $v_i \ne w_i$ olur, çünkü aksi hâlde $u_i = v_i = w_i$ olurdu. Böylece $u$ ile $w$'nin farklı olduğu yerlerin kümesi, iki kümenin birleşimi içinde kalır: $u$ ile $v$'nin farklı olduğu yerler ve $v$ ile $w$'nin farklı olduğu yerler. Sayarsak $d_H(u, w) \le d_H(u, v) + d_H(v, w)$ elde ederiz.

Bitler için bir resim vardır. $\{0, 1\}^n$ içindeki bir kelime, $[0, 1]^n$ küpünün bir köşesidir ve $d_H(u, v)$, $u$'dan $v$'ye giden bir yolun içerdiği küp ayrıtlarının en küçük sayısıdır (@fig:ms-hamming-cube). Her ayrıt bir biti değiştirir, bu yüzden $u$'dan $v$'ye giden bir yol en az $d_H(u, v)$ ayrıt ister. Farklı bitleri tek tek değiştirmek tam o kadar ayrıtlı bir yol verir. Bitler için $d_H(u, v) = \sum_i |u_i - v_i|$ aynı zamanda iki köşe arasında $\mathbb{R}^n$'nin taksi uzaklığı $d_1$'dir.

::: figure fig:ms-hamming-cube {fig=n3-ms-hamming-cube width=0.55}
$\{0, 1\}^3$ içindeki sekiz kelime bir küpün köşeleri olarak; bir kelimenin köşesinin koordinatları onun harfleridir. İki kelime, bir yerde farklıysa bir ayrıtla birleşir. Dolu köşeler, $\mathtt{000}$'a en çok 1 uzaklıktaki kelimelerdir ve üç ayrıttan oluşan kalın yol $d_H(\mathtt{000}, \mathtt{111}) = 3$ olduğunu gösterir.
:::

## Düzenleme uzaklığı

Hamming uzaklığı yalnızca aynı uzunluktaki kelimeleri karşılaştırır ve eksik bir harfi birçok hata olarak sayar. $\mathtt{abcdef}$ ve $\mathtt{bcdefa}$ kelimeleri altı yerin her birinde farklıdır, oysa iki düzenleme birincisini ikinciye çevirir: ilk harfi silin ve sona ekleyin. Herhangi uzunluktaki dizgiler arasında tanımlı bir uzaklık ise düzenlemeleri sayar.

Bir dizginin düzenlemesi üç işlemden biridir: bir yere bir harf eklemek, bir harfi silmek ya da bir harfi başka bir harfle değiştirmek. $\Sigma^*$, $\Sigma$ üzerindeki boş dizgi dâhil tüm sonlu dizgilerin kümesi olsun.

::: definition def:ms-edit-distance (Düzenleme uzaklığı)
$\Sigma^*$ içindeki iki $s$ ve $t$ dizgisinin **düzenleme uzaklığı** (edit distance) $d_E(s, t)$, $s$'yi $t$'ye çeviren en az düzenleme sayısıdır.
:::

Sonlu sayıda düzenleme her zaman yeter: $s$'nin tüm harflerini silin, sonra $t$'nin harflerini ekleyin. Yani $d_E(s, t)$ sonlu bir sayıdır ve uzunlukların toplamını geçmez. Düzenleme uzaklığına, onu ilk inceleyen kişinin adıyla Levenshtein uzaklığı da denir [@levenshtein1966].

::: theorem thm:ms-edit-distance (Düzenleme uzaklığı bir metriktir)
Düzenleme uzaklığı $\Sigma^*$ üzerinde bir metriktir. Uzunlukları $m$ ve $n$ olan iki $s$ ve $t$ dizgisi için
$$ |m - n| \le d_E(s, t) \le \max(m, n) , $$
ve $m = n$ için ayrıca $d_E(s, t) \le d_H(s, t)$ olur.
:::

::: proof
$s$'yi $s$'ye çevirmek için hiç düzenleme gerekmez, bu yüzden $d_E(s, s) = 0$. $s \ne t$ ise en az bir düzenleme gerekir, yani $d_E(s, t) \ge 1$. Simetri için her düzenleme bir düzenlemeyle geri alınabilir: bir ekleme bir silmeyle, bir silme bir eklemeyle, bir değiştirme bir değiştirmeyle. Böylece $s$'den $t$'ye $k$ düzenlemelik bir liste, ters sırayla geri alındığında $t$'den $s$'ye $k$ düzenlemelik bir listedir. Üçgen eşitsizliği için $r$'den $s$'ye bir en kısa düzenleme listesinin ardından $s$'den $t$'ye bir en kısa listeyi uygulayın. Bu, $r$'den $t$'ye $d_E(r, s) + d_E(s, t)$ düzenlemelik bir listedir ve en kısa liste ondan uzun değildir.

Her düzenleme uzunluğu en çok 1 değiştirir, bu da alt sınırı verir. Üst sınır için $m \le n$ olsun: $s$'nin, $t$'nin ilk $m$ harfinden farklı olan harflerini değiştirin, sonra $t$'nin son $n - m$ harfini ekleyin. Bu en çok $m + (n - m) = n$ düzenleme ister. $m = n$ için farklı harfleri değiştirmek $d_H(s, t)$ düzenleme ister.
:::

## Düzenleme uzaklığını hesaplamak

Bütün düzenleme listelerini denemek uzun sürerdi. İki dizginin başlangıçları arasındaki uzaklıkların bir tablosu daha iyi sonuç verir. $s = a_1 \dots a_m$ ve $t = b_1 \dots b_n$ olsun. $D(i, j)$, $s$'nin ilk $i$ harfinden $t$'nin ilk $j$ harfine düzenleme uzaklığı olsun. O zaman $D(i, 0) = i$ ve $D(0, j) = j$ olur, çünkü yalnızca silmeler ya da yalnızca eklemeler işe yarar. $i, j \ge 1$ için
$$ D(i, j) = \min \big( D(i - 1, j - 1) + [a_i \ne b_j], \ D(i - 1, j) + 1, \ D(i, j - 1) + 1 \big) , $$ {#eq:ms-edit-recursion}
burada $[a_i \ne b_j]$, harfler farklıysa 1, aynıysa 0'dır.

::: proposition prop:ms-edit-recursion (Düzenleme uzaklığının özyinelemesi)
$D(i, j)$ sayıları @eq:ms-edit-recursion bağıntısını sağlar.
:::

::: proof
$s_i$ ve $t_j$, $s$'nin ilk $i$ harfi ve $t$'nin ilk $j$ harfi olsun. Sağ taraf en az $D(i, j)$ kadardır. İlk terimi elde etmek için $s_{i-1}$'i $a_i$ harfinin önünde $t_{j-1}$'e çevirin, sonra $a_i$ ile $b_j$ farklıysa $a_i$'yi $b_j$ ile değiştirin. İkincisini elde etmek için $a_i$'yi silin ve $s_{i-1}$'i $t_j$'ye çevirin. Üçüncüsünü elde etmek için $s_i$'yi $t_{j-1}$'e çevirin ve sona $b_j$'yi ekleyin.

Diğer eşitsizlik için, $s_i$'den $t_j$'ye bir en kısa düzenleme listesi alın ve son harf $a_i$'yi bu listede izleyin. Üç durum olabilir. $a_i$ bir adımda siliniyorsa, o silmeyi ve o harfin tüm değiştirmelerini listeden çıkarın. Geriye kalan liste, $s_{i-1}$'i en az bir düzenleme daha azıyla $t_j$'ye çevirir, yani $D(i, j) \ge D(i - 1, j) + 1$. $a_i$, $t_j$'nin son harfi olarak kalıyorsa, diğer harflerin düzenlemeleri $s_{i-1}$'i $t_{j-1}$'e çevirir. $a_i \ne b_j$ ise liste $a_i$'yi ayrıca en az bir kez değiştirir. Bu yüzden $D(i, j) \ge D(i - 1, j - 1) + [a_i \ne b_j]$. $a_i$ kalıyor ama son harf olarak değilse, $b_j$ onun arkasına eklenmiş bir harften gelir. O eklemeyi ve o harfin değiştirmelerini çıkarınca kalan liste $s_i$'yi $t_{j-1}$'e çevirir, yani $D(i, j) \ge D(i, j - 1) + 1$. Her durumda $D(i, j)$ en az sağ taraf kadardır.
:::

Özyineleme tabloyu satır satır doldurur ve her eleman önceki üç elemandan elde edilir. Bu, Wagner ve Fischer'in yöntemidir [@wagner1974] ve dinamik programlamanın bir örneğidir.

::: algorithm alg:ms-edit-distance (Tabloyla düzenleme uzaklığı)
1. girdi: $s = a_1 \dots a_m$ ve $t = b_1 \dots b_n$ dizgileri
2. $i = 0, \dots, m$ için $D(i, 0) = i$ olsun; $j = 0, \dots, n$ için $D(0, j) = j$ olsun
3. $i = 1, \dots, m$ için
4. | $j = 1, \dots, n$ için
5. | | $D(i, j)$'yi @eq:ms-edit-recursion ile belirleyin
6. $D(m, n)$'yi döndürün
:::

Tabloda $(m + 1)(n + 1)$ eleman vardır ve her biri sabit sayıda adım tutar, bu yüzden iş $mn$ ile orantılıdır. Aşağıdaki Go fonksiyonu algoritmayı izler. $s$ ve $t$ dizgilerini Go'nun harfleri olan rune'ların `a` ve `b` listeleri olarak okur, böylece `a[i-1]` $a_i$ olur:

```go file=examples/N3/editdist/editdist.go region=table
// D[i][j] is the distance from the first i letters of a
// to the first j letters of b.
D := make([][]int, m+1)
for i := range D {
    D[i] = make([]int, n+1)
    D[i][0] = i // delete i letters
}
for j := 0; j <= n; j++ {
    D[0][j] = j // insert j letters
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        sub := D[i-1][j-1]
        if a[i-1] != b[j-1] {
            sub++ // substitute the last letter
        }
        del := D[i-1][j] + 1 // delete the last letter of a
        ins := D[i][j-1] + 1 // insert the last letter of b
        D[i][j] = min(sub, del, ins)
    }
}
return D[m][n]
```

Paketin testleri $d_E(\mathtt{kitten}, \mathtt{sitting}) = 3$ gibi bilinen değerleri kontrol eder. Ayrıca bir metriğin üç kuralını ve @thm:ms-edit-distance içindeki sınırları, $\{\mathtt{a}, \mathtt{b}, \mathtt{c}\}$ alfabesi üzerindeki binlerce rastgele dizgide kontrol eder.

::: example ex:ms-edit-table (Flaw'dan lawn'a)
$s = \mathtt{flaw}$ ve $t = \mathtt{lawn}$ için tabloda $s$'nin her başlangıcı için bir satır, $t$'nin her başlangıcı için bir sütun vardır:

| | $\varnothing$ | l | a | w | n |
| --- | --- | --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 | 3 | 4 |
| f | 1 | 1 | 2 | 3 | 4 |
| l | 2 | 1 | 2 | 3 | 4 |
| a | 3 | 2 | 1 | 2 | 3 |
| w | 4 | 3 | 2 | 1 | 2 |

Örneğin a satırı ile a sütunundaki eleman $D(2, 1) + 0 = 1$'dir, çünkü harfler aynıdır: $\mathtt{fl}$'yi bir silmeyle $\mathtt{l}$'ye çevirin ve $\mathtt{a}$'yı tutun. Son eleman $d_E(\mathtt{flaw}, \mathtt{lawn}) = 2$'dir: $\mathtt{f}$'yi silin ve bir $\mathtt{n}$ ekleyin. İki kelimenin Hamming uzaklığı 4'tür, çünkü her yerde farklıdırlar.
:::

## Hataları düzelten kodlar

Gürültülü bir hat $\{0, 1\}^n$ içindeki kelimeleri gönderir ve bazen bir biti ters çevirir. Ters çevrilen bitleri bulup düzeltmek için gönderen yalnızca bazı kelimeleri, yani kod kelimelerini kullanır ve alıcı aldığı her kelimeyi en yakın kod kelimesiyle değiştirir. $n$ uzunluğunda bir [ikili kod]{.idx}, en az iki kelimesi olan bir $C \subseteq \{0, 1\}^n$ kümesidir ve [en küçük uzaklığı]{.idx}, iki farklı kod kelimesi arasındaki en küçük Hamming uzaklığıdır.

::: proposition prop:ms-code-corrects (Hataları düzelten kodlar)
$C$, en küçük uzaklığı en az $2e + 1$ olan bir ikili kod olsun. Bir $c$ kod kelimesi gönderilir ve en çok $e$ bit ters çevrilirse, $c$ alınan kelimeye en yakın tek kod kelimesidir.
:::

::: proof
$r$ alınan kelime olsun, yani $d_H(c, r) \le e$. Diğer her $c'$ kod kelimesi için üçgen eşitsizliği şunu verir:
$$ d_H(c', r) \ge d_H(c', c) - d_H(c, r) \ge (2e + 1) - e = e + 1 > d_H(c, r) . $$
:::

::: lean prop:ms-code-corrects
:::

İspat yalnızca üçgen eşitsizliğini kullanır, bu yüzden her metrik uzayda geçerlidir. İyi bir kodun büyük bir en küçük uzaklığa ve çok sayıda kod kelimesine ihtiyacı vardır. Sonraki teorem bu iki hedefin birbiriyle çatıştığını gösterir.

::: theorem thm:ms-packing-bound (Paketleme sınırı)
$C$, $n$ uzunluğunda ve en küçük uzaklığı en az $2e + 1$ olan bir ikili kod olsun. O zaman
$$ |C| \cdot \sum_{i=0}^{e} \binom{n}{i} \le 2^n . $$
:::

::: proof
Her $c$ kod kelimesi için $S_c$, $d_H(c, u) \le e$ olan $u$ kelimelerinin kümesi olsun. $c$'ye $i$ uzaklıktaki bir kelime ondan $i$ yerden oluşan bir kümede farklıdır ve $i$ yerden oluşan her küme böyle tek bir kelime verir. Yani $S_c$ kümesinde $\sum_{i=0}^{e} \binom{n}{i}$ kelime vardır. Farklı kod kelimeleri için $S_c$ kümeleri ayrıktır: $S_c \cap S_{c'}$ içinde bir $u$ kelimesi olsaydı $d_H(c, c') \le d_H(c, u) + d_H(u, c') \le 2e$ olurdu. Böylece kümeler birlikte $\{0, 1\}^n$ içinden $|C| \sum_{i \le e} \binom{n}{i}$ farklı kelime içerir ve $\{0, 1\}^n$'de $2^n$ kelime vardır.
:::

Tek hata için, yani $e = 1$ için, sınır $|C|(n + 1) \le 2^n$ olur, yani $n = 7$ için $|C| \le 16$. Sınıra ulaşan koda mükemmel denir: o zaman $S_c$ kümeleri tüm kelimeleri örter ve alınan her kelime tek bir kod kelimesine en çok $e$ uzaklıktadır. Hamming, 7 uzunluğunda 16 kelimeli mükemmel bir kod buldu [@hamming1950]; bu kod @exr:ms-hamming-perfect alıştırmasında kontrol edilir.

::: check chk:ms-hamming
1. $d_H(\mathtt{10110}, \mathtt{01100})$ ve $d_E(\mathtt{10110}, \mathtt{01100})$ değerlerini hesaplayın.
2. @alg:ms-edit-distance algoritmasının tablosuyla $d_E(\mathtt{abc}, \mathtt{ca})$ değerini hesaplayın.
3. Paketleme sınırı, bir hatayı düzelten 5 uzunluğundaki kodlar için ne verir? 2 kelimeli böyle bir kod bulun.
:::

## A1'in Hamming kodu {#sec:ms-hamming-link link=A1}

A1, Hamming'in kodunu iki elemanlı cisim üzerinde bir [[null-space]] olarak kurar (@alg:hamming) ve en küçük uzaklığının 3 olduğunu gösterir. Bu yüzden paketleme sınırı eşitlikle sağlanır: $16 \cdot (1 + 7) = 2^7$. A1'deki sendrom, ters çevrilen biti doğrudan söyler, böylece alıcı en yakın kod kelimesini, alınan kelimeyi 16 kelimenin hepsiyle karşılaştırmadan bulur.

---
title: Catalan nesneleri
source: content/D11-olympiad-combinatorics/07-bijections/02-bij-catalan.md
source_hash: "4a08ce94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 7, [[catalan-number|Catalan sayısı]] $C_n$'yi $n$ düğümlü ikili ağaçların sayısı olarak tanımlamıştı (@def:catalan-number). Aynı bölüm, $C_n$'nin uzunluğu $2n$ olan Dyck yollarını (@prop:gf-dyck-count), $n + 1$ çarpanlı bir çarpımın parantezlenişlerini ve $n + 2$ köşeli dışbükey bir çokgenin üçgenlemelerini (@prop:gf-triangulations) de saydığını göstermişti. Her ispat, bir nesneyi aynı aileden daha küçük iki nesneye ayırdı ve @eq:gf-catalan-rule indirgeme bağıntısını buldu. Bu bağıntı sayıların eşit olduğunu ispatlar ama hangi yolun hangi üçgenlemeye karşılık geldiğini söylemez. Bu kısım doğrudan eşlemeler verir, sonra Dyck yollarını hiçbir indirgeme bağıntısı kullanmadan sayar.

## Dört aile, tek nesne

Köşeleri çevresinde sırayla $0, 1, \dots, n + 1$ olan dışbükey bir çokgen alın ve $0$'dan $n + 1$'e giden kenara taban deyin. Bir üçgenlemede taban tek bir üçgenin içinde yer alır. Bu üçgenin üçüncü köşesine $k$ deyin. Üçgen, sol tarafında $0, 1, \dots, k$ çokgenini, sağ tarafında $k, \dots, n + 1$ çokgenini ayırır. Öbür üçgenler bu iki küçük çokgeni üçgenler. İki köşeli bir çokgen, üçgeni olmayan tek bir kenardır.

Tabandaki üçgeni bir ikili ağacın köküne gönderin. Sol alt ağacı sol çokgenin ağacı, sağ alt ağacı sağ çokgenin ağacıdır. Bu, açılış resmindeki dual ağaçtır. Her üçgen bir düğüm verir, bu yüzden $n + 2$ köşeli bir çokgenin üçgenlemesi $n$ düğümlü bir ağaç verir. Ters eşleme önce kökü okur. Sol alt ağacın $\ell$ düğümü varsa tabandaki üçgenin üçüncü köşesi $k = \ell + 1$ olur ve iki alt ağaç, $0, \dots, k$ ile $k, \dots, n + 1$ çokgenlerinin üçgenlemelerini verir. Her iki eşleme de $n$ üzerinden tümevarımla ilerler ve her biri ötekini geri alır.

Parantezlemeler de aynı resme uyar. $a, b, c, \dots$ harflerini $0$'dan $1$'e, $1$'den $2$'ye, böyle devam ederek $n$'den $n + 1$'e giden kenarlara yazın. Sonra küçük üçgenlerden tabana doğru çıkın: bir üçgenin sol ve sağ kenarlarında $X$ ve $Y$ çarpımları varsa üçüncü kenarına $(XY)$ yazın. Her köşegen, ayırdığı kenarlardaki harflerin çarpımını alır ve taban, bütün çarpımın bir parantezlenişini alır. Bu, D1 Bölüm 7'deki ağaçlardan parantezlemelere giden eşlemedir ve ağacın yaprakları çokgenin kenarlarındadır. @fig:bij-catalan-family dört ailenin hepsini $n = 3$ için, eşlemelerle birbirine karşılık gelen sütunlarda gösteriyor.

::: figure fig:bij-catalan-family {fig=d11-bij-catalan-family}
$n = 3$ için her türden beş Catalan nesnesi. Her sütunda uzunluğu 6 olan bir Dyck yolu, onun ikili ağacı, $abcd$ için parantezlenişi ve bir beşgenin üçgenlemesi bulunur. Her beşgenin köşeleri sol alttan saat yönünde $0, 1, 2, 3, 4$'tür ve taban alttaki kenardır.
:::

Bir eşleme aynı zamanda bir algoritmadır ve bir program onu bütün küçük durumlarda kontrol edebilir. `examples/D11/catalan` programı bir Dyck kelimesinin ağacını, bir ağacın üçgenlemesini ve bir üçgenlemenin ağacını kurar. Merkezî adımı, @prop:gf-dyck-count ispatındaki gibi, bir Dyck kelimesini eksene ilk dönüşünde keser:

```go file=examples/D11/catalan/catalan.go region=parse
if w == "" {
    return nil
}
h := 0
for i, c := range w {
    if c == 'U' {
        h++
    } else {
        h--
    }
    if h == 0 { // the first return: w = U w[1:i] D w[i+1:]
        return &Tree{L: Parse(w[1:i]), R: Parse(w[i+1:])}
    }
}
```

Testler uzunluğu 20 olan 16796 Dyck kelimesinin hepsini tarar. Her kelime için ağacın kelimeyi geri verdiğini, üçgenlemenin $n$ üçgeni ve birbirini kesmeyen köşegenleri olduğunu kontrol ederler. Ayrıca hiçbir üçgenlemenin iki kez çıkmadığını ve üçgenlemenin aynı ağacı geri verdiğini kontrol ederler.

## Devir lemması

Bölüm 5, bir çember üzerindeki toplamı 1 olan tam sayılar için bir devir lemması ispatlamıştı: tek bir başlangıç yalnızca pozitif kısmi toplamlar verir (@lem:php-cycle). Bütün sayılar en çok 1 olduğunda aynı argüman, her pozitif toplam için iyi başlangıçları sayar.

$x_0, x_1, \dots, x_{m-1}$, bir çember üzerindeki tam sayılar olsun ve indisler $m$ modülünde alınsın. $m$ kısmi toplamın $x_s$, $x_s + x_{s+1}$, ..., $x_s + \dots + x_{s+m-1}$ hepsi pozitifse $s$ başlangıcı iyidir. $P_0 = 0$ ve $P_j = x_0 + \dots + x_{j-1}$ olsun. Bunu bütün tam sayı $j$ değerlerine $P_{j+m} = P_j + k$ ile genişletin; burada $k$, $x_i$'lerin toplamıdır. Bölüm 5'teki gibi, $s$'den başlayan kısmi toplamlar $j = 1, \dots, m$ için $P_{s+j} - P_s$'dir. @fig:bij-cycle-lemma, $m = 7$ ve $k = 3$ olan bir dizi için $P_0, P_1, P_2, \dots$ yürüyüşünü çiziyor.

::: figure fig:bij-cycle-lemma {fig=d11-bij-cycle-lemma}
$1, -1, 1, 1, -1, 1, 1$ dizisinin kısmi toplamlarının yürüyüşü, çemberin etrafında iki kez alınmış. Bir turdan sonra yürüyüş 3 birim daha yüksektedir. İyi başlangıçlar $s = 2, 5, 6$'dır; bunlar ilk turda yürüyüşün kendi seviyesinde son kez bulunduğu yerlerdir. Kesikli çizgiler, yürüyüşün her birinin üstünde kaldığını gösterir.
:::

::: theorem thm:bij-cycle-lemma (Devir lemması)
$x_0, \dots, x_{m-1}$, bir çember üzerinde her biri en çok 1 olan ve toplamı $k \ge 1$ olan tam sayılar olsun. O zaman $m$ başlangıçtan tam $k$ tanesi iyidir [@dvoretzky1947].
:::

::: proof
Bir $s$ başlangıcı, ancak ve ancak bütün $t > s$ için $P_t > P_s$ ise iyidir. $s < t \le s + m$ için koşul tanımın kendisidir. Daha büyük $t$ için koşul $t$ üzerinden tümevarımla çıkar, çünkü $P_t = P_{t-m} + k > P_{t-m}$ ve $t - m > s$. Bu yüzden bütün tam sayı $s$ değerlerini başlangıç sayabiliriz ve $s$ ile $s + m$ başlangıçları birlikte iyidir.

$k \ge 1$ olduğundan $P_{j+m} = P_j + k$ ile yürüyüş sağa doğru $+\infty$'a, sola doğru $-\infty$'a ıraksar. Bu yüzden her $v$ tam sayısı için $P_t \le v$ olan $t$ indislerinin kümesi boş değildir ve bir en büyük elemanı vardır. Ona $t(v)$ deyin. O zaman $P_{t(v)+1} > v$ ve bir adım en çok 1 yükselir, bu yüzden $P_{t(v)} \ge P_{t(v)+1} - 1 \ge v$. Dolayısıyla $P_{t(v)} = v$ ve bütün $t > t(v)$ için $P_t > v$. Yani $t(v)$ iyi bir başlangıçtır. Tersine, $s$ iyi bir başlangıçsa $s$, $P_t \le P_s$ olan son indistir, yani $s = t(P_s)$.

Demek ki iyi başlangıçlar, her tam sayı $v$ için bir tane olmak üzere $t(v)$ indisleridir. Farklı seviyeler farklı başlangıçlar verir ve $t(v) < t(v + 1)$, çünkü $P_t \le v$ ise $P_t \le v + 1$. Ayrıca $t(v + k) = t(v) + m$, çünkü $m$ adım sonra yürüyüş $k$ kadar yukarı kaymış aynı yürüyüştür. $t(v_0)$, $t(v_0) \ge 0$ olan en küçük iyi başlangıç olsun. O zaman $t(v_0 - 1) < 0$, bu yüzden $t(v_0 + k - 1) = t(v_0 - 1) + m < m$, oysa $t(v_0 + k) = t(v_0) + m \ge m$. Böylece $0, 1, \dots, m - 1$ aralığındaki iyi başlangıçlar tam olarak $t(v_0), \dots, t(v_0 + k - 1)$'dir ve bunlar $k$ tanedir.
:::

Her $x_i$'nin en çok 1 olması koşulu bir kez kullanıldı: $P_{t(v)+1}$'den $P_{t(v)}$'ye inen adımda. Bu koşul atılamaz: $3, -1$ dizisinin toplamı 2'dir ama yalnızca 0 başlangıcı iyidir. $k = 1$ toplamı için koşul gerekmez ve teorem @lem:php-cycle olur.

## İyi kelimeleri saymak

Devir lemması tek bir çember üzerindeki iyi başlangıçları sayar. İyi kelimeleri saymak için, Bölüm 6'daki gibi, ikilileri sayarız.

::: proposition prop:bij-good-words (Kısmi toplamları pozitif olan kelimeler)
$a > b \ge 0$ olsun. $a$ tane $+1$ ve $b$ tane $-1$ harfi olan $\binom{a+b}{a}$ kelimeden tam olarak
$$ \frac{a - b}{a + b} \binom{a + b}{a} $$
tanesinin bütün kısmi toplamları pozitiftir.
:::

::: proof
$m = a + b$ olsun ve bütün kısmi toplamları pozitif olan, yani 0 başlangıcı iyi olan bir kelimeye iyi deyin. $(x, s)$ ikililerini sayın; burada $x$, $a$ tane $+1$ ve $b$ tane $-1$ harfi olan bir kelime, $s$ ise $x$'in bir çember üzerinde okunuşunun iyi bir başlangıcıdır. Her kelimenin toplamı $a - b \ge 1$'dir, bu yüzden @thm:bij-cycle-lemma gereğince $(a - b) \binom{a+b}{a}$ ikili vardır.

$(x, s)$ ikilisini $y = x_s x_{s+1} \cdots x_{s+m-1}$ kelimesine, yani $x$'in $s$'den başlayan döndürmesine gönderin. O zaman $y$ iyidir. İyi bir $y$ kelimesi ve $0, \dots, m - 1$ aralığındaki her $s$ için, $s$'den başlayan döndürmesi $y$ olan tek bir $x$ kelimesi vardır ve $s$ bu $x$'in iyi bir başlangıcıdır. Yani eşleme iyi kelimelerin üzerine $m$'ye 1'dir ve iyi kelimelerin sayısı $(a - b) \binom{a+b}{a} / m$'dir.
:::

İspat, bir kelimenin $m$ döndürmesinin farklı olup olmadığını hiç sormaz. $+1, +1, -1, +1, +1, -1$ kelimesinin yalnızca üç farklı döndürmesi vardır, ama ikililerin sayısı yine doğrudur, çünkü ikililer yalnızca döndürülmüş kelimeyi değil $s$ başlangıcını da kaydeder. Önerme, D1 Bölüm 3'teki oy sayımı teoremidir (@thm:ballot): $A$'nın kesin olarak önde kaldığı bir oy sayımı iyi bir kelimedir ve $A$ için verilen oy $+1$ ile yazılır. D1 bunu yansıma ilkesiyle ispatlamıştı. Devir lemması ikinci bir ispat verir ve yansımanın bulunmadığı, başka büyüklükte adımlara da genişler.

::: example ex:bij-catalan-rotation (Catalan sayıları döndürmeyle)
$a = n + 1$ ve $b = n$ alın. İyi bir kelime $+1$ ile başlar ve geri kalanının kısmi toplamları en az 0, toplamı 0'dır. Yani geri kalanı, $U$ için $+1$ ve $D$ için $-1$ ile uzunluğu $2n$ olan bir Dyck yoludur ve her Dyck yolu bir kez ortaya çıkar. @prop:bij-good-words gereğince
$$ C_n = \frac{1}{2n + 1} \binom{2n + 1}{n} = \frac{1}{2n + 1} \cdot \frac{(2n + 1)!}{n! \, (n + 1)!} = \frac{1}{n + 1} \binom{2n}{n} . $$
Bu, üreteç fonksiyonundan ve D1'in yansımasından sonra, Catalan formülü @thm:catalan-formula için üçüncü bir ispattır. $n = 2$ için $\binom{5}{2} = 10$ kelime, her biri 5 döndürmeden oluşan 2 sınıfa ayrılır ve iyi kelimeler $+1 +1 -1 +1 -1$ ile $+1 +1 +1 -1 -1$'dir; bunlar önüne $+1$ konmuş $UDUD$ ve $UUDD$ Dyck yollarıdır.
:::

Aynı sayım, her düğümün $r$ çocuğu olduğu ağaçlar için de işe yarar. Ağacı sabit bir sırayla okuyun ve her yaprak için $1$, her iç düğüm için $1 - r$ yazın. Toplam 1'dir ve iyi bir başlangıç, her döndürme sınıfından bir ağaç seçer. @exr:bij-ternary bunu $r = 3$ için yapar. G. N. Raney devir lemmasını bu biçimde, bir kuvvet serisinin tersinin katsayılarını bulmak için kullandı [@raney1960].

::: check chk:bij-catalan
1. @fig:bij-catalan-family içinde $UUDDUD$ yolunun üçgenlemesini bulun ve 0'dan 2'ye giden kenarın $(ab)$ çarpımını taşıdığını kontrol edin.
2. $1, 1, -1, 1, -1, 1$ dizisinin iyi başlangıçlarını bulun ve @thm:bij-cycle-lemma teoremini kontrol edin.
3. Dört tane $+1$ ve iki tane $-1$ harfi olan kaç kelimenin bütün kısmi toplamları pozitiftir? Hepsini yazın.
:::

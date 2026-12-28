---
title: Kısa bir Cook-Levin teoremi
source: content/D14-computational-complexity/02-np-revisited/02-npcr-short.md
source_hash: "357a596e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:ckl-cook-levin için verilen ispat bir tablo yazar: $T$ adımın her birinde, erişilebilir her hücrenin içeriği. Bunun için yaklaşık $T^2$ değişken gerekir. Ama bir adımda yalnızca kafaların altındaki hücreler değişir ve formül, ötekilerin her kopyasının bedelini öder.

Bu yüzden her adım için yalnızca makinenin gördüğünü yazarız. Makinenin okuduğu bir sembol, kafa bu hücrede son kez bulunduğunda yazılmıştır. Bunun ne zaman olduğunu bilmemiz gerekir ve habersiz bir makine için bunu önceden biliriz. S. A. Cook 1988'de bunu, uzunluğu $T \log T$'ye yakın formüller yazmak için kullandı [@cook1988]. @fig:npcr-sizes iki büyüklüğü karşılaştırır.

::: figure fig:npcr-sizes {fig=d14-npcr-sizes width=0.8}
$T^2$ ve $T \log T$ sayıları, $10^2$ ile $10^8$ arasındaki $T$ değerleri için, logaritmik eksenlerde.
:::

## Kabul eden yol nedir?

$N$, geçiş fonksiyonları $\delta_0$ ve $\delta_1$ olan nondeterministik bir makine olsun (@sec:tihi-ntime). Şimdiki durum ve semboller için $\delta_0$ ile $\delta_1$ farklı şeyler yapıyorsa, bu adıma *tahmin adımı* denir. Öteki adımlarda seçimin bir etkisi yoktur. Bundan sonra $N$'nin $x$ üzerindeki bir *yolu*, tahmin adımı olmayan her adımda $0$ seçimini yapar ve $N$ durduğunda biter. Böylece deterministik bir makinenin tek bir yolu vardır. Sabit uzunlukta bir $y$ kelimesini tahmin edip onu denetleyen bir makinenin de, denetimden geçen her $y$ için tek bir kabul eden yolu vardır.

::: lemma lem:npcr-timetable (Zaman çizelgesi olan nondeterministik bir makine) {lean="none: no such machines in Mathlib"}
Her nondeterministik $N$ makinesi için, iki çalışma şeridi olan, $1, 2, 3, \dots$ turlarında sonu olmadan çalışan ve aşağıdaki özellikleri taşıyan nondeterministik bir $Z$ makinesi vardır.

1. $r$ turundan sonra $Z$'nin durumu, $N$'nin $r$ adımdan sonraki durumunu ya da $N$ durmuşsa $N$'nin cevabını tutar. $r$ turunun sabit bir adımındaki seçim, $N$'nin $r$ adımındaki seçimidir ve yalnızca bu adım $Z$'nin bir tahmin adımı olabilir. Böylece $N$'nin yolları $Z$'nin yollarına birebir karşılık gelir.
2. İlk $r$ tur $L(r) = O(r (1 + \log r))$ adım sürer. Kafaların $s$ adımdan sonraki konumları yalnızca $n$'ye ve $s$'ye bağlıdır.
3. $n$, $r$ ve $s$'nin ikilik yazılışlarından $L(r)$ ve $s$ adımından önceki konumlar hesaplanabilir. Ayrıca her çalışma şeridi için, $s$'den önce kafasının aynı hücrede bulunduğu son adım da hesaplanabilir. Bütün bunlar $\log(n + 2) + \log(r + s + 1)$ cinsinden polinom zaman alır.
:::

::: proof
*1 ve 2.* $Z$, @lem:tihi-zones içindeki bölgeli simülasyonu $N$ için yapsın. $1$ turu, $0$ hücresini ve $0$ bölgelerini kuran sabit sayıda adımla başlar. Bir sonraki adımda ve her $r \geq 2$ turunun ilk adımında $Z$ makinesi, $N$'nin $0$ hücresindeki sembollerini okur ve kendi seçimine göre $N$'nin $\delta_0$ ya da $\delta_1$ fonksiyonunun söylediğini yapar. Yeni durumu ve kafaların hareketlerini kendi durumunda tutar. Böylece $Z$'nin iki geçiş fonksiyonu bu adımda ancak ve ancak bu adım $N$'nin bir tahmin adımı ise farklıdır. Öteki bütün adımlar bölgeleri kurar ya da blokları taşır ve bunların geçişleri her iki seçim için aynıdır. Habersizlik ve zaman için sınır @lem:tihi-zones içinde ispatlanmıştır ve o ispat, $N$'nin sonraki adımının biricik olduğunu kullanmaz.

*3.* Bir $t$ turunun tipi, $t$'yi bölen en büyük $2^\nu$ kuvvetinin hangisi olduğunu ve $t$'nin $2$'nin bir kuvveti olup olmadığını söyler. Aynı tipteki turlar çalışma kafalarını, $0$ hücresinden başlayarak, aynı biçimde hareket ettirir. Böyle bir tur $O(1 + \nu)$ koşudan oluşur ve bir koşuda her kafa ya yerinde kalır ya da her adımda bir hücre olmak üzere tek bir yönde gider. Koşuların uçları açık sayılardır. Bu yüzden $L(r)$ ve konumlar, @cor:tihi-timetable içinde olduğu gibi, $O(\log r)$ ve $O(\log s)$ terimli açık toplamlardır.

$s$ adımı $t$ turunda bulunsun ve bir çalışma kafası $q$ hücresinde olsun. $q$'ya daha önceki son uğrama, $t$ turunda ya da daha önceki bir turdadır. Bir tipin bütün turları aynı hücrelere uğrar, bu yüzden her tip için yalnızca $t$'den önceki son tur önemlidir. Her birinde $O(\log t)$ koşu olan $O(\log t)$ tip vardır ve her koşu için bir karşılaştırma ve bir çıkarma, koşunun $q$'ya uğrayıp uğramadığını ve ne zaman uğradığını verir. Bu zamanların en geç olanı cevaptır.
:::

::: example ex:npcr-snapshots (Gidip gelen bir makine)
Küçük bir habersiz makinenin bölgelere ihtiyacı yoktur. $N_{3,5}$ makinesi, $3$'ün ya da $5$'in katlarının ikilik yazılışlarını kabul eder; başta sıfırlara izin verilir. Her iki kafa $x$'in $n$ harfi üzerinden sağa gider ve bu sırada $N_{3,5}$, $n$ harfli bir $y$ kelimesini tahmin edip çalışma şeridine yazar. $x$'in arkasındaki boş hücrede bir $d$ çarpanını tahmin eder; burada $0$ seçimi $3$, $1$ seçimi $5$ demektir. Sonra kafalar geri gider ve durum, $d \cdot y$ çarpmasının eldesini basamak basamak tutar. $d \cdot y$'nin bir basamağı $x$'in basamağı değilse ya da sonda bir elde varsa, $N_{3,5}$ reddeder.

Bu $2n + 2$ adım sürer. $x = 110$, yani $6 = 3 \cdot 2$ sayısı için, kabul eden tek yol $y = 010$ ve $d = 3$ tahminini yapar.

| Adım | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Durum | tahmin | tahmin | tahmin | tahmin | $3$, elde $0$ | $3$, elde $0$ | $3$, elde $1$ | $3$, elde $0$ |
| Girdi | $1$ | $1$ | $0$ | boş | $0$ | $1$ | $1$ | boş |
| Çalışma | boş | boş | boş | boş | $0$ | $1$ | $0$ | boş |
| Seçim | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |

$5$, $6$ ve $7$ adımlarındaki çalışma sembolleri $3$, $2$ ve $1$ adımlarında yazılmıştır. Öteki bütün adımlarda kafa yeni bir hücre görür. @fig:npcr-snapshots bunu gösterir. Oklar, uzunluğu $3$ olan bütün $x$'ler için aynıdır. $x = 1111$, yani $15$ sayısı için iki kabul eden yol vardır, $x = 111$ için ise hiç yoktur.
:::

::: figure fig:npcr-snapshots {fig=d14-npcr-snapshots width=0.95}
Üstte, $n = 3$ için $N_{3,5}$'in iki kafasının sekiz adımın her birinden önceki konumu. Altta, $x = 110$ için sekiz anlık görüntü. Bir ok, bir anlık görüntüden, çalışma kafasının aynı hücrede bulunduğu daha önceki son adıma gider.
:::

Bir *anlık görüntü* bu tablonun bir sütunudur: durum, bütün kafaların altındaki semboller ve seçim. Sabit bir makine için bir anlık görüntü $w$ bitlik bir kelimedir; burada $w$ bir sabittir.

## Sınırlı sayıda değişkenli koşullar

Formül, sınırlı sayıda bit üzerindeki koşulların bir listesi olacak. Her birine, biricikliği kaybetmeden, üç literalli tümceler olarak ihtiyacımız var.

::: lemma lem:npcr-determined (3-CNF olarak bir koşul) {lean="none: tested in the program"}
$g$, $m \geq 1$ değişkenli bir Boole fonksiyonu olsun. Bu değişkenlerde ve $2^m - 1$ yeni değişkende, en çok üç literalli $3 \cdot 2^m - 3$ tümce vardır ve bunlar şu özelliği taşır. $g(v) = 1$ ise, yeni değişkenler için değerlerin tek bir seçimi bütün tümceleri doğru yapar. $g(v) = 0$ ise, hiçbir seçim bunu yapmaz.
:::

::: proof
$g$'nin *karar ağacını* alın: kökte $v_1$'i, onun altında $v_2$'yi soran ve böyle devam eden, yüksekliği $m$ olan tam ikili ağaç. Bir yaprak $g$'nin değerini tutar. $2^m - 1$ iç düğümün her biri yeni bir $u$ değişkeni alır; bu değişken, o düğümden ulaştığımız değer olacaktır. Düğüm $v$'yi soruyorsa ve alttaki düğümlerin değerleri $a$ ($v = 1$ için) ve $b$ ($v = 0$ için) ise, dört tümce yazarız:
$$ \neg v \vee \neg a \vee u, \qquad \neg v \vee a \vee \neg u, \qquad v \vee \neg b \vee u, \qquad v \vee b \vee \neg u . $$ {#eq:npcr-choose}
Bunlar, $v = 1$ ise $u = a$, $v = 0$ ise $u = b$ olduğunu söyler. Yalnızca kökün değişkeninden oluşan bir tümce daha ekleyin. Böylece $v_1, \dots, v_m$ bütün $u$'ları belirler ve kökün değeri $g(v)$ olur.

En alttaki $2^{m-1}$ iç düğümde $a$ ve $b$ sabittir; dört tümceden ikisi doğrudur ve atılabilir. Öteki $2^{m-1} - 1$ iç düğümün dört tümcesi vardır. Bu, $4 (2^{m-1} - 1) + 2 \cdot 2^{m-1} + 1 = 3 \cdot 2^m - 3$ tümce verir.
:::

Programda `node(i)`, ilk `i` değişkenin değerleri için düğümü döndürür ve `choose`, @eq:npcr-choose içindeki tümcelerden ikisini yazar. `merge` ile eşit düğümler yalnızca bir kez kullanılır.

```go file=examples/D14/npsets/formula.go region=condition
// Condition adds clauses that say "g is true on the variables vars". It builds the decision tree
// of g from the leaves to the root. An inner node has a new variable u, and the clauses say
// u = a if v is true, and u = b if v is false, for the next variable v and the nodes a, b below.
// If merge is true, equal nodes are shared, and a node with a = b is left out.
func (f *CNF) Condition(vars []int, g func([]bool) bool, merge bool) {
    seen := map[[3]int]int{}
    x := make([]bool, len(vars))
    var node func(i int) int
    node = func(i int) int {
        if i == len(vars) {
            if g(x) {
                return yes
            }
            return no
        }
        x[i] = true
        a := node(i + 1)
        x[i] = false
        b := node(i + 1)
        key := [3]int{vars[i], a, b}
        if merge && a == b {
            return a
        }
        if u, ok := seen[key]; merge && ok {
            return u
        }
        u := f.fresh()
        seen[key] = u
        f.choose(vars[i], u, a)
        f.choose(-vars[i], u, b)
        return u
    }
    switch root := node(0); root {
    case yes:
    case no:
        f.clause() // the empty clause: g is never true
    default:
        f.clause(root)
    }
}
```

## Formül

::: theorem thm:npcr-short-cook-levin (Kısa Cook-Levin teoremi) {lean="none: no such machines in Mathlib"}
$T$ zaman kurulabilir olsun ve $N$, $A$'ya $c \, T$ zamanda karar veren nondeterministik bir makine olsun. Her $n$ için, değişkenleri $z_1, \dots, z_n$ ve başkaları olan bir $\Phi_n$ formülü vardır. Bu formül, en çok üç literalli $O(T(n) \log T(n))$ tümceden oluşur. Uzunluğu $n$ olan bir $x$ kelimesi için $\varphi_x$, $\Phi_n$ ile $z_1 \dots z_n = x$ eşitliğini sabitleyen tek literalli $n$ tümcenin birlikte oluşturduğu formül olsun.

1. $\varphi_x$'i sağlayan atamalar, $N$'nin $x$ üzerindeki kabul eden yollarına birebir karşılık gelir. Böylece $\varphi_x$ ancak ve ancak $x \in A$ ise sağlanabilirdir.
2. Bir makine $\varphi_x$'i $x$'ten $T(n)$ cinsinden polinom zamanda hesaplar.
3. $\operatorname{bin}(T(n))$, $\operatorname{bin}(n)$'den $\log T(n)$ cinsinden polinom zamanda hesaplanabiliyorsa, $\Phi_n$'nin $j$ numaralı tümcesi ya da böyle bir tümce olmadığı cevabı, $\operatorname{bin}(n)$ ve $\operatorname{bin}(j)$'den $\log T(n)$ cinsinden polinom zamanda hesaplanabilir.
:::

Formül, @lem:npcr-timetable içindeki $Z$ makinesinin anlık görüntülerini tahmin eder. Her anlık görüntü, bir öncekiyle, son uğramalardaki anlık görüntülerle ve kendi seçim bitiyle belirlenir.

::: proof
*Değişkenler.* $R = c \, T(n)$ ve $L = L(R) = O(T(n) \log T(n))$ olsun. $Z$'nin her $s = 1, \dots, L$ adımı için, bu adımdan önceki anlık görüntüye ait $w$ tane $K_s$ değişkeni vardır. Bunlar durumu, girdi şeridindeki sembolü, çalışma şeritlerindeki iki sembolü ve seçimi kodlar. $i = 1, 2$ için $p_i(s) < s$, $s$'den önce $i$ çalışma şeridinin kafasının aynı hücrede bulunduğu son adım olsun; böyle bir adım yoksa $0$ olsun (@lem:npcr-timetable).

*Koşullar.* Kullandığı bir kelime bir durumun ya da bir sembolün kodu değilse, koşul yanlıştır.

1. $K_1$'de başlangıç durumu vardır.
2. $s > 1$ için, $K_s$'deki durum, $K_{s-1}$'deki adımın götürdüğü durumdur.
3. $i = 1, 2$ için, $K_s$'deki $i$ numaralı çalışma sembolü, $K_{p_i(s)}$'deki adımın $i$ şeridine yazdığı semboldür. $p_i(s) = 0$ ise bu, boş semboldür.
4. Girdi kafası $1 \leq j \leq n$ olan bir $j$ hücresindeyse, $K_s$'deki girdi sembolü $z_j$'dir. $j = 0$ ya da $j = n + 1$ ise bu, boş semboldür.
5. $K_s$'deki seçim biti $0$'dır ya da adım bir tahmin adımıdır.
6. $K_L$'deki adım, evet cevabını tutan bir duruma götürür.

Her koşul, en çok $2w$ değişkenli bir Boole fonksiyonudur. Onu @lem:npcr-determined ile, her seferinde kendine ait yeni değişkenlerle yazarız. Bütün bu tümceler birlikte $\Phi_n$'dir. Koşul 2-5 her adım için en çok $5$ tanedir, Koşul 1 ve 6 ise birer kez geçer. Böylece $O(L)$ tümce vardır.

*Birebirlik.* $z = x$ değerini sabitleyin. $N$'nin $x$ üzerinde kabul eden bir yolunu ve $Z$'nin buna karşılık gelen yolunu alın. Bu yolun ilk $L$ anlık görüntüsü bütün koşulları sağlar, çünkü $R$ turdan sonra $N$ durmuştur; bunlar öteki değişkenleri de belirler. Tersine, bir atama $\varphi_x$'i sağlasın. $K_1, \dots, K_s$'nin, içerdikleri seçimler için $Z$'nin $x$ üzerindeki ilk $s$ anlık görüntüsü olduğunu $s$ üzerinden tümevarımla gösterelim. $K_s$'deki durum Koşul 1 ya da 2 gereğince, girdi sembolü de Koşul 4 gereğince doğrudur. Koşul 3 doğru çalışma sembolünü verir, çünkü $K_{p_i(s)}$ tümevarım hipotezi gereğince doğrudur. Koşul 5 gereğince seçimler, tanımladığımız anlamda bir yol oluşturur ve Koşul 6 gereğince bu yol kabul eder. Yol bütün anlık görüntüleri belirler, bunlar öteki değişkenleri belirler ve farklı yolların seçim bitleri farklıdır.

*Zaman.* Bir makine $T(n)$'yi $O(T(n))$ adımda hesaplar ve koşulları zaman çizelgesiyle yazar. Bu, madde 2'yi ispatlar.

Madde 3 için tümcelerin ve değişkenlerin numaraları önceden bilinmelidir. Koşul 1, $1$ adımına, Koşul 6 ise $L$ adımına aittir. Öyle $C$ ve $D$ sabitleri vardır ki bir adımın koşullarının en çok $C$ tümcesi ve en çok $D - w$ yeni değişkeni vardır. Önce $z_1, \dots, z_n$'yi numaralayın. Sonra her $s$ adımı için, $K_s$'ye ve o adımın koşullarının yeni değişkenlerine $D$ ardışık numara ayırın. Bazı numaralar formülde geçmez. Bir atama yalnızca geçen değişkenlere değer verir, bu yüzden Madde 1 doğru kalır.

Her adımın tam olarak $C$ tümcesi olacak şekilde tümceleri tekrarlayın. O zaman $\Phi_n$'nin $CL$ tümcesi olur. $n$ ve $j$ verildiğinde $R$'yi ve $L$'yi hesaplayın. $j > CL$ ise böyle bir tümce yoktur. Aksi hâlde $j$ numaralı tümce $s = \lceil j / C \rceil$ adımına aittir. Konumları ve $p_1(s), p_2(s)$ değerlerini hesaplayın ve bu adımın $C$ tümcesini yazın. Bütün sayılar $O(\log T(n))$ basamaklıdır, çünkü $n < T(n)$. @lem:npcr-timetable gereğince zaman $\log T(n)$ cinsinden polinomdur.
:::

$T$'nin kurulabilir olması yalnızca $R$'yi bulmak için kullanılır. $Z$ makinesinin saate ihtiyacı yoktur, çünkü formül $L$ adımdan söz eder. Madde 3'ün varsayımı alışılmış sınırlar için, örneğin @prop:tihi-constructible içindeki Madde 2'nin sınırları için geçerlidir.

::: example ex:npcr-sizes (Bir milyon adım)
$T = 10^6$ için bir tablonun en az $T^2 = 10^{12}$ hücresi vardır. $T \log T = 10^6 \cdot 19.93 \approx 2 \cdot 10^7$ sayısı bundan $50\,000$ kat küçüktür.

Program, $N_{3,5}$ için formülü, bir anlık görüntüde $w = 9$ bit ve $L = 2n + 2$ ile yazar. Tam karar ağaçlarıyla $\varphi_x$'in $58\,405 n + 29\,253$ tümcesi vardır (@exr:npcr-clause-count). Eşit düğümler bir kez kullanılırsa geriye $878 n + 509$ tümce kalır. $n = 3$ için bunlar, $962$ değişkenli $3143$ tümcedir. En çok altı harfli bütün $x$ kelimeleri için testin bulduğu, $\varphi_x$'i sağlayan atamaların sayısı, kabul eden yolların sayısına eşittir.
:::

::: remark rem:npcr-three-sat (Her tümcede üç literal)
D12'deki $\mathrm{3SAT}$, her tümcede farklı değişkenler üzerinde tam olarak üç literal ister. Üç yeni $a, b, c$ değişkeni ve bunlar üzerinde en az bir pozitif literal içeren yedi tümceyi alın. Bunlar $a = b = c = 1$ olmasını zorlar. Sonra iki literalli her tümceye $\neg a$'yı, tek literalli her tümceye $\neg a$ ve $\neg b$'yi ekleyin. Sağlayan atamaların sayısı aynı kalır.
:::

Yalnızca son $n$ tümce $x$'e bağlıdır ve $\Phi_n$'nin her tümcesi ötekiler olmadan hesaplanabilir. Sonraki bölümler bu düzgün biçimi kullanır. İspat bu biçimiyle görelileşmez: kâhinli bir makine için, sınırlı sayıda bitli hiçbir koşul uzun bir sorunun cevabını denetleyemez.

::: check chk:npcr-short
1. $N_{3,5}$'in hangi adımları tahmin adımıdır? $N_{3,5}$'in uzunluğu $3$ olan bir kelime üzerinde kaç yolu vardır?
2. $N_{3,5}$ için ve bütün $s = 1, \dots, 2n + 2$ için $p(s)$'yi bulun.
3. Üzerinde hiçbir kafa olmadığı hâlde bir hücresi değişen bir tablo için hangi koşul yanlış olurdu? Formülümüzün neden böyle bir koşula ihtiyacı yoktur?
:::

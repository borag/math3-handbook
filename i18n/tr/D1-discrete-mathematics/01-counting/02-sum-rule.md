---
title: Toplama ilkesi
source: content/D1-discrete-mathematics/01-counting/02-sum-rule.md
source_hash: "76e10ac4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kafe 4 sıcak içecek ve 3 soğuk içecek satıyor ve siz bir içecek söylüyorsunuz. $4 + 3 = 7$ seçeneğiniz var, çünkü her içecek ya sıcaktır ya soğuktur ve hiçbir içecek ikisi birden değildir. Kafe buzlu kahveyi hem sıcak içecek hem soğuk içecek sayarsa, 7 toplamı onu iki kez sayar. “Parçaların sayılarını toplayın” kuralı, ortak elemanı olmayan parçalar ister.

@fig:sum-rule kuralın neden geçerli olduğunu gösteriyor. Sıcak içecekleri 1'den 4'e kadar numaralandırın. Sonra soğuk içecekleri, kendi numaralarına 4 ekleyerek 5'ten 7'ye kadar numaralandırın. İki liste birlikte bütün menüyü 1'den 7'ye kadar numaralandırır ve hiçbir numara iki kez kullanılmaz.

::: figure fig:sum-rule {fig=d1-sum-rule width=0.8}
Toplama ilkesi. (a) 4 ve 3 elemanlı iki ayrık küme $A$ ve $B$. (b) $A$'nın 1'den 4'e kadar bir sayımı ve ardından $B$'nin 4 kaydırılmış bir sayımı, $A \cup B$'nin 1'den 7'ye kadar bir sayımıdır.
:::

::: theorem thm:sum-rule (Toplama ilkesi)
$A$ ve $B$ ayrık sonlu kümeler olsun. O zaman $A \cup B$ sonludur ve
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert . $$
Daha genel olarak, $A_1, \dots, A_k$ sonlu kümeler ise ve her $i \ne j$ için $A_i \cap A_j = \varnothing$ ise $\lvert A_1 \cup \dots \cup A_k \rvert = \lvert A_1 \rvert + \dots + \lvert A_k \rvert$ olur.
:::

::: proof
$m = \lvert A \rvert$ ve $n = \lvert B \rvert$ olsun ve $f \colon [m] \to A$ ile $g \colon [n] \to B$ birebir örten fonksiyonlar olsun. $h \colon [m + n] \to A \cup B$ fonksiyonunu $i \le m$ için $h(i) = f(i)$ ve $i > m$ için $h(i) = g(i - m)$ olarak tanımlayın. Bu, @fig:sum-rule ile gösterilen sayımdır.

$h$ fonksiyonu örtendir. $A$'nın bir elemanı, bir $i \le m$ için $f(i)$'dir, dolayısıyla $h(i)$'dir. $B$'nin bir elemanı, bir $j \le n$ için $g(j)$'dir, dolayısıyla $h(m + j)$'dir.

$h$ fonksiyonu birebirdir. $h(i) = h(i')$ olsun. $i$ ve $i'$ ikisi de en çok $m$ ise $f(i) = f(i')$ olur ve $f$ birebir olduğu için $i = i'$ bulunur. İkisi de $m$'den büyükse $g(i - m) = g(i' - m)$ olur ve yine $i = i'$ bulunur. $i \le m < i'$ ise $h(i)$ $A$'dadır, $h(i')$ ise $B$'dedir. $A \cap B = \varnothing$ olduğu için bunlar farklıdır. Bu durum olamaz.

Demek ki $h$ birebir örtendir ve $\lvert A \cup B \rvert = m + n$ olur. $k$ küme için $k$ üzerinden tümevarım kullanırız. $k = 1$ durumunda ispatlanacak bir şey yoktur. $k \ge 2$ için $A_1 \cup \dots \cup A_{k-1}$ kümesi $A_k$ ile ayrıktır, çünkü $A_k$, $i < k$ olan her $A_i$ ile ayrıktır. İki küme durumu ve $k - 1$ durumu $\lvert A_1 \cup \dots \cup A_k \rvert = (\lvert A_1 \rvert + \dots + \lvert A_{k-1} \rvert) + \lvert A_k \rvert$ sonucunu verir.
:::

::: lean thm:sum-rule
:::

Bu teoreme **toplama ilkesi** (sum rule) denir. Uygulamada şunu söyler: bir kümeyi saymak için onu üst üste binmeyen ve hiçbir şeyi dışarıda bırakmayan durumlara ayırın, her durumu sayın ve toplayın.

::: example ex:cnt-grid-squares (Bir ızgaradaki kareler)
Birim karelerden oluşan $3 \times 3$ bir ızgarada her büyüklükte kaç kare bulabilirsiniz? Kareleri kenarlarına göre ayırın. Kenarı 1 olan 9 kare vardır. Kenarı 2 olan bir karenin sol alt köşesi 4 ızgara noktasından birindedir ve kenarı 3 olan 1 kare vardır. Hiçbir karenin iki farklı kenar uzunluğu yoktur, dolayısıyla durumlar ayrıktır ve toplama ilkesi $9 + 4 + 1 = 14$ kare verir.
:::

::: example ex:cnt-repdigits (Basamakları eşit olan sayılar)
1000'den küçük kaç pozitif tam sayının bütün basamakları eşittir? Bunları basamak sayısına göre ayırın. Bir basamaklı olanlar 9 tanedir: $1, \dots, 9$. İki basamaklı olanlarda sayı, 1'den 9'a kadar bir $d$ basamağı için $11d$ biçimindedir, yani yine 9 tane vardır. Üç basamaklı olanlar $111d$ biçimindedir ve 9 tane daha vardır. Toplam $27$ eder.
:::

Bir küme ve onun bir alt kümesi, ilkenin ikinci bir biçimini verir. $B \subseteq A$ ise $A$, $B$ ile $A \setminus B$'nin ayrık birleşimidir.

::: corollary cor:cnt-complement (Tümleyen kuralı)
$A$ sonlu bir küme ve $B \subseteq A$ olsun. O zaman $\lvert A \setminus B \rvert = \lvert A \rvert - \lvert B \rvert$ olur.
:::

::: proof
$B$ ve $A \setminus B$ kümeleri ayrıktır ve birleşimleri $A$'dır. @thm:sum-rule gereğince $\lvert A \rvert = \lvert B \rvert + \lvert A \setminus B \rvert$ olur.
:::

::: lean cor:cnt-complement
:::

İstediğiniz nesneler çok, diğerleri az olduğunda tümleyen işe yarar. $[100]$ içindeki tam sayılardan 5'in katları $5, 10, \dots, 100$ olup 20 sayıdır, dolayısıyla $[100]$ içindeki $100 - 20 = 80$ tam sayı 5'in katı değildir. Bir sonraki kısım, verilen bir basamağı içeren sayılar için tümleyeni kullanır.

::: pitfall pit:cnt-overlap (Üst üste binen durumlar)
Bir sınıfta 12 öğrenci Fransızca, 9 öğrenci İspanyolca öğreniyor. Sınıfta bir dil öğrenen 21 öğrenci olmayabilir: ikisini birden öğrenen bir öğrenci iki sayımda da yer alır. Toplama ilkesi ayrık durumlar ister. Bölüm 5, üst üste binen kümeler için $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ kuralını ve onun çok kümeli biçimini verir.
:::

::: pitfall pit:cnt-missing-case (Dışarıda kalan bir durum)
“Izgaradaki kareler” sorusu, köşeleri ızgara noktalarında olan eğik kareleri de içerir. $3 \times 3$ bir ızgarada bunlardan 6 tane vardır, dolayısıyla köşeleri ızgara üzerinde olan bütün karelerin sayısı 14 değil, 20'dir. Toplamadan önce durumların neler olduğunu sözle söyleyin ve her nesnenin bunlardan tek birine girdiğini kontrol edin.
:::

::: check chk:cnt-sum
1. Bir rafta 5 roman, 7 şiir kitabı ve 3 atlas var. Bir kitabı kaç yolla alabilirsiniz?
2. Birim karelerden oluşan $4 \times 4$ bir ızgarada kenarları ızgara çizgileri boyunca olan kaç kare vardır?
3. $[60]$ içindeki kaç tam sayı 4'ün katı değildir?
:::

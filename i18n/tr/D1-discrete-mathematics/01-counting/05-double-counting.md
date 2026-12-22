---
title: Eşleme yoluyla ispat ve iki yoldan sayma
source: content/D1-discrete-mathematics/01-counting/05-double-counting.md
source_hash: "bc127c33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[3]$ kümesinin alt kümelerini büyüklüklerinin çift ya da tek olmasına göre sıralayın. Çift olanlar $\varnothing$, $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$'tür. Tek olanlar $\{1\}$, $\{2\}$, $\{3\}$ ve $\{1, 2, 3\}$'tür. Dört ve dört. Bu, $n = 3$'e özgü bir rastlantı mı? @fig:bijection-proof iki listeyi tek bir kuralla eşler: 1 dışarıdaysa içeri koyun, içerideyse dışarı alın. Kural büyüklüğü 1 artırır ya da 1 azaltır, bu yüzden çifti teke, teki çifte götürür.

::: figure fig:bijection-proof {fig=d1-bijection-proof width=0.75}
$\{1, 2, 3\}$ kümesinin çift büyüklükteki (solda) ve tek büyüklükteki (sağda) alt kümeleri. Her ok 1 elemanını ekler ya da çıkarır. Oklar iki sütunu eşler, bu yüzden sütunlar aynı büyüklüktedir.
:::

## Eşleme yoluyla ispatlar

::: proposition prop:cnt-even-odd (Çift ve tek alt kümeler)
$n \ge 1$ olsun. O zaman $[n]$ kümesinin çift büyüklükte ve tek büyüklükte alt kümelerinin sayısı eşittir, yani her biri $2^{n-1}$ tanedir.
:::

::: proof
$E$ ve $O$, $[n]$ kümesinin sırasıyla çift ve tek büyüklükteki alt kümelerinin kümeleri olsun. Bir $S$ alt kümesi için, $1 \in S$ ise $t(S) = S \setminus \{1\}$, $1 \notin S$ ise $t(S) = S \cup \{1\}$ olsun. O zaman $\lvert t(S) \rvert = \lvert S \rvert \pm 1$ olur, bu yüzden $t$, $E$'yi $O$'ya ve $O$'yu $E$'ye götürür. Ayrıca $t(t(S)) = S$ olur, çünkü 1'i iki kez değiştirmek hiçbir şeyi değiştirmez. Böylece $t$'nin $E$'ye kısıtlaması $E$'den $O$'ya birebir örten bir fonksiyondur; tersi $t$'nin $O$'ya kısıtlamasıdır. @prop:cnt-same-size gereğince $\lvert E \rvert = \lvert O \rvert$ olur. İki küme ayrıktır ve birlikte $2^n$ alt kümenin hepsini içerir (@thm:count-subsets), bu yüzden toplama ilkesi $\lvert E \rvert + \lvert O \rvert = 2^n$ verir ve her biri $2^{n-1}$ olur.
:::

::: lean prop:cnt-even-odd
:::

İspat bir yöntem gösterir. İki sonlu kümenin aynı büyüklükte olduğunu aralarındaki birebir eşlemeyle gösteren ve böylece bir sayımı bilmediğimiz bir kümeden bildiğimiz bir kümeye taşıyan ispata **eşleme yoluyla ispat** (bijective proof) denir. İyi bir birebir eşleme büyüklüklerin neden aynı olduğunu da açıklar, bir hesap ise çoğu zaman bunu yapmaz. $n \ge 1$ koşulu gereklidir: $n = 0$ için tek alt küme $\varnothing$'tür ve bu çifttir, ayrıca $t$ dönüşümü için 1 elemanının var olması gerekir.

::: example ex:cnt-complement-bijection (Büyük ve küçük alt kümeler)
$s(n, k)$, $[n]$ kümesinin $k$ elemanlı alt kümelerinin sayısı olsun. $S \mapsto [n] \setminus S$ tümleyeni, $k$ elemanlı bir alt kümeyi $(n - k)$ elemanlı bir alt kümeye götürür ve iki kez uygulandığında $S$'yi geri verir. Demek ki bu birebir eşlemedir ve $s(n, k) = s(n, n - k)$ olur. Örneğin $[5]$ kümesinin 4 elemanlı alt kümeleri ile 1 elemanlı alt kümelerinin sayısı eşittir, ikisi de 5'tir. Bölüm 3, $s(n, k)$ sayısının F1 Bölüm 7'deki binom katsayısı olduğunu gösterir.
:::

## Bir küme, iki sayım

Bir kulübün 4 üyesi var ve 5 etkinlik düzenliyor. Her üye bu etkinliklerin bazılarına katılıyor. @fig:double-count-matrix bu bilgileri 0 ve 1'lerden oluşan bir tablo olarak yazar: $i$. satır ve $j$. sütundaki eleman, $i$. üye $j$. etkinliğe katılıyorsa 1'dir. 1'leri satırlara göre sayarsanız her üyenin etkinlik sayısını bulursunuz. Sütunlara göre sayarsanız her etkinliğin üye sayısını bulursunuz. İki sayım da tablodaki 1'lerin sayısını verir, bu yüzden satır toplamlarının ve sütun toplamlarının toplamı aynıdır.

::: figure fig:double-count-matrix {fig=d1-double-count-matrix width=0.6}
4 üye ve 5 etkinlik için 0 ve 1'lerden oluşan bir tablo. Sağdaki satır toplamları ile aşağıdaki sütun toplamları farklı listelerdir ama ikisinin de toplamı, 1'lerin sayısı olan 11'dir.
:::

0 ve 1'lerden oluşan bir tablo, F1 Bölüm 6'daki anlamda bir [[relation|bağıntı]]dır: 1 olan (üye, etkinlik) ikililerinin $R$ kümesi. Aşağıdaki teorem aynı şeyi sonlu iki küme arasındaki her bağıntı için söyler.

::: theorem thm:double-counting (İki yoldan sayma)
$A$ ve $B$ sonlu kümeler ve $R \subseteq A \times B$ olsun. $a \in A$ için $r(a)$, $(a, b) \in R$ olan $b \in B$ elemanlarının sayısı ve $b \in B$ için $c(b)$, $(a, b) \in R$ olan $a \in A$ elemanlarının sayısı olsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{a \in A} r(a) = \lvert R \rvert = \sum_{b \in B} c(b) . $$ {#eq:cnt-double}
:::

::: proof
$a \in A$ için $R_a = \{(a, b) \in R : b \in B\}$ olsun, yani $R$'nin $a$ ile başlayan ikilileri. $R$'nin her ikilisi tek bir $R_a$ içinde yer alır, bu yüzden $R_a$ kümeleri ayrıktır ve birleşimleri $R$'dir. $(a, b) \mapsto b$ dönüşümü, $R_a$'dan $(a, b) \in R$ olan $b$'lerin kümesine birebir örten bir fonksiyondur, bu yüzden $\lvert R_a \rvert = r(a)$ olur. Toplama ilkesi (@thm:sum-rule) $\lvert R \rvert = \sum_a r(a)$ verir. $b$ ile biten ikililerle yapılan aynı akıl yürütme $\lvert R \rvert = \sum_b c(b)$ verir.
:::

::: lean thm:double-counting
:::

Bir özdeşliği **iki yoldan sayma** (double counting) ile ispatlamak için, iki tarafın da saydığı tek bir küme bulun ve onu iki yolla sayın. Bütün fikir $R$ kümesidir, bu yüzden ispatta ona ad verin.

::: example ex:cnt-committees (Komiteler)
10 üyeli bir dernek, her biri 4 üyeden oluşan komiteler kuruyor ve her üye tam 6 komitede yer alıyor. Kaç komite vardır? $R$, üyenin komitede olduğu (üye, komite) ikililerinin kümesi olsun. Üyelere göre $\lvert R \rvert = 10 \cdot 6 = 60$ olur. Komitelere göre $\lvert R \rvert = 4c$ olur, burada $c$ komite sayısıdır. Böylece $c = 15$ bulunur. İki yoldan sayma bir test de verir: 10 üye, 4 kişilik komiteler ve her üye için 5 komite olsaydı $50/4$ komite olurdu. Bu bir tam sayı değildir, bu yüzden böyle bir dernek yoktur.
:::

::: example ex:cnt-divisor-sum (Bölen sayılarının toplamı)
$d(k)$, $k$ sayısının pozitif bölenlerinin sayısı olsun. O zaman şu eşitlik geçerlidir:
$$ d(1) + d(2) + \dots + d(n) = \Bigl\lfloor \frac{n}{1} \Bigr\rfloor + \Bigl\lfloor \frac{n}{2} \Bigr\rfloor + \dots + \Bigl\lfloor \frac{n}{n} \Bigr\rfloor , $$ {#eq:cnt-divisor-sum}
burada $\lfloor x \rfloor$, $x$'in tam değeridir. $A = B = [n]$ alın ve $R$, $j$ sayısının $k$'yi böldüğü $(k, j)$ ikililerinin kümesi olsun. $k$'nin satırı $k$'nin $d(k)$ bölenini içerir, bu yüzden sol taraf $\lvert R \rvert$'dir. $j$'nin sütunu $[n]$ içindeki $j$ katlarını, yani $q = \lfloor n/j \rfloor$ olmak üzere $j, 2j, \dots, qj$ sayılarını içerir, bu yüzden sağ taraf da $\lvert R \rvert$'dir. $n = 6$ için sol taraf $1 + 2 + 2 + 3 + 2 + 4 = 14$, sağ taraf $6 + 3 + 2 + 1 + 1 + 1 = 14$'tür.
:::

@eq:cnt-divisor-sum eşitliğinin sağ tarafında $n$ tane kolay terim vardır, soldaki her terim ise bölenler için bir arama ister. `examples/D1/enumerate/count.go` içindeki `FloorSum` fonksiyonu sağ tarafı kullanır ve testler onu 500'e kadar her $n$ için doğrudan bir sayımla karşılaştırır.

::: pitfall pit:cnt-name-the-set (Kümeye ad verin)
“İkilileri iki yoldan sayın” demek, hangi ikililer olduğunu söylemediğiniz sürece bir ispat değildir. @ex:cnt-committees örneğinde (üye, komite) ikilileri işe yarar. İkisinin de ortak bir komitede olduğu (üye, üye) ikilileri başka bir şeyi sayar ve onlarla hesap yanlış gider.
:::

::: check chk:cnt-double
1. Bir okulda 30 öğrencinin her biri 3 ders alıyor ve her dersin 18 öğrencisi var. Kaç ders vardır?
2. $[n]$ kümesinin 2 elemanlı alt kümelerinin sayısının $n - 2$ elemanlı alt kümelerinin sayısına eşit olduğunu gösteren birebir eşleme verin.
3. @eq:cnt-divisor-sum eşitliğini kullanarak $d(1) + \dots + d(10)$ değerini hesaplayın.
:::

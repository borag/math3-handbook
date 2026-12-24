---
title: İki şeritte evrensel benzetim
source: content/D14-computational-complexity/01-time-hierarchy/04-tihi-universal.md
source_hash: "1b42a40f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Evrensel bir makinenin sabit sayıda şeridi vardır, ama bu makine herhangi sayıda şeridi olan makineleri çalıştırmak zorundadır. Kafalarının önceden bilinen bir biçimde hareket etmesini de isteriz.

::: definition def:tihi-oblivious (Habersiz makine) {lean="none: Mathlib has no such machines"}
Adım sayısı yalnızca girdinin $n$ uzunluğuna bağlı olan ve $s$ adımdan sonra kafalarının konumları yalnızca $n$ ve $s$'ye bağlı olan makineye [[oblivious-turing-machine|**habersiz Turing makinesi**]] (oblivious Turing machine) denir.
:::

Böylece daha önceki bir adımın yazdığını hangi adımın okuduğunu önceden biliriz. Bölüm 2 ve 6 bunu kullanır.

## Basit yol

$T$ zaman kurulabilir olsun ve $M$, $A$'ya en çok $b = c \, T(n)$ adımda karar versin. Habersiz bir makine $M$'nin bütün şeritlerini, birkaç *izi* olan bir çalışma şeridine koyar: bir hücre, $M$'nin her şeridi için bir sembol ve orada bulunan kafalar için işaretler tutar. $M$'nin her adımı için $-b, \dots, b$ hücreleri üzerinde bir gidiş ve dönüş taraması, işaretlerin bulunduğu yerlerdeki sembolleri toplar. İkinci bir tarama yeni sembolleri yazar ve işaretleri hareket ettirir. Taramalar $b$ adım yapılana kadar sürer, $M$ daha önce dursa bile. Bütün bunlar $O(T(n)^2)$ adım tutar. Makine önce $T(n)$'yi hesaplar ve bunun için $x$'in her harfini $1$ olarak okur. @fig:tihi-oblivious sonucu gösteriyor.

::: figure fig:tihi-oblivious {fig=d14-tihi-oblivious width=0.95}
Bir çalışma şeridinin kafası, zamana karşı. Solda, girdinin her $0$'ı için sağa ve her $1$'i için sola giden bir makine, $00110101$ ve $11100010$ üzerinde. Sağda, bu makinenin dokuz adımının basit habersiz benzetimi, $b = 9$ ile. İzlediği yol, uzunluğu $8$ olan her girdi için aynıdır.
:::

Yürüyüşün büyük kısmı boşa gider, çünkü $M$'nin bir adımı her şeridin yalnızca bir hücresini değiştirir.

## Bölgeler

F. C. Hennie ve R. E. Stearns 1966'da daha iyi bir yol buldu [@henniestearns1966]. Kafa $0$ hücresinin yakınında kalır ve şeritlerin içeriği hareket eder. Şeritte birçok yerde boş alan vardır, bu yüzden kaydırmaların çoğu kısadır.

$M$'nin $k$ çalışma şeridi olsun. Girdi şeridiyle birlikte $K = k + 1$ şerit vardır ve bunları yeni $Z$ makinesinin birinci çalışma şeridinin $K$ izine koyarız. $0$ hücresi, $M$'nin kafalarının altındaki $K$ sembolü tutar. Bu hücrenin her iki yanında $0, 1, 2, \dots$ *bölgeleri* vardır. $i$ bölgesi, her biri $2^i$ hücrelik altı *blok*tan oluşur. Sağ tarafta $6(2^i - 1) + 1$ hücresinden $6(2^{i+1} - 1)$ hücresine kadar olan hücreleri doldurur, sol taraf ise bunun ayna görüntüsüdür. Her izde bir blok ya *dolu*dur, ve o zaman hücrelerinin her biri $M$'nin bir sembolünü tutar, ya da *boş*tur. Başlangıçta her bölgenin üç bloğu doludur.

$l_i$ ve $r_i$, bir izin sol ve sağ $i$ bölgesindeki dolu bloklarının sayıları olsun. Benzetim iki özelliği korur.

1. Bir bölgenin dolu blokları $0$ hücresine en yakın olanlardır ve $l_i + r_i = 6$ olur.
2. Dolu bloklar ve $0$ hücresi, boş bloklar atlanarak soldan sağa okunduğunda, $M$'nin şeridinin bağlantılı bir parçasıdır ve $M$'nin kafası $0$ hücresindedir.

$e_i = l_i - 3 = 3 - r_i$ sayısı $i$ bölgesinin *fazlalığı*dır. Başlangıçta $0$'dır.

Benzetim, $M$'nin her adımı için bir tane olmak üzere $t = 1, 2, 3, \dots$ turlarıyla ilerler. $\nu(t)$, $2^\nu$ sayısı $t$'yi bölecek şekildeki en büyük $\nu$ olsun.

::: algorithm alg:tihi-zones (Bölgelerle benzetimin $t$ turu)
1. *Adım.* $0$ hücresindeki $K$ sembolü okuyun, $M$'nin ne yaptığını $M$'nin tablosunda bulun ve yeni sembolleri oraya yazın.
2. *Hareket.* Kafası sağa giden her izde $0$ hücresinin sembolünü sol $0$ bölgesinin önüne koyun. Sonra sağ $0$ bölgesinin ilk sembolünü $0$ hücresine alın. Böylece $e_0$, $1$ artar. Kafa sola gidiyorsa ayna görüntüsünü yapın; o zaman $e_0$, $1$ azalır.
3. *Aktarma.* $i = 0, 1, \dots, \nu(t) - 1$ için her izde şunu yapın. $e_i \geq 2$ ise sol $i$ bölgesinin en dıştaki iki dolu bloğunu alın ve bunları sol $i + 1$ bölgesinin iç bloğu yapın. Sağ $i + 1$ bölgesinin iç bloğunu alın ve onu sağ $i$ bölgesinin en dıştaki iki dolu bloğu yapın. Böylece $e_i$, $2$ azalır ve $e_{i+1}$, $1$ artar. $e_i \leq -2$ ise ayna görüntüsünü yapın. Aksi hâlde hiçbir şeyi değiştirmeyin.
:::

$M$ durduktan sonra da turlar sürer, ama adım ve hareket yapılmaz. $i$ bölgesinin dıştaki iki bloğu, $i + 1$ bölgesinin bir bloğu kadar sembol tutar ve bunlar $M$'nin şeridinde yan yana gelir. Bu yüzden Özellik 2 doğru kalır. @fig:tihi-zones iki aktarmalı bir turu gösteriyor.

::: figure fig:tihi-zones {fig=d14-tihi-zones width=1.0}
$M$'nin kafasının her adımda sağa gittiği bir çalışmada bir iz. Dolu bloklar boyalıdır. Üstte, $3$ turundan sonra: sol $0$ ve $1$ bölgelerinin her birinde dört dolu blok vardır. Altta, $4$ turundan sonra: sol $1$ bölgesinin işaretli iki bloğu $2$ bölgesinin bir bloğu olmuştur. Sağda $2$ bölgesinin bir bloğu $1$ bölgesinin iki bloğu olmuştur.
:::

Yeni bloklar için neden her zaman yer vardır? $i$ bölgesi yalnızca $2^i$'nin böldüğü turlarda değişir ve bunların her ikincisinde bir fazlalıktan kurtulabilir.

::: lemma lem:tihi-excess (Her zaman yer vardır) {lean="none: Mathlib has no such simulation"}
Her izde, her $t$ turundan sonra ve her $i$ için $|e_i| \leq 2$ olur. $2^{i+1}$ sayısı $t$'yi bölüyorsa $|e_i| \leq 1$ bile olur. Bir aktarmanın ihtiyaç duyduğu her blok doludur ve doldurduğu her blok boştur.
:::

::: proof
$e_0$ sayısı bir harekette en çok $1$ değişir. $i \geq 1$ için $e_i$ sayısı, $i - 1$ için aktarma adımında en çok $1$ değişir ve bu adım yalnızca $2^i$ sayısı $t$'yi bölüyorsa yapılır. Bunun dışında $e_i$ yalnızca $i$ için aktarma adımında değişir. Bu adım yalnızca $2^{i+1}$ sayısı $t$'yi bölüyorsa yapılır ve orada $|e_i|$ küçülür.

$i$'yi sabit tutalım ve $2^{i+1}$'in böldüğü bir $s$ turundan sonra $|e_i| \leq 1$ olduğunu varsayalım. Bu, $s = 0$ için geçerlidir. $s + 2^i$ turunda fazlalık en çok $1$ değişir, bu yüzden o zaman $|e_i| \leq 2$ olur. $s + 2^{i+1}$ turunda yine en çok $1$ değişir, bu yüzden bir an için $|e_i| \leq 3$ olur. Ama $i$ için aktarma adımı hemen ardından gelir ve $\pm 2$'yi $0$'a, $\pm 3$'ü $\pm 1$'e çevirir. $s + 2^{i+1}$ turuna kadar başka hiçbir turda $e_i$ değişmez. Tümevarımla iki sınır bütün turlar için geçerlidir.

Simetri gereği, $i$ için $e_i \geq 2$ olan bir aktarma adımına bakalım. $l_i \geq 5$ ve $r_i \leq 1$ olur. Bu yüzden sol $i$ bölgesinin dışta iki dolu bloğu vardır ve sağ $i$ bölgesinde iki blok daha için yer vardır. Adımdan önce $|e_{i+1}| \leq 2$ olur, çünkü $i + 1$ bölgesi bu turda değişmemiştir. Bu yüzden sol $i + 1$ bölgesinde bir blok için yer vardır ve sağ $i + 1$ bölgesinde bir dolu blok vardır.

Hareket için de yer vardır. Hareketten önce $|e_0| \leq 2$ olur, bu yüzden iki $0$ bölgesinin her birinde en az bir dolu ve bir boş blok vardır.
:::

Demek ki $i$ bölgesi $2^i$ turda en çok bir kez değişir ve bu $O(2^i)$ adım tutar, çünkü $0, \dots, i$ bölgeleri $O(2^i)$ hücre doldurur. @fig:tihi-zone-times içindeki zaman çizelgesinin her satırında tur başına iş sınırlıdır ve $s$ turun yaklaşık $\log s$ satırı vardır.

::: figure fig:tihi-zone-times {fig=d14-tihi-zone-times width=0.95}
$1$ ile $64$ arasındaki turların zaman çizelgesi. $i$ satırındaki bir nokta, $i$ bölgesinin bu turda değişebileceği anlamına gelir. Noktanın büyüklüğü bir bloğun büyüklüğünü gösterir. $0, 1, \dots, 6$ satırlarında $64, 32, 16, 8, 4, 2, 1$ nokta vardır.
:::

::: example ex:tihi-zones (Bir yönde ve ileri geri bin hareket)
Bir izdeki sembolleri sayarız. $v$ bölgesi bir turda değişen son bölgeyse, solda bu bölgeye $2^v$ sembol girer ya da bu bölgeden $2^v$ sembol çıkar ve sağda da aynı sayıda. Bu tur için $2 \cdot 2^v$ sayarız.

*Bir yön.* $M$'nin kafası $1024$ turun her birinde sağa gider. O zaman her fazlalık, zaman çizelgesi izin verir vermez aktarılır ve $t$ turunda değişen son bölge $\nu(t)$ bölgesidir. $v \leq 9$ için bu bölge $2^{9-v}$ turda $v$ bölgesidir: $512$ turda $0$ bölgesi ve $16$ turda $5$ bölgesi. $1024$ turunda ise $10$ bölgesidir. $v \leq 9$ olan on sayının her biri $2^{9-v} \cdot 2 \cdot 2^v = 1024$ sembol verir ve son tur $2048$ verir. Toplam $12\,288 = 1.2 \cdot 1024 \cdot \log 1024$ olur.

*İleri geri.* Kafa sırayla sağa ve sola gider. O zaman $e_0$, $1, 0, 1, 0, \dots$ olur ve hiçbir aktarma yapılmaz. Her tur $2$ sembol taşır, hepsi birlikte $2048$ eder.
:::

`examples/D14/zones` paketi benzetimi bir iz için yapar, her turdan sonra onu düz bir şeritle karşılaştırır ve örnekteki her iki sayıyı da sayar. Aşağıdaki kodda `z.Left[i]`, sol $i$ bölgesinin dolu bloklarındaki sembolleri tutar ve $0$ hücresine en yakın sembol ilk semboldür. `TrailingZeros`, $\nu(t)$'yi verir.

```go file=examples/D14/zones/zones.go region=tape
// Move does one round: the head moves by d, which is -1, 0 or 1, and then come the carries.
func (z *Tape) Move(d int) {
    z.Round++
    last := -1
    switch d {
    case 1:
        z.Left[0], last = append([]byte{z.Center}, z.Left[0]...), 0
        z.Center, z.Right[0] = z.Right[0][0], z.Right[0][1:]
    case -1:
        z.Right[0], last = append([]byte{z.Center}, z.Right[0]...), 0
        z.Center, z.Left[0] = z.Left[0][0], z.Left[0][1:]
    }
    for i := range bits.TrailingZeros(uint(z.Round)) {
        if i+1 == len(z.Left) {
            z.grow()
        }
        if z.carry(i) {
            last = i + 1
        }
    }
    if last >= 0 {
        z.Last[last]++
        z.Moved += 2 << last
    }
}
```

## Kafalar

$Z$'nin kafaları bölgeleri bulmalı ve bütün girdiler için aynı biçimde hareket etmelidir. İkinci çalışma şeridi her ikisine de yardım eder.

::: lemma lem:tihi-zones (Bölgelerle benzetim) {lean="none: Mathlib has no such simulation"}
Öyle bir $c$ sabiti vardır ki her $M$ makinesi için, $M$ için @alg:tihi-zones ile verilen algoritmayı $1, 2, 3, \dots$ turlarında sonu olmadan yapan, iki çalışma şeritli bir $Z$ makinesi vardır. $s$ turundan sonra $Z$'nin durumu, $M$'nin $s$ adımdan sonraki durumunu ya da $M$ durmuşsa $M$'nin cevabını tutar. Her $s \geq 1$ için ilk $s$ tur en çok $c \, s (1 + \log s)$ adım sürer ve $Z$'nin kafalarının verilen sayıda adımdan sonraki konumları yalnızca bu sayıya ve $n$'ye bağlıdır.
:::

::: proof
*Şeritlerde ne var.* Birinci çalışma şeridinde bölgeleri taşıyan $K$ iz vardır. İkincisinde kopyalar için aynı sayıda iz vardır. Her iki şeritte de $0$ hücresinde ve her bölgenin, her bloğun ve her bloğun ikinci yarısının ilk hücresinde işaretler vardır. Birinci şeridin bir izi daha, tur sayısının ikili basamaklarını tutar: $i$ basamağı sağ $i$ bölgesinin ilk hücresindedir.

*Zaman çizelgesi.* Turu saymak için $Z$, $0, 1, 2, \dots$ basamaklarına bu sırayla bakar. $i$ basamağı $1$ olduğu sürece $0$ yazar, $i$ için aktarma adımını yapar ve $i + 1$'e geçer. $0$ bulduğunda $1$ yazar ve tur biter. $t$ turundan önceki basamaklar $t - 1$'in basamaklarıdır ve bunlar bir sıfır ve $\nu(t)$ tane birle biter. Demek ki aktarma adımları tam olarak $i < \nu(t)$ için olanlardır.

*Sol bölgeye gidiş ve dönüş.* $Z$, $i$ basamağını okuduğunda her iki kafa da sağ $i$ bölgesinin ilk hücresindedir. Sol $i$ bölgesini bulmak için ikinci kafa $0$ hücresine geri döner. Sonra birinci kafa $0$ hücresine yürürken ikinci kafa sola yürür. İkinci kafa durduğu yere bir işaret koyar ve burası sol $i$ bölgesinin ilk hücresidir. İkinci kafa $0$ hücresine döner ve her iki kafa birlikte işarete yürüyüp onu siler. Dönüş yolu, taraflar yer değiştirmiş olarak aynıdır. Böylece aktarma adımının sonunda her iki kafa yeniden sağ $i$ bölgesinin ilk hücresindedir ve $i + 1$ bölgesine yürürler. Bu $O(2^i)$ adım sürer ve hareket yalnızca $i$'ye bağlıdır.

*Bir aktarma adımı.* $i + 1$ bölgesinin bloklarını yarıya bölelim. O zaman $i$ ve $i + 1$ bölgelerinin her bir tarafta $2^i$ hücrelik $6 + 12 = 18$ parçası vardır. Makine bu parçaların üzerinden bir kez geçer, onları ikinci şeridin aynı hücrelerine kopyalar ve hangi parçaların hangi izde dolu olduğunu durumunda saklar. Sonra aynı taraftaki parçaların bütün $(a, b)$ ikililerini sabit bir sırayla ele alır. Birinci kafa $b$ parçasının üzerinden geçerken ikinci kafa $a$ parçasının üzerinden geçer. $b$'nin yeni içeriğinin $a$'nın eski içeriği olduğu izlerde makine kopyalar. $b$'nin boşaldığı yerde boş işaretini yazar. İzlerin neye ihtiyacı olursa olsun kafalar aynı geçişleri yapar. $2 \cdot 18^2$ ikili vardır ve bütün parçalar $0$ hücresinden en çok $24 \cdot 2^i$ hücre uzaktadır. Demek ki $i$ için bir aktarma adımı en çok $c' \, 2^i$ adım sürer ve hareketi yalnızca $i$'ye bağlıdır.

*Yeni bölgeler.* Başlangıçta yalnızca $0$ bölgesi vardır. $v \geq 1$ bölgesine ilk kez $2^v$ turunda, $v - 1$ için aktarma adımında ihtiyaç duyulur ve o zaman $Z$ onu her iki tarafta kurar. Yeni bölgenin bir bloğu $v - 1$ bölgesinin iki bloğu kadar uzundur, bu yüzden birinci kafa yeni bir bloğu işaretlerken ikinci kafa iki eski bloğun üzerinden geçer. Sonra $Z$ her bir tarafta üç blok doldurur. Şimdiye kadar $M$'nin kafaları en çok $2^v$ hareket yapmıştır ve daha eski bölgeler, başlangıç yerinin her bir tarafındaki $3(2^v - 1) \geq 2^v$ hücreyi tutar. Demek ki $M$'nin hiçbir kafası bundan sonra gelen hücrelerde bulunmamıştır. Girdi şeridinin sağ tarafındaki sonraki $3 \cdot 2^v$ hücre dışında bu hücrelerde boş sembol vardır. $Z$'nin girdi kafası şimdi bunları okur ve girdiden sonraki boş sembolün üzerinde durur. Girdi şeridinin $0$ ve $n + 1$ hücreleri birer işaret alır, böylece $Z$, $M$'nin girdi kafasının bir hareketinin ne zaman etkisiz olduğunu bilir. Yeni bir $v$ bölgesi en çok $c' \, 2^v$ adım tutar.

*Sayım.* Adım, hareket ve $0$ hücresine dönüş yolu için de aynı sınırlar geçerlidir. Demek ki $t$ turu en çok $c'' \, 2^{\nu(t)}$ adım sürer. $1, \dots, s$ arasında $2^i$'nin en çok $s / 2^i$ katı vardır, bu yüzden şu elde edilir:
$$ \sum_{t=1}^s 2^{\nu(t)} \leq \sum_{0 \leq i \leq \log s} 2^i \cdot \frac{s}{2^i} \leq s \, (1 + \log s) . $$ {#eq:tihi-zone-sum}
Girdi kafası yalnızca bir bölge kurulurken hareket eder ve $n + 1$ hücresinde durur. Demek ki konumlar yalnızca $n$'ye ve adım sayısına bağlıdır.
:::

$Z$ makinesi hiçbir zaman durmaz. Onu girdiye bağlı olmayan bir zamanda durdurmak için bir saate, dolayısıyla kurulabilir bir sınıra ihtiyacımız vardır.

::: theorem thm:tihi-hennie-stearns (Hennie ve Stearns) {lean="none: Mathlib has no such simulation"}
$T$ zaman kurulabilir olsun ve $M$, herhangi sayıda çalışma şeridi olan ve bir $c_0$ sabiti için $A$'ya $c_0 \, T$ zamanda karar veren bir makine olsun. O zaman iki çalışma şeritli habersiz bir makine $A$'ya $O(T(n) \log T(n))$ zamanda karar verir.
:::

::: proof
*Aşama 1: durma zamanı.* $C$, $\operatorname{bin}(T(n))$'yi $O(T(n))$ adımda hesaplayan bir makine olsun. @lem:tihi-zones içindeki $Z$ makinesini $C$ için, $C$'nin çıktı şeridini bir şerit daha sayarak çalıştıralım ve girdinin her harfini $1$ olarak okuyalım. $C$ durduğunda $T(n)$'nin $\ell = \ell(T(n))$ basamağı bir izin bölgelerindedir. Birinci kafa bölgelerin üzerinden bir kez geçer. Her basamak için ikinci kafa kendine ait bir ize bir $1$ yazar ve $0$ hücresinden bir hücre uzaklaşır. Bunlara $a$ tane daha 1 ekler; burada $a$, $2^a \geq c_0$ olan bir sabittir. Böylece ikinci şerit $0$ hücresinin yanında $1^{\ell + a}$ kelimesini tutar. Makine geri kalan her şeyi siler ve bütün kafaları geri getirir. Lemma gereğince Aşama 1, $O(T(n) \log T(n))$ adım sürer.

*Aşama 2: benzetim.* $Z$'yi $M$ için $x$ üzerinde çalıştıralım. Her yeni bölge kurulduğunda bir işaret $1^{\ell + a}$ kelimesi boyunca bir hücre ilerler ve bu, $v$ bölgesi için $O(v)$ adım sürer. $\ell + a$ bölgesinin kurulması gerektiğinde makine $M$'nin cevabıyla durur. Bu, $2^{\ell + a}$ turunda olur. Demek ki $2^{\ell + a} - 1 \geq 2^a (2^\ell - 1) \geq c_0 \, T(n)$ tur tamamlanmıştır. O zamana kadar $M$ durmuştur ve $Z$'nin durumu cevabı tutar. $2^\ell \leq 2 \, T(n)$ olduğundan $O(T(n))$ tur vardır ve Aşama 2, $O(T(n) \log T(n))$ adım sürer.

Aşama 1'deki hareket ve $\ell$ sayısı yalnızca $n$'ye bağlıdır. @lem:tihi-zones ile birlikte bütün makine habersizdir.
:::

Kurulabilirlik yalnızca Aşama 1'de kullanılır. Bölüm 2'nin hareket hakkında daha fazlasına ihtiyacı vardır.

::: corollary cor:tihi-timetable (Zaman çizelgesi hesaplanabilir) {lean="none: Mathlib has no such simulation"}
@lem:tihi-zones içindeki $Z$ makinesi için bir algoritma, bütün kafaların $s$ adımdan sonraki konumlarını $n$ ve $s$'nin ikili yazılışlarından, $\log(n + 2) + \log(s + 1)$'e göre polinom zamanda hesaplar. $\ell$ verilmişse aynısı @thm:tihi-hennie-stearns ispatının Aşama 2'si için de geçerlidir.
:::

::: proof
Bir $t$ turu, her $i \leq \nu(t)$ için sabit sayıda geçişten oluşur. Her geçiş bir parçanın bir ucundan başka bir uca gider ve bütün uçlar, $a$ ve $b$ sonlu bir listeden olmak üzere $a \, 2^i + b$ sayılarıdır. Aşama 2'de her $t = 2^v$ turunda ayrıca $1^{\ell + a}$ kelimesi üzerindeki işaret için sabit sayıda geçiş vardır ve bunların uzunlukları $v$ cinsinden açıktır. Demek ki $t$ turunun uzunluğu, $\nu(t)$'ye ve $t$'nin $2$'nin bir kuvveti olup olmadığına bağlı açık bir sayıdır. İlk $t$ tur arasında $\nu = i$ olan $\lfloor t / 2^i \rfloor - \lfloor t / 2^{i+1} \rfloor$ tur vardır. Demek ki ilk $t$ turun toplam uzunluğu $O(\log t)$ terimli açık bir toplamdır. $s$ adımını içeren turu bir aralığı yarıya bölerek, sonra bu turdaki geçişi, sonra da konumları bulalım. Girdi kafasının konumu da aynı biçimde açıktır.
:::

@lem:tihi-zones ispatı, $M$'nin sonraki adımının biricik olduğunu hiçbir yerde kullanmaz. Bu yüzden $Z$, iki geçiş fonksiyonu olan bir makineyi de her turda $M$ ile aynı seçimi yaparak benzetebilir. Bölüm 2 bunu kullanır.

## Evrensel makine

Artık bir makine bütün makineleri çalıştırabilir.

::: corollary cor:tihi-universal (Saatli bir evrensel makine) {lean="none: Mathlib has no universal machine with a time bound"}
Dört çalışma şeritli bir $U$ makinesi ve bir $c$ sabiti vardır ve bunlar şu özelliği taşır. Her $u$ betimlemesi için, bütün $\alpha = u10^j$ kodları ve bütün $x$ kelimeleri için geçerli bir $c_u$ sabiti vardır. $M_\alpha$, $x$ üzerinde $t$ adımdan sonra durursa $U$ da $\langle \alpha, x \rangle$ üzerinde aynı cevapla, $M_\alpha$'nın bir çıktı şeridi varsa aynı çıktıyla da durur ve bunun için gereken adım sayısı en çok şudur:
$$ c \, |\alpha| + c_u (1 + t \log t) $$ {#eq:tihi-universal-cost}
$M_\alpha$, $x$ üzerinde durmazsa $U$ da $\langle \alpha, x \rangle$ üzerinde durmaz.

$g$ zaman kurulabilirse, uzunluğu $N$ olan her girdi üzerinde $U$'yu en çok $g(N)$ adım çalıştıran ve $U$ durmamışsa reddeden bir makine vardır. Bu makine $O(g(N))$ zamanda çalışır.
:::

::: proof
$U$, $\alpha$'yı okur ve $u$ betimlemesini üçüncü çalışma şeridine kopyalar. $\alpha$, $u$ bir betimleme olmak üzere $u10^j$ biçiminde değilse reddeder. Bütün bunlar $O(|\alpha|)$ adım ve $u$'nun test edilmesi için $u$'ya bağlı bir sabit kadar adım sürer. Girdi kafası şimdi $x$'in başındadır.

Şimdi $U$, $M_\alpha$ için $Z$ makinesinin yaptığını yapar. $Z$'nin durumlarını ve sembollerini kelimeler olarak yazar. $Z$'nin bir hücresi, birinci ya da ikinci çalışma şeridinde $B$ hücrelik bir kayıt olur; burada $B$ yalnızca $u$'ya bağlıdır. $M_\alpha$'nın durumu, kafalarının altındaki semboller ve bir aktarma adımının dolu parçalarının listesi, üçüncü şeritte $u$'nun yanında duran kelimelerdir. Dördüncü şerit, kayıtları ölçmek için $1^B$ kelimesini ve küçük sayaçları tutar. $Z$'nin bir adımı için $U$ makinesi sabit sayıda kayıt okur ve yazar, bir kayıt kadar hareket eder ve üçüncü şeridin üzerinden geçer. Bunun süresi yalnızca $u$'ya bağlıdır. $M_\alpha$'nın bir çıktı şeridi, benzetilen bir şerit daha demektir. $M_\alpha$ durduğunda $U$ bölgelerin üzerinden bir kez geçer ve çıktıyı kendi çıktı şeridine, sabit tutulan $u$ için $O(t)$ adımda kopyalar. @lem:tihi-zones ile @eq:tihi-universal-cost sınırını elde ederiz. Girdi kafası, $x$ kelimesinin içinde $Z$'nin girdi kafası gibi hareket eder.

Son iddia, $U$ makinesi için @lem:tihi-clock ile verilen lemmadır.
:::

Koda sıfırlar eklediğimizde $c_u$ sabiti büyümez. Köşegen yöntemi buna dayanır.

::: check chk:tihi-universal
1. Bir yöndeki çalışmada $e_0$, $e_1$, $e_2$ sayıları $5$, $6$, $7$, $8$ turlarından sonra kaçtır?
2. $0$ ile $4$ arasındaki bölgelerin her iki tarafta birlikte kaç hücresi vardır?
3. $T$ kurulabilir değilse @thm:tihi-hennie-stearns ispatının hangi kısımları geçersiz olur? $Z$ yine de ne yapar?
:::

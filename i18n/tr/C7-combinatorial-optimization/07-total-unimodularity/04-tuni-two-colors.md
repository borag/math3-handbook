---
title: Satırlar için iki renk
source: content/C7-combinatorial-optimization/07-total-unimodularity/04-tuni-two-colors.md
source_hash: "3d111631"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dükkânın saatlerinden bazılarını alın, örneğin 1, 3, 4, 6 ve 7 numaralı saatleri. Onları, her vardiyada boyalı saatlerin sayısı beyaz saatlerinkiyle neredeyse aynı olacak biçimde, boyalı bir sınıfla beyaz bir sınıfa ayırabilir misiniz? “Neredeyse”, sayıların farkının en çok 1 olduğu anlamına gelir. @fig:tuni-two-colors içinde renkler dönüşümlüdür: 1, 4, 7 boyalı, 3, 6 beyazdır. A vardiyasının boyalı saatleri 1 ve 4, beyaz saati 3'tür. Fark 1'dir. A'dan F'ye kadar olan vardiyalar için farklar $1, -1, 0, 1, 1, 0$'dır.

::: figure fig:tuni-two-colors {fig=c7-tuni-two-colors width=0.8}
Dükkânın, işaretleri dönüşümlü olan beş saati ve altı vardiya. Artı işaretli satırlar boyalıdır. Her vardiyadaki sayı, seçilen saatlerinin işaretlerinin toplamıdır. Bu sayı her zaman 0, 1 ya da $-1$'dir.
:::

Bu, saatlerin her seçimi için işe yarar. Bir vardiya birbirini izleyen saatleri örter, dolayısıyla seçilen saatlerin ardışık bir dizisini içerir; renkleri dönüşümlü olan bir dizide de sayıların farkı en çok 1'dir.

Şimdi @ex:tuni-triangle-matrix içindeki üçgeni, üç köşesi satırlar olmak üzere alın. Her ayrıt iki köşeyi birleştirir, dolayısıyla iki ucunun renkleri farklı olmalıdır. Üç köşe için iki renkle bu olanaksızdır. Demek ki üçgen boyama testini geçemez ve matrisinin determinantı $-2$'dir. Ghouila-Houri teoremi bunun rastlantı olmadığını söyler [@ghouilahouri1962].

## Teorem

::: theorem thm:tuni-ghouila-houri (Ghouila-Houri) {lean="none: not in Mathlib; the proof needs integral polyhedra"}
$A$, elemanları $0$, $1$, $-1$ olan bir $m \times n$ matris olsun. O zaman $A$, ancak ve ancak satırların her $R$ kümesi, aşağıdaki özelliği taşıyan ayrık iki $R_1$ ve $R_2$ kümesinin birleşimiyse tümüyle unimodülerdir:
$$ \sum_{i \in R_1} a_i - \sum_{i \in R_2} a_i $$
satırının yalnızca $0$, $1$ ve $-1$ elemanları vardır.
:::

Sınıflardan biri boş olabilir. $R = \emptyset$ için satır 0'dır. Böyle bir sınıf çiftine $R$'nin bir *iyi boyama*sı deriz. Onu, $i \in R_1$ için $y_i = 1$, $i \in R_2$ için $y_i = -1$ ve $i \notin R$ için $y_i = 0$ olan bir $y$ satır vektörü olarak yazarız. Koşul, $yA$'nın yalnızca $0, 1, -1$ elemanlarının olmasıdır.

Fikir nedir? Birinci yön için, $R$'nin her satırının yarısı, farkı 0 olan bir “kesirli boyama”dır: her satırın bir yarısını her sınıfa koyarız. Tümüyle unimodülerlik yarımları tam sayılara dönüştürür. İkinci yön için, bir boyama satırların, hemen hemen her şeyin birbirini götürdüğü bir bileşimini verir ve bu, bir determinantı küçük yapar.

::: proof
*Tümüyle unimodüler bir matrisin iyi boyamaları vardır.* $R$ bir satır kümesi, $\chi$ onun satır olarak yazılan geliş vektörü (@def:pldy-incidence-vector) ve $v = \chi A$, $R$'nin satırlarının toplamı olsun. Şu çokyüzlüyü düşünün:
$$ Q = \Bigl\{ y : 0 \le y \le \chi, \ \Bigl\lfloor \frac{v_j}{2} \Bigr\rfloor \le yA_j \le \Bigl\lceil \frac{v_j}{2} \Bigr\rceil \text{, şunların hepsi için: } j \Bigr\} . $$
$\frac12 \chi$ noktası $Q$'dadır, dolayısıyla $Q$ boş değildir. Sistemin satırları birim vektörler, $A$'nın sütunları ve bunların negatifleridir, dolayısıyla @lem:tuni-operations gereğince matrisi tümüyle unimodülerdir. Sağ taraflar tam sayıdır. Demek ki $Q$, @lem:tuni-integral gereğince tam sayılıdır ve minimal bir yüzü olduğundan bir $p$ tam sayı noktası içerir. $p$'nin elemanları 0 ya da 1'dir ve $i \notin R$ için $p_i = 0$'dır. $y = \chi - 2p$ alın. O zaman $i \in R$ için $y_i = \pm 1$, öbür durumlarda $y_i = 0$'dır. Ayrıca $yA_j = v_j - 2pA_j$'dir. $v_j$ çift sayıysa $pA_j = v_j / 2$ ve $yA_j = 0$'dır. $v_j$ tek sayıysa $pA_j = (v_j \pm 1) / 2$ ve $yA_j = \mp 1$'dir. Demek ki $y$, $R$'nin bir iyi boyamasıdır.

*İyi boyamaları olan bir matris tümüyle unimodülerdir.* Her $k \times k$ alt matrisin determinantının $0$, $1$ ya da $-1$ olduğunu $k$ üzerinden tümevarımla gösteririz. $k = 1$ için bu, elemanlar üzerindeki koşuldur. $k \ge 2$ olsun ve $B$, $\det B \ne 0$ olan bir $k \times k$ alt matris olsun. $d = \lvert \det B \rvert$ olsun; demek ki $d \ge 1$ bir tam sayıdır. $d = 1$ olduğunu göstermeliyiz.

@prop:adjugate gereğince $dB^{-1}$'in elemanları, işaret farkıyla, $B$'nin $(k-1) \times (k-1)$ alt matrislerinin determinantlarıdır. Tümevarım gereğince bunlar $0$, $1$ ya da $-1$'dir. $q$, $dB^{-1}$'in birinci satırı olsun. $B^{-1}$ tersinir olduğundan bu satır 0 değildir ve şu geçerlidir:
$$ qB = d\, e_1 = (d, 0, \dots, 0) . $$
$R$, $B$'nin $q_i \neq 0$ olan $i$ satırlarının kümesi olsun. $A$'nın $R$'ye ait satırlarının bir iyi boyaması vardır. $y$, bunun $B$'nin satırları üzerindeki parçası olsun. O zaman $yB$'nin yalnızca $0, 1, -1$ elemanları vardır. $y$ ve $q$ vektörlerinin aynı yerlerde $\pm 1$, başka yerlerde 0 elemanları vardır. Demek ki $y - q$'nun yalnızca çift sayı elemanları vardır, $yB - qB$'ninkiler de öyledir. $j \ge 2$ için $(qB)_j$ elemanı 0'dır, dolayısıyla $(yB)_j$ çift sayıdır ve buradan 0'dır. Demek ki $\varepsilon \in \{0, 1, -1\}$ olmak üzere $yB = \varepsilon e_1$'dir. $y \neq 0$ ve $B$ tersinir olduğundan $\varepsilon \neq 0$'dır. Şimdi şunu elde ederiz:
$$ y = \varepsilon e_1 B^{-1} = \frac{\varepsilon}{d}\, q . $$
$y$ ve $q$'nun ikisinin de aynı yerde bir $\pm 1$ elemanı vardır, dolayısıyla $d = 1$'dir.
:::

::: example ex:tuni-coloring-triangle (İspat üçgene bakıyor)
Üçgenin $B$ matrisi için $d = 2$'dir ve $2B^{-1}$'in birinci satırı $q = (1, 1, -1)$'dir. Gerçekten $qB = (2, 0, 0)$'dır. Üç satırın hepsi $R$'dedir. Bu satırların bir $y$ boyaması iyi olsaydı ispat $y = \pm \frac12 q$ verirdi ve bu bir boyama değildir. Demek ki gördüğümüz gibi $R$'nin hiçbir boyaması iyi değildir.
:::

## Aralıklar

::: corollary cor:tuni-interval (Aralık matrisleri) {lean="none: a short consequence of the theorem"}
$A$, elemanları 0 ve 1 olan ve her sütunundaki birler ardışık satırlarda duran bir matris olsun. O zaman $A$ tümüyle unimodülerdir.
:::

::: proof
$R$, matristeki sırasıyla alınan bir satır kümesi olsun. $R$'nin birinci satırına 1, ikincisine $-1$, üçüncüsüne 1 işaretini verin ve böyle sürdürün. Bir sütunun $R$'nin satırlarındaki birleri, $R$'nin ardışık satırlarındadır. Ardışık dönüşümlü işaretlerin toplamı $0$, $1$ ya da $-1$'dir. Demek ki boyama iyidir ve @thm:tuni-ghouila-houri teoremini kullanırız.
:::

Bu, Kısım 7.1'in dükkânını açıklar. Tam sayılı gereksinimlerle ve her $c \ge 0$ ücretiyle @eq:tuni-staff programının tam sayılı bir optimal planı vardır. Ücretler de tam sayılıysa tam sayılı fiyatları vardır (@cor:tuni-both-integer).

Bir yönlü çizgenin, her yayın başlangıcında $-1$, bitişinde $1$ olan matrisi için *bir* renk yeter. $R$'de her sütunun en çok bir $1$ ve bir $-1$ elemanı vardır. Kısım 7.5 bu ailelerin ortak bir kaynağını bulur.

## Bir test olarak teorem

Bir $R$ kümesi için boyama testi, işaretleri birbiri ardına dener:

```go file=examples/C7/integer/matrix.go region=coloring
for s := uint(0); s < 1<<len(R); s++ {
    sum, good := make([]int, len(a[0])), true
    sign := make([]int, len(R))
    for i, r := range R {
        sign[i] = 1 - 2*int(s>>i&1) // 1 for the first class, −1 for the second class
        for j, x := range a[r] {
            sum[j] += sign[i] * x
        }
    }
    for _, x := range sum {
        good = good && -1 <= x && x <= 1
    }
    if good {
        return sign
    }
}
return nil
```

$2^m$ satır kümesi ve bunların her biri için en çok $2^{\lvert R \rvert}$ boyama vardır. Binom teoremi gereğince bu, en çok $3^m$ boyama eder ve her biri en çok $mn$ toplama gerektirir. Demek ki bu da hızlı bir test değildir. Gücü ispatlardadır: renkler için bir kural, bütün bir matris ailesinin sorusunu çözer.

İki testi, elemanları $0, 1, -1$ olan 1000 rastgele $4 \times 4$ matris üzerinde karşılaştırdık. Hepsinde aynı sonucu verdiler ve matrislerin 117'si tümüyle unimodülerdi.

::: pitfall pit:tuni-one-coloring (Her satır kümesinin kendi boyamasına ihtiyacı vardır)
Bütün satırların iyi bir boyaması yetmez. Üçgenin üç satırının, $(1, 1, 1)$'e eşit bir dördüncü satırla birlikte iyi bir boyaması vardır: $(1, 1, 0) + (0, 1, 1) - (1, 0, 1) - (1, 1, 1) = (-1, 1, -1)$. Ama ilk üç satırın iyi boyaması yoktur, dolayısıyla matris tümüyle unimodüler değildir.
:::

@lem:tuni-operations gereğince özellik devrik için aynıdır. Demek ki satırların yerine sütunları boyayabiliriz.

::: check chk:tuni-two-colors
1. @eq:tuni-shifts matrisinin 1, 2, 5, 8 numaralı satırlarının iyi bir boyamasını bulun.
2. $G$ iki parçalı bir çizge olsun. Her köşe için bir satırı olan ve her ayrıtın sütununda iki tane bir bulunan matrisin her satır kümesi için hangi boyama iyidir?
3. Bir matrisin satırları $(1, 1, 0, 0)$, $(0, 1, 1, 0)$, $(0, 0, 1, 1)$, $(1, 0, 0, 1)$'dir. Tümüyle unimodüler midir?
4. İspatın ikinci kısmı $B$'nin tersinir olduğunu nerede kullanır?
:::

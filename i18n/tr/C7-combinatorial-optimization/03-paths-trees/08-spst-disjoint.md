---
title: Aynı anda birkaç köklü yönlü ağaç
source: content/C7-combinatorial-optimization/03-paths-trees/08-spst-disjoint.md
source_hash: "5de9064e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$r$ kaynağı iki bağımsız ağ istiyor. Bir yay bozulursa mesaj öbür ağ üzerinden yine ulaşır. Demek ki @sec:spst-arborescences kısmındaki gibi, $r$ köklü ve ortak yayı olmayan iki köklü yönlü ağaç arıyoruz. Yayları $r \to 1$, $r \to 2$, $1 \to 2$, $2 \to 1$, $1 \to 3$, $2 \to 3$ olan yönlü çizgeyi alın. Altı yayı vardır ve dört köşe üzerindeki iki köklü yönlü ağaca tam olarak altı yay gerekir. Güvenli göründükleri için önce $r \to 1$ ve $r \to 2$ yaylarını alın. O zaman geriye yalnızca $1 \to 2$, $2 \to 1$, $1 \to 3$ ve $2 \to 3$ kalır. Bunların hiçbiri $\{1, 2, 3\}$ kümesine girmez ve ikinci bir köklü yönlü ağaç yoktur. Ama @fig:spst-disjoint içinde görüldüğü gibi $\{r \to 1, 1 \to 2, 1 \to 3\}$ ve $\{r \to 2, 2 \to 1, 2 \to 3\}$ işe yarar.

::: figure fig:spst-disjoint {fig=c7-spst-disjoint width=0.95}
Solda: $r$ köklü ve ortak yayı olmayan iki köklü yönlü ağaç, biri düz, biri kesikli çizgilerle. Sağda: aynı yönlü çizge. Kapalı eğrilerin içindeki kümelerin her birine tam olarak iki yay girer. Bu kümeler $\{1\}$, $\{2\}$, $\{3\}$, $\{1, 2\}$ ve $\{1, 2, 3\}$'tür. Demek ki üçüncü bir köklü yönlü ağaç yoktur ve hiçbir yay boşa harcanamaz.
:::

## Koşul

Her köklü yönlü ağacın, boş olmayan her $U \subseteq V \setminus \{r\}$ kümesine giren bir yayı vardır. Demek ki ortak yayı olmayan $k$ köklü yönlü ağaç, böyle her kümeye giren en az $k$ yay gerektirir. Bu apaçık koşul yeterlidir.

::: theorem thm:spst-disjoint-arborescences (Edmonds: ayrık köklü yönlü ağaçlar) {lean="none: Mathlib has no packing theorem for arborescences; checked by the Go tests"}
$r$, bir $D = (V, A)$ yönlü çizgesinin bir köşesi ve $k \ge 1$ olsun. Aşağıdakiler denktir.

1. Herhangi ikisinin ortak yayı olmayan, $r$ köklü $k$ köklü yönlü ağaç vardır.
2. Boş olmayan her $U \subseteq V \setminus \{r\}$ kümesi için $\lvert \delta^-(U) \rvert \ge k$ olur.
:::

$k = 1$ için koşul, her köşeye $r$'den ulaşılabildiğini söyler. Aşağıdaki ispat Lovász'ındır [@lovasz1976]. Bir köklü yönlü ağacı yay yay büyütür ve geri kalanın öbür $k - 1$ ağaç için yeterince iyi kalmasına dikkat eder. İspata bir eşitsizlik gerekir. Yaylardan oluşan herhangi bir $B$ kümesi için $\delta_B^-(U) = \delta^-(U) \cap B$ yazın. O zaman
$$ \lvert \delta_B^-(U \cap U') \rvert + \lvert \delta_B^-(U \cup U') \rvert \le \lvert \delta_B^-(U) \rvert + \lvert \delta_B^-(U') \rvert . $$ {#eq:spst-submodular}
Bunu her $(x, y)$ yayı için kontrol ederiz. Yay $U \cap U'$ kümesine giriyorsa $y$ iki kümede de vardır ve $x$ bunların birinde yoktur, dolayısıyla yay o kümeye girer. Yay $U \cup U'$ kümesine giriyorsa $x$ iki kümede de yoktur ve $y$ bunların birindedir, dolayısıyla yay o kümeye girer. Yay hem $U \cap U'$ hem $U \cup U'$ kümesine giriyorsa $y$ iki kümede de vardır ve $x$ ikisinde de yoktur, dolayısıyla yay hem $U$'ya hem $U'$'ye girer.

::: proof
1'den 2'nin çıktığını gördük. Karşıtı için $k$ üzerinden tümevarım kullanırız; hiç köklü yönlü ağacın istenmediği $k = 0$ durumu apaçıktır. $k \ge 1$ olsun ve 2. koşul sağlansın. Şu özelliği taşıyan bir $F$ köklü yönlü ağacı bulmak yeter:
$$ \lvert \delta_B^-(U) \rvert \ge k - 1 \ \text{ boş olmayan her küme için: } U \subseteq V \setminus \{r\}, \quad \text{burada } B = A \setminus F . $$ {#eq:spst-rest}
O zaman tümevarım gereğince, yayları $B$ olan yönlü çizgenin $k - 1$ köklü yönlü ağacı daha vardır.

$r \in X$ olan bir $X$ köşe kümesini ve iki ucu da $X$'te olan yaylardan oluşan bir $F$ kümesini, $F$ kümesi $X$ üzerinde bir köklü yönlü ağaç olacak ve @eq:spst-rest sağlanacak biçimde tutarız. $X = \{r\}$ ve $F = \emptyset$ ile başlarız. $X \ne V$ olsun. *İddia: bir $a \in B$ yayı $X$'ten $X$'in dışındaki bir köşeye gider ve @eq:spst-rest, $F \cup \{a\}$ için yine sağlanır.* O zaman, $X = V$ olana kadar, $a$'yı $F$'ye ve bitişini $X$'e ekleriz.

Önce bir gözlem. $U$'nun $X$'te köşesi yoksa $F$'nin hiçbir yayı $U$'ya girmez. Demek ki 2. koşul gereğince
$$ \lvert \delta_B^-(U) \rvert = \lvert \delta^-(U) \rvert \ge k \quad \text{şu durumda: } U \cap X = \emptyset, \ U \ne \emptyset . $$ {#eq:spst-outside}
$U \not\subseteq X$ ve $\lvert \delta_B^-(U) \rvert = k - 1$ olan bir $U \subseteq V \setminus \{r\}$ kümesine *kritik* deyin. $B$'den, bitişi $X$'in dışında olan bir $a$ yayını çıkarırsak @eq:spst-rest yalnızca $a$'nın girdiği bir kritik küme için bozulabilir.

*Durum 1: kritik küme yok.* @eq:spst-outside gereğince $V \setminus X$ kümesine $B$'nin en az $k \ge 1$ yayı girer. Bunların herhangi biri işe yarar.

*Durum 2: bir kritik küme var.* $U$, köşe sayısı en küçük olan bir kritik küme olsun. $U \setminus X$ kümesi boş değildir. @eq:spst-outside gereğince ona $B$'nin en az $k$ yayı girer. $U$'ya $B$'nin yalnızca $k - 1$ yayı girer. Demek ki $B$'nin bir $a = (v, w)$ yayı $U \setminus X$ kümesine girer ve $U$'ya girmez. Bu, $w \in U \setminus X$ ve $v \in U \cap X$ demektir. Demek ki $a$, $X$'ten $X$'in dışındaki bir köşeye gider.

$a$'nın bir kritik $U'$ kümesine girdiğini varsayın. O zaman $w \in U'$ ve $v \notin U'$ olur. $U \cap U'$ ve $U \cup U'$ kümeleri $w$'yi içerir ve $r$'yi içermez. @eq:spst-rest ve @eq:spst-submodular gereğince
$$ (k - 1) + (k - 1) \le \lvert \delta_B^-(U \cap U') \rvert + \lvert \delta_B^-(U \cup U') \rvert \le \lvert \delta_B^-(U) \rvert + \lvert \delta_B^-(U') \rvert = 2(k - 1) . $$
Demek ki $\lvert \delta_B^-(U \cap U') \rvert = k - 1$ olur. $w \in U \cap U'$ köşesi $X$'in dışında olduğundan $U \cap U'$ kümesi kritiktir. $v \in U$ köşesini içermez, dolayısıyla $U$'dan küçüktür. Bu, $U$'nun seçimiyle çelişir. Demek ki $a$ hiçbir kritik kümeye girmez ve iddia doğrudur.
:::

## Onları bulmak

İspat bir algoritmadır. $X$'ten dışarıya giden bir $a = (v, w)$ yayı için, $a$ olmadan @eq:spst-rest koşulunun sağlanıp sağlanmadığını test etmemiz gerekir. Yalnızca $w$'yi içeren ve $r$'yi içermeyen kümeler önemlidir. Demek ki test, birim kapasiteli $(V, B \setminus \{a\})$ yönlü çizgesinde $r$'den $w$'ye bir en büyük akıştır; burada paralel yaylar, kapasitesi sayıları olan bir yay olur. @thm:flw-max-flow-min-cut gereğince yay, ancak ve ancak akışın değeri en az $k - 1$ ise iyidir. $a$ testi geçemezse, $a$'nın girdiği bir kritik $U'$ kümesi vardır. $B$ daha sonra küçülür ve @eq:spst-rest gereğince $U'$'ye yine $k - 1$ yay girer. Demek ki $a$, bitişi $X$'e girene kadar testi geçemez. Dolayısıyla her yay, her köklü yönlü ağaç için en çok bir kez test edilir. Bu, en çok $km$ akış hesabı eder. Programımız küçük yönlü çizgeler içindir ve bütün kümeleri dener.

```go file=examples/C7/paths/disjoint.go region=grow
for reached := 1 << r; reached != 1<<d.N-1; {
    for i, a := range d.Arcs {
        if !left[i] || reached>>a.From&1 == 0 || reached>>a.To&1 == 1 {
            continue
        }
        left[i] = false
        if low, _ := weakest(d, r, left); low >= k-1 { // the rest is still good for k−1 arborescences
            tree = append(tree, i)
            reached |= 1 << a.To
            break
        }
        left[i] = true
    }
}
```

Teorem, yaylar için Menger teoremini içerir (@exr:spst-menger). Şaşırtıcı bir olgu da verir. *Her bir* $v$ köşesi için $r$'den $v$'ye ortak yayı olmayan $k$ yol bulunduğunu varsayın; yol sistemi her $v$ için farklı olabilir. O zaman $k$ köklü yönlü ağaçtan oluşan aynı sistem bütün köşelere birden hizmet eder.

Çizgeler için soru, bir çizgenin ortak ayrıtı olmayan kaç kapsayan ağacı olduğudur. Orada bir kesimi geçen ayrıtların sayısı yetmez ve kesimlerin yerini, @sec:spst-cut-relaxation kısmındaki gibi, bölüntüler alır. Bu, Nash-Williams ve Tutte'nin bir teoremidir. Bölüm 8 onu matroidlerle ispatlar.

::: check chk:spst-disjoint
1. Örnekten $r \to 1$ yayını çıkarın. Şimdi ortak yayı olmayan kaç köklü yönlü ağaç vardır?
2. $r \to 1$, $1 \to 2$, $2 \to 3$, $3 \to r$ yayları bir yönlü döngü oluşturur ve her biri üç kez bulunur. En büyük $k$ nedir?
3. Her bir $v \ne r$ köşesine iki yayın girdiği, ama ortak yayı olmayan iki köklü yönlü ağacın bulunmadığı bir yönlü çizge verin.
:::

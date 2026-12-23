---
title: Çekirdekler ve Galvin teoremi
source: content/D3-graph-theory/07-list-coloring/06-lcol-galvin.md
source_hash: "8198996e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, iki parçalı bir $G$ çizgesinin ayrıtlarını $\Delta(G)$ renkle boyadı (@thm:ecol-konig). Aynı sonuç listelerle de doğru mudur? 1979'da Dinitz bunu $K_{n,n}$ için sordu. Soru, her hücresinde $n$ simgelik bir liste bulunan $n \times n$ dizilimlerle ilgiliydi. Galvin soruyu 1995'te yanıtladı [@galvin1995]. İspatı, yönlendirmeleri D1'deki kararlı eşlemelerle birleştirir.

## Çekirdekler

::: definition def:lcol-kernel (Yönlü çizgenin çekirdeği)
Bir $D$ yönlü çizgesinde şu iki özelliğe sahip bir $K$ köşe kümesine **çekirdek** (kernel) denir:

- $K$ bağımsızdır: hiçbir yay $K$'nin iki köşesini birleştirmez;
- $K$'nin dışındaki her köşe, başı $K$'de olan bir yayın kuyruğudur.
:::

::: lean def:lcol-kernel
:::

::: definition def:lcol-kernel-perfect (Çekirdek-mükemmel yönlü çizge)
Her $S$ köşe kümesi için, $S$'nin ürettiği $D[S]$ alt çizgesinin bir çekirdeği varsa $D$ yönlü çizgesine **çekirdek-mükemmel** (kernel-perfect) denir.
:::

::: lean def:lcol-kernel-perfect
:::

Her yönlü çizgenin bir çekirdeği olmak zorunda değildir. @fig:lcol-kernel yönlü üçgeni gösteriyor. Bir çekirdek, köşelerinden en çok birini içerebilir, çünkü herhangi iki köşe bir yayla birleşir. Ama tek bir köşe, işaret ettiği köşeden yay almaz. İkinci çizgenin iki çekirdeği vardır. Yönlü döngüsü olmayan bir yönlü çizge çekirdek-mükemmeldir (@exr:lcol-acyclic-kernel). Bölüm 9 turnuvaları inceler. Turnuvada herhangi iki köşe bir yayla birleşir. Orada çekirdek, diğer her köşeden yay alan tek bir köşedir, bu yüzden çoğu turnuvanın çekirdeği yoktur.

::: figure fig:lcol-kernel {fig=d3-lcol-kernel width=0.8}
Çekirdekler. (a) Yönlü üçgenin çekirdeği yoktur. (b) 0'dan 3'e bir kirişi olan yönlü 6-döngü. Dolu $\{1, 3, 5\}$ kümesi bir çekirdektir: bağımsızdır ve içi boş her köşeden ona giden bir yay vardır. $\{0, 2, 4\}$ kümesi diğer çekirdektir.
:::

Çekirdekler, sonraki teoremle liste boyamaları verir. Bu teorem, $|L(v)| > \deg^{+}_D(v)$ açgözlü sınırını, yönlü döngüsü olmayan yönlendirmelerden bütün çekirdek-mükemmel yönlendirmelere genişletir.

::: theorem thm:lcol-kernel-coloring (Çekirdek-mükemmel yönlendirmeler liste boyamaları verir) {lean="none: Mathlib has no kernels of directed graphs; the proof is long"}
$D$, bir $G$ çizgesinin çekirdek-mükemmel bir yönlendirmesi olsun ve $L$, her $v$ köşesi için $|L(v)| > \deg^{+}_D(v)$ olan bir liste ataması olsun. O zaman $G$'nin bir $L$-boyaması vardır.
:::

::: proof
Köşe sayısı üzerinden tümevarım kullanırız. Köşesi olmayan bir çizgenin boş boyaması vardır. Aksi hâlde bir listeden bir $\alpha$ rengi alın ve $S$, listesinde $\alpha$ bulunan köşelerin kümesi olsun. $S$ boş değildir. $K$, $D[S]$'nin bir çekirdeği olsun. $K$'nin her köşesine $\alpha$ rengini verin. Bu geçerlidir, çünkü $K$, $D[S]$ içinde bağımsızdır, yani $G$'nin hiçbir ayrıtı $K$'nin iki köşesini birleştirmez.

Şimdi $G' = G - K$ çizgesini $D' = D - K$ yönlendirmesiyle alın. $D'$'nin her üretilmiş alt çizgesi $D$'nin de bir üretilmiş alt çizgesidir, bu yüzden $D'$ yine çekirdek-mükemmeldir. $v \in S \setminus K$ için $L'(v) = L(v) \setminus \{\alpha\}$, $v \notin S$ için $L'(v) = L(v)$ olsun. $v \in S \setminus K$ alın. Bir rengini kaybetti. Ayrıca en az bir çıkış komşusunu da kaybetti, çünkü $K$, $D[S]$'nin bir çekirdeğidir ve $v$'den $K$'ye bir yay vardır. Böylece $|L'(v)| > \deg^{+}_{D'}(v)$ hâlâ geçerlidir. $S$'nin dışındaki bir köşe listesini korur ve çıkış derecesi artmaz. Tümevarımla $G'$'nin bir $L'$-boyaması vardır. Bu boyamada $\alpha$ rengi yoktur, çünkü $\alpha$ hiçbir $L'(v)$ listesinde değildir. Böylece $G'$'nin boyaması ve $K$ üzerindeki $\alpha$ rengi, $G$'nin bir $L$-boyamasını oluşturur.
:::

## Ayrıt çizgesinin bir yönlendirmesi

$G$, $X$ ve $Y$ tarafları olan iki parçalı bir çizge olsun. Bölüm 6'daki $L(G)$ ayrıt çizgesinin (@def:ecol-line-graph) köşeleri $G$'nin ayrıtlarıdır ve iki ayrıt bir ucu paylaşıyorsa komşudur. $L(G)$ için çıkış dereceleri küçük, çekirdek-mükemmel bir yönlendirme istiyoruz. $G$'nin $1, \dots, \Delta$ renkleriyle uygun bir $c$ ayrıt boyamasını alın. Bu boyama @thm:ecol-konig ile vardır. Komşu iki $e$ ve $f$ ayrıtı tek bir uç paylaşır. Onları şöyle yönlendirin:

- $x \in X$ ucunu paylaşıyorlarsa yay, rengi küçük olan ayrıttan rengi büyük olan ayrıta gider;
- $y \in Y$ ucunu paylaşıyorlarsa yay, rengi büyük olan ayrıttan rengi küçük olan ayrıta gider.

Bu yönlendirme $D_c$ olsun. $i$ renkli bir $e = xy$ ayrıtının $x$ ucunda, rengi daha büyük en çok $\Delta - i$ ayrıt ve $y$ ucunda, rengi daha küçük en çok $i - 1$ ayrıt vardır. Böylece şu eşitsizlik sağlanır:
$$ \deg^{+}_{D_c}(e) \le (\Delta - i) + (i - 1) = \Delta - 1 . $$

::: lemma lem:lcol-stable-kernel (Kararlı eşlemeler çekirdeklerdir) {lean="none: needs stable matchings and kernels; the proof is long"}
$D_c$ yönlendirmesi çekirdek-mükemmeldir.
:::

::: proof
$S$, $G$'nin bir ayrıt kümesi olsun. $D_c[S]$'nin bir çekirdeğini kararlı bir eşlemeyle (@def:stable-matching) buluruz. $X$'in elemanları teklif eder, $Y$'nin elemanları teklifleri alır. Her $x$, $S$'nin $x$'teki ayrıtlarını renklerine göre, en büyük en başta olacak biçimde sıralar. Her $y$, $S$'nin $y$'deki ayrıtlarını renklerine göre, en küçük en başta olacak biçimde sıralar. D1, aynı büyüklükte iki taraf ve tam listeler ister. O hâlde iki taraf aynı büyüklükte olana kadar küçük tarafa yeni elemanlar ekleyin. Sonra her eleman, diğer taraftan henüz sıralamadığı elemanları listesinin sonuna koysun. @thm:gale-shapley ile kararlı bir $M$ eşlemesi vardır. $K$, $S$'nin $M$ içindeki ayrıtlarının kümesi olsun.

$K$ bir eşlemedir, bu yüzden ayrıtlarından hiçbir ikisi bir uç paylaşmaz ve $K$, $D_c[S]$ içinde bağımsızdır. $e = xy$, $S$'nin $K$ dışındaki bir ayrıtı olsun. $M$ kararlı olduğundan $(x, y)$ engelleyen bir ikili değildir, yani $x$ eşini $y$'ye tercih eder ya da $y$ eşini $x$'e tercih eder. İlk durumda $y$, $x$'in listesinin ilk kısmındadır, yani $x$'in eşi orada $y$'den önce sıralanır. Böylece eş, $S$'nin $x$'teki, rengi $e$'den büyük bir $f$ ayrıtını verir. O zaman $f \in K$ olur ve $D_c$'de $e$'den $f$'ye bir yay vardır. İkinci durum aynıdır; bu kez $K$'nin $y$'deki, rengi daha küçük bir ayrıtı söz konusudur. Böylece $K$, $D_c[S]$'nin bir çekirdeğidir.
:::

## Galvin teoremi

::: definition def:lcol-list-chromatic-index (Liste kromatik indeksi)
Bir $G$ çizgesinin **liste kromatik indeksi** (list chromatic index) $\operatorname{ch}'(G)$, ayrıtlara büyüklüğü $k$ olan her liste ataması için ayrıtların kendi listelerinden uygun bir boyaması bulunan en küçük $k$ sayısıdır. Böylece $\operatorname{ch}'(G) = \operatorname{ch}(L(G))$.
:::

::: lean def:lcol-list-chromatic-index
:::

Eşit listeler $\operatorname{ch}'(G) \ge \chi'(G) \ge \Delta(G)$ olduğunu gösterir.

::: theorem thm:lcol-galvin (Galvin teoremi) {lean="none: rests on kernels and stable matchings; the proof is long"}
İki parçalı her $G$ çizgesi için $\operatorname{ch}'(G) = \Delta(G)$ olur.
:::

::: proof
$\operatorname{ch}'(G) \ge \Delta(G)$ alt sınırı her çizge için geçerlidir. Üst sınır için yukarıdaki gibi $c$ ve $D_c$'yi alın. @lem:lcol-stable-kernel ile $D_c$, $L(G)$'nin çıkış dereceleri en çok $\Delta - 1$ olan çekirdek-mükemmel bir yönlendirmesidir. Büyüklüğü $\Delta$ olan listeler bu çıkış derecelerinden uzundur, bu yüzden @thm:lcol-kernel-coloring onlardan bir boyama verir.
:::

@fig:lcol-galvin yönlendirmeyi $K_{3,3}$ için gösteriyor. @thm:lcol-kernel-coloring ispatı bir algoritmadır ve lemma her çekirdeği bulur.

::: figure fig:lcol-galvin {fig=d3-lcol-galvin width=0.8}
$K_{3,3}$ için Galvin yönlendirmesi. (a) Ayrıtların 1, 2, 3 renkleriyle uygun bir boyaması. (b) $x_i y_j$ ayrıtı $i$. satırda ve $j$. sütunda olacak biçimde ayrıt çizgesi. Bir satırda yaylar büyük renklere, bir sütunda küçük renklere gider, bu yüzden her köşenin çıkış derecesi 2'dir. Rengi 3 olan üç ayrıt doludur. Bunlar bir çekirdek oluşturur. Bu çekirdek, her $x_i$'nin büyük renkleri, her $y_j$'nin küçük renkleri tercih ettiği kararlı eşlemedir.
:::

::: algorithm alg:lcol-galvin (Galvin liste ayrıt boyaması)
Girdi: iki parçalı bir $G$ çizgesi ve her ayrıt için büyüklüğü $\Delta$ olan bir liste.

1. ayrıtları @alg:ecol-bipartite ile $1, \dots, \Delta$ renkleriyle boyayın ve $D_c$ yukarıdaki yönlendirme olsun
2. rengi olmayan bir ayrıt varken, listesinden bir $\alpha$ rengi alın
3. $S$, listelerinde $\alpha$ bulunan renksiz ayrıtların kümesi olsun
4. $S$'nin, her $x$'in büyük renkleri, her $y$'nin küçük renkleri tercih ettiği kararlı bir eşlemesini bulun ve ayrıtlarına $\alpha$ rengini verin
5. $S$'nin diğer ayrıtlarının listelerinden $\alpha$'yı çıkarın
:::

`examples/D3/listcolor` içinde `Galvin` fonksiyonu bu döngüyü çalıştırır ve `Kernel` fonksiyonu kararlı eşlemeyi `examples/D1/galeshapley` içindeki D1 programıyla bulur:

```go file=examples/D3/listcolor/listcolor.go region=galvin
a := 0 // a color in the list of some edge without a color
for i := range edges {
    if col[i] == 0 && len(lists[i]) > 0 {
        a = lists[i][0]
        break
    }
}
if a == 0 {
    break
}
var S [][2]int // the edges without a color that have a in their lists
for i, e := range edges {
    if col[i] == 0 && contains(lists[i], a) {
        S = append(S, e)
    }
}
for _, e := range Kernel(left, c, S) { // a kernel of S gets the color a
    if e[0] > e[1] {
        e[0], e[1] = e[1], e[0]
    }
    col[index[e]] = a
}
for _, e := range S { // the rest of S loses a
    if i := index[e]; col[i] == 0 {
        lists[i] = without(lists[i], a)
    }
}
```

Testler sonucu, büyüklüğü $\Delta$ olan rastgele listelerle rastgele iki parçalı çizgeler üzerinde kontrol eder. Her tur en az bir ayrıtı boyar, bu yüzden en çok $m$ Gale ve Shapley turu vardır.

$K_{n,n}$ için teorem Dinitz'in sorusunu yanıtlar: büyüklüğü $n$ olan listeleri bulunan her $n \times n$ dizilimin, satırlarda ve sütunlarda Latin kare olan bir seçimi vardır. Galvin'in makalesi iki parçalı çoklu çizgeleri de kapsar [@galvin1995].

## Liste boyama sanısı

Galvin teoremi, iki parçalı çizgeler için $\operatorname{ch}'(G) = \chi'(G)$ olduğunu söyler. İki sayının farklı olduğu hiçbir çizge bilinmiyor.

::: remark rem:lcol-list-conjecture (Liste boyama sanısı)
Her $G$ çoklu çizgesi için $\operatorname{ch}'(G) = \chi'(G)$ olur.
:::

Sanı hâlâ çözülmemiştir. Vizing teoremiyle (@thm:ecol-vizing) birlikte, her basit çizge için $\operatorname{ch}'(G) \le \Delta(G) + 1$ verirdi ve bu daha zayıf sınır bile ispatlanmış değildir. Köşeler için fark büyük olabilir (@thm:lcol-bipartite-not-choosable), ama ayrıt çizgeleri için bilinen bir fark yoktur.

::: check chk:lcol-galvin
1. $1 \to 2 \to 3 \to 4$ yönlü yolunun bir çekirdeğini bulun. Tek midir?
2. $D_c$ yönlendirmesinde, rengi $\Delta$ olan bir ayrıtın $X$'teki ucunda neden çıkış komşusu yoktur?
3. @thm:lcol-kernel-coloring ispatı neden $D$'nin bir çekirdeğini değil de $D[S]$'nin bir çekirdeğini ister?
:::

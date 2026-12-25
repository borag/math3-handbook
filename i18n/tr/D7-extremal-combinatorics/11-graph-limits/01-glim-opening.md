---
title: Çizgeler nereye gider?
source: content/D7-extremal-combinatorics/11-graph-limits/01-glim-opening.md
source_hash: "814cdb12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç dizi

Bir çizgenin komşuluk matrisini siyah ve beyaz hücrelerden oluşan bir kare olarak çizin; siyah hücre bir ayrıtı gösterir. @fig:glim-opening bunu $n = 10$, $30$ ve $90$ köşeli üç çeşit çizge için yapıyor.

- (a) *Rastgele çizgeler.* Her köşe ikilisi, ötekilerden bağımsız olarak, $\frac{1}{2}$ olasılıkla bir ayrıttır.
- (b) *Katlanmış yarı çizgeler.* $F_n$ çizgesinin köşeleri $1, \dots, n$'dir ve iki farklı $i, j$ köşesi $i + j > n$ ise komşudur. Ad, @ex:glim-half-graph örneğinin açıkladığı gibi, @sec:szrl-bounds kısmındaki [[half-graph|yarı çizge]] kavramından gelir.
- (c) *Büyüyen çizgeler.* $1, 2, \dots, n$ köşeleri birbiri ardına gelir. $j$ köşesi geldiğinde, daha eski her $i < j$ köşesine, bütün öteki seçimlerden bağımsız olarak, $\frac{i}{j}$ olasılıkla bağlanır.

Üçünün ayrıt sayısı, küçük bir hata farkıyla, aynıdır. Bu, (a) için bilinmektedir. (c)'de $j$ köşesinin ortalama $\frac{1}{j} (1 + 2 + \dots + (j-1)) = \frac{j - 1}{2}$ daha eski komşusu vardır; bu, daha eski bütün köşelerin yarısıdır. (b)'de, çift $n$ için, her $i \le \frac{n}{2}$ köşesinin $i$ komşusu vardır: $n - i + 1, \dots, n$. Her $i > \frac{n}{2}$ köşesinin ise $i - 1$ komşusu vardır, çünkü $i$ köşesinin kendisi sayılmaz. Derecelerin toplamı $\frac{n(n+1)}{2} - \frac{n}{2} = \frac{n^2}{2}$ olur.

Resimlerde $n$ büyüdükçe tek tek hücrelerin gürültüsü kaybolur. Göz (a)'da düzgün bir gri, (b)'de siyah bir üçgen, (c)'de ise köşegenin yakınında koyu, iki köşede açık olan bir gri görür. Matrislerin kare üzerindeki bir fonksiyona yaklaştığını söylemek doğaldır: $\frac{1}{2}$ sabiti, $x + y \ge 1$ için 1 ve diğer durumlarda 0 olan fonksiyon ve $\frac{\min(x, y)}{\max(x, y)}$ fonksiyonu. Birincisi Bölüm 4 ile uyuşur: rastgele çizgeler kuazi rastgeledir ve kuazi rastgele çizgeler bir sabit gibi davranır (@thm:szrl-quasirandom).

## Hangi sayılar yakınsar?

Elemanları 0 ve 1 olan bir komşuluk matrisi, hücre hücre bakıldığında, $\frac{1}{2}$ sabitine hiçbir zaman yakın değildir. Her hücrenin $\frac{1}{2}$'den farkı tam olarak $\frac{1}{2}$'dir. Bu yüzden “yaklaşmak” sözünün ne anlama geldiğini söylememiz gerekir. Elimizde iki cevap var.

*Küçük çizgeleri sayın.* $G$'nin üç köşesini tekrarlı olarak rastgele seçin ve bunların bir üçgen oluşturma olasılığını sorun. Büyük $n$ için üç dizide şu sayıları buluruz:
$$ \text{(a) } \frac{1}{8} , \qquad \text{(b) } \frac{1}{4} , \qquad \text{(c) } \frac{1}{6} . $$ {#eq:glim-three-triangles}
Demek ki ayrıtlar üç diziyi birbirinden ayırmadığı hâlde üçgenler ayırır. (a)'da üç ayrıt bağımsızdır; öteki ikisini @sec:glim-graphons kısmı integral olarak hesaplar. Genel olarak herhangi bir küçük $H$ çizgesini sabit tutabilir ve $H$'den $G$'ye dönüşümlerin ne kadarının ayrıtları koruduğuna bakabiliriz. Bütün bu paylar yakınsıyorsa bir çizge dizisine yakınsak denebilir.

*Büyük bloklara bakın.* $X$ ve $Y$ köşe kümelerini alın ve aralarındaki ayrıtları sayın. (a)'da bu sayı, bütün $X$ ve $Y$ için aynı anda, $n^2$'ye göre küçük bir hatayla $\frac{1}{2} \lvert X \rvert \lvert Y \rvert$ olur (@ex:szrl-random-graph). Bir dizinin çizgeleri bütün böyle bloklarda birbiriyle gitgide daha çok uyuşuyorsa bu diziye yakınsak denebilir.

İki cevap ilk bakışta birbirine benzemez. Birincisi üç ya da dört köşeli örüntüleri, ikincisi ise bütün köşelerin büyük bir kısmını içeren kümeleri sorar. Bunların aynı olduğunu göstereceğiz (@thm:glim-equivalence). Bu, bölümün ilk yarısının ana teoremidir.

Bir sorun daha var. Bir çizgenin matrisi köşelerinin sırasına bağlıdır, çizgenin kendisi ise bağlı değildir. Rastgele bir sırada (b) resmi, (a) gibi, gürültüdür. Bu yüzden kare üzerindeki iki fonksiyondan biri, $[0, 1]$'in noktalarının sırası değiştirildiğinde ötekine dönüşüyorsa, bu iki fonksiyon aynı limit sayılmalıdır. @sec:glim-cut-distance bunu kesinleştirir.

::: check chk:glim-opening
1. $F_4$'ün matrisini çizin ve ayrıtlarını sayın.
2. Büyüyen çizge (c)'de $1, 2, 3$ köşelerinin bir üçgen oluşturma olasılığı nedir?
3. Rastgele çizgelerin matrisleri neden $L^1$'de $\frac{1}{2}$ sabitine yakınsamaz?
:::

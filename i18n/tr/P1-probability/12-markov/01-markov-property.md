---
title: Markov özelliği
source: content/P1-probability/12-markov/01-markov-property.md
source_hash: "75665a73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümden önceki bölümler bağımsız değişkenlerin dizilerini inceledi. Birçok rastgele sistemin adımları bağımsız değildir. Yarınki hava bugünkü havaya bağlıdır ve bir masa oyununda bir sonraki kare şimdiki kareye bağlıdır. Web'de bir okurun açacağı bir sonraki sayfa önünde duran sayfaya bağlıdır. Her durumda geçmiş önemlidir, ama yalnızca şimdiki durum aracılığıyla. Bu kısım bu fikri kesinleştirir.

$S$ sonlu ya da sayılabilir bir küme olsun, yani [durum uzayı]{.idx}. Elemanları durumlardır. Durumlar için $i, j, k$ yazarız. Değerleri $S$ içinde olan ve hepsi tek bir olasılık uzayında tanımlı bir rastgele değişken dizisi için $X_0, X_1, X_2, \dots$ yazarız. $n$'yi zaman, $X_n$'yi de $n$ anındaki durum olarak düşünürüz.

::: definition def:transition-matrix (Geçiş matrisi)
$S$ üzerinde bir **geçiş matrisi** (transition matrix), her durum ikilisi için bir tane olmak üzere şu koşulu sağlayan bir $P(i, j)$ sayıları ailesidir:
$$ P(i, j) \ge 0 \quad \text{ve} \quad \sum_{j \in S} P(i, j) = 1 \quad \text{şu durumların her biri için: } i \in S . $$
$i$'nin satırı, $j \in S$ için $P(i, j)$ sayılarının listesidir. Her satır $S$ üzerinde bir dağılımdır.
:::

::: lean def:transition-matrix
:::

::: definition def:markov-chain (Markov zinciri)
$P$, $S$ üzerinde bir geçiş matrisi ve $\mu$, $S$ üzerinde bir dağılım olsun. Değerleri $S$ içinde olan bir $X_0, X_1, \dots$ dizisi, her $i$ için $\mathbb{P}(X_0 = i) = \mu(i)$ ise ve
$$ \mathbb{P}(X_{n+1} = j \mid X_0 = i_0, \dots, X_{n-1} = i_{n-1}, X_n = i) = P(i, j) $$ {#eq:markov-property}
koşulu her $n \ge 0$ için ve $\mathbb{P}(X_0 = i_0, \dots, X_n = i) > 0$ olan bütün $i_0, \dots, i_{n-1}, i, j$ durumları için sağlanıyorsa, başlangıç dağılımı $\mu$ ve geçiş matrisi $P$ olan bir [Markov zinciri]{.idx} olur.
:::

::: lean def:markov-chain
:::

@eq:markov-property denklemi **Markov özelliği**dir. İki şey söyler. Bütün geçmiş verildiğinde bir sonraki durumun dağılımı yalnızca şimdiki $i$ durumuna bağlıdır. Bu dağılım her $n$ anında aynıdır: $P(i, \cdot)$ satırı $n$'ye bağlı değildir. Bu ikinci özelliğe sahip zincirlere zamana göre homojen denir. Bu kitapta her zincir zamana göre homojendir.

Markov zinciri kavramı ölçü teorisinden daha eskidir. Andrei Markov onu 1906'da büyük sayılar yasasının bazı bağımlı değişkenler için de geçerli olduğunu göstermek amacıyla ortaya koydu [@markov1906]. A1'de Markov zincirleriyle bir matrisin bir vektörle çarpımı olarak karşılaştınız. Bu bölüm onları rastgele diziler olarak kurar ve matrisler yerine toplamları kullanır. A1'i okuyan okur matris biçimini @sec:markov-n-step kısmının sonundaki bağlantı kısmında bulur.

## Yollar ve olasılıkları

Markov özelliği her sonlu yolun olasılığını verir. İşi koşullu olasılığın çarpma kuralı (@prop:cp-multiplication-rule) görür.

::: proposition prop:markov-path (Bir yolun olasılığı)
$(X_n)$, başlangıç dağılımı $\mu$ ve geçiş matrisi $P$ olan bir Markov zinciri olsun. Her $n \ge 0$ için ve bütün $i_0, \dots, i_n$ durumları için
$$ \mathbb{P}(X_0 = i_0, X_1 = i_1, \dots, X_n = i_n) = \mu(i_0) \, P(i_0, i_1) \, P(i_1, i_2) \cdots P(i_{n-1}, i_n) . $$ {#eq:markov-path}
Tersine, her $n$ ve bütün durumlar için @eq:markov-path denklemini sağlayan bir dizi, başlangıç dağılımı $\mu$ ve geçiş matrisi $P$ olan bir Markov zinciridir.
:::

::: proof
$n$ üzerinden tümevarım uygularız. $n = 0$ için formül $\mathbb{P}(X_0 = i_0) = \mu(i_0)$ olur. $A_n$, $\{X_0 = i_0, \dots, X_n = i_n\}$ olayı olsun ve formülün $A_n$ için geçerli olduğunu varsayalım. $\mathbb{P}(A_n) = 0$ ise $A_{n+1} \subset A_n$ olduğundan $\mathbb{P}(A_{n+1}) = 0$ da olur. O zaman sağ taraf da 0'dır, çünkü sağ taraf, $A_n$ için olan sağ tarafın $P(i_n, i_{n+1})$ ile çarpımıdır. $\mathbb{P}(A_n) > 0$ ise Markov özelliğinden
$$ \mathbb{P}(A_{n+1}) = \mathbb{P}(A_n) \, \mathbb{P}(X_{n+1} = i_{n+1} \mid A_n) = \mathbb{P}(A_n) \, P(i_n, i_{n+1}) $$
bulunur ve tümevarım hipotezi $A_{n+1}$ için formülü verir.

Karşıtı için $\mathbb{P}(A_n) > 0$ olan bir $A_n$ olayı ve onun son durumu $i_n = i$ alalım. Koşullu olasılığın tanımı (@def:conditional-probability) ile $n$ ve $n + 1$ için @eq:markov-path denklemi şunu verir:
$$ \mathbb{P}(X_{n+1} = j \mid A_n) = \frac{\mathbb{P}(A_n \cap \{X_{n+1} = j\})}{\mathbb{P}(A_n)} = \frac{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i) P(i, j)}{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i)} = P(i, j) . $$
:::

::: lean prop:markov-path
:::

Böylece $(\mu, P)$ ikilisi yolun her sonlu parçasının dağılımını belirler. Aynı $\mu$ ve $P$ ile verilen iki Markov zinciri, sonlu sayıda zamana bağlı bütün olaylar için aynı olasılıklara sahiptir. Başlangıç dağılımı tüm kütleyi $i$ durumuna koyan zincirin olasılıkları için $\mathbb{P}_i$, beklenen değerleri için $\mathbb{E}_i$ yazarız. “$i$'de başlayan zincir” bu zincir demektir.

Her $(\mu, P)$ ikilisinin bir zinciri vardır. Sonraki algoritma bağımsız düzgün sayılardan bir zincir kurar ve aynı zamanda bir zinciri bilgisayarda simüle etmenin yoludur.

::: algorithm alg:markov-simulate (Bir Markov zincirini simüle edin)
Girdi: $0, 1, \dots, m - 1$ durumları üzerinde bir $P$ geçiş matrisi, bir $x_0$ başlangıç durumu, adım sayısı $n$. Çıktı: bir $x_0, x_1, \dots, x_n$ yolu.

1. $t = 1, 2, \dots, n$ için:
2. | $i = x_{t-1}$ olsun. Önceki bütün çekilişlerden bağımsız olarak $[0, 1)$ üzerinde düzgün bir $U$ çekin.
3. | $x_t$, $U < P(i, 0) + P(i, 1) + \dots + P(i, j)$ koşulunu sağlayan ilk $j$ durumu olsun.
4. $x_0, x_1, \dots, x_n$ yolunu döndürün.
:::

::: lean alg:markov-simulate
:::

Algoritmanın 3. adımı, $i$ satırındaki dağılım için Bölüm 3'ün ters dönüşüm yöntemidir (@thm:quantile-transform): önceki durumlar ne olursa olsun, $j$ durumu $P(i, j)$ olasılığıyla çıkar. Böylece yol, $\mu$ yerine $x_0$ noktasındaki nokta kütlesi alınarak @eq:markov-path denklemini sağlar ve @prop:markov-path gereğince bir Markov zinciridir. $\mu$ dağılımından çekilen rastgele bir $x_0$ başlangıcı, $\mu$ başlangıç dağılımını verir. Go paketi `examples/P1/markov` bir zinciri `P` matrisi olarak tutar. `Step` yöntemi 3. adımı yapar ve `Simulate` fonksiyonundaki döngü algoritmanın kendisidir.

```go file=examples/P1/markov/markov.go region=simulate
path := make([]int, steps+1)
path[0] = start
for t := 1; t <= steps; t++ {
    path[t] = c.Step(rng, path[t-1]) // depends only on the present state
}
return path
```

Aynı kurulum, her $(\mu, P)$ ikilisinin bir olasılık uzayı üzerinde bir Markov zincirine sahip olduğunu ispatlar: sonsuz bir bağımsız düzgün değişken dizisi taşıyan Bölüm 1'deki uzay yeterlidir.

## Bir zincirin çizgesi

Bir geçiş matrisi ağırlıklı bir yönlü çizgedir. Her durum için bir nokta çizin, $P(i, j) > 0$ olan her ikili için $i$'den $j$'ye bir ok çizin ve oka $P(i, j)$ yazın. $i$'den $i$'ye giden ok bir ilmektir. Bu resim zincirin **geçiş çizgesi**dir (transition graph). Bir durumdan çıkan okların ağırlıkları toplamı 1'dir. Zincir, bir masa oyunundaki pul gibi oklar boyunca hareket eder: her adımda, ağırlıklarla seçilen bir ok boyunca durumundan ayrılır.

::: example ex:markov-three (Üç durumlu bir zincir)
$S = \{1, 2, 3\}$ üzerinde zincir 1'den kesinlikle 2'ye, 2'den 1'e ya da 3'e $\frac12$'şer olasılıkla, 3'ten ise her duruma $\frac13$ olasılıkla gitsin. @fig:markov-chain-diagram içindeki resim bu zincirin çizgesini gösteriyor. 0 olan elemanların oku yoktur, bu yüzden çizgede 9 eleman için 6 ok vardır. 1'de başlayan $1, 2, 3, 3, 1$ yolunun olasılığı şudur:
$$ P(1, 2) \, P(2, 3) \, P(3, 3) \, P(3, 1) = 1 \cdot \tfrac12 \cdot \tfrac13 \cdot \tfrac13 = \tfrac{1}{18} . $$
$1, 3$ yolunun olasılığı $P(1, 3) = 0$'dır: 1'den 3'e giden ok yoktur.
:::

::: figure fig:markov-chain-diagram {fig=p1-chain-diagram width=0.85}
@ex:markov-three örneğindeki zincir, geçiş matrisinin yanında ağırlıklı bir yönlü çizge olarak. Matrisin $i$ satırı, $i$'den çıkan okların ağırlıklarını listeler. $P(1, 3)$ gibi 0 olan bir eleman, orada olmayan bir oktur.
:::

Zincirin bir yolu, çizgenin okları boyunca bir [[walk|yürüyüş]]tür; bu, D1'deki (@def:walk) anlamıyla, ayrıtlara yön verilmiş hâldedir. Yolun @eq:markov-path ile verilen olasılığı, yürüyüş boyunca ağırlıkların çarpımı ile başlangıç durumundaki $\mu$ değerinin çarpımıdır.

::: example ex:markov-weather (Hava zinciri)
Bir kasabada üç tür gün vardır: güneşli, bulutlu ve yağmurlu. Basit bir model, yarınki havanın yalnızca bugünkü havaya bağlı olduğunu söyler. Olasılıklar satırlarda verilmiştir:
$$ \begin{array}{c|ccc} & \text{güneşli} & \text{bulutlu} & \text{yağmurlu} \\ \hline \text{güneşli} & 0.7 & 0.2 & 0.1 \\ \text{bulutlu} & 0.3 & 0.4 & 0.3 \\ \text{yağmurlu} & 0.2 & 0.3 & 0.5 \end{array} $$
Güneşli bir günü 0.7 olasılıkla güneşli bir gün izler, bu yüzden güneşli günler seriler hâlinde gelir. Güneşli günlerden oluşan bir serinin her günü, geçmişten bağımsız olarak 0.3 olasılıkla seriyi bitirir. Bu yüzden serinin uzunluğu, $1 - 0.7 = 0.3$ parametreli ve ortalaması $\frac{1}{0.3} \approx 3.3$ gün olan bir geometrik dağılıma (@def:geometric) sahiptir. @fig:weather-chain içindeki resim çizgeyi ve zincirin @alg:markov-simulate ile çizilmiş 60 gününü gösteriyor.
:::

## Sürekli geri gelen dört zincir

Bu bölümde dört zincir tekrar tekrar karşımıza çıkar.

1. Tam sayılar üzerinde basit rastgele yürüyüş. Durumlar $\mathbb{Z}$ tam sayılarıdır ve $P(i, i + 1) = p$, $P(i, i - 1) = 1 - p$'dir. $X_0 = 0$ ve $p$ olasılıkla $+1$, $1 - p$ olasılıkla $-1$ olan bağımsız $\xi_1, \xi_2, \dots$ adımlarıyla yürüyüş $X_n = \xi_1 + \dots + \xi_n$ olur. $p = \frac12$ için bu **basit rastgele yürüyüş**tür (simple random walk). Kısım 5 ayrıca $\mathbb{Z}^d$ kafesi üzerindeki yürüyüşü de ele alır; bu yürüyüş $2d$ komşusundan her birine $\frac{1}{2d}$ olasılıkla gider.
2. Kumarbazın iflası. Bir kumarbazın $i$ birimi vardır ve bir birimlik oyunlar oynar. Bir oyunu $p$ olasılıkla kazanır, $q = 1 - p$ olasılıkla kaybeder. $N$ birime ulaşınca ya da hiçbir şeyi kalmayınca durur. Durumlar $0, 1, \dots, N$'dir. $0 < i < N$ için satırlar yürüyüşün satırlarıdır ve $0$ ile $N$ durumlarında $P(0, 0) = P(N, N) = 1$'dir.
3. Ehrenfest torbaları. Paul ve Tatiana Ehrenfest, iki kutu arasındaki gaz akışının bu modelini 1907'de önerdi [@ehrenfest1907]. İki torbada $M$ top vardır. Her adımda bir top eşit olasılıkla rastgele seçilir ve öbür torbaya taşınır. Durum, sol torbadaki top sayısı $k$'dir ve $P(k, k - 1) = \frac{k}{M}$, $P(k, k + 1) = \frac{M - k}{M}$'dir.
4. Bir çizge üzerinde rastgele yürüyüş. $G$, yalıtılmış köşesi olmayan sonlu bir [[simple-graph|çizge]] olsun. $u$ köşesinden yürüyüş, $u$'nun komşularından eşit olasılıkla seçilen birine gider: $v$, $u$'ya komşu ise $P(u, v) = \frac{1}{\deg u}$, değilse 0'dır. [[vertex-degree|Derece]] $\deg u$, komşuların sayısıdır (@def:degree).

Bunların her birinde satırların toplamının 1 olduğunu kontrol edin. Ehrenfest torbaları için $\frac{k}{M} + \frac{M - k}{M} = 1$'dir. Çizge için $u$'nun satırında $\frac{1}{\deg u}$'ya eşit $\deg u$ eleman vardır.

## Yeniden başlamak

Markov özelliğinin daha güçlü bir biçimi vardır. Zincirin $m$ anında $i$'de olduğu verildiğinde, $m$'den sonraki bütün gelecek, $i$'de başlayan ve geçmişten bağımsız yeni bir zincirdir. Bu bölümün ispatları bu biçimi kullanır.

::: proposition prop:markov-restart (Zincir yeniden başlar)
$(X_n)$, geçiş matrisi $P$ olan bir Markov zinciri olsun, $m \ge 0$ olsun ve $i$, $\mathbb{P}(X_m = i) > 0$ olan bir durum olsun. $A$, yalnızca $X_0, \dots, X_m$'ye bağlı, $A \subset \{X_m = i\}$ ve $\mathbb{P}(A) > 0$ olan bir olay olsun. O zaman her $n \ge 0$ için ve bütün $j_1, \dots, j_n$ durumları için
$$ \mathbb{P}(X_{m+1} = j_1, \dots, X_{m+n} = j_n \mid A) = \mathbb{P}_i(X_1 = j_1, \dots, X_n = j_n) . $$
Sözle: $A$ verildiğinde $X_m, X_{m+1}, \dots$ dizisi, $i$'de başlayan ve geçiş matrisi $P$ olan bir Markov zinciridir.
:::

::: proof
İspatı @exr:markov-restart alıştırmasına bırakıyoruz.
:::

::: lean prop:markov-restart
:::

Bir Markov zincirinin geçmişini “unutmasının” nedeni bu önermedir. Beşer birimi olan iki kumarbazın, oraya gelmek için hangi oyunları oynamış olurlarsa olsunlar, geleceği aynıdır.

::: pitfall pit:markov-not-independent
Markov özelliği, $X_{n+1}$'in $X_{n-1}$'den bağımsız olduğunu söylemez. Hava zincirinde iki gün önceki yağmurlu bir gün, dün aracılığıyla bugün yağmuru daha olası kılar. Özellik, $X_{n+1}$ ile geçmişin, şimdiki $X_n$ verildiğinde bağımsız olduğunu söyler. Ayrıca bir Markov zincirinin bir fonksiyonunun Markov zinciri olması gerekmez. @exr:markov-function alıştırmasında bir örnek var.
:::

::: check chk:markov-property
1. @ex:markov-three örneğindeki zincirde, 2'de başlayan $2, 3, 2, 1$ yolunun olasılığını bulun.
2. Hava zincirinde, güneşli bir günü tam olarak iki güneşli günün daha ve ardından güneşli olmayan bir günün izleme olasılığı kaçtır?
3. $M = 2$ toplu Ehrenfest zincirinin satırlarını yazın.
:::

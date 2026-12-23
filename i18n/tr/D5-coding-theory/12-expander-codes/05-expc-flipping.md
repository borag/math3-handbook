---
title: "Bit çevirerek çözme"
source: content/D5-coding-theory/12-expander-codes/05-expc-flipping.md
source_hash: "6ad856ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $y$ ikili kelimesi ulaşıyor. Konumlarının harflerinin toplamı 1 olan bir denetim sağlanmıyor, toplamı 0 olan bir denetim sağlanıyor deriz. Yanlış bir harf denetimlerini bozar, dolayısıyla sağlanmayan birçok denetimi olan bir konum kuşkulu görünür.

::: definition def:expc-flipping (Bit çevirme algoritması)
$G$ bir Tanner çizgesi, $y$ bir ikili kelime olsun. **Bit çevirme algoritması** (bit flipping algorithm) bir adımı yineler: sağlanmayan denetimlerinin sayısı sağlanan denetimlerinin sayısından büyük olan bir konum seçin ve $y$'nin oradaki harfini değiştirin. Hiçbir konumda bu özellik bulunmadığında durur.
:::

::: lean def:expc-flipping
:::

Sağlanmayan denetimleri sağlanan denetimlerinden çok olan bir konuma hazır deriz. Tanım, hangi hazır konumun seçileceğini söylemez. Program bir kuyruk tutar.

::: algorithm alg:expc-flip (Bir kuyrukla bit çevirme)
1. girdi: bir Tanner çizgesi ve bir $y$ kelimesi
2. her denetim için sağlanıp sağlanmadığını bulun ve her konum için sağlanmayan denetimlerini sayın
3. bütün hazır konumları bir kuyruğa koyun
4. kuyruk boş olmadığı sürece: ilk konumu $i$'yi kuyruktan çıkarın ve $i$ hazırsa:
5. | $y_i$'yi çevirin, $i$'nin her denetiminin durumunu değiştirin ve bu denetimlerin konumlarının sayımlarını düzeltin
6. | şimdi hazır olan her konumu, sayımı 5. adımda büyüdüyse, kuyruğa koyun
7. çıktı: $y$
:::

Programda `odd[j]`, $j$ denetiminin sağlanmadığını söyler, `bad[i]` ise $i$ konumunun sayımıdır.

```go file=examples/D5/expander/expander.go region=flip
ready := func(i int) bool { return 2*bad[i] > len(g.Left[i]) }
var queue []int
for i := range y {
    if ready(i) {
        queue = append(queue, i)
    }
}
for ; len(queue) > 0; queue = queue[1:] {
    i := queue[0]
    if !ready(i) {
        continue // an earlier flip has changed its checks
    }
    y[i] = !y[i]
    for _, j := range g.Left[i] {
        odd[j] = !odd[j]
        change := -1
        if odd[j] {
            change = 1
        }
        u += change
        for _, k := range g.Right[j] {
            bad[k] += change
            if change == 1 && ready(k) {
                queue = append(queue, k)
            }
        }
    }
    trace = append(trace, u)
}
```

::: theorem thm:expc-flipping (Çevirme, konumların sabit bir kesrine kadar hatayı düzeltir) {lean="none: an invariant of the number of the unsatisfied checks for every order of the flips; the proof is long"}
$G$, $\alpha \ge 3/4$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici olsun. $y$, bir $x \in C(G)$ kod kelimesinden en çok $\gamma n/2$ konumda farklı olsun. O zaman bit çevirme algoritması, hazır konumların her seçimi için, $x$ ile biter.
:::

::: proof
$u$, sağlanmayan denetimlerin sayısı olsun. Hazır bir konumdaki bir çevirme, o konumun denetimlerinin yarısından çoğunu sağlanmayan durumdan sağlanan duruma, ötekileri de sağlanan durumdan sağlanmayan duruma geçirir. Demek ki $u$ her çevirmede azalır ve algoritma durur.

$V$, bir andaki yanlış konumların kümesi ve $v = |V|$ olsun. $x$ bütün denetimleri sağlar. Demek ki bir denetim, ancak ve ancak $V$'ye giden ayrıtlarının sayısı tek sayıysa sağlanmaz. $V$'nin biricik komşularının hiçbiri sağlanmaz. $2\alpha - 1 \ge 1/2$ ile @thm:expc-unique gereğince
$$ u > \frac{cv}{2} \quad \text{eğer } 0 < v \le \gamma n . $$ {#eq:expc-unsatisfied}

*Algoritma çok erken durmaz.* $0 < v \le \gamma n$ olsun. Sağlanmayan her denetimin $V$'ye bir ayrıtı vardır. Demek ki böyle en az $u > cv/2$ ayrıt vardır ve $V$'nin en az bir konumunda bunların $c/2$'den çoğu bulunur. Bu konum hazırdır.

*Hiçbir zaman çok fazla hata olmaz.* Bir çevirme doğru bir konumu seçip onu yanlış yapabilir. Demek ki $v$ büyüyebilir, ama bir adımda yalnızca 1 büyür. $k = \lfloor \gamma n \rfloor$ olsun, $v_0$ ve $u_0$ da başlangıçtaki değerler olsun. $v_0 = 0$ ise $y = x$'tir ve hiçbir konum hazır değildir. $v_0 \ge 1$ olsun. $2v_0$ tam sayısı en çok $\gamma n$'dir, dolayısıyla $v_0 \le k/2$'dir. Bir anda $v > k$ olduğunu varsayalım. O zaman daha önceki bir anda $v = k$'dir ve o anda @eq:expc-unsatisfied gereğince $u > ck/2$'dir. Ama başlangıçta her yanlış konumun $c$ denetimi vardır, dolayısıyla $u_0 \le cv_0 \le ck/2$'dir ve $u$ hiçbir zaman büyümez. Bu bir çelişkidir.

Demek ki her an $v \le \gamma n$'dir ve sonda $v = 0$'dır.
:::

Demek ki @ex:expc-lines örneğindeki çizge 3 hatadan oluşan her örüntüyü düzeltir, çünkü $\gamma n = 6$'dır. Program 3 hatadan oluşan $\binom{169}{3} = 790\,244$ örüntünün ve 1 ve 2 hatadan oluşan örüntülerin hepsini test eder. $\alpha > 3/4$ için uzaklığın daha büyük bir bölümüne ulaşılabilir (@exr:expc-larger-radius).

## Doğrusal zaman

::: proposition prop:expc-linear-time (Çevirmenin maliyeti) {lean="none: the count of the operations of the algorithm; the module has no model of its cost"}
$G$, her birinin derecesi $c \ge 1$ olan $n$ konumlu ve her birinin derecesi en çok $d$ olan $m$ denetimli bir Tanner çizgesi olsun. Her $y$ kelimesi için @alg:expc-flip en çok $m$ çevirme yapar. $O(cn + cdm)$ işlem gerektirir. Sabit $c$ ve $d$ ve $m \le cn$ için bu $O(n)$'dir.
:::

::: proof
Her işlem, en çok $cn$ olan, dolayısıyla $O(\log n)$ bitlik sayıları okur, yazar, toplar ya da karşılaştırır. 2. ve 3. adımlar her ayrıtı sabit sayıda kez kullanır, dolayısıyla $O(cn + m)$ işlem gerektirir.

Her çevirme sağlanmayan denetimlerin sayısını azaltır, dolayısıyla en çok $u_0 \le m$ çevirme vardır. Bir çevirme $c$ denetimi değiştirir ve bunların her birinin en çok $d$ konumu vardır. Demek ki en çok $cd$ sayımı değiştirir ve kuyruğa en çok $cd$ konum koyar. Kuyruğa toplam olarak en çok $n + cdm$ konum girer ve her biri bir kez çıkarılır.

Hiçbir hazır konum atlanmaz. Bir konum ancak sayımı büyüdüğünde hazır duruma gelir ve o zaman 6. adım onu kuyruğa koyar. Kendi çevrilmesinden sonra hazır değildir. Demek ki kuyruk boş olduğunda, @def:expc-flipping tanımının istediği gibi, hiçbir konum hazır değildir.
:::

Her denetimin bir konumu varsa $m \le cn$'dir. Demek ki @prop:expc-good önermesinin kodları Kısım 12.1'in sorusunu yanıtlar. Oranları en az $R$'dir ve bir çözücü, en çok $\gamma n/2$ hatadan oluşan her örüntüyü $O(n)$ işlemle düzeltir.

## Program ne gösteriyor

Çözücüyü rastgele hatalarla test ediyoruz: @fig:expc-flip içinde iki çalıştırma, @fig:expc-success içinde birçok çalıştırma vardır. 25 hatalı çalıştırma, sağlanmayan 87 denetimle başlar. Bunlar 51 çevirmede 0'a iner. Demek ki 13 çevirme doğru bir harfi yanlış yapmış, 38 çevirme yanlış bir harfi düzeltmiştir.

::: figure fig:expc-flip {fig=d5-expc-flip width=0.85}
$G_{1000}$ üzerinde iki çalıştırma için, her çevirmeden sonra sağlanmayan denetimlerin sayısı. 25 hatayla çalıştırma, gönderilmiş olan kod kelimesinde biter. 50 hatayla, sağlanmayan 50 denetim ve 82 yanlış harfle durur.
:::

::: figure fig:expc-success {fig=d5-expc-success width=0.9}
Bir tek $G_{1000}$ çizgesi üzerinde bir deney. Her hata sayısı için program, hata konumları rastgele olan 1000 kelimeyi 1 tohumuyla çözer. Eğri, düzeltilen kelimelerin kesrini gösterir.
:::

Deney, 1000 kelimeden 20 hatayla 978'ini, 30 hatayla 527'sini, 40 hatayla 22'sini düzeltir. Bir tek çizge üzerindeki rastgele hataları ölçer. En kötü durumu sınırlamaz. En kötü durum için teorem burada hiçbir şey vermez: $G_{1000}$, $\alpha = 3/4$ ve $\gamma n \ge 2$ ile bir genişletici değildir, dolayısıyla $\gamma n/2 < 1$'dir.

::: pitfall pit:expc-single (Bir hata bile fazla gelebilir)
$G_{1000}$'de 710 ve 862 konumlarının üç ortak denetimi vardır. Yalnızca 862 konumu yanlışsa iki konum da hazırdır. Kuyruk önce 710'u alır ve onu çevirir. O zaman 4 denetim sağlanmaz, hiçbir konum hazır değildir ve algoritma iki yanlış harfle durur. Bunun dışında, tek başına gelen her hata düzeltilir. $\alpha \ge 3/4$ ve $\gamma n \ge 2$ olan bir genişleticide iki konumun $c/2$'den az ortak denetimi vardır.
:::

::: check chk:expc-flipping
1. Bir çizge, 1000 konumlu bir $(5, 1/50, 3/4)$ iki parçalı genişleticidir. $\alpha \ge 3/4$ gerektiren @thm:expc-flipping en kötü durumda kaç hatayı düzeltir?
2. Bütün konumların derecesi 4'tür ve bir konumun sağlanmayan iki denetimi vardır. Bu konum hazır mıdır?
3. Algoritma duruyor ve bazı denetimler sağlanmıyor. Çizge, $\alpha \ge 3/4$ ile @thm:expc-flipping teoreminin varsayımını sağlıyor. Hataların sayısı hakkında ne biliyorsunuz?
:::

---
title: Turnuvalar ve krallar
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/02-ogr-tournaments.md
source_hash: "394470b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir lig usulü müsabakada herhangi iki oyuncu bir kez karşılaşır ve içlerinden biri kazanır. Oyuncuları nokta olarak çizin ve her oyun için kazanandan kaybedene bir ok çizin. Sonuç bir turnuvadır: herhangi iki oyuncu arasında tam olarak bir ok bulunan bir oyuncu kümesi. $u$, $v$'yi yendiğinde $u \to v$ yazarız. Bir $v$ oyuncusunun puanı $s(v)$, $v$'nin yendiği oyuncuların sayısıdır. Her oyun bir galibiyet verir, bu yüzden $n$ oyunculu bir turnuvanın puanları toplam $\binom{n}{2}$ eder.

Bir ok için oyuncuların sırası önemlidir, bu yüzden bir turnuva D1'deki anlamda bir çizge değildir. Ama aynı fikirler işe yarar. Bu kısımda bir turnuvada yol, $v_1 \to v_2 \to \dots \to v_k$ olacak biçimde birbirinden farklı oyunculardan oluşan $v_1, v_2, \dots, v_k$ listesidir. Oklar izlenir. Her oyuncuyu içeren bir yol bir sıralamadır: içindeki her oyuncu bir sonrakini yener.

## Her turnuvanın bir sıralaması vardır

$u \to v$, $v \to w$ ve $w \to u$ ise üç oyuncu bir döngü oluşturur ve onların hiçbir sıralaması üç oyunun hepsiyle uyuşmaz. Böyle bir döngüsü olmayan turnuvaya geçişli turnuva denir. Geçişli bir turnuvada oyuncular, her oyuncu kendinden sonraki her oyuncuyu yenecek biçimde listelenebilir (@exr:ogr-transitive). Genel bir turnuvada bu kadarını isteyemeyiz. Yine de her oyuncunun bir sonrakini yendiği bir liste isteyebiliriz.

::: theorem thm:ogr-redei (Rédei)
Her turnuvada bütün oyuncuların üzerinden geçen bir yol vardır.
:::

::: proof
Oyuncu sayısı $n$ üzerinden tümevarım kullanırız. Bir oyunculu turnuva bir yoldur. $n \ge 2$ olsun ve bir $v$ oyuncusu alın. Tümevarım hipotezine göre diğer $n - 1$ oyuncu bir $p_1 \to p_2 \to \dots \to p_{n-1}$ yolu üzerindedir. $v$'yi bu yola yerleştiririz.

$v \to p_1$ ise $v, p_1, \dots, p_{n-1}$ bir yoldur. $p_{n-1} \to v$ ise $p_1, \dots, p_{n-1}, v$ bir yoldur. Geriye kalan durumda $p_1 \to v$ ve $v \to p_{n-1}$ olur. $p_i \to v$ olan en büyük indeks $i$ olsun. O zaman $i < n - 1$ olur ve $i$'nin seçiminden dolayı $v$, $p_{i+1}$'i yener. Böylece $p_1, \dots, p_i, v, p_{i+1}, \dots, p_{n-1}$, bütün $n$ oyuncunun üzerinden geçen bir yoldur.
:::

::: lean thm:ogr-redei
:::

İspat, okların yön değiştirdiği yalnızca tek bir yeri kullanır: $v$'yi yenen bir $p_i$ oyuncusu ve onu izleyen, $v$'ye yenilen bir $p_{i+1}$ oyuncusu. Böyle her yer işe yarar ve @fig:ogr-insert bir tanesini ikiye bölerek bulur.

::: figure fig:ogr-insert {fig=d11-ogr-insert}
Solda: bir $p_0 \to \dots \to p_5$ yolu ve yeni bir $v$ oyuncusu. Arama iki indeks tutar: $v$'yi yenen bir oyuncu ve $v$'ye yenilen daha sonraki bir oyuncu. Sonra bunların tam ortasındaki oyuncuyu sorgular. Renkli oklar baktığı oyunlardır. Sağda: $v$, onu yenen $p_1$ ile onun yendiği $p_2$ arasına girer.
:::

Arama, yolun başında $p_1 \to v$ ve sonunda $v \to p_k$ ile başlar. Sonra ortadaki oyuncuya bakar. Bu oyuncu $v$'yi yenerse yeni baş olur, $v$'ye yenilirse yeni son olur. Baş ile son yol üzerinde yan yana geldiğinde $v$ ikisinin arasına girer. $k$ oyunculu bir yol için bu, $k$ kadar soru yerine yaklaşık $\log_2 k$ soru ister.

::: algorithm alg:ogr-insertion (Ekleyerek sıralama)
1. boş yolla başlayın
2. sıradaki $v$ oyuncusunu alın. Yol boşsa ya da $v$ yolun ilk oyuncusunu yeniyorsa $v$'yi başa koyun
3. değilse ve yolun son oyuncusu $v$'yi yeniyorsa $v$'yi sona koyun
4. değilse $lo$'yu ilk, $hi$'yi son konuma eşitleyin. $hi - lo > 1$ iken $mid$ ikisinin ortası olsun. $mid$ konumundaki oyuncu $v$'yi yeniyorsa $lo = mid$, yenmiyorsa $hi = mid$ yapın. $v$'yi $hi$ konumundaki oyuncunun önüne koyun
5. oyuncu kaldıysa 2. adıma gidin, kalmadıysa yolu döndürün
:::

examples/D11/tournament programı oyunları bir tabloda tutar. $u$, $v$'yi yendiğinde `Beats[u][v]` doğrudur. Bir oyuncuyu yola koyan döngü adımı şudur.

```go file=examples/D11/tournament/tournament.go region=insert
k := len(p)
switch {
case k == 0 || t.Beats[v][p[0]]:
    p = append([]int{v}, p...)
case t.Beats[p[k-1]][v]:
    p = append(p, v)
default:
    lo, hi := 0, k-1 // p[lo] beats v, and v beats p[hi]
    for hi-lo > 1 {
        mid := (lo + hi) / 2
        if t.Beats[p[mid]][v] {
            lo = mid
        } else {
            hi = mid
        }
    }
    p = append(p[:hi], append([]int{v}, p[hi:]...)...)
}
```

Döngü, yorumu doğru tutar: `lo` konumundaki oyuncu $v$'yi yener ve $v$, `hi` konumundaki oyuncuyu yener. Böylece arama, okların yön değiştirdiği bir yerde biter. Bütün sıralama en çok yaklaşık $n \log_2 n$ oyun kullanır. Bu, iyi bir sıralama yöntemiyle aynı mertebedir. Programın testleri yolu 2000 rastgele turnuva üzerinde kontrol eder.

L. Rédei, @thm:ogr-redei teoremini 1934'te ispatladı ve daha fazlasını da ispatladı [@redei1934]: bütün oyuncuların üzerinden geçen yolların sayısı her zaman tek sayıdır. Testler bunu da en çok beş oyunculu her turnuva için kontrol eder. İspat daha zordur ve onu vermiyoruz. @fig:ogr-opening içindeki açılış turnuvasında $4, 0, 1, 2, 3, 5$ yolu, sayısı tek sayı olan bu yollardan biridir.

## Krallar

Bir sıralama en iyi oyuncuyu göstermez: $u \to v \to w \to u$ döngüsünde üç oyuncunun her biri bir sıralamanın başındadır. Gücün daha zayıf bir iddiası iki adıma bakar. Diğer her $y$ oyuncusu için ya $x \to y$ ya da bir $z$ oyuncusu için $x \to z \to y$ oluyorsa $x$ oyuncusuna kral denir. Yani bir kral, diğer her oyuncuyu ya doğrudan ya da bir yardımcı aracılığıyla yener.

::: proposition prop:ogr-king (Landau)
Her turnuvada en büyük puana sahip bir oyuncu bir kraldır.
:::

::: proof
$x$ en büyük puana sahip olsun ve bir $w$ oyuncusuna $x$'ten en çok iki adımda ulaşılmadığını varsayalım. O zaman $w \to x$ olur, çünkü aksi hâlde $x \to w$ olurdu. $z$, $x$'in yendiği bir oyuncu olsun. $z \to w$ ise $x \to z \to w$ olur ve bu iki adımlık bir yoldur. Demek ki $x$'in yendiği $s(x)$ oyuncudan her $z$ için $w \to z$ olur. $w \to x$ ile birlikte bu, $s(w) \ge s(x) + 1$ verir. Bu, $x$'in seçimiyle çelişir.
:::

::: lean prop:ogr-king
:::

H. G. Landau bu olguyu 1953'te, bir gruptaki hayvanlardan hangisinin hangisine baskın olduğunu inceleyen bir çalışmada buldu [@landau1953]. İspat, Bölüm 4'teki [[extremal-principle|ekstremal ilke]]nin iş başında olmasıdır: en büyük puana sahip oyuncuyu seçeriz ve bir karşı örnek daha büyük bir puan verirdi. @fig:ogr-king bir kralı ve ispatı gösteriyor.

::: figure fig:ogr-king {fig=d11-ogr-king}
Solda: @fig:ogr-opening içindeki turnuva. 0 numaralı oyuncu en büyük puana, yani 3'e sahiptir ve 1, 2 ve 3 numaralı oyuncuları yener (renkli oklar). 4 numaralı oyuncuya 2 numaralı oyuncu üzerinden, 5 numaralı oyuncuya 3 numaralı oyuncu üzerinden ulaşır (kalın oklar). Sağda: ispat. Bir $w$ oyuncusu $x$'i ve $x$'in yendiği her oyuncuyu yenseydi, $w$'nin puanı $x$'inkini aşardı.
:::

Bir turnuvanın birkaç kralı olabilir ve @fig:ogr-opening içinde puanı 3 olan her oyuncu bir kraldır. Hiçbir oyuncu diğer her oyuncuyu yenmiyorsa en az üç kral vardır (@exr:ogr-king-source). Bütün küçük turnuvalar üzerinde yapılan bir arama, kral sayısının hiçbir zaman tam olarak 2 olmadığını gösterir.

Puanlar bir turnuva hakkında daha fazlasını söyler. @exr:dbc-tournament, üç oyunculu döngüleri iki yoldan sayma ile saydı: $n$ oyunculu bir turnuvada bunların sayısı $\binom{n}{3} - \sum_v \binom{s(v)}{2}$'dir. Landau ayrıca, hangi sayı listelerinin bir turnuvanın puanları olduğunu da buldu. Koşulunun bir yarısı @exr:ogr-landau-necessary alıştırmasıdır.

::: check chk:ogr-tournaments
1. Beş oyuncunun puanları $4, 3, 2, 1, 0$'dır. Turnuvanın geçişli olduğunu gösterin.
2. $a \to v$, $b \to v$ ve $v \to c$ iken $v$ oyuncusunu $a \to b \to c$ yoluna yerleştirin.
3. $u \to v \to w \to u$ döngüsünde hangi oyuncular krallardır?
4. $n \ge 2$ ise her oyunu kaybeden bir oyuncu neden kral olamaz?
:::

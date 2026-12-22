---
title: Dönen doğrular
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/03-cgeo-rotating.md
source_hash: "79cc5755"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yönü seçilmiş bir doğrunun bir sol tarafı ve bir sağ tarafı vardır. Bu kısımda $S$, genel konumda bulunan $n \ge 2$ noktadan oluşan bir kümedir ve $S$'nin bir ya da iki noktasından geçen doğruları, dönerlerken izleriz. Böyle bir doğrunun solundaki nokta sayısı yalnızca doğru bir noktadan geçerken değişir. Bu, onu bir değişmez için iyi bir aday yapar.

## Verilen sayıda noktası olan doğrular

Bir yön, $S$'nin iki noktasından geçen bir doğruya paralelse özeldir. En çok $\binom{n}{2}$ özel yön vardır ve bir yön seçerken bunlardan kaçınırız.

::: lemma lem:cgeo-parallel (Her sayı için bir doğru)
$u$ özel olmayan bir yön olsun ve $0 \le k \le n - 1$ olsun. $S$'nin tek bir $p$ noktası şu özelliğe sahiptir: $p$ noktasından geçen ve yönü $u$ olan doğrunun solunda $S$'nin tam olarak $k$ noktası vardır.
:::

::: proof
$S$'nin noktalarından geçen ve yönü $u$ olan $n$ doğru paraleldir ve $u$ özel olmadığı için birbirinden farklıdır. Bunları $u$ boyunca bakarak soldan sağa listeleyin. $j$. sıradaki doğrunun solunda tam olarak önceki $j - 1$ nokta vardır. Bu yüzden $k$ sayısı $k + 1$. sıradaki doğruya aittir ve başka hiçbir doğruya ait değildir.
:::

Şimdi $S$'nin bir $q$ noktasını sabitleyin ve bir doğruyu $q$ etrafında döndürün. Diğer noktalardan hiçbir ikisi $q$ ile aynı doğru üzerinde olmadığı için, bu noktalar doğruyu teker teker keser. Her geçiş bir noktayı bir taraftan öbürüne taşır, bu yüzden soldaki sayı tam olarak bir birim değişir. @fig:cgeo-halving her iki olguyu da gösteriyor.

::: figure fig:cgeo-halving {fig=d11-cgeo-halving}
Solda: yedi nokta ve her birinden geçen, yönü sabit olan doğru. Her nokta, kendi doğrusunun solundaki nokta sayısını taşır. Sayılar $0, 1, \dots, 6$'dır ve yalnızca bir doğruda $3$ vardır. Sağda: bir doğru $Q$ etrafında saat yönünde dönüyor. Çizilen üç konumunda solunda 1, 2 ve 3 nokta vardır; doğru bir noktadan geçtikçe sayı bir değişir.
:::

::: lemma lem:cgeo-turn (Ortadaki sayı)
$k = \lfloor (n - 1)/2 \rfloor$ olsun ve $q$, $S$'nin bir noktası olsun. $q$ noktasından geçen ve yönü $u$ olan doğrunun solunda $S$'nin tam olarak $k$ noktası bulunacak şekilde, özel olmayan bir $u$ yönü vardır.
:::

::: proof
Özel olmayan bir $u_0$ yönüyle başlayın ve $q$ noktasından geçen, yönü $u_0$ olan doğrunun solundaki nokta sayısına $j$ deyin. Yönü $180°$ döndürün. Bu durumda $q$'dan geçen doğru, ters yönlü aynı doğrudur, bu yüzden sol tarafında önceden sağda olan $n - 1 - j$ nokta bulunur. Yol boyunca sayı birer birer değiştiği için $j$ ile $n - 1 - j$ arasındaki her değeri alır. Bu iki sayıdan biri en çok $\frac{n-1}{2}$, öbürü en az $\frac{n-1}{2}$ olduğundan $k$ bunların arasındadır. $k$ sayısı bir yön aralığının tamamında geçerlidir ve bu aralıktan özel olmayan bir yön alırız.
:::

## Yel değirmeni

::: example ex:cgeo-imo2011 (IMO 2011, Problem 2)
$S$, düzlemde en az iki noktadan oluşan sonlu bir küme olsun. $S$'nin hiçbir üç noktasının aynı doğru üzerinde olmadığını varsayın. Yel değirmeni, $S$'nin tek bir $P$ noktasından geçen bir $\ell$ doğrusuyla başlayan bir süreçtir. Doğru, $P$ pivotu etrafında saat yönünde, $S$'ye ait başka bir noktayla ilk kez karşılaşana kadar döner. Bu nokta olan $Q$, yeni pivot olur ve doğru şimdi $Q$ etrafında, $S$'nin bir sonraki noktasıyla karşılaşana kadar saat yönünde döner. Bu süreç sonsuza dek sürer. $S$ içinde öyle bir $P$ noktası ve $P$'den geçen öyle bir $\ell$ doğrusu seçebileceğimizi gösterin ki ortaya çıkan yel değirmeni $S$'nin her noktasını sonsuz kez pivot olarak kullansın.

Bu, Amsterdam'da yapılan olimpiyatın 2. problemidir [@imo2011]. Çözümü hiçbir formül gerektirmez, yalnızca dikkatli bir sayma ister.
:::

Başlangıçta yel değirmeninin doğrusuna bir yön verin ve yön doğruyla birlikte dönsün. Doğru bir pivot etrafında dönerken hiçbir nokta onu kesmez, çünkü doğruya ulaşan bir nokta dönüşü durdurur. Soru, pivot değişirken ne olduğudur.

::: lemma lem:cgeo-swap (Sayı pivot değişiminde korunur)
Bir pivot değişiminden hemen önce ve hemen sonra, yel değirmeninin doğrusunun solunda aynı sayıda nokta vardır.
:::

::: proof
Doğru $P$ etrafında dönsün ve $Q$ ile karşılaşsın. Koordinatları $P = (0, 0)$ olacak, doğru $x$-ekseni boyunca uzanacak ve yönü $(1, 0)$ olacak biçimde seçin. Önce $Q = (t, 0)$ ve $t > 0$ olsun. Değişimden hemen önce doğru, saat yönünde $x$-eksenine doğru döndüğü için, küçük bir $\varepsilon > 0$ için $P$'den $(1, \varepsilon)$ yönüyle geçer. $x = t$ noktasında bu doğrunun yüksekliği $\varepsilon t > 0$'dır, bu yüzden $Q$ onun altında, yani sağındadır. Değişimden hemen sonra doğru, $Q$'dan $(1, -\varepsilon)$ yönüyle geçer. $x = 0$ noktasında yüksekliği $\varepsilon t > 0$'dır, bu yüzden $P$ de onun altında, yani sağındadır.

$Q = (t, 0)$ ve $t < 0$ ise aynı hesap iki yerde de $\varepsilon t < 0$ yüksekliklerini verir ve değişimden önce $Q$, değişimden sonra $P$ solda kalır. Her iki durumda da $P$, $Q$'nun bulunduğu tarafta kalır. Diğer noktalar taraf değiştirmez, çünkü hiçbiri $PQ$ doğrusu üzerinde değildir. Böylece soldaki sayı önce ve sonra aynıdır.
:::

::: proposition prop:cgeo-windmill (Yel değirmeni)
$k = \lfloor (n - 1)/2 \rfloor$ olsun. Bir yel değirmenini, $S$'nin tek bir noktasından geçen, özel olmayan bir yöne sahip ve solunda $S$'nin tam olarak $k$ noktası bulunan bir doğruyla başlatın. Bu durumda $S$'nin her noktası sonsuz kez pivottur.
:::

::: proof
@lem:cgeo-parallel gereğince böyle bir başlangıç vardır. @lem:cgeo-swap gereğince, doğru tek bir noktadan geçtiği her an solunda tam olarak $k$ nokta bulunur.

Doğru her zaman saat yönünde döner. Her pivot değişiminde yönü özeldir ve art arda iki değişim farklı özel yönlerde olur, çünkü hiçbir üç nokta aynı doğru üzerinde değildir. Bu yüzden iki değişim arasında doğru en az, iki özel yön arasındaki en küçük açı kadar döner. Dolayısıyla toplam dönüş sınırsız büyür ve yön her tam dönüşte her açıdan bir kez geçer.

$S$'nin bir $q$ noktasını alın. @lem:cgeo-turn gereğince, $q$'dan geçen ve yönü $u_q$ olan doğrunun solunda tam olarak $k$ nokta bulunan, özel olmayan bir $u_q$ yönü vardır. Yel değirmeninin yönünün $u_q$ olduğu bir ana bakın. $u_q$ özel olmadığı için doğru yalnızca pivotundan geçer. Yönü $u_q$'dur ve solunda $k$ nokta vardır, bu yüzden @lem:cgeo-parallel içindeki teklik gereğince $q$'dan geçen doğrudur. Dolayısıyla bu anda $q$ pivottur. Bu her tam dönüşte bir kez olur, yani $q$ sonsuz kez pivottur.
:::

İspat, yel değirmenini hiçbir zaman adım adım izlemez. İki değişmez kullanır: soldaki sayı ve yönün dönmeye devam etmesi. Ayrıca her nokta için bir varlık önermesi kullanır. Başka bir sayıyla yapılan başlangıç başarısız olabilir: solunda hiç nokta bulunmayan bir doğru örtünün çevresinde döner ve pivotları yalnızca köşelerdir (@exr:cgeo-windmill-hull).

examples/D11/hull programı yel değirmenini çalıştırır. Her adımda doğrunun ilk karşılaştığı noktayı bulur. Diğer her $a$ noktası için, doğrunun $a$'ya ulaşmak üzere pivot etrafında saat yönünde dönmesi gereken açıyı $180°$ modunda ölçer ve en küçüğünü alır.

```go file=examples/D11/hull/hull.go region=step
next, best := -1, math.Inf(1)
for i, a := range pts {
    if i == p {
        continue
    }
    phi := math.Atan2(float64(a.Y-pts[p].Y), float64(a.X-pts[p].X))
    d := math.Mod(theta-phi, math.Pi)
    if d < 0 {
        d += math.Pi
    }
    if d < 1e-12 {
        d += math.Pi
    }
    if d < best {
        next, best = i, d
    }
}
```

Testler yel değirmenini en çok 15 noktalı rastgele kümeler üzerinde çalıştırır. Solunda $k$ nokta bulunan bir başlangıçtan, her nokta bir tam dönüş içinde pivot olur ve soldaki sayı hiç değişmez.

## Kırmızı ve mavi bir noktadan geçen doğru

::: proposition prop:cgeo-red-blue (Her iki rengi de yarılayan doğru)
$S$, genel konumda $n$ kırmızı ve $n$ mavi noktadan oluşsun, $n \ge 1$. $S$'nin bir kırmızı ve bir mavi noktasından geçen öyle bir doğru vardır ki iki tarafının her birinde kırmızı ve mavi noktaların sayısı eşittir.
:::

::: proof
$p$, $S$'nin en alçak noktası olsun; en alçak iki nokta varsa bunlardan en soldaki olsun. $p$ kırmızı olsun; öbür durum renkler değiştirilerek aynıdır. Diğer bütün noktalar $p$'den geçen yatay doğrunun üstünde ya da bu doğru üzerinde onun sağındadır. Bunları $p$'den çıkan ışının açısına göre $0°$'den $180°$'ye kadar listeleyin. Diğer hiçbir iki nokta $p$ ile aynı doğru üzerinde olmadığı için açılar farklıdır.

Liste boyunca yürüyün. 0 yüksekliğinde başlayın, kırmızı noktada bir yukarı, mavi noktada bir aşağı gidin. Listede $n - 1$ kırmızı ve $n$ mavi nokta vardır, bu yüzden yürüyüş $-1$ yüksekliğinde biter. Yürüyüşün $-1$'e ilk ulaştığı nokta $q$ olsun. $q$'ya giden adım aşağı yöndedir, bu yüzden $q$ mavidir ve yürüyüş $q$'dan önce 0 yüksekliğindeydi. Yani listede $q$'dan önceki noktalar eşit sayıda kırmızı ve mavi nokta içerir. @fig:cgeo-red-blue yürüyüşü gösteriyor.

$q$'dan önceki noktalar $pq$ doğrusunun bir tarafında, $q$'dan sonraki noktalar öbür tarafında yer alır. İlk grup dengelidir. $p$ ve $q$ çıkarılmış bütün küme de dengelidir, bu yüzden ikinci grup da dengelidir.
:::

::: figure fig:cgeo-red-blue {fig=d11-cgeo-red-blue}
Kırmızı noktalar dolu, mavi noktalar içi boş noktalardır. Solda: en alçak $p$ noktası ve diğer yedi nokta, $p$'den çıkan ışının açısına göre numaralanmış. $p$'den ve mavi olan 5 numaralı noktadan geçen doğrunun sağında her renkten iki, solunda her renkten bir nokta vardır. Sağda: kırmızı noktalarda yukarı, mavi noktalarda aşağı giden yürüyüş. $-1$'e ilk kez 5 numaralı noktada ulaşır.
:::

Önerme, Putnam 1979, Problem A4'ün eşlemesi için ikinci bir ispat verir. Bölüm 4 bu eşlemeyi en kısa toplam uzunlukla ispatlamıştı (@ex:xtr-putnam).

::: corollary cor:cgeo-matching (Kesişmeyen eşlemeler)
$S$, genel konumda $n$ kırmızı ve $n$ mavi noktadan oluşsun. Noktalar, hiçbir ikisi kesişmeyen doğru parçalarıyla birer kırmızı ve birer mavi noktadan oluşan $n$ ikili hâlinde birleştirilebilir.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 0$ için yapılacak bir şey yoktur. $n \ge 1$ için @prop:cgeo-red-blue içindeki $pq$ doğrusunu alın ve $p$'yi $q$'ya birleştirin. Doğrunun her tarafında daha az noktalı dengeli bir küme vardır ve tümevarım hipotezi gereğince bu kümenin kesişmeyen bir eşlemesi vardır. Bir tarafın doğru parçaları açık bir yarı düzlemde yer alır, bu yüzden ne öbür tarafın doğru parçalarıyla ne de $pq$ doğru parçasıyla kesişir.
:::

::: check chk:cgeo-rotating
1. Bir kümenin genel konumda 6 noktası var. @prop:cgeo-windmill içinde $k$ kaçtır ve doğrunun sağında kaç nokta bulunur?
2. @lem:cgeo-swap ispatında, $t < 0$ olan $Q = (t, 0)$ için hesabı yapın.
3. @prop:cgeo-red-blue ispatında yürüyüş neden $-1$'e ulaşır?
4. @prop:cgeo-windmill ispatında kullanılan anda yel değirmeninin yönü neden özel olmamalıdır?
:::

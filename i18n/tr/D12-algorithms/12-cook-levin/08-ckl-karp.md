---
title: Karp'ın listesi ve uygulamada zor problemler
source: content/D12-algorithms/12-cook-levin/08-ckl-karp.md
source_hash: "c9f508eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İndirgeme ağacı

R. M. Karp'ın 1972 tarihli makalesi 21 problem sıralamış ve her birinin NP-tam olduğunu, sağlanabilirlikten başlayan bir indirgeme zinciriyle ispatlamıştır [@karp1972]. Liste, bu bölümdeki problemlerin çoğunu içerir: her tümcesinde en çok üç literal bulunan sağlanabilirlik, klik, köşe örtüsü, kromatik sayı, yönlü ve yönsüz Hamilton döngüsü, sırt çantası probleminin bir biçimi ve parçalama problemi. Listede ayrıca küme örtüsü, tam örtü, Steiner ağaçları, geri besleme kümeleri ve 0-1 tam sayılı programlar da vardır. Bölümün başındaki @fig:ckl-opening içindeki resim, ağacın burada ispatlanan kısmını gösterir. 1979'da M. R. Garey ve D. S. Johnson, birkaç yüz NP-tam problemi indirgemeleri ve bilinen özel durumlarıyla birlikte topladı [@garey1979]. Yeni problemlerin çoğunun NP-tam olduğu artık o listedeki bir problemden yapılan indirgemeyle ispatlanır. Genellikle 3-SAT, bu bölümdeki bir çizge problemi ya da sayı içeren problemler için alt küme toplamı ve parçalama problemi seçilir.

Bu bölümdeki her ispat, Bölüm 11'deki yöntemi izledi. İndirgeme her zaman bilinen problemden yeni probleme doğru gitti. Denkliğin iki yönünün de ispatlanması gerekti. İkinci yön, yeni örneğin bir çözümünden sağlayan bir atamaya geri dönüştür; bunun için düzeneklerin temiz bir yapıyı zorlaması gerekti. @sec:ckl-independent-set içindeki üçgenlerin, @sec:ckl-colouring içindeki paletin, @sec:ckl-hamiltonian içindeki tamponların ve @sec:ckl-subset-sum içinde elde bulunmamasının amacı buydu.

## NP-zor bir problemle ne yapılır

NP-zorluk ispatı, bir problem üzerindeki işi bitirmez. Bu ispat, $\mathrm{P} = \mathrm{NP}$ olmadıkça hiçbir algoritmanın aynı anda kesin, en kötü durumda hızlı ve genel olamayacağını söyler. Her çıkış yolu bu üçünden birinden vazgeçer.

1. Kesin ve üstel. Bellman-Held-Karp tablosu, gezgin satıcı problemini $(n-1)!$ yerine $O(2^n n^2)$ adımda çözer. Birçok NP-zor problemin üstelin tabanı daha küçük olan böyle algoritmaları vardır ve G. J. Woeginger bunları 2003'te derledi [@woeginger2003]. U. Schöning'in rastgele yürüyüşü, $n$ değişkenli 3-SAT'a, bir polinom çarpan farkıyla $O((4/3)^n)$ beklenen zamanda karar verir [@schoning1999].
2. Özel durumlar. Girdinin, genel problemdekinden daha çok yapısı olabilir. 2-SAT ve iki renkle boyama P içindedir. Ağaçlardaki bağımsız kümeler, Bölüm 8'deki tabloyla doğrusal zamanda bulunur. Küçük sayılarla alt küme toplamı polinom zamanda çözülür.
3. Yaklaşım. Bir algoritma, en iyi çözüme oranı bilinen bir çarpanı aşmayan bir çözüm bulabilir. Bir maksimal eşleme, en küçük köşe örtüsünün en çok iki katı büyüklükte bir köşe örtüsü verir. C7 Kombinatoryal Optimizasyon bu tür algoritmaları ele alır. D25 Olasılıksal Olarak Denetlenebilir İspatlar ise klik gibi bazı problemler için, $\mathrm{P} = \mathrm{NP}$ olmadıkça iyi bir çarpanın mümkün olmadığını gösterir.
4. Sezgisel yöntemler. Tümce öğrenmeli, DPLL tabanlı çözücüler, sanayiden gelen milyonlarca tümceli birçok formüle karar verir, ancak süreleri için bir sınır ispatlanmamıştır.

## Rastgele formüller

Rastgele formüller, zor örneklerin nerede olduğunu gösterir. $n$ değişken ve $m = rn$ tümce alın; her tümcede üç farklı değişken ve rastgele işaretler olsun. Küçük bir $r$ oranı için hemen her formül sağlanabilirdir, büyük bir oran için hemen hiçbiri sağlanabilir değildir. Go fonksiyonu `SatisfiableFraction`, `DPLL` ile sağlanabilir formüllerin oranını ölçer.

```go file=examples/D12/sat/random.go region=random-3sat
m := int(ratio*float64(n) + 0.5)
yes := 0
for range trials {
    if _, ok := DPLL(Random3CNF(r, n, m)); ok {
        yes++
    }
}
return float64(yes) / float64(trials)
```

$n = 20$ için ve her oranda 400 formülle, sağlanabilir formüllerin oranı $r \le 2.5$ için 1.000'dir; $r = 3$'te 0.998, $3.5$'te 0.973 ve $4$'te 0.863'tür. $4.5$'te 0.532, $5$'te 0.263, $5.5$'te 0.120, $6$'da 0.045'tir ve $r = 7.5$ ile $8$'de 0'dır. $n$ büyüdükçe düşüş keskinleşir ve merkezi $r \approx 4.27$ değerine doğru kayar. S. Kirkpatrick ve B. Selman bu eşiği 1994'te ölçtü ve fizikteki faz geçişleriyle ilişkilendirdi [@kirkpatrick1994]. Eşiğe yakın formüller DPLL için en zor olanlardır, çünkü bir çözücü hem bir atama bulmak için hem de bütün atamaları dışlamak için uzun süre arama yapmak zorundadır. @exr:ckl-threshold alıştırmasında düşüşü ölçmeniz istenir.

::: check chk:ckl-karp
1. Karp'ın listesinden, bu bölümde ele alınmayan üç problemin adını söyleyin.
2. Bellman-Held-Karp algoritması yukarıdaki dört yoldan hangisini izler?
3. DPLL, $r = 10$ oranlı rastgele formülleri neden eşiğe yakın formüllerden daha hızlı dışlar?
:::

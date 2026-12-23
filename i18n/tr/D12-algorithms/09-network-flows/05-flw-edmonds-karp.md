---
title: Edmonds-Karp algoritması
source: content/D12-algorithms/09-network-flows/05-flw-edmonds-karp.md
source_hash: "d49d393b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:flw-ford-fulkerson-integer ile verilen sınır akışın değeriyle birlikte büyür ve kötü seçilmiş yollar bu sınıra ulaşabilir. @fig:flw-slow içindeki resimde değeri $2C$ olan en büyük akış, $s, a, t$ ve $s, b, t$ boyunca iki artırma ister. $s, a, b, t$ ve $s, b, a, t$ yolları sırayla alınırsa her birinin artık kapasitesi 1 olur, çünkü ikincisi $ab$ üzerindeki birimi iptal eder. Bu yolları sırayla almak $2C$ artırma gerektirir.

::: figure fig:flw-slow {fig=d12-flw-slow width=0.95}
Kötü seçilmiş yolların yavaş olduğu bir ağ. $sa$, $sb$, $at$ ve $bt$ yaylarının kapasitesi $C$, $ab$ yayının kapasitesi 1'dir. Solda: $s, a, b, t$ yolu. Sağda: $ab$ boyunca geri giden $s, b, a, t$ yolu. Her biri değere 1 ekler, bu yüzden bu yolları sırayla almak $2C$ artırma gerektirir.
:::

30 bitle yazılan $C = 10^9$ için yöntem iki milyar artırma yapar. Bu yüzden Ford-Fulkerson yönteminin çalışma süresi girdinin büyüklüğünün bir polinomuyla sınırlanmaz. J. Edmonds ve R. M. Karp bunu düzelten iki kural önerdi [@edmonds1972]. Birinci kural en büyük artık kapasiteli bir yolu alır ve @exr:flw-edmonds-karp-paper alıştırması bu kuralı ele alır. İkinci kural bu kısmın konusudur.

## En kısa artırıcı yollar

Her artırıcı yolun yay sayısının en az olduğu Ford-Fulkerson yöntemine **Edmonds-Karp algoritması** (Edmonds-Karp algorithm) denir. Genişlik öncelikli arama böyle bir yolu bulur (@alg:bfs, @thm:bfs-distance).

::: algorithm alg:flw-edmonds-karp (Edmonds-Karp algoritması)
Girdi: kaynağı $s$, kuyusu $t$ olan bir $N$ akış ağı.

1. bütün ikililer için $f(u, v) = 0$ olsun
2. şunları yineleyin:
3. $\quad$ $N_f$ içinde $s$'den genişlik öncelikli arama yapın ve ulaşılan her köşe için ona ulaşan yayı kaydedin
4. $\quad$ eğer $t$'ye ulaşılmadıysa $f$ akışını döndürün
5. $\quad$ kaydedilen yayları $t$'den $s$'ye doğru izleyin; bu, $s$'den $t$'ye en kısa bir $P$ yolunu verir
6. $\quad$ $f$ akışını $P$ boyunca, $P$'nin $\delta$ artık kapasitesi kadar artırın
:::

`ShortestAugment` adlı Go fonksiyonu döngünün bir turunu yapar. Arama `t`'ye ulaşır ulaşmaz durur. `parent` dizisi her köşeye ilk ulaşan yayı tutar ve `t`'den geriye doğru iki yürüyüş $\delta$ değerini bulur ve onu iter.

```go file=examples/D12/flow/edmondskarp.go region=edmonds-karp
parent := make([]int, g.N()) // the arc by which the search first reached each vertex
for i := range parent {
    parent[i] = -1
}
reached := make([]bool, g.N())
reached[s] = true
queue := []int{s}
for len(queue) > 0 && !reached[t] { // breadth-first search in the residual network
    u := queue[0]
    queue = queue[1:]
    for _, i := range g.Out[u] {
        if a := g.Arcs[i]; a.Cap > a.Flow && !reached[a.To] {
            reached[a.To] = true
            parent[a.To] = i
            queue = append(queue, a.To)
        }
    }
}
if !reached[t] {
    return 0
}
d := math.MaxInt // the residual capacity of the path
for v := t; v != s; v = g.Arcs[parent[v]].From {
    d = min(d, g.residual(parent[v]))
}
for v := t; v != s; v = g.Arcs[parent[v]].From {
    g.push(parent[v], d)
}
return d
```

@fig:flw-slow içindeki ağda algoritma her biri iki yaylı $s, a, t$ ve $s, b, t$ yollarını alır ve iki artırmadan sonra durur. `TestSlowNetwork` testi bunu $C = 1000$ için kontrol eder.

## Uzaklıklar hiçbir zaman azalmaz

$d_f(v)$, $N_f$ içinde $s$'den $v$'ye olan uzaklık, yani bir yolun en az yay sayısı olsun. $s$, $v$'ye ulaşmıyorsa $d_f(v) = \infty$ olsun. Analiz tek bir lemmaya dayanır.

::: lemma lem:flw-distances (Uzaklıklar hiçbir zaman azalmaz) {lean="none: the statement uses the shortest augmenting paths of the Edmonds-Karp algorithm, which this library has not stated yet"}
$f'$, @alg:flw-edmonds-karp algoritmasının $f$ akışından yaptığı bir artırmadan sonraki akış olsun. O zaman her $v$ köşesi için $d_{f'}(v) \ge d_f(v)$ olur.
:::

::: proof
Öyle olmadığını varsayalım. $d_{f'}(v) < d_f(v)$ olan köşeler arasından $d_{f'}(v)$ değeri en küçük olanı seçin. O zaman $v \ne s$ olur, çünkü $d_{f'}(s) = d_f(s) = 0$. $u$, $N_{f'}$ içinde $s$'den $v$'ye giden en kısa bir yolda $v$'den önceki köşe olsun. O zaman $d_{f'}(u) = d_{f'}(v) - 1$ olur ve $v$'nin seçimine göre $d_{f'}(u) \ge d_f(u)$ olur. İki durum vardır.

$(u, v)$, $N_f$ içinde bir yaysa $d_f(v) \le d_f(u) + 1 \le d_{f'}(u) + 1 = d_{f'}(v)$ olur. Bu, $v$'nin seçimiyle çelişir.

$(u, v)$, $N_f$ içinde bir yay değilse $c_f(u, v) = 0 < c_{f'}(u, v)$ olur. @prop:flw-augment gereğince $(u, v)$ yayının artık kapasitesi yalnızca $(v, u)$ artırıcı yol üzerinde olduğunda büyür. Bu yol $N_f$ içinde bir en kısa yoldur, bu yüzden $d_f(u) = d_f(v) + 1$ olur. O zaman $d_f(v) = d_f(u) - 1 \le d_{f'}(u) - 1 = d_{f'}(v) - 2$ olur. Bu da yine $v$'nin seçimiyle çelişir.
:::

@fig:flw-distances içindeki resim, sekiz köşeli ve on beş yaylı bir ağda uzaklıkları izliyor. Beş artırıcı yolun yay sayıları 1, 2, 2, 3 ve 6'dır. Her köşenin uzaklığı aynı kalır ya da büyür ve son artırmadan sonra $s$'den çıkan tüm yaylar dolu olur, bu yüzden $s$ başka hiçbir köşeye ulaşmaz.

::: figure fig:flw-distances {fig=d12-flw-distances width=0.95}
Sekiz köşeli ve on beş yaylı bir ağda, @alg:flw-edmonds-karp algoritmasının her artırmasından önce ve son artırmadan sonra, artık ağda her köşenin $s$'den uzaklığı. Vurgu renginde gösterilen $t$'nin uzaklığı $1, 2, 2, 3, 6$'dır, sonra $t$'ye ulaşılamaz. Hiçbir çizgi aşağı inmez. Son akışın değeri 8'dir.
:::

## Artırma sayısı

Bir $P$ yolunun $(u, v)$ yayı, artık kapasitesi $P$'nin artık kapasitesi $\delta$'ya eşitse kritiktir. Her artırıcı yolun en az bir kritik yayı vardır ve artırmadan sonra kritik yaylarının artık kapasitesi, @prop:flw-augment gereğince 0 olur. Yani bunlar artık ağdan çıkar.

::: theorem thm:flw-edmonds-karp (Edmonds ve Karp) {lean="none: the proof needs the distances in the residual network, which this library has not stated yet"}
Kapasiteler hangi gerçek sayılar olursa olsun @alg:flw-edmonds-karp en çok $nm$ artırmadan sonra durur ve bir en büyük akış döndürür. Her köşe bir yay üzerindeyse $O(nm^2)$ adımda çalışır.
:::

::: proof
Her artırıcı yol, $(u, v)$ ya da $(v, u)$ $N$'nin bir yayı olacak biçimde $(u, v)$ ikililerini kullanır ve bu tür ikililer en çok $2m$ tanedir. Her ikilinin en çok $n/2$ kez kritik olduğunu gösterelim.

$(u, v)$, $f$'den yapılan artırmada kritik olsun. Yol bir en kısa yoldur, bu yüzden $d_f(v) = d_f(u) + 1$ olur. Bu artırmadan sonra $(u, v)$ artık ağda yoktur. Bu ikili, yalnızca sonraki bir $g$ akışından yapılan bir artırma $(v, u)$ ikilisini kullandığında geri gelir ve o zaman $d_g(u) = d_g(v) + 1$ olur. @lem:flw-distances gereğince $d_g(v) \ge d_f(v)$ olduğundan
$$d_g(u) = d_g(v) + 1 \ge d_f(v) + 1 = d_f(u) + 2.$$
Yani $(u, v)$ yayının kritik olduğu iki an arasında $u$'nun uzaklığı en az 2 büyür. $(u, v)$ kritik olduğunda $u$, $s$'den $t$'ye giden bir yol üzerindedir ve $u \ne t$ olur, dolayısıyla $0 \le d(u) \le n - 2$ olur. Böylece $(u, v)$ en çok $(n - 2)/2 + 1 = n/2$ kez kritiktir.

Her artırmanın bir kritik ikilisi vardır, bu yüzden en çok $2m \cdot n/2 = nm$ artırma vardır. Sonra döngü durur ve $N_f$ içinde $s$'den $t$'ye yol kalmaz. @thm:flw-max-flow-min-cut gereğince akış bir en büyük akıştır. Döngünün her turu bir arama ve bir yol boyunca bir yürüyüştür ve $O(n + m) = O(m)$ adım sürer. Toplam $O(nm^2)$ olur.
:::

İspat hiçbir yerde tam sayı kullanmadığı için sınır irrasyonel kapasiteler için de geçerlidir. Testler $nm$ sınırını 500 rastgele ağda kontrol eder ve `TestDistancesGrow` testi @lem:flw-distances lemmasını kontrol eder. Uygulamada sayılar sınırın çok altında kalır (@exr:flw-random-compute).

## Daha hızlı algoritmalar

1970'te Y. Dinitz uzaklıkları daha iyi kullanmanın bir yolunu buldu [@dinitz2006]. Artık ağın $d$ uzaklıklarını sabitleyin ve $N_f$ içinden yalnızca $d(v) = d(u) + 1$ olan $(u, v)$ yaylarını tutun. Bu yaylar düzey çizgesini oluşturur. $N_f$ içinde $s$'den $t$'ye giden her en kısa yol düzey çizgesinin bir yoludur. Bir engelleyici akış, düzey çizgesi içinde kalan ve orada $s$'den $t$'ye giden her yolun en az bir yayını dolduran bir akıştır.

::: algorithm alg:flw-dinitz (Dinitz algoritması)
Girdi: kaynağı $s$, kuyusu $t$ olan bir $N$ akış ağı.

1. bütün ikililer için $f(u, v) = 0$ olsun
2. $N_f$ içinde $s$'den $t$'ye bir yol olduğu sürece:
3. $\quad$ $s$'den $N_f$ içindeki $d$ uzaklıklarını genişlik öncelikli aramayla hesaplayın
4. $\quad$ düzey çizgesinde $s$'den $t$'ye dolu yayı olmayan bir yol olduğu sürece:
5. $\quad\quad$ $f$ akışını böyle bir yol boyunca, yolun artık kapasitesi kadar artırın
6. $f$ akışını döndürün
:::

Dış döngünün bir turu bir evredir. İç döngü bir engelleyici akışı, her seferinde bir yol bularak kurar. Araması işe yaramaz bulduğu bir yaya bir daha dönmez. Go'da `next[u]`, `u`'nun listesinde hâlâ `t`'ye götürebilecek ilk yaydır. `u`'dan bir yay boyunca yapılan arama başarısız olursa yay evrenin geri kalanında işe yaramazdır ve `next[u]` onun ötesine geçer.

```go file=examples/D12/flow/dinitz.go region=dinitz
if u == t {
    return limit
}
for ; next[u] < len(g.Out[u]); next[u]++ {
    i := g.Out[u][next[u]]
    a := g.Arcs[i]
    if r := a.Cap - a.Flow; r > 0 && level[a.To] == level[u]+1 { // an arc of the level graph
        if d := g.blocking(a.To, t, min(limit, r), level, next); d > 0 {
            g.push(i, d)
            return d
        }
    }
}
return 0 // no path from u: later searches skip u
```

Bir evrenin her yolu düzey çizgesinin bir yayını doldurur. Hiçbir yol bir düzeyden bir alttaki düzeye inen yayı kullanmadığı için böyle bir yay evre içinde geri gelmez. Bu yüzden bir evre en çok $2m$ yol bulur. Her yol $O(n)$ adım artı `next` işaretçilerini ilerleten adımlar kadar sürer ve bunlar evre başına toplam $O(m)$ eder. Böylece bir evre $O(nm)$ adım sürer. Bir evreden sonra $N_f$ içinde $s$'den $t$'ye giden her yol öncekinden uzundur, bu yüzden $d_f(t)$ büyür ve en çok $n - 1$ evre vardır (@exr:flw-dinitz-paper). Bu, toplamda $O(n^2 m)$ adım verir.

Başka yöntemler yolları hiç kullanmaz. A. V. Goldberg ve R. E. Tarjan'ın it-yeniden etiketle yöntemi, bir köşenin gönderdiğinden fazlasını alabildiği bir ön akış tutar [@goldberg1988]. Fazlalığı daha düşük etiketli köşelere doğru yaylar boyunca iter ve itemeyen bir köşenin etiketini yükseltir. En basit biçimi $O(n^2 m)$ adım sürer, iyi veri yapılarıyla $O(nm \log(n^2/m))$ olur. 2022'de L. Chen, R. Kyng, Y. P. Liu, R. Peng, M. Probst Gutenberg ve S. Sachdeva, polinom büyüklükteki tam sayı kapasiteler için $m^{1 + o(1)}$ zamanda çalışan bir algoritma buldu [@chen2022]. Sürekli optimizasyondan yöntemler kullanır ve en küçük maliyetli akışları da bulur.

::: check chk:flw-edmonds-karp
1. @fig:flw-opening içinde sıfır akıştan başlayın. @alg:flw-edmonds-karp algoritmasının ilk yolunun kaç yayı vardır ve bu uzunlukta hangi yollar vardır?
2. $C = 5$ için @fig:flw-slow içindeki ağda Dinitz algoritması kaç artırma yapar ve kaç evrede?
3. @alg:flw-edmonds-karp algoritmasında, $t$'nin uzaklığını aynı bırakan artırmalardan art arda en çok $2m$ tane olabileceğini gösterin.
:::

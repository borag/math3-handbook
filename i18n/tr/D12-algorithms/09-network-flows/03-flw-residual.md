---
title: Artık ağlar ve artırıcı yollar
source: content/D12-algorithms/09-network-flows/03-flw-residual.md
source_hash: "4ef56f47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir akış kurmanın doğal yolu açgözlü yoldur: $s$'den $t$'ye yayları dolu olmayan bir yol bulun, yolun izin verdiği kadar gönderin ve bunu yineleyin. @fig:flw-residual içindeki resmin sol yarısı bunun nerede bozulduğunu gösteriyor. Ağın beş yayı var ve açgözlü yöntem önce $s, a, b, t$ yolu boyunca 2 birim gönderiyor. Bundan sonra $s$'den $t$'ye giden her yolda dolu bir yay vardır ve açgözlü yöntem 2 değerinde durur. Oysa $\{s\}$ kesiminin kapasitesi 3'tür ve değeri 3 olan bir akış vardır. Açgözlü yöntem $ab$ yayında kötü bir seçim yaptı ve bu seçimi geri alamaz.

Çare, bir yolun akışı iptal etmesine izin vermektir. $ab$ boyunca $b$'den $a$'ya bir birim geri göndermek, $ab$ üzerinden bir birimi kaldırır. Bu, $a$'ya ulaşan birimi $at$ boyunca gitmesi için serbest bırakır. $s$'den $b$'ye gelen birim ise $bt$ boyunca eski yolu devralır. Artık ağ, iki tür değişikliği de kaydeder.

::: definition def:flw-residual (Artık ağ)
$f$, $N$ içinde bir akış olsun. Bir köşe ikilisinin artık kapasitesi şudur:
$$c_f(u, v) = c(u, v) - f(u, v) + f(v, u).$$
Köşeleri $V$ olan ve $c_f(u, v) > 0$ olan her ikili için kapasitesi $c_f(u, v)$ olan bir $(u, v)$ yayı bulunan ağa **artık ağ** (residual network) denir ve $N_f$ ile gösterilir. $f$ için bir artırıcı yol, $N_f$ içinde $s$'den $t$'ye giden bir yoldur. Bu yolun $\delta$ artık kapasitesi, yaylarının artık kapasitelerinin en küçüğüdür.
:::

::: lean def:flw-residual
:::

Artık kapasitenin iki parçası vardır. $c(u, v) - f(u, v)$ parçası $(u, v)$ yayında kalan boşluktur, $f(v, u)$ ise ters yayda iptal edebileceğimiz akıştır. $N_f$ içindeki bir yay, $f(u, v) < c(u, v)$ olduğunda bir ileri yaydır, akışı pozitif olan bir yaya ters yönde gittiğinde ise bir geri yaydır. Hem $(u, v)$ hem $(v, u)$ yayı varsa iki parça toplanır. Artık ağın en çok $2m$ yayı vardır, çünkü $N$ içindeki her $(u, v)$ yayı en çok $(u, v)$ ve $(v, u)$ ikililerini verir.

::: figure fig:flw-residual {fig=d12-flw-residual width=0.95}
Solda: $s, a, b, t$ boyunca değeri 2 olan akışı taşıyan bir ağ, akış/kapasite olarak. $s$'den $t$'ye giden her yolda dolu bir yay vardır. Sağda: bu akışın artık ağı. Kesikli $as$, $ba$ ve $tb$ yayları akışlı yaylara ters yönde gider ve $s, b, a, t$ yolunun artık kapasitesi 1'dir.
:::

@fig:flw-residual içindeki resmin sağ yarısında $(s, b)$ yayında 1 birimlik boşluk vardır ve $(b, a)$ yayı $ab$ üzerindeki 2 birim akışı iptal edebilir. $s, b, a, t$ yolu bir artırıcı yoldur ve $\delta = \min(1, 2, 1) = 1$ olur.

## Bir akışı artırmak

$f$ akışını $N_f$ içindeki bir $P$ yolu boyunca $0 < \delta' \le \delta$ kadar artırmak için $P$'nin her $(u, v)$ yayını sırayla ele alın. $a = \min(\delta', f(v, u))$ olsun. $f(v, u)$ değerini $a$ kadar azaltın ve $f(u, v)$ değerini $\delta' - a$ kadar artırın. Yani yol önce ters yaydaki akışı iptal eder, geri kalanı için $(u, v)$ üzerindeki boşluğu kullanır. İki durumda da $u$'dan $v$'ye giden $f(u, v) - f(v, u)$ net akışı tam $\delta'$ kadar artar.

::: proposition prop:flw-augment (Artırma değeri yükseltir) {lean="none: this library has augmenting paths, but not the flow after an augmentation"}
$P$, $f$ için artık kapasitesi $\delta$ olan bir artırıcı yol ve $0 < \delta' \le \delta$ olsun. $f$ akışını $P$ boyunca $\delta'$ kadar artırmak, $|f'| = |f| + \delta'$ olan bir $f'$ akışı verir. Bu akışın artık kapasiteleri, $P$'nin her $(u, v)$ yayı için $c_{f'}(u, v) = c_f(u, v) - \delta'$ ve $c_{f'}(v, u) = c_f(v, u) + \delta'$ olur, öteki ikililerde değişmez.
:::

::: proof
$P$'nin bir $(u, v)$ yayını sabitleyin ve $a = \min(\delta', f(v, u))$ olsun. Yeni $f(v, u) - a$ değeri en az 0 ve en çok eski değer kadardır. $(u, v)$ için, $a = \delta'$ ise akış değişmez. Öteki durumda $a = f(v, u)$ olur ve yeni akış $f(u, v) + \delta' - f(v, u) \le f(u, v) + c_f(u, v) - f(v, u) = c(u, v)$ olur. Böylece kapasite koşulu sağlanır.

Korunum için şuna dikkat edin: bir yol her köşeden en çok bir kez geçer ve yalnızca $P$'nin ikilileri ile bunların tersleri değişir. $w \ne s, t$, $P$'nin bir köşesi olsun. Yol $w$'ye tek bir $(x, w)$ yayıyla girer ve $w$'den tek bir $(w, y)$ yayıyla çıkar. $x$'ten $w$'ye net akış $\delta'$ kadar artar, bu da $w$'ye giren akış eksi $w$'den çıkan akış farkını $\delta'$ kadar yükseltir. $w$'den $y$'ye net akış $\delta'$ kadar artar, bu da aynı farkı $\delta'$ kadar düşürür. Böylece $w$'de korunum sağlanır. $s$ köşesi $P$'nin ilk köşesidir ve $s$'den çıkan net akış $\delta'$ kadar artar, bu yüzden $|f'| = |f| + \delta'$ olur. Artık kapasiteler $c_f(u, v) = c(u, v) - \bigl( f(u, v) - f(v, u) \bigr)$ eşitliğinden çıkar, çünkü $u$'dan $v$'ye net akış $\delta'$ kadar artar.
:::

@fig:flw-augment içindeki resim, $s, b, a, t$ boyunca $\delta = 1$ kadar artırmayı gösteriyor. $ab$ üzerindeki akış 2'den 1'e düşer ve yeni akışın değeri 3 olur. Bu değer $\{s\}$ kesiminin kapasitesine eşittir, bu yüzden @prop:flw-weak-duality gereğince bu akış bir en büyük akıştır.

::: figure fig:flw-augment {fig=d12-flw-augment width=0.95}
Solda: @fig:flw-residual içindeki artık ağda $s, b, a, t$ artırıcı yolu. Sağda: 1 kadar artırmadan sonraki akış. $ab$ üzerindeki akış 2'den 1'e düştü, değer 3 oldu ve $\{s\}$ kesimi bunun olabilecek en büyük değer olduğunu gösteriyor.
:::

## Ford-Fulkerson yöntemi

Artırıcı yol kalmayıncaya kadar akışı bir yolun tam artık kapasitesi kadar artıran yönteme **Ford-Fulkerson yöntemi** (Ford-Fulkerson method) denir [@ford1956]. Hangi yolun seçileceğini açık bıraktığı için bir algoritma değil, bir yöntemdir.

::: algorithm alg:flw-ford-fulkerson (Ford-Fulkerson yöntemi)
Girdi: kaynağı $s$, kuyusu $t$ olan bir $N$ akış ağı.

1. bütün ikililer için $f(u, v) = 0$ olsun
2. $N_f$ içinde $s$'den $t$'ye bir yol olduğu sürece:
3. $\quad$ böyle bir $P$ yolu seçin ve $\delta$ bu yolun artık kapasitesi olsun
4. $\quad$ $f$ akışını $P$ boyunca $\delta$ kadar artırın
5. $f$ akışını döndürün
:::

$N_f$ içinde $s$'den başlayan derinlik öncelikli ya da genişlik öncelikli bir arama, $O(n + m)$ adımda bir yol bulur ya da yol olmadığını bildirir. @prop:flw-augment gereğince döngünün her adımı $f$'yi bir akış olarak korur ve değerini yükseltir. Tam sayı kapasiteler için bu, döngünün durduğunu ispatlar.

::: proposition prop:flw-ford-fulkerson-integer (Tam sayı kapasiteler) {lean="none: the proof needs the augmentation along a path, which this library has not stated yet"}
Bütün kapasiteler tam sayıysa @alg:flw-ford-fulkerson durur. Hesapladığı bütün akışlar tam sayı değerler alır. $f^*$ döndürdüğü akış ise yöntem en çok $|f^*|$ artırma yapar ve $O((n + m) |f^*|)$ adımda biter.
:::

::: proof
Artırma sayısı üzerinden tümevarımla akış tam sayı değerler alır. Başlangıç sıfır akıştır. $f$ tam değerliyse her $c_f(u, v)$ bir tam sayıdır, bu yüzden $\delta$ pozitif bir tam sayıdır ve artırılmış akış tam değerlidir. Her artırma değeri $\delta \ge 1$ kadar yükseltir. Değer 0'dan başlar ve @prop:flw-weak-duality gereğince $\{s\}$ kesiminin kapasitesini hiçbir zaman aşmaz. Bu yüzden döngü en çok $|f^*|$ kez çalışır ve her tur $O(n + m)$ adım sürer.
:::

`FordFulkerson` adlı Go fonksiyonu yolu derinlik öncelikli aramayla bulur. Özyinelemeli `augment` yöntemi, henüz görülmemiş köşeler arasında `u`'dan `t`'ye bir yol arar ve o ana kadar bulunan en küçük artık kapasiteyi `limit` içinde taşır. `t`'ye ulaşıldığında çağrılar miktarı döndürür ve geri dönerken onu yolun her yayı boyunca iter.

```go file=examples/D12/flow/fordfulkerson.go region=ford-fulkerson
if u == t {
    return limit
}
seen[u] = true
for _, i := range g.Out[u] {
    a := g.Arcs[i]
    if r := a.Cap - a.Flow; r > 0 && !seen[a.To] { // an arc of the residual network
        if d := g.augment(a.To, t, min(limit, r), seen); d > 0 {
            g.push(i, d) // the flow on the reverse arc falls by d
            return d
        }
    }
}
return 0
```

Go'da $N_f$ içindeki geri yaylar kendiliğinden gelir. Akışı $x$ olan bir yayın, kapasitesi 0 ve akışı $-x$ olan bir eşi vardır, dolayısıyla eşin artık kapasitesi $x$'tir. Hem $(u, v)$ hem $(v, u)$ ağın yaylarıysa program iki çift tutar ve $u$'dan $v$'ye giden iki yayın artık kapasiteleri toplanarak $c_f(u, v)$ eder.

::: check chk:flw-residual
1. @fig:flw-opening içindeki akışın artık ağını çizin. $s$'den $t$'ye bir yol var mı?
2. @fig:flw-residual içindeki ağda sıfır akıştan başlayın. Önce $s, a, t$ boyunca, sonra $s, b, t$ boyunca artırın. Değer şimdi kaçtır ve üçüncü bir artırıcı yol var mı?
3. $(u, v)$ ikilisinin artık kapasitesi neden hiçbir zaman negatif olmaz?
:::

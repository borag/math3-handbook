---
title: Art arda en kısa yollar
source: content/C7-combinatorial-optimization/04-flows-cuts/05-fcut-successive.md
source_hash: "c32c8405"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$s$'den $t$'ye olabildiğince ucuza 4 birim göndermek istiyorsunuz. İlk birim bir en ucuz yolu tutar. İkincisi ne yapar? Artık ağda bir en ucuz yolu tutar; orada birincinin yaptığını geri de itebilir. Bu basit plan doğrudur. Bu kısmın işi, nedenini görmek ve bütün aramaları negatif maliyetlerden uzak tutmaktır.

## Elle üç tur

| yay | $sa$ | $sb$ | $ab$ | $at$ | $bt$ |
| --- | --- | --- | --- | --- | --- |
| kapasite | 2 | 2 | 2 | 2 | 3 |
| maliyet | 1 | 3 | 1 | 4 | 1 |

*Tur 1.* En ucuz yol, maliyeti 3 olan $s, a, b, t$'dir. 2 birimlik boşluğu vardır.

*Tur 2.* Şimdi $sa$ ve $ab$ doludur. $s, b, t$ yolunun maliyeti 4'tür ve 1 birimlik boşluğu vardır, çünkü ondan sonra $bt$ dolar.

*Tur 3.* Tek yol $s, b, a, t$'dir. $ab$ boyunca geri gider ve maliyeti $3 - 1 + 4 = 6$'dır. $ab$'den 1 birim alır ve onu $at$ boyunca gönderir.

Toplam $2 \cdot 3 + 1 \cdot 4 + 1 \cdot 6 = 16$'dır. @fig:fcut-successive turları gösterir. Yolların maliyetleri artar: 3, 4, 6. $b$'den $a$'ya giden ters yayın maliyeti $-1$'dir. Demek ki Dijkstra algoritması $D_f$ üzerinde bu hâliyle çalışamaz. Bunu potansiyeller (@def:spst-potential) düzeltir.

::: figure fig:fcut-successive {fig=c7-fcut-successive width=0.95}
Üç tur. Bir köşedeki sayı, turdan sonraki potansiyelidir ve kalın yaylar turun yoludur. İki sayılı bir yay, turdan sonraki akışını ve maliyetini gösterir. Akışı olmayan yaylar kesiklidir. Üçüncü turda yol, $ab$ yayı boyunca geri gider. $t$'nin potansiyeli yolun maliyetidir: 3, 4 ve 6.
:::

## Algoritma

::: algorithm alg:fcut-successive (Ardışık en kısa yollar) {lean="none: checked by the Go tests"}
Girdi: $0 \le u \le \infty$ kapasiteleri ve $c$ maliyetleri olan bir $D$ yönlü çizgesi, $s \ne t$ köşeleri, bir $k \ge 0$ miktarı ve $u(a) > 0$ olan her $a$ yayı için $c_\pi(a) \ge 0$ olan bir $\pi$ fonksiyonu.

1. $f = 0$ alın.
2. $f$'nin değeri $k$'den küçük olduğu sürece:
   1. $c_\pi$ maliyetleri için $D_f$'de $s$'den $d(v)$ uzaklıklarını @alg:dijkstra ile bulun. $d(t) = \infty$ ise durun: değeri $k$ olan bir akış yoktur.
   2. Her $v$ köşesi için $\pi(v)$'ye $\min(d(v), d(t))$ ekleyin.
   3. $s$'den $t$'ye, bulunan bir en kısa yol boyunca olabildiğince çok, ama $k$'ye eksik olandan fazla olmamak üzere, gönderin.
3. $f$ ve $\pi$'yi döndürün.
:::

Bütün maliyetler negatif değilse $\pi = 0$ ile başlayın. Negatif maliyetler varsa ama negatif döngü yoksa, ilk $\pi$'yi Bellman ve Ford'un algoritmasının bir çalışması verir (@thm:gra-bellman-ford). 2.2. adımda bazı köşeler için $d(v) = \infty$ olabilir. Bunlara, @thm:spst-duality teoreminin ispatındaki gibi, $d(t)$ eklenir.

::: theorem thm:fcut-successive (Ardışık en kısa yollar) {lean="none: Mathlib has no network flows; checked by the Go tests"}
@alg:fcut-successive algoritmasının her turundan sonra $f$ akışının maliyeti, $s$'den $t$'ye aynı değerli bütün akışlar arasında en küçüktür ve $\pi$, $D_f$ için bir olurlu potansiyeldir. Yolların $c(P)$ maliyetleri bir turdan sonrakine hiçbir zaman azalmaz. Kapasiteler ve $k$ tam sayıysa bütün akışlar tam değerlidir ve en çok $k$ tur vardır. @alg:dijkstra algoritmasının basit bir biçimiyle her tur $O(n^2 + m)$ adım gerektirir.
:::

::: proof
Başta $\pi$, yalnızca $u(a) > 0$ olan yayları içeren $D_f = D_0$ için bir olurlu potansiyeldir. Bir turdan önce $\pi$, $D_f$ için olurlu olsun. Demek ki $c_\pi \ge 0$'dır ve Dijkstra algoritması doğrudur (yönlü çizgeler için de geçerli olan @thm:dijkstra-correct). $d'(v) = \min(d(v), d(t))$ ve $\pi' = \pi + d'$ olsun. @eq:spst-cut-off eşitliğinden sonraki hesap, artık ağın her $e = (v, w)$ yayı için $d'(w) - d'(v) \le c_\pi(e)$ olduğunu gösterir. Demek ki $c_{\pi'}(e) = c_\pi(e) + d'(v) - d'(w) \ge 0$'dır ve $\pi'$ de $D_f$ için olurludur.

$c_\pi \ge 0$ olduğundan $P$ en kısa yolu üzerinde bütün uzaklıklar en çok $d(t)$'dir. Demek ki $P$ üzerinde $d' = d$'dir. $P$'nin her $e = (v, w)$ yayı için $d(w) = d(v) + c_\pi(e)$, dolayısıyla $c_{\pi'}(e) = 0$ olur. $P$ boyunca akış gönderdiğimizde artık ağın yeni yayları yalnızca $P$'nin yaylarının ters yaylarıdır. Bunların indirgenmiş maliyeti $-0 = 0$'dır. Demek ki $\pi'$ yeni artık ağ için olurludur. @thm:fcut-optimality gereğince yeni akış, kendi değeri için en ucuzdur.

@eq:spst-telescope gereğince $c(P) = \pi'(t) - \pi'(s)$ olur. $d(s) = 0$ olduğundan $\pi(s)$ değeri hiç değişmez ve $\pi(t)$ hiçbir zaman azalmaz. Demek ki $c(P)$ maliyetleri hiçbir zaman azalmaz.

$d(t) = \infty$ ise $D_f$'de $s$'den $t$'ye yol yoktur ve @thm:flw-max-flow-min-cut gereğince $f$ bir en büyük akıştır. Demek ki değeri $k$ olan bir akış yoktur. Tam sayı veriler için bütün miktarlar tam sayıdır, dolayısıyla her tur değere en az 1 ekler.
:::

*Bir çalışma, yol üzerindeki her değer için bir en ucuz akış verir.* $\gamma(k)$, değeri $k$ olan bir akışın en küçük maliyeti olsun. $\gamma$ fonksiyonu bir tur boyunca $c(P)$ eğimiyle doğrusaldır ve eğimler hiçbir zaman azalmaz. Demek ki $\gamma$ dışbükeydir: her ek kamyon en az bir önceki kadar pahalıdır.

Go'da bir tur aşağıdadır. `dijkstra` fonksiyonu, indirgenmiş maliyetler için uzaklıkları ve her köşeye giden yoldaki son yayı döndürür.

```go file=examples/C7/flows/mincost.go region=successive
dist, last := r.dijkstra(s, pot) // distances for the reduced costs
if dist[t] == Infinite {
    break
}
for v := range pot {
    pot[v] += min(dist[v], dist[t])
}
x := value
for v := t; v != s; v, _ = r.Ends(last[v]) {
    x = min(x, r.Room[last[v]])
}
for v := t; v != s; v, _ = r.Ends(last[v]) {
    r.Push(last[v], x)
}
value -= x
```

::: pitfall pit:fcut-many-rounds (Turların sayısı)
$k$ turluk sınır polinom değildir, çünkü $k$'nin yalnızca yaklaşık $\log_2 k$ basamağı vardır. @fig:flw-slow içindeki ağı bütün maliyetleri 0 olarak alın. O zaman bütün yollar en kısadır. Beraberlikler kötü bozulursa algoritma, $C$ ve 1 kapasiteleri için $2C$ tur gerektirir. Gerçek kapasiteler ve kötü bozulan beraberliklerle hiç durmayabilir.
:::

## Atamalar

Üç işçi, her biri bir iş olmak üzere üç işi yapıyor. Tabloda her işçinin gerek duyduğu saatler vardır.

| | iş 1 | iş 2 | iş 3 |
| --- | --- | --- | --- |
| işçi 1 | 3 | 1 | 4 |
| işçi 2 | 5 | 2 | 6 |
| işçi 3 | 4 | 4 | 8 |

Her zaman kalan en küçük sayıyı alırsanız $1 + 4 + 6 = 11$ elde edersiniz. Daha iyi bir şey var mıdır? Genel olarak $C = (c_{ij})$ gerçek sayılardan oluşan bir $n \times n$ matris olsun. *Atama problemi*, $\sum_i c_{i\sigma(i)}$ toplamı en küçük olan bir $\sigma$ permütasyonu ister.

Bütün kapasiteleri 1 olan bir ağ kurun. $i$ işçisinden $j$ işine giden yayın maliyeti $c_{ij}$'dir. $s$'den her işçiye ve her işten $t$'ye giden yayların maliyeti 0'dır. Değeri $n$ olan tam değerli akışlar tam olarak atamalardır. @thm:fcut-successive gereğince algoritma, değeri $n$ olan bir en ucuz akış bulur ve bu akış tam değerlidir. Demek ki o bir en ucuz atamadır. Her tur değere tam olarak 1 ekler. *Atama problemi $n$ en kısa yol gerektirir* ve @alg:dijkstra algoritmasının basit biçimiyle bu, toplamda $O(n^3)$ adımdır. Maliyetler negatif olabilir. $s$'de ve işçilerde $\pi = 0$, $j$ işinde $\pi(j) = \min_i c_{ij}$ ve $\pi(t) = \min_j \pi(j)$ ile başlarız. O zaman bütün yayların indirgenmiş maliyetleri negatif değildir.

::: example ex:fcut-assignment (Üç işçi)
Birinci tur en ucuz elemanı, iş 2 için işçi 1'i, 1 maliyetiyle kullanır. İkinci turda işçi 3, 4 maliyetiyle iş 1'i alır (maliyeti aynı olan başka bir yol daha vardır). Üçüncü turda işçi 2 iş 2'yi alır ve işçi 1 iş 2'den iş 3'e geçer. Bu yolun maliyeti $2 - 1 + 4 = 5$'tir. Toplam $1 + 4 + 5 = 10$'dur: işçi 1 iş 3'ü, işçi 2 iş 2'yi, işçi 3 iş 1'i yapar. Elemanlar $4 + 2 + 4$'tür.

Son potansiyeller 10'un en iyi olduğunu ispatlar. İşçiler için 1, 0, 0, işler için 4, 2, 5'tirler. Her eleman için $\pi(j) - \pi(i) \le c_{ij}$ olur. Bir atama her satırı ve her sütunu bir kez kullanır, dolayısıyla toplamı en az $(4 + 2 + 5) - (1 + 0 + 0) = 10$'dur.
:::

::: check chk:fcut-successive
1. Üç turlu örnekte 3 birim göndermenin maliyeti nedir? Ve neden değeri 5 olan bir akış yoktur?
2. @ex:fcut-assignment içinde işçi 2'nin iş 1 için artık yalnızca 3 saate gereksinimi var. En iyi toplam nedir ve onu hangi sertifika ispatlar?
3. @alg:fcut-successive algoritmasının 2.2. adımı neden $d(v)$ değil de $\min(d(v), d(t))$ ekler? İki neden verin.
:::

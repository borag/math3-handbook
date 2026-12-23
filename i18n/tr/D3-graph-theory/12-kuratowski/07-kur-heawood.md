---
title: Yüzeyler üzerindeki çizgeler
source: content/D3-graph-theory/12-kuratowski/07-kur-heawood.md
source_hash: "da0fccab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemsel olmayan bir çizge, simit gibi başka bir yüzeyde yine de kesişmesiz çizilebilir. Bu tür yüzeylerdeki boyamalar için P. J. Heawood 1890'da bir sınır buldu [@heawood1890]. Klein şişesi dışındaki her kapalı yüzeyde bu sınır kesin cevaptır; Klein şişesinde sınır 7 verir, ama 6 renk yeter. Küre için sınır dört renk teoremidir ve Heawood'un argümanı bu teoremi ispatlamaz. Bu kısım yüzeyler üzerindeki çizimleri kombinatoryal bir nesneyle, döndürme sistemiyle anlatır. Tanımların ötesinde topoloji gerektirmez.

## Döndürme sistemleri

Bir çizgeyi düzlemde çizin ve bir $v$ köşesindeki ayrıtlara saat yönünün tersi sırayla bakın. Her köşe için bir tane olan bu sıralar yüzleri zaten belirler. $u$'dan $v$'ye bir ayrıt boyunca yürüyün ve $v$'de, $v$ köşesindeki sırada $vu$'dan sonra gelen ayrıta dönün. Böyle bir yürüyüş, yüz sağ tarafta kalacak biçimde bir yüzün çevresinde döner.

::: definition def:kur-rotation-system (Döndürme sistemi)
Bir $G$ çizgesinin **döndürme sistemi** (rotation system), her $v$ köşesi için $N(v)$'nin bir devirli sırasının seçilmesidir. [Dart]{.idx}, yönü olan bir ayrıttır; $uv$ ayrıtı için $(u, v)$ gibi. $(u, v)$'den sonraki dart $(v, w)$'dir; burada $w$, $v$ köşesindeki devirli sırada $u$'yu izler. Bu kurala göre dartlardan oluşan bir devire **yüz yürüyüşü** (face walk) denir. Yüz yürüyüşlerinin sayısına $f$ diyoruz.
:::

::: lean def:kur-rotation-system
:::

Bu kural dartların bir permütasyonudur: $(v, w)$'den önceki dart $(u, v)$'dir; burada $u$, $v$ köşesinde $w$'den önce gelir. Bu yüzden her dart tek bir yüz yürüyüşünde yer alır. @alg:kur-faces bu kuralı izler.

::: algorithm alg:kur-faces (Yüz izleme)
Girdi: bir çizgenin döndürme sistemi.

1. bütün dartları kullanılmamış olarak işaretleyin
2. kullanılmamış her $d$ dartı için: $d$'ye dönene kadar kuralı $d$'den başlayarak izleyin, yol üzerindeki dartları kullanılmış olarak işaretleyin ve onları bir yüz yürüyüşü olarak çıktı verin
:::

`examples/D3/planarity` içindeki `Faces` fonksiyonu her komşunun devirli sıradaki yerini saklar, bu yüzden her adım ortalama olarak sabit zaman alır:

```go file=examples/D3/planarity/planarity.go region=faces
used := make([]map[int]bool, n)
for v := range used {
    used[v] = make(map[int]bool)
}
var faces [][][2]int
for u := range r {
    for _, v := range r[u] {
        if used[u][v] {
            continue
        }
        var face [][2]int
        for a, b := u, v; !used[a][b]; {
            used[a][b] = true
            face = append(face, [2]int{a, b})
            w := r[b][(pos[b][a]+1)%len(r[b])] // the neighbour after a around b
            a, b = b, w
        }
        faces = append(faces, face)
    }
}
```

$0, 1, 2, 3$ köşeli $K_4$'ü alın. $0: (1, 2, 3)$, $1: (0, 3, 2)$, $2: (0, 1, 3)$, $3: (0, 2, 1)$ sıraları bir düzlem çiziminden gelir ve uzunluğu 3 olan 4 yüz yürüyüşü verir. Bunun yerine her köşe komşularını artan sırayla yazarsa, $(0, 1)$'den başlayan yürüyüş $(0,1), (1,2), (2,3), (3,0)$ olur ve kalan 8 dart uzunluğu 8 olan tek bir yürüyüş oluşturur. Yani bu döndürme sistemi için $f = 2$'dir.

## Cins

Düzlemdeki bağlantılı bir çizge çiziminde Euler formülüne göre $n - m + f = 2$ olur. Başka döndürme sistemlerinde $n - m + f$ daha küçüktür ve 2'şer 2'şer azalır.

::: theorem thm:kur-genus-integer (Döndürme sistemleri için Euler eşitsizliği) {lean="none: needs rotation systems and counts of faces; the proof is long"}
Bağlantılı bir çizgenin bir döndürme sistemi için $2 - n + m - f$ çift bir sayıdır ve en az 0'dır.
:::

::: proof
Her yalıtılmış köşeyi kendi başına bir yüz yürüyüşü sayarız ve $c$ bileşen sayısı olmak üzere $\Phi = n - m + f - 2c$ sayısının çift ve en çok 0 olduğunu ispatlarız. Bağlantılı bir çizge için bu, iddianın kendisidir. Döndürme sisteminden bir $uv$ ayrıtını silin; yani $v$'yi $u$ köşesindeki sıradan, $u$'yu $v$ köşesindeki sıradan silin. $d = (u, v)$ ve $d' = (v, u)$ olsun. $d$'den önceki dart artık $d'$'den sonraki darta, $d'$'den önceki dart ise $d$'den sonraki darta geçer. Diğer bütün adımlar aynı kalır.

$d$ ve $d'$ iki farklı yüz yürüyüşünde yer alıyorsa bu iki yürüyüş birleşir ve $f$ 1 azalır. Burada $uv$ bir köprü değildir, çünkü bir köprü boyunca çıkan yürüyüş aynı köprüden geri dönmek zorundadır. Bu yüzden $\Phi$ değişmez. $d$ ve $d'$ tek bir $d, A, d', B$ yürüyüşünde yer alıyorsa yürüyüş $A$ ve $B$ olmak üzere ikiye ayrılır ve $f$ 1 artar. O zaman $\Phi$ 2 artar; $uv$ bir köprüyse ve $c$ 1 artıyorsa aynı kalır. Bütün ayrıtlar silindiğinde $\Phi = n - 0 + n - 2n = 0$ olur. Demek ki $\Phi$ başlangıçta çift ve en çok 0'dı.
:::

::: definition def:kur-genus (Cins)
Bağlantılı bir çizgenin bir döndürme sisteminin **cins**i (genus) $g = (2 - n + m - f)/2$'dir. Bağlantılı bir $G$ çizgesinin $\gamma(G)$ cinsi, döndürme sistemlerinin en küçük cinsidir.
:::

::: lean def:kur-genus
:::

$g$ cinsli bir döndürme sisteminin her yüz yürüyüşüne bir çokgen yapıştırın. Sonuç kapalı bir yüzeydir, yani $g$ kulplu bir küredir ve çizge onun üzerinde kesişmesiz durur. 0 cinsli döndürme sistemleri düzlemdeki çizimlerdir ve bağlantılı bir çizge ancak ve ancak $\gamma(G) = 0$ ise düzlemseldir. Topolojiden gelen bu olguları ispatlamıyoruz. G. Gonthier'nin dört renk teoreminin biçimsel ispatı, düzlem haritasının tanımı olarak $n - m + f = 2$ eşitliğinin kendisini alır [@gonthier2008] ve Kısım 8 buna döner.

Artan sıralı $K_4$ döndürme sisteminde $g = (2 - 4 + 6 - 2)/2 = 1$ olur, bu yüzden simit üzerinde durur. `examples/D3/planarity` içindeki testler $K_5$, $K_{3,3}$ ve Petersen çizgesinin bütün döndürme sistemlerini dener ve her biri için cins 1 bulur.

@prop:planar-edge-bound sınırı bütün yüzeylere genişler. $n \ge 3$ köşeli basit bağlantılı bir çizgede her yüz yürüyüşünün uzunluğu en az 3'tür. Böylece $3f \le 2m$ olur ve $n - m + 2m/3 \ge 2 - 2g$ eşitsizliği şunu verir:
$$ m \le 3(n - 2 + 2g) . $$ {#eq:kur-genus-edges}
Bu yüzden böyle her çizge için $\gamma(G) \ge (m - 3n + 6)/6$ olur.

## Heawood sınırı

$g \ge 0$ tam sayısı için
$$ H(g) = \left\lfloor \frac{7 + \sqrt{1 + 48 g}}{2} \right\rfloor $$ {#eq:kur-heawood}
sayısına $g$'nin **Heawood sayısı** (Heawood number) denir. Böylece $H(0) = 4$, $H(1) = 7$, $H(2) = 8$ ve $H(3) = 9$ olur. $h = H(g)$ sayısı, $(h - 3)(h - 4) \le 12 g$ koşulunu sağlayan en büyük tam sayıdır.

::: theorem thm:kur-heawood (Heawood teoremi) {lean="none: needs graphs on surfaces and Euler's formula for them"}
$g \ge 1$ olsun ve $G$, bütün bileşenlerinin cinsi en çok $g$ olan bir çizge olsun. O zaman $\chi(G) \le H(g)$ olur.
:::

::: proof
$h = \chi(G)$ olsun ve $h \ge 8$ varsayalım; aksi hâlde $h \le 7 = H(1) \le H(g)$ olur. $G$'nin bir bileşeninin kromatik sayısı $h$'dir ve bu bileşen, bağlantılı olan bir $h$-kritik $G'$ alt çizgesi içerir. O bileşenin cinsi en çok $g$ olan bir döndürme sistemini $G'$'ye kısıtlayın. @thm:kur-genus-integer ispatına göre ayrıt ve köşe silmek $\Phi$'yi düşürmez, bu yüzden kısıtlamanın cinsi en çok $g$'dir. @thm:vcol-critical-degree gereğince $G'$'nin her köşesinin derecesi en az $h - 1$'dir. $n \ge h$ ve $12 g - 12 \ge 0$ olduğundan, $G'$ için $n$ ve $m$ ile ve @eq:kur-genus-edges kullanarak şunu buluruz:
$$ (h - 1)\, n \le 2m \le 6n - 12 + 12 g , \qquad \text{yani} \qquad h - 7 \le \frac{12 g - 12}{n} \le \frac{12 g - 12}{h} , $$
Buradan $h^2 - 7h + 12 \le 12 g$, yani $(h - 3)(h - 4) \le 12 g$ ve $h \le H(g)$ çıkar.
:::

$g = 0$ için son adım bozulur, çünkü $12 g - 12 < 0$'dır ve $H(0) = 4$ sınırı dört renk teoremidir. Yani $g$ kulplu küreler arasında, Heawood'un argümanının gerçeğe ulaşmadığı tek durum $g = 0$ durumudur.

::: corollary cor:kur-k7-torus (Simitte yedi renk) {lean="none: needs graphs on the torus; the drawing of K_7 is explicit but long"}
Simit üzerindeki çizgeler 7-boyanabilirdir ve $K_7$ simit üzerinde durur.
:::

::: proof
İlk iddia, $H(1) = 7$ ile @thm:kur-heawood teoremidir. İkincisi için $0, \dots, 6$ köşelerini ve $i$ köşesinde 7 modülünde $i + 1, i + 5, i + 4, i + 6, i + 2, i + 3$ devirli sırasını alın. @alg:kur-faces hepsinin uzunluğu 3 olan 14 yüz yürüyüşü verir ve $g = (2 - 7 + 21 - 14)/2 = 1$ olur.
:::

@fig:kur-torus içindeki resim bu döndürme sistemini, karşılıklı kenarları yapıştırılmış bir kare üzerinde çizer; bu da simittir. Yani simit için kesin cevap 7'dir. G. Ringel ve J. W. T. Youngs tam çizgelerin cinsinin hesabını 1968'de tamamladı [@ringel1968].

::: theorem thm:kur-ringel-youngs ($K_n$'nin cinsi) {lean="none: needs graphs on surfaces; the proof is very long"}
$n \ge 3$ için $\gamma(K_n) = \lceil (n - 3)(n - 4)/12 \rceil$ olur.
:::

$h = H(g)$ için $(h - 3)(h - 4) \le 12 g$ olur, bu yüzden $K_h$'nin cinsi en çok $g$'dir ve $h$ renk gerektirir. Dolayısıyla, @fig:kur-heawood içindeki resimde görüldüğü gibi, $H(g)$ her $g \ge 1$ için kesin sınırdır.

::: figure fig:kur-torus {fig=d3-kur-torus width=0.55}
Simit üzerinde $K_7$. Karenin karşılıklı kenarları yapıştırılmıştır. $i$ köşesi, 1 modülünde alınan $(i/7, 3i/7)$ noktasında durur. Ayrıtlar $(1, 3)/7$, $(2, -1)/7$ ve $(3, 2)/7$ olmak üzere üç doğrultu boyunca uzanır ve 14 yüzün hepsi üçgendir. Herhangi iki köşe komşudur, bu yüzden 7 renk gerekir.
:::

::: figure fig:kur-heawood {fig=d3-kur-heawood width=0.7}
$g = 0, 1, \dots, 10$ için $H(g)$ Heawood sayısı (noktalar), $(7 + \sqrt{1 + 48g})/2$ eğrisinin altında. $g \ge 1$ için bu, cinsi $g$ olan çizgelerin kromatik sayılarının en büyüğüdür. $g = 0$ için 4 sınırı dört renk teoremini gerektirir.
:::

::: check chk:kur-heawood
1. $H(4)$ ve $H(5)$ değerlerini hesaplayın.
2. @eq:kur-genus-edges ile $K_8$'in simit üzerinde durmadığını gösterin.
3. 10 köşeli ve 20 ayrıtlı bağlantılı bir çizgenin bir döndürme sisteminin 8 yüz yürüyüşü var. Cinsi kaçtır?
:::

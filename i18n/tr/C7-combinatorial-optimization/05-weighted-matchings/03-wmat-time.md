---
title: "Çiçek algoritması ve süresi"
source: content/C7-combinatorial-optimization/05-weighted-matchings/03-wmat-time.md
source_hash: "871d18b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki taraflı bir çizgede uzunluğu tek sayı olan döngü yoktur. Başka çizgelerde bir artırıcı yol araması böyle bir döngüyle karşılaşabilir ve D3 o zaman ne yapılacağını gösterir: [[blossom|çiçek]] denen, uzunluğu tek sayı olan döngüyü tek bir köşeye büzün. Bu, @alg:gmat-blossom algoritmasıdır ve @thm:gmat-blossom-correct onun bir en büyük eşleme bulduğunu söyler. Algoritmaya, ayrıtların maliyetlerinin olduğu Kısım 5.5'te yeniden ihtiyacımız var. Bu yüzden şimdi bir programın onu nasıl yürüttüğüne ve bunun kaç adım sürdüğüne bakıyoruz.

Kullandığımız kelimeler şunlardır. Bir evre, her serbest köşede bir ağaçla başlar. Köküne uzaklığı çift sayı olan bir köşe *dış*, tek sayı olan bir köşe *iç* köşedir. D3 bunlara çift ve tek köşe der. Bir iç köşenin, dış köşe olan bir ebeveyni vardır ve eşlemedeki eşi de dış köşedir. Büzülmüş bir çiçeğin bütün köşeleri dış sayılır. Arama, bir dış köşenin her ayrıtına bakar.

## Küçük çizgeyi kurmayın

Her büzme için yeni bir çizge kurmak yavaş olurdu. Program çizgeyi olduğu gibi tutar ve her köşe için bir kaydı olan tabloları vardır:

- `mate`, eşlemedeki eş;
- `parent`, her iç köşe için ebeveyn;
- `base`, $v$'yi içeren büzülmüş köşenin bir adı: iki köşenin tabanı aynıysa ikisi aynı büzülmüş köşededir;
- `bridge`, iç köşe olup bir büzmede dış köşeye dönüşen her köşe için köprü.

Bir çiçeğin tabanı, ağacın ona girdiği köşedir; bu yüzden tabanın eşi dışarıdadır ya da taban köktür. Hiçbir çiçekte olmayan bir köşe kendi tabanıdır. $uv$ ayrıtı, aynı ağacın tabanları farklı iki dış köşesini birleştirsin. Program $u$'dan ve $v$'den köke doğru, tabandan tabana giderek iki yol bir $b$ tabanında buluşana kadar ilerler. Yolda $b$'den önce gelen bütün köşeler $b$ tabanını alır; yolun orada geçtiği çiçeklerin bütün öbür köşeleri de öyle. Büzme budur.

`bridge` tablosu başka bir problemi çözer. Sonraki bir aramanın, çiçeğin içindeki bir $z$ köşesinde biten bir artırıcı yola ihtiyacı olduğunu varsayın. Çiçekten dışarı çıkan yolu nasıl buluruz? $z$ ağaçta dış köşeyse önceki gibi eşine, sonra ebeveyne gideriz. $z$ iç köşeyse döngüyü öbür yönde dolaşmak zorundayız. Bu yol, döngüyü kapatan $uv$ ayrıtından geçer. Bu yüzden bu ayrıtı, $z$ tarafındaki ucu başta olmak üzere $z$'ye yazarız.

::: example ex:wmat-bridge (Bir çiçeğin içinden geçen yol)
Çizgenin köşeleri $r, a, b, c, d, e, f, g$, ayrıtları $ra$, $ab$, $bc$, $bd$, $cd$, $ce$, $ef$, $fg$ olsun. Eşleme $ab$, $cd$, $ef$'dir ve $r$ ile $g$ serbesttir. $r$'den başlayan arama $a$'yı iç, $b$'yi dış köşe yapar; $g$'den başlayan arama $f$'yi iç, $e$'yi dış köşe yapar. Sonra $b$, $c$'yi iç, $d$'yi dış köşe yapar. Şimdi $bd$ ayrıtı bir ağacın iki dış köşesini birleştirir. Köke giden iki yol $b$'de buluşur. Bu yüzden $b$, $c$, $d$ köşeleri tabanı $b$ olan bir çiçek oluşturur ve program $c$'ye $d$'den $b$'ye giden köprüyü yazar.

Şimdi $ec$ ayrıtı iki ağacın dış köşelerini birleştirir. $e$'den $e, f, g$ diye gideriz. $c$'den köprüye geri gideriz, bu $c, d$'dir; sonra köprüden $b$'ye geçeriz ve ardından $b, a, r$ gelir. Artırıcı yol şudur:
$$ g, f, e, c, d, b, a, r . $$
Yeni eşleme $gf$, $ec$, $db$, $ar$'dir. Bu eşleme mükemmeldir.
:::

Programdaki büzme şudur. `meet` fonksiyonu $b$ tabanını bulur.

```go file=examples/C7/matching/cardinality.go region=shrink
b := f.meet(u, v)
in := make([]bool, len(f.base)) // the bases on the cycle
for _, side := range [][2]int{{u, v}, {v, u}} {
    for x := f.base[side[0]]; x != b; x = f.base[f.parent[f.mate[x]]] {
        z := f.mate[x] // an inner vertex; it becomes outer
        f.bridge[z], f.outer[z] = side, true
        in[x], in[z] = true, true
        fresh = append(fresh, z)
    }
}
for x := range f.base {
    if in[f.base[x]] {
        f.base[x] = b
    }
}
```

Şu fonksiyon da bir `x` dış köşesinden köküne giden alterne yolu bulur. İkinci bir argümanla `stop` köşesinde durur.

```go file=examples/C7/matching/cardinality.go region=path
for {
    if q := f.bridge[x]; q[0] >= 0 { // x was inner: go back to the bridge and over it
        back := f.path(q[0], x)
        slices.Reverse(back)
        p, x = append(p, back...), q[1]
        continue
    }
    p = append(p, x)
    z := f.mate[x]
    if z < 0 {
        return p // x is the root
    }
    p = append(p, z)
    if z == stop {
        return p
    }
    x = f.parent[z]
}
```

## Sayım

Bu fonksiyon her zaman bir yol verir mi? Köprüden önceki parça ile köprüden sonraki parça kesişmemelidir. Bir sonraki ispatın ilk yarısı budur. Bir adım, bir ayrıta bakmak ya da bir tablonun bir kaydına erişmektir.

::: proposition prop:wmat-cardinality-time (En büyük eşleme için süre) {lean="none: the statement counts the steps of an algorithm"}
$G$, $n$ köşeli ve $m$ ayrıtlı, ilmeği olmayan bir çizge olsun. Dört tabloyla çiçek algoritması en çok $n/2 + 1$ evreden sonra bir en büyük eşleme bulur. Her evre $O(n^2 + m)$ adım sürer. Demek ki paralel ayrıtları olmayan bir çizge $O(n^3)$ adım ister.
:::

::: proof
Program @alg:gmat-blossom ile aynı seçimleri yapar ve onları tablolara yazar. Bu yüzden, programın yolları doğruysa, @thm:gmat-blossom-correct gereğince son eşleme bir en büyük eşlemedir. Paralel ayrıtlar hiçbir şeyi değiştirmez, çünkü program ikincisini atlar ya da ona birincisi gibi davranır.

*Yollar.* Şu iddiayı bir evrenin olayları üzerinden tümevarımla gösteriyoruz. Fonksiyon her $x$ dış köşesi için $x$'ten ağacının köküne giden bir $P(x)$ alterne yolu verir. $x$ kök değilse $P(x)$, eşlemenin $x$'teki ayrıtıyla başlar. $x$'in çiçeğinin içinde tabana kadar gider, sonra yalnızca oradan köke giden ağaç yolu üzerindeki büzülmüş köşeleri ziyaret eder.

Başlangıçta her $x$ kökü için $P(x) = x$'tir. $u$, $v$'yi iç köşe ve $v$'nin $w$ eşini dış köşe yaptığında $P(w)$ önce $w, v$, sonra $P(u)$'dur. $v$ ve $w$ köşeleri ormanda değildi, bu yüzden bu bir yoldur.

Şimdi $uv$ ayrıtı bir döngüyü kapatsın ve köke giden iki yol $b$ tabanında buluşsun. Eski dış köşelerin yolları değişmez ve bunlar yeni çiçek için de iddia edilen biçimdedir. $z$, $u$ tarafında yeni bir dış köşe olsun. $z$ iç köşeydi ve $u$'nun çiçeğinden $b$'ye giden ağaç yolunun üzerindedir. Bu yüzden $P(u)$, $z$'yi ziyaret eder ve $z$'ye $z$'nin eşinden gelir. Fonksiyon $P(z)$'yi iki parçada verir. İlk parça, $P(u)$'nun $u$'dan $z$'ye kadar olan bölümünün ters yönde yürünmesidir. Bu parça $z$'de eşlemenin bir ayrıtıyla başlar ve $u$ tarafında, $b$'den önceki büzülmüş köşelerde kalır. İkinci parça $P(v)$'dir. Bu parça $v$ tarafındaki büzülmüş köşelerde, tabanı $b$ olan büzülmüş köşede ve ondan sonrakilerde kalır. Demek ki iki parçanın ortak köşesi yoktur. İlk parça $u$'da, eşlemenin $u$'daki ayrıtıyla biter. $uv$ ayrıtı eşlemede değildir, çünkü bir dış köşenin eşi bir iç köşedir ya da onunla aynı çiçektedir. $v$ kök değilse $P(v)$ eşlemenin bir ayrıtıyla başlar. Demek ki $P(z)$ alternedir.

Bir $uv$ ayrıtı iki ağacı birleştirdiğinde $P(u)$'nun tersi, $uv$ ayrıtı ve $P(v)$ bir artırıcı yol oluşturur, çünkü ağaçların ortak köşesi yoktur.

*Evreler.* Son evre dışında her evre eşlemeye bir ayrıt ekler. Bu yüzden en çok $n/2 + 1$ evre vardır.

*Bir evre.* Arama her ayrıta en çok iki kez, her ucundan bir kez bakar. Ormana iki köşe eklemek sabit sayıda adım sürer ve bu en çok $n/2$ kez olur. Bir büzme, en çok $n$ köşeli iki yol boyunca yürür ve sonra `base` tablosunu bir kez baştan sona geçer. Bu $O(n)$'dir. Her büzme en az bir iç köşeyi dış köşe yapar, çünkü $u$ ile $v$'nin tabanları farklıdır. İç köşelerin eşleri farklıdır, bu yüzden bir evre en çok $n/2$ köşeyi iç köşe yapar. Demek ki en çok $n/2$ büzme vardır ve bunlar toplam $O(n^2)$ adım sürer. `path` fonksiyonu yolun her köşesi için kendini en çok bir kez çağırır ve her çağrıda en çok $n$ kayıt kopyalar. Bu yüzden bir yol $O(n^2)$ adım sürer ve bir evre en çok iki yol bulur. Toplamda bu $O(n^2 + m)$ eder. Paralel ayrıtlar yoksa $m \le n(n-1)/2$'dir.
:::

D3'te bu sayımın, oradaki program için kısa bir biçimi vardır. Buradaki ispat ona iç içe çiçeklerden geçen yolları ekler.

::: pitfall pit:wmat-bridge (Ebeveyn yetmez)
$c$'den eşi $d$'ye ve sonra $d$'nin ebeveynine giden bir program örnekte başarısız olur: $d$ hiç iç köşe olmadı ve ebeveyni yoktur. Bir zamanlar iç köşe olan bir köşenin kendi ebeveyni vardır, ama bu ebeveynden geçen yol eşlemenin bir ayrıtıyla başlamaz.
:::

::: check chk:wmat-time
1. Örnekte $ce$'nin yerini $de$ ayrıtı alsın. Program şimdi hangi artırıcı yolu bulur? Köprüye ihtiyacı olur mu?
2. Bir döngüyü kapatan ayrıtın iki ucunun tabanları neden farklıdır?
3. Bir evre 7 köşeyi iç köşe yapıyor. Hiçbir çiçek büzülmemişse ve 3 ağaç varsa kaç köşe dıştır?
4. Program bir evreyi ilk artırıcı yolda bitirebilir ya da devam edip başka yollar da arayabilir. İspat bu ikisinden hangisini sayar?
:::

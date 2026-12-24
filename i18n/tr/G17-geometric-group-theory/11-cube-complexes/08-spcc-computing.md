---
title: Hesaplama
source: content/G17-geometric-group-theory/11-cube-complexes/08-spcc-computing.md
source_hash: "37aac54b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 11.4'teki iki hamle hızlı bir algoritma verir. Kısım 11.6'daki tamamlama için ise yalnızca ok tabloları gerekir.

::: algorithm alg:spcc-normal-form (Normal biçim)
Girdi: bir $\Gamma$ çizgesi, harflerin bir sıralaması ve bir $w$ kelimesi. Çıktı: $w$'nin $A_\Gamma$ içindeki normal biçimi.

1. Boş kelime $r$ ile başlayın. $w$'nin her $x$ harfi için, soldan sağa doğru, $r$'nin sonundan geriye giderek $x$'e bağlı olan bütün harfleri geçin. Sıradaki harf $x^{-1}$ ise onu $r$'den silin. Değilse $x$'i $r$'nin sonuna ekleyin.
2. $r$'nin, kendilerinden önceki bütün harflere bağlı olan harflerine bakın. Bunlardan harflerin sıralamasında ilk olanı çıktıya taşıyın. $r$ boş olana kadar bunu $r$'nin geri kalanıyla tekrarlayın.
:::

*Adım 1 doğrudur.* $r$ kelimesi her an indirgenmiştir. $rx$ indirgenmiş değilse, @lem:spcc-cancel gereğince $r = p\,x^{-1}u$ olur ve $x$, $u$'nun her harfine bağlıdır. Aramanın bulduğu budur ve $A_\Gamma$ içinde $rx = p\,u$ olur. $r \sim p\,u\,x^{-1}$ olduğundan $p\,u$ kelimesi indirgenmiştir. *Adım 2 doğrudur.* Bir harf yer değiştirmelerle en öne ancak ve ancak kendisinden önceki bütün harflere bağlı ise taşınabilir. Böylece $r$'ye denk olan bütün kelimelerin ilk harflerinin en küçüğünü buluruz. Geriye kalan, @thm:spcc-normal-form ispatındaki gibi, yer değiştirmeler farkıyla belirlidir. $n$ harfli bir kelime için adım 1 en çok $n^2$ karşılaştırma gerektirir. Adım 2 ise programdaki basit biçimiyle en çok bir sabit çarpı $n^3$ karşılaştırma gerektirir.

Programda harfler sayılardır: $2v$, $v$ köşesinin yerine, $2v + 1$ ise onun tersinin yerine geçer. Buna göre `x^1`, `x` harfinin tersidir.

```go file=examples/G17/cubes/raag.go region=reduce
// Reduce cancels each letter against the last letter of the word before it that blocks it.
func (g Graph) Reduce(w []Letter) []Letter {
    var out []Letter
    for _, x := range w {
        i := len(out) - 1
        for i >= 0 && g.Joined(out[i], x) {
            i--
        }
        if i >= 0 && out[i] == x^1 {
            out = slices.Delete(out, i, i+1)
        } else {
            out = append(out, x)
        }
    }
    return out
}
```

$a, b, c, d$ yolu ve $a, a^{-1}, b, b^{-1}, \dots$ sıralaması için program şu normal biçimleri verir. Büyük harf bir tersi gösterir.

| Kelime | Normal biçim | Kelime | Normal biçim |
|---|---|---|---|
| $cabACB$ | boş | $abcABC$ | $acAC$ |
| $adAD$ | $adAD$ | $dacDbA$ | $dacDAb$ |
| $bacBC$ | $a$ | $cbaBdC$ | $caCd$ |

::: algorithm alg:spcc-complete ($g \notin H$ olduğunu gösteren bir örtü)
Girdi: bir $\Gamma$ çizgesi, $S_\Gamma$'ya bir yerel izometrisi olan ve $\sigma_x$ oklarının tablosu olarak verilen kompakt bir $X$ kompleksi, bir $x_0$ köşesi ve bir $w$ kelimesi. Çıktı: sonlu bir örtü tanımlayan $\tau_v$ permütasyonları ve kelimenin $y$ bitiş noktası.

1. $x_0$'dan başlayarak $w$'yi izleyin. $z$ harfli ok $q$'da eksikse, $q$'dan, harfleri $z$'ye bağlı olan oklarla ulaşılabilen bütün köşeleri bulun. Her köşenin bir kopyasını, kopyalar arasındaki okları ve her köşeden kopyasına giden $z$ harfli bir oku ekleyin.
2. $y$, yolun bitiş noktası olsun. Her $v \in V$ için, hiçbir $v$ okunun bitmediği her köşeden başlayarak $v$'nin oklarını izleyin. Son köşeden ilk köşeye bir ok ekleyin.
3. Okları ve $y$'yi döndürün. $y \neq x_0$ ise $w$, $H$'nin elemanı değildir ve $x_0$'ın sabitleyeni, $H$'yi içeren ve $w$'yi içermeyen sonlu indeksli bir alt gruptur.
:::

Adım 1, @lem:spcc-attach ile, adım 2 ise @thm:spcc-completion ile verilir. Sıradaki listelemede `Step[x][p]`, $p$'de başlayan $x$ harfli okun bitiş noktasıdır ya da $-1$'dir.

```go file=examples/G17/cubes/complete.go region=close
// Close adds an arrow from the end of each longest path of arrows with one letter to its start.
func (p *Partial) Close() {
    for v := range p.G {
        x := Letter(2 * v)
        for start := range p.Step[x] {
            if p.Step[x^1][start] >= 0 {
                continue
            }
            end := start
            for p.Step[x][end] >= 0 {
                end = p.Step[x][end]
            }
            p.join(end, x, start)
        }
    }
}
```

$X$ bir tek köşeyse, algoritma boş olmayan indirgenmiş bir kelimenin $1$ olmadığını gösterir. Sıradaki tablo yaprak sayısını verir.

| $\Gamma$ | Kelime | Yaprak sayısı | $\Gamma$ | Kelime | Yaprak sayısı |
|---|---|---|---|---|---|
| $a, b, c$ yolu | $acb$ | $6$ | $a, b, c, d$ yolu | $abcd$ | $8$ |
| $a, b, c, d$ yolu | $adAD$ | $5$ | üçgen | $abc$ | $8$ |
| $a, b, c, d$ yolu | $acbd$ | $8$ | $a, b, c, d, e$ döngüsü | $acebd$ | $6$ |

Üçgen için $abc$ kelimesi küpün tamamını gerektirir. Test olarak program, dört köşeli bir yol ile dört ve beş köşeli döngüler için $8$ harfli $750$ rastgele kelime ve kuruluşu gereği $1$ olan daha uzun $250$ kelime aldı. Her kelime için kelimeyi indirgedi ve sonucun yolunu tamamladı. Bütün durumlarda yeni oklar permütasyondu ve birbirine bağlı harfler değişmeliydi. Kelime, başlangıç noktasına indirgenmiş kelimesi gibi etki etti ve başlangıç noktasını ancak ve ancak indirgenmiş kelime boş ise sabit bıraktı. En büyük örtünün $25$ yaprağı vardı.

Aynı klasördeki ikinci bir program, karelerden oluşan bir kompleksin hiperdüzlemlerini bulur ve @def:spcc-special içindeki dört koşulu test eder. Program, @ex:spcc-genus-two içindeki yüzey, Klein şişesi ve @fig:spcc-pathologies içindeki dört resim hakkındaki iddiaları doğrular.

::: check chk:spcc-computing
1. @alg:spcc-normal-form içindeki adım 1'i $c\,a\,b\,a^{-1}c^{-1}b^{-1}$ ve $a, b, c, d$ yolu için elle uygulayın. Her harften sonra $r$ nedir?
2. @alg:spcc-complete içindeki adım 2, $v$ oku olmayan bir köşeye neden bir ilmek ekler?
:::

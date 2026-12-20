---
title: Kesikli dağılımlar
source: content/P1-probability/13-simulation/03-sim-discrete.md
source_hash: "3e37efd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0, 1, \dots, n - 1$ gibi sonlu sayıda değer üzerindeki bir dağılım, $p(0), \dots, p(n - 1)$ olasılıklarının bir listesidir. Simülasyonlar bu tür dağılımlara sürekli ihtiyaç duyar: bir Markov zincirinin sonraki durumu, hileli bir zarın yüzü, bir metindeki sıklığına göre çekilen bir kelime. Bu kısım iki yöntem verir. Tablo yöntemi ters dönüşümdür ve maliyeti $n$ ile artar. Alastair Walker'ın takma ad yöntemi, kurulması biraz iş isteyen bir tablo gerektirir. Sonra her örnek, $n$ ne olursa olsun, sabit bir zamana mal olur.

## Tablo yöntemi

Dağılımın dağılım fonksiyonu $i$ noktasında $p(i)$ kadar sıçrar. $c(i) = p(0) + \dots + p(i)$ kümülatif toplamlar olsun; $c(n - 1) = 1$ olur. Değişme kuralına göre, $u$ noktasındaki kantil fonksiyonu $u \le c(i)$ olan ilk $i$'dir. Böylece kesikli bir dağılım için ters dönüşüm şöyle okunur: $U$ çekin ve $U < c(i)$ olan ilk $i$'yi döndürün. $i$ değeri, $c(i - 1) \le U < c(i)$ olduğunda çıkar. Bu aralığın uzunluğu $p(i)$'dir. @alg:markov-simulate algoritmasının 3. adımı, bir geçiş matrisinin tek bir satırı için bu yöntemdir.

Bir program $i$'yi iki yolla bulabilir. Doğrusal arama, $U < c(i)$ olana kadar $i = 0, 1, 2, \dots$ değerlerini tarar. $i$ değeri için $i + 1$ karşılaştırma gerekir, bu yüzden ortalama maliyeti $\mathbb{E}[X] + 1$ karşılaştırmadır. $c(0) \le c(1) \le \dots$ sıralı listesinde ikili arama, her örnek için yaklaşık $\log_2 n$ karşılaştırma ister. `examples/P1/sampling` içindeki `Table` tipi kümülatif toplamları tutar ve Go'nun `sort.Search` fonksiyonuyla ikili arama kullanır.

## Takma ad tablosu

Takma ad yöntemi aramanın yerine $n$ sütun arasından tek bir düzgün seçim koyar. Dağılımı $n$ çubuk olarak düşünün: $i$ çubuğunun yüksekliği $n \, p(i)$ olsun. Ortalama yükseklik 1'dir. Bazı çubuklar 1'den yüksek, bazıları alçaktır. Yüksek çubuklardan parçalar kesin ve alçak çubukları 1 yüksekliğine kadar doldurun. Kural şudur: her sütun en fazla bir başka çubuktan parça alır. O zaman her sütun en fazla iki değer tutar: altta kendi değerini, üstte bir takma adı.

::: definition def:alias-table (Takma ad tablosu)
$n$ sütunlu bir **takma ad tablosu** (alias table), $[0, 1]$ içindeki $\mathrm{Prob}(0), \dots, \mathrm{Prob}(n - 1)$ listesi ile $\{0, \dots, n - 1\}$ içindeki $\mathrm{Alias}(0), \dots, \mathrm{Alias}(n - 1)$ listesinden oluşan bir ikilidir. Bu ikili şu dağılımı verir:
$$ q(j) = \frac1n \Big( \mathrm{Prob}(j) + \sum_{i \,:\, \mathrm{Alias}(i) = j} \big( 1 - \mathrm{Prob}(i) \big) \Big) , \qquad j = 0, \dots, n - 1 . $$ {#eq:sim-alias-law}
$q = p$ ise tablo, $p$ dağılımı için bir takma ad tablosudur.
:::

Örnekleyici, $\{0, \dots, n - 1\}$ üzerinde düzgün bir $I$ sütunu ve $[0, 1)$ üzerinde düzgün bir $V$ çeker. Bunlar bağımsızdır. $V < \mathrm{Prob}(I)$ ise $I$'yı, değilse $\mathrm{Alias}(I)$'yı döndürür. $j$ değeri iki yolla çıkar. $j$ sütunu kendi değerini $\frac1n \mathrm{Prob}(j)$ olasılığıyla korur. Takma adı $j$ olan her $i$ sütunu da $j$'yi $\frac1n (1 - \mathrm{Prob}(i))$ olasılığıyla verir. Toplam, @eq:sim-alias-law ile verilen $q(j)$'dir. Böylece örnekleyici $q$'dan çeker. Tablo $p$ için bir takma ad tablosuysa $p$'den çeker.

::: proposition prop:alias-correct (Her dağılımın bir takma ad tablosu vardır)
$p$, $\{0, \dots, n - 1\}$ üzerinde bir dağılım olsun. O zaman $p$'nin bir takma ad tablosu vardır ve aşağıdaki dengeleme bir tabloyu $O(n)$ adımda kurar. Tablonun en fazla $n - 1$ sütununda $\mathrm{Prob}(i) < 1$ olur.
:::

İspatı @exr:sim-alias-split alıştırmasına bırakıyoruz. Planı şudur: henüz bitmemiş sütunların yüksekliklerinin toplamı her zaman onların sayısına eşittir. Aşağıdaki algoritma, düşük ve yüksek değerleri iki listede tutan Michael Vose'un (1991) biçimindeki dengelemedir [@walker1977; @vose1991].

::: algorithm alg:alias-method (Takma ad yöntemi)
Girdi: $\{0, \dots, n - 1\}$ üzerinde bir $p$ dağılımı. Çıktı: bir takma ad tablosu ve örnekleyicinin her çağrısı için bir örnek.

1. Her $i$ için $h(i) = n \, p(i)$ alın. $h(i) < 1$ ise $i$'yi Small listesine, değilse Large listesine koyun.
2. Small ve Large listelerinin ikisi de boş değilken:
3. | Small'dan $s$'yi, Large'dan $l$'yi alın. $\mathrm{Prob}(s) = h(s)$ ve $\mathrm{Alias}(s) = l$ alın.
4. | $h(l) = h(l) - (1 - h(s))$ alın. $h(l) < 1$ ise $l$'yi Large'dan Small'a taşıyın.
5. Small ya da Large içinde kalan her $i$ için $\mathrm{Prob}(i) = 1$ ve $\mathrm{Alias}(i) = i$ alın.
6. Örnek çekmek için: $\{0, \dots, n - 1\}$ üzerinde düzgün bir $I$ ve $[0, 1)$ üzerinde düzgün bir $V$ çekin. $V < \mathrm{Prob}(I)$ ise $I$'yı, değilse $\mathrm{Alias}(I)$'yı döndürün.
:::

Kesin aritmetikte 2. adım, iki liste de boşken ya da yalnızca yüksekliği tam 1 olan değerler kalmışken durur. Kayan noktalı aritmetikte bir değer $0.9999999999999998$ gibi bir yükseklikle kalabilir ve 5. adım onun sütununu dolu yapar. Hata, yuvarlama hatası büyüklüğündedir.

Örnekleyici bir `IntN` ve bir `Float64` çağrısı kullanır.

```go file=examples/P1/sampling/sampling.go region=alias-sample
i := rng.IntN(len(a.Prob))
if rng.Float64() < a.Prob[i] {
    return i
}
return a.Alias[i]
```

::: example ex:sim-alias-five (Çözümlü bir örnek: beş değer için takma ad tablosu)
$\{0, 1, 2, 3, 4\}$ üzerinde $p = (0.30, 0.25, 0.20, 0.15, 0.10)$ alın. $5 p(i)$ yükseklikleri $1.5, 1.25, 1, 0.75, 0.5$'tir. Yüksekliği tam 1 olan Large'a gittiği için Small $(3, 4)$, Large $(0, 1, 2)$ olur. Go kodu her listenin son elemanını alır.

1. $s = 4$, $l = 2$: $\mathrm{Prob}(4) = 0.5$, $\mathrm{Alias}(4) = 2$. Şimdi $h(2) = 1 - 0.5 = 0.5 < 1$, bu yüzden 2, Small'a geçer.
2. $s = 2$, $l = 1$: $\mathrm{Prob}(2) = 0.5$, $\mathrm{Alias}(2) = 1$ ve $h(1) = 1.25 - 0.5 = 0.75$ olur, 1 Small'a geçer.
3. $s = 1$, $l = 0$: $\mathrm{Prob}(1) = 0.75$, $\mathrm{Alias}(1) = 0$ ve $h(0) = 1.5 - 0.25 = 1.25$.
4. $s = 3$, $l = 0$: $\mathrm{Prob}(3) = 0.75$, $\mathrm{Alias}(3) = 0$ ve $h(0) = 1.25 - 0.25 = 1$.
5. Small boştur ve Large içinde 0 kalmıştır: $\mathrm{Prob}(0) = 1$, $\mathrm{Alias}(0) = 0$.

Tablo $\mathrm{Prob} = (1, 0.75, 0.5, 0.75, 0.5)$ ve $\mathrm{Alias} = (0, 0, 1, 0, 2)$'dir; @fig:alias-table içindeki resim de bunu gösteriyor. @eq:sim-alias-law ile kontrol edin: 0 değeri $\frac15 (1 + 0.25 + 0.25) = 0.30$, 1 değeri $\frac15 (0.75 + 0.5) = 0.25$, 2 değeri $\frac15 (0.5 + 0.5) = 0.20$ alır. 3 ve 4 değerleri ise $\frac{0.75}{5} = 0.15$ ve $\frac{0.5}{5} = 0.10$ alır.
:::

::: figure fig:alias-table {fig=p1-alias-table width=1}
$p = (0.30, 0.25, 0.20, 0.15, 0.10)$ için takma ad yöntemi. (a) Yükseklikleri $5 \, p(i)$ olan çubuklar ve ortalama yükseklik 1 (kesikli çizgi). (b) @ex:sim-alias-five örneğindeki dengelemeden sonra takma ad tablosu. Her sütunun yüksekliği 1'dir. Alt kısmı $i$ değerini tutar, üst kısmı ise değeriyle işaretlenmiş olarak $\mathrm{Alias}(i)$'yı verir. Her rengin alanı, (a) içindeki gibi $5 \, p(i)$'dir.
:::

## Hangi yöntemi kullanmalı

| yöntem | hazırlık | bir örnek | bellek |
|---|---|---|---|
| doğrusal arama | $O(n)$ | $\mathbb{E}[X] + 1$ karşılaştırma | $n$ sayı |
| ikili arama | $O(n)$ | yaklaşık $\log_2 n$ karşılaştırma | $n$ sayı |
| takma ad tablosu | $O(n)$ | 2 düzgün sayı, 1 karşılaştırma | $2n$ sayı |

Bir kez kullanılan bir dağılımda hazırlık baskındır ve en basit yöntem doğrusal aramadır. Bir dil modelinin kelimeleri gibi çok değerli tek bir dağılımdan çok sayıda örnek çekerken takma ad yöntemi en hızlıdır. Dağılım her örnekten sonra değişiyorsa, her satır birkaç kez kullanılan bir Markov zincirinin satırlarında olduğu gibi, olağan seçim tablo yöntemidir.

::: pitfall pit:sim-modulo-bias (Mod yanlılığı)
Bir programın $\{0, \dots, 5\}$ içinde düzgün bir değere ihtiyacı var ve 32 bitlik rastgele bir $x$ tam sayısından $x \bmod 6$ hesaplıyor. $x$'in $2^{32}$ değeri eşit büyüklükte altı sınıfa bölünmez, çünkü $2^{32} = 6 \cdot 715827882 + 4$. 0 ile 3 arasındaki değerlerin olasılığı $715827883 / 2^{32}$, 4 ve 5 değerlerinin olasılığı $715827882 / 2^{32}$'dir. Yanlılık burada küçüktür ama $2^{31}$'e yakın bir aralıkta yaklaşık 2 kat olur. Go'nun `IntN` yöntemi yanlılığı reddetmeyle önler. Bu, @sec:sim-rejection kısmındaki yöntemdir.
:::

::: check chk:sim-discrete
1. $\{0, 1, 2\}$ üzerinde $(0.1, 0.2, 0.7)$ dağılımından, tablo yöntemi ve doğrusal aramayla $U = 0.05$, $0.25$ ve $0.95$ için çekim yapın. Ortalama karşılaştırma sayısı kaçtır?
2. Bir takma ad tablosunda $\mathrm{Prob} = (1, 0.6, 0.3)$ ve $\mathrm{Alias} = (0, 0, 1)$ var. Tablonun verdiği dağılımı bulun.
3. Bir takma ad tablosunun bir sütununa neden hiçbir zaman ikiden fazla değer gerekmez?
:::

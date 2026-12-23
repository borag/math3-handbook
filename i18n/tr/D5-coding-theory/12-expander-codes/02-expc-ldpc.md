---
title: "Düşük yoğunluklu parite denetim kodları"
source: content/D5-coding-theory/12-expander-codes/02-expc-ldpc.md
source_hash: "aac5b7b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Tanner çizgesinin ayrıtlarının sayısı, matrisin sıfırdan farklı elemanlarının sayısıdır. Şimdi dereceleri sabit tutup uzunluğu büyütüyoruz.

::: definition def:expc-ldpc (LDPC kodu)
$c \ge 1$ ve $d \ge 1$ olsun. Her konumunun derecesi $c$, her denetiminin derecesi $d$ olan bir Tanner çizgesi $(c, d)$-düzenlidir. $(c, d)$-düzenli bir çizgenin ikili koduna **düşük yoğunluklu parite denetim kodu** (low-density parity-check code) ya da LDPC kodu denir.
:::

::: lean def:expc-ldpc
:::

Ad, $c$ ve $d$'nin sabit olduğu, $n$'nin ise büyüdüğü bir aileye gönderme yapar. Matrisin $mn$ elemanı arasında $cn$ tane 1 vardır, dolayısıyla 1'lerin yoğunluğu $c/m$'dir ve 0'a yakınsar. Bu ad, dereceler farklı olup sınırlı kaldığında da kullanılır.

::: proposition prop:expc-ldpc-rate (Derecelerden oran)
$G$, $n$ konumlu ve $m$ denetimli bir Tanner çizgesi olsun.

1. Kodun oranı en az $1 - m/n$'dir.
2. $G$ $(c, d)$-düzenliyse $m = cn/d$'dir, dolayısıyla $C(G)$'nin oranı en az $1 - c/d$'dir.
3. $G$ $(c, d)$-düzenliyse ve $c$ çift sayıysa $C(G)$'nin boyutu en az $n - m + 1$'dir.
:::

::: proof
1. Kod, $m$ satırlı bir matrisin sıfır uzayıdır. Matrisin rankı en çok $m$'dir, dolayısıyla boyut en az $n - m$'dir (@thm:rank-nullity-maps).
2. Ayrıtları iki taraftan sayın (@prop:graph-bipartite-sides): $cn = dm$.
3. $H$'nin her sütununda $c$ tane 1 vardır ve $\mathbb{F}_2$'de $c = 0$'dır. Demek ki bütün satırların toplamı 0'dır ve rank en çok $m - 1$'dir.
:::

::: lean prop:expc-ldpc-rate
:::

Demek ki $(3, 6)$-düzenli bir çizge her zaman en az $1/2$ oranını verir. Sınır gerçek değerden uzak olabilir, çünkü birçok satır bağımlı olabilir.

## Rastgele çizgeler

R. G. Gallager bu kodları 1962'de, her sütunda $c \ge 3$ tane 1 ve her satırda $c$'den çok 1 ile tanıttı [@gallager1962]. Tipik en küçük uzaklığın uzunlukla orantılı olarak büyüdüğünü gösterdi. Çizgeler, sonraki algoritmadaki gibi rastgele seçilir (@fig:expc-ldpc).

::: algorithm alg:expc-random-graph (Rastgele düzenli bir Tanner çizgesi)
1. girdi: $m = cn/d$ bir tam sayı ve $c \le m$ olacak biçimde $n$, $c$, $d$
2. $m$ denetimin her birini tam olarak $d$ kez içeren bir liste yazın ve onu karıştırın
3. 1 konumunu listenin ilk $c$ denetimine, 2 konumunu sonraki $c$ denetime bağlayın ve böyle sürdürün
4. bir konumda aynı denetim iki kez bulunduğu sürece: ikinci kopya ile listenin rastgele bir yerindeki denetimin yerlerini değiştirin
5. çıktı: çizge
:::

```go file=examples/D5/expander/expander.go region=random
ends := make([]int, n*c) // position i owns the places ic, ..., ic+c-1
for k := range ends {
    ends[k] = k % m // each check appears d times
}
rng.Shuffle(len(ends), func(a, b int) { ends[a], ends[b] = ends[b], ends[a] })
for k := 0; k < len(ends); k++ {
    first := k - k%c
    if slices.Contains(ends[first:k], ends[k]) { // a double edge: exchange and start again
        l := rng.IntN(len(ends))
        ends[k], ends[l] = ends[l], ends[k]
        k = -1
    }
}
```

::: figure fig:expc-ldpc {fig=d5-expc-ldpc width=0.8}
@alg:expc-random-graph ile, 1 tohumuyla elde edilen, 24 konumlu (üstte) ve 12 denetimli (altta) $(3, 6)$-düzenli bir Tanner çizgesi. Bir konumun üç ayrıtı ve bir denetimin altı ayrıtı koyu çizilmiştir.
:::

Program bütün düzenli çizgeleri aynı olasılıkla seçmez ve bu bölümün hiçbir teoremi onu kullanmaz. 1 tohumu, $n = 1000$, $c = 5$ ve $d = 10$ için 500 denetim bağımsızdır, dolayısıyla oran kesin olarak $1/2$'dir. Bu çizgeye $G_{1000}$ diyoruz ve onu aşağıda kullanıyoruz.

## Seyrek denetimlerin bedeli

Bir kelimeyi test etmek için her ayrıtı bir kez okuruz, dolayısıyla test $\mathbb{F}_2$'de en çok $cn$ toplama gerektirir. Kodlamak başka bir iştir. $H$'yi yok etmeyle sistematik biçime getiririz ve ortaya çıkan üreteç matrisinin sütunları genel olarak artık seyrek değildir. O zaman bir kod kelimesi en çok $k(n - k)$ toplama gerektirir ve bu, sabit bir oran için $n$'ye göre ikinci derecedendir. Bu bölümde yalnızca çözücü doğrusaldır. Kısım 12.7 kodlayıcıya geri döner.

::: check chk:expc-ldpc
1. $(4, 6)$-düzenli bir çizgenin 600 konumu vardır. Kaç denetimi vardır? $c = 4$'ün çift sayı olduğu verildiğinde, @prop:expc-ldpc-rate, bu çizgenin kodunun boyutu hakkında ne söyler?
2. @ex:expc-seven örneğindeki satırların sıfırdan farklı yedi toplamının hepsini denetim olarak alın. Çizgenin $(4, 4)$-düzenli olduğunu gösterin. @prop:expc-ldpc-rate önermesinin $c$ çift sayıyken verdiği sınırı kodun boyutuyla karşılaştırın.
3. Uzunluğu 1000 olan $(5, 10)$-düzenli bir kodun denetim matrisinde kaç tane 1 vardır ve yoğunluk nedir?
:::

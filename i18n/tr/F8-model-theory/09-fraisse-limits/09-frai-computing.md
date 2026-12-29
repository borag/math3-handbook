---
title: "Rastgele çizgeyle hesaplamak"
source: content/F8-model-theory/09-fraisse-limits/09-frai-computing.md
source_hash: "9e7052db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Basamak çizgesi, $\mathfrak{R}$'nin bir programın kullanabileceği bir kopyasıdır: iki sayının komşu olup olmadığını görmek için bir ikili basamağa bakmak yeter. Bu kısım onda tanıklar hesaplar, sonra da genişletme aksiyomlarını verilen bir büyüklüğe kadar sağlayan sonlu çizgeler arar. Programlar `randomgraph` paketindedir ve paketin testleri bu kısmın her sayısını kontrol eder.

## Basamak çizgesinde tanıklar

::: algorithm alg:frai-witness (En küçük tanık)
Girdi: doğal sayıların ayrık ve sonlu $U$ ve $V$ kümeleri. Çıktı: basamak çizgesinde $U$ ve $V$ için en küçük tanık.

1. Sırayla $z = 0, 1, 2, \dots$ için: $z \notin U \cup V$ ise, $z$ her $u \in U$'ya bağlıysa ve hiçbir $v \in V$'ye bağlı değilse $z$'yi döndürün.

:::

Arama sona erer, çünkü @prop:frai-digits ispatı $2^m + \sum_{u \in U} 2^u$ tanığını verir. Demek ki en küçük tanık en çok bu sayıdır ve arama bunun üstünde hiçbir sayıyı test etmez.

```go file=examples/F8/randomgraph/frai_graph.go region=witness
for z := 0; z < limit; z++ {
    if IsWitness(adj, z, U, V) {
        return z
    }
}
return -1
```

Tablo en küçük tanığı formülün tanığıyla karşılaştırır.

| $U$ | $V$ | en küçük tanık | formül |
|:---|:---|---:|---:|
| $\{0, 1\}$ | $\{2\}$ | $3$ | $11$ |
| $\{0, 1, 3\}$ | $\{2\}$ | $11$ | $27$ |
| $\{1, 2\}$ | $\{0, 3\}$ | $6$ | $22$ |
| $\{3, 5\}$ | $\{0, 1\}$ | $40$ | $104$ |

Son satır için, $z > 5$ olan bir tanığın $2^3$ ve $2^5$ yerlerindeki basamakları $1$'dir, dolayısıyla $z \geq 2^3 + 2^5 = 40$ olur. $5$'ten küçük sayılardan yalnızca $0$ ve $2$, $5$'e bağlıdır, ama $0$, $V$ içindedir ve $2$, $3$'e bağlı değildir. Demek ki en küçük tanık $U \cup V$'den uzakta olabilir, ama hiçbir zaman formülden büyük değildir.

## Genişletme aksiyomlarını sağlayan sonlu çizgeler

Sonlu bir çizge, $k + l = m$ olan $k$ ve $l$ için her genişletme aksiyomunu sağlıyorsa *$m$ için genişletme özelliği*ni taşır diyelim. En az $m$ köşeli bir çizge için bu, $k + l < m$ olan aksiyomları da verir. Gerçekten de $U \cup V$'nin $m$ elemanı oluncaya kadar $V$'ye köşe ekleyin; büyük ikili için bir tanık, küçük ikili için de bir tanıktır.

@lem:frai-count içinde $f(n, m) < 1$ ise, $\{1, \dots, n\}$ üzerindeki en az bir çizge $m$ için genişletme özelliğini taşır. Demek ki $m = 1, 2, 3, 4$ için sırasıyla $5$, $28$, $111$ ve $363$ köşeli böyle çizgeler vardır. Lemmanın ispatı hangi çizgeyi alacağımızı söylemez. Bir program ayrıtları rastgele olan bir çizge alıp onu test edebilir, ama açıkça yazabildiğimiz bir çizge de vardır.

$q$, $q \equiv 1 \pmod{4}$ olan bir asal kuvveti ve $\mathbb{F}_q$, $q$ elemanlı cisim olsun. $P_q$ *Paley çizgesi*nin köşe kümesi $\mathbb{F}_q$'dur ve $a - b$ sıfırdan farklı bir kare ise $a \neq b$ köşeleri bağlıdır. Bağıntı simetriktir. $\mathbb{F}_q$'nun çarpımsal grubu devirlidir ve mertebesi, $4$'e bölünen $q - 1$'dir, dolayısıyla mertebesi $4$ olan bir $i$ elemanı vardır. O zaman $i^2 = -1$ olur ve $-1$ bir karedir, dolayısıyla $a - b$ bir kare olduğunda $b - a = -(a - b)$ de bir karedir. Kareler, sıfırdan farklı elemanların yarısıdır, dolayısıyla her köşenin $(q - 1)/2$ komşusu vardır ve $P_q$'nun $q (q - 1)/4$ ayrıtı vardır. @fig:frai-paley $P_{13}$'ü gösterir.

::: figure fig:frai-paley {fig=f8-frai-paley width=0.6}
$P_{13}$ Paley çizgesi. Köşeler $\mathbb{F}_{13}$'ün $0, 1, \dots, 12$ elemanlarıdır ve $a - b$, $1, 3, 4, 9, 10, 12$ karelerinden biriyse $a$ ile $b$ bağlıdır. $39$ ayrıtı vardır ve her köşenin $6$ komşusu vardır.
:::

$m$ için genişletme özelliğini test etmek için program, $m$ elemanlı bütün $S$ alt kümelerini, $S$'yi $U$ ve $V$'ye ayırmanın $2^m$ yolunun hepsini ve bütün $z$ adaylarını dolaşır. Bu, yaklaşık $\binom{q}{m} 2^m q$ adımdır. $\mathbb{F}_9$, $\mathbb{F}_{25}$ ve $\mathbb{F}_{49}$ için program, $a, b$ sayıları $p$ modülünde ve $x^2 = r$ olmak üzere $a + b x$ sayılarını kullanır; burada $r$, $p$ modülünde kare olmayan en küçük sayıdır.

$m = 1$ ve $m = 2$ için sonuçlar şöyledir. $5$ köşeli döngü olan $P_5$ çizgesi $1$ için genişletme özelliğini taşır, ama $2$ için taşımaz: komşu iki köşenin ortak komşusu yoktur. $P_9$, $P_{13}$, $P_{17}$ ve $P_{25}$ çizgeleri $2$ için genişletme özelliğini taşır. Demek ki bu özelliği taşıyan en küçük Paley çizgesi $P_9$'dur. Bu, Kısım 9.8'deki, kalenin hamlelerinin çizgesidir. Gerçekten de $x^2 = 2$ ile $\mathbb{F}_9$'un sıfırdan farklı kareleri $1, 2, x, 2x$'tir, dolayısıyla $a + b x$ ile $c + d x$, $a = c$ ya da $b = d$ ise, ama ikisi birden değilse, bağlıdır. Bir alıştırma, $3$ için genişletme özelliğini taşıyan en küçük Paley çizgesini sorar.

Her $m$ için bütün büyük Paley çizgelerinin $m$ için genişletme özelliğini taşıdığını varsayalım. O zaman bunlar $\mathfrak{R}$'nin sözde sonlu olduğunun ikinci bir ispatını verirdi. Bunu burada ispatlamayız; program yalnızca küçük $m$'leri test eder.

::: check chk:frai-computing

1. Basamak çizgesinde $40$'ın $U = \{3, 5\}$ ve $V = \{0, 1\}$ için bir tanık olduğunu elle kontrol edin.
2. $P_{13}$ neden $m = 13$ için genişletme özelliğini taşıyan bir çizge değildir?
3. $1$ ile $12$ arasındaki hangi sayılar $13$ modülünde karedir?

:::

---
title: Zincirleme ile özetleme
source: content/D12-algorithms/04-data-structures/06-dst-chaining.md
source_hash: "aafe457c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Anahtarlar küçük bir $u$ için $0, \dots, u - 1$ sayıları ise, $u$ gözlü bir dizi, her işlemi $O(1)$ adımda yapan bir sözlüktür. $k$ anahtarlı çift $k$ numaralı gözde durur. İsimler ya da 64 bitlik sayılar gibi anahtarlar, bunun için çok büyük olan bir $U$ kümesinden gelir. Özetleme anahtarları küçük bir tabloya eşler ve bir gözde buluşan anahtarları ele alır.

## Özet tabloları

Anahtarlar $U = \{0, \dots, u - 1\}$ kümesinden gelsin ve tablonun $0, \dots, m - 1$ diye numaralanan $m$ gözü olsun. $h \colon U \to \{0, \dots, m - 1\}$ biçimindeki bir fonksiyona **özet fonksiyonu** (hash function) denir ve $k$ anahtarlı çift $h(k)$ gözünde saklanır. $m$ gözlü bir dizi ile bir özet fonksiyonunun oluşturduğu bütüne **özet tablosu** (hash table) denir. $h(x) = h(y)$ olan iki $x \ne y$ anahtarı bir [çakışma]{.idx} oluşturur. Zincirlemede $s$ gözü, anahtarları $s$'ye özetlenen çiftlerin bir listesini, yani $s$ zincirini tutar.

::: algorithm alg:dst-chain-table (Zincirlemeli özet tablosu)
Girdi: zincirlerden oluşan bir $T[0..m-1]$ tablosu, bir $h$ özet fonksiyonu ve saklanan çift sayısı $n$.

1. Search($k$): $T[h(k)]$ zincirini $k$ anahtarlı bir çift için tarayın; değerini döndürün, yoksa “yok” döndürün
2. Insert($k, v$): $T[h(k)]$ zinciri $k$ anahtarlı bir çift tutuyorsa değerini $v$ yapın ve durun
3. $\quad$ $n + 1 > m$ ise: $2m$ gözlü bir tablo yapın, yeni bir $h$ seçin ve her çifti yeni zincirine taşıyın
4. $\quad$ $(k, v)$ çiftini $T[h(k)]$ zincirine ekleyin ve $n$'ye 1 ekleyin
5. Delete($k$): varsa $k$ anahtarlı çifti $T[h(k)]$ zincirinden çıkarın
:::

Bir zincirin ortalama uzunluğu olan $\alpha = n/m$ değerine tablonun **doluluk oranı** (load factor) denir. 3. satır $\alpha \le 1$ olmasını sağlar. Tabloyu, @thm:amz-dynamic-array teoremindeki dinamik dizinin yaptığı gibi iki katına çıkarır, bu yüzden taşımalar her ekleme için amortize $O(1)$ adıma mal olur. @fig:dst-chaining 8 gözlü ve 10 anahtarlı bir tabloyu gösteriyor; burada $\alpha = 1.25$ ve iki katına çıkarma yok.

::: figure fig:dst-chaining {fig=d12-dst-chaining width=0.7}
Zincirlemeli, $m = 8$ gözlü bir özet tablosu. 37, 52, 18, 91, 64, 23, 75, 40, 11, 86 anahtarları bu sırayla ve $h(x) = ((3x + 5) \bmod 101) \bmod 8$ ile eklenir. 1. göz boştur ve en uzun zincir, 4. gözdeki zincir, 3 anahtar tutar. 75 için yapılan arama 3 anahtarı karşılaştırır ve 4'e özetlenen, tabloda olmayan bir anahtar için yapılan arama da 3 anahtarı karşılaştırır.
:::

Bir aramanın maliyeti, bir zincirin uzunluğudur. Sabit bir özet fonksiyonu için bu kötü olabilir. $u > m$ olduğundan $h$, en az $\lceil u/m \rceil$ anahtarı aynı göze götürür. Tablonun bütün $n$ anahtarı bunların arasındaysa her arama $n$ uzunluğunda bir zinciri tarar. Sabit bir $h$ yalnızca ona uymayan anahtarlarda iyi çalışır ve program anahtarlarını seçmez.

## Evrensel aileler

Çare, $h$'yi tablo kurulurken rastgele seçmektir. Böylece hiçbir anahtar kümesi seçeneklerin çoğu için kötü olmaz.

::: definition def:dst-universal-family (Evrensel aile)
$U \to \{0, \dots, m - 1\}$ biçimindeki özet fonksiyonlarının bir $\mathcal H$ ailesi, $U$ içindeki her $x \ne y$ anahtarı için $h \in \mathcal H$ fonksiyonlarının en çok $|\mathcal H|/m$ tanesi $h(x) = h(y)$ sağlıyorsa evrenseldir. Yani $h$ rastgele $\mathcal H$'den çekildiğinde,
$$
\Pr[h(x) = h(y)] \le \frac1m \quad \text{şu değerlerin hepsi için: } x \ne y .
$$
Özet fonksiyonunu evrensel bir aileden rastgele çekmeye **evrensel özetleme** (universal hashing) denir.
:::

::: lean def:dst-universal-family
:::

$h(x)$ gözler üzerinde düzgün dağılıyorsa ve farklı anahtarlar için bağımsızsa çakışma olasılığı tam $1/m$'dir. Bu varsayıma [basit düzgün özetleme]{.idx} denir. Bu bir özet fonksiyonları modelidir, bir yöntem değildir: $U$'nun tamamı için bağımsız rastgele değerlerden oluşan bir tablo çok büyük olurdu. Evrensel bir aile, $h$'nin küçük bir tanımıyla çakışmalar için aynı sınırı verir.

::: theorem thm:dst-chaining (Zincirlemede beklenen maliyet)
Zincirlemeli bir tablo $m$ gözde $n$ anahtar tutsun, $\alpha = n/m$ olsun ve $h$ evrensel bir aileden rastgele çekilsin. Tabloda olmayan bir $k$ anahtarı için $T[h(k)]$ zincirinin beklenen uzunluğu en çok $\alpha$'dır. Tabloda olan bir $k$ anahtarı için $k$'nin zinciri beklenen değerde en çok $1 + \alpha$ anahtar tutar. Böylece @alg:dst-chain-table algoritmasının her işlemi, her anahtar kümesi için beklenen değerde $O(1 + \alpha)$ adıma mal olur.
:::

::: proof
$k_1, \dots, k_n$ tablodaki anahtarlar olsun ve $I_j$, $h(k_j) = h(k)$ olayının [[indicator-variable|göstergesi]] olsun. $k$ tabloda değilse her $j$ için $k_j \ne k$ olur, bu yüzden $\mathbb{E}[I_j] \le 1/m$'dir. Zincirin uzunluğu $\sum_j I_j$'dir ve beklenen değerin doğrusallığı gereğince ortalaması en çok $n/m = \alpha$'dır. $k = k_i$ ise $I_i = 1$ olur ve diğer $n - 1$ terimin her birinin ortalaması en çok $1/m$'dir, bu yüzden ortalama en çok $1 + (n - 1)/m < 1 + \alpha$'dır. Her işlem $h(k)$'yi hesaplar ve bir zinciri tarar.
:::

::: lean thm:dst-chaining
:::

Beklenen değer $h$'nin seçimi üzerinden alınır ve anahtarlar $h$ çekilmeden önce sabitlenir. Hiçbir girdi kötü değildir ama her tablo şanssız olabilir. Basit düzgün özetleme altında @thm:dst-chaining teoreminin sınırları aynı ispatla geçerlidir. Carter ve Wegman [@carter1979] aşağıdaki aileyi verdi.

::: theorem thm:dst-universal (Evrensel bir aile)
$p$ bir asal sayı, $U = \{0, \dots, p - 1\}$ ve $2 \le m < p$ olsun. $a \in \{1, \dots, p - 1\}$ ve $b \in \{0, \dots, p - 1\}$ için
$$
h_{a,b}(x) = ((ax + b) \bmod p) \bmod m .
$$
olsun. $p(p - 1)$ tane $h_{a,b}$ fonksiyonundan oluşan aile evrenseldir.
:::

::: proof
$U$ içinde $x \ne y$ seçin ve $r = (ax + b) \bmod p$ ile $s = (ay + b) \bmod p$ olsun. O zaman $r - s \equiv a(x - y) \pmod p$ olur ve $p$ ne $a$'yı ne de $x - y$'yi böler. $p$ asal olduğundan çarpımlarını da bölmez, bu yüzden $r \ne s$'dir. $(a, b) \mapsto (r, s)$ dönüşümü, $p(p - 1)$ tane $(a, b)$ çiftinden $r \ne s$ olan $p(p - 1)$ tane $(r, s)$ çiftine bir birebir eşlemedir. Tersi $a = (r - s)(x - y)^{-1} \bmod p$ ve $b = (r - ax) \bmod p$'dir ve bu, $x - y$'nin $p$ asalı modülündeki tersini kullanır. Bu yüzden rastgele $(a, b)$ için $(r, s)$ çifti, $r \ne s$ olan çiftler üzerinde düzgün dağılır.

Anahtarlar ancak ve ancak $r \equiv s \pmod m$ ise çakışır. Sabit bir $r$ için $\{0, \dots, p - 1\}$ içinde $s \equiv r \pmod m$ olan $s \ne r$ değerlerinin sayısı en çok $\lceil p/m \rceil - 1 \le (p + m - 1)/m - 1 = (p - 1)/m$'dir. Her $r$ ile $p - 1$ tane $s$ değeri gelir ve hepsi eşit olasılıklıdır, bu yüzden çakışma olasılığı en çok $((p - 1)/m)/(p - 1) = 1/m$'dir.
:::

::: lean thm:dst-universal
:::

Go'daki `Universal` tipi $P = 2^{61} - 1$ asalını kullanır, yani anahtarlar $2^{61}$'in altındaki tam sayılardır. 128 bitlik $ax$ çarpımını `math/bits` ile hesaplar ve $2^{61} \equiv 1 \pmod P$ olduğundan onu kaydırmalar ve birkaç çıkarmayla $P$ modülünde indirger. Tablo her iki katına çıktığında yeni bir $(a, b)$ çifti çeker. Testi bir Go haritasına karşı 300 000 rastgele işlem çalıştırır; ikinci bir test ise $p = 13$ ve $m = 4$ için bütün $p(p - 1)$ fonksiyonu sayarak @thm:dst-universal teoreminin sınırını kontrol eder.

```go file=examples/D12/dict/hash.go region=chain-table
// find returns the slot of k and the place of k in its chain, or -1.
func (t *ChainTable) find(k uint64) (int, int) {
    s := t.h.Hash(k)
    for i, e := range t.slots[s] {
        t.Probes++
        if e.key == k {
            return s, i
        }
    }
    return s, -1
}

// Search returns the value of k, and false if k is not in the table.
func (t *ChainTable) Search(k uint64) (int, bool) {
    s, i := t.find(k)
    if i < 0 {
        return 0, false
    }
    return t.slots[s][i].val, true
}

// Insert sets the value of k to v.
func (t *ChainTable) Insert(k uint64, v int) {
    s, i := t.find(k)
    if i >= 0 {
        t.slots[s][i].val = v
        return
    }
    if t.n+1 > len(t.slots) { // the load factor would pass 1
        t.grow()
        s = t.h.Hash(k)
    }
    t.slots[s] = append(t.slots[s], entry{k, v})
    t.n++
}
```

::: pitfall pit:dst-fixed-hash (Sabit bir özet fonksiyonu düzenli anahtarlarla karşılaşır)
$m = 1024$ için $h(x) = x \bmod m$ alın. Bu yaygın bir seçimdir, çünkü $x$'in düşük 10 bitini alır. 1024 bayta hizalanmış blokların bellek adresleri 1024'ün katlarıdır ve hepsi 0. göze özetlenir. O zaman her arama bütün tabloyu tarar. Asal bir $m$ bu örüntüye karşı yardımcı olur ama başkalarına karşı olmaz. Evrensel bir aileden rastgele seçilen bir $h$, her anahtar kümesi için @thm:dst-chaining teoreminin sınırını verir.
:::

::: check chk:dst-chaining
1. @fig:dst-chaining içinde 50 anahtarı hangi göze gider? 50 için yapılan arama, eklenmesinden önce kaç anahtarı karşılaştırır?
2. @thm:dst-universal teoreminin ispatı, $p$'nin asal olduğunu nerede kullanır?
3. Zincirlemeli bir tablo $m = 1000$ gözde $n = 3000$ anahtar tutuyor ve $h$ evrensel bir aileden. Bir aramanın karşılaştırdığı anahtarların ortalama sayısını, tabloda olmayan bir anahtar için ve tabloda olan bir anahtar için sınırlayın.
:::

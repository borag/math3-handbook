---
title: İndis hesabı
source: content/C9-cryptography/06-discrete-logarithms/07-dlgc-index-calculus.md
source_hash: "8cbb96b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dlgc-generic kısmındaki Shoup sınırı, grubu yalnızca işlemi üzerinden gören algoritmalar için geçerlidir. $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde bir eleman 1 ile $p - 1$ arasında bir sayıdır ve bir sayı asal çarpanlarına ayrılır. Bu kısmın yöntemi olan **indis hesabı** (index calculus) bu ayrılışı kullanır. Önce birkaç küçük asalın logaritmalarını, sonra onlardan herhangi bir elemanın logaritmasını bulur. Maliyeti $p$'nin her kuvvetinden daha yavaş büyür. 256 bitlik bir eğri grubu yeterken değişimde kullanılan bir $p$ asalının binlerce bitlik olmasının gerekmesinin nedeni budur.

## Küçük asallar üzerinde bağıntılar

$p$ bir asal ve $r$, $p$ modülünde bir ilkel kök olsun (@def:ord-primitive-root); o zaman $r$'nin mertebesi $p - 1$'dir. $\log y$, $y$'nin $r$ tabanına göre indeksi (@def:ord-index), yani $p - 1$ modülünde bir kalan olsun. $r^{\log y + \log z} = yz$ olduğundan bir çarpımın logaritması, $p - 1$ modülünde logaritmaların toplamıdır.

Bir $B$ sınırı seçin ve çarpan tabanı, $B$'ye kadar olan $p_1, \ldots, p_n$ asalları olsun. Bütün asal çarpanları en çok $B$ olan bir sayı $B$-[[smooth-number|pürüzsüzdür]]. Şimdi bir $k$ üssü alın ve $r^k \bmod p$'yi hesaplayın. Bu sayı pürüzsüzse, diyelim ki $r^k \equiv p_1^{e_1} \cdots p_n^{e_n} \pmod p$ ise, iki tarafın logaritmaları şu doğrusal denklemi verir:
$$ k \equiv e_1 \log p_1 + \cdots + e_n \log p_n \pmod{p - 1} $$ {#eq:dlgc-relation}
Bu denklemin $\log p_1, \ldots, \log p_n$ olmak üzere $n$ bilinmeyeni vardır. Böyle bir denkleme bağıntı denir. Yeterince bağıntı varsa sistemin tek bir çözümü olur ve bu çözüm çarpan tabanının logaritmalarını verir. Sonra bir $t$ hedefi için, $t r^s \bmod p$ pürüzsüz olacak şekilde bir $s$ üssü ararız. $t r^s \equiv p_1^{f_1} \cdots p_n^{f_n}$ ise $\log t \equiv f_1 \log p_1 + \cdots + f_n \log p_n - s$ olur. Yöntemin adı, ayrık logaritma için kullanılan eski “indis” (index) sözcüğünden gelir.

Doğrusal cebirde bir güçlük vardır. $p - 1$ modülü asal değildir, bu yüzden $\mathbb{Z}/(p - 1)\mathbb{Z}$ bir cisim değildir ve Gauss eleme, tersi olmayan bir pivotla karşılaşabilir. Çare Çin kalan teoremidir. $p - 1$, farklı $\ell$ asallarının çarpımıysa sistemi, elemenin çalıştığı her $\ell$ modülünde çözer ve çözümleri birleştiririz. Bir $p = 2q + 1$ güvenli asalı için bu asallar $2$ ve $q$'dur. (Bir asalın karesi $p - 1$'i böldüğünde, yükseltmeyle asal kuvvet modülünde çözülür; bu duruma ihtiyacımız yoktur.)

::: algorithm alg:dlgc-index-calculus (Bir asal modülünde indis hesabı)
1. girdi: farklı $\ell_i$ asalları için $p - 1 = \ell_1 \cdots \ell_m$ olan bir $p$ asalı, bir $r$ ilkel kökü, bir $t$ hedefi ve bir $B$ sınırına kadar olan $p_1, \ldots, p_n$ asalları
2. tekrarlayın: bir $k$ üssü seçin ve $y = r^k \bmod p$ hesaplayın
3. $\quad$ $y = p_1^{e_1} \cdots p_n^{e_n}$ ise ve $(e_1, \ldots, e_n; k)$ bağıntısı, saklanan bağıntıların rankını bir $\ell_i$ modülünde artırıyorsa bu bağıntıyı saklayın
4. saklanan bağıntıların rankı her $\ell_i$ modülünde $n$ olana kadar
5. @eq:dlgc-relation sistemini her $\ell_i$ modülünde çözün ve çözümleri Çin kalan teoremiyle $L_j \equiv \log p_j \pmod{p - 1}$ olarak birleştirin
6. tekrarlayın: $t r^s \bmod p = p_1^{f_1} \cdots p_n^{f_n}$ olana kadar bir $s$ üssü seçin
7. $(f_1 L_1 + \cdots + f_n L_n - s) \bmod (p - 1)$ döndürün
:::

Cevap neden doğrudur? Gerçek logaritmalar her bağıntıyı sağlar. Her $\ell_i$ modülünde saklanan bağıntılar, $\mathbb{Z}/\ell_i\mathbb{Z}$ cismi üzerinde $n$ bilinmeyenli ve rankı $n$ olan bir sistem oluşturur. Bu yüzden sistemin tek bir çözümü vardır ve bu çözüm, gerçek logaritmaların $\ell_i$ modülüne indirgenmişidir. Çin kalan teoremi gereğince $L_j$, $p - 1$ modülünde gerçek logaritmadır. Son adım, çarpım kuralı gereğince doğrudur. 2-4. adımların döngüsü, pürüzsüz kuvvetler tam ranka ulaştığında durur ve buna ulaşırlar: $r^{\log p_j}$ kuvveti $p_j$ asalıdır, yani sıfırdan farklı tek bir üssü olan bir bağıntıdır.

2-5. adımlar $t$'yi kullanmaz. Yalnızca $p$'ye, $r$'ye ve çarpan tabanına bağlıdırlar. Bu olguya aşağıda döneceğiz.

## 2039 modülündeki örnek

Örneklerdeki $p = 2039$ asalını, 7 ilkel kökünü ve $2, 3, 5, 7$ çarpan tabanını alıyoruz; $p - 1 = 2 \cdot 1019$ olur. Programın yaptığı gibi sırayla $k = 1, 2, 3, \ldots$ değerlerini deneriz. @fig:dlgc-relations bütün $7^k \bmod 2039$ kuvvetlerini gösterir: 2037 değerin 188'i, yani yaklaşık %9'u pürüzsüzdür.

::: example ex:dlgc-index-calculus (2039 modülünde indis hesabı)
İlk pürüzsüz kuvvet $7^1 = 7$'dir ve $\log 7 = 1$ verir. $7^2$ ve $7^3$ kuvvetleri yeni bir şey vermez. Sonraki pürüzsüz kuvvetler şunlardır:
$$ 7^{232} \equiv 1944 = 2^3 \cdot 3^5 , \qquad 7^{276} \equiv 243 = 3^5 , \qquad 7^{312} \equiv 1620 = 2^2 \cdot 3^4 \cdot 5 , $$
bunların arasında, $7^{277} = 3^5 \cdot 7$ gibi, rankı artırmayan bazı kuvvetler vardır. Bağıntılar şunlardır:
$$ 3 L_2 + 5 L_3 \equiv 232 , \qquad 5 L_3 \equiv 276 , \qquad 2 L_2 + 4 L_3 + L_5 \equiv 312 \pmod{2038} . $$
Burada şanslıyız: sistem üçgenseldir ve 5 ve 3 pivotları 2038 ile aralarında asaldır, bu yüzden Çin kalan teoremi olmadan bölebiliriz. $5^{-1} \equiv 1223$ ve $3^{-1} \equiv 1359 \pmod{2038}$ ile $L_3 = 276 \cdot 1223 \bmod 2038 = 1278$ elde ederiz. O zaman $3 L_2 \equiv 232 - 5 \cdot 1278 \equiv 1994$, dolayısıyla $L_2 = 1994 \cdot 1359 \bmod 2038 = 1344$ olur. Son olarak $L_5 \equiv 312 - 2 \cdot 1344 - 4 \cdot 1278 \equiv 664$ olur. Kontrol edelim: $7^{1344} \equiv 2$, $7^{1278} \equiv 3$ ve $7^{664} \equiv 5 \pmod{2039}$.

Şimdi sıra $t = 572$ hedefinde. $s = 0, 1, 2, 3, 4$ için $572 \cdot 7^s$ değerleri şunlardır:
$$ 572 = 2^2 \cdot 11 \cdot 13 , \quad 1965 = 3 \cdot 5 \cdot 131 , \quad 1521 = 3^2 \cdot 13^2 , \quad 452 = 2^2 \cdot 113 , \quad 1125 = 3^2 \cdot 5^3 , $$
sonuncusu pürüzsüzdür. Demek ki
$$ \log 572 \equiv 2 \cdot 1278 + 3 \cdot 664 - 4 = 4544 \equiv 468 \pmod{2038} . $$
Örnek grup $g = 4$ tabanını kullanır ve $\log 4 = 2 \cdot 1344 \bmod 2038 = 650$ olur. $4^x = 572$ ise $650 x \equiv 468 \pmod{2038}$ olur. 2'ye bölün: $325 x \equiv 234 \pmod{1019}$ ve buradan $x = 123$; bu, @sec:dlgc-opening kısmındaki gizli üstür.
:::

Yapılan iş, bağıntılar için 312, hedef için 5 kuvvetti. @ex:dlgc-kangaroo içindeki kangurular aynı logaritma için 102 sıçrama gerektirdi, bu yüzden bu boyutta yöntem hiçbir şey kazandırmaz. Kazancı, sonraki başlığın açıkladığı gibi, yalnızca büyük $p$ için görülür.

::: figure fig:dlgc-relations {fig=c9-dlgc-relations width=0.85}
$k = 1, \ldots, 2037$ için $7^k \bmod 2039$ değerleri. Soluk noktalar: bütün değerler. Koyu noktalar: $2, 3, 5, 7$ üzerinde pürüzsüz olan 188 değer. Yuvarlaklar @ex:dlgc-index-calculus içindeki $k = 232$, $276$ ve $312$ bağıntılarını işaretler. Koyu noktalar çizgiler hâlinde dizilir: $y = 7^k$ pürüzsüzse ve $2y < 2039$ ise $7^{k + 1344} = 2y$ de pürüzsüzdür; aynısı 3, 5 ve 7 için de geçerlidir.
:::

Program bağıntıları aynı sırayla bulur, 2 modülünde ve 1019 modülünde çözer ve çözümleri birleştirir. Testi dört logaritmayı, saklanan $1, 232, 276, 312$ üslerini, $s = 4$ kaydırmasını ve 123 cevabını kontrol eder.

```go file=examples/C9/dlog/dlog.go region=index-calculus
// Smooth returns the exponents of y over the primes of base, and false if y
// has another prime factor.
func Smooth(y int64, base []int64) ([]int64, bool) {
    e := make([]int64, len(base))
    for i, b := range base {
        for y%b == 0 {
            y /= b
            e[i]++
        }
    }
    return e, y == 1
}

// FactorBase finds the logarithms to the primitive root r modulo p of the
// primes of base. The order p - 1 must be a product of the distinct primes of
// ell. The powers r^k for k = 1, 2, ... give the relations; for each prime of
// ell a relation is kept when it raises the rank modulo that prime. It returns
// the logarithms and the exponents k of the kept relations.
func FactorBase(p, r int64, base, ell []int64) (logs []int64, used []int64) {
    n := len(base)
    rows := make([][][]int64, len(ell)) // kept rows (exponents, then k) for each prime
    keptK := map[int64]bool{}
    for k := int64(1); k < p-1; k++ {
        full := true
        for i := range ell {
            if len(rows[i]) < n {
                full = false
            }
        }
        if full {
            break
        }
        e, ok := Smooth(powMod(r, k, p), base)
        if !ok {
            continue
        }
        row := append(append([]int64{}, e...), k)
        for i, l := range ell {
            if len(rows[i]) < n && rank(append(rows[i], row), n, l) > len(rows[i]) {
                rows[i] = append(rows[i], row)
                keptK[k] = true
            }
        }
    }
    sols := make([][]int64, len(ell))
    for i, l := range ell {
        sols[i] = solve(rows[i], n, l)
    }
    logs = make([]int64, n)
    for j := 0; j < n; j++ {
        rs := make([]int64, len(ell))
        for i := range ell {
            rs[i] = sols[i][j]
        }
        logs[j] = crt(rs, ell)
    }
    for k := int64(1); k < p-1; k++ {
        if keptK[k] {
            used = append(used, k)
        }
    }
    return logs, used
}

// TargetLog finds the logarithm of t to r modulo p: it looks for s with
// t r^s smooth over base, and returns the logarithm and s.
func TargetLog(p, r, t int64, base, logs []int64) (int64, int64) {
    for s := int64(0); s < p-1; s++ {
        if e, ok := Smooth(t*powMod(r, s, p)%p, base); ok {
            x := -s
            for i := range base {
                x += e[i] * logs[i]
            }
            return ((x % (p - 1)) + p - 1) % (p - 1), s
        }
    }
    return -1, -1
}
```

## Maliyet ve zorunlu kıldığı boyutlar

Daha büyük bir $B$ sınırı pürüzsüz sayıları daha yaygın yapar, ama bilinmeyen ekler; bu yüzden daha çok bağıntı gerekir ve doğrusal sistem büyür. En iyi $B$ seçimi ikisini dengeler. Adleman, iyi bir seçimle yöntemin alt üstel sürede çalıştığını gösterdi [@adleman1979]. @eq:eccr-subexp içindeki $L_x[\alpha, c]$ gösterimiyle yalın yöntemin maliyeti, bir $c$ sabiti için $L_p[1/2, c]$'dir. Sayım, $p$'den küçük sayıların kaç tanesinin pürüzsüz olduğunun bir kestirimine dayanır ve @exr:dlgc-relations bunu ister. Sayı cismi eleği, pürüzsüz tam sayıların yerine cebirsel tam sayılardan oluşan bir halkanın pürüzsüz elemanlarını koyar. $p$ modülündeki ayrık logaritmalar için çalışma süresi $L_p[1/3, (64/9)^{1/3}]$'tür [@adrian2015]; bu, T4'te aynı boyuttaki bir tam sayıyı çarpanlarına ayırmanın fonksiyonuyla aynıdır.

Maliyet $p$'ye bağlıdır, değişimin kullandığı alt grubun $q$ mertebesine bağlı değildir. Alt gruptaki bir logaritma aynı zamanda $(\mathbb{Z}/p\mathbb{Z})^\times$ içindeki bir logaritmadır. Bu yüzden seçilecek iki boyut vardır. $q$ asalı @sec:dlgc-generic kısmındaki genel yöntemlere, $p$ asalı da indis hesabına karşı dayanıklı olmalıdır. Asal cisimler üzerindeki eliptik eğriler için 2026 itibarıyla indis hesabının bir benzeri bilinmiyor (@sec:eccr-attacks), bu yüzden bir eğri yalnızca birinci boyutu gerektirir. Tablo, NIST kılavuzunun her güvenlik düzeyiyle eşleştirdiği boyutları verir [@barker2020, Tablo 2].

| Bit olarak güvenlik | $p$'nin en az bit sayısı | $q$'nun en az bit sayısı | Bir eğri grubunun en az bit sayısı |
| --- | --- | --- | --- |
| 112 | 2048 | 224 | 224 |
| 128 | 3072 | 256 | 256 |
| 192 | 7680 | 384 | 384 |
| 256 | 15 360 | 512 | 512 |

$q$ sütunu ile eğri sütunu eşittir. İkisini de genel sınır belirler: $2^{128}$ işlem, yaklaşık $2^{256}$ elemanlı bir grup gerektirir. $p$ sütunu çok daha hızlı büyür, çünkü indis hesabı alt üsteldir. Bu boyutlar teorem değil, belli bir tarihte bilinen algoritmalar hakkında yargılardır.

## Birçok değişim için tek bir asal

@alg:dlgc-index-calculus algoritmasının 2-5. adımları yalnızca $p$'ye bağlıdır. Aynısı sayı cismi eleği için de geçerlidir: büyük bir ön hesap yalnızca $p$'ye bağlıdır ve ondan sonra her yeni logaritma hızlıdır. Adrian ve başkaları 2015'te bunun, İnternet'te kullanıldığı biçimiyle değişim için ne anlama geldiğini inceledi [@adrian2015]. 512 bitlik asallar için ön hesapları her asal için 7 gün sürdü ve ondan sonra tek bir logaritmanın süresinin ortancası 70 saniyeydi. Ayrıca birçok sunucunun aynı birkaç standart asalı kullandığını, dolayısıyla tek bir ön hesabın hepsine karşı işe yarayacağını buldular. 1024 bitlik asallar için, hesabın bir devletin kaynaklarına sahip bir saldırgan için mümkün görünebileceğini kestirdiler.

Buradan çıkan ders tanımla ilgilidir. @def:dlgc-cdh bir saldırgandan yeni bir değişimde kazanmasını ister, ama grup üretme algoritması sabittir ve bir saldırgan herhangi bir değişim gerçekleşmeden önce grup üzerinde uzun süre harcayabilir. Bir değişim için bir güvenlik sınırı, aynı $p$'yi kullanan bir milyon değişimi kıran tek bir ön hesabın ödülü hakkında hiçbir şey söylemez. Çare, ön hesabı bile erişilmez kılacak kadar büyük bir asal ya da bir eğri grubudur.

Ekipler böyle hesapları yayımlar. 2019'da bir ekip, 240 onluk basamaklı, yani 795 bitlik bir asal modülünde bir ayrık logaritma hesapladı [@boudot2020]. Bu, bir yıl hakkında bir olgudur ve o zamandan beri daha büyük hesaplar yapılmış olabilir.

::: check chk:dlgc-index-calculus
@ex:dlgc-index-calculus içindeki $L_2 = 1344$, $L_3 = 1278$ ve $L_5 = 664$ logaritmalarını kullanarak $360 = 2^3 \cdot 3^2 \cdot 5$'in 2039 modülünde 7 tabanına göre logaritmasını bulun. Saklanan bağıntıların rankı neden 1019 modülünde olduğu gibi 2 modülünde de 4 olmalıdır?
:::

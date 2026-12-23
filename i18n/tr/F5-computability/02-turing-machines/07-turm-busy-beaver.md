---
title: Meşgul kunduz
source: content/F5-computability/02-turing-machines/07-turm-busy-beaver.md
source_hash: "1d610291"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki simgeli ve $n$ durumlu her Turing makinesi yazılabilir ve bunların sayısı sonludur. Bazıları boş şeritte durur, bazıları durmaz. Duranlar arasında biri en uzun süre çalışır, biri de en çok $1$ bırakır. Radó bunun ne kadar uzun ve kaç tane olduğunu sordu ve cevaplar hesaplanabilen her fonksiyondan daha hızlı büyür [@rado1962]. Bu kısım iki fonksiyonu tanımlar ve $n \le 3$ için bir aramayla hesaplar.

## $n$'nin iki fonksiyonu

Radó'nun makinelerinin toplam $n$ tane olan $A, B, C, \dots$ durumları, bir $H$ durma durumu ve $\{ \sqcup, 1 \}$ şerit alfabesi vardır. Her durum ve simge için bir tane olmak üzere $2n$ satırın her biri bir simge yazar, sola ya da sağa gider ve $n + 1$ durumdan birine geçer. $H$'ye geçiş adımı da sayılır ve diğerleri gibi yazar ve hareket eder. Böylece tablo tamdır ve makine $H$'ye girince durur. Her satır $2 \cdot 2 \cdot (n + 1)$ farklı biçimde seçilebilir, dolayısıyla
$$ \bigl(4(n + 1)\bigr)^{2n} $$ {#eq:turm-beaver-count}
tane $n$ durumlu makine vardır: $n = 1$ için $64$, $n = 2$ için $20\,736$, $n = 3$ için $16\,777\,216$.

::: definition def:turm-busy-beaver (Meşgul kunduz fonksiyonları)
$n \ge 1$ olsun. Yukarıdaki $n$ durumlu makineler arasından, boş şeritte $A$ durumunda başlatıldığında duranları ele alın. Bunlar arasında $\Sigma(n)$, durma anında şeritte kalan en büyük $1$ sayısıdır ve $S(n)$, durmadan önceki en büyük adım sayısıdır. $n \mapsto \Sigma(n)$ fonksiyonuna **meşgul kunduz fonksiyonu** (busy beaver function) denir. Buradaki $\Sigma$ harfi $n$'nin bir fonksiyonudur, @def:turm-machine tanımındaki girdi alfabesi $\Sigma$ değildir.
:::

::: lean def:turm-busy-beaver
:::

İkisi de her $n$ için tanımlıdır: ilk satırı $H$'ye giden makine $1$ adımda durur ve makineler sonlu sayıda olduğu için her maksimum sonlu ve boş olmayan bir küme üzerindendir. $\Sigma(n)$ tane $1$ bırakan bir makine bunların her birini ayrı bir adımda yazar, dolayısıyla $\Sigma(n) \le S(n)$. Tek durumla, $A, \sqcup \mapsto 1, \mathrm{R}, H$ makinesi $\Sigma(1) = S(1) = 1$ verir. İlk satırı $H$'ye gitmeyen tek durumlu bir makine yalnızca boşluklarla karşılaştığı için sonsuza dek $A$'ya döner.

## Bir arama

$\Sigma(n)$ ve $S(n)$'yi bulmak için her makine çalıştırılır. Sorun durmayan makinelerdir: arama onları sonsuza dek bekleyemez. Bu yüzden arama her makineyi en çok $N$ adım çalıştırır.

::: algorithm alg:turm-busy-beaver ($n$ durumlu makineleri aramak)
1. girdi: $n \ge 1$ ve adım sayısı için bir $N$ sınırı
2. $\sigma \leftarrow 0$, $s \leftarrow 0$
3. $\bigl(4(n + 1)\bigr)^{2n}$ tablonun her biri için: makineyi $A$'dan boş şeritte en çok $N$ adım çalıştırın. $t$ adım sonra şeritte $k$ tane $1$ varken $H$'ye girerse $\sigma \leftarrow \max(\sigma, k)$ ve $s \leftarrow \max(s, t)$ atayın
4. $\sigma$ ve $s$ değerlerini, her biri için bir makineyle birlikte döndürün
:::

Çıktı bir alt sınırdır: $\sigma \le \Sigma(n)$ ve $s \le S(n)$. Çıktı ancak ve ancak $N$ adımdan sonra durmamış her makine hiç durmuyorsa kesin değerdir ve arama bunu kontrol etmez. Go dilindeki `Search` fonksiyonu @alg:turm-busy-beaver algoritmasını uygular. İç döngüsü şeridi $2N + 3$ hücrelik bir dizi olarak tutar ve $1$'leri yazarken sayar:

```go file=examples/F5/tm/beaver.go region=beaver
// run runs the machine on the blank tape for at most limit steps, and returns
// the steps, the ones on the tape at the end, and whether it halted.
func (b BB) run(limit int, tape []uint8) (steps, ones int, halted bool) {
    clear(tape)
    pos, q := len(tape)/2, 0
    for steps < limit {
        i := 2*q + int(tape[pos])
        ones += int(b.W[i]) - int(tape[pos])
        tape[pos] = b.W[i]
        pos += int(b.M[i])
        q = int(b.N2[i])
        steps++
        if q == b.N {
            return steps, ones, true
        }
    }
    return steps, ones, false
}
```

$N = 50$ ile arama, duran $9784$ makine arasında $\Sigma(2) \ge 4$ ve $S(2) \ge 6$ değerlerini, duran $7\,571\,840$ makine arasında $\Sigma(3) \ge 6$ ve $S(3) \ge 21$ değerlerini birkaç saniyede bulur. @fig:turm-busy-beaver içindeki resim üç durumlu iki şampiyonu çalıştırır.

::: figure fig:turm-busy-beaver {fig=f5-turm-busy-beaver width=1.0}
Üç durumlu şampiyonlar uzay-zaman diyagramları olarak, zaman aşağı doğru akar. Dolu hücre $1$ tutar, çerçeveli hücre kafanın altındadır. Solda en uzun çalışan makine var: $21$ adım, yani $S(3) = 21$. Bu makine $4$ tane $1$ bırakır. Sağda $14$ adım sonra $6$ tane $1$ bırakan bir makine var, yani $\Sigma(3) = 6$. Tablolar diyagramların sağındadır.
:::

Sınırların tam değer olduğunu ispatlamak için, $50$ adımı aşan her makinenin sonsuza dek çalıştığını göstermek gerekir. Lin bunu $n = 3$ için yaptı: kalan makineleri çalışmalarının örüntülerine göre ayıran bir program yazdı ve geriye kalan birkaç makineyi elle kontrol etti [@lin1965]. Brady bunu $n = 4$ için yaptı [@brady1983]. Bilinen değerler şunlardır:

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|
| $\Sigma(n)$ | $1$ | $4$ | $6$ | $13$ | $4098$ |
| $S(n)$ | $1$ | $6$ | $21$ | $107$ | $47\,176\,870$ |

$\Sigma(5)$ ve $S(5)$ değerleri 2024'te bbchallenge adlı bir ortak çalışmayla kesinleşti. Bu çalışma, beş durumlu kalan makinelerin her birinin hiç durmadığını ispatladı ve ispat Coq ile kontrol edildi [@bbchallenge2026]. En uzun çalışan makine, 1989'da Marxen ve Buntrock tarafından bulundu ve $4098$ tane $1$ bırakır. $n = 6$ için adım sayısı, ondalık yazılamayacak kadar yüksek bir $2$ kuvvetleri kulesi olan makineler vardır ve kimse $\Sigma(6)$ ya da $S(6)$ değerini bilmiyor.

## Hiçbir program neden $\Sigma$'yı hesaplamaz

Arama her $n$ için işe yarar, öyleyse neden her $n$ için çalıştırılamaz? Çünkü hiçbir $N$ sınırı önceden bilinmez. Her $N$ için, $n$ durumlu bir makinenin $N$'den fazla adım sonra durduğu bir $n$ vardır ve arama geç duran bir makineyi hiç durmayandan ayıramaz. Bölüm 6 bunun düzeltilemeyeceğini ispatlar. $\Sigma(n)$ hesaplanabilen her fonksiyondan daha hızlı büyür, bu yüzden $\Sigma$ hesaplanabilir değildir, $S$ de değildir. Hesaplanabilseydi, bir program $n$ durumlu her makineyi $S(n)$ adım çalıştırıp hangilerinin durduğuna karar verebilirdi ve Bölüm 6'nın durma problemi buna izin vermez. Yukarıdaki tablo büyümeyi şimdiden gösterir: $n$'nin tek bir adımında $107$'den $47\,176\,870$'e.

::: check chk:turm-busy-beaver
1. @eq:turm-beaver-count eşitliğinden $2$ durumlu makinelerin sayısını bulun. $\Sigma(n) \le S(n)$ neden doğrudur?
2. $A, \sqcup \mapsto 1, \mathrm{R}, B$; $A, 1 \mapsto 1, \mathrm{L}, B$; $B, \sqcup \mapsto 1, \mathrm{L}, A$; $B, 1 \mapsto 1, \mathrm{R}, H$ makinesini boş şeritte çalıştırın. Kaç adım sürer ve kaç tane $1$ bırakır?
3. $\Sigma(n + 1) \ge \Sigma(n) + 1$ olduğunu gösterin: $\Sigma(n)$ tane $1$ bırakan $n$ durumlu bir makineden, bir tane daha fazla $1$ bırakan $n + 1$ durumlu bir makine kurun.
:::

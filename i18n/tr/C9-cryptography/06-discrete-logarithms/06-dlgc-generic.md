---
title: Genel algoritmalar
source: content/C9-cryptography/06-discrete-logarithms/06-dlgc-generic.md
source_hash: "675374c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kişi $g^x$'ten $x$'i ne kadar hızlı bulabilir? Bu kısım, yalnızca grup işlemini kullanan, bu yüzden de her grupta çalışan yöntemlere bakar. Bunlardan üçü, mertebesi $q$ olan bir grupta yaklaşık $\sqrt{q}$ işlem gerektirir. Sonra Shoup'un teoremi, bu türden hiçbir yöntemin çok daha iyisini yapamayacağını gösterir. Sonraki kısım, bu türden olmayan bir yöntem gösterir.

## Üç karekök yöntemi

T1'in bebek adım-dev adım yöntemi (@alg:ord-bsgs), $m = \lceil \sqrt{q} \rceil$ olmak üzere $0 \le j < m$ için $g^j$ bebek adımlarını saklar, sonra da biri tabloda bulunana kadar $h g^{-im}$ dev adımlarını hesaplar. En çok $2m$ işlem ve $m$ elemanlı bir tablo kullanır. $2^{256}$ dolayındaki bir $q$ için tabloda yaklaşık $2^{128}$ eleman bulunurdu; bunu hiçbir makine saklayamaz.

T4'ün rho yöntemi neredeyse hiç bellek gerektirmez. Bir eleman tekrar edene kadar $g^{a_i} h^{b_i}$ biçimindeki elemanlar arasında yürür; burada her adım yalnızca bulunulan elemana bağlıdır. Bir $g^{a_i} h^{b_i} = g^{a_j} h^{b_j}$ tekrarı $(a_i - a_j) \equiv x (b_j - b_i) \pmod q$ verir, bu da $b_i \ne b_j$ olduğunda $x$'i verir. Yürüyüş rastgele bir dönüşüm gibi davranırsa, ilk tekrardan önceki farklı elemanların sayısının beklenen değeri @thm:eccr-rho-bound gereğince $\sqrt{\pi q/2} + O(1)$'dir. Örnek grup için bu $\sqrt{\pi \cdot 1019/2} \approx 40.0$'dır. Yürüyüş rastgele bir dönüşüm değildir, bu yüzden onu ölçeriz. @fig:dlgc-generic, $2^{11}$ ile $2^{20}$ arasındaki on asal mertebe için 300 yürüyüşün ortalamasını gösterir. Her yürüyüş, sabit 32 tane $g^a h^b$ elemanından biriyle çarpar ve hangisiyle çarpacağını bulunulan elemanın bir özeti seçer. On ortalamanın hepsi $\sqrt{\pi q/2}$ değerinden en çok %5 farklıdır.

```go file=examples/C9/dlog/dlog.go region=rho
// RhoLength runs a walk with 32 multipliers g^a h^b from a random start
// g^a0 h^b0 in the subgroup of order q modulo p, and returns the number of
// distinct elements before the first repeat: the length of the tail and the
// cycle of the rho.
func RhoLength(p, q, g, h int64, rnd *rand.Rand) int {
    var mult [32]int64
    for i := range mult {
        mult[i] = powMod(g, rnd.Int63n(q), p) * powMod(h, rnd.Int63n(q), p) % p
    }
    y := powMod(g, rnd.Int63n(q), p) * powMod(h, rnd.Int63n(q), p) % p
    seen := make(map[int64]bool)
    for !seen[y] {
        seen[y] = true
        y = y * mult[(uint64(y)*0x9E3779B1&0xFFFFFFFF)>>27] % p
    }
    return len(seen)
}
```

::: figure fig:dlgc-generic {fig=c9-dlgc-generic width=0.8}
Bir rho yürüyüşünün ilk tekrarından önceki farklı elemanların ölçülen sayısı, 300 yürüyüşün ortalaması olarak. On $q$ asalı, $2^{11}, \ldots, 2^{20}$ sayılarından büyük olup $2q + 1$'i de asal yapan en küçük asallardır. Ölçekler logaritmiktir. Kesiksiz çizgi, rastgele bir dönüşümün beklenen değeri olan $\sqrt{\pi q/2}$'dir. Kesikli çizgi $\sqrt{q}$'dur: @thm:dlgc-generic-bound gereğince, daha az işlem yapan genel bir algoritma en çok yaklaşık $\frac12$ olasılıkla başarılı olur.
:::

Bazen logaritmanın, genişliği $w = u - \ell$ olan kısa bir $[\ell, u]$ aralığında bulunduğu bilinir, örneğin yalnızca birkaç biti olduğunda. O zaman rho yöntemi hiçbir şey kazanmaz, çünkü nereye bakacağını bilmez. Pollard'ın **kanguru yöntemi** (kangaroo method) [@pollard1978] yaklaşık $2\sqrt{w}$ işlem ve az bellek kullanır. Grup boyunca iki kanguru gönderir. Her sıçrama yalnızca kangurunun durduğu yere bağlıdır, bu yüzden aynı yere inen iki kanguru o andan sonra aynı yolu izler. Evcil bir kanguru bilinen $g^u$ yerinden başlar, bir süre sıçrar ve durduğu yere bir tuzak bırakır. Yabani bir kanguru bilinmeyen $h = g^x$ yerinden başlar ve aynı biçimde sıçrar. Evcil kangurunun yolunun herhangi bir yerine inerse bu yolu tuzağa kadar izler ve iki uzaklık $x$'i verir.

::: algorithm alg:dlgc-kangaroo (Kanguru yöntemi)
1. girdi: mertebesi $q$ olan $g$, $\ell \le x \le u$ olmak üzere bir $h = g^x$ elemanı, sıçrama boylarının sayısı olan bir $k$ ve evcil sıçramaların sayısı olan bir $N$
2. $0 \le j < k$ için $s_j = 2^j$ olsun ve bir $y$ elemanı için $j(y)$, $y$'nin $k$ modülündeki kalanı olsun
3. $y := g^u$ ve $d := 0$; şunu $N$ kez tekrarlayın: $d := d + s_{j(y)}$ ve $y := y\, g^{s_{j(y)}}$
4. $\mathit{trap} := y$
5. $z := h$ ve $D := 0$
6. $D \le u - \ell + d$ olduğu sürece:
7. $\quad$ $z = \mathit{trap}$ ise $(u + d - D) \bmod q$ döndürün
8. $\quad$ $D := D + s_{j(z)}$ ve $z := z\, g^{s_{j(z)}}$
9. başarısızlık döndürün ve başka sıçrama boylarıyla yeniden deneyin
:::

Algoritma bir değer döndürürse bu değer doğrudur: o zaman $g^{x + D} = z = \mathit{trap} = g^{u + d}$, dolayısıyla $x \equiv u + d - D \pmod q$ olur. $D > u - \ell + d$ olduğunda yabani kanguru $x + D > u + d$ yerinde, yani tuzağın ötesinde durur ve artık onun üzerine inemez. Peki neden evcil yolla karşılaşır? Ortalama sıçrama boyu $\mu$ ise evcil kanguru yaklaşık her $\mu$ yerden birine iner. Yabani kanguru evcil yolun uzandığı bölgeye bir kez ulaştı mı, her sıçramasında yaklaşık $1/\mu$ olasılıkla evcil kangurunun indiği bir yere iner. Düzgün dağılımlı bir $x$ için yabani kanguru, evcil olanın ortalama olarak yaklaşık $w/2$ gerisinden başlar. Bu yüzden yola ulaşmak için yaklaşık $w/(2\mu)$, onun üzerine inmek için de yaklaşık $\mu$ sıçrama daha gerekir; evcil kanguru ise yaklaşık $\mu$ sıçrama yapar. $w/(2\mu) + 2\mu$ toplamı $\mu = \sqrt{w}/2$ için en küçüktür ve orada $2\sqrt{w}$'dir. Bu bir teorem değil, sezgisel bir sayımdır; bu yüzden yine ölçeriz.

::: example ex:dlgc-kangaroo (Kanguruların bir çalıştırılması)
Örnek grupta $4^x = 572$ olan $x$'i arıyoruz ve yalnızca $0 \le x \le 1018$ bilgisini kullanıyoruz. $k = 7$ alın; o zaman sıçramalar $1, 2, 4, \ldots, 64$'tür ve ortalamaları $127/7 \approx 18.1$, yani $\sqrt{1018}/2 \approx 16$ dolayındadır; $N = 48$ olsun. Evcil kanguru $4^{1018}$'den başlar. 48 sıçramadan sonra $d = 1008$ uzaklığını almıştır ve $4^{2026} = 837$'de durur; tuzak budur. Yabani kanguru $572$'den başlar. On birinci sıçraması onu $4^{123 + 108} = 4^{231}$'e getirir ve $231 \equiv 1250 \pmod{1019}$, evcil kangurunun beşinci yeridir. Oradan itibaren evcil yolu izler ve toplam 54 sıçramadan sonra $D = 884$ uzaklığında tuzağa ulaşır. Demek ki $48 + 54 = 102$ sıçramadan sonra
$$ x = (1018 + 1008 - 884) \bmod 1019 = 1142 \bmod 1019 = 123 , $$
bulunur. @fig:dlgc-kangaroos iki yolu da gösterir. 1019 hedefin hepsi üzerinde aynı ayarlar her logaritmayı bulur; sıçrama sayısının ortalaması $89.3$, yani $2.80\sqrt{q}$, en büyüğü 123'tür.
:::

::: figure fig:dlgc-kangaroos {fig=c9-dlgc-kangaroos width=0.7}
@ex:dlgc-kangaroo içindeki kangurular. Yerler, en üstteki 0'dan başlayarak saat yönünde, 1019 modülündeki üslerdir ve her nokta inilen bir yeri işaretler. Evcil kanguru (dış çember) $4^{1018}$'den başlar ve neredeyse bir tam tur atarak $837 = 4^{2026}$ tuzağına gider. Yabani kanguru (iç çember) $h = 572 = 4^{123}$'ten başlar. 231'de evcil kangurunun indiği bir yere iner ve oradan tuzağa kadar aynı sıçramaları yapar.
:::

```go file=examples/C9/dlog/dlog.go region=kangaroo
// Kangaroo looks for x in [lo, hi] with g^x = h modulo p, where g has order
// q. The jumps are 1, 2, 4, ..., 2^(k-1), and an element y jumps by the entry
// y mod k. The tame kangaroo starts at g^hi and makes n jumps; its last place
// is the trap. The wild kangaroo starts at h and jumps until it lands on the
// trap or has gone past it. The result is x mod q, whether it was found, and
// the number of jumps of both kangaroos.
func Kangaroo(p, q, g, h, lo, hi int64, k, n int) (x int64, ok bool, jumps int) {
    step := make([]int64, k)
    mult := make([]int64, k)
    for j := range step {
        step[j] = int64(1) << j
        mult[j] = powMod(g, step[j], p)
    }
    y, d := powMod(g, hi, p), int64(0)
    for i := 0; i < n; i++ {
        j := y % int64(k)
        y, d = y*mult[j]%p, d+step[j]
    }
    trap, dtrap := y, d
    w, dw := h, int64(0)
    jumps = n
    for dw <= hi-lo+dtrap {
        if w == trap {
            return ((hi+dtrap-dw)%q + q) % q, true, jumps
        }
        j := w % int64(k)
        w, dw = w*mult[j]%p, dw+step[j]
        jumps++
    }
    return 0, false, jumps
}

func powMod(b, e, m int64) int64 {
    r := int64(1)
    b %= m
    for ; e > 0; e >>= 1 {
        if e&1 == 1 {
            r = r * b % m
        }
        b = b * b % m
    }
    return r
}
```

## Shoup'un alt sınırı

Yukarıdaki üç yöntem, elemanları yalnızca grup işlemi ve eşitlik testleri yoluyla kullanır. Şimdi bunu kesin olarak ifade ediyor ve böyle her yöntem için $\sqrt{q}$ işlem gerektiğini ispatlıyoruz. Model Shoup'undur [@shoup1997].

$S$, en az $q$ elemanlı bir bit dizgileri kümesi olsun. Bir kodlama, birebir bir $\sigma : \mathbb{Z}/q\mathbb{Z} \to S$ dönüşümüdür ve $\sigma(i)$, $g^i$ elemanının yerini tutar. Bir **genel algoritma** (generic algorithm), $g$ ve $h$'nin yerini tutan iki $\sigma(1)$ ve $\sigma(x)$ dizgisini alır. Aldığı iki $\sigma(i)$ ve $\sigma(j)$ dizgisi ile bir işaret verildiğinde $\sigma(i + j)$ ya da $\sigma(i - j)$ döndüren bir kâhini çağırabilir. Her çağrı bir grup işlemi sayılır. Algoritma elindeki dizgileri karşılaştırabilir ve onlarla istediği gibi hesap yapabilir, ama grup hakkında başka hiçbir şey öğrenmez. Genel ayrık logaritma oyununda $\sigma$ bütün birebir dönüşümler arasında, $x$ ise $\mathbb{Z}/q\mathbb{Z}$ üzerinde düzgün dağılır ve algoritma $x$'i döndürürse kazanır. Buna **genel grup modeli** (generic group model) denir. Bebek adım-dev adım, rho ve kanguru yöntemleri genel algoritmalardır: yalnızca elemanları çarpar ve karşılaştırırlar; bir elemanın özeti de onun dizgisinin bir fonksiyonudur.

::: theorem thm:dlgc-generic-bound (Shoup sınırı)
$q$ bir asal olsun. En çok $m$ kâhin çağrısı yapan genel bir algoritma, genel grup modelinde ayrık logaritmayı en çok şu olasılıkla bulur:
$$ \frac{(m + 2)^2/2 + 1}{q} . $$ {#eq:dlgc-generic-bound}
Demek ki en az $\frac12$ olasılıkla başarılı olan genel bir algoritma en az $\sqrt{q - 2} - 2$ kâhin çağrısı yapar.
:::

İspatın planı üç adımdan oluşur.

1. Algoritmanın elindeki her dizgi, bir $X$ bilinmeyeninin $a + bX$ polinomunun $X = x$'teki değerinin yerini tutar. İkinci bir oyunda kâhin bu polinomlara göre cevap verir ve $x$'i hiç kullanmaz; $x$'i ancak sonda çeker.
2. İki oyun yalnızca iki farklı polinom $x$'te aynı değeri aldığında farklıdır. Derecesi en çok 1 olan bir polinomun en çok bir kökü vardır, bu yüzden her ikilinin maliyeti en çok $1/q$'dur.
3. İkinci oyunda cevap $x$'ten bağımsızdır, bu yüzden $1/q$ olasılıkla doğrudur.

::: proof
Adım 1. $\mathsf{G}_0$ oyununda kâhin, $F_k = a_k + b_k X$, $\mathbb{Z}/q\mathbb{Z}$ üzerinde bir polinom ve $s_k$ bir dizgi olmak üzere $(F_k, s_k)$ ikililerinden oluşan bir liste tutar. Liste $(1, s_1)$ ve $(X, s_2)$ ile başlar; burada $s_1$, $S$ üzerinde düzgün dağılır. $x = 1$ ise $s_2 = s_1$ olur, aksi hâlde $s_2$, $S$'nin diğer dizgileri üzerinde düzgün dağılır. $s_i$, $s_j$ ve bir işaretle yapılan bir çağrıda kâhin $F = F_i \pm F_j$'yi oluşturur. Listedeki bir $k$ için $F(x) = F_k(x)$ ise $s_k$ döndürür. Aksi hâlde $S$'nin henüz kullanılmamış dizgilerinden düzgün dağılımla çekilen bir dizgi döndürür. İki durumda da listeye, döndürülen dizgiyle birlikte $(F, \cdot)$ ekler. Bu, genel oyundur: $\sigma$'yı gerektikçe değer değer çekmek, düzgün dağılımlı birebir dönüşümü baştan çekmekle aynı dağılımı verir ve $F(x)$, cevabın üssüdür.

$\mathsf{G}_1$ oyunu aynıdır; tek fark, testin $F(x) = F_k(x)$ yerine polinomlar olarak $F = F_k$ olmasıdır. $x$'e hiç bakmaz ve $x$'i, algoritma cevabını döndürdükten sonra çeker. İki oyunu aynı $x$, algoritmanın aynı rastgele seçimleri ve aynı yeni dizgilerle çalıştırın. $E$, $\mathsf{G}_1$'de son listedeki iki farklı $F_j \ne F_k$ polinomu için $F_j(x) = F_k(x)$ olması olayı olsun. $E$ gerçekleşmezse listedeki her ikili için $\mathsf{G}_0$'ın testi ile $\mathsf{G}_1$'in testi aynı sonucu verir. Bu yüzden iki oyun aynı dizgileri, aynı listeyi ve aynı cevabı verir. Fark lemması (@lem:secd-difference) gereğince iki oyunda kazanma olasılıkları en çok $\Pr[E]$ kadar farklıdır.

Adım 2. Listede en çok $m + 2$ kayıt vardır, dolayısıyla en çok $\binom{m+2}{2} = (m + 2)(m + 1)/2$ ikili vardır. $\mathsf{G}_1$'de liste $x$'e bağlı değildir; $x$ düzgün dağılır ve en son çekilir. $F_j \ne F_k$ olan bir ikiliyi sabit tutalım. O zaman $F_j - F_k = a + bX$ sıfır polinomu değildir. $b = 0$ ise $a \ne 0$ olur ve kök yoktur. $b \ne 0$ ise tek kök $-a/b$'dir, çünkü $q$ asaldır ve $b$ tersinirdir. Bu yüzden $\Pr[F_j(x) = F_k(x)] \le 1/q$ olur ve birleşim sınırı $\Pr[E] \le (m + 2)(m + 1)/(2q)$ verir.

Adım 3. $\mathsf{G}_1$'de algoritmanın cevabı $x$ çekilmeden önce bellidir, bu yüzden $1/q$ olasılıkla $x$'e eşittir. Dolayısıyla $\mathsf{G}_0$'da kazanma olasılığı en çok şudur:
$$ \frac{1}{q} + \frac{(m + 2)(m + 1)}{2q} \le \frac{(m + 2)^2/2 + 1}{q} . $$
Son iddia için, sınırın en az $\frac12$ olması $(m + 2)^2 \ge q - 2$ demektir.
:::

$q = 1019$ için sınır $m = 30$'da $0.503$, $m = 43$'te $0.9946$'dır; bu yüzden 43 işlemli hiçbir genel algoritmanın kazanması kesin değildir. Rho yöntemi ortalama olarak yaklaşık 40 adım gerektirir, bu da sınıra yakındır. $2^{256}$ dolayındaki bir $q$ için genel bir algoritmanın makul bir şansı olması için yaklaşık $2^{128}$ işlem gerekir. 128 bit güvenlik için 256 bitlik gruplar kullanılmasının nedeni budur. Aynı biçimde bir sınır hesaplamalı problem için de geçerlidir (@exr:dlgc-generic-cdh).

Teorem, dizgilere bakan algoritmalar hakkında hiçbir şey söylemez. $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde bir eleman bir sayıdır ve bir sayı çarpanlarına ayrılabilir. Sonraki kısmın yöntemi budur. Bölüm 7'nin önerdiği, asal cisimler üzerindeki eğrilerde 2026 itibarıyla böyle bir yöntem bilinmemektedir ve bilinen en iyi algoritmalar genel algoritmalardır. Bu bir teorem değil, belli bir tarihte bilinenler hakkında bir olgudur.

::: check chk:dlgc-generic
@eq:dlgc-generic-bound, $q = 1019$ ve $m = 20$ işlem için ne verir? @fig:dlgc-generic içindeki en büyük mertebe olan $q = 1\,048\,889$ için $\sqrt{\pi q/2}$ ne kadar büyüktür?
:::

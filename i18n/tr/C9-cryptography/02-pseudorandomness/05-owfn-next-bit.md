---
title: Sonraki bit
source: content/C9-cryptography/02-pseudorandomness/05-owfn-next-bit.md
source_hash: "c1132b8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:owfn-opening kısmındaki yazmaç özel bir biçimde başarısız oldu: saldırgan sekiz bitten sonra dokuzuncuyu biliyordu. Tek kullanımlık bir anahtarın ilk bitlerini gören bir kumarbaz, sonrakinin üzerine bahse girmek ister. Bir üretecin başarısız olmasının tek yolu bu mudur? Bu, birçok test arasından biri gibi görünür. Yao'nun teoremi, önemli olan tek testin bu olduğunu söyler.

::: definition def:owfn-next-bit (Sonraki bit testi)
$G$, $\lambda$ biti $\ell(\lambda)$ bite gönderen, polinom zamanlı deterministik bir algoritma olsun. $\mathcal{C}$, $s \leftarrow \{0, 1\}^\lambda$ çeker ve $z = G(s)$'yi hesaplar. Öngörücü denen $\mathcal{P}$ saldırganı $G$'yi bilir ve $1^\lambda$'yı alır. $1 \le i \le \ell(\lambda)$ olan bir $i$ yeri söyler ve $z_1, \ldots, z_{i-1}$ bitlerini görür. Bir bit döndürür ve bu bit $z_i$ ise kazanır. Avantajı şudur:
$$ \mathrm{Adv}(\mathcal{P}) = \lvert \Pr[\mathcal{P} \text{ kazanır}] - \tfrac12 \rvert . $$
Bu avantaj her verimli $\mathcal{P}$ öngörücüsü için ihmal edilebilirse, $G$ **sonraki bit testi**ni (next-bit test) geçer.
:::

Öngörücü, yeri hiçbir bit görmeden seçer ve onu rastgele seçebilir. Uzunluğu $n$ olan bir yazmaç testte $i = 2n + 1$ yerinde başarısız olur: @prop:owfn-linear-fails gereğince onun öngörücüsü her zaman kazanır.

::: theorem thm:owfn-next-bit (Sonraki bit üzerine Yao teoremi)
$G$, $\lambda$ biti $\ell(\lambda) > \lambda$ bite gönderen, polinom zamanlı deterministik bir algoritma olsun. O zaman $G$, ancak ve ancak sonraki bit testini geçiyorsa güvenli bir sözde rastgele üreteçtir. Kesin biçimiyle:

1. Her $\mathcal{P}$ öngörücüsü için, $G$'ye karşı $\mathrm{Adv}(\mathcal{D}) = \mathrm{Adv}(\mathcal{P})$ olan bir $\mathcal{D}$ ayırt edicisi vardır. Bu ayırt edici $\mathcal{P}$'yi bir kez çalıştırır.
2. $G$'ye karşı her $\mathcal{D}$ ayırt edicisi için $\mathrm{Adv}(\mathcal{P}) = \mathrm{Adv}(\mathcal{D})/\ell(\lambda)$ olan bir $\mathcal{P}$ öngörücüsü vardır. Bu öngörücü $\mathcal{D}$'yi bir kez çalıştırır ve bir yer seçmenin dışında en çok $\ell(\lambda)$ madenî para atar.
:::

::: proof
*Madde 1.* $\mathcal{D}$, $w$'yi alır ve $\mathcal{P}$'yi çalıştırır. $\mathcal{P}$ $i$ yerini söylediğinde $\mathcal{D}$ ona $w_1, \ldots, w_{i-1}$ bitlerini gönderir ve cevap $w_i$ ise 1 döndürür. $w = G(s)$ için bunun olasılığı $\Pr[\mathcal{P} \text{ kazanır}]$'dır. Düzgün dağılımlı bir $w$ için $w_i$ biti cevaptan bağımsızdır ve olasılık $\frac12$'dir.

*Madde 2.* $0 \le i \le \ell$ için $H_i$, @fig:owfn-hybrids içindeki gibi, ilk $i$ biti $z = G(s)$'nin ilk $i$ biti, diğer bitleri ise bağımsız hilesiz yazı turalar olan kelime olsun. Demek ki $H_0$ düzgün dağılımlıdır ve $H_\ell = G(s)$'dir. $\delta$ ve $\delta_i$, @thm:secd-hybrid içindeki gibi olsun; böylece $\lvert \delta \rvert = \mathrm{Adv}(\mathcal{D})$ olur.

Öngörücü, $I$'yı $\{1, \ldots, \ell\}$ kümesinden düzgün dağılımla çeker, onu söyler ve $z_1, \ldots, z_{I-1}$ bitlerini görür. Hilesiz $u_I, \ldots, u_\ell$ bitlerini çeker ve $\mathcal{D}$'yi şunun üzerinde çalıştırır:
$$ w = z_1 \cdots z_{I-1} u_I \cdots u_\ell . $$
$\mathcal{D}$ 1 döndürürse öngörücü $u_I$'yı, aksi hâlde $u_I \oplus 1$'i döndürür.

$I = i$ değerini sabit tutalım. $p$, $\mathcal{D}$'nin $z_1 \cdots z_{i-1} z_i u_{i+1} \cdots u_\ell$ üzerinde, yani $H_i$ üzerinde 1 döndürme olasılığı, $\bar p$ de $z_i$ yerine $z_i \oplus 1$ konunca elde edilen olasılık olsun. @thm:owfn-prg-permutation ispatındaki gibi, öngörücü $\frac12 + \frac12(p - \bar p)$ olasılıkla kazanır. Ayrıca $w$'nin dağılımı $H_{i-1}$'in dağılımıdır, bu yüzden $\Pr[\mathcal{D}(H_{i-1}) = 1] = \frac12(p + \bar p)$ olur. Dolayısıyla şu geçerlidir:
$$ \Pr[\mathcal{P} \text{ kazanır} \mid I = i] - \tfrac12 = \Pr[\mathcal{D}(H_i) = 1] - \Pr[\mathcal{D}(H_{i-1}) = 1] = \delta_i . $$ {#eq:owfn-next-bit}
@thm:secd-hybrid içindeki madde 2 gereğince $I$ üzerinden ortalama $\delta/\ell$'dir.

*Sonuç.* $G$ güvenliyse, madde 1 her verimli öngörücünün avantajını ihmal edilebilir yapar. $G$ testi geçiyorsa ve $\mathcal{D}$ verimliyse, $\mathrm{Adv}(\mathcal{D}) = \ell(\lambda)\, \mathrm{Adv}(\mathcal{P})$ bir polinomla ihmal edilebilir bir fonksiyonun çarpımıdır.
:::

::: figure fig:owfn-hybrids {fig=c9-owfn-hybrids width=0.86}
$\ell = 5$ için hibritler. Üretecin $z_i$ bitleri boyalıdır, $u_i$ bitleri ise hilesiz yazı turalardır. $H_2$ ve $H_3$ satırları bir bitte farklıdır. Onları birbirinden ayırt eden bir ayırt edici, $z_1$ ve $z_2$ verildiğinde $z_3$'ü bir yazı turadan ayırt eder ve böylece $z_3$'ü öngörür.
:::

Öngörücü rastgele bir yer söyler ve en iyi yeri aramaz. Bu yine @pit:secd-common-bound uyarısının istediği adımdır: $\ell(\lambda)$ hibritin hepsi için aynı saldırgan.

Blum ve Micali öngörülemez üreteçleri tanımladı [@blummicali1984] ve bunların ilkini @fig:owfn-stretch içindeki gibi kurdu. Durum $x$'tir, adım $x \mapsto g^x \bmod p$'dir ve çıktı, $x$'in aralığının üst yarısında olup olmadığını söyleyen bittir (@exr:owfn-discrete-log). Blum, Blum ve Shub, kuvvetin yerine bir çarpma koydu.

::: definition def:owfn-bbs (Blum-Blum-Shub üreteci)
$p \equiv q \equiv 3 \pmod 4$ olan farklı asallarla $N = pq$ olsun. $N$ modülünde **Blum-Blum-Shub üreteci** (Blum-Blum-Shub generator), tohum olarak $N$ modülünde tersinir bir $x$ elemanı alır. $0 < s_i < N$ olmak üzere, durumları ve çıktı bitleri şunlardır:
$$ s_0 = x^2 \bmod N, \qquad s_{i+1} = s_i^2 \bmod N, \qquad z_i = s_i \bmod 2 \quad (i \ge 0), $$ {#eq:owfn-bbs}
$N$ sayısı herkese açıktır; tohum, durumlar ve iki asal gizlidir.
:::

::: algorithm alg:owfn-bbs (Karelerden bitler)
Girdi: $N$, $\gcd(x, N) = 1$ olan bir $x$ tohumu ve bir $\ell$ uzunluğu.

1. $s \gets x^2 \bmod N$
2. $i = 0, \ldots, \ell - 1$ için: $s \bmod 2$ çıktısını verin, sonra $s \gets s^2 \bmod N$
:::

```go file=examples/C9/prng/prng.go region=bbs
// BBS returns the first count bits of the Blum-Blum-Shub generator
// modulo n: the low bits of s, s^2, s^4, ..., where s is the square of
// the seed.
func BBS(n, seed uint64, count int) []int {
    s := seed * seed % n
    out := make([]int, count)
    for i := range out {
        out[i] = int(s & 1)
        s = s * s % n
    }
    return out
}
```

Bu, $Q_N$'nin $s \mapsto s^2$ permütasyonu (@prop:owfn-squares) ve $s \bmod 2$ biti için @fig:owfn-stretch içindeki zincirdir. Düşük bit bir çekirdek bit midir? $J_N$, $N$ modülünde [[jacobi-symbol|Jacobi sembolü]] 1 olan tersinir elemanların kümesi olsun. $J_N$'deki tersinir bir eleman ya iki asalın ikisi modülünde de karedir ya da hiçbirinin modülünde kare değildir, bu yüzden $J_N$'nin yarısı $Q_N$'dir. $N$'nin çarpanları olmadan iki yarıyı birbirinden ayırt etmek, sayı teorisinin eski bir problemidir. Bunun zor olduğunu varsayarız: rastgele bir $N$ ve düzgün dağılımlı bir $y \in J_N$ verildiğinde, hiçbir verimli saldırgan $y \in Q_N$ olup olmadığına, $\frac12$ üzerinde ihmal edilebilir olmayan bir avantajla karar veremez.

::: proposition prop:owfn-bbs (Öngörme, karelere karar verir)
$\mathcal{A}$, düzgün dağılımlı $s \in Q_N$ için, $s \bmod 2$'yi $N$ ve $s^2 \bmod N$'den $\varepsilon$ avantajla tahmin etsin. O zaman $\mathcal{A}$'nın bir çalıştırması, düzgün dağılımlı $y \in J_N$ için $y \in Q_N$ olup olmadığına $\varepsilon$ avantajla karar veren bir algoritma verir. Demek ki $J_N$'de karelere karar vermek zorsa, $z_0 z_1 \cdots z_{\ell - 1}$ kelimesi, $N$'yi bilen bir saldırgan için bile, her $\ell$ polinomunda düzgün dağılımdan hesaplamalı olarak ayırt edilemez; kayıp $\ell$'dir.
:::

::: proof
$0 < y < N$ olan bir $y$ verildiğinde, $\mathcal{A}$'ya $y^2 \bmod N$'nin $s \in Q_N$ karekökünün düşük bitini sorun. Ancak ve ancak cevap $y \bmod 2$ ise $y$'nin kare olduğunu söyleyin. $-1$ iki asalın hiçbirinin modülünde kare olmadığı için $-y$, $J_N$ içindedir ve $y$ ile $N - y$'nin tek bir tanesi $Q_N$ içindedir. O da $s$'dir. $N$ tek sayı olduğundan $y$ ile $N - y$'nin düşük bitleri farklıdır. Demek ki $s \equiv y \pmod 2$ ancak ve ancak $y \in Q_N$ ise geçerlidir ve bizim cevabımız ancak ve ancak $\mathcal{A}$'nın cevabı doğruysa doğrudur. $s \in Q_N$ olan her $s^2$, $J_N$'nin $\pm s$ olan iki elemanından gelir, bu yüzden $y^2$, $\mathcal{A}$'nın beklediği dağılıma sahiptir.

$x$ düzgün dağılımlı tersinir bir elemansa $s_0$, $Q_N$ üzerinde düzgün dağılımlıdır, çünkü her karenin dört karekökü vardır. @thm:owfn-prg-permutation ve @prop:owfn-stretch ispatları, $\{0, 1\}^\lambda$ yerine $Q_N$ konduğunda ve $N$ bütün algoritmalara verildiğinde de geçerlidir. Yalnızca adımın birebir örten olduğunu ve bitin çekirdek bit olduğunu kullanırlar. Sonunda son durumu atarız.
:::

::: example ex:owfn-bbs (Oyuncak bir modül)
$N = 1019 \cdot 1031 = 1\,050\,589$ olsun. Her iki asal da 4 modülünde 3'tür. $2024$ tohumu $s_0 = 944\,809$, sonra $635\,550$, $697\,903$, $828\,763$ verir ve ilk 16 bit şudur:
$$ 1011100100110000 . $$
Durumlar ilk kez $25\,908$ adımdan sonra tekrarlanır, bitler de öyle. Bu sayı açıklanabilir. $s_i = s_0^{2^i}$ olduğundan $s_i$ durumu ancak ve ancak $2^i \equiv 1$ denkliği $s_0$'ın $d$ mertebesi modülünde geçerliyse $s_0$'a döner (@prop:ord-divides). Burada $d = 5 \cdot 103 \cdot 509 = 262\,135$'tir. 2'nin 5, 103 ve 509 modüllerindeki mertebeleri 4, 51 ve 508'dir ve bunların en küçük ortak katı $25\,908$'dir. @fig:owfn-bbs aynı şeyi daha küçük bir modül için gösterir.
:::

::: figure fig:owfn-bbs {fig=c9-owfn-bbs width=0.62}
$209 = 11 \cdot 19$ modülünde, 2 tohumlu Blum-Blum-Shub üreteci. Durumlar 12 adımdan sonra geri döner ve her çemberin dışındaki bit onun düşük bitidir. $4$'ün 209 modülündeki mertebesi 45'tir ve 2'nin 45 modülündeki mertebesi 12'dir.
:::

Güvenlik, tek bir oyuncak modül hakkında hiçbir şey söylemez: $1\,050\,589$'u çarpanlarına ayıran onu kırar. 2048 bitlik bir modül için üretecin maliyeti, her çıktı biti için büyük sayıların bir çarpımıdır. Bu, bir veri akışı için fazlasıyla yavaştır ve Bölüm 3, böyle bir ispatı olmayan daha hızlı üreteçler kullanır.

Permütasyon olmayan bir tek yönlü fonksiyondan başlanabilir mi? O zaman $f(s)$ düzgün dağılımlı değildir ve @thm:owfn-prg-permutation ispatı ikinci adımında başarısız olur. Cevap yine de evettir.

::: proposition prop:owfn-hill (Herhangi bir tek yönlü fonksiyondan bir üreteç)
Tek yönlü bir fonksiyon varsa güvenli bir sözde rastgele üreteç de vardır.
:::

Håstad, Impagliazzo, Levin ve Luby'nin bu teoremi burada ifade ediliyor, ispatlanmıyor [@hill1999]. Onların ispatı Goldreich ve Levin'in bitini kullanır ve $f$'nin düzgün olmayan çıktısını rastgele özet fonksiyonlarıyla düzleştirir.

::: check chk:owfn-next-bit
1. $G$'nin her çıktısı, diğer bitlerinin xor'uyla bitiyor. Bir yer ve her zaman kazanan bir öngörücü verin.
2. Bir ayırt edicinin, $\ell = 2^{20}$ olan bir üretece karşı avantajı $2^{-10}$'dur. Teoremdeki öngörücünün avantajı nedir?
3. $77$ modülünde, 3 tohumlu üretecin $s_0, \ldots, s_4$ durumlarını ve ilk dört bitini hesaplayın.
:::

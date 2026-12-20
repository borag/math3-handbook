---
title: Nim
source: content/D11-olympiad-combinatorics/12-games/04-cgt-nim.md
source_hash: "b9240356"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

**Nim** oyununda birkaç taş yığını vardır. Bir hamlede bir yığın seçilir ve o yığından, bütün yığına kadar, istenen pozitif sayıda taş alınır. Son taşı alan oyuncu kazanır. Nim, normal oyun kuralıyla oynanan tarafsız bir oyundur ve konumu yığınların büyüklüklerinin listesidir. Tek yığın varsa birinci oyuncu hepsini alır. İki yığın varsa ikinci oyuncu, Kısım 2'deki kopyalama stratejisiyle, ancak ve ancak yığınlar eşitse kazanır. Üç yığında böyle bir örüntü görünmez ve cevap için yığınların ikili rakamları gerekir.

## Nim toplamı

::: definition def:cgt-nim-sum (Nim toplamı)
$a$ ve $b$ ikili düzende yazılmış doğal sayılar olsun. Bunların **Nim toplamı** (nim-sum) $a \oplus b$, her basamaktaki ikili rakamı, $a$ ile $b$'den tek biri o basamakta 1 rakamına sahipse 1, aksi hâlde 0 olan sayıdır.
:::

Nim toplamı her basamaktaki rakamları 2 modunda toplar ve elde taşımaz. Örneğin ikili düzende $7 = 0111$ ve $9 = 1001$ olduğundan $7 \oplus 9 = 1110 = 14$ olur. Her basamakta $a \oplus b$ sayısının rakamı, iki rakamın 2 modundaki toplamıdır. Bu yüzden 2 modundaki toplamın kuralları basamak basamak geçerlidir:

- $a \oplus b = b \oplus a$ ve $(a \oplus b) \oplus c = a \oplus (b \oplus c)$;
- $a \oplus 0 = a$ ve $a \oplus a = 0$;
- $a \oplus b = c$ ise $b = a \oplus c$.

Son kural ötekilerden çıkar: iki yana $a$ ekleyin. İlk kurala göre $a_1 \oplus a_2 \oplus \dots \oplus a_k$ ifadesini parantezsiz yazabiliriz ve bunun bir basamaktaki rakamı ancak ve ancak $a_i$ sayılarından tek sayıda tanesi o basamakta 1 rakamına sahipse 1'dir. Programlar $a \oplus b$ işlemini dışlayan veya olarak `a ^ b` biçiminde yazar.

## Bouton teoremi

::: theorem thm:cgt-bouton (Bouton teoremi)
Yığınlarının büyüklükleri $a_1, \dots, a_k$ olan bir Nim konumu ancak ve ancak şu eşitlik sağlanıyorsa bir P-konumudur:
$$ a_1 \oplus a_2 \oplus \dots \oplus a_k = 0 . $$
:::

::: proof
$P$, Nim toplamı 0 olan konumların kümesi olsun. Kısım 1'deki iki koşulu kontrol ederiz.

*$P$'den $P$'ye giden bir hamle yoktur.* Bir hamle tek bir yığını değiştirir, diyelim $a_i$ değerinden $a_i' < a_i$ değerine. Eski Nim toplamı $s$ ise yeni Nim toplamı $s' = s \oplus a_i \oplus a_i'$ olur. $s = 0$ ve $s' = 0$ ise $a_i \oplus a_i' = 0$ olur, yani $a_i = a_i'$ ve hamle hiçbir şey almamıştır. Demek ki $P$'den yapılan bir hamle $P$'nin dışına çıkar.

*$P$'nin dışındaki her konumdan $P$'ye giden bir hamle vardır.* $s \ne 0$ olsun ve $2^d$, $s$'nin baştaki 1 rakamının basamağı olsun. Tek sayıda yığın $2^d$ basamağında 1 rakamına sahiptir, dolayısıyla en az bir $a_i$ yığını ona sahiptir. $a_i' = a_i \oplus s$ alın. $2^d$ basamağının üstündeki basamaklarda $s$ sayısının rakamı 0'dır, bu yüzden orada $a_i'$ ile $a_i$ aynıdır. $2^d$ basamağında $a_i$ sayısının 1 rakamı 0 olur. Böylece $a_i' < a_i$ olur ve $a_i$ değerinden $a_i'$ değerine giden hamle geçerlidir. Yeni Nim toplamı $s \oplus a_i \oplus a_i' = s \oplus s = 0$ olur.

Bütün yığınların boş olduğu uç konumun Nim toplamı 0'dır ve $P$ içindedir. Kısım 1'deki argümanla $P$, P-konumlarının kümesidir.
:::

::: lean thm:cgt-bouton
:::

Bu teoremi 1901'de C. L. Bouton ispatladı ve oyuna adını verdi [@bouton1901]. İspat aynı zamanda bir algoritmadır. Bir N-konumundan, $s$ Nim toplamının baştaki rakamını bulun, o basamakta 1 rakamı olan bir yığın seçin ve onu $a_i \oplus s$ değerine indirin.

::: example ex:cgt-nim-move (7, 9 ve 12'lik yığınlar)
İkili düzende yığınlar $0111$, $1001$ ve $1100$'dür. 8 basamağındaki rakamlar $0, 1, 1$, 4 basamağındakiler $1, 0, 1$, 2 basamağındakiler $1, 0, 0$ ve 1 basamağındakiler $1, 1, 0$'dır. Böylece Nim toplamı $0010 = 2$ olur ve konum bir N-konumudur. 2'nin baştaki rakamı 2 basamağındadır ve orada yalnızca 7'lik yığının 1 rakamı vardır. Kazandıran hamle onu $7 \oplus 2 = 5$ değerine indirir, yani 2 taş alır. Sonra $5 \oplus 9 \oplus 12 = 0$ olur. @fig:cgt-nim yığınları ve rakam tablosunu gösteriyor.
:::

::: figure fig:cgt-nim {fig=d11-cgt-nim}
Solda: 7, 9 ve 12 taşlık yığınlarla Nim. İlk yığındaki iki içi boş taş, kazandıran hamlenin aldığı taşlardır. Sağda: yığınların 8, 4, 2 ve 1 sütunlarında ikili gösterimi ve son satırda Nim toplamı. Boyalı sütun, Nim toplamının baştaki rakamını içerir. İlk yığın, o sütunda 1 rakamı olan tek yığındır.
:::

Bir konumun birden çok kazandıran hamlesi olabilir: $s$'nin baştaki basamağında 1 rakamı olan her yığın için bir tane. 1, 2 ve 4'lük yığınlarda Nim toplamı 7'dir ve 4 basamağında yalnızca 4'lük yığının rakamı vardır. Bu yüzden tek kazandıran hamle ondan 1 taş alıp 3'e indirir ve $1 \oplus 2 \oplus 3 = 0$ bırakır.

examples/D11/grundy programı hamleyi birkaç satırda bulur. Döngü $h \oplus s < h$ koşulunu sınar. Bu koşul ancak ve ancak $h$ sayısı $s$'nin baştaki basamağında 1 rakamına sahipse geçerlidir.

::: algorithm alg:cgt-nim-move (Nim'de kazandıran bir hamle)
1. yığınların $s$ Nim toplamını hesaplayın
2. $s = 0$ ise hiçbir hamlenin kazandırmadığını bildirin
3. $h \oplus s < h$ olan bir $h$ yığını bulun
4. bu yığını $h \oplus s$ değerine indirin
:::

```go file=examples/D11/grundy/grundy.go region=nimmove
s := NimSum(heaps)
if s == 0 {
    return 0, 0, false // a P-position: every move loses
}
for i, h := range heaps {
    if h^s < h { // h has a 1 in the leading digit of s
        return i, h ^ s, true
    }
}
panic("unreachable: some heap has the leading digit of s")
```

Testler, 12 taşı geçmeyen üç yığınlı bütün konumlar için teoremi oyun ağacının taranmasıyla karşılaştırır ve programın her hamlesinin Nim toplamını 0 bıraktığını kontrol eder.

## Gizli Nim olan oyunlar

Doğru yığınları bulduğumuzda birçok oyun Nim'e dönüşür. İşte bir örnek. Bir kare sırasında bazı madenî paralar vardır ve her karede en çok bir para bulunur. Bir hamlede bir para alınır ve başka bir paranın üstünden geçmeden, boş bir kareye, sola kaydırılır. Hamle yapamayan oyuncu kaybeder. Paraları sağdan başlayarak numaralandırın ve $g_i$, $i$ numaralı para ile solundaki para ya da sol uç arasındaki boş karelerin sayısı olsun. $i$ numaralı paranın $t$ kare hareket etmesi $g_i$ değerini $t$ azaltır ve $i \ge 2$ için $g_{i-1}$ değerini $t$ artırır. Yığınlar, tek sıradaki $g_1, g_3, g_5, \dots$ boşluklarıdır. Tek numaralı bir paranın hamlesi, bir yığında Nim hamlesidir. Çift numaralı $i$ paranın hamlesi tek $g_{i-1}$ boşluğunu artırır ve öbür oyuncu bu durumda $i - 1$ numaralı parayı aynı $t$ kare kadar oynatıp bütün tek boşlukları eski hâline getirebilir. Bu oyun, merdiven Nim oyununun bir biçimidir ve ayrıntıları @exr:cgt-staircase ister.

::: check chk:cgt-nim
1. $5 \oplus 6$, $12 \oplus 10$ ve $1 \oplus 2 \oplus 3$ değerlerini hesaplayın.
2. 3, 4 ve 5'lik yığınlarla Nim bir P-konumu mudur? Kazandıran bütün hamleleri bulun.
3. $a_i$ sayısı, $s$'nin baştaki rakamının basamağında 1 rakamına sahipse neden $a_i \oplus s < a_i$ olur?
4. Bütün $a$ ve $b$ için, $a$, $b$ ve $a \oplus b$ yığınlarıyla Nim oyununu ikinci oyuncunun kazandığını gösterin.
:::

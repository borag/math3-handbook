---
title: Sağ kalan farklar
source: content/C9-cryptography/03-symmetric-encryption/07-symc-differential.md
source_hash: "bf4aed54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biham ve Shamir 1990 civarında şifrelere saldırmanın yeni bir yolunu yayımladı [@bihamshamir1991]. Bu yol bir bloğa değil, aralarında sabit bir $x \oplus x' = a$ farkı olan iki bloğa bakar. $(x \oplus k) \oplus (x' \oplus k) = a$ olduğundan tur anahtarı farktan düşer. Demek ki saldırgan farkı, anahtar olmadan, şifre boyunca izleyebilir. Buna **diferansiyel kriptanaliz** (differential cryptanalysis) denir. Yolda yalnızca S-kutuları durur ve AES'in S-kutusunu buna karşı nasıl seçtiğini @sec:symc-aes kısmında gördük. Şimdi saldırının kendisine bakıyoruz.

::: definition def:symc-difference-table (Fark tablosu)
$S$, $\{0, 1\}^s$'nin bir permütasyonu olsun. Fark tablosunun elemanları şunlardır:
$$ D_S(a, b) = \#\{x \in \{0, 1\}^s : S(x \oplus a) \oplus S(x) = b\} \qquad (a, b \in \{0, 1\}^s) . $$ {#eq:symc-difference-table}
Düzgün dağılımlı bir $x$ için $a$ girdi farkı, $b$ çıktı farkını $D_S(a, b)/2^s$ olasılıkla verir.
:::

Her satırın toplamı $2^s$'dir ve $a = 0$ satırının sıfırdan farklı tek elemanı $D_S(0, 0) = 2^s$'dir. Bütün elemanlar çift sayıdır, çünkü $x$ ile $x \oplus a$ birlikte sayılır. S-kutuları arasındaki doğrusal bir dönüşüm, bir farkı sabit bir farka gönderir.

## Küçük bir şifre

Şifremizin blokları 16 bittir ve dört onaltılık basamakla yazılır. S-kutusu her basamağa etki eder:

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | a | b | c | d | e | f |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $S(x)$ | e | 4 | d | 1 | 2 | f | b | 8 | 3 | a | 6 | c | 5 | 9 | 0 | 7 |

Bu, DES'in birinci S-kutusunun birinci satırıdır. Bir tur, bir tur anahtarı ekler, dört basamağa $S$'yi uygular ve bitlerin yerlerini değiştirir. Basamakları ve bir basamağın bitlerini sağdan, 0'dan başlayarak numaralandırırız. O zaman $j$ numaralı basamağın $i$ numaralı biti, $i$ numaralı basamağın $j$ numaralı bitine gider. Dört tur vardır. Sonuncusunda bitlerin yeri değişmez ve o tur beşinci bir tur anahtarıyla biter. Beş tur anahtarı bağımsız ve düzgün dağılımlıdır, toplam 80 bittir.

Hangi farklar iyi geçer? Tablonun $a = \texttt{b}$ satırında $D_S(\texttt{b}, \texttt{2}) = 8$ elemanı vardır. Demek ki $\texttt{b}$ farkı $1/2$ olasılıkla $\texttt{2}$ olur. Başka iyi elemanlar, $3/8$ olasılıkla, $D_S(\texttt{a}, \texttt{8}) = 6$ ve $D_S(\texttt{2}, \texttt{5}) = 6$'dır. Böyle adımları birleştiririz.

Bir iz, her turdan önce bir farkın, her adımın olasılığı pozitif olacak biçimde seçilmesidir. Bir izde bir S-kutusunun girdi farkı 0 değilse o S-kutusu etkindir. Tur anahtarları düzgün dağılımlı ve bağımsızdır, bu yüzden bütün etkin S-kutularının girdileri düzgün dağılımlı ve bağımsızdır. Dolayısıyla çift, izi şu olasılıkla izler:
$$ p = \prod_{\text{etkin S-kutuları}} \frac{D_S(a, b)}{2^s} . $$ {#eq:symc-trail}

::: example ex:symc-trail (Üç tur boyunca en iyi iz)
$\texttt{b0b0}$ farkıyla başlayın (@fig:symc-trail). Tur 1'de iki S-kutusu etkindir. $\frac12 \cdot \frac12$ olasılıkla, onlardan sonraki fark $\texttt{2020}$'dir. 3 ve 1 numaralı basamakların 1 numaralı biti, 1 numaralı basamağın 3 ve 1 numaralı bitlerine taşınır, bu yüzden sonraki fark $\texttt{00a0}$'dır. Tur 2'de bir S-kutusu etkindir ve $\frac38$ olasılıkla $\texttt{0080}$ verir. Bit, $\texttt{2000}$'e taşınır. Tur 3'te bir S-kutusu $\frac38$ olasılıkla $\texttt{5000}$ verir ve bitler $\texttt{0808}$'e taşınır. Hepsi birlikte şunu verir:
$$ p = \frac12 \cdot \frac12 \cdot \frac38 \cdot \frac38 = \frac{9}{256} \approx 0.035 . $$
Programla bütün izler arasında yapılan bir arama, üç tur boyunca hiçbir izin daha büyük bir olasılığı olmadığını gösterir. Rastgele bir permütasyon için verilen bir çıktı farkının olasılığı $1/65\,535$'tir.
:::

::: figure fig:symc-trail {fig=c9-symc-trail width=0.95}
Küçük şifrenin üç turu boyunca en iyi iz. Etkin S-kutuları boyalıdır ve üzerlerinde olasılıkları yazar. Sağdaki sayılar her turdan önceki farklardır. Saldırı, tur 4'ün etkin iki S-kutusunun arkasındaki anahtar bitlerini tahmin eder.
:::

## Bir izden anahtara

İz, son S-kutularından önce biter. Saldırgan şifreli metinleri bilir ve son S-kutularının arkasında yalnızca son tur anahtarı vardır. Bu anahtarın doğru basamaklarını tahmin ederse, son S-kutularından geriye gidebilir ve orada $\texttt{0808}$ farkının olup olmadığını görebilir.

::: algorithm alg:symc-differential (Diferansiyel saldırı)
1. girdi: sonuncusu dışındaki bütün turlar boyunca, $a$ farkından $d$ farkına, olasılığı $p$ olan bir iz
2. düzgün dağılımlı $M$ tane $x$ bloğu seçin ve $x$'in $c$ ve $x \oplus a$'nın $c'$ şifreli metinlerini alın
3. $d$'nin 0 olduğu S-kutularında $c \oplus c'$ farkı 0 olmayan her çifti atın
4. son tur anahtarının etkin S-kutularındaki her $g$ tahmini için, $g$ ile geriye gitmenin $d$ farkını verdiği çiftleri sayın
5. sayısı en büyük olan tahmini döndürün
:::

Doğru tahmin, izi izleyen her çifti sayar, bu yüzden sayısı yaklaşık $pM$ ya da daha fazladır. Yanlış bir tahmin, az çok rastgele bir farka geri gider. Çiftlerin $M$ sayısı, $1/p$'nin küçük bir katı olmalıdır. Demek ki en iyi olasılığın çarpımsal tersi, saldırının seçilmiş açık metin cinsinden bedelidir.

```go file=examples/C9/symmetric/differential.go region=recover
// Count returns, for each guess g of the last round key inside mask, the
// number of pairs whose difference before the last S-boxes is d.
func Count(pairs [][2]uint16, d, mask uint16) map[uint16]int {
    count := make(map[uint16]int)
    for _, c := range pairs {
        if (c[0]^c[1])&^mask != 0 {
            continue // the pair cannot have followed the trail
        }
        for g := mask; ; g = (g - 1) & mask {
            u := Sub(Box4Inv, c[0]^g) ^ Sub(Box4Inv, c[1]^g)
            if u&mask == d {
                count[g]++
            }
            if g == 0 {
                break
            }
        }
    }
    return count
}
```

::: example ex:symc-last-key (Son tur anahtarının sekiz biti)
Farkı $\texttt{b0b0}$ olan 400 çift alırız ve izi izleyen $400 \cdot 9/256 \approx 14$ çift bekleriz. Etkin basamaklar 2 ve 0'dır, bu yüzden 256 tahmin vardır. $\texttt{5b2c}$ son tur anahtarı için program, doğru $\texttt{0b0c}$ tahmininde 10 çift, sıradaki $\texttt{0d0c}$ tahmininde 7 çift sayar. Rastgele anahtarlarla yapılan 200 çalıştırmanın hepsinde doğru tahmin birinciydi. 100 çiftle, 200 çalıştırmanın 128'inde birinciydi.

Başka izler son tur anahtarının diğer basamaklarına ulaşır. Bu anahtar bilinince saldırgan son turu kaldırır ve üç turlu bir şifreye saldırır. Demek ki anahtarın 80 biti küçük parçalar hâlinde düşer.
:::

Gerçek şifrelerin daha çok turu vardır ve her tur $p$'yi küçük bir sayıyla çarpar. DES'e karşı seçilmiş açık metinli saldırı yalnızca teoride bir başarıdır, çünkü muazzam sayıda çift gerektirir. Yeni bir şifre için tasarımcı, her izin olasılığının $2^{-n}$'nin çok altında olduğunu göstermelidir.

## AES neden direnir

@prop:symc-sbox gereğince AES'in etkin bir S-kutusunun olasılığı en çok $4/256 = 2^{-6}$'dır. Demek ki soru, kaç S-kutusunun etkin olması gerektiğidir. Burada MixColumns ve ShiftRows birlikte çalışır.

::: proposition prop:symc-active-boxes (AES'in dört turu)
AES'in dört turu boyunca, 0'dan farklı bir farkla başlayan her izin en az 25 etkin S-kutusu vardır.
:::

::: proof
Yalnızca sıfırdan farklı baytların deseni önemlidir. AddRoundKey farkı değiştirmez, SubBytes da onun desenini değiştirmez. $A_r$, $r$ numaralı turdan önceki desen, $B_r$ de $r$ numaralı turda ShiftRows'tan sonraki desen olsun. Sıfırdan farklı baytların sayısı için $\lvert A \rvert$, sıfır olmayan sütunların sayısı için $c(A)$ yazarız. ShiftRows $\lvert B_r \rvert = \lvert A_r \rvert$ verir. Etkin S-kutularının sayısı $\lvert A_1 \rvert + \lvert A_2 \rvert + \lvert A_3 \rvert + \lvert A_4 \rvert$'tür. MixColumns, $B_r$'nin her sütununu $A_{r+1}$'in aynı sütununa götürür ve tersinirdir, bu yüzden $c(B_r) = c(A_{r+1})$ olur.

Önce iki tur alın. @prop:symc-mixcolumns gereğince $B_r$'nin sıfır olmayan her sütunu ile onun $A_{r+1}$'deki görüntüsünde birlikte, sıfırdan farklı en az 5 bayt vardır. Sütunlar üzerinden toplam şunu verir:
$$ \lvert A_r \rvert + \lvert A_{r+1} \rvert \ge 5\, c(B_r) . $$ {#eq:symc-two-rounds}
$r = 1$ ve $r = 3$ için bu, etkin S-kutularının sayısının en az $5\,(c(B_1) + c(B_3)) = 5\,(c(A_2) + c(B_3))$ olduğunu gösterir. Geriye $c(A_2) + c(B_3) \ge 5$ olduğunu göstermek kalır.

$B_2$'de sıfır olmayan bir sütun alın; onun $B_2$'de sıfırdan farklı $u$ baytı, $A_3$'te sıfırdan farklı $v$ baytı olsun. O zaman $u + v \ge 5$ olur. ShiftRows bir sütunun dört baytını dört farklı sütuna taşır. Demek ki $B_2$'deki $u$ bayt $A_2$'nin $u$ farklı sütunundan gelir, bu yüzden $c(A_2) \ge u$ olur. $A_3$'teki $v$ bayt $B_3$'ün $v$ farklı sütununa gider, bu yüzden $c(B_3) \ge v$ olur. İkisi birlikte $c(A_2) + c(B_3) \ge 5$ verir.
:::

Demek ki dört tur boyunca bir izin olasılığı en çok $2^{-6 \cdot 25} = 2^{-150}$'dir. Yalnızca $2^{128}$ blok vardır, bu yüzden dört tur boyunca hiçbir iz bir işe yaramaz ve AES-128'in on turu vardır. Daemen ve Rijmen, AES'in parçalarını bu kısa ispat işleyecek biçimde seçti [@daemen2002]. @exr:symc-wide-trail bunu genelleştirir.

::: pitfall pit:symc-trail-proof (Sınırın ispatlamadığı şey)
Sınır bir izden söz eder. Saldırgan yalnızca ilk ve son farkı görür ve birçok izin uçları aynı olabilir. Onların olasılıkları toplanır. @eq:symc-trail formülü ayrıca bağımsız tur anahtarları kullanır, AES'in tur anahtarları ise bir anahtardan gelir. Demek ki önerme güçlü bir kanıttır, ama AES'in sözde rastgele bir permütasyon olduğunun ispatı değildir.
:::

::: check chk:symc-differential
1. Fark tablosunun $a = \texttt{f}$ satırını $x = \texttt{0}$ ve $x = \texttt{1}$ için hesaplayın: hangi iki $b$ değeri ortaya çıkar?
2. Saldırgan, @ex:symc-trail içindeki izi, birinci turu atılmış olarak, $\texttt{00a0}$'dan başlayarak kullanıyor. Olasılığı nedir?
3. $\lvert A_1 \rvert, \ldots, \lvert A_4 \rvert$ sayılarında, ispatın izin verdiği, 25 etkin S-kutulu bir desen bulun.
:::

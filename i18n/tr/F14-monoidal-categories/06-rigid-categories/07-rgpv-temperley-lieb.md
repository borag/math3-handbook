---
title: Düzlemsel ipler
source: content/F14-monoidal-categories/06-rigid-categories/07-rgpv-temperley-lieb.md
source_hash: "00d8259d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bükülmüş ipleri tutar ve kutuları unutursak geriye ne kalır? Kendisinin duali olan bir tek nesneyi ve onun iplerinin çaprazlaması ve kutusu olmayan bütün resimlerini alın. Kapalı bir ilmek bir $\delta$ skaleridir. Bu resimler kısa bir sunumu olan bir cebir oluşturur ve uygun bir $\delta$ için ip örgülerini içerir.

## Bileşkesi alınabilen eşlemeler

::: definition def:rgpv-temperley-lieb (Temperley-Lieb kategorisi)
$K$ bir cisim ve $\delta \in K$ olsun. $m$'den $n$'ye bir *düzlemsel eşleme*nin bir dikdörtgenin üst kenarında $m$ noktası, alt kenarında $n$ noktası vardır. Dikdörtgenin içindeki ayrık eğriler noktaları ikişer ikişer birleştirir. Böyle iki resim aynı ikilileri birleştiriyorsa aynı eşlemedir.

$\mathsf{TL}(\delta)$ **Temperley-Lieb kategorisi**nde (Temperley-Lieb category) nesneler $0, 1, 2, \dots$ sayılarıdır ve $\operatorname{Hom}(m, n)$, $m$'den $n$'ye düzlemsel eşlemeleri taban olarak alan vektör uzayıdır. $b \circ a$ için $a$'yı $b$'nin üstüne koyar ve ipleri birleştiririz. $c$ tane kapalı çember ortaya çıkarsa onları kaldırır ve $\delta^c$ ile çarparız. Tensör çarpımı, resimler yan yana olmak üzere, $m \otimes n = m + n$'dir. *Temperley-Lieb cebiri* $\mathrm{TL}_n(\delta) = \operatorname{End}(n)$'dir.
:::

Bileşke birleşmelidir, çünkü her iki parantezleme de aynı çemberlerle, üç resmin aynı yığınıdır. Demek ki $\mathsf{TL}(\delta)$, $\operatorname{End}(0) = K$ olan katı bir doğrusal monoidal kategoridir. $1$ sayısı kendisinin sol dualidir; $\operatorname{ev}$ ve $\operatorname{coev}$ iki dönüştür. @prop:rgpv-mates içindeki madde 3 gereğince her sayı, iç içe dönüşlerle, kendisinin dualidir. Bir eşlemenin eşi, yarım dönüşle döndürülmüş eşlemedir. İki yarım dönüşten sonra $f^{**} = f$ olur, dolayısıyla birim morfizmalar bir pivotal yapıdır. Bir eşlemenin her iki izi için her üst noktayı aynı numaralı alt noktayla birleştiririz. Demek ki her ikisinin de çemberleri aynıdır ve $\mathsf{TL}(\delta)$, $\dim n = \delta^n$ olan bir küresel kategoridir.

$1 \leq i \leq n - 1$ için $e_i$, üst $i$ ve $i + 1$ noktalarını birleştiren, alt $i$ ve $i + 1$ noktalarını birleştiren ve öbür her noktayı dümdüz aşağı gönderen eşleme olsun. $a b = a \circ b$ çarpımında $b$'nin resmi üsttedir.

::: example ex:rgpv-tl-products (İki çarpım)
$\mathrm{TL}_4(\delta)$ içinde $e_1 e_2 e_1$'de $e_1$'in üst yayından alt yayına giden ip bir zikzaktır. Onu çekip düzleştirir ve $e_1 e_2 e_1 = e_1$ elde ederiz. $e_1 e_3$'te yaylar farklı yerlerdedir, dolayısıyla üstte iki ve altta iki yay ile $e_1 e_3 = e_3 e_1$ olur. $e_1 e_1$'de bir çarpanın alt yayı ile öbürünün üst yayı bir çember oluşturur, dolayısıyla $e_1^2 = \delta e_1$ olur. @fig:rgpv-matchings, $4$'ten $4$'e bütün eşlemeleri gösterir.
:::

::: figure fig:rgpv-matchings {fig=f14-rgpv-matchings width=0.95}
$4$'ten $4$'e $14$ düzlemsel eşleme; her biri, @thm:rgpv-temperley-lieb ispatındaki normal sözcüğüyle. Parantezler, birden çok bloğu olan bir sözcüğün bloklarını gösterir. Son harf resimde en yukarıda olandır.
:::

## Üreteçler ve bağıntılar

Örnekteki üç kural bütün bağıntıları verir mi?

::: theorem thm:rgpv-temperley-lieb (Temperley-Lieb cebirinin sunumu)
$n \geq 1$ olsun ve $A_n$, üreteçleri $e_1, \dots, e_{n-1}$ ve bağıntıları aşağıdakiler olan $K$-cebiri olsun:
$$ e_i^2 = \delta e_i , \qquad e_i e_j e_i = e_i \ \text{ eğer } \lvert i - j \rvert = 1 , \qquad e_i e_j = e_j e_i \ \text{ eğer } \lvert i - j \rvert \geq 2 . $$ {#eq:rgpv-tl-relations}
O zaman $e_i \mapsto e_i$ olan $A_n \to \mathrm{TL}_n(\delta)$ bir izomorfizmadır. Her iki cebirin boyutu $C_n$ Catalan sayısıdır.
:::

::: proof
Plan şudur: eşlemeleri sayarız, dönüşümün örten olduğunu gösteririz ve $C_n$ tane sözcüğün $A_n$'yi gerdiğini gösteririz. Bağıntılar @ex:rgpv-tl-products içindeki gibi $\mathrm{TL}_n(\delta)$'da geçerlidir, dolayısıyla böyle bir dönüşüm vardır.

*Eşlemelerin sayısı.* Dikdörtgenin çevresini dolaşın. $n$'den $n$'ye bir düzlemsel eşleme, bir çember üzerindeki $2n$ noktayı ayrık eğrilerle birleştirmenin bir yoludur. $m_n$ bunların sayısı olsun; $m_0 = 1$'dir. Birinci nokta bir $k$ için $2k + 2$ noktasıyla birleşir, çünkü aralarındaki noktalar ikişer ikişer birleşir. Bu eğrinin bir yanında $k$ ikili, öbür yanında $n - 1 - k$ ikili vardır. Demek ki $m_n = \sum_{k=0}^{n-1} m_k m_{n-1-k}$ ve @eq:gf-catalan-rule gereğince $m_n = C_n$ olur.

*Dönüşüm örtendir.* $n$'den $n$'ye her $d$ eşlemesinin $e_i$'lerin bir çarpımı olduğunu $n$ üzerinde tümevarımla gösteririz. Hiçbir iki üst nokta birleşmiyorsa bütün ipler aşağı gider. Kesişmezler, dolayısıyla $d = 1$ olur. Değilse, aralarındaki uzaklık en küçük olan birleşmiş iki üst nokta alın. Aralarındaki noktalar kendi aralarında birleşir, dolayısıyla böyle nokta yoktur ve iki nokta $j$ ve $j + 1$'dir. Şöyle alın:
$$ b_j = e_{n-1} e_{n-2} \cdots e_j . $$
Bu eşleme üst $j$, $j + 1$ noktalarını ve alt $n - 1$, $n$ noktalarını birleştirir. Öbür üst noktalar alt $1, \dots, n - 2$ noktalarına gider ve sıralarını korur.

$d$'den $j$ ve $j + 1$'in yayını kaldırın ve alt $n$ noktasındaki ipi sağ yanda yukarı bükün. Bu, $n - 1$'den $n - 1$'e, son üst noktası eski alt $n$ noktası olan bir $d_0$ eşlemesi verir. O zaman $d = (d_0 \otimes 1) \circ b_j$ olur, çünkü $b_j$'nin alt yayı bu ipi yeniden aşağı büker. Hiçbir çember ortaya çıkmaz. Tümevarım gereğince $d_0$, $e_1, \dots, e_{n-2}$'nin bir çarpımıdır.

*$A_n$ içinde sözcükler.* $A'$, $A_n$'nin $1, e_1, \dots, e_{n-2}$ ile üretilen alt cebiri, $b_j \in A_n$ de yukarıdaki sözcük olsun. İddiamız, $S = A' + \sum_{j=1}^{n-1} A' b_j$'nin $A_n$'nin tamamı olduğudur. $1 \in S$ olduğundan her $i$ için $S e_i \subseteq S$ olması yeter. $A' e_i$ için bu doğrudur, çünkü $e_{n-1} = b_{n-1}$'dir. $b_j e_i$ için bağıntılar şunu verir:
$$ b_j e_i = \begin{cases} e_i \, b_j & i \leq j - 2 , \\ b_{j-1} & i = j - 1 , \\ \delta \, b_j & i = j , \\ b_{j+1} & i = j + 1 , \\ (e_{i-2} \cdots e_j) \, b_i & i \geq j + 2 . \end{cases} $$
Son satırda $e_i$, $e_{i-1}$'e kadar sola gider ve $e_i e_{i-1} e_i = e_i$ olur. Sonra $e_{i-2}, \dots, e_j$ harfleri $b_i$'nin bütün harfleriyle değişmelidir. Her satırda $b$'den önceki harfler $A'$ içindedir.

*Normal sözcükler.* Bir *blok*, $j \leq i$ olmak üzere, her indisi bir öncekinden bir küçük olan bir $e_i e_{i-1} \cdots e_j$ sözcüğüdür. Bir *normal sözcük*, blokların, $i_1 < i_2 < \dots < i_r$ ve $j_1 < j_2 < \dots < j_r$ olan bir
$$ (e_{i_1} e_{i_1 - 1} \cdots e_{j_1}) (e_{i_2} e_{i_2 - 1} \cdots e_{j_2}) \cdots (e_{i_r} e_{i_r - 1} \cdots e_{j_r}) $$ {#eq:rgpv-normal}
çarpımıdır. Boş sözcük normaldir. Normal sözcüklerin $A_n$'yi gerdiğini $n$ üzerinde tümevarımla gösteririz. Tümevarım gereğince $e_1, \dots, e_{n-2}$'deki normal sözcükler $A'$'yü gerer. $A' b_j$'nin normal sözcüklerin gergisinde olduğunu $j$ üzerinde aşağı doğru tümevarımla gösteririz. $v$, $A'$ içinde son harfi $e_q$ olan bir normal sözcük olsun. $v$ boşsa ya da $q < j$ ise $v b_j$ normaldir. Bu, $j = n - 1$ durumunu içerir. $q \geq j$ ise
$$ e_q b_j = (e_{n-1} \cdots e_{q+2}) (e_q e_{q+1} e_q) (e_{q-1} \cdots e_j) = (e_q \cdots e_j) (e_{n-1} \cdots e_{q+2}) . $$
olur. Demek ki $v b_j$, $A' b_{q+2}$'nin, $q = n - 2$ ise $A'$'nün içindedir. $q + 2 > j$ olduğundan her ikisi de gergidedir.

*Sayım.* @eq:rgpv-normal sözcüğünü, $U$ yukarı ve $D$ aşağı adım olmak üzere, şu yola gönderin:
$$ U^{i_1} D^{j_1} \, U^{i_2 - i_1} D^{j_2 - j_1} \cdots U^{n - i_r} D^{n - j_r} $$
$k$ numaralı bloktan sonra yüksekliği $i_k - j_k \geq 0$'dır, dolayısıyla $2n$ adımlı bir Dyck yoludur. Tepelerinin yerleri $i_k$ ve $j_k$ sayılarını geri verir ve her Dyck yolu bu biçimdedir. @prop:gf-dyck-count gereğince bunlardan $C_n$ tane vardır. Demek ki $\dim A_n \leq C_n$ olur. Boyutu $C_n$ olan $\mathrm{TL}_n(\delta)$'ya giden örten dönüşüm bir izomorfizmadır ve normal sözcükler bir tabandır.
:::

$n = 1, \dots, 5$ için boyutlar $1, 2, 5, 14, 42$'dir. $n = 3$ için normal sözcükler $1$, $e_1$, $e_2$, $e_1 e_2$ ve $e_2 e_1$'dir. Bunlar $UUUDDD$, $UDUUDD$, $UUDDUD$, $UDUDUD$ ve $UUDUDD$ yollarıdır.

## Eşlemelerden çaprazlamalar

İki ipin bir çaprazlaması düzlemsel değildir. Düzlemsel eşlemelerin bir toplamı onun rolünü oynayabilir mi? İki ip için yalnızca $1$ ve $e_1$ vardır, dolayısıyla $A + A^{-1} e_i$'yi deneriz (@fig:rgpv-bracket).

::: figure fig:rgpv-bracket {fig=f14-rgpv-bracket width=0.8}
$2$'den $2$'ye iki düzlemsel eşlemenin bir toplamı olarak bir çaprazlama. Birincinin çarpanı $A$, ikincinin çarpanı $A^{-1}$'dir.
:::

::: proposition prop:rgpv-bracket (Eşlemelerden ip örgüleri)
$A \in K^\times$ ve $n \geq 2$ olsun ve $\mathrm{TL}_n(\delta)$ içinde $s_i = A + A^{-1} e_i$ olsun.

1. $\delta = -A^2 - A^{-2}$ ise $s_i$, $s_i^{-1} = A^{-1} + A e_i$ ile tersinirdir ve $s_i$'ler @eq:brcr-braid-relations örgü bağıntılarını sağlar. Demek ki $B_n$'den $\mathrm{TL}_n(\delta)$'nın tersinir elemanlarının grubuna bir homomorfizma verirler.
2. $n \geq 3$ ve $s_1 s_2 s_1 = s_2 s_1 s_2$ ise $\delta = -A^2 - A^{-2}$ olur.
:::

::: proof
$(A + A^{-1} e_i)(A^{-1} + A e_i) = 1 + (A^2 + A^{-2} + \delta) \, e_i$ olur ve iki çarpan değişmelidir. Madde 1'deki $\delta$ için bu $1$'dir. $\lvert i - j \rvert \geq 2$ ise $e_i$ ve $e_j$ değişmelidir, dolayısıyla $s_i$ ve $s_j$ de öyledir. @eq:rgpv-tl-relations gereğince
$$ s_1 s_2 s_1 = A^3 + A (2 e_1 + e_2) + A^{-1} (e_1 e_2 + e_2 e_1 + \delta e_1) + A^{-3} e_1 . $$
olur. Öbür çarpım için $1$ ile $2$'nin yerlerini değiştiririz. Fark şudur:
$$ s_1 s_2 s_1 - s_2 s_1 s_2 = A^{-1} (A^2 + A^{-2} + \delta) (e_1 - e_2) . $$ {#eq:rgpv-braid-defect}
Aynı hesap $i$ ve $i + 1$ için de geçerlidir. Demek ki madde 1 elde edilir. Madde 2 için, $e_1$ ve $e_2$ farklı taban elemanlarıdır, dolayısıyla $A^2 + A^{-2} + \delta$ çarpanı $0$'dır.
:::

::: example ex:rgpv-tl-two (İki ip)
$\mathrm{TL}_2(\delta)$ içinde $\delta = -A^2 - A^{-2}$ olsun. O zaman
$$ s_1^2 = A^2 + (2 + A^{-2} \delta) \, e_1 = A^2 + (1 - A^{-4}) \, e_1 . $$
olur. Bu yalnızca $A^4 = 1$ için $1$'in bir katıdır. Demek ki öbür $A$'lar için iki ip üzerindeki tam burgu bir skaler değildir. $A = 1.3$ ve $\delta = 2$ için @eq:rgpv-braid-defect içindeki çarpan $0$ değildir ve örgü bağıntısı sağlanmaz.
:::

Bir program bir eşlemeyi, her noktanın birleştiği noktayı veren bir liste olarak saklar. $b$ üstte olmak üzere $a$ ve $b$'nin çarpımı için $b$'nin alt noktalarını $a$'nın üst noktalarına yapıştırır. Bu iç fonksiyon bir ipi bir dış noktadan öbür ucuna kadar izler. Rastladığı orta noktaları işaretler.

```go file=examples/F14/matchings/matchings.go region=mul
// follow starts at an outer point and returns the other end of its strand.
follow := func(p int, above bool) int {
    for {
        if above {
            if p = b.Pair[p]; p < b.Up {
                return p
            }
            p -= b.Up // now a middle point
        } else {
            if p = a.Pair[p]; p >= mid {
                return b.Up + p - mid
            }
        }
        seen[p] = true
        if above = !above; above {
            p += b.Up
        }
    }
}
```

Her çember yalnızca işaretsiz orta noktaları kullanır, dolayısıyla program çemberleri bu noktalardan bulur.

::: check chk:rgpv-temperley-lieb
1. $\mathrm{TL}_4(\delta)$ içinde $e_2 e_1 e_3 e_2 e_2$'yi hesaplayın. $e_2 e_1 e_3 e_2$ bir normal sözcük müdür ve blokları nelerdir?
2. $1$'den $5$'e kaç düzlemsel eşleme vardır?
3. $\mathrm{TL}_2(\delta)$ içinde $e_1$'in izi nedir?
:::

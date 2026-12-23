---
title: "Parite denetim matrisleri"
source: content/D5-coding-theory/02-linear-codes/03-lcod-parity.md
source_hash: "1a468242"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alıcı sorar: bu kelime bir kod kelimesi midir? A1'in Hamming kodu bunu üç denklemle yanıtlar.

::: definition def:lcod-parity-check (Parite denetim matrisi)
$k < n$ olan bir $[n, k]_q$ kodu $C$'nin bir **parite denetim matrisi** (parity check matrix), $\mathbb{F}_q$ üzerinde, rankı $n - k$ olan ve şunu sağlayan $(n - k) \times n$ boyutlu bir $H$ matrisidir:
$$ C = \{ x \in \mathbb{F}_q^n : H x^{\mathsf T} = 0 \} . $$ {#eq:lcod-check}
:::

::: lean def:lcod-parity-check
:::

$H$'nin her satırı, bütün kod kelimelerinin sağladığı bir doğrusal denklem, bir parite denetimidir. $H$, $\mathbb{F}_q$ üzerinde rankı $r$ olan bir $r \times n$ matris olsun. Onun [[null-space|sıfır uzayı]], her cisim üzerinde geçerli olan @thm:null-space-subspace teoreminin ispatı gereğince, bir alt uzaydır. $x \mapsto H x^{\mathsf T}$ dönüşümünün görüntüsü $\mathbb{F}_q^r$'dir, dolayısıyla @thm:rank-nullity-maps gereğince sıfır uzayının boyutu $k = n - r$'dir. Demek ki böyle her $H$, bir $[n, n - r]_q$ kodunun parite denetim matrisidir. Her kodun böyle bir matrisi olduğunu hâlâ göstermemiz gerekir.

## Üreteç matrisinden denetim matrisine

::: proposition prop:lcod-parity-from-generator (Sistematik biçimden denetim matrisi)
$C$, $1 \le k < n$ olan ve üreteç matrisi $G = [\, I_k \mid A \,]$ olan bir $[n, k]_q$ kodu olsun. O zaman
$$ H = [\, -A^{\mathsf T} \mid I_{n-k} \,] $$ {#eq:lcod-check-systematic}
$C$'nin bir parite denetim matrisidir. $k < n$ olan her $[n, k]_q$ kodunun bir parite denetim matrisi vardır.
:::

::: proof
$H$'nin son $n - k$ sütunu bir birim matris oluşturur, dolayısıyla $H$'nin rankı $n - k$'dir. Yukarıdaki sayım gereğince onun $N$ sıfır uzayının boyutu $k$'dir. Sonra $H G^{\mathsf T} = -A^{\mathsf T} I_k + I_{n-k} A^{\mathsf T} = 0$'dır, dolayısıyla $G$'nin her satırı $N$'dedir ve $C \subseteq N$ olur. İki uzayın da boyutu $k$'dir, dolayısıyla $C = N$.

$k \ge 1$ olan genel bir kod için, $[\, I_k \mid A \,]$ biçimine ulaşmak üzere konumlara bir permütasyon uygulayın (@thm:lcod-systematic), $H$'yi yukarıdaki gibi alın ve $H$'nin sütunlarına ters permütasyonu uygulayın. $k = 0$ için $H = I_n$ alın.
:::

::: lean prop:lcod-parity-from-generator
:::

::: example ex:lcod-check-examples (Üç denetim matrisi)
1. @ex:lcod-systematic örneğinde $A$ matrisinin satırları 101, 110, 111 ve 011'dir. $\mathbb{F}_2$'de işaretin etkisi yoktur, dolayısıyla $H = [\, A^{\mathsf T} \mid I_3 \,]$'ün sütunları bu dört kelime ile 100, 010 ve 001'dir: $\mathbb{F}_2^3$'ün sıfırdan farklı yedi vektörü, @eq:hamming-matrix içindekinden başka bir sırayla.
2. Uzunluğu $n$ olan çift ağırlık kodunun, tek satırlı $[\, 1 \ 1 \cdots 1 \,]$ denetim matrisi vardır.
3. @ex:lcod-first örneğindeki tetrakod için $G = \begin{bmatrix} 1 & 0 & 1 & 1 \\ 0 & 1 & 1 & 2 \end{bmatrix}$'dir. Burada işaret önemlidir: $\mathbb{F}_3$'te $-1 = 2$ ve $-2 = 1$'dir, dolayısıyla
$$ H = \begin{bmatrix} 2 & 2 & 1 & 0 \\ 2 & 1 & 0 & 1 \end{bmatrix} . $$ {#eq:lcod-tetracode-check}
:::

$B$, boyutu $n - k$ olan tersinir bir kare matris ise $BH$'nin sıfır uzayı aynıdır, dolayısıyla o da bir denetim matrisidir.

::: pitfall pit:lcod-sign (Eksi işareti)
İkili kodlar üzerine birçok metin $[\, A^{\mathsf T} \mid I \,]$ yazar. $q$, 2'nin bir kuvveti olduğunda bu doğrudur, çünkü o zaman $\mathbb{F}_q$'da $-1 = 1$'dir. $q$ tek sayı olduğunda, $A \ne 0$ olur olmaz bu yanlıştır. Tetrakod için bu biçimin ilk satırı $(1, 1, 1, 0)$'dır ve $(1, 0, 1, 1)$ kod kelimesi $1 + 1 = 2 \ne 0$ verir.
:::

## Sütunlardan en küçük uzaklık

$H$'nin sütunlarına $h_1, \dots, h_n$ deyin. O zaman
$$ H x^{\mathsf T} = x_1 h_1 + x_2 h_2 + \dots + x_n h_n , $$ {#eq:lcod-column-combination}
dolayısıyla bir kod kelimesi sütunlar arasında bir doğrusal bağıntıdır ve ağırlığı, bağıntının kullandığı sütunların sayısıdır.

::: theorem thm:lcod-columns (En küçük uzaklık ve bağımlı sütunlar)
$C \ne \{0\}$, parite denetim matrisi $H$ olan bir doğrusal kod olsun. $C$'nin en küçük uzaklığı, $H$'nin doğrusal bağımlı $d$ sütunu bulunacak biçimdeki en küçük $d$ sayısıdır.
:::

::: proof
Burada farklı konumlardaki sütunlar, vektör olarak eşit olsalar bile, farklı sayılır. $w$, sıfırdan farklı bir kod kelimesinin en küçük ağırlığı olsun; bu, @thm:lcod-min-weight gereğince en küçük uzaklıktır. $\delta$ ise bağımlı sütunların en küçük sayısı olsun.

$c$, ağırlığı $w$ olan bir kod kelimesi olsun. @eq:lcod-column-combination gereğince $\sum_{c_j \ne 0} c_j h_j = 0$ olur ve bütün katsayılar sıfırdan farklıdır. Demek ki $c_j \ne 0$ olan konumlardaki $w$ sütun doğrusal bağımlıdır ve $\delta \le w$ olur.

Tersine, $\lvert J \rvert = \delta$ olan bir $J$ kümesinin konumlarındaki sütunlar bağımlı olsun. O zaman $j \in J$ için, en az biri sıfırdan farklı olan ve $\sum_{j \in J} x_j h_j = 0$ eşitliğini sağlayan $x_j$'ler vardır. $j \notin J$ için $x_j = 0$ yazın. $x$ kelimesi, ağırlığı en çok $\delta$ olan sıfırdan farklı bir kod kelimesidir, dolayısıyla $w \le \delta$.
:::

::: lean thm:lcod-columns
:::

Ancak ve ancak $H$'nin hiçbir sütunu sıfır değilse $d \ge 2$ olur. Ancak ve ancak, buna ek olarak, hiçbir sütun başka bir sütunun katı değilse $d \ge 3$ olur. $q = 2$ için bu, sütunların sıfırdan ve birbirinden farklı olduğunu söyler.

::: example ex:lcod-hamming-columns (Hamming matrisini yeniden okumak)
@eq:hamming-matrix matrisinde $j$. sütun, $j$ sayısının ikilik tabanda yazılışıdır. Yedi sütun sıfırdan ve birbirinden farklıdır, dolayısıyla $d \ge 3$. 1, 2 ve 3. sütunların toplamı sıfırdır, dolayısıyla $d = 3$'tür ve bu bağıntı $1110000$ kod kelimesidir (@fig:lcod-columns). Aynı biçimde, sütunları $\mathbb{F}_2^6$'nın sıfırdan farklı 63 vektörü olan matris, $2^{57}$ kod kelimeli bir $[63, 57, 3]$ kodu verir.
:::

::: figure fig:lcod-columns {fig=d5-lcod-columns width=0.85}
Hamming kodunun @eq:hamming-matrix denetim matrisinin sütunları. 1, 2 ve 3. sütunların toplamı sıfırdır ve bu bağıntı $c = 1110000$ kod kelimesidir.
:::

::: check chk:lcod-parity
1. $\mathbb{F}_2$ üzerinde uzunluğu 4 olan tekrar kodunun bir parite denetim matrisini verin.
2. Bir ikili denetim matrisinin sütunları, yukarıdan aşağıya okunduğunda, $100$, $010$, $001$, $110$ ve $011$'dir. $n$, $k$ ve $d$'yi bulun.
3. $H$'nin hangi değişikliği $C$'nin konumlarının bir permütasyonuna, hangisi parite denetimlerinin yeni bir seçimine karşılık gelir?
:::

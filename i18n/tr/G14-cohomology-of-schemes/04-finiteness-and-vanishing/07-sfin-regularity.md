---
title: "Düzenlilik"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/07-sfin-regularity.md
source_hash: "3758fdfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir köşegen boyunca okumak

Kısım 4.1, boşlukların nerede sona erdiğini sordu. @thm:sfin-serre bir $m_0$ verir ve ispatı iyi bir değer vermez. Rasyonel kuartiğin $\mathcal{I}$ ideal demetine bakalım. $0 \to \mathcal{I}(m) \to \mathcal{O}(m) \to \mathcal{O}_C(m) \to 0$ dizisinden ve $\mathcal{O}_C(m) \cong \mathcal{O}_{\mathbb{P}^1}(4m)$ izomorfizmasından şunu elde ederiz:
$$ h^2(\mathcal{I}(m)) = h^1(\mathbb{P}^1, \mathcal{O}(4m)) , \qquad h^3(\mathcal{I}(m)) = h^3(\mathbb{P}^3, \mathcal{O}(m)) . $$
$d = 4$ için @eq:sfin-gaps ile bu, @fig:sfin-regularity içindeki tabloyu verir. Sıfırdan farklı son sayı $i = 3$ satırında $-4$ sütununda, $i = 2$ satırında $-1$ sütununda ve $i = 1$ satırında $1$ sütunundadır. $i + (\text{burgu}) = 3$ olan köşegen doğru yalnızca sıfırlarla karşılaşır ve sağında da yalnızca sıfırlar vardır.

::: figure fig:sfin-regularity {fig=g14-sfin-regularity width=0.95}
Rasyonel kuartik için $h^i(\mathcal{I}(\text{burgu}))$ sayıları; $0$ yerine nokta konmuştur. $m$ köşegeni $(i, m - i)$ yerlerinden oluşur. $m = 2$ köşegeni $1$ sayısıyla karşılaşır, $m = 3$ köşegeni yalnızca sıfırlarla karşılaşır.
:::

::: definition def:sfin-regularity (Bir koherent demetin düzenliliği) {lean="none: the definition uses the cohomology of coherent sheaves on projective space, which this library has not stated yet"}
$k$ bir cisim, $n \geq 0$ ve $\mathcal{F}$, $\mathbb{P}^n_k$ üzerinde bir koherent demet olsun. $m \in \mathbb{Z}$ için $\mathcal{F}$ demeti, şu koşulu sağlıyorsa *$m$-düzenlidir*:
$$ H^i(\mathbb{P}^n_k, \mathcal{F}(m - i)) = 0 \quad \text{bütün değerler için: } i > 0 . $$ {#eq:sfin-regular}
Bu $\operatorname{reg}\mathcal{F}$ **Castelnuovo-Mumford düzenliliği** (Castelnuovo-Mumford regularity), $\mathcal{F}$'nin $m$-düzenli olduğu en küçük $m$'dir. $\mathcal{F}$ bütün $m$'ler için $m$-düzenli ise $-\infty$'dur.
:::

Yalnızca $i = 1, \dots, n$ önemlidir. @thm:sfin-serre gereğince $\mathcal{F}$ bütün büyük $m$'ler için $m$-düzenlidir. Sıfır demeti için ve desteği sonlu olan her demet için, $i > 0$ olan bütün $H^i$ grupları $0$'dır. Demek ki bu demetlerin düzenliliği $-\infty$'dur. Sonraki teoremin 1. maddesi gereğince, $\mathcal{F}$'nin $m$-düzenli olduğu bütün $m$'lerin kümesinde boşluk yoktur: $m$ ile birlikte ondan büyük bütün sayıları içerir.

## Mumford'un teoremi

Sıfırlardan oluşan tek bir köşegen, sağındaki bölgenin tamamında sıfırları zorunlu kılar. $H^0$'ı da denetler.

::: theorem thm:sfin-mumford (Düzenliliğin sonuçları) {lean="none: the statement uses the cohomology of coherent sheaves on projective space, which this library has not stated yet"}
$k$ bir cisim, $n \geq 0$ ve $\mathcal{F}$, $\mathbb{P}^n_k$ üzerinde $m$-düzenli bir koherent demet olsun. $n \geq 1$ için $S_1 = H^0(\mathbb{P}^n_k, \mathcal{O}(1))$, $n = 0$ için $S_1 = kx_0$ olsun. Her $q \geq m$ için:

1. $\mathcal{F}$, $q$-düzenlidir. Demek ki bütün $i > 0$ ve $r \geq m - i$ için $H^i(\mathbb{P}^n_k, \mathcal{F}(r)) = 0$'dır.
2. $S_1 \otimes_k H^0(\mathbb{P}^n_k, \mathcal{F}(q)) \to H^0(\mathbb{P}^n_k, \mathcal{F}(q + 1))$ çarpma dönüşümü örtendir.
3. $\mathcal{F}(q)$, global kesitleriyle üretilir.
:::

::: proof
$n = 0$ ise $\mathcal{F}$, yüksek kohomolojisi olmayan sonlu boyutlu bir vektör uzayıdır ve $x_0$, $\mathcal{F}(q)$'dan $\mathcal{F}(q + 1)$'e bir izomorfizmadır. Bütün iddialar geçerlidir. $n \geq 1$ olsun.

*Koszul kompleksinde bir adım.* $V = S_1$, boyutu $n + 1$ olan vektör uzayı olsun. @lem:cpsp-koszul gereğince, $\Omega^0 = \mathcal{O}$ ve $\Omega^{n+1} = 0$ olan $\Omega^p$ yerel serbest demetleri ve şu tam diziler vardır:
$$ 0 \to \Omega^p \to \Lambda^pV \otimes_k \mathcal{O}(-p) \to \Omega^{p-1} \to 0 \qquad (1 \leq p \leq n + 1) . $$
$p = 1$ için ikinci dönüşüm $V \otimes \mathcal{O}(-1) \to \mathcal{O}$ çarpmasıdır. $\Omega^{p-1}$ düz olduğundan, $\mathcal{F}(r + 1)$ ile tensör çarpımı bunları tam bırakır. $\mathcal{Z}_p = \Omega^p \otimes \mathcal{F}(r + 1)$ koyar ve şunu elde ederiz:
$$ 0 \to \mathcal{Z}_p \to \Lambda^pV \otimes_k \mathcal{F}(r + 1 - p) \to \mathcal{Z}_{p-1} \to 0 , \qquad \mathcal{Z}_0 = \mathcal{F}(r + 1) , \quad \mathcal{Z}_{n+1} = 0 . $$ {#eq:sfin-koszul-steps}
Şunu iddia ediyoruz: $i \geq 0$ ve $r \in \mathbb{Z}$ için,
$$ \text{eğer } H^{i+j}(\mathcal{F}(r - j)) = 0 \text{ ise, şunların hepsi için: } j \geq 1 , \text{ o zaman } V \otimes_k H^i(\mathcal{F}(r)) \to H^i(\mathcal{F}(r + 1)) \text{ örtendir.} $$ {#eq:sfin-koszul-chase}
$p = 1$ için olan dizi gereğince $H^{i+1}(\mathcal{Z}_1) = 0$ olması yeter. $j = n + 1, n, \dots, 1$ için, bu sırayla, $H^{i+j}(\mathcal{Z}_j) = 0$ olduğunu gösteririz. $j = n + 1$ için demet $0$'dır. $p = j + 1$ için olan dizi şu tam parçayı verir:
$$ \Lambda^{j+1}V \otimes_k H^{i+j}(\mathcal{F}(r - j)) \to H^{i+j}(\mathcal{Z}_j) \to H^{i+j+1}(\mathcal{Z}_{j+1}) . $$
Soldaki grup varsayım gereğince $0$'dır, sağdaki grup ise bir önceki adım gereğince $0$'dır. Bu, iddiayı ispatlar.

*Madde 1 ve 2.* $\mathcal{F}$, $m$-düzenli olsun. @eq:sfin-koszul-chase önermesinde $i = 0$ ve $r = m$ alın. Varsayım, $j \geq 1$ için $H^j(\mathcal{F}(m - j)) = 0$'dır ve bu geçerlidir. Demek ki 2. madde $q = m$ için geçerlidir. Şimdi $i \geq 1$ ve $r = m - i$ alın. Varsayım $H^{i+j}(\mathcal{F}(m - i - j)) = 0$'dır ve bu yine geçerlidir. Demek ki $V \otimes_k H^i(\mathcal{F}(m - i)) \to H^i(\mathcal{F}(m + 1 - i))$ örtendir. Sol taraf $0$'dır, dolayısıyla sağ taraf $0$'dır. Bu, bütün $i \geq 1$ için geçerlidir, dolayısıyla $\mathcal{F}$, $(m + 1)$-düzenlidir. Tümevarımla 1. ve 2. maddeler bütün $q \geq m$ için geçerlidir.

*Madde 3.* @thm:qcoh-serre gereğince bir $r \geq 0$ için $\mathcal{F}(q + r)$ global üreteçlidir. 2\. madde gereğince $H^0(\mathcal{F}(q + r))$ grubunu, derecesi $r$ olan bir $G$ formu ve $s \in H^0(\mathcal{F}(q))$ ile $Gs$ çarpımları gerer. $x_j \neq 0$ parçası üzerinde $Gs = (G/x_j^r) \cdot x_j^rs$'dir. Demek ki orada $x_j^rs$ kesitleri $\mathcal{F}(q + r)$'yi, $s$ kesitleri ise $\mathcal{F}(q)$'yu üretir.
:::

Birçok kitap bunu genel bir hiperdüzlemle ve $n$ üzerinden tümevarımla ispatlar. Böyle bir hiperdüzlem sonsuz bir cisim gerektirir. Koszul kompleksi her cisim üzerinde yürür.

Kuartik için doğru sayı $3$'tür. İdeal demeti $3$-düzenlidir ve @eq:sfin-gap gereğince ve `examples/G14/regularity` programına göre $h^0(\mathcal{I}(2)) = 1$, $h^0(\mathcal{I}(3)) = 7$ ve $h^0(\mathcal{I}(4)) = 18$'dir. Kuadriğin koordinatlarla dört çarpımı, boyutu $7$ olan kübikler uzayını germez. $3$ derecesinden başlayarak koordinatlarla çarpımlar her şeyi verir. Program, böyle bir eğrinin bütün $h^i(\mathcal{I}(m))$'lerini tek bir ranktan ve Bölüm 3'ten bulur:

```go file=examples/G14/regularity/regularity.go region=ideal
// Ideal returns h^0, ..., h^n of the sheaf I(m), where I is the ideal sheaf of the curve in P^n.
func (c Curve) Ideal(m int) []int {
    space := projective.LineBundle(len(c)-1, m) // h^i of O(m) on P^n
    h0, h1 := c.Line(m)                         // h^i of O_C(m)
    rank := c.Forms(m)                          // the rank of H^0(O(m)) -> H^0(O_C(m))
    ideal := space
    ideal[0] -= rank
    ideal[1] += h0 - rank
    ideal[2] += h1
    return ideal
}
```

## Düzenlilik ve denklemler

::: corollary cor:sfin-equations (Denklemlerin dereceleri) {lean="none: the statement uses the cohomology of an ideal sheaf on projective space, which this library has not stated yet"}
$X \subseteq \mathbb{P}^n_k$, $n \geq 1$, doygun ideali $I \subseteq S$ olan bir kapalı alt şema olsun ve $\mathcal{I}_X$ ideal demeti, $m \geq 0$ ile, $m$-düzenli olsun. O zaman:

1. $I$, derecesi en çok $m$ olan formlarla üretilir ve $X$, $I_m$'deki formlarla tanımlanır.
2. Bütün $q \geq m - 1$ için $S_q \to H^0(X, \mathcal{O}_X(q))$ örtendir.
3. Bütün $i > 0$ ve $q \geq -n$ olan bütün $q \geq m - 1 - i$ için $H^i(X, \mathcal{O}_X(q)) = 0$'dır.
:::

::: proof
Kısım 4.3'teki gibi, bütün $q \geq 0$ için $I_q = H^0(\mathcal{I}_X(q))$'dur. @thm:sfin-mumford teoreminin 2. maddesi gereğince bütün $q \geq m$ için $I_{q+1} = S_1I_q$'dur. Demek ki $I$, $m$'ye kadar olan derecelerde üretilir. 3\. madde gereğince $I_m$'deki formlar $\mathcal{I}_X(m)$'yi üretir, dolayısıyla $X$'i tanımlar. 1\. madde, $q \geq m - 1$ için $H^1(\mathcal{I}_X(q)) = 0$ verir ve bu grup $S_q \to H^0(X, \mathcal{O}_X(q))$'nun koçekirdeğini içerir. Son ifade için $H^i(\mathcal{O}(q)) \to H^i(\mathcal{O}_X(q)) \to H^{i+1}(\mathcal{I}_X(q))$ dizisine bakın. $i > 0$ ve $q \geq -n$ olduğundan birinci grup $0$'dır. $q \geq m - (i + 1)$ olduğundan sonuncusu $0$'dır.
:::

Demek ki Kısım 4.1'in sorusunu tek bir sayı cevaplar: $X$'in boşlukları en geç $\operatorname{reg}\mathcal{I}_X - 1$ derecesinde sona erer.

::: example ex:sfin-regularities (Bazı düzenlilikler)

1. $C_d$, $d \geq 3$, Kısım 4.1'in eğrisi olsun. Kuartikte olduğu gibi, $h^2(\mathcal{I}_d(m - 2)) = h^1(\mathbb{P}^1, \mathcal{O}(d(m - 2)))$, ancak ve ancak $m \geq 2$ ise $0$'dır ve ancak ve ancak $m \geq 0$ ise $h^3(\mathcal{I}_d(m - 3)) = 0$'dır. @eq:sfin-gaps gereğince bütün $m \geq d - 1$ için $h^1(\mathcal{I}_d(m - 1)) = 0$'dır ve $d \geq 4$ iken $m = d - 2$ ise $0$ değildir. Demek ki $\operatorname{reg}\mathcal{I}_d = d - 1$'dir. Bu, burulmuş kübik için $2$, kuartik için $3$'tür.
2. Derecesi $d$ olan bir $X$ düzlem eğrisi için ideal demeti $\mathcal{O}(-d)$'dir. @cor:cpsp-numbers gereğince $H^1$ her zaman $0$'dır ve ancak ve ancak $m \geq d$ ise $h^2(\mathcal{O}(m - 2 - d)) = 0$'dır. Demek ki düzenlilik $d$'dir. Sonucun dediği gibi, ideal, derecesi $d$ olan üretecini gerektirir.
3. İki aykırı doğru için @eq:sfin-skew ve $h^2(\mathcal{I}(m - 2)) = 2h^1(\mathbb{P}^1, \mathcal{O}(m - 2))$, $2$ düzenliliğini verir. İdeal, $i \in \{0, 1\}$ ve $j \in \{2, 3\}$ olan dört $x_ix_j$ kuadriğiyle üretilir.
:::

Düzenlilik tam dizilerde iyi davranır.

::: proposition prop:sfin-regularity-sequence (Bir kısa tam dizide düzenlilik) {lean="none: the statement uses the cohomology of coherent sheaves on projective space, which this library has not stated yet"}
$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$, $\mathbb{P}^n_k$ üzerindeki koherent demetlerin bir tam dizisi ve $m \in \mathbb{Z}$ olsun.

1. $\mathcal{F}'$ ve $\mathcal{F}''$ $m$-düzenli ise $\mathcal{F}$ de öyledir.
2. $\mathcal{F}$ $m$-düzenli ve $\mathcal{F}'$ $(m + 1)$-düzenli ise $\mathcal{F}''$ $m$-düzenlidir.
3. $\mathcal{F}$ $m$-düzenli, $\mathcal{F}''$ $(m - 1)$-düzenli ve $H^0(\mathcal{F}(m - 1)) \to H^0(\mathcal{F}''(m - 1))$ örten ise $\mathcal{F}'$ $m$-düzenlidir.
:::

::: proof
$i > 0$ olsun. 1\. madde için $H^i(\mathcal{F}(m - i))$ grubu $H^i(\mathcal{F}'(m - i))$ ile $H^i(\mathcal{F}''(m - i))$'nin arasında durur. 2\. madde için $H^i(\mathcal{F}''(m - i))$ grubu $H^i(\mathcal{F}(m - i))$ ile $H^{i+1}(\mathcal{F}'(m + 1 - (i + 1)))$'in arasında durur. 3\. madde için $H^i(\mathcal{F}'(m - i))$ grubu $H^{i-1}(\mathcal{F}''(m - i))$ ile $H^i(\mathcal{F}(m - i))$'nin arasında durur. $i \geq 2$ için, $m - i = (m - 1) - (i - 1)$ olduğundan, birinci grup $0$'dır. $i = 1$ için ondan önceki dönüşüm varsayım gereğince örtendir, dolayısıyla $H^1(\mathcal{F}'(m - 1))$, $H^1(\mathcal{F}(m - 1)) = 0$'ın bir alt grubudur.
:::

Düzenlilik demete bağlıdır, oysa çoğu zaman yalnızca $\chi(\mathcal{F}(m))$ Euler karakteristiklerini biliriz. Bölüm 9, bir ideal demetinin düzenliliği için yalnızca bu sayıları kullanan bir sınır verir.

::: check chk:sfin-regularity

1. $\mathbb{P}^2_k$ üzerindeki $\mathcal{O} \oplus \mathcal{O}(-3)$'ün düzenliliğini bulun.
2. $\mathbb{P}^3_k$ üzerindeki $\mathcal{F}$, $0$-düzenli olsun. Tanım gereği hangi üç grup $0$'dır? Teorem gereğince hangi $H^1(\mathcal{F}(r))$ grupları $0$'dır?
3. Kuartik ve $m = 3$ için 1. maddenin ispatında, $H^1(\mathcal{I}(2))$ sıfırından $H^1(\mathcal{I}(3))$ sıfırına giden adımı izleyin. @fig:sfin-regularity içindeki başka hangi iki yeri kullanır?
:::

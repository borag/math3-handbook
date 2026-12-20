---
title: Güçlü tümevarım
source: content/F1-proofs/07-induction/03-strong-induction.md
source_hash: "ec2db577"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir postanede 4 sentlik ve 5 sentlik pullar satılıyor. Hangi posta ücretlerini tam olarak ödeyebilirsiniz? İlk birkaçını deneyin: 8, $4 + 4$'tür, 9, $4 + 5$'tir, 10, $5 + 5$'tir, 12, $4 + 4 + 4$'tür, 13, $4 + 4 + 5$'tir ve böyle sürer. 11 sent, 7 sent ve 6 sent mümkün değildir. 12'den itibaren her tutar işe yarıyor gibi görünüyor.

Bunu tümevarımla ispatlamaya çalışın. $k + 1$ sent ödemek için $k$ sent pek işe yaramaz: bir sent ekleyemezsiniz. Ama $k - 3$ sent işe yarar: $k - 3$ sent ödeyin ve 4 sentlik bir pul ekleyin. Yani $k + 1$ için iddianın ispatı, $k - 3$ için iddiayı ister. Bu daha önceki bir sayıdır ama hemen önceki sayı değildir. Sıradan tümevarım size yalnızca $P(k)$'yi verir. Bu kısım, $P$'yi daha önceki bütün sayılar için aynı anda varsayabileceğinizi gösteriyor.

## İlke

::: theorem thm:strong-induction (Güçlü tümevarım)
$P(n)$, bir $n$ doğal sayısı hakkında bir önerme olsun. Şunları varsayın:

1. $P(0)$ doğrudur ve
2. her $k \in \mathbb{N}$ için, $P(0), P(1), \dots, P(k)$ önermelerinin hepsi doğruysa $P(k + 1)$ doğrudur.

O zaman her $n \in \mathbb{N}$ için $P(n)$ doğrudur.
:::

::: lean thm:strong-induction
:::

İkinci koşuldaki “her $j \leq k$ için $P(j)$” varsayımı, **güçlü tümevarım** (strong induction) için tümevarım hipotezidir. Sıradan tümevarımın “$P(k)$” varsayımından daha uzundur, bu yüzden size kullanmanız için daha fazla şey verir. @fig:strong-induction-ladder içindeki resim farkı gösteriyor: sıradan tümevarımda her adım kendinden hemen önceki adıma dayanır, güçlü tümevarımda ise bir adım kendinden önceki adımların herhangi birine dayanabilir.

::: figure fig:strong-induction-ladder {fig=f1-strong-induction-ladder width=1.0}
(a) Sıradan tümevarım: $P(k)$, $P(k + 1)$'i verir. (b) Güçlü tümevarım: $P(0), \dots, P(k)$ önermelerinin hepsi birlikte $P(k + 1)$'i verir; burada $k = 5$.
:::

“Güçlü” adı yanıltabilir. Güçlü tümevarım, sıradan tümevarımdan daha fazlasını ispatlamaz. Onu sıradan tümevarımdan ispatlarız. Bunun için uzun hipotezi tek bir önermeye paketleyen bir hileden yararlanırız.

::: proof
$Q(n)$, “$j \leq n$ olan her $j \in \mathbb{N}$ için $P(j)$ doğrudur” önermesi olsun. Her $n$ için $Q(n)$'yi sıradan tümevarımla ispatlarız (@thm:induction).

Başlangıç adımı. $Q(0)$, $P(0)$'ın doğru olduğunu söyler. Bu da ilk varsayımdır.

Tümevarım adımı. $k \in \mathbb{N}$ olsun ve $Q(k)$'yi, yani $P(0), \dots, P(k)$ önermelerinin hepsinin doğru olduğunu varsayın. İkinci varsayıma göre $P(k + 1)$ doğrudur. Böylece $P(0), \dots, P(k + 1)$ önermelerinin hepsi doğrudur. Bu da $Q(k + 1)$'dir.

Tümevarımla, her $n$ için $Q(n)$ doğrudur. $Q(n)$, $P(n)$'yi içerdiği için her $n$ için $P(n)$ önermesi doğrudur.
:::

Sıradan tümevarımda olduğu gibi, başlangıç 0 yerine herhangi bir $m$ doğal sayısı olabilir. O zaman tümevarım hipotezi “$m \leq j \leq k$ olan her $j$ için $P(j)$” olur. İspat aynıdır, yalnızca @thm:induction yerine @cor:ind-start-at-m kullanılır.

## Asalların çarpımları

$p \geq 2$ olan bir $p$ doğal sayısı, $\mathbb{N}$ içindeki bölenleri yalnızca 1 ve $p$ ise asaldır. Bölüm 9 asalları inceler. Burada onlarla ilgili temel olgunun ilk yarısını ispatlıyoruz.

::: proposition prop:ind-prime-product (Asalların çarpımları)
$n \geq 2$ olan her doğal sayı, bir ya da daha fazla asalın çarpımıdır.
:::

Bazı örnekler: $12 = 2 \cdot 2 \cdot 3$, $35 = 5 \cdot 7$ ve $13 = 13$ tek bir asalın çarpımıdır.

::: proof
$n = 2$'den başlayarak güçlü tümevarım kullanırız. $P(n)$, $n$'nin asalların bir çarpımı olduğunu söylesin.

Başlangıç adımı. 2 asal olduğu için $P(2)$ doğrudur.

Tümevarım adımı. $k \geq 2$ olsun ve $2 \leq j \leq k$ olan her $j$ için $P(j)$'yi varsayın. $n = k + 1$'e bakın. $n$ asalsa tek bir asalın çarpımıdır. $n$ asal değilse, $n = ab$ olur. Burada $a$ ve $b$, 1'den ve $n$'den farklı doğal sayılardır, yani $2 \leq a < n$ ve $2 \leq b < n$. $a$ ve $b$'nin ikisi de en çok $k$'dir, bu yüzden tümevarım hipotezine göre her biri asalların bir çarpımıdır. O zaman $n = ab$ de asalların bir çarpımıdır.
:::

Sıradan tümevarım bu ispatı veremez. $k$'nin asalların bir çarpımı olduğunu bilmek, $k + 1$ hakkında hiçbir şey söylemez: $k + 1$'in çarpanları daha küçük sayılardır ama hangileri olduğunu bilmiyoruz. Güçlü tümevarım, ortaya çıkan daha küçük sayıların hangisi olursa olsun onu kullanmamıza izin verir.

## Pullar ve birkaç başlangıç adımı

Pullara dönüyoruz.

::: example ex:ind-stamps (4 ve 5 sentlik pullar)
Şunu ispatlıyoruz: her $n \geq 12$ için $n = 4a + 5b$ olan $a, b \in \mathbb{N}$ vardır.

Başlangıç adımları. $12 = 4 \cdot 3$, $13 = 4 \cdot 2 + 5$, $14 = 4 + 5 \cdot 2$ ve $15 = 5 \cdot 3$.

Tümevarım adımı. $k \geq 15$ olsun ve $12 \leq j \leq k$ olan her $j$ için iddiayı varsayın. O zaman $k + 1 - 4 = k - 3$ sayısı en az 12 ve en çok $k$'dir, bu yüzden bazı $a, b \in \mathbb{N}$ için $k - 3 = 4a + 5b$ olur. O zaman $k + 1 = 4(a + 1) + 5b$ olur.

Güçlü tümevarımla, iddia her $n \geq 12$ için doğrudur.
:::

Neden dört başlangıç adımı var? Tümevarım adımı 4 basamak geriye, $k - 3$'e uzanır. $k + 1 = 13$ için $k - 3 = 9$ gerekirdi. Bu sayı 12'nin altındadır ve iddianın kapsamı dışındadır. Yani adım yalnızca $k + 1 \geq 16$ için işler ve 12, 13, 14 ile 15 durumlarının kendi ispatlarına ihtiyacı vardır. Güçlü tümevarımda başlangıç adımı sayısını, adımın ne kadar geriye uzandığı belirler.

::: pitfall pit:ind-few-base-cases
İşte her $n \geq 1$ sayısının 2'lerin toplamı olduğunu iddia eden yanlış bir ispat. “Önce $2 = 2$. $k + 1 \geq 3$ için $k + 1 = (k - 1) + 2$ yazın. Burada $k - 1$, tümevarım hipotezine göre 2'lerin toplamıdır.” Adım 2 basamak geriye uzanır, bu yüzden iki başlangıç adımına, $n = 1$ ve $n = 2$'ye ihtiyaç vardır. $n = 1$ durumu yanlıştır ve onunla birlikte her tek sayı için iddia yanlıştır. Tümevarım adımını yazmadan önce, adımın kullandığı en erken $j$'yi bulun ve adımı kullandığınız her $k$ için bu $j$'nin iddianın kapsamında olduğunu kontrol edin. Adımın ulaşamadığı her durumu bir başlangıç adımı olarak ispatlayın.
:::

## İkilik gösterim

Son örnek, her doğal sayının bir ikilik biçimi olduğunu gösteriyor. Bölüm 8 tabanları genel olarak ele alır.

::: example ex:ind-powers-of-two (2'nin farklı kuvvetlerinin toplamları)
$n \geq 1$ olan her sayının, 2'nin farklı kuvvetlerinin toplamı olduğunu ispatlıyoruz. Örneğin $13 = 8 + 4 + 1$ ve $22 = 16 + 4 + 2$.

$n = 1$'den başlayarak güçlü tümevarım kullanırız. Başlangıç adımı: $1 = 2^0$.

Tümevarım adımı. $k \geq 1$ olsun, iddiayı $1, \dots, k$ için varsayın ve $n = k + 1$ olsun. $n$ çiftse, $1 \leq m \leq k$ olmak üzere $n = 2m$ olur ve $m$, 2'nin farklı kuvvetlerinin toplamıdır. Her kuvveti iki katına çıkarmak, toplamı $n$ olan, 2'nin farklı kuvvetlerini verir. $n$ tekse, $n \geq 3$ olur, bu yüzden $1 \leq m \leq k$ olmak üzere $n - 1 = 2m$ olur ve $m$, farklı $2^{e_1}, \dots, 2^{e_r}$ kuvvetlerinin toplamıdır ve
$$ n = 2^{e_1 + 1} + \dots + 2^{e_r + 1} + 2^0 . $$
$2^{e_i + 1}$ kuvvetleri en az 2'dir, bu yüzden $2^0$ onlardan farklıdır.
:::

İspat bir tariftir: sayıyı yarıya bölün, yarıyı yazın ve yeniden iki katına çıkarın. Bilgisayarın bir sayıyı 2 tabanında, her seferinde bir bit yazmak için kullandığı yöntem budur.

::: check chk:ind-strong
1. @thm:strong-induction teoreminin ispatının hangi adımı ikinci varsayımı kullanıyor?
2. 3 ve 5 sentlik pullar, hangi sayıdan itibaren her tutarı öder? İspat kaç başlangıç adımına ihtiyaç duyar?
3. Her $n$ için $2^n = 1$ olduğunu iddia eden bu ispattaki hatayı bulun: “$2^0 = 1$. $j \leq k$ için $2^j = 1$ olduğunu varsayın. O zaman $2^{k+1} = 2^k \cdot 2^k / 2^{k-1} = 1 \cdot 1 / 1 = 1$.”
:::

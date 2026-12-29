---
title: Bedel
source: content/F13-proof-theory/02-cuts-and-herbrand/08-focl-lower-bound.md
source_hash: "3638c928"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:focl-cut-elimination teoreminin sınırı, kat sayısı kesmelerin rankıyla artan bir üstel kuledir. Bu yalnızca yöntemin bir zayıflığı mıdır? Bu kısım, her yöntemin bedel ödemek zorunda olduğunu gösterir. Tek bir kesme kullanan kısa türetimleri olan bir sekuent dizisi veririz. Bunların kesmesiz bir türetimi, bir aksiyomun en az $2_k$ örneğine ihtiyaç duyar ve bu sayının kendisi bir kuledir.

## Uzunluğu 2 üzeri x olan adımlar

Dilde $0$ sabiti, bir $S$ fonksiyon sembolü ve bir $R$ bağıntı sembolü vardır. Doğal sayıları düşünün ve $R(y, x, z)$'yi $z = y + 2^x$ olarak okuyun. İki aksiyom alın:
$$ \begin{aligned} \mathrm{Hyp}_1 &= \forall y \, R(y, 0, Sy), \\ \mathrm{Hyp}_2 &= \forall y \, \forall x \, \forall z \, \forall w \, \bigl( R(y, x, z) \wedge R(z, x, w) \to R(y, Sx, w) \bigr). \end{aligned} $$
Birincisi $y + 2^0 = y + 1$ der. İkincisi, uzunluğu $2^x$ olan iki adımın, uzunluğu $2^{x+1}$ olan bir adım ettiğini söyler. Şöyle olsun:
$$ C_k = \exists z_k \dots \exists z_0 \, \bigl( R(0, 0, z_k) \wedge R(0, z_k, z_{k-1}) \wedge \dots \wedge R(0, z_1, z_0) \bigr). $$
Yukarıdaki okumayla $z_k = 2^0 = 1$, $z_{k-1} = 2^1$'dir ve her sayı, $2$'nin bir önceki sayı olan kuvvetidir. Dolayısıyla $z_0 = 2_k$ ve $C_k$, $2_k$ sayısının var olduğunu söyler. İki aksiyomdan çıkar. $G_k$, $\neg \mathrm{Hyp}_1, \neg \mathrm{Hyp}_2, C_k$ sekuenti olsun.

::: theorem thm:focl-lower-bound (Kesme elemesi kuleler ister) {lean="none: the calculus is not in Mathlib"}
$k$ bir doğal sayı olsun.

1. $G_k$'nin, yüksekliği en çok $8k + 11$ olan tek kesmeli bir türetimi vardır.
2. $G_k$'nin her kesmesiz türetiminde, esas formülü $\neg \mathrm{Hyp}_1$ olan $\exists$ adımları en az $2_k$ farklı terim kullanır. Dolayısıyla $k \geq 1$ için böyle bir türetimin yüksekliği $2_{k-1}$'den büyüktür.
:::

## Kesmesiz

Önce madde 2'yi ispatlarız, çünkü ispatı aksiyomları açıklar. Herbrand teoremi gereğince kesmesiz bir türetim, birlikte geçerli olan sonlu sayıda örnek verir. $\mathrm{Hyp}_1$'in örnekleri, $y$'den $y + 1$'e tek adımlardır. $0$'dan $2_k$'ye ulaşmak için, @fig:focl-lower-bound içindeki gibi, $y = 0, 1, \dots, 2_k - 1$ için hepsi gerekir.

::: proof {of=thm:focl-lower-bound}
*Madde 2.* $G_k$'nin kesmesiz bir türetimi verilsin. $\neg \mathrm{Hyp}_1$, $\neg \mathrm{Hyp}_2$ ve $C_k$ formülleri prenextir ve yalnızca $\exists$ niceleyicisini içerir. @lem:focl-instances gereğince $\exists$ adımlarındaki niceleyicisiz yardımcı formüller birlikte geçerlidir. Bunlar üç formülün matrislerinin örnekleridir.

$T$, $\neg R(t, 0, St)$'nin bunların arasında olduğu $t$ terimlerinin kümesi olsun. Evreni doğal sayılar olan, bildiğimiz $0$'ı alan ve $Sn$'nin değeri olarak $n + 1$'i veren bir yapı kurar, bütün değişkenlere $0$ değerini veririz. $Y$, $T$'deki terimlerin değerlerinin kümesi olsun. $R(y, x, z)$ şu koşulda doğru olsun:
$$ z = y + 2^x \quad \text{ve} \quad y, y + 1, \dots, z - 1 \in Y. $$
Demek ki $y$'den $z$'ye bir adıma yalnızca $Y$'nin noktaları üzerinden izin vardır. Şimdi üç tür örneğe bakın.

- $T$'deki $t$ için $\neg R(t, 0, St)$ yanlıştır. $t$'nin değeri $n$ ise $n + 1 = n + 2^0$ ve $n \in Y$.
- $\neg \mathrm{Hyp}_2$'nin matrisinin bir $R(y, x, z) \wedge R(z, x, w) \wedge \neg R(y, Sx, w)$ örneği yanlıştır. İlk iki parça doğruysa $w = y + 2^x + 2^x = y + 2^{x+1}$'dir ve $y$'den $w - 1$'e kadar bütün noktalar $Y$'dedir. Dolayısıyla $R(y, Sx, w)$ doğrudur.
- Demek ki $C_k$'nin matrisinin, değerleri $z_k, \dots, z_0$ olan bir örneği doğrudur. O zaman $z_k = 2^0 = 1 = 2_0$ ve $i = k, \dots, 1$ için $z_{i-1} = 2^{z_i}$. Dolayısıyla $z_0 = 2_k$. Tümel evetlemenin $R(0, z_1, z_0)$ olan, $k = 0$ için ise $R(0, 0, z_0)$ formülü olan son parçası, $0, 1, \dots, 2_k - 1$'in $Y$'de olduğunu söyler.

Demek ki $Y$'nin en az $2_k$ elemanı vardır, $T$'nin de en az o kadar. Yüksekliği $h$ olan bir türetimde $2^h$'den az $\exists$ adımı vardır. $k \geq 1$ için $2^{2_{k-1}} = 2_k < 2^h$ ve $h > 2_{k-1}$ elde ederiz.
:::

::: figure fig:focl-lower-bound {fig=f13-focl-lower-bound width=1.0}
Birinci aksiyomun örneklerinin örtmesi gereken noktalar. $y$ için bir örnek, $y$'den $y + 1$'e kadar olan aralığı örter. $C_k$ formülü, $0$'dan $2_k$'ye kadar olan aralığın tamamını ister. $k = 3$ için 16 aralık vardır. $k = 4$ için 65 536 aralık olurdu.
:::

## Tek kesmeyle

Bütün adımları atmadan $2_k$'ye nasıl ulaşılabilir? Genel bir lemma ispatlarız: “Her noktadan, uzunluğu $2^x$ olan bir adım atılabilir.” Sonra bu özelliği taşıyan $x$ sayılarının $S$ altında kapalı olduğunu ve yeni $2^x$ sayısının aynı türden bir özellik taşıdığını ispatlarız. Bunun her düzeyi daha çok niceleyicili bir formül ister:
$$ \begin{aligned} A_0(x) &= \forall y \, \exists z \, R(y, x, z), \\ A_{i+1}(x) &= \forall y \, \bigl( A_i(y) \to \exists z \, (A_i(z) \wedge R(y, x, z)) \bigr). \end{aligned} $$
Demek ki $A_{i+1}(x)$ şunu söyler: $A_i$ özelliğini taşıyan her noktadan, uzunluğu $2^x$ olan bir adım, $A_i$ özelliğini taşıyan bir noktaya götürür. Bir düzey ranka 4 ekler, dolayısıyla $\operatorname{rk}(A_i(x)) = 4i + 2$. Tek kesme $A_k(0)$ üzerinde olacaktır.

::: example ex:focl-short (k = 2 için kısa türetim)
$A_1(0)$ ve $A_0(0)$ da biliniyorsa $\exists z_2 \, \exists z_1 \, \exists z_0 \, (R(0, 0, z_2) \wedge R(0, z_2, z_1) \wedge R(0, z_1, z_0))$'ı $A_2(0)$ lemmasından gösteririz.

1. $A_2(0)$'ı $y = 0$ için kullanın. $A_1(0)$ sağlandığından, $A_1(z_2)$ ve $R(0, 0, z_2)$ olan bir $z_2$ vardır.
2. $A_1(z_2)$'yi $y = 0$ için kullanın. $A_0(0)$ sağlandığından, $A_0(z_1)$ ve $R(0, z_2, z_1)$ olan bir $z_1$ vardır.
3. $A_0(z_1)$'i $y = 0$ için kullanın. $R(0, z_1, z_0)$ olan bir $z_0$ vardır.

$z_1$ noktası, sonraki adımın ihtiyaç duyduğu özellikle birlikte gelir. Hesapta, $A_0(0)$, $A_1(0)$ ve $A_2(0)$'ın ispatlarıyla birlikte türetimin tamamının yüksekliği 27'dir ve 93 sekuenti vardır. Kesmesiz türetim, birinci aksiyomun $R(0, 0, S0)$, $R(S0, 0, SS0)$, $R(SS0, 0, SSS0)$ ve $R(SSS0, 0, SSSS0)$ örneklerini kullanmak zorundadır.
:::

::: proof {of=thm:focl-lower-bound}
*Madde 1.* Üç tür kesmesiz türetim kurar ve yüksekliklerini sayarız. Sonra tek bir kesme onları birleştirir.

*İlerleme.* $p_i$, bir $a$ değişkeni için $\neg \mathrm{Hyp}_2, \neg A_i(a), A_i(Sa)$'nın bir türetiminin yüksekliği olsun. $p_i \leq 8i + 13$'ün olanaklı olduğunu iddia ediyoruz. Sözle akıl yürütme şöyledir: $b$ bir nokta olsun, $i > 0$ ise $A_{i-1}(b)$ de sağlansın. $A_i(a)$ gereğince $R(b, a, c)$ olan bir $c$, sonra $R(c, a, d)$ olan bir $d$ vardır ve $i > 0$ için $A_{i-1}(c)$ ile $A_{i-1}(d)$ de sağlanır. $\mathrm{Hyp}_2$ gereğince $R(b, Sa, d)$. Şimdi sayın.

- $\mathrm{Hyp}_2$'nin kullanımı, dördü $\exists$ ve ikisi $\wedge$ için olmak üzere 6 adım alır.
- $i = 0$ için, $d$ ile bir $\exists$ adımı, $A_0(a)$'nın iki kullanımının her biri için iki adım ve $b$ ile bir $\forall$ adımı vardır. Dolayısıyla $p_0 = 6 + 1 + 4 + 1 = 12$.
- $i > 0$ için $q = 2 \operatorname{rk}(A_{i-1}) = 8i - 4$ olsun. Bu, @lem:focl-identity gereğince $A_{i-1}(t), \neg A_{i-1}(t)$'nin yüksekliğidir. $z = d$ ile $\exists z \, (A_{i-1}(z) \wedge R(b, Sa, z))$ hedefi $\max(q, 6) + 2$ yüksekliğine mal olur. $A_i(a)$'nın bir noktada kullanılması bir $h$ yüksekliğini $\max(q, h + 3) + 2$'ye çevirir: Üstte $\vee$ için iki, $\forall$ için bir adım, sonra $\wedge$ ve $\exists$ adımları vardır. İki kullanım vardır. Sonda $\vee$ için iki, $\forall$ için bir adım gelir. $i = 1$ için yükseklikler 8, 13, 18 ve en sonda 21'dir. $i \geq 2$ için $8i - 2$, $8i + 3$, $8i + 8$ ve en sonda $8i + 11$'dir.

*Sıfır.* $e_i$, $\neg \mathrm{Hyp}_1, \neg \mathrm{Hyp}_2, A_i(0)$'ın bir türetiminin yüksekliği olsun. $i = 0$ için $\neg \mathrm{Hyp}_1, R(b, 0, Sb)$ sekuentinin yüksekliği 1'dir, $\exists$ ve $\forall$ adımları $e_0 = 3$ verir. $i > 0$ için $b$, $A_{i-1}(b)$ olan bir nokta olsun. $z = Sb$ alın. $i - 1$ için ilerleme $A_{i-1}(Sb)$'yi, $\mathrm{Hyp}_1$ de $R(b, 0, Sb)$'yi verir. Ardından $\wedge$ ve $\exists$ adımları, $\vee$ için iki adım ve $\forall$ için bir adım gelir. Dolayısıyla $e_i = p_{i-1} + 5 \leq 8i + 10$ ve $e_0 \leq 10$ da sağlanır.

*Aşağı iniş.* $d_i$, $G_k$ ile birlikte $\neg A_i(x)$'in ve, @ex:focl-short içindeki gibi, daha önce bulunmuş bazı $\neg R(0, z_{j+1}, z_j)$ literallerinin bir türetiminin yüksekliği olsun. $i = 0$ için $A_0(x)$'i iki adımla, sonra $C_k$'yi $\exists$ için $k + 1$ ve $\wedge$ için $k$ adımla kullanırız. Dolayısıyla $d_0 = 2k + 3$. $i > 0$ için $A_i(x)$'i $0$ noktasında kullanırız. Dallardan biri $A_{i-1}(0)$'ı ister ve yüksekliği $e_{i-1}$'dir. Öbüründe $\neg A_{i-1}(z)$ ile yeni bir $z$ değişkeni vardır ve $d_{i-1}$ yüksekliğiyle sürer. Dolayısıyla
$$ d_i = \max(e_{i-1}, \, d_{i-1} + 3) + 2. $$
Tümevarımla $d_i \leq \max(8i + 4, \, 2k + 3 + 5i)$. $i = k$ için bu, $d_k \leq 8k + 4$ verir.

*Kesme.* $A_k(0)$ üzerinde bir kesme, yüksekliği $e_k$ olan türetim ile $x = 0$ için yüksekliği $d_k$ olan türetimi birleştirir. Yükseklik en çok $\max(8k + 10, 8k + 4) + 1 = 8k + 11$'dir.
:::

::: corollary cor:focl-no-fixed-tower (Üstellerin sabit bir sayısı yetmez) {lean="none: the calculus is not in Mathlib"}
Şu özelliği taşıyan sabit bir $m$ sayısı yoktur: Yüksekliği $h$ olan bir türetimi bulunan her sekuentin, yüksekliği en çok $2_m(h)$ olan kesmesiz bir türetimi vardır.
:::

::: proof
Olsaydı @thm:focl-lower-bound teoreminin 1. maddesi gereğince $G_k$'nin kesmesiz türetiminin yüksekliği en çok $2_m(8k + 11)$, 2. madde gereğince $2_{k-1}$'den büyük olurdu. İki yanın 2 tabanında logaritmasını $m$ kez alın. $k > m$ için $2_{k-1-m} < 8k + 11$ elde ederiz. Bu, büyük $k$ için yanlıştır.
:::

## Programların buldukları

@sec:focl-computing kısmındaki program kısa türetimi kurar, her adımı denetler ve kesmeyi kaldırır.

| $k$ | Kesmeli yükseklik | Kesmeli sekuent sayısı | $2_k$ | Elemeden sonra $\mathrm{Hyp}_1$ örnekleri | Sonraki yükseklik | Sonraki sekuent sayısı |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 4 | 9 | 1 | 1 | 2 | 3 |
| 1 | 18 | 39 | 2 | 2 | 11 | 16 |
| 2 | 27 | 93 | 4 | 4 | 26 | 47 |
| 3 | 33 | 195 | 16 | 16 | 104 | 186 |
| 4 | 41 | 393 | 65 536 | çalıştırılmadı | çalıştırılmadı | çalıştırılmadı |

Eleme, tam olarak teoremin istediği $2_k$ örneği bulur. $k \leq 2$ için kesmesiz türetim kesmeli olandan küçüktür. $k = 3$ için daha az sekuenti vardır, ama daha yüksektir. $k = 4$ için en az 65 536 $\exists$ adımı vardır, kesmeli türetimin ise 393 sekuenti vardır. @thm:focl-cut-elimination teoreminin üst sınırında daha çok kat vardır, çünkü kesme formülünün rankı $4k + 2$'dir: Sınır, $4k + 3$ üstelden oluşan bir kuledir.

::: check chk:focl-lower-bound
1. $z = y + 2^x$ okumasıyla $C_2$'deki $z_2, z_1, z_0$ sayıları ne olmak zorundadır?
2. Madde 2'nin ispatında $R(y, x, z)$ neden $z = y + 2^x$ olan bütün sayılar için doğru değildir?
3. $k = 3$ için kesme formülünün rankı nedir? @thm:focl-cut-elimination kesmesiz yükseklik için hangi sınırı verir ve program hangi yüksekliği buldu?
:::

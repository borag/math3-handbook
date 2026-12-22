---
title: Yoğurma dizileri
source: content/N10-dynamical-systems/07-logistic-family/07-logi-kneading.md
source_hash: "384ffd2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:logi-feigenbaum kısmındaki süperkararlı çevrimler ve $\mu$ büyüdükçe ortaya çıkan periyotlar, noktaların aralık boyunca sıralanışına bağlıdır ve neredeyse başka hiçbir şeye bağlı değildir. Bu kısım, söz konusu sıralanışı üç harfli kelimelerle kaydeder. Fikir, birçok ailenin süperkararlı çevrimlerinin aynı sırayla ortaya çıktığını bulan Metropolis, Stein ve Stein'a [@metropolis1973] dayanır. Milnor ve Thurston bunun üzerine bir teori kurdular [@milnor1988].

## Tek tepeli dönüşümler ve güzergâhlar

::: definition def:logi-unimodal (Tek tepeli dönüşüm)
$f(0) = f(1) = 0$ ise ve $f$'nin $[0, c]$ üzerinde kesin artan, $[c, 1]$ üzerinde kesin azalan olduğu bir $c \in (0, 1)$ noktası varsa, sürekli bir $f : [0, 1] \to [0, 1]$ dönüşümüne **tek tepeli dönüşüm** (unimodal map) denir. $c$ noktası onun *dönüm noktasıdır*.
:::

$0 < \mu \le 4$ için $f_\mu$ lojistik dönüşümü $c = \frac12$ ile tek tepelidir. @prop:orb-tent-logistic önermesindeki çadır dönüşümü de öyledir, $0 < \mu \le 1$ için $\mu \sin(\pi x)$ de öyledir. Tek tepeli bir dönüşüm aralığı bir kez katlar: $[0, c]$ ve $[c, 1]$ aralıklarını aynı $[0, f(c)]$ aralığının üzerine gerer, ikincisini ters çevirerek.

Bir $x$ noktasının *güzergâhı*, şu şekilde tanımlanan $A(x) = A_0 A_1 A_2 \ldots$ dizisidir:
$$ A_k = \begin{cases} L & \text{eğer } f^k(x) < c , \\ C & \text{eğer } f^k(x) = c , \\ R & \text{eğer } f^k(x) > c . \end{cases} $$ {#eq:logi-itinerary}
$f^k(x) = c$ ise güzergâh $C$ harfinde durur, çünkü $c$'nin yörüngesinin kendine ait bir adı vardır.

::: definition def:logi-kneading (Yoğurma dizisi)
Tek tepeli bir $f$ dönüşümünün **yoğurma dizisi** (kneading sequence) $K(f)$, kritik değer $f(c)$'nin güzergâhı olan $A(f(c))$'dir.
:::

Örneğin $\mu = s_1 = 1 + \sqrt5$ değerinde $\frac12$'nin yörüngesi bir $2$-çevrimidir, $f(\frac12) > \frac12$ ve $f^2(\frac12) = \frac12$ olur, dolayısıyla $K(f_{s_1}) = RC$ bulunur. $\mu = 4$ değerinde $\frac12$'nin yörüngesi $\frac12, 1, 0, 0, \ldots$ olur, dolayısıyla $K(f_4) = RLLL\ldots$ bulunur. $m$ periyotlu bir süperkararlı parametrenin yoğurma dizisi, $C$ ile biten $m$ harflidir.

## Güzergâhların sıralaması

$R$ dalı noktaların sırasını tersine çevirir ve güzergâhlar bunu gözetecek biçimde sıralanır. Harfleri $L < C < R$ ile sıralarız.

::: definition def:logi-parity-order (Pariteli sözlük sıralaması)
$A \ne B$ iki güzergâh olsun ve $k$, $A_k \ne B_k$ olan ilk indis olsun. Ortak kısım $A_0 \ldots A_{k-1}$ çift sayıda $R$ harfi içeriyor ve $A_k < B_k$ ise ya da tek sayıda içeriyor ve $A_k > B_k$ ise $A \prec B$ olur.
:::

Örneğin $RLR\ldots \prec RLL\ldots$: ortak kısım $RL$ bir tane $R$ harfi içerir, bu yüzden daha büyük üçüncü harf daha küçük kelimeyi verir.

::: proposition prop:logi-itinerary-order (Güzergâhlar monotondur)
$f$ tek tepeli olsun ve $x < y$ olsun. O zaman $A(x) \preceq A(y)$ olur.
:::

::: proof
$A(x) = A(y)$ ise ispatlanacak bir şey yoktur. Değilse $k$, $A_k(x) \ne A_k(y)$ olan ilk indis olsun. $i \le k$ üzerinden tümevarımla, $f^i$'nin $[x, y]$ üzerinde kesin monoton olduğunu ve ancak ve ancak $A_0 \ldots A_{i-1}$ çift sayıda $R$ harfi içeriyorsa artan olduğunu gösteririz. $i = 0$ için bu doğrudur. $i < k$ olsun. $f^i$ kesin monoton olduğundan $f^i(x) \ne f^i(y)$ olur, dolayısıyla ortak harf $A_i$, $C$ değildir. Böylece $f^i(x)$ ve $f^i(y)$, $c$'nin aynı tarafında yer alır, aralarındaki aralık olan $f^i([x, y])$ de öyle. Bu tarafta $f$, $L$ harfi için kesin artan, $R$ için kesin azalandır ve bu, $i + 1$ için iddiayı verir.

Şimdi ortak kısım çift sayıda $R$ harfi içersin. O zaman $f^k(x) < f^k(y)$ olur, dolayısıyla $A_k(x) \le A_k(y)$ olur ve harfler farklı olduğundan $A_k(x) < A_k(y)$ bulunur. Bu, $A(x) \prec A(y)$ demektir. Tek sayı için $f^k(x) > f^k(y)$ ve $A_k(x) > A_k(y)$ olur, bu da yine $A(x) \prec A(y)$ demektir.
:::

Aralığın her $y$ noktası $f(y) \le f(c)$ sağlar, dolayısıyla önermeye göre $A(f(y)) \preceq K(f)$ olur. $A(f^k(y))$ güzergâhı, ilk $k$ harfi silinmiş $A(y)$'dir. Yani en az bir harfi silinmiş her güzergâh $K(f)$'ten büyük değildir. Yoğurma dizisi, dönüşümün bir adım sonra izin verdiği en büyük güzergâhtır ve diğerlerinin hepsini kısıtlar. Milnor ve Thurston bunun üzerine, yoğurma dizisinin dönüşümün kombinatoriğinin büyük bölümünü belirlediği bir teori kurdular [@milnor1988].

## Lojistik ailede yoğurma

@fig:logi-kneading içindeki resim $2.9 \le \mu \le 4$ için $K(f_\mu)$'nün ilk on iki harfini gösteriyor. Bir harf yalnızca $f_\mu^k(\frac12) = \frac12$ olan yerde, yani bir süperkararlı parametrede değişebilir, çünkü $f_\mu^k(\frac12)$, $\mu$'ye sürekli olarak bağlıdır.

::: figure fig:logi-kneading {fig=n10-logi-kneading panels=1 width=1.0}
$2.9 \le \mu \le 4$ için $f_\mu$'nün yoğurma dizisi. Üstten sayılan $k$-inci satır, $f_\mu^k(\frac12)$'nin $\frac12$'nin hangi tarafında olduğunu gösterir: $R$ vurgulu, $L$ açık renkte. Çağlayanın $s_1$, $s_2$, $s_3$ süperkararlı parametreleri ve üç periyotlu süperkararlı parametre işaretlenmiştir. $\mu > 2$ için $f_\mu(\frac12) = \frac{\mu}{4} > \frac12$ olduğundan ilk satır baştan sona $R$'dir.
:::

::: theorem thm:logi-monotone-kneading (Yoğurmanın monotonluğu)
$\mu$, $2$'den $4$'e artarken $K(f_\mu)$ yoğurma dizisi, @def:logi-parity-order sıralamasında azalmaz. $f_\mu$'nün periyotlar kümesi $\mu$ ile yalnızca büyür.
:::

Teorem Milnor ve Thurston'a [@milnor1988] aittir. İspatları karmaşık analiz kullanır ve biz onu vermiyoruz. Çevrimlerin ortaya çıkıp sonra yeniden kaybolabildiği bazı başka tek tepeli ailelerde bu ifade geçerli olmaz.

Teorem, @thm:logi-sharkovskii ile birlikte her periyodun ilk ortaya çıkışını sıralar. $f_\mu$'nün periyotlar kümesi Sharkovskii düzeninin bir kuyruğudur ve kuyruk $\mu$ ile büyür. Böylece $1, 2, 4, 8, \ldots$ periyotları çağlayanda ilk olarak ortaya çıkar. Sonra $a \ge 1$ ve $m \ge 3$ tek sayı olmak üzere $2^a m$ periyotları gelir, daha büyük $2^a$ kuvvetleri önce, en sonda da tek sayı olan periyotlar, büyükten küçüğe. Periyot $3$ en son, $\mu = 1 + \sqrt8$ değerinde ortaya çıkar.

Çağlayanın süperkararlı kelimeleri bir kurala uyar. $s_n$ değerindeki yoğurma dizisini $W_n C$ diye yazın, yani $W_1 = R$, $W_2 = RLR$ ve $W_3 = RLRRRLR$. O zaman şu kural geçerlidir:
$$ W_{n+1} = W_n \, x \, W_n , $$ {#eq:logi-doubling-word}
burada $x \in \{ L, R \}$ harfi, $W_n x$ tek sayıda $R$ harfi içerecek biçimde seçilir. $W_1 = R$ için harf $x = L$, $W_2 = RLR$ için $x = R$'dir. $s_4$ değerindeki kelime $RLRRRLRLRLRRRLRC$'dir ve @alg:logi-superstable algoritmasının programı bunu doğrular. $\mu = 3.8319$ değerindeki $3$ periyotlu süperkararlı çevrimin kelimesi $RLC$'dir. Aynı kural $W = RL$ ile başlatılırsa, üç periyotlu penceredeki $\mu = 3.8446$ değerinde bulunan $6$ periyotlu süperkararlı çevrimin kelimesi olan $RLLRLC$'yi verir.

Yoğurma dizisi bizi $\mu = 4$'ün ötesine de götürür. $\mu > 4$ için dönüşüm ortadaki bir aralığı $[0, 1]$'in dışına gönderir, kalan noktalar bir Cantor kümesi oluşturur ve $L$ ile $R$'den oluşan her dizi, bunlardan tek bir tanesinin güzergâhıdır. Bölüm 8, bu türden dönüşümleri diziler üzerindeki kaydırma yoluyla inceler.

::: check chk:logi-kneading
1. @def:logi-parity-order sıralamasında $RRL\ldots$ ve $RRR\ldots$ kelimelerinden hangisi daha büyüktür? $RLLR\ldots$ ve $RLLL\ldots$ için de söyleyin.
2. $2 < \mu \le 3$ için $K(f_\mu) = RRR\ldots$ olduğunu gösterin.
3. @eq:logi-doubling-word kullanarak $W_3$'ten $W_4$'ü bulun.
:::

---
title: Limiti hesaplanabilir olmayan bir dizi
source: content/F13-proof-theory/10-second-order-arithmetic/01-soar-opening.md
source_hash: "d81a948a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlk analiz dersinde, artan bir gerçek sayı dizisinin, bir sınırın altında kalıyorsa bir limiti olduğu ispatlanır. İspat, dizinin en az bir teriminin aştığı bütün sayıların kümesini alır ve bu kümenin ucunu arar. Bu işi bizim için bir program yapabilir mi? Ona diziyi veririz, o da bize limiti istediğimiz kesinlikte verir.

Bu kısımda, hiçbir programın bunu yapamayacağı bir kesir dizisi vardır.

## Bir program durunca eklemek

F5'te yazmaç programları $P_0, P_1, P_2, \dots$ olarak numaralanmıştı; $K$ de, $P_e$'nin $e$ girdisinde durduğu bütün $e$'lerin kümesidir. Hangi sayıların $K$'ya ait olduğuna hiçbir program karar veremez (@thm:halt-halting). Ama beklenebilir. $P_0, P_1, P_2, \dots$ programlarını kendi numaraları üzerinde yan yana çalıştırın. $P_e$ durur durmaz bir toplama $2^{-e - 1}$ ekleyin. $s$ aşamasından sonraki toplam şudur:

$$ c_s = \sum \{ 2^{-e - 1} : e \le s \text{ ve } P_e \text{ programı } e \text{ girdisinde en çok } s \text{ adımda durur} \} . $$ {#eq:soar-specker}

::: example ex:soar-eight-programs (Sekiz program)
Sekiz program için bir tablo şöyledir. Süreler farklı ve küçük olsun diye tabloyu biz uydurduk. (F5'teki numaralarla ilk programların çoğu iki adım içinde durur, bkz. @sec:soar-computing.)

| program $e$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $e$ girdisinde durma süresi | 3 adım | hiç | 2 adım | 7 adım | hiç | 5 adım | hiç | hiç |
| çıktısı | 1 | | 0 | 0 | | 4 | | |

Daha sonraki hiçbir programın durmadığını varsayalım. O zaman toplamlar şunlardır:

| aşama $s$ | 0, 1 | 2 | 3, 4 | 5, 6 | 7, 8, ... |
| --- | --- | --- | --- | --- | --- |
| yeni program | yok | 2 | 0 | 5 | 3 |
| $c_s$ | $0$ | $\frac{1}{8}$ | $\frac{5}{8}$ | $\frac{41}{64}$ | $\frac{45}{64}$ |

İlk duran program 2'dir ve $2^{-3}$ getirir. En büyük adımı program 0 getirir. Bölümün her parçasında bu tabloya döneceğiz ve o zaman çıktılar da önemli olacak.
:::

Toplamlar hiç azalmaz. 1'in altında kalırlar, çünkü $\frac{1}{2} + \frac{1}{4} + \dots + 2^{-s - 1} < 1$'dir. Demek ki bir $c$ limiti vardır. Ama $c_s$, $c$'ye ne kadar yakındır? Bu örneğin 4. aşamasında, program 3'ün daha duracağını size hiçbir şey söylemez.

## Limit fazla şey bilir

Şimdi birinin bize limiti, burada $c = \frac{45}{64}$'ü verdiğini varsayalım. O zaman program 1 hakkında bilgi edinebiliriz. 3. aşamada toplam $\frac{5}{8} = \frac{40}{64}$'tür, dolayısıyla yalnızca $\frac{5}{64}$ eksiktir. Program 1 daha sonra dursaydı $\frac{1}{4}$ getirirdi ve toplam limiti aşardı. Demek ki 3. aşamaya kadar durmamış olan program 1 hiç durmaz.

Bu, her program için yürür. Bir $c$ gerçek sayısının, bir program $k$'den $|c - q_k| \le 2^{-k}$ olan bir $q_k$ rasyonel sayısını hesaplıyorsa *hesaplanabilir* olduğunu hatırlayın (F5, @sec:kolm-prefix).

::: proposition prop:soar-specker (Specker dizisi) {lean="none: the statement needs a numbering of programs with halting times, which this library has not stated yet"}
Bir program, @eq:soar-specker içindeki $c_s$ rasyonel sayısını $s$'den hesaplar. Dizi hiç azalmaz ve bütün $s$'ler için $c_s < 1$'dir. Dizinin $c$ limiti hesaplanabilir değildir.
:::

::: proof
$c_s$'yi hesaplamak için $s + 1$ programı, her birini en çok $s$ adım olmak üzere çalıştırın. Dizinin azalmadığını ve 1'in altında kaldığını gördük.

Bir programın $|c - q_k| \le 2^{-k}$ olan $q_k$ sayılarını hesapladığını varsayalım. $P_e$'nin $e$ girdisinde durup durmadığına nasıl karar verileceğini gösteriyoruz.

1. $q = q_{e + 3}$'ü hesaplayın. $\varepsilon = 2^{-e - 3}$ ile $q - \varepsilon \le c \le q + \varepsilon$'dur.
2. $c_s \ge q - 2 \varepsilon$ olan bir $s \ge e$ aşamasına kadar $c_e, c_{e + 1}, c_{e + 2}, \dots$'yi hesaplayın. Bu olur, çünkü toplamlar $c$'ye istediğimiz kadar yaklaşır ve $c > q - 2 \varepsilon$'dur.
3. $P_e$'nin $e$ girdisinde en çok $s$ adımda durup durmadığına bakın. Durduysa $e \in K$'dır. Durmadıysa $e \notin K$'dır.

Yalnızca son cevap bir gerekçe ister. 2. adımın aşamasında
$$ c - c_s \le (q + \varepsilon) - (q - 2 \varepsilon) = 3 \varepsilon < 4 \varepsilon = 2^{-e - 1} . $$
$P_e$'nin $e$ girdisinde $s$'den çok adımdan sonra durduğunu varsayalım. O zaman daha sonraki bir toplamda, $e \le s$ olduğu hâlde $c_s$'de bulunmayan $2^{-e - 1}$ terimi vardır. Demek ki $c \ge c_s + 2^{-e - 1}$'dir ve bu bir çelişkidir.

Demek ki bir program $K$'ya karar verir ve bu, @thm:halt-halting ile çelişir.
:::

E. Specker 1949'da bu türden hesaplanabilir bir dizi buldu [@specker1949].

## Analiz teoremi neyi gerektirir

Dizinin kuralı bir programdır. Limit değildir. “Sınırlı ve artan her dizinin bir limiti vardır” diyen, bir sayının var olduğunu iddia eder ve bu sayı bütün $e \in K$ sorularının cevaplarını içerir. Demek ki teorem, hiçbir programın karar veremediği bir küme gerektirir.

Bölümün konusu budur. Sayılardan ve sayı *kümelerinden* söz eden teoriler yazıyoruz. Bunlar, var olduğunu iddia ettikleri kümelerde ayrılır. Sonra analizin bir teoremi için şunu soruyoruz: İspatı kümeler hakkında hangi iddiayı gerektirir ve daha zayıf bir iddia yeter mi?

Tekrar tekrar karşımıza çıkan beş teori vardır. Aşağıdaki tablo, her birinin hangi kümeleri verdiğini, sonraki kısımların kesinleştireceği sözcüklerle söyler. Her teori, üstündekilerin ispatladığı her şeyi ispatlar.

| Teori | Verilen kümelerden şunları yapar | Kısım |
| --- | --- | --- |
| $\mathsf{RCA}_0$ | verilen kümeler hakkında soru sorabilen bir programın karar verdiği kümeler | 10.2, 10.3 |
| $\mathsf{WKL}_0$ | ayrıca, sıfır ve birlerden oluşan her sonsuz ağaçta bir yol | 10.5, 10.6 |
| $\mathsf{ACA}_0$ | ayrıca, her kümenin durma problemi ve sayılar üzerindeki niceleyicilerle tanımlanan her küme | 10.4 |
| $\mathsf{ATR}_0$ | ayrıca, böyle adımların bir iyi sıralama boyunca tekrarlanmasının sonucu | 10.8 |
| $\Pi^1_1\text{-}\mathsf{CA}_0$ | ayrıca, bir “bütün kümeler için” niceleyicisiyle tanımlanan kümeler | 10.8 |

Sınırlı ve artan diziler hakkındaki teoremin tam olarak $\mathsf{ACA}_0$'ı gerektirdiği ortaya çıkacak.

::: check chk:soar-opening

1. @ex:soar-eight-programs içinde program 6'nın 9 adımdan sonra durduğunu varsayalım. $c_9$ nedir?
2. Biri limitin $\frac{45}{64}$ olduğunu iddia ediyor ve 5. aşamada toplam $\frac{41}{64}$'tür. 0'dan 5'e kadar olan programlardan hangileri daha durabilir?
3. @prop:soar-specker önermesinin ispatı $s \ge e$ koşulunu nerede kullanır?
:::

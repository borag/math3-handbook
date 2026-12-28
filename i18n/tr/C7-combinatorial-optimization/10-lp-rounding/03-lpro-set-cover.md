---
title: "Açgözlü algoritma ve duali"
source: content/C7-combinatorial-optimization/10-lp-rounding/03-lpro-set-cover.md
source_hash: "5e49fcc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İtfaiye istasyonları genel bir problemin bir durumudur. Mahalleler elemanlardır, her yer ise fiyatı olan bir eleman kümesidir.

::: definition def:lpro-set-cover (Küme örtüsü) {lean="none: Mathlib has no set cover problem"}
$n \ge 1$ elemanlı sonlu bir $E$ kümesi, $E$'nin birleşimi $E$ olan $S_1, \dots, S_m$ alt kümeleri ve $c_1, \dots, c_m \ge 0$ maliyetleri verilsin. **Küme örtüsü problemi** (set cover problem), $i \in I$ olan $S_i$'lerin birleşimi $E$ olacak ve $c(I) = \sum_{i \in I} c_i$ en küçük olacak biçimde bir $I$ indis kümesi arar.
:::

Bütün kümelerin birleşimi $E$ değilse çözüm yoktur ve kümeler üzerinden bir geçiş bunu gösterir. Program ve duali şunlardır:
$$ \min \sum_{i=1}^{m} c_i x_i \quad \text{kısıtlar:} \quad \sum_{i \, : \, e \in S_i} x_i \ge 1 \ \text{ her eleman için: } e \in E, \qquad x \ge 0 ; $$ {#eq:lpro-set-program}
$$ \max \sum_{e \in E} y_e \quad \text{kısıtlar:} \quad \sum_{e \in S_i} y_e \le c_i \ \text{ şunlar için: } i = 1, \dots, m, \qquad y \ge 0 . $$ {#eq:lpro-set-dual}
Dual programda her eleman $y_e$ miktarını teklif eder ve hiçbir küme maliyetinden fazlasını alamaz. $L$, iki programın ortak değeri olsun.

Bir örneğin ne kadar zor olduğunu iki sayı betimler. $f$, aynı elemanı içeren kümelerin en büyük sayısı, $k$ de bir kümedeki en büyük eleman sayısı olsun. Kasaba için $f = 3$ ve $k = 3$'tür. Köşe örtüsünde elemanlar ayrıtlar, kümeler köşelerdir, dolayısıyla ayrıtı olan bir çizge için $f = 2$'dir. Kısım 10.1'deki yuvarlama genel olarak işe yarar: $x_i \ge \frac1f$ olan bütün kümeleri alın. Maliyetler çarpan olarak girince aynı gerekçeyle bu, maliyeti en çok $f \cdot L$ olan bir örtüdür. İspatı @exr:lpro-set-round alıştırmasında yazarsınız.

Elemanlar çok sayıda kümedeyse $f$ kötü bir sınırdır. $k$'ye bağlı olan ikinci bir sınır vardır.

## Açgözlü algoritma ne öder

Açgözlü algoritma, bütün elemanlar örtülene kadar tekrar tekrar, *yeni* eleman başına maliyeti en küçük olan bir küme seçer. D12'nin Kısım 7.6'sında bu kural eşit maliyetler için vardır (@sec:grd-failures). Orada açgözlü algoritmanın, en küçük küme sayısının en çok $H_n$ katını kullandığı ispatsız ifade edilir; burada $H_n = 1 + \frac12 + \dots + \frac1n$'dir. İspat aşağıdadır; bütün maliyetler için, $n$'nin yerinde en büyük kümenin eleman sayısı, optimumun yerinde de $L$ ile.

Önce bir örnek yapın. $1, \dots, 5$ olmak üzere beş eleman vardır. $\{i\}$ kümesinin maliyeti $\frac{60}{i}$'dir, dolayısıyla beş tek elemanlı kümenin maliyetleri 60, 30, 20, 15 ve 12'dir. $\{1, 2, 3, 4, 5\}$ kümesinin maliyeti 61'dir. Açgözlü algoritma ne seçer? Büyük kümenin eleman başına maliyeti $\frac{61}{5} = 12.2$, $\{5\}$ kümesinin maliyeti 12'dir. Demek ki $\{5\}$'i alır. Şimdi büyük kümenin dört yeni elemanı vardır ve her birinin maliyeti $15.25$'tir. $\{4\}$ kümesinin maliyeti 15'tir ve yine kazanır. Bu böyle sürer ve @fig:lpro-greedy bütün adımları gösterir. Sonunda açgözlü algoritma beş tek elemanlı kümeyi $60 + 30 + 20 + 15 + 12 = 137$'ye satın almıştır. Oysa büyük küme yeterdi ve maliyeti 61'dir.

::: figure fig:lpro-greedy {fig=c7-lpro-greedy width=0.95}
Beş eleman, beş tek elemanlı küme ve maliyeti 61 olan büyük bir küme. Açgözlü algoritma her adımda büyük kümenin yeni eleman başına maliyetini, en iyi tek elemanlı kümenin maliyetiyle karşılaştırır.
:::

Oran $\frac{137}{61} \approx 2.246$'dır. $k$ elemanlı ve $\frac1i$ ile $1 + \varepsilon$ maliyetli aynı aile $H_k / (1 + \varepsilon)$ verir. Demek ki sonuç optimumdan bir logaritma çarpanıyla daha kötü olabilir. Bundan daha kötü olamaz.

Programın ana parçası şudur. Her eleman için bir *fiyat* da yazar: onu ilk örten kümenin maliyetinin, bu kümenin yeni elemanlarının sayısına oranı.

```go file=examples/C7/approx/setcover.go region=greedy
for left := s.N; left > 0; {
    best, pay := -1, new(big.Rat)
    for i, S := range s.Sets {
        fresh := 0
        for _, e := range S {
            if price[e] == nil {
                fresh++
            }
        }
        if fresh == 0 {
            continue
        }
        if p := big.NewRat(int64(s.Cost[i]), int64(fresh)); best < 0 || p.Cmp(pay) < 0 {
            best, pay = i, p
        }
    }
    chosen = append(chosen, best)
    for _, e := range s.Sets[best] {
        if price[e] == nil {
            price[e] = pay
            left--
        }
    }
}
```

Bütün fiyatların toplamı açgözlü çözümün maliyetidir, çünkü her küme maliyetini yeni elemanlarına dağıtır.

## Fiyatlar neredeyse bir dual çözümdür

Fiyatları teklif olarak kullanabilir miyiz? Örnekte $1, \dots, 5$ elemanları 60, 30, 20, 15 ve 12 öder. Büyük küme $137$ alır, maliyeti ise yalnızca $61$'dir, dolayısıyla fiyatlar @eq:lpro-set-dual için fazla yüksektir. $\frac{137}{61}$'e bölününce olurludurlar. Sonraki ispat, $H_k$'ye bölmenin her zaman yeterli olduğunu gösterir.

::: theorem thm:lpro-greedy-set-cover (Açgözlü küme örtüsü) {lean="none: the statement is about an algorithm and a linear program; checked by the Go tests"}
$S_1, \dots, S_m$ kümelerinin birleşimi $E$ ve maliyetleri $c_i \ge 0$ olsun. $k$ bir kümedeki en büyük eleman sayısı, $L$ de @eq:lpro-set-program programının değeri olsun. Açgözlü algoritma şu koşulu sağlayan bir $I$ örtüsü döndürür:
$$ c(I) \le H_k \cdot L . $$
En çok $\min \{m, n\}$ tur yapar ve bir tur, sayılarla $O(m + \sum_i \lvert S_i \rvert)$ işlem alır.
:::

::: proof
*Algoritma.* Örtülmemiş bir eleman olduğu sürece bir kümenin yeni bir elemanı vardır, çünkü bütün kümelerin birleşimi $E$'dir. Demek ki her tur en az bir yeni elemanı örter ve yeni bir küme alır. Algoritma en çok $\min\{m, n\}$ tur sonra bir örtüyle durur. Bir turda bütün kümelerin üzerinden bir kez geçer ve yeni elemanlarını sayar.

*Fiyatlar.* $p_e$, $e$'nin fiyatı olsun. O zaman $\sum_e p_e = c(I)$'dir. Ailenin, maliyeti $c_S$ olan $j$ elemanlı her $S$ kümesi için şunu iddia ediyoruz:
$$ \sum_{e \in S} p_e \le H_j \, c_S . $$ {#eq:lpro-price-bound}
$e_1, \dots, e_j$, $S$'nin elemanları olsun; sıraları, algoritmanın onları örttüğü sıradır. Aynı turda örtülen elemanlar için herhangi bir sıra seçin. $e_i$'nin örtüldüğü tura bakın. Turun başında $e_i, \dots, e_j$'nin hepsi yenidir. Demek ki $S$'nin en az $j - i + 1$ yeni elemanı vardır ve yeni eleman başına maliyeti en çok $c_S / (j - i + 1)$'dir. Algoritma bu sayısı en küçük olan bir küme seçer, dolayısıyla $p_{e_i} \le c_S / (j - i + 1)$'dir. Algoritma $S$'nin kendisini seçerse bu yine doğrudur. $i$ üzerinden toplam şudur:
$$ \sum_{i=1}^{j} \frac{c_S}{j - i + 1} = c_S \Bigl( \frac1j + \dots + \frac12 + 1 \Bigr) = H_j \, c_S . $$

*Dual çözüm.* $y_e = p_e / H_k$ koyun. O zaman $y \ge 0$'dır ve @eq:lpro-price-bound gereğince her $S$ kümesi en çok $H_j c_S / H_k \le c_S$ alır. Demek ki $y$, @eq:lpro-set-dual programının olurlu bir çözümüdür ve değeri en çok $L$'dir (@prop:pldy-duality). O hâlde $c(I) = \sum_e p_e = H_k \sum_e y_e \le H_k L$'dir.
:::

Dual program hakkında hiçbir şey bilmeyen bir algoritma çalıştırdık. Sonra fiyatlarını, dual programa uysunlar diye bir sayıya böldük ve oran bu sayıdır. Bu ispat yoluna **dual uydurma** (dual fitting) denir.

@prop:harmonic-log gereğince $H_k \le 1 + \ln k$'dir. 1000 elemanlı bir küme en çok $7.5$ olan bir oran verir. Küçük kümeler için sınır iyidir: üç elemanlı kümeler $\frac{11}{6}$ verir. Seçimdeki eşit oranların zararı yoktur, çünkü ispat hangi kümenin alındığını söylemez. Maliyeti 0 olan kümeler önce alınır ve elemanları 0 öder.

::: example ex:lpro-town-greedy (Tek bir çalışmanın sayısı)
Kısım 10.1'deki kasabada açgözlü algoritma önce üç yeni mahalleyle 1 numaralı yeri, sonra iki mahalleyle 5'i, sonra birer mahalleyle 2 ve 6'yı alır. Bunlar dört istasyondur ve bu optimaldir. Fiyatlar a, b, c için $\frac13$, sonra e ve f için $\frac12$, d ve g için 1'dir. Teorem $4 \le \frac{11}{6} L$ der. Ama bu çalışma için daha iyisini yapabiliriz. En büyük toplamı 6 ve 7 numaralı yerler alır: $\frac12 + 1 = \frac32$. Demek ki fiyatların $\frac32$'ye bölünmüşleri olurludur ve toplamları $\frac83$'tür. Bu, her planın en az üç istasyon gerektirdiğini ispatlar ve hiçbir doğrusal program çözmedik.
:::

Açgözlü algoritmanın bir çalışması, kendi örneği için her zaman böyle bir sınır verir. Maliyeti pozitif olan kümeler üzerinden en büyük $\frac{1}{c_S} \sum_{e \in S} p_e$ oranını hesaplayın ve açgözlü maliyeti ona bölün.

::: check chk:lpro-set-cover
1. Köşelerinde ağırlıklar olan bir çizge veriliyor. Elemanlar, kümeler, $f$ ve $k$ nedir? Her köşenin derecesi 3 olan bir çizge için iki orandan hangisi daha iyidir?
2. Beş elemanlı örnekte büyük kümenin maliyeti 61 yerine 59 olsun. Açgözlü algoritma şimdi ne yapar?
3. Bütün kümelerin en çok iki elemanı var. Teorem hangi oranı verir? Bütün maliyetlerin 1 olduğu durum için çözümü kesin olarak bulan bir algoritma biliyor musunuz?
:::

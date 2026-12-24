---
title: Çarpma ilkesi
source: content/D1-discrete-mathematics/01-counting/03-rule-of-product.md
source_hash: "3d280e7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:product-tree içindeki ağaçta kombinler üç gruba ayrılır, her gömlek için bir grup, ve her grupta iki kombin vardır. Toplama ilkesi grupları toplar: $2 + 2 + 2 = 3 \cdot 2$. Bir kombin (gömlek, pantolon) ikilisidir, yani ağaç 3 gömleklik bir kümeyle 2 pantolonluk bir kümenin Kartezyen çarpımını sayar. Aynı gruplama, herhangi iki sonlu küme için işe yarar.

Ağaç daha genel bir süreci de gösterir. Önce bir seçim yapılır, sonra ikinci, sonra üçüncü. İkinci seçimin geldiği küme birinci seçime bağlı olabilir. Birinci seçime bağlı olmaması gereken şey, ikinci seçim için seçenek sayısıdır. Aşağıdaki kural bunu listelerle söyler.

::: theorem thm:product-rule (Çarpma ilkesi)
1. $A$ ve $B$ sonlu kümeler olsun. O zaman $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ olur.
2. $S$, uzunluğu $k \ge 1$ olan $(x_1, \dots, x_k)$ listelerinden oluşan boş olmayan bir sonlu küme olsun ve $n_1, \dots, n_k$ en az 0 olan tam sayılar olsun. 1'den $k$'ye kadar her $i$ için ve $S$'nin bir listesini başlatan her $(x_1, \dots, x_{i-1})$ listesi için, $(x_1, \dots, x_i)$ listesini $S$'nin bir listesinin başlangıcı yapan tam $n_i$ tane $x_i$ elemanı bulunsun. O zaman $\lvert S \rvert = n_1 n_2 \cdots n_k$ olur.
:::

::: proof
Madde 2'yi $k$ üzerinden tümevarımla ispatlayalım. $i = 1$ için $(x_1, \dots, x_{i-1})$ başlangıcı boş listedir. Boş liste $S$'nin her listesini başlatır ve $S$'nin en az bir listesi vardır.

$k = 1$ için $S$'nin listeleri, tam $n_1$ tane $x_1$ elemanı için $(x_1)$ listeleridir, dolayısıyla $\lvert S \rvert = n_1$.

$k \ge 2$ olsun ve $S'$, $S$'nin listelerinin $(x_1, \dots, x_{k-1})$ başlangıçlarından oluşan küme olsun. $S$ boş olmadığı için $S'$ de boş değildir. $S'$'nin bir listesini başlatan bir liste $S$'nin bir listesini de başlatır, bu yüzden $S'$ varsayımı $n_1, \dots, n_{k-1}$ ile sağlar. Tümevarımla $\lvert S' \rvert = n_1 \cdots n_{k-1}$ olur.

Her $p \in S'$ için $S_p$, $S$'nin $p$ ile başlayan listelerinden oluşan küme olsun. $(p, x_k) \mapsto x_k$ fonksiyonu, $S_p$'den $p$'yi tamamlayan son bileşenlerin kümesine birebir örtendir. $i = k$ için varsayıma göre bu kümenin $n_k$ elemanı vardır, dolayısıyla $\lvert S_p \rvert = n_k$. $S$'nin her listesi tek bir $S_p$ içinde, yani kendi başlangıcına ait olanın içinde yer alır. Bu yüzden $S_p$ kümeleri ayrıktır ve birleşimleri $S$'dir. Toplama ilkesi (@thm:sum-rule) şunu verir:
$$ \lvert S \rvert = \sum_{p \in S'} \lvert S_p \rvert = \lvert S' \rvert \cdot n_k = n_1 \cdots n_{k-1} n_k . $$
Madde 1, $S = A \times B$, $n_1 = \lvert A \rvert$ ve $n_2 = \lvert B \rvert$ ile $k = 2$ durumudur: her $a \in A$, $B$'nin $\lvert B \rvert$ tane $b$ elemanı için $(a, b)$ ikililerini başlatır.
:::

::: lean thm:product-rule
:::

Bu teoreme **çarpma ilkesi** (product rule) denir. Madde 2'yi bir tarif olarak okuyun. Her nesneyi $k$ adımın sonucu olarak tanımlayın. $i$. adımın ağacın her düğümünde aynı sayıda, yani $n_i$ seçeneği olduğunu kontrol edin. Sonra çarpın.

::: example ex:cnt-plates (Plakalar)
Bir plaka, A'dan Z'ye 26 harften üç harfle başlar ve 0'dan 9'a kadar basamaklardan üç basamakla devam eder. Her adımın seçenek sayısı, öncesinde ne gelirse gelsin aynıdır: her harf için 26, her basamak için 10. Bu yüzden @fig:licence-plates (a) içindeki gibi $26^3 \cdot 10^3 = 17\,576\,000$ plaka vardır. Hiçbir harf tekrarlanamıyorsa birinci harfin 26, ikincinin 25, üçüncünün 24 seçeneği vardır. İkinci harf için seçenekler kümesi birinciye bağlıdır ama sayıları bağlı değildir. Sayı, @fig:licence-plates (b) içindeki gibi $26 \cdot 25 \cdot 24 \cdot 10^3 = 15\,600\,000$ olur.
:::

::: figure fig:licence-plates {fig=d1-licence-plates width=0.9}
Üç harfli ve üç basamaklı plakalar ve her yer için seçenek sayısı. (a) Harfler tekrarlanabilir: $26^3 \cdot 10^3$ plaka. (b) Üç harf farklıdır: önceki harfler ne olursa olsun ikinci yerin 25, üçüncü yerin 24 seçeneği vardır.
:::

::: example ex:cnt-distinct-digits (Dört basamak, hepsi farklı)
1000'den 9999'a kadar kaç tam sayının dört basamağı birbirinden farklıdır? Basamakları soldan sağa seçin. İlk basamak 0 olamaz, bu yüzden 9 seçeneği vardır. İkinci basamak 0 olabilir ama ilk basamak olamaz, yani 9 seçenek. Üçüncünün 8, dördüncünün 7 seçeneği vardır. Sayı $9 \cdot 9 \cdot 8 \cdot 7 = 4536$ olur.
:::

Adımların sırası, varsayım için önemlidir. @ex:cnt-distinct-digits örneğindeki basamakları sağdan sola seçin. Son basamağın 10, sondan bir önceki basamağın 9, ondan önceki basamağın 8 seçeneği vardır. İlk basamak en sona kalır. Bu basamak önceden seçilmiş üç basamaktan farklı olmalı ve 0 olmamalıdır. Bu üç basamaktan biri 0 ise 7 seçeneği vardır, değilse 6. Çarpma ilkesi bu sıraya olduğu gibi uygulanamaz. Seçenek sayısı daha önceki bir seçime bağlıysa önce durumlara ayırın.

::: example ex:cnt-even-distinct (Çift, basamakları farklı)
100'den 999'a kadar kaç tam sayı çifttir ve üç basamağı birbirinden farklıdır? Son basamak 0, 2, 4, 6 ya da 8 olmalıdır ve ilk basamağın seçeneklerini değiştirir. Bu yüzden son basamağa göre ayırın ve toplama ilkesini kullanın. Son basamak 0 ise ilk basamağın 9, ortadakinin 8 seçeneği vardır, yani 72 sayı. Son basamak 2, 4, 6 ya da 8 ise ilk basamağın 8 seçeneği (0 olamaz, son basamak da olamaz) ve ortadakinin 8 seçeneği vardır, yani $4 \cdot 8 \cdot 8 = 256$ sayı. Toplam $72 + 256 = 328$ olur.
:::

Çarpma ilkesi ve tümleyen birlikte iyi çalışır. 100'den 999'a kadar kaç tam sayı en az bir 7 basamağı içerir? Bu aralıkta $900$ tam sayı vardır. 7 içermeyenlerin ilk basamağı, 7 dışında $1, \dots, 9$ olan 8 seçenekten gelir. Diğer iki basamak 7 içermeyen 9 seçenekten gelir, yani $8 \cdot 9 \cdot 9 = 648$. @cor:cnt-complement gereğince $900 - 648 = 252$ tam sayı 7 içerir. İlk 7'nin yerine göre doğrudan saymak mümkündür ama daha uzundur.

::: pitfall pit:cnt-order-matters (Sıra var mı, yok mu)
Bir kulüp 5 kişi arasından bir başkan ve bir sekreter seçiyor. Çarpma ilkesi $5 \cdot 4 = 20$ seçim verir, çünkü (Ayşe, Eren) listesi ile (Eren, Ayşe) listesi farklı görevler verir. Kulüp bir görev için yalnızca iki kişi seçiyorsa Ayşe ve Eren tek bir seçimdir ve sayı $20/2 = 10$ olur. Çarpma ilkesi listeleri sayar. Bölüm 2, listeleri sayıp bölerek kümeleri sayar.
:::

::: pitfall pit:cnt-varying-options (Sayısı değişen seçenekler)
“Üç basamağın her biri için 10 seçenek var, 0 ile başlayanlar çıkarılır” düşüncesi $10^3 - 10^2 = 900$ üç basamaklı sayıya götürür ve bu doğrudur. @ex:cnt-even-distinct örneğine aynı türden bir yama yapmak ise kolayca yanlış olur. Bir adımdaki seçenek sayısı daha önceki bir adıma bağlıysa ya adımları başka bir sırayla seçin ya da her durumun sayıları sabit olana kadar durumlara ayırın.
:::

::: check chk:cnt-product
1. Bir parola, A'dan Z'ye iki harfle başlar ve dört basamakla devam eder. Kaç parola vardır?
2. 100'den 999'a kadar kaç tam sayının üç basamağı da tek sayıdır?
3. $10 \cdot 9 \cdot 8 = 720$ sayısı, 100'den 999'a kadar üç farklı basamaklı tam sayıların sayısı neden değildir? Doğru sayıyı bulun.
:::

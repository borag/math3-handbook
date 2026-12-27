---
title: 1941 sanısı ve ispatı
source: content/T8-diophantine-approximation/11-metric-approximation/04-dmet-koukoulopoulos-maynard.md
source_hash: "b280fac6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:dmet-counterexample örneğinde $\varphi(q)/q$ çarpanlı toplam yakınsar. Duffin ve Schaeffer tek engelin bu olduğu sanısını ortaya attı. Onların sanısı olan **Duffin-Schaeffer sanısı** (Duffin-Schaeffer conjecture) neredeyse seksen yıl boyunca çözülmemiş kaldı. Şimdi bir teoremdir.

::: theorem thm:dmet-koukoulopoulos-maynard (Koukoulopoulos ve Maynard, ispatsız) {lean="none: the proof is not in Mathlib"}
$\psi \geq 0$ herhangi bir fonksiyon olsun. O zaman $\operatorname{leb}(W(\psi)) = 1$ olur, eğer $\sum_q\psi(q)\frac{\varphi(q)}q = \infty$ ise; ve $\operatorname{leb}(W(\psi)) = 0$ olur, eğer bu toplam sonluysa.
:::

Yakınsak yarı @prop:dmet-convergence ile verilir. Iraksak yarı, 2020 tarihli **Koukoulopoulos-Maynard teoremi**dir (Koukoulopoulos-Maynard theorem) [@koukoulopoulosmaynard2020]. Onu ispatlamıyoruz ve bu cildin hiçbir ispatı onu kullanmaz. Planı şöyledir.

1. Önceki kısımdaki gibi $\psi \leq \frac12$ alınabilir ve @thm:dmet-gallagher gereğince pozitif bir ölçü yeterlidir. $\operatorname{leb}(A_q)$ değerlerinin toplamının $1$ ile $2$ arasında olduğu bir $X \leq q \leq Y$ aralığına bakın. Bu aralık üzerinde $\sum\sum\operatorname{leb}(A_q \cap A_r)$ toplamını bir sabitle sınırlamak yeterlidir.
2. @lem:dmet-overlap içindekinden daha ince bir sayım, ikililerin çoğu için $\varphi(q)/q$ ve $\varphi(r)/r$ çarpanlarını verir. Kötü bir ikilinin iki özelliği vardır. $\gcd(q, r)$ sayısı büyüktür: $q\psi(r)$ ile $r\psi(q)$ sayılarının büyük olanı ondan çok daha büyük değildir. Ayrıca $qr/\gcd(q, r)^2$ sayısının birçok küçük asal böleni vardır.
3. İkili kötüyse $q$ ile $r$'yi bir ayrıtla birleştirin. Bu çizgenin az ayrıtı olduğunu göstermek gerekir. Çok ayrıtı olduğunu varsayalım. O zaman birçok sayı ikilisinin büyük bir ortak böleni vardır. Soru, bunun bir nedeni olmasının gerekip gerekmediğidir: $q$ sayılarının birçoğunu bölen sabit ve büyük bir sayı.
4. Birbiri ardına her $p$ asalı için daha küçük bir çizgeye geçin. Bu çizgede $p$'nin üssü bir taraftaki bütün $q$ sayıları için aynıdır, öbür taraftaki bütün $r$ sayıları için de aynıdır. Adım, bir nicelik azalmayacak biçimde atılır: bu nicelik ayrıtların yoğunluğunu, iki tarafın ölçülerini ve $p$ asalından gelen kazancı tartar. Bütün asallar bitince ortak bölen sabitlenmiştir ve çizge o kadar yoğundur ki sayıların büyüklükleri $qr/\gcd(q, r)^2$ içindeki birçok küçük asalla çelişir.

@fig:dmet-gcd-graph küçük bir aralık için böyle bir çizgeyi gösterir.

::: figure fig:dmet-gcd-graph {fig=t8-dmet-gcd-graph width=0.72}
$2$ ile $60$ arasındaki sayılar ve $\psi = \frac18$ için büyük örtüşmelerin çizgesi. $\operatorname{leb}(A_q \cap A_r)$ ölçülerin çarpımının en az iki katıysa bir ayrıt $q$ ile $r$'yi birleştirir. $34$ ayrıt vardır. Kesikli çizilen altı ayrıt aralarında asal sayıları birleştirir. Ayrıtı olmayan sayılar gösterilmemiştir.
:::

$34$ ikilinin $28$ tanesinde iki sayının $1$'den büyük bir ortak böleni vardır ve hiçbir ayrıt iki asalı birleştirmez.

## Birden çok sayı

$n \geq 2$ olsun. Bir $\xi \in [0, 1)^n$ noktası için, hepsi $q$ ile aralarında asal olan $a_1, \dots, a_n$ tam sayılarıyla her $i$ için $\lvert\xi_i - \frac{a_i}q\rvert < \frac{\psi(q)}q$ koşulunu sağlayan sonsuz çoklukta $q$ isteyin. $q$ için kümeler artık $A_q$ kümesinin $n$ kopyasının çarpımlarıdır. $\varphi(q)/q$ çarpanı ölçüde $n$ kez geçer ve bu, büyük örtüşmelere karşı yardımcı olur.

::: theorem thm:dmet-pollington-vaughan (Pollington ve Vaughan, ispatsız) {lean="none: the proof is not in Mathlib"}
$n \geq 2$ ve $\psi \geq 0$ olsun. Bu noktaların kümesinin ölçüsü, $\sum_q\bigl(\psi(q)\frac{\varphi(q)}q\bigr)^n = \infty$ ise $1$, bu toplam sonluysa $0$ olur.
:::

Bu sonuç 1990 tarihlidir [@pollingtonvaughan1990], yani $n = 1$ durumundan otuz yıl öncedir.

Kaydırmalı bir biçim de vardır. $\gamma$ sabit bir gerçek sayı olsun ve $\lVert q\xi - \gamma\rVert < \psi(q)$ koşulunu isteyin; burada $q\xi - \gamma$ sayısına en yakın tam sayının $q$ ile aralarında asal olması gerekmez. Zayıf homojen olmayan sanı, $\sum_q\psi(q)\varphi(q)/q$ ıraksaksa hemen hemen her $\xi$ için sonsuz çoklukta çözüm olduğunu söyler. $\gamma = 0$ için bu, @thm:dmet-koukoulopoulos-maynard teoreminden çıkar. $\gamma \neq 0$ için, bildiğimiz hakemli literatürde 2026-12-25 tarihinde çözülmemiştir. Beresnevich, Hauke ve Velani'nin 2024 tarihli bir ön baskıda rasyonel $\gamma$ için bir ispatı vardır [@beresnevichhaukevelani2024]. 25 Eylül 2026 tarihli bir ön baskı her $\gamma$ için bir ispat iddia eder [@openai2026duffin]; bu ön baskı hakemli değildir ve burada hiçbir şey ona dayanmaz.

“Zayıf” sözcüğünün bir nedeni vardır. Tam sayının $q$ ile aralarında asal olması gerekiyorsa önerme daha güçlüdür. 23 Aralık 2026 tarihli bir ön baskı, her $\gamma \neq 0$ için, daha güçlü önermenin yanlış olduğu bir $\psi$ fonksiyonu bulunduğunu iddia eder [@hauketreuer2026]. Bu ön baskı hakemli değildir.

::: check chk:dmet-koukoulopoulos-maynard
1. @thm:dmet-koukoulopoulos-maynard teoreminin hangi yarısının bu bölümde bir ispatı vardır?
2. $q$ sayısı en az bir $j$ için ilk $j$ asalın çarpımıysa $\psi(q) = \frac12$, değilse $\psi(q) = 0$ olsun. @thm:dmet-duffin-schaeffer uygulanabilir mi?
3. Sonsuz çoklukta $q$ için $\psi(q) = \frac12$ olsun. Bunların arasından sonsuz çoklukta $q$ için $\varphi(q)/q \geq \frac1{10}$ ise $\operatorname{leb}(W(\psi)) = 1$ olduğunu gösterin.
:::

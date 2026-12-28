---
title: "En büyük değer"
source: content/C7-combinatorial-optimization/09-submodular-functions/08-subm-maximization.md
source_hash: "acd0fa51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mağaza zinciri iki dükkân açabilir. A dükkânı 1 ve 2, B dükkânı 1 ve 3, C dükkânı 2 ve 4 numaralı bloklara hizmet ederdi. Hangi iki dükkân en çok bloka hizmet eder? Zincir önce en iyi dükkânı alır. Üçü de iki bloka hizmet eder, dolayısıyla bu A olsun. O zaman B ve C'nin her biri bir blok ekler ve sonuç üç bloktur. Ama B ve C birlikte dört blokun hepsine hizmet eder. Açgözlü seçim optimumun $\tfrac34$'üne ulaşır.

Bu kötü şans mıdır, yoksa daha kötüsü de olabilir mi? Genel olarak $f$, $f(\emptyset) = 0$ olan monoton alt modüler bir fonksiyon ve $k \ge 1$ bir tam sayı olsun. En çok $k$ elemanlı ve değeri en büyük olan bir küme arıyoruz. Hizmet edilen blokların sayısı @ex:subm-families gereğince böyle bir fonksiyondur. Her alt modüler fonksiyon için en küçük değeri hızlı bulabiliriz. En büyük değer ise başka bir konudur.

::: proposition prop:subm-coverage-hard (Kapsama zordur) {lean="none: needs the NP-completeness of the vertex cover problem"}
Sonlu $C_1, \dots, C_n$ kümeleri ile $k$ ve $t$ tam sayıları verildiğinde, kümelerden birleşiminin en az $t$ elemanı olan $k$ tanesi var mıdır? Bu karar problemi [[np-complete|NP-tamdır]].
:::

::: proof
Problem NP'dedir, çünkü $k$ küme, sayarak kontrol ettiğimiz bir sertifikadır. @cor:ckl-clique-cover gereğince NP-tam olan köşe örtüsü problemini ona indirgiyoruz. Köşeleri $1, \dots, n$ olan bir $G$ çizgesi ve bir $k \le n$ sayısı verilsin. $C_v$, bir ucu $v$ olan ayrıtların kümesi ve $t = \lvert E(G) \rvert$ olsun. O zaman $k$ kümenin birleşiminin ancak ve ancak her ayrıtın karşılık gelen $k$ köşe arasında bir ucu varsa $t$ elemanı vardır. Bu, onların bir köşe örtüsü olduğunu söyler.
:::

Bu yüzden Kısım 1.6'daki gibi, optimumun ispatlanmış bir payına ulaşan bir küme isteriz. *Açgözlü seçim* $S_0 = \emptyset$ ile başlar. $i$ numaralı adımda $S_{i-1}$'e, $f(S_{i-1} + e)$'si en büyük olan bir $e \notin S_{i-1}$ elemanı ekler ve sonuca $S_i$ der. $k$ adımdan sonra ya da hiçbir eleman kalmadıysa daha önce durur.

::: theorem thm:subm-greedy-max (Nemhauser, Wolsey ve Fisher: açgözlü seçim) {lean="none: not in Mathlib; checked by the Go tests"}
$f$, $E$'nin alt kümeleri üzerinde, $f(\emptyset) = 0$ olan monoton alt modüler bir fonksiyon ve $\lvert E \rvert = n$ olsun. $1 \le k \le n$ ve $\operatorname{opt}$, $\lvert S \rvert \le k$ olan en büyük $f(S)$ olsun. Açgözlü seçim şunu sağlar:
$$ \operatorname{opt} - f(S_i) \le \Bigl( 1 - \frac1k \Bigr)^i \operatorname{opt} \qquad (0 \le i \le k) . $$ {#eq:subm-greedy-rate}
Özellikle $f(S_k) \ge \bigl( 1 - (1 - \tfrac1k)^k \bigr) \operatorname{opt} \ge (1 - \tfrac1e) \operatorname{opt}$'tur. Seçim en çok $kn$ soru sorar ve her soru için sabit sayıda başka adım yapar.
:::

::: proof
$O$, $\lvert O \rvert \le k$ ve $f(O) = \operatorname{opt}$ olan bir küme olsun. $o_1, \dots, o_m$, $O \setminus S_i$'nin elemanları olsun; o hâlde $m \le k$'dir. $f$ monoton olduğundan $f(O) \le f(S_i \cup O)$'dur. $S_i$'ye $o_1, \dots, o_m$ elemanlarını birer birer ekleyin. @prop:subm-diminishing gereğince $o_j$'nin ek değeri, en çok daha küçük olan $S_i$ kümesi için ek değeri kadardır. $i < k$ için bu da açgözlü seçim gereğince en çok $f(S_{i+1}) - f(S_i)$'dir. Demek ki
$$ \operatorname{opt} \le f(S_i) + \sum_{j=1}^{m} \bigl( f(S_i + o_j) - f(S_i) \bigr) \le f(S_i) + k \bigl( f(S_{i+1}) - f(S_i) \bigr) . $$ {#eq:subm-greedy-step}
Son adım $f(S_{i+1}) - f(S_i) \ge 0$ olduğunu kullanır. $d_i = \operatorname{opt} - f(S_i)$ olsun. O zaman @eq:subm-greedy-step $d_i \le k (d_i - d_{i+1})$ der, dolayısıyla $d_{i+1} \le (1 - \tfrac1k) d_i$'dir. $d_0 = \operatorname{opt}$ ile bu, @eq:subm-greedy-rate eşitsizliğini verir. $1 + t \le e^t$'de $t = -\tfrac1k$ alınca $(1 - \tfrac1k)^k \le e^{-1}$ elde ederiz.

Her birinde en çok $n$ soru olan en çok $k$ adım vardır. Her cevabı o ana kadarki en iyisiyle karşılaştırırız. Demek ki seçim durur.
:::

$k = 2$ için sınır $1 - \tfrac14 = \tfrac34$'tür ve üç dükkânlı zincir ona ulaşır. $k$ büyüdükçe sınır $1 - \tfrac1e = 0.632\dots$'ye doğru düşer. @fig:subm-greedy-max açgözlü seçimin sınırından çok daha iyi olduğu bir örnek gösterir.

::: figure fig:subm-greedy-max {fig=c7-subm-greedy-max width=0.8}
Optimumun $i$ adımdan sonra hâlâ eksik olan payı. Düz çizgi, Kısım 9.9'daki on yer için $k = 6$ ile açgözlü seçimdir. Kesikli çizgi $(5/6)^i$ sınırı, noktalı çizgi ise $1/e$ yüksekliğidir.
:::

İspat, açgözlü seçimin her adımda *en iyi* elemanı bulmasını gerektirmez. Her adım en iyi ek değerin en az $\alpha$ katına ulaşıyorsa @eq:subm-greedy-step içinde $k$'nin yerinde $k/\alpha$ vardır ve sonuç $1 - e^{-\alpha}$ olur. Bu, değerler kestirimlerden geliyorsa işe yarar.

## Başka bir algoritma daha iyisini yapabilir mi?

Üç cevabı kaynaklarıyla ifade ediyoruz; bu cildin hiçbir ispatı onları kullanmaz.

- *Sorular için.* Nemhauser ve Wolsey 1978'de, $f$ hakkında yalnızca polinom sayıda soru soran bütün yöntemler için $1 - \tfrac1e$'nin olabilecek en iyi çarpan olduğunu ispatladı [@nemhauserwolsey1978].
- *Verilmiş kümeler için.* Bir kapsama probleminde yalnızca cevapları değil, kümeleri de görürüz. Ama burada da, $\mathrm{P} \neq \mathrm{NP}$ ise, hiçbir $\varepsilon > 0$ için polinom zamanlı bir algoritma $1 - \tfrac1e + \varepsilon$'a ulaşamaz. Feige bunu 1998'de ispatladı [@feige1998].
- *Monoton olmayanlar.* Kesimler için ve monoton olmayan başka $f \ge 0$'lar için, *bütün* alt kümeler üzerinden en iyi küme zaten bir problemdir. Her elemanı $\tfrac12$ olasılıkla alan rastgele bir küme ortalama olarak optimumun en az $\tfrac14$'üne ulaşır (@exr:subm-random-quarter). Feige, Mirrokni ve Vondrák bunu ispatladı ve $\tfrac12$'nin üzerindeki bir çarpanın üstel sayıda soru gerektirdiğini gösterdi [@feigemirrokni2011]. $\tfrac12$ çarpanının kendisi mümkündür ve Buchbinder ile Feldman ona rastgele sayılar olmadan ulaşır [@buchbinderfeldman2018].

Kısım 1.6'daki zor problem buraya uyar. Bir köşe örtüsü bütün ayrıtlara değen az sayıda köşe, kapsama ise az sayıda köşeyle çok sayıda ayrıt ister. Sabit bir $k$ sayısı tek yararlı sınır değildir: elemanların maliyetleri ve bir bütçe varsa, küçük bir değişiklikle açgözlü seçimin yine sabit bir çarpanı olur (@exr:subm-costs).

::: check chk:subm-maximization
1. $k = 3$ için açgözlü seçim 19 değerine ulaştı. Teoreme göre olabilecek en büyük optimum nedir?
2. $f$, elemanları en az 0 olan modüler bir fonksiyon olsun. Açgözlü seçim ne kadar iyidir?
3. $f$ monoton değilse ispattaki hangi eşitsizlik geçersiz olur?
4. $f$, rankı $r$ olan bir matroidin rank fonksiyonu ve $k = r$ olsun. Açgözlü seçim ne bulur?
:::

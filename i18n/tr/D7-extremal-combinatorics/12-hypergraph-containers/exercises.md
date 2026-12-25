---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/12-hypergraph-containers/exercises.md
source_hash: "5c7eeffa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hcon-two-densities {level=1}
$m_2(K_{3,3})$ ve $m_2(K_5)$ değerlerini hesaplayın. Öz alt çizgeleri unutmayın. Bu çizgelere hangi $n^{-1/m_2(H)}$ kuvvetleri karşılık gelir?
:::

::: exercise exr:hcon-four-cycles {level=1}
$n \ge 5$ olsun. $\mathcal{C}_n$, köşeleri $[n]$ içindeki ikililer, ayrıtları da $K_n$ içindeki 4-döngülerin ayrıt kümeleri olan 4-düzgün hiperçizge olsun.

1. Kaç köşesi ve kaç ayrıtı vardır?
2. $\Delta_1, \Delta_2, \Delta_3$ ve $\Delta_4$ değerlerini hesaplayın.
3. @eq:hcon-condition koşulunun $\ell = 1$ için izin verdiği en büyük $r$ kaçtır?
:::

::: exercise exr:hcon-maximal-five {level=1}
$G$, beş köşeli üçgensiz bir çizge olsun ve her yeni ayrıt bir üçgen oluştursun.

1. $G$'nin bir 5-döngü ya da bir tam iki parçalı çizge olduğunu gösterin.
2. $[5]$ köşe kümesi üzerinde böyle kaç çizge vardır?
:::

::: exercise exr:hcon-sum-free-four {level=1}
$[4]$ kümesinin bütün toplamsız alt kümelerini listeleyin. Bunlardan hangileri daha büyük bir toplamsız alt kümenin içinde değildir?
:::

::: exercise exr:hcon-path-seven {level=2}
@alg:hcon-graph-container algoritmasını $R = 3$ ile, köşeleri bu sırayla $1, 2, \dots, 7$ olan yol üzerinde çalıştırın.

1. $S(I)$ ve $A(I)$ kümelerini $I = \{2, 5, 7\}$ için ve $I = \{1, 3, 7\}$ için bulun.
2. Bütün parmak izlerinin listesini $A(I)$ kümeleriyle birlikte yapın. Her birine kaç bağımsız küme karşılık gelir?
:::

::: exercise exr:hcon-same-fingerprint {level=2}
$G$, köşeleri sıralanmış bir çizge ve $R \ge 0$ olsun.

1. $I$ bir bağımsız küme, $S = S(I)$ ve $A = A(I)$ de @alg:hcon-graph-container içindeki gibi olsun. Parmak izi $S$ olan bağımsız kümelerin tam olarak $S \cup T$ kümeleri olduğunu gösterin; burada $T$, $A$'nın bağımsız bir alt kümesidir. @ex:hcon-cycle içindeki tablonun sayılarını bununla kontrol edin.
2. Adım 3'ü değiştiriyoruz. En büyük dereceli köşelerden bazıları $I$ içindeyse bunların ilkini alın. Değilse en büyük dereceli ilk köşeyi alın. Artık seçim $I$'ya bağlıdır. Parmak izi aynı olan iki bağımsız kümenin kapsayıcısının yine de aynı olduğunu gösterin. (Algoritmaya $I$ yerine $S$ verirsek hangi köşeyi alır?)
:::

::: exercise exr:hcon-regular {level=2}
$G$, her köşesinin derecesi $d \ge 1$ olan $n$ köşeli bir çizge ve $0 < \varepsilon \le 1$ olsun.

1. Her $U$ köşe kümesi için $2 e(G[U]) \ge d (2 \lvert U \rvert - n)$ olduğunu gösterin.
2. @alg:hcon-graph-container algoritmasını $R = (1 + \varepsilon) \frac n2$ ile kullanın. Her parmak izinin en çok $\frac{n}{\varepsilon d}$ elemanı olduğunu gösterin.
3. $G$'nin bağımsız kümelerinin sayısının en çok $2^{(1/2 + \eta(d)) n}$ olduğu sonucunu çıkarın; burada $\eta(d)$, $n$'ye ya da $G$'ye bağlı değildir ve $d \to \infty$ iken $\eta(d) \to 0$ olur.
4. $2d$, $n$'yi bölsün. En az $2^{n/2}$ bağımsız kümesi olan bir çizge bulun.
:::

::: exercise exr:hcon-few-triangles {level=2}
$W$, 1000 köşeli ve en çok $10^6$ üçgeni olan bir çizge olsun.

1. $W$'nin $245\,000$ ayrıtı olsun. En çok $11\,000$ ayrıttan oluşan uygun bir kümeyi silersek $W$'nin iki parçalı hâle geldiğini gösterin.
2. @lem:tstb-far gereğince $W$'nin en çok kaç ayrıtı olabilir?
3. $K_{1000}$ çizgesinin $\binom{1000}{3}$ üçgeni vardır. $10^6$ bunların ne kadarıdır?
:::

::: exercise exr:hcon-lower-bound {level=2}
Sabit bir çizgenin alt çizgeleri $F_n(K_3) \ge 2^{\lfloor n^2/4 \rfloor}$ alt sınırını verir. Şimdi Turán çizgesine izomorf olan bütün çizgeleri kullanıyoruz.

1. $n \ge 4$ için $A \cup B = [n]$, $\lvert A \rvert = \lfloor n/2 \rfloor$ olan bir bölüntü olsun. $A$'daki bir köşe ile $B$'deki bir köşeden oluşan her ikiliyi $\frac12$ olasılıkla ve bağımsız olarak birleştirin. Çizgenin, $n \to \infty$ iken 1'e yakınsayan bir olasılıkla bağlantılı olduğunu gösterin. ($A$'daki iki köşenin ne zaman ortak bir komşusu vardır?)
2. $F_n(K_3) \ge \big( \frac12 - o(1) \big) \binom{n}{\lfloor n/2 \rfloor} 2^{\lfloor n^2/4 \rfloor}$ sonucunu çıkarın.
3. Bu neden @thm:hcon-count ile çelişmez?
:::

::: exercise exr:hcon-density {level=2}
$H$, döngü içeren bir çizge olsun.

1. $m_2(H) > 1$ olduğunu gösterin.
2. $m_2(H) > \frac{e(H)}{v(H)}$ olduğunu gösterin ve $H$'nin en az bir köşeli her $F$ alt çizgesi için $m_2(H) > \frac{e(F)}{v(F)}$ olduğu sonucunu çıkarın.
3. Bu, $n^{-1/m_2(H)}$ yoğunluğu ve $H$'nin bir kopyasının $G(n, p)$ içinde bulunma eşiği (@thm:gnp-subgraph-threshold) hakkında ne söyler?
4. En az bir ayrıtı ve en az üç köşesi olan hangi $H$ çizgeleri için $m_2(H) < \frac{e(H)}{v(H)}$ olur?
:::

::: exercise exr:hcon-progression-degrees {level=2}
$k \ge 3$ ve $n \ge 4(k-1)$ olsun. $\mathcal{P}$, köşe kümesi $[n]$ olan ve ayrıtları $d \ge 1$ olmak üzere $\{a, a + d, \dots, a + (k-1) d\} \subseteq [n]$ aritmetik dizileri olan $k$-düzgün hiperçizge olsun.

1. $e(\mathcal{P}) \ge \frac{n^2}{4(k-1)}$ olduğunu gösterin.
2. $\Delta_1(\mathcal{P}) \le 2n$ olduğunu ve $2 \le \ell \le k$ için $\Delta_\ell(\mathcal{P}) \le \binom k2$ olduğunu gösterin.
3. $n \ge 8(k-1)$ olsun. @eq:hcon-condition koşulunun $r = \big\lfloor \frac{n}{8(k-1)} \big\rfloor$ ve $b = \big\lceil k^2 n^{1 - 1/(k-1)} \big\rceil$ için sağlandığını gösterin.
:::

::: exercise exr:hcon-count-containers {level=2}
@thm:hcon-random-turan için daha kısa bir ispat, $S$'nin $G(n, p)$ içinde olduğunu kullanmaz. Bu ispat, her kapsayıcı için $\exp \big( {-\frac{\varepsilon^2}{20} p \binom n2} \big)$ olasılığıyla, birleşim sınırını bütün kapsayıcılar üzerinden alır. Bu ispat hangi $p$ değerleri için işler? Teoremle karşılaştırın.
:::

::: exercise exr:hcon-two-uniform {level=3}
$G$, her köşesinin derecesi $d \ge 1$ olan $N$ köşeli bir çizge olsun. Bu, 2-düzgün bir hiperçizgedir.

1. @lem:hcon-container içindeki $b$ ve $r$'yi, $r$ olabildiğince büyük ve ardından $b$ olabildiğince küçük olacak şekilde seçin. Lemma ne verir?
2. Lemma yerine @alg:hcon-graph-container algoritmasını $R = \frac34 N$ ile kullanın. (@exr:hcon-regular alıştırmasının 1. maddesi yardımcı olur.) Parmak izi ve kapsayıcı için hangi sınırları elde edersiniz?
3. Lemmanın $k = 2$ için ilk turu ile @alg:hcon-graph-container arasındaki temel fark nedir? Lemmanın ispatının hangi parçasının @sec:hcon-graphs kısmında bir karşılığı yoktur?
:::

::: exercise exr:hcon-k2t {level=3}
$t \ge 2$ sabit olsun. $[n]$ üzerinde $K_{2,t}$ alt çizgesi içermeyen en çok $2^{C n^{3/2}}$ çizge olduğunu gösterin; burada $C$ yalnızca $t$'ye bağlıdır. @thm:hcon-c4-free ispatını aynı adlarla izleyin. @thm:tur-kst gereğince, $t$'ye bağlı bir $c_0$ sabitiyle $d \le c_0 \sqrt m$ olur ve önceki gibi, büyük $m$ için yalnızca $d > \sqrt m/\log(m+1)$ durumu önemlidir. $D = d - 1$ olsun.

1. $I$'nın hiçbir $t$ elemanının $F_m$ içinde ortak bir komşusu olmadığını gösterin. Ayrıca $F_m$'nin $\ell \ge 2$ köşesinin en çok $t - 1$ ortak komşusu olduğunu gösterin.
2. $U$, $F_m$'nin $u \ge 2tm/D$ köşesinden oluşan bir küme ve $w = \lfloor Du/(2m) \rfloor$ olsun. Her $x \in U$ için $F_m$ içinde $D$ komşu seçin. Her $z$ köşesi için $U_z$, $z$'yi seçmiş olan bütün $x \in U$ köşelerinin kümesi olsun. $U_z$'yi, tam $w$ elemanlı bloklara ve $w$'den az elemanlı bir artığa ayırın. En az $\frac{Du}{2w}$ blok olduğunu gösterin.
3. $\mathcal{H}$, $U$ üzerinde, ayrıtları blokların $t$ elemanlı bütün alt kümeleri olan $t$-düzgün hiperçizge olsun. $\mathcal{H}$'nin en az $\frac{Du}{2t} \binom{w-1}{t-1}$ ayrıtı olduğunu, $\Delta_1(\mathcal{H}) \le D \binom{w-1}{t-1}$ olduğunu ve $\ell \ge 2$ için $\Delta_\ell(\mathcal{H}) \le (t-1) \binom{w-\ell}{t-\ell}$ olduğunu gösterin.
4. @lem:hcon-container lemmasını $r = \lfloor \frac{u}{2t} \rfloor$ ile, $2tm/D$'den az köşe kalana kadar tekrar tekrar kullanın. Bir $\gamma > 0$ sabiti ve bütün büyük $m$ için, bütün parmak izlerinin birlikte en çok $m^{1/2 - \gamma}$ elemanı olduğunu gösterin.
5. İspatı tamamlayın.
:::

::: exercise exr:hcon-random-progressions {level=3}
$0 < \delta \le 1$ olsun. Bu alıştırma, şu özelliği taşıyan bir $C$ sabitinin var olduğunu gösterir. $C n^{-1/2} \le p \le 1$ ise, $[n]$'nin $p$ yoğunluklu rastgele bir $V_p$ alt kümesi, 1'e yakınsayan bir olasılıkla şöyledir: en az $\delta p n$ elemanlı her parçası üç terimli bir aritmetik dizi içerir. $\eta = \frac{\delta}{4}$ olsun.

1. @cor:rmvl-roth gereğince öyle bir $M$ sayısı vardır ki $[M]$'nin en az $\frac{\eta}{4} M$ elemanlı her alt kümesi üç terimli bir aritmetik dizi içerir. $A \subseteq [n]$ kümesinin en az $\eta n$ elemanı olsun. $d \ge 1$ için bütün $Q = \{a, a + d, \dots, a + (M-1)d\} \subseteq [n]$ aritmetik dizilerine bakın. $d \le \frac{\eta n}{4M}$ için bunların en az $\frac{\eta n}{4}$ tanesinin $A$'nın en az $\frac \eta4 M$ elemanını içerdiğini gösterin.
2. $n \ge 4M/\eta$ için $A$ kümesinin en az $c n^2$ tane üç terimli aritmetik dizi içerdiği sonucunu çıkarın; burada $c = \frac{\eta^2}{32 M^3}$.
3. $[n]$ içindeki üç terimli bütün aritmetik dizilerin hiperçizgesinin dereceleri için sınırlar hesaplayın ve @cor:hcon-iterate sonucunu kullanın.
4. İspatı @lem:hcon-union ile tamamlayın.
:::

::: exercise exr:hcon-two-colors {level=3}
Şu özelliği taşıyan bir $C$ sabitinin var olduğunu gösterin. $C n^{-1/2} \le p \le 1$ ise, 1'e yakınsayan bir olasılıkla, $G(n, p)$'nin ayrıtlarının iki renkle her boyamasında üç ayrıtı aynı renkte olan bir üçgen vardır. @thm:hcon-containers teoremini üçgen için $\varepsilon = \frac{1}{1000}$ ile kullanın ve $K$ onun sabiti olsun.

1. $W_1$ ve $W_2$, $[n]$ üzerinde, her birinin $\varepsilon n^3$'ten az üçgeni olan çizgeler olsun ve $D$, $[n]$ içindeki ikililerden bu çizgelerin hiçbirinde olmayanların kümesi olsun. Bütün büyük $n$ için $\lvert D \rvert \ge \frac{n^2}{60}$ olduğunu gösterin. ($K_6$'nın ayrıtlarının iki renkle her boyamasında aynı renkte bir üçgen vardır.)
2. $G(n, p)$'nin aynı renkte üçgen içermeyen bir boyaması olduğunu varsayın. İki renk sınıfının $S_1$, $S_2$ parmak izleri ve bunların kapsayıcılarının $D$ kümesi için ne çıkar?
3. Şunları gösterin: böyle bir boyamanın olasılığı en çok şu kadardır:
$$ e^{-p n^2/60} \sum_{s \le 2 K n^{3/2}} \binom{\binom n2}{s} (3p)^s , $$
ve bu, uygun bir $C$ için 0'a yakınsar.
:::

::: exercise exr:hcon-explicit {level=4 source=baloghmorris2018}
$0 < \varepsilon \le 1$ olsun. Bu alıştırma, @thm:hcon-random-turan içinde üçgen için bir $C$ sayısı verir: $C n^{-1/2} \le p \le 1$ ise, burada $C = 3 \cdot 10^9/\varepsilon^4$, 1'e yakınsayan bir olasılıkla $G(n, p)$'nin her üçgensiz alt çizgesinin en çok $\big( \frac12 + \varepsilon \big) p \binom n2$ ayrıtı vardır. $N = \binom n2$ ve $\varepsilon' = \frac{\varepsilon}{100}$ olsun.

1. @cor:hcon-iterate sonucunu @ex:hcon-triangles içindeki $\mathcal{T}_n$ hiperçizgesi için $E = \varepsilon' n^3$, $r = \lfloor \varepsilon' n^2 \rfloor$ ve $b = \lceil n^{3/2} \rceil$ ile kullanın. Büyük $n$ için parmak izlerinin en çok $K n^{3/2}$ elemanı olduğunu gösterin; burada $K = 100 \cdot 2^{14}/\varepsilon$.
2. @lem:tstb-far ile, $n \ge 6/\varepsilon$ için her kapsayıcının en çok $\big( \frac12 + \frac \varepsilon4 \big) N$ ayrıtı olduğunu gösterin.
3. $S$, $s$ ayrıtlı bir parmak izi olsun ve $P_S$, $G(n, p)$'nin, parmak izi $S$ olan ve en az $\big( \frac12 + \varepsilon \big) p N$ ayrıtı bulunan üçgensiz bir çizge içermesi olasılığı olsun. $s \le \frac{\varepsilon}{4} pN$ olduğunu varsayın. $P_S \le p^s e^{-\varepsilon^2 p N/20}$ olduğunu gösterin.
4. $q = K n^{3/2}$ olsun. $n \ge 2$ ve $p \ge C n^{-1/2}$ için, $\lambda = \frac{\varepsilon^3}{400}$ olmak üzere $q \le \lambda p N$ olduğunu gösterin. Sonra $\sum_{s \le q} \binom Ns p^s \le \big( \frac e\lambda \big)^{\lambda p N}$ olduğunu gösterin.
5. İspatı tamamlayın.
:::

::: exercise exr:hcon-count-sum-free {level=2 compute=true}
$s(n)$, $[n]$'nin toplamsız alt kümelerinin sayısı olsun.

1. $0 \le n \le 24$ için $s(n)$'yi bulan bir program yazın.
2. $s(n)/2^{n/2}$ oranına bakın. Çift $n$ için ve tek $n$ için değerler nasıl davranıyor?
3. Tek $n$ için neden $s(n) \ge s(n-1) + 2^{\lfloor n/2 \rfloor}$ olur?
:::

::: exercise exr:hcon-lean-path {level=2 lean=true}
Lean'de Mathlib ile ifade edin ve ispatlayın: 5 köşeli yolun tam 13 bağımsız kümesi vardır. `SimpleGraph.pathGraph` ve `SimpleGraph.IsIndepSet` kullanın ve köşelerin $2^5 = 32$ alt kümesine çekirdeğin bakmasını sağlayın.
:::

## Konuşalım

- Bir kapsayıcının birkaç üçgen içermesine izin verilir ve kısa listeyi mümkün kılan budur. Matematikte başka nerede küçük bir hataya izin verdiğimizde bir problem kolaylaşır?
- *Öğretin.* @fig:hcon-graph-algorithm içindeki oyunu bir grupla oynayın. Bir kişi 8-döngünün bir bağımsız kümesini gizler. Ötekiler köşeleri sorar ve her zaman en çok açık komşusu olan bir köşeyi sorarlar. En çok dört köşe açık kalana kadar kaç “evet” cevabına ihtiyaç duyarlar? Sonra bir kişi yalnızca cevabı “evet” olan köşeleri yazsın ve başka bir grup kapsayıcıyı bunlardan bulsun.
- Proje: @alg:hcon-round için bir program yazın ve onu $[n]$ içindeki $\{x, y, x+y\}$ üçlüleri için çalıştırın. İspat, dışarıda bırakılan parça için $\delta = 2^{-k(k+1)}$ sınırını kullanır. Çalıştırmalarınızda bu parça ne kadar büyük ve ispatın hangi adımı en çok kaybettiriyor?

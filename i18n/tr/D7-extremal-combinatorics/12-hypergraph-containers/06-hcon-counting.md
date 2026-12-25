---
title: Sayma ve tipik yapı
source: content/D7-extremal-combinatorics/12-hypergraph-containers/06-hcon-counting.md
source_hash: "dce1fd14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## H içermeyen çizgelerin sayısı

Artık @sec:hcon-opening kısmındaki soruyu, üstelik yalnız üçgenler için değil, yanıtlayabiliriz. Ayrıtı olmayan bir $H$ çizgesi ilginç değildir: $n \ge v(H)$ için $[n]$ üzerindeki her çizge onu içerir.

::: theorem thm:hcon-count ($H$ içermeyen çizgelerin sayısı)
$H$ en az bir ayrıtı olan bir çizge olsun ve $F_n(H)$, $[n]$ üzerindeki $H$ içermeyen çizgelerin sayısı olsun. O zaman
$$ F_n(H) = 2^{\operatorname{ex}(n, H) + o(n^2)} \qquad (n \to \infty) . $$
:::

::: proof
*Alttan.* $[n]$ üzerinde $\operatorname{ex}(n, H)$ ayrıtlı, $H$ içermeyen bir çizge alalım. Bu çizgenin $[n]$ üzerindeki $2^{\operatorname{ex}(n, H)}$ alt çizgesinin hepsi $H$ içermez. O hâlde bütün $n$ için $F_n(H) \ge 2^{\operatorname{ex}(n, H)}$ olur.

*Üstten, $H$'nin derecesi en az 2 olan bir köşesi varsa.* $\varepsilon > 0$ olsun. @cor:hcon-few-edges sonucunu kullanırız. $[n]$ üzerindeki $H$ içermeyen her çizge, en çok $(\pi(H) + \varepsilon) \binom n2$ ayrıtlı bir $f(S)$ kapsayıcısının alt çizgesidir ve $S$'nin en çok $C n^{2 - 1/m}$ ayrıtı vardır; burada $m = m_2(H)$. @cor:hcon-number sonucunun ispatındaki gibi, en çok $n^{2C n^{2-1/m}}$ kapsayıcı vardır. @prop:esst-density-exists gereğince $\pi(H) \binom n2 \le \operatorname{ex}(n, H)$ olur. O hâlde bütün büyük $n$ için
$$ \log_2 F_n(H) \le 2 C n^{2 - 1/m} \log_2 n + \operatorname{ex}(n, H) + \varepsilon \binom n2 \le \operatorname{ex}(n, H) + \varepsilon n^2 . $$
Burada $\varepsilon$ herhangi bir pozitif sayıdır ve bu, iddiayı ispatlar.

*Üstten, $H$'nin en büyük derecesi 1 ise.* O zaman $H$, $s \ge 1$ ayrı ayrıttan ve belki yalıtılmış köşelerden oluşur. $n \ge v(H)$ olsun ve $G$, $[n]$ üzerinde $H$ içermeyen bir çizge olsun. O zaman $G$'nin $s$ ayrı ayrıtı yoktur. $G$'de ayrı ayrıtlardan oluşan en büyük bir küme alalım. Bu kümenin en çok $s - 1$ elemanı vardır ve $G$'nin her ayrıtı bunlardan birine değer. O hâlde $G$'nin bütün ayrıtlarına değen, en çok $2s - 2$ köşeli bir $Q$ kümesi vardır. $j$ köşeli en çok $n^j$ küme vardır, bu yüzden $Q$ için en çok $(2s-1)\, n^{2s-2}$ seçim vardır. Verilen bir $Q$ için $Q$'ya değen en çok $(2s-2) n$ ikili vardır. Dolayısıyla
$$ F_n(H) \le (2s-1)\, n^{2s - 2}\, 2^{(2s-2) n} = 2^{o(n^2)} . $$
$\operatorname{ex}(n, H)$ sayısı negatif değildir, bu yüzden üst sınır elde edilir.
:::

Üçgen için $\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$ olur. O hâlde @fig:hcon-counts içindeki her iki dizi de $\frac12$'ye yakınsar. P. Erdős, P. Frankl ve V. Rödl, @thm:hcon-count teoremini 1986'da düzenlilik lemmasıyla ispatladı [@erdosfranklrodl1986].

::: remark rem:hcon-bipartite
$H$ iki parçalı olsun. O zaman $\operatorname{ex}(n, H) = o(n^2)$ olur ve teorem yalnızca $F_n(H) = 2^{o(n^2)}$ olduğunu söyler. Hata terimi $\operatorname{ex}(n, H)$'den çok daha büyük olabilir. $H = C_4$ için @thm:hcon-c4-free içindeki $2^{C n^{3/2}}$ sınırı çok daha iyidir. Kapsayıcılardan böyle bir sınır elde etmek için, kopya sayısı için kapsayıcının ayrıt sayısına bağlı olan bir sınır gerekir [@morrissaxton2016].
:::

## Tipik bir üçgensiz çizge

Tipik bir üçgensiz çizge nasıl görünür? $n = 7$ için bu çizgelerin yaklaşık $\%77$'si iki parçalıdır. Büyük $n$ için, bunların hemen hemen hepsi için daha zayıf bir özellik gösteririz. Bir çizgeden en çok $t$ ayrıt silerek geriye iki parçalı bir çizge kalmasını sağlayabiliyorsak, bu çizgeye *iki parçalıya $t$-yakın* denir. Bu özelliği taşıyan bir çizgenin her alt çizgesi de bu özelliği taşır.

::: theorem thm:hcon-typical (Hemen hemen bütün üçgensiz çizgeler iki parçalıya yakındır)
$\varepsilon > 0$ olsun. $[n]$ üzerindeki üçgensiz çizgelerin iki parçalıya $\varepsilon n^2$-yakın olanlarının oranı, $n \to \infty$ iken 1'e yakınsar.
:::

::: proof
$\eta = \frac{\varepsilon}{2}$ ve $\varepsilon' = \frac{\varepsilon}{12}$ olsun. $\eta < \frac14$ olduğunu varsayabiliriz. @thm:hcon-containers teoremini $H = K_3$ için, $\varepsilon$ yerine $\varepsilon'$ ile kullanırız. Burada $m_2(K_3) = 2$ olur. O hâlde $[n]$ üzerindeki her üçgensiz çizge, sayısı en çok $n^{C' n^{3/2}}$ olan kapsayıcılardan birinin içindedir ve her kapsayıcıda $\varepsilon' n^3$'ten az üçgen vardır.

$W$, $m$ ayrıtlı bir kapsayıcı olsun ve $D$, silinmesi onu iki parçalı yapan en küçük ayrıt sayısı olsun. @lem:tstb-far gereğince $W$ çizgesinde en az $\frac n6 \big( m + D - \frac{n^2}{4} \big)$ üçgen vardır. O hâlde
$$ D < \frac{n^2}{4} - m + 6 \varepsilon' n^2 . $$ {#eq:hcon-near}

*Çok ayrıtlı kapsayıcılar.* $m \ge \big( \frac14 - \eta \big) n^2$ ise $D < (\eta + 6 \varepsilon') n^2 = \varepsilon n^2$ olur. O hâlde $W$ iki parçalıya $\varepsilon n^2$-yakındır ve bütün alt çizgeleri de öyledir.

*Az ayrıtlı kapsayıcılar.* $m < \big( \frac14 - \eta \big) n^2$ olan bütün kapsayıcıların birlikte içerdiği çizgelerin sayısı en çok şudur:
$$ n^{C' n^{3/2}} \cdot 2^{(1/4 - \eta) n^2} = 2^{(1/4 - \eta) n^2 + o(n^2)} $$
$[n]$ üzerinde en az $2^{\lfloor n^2/4 \rfloor}$ üçgensiz çizge vardır. O hâlde bunların az ayrıtlı kapsayıcılarda bulunanlarının oranı en çok $2^{-\eta n^2 + o(n^2)}$ olur ve bu 0'a yakınsar. Diğerlerinin hepsi iki parçalıya $\varepsilon n^2$-yakındır.
:::

İspat, kapsayıcıların yalnızca az ayrıtı olduğunu değil, az üçgeni olduğunu da kullandı. Bir kapsayıcı üçgensiz değildir, bu yüzden üçgensiz çizgeler için kararlılık teoremi yeterli olmazdı. @lem:tstb-far birkaç üçgene izin verir. Bu lemmanın ispatı sayar, bu yüzden @eq:hcon-near içindeki sayılar açıktır.

Daha fazlası doğrudur: hemen hemen bütün üçgensiz çizgeler iki parçalıdır. P. Erdős, D. Kleitman ve B. Rothschild bunu 1976'da ispatladı (bkz. [@baloghmorris2018]). @sec:hcon-opening kısmındaki tabloda iki parçalı çizgelerin oranı 1'den 0.77'ye iner. Onların teoremi gereğince bu oran sonunda 1'e yakınsar. Demek ki küçük durumlar yanıltabilir.

::: check chk:hcon-counting
1. $H = K_4$ olsun. @thm:hcon-count, $n \to \infty$ iken $\log_2 F_n(K_4) / n^2$ hakkında ne söyler?
2. Bir kapsayıcının $m = 0.24\, n^2$ ayrıtı ve en çok $0.001\, n^3$ üçgeni var. @eq:hcon-near gereğince bu kapsayıcı iki parçalıya ne kadar yakındır?
3. @thm:hcon-typical teoreminin ispatında az ayrıtlı kapsayıcılar neden önemli değildir?
:::

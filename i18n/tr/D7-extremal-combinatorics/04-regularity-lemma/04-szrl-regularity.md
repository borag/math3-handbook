---
title: Düzenlilik lemması
source: content/D7-extremal-combinatorics/04-regularity-lemma/04-szrl-regularity.md
source_hash: "66205efb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Artan enerjiyle ispat

::: theorem thm:szrl-regularity (Szemerédi düzenlilik lemması)
$0 < \varepsilon \le 1$ olsun ve $m_0 \ge 1$ bir tam sayı olsun. Şu özelliği taşıyan bir $M = M(\varepsilon, m_0)$ tam sayısı vardır. $G$, $n \ge 1$ köşeli bir çizge olsun ve $\mathcal{P}_0$, onun köşe kümesinin en çok $m_0$ parçalı bir bölüntüsü olsun. O zaman $\mathcal{P}_0$ bölüntüsünü incelten ve en çok $M$ parçası olan bir $\varepsilon$-düzenli bölüntü vardır.

Özel olarak, $m_0 = 1$ için: her çizgenin en çok $M(\varepsilon, 1)$ parçalı bir $\varepsilon$-düzenli bölüntüsü vardır.
:::

::: proof
Plan: bölüntü düzenli olmadığı sürece @lem:szrl-energy-boost sonucunu uygularız. Enerjinin sınırı adım sayısı için bir sınır verir, bu da parça sayısı için bir sınır verir.

$\mathcal{P}_s$ tanımlıysa ve $\varepsilon$-düzenli değilse, $\mathcal{P}_{s+1}$, $\mathcal{P}_s$ bölüntüsünün @lem:szrl-energy-boost ile elde edilen inceltmesi olsun. O zaman $q(\mathcal{P}_{s+1}) > q(\mathcal{P}_s) + \varepsilon^5$ olur. @eq:szrl-energy-range gereğince, $s \, \varepsilon^5 \le q(\mathcal{P}_s) - q(\mathcal{P}_0) \le 1$ eşitsizliği $\mathcal{P}_s$ bölüntüsünün tanımlı olduğu her $s$ için geçerlidir. Demek ki $s \le \varepsilon^{-5}$ olur ve süreç en çok $S = \lfloor \varepsilon^{-5} \rfloor$ adımdan sonra bir $\varepsilon$-düzenli bölüntüyle durur.

$k_0 = m_0$ ve $k_{s+1} = k_s \, 2^{k_s + 1}$ olarak tanımlayalım. $k \, 2^{k+1}$ fonksiyonu $k$ ile birlikte artar, bu yüzden tümevarımla $\mathcal{P}_s$ bölüntüsünün en çok $k_s$ parçası vardır. $k_s$ sayıları $s$ ile birlikte artar, bu yüzden $M = k_S$ yalnızca $\varepsilon$ ve $m_0$ değerlerine bağlı bir sınırdır.
:::

Bu teoreme **Szemerédi düzenlilik lemması** (Szemerédi's regularity lemma) denir. Verilen bir $\mathcal{P}_0$ bölüntüsünü içeren biçim sık sık gerekir. Örneğin $G$, tarafları $A$ ve $B$ olan iki parçalı bir çizgeyse, $\mathcal{P}_0 = \{A, B\}$ alırız ve sonucun her parçası bu iki taraftan birinin içinde kalır.

@fig:szrl-iteration, her adımda bir ikiliyi kesen bir programın bir çalışmasındaki enerjiyi gösterir. Enerji her zaman 1 tavanından uzaktır.

::: figure fig:szrl-iteration {fig=d7-szrl-iteration width=0.8}
@sec:szrl-computing kısmındaki programın her adımından sonraki enerji. Çizge rastgeledir; @fig:szrl-opening içindeki gibi 240 köşesi ve 80 köşelik üç gizli grubu vardır. Bölüntülerin 1, 4, 6, 8, 10, 12 ve 14 parçası vardır. 0.311 yüksekliğindeki kesikli doğru, gizli grupların enerjisidir. 0.470 yüksekliğindeki doğru $d(V, V)$ yoğunluğudur ve her bölüntünün enerjisi için bir sınırdır. 1 yüksekliğindeki doğru, ispattaki tavandır.
:::

Lemmanın bulduğu parçaların büyüklükleri farklı olabilir. Birçok uygulama için bu elverişli değildir, bu yüzden şimdi parçaları eşitliyoruz.

## Eşit parçalar

::: definition def:szrl-equitable (Dengeli bölüntü)
Sonlu bir kümenin, herhangi iki parçasının büyüklükleri arasındaki fark en çok 1 olan bölüntüsüne **dengeli bölüntü** (equitable partition) denir.
:::

$n$ elemanın dengeli bir bölüntüsünün $k$ parçası varsa, her parçanın $\lfloor n/k \rfloor$ ya da $\lceil n/k \rceil$ elemanı vardır. Dengeli bölüntülerde ağırlıkların yerine ikilileri sayabiliriz.

::: theorem thm:szrl-equitable (Eşit parçalı düzenlilik lemması)
$0 < \varepsilon \le 1$ olsun ve $m_0 \ge 1$ bir tam sayı olsun. Şu özelliği taşıyan bir $M = M(\varepsilon, m_0)$ tam sayısı vardır. $n \ge m_0$ köşeli her çizgenin köşe kümesinin öyle bir $\{V_1, \dots, V_k\}$ dengeli bölüntüsü vardır ki $m_0 \le k \le M$ olur ve, $i = j$ durumuna da izin verilen $k^2$ sıralı $(V_i, V_j)$ ikilisinden en çok $\varepsilon k^2$ tanesi $\varepsilon$-düzenli değildir.
:::

::: lemma lem:szrl-equalize (Parçaları eşitleme)
$\mathcal{Q}$, $n$ köşeli bir çizgenin köşe kümesinin bir bölüntüsü olsun ve $\mathcal{Q}$ bölüntüsünün en çok $\ell$ parçası olsun. $1 \le K \le n$ bir tam sayı olsun. O zaman tam olarak $K$ parçası olan ve $q(\mathcal{R}) \ge q(\mathcal{Q}) - \frac{4 \ell}{K}$ eşitsizliğini sağlayan dengeli bir $\mathcal{R}$ bölüntüsü vardır.
:::

::: proof
Plan: köşeleri parça parça bir sıraya dizer ve sırayı uzunlukları hemen hemen eşit olan $K$ bloğa keseriz. Yalnızca az sayıda blok $\mathcal{Q}$ bölüntüsünün iki parçasıyla kesişir.

$0 \le r < K$ ve $s \ge 1$ olmak üzere $n = K s + r$ olsun. Köşeleri parça parça bir sıraya yazalım. Sırayı $s + 1$ köşeli $r$ bloğa ve $s$ köşeli $K - r$ bloğa keselim. $\mathcal{R}$ budur. $\mathcal{Q}$ bölüntüsünün bir parçasının içinde kalmayan bir blok, bir parçanın bitip sonrakinin başladığı bir yer içerir. Demek ki böyle en çok $\ell - 1$ blok vardır. $U$ bu blokların birleşimi olsun. O zaman $\lvert U \rvert \le \ell (s + 1) \le 2 \ell s \le \frac{2 \ell n}{K}$ olur.

$\mathcal{S}$, $\mathcal{Q}$ ile $\mathcal{R}$ bölüntülerinin ortak inceltmesi olsun. @lem:szrl-energy-pair gereğince $q(\mathcal{S}) \ge q(\mathcal{Q})$ olur. Şimdi $\mathcal{S}$ ile $\mathcal{R}$ bölüntülerini karşılaştıralım. $\mathcal{R}$ bölüntüsünün $U$ dışındaki iki parçası $R$ ve $R'$, $\mathcal{S}$ bölüntüsünün de parçalarıdır ve her iki enerjiye aynı katkıyı yapar. Diğer her $(R, R')$ ikilisi için $q(\mathcal{S})$ enerjisine katkı en çok $\lvert R \rvert \, \lvert R' \rvert / n^2$, $q(\mathcal{R})$ enerjisine katkı ise en az 0'dır. $R \subseteq U$ ya da $R' \subseteq U$ olan ikililerin toplam ağırlığı en çok $2 \lvert U \rvert n / n^2$ olur. Demek ki $q(\mathcal{S}) - q(\mathcal{R}) \le \frac{2 \lvert U \rvert}{n} \le \frac{4 \ell}{K}$ olur.
:::

::: proof (@thm:szrl-equitable için ispat)
Plan: her adımda @lem:szrl-energy-boost ile inceltir ve $\frac{\varepsilon^5}{4}$ değerinden fazlasını kazanırız. Sonra @lem:szrl-equalize ile parçaları eşitler ve bu kazancın en çok yarısını kaybederiz. Çizge bir adım için fazla küçükse köşeleri tek tek alırız.

$c = \lceil 32 \, \varepsilon^{-5} \rceil$ olsun. $k_0 = m_0$ ve $k_{s+1} = c \, k_s \, 2^{k_s + 1}$ olarak tanımlayalım; $S = \lfloor 8 \varepsilon^{-5} \rfloor$ ve $M = k_S$ olsun. Bu sayılar yalnızca $\varepsilon$ ve $m_0$ değerlerine bağlıdır ve $k_0 < k_1 < \dots$

$n \le M$ ise her parçası bir köşeden oluşan bölüntüyü alalım. Bu bölüntünün $k = n \ge m_0$ parçası vardır ve bütün ikililer $\varepsilon$-düzenlidir.

$n > M$ olsun. $k_0 = m_0$ parçalı dengeli bir $\mathcal{P}_0$ bölüntüsüyle başlayalım. $\mathcal{P}_s$ bölüntüsünün tam olarak $k = k_s$ parçası olan dengeli bir bölüntü olduğunu varsayalım; burada $s \le S$. Sıralı ikililerinden en çok $\varepsilon k^2$ tanesi $\varepsilon$-düzenli değilse dururuz. Aksi hâlde her parçanın en az $\lfloor n/k \rfloor \ge \frac{n}{2k}$ köşesi vardır, çünkü $n \ge k$. Demek ki düzensiz ikililerin toplam ağırlığı $\varepsilon k^2 \cdot \frac{1}{4k^2} = \frac{\varepsilon}{4}$ değerinden büyüktür. @eq:szrl-boost gereğince $\mathcal{P}_s$ bölüntüsünün en çok $\ell = k \, 2^{k+1}$ parçalı ve $q(\mathcal{Q}) > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4}$ eşitsizliğini sağlayan bir $\mathcal{Q}$ inceltmesi vardır. $s < S$ ise @lem:szrl-equalize sonucunu $K = k_{s+1} = c \ell \le M < n$ ile uygularız ve $k_{s+1}$ parçalı dengeli bir $\mathcal{P}_{s+1}$ bölüntüsü elde ederiz; bu bölüntü şunu sağlar:
$$ q(\mathcal{P}_{s+1}) \ge q(\mathcal{Q}) - \frac{4}{c} > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4} - \frac{\varepsilon^5}{8} = q(\mathcal{P}_s) + \frac{\varepsilon^5}{8} . $$

Sürecin hiçbir $s \le S$ için durmadığını varsayalım. O zaman $\mathcal{P}_S$ bölüntüsünün, enerjisi $S \frac{\varepsilon^5}{8} + \frac{\varepsilon^5}{4} > (S + 1) \frac{\varepsilon^5}{8} > 1$ alt sınırından büyük olan bir inceltmesi vardır. Bu, @eq:szrl-energy-range ile çelişir. Demek ki süreç bir $s \le S$ için durur ve bölüntünün $m_0 \le k_s \le M$ olmak üzere $k_s$ parçası vardır.
:::

$m_0$ alt sınırı yararlıdır: $k$ tane $(V_i, V_i)$ ikilisi bütün ikililerin en çok $\frac{1}{m_0}$ kadarını oluşturur, bu yüzden büyük $m_0$ için parçaların içindeki ayrıtların önemi yoktur. Sonraki biçim, @prop:szrl-cleaning ile birlikte kullandığımız biçimdir.

::: corollary cor:szrl-equitable-weights (Eşit parçalar ve ağırlıklar)
$0 < \varepsilon \le 1$ olsun ve $m_0 \ge 1$ bir tam sayı olsun. Öyle bir $M$ tam sayısı vardır ki $n \ge m_0$ köşeli her çizgenin, $m_0 \le k \le M$ olmak üzere $k$ parçalı ve @def:szrl-regular-partition anlamında $\varepsilon$-düzenli olan dengeli bir bölüntüsü vardır. Her parçanın en az $\frac{n}{2M}$ ve en çok $\frac{2n}{m_0}$ köşesi vardır.
:::

::: proof
@thm:szrl-equitable ile verilen bölüntüyü $\frac{\varepsilon}{4}$ ve $m_0$ için alalım. $\varepsilon$-düzenli olmayan bir ikili $\frac{\varepsilon}{4}$-düzenli de değildir, bu yüzden böyle en çok $\frac{\varepsilon}{4} k^2$ ikili vardır. $k \le n$ olduğundan her parçanın en az $\lfloor n/k \rfloor \ge \frac{n}{2k}$ ve en çok $\lceil n/k \rceil \le \frac{2n}{k}$ köşesi vardır. Demek ki her ikilinin ağırlığı en çok $\frac{4}{k^2}$ ve düzensiz ikililerin toplam ağırlığı en çok $\varepsilon$ olur.
:::

## İndirgenmiş çizge

::: definition def:szrl-reduced-graph (İndirgenmiş çizge)
$\{V_1, \dots, V_k\}$ bir çizgenin köşe kümesinin bir bölüntüsü olsun ve $\varepsilon > 0$ ile $\delta > 0$ olsun. Parametreleri $\varepsilon$ ve $\delta$ olan $R$ **indirgenmiş çizge**sinin (reduced graph) köşeleri $1, \dots, k$'dir. Farklı iki $i$ ve $j$ köşesi, $(V_i, V_j)$ ikilisi $\varepsilon$-düzenliyse ve $d(V_i, V_j) \ge \delta$ ise $R$ içinde komşudur.
:::

$G$ çizgesinin, $R$ çizgesinin bir ayrıtına ait olmayan ayrıtları, @fig:szrl-reduced ile gösterilen üç türdendir. Bunların sayısı azdır.

::: figure fig:szrl-reduced {fig=d7-szrl-reduced width=1}
6 parçalı bir bölüntü ve indirgenmiş çizgesi, şema olarak. (a) İki parça arasındaki bir bant, aralarındaki bütün ayrıtların yerine geçer ve yoğunluk büyüdükçe koyulaşır. İndirgenmiş çizgenin göz ardı ettiği üç tür ayrıt, bir parçanın içindeki ayrıtlar (ilmekler), düzensiz bir ikili (kesikli) ve küçük yoğunluklu ikililerdir (ince çizgiler). (b) İndirgenmiş çizgenin her parça için bir köşesi ve her yoğun düzenli ikili için bir ayrıtı vardır.
:::

::: proposition prop:szrl-cleaning (İndirgenmiş çizgenin dışındaki ayrıtlar)
$\{V_1, \dots, V_k\}$, $n$ köşeli bir $G$ çizgesinin köşe kümesinin $\varepsilon$-düzenli bir bölüntüsü olsun ve her $i$ için $\lvert V_i \rvert \le \beta n$ olsun. $R$, parametreleri $\varepsilon$ ve $\delta$ olan indirgenmiş çizge olsun. O zaman $G$ çizgesinin en çok $\frac{\beta + \varepsilon + \delta}{2} \, n^2$ ayrıtı, $ij$, $R$ çizgesinin bir ayrıtı olmak üzere iki $V_i$ ve $V_j$ parçası arasında yer almaz.
:::

::: proof
Parçaların içinde en çok $\frac{1}{2} \sum_i \lvert V_i \rvert^2 \le \frac{1}{2} \beta n \sum_i \lvert V_i \rvert = \frac{\beta}{2} n^2$ ayrıt vardır. $i \ne j$ olan her düzensiz $\{V_i, V_j\}$ ikilisinin en çok $\lvert V_i \rvert \, \lvert V_j \rvert$ ayrıtı vardır ve bu ikili @def:szrl-regular-partition içindeki toplamda her iki sırayla da geçer. Demek ki bu ikililerin en çok $\frac{\varepsilon}{2} n^2$ ayrıtı vardır. Yoğunluğu $\delta$ değerinden küçük olan ikililerin en çok $\delta \sum_{i < j} \lvert V_i \rvert \, \lvert V_j \rvert \le \frac{\delta}{2} n^2$ ayrıtı vardır.
:::

Demek ki düzenlilikle yapılan bir ispatın üç adımı vardır. $G$ çizgesinin düzenli bir bölüntüsünü alın. @prop:szrl-cleaning ile verilen az sayıdaki ayrıtı silin. Sonra $R$ ile çalışın: $R$ çizgesinin her ayrıtı, yoğunluğu en az $\delta$ olan rastgele iki parçalı bir çizge gibi davranan bir ikilinin yerine geçer. Bölüm 5'teki çıkarma lemmasının planı budur.

::: check chk:szrl-regularity
1. @thm:szrl-regularity için verilen ispat, $\varepsilon = 0.1$ için en çok kaç adım gerektirebilir?
2. $d(V, V) = \frac{1}{2}$ ve $m_0 = 1$ olsun. $d^2 \le d$ eşitsizliğini kullanarak ispatın en çok $\frac{1}{4} \varepsilon^{-5}$ adım gerektirdiğini gösterin.
3. Bir bölüntü @thm:szrl-equitable koşullarını $\varepsilon = 0.01$ ve $k = 200$ parça ile sağlıyor ve $n$, 200'e bölünüyor. $\delta = 0.05$ alın. İndirgenmiş çizgenin dışındaki ayrıtlar $\frac{n^2}{2}$ sayısının en çok ne kadarı olabilir?
:::

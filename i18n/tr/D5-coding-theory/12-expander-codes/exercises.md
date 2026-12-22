---
title: "Alıştırmalar"
source: content/D5-coding-theory/12-expander-codes/exercises.md
source_hash: "c0a6e232"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:expc-extended-tanner {level=1}
@ex:expc-seven örneğindeki koda bir parite biti ekleyin ve üç denetimine, sekiz konumun hepsini okuyan bir denetim ekleyin. Bu $[8, 4, 4]$ kodunun Tanner çizgesindeki dereceleri bulun. 8 konumlu hiçbir $(2, 4)$-düzenli çizgenin kodunun bu kod olmadığını gösterin.
:::

::: exercise exr:expc-rate-36 {level=1}
1200 konumlu $(3, 6)$-düzenli bir çizgenin kaç denetimi vardır ve @prop:expc-ldpc-rate, bu çizgenin kodunun boyutu hakkında ne söyler? Aynı soruları $(4, 8)$-düzenli bir çizge için yanıtlayın.
:::

::: exercise exr:expc-no-unique {level=1}
@ex:expc-seven örneğindeki çizgede, biricik komşusu olmayan, boş olmayan en küçük konum kümelerinden birini bulun. Sonra, bir kod kelimesinin 1 harflerinin kümesi olmayan böyle bir küme bulun. Bu, @thm:expc-distance teoreminin ispatıyla neden çelişmez?
:::

::: exercise exr:expc-flip-seven {level=1}
@alg:expc-flip algoritmasını @ex:expc-seven örneğindeki çizgede çalıştırın. Sıfır kelimesi gönderiliyor ve bir harf, 7 konumunda, yanlış ulaşıyor. Bunu 3 konumu için yineleyin. Algoritma tek başına gelen hangi hataları düzeltir? $[7, 4, 3]$ kodunun sendromla çözücüsüyle karşılaştırın.
:::

::: exercise exr:expc-irregular {level=2}
En az bir ayrıtı olan bir Tanner çizgesinde $\bar{c}$, konumların ortalama derecesi, $\bar{d}$, denetimlerin ortalama derecesi olsun. Kodun oranının en az $1 - \bar{c}/\bar{d}$ olduğunu ispatlayın. Konumların yarısının derecesi 2, yarısının derecesi 3'tür ve bütün denetimlerin derecesi 5'tir. Sınır nedir?
:::

::: exercise exr:expc-one-or-two {level=2}
$G$ bir $(c, \gamma, \alpha)$ iki parçalı genişletici, $S$ de en çok $\gamma n$ konumdan oluşan, boş olmayan bir küme olsun. $(3\alpha - 1)c|S|/2$'den çok denetimin $S$'ye bir ya da iki ayrıtı olduğunu ispatlayın. Bu, hangi $\alpha$'lar için @thm:expc-unique teoreminin söylemediği bir şey söyler?
:::

::: exercise exr:expc-inner-checks {level=2}
$G$, denetimlerinin derecesi tam olarak $d$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici olsun. Her denetimde, $d$ harfin, sabit bir sırayla, en küçük uzaklığı $d_0 \ge 2$ olan bir iç kodun bir kelimesini oluşturmasını istiyoruz. Şunu ispatlayın: $\alpha \ge 1/d_0$ ise bu kodun sıfırdan farklı her kelimesinin ağırlığı $\gamma n$'den büyüktür. Bölümün hangi ifadesi $d_0 = 2$ durumudur?
:::

::: exercise exr:expc-greedy {level=2}
Bit çeviren bir programın kuyruğu yoktur. Her çevirmeden sonra, sonraki hazır konumu bulmak için bütün konumlara bakar. Sabit $c$ ve $d$ için işlemlerinin sayısını sınırlayın. Sonra, her zaman sağlanmayan denetimlerinin sayısı en büyük olan bir konumu çeviren ve yine de $O(n)$ işlem gerektiren bir program betimleyin.
:::

::: exercise exr:expc-lean {level=2 lean=true}
Mathlib ile Lean 4'te `G`, köşelerinin tipi sonlu ve boş olmayan $d$-düzenli bir çizge olsun. $d$'nin, $\mathbb{R}$ üzerinde komşuluk matrisinin bir özdeğeri olduğunu ifade edin ve ispatlayın. `SimpleGraph.IsRegularOfDegree.mem_spectrum_adjMatrix` kullanın. Sonra bütün bileşenleri 1 olan vektörün bir özvektör olduğunu doğrudan ispatlayın.
:::

::: exercise exr:expc-compute {level=2 compute=true}
@alg:expc-random-graph ile 1000 konumlu, 1 tohumuyla, rastgele $(5, 10)$-düzenli bir çizge kurun. 60'a kadar her hata sayısı için @alg:expc-flip algoritmasını, hata konumları rastgele olan 1000 kelimede çalıştırın. Düzeltilen kelimelerin kesrini çizin. Her çalıştırmada, çevirmelerin sayısının başlangıçta sağlanmayan denetimlerin sayısından büyük olmadığını kontrol edin. Sonra $c = 3, 4, 6, 7$ ve $d = 2c$ olan düzenli çizgeleri karşılaştırın.
:::

::: exercise exr:expc-cycles {level=3}
1. Bir $G$ çizgesinin bütün konumlarının derecesi $c \ge 2$ olsun ve $G$'nin $s$ konumdan geçen bir döngüsü olsun. Bu konumların en çok $(c - 1)s$ komşusu olduğunu ispatlayın.
2. $G$, $c \ge 3$, $d \ge 2$ ve $n$ konum ile $(c, d)$-düzenli olsun ve $b = (c - 1)(d - 1)$ olsun. $G$'nin en çok $2(1 + \log_b n)$ konumdan geçen bir döngüsü olduğunu ispatlayın.
3. Buradan şunu çıkarın: sabit $c \ge 3$, $d \ge 2$, $\gamma > 0$ ve $\alpha \ge 1 - 1/c$ için, $n$'si büyük olan hiçbir $(c, d)$-düzenli çizge bir $(c, \gamma, \alpha)$ iki parçalı genişletici değildir.
:::

::: exercise exr:expc-larger-radius {level=3}
$G$, $\alpha \ge 3/4$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici ve $k = \lfloor \gamma n \rfloor$ olsun. Bit çevirme algoritmasının, en çok $(2\alpha - 1)k$ hatadan oluşan her örüntüyü düzelttiğini ispatlayın. Bunu, 1'e yakın $\alpha$ için, @thm:expc-distance teoremindeki uzaklık sınırının yarısıyla karşılaştırın.
:::

::: exercise exr:expc-independent {level=3}
$G$, $d \ge 1$ olmak üzere $N \ge 2$ köşe üzerinde $d$-düzenli bir çizge, $\lambda$ da @eq:expc-lambda eşitliğindeki gibi olsun.

1. @lem:expc-mixing lemmasından, bir [[independent-set|bağımsız kümenin]] en çok $\lambda N/d$ köşesi olduğunu çıkarın.
2. Lemmanın ispatında birinci koordinatı tutun ve sınırı $\lambda N/(d + \lambda)$ olarak iyileştirin.
3. 2\. maddenin sınırına $K_N$'nin ve $C_4$ döngüsünün ulaştığını gösterin.
:::

::: exercise exr:expc-bipartite-edges {level=3}
$G$, her tarafında $N$ köşe bulunan iki parçalı $d$-düzenli bir çizge ve $\lambda \ge 0$ onun ikinci en büyük özdeğeri olsun. $n = Nd$ ayrıtına, her köşede göreli uzaklığı $\delta_0$ olan bir iç kodla, harfler koyun.

1. $S$ bir sol köşeler kümesi, $T$ bir sağ köşeler kümesi olsun. $e(S, T) \le d|S||T|/N + \lambda\sqrt{|S||T|}$ olduğunu ispatlayın.
2. Sıfırdan farklı her kod kelimesinin ağırlığının en az $n\delta_0(\delta_0 - \lambda/d)$ olduğunu ispatlayın.
:::

::: exercise exr:expc-peel {level=3}
Bir çizgenin bütün konumlarının derecesi $c$ olsun ve $S$, kaybı $\ell = c|S| - |N(S)|$ olan, $r \ge 2$ konumlu bir küme olsun.

1. En az bir $i \in S$ için $S \setminus \{i\}$'nin kaybının en az $\ell - \lfloor 2\ell/r \rfloor$ olduğunu ispatlayın.
2. @alg:expc-expansion algoritmasının, büyüklüğü $s$ ve kaybı en az $\ell_s$ olan bütün kümeleri bulduğunu ispatlayın.
3. $c = 5$ olan bir çizgede, en çok 13 komşusu olan 4 konumlu bütün kümeleri istiyoruz. Algoritma hangi $\ell_3, \ell_2, \ell_1$ kayıplarını kullanır?
:::

::: exercise exr:expc-paper {level=4 source=sipserspielman1996}
Sipser ve Spielman paralel bir çözücü de verir. Bir tur, bütün hazır konumları aynı anda çevirir. $G$, $0 < \varepsilon < 1/4$ olmak üzere bir $(c, \gamma, 3/4 + \varepsilon)$ iki parçalı genişletici ve $k = \lfloor \gamma n \rfloor$ olsun. $V$, bir turdan önceki $v \ge 1$ yanlış konumun kümesi olsun.

1. $A \subseteq V$, çevrilmeyen yanlış konumların kümesi ve $a = |A|$ olsun. $|N(V)| \le cv - ca/4$ olduğunu ispatlayın.
2. $B$, çevrilen doğru konumların kümesi ve $b = |B|$ olsun. $|N(V \cup B)| \le |N(V)| + cb/2$ olduğunu ispatlayın.
3. $v \le (1/2 + 2\varepsilon)k$ olsun. $v + b \le k$ olduğunu, sonra da turdan sonra $(1 - 4\varepsilon)v$'den az konumun yanlış olduğunu ispatlayın.
4. Kaç tur yeter? Makaledeki paralel algoritmayı bulun ve onun varsayımlarını ve konumların hangi kesrine kadar hatayı düzelttiğini sizinkilerle karşılaştırın.
:::

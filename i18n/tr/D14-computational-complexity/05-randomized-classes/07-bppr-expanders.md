---
title: Genişletici çizgeler
source: content/D14-computational-complexity/05-randomized-classes/07-bppr-expanders.md
source_hash: "1c6f3b2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 - \frac{\lambda(G)}{d}$ aralığı, uzun bir döngüde olduğu gibi, çok küçük olabilir. Hangi çizgelerin büyük bir aralığı vardır? Her köşesinde bir ilmek olan tam çizgede her yerde $A(u, v) = 1$'dir ve birinci dışındaki bütün özdeğerler $0$'dır. Ama derecesi $n$'dir. İkisini birden istiyoruz: $0$'a gitmeyen bir aralık ve büyümeyen bir derece.

::: definition def:bppr-expander (Genişletici çizgeler) {lean="none: Mathlib has regular graphs, but not this notion"}
$G$, $d$-düzenli bir çizge olsun. $\lambda(G) / d$ sayısına $G$'nin **spektral genişleme**si (spectral expansion) denir. Hepsi için aynı $d$ ile, köşe sayıları sınırlı olmayan bir $d$-düzenli çizgeler dizisi alın. Dizinin her $G$ çizgesi için $\lambda(G) / d \leq \sigma$ olacak şekilde bir $\sigma < 1$ varsa, bu diziye bir **genişletici çizge** (expander graph) ailesi denir.
:::

*Küçük* bir spektral genişleme iyidir. @lem:bppr-converge gereğince böyle bir çizgede bir yürüyüş, bir döngüdeki gibi $n^2$ adımdan sonra değil, $O(\log n)$ adımdan sonra düzgün dağılıma yakındır. Hiçbir bağlantılı çizge bu mertebeden daha iyisini yapamaz: derece $d$ iken $t$ adımlık bir yürüyüş en çok $(d + 1)^t$ köşeye ulaşır.

## Ayrıtları saymak

$S$ ve $T$, ayrık olmaları gerekmeyen köşe kümeleri olsun. Şöyle tanımlayalım:
$$ e(S, T) = \sum_{u \in S} \sum_{v \in T} A(u, v) . $$
Bu, $S$'den $T$'ye giden ayrıtları sayar. Her iki ucu $S \cap T$ içinde olan ve ilmek olmayan bir ayrıt, her yön için bir kez, yani iki kez sayılır. $S$'den çıkan $d |S|$ ayrıt ucu bütün köşelere eşit dağılsaydı $e(S, T)$ değeri $\frac{d |S| |T|}{n}$ olurdu. $\lambda$'sı küçük olan bir çizgede bu, bütün kümeler için neredeyse doğrudur.

::: lemma lem:bppr-mixing (Genişletici karışma lemması) {lean="none: the mixing lemma is not in Mathlib"}
$G$, $n$ köşeli $d$-düzenli bir çizge ve $\lambda = \lambda(G)$ olsun. Bütün $S$ ve $T$ köşe kümeleri için
$$ \Bigl| e(S, T) - \frac{d \, |S| \, |T|}{n} \Bigr| \leq \lambda \sqrt{ |S| \, |T| \Bigl( 1 - \frac{|S|}{n} \Bigr) \Bigl( 1 - \frac{|T|}{n} \Bigr) } \leq \lambda \sqrt{|S| \, |T|} . $$
:::

Bu lemmaya **genişletici karışma lemması** (expander mixing lemma) denir. Fikir: her kümenin vektörünü ortalamasına ve sabitlere ortogonal bir parçaya ayırın.

::: proof
$\mathbf{1}_S$, $S$'nin köşelerinde $1$, başka yerlerde $0$ olan vektör olsun; $\mathbf{1}_S = \frac{|S|}{n} \mathbf{1} + f$ ve $\mathbf{1}_T = \frac{|T|}{n} \mathbf{1} + g$ yazın. O zaman $f$ ve $g$, $\mathbf{1}$'e ortogonaldir ve
$$ \|f\|^2 = |S| - \frac{|S|^2}{n} = |S| \Bigl( 1 - \frac{|S|}{n} \Bigr) , \qquad \|g\|^2 = |T| \Bigl( 1 - \frac{|T|}{n} \Bigr) . $$
$A \mathbf{1} = d \mathbf{1}$ olduğundan $A \mathbf{1}$ ile $g$ vektörleri ortogonaldir, $A f$ ile $\mathbf{1}$ de öyle. Demek ki
$$ e(S, T) = \langle A \mathbf{1}_S, \mathbf{1}_T \rangle = \frac{|S| \, |T|}{n^2} \, d n + \langle A f, g \rangle . $$
Özvektörlerden oluşan tabanda $f$'nin $\mathbf{1}$ boyunca bir parçası yoktur, dolayısıyla $\|A f\| \leq \lambda \|f\|$ olur. Cauchy-Schwarz eşitsizliği gereğince $|\langle A f, g \rangle| \leq \lambda \|f\| \|g\|$ olur. Bu birinci eşitsizliktir, ikincisi ise açıktır.
:::

::: example ex:bppr-mixing (Yirmi beş köşe)
Sonraki kısım, $5$ modülüne göre $25$ tane $(x, y)$ ikilisi üzerinde $\lambda = 5.325\ldots$ olan $8$-düzenli bir çizge verir (@fig:bppr-mixing). $S$, $x = 0$ olan beş köşe olsun. Lemma, $e(S, S)$'nin $\frac{8 \cdot 5 \cdot 5}{25} = 8$'den en çok $5.325 \cdot 5 \cdot \frac{20}{25} = 21.30$ farklı olduğunu söyler. Sayım $e(S, S) = 24$ verir; fark $16$'dır. $T$ olarak $x = 2$ olan beş köşe alınırsa sayım $e(S, T) = 4$ olur.

Şimdi $S$, $x, y \in \{0, 1, 2\}$ olan dokuz köşenin bloğu olsun. Ortalama $\frac{8 \cdot 81}{25} = 25.92$, sayım $e(S, S) = 48$'dir ve lemma $5.325 \cdot 9 \cdot \frac{16}{25} = 30.67$'lik bir farka izin verir.
:::

::: figure fig:bppr-mixing {fig=d14-bppr-mixing width=0.95}
@sec:bppr-gabber-galil kısmındaki, $5$ modülüne göre $25$ ikili üzerindeki çizge. Solda, dokuz köşelik bloğun içindeki ayrıtlar. Sağda, bloktan öbür köşelere giden ayrıtlar. İki resimde $e(S, S) = 48$ ve $e(S, \overline{S}) = 24$'tür. Kalın bir çizgi iki paralel ayrıttır. Bir ilmek, yanında ilmeklerin sayısı yazan küçük bir halkadır.
:::

## Büyük sınırlar

::: corollary cor:bppr-edge-expansion (Ayrıt genişlemesi) {lean="none: rests on the eigenvalues of a graph with parallel edges"}
$G$, $n$ köşeli $d$-düzenli bir çizge olsun. Her $S$ köşe kümesi için $e(S, \overline{S}) \geq (d - \lambda) \, \frac{|S| (n - |S|)}{n}$ olur. $0 < |S| \leq \frac n2$ ise $e(S, \overline{S}) \geq \frac{d - \lambda}{2} |S|$ olur.
:::

::: proof
Karışma lemmasında $T = \overline{S}$ alın. Ortalama $\frac{d |S| (n - |S|)}{n}$'dir. Kök $\sqrt{|S| (n - |S|) \cdot \frac{n - |S|}{n} \cdot \frac{|S|}{n}} = \frac{|S| (n - |S|)}{n}$'dir.
:::

Böylece D3'teki $h(G)$ ayrıt genişlemesi için $h(G) \geq \frac{d - \lambda}{2}$ olur. Bu, Cheeger eşitsizliğinin (@thm:gmx-cheeger) ilk yarısıdır; bu kez ilmekleri ve paralel ayrıtları olan çizgeler için.

::: remark rem:bppr-bipartite (İki parçalı genişleticiler)
Kodlar, soldaki her küçük kümenin sağda birçok komşusunun olduğu iki parçalı çizgeler kullanır (@def:expc-expander). Bir genişletici çizge böyle bir çizge verir: $V$'nin iki kopyasını alın ve her $uv$ ayrıtı için soldaki $u$'yu sağdaki $v$ ile birleştirin. Bir $S$ kümesi için $N(S)$ komşularının kümesi olsun ve $\sigma = \lambda / d$ koyun. $S$'den $T = V \setminus N(S)$'ye hiçbir ayrıt yoktur. $e(S, T) = 0$ ile karışma lemması, kare aldıktan sonra şunu verir:
$$ |S| \, |T| \leq \sigma^2 (n - |S|)(n - |T|) , \qquad \text{dolayısıyla} \qquad |N(S)| \geq \frac{|S|}{\sigma^2 + (1 - \sigma^2) \frac{|S|}{n}} . $$
Demek ki küçük kümeler $\sigma^{-2}$'ye yakın bir çarpanla büyür. D5'teki kodlar $\frac d2$'nin üzerinde bir çarpan ister. Bu sınır onu veremez, çünkü büyük çizgeler için $\sigma^{-2}$ en çok yaklaşık $\frac{d^2}{4(d - 1)}$'dir (@exr:bppr-lower-bound).
:::

## Her büyüklük

Sonraki kısmın açık çizgelerinin $n^2$ köşesi vardır. Bölüm 11'de her köşe sayısı için bir çizgeye ihtiyacımız var. Onu köşeleri birbirine yapıştırarak elde ederiz.

::: corollary cor:bppr-expander-every-size (Her büyüklükte bir genişletici) {lean="none: rests on the eigenvalues of a graph with parallel edges"}
Her $n \geq 1$ için $G_n$, $n^2$ köşeli, $\lambda(G_n) \leq \lambda_0$ olan $d$-düzenli bir çizge olsun; burada $\lambda_0 < d$'dir. O zaman her $N \geq 1$ için $N$ köşeli ve $\lambda(H_N) \leq 3d + \lambda_0$ olan $4d$-düzenli bir $H_N$ çizgesi vardır. $H_N$'nin ayrıtlarının bir listesi, $G_{\lceil \sqrt N \, \rceil}$'nin ayrıtlarının bir listesinden $N$'ye göre polinom zamanda hesaplanabilir.
:::

::: proof
*Çizge.* $n = \lceil \sqrt N \, \rceil$ olsun. O zaman $n^2 \geq N$ olur. Ayrıca $n < \sqrt N + 1 \leq 2 \sqrt N$ olduğundan $n^2 \leq 4N$ olur. $G_n$'nin köşelerini $0$'dan $n^2 - 1$'e kadar numaralayın ve numaraları $N$ modülüne göre eşit olan iki köşeyi yapıştırın. Bu $N$ sınıf verir ve $i$ sınıfının $1 \leq s_i \leq 4$ olmak üzere $s_i$ köşesi vardır. Bütün ayrıtları koruyun: iki sınıf arasındaki bir ayrıt $H_N$'nin bir ayrıtı olur. Bir sınıfın içindeki, ilmek olmayan bir ayrıtın orada iki ucu vardır ve bu ayrıt iki ilmek olur. Bir ilmek bir ilmek olarak kalır. Böylece $i$ sınıfının derecesi $d s_i$ olur. Son olarak ona $d (4 - s_i)$ ilmek ekleyin. O zaman $H_N$, $4d$-düzenlidir.

*Form.* $B$, $H_N$'nin; $A$, $G_n$'nin komşuluk matrisi olsun. Sınıflar üzerindeki bir $f$ vektörü için $F$, $i$ sınıfındaki her $v$ için $F_v = f_i$ olan, $G_n$'nin köşeleri üzerindeki vektör olsun. Kuruluş gereği
$$ \langle B f, f \rangle = \langle A F, F \rangle + \sum_i d (4 - s_i) f_i^2 , \qquad \|F\|^2 = \sum_i s_i f_i^2 . $$

*Üst uç.* $f$, $\mathbf{1}$'e ortogonal ve $\|f\| = 1$ olsun. $F'$, $\mathbf{1}$'e ortogonal olmak üzere $F = c \mathbf{1} + F'$ yazın. O zaman $\langle A F, F \rangle \leq d \|c \mathbf{1}\|^2 + \lambda_0 \|F'\|^2 = d \|F\|^2 - (d - \lambda_0) \|F'\|^2$ olur. Böylece
$$ \langle B f, f \rangle \leq 4d - (d - \lambda_0) \|F'\|^2 . $$
Her sınıftan bir köşe seçin. $\sum_i f_i = 0$ olduğundan, bu $N$ köşe üzerinden $(F_v - c)^2$'lerin toplamı $\sum_i (f_i - c)^2 = 1 + N c^2 \geq 1$'dir. Demek ki $\|F'\|^2 \geq 1$ ve $\langle B f, f \rangle \leq 3d + \lambda_0$ olur.

*Alt uç.* $\langle A F, F \rangle \geq d \|c \mathbf{1}\|^2 - \lambda_0 \|F'\|^2 \geq - \lambda_0 \|F\|^2 \geq - 4 \lambda_0$ olur. Demek ki $\langle B f, f \rangle \geq - 4 \lambda_0 > - (3d + \lambda_0)$ olur.

$B$'nin birinci dışındaki her özdeğeri bu türden bir $\langle B f, f \rangle$ değeridir.
:::

Daha çok ilmek pek zarar vermez. $d$-düzenli bir çizgenin her köşesine $\ell$ ilmek eklersek her özdeğer $\ell$ kadar büyür. Derece $d + \ell$ olur, $\lambda$ ise en çok $\lambda + \ell$ olur. Demek ki $d - \lambda$ farkı azalmaz.

::: check chk:bppr-expanders
1. $T$ bütün köşelerin kümesiyse karışma lemması ne söyler?
2. Döngüler ailesi bir genişletici çizge ailesi midir?
3. @cor:bppr-expander-every-size içinde $N = 5$ olsun. $n$ ve $s_i$ sayıları nedir?
:::

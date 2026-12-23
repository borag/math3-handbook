---
title: "Özdeğerlerden genişleme"
source: content/D5-coding-theory/12-expander-codes/06-expc-spectral.md
source_hash: "1b73135b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:expc-expansion koşulunu doğrudan test etmek için bütün küçük kümelere bakmamız gerekir. Bir çizgenin özdeğerlerini hesaplamak kolaydır ve bunlar ayrıtların ne kadar eşit dağıldığını da söyler. Bu kısımda, R. M. Tanner'ın çalışmasındaki gibi [@tanner1981], kodun konumları bir çizgenin ayrıtlarıdır.

## Ayrıt sayıları üzerine bir lemma

$G$, $N \ge 2$ köşe üzerinde, ilmeksiz ve çoklu ayrıtsız, $d$-düzenli bir çizge olsun. [[adjacency-matrix|Komşuluk matrisi]] $A$ simetriktir, dolayısıyla $N$ tane gerçek [[eigenvalue|özdeğeri]] $\lambda_1 \ge \dots \ge \lambda_N$ vardır (@thm:spectral-real). $A$'nın her satırının toplamı $d$'dir, dolayısıyla bütün bileşenleri 1 olan $\mathbf{1}$ vektörü $d$ için bir özvektördür. Hiçbir özdeğerin mutlak değeri daha büyük değildir: $Ax = \mu x$ ise ve $|x_i|$ mutlak değerce en büyük bileşense $|\mu x_i| \le d|x_i|$'dir. Demek ki $\lambda_1 = d$'dir. Şöyle yazalım:
$$ \lambda = \max(|\lambda_2|, |\lambda_N|) . $$ {#eq:expc-lambda}
$S$ ve $T$ köşe kümeleri için $e(S, T)$, $s \in S$, $t \in T$ olan ve $st$'nin bir ayrıt olduğu $(s, t)$ ikililerinin sayısı olsun. Demek ki $e(S, S)$, $S$'nin içindeki ayrıtların sayısının iki katıdır.

::: lemma lem:expc-mixing (İki küme arasındaki ayrıtlar) {lean="none: needs an orthonormal basis of eigenvectors of the adjacency matrix and the second largest absolute eigenvalue; the proof is long"}
$G$, $N \ge 2$ köşe üzerinde $d$-düzenli bir çizge ve $\lambda$, @eq:expc-lambda eşitliğindeki gibi olsun. Bütün $S$ ve $T$ köşe kümeleri için
$$ \Bigl| \, e(S, T) - \frac{d|S||T|}{N} \, \Bigr| \le \lambda \sqrt{|S||T|} . $$ {#eq:expc-mixing}
:::

::: proof
$\lambda_1, \dots, \lambda_N$ için, $\mathbf{q}_1 = \mathbf{1}/\sqrt{N}$ olacak biçimde, ortonormal $\mathbf{q}_1, \dots, \mathbf{q}_N$ özvektörlerini seçin. $\mathbf{x}$ ve $\mathbf{y}$, $S$ ve $T$'nin 0-1 vektörleri olsun ve $a_k = \mathbf{q}_k \cdot \mathbf{x}$, $b_k = \mathbf{q}_k \cdot \mathbf{y}$ yazın. @eq:spectral-sum gereğince
$$ e(S, T) = \mathbf{x}^{\mathsf T} A \mathbf{y} = \sum_{k=1}^{N} \lambda_k a_k b_k . $$
Burada $a_1 = |S|/\sqrt{N}$ ve $b_1 = |T|/\sqrt{N}$'dir, dolayısıyla ilk terim $d|S||T|/N$'dir. Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz) gereğince öteki terimlerin toplamı mutlak değerce en çok şudur:
$$ \lambda \sum_{k \ge 2} |a_k b_k| \le \lambda \Bigl( \sum_k a_k^2 \Bigr)^{1/2} \Bigl( \sum_k b_k^2 \Bigr)^{1/2} = \lambda \sqrt{|S|} \sqrt{|T|} . $$
Son adım $\sum_k a_k^2 = |\mathbf{x}|^2 = |S|$ eşitliğini ve $T$ için aynısını kullanır.
:::

Rastgele bir çizgede yaklaşık $d|S||T|/N$ ikili bağlı olurdu. Demek ki lemma, $\lambda$'sı küçük olan bir çizgenin bütün küme ikilileri için rastgele göründüğünü söyler (@fig:expc-mixing). İki parçalı $d$-düzenli bir çizgenin, bir tarafta $1$, öteki tarafta $-1$ olan vektörle, $-d$ özdeğeri vardır. O zaman $\lambda = d$'dir ve lemma yararlı bir şey söylemez.

::: figure fig:expc-mixing {fig=d5-expc-mixing width=0.85}
$\mathbb{F}_{101}$ üzerinde, $x - y$ sıfırdan farklı bir kare olduğunda $x$ ile $y$'nin bağlandığı çizge. Bu çizgede $d = 50$ ve $\lambda = (1 + \sqrt{101})/2 \approx 5.52$'dir. Bir nokta rastgele bir $(S, T)$ ikilisine aittir. Bir halka için $S$ rastgeledir, $T$ ise $S$'de en çok ya da en az komşusu olan köşelerden oluşur. Bütün işaretler @eq:expc-mixing eşitsizliğinin iki doğrusu arasındadır.
:::

## Ayrıtlar üzerindeki kodlar

$G$, $N$ köşe üzerinde $d$-düzenli bir çizge olsun ve $n = Nd/2$ ayrıtını numaralayın. $C_0$ bir $[d, k_0, d_0]_q$ kodu, yani iç kod olsun. Her köşede, o köşenin $d$ ayrıtı için bir sıra seçin. $G$ ile $C_0$'ın Tanner kodu, her köşede o köşenin ayrıtlarındaki $d$ harfin $C_0$'ın bir kelimesini oluşturduğu bütün $x \in \mathbb{F}_q^n$ kelimelerinden oluşur. İç kod, ağırlığı çift sayı olan bütün kelimelerin koduysa, bir köşe tek bir parite denetimidir.

::: algorithm alg:expc-tanner (Ayrıtlar üzerindeki bir kodun denetim matrisi)
1. girdi: $G$'nin $n$ ayrıtının listesi ve $C_0$'ın bir $H_0$ parite denetim matrisi
2. her $v$ köşesi için ve $H_0$'ın her $(h_1, \dots, h_d)$ satırı için:
3. | uzunluğu $n$ olan ve $v$'deki $k$. ayrıtın yerinde $h_k$ elemanı, başka yerlerde 0 bulunan bir satır yazın
4. çıktı: $N(d - k_0)$ satırın matrisi
:::

::: lean alg:expc-tanner
:::

```go file=examples/D5/expander/expander.go region=tanner
var at []int // the edges at v
for e, uv := range edges {
    if uv[0] == v || uv[1] == v {
        at = append(at, e)
    }
}
for _, check := range inner {
    row := make([]int, len(edges))
    for k, e := range at {
        row[e] = check[k]
    }
    h = append(h, row)
}
```

::: theorem thm:expc-tanner-distance (Ayrıtlar üzerindeki bir kodun oranı ve uzaklığı) {lean="none: rests on lem:expc-mixing"}
$G$, $d \ge 1$ olmak üzere $N \ge 2$ köşe üzerinde $d$-düzenli bir çizge, $\lambda$ da @eq:expc-lambda eşitliğindeki gibi olsun. İç kodun oranı $r_0 = k_0/d$, göreli uzaklığı $\delta_0 = d_0/d$ ve $n = Nd/2$ olsun. O zaman Tanner kodunun oranı en az $2r_0 - 1$'dir ve sıfırdan farklı her kod kelimesinin ağırlığı en az şudur:
$$ n \, \delta_0 \Bigl( \delta_0 - \frac{\lambda}{d} \Bigr) . $$ {#eq:expc-tanner-distance}
:::

::: proof
Denetim matrisinin $N(d - k_0) = Nd(1 - r_0) = 2n(1 - r_0)$ satırı vardır. @prop:expc-ldpc-rate gereğince oran en az $1 - 2(1 - r_0) = 2r_0 - 1$'dir.

$F$, sıfırdan farklı bir kod kelimesinde harfi sıfırdan farklı olan ayrıtların kümesi, $S$ de bu ayrıtların uçlarının kümesi olsun. $S$'nin bir köşesinde harfler $C_0$'ın sıfırdan farklı bir kelimesini oluşturur, dolayısıyla $F$'nin en az $d_0$ ayrıtı orada buluşur. $F$'nin her ayrıtının iki ucu da $S$'dedir. @lem:expc-mixing gereğince
$$ d_0 |S| \le 2|F| \le e(S, S) \le \frac{d|S|^2}{N} + \lambda|S| . $$
$d|S|$ ile bölün: $|S| \ge N(\delta_0 - \lambda/d)$ elde ederiz. Demek ki $|F| \ge d_0|S|/2 \ge \frac{Nd}{2} \, \delta_0 (\delta_0 - \lambda/d)$'dir.
:::

Sınır yalnızca $\delta_0 > \lambda/d$ için bir şey söyler. Köşelerdeki ayrıtların her sırası için geçerlidir.

::: example ex:expc-k8 ($K_8$'in ayrıtları üzerinde Hamming kodu)
$K_8$ [[complete-graph|tam çizgesinin]] her köşesinin 7 ayrıtı vardır, dolayısıyla iç kod $[7, 4, 3]$ kodu olabilir (@fig:expc-zemor). Burada $n = 28$'dir. Komşuluk matrisi, $J$ bütün elemanları 1 olan matris olmak üzere $J - I$'dir, dolayısıyla özdeğerleri $7$ ve $-1$'dir ve $\lambda = 1$'dir. Oran en az $1/7$'dir, dolayısıyla boyut en az 4'tür. Sıfırdan farklı bir kod kelimesinin ağırlığı en az $28 \cdot \frac{3}{7} \cdot \frac{2}{7} \approx 3.4$'tür, dolayısıyla en küçük uzaklık en az 4'tür. $v$'deki ayrıtları öteki uçlarına göre sıralar ve @ex:expc-seven örneğindeki matrisi alırız. Program boyutu 6, en küçük uzaklığı 6 bulur.
:::

::: figure fig:expc-zemor {fig=d5-expc-zemor width=0.62}
@ex:expc-k8 örneğinde ağırlığı 6 olan bir kod kelimesi. Koyu ayrıtlar 1 harfini taşır. $S$'nin dört köşesinin her birinde üç koyu ayrıt buluşur ve iç kodun ağırlığı 3 olan bir kelimesini oluşturur.
:::

## İyi aileler ve bir çözücü

$d$-düzenli bir çizgeye, $d$ ve $-d$ dışındaki her özdeğerinin mutlak değeri en çok $2\sqrt{d - 1}$ ise Ramanujan çizgesi denir. A. Lubotzky, R. Phillips ve P. Sarnak, $p - 1$ sayısı 4'e bölünen her $p$ asalı için, $d = p + 1$ ile, böyle çizgelerin sonsuz ailelerini kurdu [@lubotzky1988]. Bunların arasında $-d$ özdeğeri bulunmayan aileler vardır ve orada $\lambda/d < 2/\sqrt{d}$'dir. $0 < \delta_0 < 1/2$ ve $h_2(\delta_0) < 1/2$ olan sabit bir $\delta_0$ ve oranı $1/2$'den büyük, göreli uzaklığı en az $\delta_0$ olan ikili iç kodlar alın. @prop:cbd-random-good gereğince bunlar yeterince büyük her $d$ için vardır. $d$ yeterince büyükse $\delta_0 > 2/\sqrt{d}$'dir ve bir çizge ailesinin Tanner kodları asimptotik olarak iyidir. D22 (Spektral Çizge Teorisi ve Genişleticiler) böyle çizgeleri ele alacak.

G. Zémor bu kodların çözücüsünü iyileştirdi. İki parçalı bir çizge aldı; böylece sol köşelerdeki ayrıtlar ayrıktır, sağ köşelerdekiler de öyle. Bir tur, iç kodu bütün sol köşelerde çözer, sonraki tur bütün sağ köşelerde çözer ve böyle sürer.

::: proposition prop:expc-zemor (Zémor'un çözücüsü, ispatsız) {lean="none: the decoder of Zemor is not in Mathlib; the book gives no proof"}
$G$, her tarafında $N$ köşe bulunan iki parçalı $d$-düzenli bir çizge ve $\lambda$ onun ikinci en büyük özdeğeri olsun. İç kod ikili ve en küçük uzaklığı $d_0 = \delta_0 d > 3\lambda$ olsun, $0 < \beta < 1$ de sabit olsun. O zaman turları dönüşümlü olan çözücü, $n = Nd$ olmak üzere, hata sayısı en çok aşağıdaki sayı olan her örüntüyü $O(\log n)$ turda düzeltir:
$$ \beta \, \frac{\delta_0}{2} \Bigl( \frac{\delta_0}{2} - \frac{\lambda}{d} \Bigr) n $$
Sabit $d$ için bütün turlar birlikte $O(n)$ işlemle yapılabilir.
:::

Teorem [@zemor2001] kaynağındandır. İfadesini [@barg2005, Lemma 2] kaynağından aldık. @exr:expc-bipartite-edges bu kodların uzaklığı üzerindeki sınırı ispatlar.

::: check chk:expc-spectral
1. $K_8$ çizgesinde $d = 7$ ve $\lambda = 1$'dir. @lem:expc-mixing, dörder köşeli iki ayrık küme için $e(S, T)$ hakkında ne söyler? Gerçek değer nedir?
2. Hangi iç kod $C(G)$'yi, kelimeleri her köşedeki derecesi çift sayı olan ayrıt kümeleri olan bir kod yapar? $d = 10$ ve $\lambda = 4$ için @thm:expc-tanner-distance onun uzaklığı hakkında ne söyler?
3. İç kodun oranı $1/2$'dir. @thm:expc-tanner-distance teoreminin oran sınırı ne söyler?
:::

---
title: "Simpleksel ve tekil"
source: content/G5-algebraic-topology/06-singular-homology/07-shom-comparison.md
source_hash: "2dcd353e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık iki homoloji teorimiz var. Simpleksel homoloji sonlu ve hesaplanabilirdir ama bir Delta kompleksine bağlıdır. Tekil homoloji yalnızca uzaya bağlıdır ama zincirleri sayılamazdır. Bu kısım birinciden ikinciye bir dönüşüm verir, bu dönüşümün bir izomorfizma olduğunu ifade eder ve sonuçları çıkarır: Betti sayıları ve Euler karakteristiği uzayın değişmezleridir.

## Karşılaştırma dönüşümü

$X$, uzayı $|X|$ olan bir Delta kompleksi olsun. Her $x$ $n$-simpleksinin $\sigma_x \colon \Delta^n \to |X|$ karakteristik dönüşümü vardır; bu, $|X|$'in bir tekil simpleksidir. Taban üzerinde $\theta(x) = \sigma_x$ ile $\theta \colon C^\Delta_n(X) \to C_n(|X|)$ dönüşümünü tanımlayın.

::: lemma lem:shom-comparison-chain-map (Karşılaştırma dönüşümü bir zincir dönüşümüdür) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
Her $x$ $n$-simpleksi ve her $i$ için $\sigma_x \circ \delta_i = \sigma_{d_i x}$ olur. Demek ki $\theta$ bir zincir dönüşümüdür ve $\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$ homomorfizmalarını indükler.
:::

::: proof
$t \in \Delta^{n-1}$ için @def:shom-delta-complex tanımındaki bağıntı $\sigma_x(\delta_i t) = [x, \delta_i t] = [d_i x, t] = \sigma_{d_i x}(t)$ verir. Demek ki
$$ \partial \theta(x) = \sum_i (-1)^i \sigma_x \circ \delta_i = \sum_i (-1)^i \sigma_{d_i x} = \theta(\partial x) , $$
ve @prop:shom-chain-map-homology $\theta_*$'ı verir.
:::

::: theorem thm:shom-simplicial-singular (Simpleksel ve tekil homoloji aynıdır) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
Her $X$ Delta kompleksi ve her $n$ için $\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$ dönüşümü bir izomorfizmadır.
:::

Kısım 7.3 teoremi ispatlar. İspat, bir çiftin uzun tam dizisine ve eksizyona ihtiyaç duyar; bunlar $|X|$'in homolojisini iskeletlerininkiyle karşılaştırır. İlk durumu şimdiden görünür. $n = 0$ için, $X$'in bir ayrıtlar zinciriyle birleştirilen köşelerinin $H^\Delta_0(X)$'teki sınıfı aynıdır ve bu sınıflar $|X|$'in yol bileşenleridir. Demek ki @thm:shom-h0 gereğince $H^\Delta_0(X) \cong H_0(|X|)$'tir. $n = 1$ ve bağlantılı bir $X$ için @thm:shom-hurewicz ve @prop:cw-presentation, $H_1(|X|)$'i $2$-iskeletten verir ve Smith normal biçimi aynı grubu simpleksel sınırlardan verir.

## Sonuçlar

Teoremle birlikte tekil homolojiyi herhangi bir Delta kompleksi yapısından okuyabiliriz. @ex:shom-tetrahedron, @prop:shom-torus, @prop:shom-rp2 ve @prop:shom-klein sonuçlarından $n = 0, 1, 2$ için
$$ H_n(S^2) \cong \mathbb{Z}, 0, \mathbb{Z} , \qquad H_n(T^2) \cong \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z} , $$
$$ H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0 , \qquad H_n(K) \cong \mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0 $$
ve $n \ge 3$ için $H_n = 0$ elde ederiz. Özellikle $H_2(S^2) \ne 0$ olduğundan $S^2$ büzülebilir değildir ve $S^2$, $T^2$, $\mathbb{R}P^2$ ve $K$'nin dört farklı homotopi tipi vardır. Bölüm 3 aynısını $\pi_1$'den buldu, ama burada gruplar değişmelidir ve matrislerden gelir.

Hemen üç sonuç daha çıkar. Birincisi, uzayları homeomorf olan iki Delta kompleksinin simpleksel homolojileri izomorftur, çünkü ikisi de uzayın tekil homolojisidir. @fig:shom-snf içindeki $7$ köşeli simit ile tek köşeli simit, programın bulduğu gibi, aynı grupları verir. İkincisi, $X$'in boyutu $d$'den büyük simpleksi yoksa, $n > d$ için $H_n(|X|) = 0$'dır, çünkü $C^\Delta_n(X) = 0$'dır. Üçüncüsü, $X$ sonlu ise bütün $H_n(|X|)$ grupları sonlu üreteçlidir. Tekil homolojinin tanımı bu olguların hiçbirini göstermez.

## Betti sayıları

::: definition def:shom-betti (Betti sayısı)
$X$, homoloji grupları sonlu üreteçli olan bir uzay olsun. $H_n(X)$'in $b_n(X)$ rankına (@def:fab-rank) $n$ derecesinde $X$ için **uzayın Betti sayısı** (Betti number of a space) denir. $H_n(X)$'in burulma alt grubunun değişmez çarpanları onun burulma katsayılarıdır.
:::

::: lean def:shom-betti
:::

@thm:fab-structure gereğince, $1$'den büyük $d_1 \mid d_2 \mid \cdots \mid d_k$ burulma katsayılarıyla $H_n(X) \cong \mathbb{Z}^{b_n(X)} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_k$'dir. Bu sayılar grubu belirler. $b_n$ Betti sayısı, $H_n(X) \otimes \mathbb{Q}$ vektör uzayının da boyutudur ve sonlu bir kompleks için @thm:shom-snf-homology $b_n = c_n - r_n - r_{n+1}$ verir.

::: proposition prop:shom-euler (Euler karakteristiği) {lean="none: this library has not stated it yet"}
$C$, $C_n = \mathbb{Z}^{c_n}$ olan ve $n < 0$ ve $n > N$ için $c_n = 0$ olan bir zincir kompleksi olsun. O zaman
$$ \sum_{n=0}^{N} (-1)^n c_n = \sum_{n=0}^{N} (-1)^n \operatorname{rank} H_n(C) . $$
:::

::: proof
@thm:shom-snf-homology gereğince, $r_0 = r_{N+1} = 0$ ile $\operatorname{rank} H_n(C) = c_n - r_n - r_{n+1}$'dir. $r_n + r_{n+1}$'in alterne toplamında $1 \le n \le N$ olan her $r_n$ iki kez, $(-1)^n$ ve $(-1)^{n-1}$ işaretleriyle geçer. Demek ki sadeleşir ve $(-1)^n (r_n + r_{n+1})$'in toplamı $0$'dır.
:::

Sonlu bir $X$ Delta kompleksi için, $c_n$ $n$-simplekslerin sayısı olmak üzere, $\chi(X) = \sum_n (-1)^n c_n$ sayısı Euler karakteristiğidir. @prop:shom-euler ve @thm:shom-simplicial-singular gereğince
$$ \chi(X) = \sum_n (-1)^n b_n(|X|) , $$ {#eq:shom-euler}
ve bu yalnızca $|X|$ uzayına bağlıdır. @sec:shom-examples kısmındaki Euler'in sayımının nedeni budur. Kürenin her üçgenlemesi için $V - E + F = b_0 - b_1 + b_2 = 1 - 0 + 1 = 2$'dir. Simidin her üçgenlemesi için $V - E + F = 1 - 2 + 1 = 0$'dır. Aynısı, $n$ boyutlu $c_n$ hücresi olan her sonlu CW kompleksi için geçerlidir; Bölüm 8 bunu hücresel homolojiyle ispatlar. Bir çokgen kelimesi için @eq:shom-euler eşitliği Bölüm 5'teki $\chi(w)$ sayısını açıklar.

## Yüzeyler

Euler karakteristiği her kapalı yüzeyin $b_2$'sini verir. $M_g$'nin $4 g$ kenarlı çokgeninin merkezine yeni bir köşe koyun ve onu çokgenin köşeleriyle birleştirin. Bu, çokgeni $4 g$ üçgene böler ve her üçgende merkez sonuncu olmak üzere bir Delta kompleksi elde ederiz. $2$ köşesi, $2 g + 4 g$ ayrıtı ve $4 g$ üçgeni vardır, dolayısıyla $\chi = 2 - 2 g$'dir. $b_0 = 1$ ve @cor:shom-h1-examples sonucundaki $b_1 = 2 g$ ile @eq:shom-euler eşitliği $b_2(M_g) = 1$ verir. Aynı biçimde $N_h$'nin çokgeni $\chi = 2 - 3 h + 2 h = 2 - h$ verir ve $b_1(N_h) = h - 1$ ile $b_2(N_h) = 0$ elde ederiz. $2$ boyutlu bir kompleksin $H_2$'si $2$-çevrimlerin grubu, yani bir serbest grubun bir alt grubu olduğundan burulması yoktur.

| Uzay | $b_0$ | $b_1$ | $b_2$ | $H_1$'in burulması | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| nokta | $1$ | $0$ | $0$ | yok | $1$ |
| $S^1$ | $1$ | $1$ | $0$ | yok | $0$ |
| $S^2$ | $1$ | $0$ | $1$ | yok | $2$ |
| $T^2$ | $1$ | $2$ | $1$ | yok | $0$ |
| $M_g$ | $1$ | $2 g$ | $1$ | yok | $2 - 2 g$ |
| $\mathbb{R}P^2$ | $1$ | $0$ | $0$ | $\mathbb{Z}/2$ | $1$ |
| $K$ | $1$ | $1$ | $0$ | $\mathbb{Z}/2$ | $0$ |
| $N_h$ | $1$ | $h - 1$ | $0$ | $\mathbb{Z}/2$ | $2 - h$ |

Yönlendirilebilir yüzeyler için $b_2 = 1$'dir ve burulma yoktur. Ötekiler için $b_2 = 0$ ve burulma $\mathbb{Z}/2$'dir. Simidin ve Klein şişesinin Euler karakteristikleri aynıdır, ama hem $b_1$ hem burulma farklıdır. Poincaré bir uzayın değişmezleri olarak tam bu sayıları, yani Betti sayılarını ve burulma katsayılarını kullandı. Noether sonradan bunların tek bir nesnenin, $H_n$ grubunun değişmezleri olduğunu gördü ve sayılardan gruplara geçiş, bu bölümün bakış değişikliğidir.

Burulma olduğunda bir cisim üzerindeki Betti sayıları $\mathbb{Z}$ üzerindekilerden farklıdır. $\mathbb{Z}/2$ üzerinde projektif düzlemin sınır matrisleri, @prop:shom-rp2 önermesindekilerin $2$ modülünde indirgenmişleridir ve $\partial_2$'nin rankı $2$'den $1$'e düşer. Demek ki $2$ modülünde Betti sayıları $1, 1, 1$ olur; alterne toplamları $1$'dir, yani $\chi$ aynıdır. Bölüm 9 bunu katsayılı homolojiyle kesinleştirir.

::: check chk:shom-comparison
1. $V$ köşesi, $E$ ayrıtı ve $k$ bileşeni olan sonlu bir çizgenin Betti sayıları nelerdir?
2. Bir Delta kompleksi için $c = (1, 3, 2)$ ve $b_1 = 1$'dir. $b_2$ nedir?
3. $S^2$, $T^2$, $\mathbb{R}P^2$ ve $K$'den hiçbir ikisinin homolojisinin aynı olmadığını tablodan gösterin.
:::

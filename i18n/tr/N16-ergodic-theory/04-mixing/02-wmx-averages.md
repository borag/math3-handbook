---
title: "Ortalamalarla ergodiklik"
source: content/N16-ergodic-theory/04-mixing/02-wmx-averages.md
source_hash: "3b1ff046"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ötelemenin $\mu(A \cap T^{-n}B)$ örtüşmesinin limiti yoktur, ama $n$ üzerinden ortalamasının vardır. Bu, ergodikliği belirler ve küçük bir fonksiyon ailesini test etmek yeter. Sonraki lemma böyle aileler sağlar.

::: lemma lem:wmx-pi-dense (Yoğun germe)
$\mathcal{C} \subseteq \mathcal{B}$, $X \in \mathcal{C}$ olan ve $\mathcal{B}$'yi üreten bir π-sistemi olsun. O zaman $C \in \mathcal{C}$ olmak üzere $1_C$ fonksiyonlarının doğrusal bileşimleri $L^2(\mu)$ içinde yoğundur.
:::

::: proof
$f \in L^2$ bütün $1_C$'lere ortogonal olsun. Aynısı gerçek ve sanal kısmı için de geçerlidir, dolayısıyla $f = f^+ - f^-$ gerçek olsun. $E \mapsto \int_E f^+ \, d\mu$ ve $E \mapsto \int_E f^- \, d\mu$ sonlu ölçüleri $\mathcal{C}$ üzerinde aynıdır. @thm:salg-uniqueness gereğince eşittirler, dolayısıyla hemen her yerde $f^+ = f^-$ ve $f = 0$ olur. @prop:hilb-perp-perp gereğince $1_C$ fonksiyonlarının kapalı germesi $L^2$'dir.
:::

Bir çarpım uzayındaki $A \times B$ dikdörtgenleri böyle bir π-sistemidir. $\emptyset$ ve $\Sigma_k$ ile birlikte $\Sigma_k$'deki silindirler de öyledir.

::: proposition prop:wmx-cesaro (Ortalamalarla ergodiklik)
Tersinir olsun ya da olmasın, her sistem için aşağıdakiler denktir.

1. Sistem ergodiktir.
2. Bütün $f, g \in L^2$ için $\frac1N \sum_{n=0}^{N-1} \langle U^n f, g \rangle \to \int f \, d\mu \int \overline{g} \, d\mu$ olur.
3. 2'deki limit, doğrusal germesi $L^2$ içinde yoğun olan bir $\mathcal{F} \subseteq L^2$ ailesindeki bütün $f, g$ için geçerlidir.
4. Bütün $A, B \in \mathcal{B}$ için $\frac1N \sum_{n=0}^{N-1} \mu(A \cap T^{-n}B) \to \mu(A)\mu(B)$ olur.
:::

::: proof
*1'den 2'ye.* Ergodik bir sistemde $U$'nun sabit kalan vektörleri sabit fonksiyonlardır ve onların üzerine izdüşüm $f \mapsto \int f \, d\mu$'dür. @thm:bkh-von-neumann gereğince $A_N f$ ortalamaları $L^2$ içinde $\int f \, d\mu$'ye yakınsar. $g$ ile iç çarpım alın.

*2'den 4'e.* $f = 1_B$ ve $g = 1_A$ alın.

*4'ten 3'e.* $\mathcal{F}$, gösterge fonksiyonlarının ailesi olsun.

*3'ten 2'ye.* $b_N(f, g) = \frac1N \sum_{n<N} \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu$ olsun. Bu, $f$'ye göre doğrusal, $g$'ye göre eşlenik doğrusaldır ve $\lvert b_N(f, g) \rvert \le 2 \lVert f \rVert \lVert g \rVert$'dir. Demek ki $b_N(f, g) \to 0$, $\mathcal{F}$'nin germesindeki $f$ ve $g$ için geçerlidir. Genel $f, g$ için, germede onlara yakın $f', g'$ seçin. $b_N(f - f', g) + b_N(f', g - g')$ farkı $N$'ye göre düzgün biçimde küçüktür.

*4'ten 1'e.* $T^{-1}A = A$ olsun ve $B = A$ alın. Ortalamanın bütün terimleri $\mu(A)$'dır, dolayısıyla $\mu(A) = \mu(A)^2$ olur.
:::

## Markov kaydırmaları

$P$, durağan dağılımı $\pi$ olan bir stokastik matris olsun. $\pi_i = 0$ olan durumlar $0$ olasılıkla ortaya çıkar, dolayısıyla yalnızca diğer durumlar önemlidir. Uzunluğu $a$ olan bir $u$ kelimesi, bir $v$ kelimesi ve $n \ge a$ için, $u$ ile başlayan ve $n$ yerinde $v$ bulunan bütün kelimelerin ölçülerini toplarız. @eq:mps-markov gereğince bu şunu verir:
$$ \mu([u] \cap \sigma^{-n}[v]) = \mu[u] \, (P^{n-a+1})_{u_{a-1} v_0} \, \frac{\mu[v]}{\pi_{v_0}} \qquad \text{eğer } \pi_{v_0} > 0 . $$ {#eq:wmx-markov-correlation}

::: theorem thm:wmx-markov (Ergodik Markov kaydırmaları)
$P$ stokastik bir $k \times k$ matris, $\pi P = \pi$ bir durağan dağılım ve $S = \{ i : \pi_i > 0 \}$ olsun.

1. $i \in S$ ve $P_{ij} > 0$ ise $j \in S$'dir. Demek ki $P$'nin, satırları ve sütunları $S$'de olan $P_S$ kısmı stokastik bir matristir.
2. $P$ ve $\pi$'nin tek yönlü ya da iki yönlü Markov kaydırması ancak ve ancak $P_S$ indirgenemez ise ergodiktir. Özel olarak, $P$ indirgenemez ise ergodiktir.
:::

::: proof
1. $j \notin S$ ise $0 = \pi_j = \sum_i \pi_i P_{ij}$'dir, dolayısıyla her $i \in S$ için $P_{ij} = 0$ olur.
2. Hemen hemen her dizinin bütün sembolleri $S$'dedir, dolayısıyla diğer durumları kaldırabilir ve $S = \{0, \dots, k - 1\}$ ve $P_S = P$ olduğunu varsayabiliriz. Artık bütün $\pi_i$'ler pozitiftir.

   $P$ indirgenemez olsun ve $q_N$, $\frac1N \sum_{n=1}^{N} P^n$'nin $i$ satırı olsun. Bu bir olasılık vektörüdür ve $q_N P - q_N$, $P^{N+1}$'in $i$ satırı ile $P$'nin $i$ satırının farkının $\frac1N$ katıdır, dolayısıyla $0$'a yakınsar. Buradan, $(q_N)$'nin bir alt dizisinin her limiti bir durağan dağılımdır. @thm:stationary-exists-unique gereğince yalnız bir durağan dağılım vardır, dolayısıyla $q_N \to \pi$ olur. Şimdi @eq:wmx-markov-correlation eşitliğinin $n$ üzerinden ortalamasını alın. Sonlu sayıdaki $n < a$ önemli değildir, dolayısıyla $\mu([u] \cap \sigma^{-n}[v])$'nin ortalamaları $\mu[u] \, \pi_{v_0} \mu[v] / \pi_{v_0} = \mu[u] \mu[v]$'ye yakınsar. Tek yönlü kaydırma için ispatı @lem:wmx-pi-dense ve @prop:wmx-cesaro önermesinin 3. biçimi tamamlar. İki yönlü kaydırma için, bütün $s \ge 0$ ile, $-s$'den $s$'ye kadar olan sembolleri belirleyen silindirleri kullanın. Bunlar, $u$'nun uzunluğu $2s + 1$ olmak üzere $\sigma^s[u]$ kümeleridir ve $n \ge t$ için $\mu(\sigma^s[u] \cap \sigma^{-n} \sigma^t[v]) = \mu([u] \cap \sigma^{-(n+s-t)}[v])$'dir. Demek ki ortalamaların limiti aynıdır.

   $P$ indirgenemez olmasın. O zaman bütün $n \ge 1$ için $(P^n)_{ij} = 0$ olan $i, j$ durumları vardır. $[i]$ ve $[j]$'nin ölçüleri pozitif olduğu hâlde, @eq:wmx-markov-correlation gereğince bütün $n \ge 1$ için $\mu([i] \cap \sigma^{-n}[j]) = \pi_i (P^n)_{ij} = 0$ olur. Bu, @thm:mps-ergodic-forms teoreminin 5. biçimiyle çelişir.
:::

## Simit dönüşümleri

$M$, $\det M \ne 0$ olan $d \times d$ boyutlu bir tam sayı matrisi olsun. @thm:mps-toral gereğince $\mathbb{T}^d$'nin $Tx = Mx$ dönüşümü $m$'yi korur. Yalnızca $\lvert \det M \rvert = 1$ için tersinirdir. İkiye katlama dönüşümü $d = 1$, $M = 2$ durumudur. Bir $p \ge 1$ için $\lambda^p = 1$ ise $\lambda$ karmaşık sayısı bir birim köktür.

::: theorem thm:wmx-toral (Ergodik simit dönüşümleri)
$\mathbb{T}^d$'nin, $\det M \ne 0$ olan $Tx = Mx$ dönüşümü ancak ve ancak $M$'nin hiçbir özdeğeri bir birim kök değilse ergodiktir.
:::

::: proof
$B = M^{\mathsf T}$ olsun. Özdeğerleri $M$'ninkilerle aynıdır, $\mathbb{Z}^d$'yi kendi içine birebir gönderir ve @eq:mps-wave-toral gereğince $e_k \circ T = e_{Bk}$'dir.

Önce bütün $p \ge 1$ ve bütün $k \in \mathbb{Z}^d \setminus \{0\}$ için $B^p k \ne k$ olduğunu varsayalım. $f \in L^2$ değişmez olsun ve Fourier katsayıları $c_k$ olsun. $f \circ T = \sum_k c_k e_{Bk}$ içinde $e_{Bk}$ dalgasının katsayısı $c_k$'dir, dolayısıyla $c_{Bk} = c_k$ olur. $k \ne 0$ olsun. $k, Bk, B^2k, \dots$ noktalarının hepsi birbirinden farklıdır, çünkü $i < j$ ile $B^i k = B^j k$, $B^{j-i} k = k$ verir. Hepsinin katsayısı $c_k$'dir ve $\lvert c_l \rvert^2$'lerin toplamı sonludur, dolayısıyla $c_k = 0$ olur. Böylece $f = c_0$'dır ve $T$ ergodiktir.

Şimdi, $p$ olabildiğince küçük olmak üzere, bir $p \ge 1$ ve $k \ne 0$ için $B^p k = k$ olsun. $e_k + e_{Bk} + \dots + e_{B^{p-1}k}$ fonksiyonu değişmezdir. Hiçbiri sabit olmayan $p$ farklı dalganın bir toplamıdır, dolayısıyla $T$ ergodik değildir.

Böyle bir $p, k$ çifti ne zaman vardır? $B^p k = k$ ise $1$, $B^p$'nin bir özdeğeridir ve $B^p$'nin özdeğerleri, $B$'nin $\lambda$ özdeğerlerinin $\lambda^p$ kuvvetleridir. Demek ki bir $\lambda$ bir birim köktür. Tersine, bir $\lambda$ özdeğeri için $\lambda^p = 1$ olsun. O zaman $\det(B^p - 1) = 0$'dır. Elemanları rasyonel olan tekil bir matrisin çekirdeğinde rasyonel bir $k \ne 0$ vektörü vardır ve $k$'nin bir katı $\mathbb{Z}^d$'dedir.
:::

Kedi dönüşümünün özdeğerleri $\frac{3 \pm \sqrt5}{2}$'dir, dolayısıyla ergodiktir. @fig:wmx-characters ispatın iki durumunu gösterir.

::: figure fig:wmx-characters {fig=n16-wmx-characters width=0.95}
$k \in \mathbb{Z}^2$ dalga sayılarının $M^{\mathsf T}$ altındaki yörüngeleri. Solda: kedi dönüşümü için $(1, 0)$'ın yörüngesi sonsuza kaçar. Sağda: satırları $(0, -1)$ ve $(1, 0)$ olan matris için yörüngenin dört noktası vardır.
:::

::: check chk:wmx-averages
1. Stokastik bir matrisin satırları $(\frac12, \frac12, 0)$, $(\frac13, \frac23, 0)$ ve $(0, \frac12, \frac12)$'dir. Markov kaydırması ergodik midir?
2. Hangi $a \ne 0$ tam sayıları için $\mathbb{T}$ üzerindeki $x \mapsto ax$ ergodiktir?
3. $R$, çemberin $\frac12$ kadar dönmesi olsun. $A = [0, \frac12)$ için ve $A = [0, \frac14)$ için $\lim_N \frac1N \sum_{n<N} m(A \cap R^{-n}A)$'yı bulun. Birinci değer $R$'nin ergodik olduğunu gösterir mi?
:::

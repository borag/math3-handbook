---
title: "Karıştırma"
source: content/N16-ergodic-theory/04-mixing/03-wmx-mixing.md
source_hash: "ea7240bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:wmx-mixing (Karıştırıcı sistem)
Bir sisteme, bütün $A, B \in \mathcal{B}$ için şu koşulu sağlıyorsa **karıştırıcı sistem** (mixing system) denir:
$$ \mu(A \cap T^{-n}B) \to \mu(A)\mu(B) \qquad \text{şu limitte: } n \to \infty . $$ {#eq:wmx-mixing}
$T$ karıştırıcıdır ya da güçlü karıştırıcıdır da deriz.
:::

@prop:wmx-cesaro önermesinin 4. biçimi gereğince karıştırıcı bir sistem ergodiktir. $\mu(A) > 0$ ise @eq:wmx-mixing, $\mu(T^{-n}B \cap A) / \mu(A) \to \mu(B)$ der: $A$'da başlayan bir nokta bulutunun, uzun bir süre sonra $B$'deki oranı, $A$ ne olursa olsun, $\mu(B)$'dir.

Karıştırmanın topolojik bir biçimi de vardır. $X$ kompakt bir metrik uzay olsun, $T$ sürekli ve karıştırıcı olsun ve boş olmayan her açık kümenin ölçüsü pozitif olsun. Boş olmayan açık $V, W$ için $\mu(V \cap T^{-n}W) \to \mu(V)\mu(W) > 0$ olur. Demek ki $V$, bütün büyük $n$ için $T^{-n}W$ ile kesişir ve $T$ [[topologically-mixing|topolojik karıştırıcıdır]].

## Hangi kümeler test edilmeli

::: proposition prop:wmx-dense-family (Yoğun bir aile üzerinde karıştırma)
Her sistem için aşağıdakiler denktir.

1. Sistem karıştırıcıdır.
2. Bütün $f, g \in L^2$ için $\langle U^n f, g \rangle \to \int f \, d\mu \int \overline{g} \, d\mu$ olur.
3. 2'deki limit, doğrusal germesi $L^2$ içinde yoğun olan bir ailedeki bütün $f, g$ için geçerlidir.
:::

İspat @exr:wmx-dense-family alıştırmasıdır. Bu, @prop:wmx-cesaro önermesinin 3'ten 2'ye adımının ortalamasız hâlidir. Demek ki silindirleri, dikdörtgenleri ya da dalgaları test etmek yeter. Sonraki test her seferinde tek bir küme kullanır.

::: proposition prop:wmx-renyi (Rényi)
$A \in \mathcal{B}$ ve $\mu(A \cap T^{-n}A) \to \mu(A)^2$ olsun. O zaman her $C \in \mathcal{B}$ için $\mu(C \cap T^{-n}A) \to \mu(C)\mu(A)$ olur. Demek ki her $A \in \mathcal{B}$ için $\mu(A \cap T^{-n}A) \to \mu(A)^2$ ise sistem karıştırıcıdır. Dönüşümün tersinir olması gerekmez.
:::

::: proof
$f = 1_A - \mu(A)$ olsun. O zaman $\int f \, d\mu = 0$ ve $\langle U^n f, f \rangle = \mu(A \cap T^{-n}A) - \mu(A)^2 \to 0$ olur. $G$, $\langle U^n f, g \rangle \to 0$ olan bütün $g \in L^2$'lerin kümesi olsun. Bu doğrusal bir uzaydır. Kapalıdır, çünkü bütün $n$ için $\lvert \langle U^n f, g \rangle - \langle U^n f, g' \rangle \rvert \le \lVert f \rVert \lVert g - g' \rVert$'dir.

$\int U^n f \, d\mu = 0$ olduğundan sabit fonksiyonlar $G$'dedir. Her $U^j f$, $G$'dedir: $U$ operatörü iç çarpımları korur, dolayısıyla $n \ge j$ için $\langle U^n f, U^j f \rangle = \langle U^{n-j} f, f \rangle \to 0$ olur. $H$, sabit fonksiyonların ve $j \ge 0$ olan bütün $U^j f$'lerin kapalı germesi olsun. O zaman $H \subseteq G$'dir. $g$, $H$'ye ortogonal ise bütün $n$ için $\langle U^n f, g \rangle = 0$, dolayısıyla $g \in G$ olur. @thm:hilb-decomposition gereğince her vektör, biri $H$'den ve biri $H^\perp$'den olan iki vektörün toplamıdır, dolayısıyla $G = L^2$'dir. $g = 1_C$ için bu, iddiadır.
:::

## Kaydırmalar ve simit dönüşümleri

::: theorem thm:wmx-mixing-examples (Örneklerde karıştırma)
1. $P$ ve $\pi$'nin tek yönlü ya da iki yönlü bir Markov kaydırması ancak ve ancak @thm:wmx-markov teoremindeki $P_S$ matrisi ilkel ise karıştırıcıdır. Demek ki her Bernoulli kaydırması karıştırıcıdır.
2. $\det M \ne 0$ olan bir $Tx = Mx$ simit dönüşümü ancak ve ancak ergodik ise karıştırıcıdır.
3. $\mathbb{T}^d$'nin hiçbir ötelemesi karıştırıcı değildir.
:::

::: proof
1. Önceki gibi $P_S = P$ olduğunu varsayabiliriz. $P^m$'nin yalnızca pozitif elemanları olsun. Devriğinin her sütununun toplamı $1$'dir, dolayısıyla @thm:perron-positive gereğince $q \to \infty$ iken $P^{mq}$'nun satırları $\pi$'ye yakınsar. O zaman $r = 0, \dots, m - 1$ için $P^{mq+r} = P^r P^{mq}$'nun satırları da $\pi$'ye yakınsar, çünkü $P^r$'nin her satırının toplamı $1$'dir. Demek ki $(P^n)_{ij} \to \pi_j$ olur ve @eq:wmx-markov-correlation, $\mu([u] \cap \sigma^{-n}[v]) \to \mu[u] \mu[v]$ verir. İki yönlü kaydırmada $\sigma^s[u]$ ve $\sigma^t[v]$ kümelerinin limiti aynıdır. Bu yarıyı @lem:wmx-pi-dense ve @prop:wmx-dense-family tamamlar. Tersine, kaydırma karıştırıcı olsun. O zaman sonlu sayıdaki çiftin her biri için $\pi_i (P^n)_{ij} = \mu([i] \cap \sigma^{-n}[j]) \to \pi_i \pi_j > 0$ olur, dolayısıyla büyük $n$ için $P^n$'nin bütün elemanları pozitiftir. Bir Bernoulli kaydırmasında $P_S$'nin bütün elemanları pozitiftir.
2. $T$ ergodik ve $B = M^{\mathsf T}$ olsun. @thm:wmx-toral ispatına göre $k \ne 0$ için $k, Bk, B^2k, \dots$ noktalarının hepsi birbirinden farklıdır. Demek ki $\langle U^n e_k, e_l \rangle = \langle e_{B^n k}, e_l \rangle$, en çok bir $n$ için $1$, diğer bütün $n$'ler için $0$'dır ve $0 = \int e_k \, dm \int \overline{e_l} \, dm$'ye yakınsar. $k = 0$ için iki taraf aynıdır. Şimdi @prop:wmx-dense-family önermesini kullanın.
3. $k \ne 0$ için $\langle U^n e_k, e_k \rangle = e^{2 \pi i n \, k \cdot \alpha}$ sayısının modülü her $n$ için $1$'dir, ama $\int e_k \, dm = 0$'dır.
:::

::: example ex:wmx-markov (Bir Markov kaydırmasının hatası)
@ex:mps-markov örneğindeki, satırları $(0.9, 0.1)$ ve $(0.5, 0.5)$ olan matrisi $\pi = (\frac56, \frac16)$ ile alın. Özdeğerleri $1$ ve $0.4$'tür. İki satırı da $\pi$'ye eşit olan $\Pi$ matrisi $P\Pi = \Pi P = \Pi^2 = \Pi$ eşitliklerini sağlar ve $P - \Pi = 0.4 \, (1 - \Pi)$'dir. Demek ki $P^n = \Pi + 0.4^n (1 - \Pi)$ ve
$$ \mu([0] \cap \sigma^{-n}[0]) = \pi_0 (P^n)_{00} = \tfrac56 \left( \tfrac56 + \tfrac16 \, 0.4^n \right) = \tfrac{25}{36} + \tfrac{5}{36} \, 0.4^n . $$ {#eq:wmx-markov-error}
Hata, $0.4^n$'nin sabit bir katıdır; logaritmik ölçekte eğimi $\log 0.4$ olan bir doğrudur (@fig:wmx-markov-error). $25$ adımdan sonra yaklaşık $1.6 \cdot 10^{-11}$'dir.
:::

::: figure fig:wmx-markov-error {fig=n16-wmx-markov-error width=0.8}
@ex:wmx-markov örneğinin $\mu([0] \cap \sigma^{-n}[0]) - \mu[0]^2$ hatası, logaritmik ölçekte. Noktalar $P$'nin kayan noktalı aritmetikteki kuvvetlerinden gelir. Hata, $10^{-15}$ yakınındaki yuvarlama hatasına ulaştığında çizgiden ayrılırlar.
:::

::: example ex:wmx-brownian (Brown hareketinin artışları)
$C$, Wiener ölçüsü $\mathbb{W}$ (@def:brown-wiener-measure) ile $w : [0, \infty) \to \mathbb{R}$ sürekli yollarının uzayı olsun ve $(Tw)(t) = w(t + 1) - w(1)$ olsun. @thm:brown-invariance gereğince $Tw$ yolu yine bir Brown hareketidir ve $w$'nin $[0, 1]$ üzerindeki kısmından bağımsızdır. Demek ki $T$, $\mathbb{W}$'yi korur. $0 \le s \le 1$ ve $n \ge 0$ olmak üzere yolun $\xi_n(s) = w(n + s) - w(n)$ parçaları bağımsızdır, dağılımları aynıdır ve $T$, $(\xi_0, \xi_1, \dots)$'yi $(\xi_1, \xi_2, \dots)$'ye gönderir. Bu, sembolleri yollar olan bir Bernoulli kaydırmasıdır.

Karıştırıcıdır. $A$ ve $B$ yalnızca yolun $[0, N]$ üzerindeki kısmına bağlı olsun. $n \ge N$ için $T^{-n}B$ kümesi $n$ anından sonraki artışlara bağlıdır, dolayısıyla $A$'dan bağımsızdır. Bütün $N$'ler için bu türden kümeler, $C$'nin σ-cebirini üreten bir π-sistemi oluşturur.
:::

::: check chk:wmx-mixing
1. $\mu(A) = 0$ ya da $\mu(A) = 1$ olsun. Bu $A$ ve her $B$ için @eq:wmx-mixing koşulunu kontrol edin.
2. Bir sistemin birim dönüşümü karıştırıcı olabilir mi?
3. @ex:wmx-markov örneğindeki Markov kaydırması için $\mu([0] \cap \sigma^{-n}[1])$'i ve limitini bulun.
:::

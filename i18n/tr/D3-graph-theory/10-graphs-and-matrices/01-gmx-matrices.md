---
title: Bir çizgenin matrisleri
source: content/D3-graph-theory/10-graphs-and-matrices/01-gmx-matrices.md
source_hash: "a3acca1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgenin biçimini duyabilir misiniz? Komşuluk matrisinin özdeğerleri ayrıt sayısını ve üçgen sayısını söyler. Ama çizgeyi her zaman belirlemez. Bu kısım standart çizgelerin özdeğerlerini ve aynı özdeğerlere sahip iki farklı çizgeyi bulur.

## Dört matris

$G$, köşeleri $1, \dots, n$ olan bir çizge olsun. A1 ona şu matrisleri verdi:

- $ij$ bir ayrıt olduğunda $a_{ij} = 1$, aksi hâlde $a_{ij} = 0$ olan komşuluk matrisi $A$ (@def:adjacency-matrix);
- derecelerin köşegen matrisi $D$;
- Laplace matrisi $L = D - A$ (@def:graph-laplacian);
- her ayrıta bir yön seçilerek elde edilen, her ayrıt için bir satırı olan, ayrıtın başlangıcında $-1$, sonunda $1$ elemanı bulunan geliş matrisi $B$ (@def:lap-incidence).

Bunlar $L = B^{\mathsf T}B$ (@prop:lap-incidence) ve
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{ij \in E(G)} (x_i - x_j)^2 $$ {#eq:gmx-laplacian-form}
eşitliklerini sağlar; ikincisi her $\mathbf{x} \in \mathbb{R}^n$ için geçerlidir (@prop:laplacian-form). $A^k$ matrisinin $(i, j)$ elemanı, $i$'den $j$'ye uzunluğu $k$ olan yürüyüşlerin sayısıdır (@thm:walks). Bu yüzden $A^2$'nin köşegeni dereceleri sıralar. $A^3$'ün $(i, i)$ elemanı ise $i$ köşesindeki üçgen sayısının iki katıdır, çünkü $i$ köşesindeki bir üçgen, her yönde bir tane olmak üzere iki kapalı yürüyüş verir. Dolayısıyla
$$ \operatorname{tr} A = 0 , \qquad \operatorname{tr} A^2 = 2m , \qquad \operatorname{tr} A^3 = 6 \cdot (\text{üçgen sayısı}) . $$ {#eq:gmx-traces}

## Spektrum

$A$ ve $L$ matrisleri simetriktir. Bu yüzden özdeğerleri gerçektir (@thm:symmetric-real-eigenvalues) ve her biri için $\mathbb{R}^n$'nin özvektörlerden oluşan bir ortonormal tabanı vardır (@thm:spectral-real).

::: definition def:gmx-spectrum (Çizgenin spektrumu)
Bir $G$ çizgesinin **spektrum**u (spectrum), komşuluk matrisinin özdeğerlerinin, her biri katlılığı kadar yazılarak oluşturulan $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$ listesidir. Laplace spektrumu, $L$'nin özdeğerlerinin $\mu_1 \le \mu_2 \le \dots \le \mu_n$ listesidir.
:::

::: lean def:gmx-spectrum
:::

Köşeleri yeniden numaralamak, bir permütasyon matrisi $P$ için $A$ yerine $P^{\mathsf T}AP$ koyar ve bu matrisin özdeğerleri aynıdır. Yani spektrum yalnızca çizgeye bağlıdır. Özdeğerlerin toplamı izdir ve $A^k$'nin özdeğerleri $\lambda_i^k$ sayılarıdır. Bu yüzden @eq:gmx-traces şunu verir:
$$ \sum_i \lambda_i = 0 , \qquad \sum_i \lambda_i^2 = 2m , \qquad \sum_i \lambda_i^3 = 6 \cdot (\text{üçgen sayısı}) . $$
$L$ için, birlerden oluşan $\mathbf{1}$ vektörü $L\mathbf{1} = \mathbf{0}$ eşitliğini sağlar, dolayısıyla $\mu_1 = 0$. @eq:gmx-laplacian-form gereğince her $\mathbf{x}$ için $\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$ olur, yani her $\mu_i \ge 0$. $G$ çizgesi $k$-düzenli ise $L = kI - A$ ve $\mu_i = k - \lambda_i$ olur.

::: proposition prop:gmx-spectra-examples (Bazı spektrumlar) {lean="none: needs the spectra of six families of graphs, and each one is a long computation"}
1. $K_n$'nin $n - 1$ özdeğeri bir kez, $-1$ özdeğeri $n - 1$ katlılıkla vardır.
2. $K_{p,q}$'nun $\sqrt{pq}$ ve $-\sqrt{pq}$ özdeğerleri birer kez, $0$ özdeğeri $p + q - 2$ katlılıkla vardır.
3. $C_n$ döngüsünün özdeğerleri $j = 0, 1, \dots, n - 1$ için $2\cos(2\pi j/n)$ sayılarıdır.
4. $n$ köşeli $P_n$ yolunun özdeğerleri $j = 1, \dots, n$ için $2\cos(\pi j/(n+1))$ sayılarıdır.
5. $Q_d$ küpünün $d - 2i$ özdeğeri, $i = 0, 1, \dots, d$ için $\binom{d}{i}$ katlılıkla vardır.
6. Petersen çizgesinin $3$ özdeğeri bir kez, $1$ özdeğeri beş kez, $-2$ özdeğeri dört kez vardır.
:::

::: proof
1. $A = J - I$ olur; burada $J$ birlerden oluşan matristir. $J\mathbf{1} = n\mathbf{1}$ ve $\mathbf{1}$'e ortogonal vektörlerin $n - 1$ boyutlu uzayındaki her $\mathbf{x}$ için $J\mathbf{x} = \mathbf{0}$ olur. 1 çıkarın.
2. Bir tarafa ait $A$ satırlarının hepsi eşittir, bu yüzden $A$'nın rankı 2'dir ve 0'ın katlılığı $p + q - 2$'dir. $\mathbf{x}$ vektörü, $p$ köşeli tarafta $\sqrt{q}$, öbür tarafta $\sqrt{p}$ olsun. Birinci taraftaki bir köşenin $q$ komşusu vardır, bu yüzden $(A\mathbf{x})_v = q\sqrt{p} = \sqrt{pq}\, x_v$. Öbür tarafta da aynısı geçerlidir. İkinci tarafta $-\sqrt{p}$ alırsak $-\sqrt{pq}$ buluruz.
3. $\omega = e^{2\pi i j/n}$ ve $x_v = \omega^v$ olsun. O zaman $(A\mathbf{x})_v = \omega^{v-1} + \omega^{v+1} = (\omega^{-1} + \omega)\, x_v = 2\cos(2\pi j/n)\, x_v$ olur. $j = 0, \dots, n - 1$ için $n$ vektör, farklı düğümlü bir Vandermonde matrisinin sütunları olduğu için doğrusal bağımsızdır. Yani katlılıklarıyla birlikte bütün özdeğerler bunlardır.
4. $\theta = \pi j/(n+1)$ ve $v = 1, \dots, n$ için $x_v = \sin(v\theta)$ olsun. O zaman $x_0 = x_{n+1} = 0$ olur ve $\sin((v-1)\theta) + \sin((v+1)\theta) = 2\cos\theta \sin(v\theta)$ eşitliği her köşede $(A\mathbf{x})_v = 2\cos\theta\, x_v$ verir. $2\cos\theta$ olarak bulunan $n$ sayı farklıdır, yani bütün özdeğerler bunlardır.
5. Köşeler $v \in \{0, 1\}^d$ kelimeleridir ve $v$, kendisinden yalnız bir yerde farklı olan $d$ kelimeye komşudur. $S \subseteq \{1, \dots, d\}$ kümesi için $x_v = (-1)^{|\{i \in S : v_i = 1\}|}$ olsun. $i$ yerindeki bir değişiklik $x$'in işaretini ancak ve ancak $i \in S$ ise değiştirir, bu yüzden $(A\mathbf{x})_v = (d - 2|S|)\, x_v$ olur. $2^d$ vektör ortogonaldir, dolayısıyla bağımsızdır ve $|S| = i$ olan $\binom{d}{i}$ tane $S$ kümesi vardır.
6. Petersen çizgesi 3-düzenlidir, komşu iki köşenin ortak komşusu yoktur ve komşu olmayan iki köşenin tek bir ortak komşusu vardır. @thm:walks gereğince bu, $A^2 = 3I + (J - I - A)$ yani $A^2 + A - 2I = J$ demektir. İlk vektörü $\mathbf{1}/\sqrt{10}$ olan, özvektörlerden oluşan bir ortonormal taban alın. $A\mathbf{x} = \lambda\mathbf{x}$ olan her diğer taban vektörü $\mathbf{x}$ için $(\lambda^2 + \lambda - 2)\mathbf{x} = J\mathbf{x} = \mathbf{0}$ buluruz. Yani $\lambda = 1$ ya da $\lambda = -2$. Dokuz özdeğerden $a$ tanesi 1, $b$ tanesi $-2$ ise $a + b = 9$ ve $3 + a - 2b = \operatorname{tr} A = 0$ olur. Dolayısıyla $a = 5$ ve $b = 4$.
:::

@fig:gmx-spectra bu spektrumlardan altısını çiziyor. $K_{2,3}$, $C_6$, $P_5$ ve $Q_3$ spektrumları 0'a göre simetriktir. Bu dört çizge iki parçalıdır ve @sec:gmx-eigenvalues bunun bir rastlantı olmadığını ispatlar.

::: figure fig:gmx-spectra {fig=d3-gmx-spectra width=0.8}
Altı çizgenin spektrumu; her biri $-3$ ile $4$ arasındaki bir doğru üzerinde. Bir nokta bir özdeğerdir ve üst üste yığılan noktalar katlılığı gösterir. Sağ uçtaki en büyük özdeğer, düzenli çizgeler $K_5$, $C_6$, $Q_3$ ve Petersen çizgesi için derecedir.
:::

## Eşspektrumlu çizgeler

::: definition def:gmx-cospectral (Eşspektrumlu çizgeler)
Spektrumları aynı olan iki çizge **eşspektrumlu**dur (cospectral).
:::

::: lean def:gmx-cospectral
:::

İzomorf çizgeler eşspektrumludur. Karşıtı geçerli değildir. @prop:gmx-spectra-examples gereğince $K_{1,4}$ yıldızının spektrumu $2, 0, 0, 0, -2$'dir. $C_4$ döngüsünün özdeğerleri $2, 0, 0, -2$'dir ve yalıtılmış bir köşe 0 özdeğerini ekler. Yani $K_{1,4}$ ile fazladan bir köşeli $C_4$, @fig:gmx-cospectral içinde görüldüğü gibi eşspektrumludur. Bunlardan biri bağlantılı, öbürü değildir ve dereceleri farklıdır. Yani spektrum bir çizgenin bağlantılı olup olmadığını söylemez. Ama $n$'yi, $m$'yi ve üçgen sayısını söyler. İki çizgenin Laplace spektrumları farklıdır: yıldız için $0, 1, 1, 1, 5$, öbür çizge için $0, 0, 2, 2, 4$. @thm:laplacian-components gereğince iki sıfır, iki bileşeni gösterir.

::: figure fig:gmx-cospectral {fig=d3-gmx-cospectral width=0.55}
Beş köşeli iki eşspektrumlu çizge. Solda: $K_{1,4}$ yıldızı. Sağda: $C_4$ döngüsü ve ayrıtı olmayan bir köşe. İkisinin de spektrumu $2, 0, 0, 0, -2$'dir.
:::

## Spektrumu hesaplamak

Boyutu 30 olan simetrik bir matrisin özdeğerleri, karakteristik polinomunun kökleriyle bulunmaz. Kararlı bir yöntem C. G. J. Jacobi'ye kadar uzanır. $p$ ve $q$ koordinatlarının düzlemindeki bir dönme, ortogonal bir $J$ matrisidir ve $J^{\mathsf T}MJ$ matrisinin özdeğerleri $M$'ninkilerle aynıdır. Açıyı, $J^{\mathsf T}MJ$'nin $(p, q)$ elemanı 0 olacak şekilde seçin.

::: algorithm alg:gmx-jacobi (Jacobi dönmeleriyle simetrik bir matrisin özdeğerleri)
Girdi: $n$ boyutlu gerçek simetrik bir $M$ matrisi. Köşegen dışındaki elemanlar bir toleransın altına inene kadar tekrarlayın:

1. $m_{pq} \ne 0$ olan her $p < q$ çifti için: $\theta = (m_{qq} - m_{pp}) / (2 m_{pq})$ olsun, $t$ sayısı $t^2 + 2\theta t - 1 = 0$ denkleminin mutlak değeri küçük olan kökü olsun ve $c = 1/\sqrt{1 + t^2}$ ile $s = tc$ olsun
2. $M$'nin $p$ ve $q$ sütunlarını, sonra $p$ ve $q$ satırlarını, $c$ ve $s$ ile kurulan dönme $J$ için $J^{\mathsf T}MJ$'nin sütunları ve satırlarıyla değiştirin

Çıktı: $M$'nin köşegeni.
:::

Her adım, köşegen dışındaki elemanların kareleri toplamını $2m_{pq}^2$ kadar azaltır. $p$ ve $q$ satır ve sütunlarındaki $2$ boyutlu blok kareleri toplamını korur. Yani köşegeni, $(p, q)$ ve $(q, p)$ elemanlarının kaybettiğini kazanır ve öbür köşegen elemanları değişmez. `examples/D3/spectral` içindeki `Eigenvalues` fonksiyonu yöntemi `float64` ile çalıştırır:

```go file=examples/D3/spectral/spectral.go region=jacobi
// the rotation with c = cos(phi) and s = sin(phi) where cot(2 phi) = theta
theta := (m[q][q] - m[p][p]) / (2 * m[p][q])
t := math.Copysign(1, theta) / (math.Abs(theta) + math.Sqrt(theta*theta+1))
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range n { // the columns p and q: m J
    mkp, mkq := m[k][p], m[k][q]
    m[k][p] = c*mkp - s*mkq
    m[k][q] = s*mkp + c*mkq
}
for k := range n { // the rows p and q: J^T m J, which has 0 at (p, q)
    mpk, mqk := m[p][k], m[q][k]
    m[p][k] = c*mpk - s*mqk
    m[q][k] = s*mpk + c*mqk
}
```

Paketin testleri @prop:gmx-spectra-examples içindeki her spektrumu bununla kontrol eder.

::: check chk:gmx-matrices
1. Bir çizgenin spektrumu $2, 0, 0, 0, -2$'dir. Kaç ayrıtı ve kaç üçgeni vardır?
2. $K_n$'nin Laplace spektrumunu bulun.
3. Dört köşeli ve iki ayrık ayrıtı olan çizgenin spektrumunu bulun.
:::

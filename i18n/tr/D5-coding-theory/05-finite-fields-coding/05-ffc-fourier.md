---
title: "Sonlu bir cisim üzerinde Fourier dönüşümü"
source: content/D5-coding-theory/05-finite-fields-coding/05-ffc-fourier.md
source_hash: "72a02115"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $F = \mathbb{F}_{q^m}$'dir, $n$ uzunluğu $q^m - 1$'i böler ve $\alpha \in F$'nin mertebesi $n$'dir. Karakteristik $q^m - 1$'i bölmez, dolayısıyla $n$, $F$'de tersinirdir.

## Dönüşüm ve tersi

::: definition def:ffc-fourier (Sonlu cisim üzerinde Fourier dönüşümü)
$v = (v_0, \dots, v_{n-1}) \in F^n$ olsun. Bunun **sonlu cisim üzerinde Fourier dönüşümü** (Fourier transform over a finite field), bileşenleri şunlar olan $V = (V_0, \dots, V_{n-1})$ kelimesidir:
$$ V_j = \sum_{i=0}^{n-1} v_i \alpha^{ij} . $$
:::

::: lean def:ffc-fourier
:::

$v(x) = v_0 + v_1 x + \dots + v_{n-1} x^{n-1}$ ile bu, $V_j = v(\alpha^j)$ olduğunu söyler. $\alpha^n = 1$ olduğu için $j$ indisini $n$ modülünde okuyabiliriz.

::: theorem thm:ffc-fourier-inverse (Ters dönüşüm)
$i = 0, \dots, n - 1$ için
$$ v_i = \frac{1}{n} \sum_{j=0}^{n-1} V_j \alpha^{-ij} . $$
Demek ki dönüşüm $F^n$'den $F^n$'ye birebir örtendir.
:::

::: proof
$j$ üzerinden toplam $\sum_k v_k \sum_j \alpha^{(k-i)j}$'dir. $k = i$ için içteki toplam $n$'dir. $k \ne i$ için $\beta = \alpha^{k-i}$ olsun. O zaman $\beta \ne 1$ ve $\beta^n = 1$'dir, dolayısıyla içteki toplam $(\beta^n - 1)/(\beta - 1) = 0$'dır. Demek ki çift toplam $n v_i$'dir. Formül dönüşümün birebir olduğunu gösterir ve $F^n$ sonludur.
:::

::: lean thm:ffc-fourier-inverse
:::

A2'nin [[discrete-fourier-transform|ayrık Fourier dönüşümünde]] $\alpha$'nın yerinde $e^{-2\pi i/N}$ ve iki tarafta da $1/\sqrt{N}$ çarpanı vardır (@def:cip-dft). O seçim dönüşümü üniter yapar. Sonlu bir cisim üzerinde çarpanın tamamı ters dönüşüme gider ve yuvarlama yoktur.

::: algorithm alg:ffc-fourier (Sonlu bir cisim üzerinde Fourier dönüşümü)
1. girdi: $v \in F^n$ ve mertebesi $n$ olan $\alpha \in F$
2. $j = 0, \dots, n - 1$ için: Horner yöntemiyle $V_j \leftarrow v(\alpha^j)$
3. $V$'yi döndürün
:::

::: lean alg:ffc-fourier
:::

Bu, $F$'de yaklaşık $n^2$ çarpım ve $n^2$ toplam gerektirir.

## Evrişim

$u, v \in F^n$ için $u * v$ evrişimi, bileşenleri $(u * v)_k = \sum u_i v_l$ olan kelimedir; toplam, $i + l \equiv k \pmod n$ olan bütün ikililer üzerindendir. Bu kelime, $u(x) v(x)$'in $x^n - 1$ modülündeki katsayılarını tutar.

::: proposition prop:ffc-convolution (Evrişim bir çarpıma dönüşür)
$U$, $V$ ve $W$ sırasıyla $u$, $v$ ve $w = u * v$'nin dönüşümleri olsun. O zaman her $j$ için $W_j = U_j V_j$'dir.
:::

::: proof
$\alpha^n = 1$ olduğu için $\alpha^{kj}$ yalnızca $k$'nin $n$ modülündeki değerine bağlıdır. Demek ki $W_j$, bütün $i, l$ ikilileri üzerinden $u_i v_l \alpha^{(i + l)j}$'nin toplamıdır ve bu $U_j V_j$'dir.
:::

::: lean prop:ffc-convolution
:::

## Küçük cisim üzerindeki kelimeler

$\mathbb{F}_q$ üzerindeki bir kodun kelimelerinin dönüşümleri, daha büyük olan $F$ cismi üzerindedir.

::: proposition prop:ffc-conjugate-spectrum (Eşlenik değerler)
$V$, $v \in F^n$'nin dönüşümü olsun. $v$'nin bütün harfleri, ancak ve ancak her $j$ için, indisler $n$ modülünde olmak üzere, $V_{qj} = V_j^q$ ise $\mathbb{F}_q$'dadır.
:::

::: proof
$a \mapsto a^q$ dönüşümü toplamsaldır, dolayısıyla $V_j^q = \sum_i v_i^q \alpha^{qij}$'dir. Bu, $v' = (v_0^q, \dots, v_{n-1}^q)$ kelimesinin dönüşümünün $qj$ indisindeki değeridir. Bütün $v_i$'ler $\mathbb{F}_q$'daysa $v' = v$ ve $V_j^q = V_{qj}$'dir. Tersine, bütün $j$'ler için $V_j^q = V_{qj}$ olsun. $\gcd(q, n) = 1$ olduğu için $qj$ indisi bütün kalanları tarar. Demek ki $v'$ ile $v$'nin dönüşümü aynıdır ve @thm:ffc-fourier-inverse gereğince $v' = v$'dir. Demek ki $v_i^q = v_i$ ve $v_i \in \mathbb{F}_q$'dur.
:::

::: lean prop:ffc-conjugate-spectrum
:::

Demek ki $\mathbb{F}_q$ üzerindeki bir kelime için bir indisteki değer, siklotomik yan kümenin tamamındaki değerleri belirler. $V_s = 0$ ise $V$, $K_s$'nin tamamında 0'dır.

::: example ex:ffc-spectrum (Uzunluğu 15 olan bir kelime)
$q = 2$ ve $\alpha$, @ex:ffld-f16 örneğindeki gibi olsun. $v(x) = 1 + x + x^4$ olan, uzunluğu 15 olan $v$ kelimesinin 1'leri 0, 1 ve 4'tedir. $v(\alpha) = 0$ olduğu için $j = 1, 2, 4, 8$ için $V_j = 0$'dır. Program $j = 0, 5, 10$ için $V_j = 1$, $j = 3, 11, 12, 14$ için $V_j = \alpha^5$ ve $j = 6, 7, 9, 13$ için $V_j = \alpha^{10}$ bulur. Örneğin $V_6 = V_3^2$'dir (@fig:ffc-fourier).
:::

::: figure fig:ffc-fourier {fig=d5-ffc-fourier width=1}
$\mathbb{F}_2$ üzerinde uzunluğu 15 olan bir kelime (üstte) ve $\mathbb{F}_{16}$ üzerindeki dönüşümü (altta). Aşağıdaki her çizgi bir siklotomik yan kümenin indislerini birleştirir. $2j$'deki değer, $j$'deki değerin karesidir.
:::

Dönüşüm ağırlığı da ölçer. $V$'yi, bütün $j$ tam sayıları için $V_{j+n} = V_j$ olan periyodik bir diziye uzatın. Bu dizinin doğrusal karmaşıklığı, $V_j = c_1 V_{j-1} + \dots + c_L V_{j-L}$ eşitliğini bütün $j$ tam sayıları için sağlayan $c_1, \dots, c_L \in F$ sabitlerinin bulunduğu en küçük $L \ge 0$'dır.

::: proposition prop:ffc-blahut (Blahut teoremi) {lean="none: needs the theory of the shortest register of a periodic sequence, which the module does not have; the proof is long"}
$V$, $v \in F^n$'nin dönüşümü olsun. $\operatorname{wt}(v)$ ağırlığı, periyodik $V$ dizisinin doğrusal karmaşıklığıdır.
:::

$v = 0$ için iki sayı da 0'dır. Bölüm 8 teoremi ispatlar ve onu çözmek için kullanır. @ex:ffc-spectrum örneğindeki kelimenin ağırlığı 3'tür, dolayısıyla 15 değeri, üç terimli bir indirgeme bağıntısını sağlar.

::: check chk:ffc-fourier
1. $n = 1$ olsun. $v = (v_0)$'ın dönüşümü nedir?
2. Uzunluğu $n$ olan $(1, 1, \dots, 1)$ kelimesinin dönüşümünü ve $(1, 0, \dots, 0)$'ın dönüşümünü bulun.
3. Bir $v \in \mathbb{F}_2^{15}$ kelimesi için $V_5 = \alpha$ olduğu söyleniyor. Bu neden olanaksızdır?
:::

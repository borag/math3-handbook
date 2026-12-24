---
title: "Karakterler"
source: content/N8-fourier-analysis/09-finite-abelian-groups/02-fagr-characters.md
source_hash: "4a4d9bf3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişmeli bir grup, birleşmeli ve değişmeli bir toplaması, bir $0$ sıfırı ve her $x$'in bir $-x$ negatifi olan bir $G$ kümesidir. Bir alt grup, $0$'ı içeren, toplamlar ve negatifler altında kapalı bir alt kümedir. Bu bölümde $G$ her zaman sonludur ve $|G|$ elemanlıdır. En önemli üç örnek şunlardır:

- $\mathbb{Z}/N\mathbb{Z}$, yani toplama altında $N$ modülündeki kalan sınıfları (@def:residue-class);
- iki grubun $G \times H$ çarpımı; burada $(x, y)$ ikilileri bileşen bileşen toplanır;
- $(\mathbb{Z}/q\mathbb{Z})^\times$, yani çarpma altında, $q$ modülündeki tersi olan sınıflar. $q \ge 2$ için bunlar $\gcd(a, q) = 1$ olan $a$ sınıflarıdır (@prop:inverse-mod-n). Burada işlem çarpım olarak yazılır, grubun sıfırı $1$'in sınıfıdır ve $a$'nın negatifi $a^{-1}$'dir.

Bir homomorfizma, gruplar arasında iki işleme uyan bir dönüşümdür.

::: definition def:fagr-character (Karakter)
Bir $G$ **sonlu değişmeli grubun karakteri** (character of a finite abelian group), $|\chi(x)| = 1$ olan ve şu eşitliği sağlayan bir $\chi : G \to \mathbb{C}$ fonksiyonudur:
$$ \chi(x + y) = \chi(x) \chi(y) \quad \text{şu elemanların her biri için: } x, y \in G . $$ {#eq:fagr-character}
:::

::: lean def:fagr-character
:::

Demek ki bir [[finite-abelian-character|karakter]], $G$'den, çarpma altında modülü $1$ olan sayılara bir homomorfizmadır. @eq:fagr-character eşitliğinden $\chi(0) = \chi(0)^2$, dolayısıyla $\chi(0) = 1$ ve sonra $\chi(-x) = \chi(x)^{-1} = \overline{\chi(x)}$ elde ederiz. Her yerde değeri $1$ olan fonksiyon bir karakterdir. Onu $\chi_0$ diye yazar ve ona aşikâr deriz.

$x \in G$ için $x, 2x, 3x, \dots$ toplamlarının hepsi birbirinden farklı olamaz. $j < l$ ile $jx = lx$ ise $(l - j)x = 0$ olur. $mx = 0$ olan en küçük $m \ge 1$, $x$'in mertebesidir. O zaman $\chi(x)^m = \chi(mx) = 1$ olur, dolayısıyla bir karakterin değerleri birim köklerdir (@def:uni-root-of-unity).

::: proposition prop:fagr-cyclic-characters ($\mathbb{Z}/N\mathbb{Z}$'nin karakterleri)
Her $k \in \mathbb{Z}/N\mathbb{Z}$ için
$$ \chi_k(j) = e^{2\pi i jk/N} $$ {#eq:fagr-cyclic}
fonksiyonu $\mathbb{Z}/N\mathbb{Z}$'nin bir karakteridir. Bu $N$ karakter birbirinden farklıdır, başka karakter yoktur ve $\chi_k \chi_l = \chi_{k+l}$ olur.
:::

::: proof
$j$ ya da $k$, $N$'nin bir katı kadar değiştiğinde $e^{2\pi i jk/N}$ değeri değişmez, dolayısıyla $\chi_k$, $\mathbb{Z}/N\mathbb{Z}$ üzerinde yalnızca $k$'nin sınıfına bağlı bir fonksiyondur. Üs kuralı @eq:fagr-character eşitliğini ve $\chi_k \chi_l = \chi_{k+l}$'yi verir. $k = 0, \dots, N - 1$ için $\chi_k(1) = e^{2\pi i k/N}$ değerleri birbirinden farklıdır, dolayısıyla karakterler de birbirinden farklıdır.

$\chi$ herhangi bir karakter ve $z = \chi(1)$ olsun. O zaman $z^N = \chi(N) = \chi(0) = 1$ olur. $N$. dereceden birim kökler $e^{2\pi i k/N}$ sayılarıdır, dolayısıyla bir $k$ için $z = e^{2\pi i k/N}$ ve $\chi(j) = \chi(1)^j = e^{2\pi i jk/N} = \chi_k(j)$ olur.
:::

::: lean prop:fagr-cyclic-characters
:::

$\mathbb{Z}/16\mathbb{Z}$'nin dört karakterinin gerçek kısımları @fig:fagr-characters içinde çizilmiştir. $k$'si büyük olan bir karakterin hızlı bir dalga olması gerekmez: $\chi_{13} = \chi_{-3} = \overline{\chi_3}$'tür ve $j$ noktalarında gerçek kısmı $\chi_3$'ünküdür. En hızlı dalga $\chi_8(j) = (-1)^j$'dir.

::: figure fig:fagr-characters {fig=n8-fagr-characters width=1.0}
$j = 0, \dots, 15$ ve $k = 1, 3, 8, 13$ için $\operatorname{Re} \chi_k(j) = \cos \frac{2\pi jk}{16}$ sayıları ve bunlardan geçen kosinüs eğrileri. $k = 3$ ve $k = 13$ eğrileri farklıdır, ama on altı noktadaki değerleri aynıdır.
:::

## Grupların çarpımları

::: proposition prop:fagr-product (Bir çarpımın karakterleri) {lean="none: Mathlib has no description of the characters of a product of finite abelian groups"}
$G$ ve $H$ sonlu değişmeli gruplar olsun. $\chi$ ve $\psi$, $G$ ve $H$'nin karakterleri ise
$$ (\chi \otimes \psi)(x, y) = \chi(x) \psi(y) $$ {#eq:fagr-product}
$G \times H$'nin bir karakteridir. $G \times H$'nin her karakteri, tek bir $(\chi, \psi)$ çifti için bu biçimdedir.
:::

::: proof
@eq:fagr-product içindeki çarpımın modülü $1$'dir ve iki çarpan da @eq:fagr-character eşitliğini sağladığından çarpım da sağlar. $\eta$, $G \times H$'nin bir karakteri olsun. O zaman $\chi(x) = \eta(x, 0)$ ve $\psi(y) = \eta(0, y)$, $G$ ve $H$'nin karakterleridir. $(x, y) = (x, 0) + (0, y)$ olduğundan $\eta = \chi \otimes \psi$ elde ederiz. Böyle yalnızca bir çift vardır, çünkü $(\chi \otimes \psi)(x, 0) = \chi(x)$ ve $(\chi \otimes \psi)(0, y) = \psi(y)$'dir.
:::

::: example ex:fagr-two-four ($\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$ grubu)
@prop:fagr-cyclic-characters gereğince $\mathbb{Z}/2\mathbb{Z}$'nin karakterleri $(-1)^{kx}$, $\mathbb{Z}/4\mathbb{Z}$'ninkiler $i^{ly}$'dir. Demek ki grubun, $k \in \{0, 1\}$ ve $l \in \{0, 1, 2, 3\}$ olmak üzere sekiz $(-1)^{kx} i^{ly}$ karakteri vardır. Bunlar @fig:fagr-product içindeki satırlardır. Tablo bu grubun $\mathbb{Z}/8\mathbb{Z}$'den farklı olduğunu gösterir: bütün karakterlerinin her değeri $1, i, -1, -i$ sayılarından biridir, oysa $\mathbb{Z}/8\mathbb{Z}$ üzerindeki $\chi_1$, $e^{2\pi i/8}$ değerini alır.
:::

::: figure fig:fagr-product {fig=n8-fagr-product width=0.95}
$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$'nin karakterleri. $(k, l)$ satırı, $(-1)^{kx} i^{ly}$'nin sekiz $(x, y)$ elemanındaki değerlerini içerir. Alt yarıda sağ kısım, sol kısmın zıt işaretlisidir.
:::

## Ortogonallik

$f, g : G \to \mathbb{C}$ fonksiyonları için şu iç çarpımı kullanırız:
$$ \langle f, g \rangle = \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) , \qquad \lVert f \rVert_2^2 = \langle f, f \rangle . $$ {#eq:fagr-inner}
Bu, Bölüm 3'te çember üzerinde olduğu gibi, grup üzerinden bir ortalamadır.

::: theorem thm:fagr-orthogonality (Karakterlerin ortogonalliği)
$\chi$, $G$'nin bir karakteri olsun. O zaman şu geçerlidir:
$$ \frac{1}{|G|} \sum_{x \in G} \chi(x) = \begin{cases} 1 & \text{eğer } \chi = \chi_0 , \\ 0 & \text{diğer durumlarda.} \end{cases} $$ {#eq:fagr-sum-rule}
Demek ki $G$'nin karakterleri ortonormaldir: $\langle \chi, \chi \rangle = 1$'dir ve $\chi \ne \psi$ için $\langle \chi, \psi \rangle = 0$'dır.
:::

::: proof
$\chi = \chi_0$ için bütün terimler $1$'dir. Diğer durumlarda $\chi(a) \ne 1$ olan bir $a \in G$ vardır. $x$ bütün $G$'yi dolaşırken $x + a$ da dolaşır, çünkü $x \mapsto x - a$ ters dönüşümdür. Demek ki $S = \sum_x \chi(x)$ şunu sağlar:
$$ S = \sum_x \chi(x + a) = \chi(a) \sum_x \chi(x) = \chi(a) S , $$
ve $(1 - \chi(a)) S = 0$ eşitliği $S = 0$ verir.

İki $\chi$ ve $\psi$ karakteri için $\overline{\chi} \psi$ fonksiyonu bir karakterdir ve $\langle \chi, \psi \rangle$ onun ortalamasıdır. Bu karakter ancak ve ancak her $x$ için $\psi(x) = \overline{\chi(x)}^{-1} = \chi(x)$ ise aşikârdır.
:::

::: lean thm:fagr-orthogonality
:::

$G = \mathbb{Z}/N\mathbb{Z}$ ve $\chi = \chi_m$ için @eq:fagr-sum-rule toplam kuralı şunu söyler: $\omega = e^{2\pi i/N}$ olmak üzere $\sum_j \omega^{jm}$, $N$ sayısı $m$'yi bölüyorsa $N$'ye, bölmüyorsa $0$'a eşittir. Bu, S23'ün kuvvetler toplamıdır (@prop:uni-power-sums); $m = 1$ durumu, $N \ge 2$ için, $N$. dereceden birim köklerin toplamının sıfır olduğunu söyler (@thm:uni-sum-zero). S23, Bölüm 10 bu kuralın ayrık dönüşümün temeli olduğunu söylemişti. Sıradaki kısım nedenini gösterir.

::: check chk:fagr-characters
1. Bir $\chi$ karakteri için neden $\chi(-x) = \overline{\chi(x)}$'tir?
2. $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$'nin kaç karakteri vardır ve bunlar hangi değerleri alır?
3. $\overline{\chi_2} \chi_5$'in $\mathbb{Z}/8\mathbb{Z}$ üzerindeki ortalaması nedir?
:::

---
title: Hankel determinantları
source: content/D2-combinatorics/02-lgv/05-lgv-hankel.md
source_hash: "993de664"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki matrislerin elemanları binom katsayılarıydı. Bu kısımda bir sayı dizisini alıp antiköşegenler boyunca sabit olan bir matrise yerleştiriyoruz ve determinantı yollarla hesaplıyoruz. @def:catalan-number ile verilen Catalan sayıları için bu determinantların hepsi 1'dir.

## Bir dizinin Hankel matrisi

::: definition def:lgv-hankel-determinant (Hankel determinantı)
$\mu_0, \mu_1, \mu_2, \dots$ bir sayı dizisi olsun ve $n \ge 1$, $s \ge 0$ olsun. $n$ mertebeli ve $s$ kaydırmalı Hankel matrisi, $n \times n$ boyutlu $(\mu_{i+j+s})_{i,j=0}^{n-1}$ matrisidir. Bu matrisin determinantına dizinin bir **Hankel determinantı** (Hankel determinant) denir. Kaydırma 0 olduğunda $H_n = \det(\mu_{i+j})_{i,j=0}^{n-1}$ yazarız.
:::

::: lean def:lgv-hankel-determinant
:::

Burada satırları ve sütunları 0'dan başlayarak numaralandırıyoruz, böylece köşedeki eleman $\mu_0$ olur. $1, 1, 2, 5, 14, 42, \dots$ Catalan sayıları için kaydırması 0 olan ilk üç Hankel determinantı şöyledir:
$$ \det(1) = 1 , \qquad \det \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} = 1 , \qquad \det \begin{pmatrix} 1 & 1 & 2 \\ 1 & 2 & 5 \\ 2 & 5 & 14 \end{pmatrix} = 1 . $$

## Catalan sayıları

@def:invol-dyck-path içindeki çizgeyi alın: $y \ge 0$ ve $x + y$ çift olan $(x, y)$ noktaları ile $U = (1, 1)$ ve $D = (1, -1)$ adımları. Her adım $x$'i 1 artırır, bu yüzden çizge döngüsüzdür. $i, j = 0, \dots, n - 1$ için $A_i = (-2i, 0)$ ve $B_j = (2j, 0)$ olsun. $A_i$'den $B_j$'ye giden bir yol, yarı uzunluğu $i + j$ olan ve $2i$ kadar sola kaydırılmış bir Dyck yoludur. Bu yüzden @prop:gf-dyck-count gereğince bunlardan $C_{i+j}$ tane vardır ve yol matrisi Catalan sayılarının Hankel matrisidir.

::: theorem thm:lgv-catalan-hankel (Catalan sayılarının Hankel determinantları) {lean="none: this library has only the cases n = 1, 2, 3, not a general n"}
Her $n \ge 1$ için
$$ \det(C_{i+j})_{i,j=0}^{n-1} = 1 \qquad \text{ve} \qquad \det(C_{i+j+1})_{i,j=0}^{n-1} = 1 . $$
:::

::: proof
İlk eşitliği yukarıdaki çizge ve @thm:lgv-lemma ile ispatlarız. İkincisi @exr:lgv-hankel-shifted alıştırmasıdır. $(\sigma, \mathbf{P})$ kesişmeyen bir aile olsun. Her $P_i$ yolu $x = -2i \le 0$ noktasından $x = 2\sigma(i) \ge 0$ noktasına gider, bu yüzden $x = 0$ doğrusu üzerinde tek bir noktası vardır. Bu noktanın yüksekliğine $y_i$ deyin. $x + y$ çift olduğu için yükseklik çifttir. $A_i$'den $2i$ adım boyunca yükselen bir yol en çok $2i$ yüksekliğine ulaşır ve aynı şekilde $2\sigma(i)$ adımda $B_{\sigma(i)}$'ye inmek zorundadır. Bu yüzden $y_i \le 2 \min(i, \sigma(i))$ olur.

Yollar kesişmez, bu yüzden $y_0, \dots, y_{n-1}$ olan $n$ yükseklik, $\{0, 2, \dots, 2n - 2\}$ kümesinden alınmış farklı çift sayılardır. Böyle $n$ sayı vardır, bu yüzden her biri bir kez görülür. $2n - 2$ yüksekliğine yalnızca $\min(i, \sigma(i)) = n - 1$ olan bir yol ulaşabilir, dolayısıyla $\sigma(n - 1) = n - 1$ ve $y_{n-1} = 2n - 2$ olur. Sonra $2n - 4$ yüksekliği için $i \ne n - 1$ olmak üzere $\min(i, \sigma(i)) \ge n - 2$ gerekir, dolayısıyla $\sigma(n - 2) = n - 2$ ve $y_{n-2} = 2n - 4$ olur. Bu biçimde aşağı inildiğinde $\sigma = \mathrm{id}$ ve her $i$ için $y_i = 2i$ bulunur.

$(-2i, 0)$ noktasından $(0, 2i)$ noktasına $2i$ adımda giden bir yol yalnızca $U$ adımlarını, $(0, 2i)$ noktasından $(2i, 0)$ noktasına giden bir yol yalnızca $D$ adımlarını kullanmak zorundadır. Demek ki $P_i$, $U^{2i} D^{2i}$ çadırıdır. Çadırlar kesişmez, çünkü $P_i$, apsisi $x$ olan düşey doğru üzerinde $2i - \lvert x \rvert$ yüksekliğindedir. Böylece işareti $+1$ ve ağırlığı 1 olan tek bir kesişmeyen aile vardır ve determinant 1'dir.
:::

@fig:lgv-hankel-dyck içindeki resim, $n = 4$ için çadırlardan oluşan aileyi gösteriyor. Buradaki adımlar E ve N adımları değildir, bu yüzden @lem:lgv-crossing uygulanamaz. Onun yerini $x = 0$ doğrusu üzerindeki yüksekliklerin sayımı alır: $\sigma = \mathrm{id}$ sonucunu ve aileyi tek bir akıl yürütmede verir.

::: figure fig:lgv-hankel-dyck {fig=d2-lgv-hankel-dyck width=1.0}
$\det(C_{i+j})_{i,j=0}^{3}$ için tek kesişmeyen aile. $P_i$ yolu, $A_i = (-2i, 0)$ noktasından $B_i = (2i, 0)$ noktasına giden çadırdır ve $i$'ye göre renklendirilmiştir; $P_0$ orijindeki tek noktadır. $x = 0$ doğrusu üzerinde çadırların yükseklikleri 0, 2, 4 ve 6'dır.
:::

Kaydırma 2 için cevap 1 değildir: `TestHankel` testi, $n \le 10$ için $\det(C_{i+j+2})_{i,j=0}^{n-1} = n + 1$ bulur.

## Motzkin yolları ve ağırlıklar

Uzunluğu $m$ olan bir [Motzkin yolu]{.idx}, $U$, $D$ adımlarını ve $H = (1, 0)$ yatay adımını kullanır, $(0, 0)$ noktasından $(m, 0)$ noktasına gider ve eksenin altına hiç inmez. Motzkin sayıları $M_m$ bu yolları sayar: $1, 1, 2, 4, 9, 21, 51, \dots$ $A_i = (-i, 0)$ ve $B_j = (j, 0)$ alın. @thm:lgv-catalan-hankel ispatı, $x = 0$ doğrusu üzerinde $y_i \le \min(i, \sigma(i))$ yükseklikleriyle aynen yürür ve $\det(M_{i+j})_{i,j=0}^{n-1} = 1$ sonucunu verir. Tek aile yine $U^i D^i$ çadırlarından oluşan ailedir. Kaydırma 1 farklıdır ve onu @exr:lgv-motzkin-hankel hesaplar.

Şimdi $k - 1$ yüksekliğinde biten her $D$ adımına $\lambda_k$ ağırlığını, $k$ yüksekliğindeki her $H$ adımına $b_k$ ağırlığını verin. $\mu_m$, uzunluğu $m$ olan Motzkin yollarının ağırlıkları toplamı olsun. Aynı çadır ailesi tek kesişmeyen ailedir ve $P_i$ çadırının $D$ adımları $i - 1, \dots, 0$ yüksekliklerinde biter. Bu yüzden şu eşitlik vardır:
$$ \det(\mu_{i+j})_{i,j=0}^{n-1} = \prod_{i=1}^{n-1} \lambda_1 \lambda_2 \cdots \lambda_i = \lambda_1^{n-1} \lambda_2^{n-2} \cdots \lambda_{n-1} . $$ {#eq:lgv-weighted-hankel}
$b_k$ ağırlıkları görünmez. Viennot [@viennot1985], bu ağırlıklı yolları [ortogonal polinomlar]{.idx}ın kombinatoryal bir teorisi için kullandı. Bu teoride $\mu_m$ bir ölçünün momentleridir, $\lambda_k$ ve $b_k$ ise polinomlarının üç terimli indirgeme bağıntısındaki sayılardır.

## Determinantların neyi belirlediği

Bir Hankel determinantı, dizinin terimlerinin bir polinomudur ve son terim bu polinoma basit bir biçimde girer. $H_n$ içinde $\mu_{2n-2}$ terimi yalnızca $(n - 1, n - 1)$ köşe elemanında bulunur. Determinantı son satır boyunca açın: $H_n = H_{n-1} \mu_{2n-2} + R$, burada $R$ yalnızca $\mu_0, \dots, \mu_{2n-3}$ terimlerine bağlıdır. Aynısı kaydırma 1 için de geçerlidir, bu kez köşede $\mu_{2n-1}$ vardır.

Bu yüzden kaydırması 0 ve 1 olan bütün Hankel determinantları sıfırdan farklıysa, bunlar diziyi terim terim belirler. Catalan sayıları için hepsi 1'dir ve bu özelliği taşıyan tek dizi Catalan sayılarıdır. Örneğin $\mu_0 = H_1 = 1$ ve $\mu_1 = 1$ olur, sonra $\mu_0 \mu_2 - \mu_1^2 = 1$ eşitliği $\mu_2 = 2$ verir ve $\mu_1 \mu_3 - \mu_2^2 = 1$ eşitliği $\mu_3 = 5$ verir.

::: check chk:lgv-hankel
1. $\det(C_{i+j+1})_{i,j=0}^{1}$ ve $\det(C_{i+j+2})_{i,j=0}^{1}$ değerlerini matrislerden hesaplayın.
2. $1, 1, 2, 4, 9$ Motzkin sayılarını kullanarak $\det(M_{i+j})_{i,j=0}^{2}$ değerini hesaplayın.
:::

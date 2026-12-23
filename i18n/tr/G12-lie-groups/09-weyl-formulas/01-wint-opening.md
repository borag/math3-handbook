---
title: "Rastgele bir üniter matrisin izi"
source: content/G12-lie-groups/09-weyl-formulas/01-wint-opening.md
source_hash: "19949c68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g$, $U(n)$'nin, toplam kütlesi $1$ olan Haar ölçüsüyle seçilen rastgele bir elemanı olsun. İzi rastgele bir karmaşık sayıdır. Şu ortalamalara bakarız:
$$ M_k(n) = \int_{U(n)} |\operatorname{tr} g|^{2k} \, dg , \qquad k = 0, 1, 2, \dots $$ {#eq:wint-moments}

| | $k = 1$ | $k = 2$ | $k = 3$ | $k = 4$ | $k = 5$ | $k = 6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $M_k(1)$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $M_k(2)$ | $1$ | $2$ | $5$ | $14$ | $42$ | $132$ |
| $M_k(3)$ | $1$ | $2$ | $6$ | $23$ | $103$ | $513$ |
| $M_k(4)$ | $1$ | $2$ | $6$ | $24$ | $119$ | $694$ |

Bu değerler kesindir ve Kısım 9.9 onları hesaplar. İkinci satır, @exr:sutw-catalan alıştırmasındaki [Catalan sayıları]{.idx}ndan oluşur. Her sütunda sayılar $k!$'e doğru büyür ve bu değere $n = k$ için ulaşırlar.

## Neden tam sayılar?

İz, $U(n)$'nin $\mathbb{C}^n$ temsilinin karakteridir. Tensör çarpımı aldığımızda karakterler çarpılır. Demek ki $(\operatorname{tr} g)^k$ şu temsilin karakteridir:
$$ (\mathbb{C}^n)^{\otimes k} = \mathbb{C}^n \otimes \dots \otimes \mathbb{C}^n \quad (k \text{ çarpan}) . $$
Bu temsil, $V$ indirgenemez temsilinin $m_V$ kopyasını içersin. @cor:pewe-characters gereğince bir karakterin mutlak değerinin karesinin ortalaması, katlılıklarının karelerinin toplamıdır:
$$ M_k(n) = \sum_{V} m_V^2 . $$ {#eq:wint-squares}
Demek ki $M_k(n)$ her $k$ ve her $n$ için bir tam sayıdır.

$k = 2$ ve $n \ge 2$ için $\mathbb{C}^n \otimes \mathbb{C}^n = S^2\mathbb{C}^n \oplus \Lambda^2\mathbb{C}^n$'dir. $M_2(n) = 2 = 1^2 + 1^2$ değeri, bu iki parçanın indirgenemez ve birbirinden farklı olduğunu söyler. $k = 3$ ve $n \ge 3$ için simetrik ve alterne tensörler iki parçadır. Geri kalan üzerinde çarpanların permütasyonları, boyutu $2$ olan indirgenemez temsillerinin kopyalarıyla etki eder; dolayısıyla geri kalan, eşit iki yarının toplamıdır. $6 = 1^2 + 1^2 + 2^2$ değeri, iki parçanın ve yarının indirgenemez ve birbirinden farklı olduğunu söyler. $k = 4$ ve $n = 3$ için $23$ sayısını açıklamak üzere bütün parçaları bilmemiz gerekir.

## Özdeğerler bağımsız değildir

İz yalnızca $g$'nin $e^{i\theta_1}, \dots, e^{i\theta_n}$ özdeğerlerine bağlıdır. Bunlar çember üzerinde $n$ bağımsız rastgele nokta mıdır? Bunu $n = 2$ için test ederiz. Bağımsız noktalar için $|e^{i\theta_1} + e^{i\theta_2}|^2 = 2 + 2\cos(\theta_1 - \theta_2)$'nin ortalaması $2$'dir. Ama $M_1(2) = 1$'dir. Demek ki cevap hayırdır ve $\cos(\theta_1 - \theta_2)$'nin ortalaması $-\frac12$'dir. İki özdeğer, çemberin karşılıklı taraflarında bulunma eğilimindedir.

Nedeni grubun biçimindedir. $U(2)$'de iki özdeğeri eşit olan bir matris bir skaler matristir. Bu matrisler, boyutu $4$ olan bir grupta bir çember oluşturur. Verilen iki farklı özdeğeri olan matrisler, boyutu $2$ olan bir küre oluşturur. Demek ki az sayıda matrisin birbirine yakın özdeğerleri vardır. Kısım 9.2 yoğunluğu hesaplar.

## Ne kullanıyoruz

Bölümün tamamında $G$ bir kompakt bağlantılı Lie grubu ve $T$, Lie cebiri $\mathfrak{t}$, Weyl grubu $W$ ve kökleri $\Phi$ olan bir maksimal simittir. $G$ ve $T$ üzerindeki integraller, toplam kütlesi $1$ olan $dg$ ve $dt$ Haar ölçülerini kullanır. Bir $\lambda \in X^*(T)$ ağırlığı için $T$ üzerindeki $e^\lambda$ fonksiyonu şöyle verilir:
$$ e^\lambda(\exp H) = e^{\lambda(H)} , \qquad H \in \mathfrak{t} . $$
Ağırlıklar $i\mathfrak{t}$ üzerinde gerçek değerler alır. Kısım 8.7'deki gibi $i\mathfrak{t}$'nin bir $C$ odasını sabit tutarız. Bu oda $\Phi^+$ pozitif köklerini, $\{\alpha_1, \dots, \alpha_\ell\}$ tabanını ve şunu verir:
$$ \rho = \tfrac12\sum_{\alpha \in \Phi^+} \alpha . $$ {#eq:wint-rho}
$U(n)$ ve $SU(n)$ için pozitif kökler olarak her zaman $j < k$ olan $\theta_j - \theta_k$ köklerini alırız. $G$ bir simit ise $\Phi$ boştur, $W$ aşikârdır, $\rho = 0$'dır ve boş bir çarpım $1$'dir. Bölümün bütün sonuçları bu durum için de geçerlidir.

::: check chk:wint-opening
1. $M_k(1)$'i tablo olmadan bulun.
2. $M_1(n)$'yi @eq:wint-squares eşitliğinden hesaplayın.
3. $g$, $U(n)$'nin rastgele bir elemanı olsun. $\operatorname{tr} g$'nin ortalaması nedir, $(\operatorname{tr} g)^2$'nin ortalaması nedir? Bir skaler matrisle çarpmayı kullanın.
:::

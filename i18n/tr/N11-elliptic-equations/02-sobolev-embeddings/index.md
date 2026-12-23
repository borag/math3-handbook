---
title: "Sobolev gömmeleri ve Rellich-Kondrachov teoremi"
source: content/N11-elliptic-equations/02-sobolev-embeddings/index.md
source_hash: "3834e1dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir davulun derisini ince bir iğneyle yukarı itin. Tek bir noktayı $1$ kadar kaldırmak ne kadar enerjiye mal olur? $\mathbb{R}^n$'de $B_\varepsilon$ yuvarı üzerinde, yüksekliği $1$ olan $u(x) = (1 - |x|/\varepsilon)_+$ konisini alın. Eğimi $1/\varepsilon$'dur, dolayısıyla enerjisi $\int |\nabla u|^2 \, dx = \omega_n \varepsilon^{n-2}$'dir. Bir doğru üzerinde bu $2/\varepsilon$'dur ve ince bir sivri uç pahalıdır. Uzayda $\frac{4\pi}{3} \varepsilon$'dur ve ince bir sivri uç neredeyse hiçbir şeye mal olmaz. Demek ki enerji için bir sınır, $\mathbb{R}^3$ üzerindeki bir fonksiyonun yüksekliğini sınırlamaz. Enerjinin dışında herhangi bir şeyi sınırlar mı?

Sınırlar. İnce bir sivri ucun hacmi azdır ve $u$'nun yüksek kuvvetleri yüksekliği hacme karşı tartar. @fig:esm-opening tek bir kuvvet için iki etkinin dengelendiğini gösteriyor.

::: figure fig:esm-opening {fig=n11-esm-opening width=0.95}
(a) $\mathbb{R}^3$'te, $0$'dan geçen bir doğru boyunca çizilmiş $u(x) = (1 - |x|^2)_+^2$ tümseği ve daha ince olan $u(2x)$ ve $u(4x)$ tümsekleri. (b) Üç tümseğin her biri için, soldan sağa: gradyanın $L^2$'deki normu ve fonksiyonun $L^4$, $L^6$ ve $L^{10}$'daki normları. Her norm, birinci tümsek için olan değerine bölünmüştür. Yalnızca $L^6$'daki norm, gradyanın normuyla aynı hızda düşer.
:::

Bir *gömme*, normlar arasında bir eşitsizliktir: her $u \in W^{1,p}$ ikinci bir uzaya aittir ve $u$'nun ikinci normu en çok bir sabit çarpı birincisidir. Bu bölüm $W^{k,p}$ uzaylarının $L^q$ uzaylarına ve Hölder sürekli fonksiyonların uzaylarına bütün gömmelerini bulur. Sonra daha fazlasını ister. $W^{1,p}(U)$'daki sınırlı bir diziden, $L^q(U)$'da yakınsayan bir alt dizi isteriz. Bu kompaktlık, kitabın geri kalanında çözümleri, özdeğerleri ve sabitleri üreten araçtır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir gömmenin üslerini ölçeklemeyle bulmak ve daha iyi hiçbir üssün işe yaramadığını bir örnekle göstermek;
- $p < n$ için Sobolev eşitsizliğini ve $p > n$ için Morrey eşitsizliğini ispatlamak;
- $W^{k,p}(U)$'daki bir fonksiyonun hangi uzaylarda olduğunu ve bölgenin neden önemli olduğunu söylemek;
- $W^{1,p}(U)$'daki sınırlı bir diziden yakınsak bir alt dizi çıkarmak ve bunun hangi yollarla başarısız olduğunu saymak;
- ortalaması $0$ olan ya da büyük bir küme üzerinde sıfır olan bir fonksiyonu gradyanıyla sınırlamak;
- radyal fonksiyonlar için en iyi sabiti ve ince bir koridoru olan bir bölgenin sabitini hesaplamak.

## Ön koşullar

Bölüm 1'den: yaklaşım (@prop:esb-local-approximation), genişletme (@thm:esb-extension) ve Lipschitz bölgeleri (@def:esb-lipschitz-domain). N6'dan: Hölder eşitsizliği (@thm:lsp-holder), kutupsal koordinatlar (@thm:cvar-polar) ve Kolmogorov-Riesz teoremi (@thm:lsp-kolmogorov-riesz). N3'ten: Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) ve [[holder-continuous|Hölder sürekli]] fonksiyonlar.

Bölüm 1'in gösterimi sürer. Özellikle $B_r(x)$ açık bir yuvardır, $p'$, $p$'nin eşlenik üssüdür ve test fonksiyonları $C_c^\infty(U)$'nun elemanlarıdır. $\mathbb{R}^n$'nin birim yuvarının hacmi $\omega_n$'dir, dolayısıyla küresinin alanı $n \omega_n$'dir. $0 < |E| < \infty$ olan ölçülebilir bir $E$ kümesi ve $u \in L^1(E)$ için ortalama şudur:
$$ u_E = \frac{1}{|E|} \int_E u \, dx , \qquad\text{ve}\qquad u_{x,r} = u_{B_r(x)} . $$
$D^2 u$, ikinci zayıf türevlerin matrisidir ve $|D^2 u|$, bunların karelerinin toplamının köküdür. $C$, satırdan satıra değişebilen bir sabittir. Neye bağlı olduğunu söyleriz.

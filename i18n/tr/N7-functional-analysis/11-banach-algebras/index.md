---
title: "Banach cebirleri ve Gelfand teorisi"
source: content/N7-functional-analysis/11-banach-algebras/index.md
source_hash: "b27ecb4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sum_n |c_n| < \infty$ olmak üzere $f(t) = \sum_{n \in \mathbb{Z}} c_n e^{i n t}$ olsun ve her gerçek $t$ için $f(t) \ne 0$ olduğunu varsayalım. O zaman $1/f$ süreklidir ve $2 \pi$ periyotludur. Onun Fourier serisi de mutlak yakınsar mı? $f(t) = 2 + \cos t$ için yanıtı hesaplayabiliriz. $1/f$'nin katsayıları $(2 - \sqrt3)^{|n|}$ gibi azalır ve @fig:gelf-opening içindeki resim onları logaritmik ölçekte gösteriyor.

::: figure fig:gelf-opening {fig=n7-gelf-opening width=0.95}
Solda: bir periyot üzerinde $2 + \cos t$ fonksiyonu. $1$ ile $3$ arasında kalır, dolayısıyla sıfırı yoktur. Sağda: $1 / (2 + \cos t)$'nin Fourier katsayılarının modülleri, logaritmik ölçekte. Bir doğru üzerindedirler, dolayısıyla geometrik olarak azalırlar.
:::

Genel bir $f$ için bir formül yoktur. Wiener 1932'de, $f$'nin yerel parçalarıyla yürüyen uzun bir akıl yürütmeyle, yanıtın her zaman evet olduğunu ispatladı. 1941'de Gelfand birkaç satırlık bir ispat verdi. Fourier serisi mutlak yakınsak olan fonksiyonlar bir Banach cebiri oluşturur. Bu cebir üzerindeki çarpımsal fonksiyoneller, $t$ noktalarındaki değerlendirmelerdir. Böyle hiçbir fonksiyonelin $0$'a göndermediği bir elemanın tersi vardır.

Bu bölüm bu teoriyi kurar. Bölüm 8'in spektrumunu operatörlerden bir Banach cebirinin elemanlarına genişletir ve her değişmeli Banach cebirini kompakt bir uzay üzerindeki sürekli fonksiyonlarla temsil eder. Bir involüsyonu olan ve $\lVert a^* a \rVert = \lVert a \rVert^2$ özdeşliğini sağlayan cebirler için bu temsil tamdır. Bu, normal bir operatörün sürekli fonksiyonlarını, karekökünü ve kutupsal ayrışımını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $B(X)$, $C(K)$, $\ell^1(\mathbb{Z})$ Banach cebirlerinde ve disk cebirinde hesap yapmak ve Neumann serisiyle tersleri bulmak;
- bir Banach cebirinin bir elemanının spektrumunu ve spektral yarıçapını bulmak;
- değişmeli bir Banach cebirinin karakterlerini bulmak ve karakter uzayını kompakt bir uzay olarak belirlemek;
- $\ell^1(\mathbb{Z})$'nin Gelfand dönüşümünü hesaplamak ve Wiener lemmasını ispatlamak;
- birimli değişmeli bir C*-cebirinin, karakter uzayı üzerindeki bütün sürekli fonksiyonların cebiri olduğunu ispatlamak;
- normal bir operatörün sürekli fonksiyonlarını oluşturmak, karekökleri ve kutupsal ayrışımları hesaplamak.

## Ön koşullar

N3'ten Neumann serisi (@prop:cmap-neumann) gerekir. A2'den pozitif matrisler ve karekökleri (@thm:spec-square-root) ile kutupsal ayrışım (@thm:spec-polar) gerekir. G1'den kompakt Hausdorff uzayları ve onların sürekli dönüşümleri (@thm:tcpt-homeomorphism) gerekir. Bu kitaptan Banach uzaylarının bölüm uzayları (@thm:bsp-quotient-banach) ve Bölüm 8'in spektrumu (@def:sptr-spectrum, @thm:sptr-nonempty, @thm:sptr-gelfand, @thm:sptr-self-adjoint) gerekir. Ayrıca Bölüm 7'nin zayıf-yıldız topolojisi, Banach-Alaoglu teoremi ve Stone-Weierstrass teoremi (@def:wtop-weak-star, @thm:wtop-alaoglu, @thm:wtop-de-branges) gerekir.

Skalerler, Bölüm 8'de olduğu gibi, karmaşıktır. Bir Banach cebiri $A$ ile, elemanları $a, b, c$ ile ve birimi $1$ ile gösterilir. $z 1 - a$ yerine $z - a$ yazarız. $K$ harfi telin operatörü değil, kompakt bir Hausdorff uzayıdır. $e_n$ dizilerinin $n$-inci yerinde $1$, öteki yerlerinde $0$ vardır; $\mathbb{T}$ birim çemberdir ve $\mathbb{N} = \{0, 1, 2, \ldots\}$'dir.

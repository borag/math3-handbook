---
title: Sıfır ölçülü kümeler, Lebesgue ölçütü ve ilk Lebesgue integrali
source: content/N3-real-analysis/13-lebesgue/index.md
source_hash: "ff703f25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi sınırlı fonksiyonların Riemann integrali vardır? N1 bunu özel durumlarda yanıtladı: sürekli fonksiyonlar, monoton fonksiyonlar, Thomae fonksiyonu. Rasyonel sayılarda $1$, irrasyonel sayılarda $0$ olan Dirichlet fonksiyonunun ise integrali yoktur. Fark, fonksiyonun süreksiz olduğu kümenin büyüklüğündedir. $[0, 1]$ aralığındaki rasyonel sayılar sonsuz ve yoğun bir küme oluşturur, ama uzunlukları toplamı herhangi bir $\varepsilon > 0$ sayısından küçük olan açık aralıkların içine sığarlar (@fig:leb-opening). Bu özelliğe sahip kümelerin ölçüsü sıfırdır.

::: figure fig:leb-opening {fig=n3-leb-opening width=0.85}
$[0, 1]$ aralığındaki ilk rasyonel sayılar $q_1 = 0$, $q_2 = 1$, $q_3 = \frac12$, $q_4 = \frac13$, $q_5 = \frac23$, $q_6 = \frac14$ ve böyle devam eden bir sıra ile yazılmıştır. $\varepsilon = \frac12$ için her $q_k$ sayısının çevresinde uzunluğu $\varepsilon / 2^{k}$ olan bir açık aralık vardır. Aralıklar $[0, 1]$ içindeki bütün rasyonel sayıları örter ve uzunlukları toplamı $\varepsilon$ eder.
:::

Henri Lebesgue 1902'de şunu ispatladı: $[a, b]$ üzerinde sınırlı bir fonksiyon ancak ve ancak süreksizlik noktaları kümesi sıfır ölçülü ise Riemann integrallenebilirdir. N1 bu ölçütü ispatsız verdi (@rem:ri-lebesgue). Bu bölüm ölçütü, bir fonksiyonun salınımı ve $[a, b]$ aralığının kompaktlığı ile ispatlar. Ölçüt, N1 içindeki bütün örneklere tek seferde karar verir. Ayrıca Riemann integralinin sınırlarını da gösterir. Hiçbir aralık içermeyen ve gösterge fonksiyonunun integrali olmayan kapalı bir küme vardır. $\int |\varphi - \psi|$ uzaklığına göre Cauchy dizisi olan ve Riemann integrallenebilir bir limiti bulunmayan basamak fonksiyonu dizileri vardır.

Bölümün ikinci yarısı daha geniş bir integral kurar. Frigyes Riesz'in yöntemini izleriz: basamak fonksiyonlarının artan dizileri üst fonksiyonları tanımlar ve üst fonksiyonların farkları Lebesgue integrallenebilir fonksiyonlardır. İhtiyaç duyduğumuz tek büyüklük kavramı sıfır ölçülü olmaktır. Her Riemann integrallenebilir fonksiyon aynı integral değeriyle Lebesgue integrallenebilirdir. Bölüm, ispatsız ifade edilen yakınsaklık teoremleri ve ölçü ve integral cildinin planıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir gerçek sayı kümesinin ölçüsünün sıfır olup olmadığına karar vermek ve bir aralığın sıfır ölçülü olmadığını ispatlamak;
- bir fonksiyonun bir noktadaki salınımını hesaplamak ve süreklilik noktalarını betimlemek için kullanmak;
- Riemann integrallenebilirlik için Lebesgue ölçütünü ispatlamak ve hangi fonksiyonların integrallenebilir olduğuna karar vermek için kullanmak;
- bir şişman Cantor kümesini betimlemek ve gösterge fonksiyonunun neden Riemann integrallenebilir olmadığını açıklamak;
- hemen her yerde geçerli özellikleri ifade etmek ve basamak fonksiyonlarının $\int |\varphi - \psi|$ uzaklığına göre neden tam olmadığını açıklamak;
- Lebesgue integralini basamak fonksiyonlarından Riesz yöntemiyle tanımlamak ve Riemann integralini genişlettiğini ispatlamak.

## Ön koşullar

N1 içinden bölüntüleri, üst ve alt toplamları ve Riemann integralini (@def:ri-partition, @def:lower-sum, @def:upper-sum, @def:refinement, @lem:ri-refinement, @def:riemann-integrable), Riemann ölçütünü (@thm:riemann-criterion) ve bir parça üzerindeki salınımı (@lem:ri-oscillation) bilmeniz gerekir. Ayrıca incelik değeri küçük Riemann toplamlarını (@thm:riemann-sums-converge), Thomae fonksiyonunu (@prop:cont-thomae) ve monoton fonksiyonların süreksizliklerini (@prop:monotone-discontinuities-countable) bilmeniz gerekir. Önceki bölümlerden Heine-Borel teoremini (@thm:cpt-heine-borel), Lebesgue sayısı lemmasını (@thm:cpt-lebesgue-number) ve Cantor kümesini (@def:cpt-cantor-set, @thm:cpt-cantor-set) bilmeniz gerekir. Son olarak $F_\sigma$ kümelerini (@def:baire-f-sigma, @thm:baire-continuity-points) ve $C[0, 1]$ üzerindeki tam olmayan $L^1$ uzaklığını (@prop:cmpl-l1-incomplete) bilmeniz gerekir.

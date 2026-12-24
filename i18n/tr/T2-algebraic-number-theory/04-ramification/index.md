---
title: "Dallanma ve Kummer-Dedekind teoremi"
source: content/T2-algebraic-number-theory/04-ramification/index.md
source_hash: "e05ac845"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 \equiv -5 \pmod p$ denkliğinin hangi $p$ asalları için çözümü vardır? $3$, $7$, $23$, $29$ ve $41$ için vardır, $11$, $13$, $17$, $19$, $31$ ve $37$ için yoktur. @fig:ramk-opening içinde $100$'den küçük asallar, $20$ modülündeki en küçük kalanlarının sütunlarında durur. İki tür asal hiçbir zaman aynı sütunu paylaşmaz. Demek ki $p$ asalı cevaba yalnızca $20$ modülündeki kalanıyla girer ve sonlu bir tablo sonsuz sayıda sorunun yerini tutar. $20$ cevabı neden bilir?

::: figure fig:ramk-opening {fig=t2-ramk-opening width=0.95}
$100$'den küçük ve $20$ ile aralarında asal olan asallar, her biri $20$ modülündeki kalanının sütununda. İçi dolu bir nokta, $x^2 \equiv -5 \pmod p$'nin çözümü olan bir $p$ asalıdır, içi boş bir nokta ise çözümü olmayan bir asaldır. Her sütunda yalnızca bir tür vardır.
:::

Soru idealler üzerinedir. Denkliğin ancak ve ancak $\mathbb{Z}[\sqrt{-5}]$'in $(p)$ ideali iki asalın bir çarpımı ise çözümü vardır. Bu bölüm, herhangi bir $K$ sayı cisminin $\mathcal{O}_K$ halkasında $(p)$'nin çarpanlarını sorar. Bunları $p$ modülündeki bir polinom verir ve $d_K$ diskriminantı, hangi $p$'ler için bir çarpanın tekrarlandığını söyler. $K$, $\mathbb{Q}$'nun bir Galois genişlemesi ise hemen hemen her $p$'nin Galois grubunun bir elemanı, yani kendi Frobenius elemanı da vardır; bunun mertebesi kalan sınıfı cisimlerinin derecesidir. Sonunda bu eleman $20$ modülündeki tabloyu açıklar ve karesel karşılıklılığı ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathcal{O}_K$'nin bir $p$ asal sayısının üstündeki asallarını, dallanma indeksleri ve kalan sınıfı dereceleriyle birlikte, bir polinomun $p$ modülündeki çarpanlarından bulmak;
- $p$'nin bir tam sayının indeksini bölüp bölmediğine Dedekind ölçütüyle karar vermek ve bir cismin kuvvetlerden oluşan tam tabanı olmadığını göstermek;
- $K$'de hangi asalların dallandığını diskriminanttan, ne kadar güçlü dallandıklarını ise diferentten söylemek;
- bir Galois grubunun $p$'nin üstündeki asallar üzerindeki etkisini ayrışma grubu ve eylemsizlik grubuyla betimlemek;
- siklotomik cisimlerde ve bir kübiğin parçalanma cisminde Frobenius elemanlarını hesaplamak;
- karesel karşılıklılığı, bir Frobenius elemanının bir kuadratik alt cisim üzerindeki etkisinden ispatlamak;
- her parçalanma biçiminin ne sıklıkla ortaya çıktığını öngörmek ve $p$ üzerindeki bir denkliğin bunu ne zaman belirlediğini söylemek.

## Ön koşullar

Bu ciltten [[ring-of-integers|tam sayılar halkası]] ve bir [[integral-basis|tam taban]] (Bölüm 1), $d_K$ diskriminantı ve bir tam sayının [[index-of-algebraic-integer|indeksi]] (Bölüm 2) ve bir idealin normu (Bölüm 3) gerekir. A7'den [[dedekind-domain|Dedekind bölgeleri]], $v_{\mathfrak{p}}$ değerlemeleri ve [[discrete-valuation-ring|ayrık değerleme halkaları]] (Bölüm 10), [[ring-localization|yerelleştirme]] (Bölüm 2) ile birlikte gerekir. A5'ten bir genişlemenin [[galois-group|Galois grubu]] (Bölüm 6), [[frobenius-automorphism|Frobenius otomorfizmalarıyla]] birlikte [[finite-field|sonlu cisimler]] (Bölüm 5) ve [[cyclotomic-field|siklotomik cisimler]] (Bölüm 7) gerekir. T1'den [[legendre-symbol|Legendre sembolü]] gerekir. Bazı ispatlar A3'ten Cauchy teoremini ve Burnside lemmasını, A4'ten ise Çin kalan teoremini ve bir esas ideal bölgesi üzerindeki modülleri de kullanır.

Bu bölümde $\sigma$ ve $\tau$ bir Galois grubunun elemanlarıdır. $K$'nin bir asalı $\mathcal{O}_K$'nin sıfırdan farklı bir asal idealidir; yanında başka bir sözcük olmayan “asal” ise bir asal sayıdır.

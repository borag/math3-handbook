---
title: Notlar
source: content/N10-dynamical-systems/07-logistic-family/notes.md
source_hash: "c8bd1820"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lojistik dönüşüm biyolojiye, mevsimlere göre üreyen nüfusların bir modeli olarak girdi. May'in 1976 tarihli derlemesi [@may1976], ekologlara bu türden en basit modelin her periyotta çevrimleri ve hiçbir periyodu olmayan yörüngeleri olduğunu gösterdi ve bu matematiğin erken öğretilmesini istedi. @fig:logi-opening içindeki çatallanma diyagramı, konunun en çok bilinen resimlerinden biri oldu.

Sharkovskii teoremini 1964'te, Rusça olarak, bir Ukrayna dergisinde yayımladı [@sharkovskii1964] ve teorem Sovyetler Birliği'nin dışında bir on yıl boyunca az bilindi. Li ve Yorke, periyot üç durumunu karışık kümelerle birlikte bağımsız olarak buldular [@li1975] ve makalelerinin başlığı kaos kelimesine matematiksel kullanımını verdi. @sec:logi-sharkovskii kısmındaki ana hatların izlediği, aralık döngüleriyle yapılan ispat Štefan'a aittir.

Metropolis, Stein ve Stein [@metropolis1973], tek maksimumlu birkaç ailenin süperkararlı parametrelerini hesapladı ve çevrimlerinin kelimelerinin her ailede aynı sırayla göründüğünü buldu. Singer [@singer1978], negatif Schwarz türevinin her kritik nokta için en çok bir çeken çevrime izin verdiğini ispatladı. Bu, bilgisayarın her parametrede neden tek bir çekici bulduğunu açıkladı. Milnor ve Thurston yoğurma teorilerini, lojistik aile için yoğurma dizisinin monotonluğuyla birlikte, 1977 tarihli bir ön baskıda yazdılar. Bu çalışma 1988'de yayımlandı [@milnor1988].

Feigenbaum $\delta$ sabitini 1975'te programlanabilir bir hesap makinesiyle buldu: önce lojistik aile için, sonra $\mu \sin(\pi x)$ için. Evrenselliği yeniden normalleştirme operatörüyle açıkladı [@feigenbaum1978]. Coullet ve Tresser aynı açıklamayı bağımsız olarak buldu. Lanford, sabit noktanın varlığını ve hiperbolikliğini bir bilgisayarla ispatladı [@lanford1982]. de Melo ve van Strien'in monografisi [@demelo1993], tek tepeli dönüşümlerin gerçek eksen üzerindeki teorisini 1990'ların başına kadar bir araya getirir.

## Buradan nereye

Bölüm 5, genel tek parametreli ailelerde flip ve eyer-düğüm çatallanmalarını inceler. Bu, @sec:logi-period-doubling kısmındaki çevrimlerin ve üç periyotlu pencerenin nasıl doğduğunu açıklar. $\mu > 4$ için $[0, 1]$ içinde kalan noktalar bir Cantor kümesi oluşturur ve lojistik dönüşüm bu küme üzerinde iki sembollü kaydırmaya eşleniktir. Bölüm 8 bunun için araçları geliştirir. Bölüm 10, lojistik ailenin kaosunu topolojik entropisi ve Lyapunov üssüyle ölçer ve mutlak sürekli değişmez ölçüsü olan parametrelerle karşılaşır. Matematiksel biyoloji cildi, lojistik dönüşümü ve akrabalarını ayrı kuşakları olan nüfusların modelleri olarak kullanır.

## Başka kitaplar

[@devaney2003], lojistik aileyi, Sharkovskii teoremini, Schwarz türevini ve yoğurmayı bu bölümün düzeyinde, çok sayıda resimle ele alır. [@strogatz2018, Bölüm 10], lojistik dönüşümü, periyot ikilenmesini ve Feigenbaum sabitlerini sayısal deneylerle tanıtır ve yeniden normalleştirmeyi bir hesapla açıklar. [@demelo1993], tek tepeli dönüşümler teorisinin başvuru kaynağıdır: yoğurma teorisi, Singer teoremi, gezgin aralıkların yokluğu ve yeniden normalleştirme.

Mathlib, bir dönüşümün periyodik noktalarını `Function.IsPeriodicPt` ile, en küçük periyodu da `Function.minimalPeriod` ile verir. Bu değer, periyodik olmayan bir nokta için $0$'dır [@mathlib2026]. `Function.IsPeriodicPt.minimalPeriod_dvd`, @lem:orb-prime-period lemmasındaki gibi her periyodun en küçük periyodun katı olduğunu söyler. `Function.minimalPeriod_eq_prime`, sabit olmayan ve $p$ asal sayıda adımdan sonra geri dönen bir noktanın en küçük periyodunun $p$ olduğunu söyler. @exr:logi-lean bunu kullanır. @thm:logi-period-three ispatındaki aralıklar `intermediate_value_Icc` ifadesinden gelir. Sharkovskii teoremi, Singer teoremi ve Feigenbaum sabitleri Mathlib'de yoktur.

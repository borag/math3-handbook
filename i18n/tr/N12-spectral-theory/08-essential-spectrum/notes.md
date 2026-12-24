---
title: "Notlar"
source: content/N12-spectral-theory/08-essential-spectrum/notes.md
source_hash: "d75a4827"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weyl [@weyl1909], sınırlı bir kuadratik formun spektrumunun yığılma noktalarının, sonsuz katlı özdeğerleriyle birlikte, tam sürekli bir form eklendiğinde değişmediğini ispatladı. Aynı makalede her sınırlı öz-eşlenik operatörün kompakt bir pertürbasyondan sonra köşegen olduğunu gösterdi (@exr:essp-weyl-form). @thm:essp-weyl-criterion teoreminin dizilerle verilen ölçütü onun adını taşır. Floquet [@floquet1883] periyodik katsayılı doğrusal diferansiyel denklemleri ve monodromilerini inceledi, Bloch da 1928'de bu fikri kristallerdeki elektronlara uyguladı. Kronig ve Penney [@kronigpenney1931] engellerden oluşan periyodik bir modeli kesin olarak çözdüler ve ince engeller limitinde @eq:essp-kronig-penney bantlarını buldular (@exr:essp-kronig-wells). Zhislin, van Winter ve Hunziker, birkaç elektronlu atomların esas spektrumunun yerini 1960 ile 1966 arasında belirlediler. Simon [@simon1983], $x^2 y^2$'nin, sonsuza gitmediği hâlde kompakt rezolvent verdiğini gösterdi.

## Buradan nereye

Bölüm 9, $\inf \sigma_{ess}$'in altındaki özdeğerleri min-maks ilkesiyle sayar; Bölüm 10, @thm:essp-schrodinger teoreminin $0$'ın aşağısında izin verdiği hidrojen özdeğerlerini bulur. Bölüm 12, $[0, \infty)$ üzerindeki sürekli spektrumu dalga operatörleriyle inceler. C14 cildi atomlar için Hunziker, van Winter ve Zhislin'in teoremini kullanır; N47, spektrumu bir Cantor kümesi olabilen hemen hemen Mathieu operatörünü ve rastgele potansiyelleri inceler. @sec:essp-fredholm kısmındaki Fredholm teorisi N7, Bölüm 9'dadır.

## Başka kitaplar

[@reedsimon1978, Kısım XIII.4 ve XIII.16] Weyl teoremini, Hunziker, van Winter ve Zhislin'in teoremini ve periyodik Schrödinger operatörlerinin bant yapısını ispatlar. [@teschl2014, Bölüm 6] Schrödinger operatörleri için esas spektrumu ve göreli kompakt pertürbasyonları ele alır. [@hislopsigal1996, Bölüm 7 ve 14] Weyl ölçütünü ve Weyl teoremini birçok örnekle verir. [@kuchment2016] periyodik operatörleri, Floquet-Bloch teorisini ve bantların yapısını derler.

Mathlib'de, sınırlı operatörlerle toplamlar ve çarpımlar için `IsCompactOperator.add`, `IsCompactOperator.comp_clm` ve `IsCompactOperator.clm_comp` ile birlikte, kompakt operatörler, `IsCompactOperator`, vardır. Esas spektrum, Weyl dizileri ve spektral ölçülü sınırsız öz-eşlenik operatörler yoktur [@mathlib2026]. @exr:essp-lean-compact, farkın kompakt olmasının geçişken bir bağıntı olduğunu ispatlar.

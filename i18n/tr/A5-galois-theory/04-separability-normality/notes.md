---
title: Notlar
source: content/A5-galois-theory/04-separability-normality/notes.md
source_hash: "16089b72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İlkel eleman, cisim sözcüğünden daha eskidir. Galois [@galois1846] 1830 tarihli makalesine onunla başladı. Farklı kökleri $a, b, c, \dots$ olan bir denklem verildiğinde, tam sayı katsayılı $V = Aa + Bb + Cc + \dots$ fonksiyonunu kurdu. Katsayıları, köklerin permütasyonları altındaki değerleri birbirinden farklı olacak biçimde seçti. O zaman her kök, $V$'nin rasyonel bir fonksiyonudur. Bu, parçalanma cismi için @thm:sepn-primitive-element teoremidir. Sonlu sayıda çakışmadan kaçınan katsayılar, @fig:sepn-primitive içindeki gibi aynı biçimde seçilir. Galois kökleri farklı varsaydı ve $\mathbb{Q}$ üzerinde bu bir kayba yol açmaz.

Steinitz [@steinitz1910] 1910'da cisimlerin ilk soyut teorisini yazdı. $\mathbb{F}_p(t)$ gibi mükemmel olmayan, karakteristiği $p$ olan cisimlerle karşılaştı ve bu bölümde incelenen ayrılabilir ve ayrılamaz genişlemeleri tanımladı. Ayrıca sonlu bir genişlemenin ancak ve ancak sonlu sayıda ara cismi varsa basit olduğunu ispatladı (@exr:sepn-steinitz).

Artin [@artin1944], Notre Dame derslerinde Galois teorisini doğrusal cebir etrafında yeniden kurdu. Onun anlamındaki normal genişlemeler, ayrılabilir polinomların parçalanma cisimleridir. İlkel eleman teoremi için verdiği ispat, @exr:sepn-artin alıştırmasındaki gibi ara cisimleri sayar. @sec:sepn-embeddings kısmındaki gömmelerin sayımı da onun yaklaşımını izler.

## Buradan nereye

Bölüm 5, mükemmel olan ve $\mathbb{F}_p$ üzerinde normal olan sonlu cisimleri kurar. Bu cisimlerin genişlemelerinin basit olduğunu ve çarpımsal devirli grubun bir üretecinin ilkel eleman olduğunu gösterir. Bölüm 6, normal ve ayrılabilir bir sonlu genişlemeye Galois genişlemesi der. @prop:sepn-aut-equality gereğince bunlar, tam olarak $[L : K]$ otomorfizması olan genişlemelerdir. Temel teorem, bu genişlemelerin ara cisimlerini Galois grubunun alt gruplarıyla eşler. @fig:sepn-primitive-lattice bu kafese ilk bakıştır. Bölüm 10, Galois grubunu hesaplamadan önce bir polinomun köklerinin farklı olup olmadığını test etmek için türevle en büyük ortak böleni kullanır.

`separable` paketi, Bölüm 1'deki `numfield` paketini içe aktarır. Mathlib'de [@mathlib2026] `Polynomial.derivative` formal türevdir. `Polynomial.Separable f` ifadesi, `Polynomial.separable_def` içindeki gibi, $f$ ile $f'$ polinomlarının aralarında asal olduğunu söyler. `Polynomial.nodup_roots`, ayrılabilirliği farklı köklere çevirir. `Irreducible.separable` ise karakteristik 0 için @thm:sepn-char-zero teoremidir. Mükemmel cisimler `PerfectField` ile gösterilir, sonlu cisimler için `PerfectField.ofFinite` vardır. Normal genişlemeler `Normal` ile gösterilir. @thm:sepn-normal-splitting teoreminin bir yönü için `Normal.of_isSplittingField` vardır. Gömmeler `Field.Emb` ile gösterilir ve `Field.finSepDegree` ile sayılır. Bu bölümün son kısmındaki teorem `Field.exists_primitive_element` olarak geçer.

## Başka kitaplar

[@dummitfoote2004, Kısım 13.5], $\mathbb{F}_p(t)$ üzerinde $x^p - t$ ve mükemmel cisimlerle birlikte ayrılabilir ve ayrılamaz polinomları ele alır. Normal genişlemeler ve ilkel eleman teoremi 14.2 ve 14.4 kısımlarında gelir. Oradaki ispat, ara cisimleri saymak için temel teoremi kullanır.

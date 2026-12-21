---
title: Notlar
source: content/T4-elliptic-curves/08-complex-tori/notes.md
source_hash: "7375bfa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Abel ve Jacobi, Legendre'in eliptik integrallerini tersine çevirdi. Abel 1827'de integrali tersine çevirdi ve iki bağımsız periyodu olan fonksiyonlar buldu [@abel1827b]. Bu, @exr:ctor-abel1827b alıştırmasındaki adımdır. Jacobi aynı teoriyi *Fundamenta nova* içinde teta fonksiyonlarıyla kurdu [@jacobi1829]. Eisenstein, bugün adını taşıyan kafes toplamlarından eliptik fonksiyonlar oluşturdu [@eisenstein1847]. Weierstrass, $\wp$ fonksiyonunu Berlin derslerinde verdi. $\mathbb{C}$ üzerindeki her kübiğin bir kafesten geldiği, yani @thm:ell-uniformization, modüler $j$ fonksiyonuna dayanır.

Gauss, AGM ile lemniskatla 1799'da karşılaştı. O yıl $M(\sqrt2, 1)$ sayısının, $\pi$'nin lemniskat sabiti $\varpi$'ye bölümü olduğunu fark etti. @sec:ctor-periods kısmındaki algoritma ona aittir.

## Buradan nereye

Bölüm 9, @thm:ctor-maps teoremindeki dönüşümleri, herhangi bir cisim üzerinde eğrilerin rasyonel dönüşümleri olarak, yani izojeniler olarak inceler. Bölüm 10, ek dönüşümleri olan kafesleri inceler. Burada $\tau$ sanal kuadratiktir ve $j(\tau)$ bir cebirsel tam sayıdır. Bölüm 12, Bölüm 4'teki regülatörün yanında, Birch ve Swinnerton-Dyer sanısında gerçek periyot $\Omega_E$'yi kullanır.

@prop:ctor-galois-torsion önermesindeki Galois etkisi, Serre'in açık görüntü teoremine (1972) götürür. Karmaşık çarpımı olmayan ve $\mathbb{Q}$ üzerinde tanımlı bir eğri için, sonlu sayıda $\ell$ asalı dışında her $\ell$ için $\rho_\ell$ örtendir.

## Başka kitaplar

[@silverman2009, Bölüm VI] bu bölümü daha derinlemesine işler. [@mckeanmoll1997] teoriyi fonksiyon tarafından, AGM ve modüler grupla kurar. [@cremona1997, Bölüm 3] periyotlar ve eliptik logaritma için AGM algoritmalarını verir.

Mathlib'de [@mathlib2026], `PeriodPair` bir taban ile verilen bir kafestir. `PeriodPair.weierstrassP` ve `PeriodPair.derivWeierstrassP` ise $\wp$ ve $\wp'$ fonksiyonlarıdır.

## Bağlantılar

N5, Bölüm 13, $\wp$ fonksiyonunu ve simidi bir eğri olarak kurar (@prop:ell-torus-curve). N2, Bölüm 14, dönel simidi parametrize eder (@eq:surf-torus). G3, Bölüm 10, cinsi tanımlar (@def:ggb-genus). Cins, son kısımda kullanılır.

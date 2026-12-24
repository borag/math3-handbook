---
title: "Notlar"
source: content/N12-spectral-theory/03-bounded-spectral-theorem/notes.md
source_hash: "9e9ef46a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, $\ell^2$ üzerindeki sınırlı kuadratik formlar için spektral teoremi, integral denklemler üzerine makalelerinin dördüncüsünde ispatladı [@hilbert1906]. Özdeğerlerin yanında, kendi limitleriyle tanımladığı integrallerle betimlediği bir “sürekli spektrum” buldu. $C[a, b]$ üzerindeki sürekli doğrusal fonksiyonellerin Stieltjes integralleri olduğunu göstermiş olan F. Riesz [@riesz1909], bu integralleri Stieltjes integralleri olarak yazdı [@birkhoffkreyszig1984]; @sec:spbd-borel kısmındaki ölçüler onların modern biçimidir. Riesz ayrıca teoremi formlar yerine operatörler için yeniden kurdu ve $E(t)$ spektral ailesini, $A$'nın polinomlarının monoton limitlerinden oluşturdu; bu, @exr:spbd-riesz-monotone alıştırmasının yoludur. Sz.-Nagy ile yazdığı kitap onu son biçimiyle verir [@riesznagy1955]. Herglotz, pozitif tanımlı dizileri, çember üzerindeki pozitif ölçülerin Fourier katsayıları olarak karakterize etti [@herglotz1911]. @sec:spbd-normal kısmındaki üniter operatörlerin spektral ölçülerinin arkasındaki sonuç budur.

Von Neumann soyut Hilbert uzayını ortaya koydu ve sınırsız öz-eşlenik operatörler için spektral teoremi ispatladı [@vonneumann1930]. Teoremi üniter duruma indirgemek için, @exr:spbd-von-neumann alıştırmasındaki gibi, Cayley dönüşümünü kullandı; teoremi sınırlı normal durumu içerir. Stone'un 1932 tarihli kitabı teoriyi spektral aileler biçiminde, birçok örnekle verdi [@stone1932]. Spektrumun Lebesgue ayrışımıyla saf nokta, mutlak sürekli ve tekil sürekli kısımlara ayrılması matematiksel fiziğin her yerinde kullanılır. Bir zamanlar egzotik sanılan tekil sürekli spektrumun orada doğal operatörler için ortaya çıktığı görüldü.

Lanczos sürecini 1950'de büyük matrislerin özdeğerlerini hesaplamak için ortaya koydu [@lanczos1950]. Golub ve Welsch 1969'da, bir Gauss kuralının düğümlerinin ve ağırlıklarının, bir Jacobi matrisinin özdeğerleri ve özvektörlerinin birinci bileşenlerinin kareleri olduğunu gösterdi [@golub1969]; bu, @prop:spbd-gauss-quadrature önermesidir.

## Buradan nereye

Bölüm 4 spektral teoremi ve çarpma biçimini, Cayley dönüşümü ya da rezolvent yoluyla, sınırsız öz-eşlenik operatörlere genişletir. O zaman $\mathbb{R}^n$ üzerindeki $-\Delta$ ve kuantum mekaniğinin Hamilton operatörleri çarpma operatörlerine dönüşür. Bölüm 5, Borel hesabının verdiği $e^{-itA}$ üniter gruplarını inceler ve Stone teoremini ispatlar. @sec:spbd-types kısmındaki ayrışım saçılma teorisinde geri gelir; orada mutlak sürekli alt uzay, sonsuza kaçan durumları taşır. @sec:spbd-computing kısmındaki, Jacobi matrisleri, ortogonal polinomlar ve Gauss kuralları arasındaki bağlantı hesaplama ciltlerinde ele alınır. C1, Bölüm 6, genel ağırlık fonksiyonları için Gauss kurallarını hesaplar; C3, Bölüm 10 ise Lanczos sürecini Gauss kuadratürü olarak okur.

## Başka kitaplar

[@reedsimon1972, Bölüm VII], sınırlı öz-eşlenik operatörler için spektral teoremi bu bölümün sırasıyla ispatlar: sürekli hesap, spektral ölçüler, çarpma biçimi, izdüşüm değerli ölçüler ve spektrumun ayrışımı. [@schmudgen2012, Bölüm 4 ve 5], izdüşüm değerli ölçüleri ayrıntılı olarak ele alır ve teoremi sınırlı ve sınırsız normal operatörler için ispatlar. [@teschl2014, Bölüm 3], Schrödinger operatörlerini hedefleyerek, spektral ölçünün Borel dönüşümü yoluyla kısa bir ispat verir. [@rudin1991, Bölüm 12], normal operatörler için teoremi değişmeli C*-cebirlerinin Gelfand teorisinden ispatlar; bu, @sec:spbd-normal kısmının N7 üzerinden izlediği yoldur.

Mathlib'de C*-cebirlerinin elemanları için, `H →L[ℂ] H` sınırlı operatörleri de içinde olmak üzere, `cfcHom` yıldız homomorfizması üzerine kurulmuş `cfc` sürekli fonksiyonel hesabı vardır; bileşke için `cfc_comp`, gerçek spektrumlar için `IsSelfAdjoint.mem_spectrum_eq_re` vardır. Sonlu boyutta `LinearMap.IsSymmetric.eigenvectorBasis` ve `LinearMap.IsSymmetric.eigenvalues` simetrik bir dönüşümü köşegenleştirir ve `LinearMap.IsSymmetric.orthogonalFamily_eigenspaces` özuzaylarının ortogonal olduğunu söyler. İzdüşüm değerli ölçüler ve Borel hesabı henüz Mathlib'de yoktur [@mathlib2026].

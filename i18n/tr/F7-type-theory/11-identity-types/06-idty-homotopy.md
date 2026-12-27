---
title: "Uzaylar olarak tipler"
source: content/F7-type-theory/11-identity-types/06-idty-homotopy.md
source_hash: "ad1ffdf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 11.3'ün grupoit yasaları yollar farkıyla geçerlidir ve yollar arasındaki bu yolların bir üst düzeyde kendi yasaları vardır. Bir tipi uzay, bir terimi nokta, bir yolu da yol olarak okuyun. O zaman yollar arasındaki bir yol, @fig:idty-opening içindeki gibi bir homotopidir ve düzeyler sonsuza kadar sürer. Bu okumada bir tip bir ∞-grupoittir ve Kısım 11.4'ün grupoit modeli yalnızca ilk düzeyi tutar. Bu okuma, tipleri yollarının bilgi taşımayı bıraktığı düzeye göre sınıflar.

::: definition def:idty-contractible (Büzülebilir tipler, önermeler ve kümeler)
$A$ tipinin aşağıdaki tipte bir terimi varsa $A$'ya **büzülebilir tip** (contractible type) denir:
$$ \mathrm{isContr}(A) = \Sigma c{:}A.\,\Pi x{:}A.\,\mathrm{Id}_A(c, x). $$
$\mathrm{isProp}(A) = \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y)$ tipinde bir terimi varsa $A$ bir önermedir. $\mathrm{isSet}(A) = \Pi x\,y{:}A.\,\mathrm{isProp}(\mathrm{Id}_A(x, y))$ tipinde bir terimi varsa $A$ bir kümedir.
:::

::: lean def:idty-contractible
:::

Büzülebilir bir tipin yollar farkıyla tek bir noktası vardır: merkez $c$ ve her noktaya giden bir yol. Bir önermenin yollar farkıyla en çok bir noktası vardır, bu yüzden noktası olan bir önerme büzülebilirdir. Küme, özdeşlik tipleri önerme olan bir tiptir. Yani $\mathrm{isSet}(A)$, @def:idty-uip içindeki biçimiyle $A$ için UIP'dir. Bunlar ilk üç h-düzeyidir: her $\mathrm{Id}_A(x, y)$ özdeşlik tipi $n$ düzeyindeyse $A$ tipi $n + 1$ düzeyindedir ve büzülebilir tipler 0 düzeyindedir. @fig:idty-hlevels üç düzeyi çizer. Hedberg teoremi gereğince `Nat` ve `Bool` kümedir, grupoit modelinin evreni ise küme değildir.

::: figure fig:idty-hlevels {fig=f7-idty-hlevels width=1.0}
İlk üç h-düzeyi. Büzülebilir bir tip, her noktaya yolu olan tek bir noktadır. Boş tip ya da tek bir nokta gibi bir önerme, bir noktası olur olmaz büzülebilirdir. Bir kümenin birçok noktası olabilir ve iki nokta arasında homotopi farkıyla en çok bir yol vardır. Grupoit modelinin evreni gibi bu üç düzeyin dışındaki bir tipte, bir noktada iki farklı ilmek vardır.
:::

Homotopi farkıyla tersi olan, uzaylar arasındaki bir fonksiyon bir denkliktir. Tip teorisinde ters, kendi yollarıyla birlikte gelmelidir ve bu verinin biçimi önemlidir.

::: definition def:idty-equivalence (Çift tersinir dönüşümler ve denklikler)
Bir $f : A \to B$ fonksiyonunun aşağıdaki tipte bir terimi varsa $f$'ye **çift tersinir dönüşüm** (bi-invertible map) denir:
$$ \mathrm{biinv}(f) = (\Sigma g{:}B \to A.\,\Pi x{:}A.\,\mathrm{Id}(g\,(f\,x), x)) \times (\Sigma h{:}B \to A.\,\Pi y{:}B.\,\mathrm{Id}(f\,(h\,y), y)). $$
Denkliklerin tipi $A \simeq B = \Sigma f{:}A \to B.\,\mathrm{biinv}(f)$ tipidir.
:::

::: lean def:idty-equivalence
:::

Tanım, birbirinden farklı olabilen bir sol ters $g$ ve bir sağ ters $h$ ister. O zaman her $y$ için yollarla $g\,y = g\,(f\,(h\,y)) = h\,y$ olur, yani her biri yollar farkıyla iki yanlı bir terstir. İki yolu da olan tek bir ters aynı denklikleri verir ama tipi genelde bir önerme değildir. Fonksiyon genişlemesiyle $\mathrm{biinv}(f)$ tipi bir önermedir, bu yüzden bir denklik, ek bir yapı taşımayan, yalnızca bir özelliği olan $f$'dir [@hottbook2013, Bölüm 4]. $A$'nın birim fonksiyonu, $g = h = \mathrm{id}$ ve $\mathrm{refl}$ yollarıyla bir denkliktir.

Lean'de bu kavram, Mathlib'in `α ≃ β` diye yazılan `Equiv` yapısıdır. Alanları `toFun`, `invFun`, `left_inv` ve `right_inv`'dir: iki eşitliği de olan tek bir ters. Eşitlikler `Prop` içinde ispat olduğundan, biçim seçimi orada fark yaratmaz.

## Univalence aksiyomu

İki tip arasındaki bir yol bir denklik verir. $\mathrm{Type}$ bir evren olsun. $A, B : \mathrm{Type}$ için şunu tanımlayın:
$$ \mathrm{idtoeqv} : \mathrm{Id}_{\mathrm{Type}}(A, B) \to A \simeq B $$
Tanım yol tümevarımıyla yapılır: $\mathrm{refl}_A$ noktasında $A$'nın birim denkliğini verir. Yollar farkıyla, $p$ noktasındaki ilk bileşeni $\mathrm{transport}^{\lambda X.\,X}(p, \cdot)$ fonksiyonudur, Lean'de `cast` bu fonksiyondur.

::: definition def:idty-univalence (Univalence aksiyomu)
Bir $\mathrm{Type}$ evreni için **univalence aksiyomu** (univalence axiom), her $A, B : \mathrm{Type}$ için $\mathrm{idtoeqv}$'nin bir denklik olduğunu söyler. $\mathrm{idtoeqv}$'nin tersi $\mathrm{ua} : A \simeq B \to \mathrm{Id}_{\mathrm{Type}}(A, B)$ ile yazılır.
:::

::: lean def:idty-univalence
:::

Yani univalence $\mathrm{Id}_{\mathrm{Type}}(A, B) \simeq (A \simeq B)$ der: tipler arasındaki yollar denkliklerle aynıdır. @fig:idty-univalence iki dönüşümü çizer. Aksiyomu Voevodsky önerdi ve onunla birlikte, denk yapıların eşit olduğu ve bütün kurulumların denkliğe saygı gösterdiği bir tip teorisi önerdi.

::: figure fig:idty-univalence {fig=f7-idty-univalence width=1.0}
Univalence aksiyomu. Solda evrende $A$'dan $B$'ye giden yolların tipi, sağda denkliklerin tipi var. $\mathrm{idtoeqv}$ dönüşümü sağa gider ve $\mathrm{refl}_A$'yı birim denkliğe gönderir. $\mathrm{ua}$ dönüşümü sola gider. İki bileşke yollar farkıyla birim dönüşümdür. Noktalar, her iki yanda da iki terim bulunan $A = B = \mathrm{Bool}$ durumunu gösterir.
:::

Univalence, Kısım 11.5'teki fonksiyon genişlemesi sorusunu karara bağlar.

::: theorem thm:idty-ua-funext (Univalence fonksiyon genişlemesini gerektirir) {lean="none: univalence is false in Lean, so the statement in Lean is empty"}
Π-tipleri, Σ-tipleri, özdeşlik tipleri ve univalence aksiyomunu sağlayan bir $\mathrm{Type}$ evreni olan Martin-Löf tip teorisinde, $A : \mathrm{Type}$ ve $B : A \to \mathrm{Type}$ için bütün $f, g : \Pi x{:}A.\,B\,x$ fonksiyonları için fonksiyon genişlemesi geçerlidir. İspat Voevodsky'ye aittir [@hottbook2013, Kısım 4.9].
:::

Awodey ve Warren kuralların homotopi okumasını verdi: özdeşlik tiplerini bir model kategorisinde yorumladılar, orada bir yol, homotopi teorisi anlamında bir yol nesnesidir [@awodey2009]. Univalence aksiyomu kurallarla tutarlıdır. Voevodsky, Kan simpleksel kümelerinde univalent evrenli bir model kurdu ve bunu Kapulkin ile Lumsdaine yazıya döktü [@kapulkin2021]. İspatı, erişilemez kardinallerle klasik küme teorisini kullanır. Cohen, Coquand, Huber ve Mörtberg, yapıcı bir metateoride kübik kümelerde modeli olan bir kübik tip teorisi verdi [@cohen2018]. Orada fonksiyon genişlemesi ve univalence teoremdir ve bir yol, bir aralıktan çıkan fonksiyondur. Martin-Löf tip teorisinin univalence ile, sonra da yüksek tümevarımsal tiplerle birlikte, bu kısımdaki gibi homotopiyle okunarak incelenmesine **homotopi tip teorisi** (homotopy type theory) denir [@hottbook2013].

## Sonlu tiplerin denklikleri

Sonlu tipler için denklikler listelenebilir. `examples/F7/idty` paketi onları sayar.

::: algorithm alg:idty-equivs (Küçük sonlu tiplerin denklikleri)
Girdi: $n$ ve $m$ boyutları. Çıktı: $\mathrm{Fin}\,n \to \mathrm{Fin}\,m$ çift tersinir dönüşümleri, sayıları ve bütün dönüşümlerin sayısı.

1. $\mathrm{Fin}\,n \to \mathrm{Fin}\,m$ biçimindeki $m^n$ dönüşümü değer listeleri olarak listeleyin.
2. Her $f$ dönüşümü için, $n^m$ tane $g : \mathrm{Fin}\,m \to \mathrm{Fin}\,n$ dönüşümü arasında, her $i$ için $g\,(f\,i) = i$ olan bir sol ters ve her $j$ için $f\,(g\,j) = j$ olan bir sağ ters arayın.
3. İkisi de varsa $f$'yi tutun.
:::

::: lean alg:idty-equivs
:::

`Example_equivs` örneği, `false` 0 ve `true` 1 olacak şekilde dört $\mathrm{Bool} \to \mathrm{Bool}$ dönüşümünü, sonra $n, m \le 3$ için $k/M$ sayılarını yazdırır:

```text
const false [0 0] left inverse false right inverse false
id          [0 1] left inverse true right inverse true
not         [1 0] left inverse true right inverse true
const true  [1 1] left inverse false right inverse false
n = 0: 1/1 0/1 0/1 0/1
n = 1: 0/0 1/1 0/2 0/3
n = 2: 0/0 0/1 2/4 0/9
n = 3: 0/0 0/1 0/8 6/27
```

Sayılar köşegende $n!$, köşegen dışında 0'dır ve `TestEquivCounts` testi bunu 4'e kadar kontrol eder. Böylece $\mathrm{Bool} \simeq \mathrm{Bool}$ tipinin iki elemanı vardır ve univalence gereğince $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ tipinin yollar farkıyla iki elemanı vardır, tıpkı grupoit modelindeki gibi. Kısım 11.7 bunu, Lean'in univalence'ı çürüttüğüne dair bir ispata dönüştürür.

::: check chk:idty-homotopy
1. $\mathrm{Unit}$'i büzülebilir yapan merkezi ve yolları verin.
2. $\mathrm{idtoeqv}(\mathrm{refl}_{\mathrm{Bool}})$ `true`'yu neye gönderir?
:::

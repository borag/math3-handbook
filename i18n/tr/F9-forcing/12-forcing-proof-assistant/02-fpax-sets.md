---
title: Tip teorisinde kümeler
source: content/F9-forcing/12-forcing-proof-assistant/02-fpax-sets.md
source_hash: "ede9b5b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2 = \{0, \{0\}\}$ kümesini bir ağaç olarak çizin. Kök kümenin kendisidir ve altında her eleman için bir nokta durur. $0$ elemanı boştur, bu yüzden noktasının altında hiçbir şey yoktur. $\{0\}$ elemanının altında bir nokta vardır. Bu, @fig:fpax-tree-set içindeki soldaki ağaçtır.

Sağdaki ağaç çok daha büyüktür. Kökün her doğal sayı için bir noktası vardır. $0$ noktası boştur ve diğer her noktanın altında bir nokta vardır. Yalnızca hangi elemanların bulunduğunu sorarsak yine $0$ ve $\{0\}$ elemanlarını görürüz. Demek ki iki ağaç aynı kümeyi gösterir.

::: figure fig:fpax-tree-set {fig=f9-fpax-tree-set width=0.95}
$\{0, \{0\}\}$ kümesi için iki ağaç. Soldaki ağaçta kökteki dallar iki doğruluk değerinin adlarını taşır. Sağdaki ağaçta doğal sayıların adlarını taşırlar. 0 dalı dışındaki bütün dallar aynı elemanı verir.
:::

## İndis tipi olan ağaçlar

Bir tip teorisi, bu türden bir özyineleme ile bir tip tanımlamamıza izin verir. Tanım F3'tedir (@def:stl-pre-set) ve onu burada evreni göz önünde tutarak yineliyoruz.

::: definition def:fpax-pset (Ağaç olarak kümeler)
$\mathcal{U}$ bir tipler evreni olsun. Burada anlatılan **ağaç olarak kümeler** (sets as trees) bakışının üç parçası vardır. $\mathcal{U}$ üzerinde bir *ağaç*, $\mathcal{U}$ içindeki bir $\alpha$ tipi ile her $i : \alpha$ için bir $x_i$ ağacından oluşur. Onu $(x_i)_{i : \alpha}$ ile gösteririz. Ağaçlar üzerinde özyineleme ile, $(x_i)_{i : \alpha}$ ve $(y_j)_{j : \beta}$ ağaçlarına şu koşullar sağlanırsa *küme olarak eşit* denir:

- her $i$ için öyle bir $j$ vardır ki $x_i$ ve $y_j$ küme olarak eşittir ve
- her $j$ için öyle bir $i$ vardır ki $x_i$ ve $y_j$ küme olarak eşittir.

$\mathcal{U}$ üzerinde bir *küme*, küme olarak eşit olan ağaçların bir sınıfıdır. Bir $x$ ağacının kümesi, $x$ ve $y_j$ küme olarak eşit olacak şekilde bir $j$ varsa, $(y_j)_{j : \beta}$ ağacının kümesinin bir elemanıdır.
:::

Eşitlik, olması gerektiği gibi, dalların sırasını ve tekrarları göz ardı eder. Mathlib'de `Type u` evreni üzerindeki ağaçlar, `Type` ve `Func` alanlarıyla `PSet.{u}` tipini oluşturur. Eşitlik `PSet.Equiv`, kümelerin tipi ise `ZFSet.{u}` ile verilir.

::: example ex:fpax-two-trees (Bir küme, iki ağaç)
Şekildeki iki ağaç ve bunların aynı küme olduğunun ispatı Lean 4'te şöyledir.

```lean
def tree₁ : PSet.{0} := ⟨Bool, fun b => cond b {∅} ∅⟩

def tree₂ : PSet.{0} := ⟨ℕ, fun n => if n = 0 then ∅ else {∅}⟩

theorem trees_equiv : PSet.Equiv tree₁ tree₂ := by
  refine PSet.equiv_iff.2 ⟨fun b => ?_, fun n => ?_⟩
  · cases b
    · exact ⟨Nat.zero, .refl _⟩
    · exact ⟨Nat.succ .zero, .refl _⟩
  · cases n with
    | zero => exact ⟨false, .refl _⟩
    | succ n => exact ⟨true, .refl _⟩

theorem same_set : ZFSet.mk tree₁ = ZFSet.mk tree₂ := ZFSet.sound trees_equiv
```

Sözle: `false` için $0$, `true` için $1$ seçin. Öbür yönde $0$ için `false`, diğer her sayı için `true` seçin. İspat bu seçimlerin tablosudur. Son satır, eşit ağaçların kümeler tipinin *aynı* nesnesini verdiğini söyler, bu yüzden her yerde birinin yerine öbürünü koyabiliriz.
:::

## Hangi aksiyomlar sağlanır?

Hepsi: @thm:stl-zfset-axioms her evren üzerindeki kümelerin ZFC'yi sağladığını söyler ve ispatı her aksiyom için ağacı verir. Örneğin $(x_i)_{i : \alpha}$ ağacının kuvvet kümesinin, $\alpha$ tipinin her alt kümesi için bir dalı vardır. Temel aksiyomu sağlanır, çünkü bir ağaçta aşağı doğru sonsuz bir yol yoktur. Her seferinde iki soru vardır: yeni indis tipi $\mathcal{U}$ içinde kalır mı ve kurulum eşitlikle uyumlu mudur?

Yerine koyma aksiyomu için ikinci soru özen ister. $f$ kümelerden kümelere bir fonksiyon, $x$ de $(x_i)_{i : \alpha}$ ağacının kümesi olsun. $x$'in görüntüsü, aynı $\alpha$ indis tipine sahip olan ve $i$ dalı $f(x_i)$ için bir ağaç olan bir ağacın kümesi olmalıdır. Ama $f(x_i)$ bir ağaç sınıfıdır. Sınıfın hangi ağacını alırız? Sonsuz sayıda $i$ için bu bir seçimdir.

İki cevap vardır.

- *Fonksiyon ağaçlar üzerinde verilmiştir.* $f$'nin, ağaçlardan ağaçlara giden ve eşitlikle uyumlu olan bir $F$ fonksiyonundan geldiğini varsayalım. O zaman $F(x_i)$ ağacını alırız ve seçilecek bir şey yoktur. $x \mapsto \{x\}$ ya da $x \mapsto \bigcup x$ gibi günlük çalışmanın fonksiyonları bu türdendir. Mathlib'de bunlar `ZFSet.Definable₁ f` örnekleridir.
- *Fonksiyon keyfîdir.* O zaman tip teorisinin seçim aksiyomunu kullanırız. Mathlib'de bu `Classical.allZFSetDefinable` ile verilir: seçimle, kümeler arasındaki her fonksiyonun böyle bir $F$'si vardır. @exr:fpax-replacement alıştırmasında iki duruma yeniden bakarsınız.

İkinci cevapla model, ZFC'nin istediğinden fazlasını sağlar. ZFC'de yerine koyma yalnızca bir formülle verilen fonksiyonlar için vardır. $\mathcal{U}$ üzerindeki kümeler onu tip teorisinin *bütün* fonksiyonları için sağlar.

::: pitfall
Mathlib'deki `Definable` sözcüğü “kümeler teorisinin bir formülüyle tanımlanmış” demez. Fonksiyonun ağaçlar üzerindeki bir fonksiyondan geldiğini söyler.
:::

## Evrenler ve erişilemez kardinaller

$\mathcal{U}$ üzerindeki bütün ağaçların tipi $\mathcal{U}$ içinde değildir. Olsaydı onu bir indis tipi olarak alıp bütün ağaçların bir ağacını, yani bütün kümeleri içeren bir küme yapabilirdik. Lean'de evrenler `Type 0`, `Type 1`, `Type 2` ve böyle devam eder. `ZFSet.{0}` tipi `Type 1` içindedir ve orada diğerleri gibi bir indis tipidir. Demek ki `Type 1` üzerinde, elemanları `Type 0` üzerindeki bütün kümelerin kopyaları olan bir *küme* vardır (@fig:fpax-universes).

::: figure fig:fpax-universes {fig=f9-fpax-universes width=0.9}
İki evren üzerindeki kümeler. Büyük koni `ZFSet.{1}` tipidir. İçindeki boyalı koni `ZFSet.{0}` tipinin bir kopyasıdır ve büyük koninin bir elemanıdır. Yüksekliği `univ.{0,1}`, yani `Type 0` ordinallerinin sayısıdır ve büyük koninin bir erişilemez kardinalidir.
:::

Kümeler teorisinde bu resmi biliyoruz. $\kappa$ erişilemez ise $V_\kappa$, ZFC'nin bütün aksiyomlarının sağlandığı bir kümedir (@thm:cum-inaccessible-model). Bir evren böyle bir $V_\kappa$ rolünü oynar. Mathlib'de bunun kesin ifadesi vardır. `univ.{0,1}`, `Type 0` ordinallerinin `Ordinal.{0}` tipinin `Type 1` içinde sayılan kardinal sayısı olsun.

```lean
open Cardinal in
example : (univ.{0, 1}).IsInaccessible := IsInaccessible.univ
```

Bu, sayının sayılamaz, düzenli ve güçlü limit olduğunu söyler. $\alpha$, `Type 0` içindeyse `Set α` da oradadır, bu yüzden sayı güçlü limittir. İndis tipi `Type 0` içinde olmak üzere, `Type 0` içindeki tiplerin bir toplamı da oradadır, bu yüzden sayı düzenlidir.

Kısım 12.1'deki güç buradan gelir. `Type 1` içinde programın ZFC için bir küme modeli vardır, bu yüzden ZFC'nin tutarlı olduğunu ispatlayabilir. Model CH konusunda yardımcı olmaz. CH'nin `ZFSet.{0}` içinde sağlanıp sağlanmadığı sorusu, CH'nin programın tipleri için sağlanıp sağlanmadığı sorusudur. Değiştirebileceğimiz bir modele ihtiyacımız var.

::: check chk:fpax-sets
1. İndis tipi `Bool` olan kaç ağacın dalları yalnızca boş ağaç ve $\{0\}$ kümesinin ağacıdır? Bunlar kaç farklı küme verir?
2. Bir öğrenci ağaçlar üzerinde bir fonksiyon tanımlıyor: “sonlu ise, kökteki dalların sayısı”. Bu, kümeler üzerinde bir fonksiyon mudur?
3. `ZFSet.{0}` tipinin kuvvet kümesi aksiyomunu sağladığının ispatı, `Set α` tipinin `α` ile aynı evrende olduğunu nerede kullanır?
:::

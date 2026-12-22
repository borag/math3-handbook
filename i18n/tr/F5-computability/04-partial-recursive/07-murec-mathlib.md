---
title: "Mathlib'in modeli"
source: content/F5-computability/04-partial-recursive/07-murec-mathlib.md
source_hash: "af00cfa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean ispatlayıcısı için yazılmış matematik kütüphanesi Mathlib [@mathlib2026], hesaplanabilirliği makineler üzerine değil, kısmi özyinelemeli fonksiyonlar üzerine kurar. Bu kısım Mathlib'in tanımlarını bölümle karşılaştırarak okur. Aşağıdaki adlar, cildin Mathlib sürümünde `#check` ile kontrol edildi.

## Kısmi değerler

Kısmi bir fonksiyonun, değerin eksik olabileceğini söyleyecek bir yola ihtiyacı vardır. Mathlib bunun için `Part α` tipini kullanır: bir eleman, değerin var olduğunu söyleyen bir `Dom` önermesinden ve `Dom` ispatı verildiğinde elde edilen değerden oluşur. `ℕ →. ℕ` kısmi fonksiyonu bir `ℕ → Part ℕ` fonksiyonudur ve `x ∈ f n`, `f n` değerinin tanımlı olduğunu ve $x$ olduğunu söyler. Bu, Bölüm 1'deki $f(n) \downarrow$ ve $f(n) = x$ gösterimidir. `Dom` önermesinin karar verilebilir olması gerekmez ve arama yapan bir fonksiyon için karar verilebilir değildir: kısmi fonksiyonun amacı da budur.

Arama, `Nat.rfind : (ℕ →. Bool) → Part ℕ` ile yapılır. Değeri, `true ∈ p n` olan en küçük `n` sayısıdır. Burada her `m < n` için `p m` tanımlıdır ve `false` değerini alır. Bu, `p` yüklemi için @def:murec-minimization tanımıdır. Tanımın iki yarısı şu teoremlerdir: `Nat.rfind_spec`, yani değer testi geçer, ve `Nat.rfind_min`, yani daha küçük hiçbir sayı testi geçmez.

## Sınıf

`Nat.Partrec : (ℕ →. ℕ) → Prop`, tek argümanlı kısmi özyinelemeli fonksiyonların sınıfıdır. Birden çok argüman, Bölüm 3'teki gibi `Nat.pair` eşlemesiyle tek argümanda toplanır. Sınıfın sekiz kuralı şunlardır:

- `zero`, `succ`, ve bir çiftin iki yarısı olan `left` ile `right`, yani `(Nat.unpair n).1` ve `(Nat.unpair n).2`;
- `pair`: `f` ve `g` verildiğinde `n ↦ Nat.pair (f n) (g n)` fonksiyonu;
- `comp`: `f` ve `g` verildiğinde `n ↦ f (g n)` fonksiyonu;
- `prec`: bir çiftin ikinci yarısı üzerinde ilkel özyineleme; adım fonksiyonu `Nat.pair a (Nat.pair y h)` değerine uygulanır;
- `rfind`: `f (Nat.pair a n)` değerinin ilk sıfırını arayan `Nat.rfind` araması.

Yani izdüşümler `left` ve `right` ile, birden çok fonksiyonla bileşke ise `pair` ile kurulur. Sınıf, eşleme aracılığıyla okunan @def:murec-partial-recursive tanımındaki sınıftır. `Nat.Partrec'`, $k$ argümanlı vektörler üzerinde çalışır ve kuralları bu bölümdekilere yakındır: her ilkel özyinelemeli fonksiyon, bileşke ve bir tam fonksiyon üzerinde arama; arama değişkeni başta yer alır. Kısmi fonksiyonlar için ilkel özyineleme kuralı yoktur ve `Nat.Partrec'.part_iff`, onun `Partrec` ile aynı fonksiyonları verdiğini ispatlar. `Partrec`, $\mathbb{N}$'ye kodlaması olan herhangi tipler için yazılmış sürümdür. Tam fonksiyonlar için `Computable f` vardır; bu, kısmi fonksiyon olarak görülen `f`'nin `Partrec` olduğunu söyler. `Primrec` ise Bölüm 3'teki ilkel özyinelemeli sınıftır.

## Bir programlama dili olarak kodlar

`Nat.Partrec.Code` tipi, terimleri veriye dönüştürür. Kurucuları yukarıdaki kurallardır: `zero`, `succ`, `left`, `right`, `pair`, `comp`, `prec` ve `rfind'`; sonuncusu verilen bir sayıdan başlayan bir aramadır. `Code.eval : Code → ℕ →. ℕ` fonksiyonu bir kodun anlamını verir ve `Code.exists_code`, `Nat.Partrec f` önermesinin ancak ve ancak bir `c` kodu için `f = Code.eval c` ise doğru olduğunu söyler. Böylece `Code`, kısmi özyinelemeli fonksiyonlar için bir programlama dilidir ve yorumlayıcısı `eval`'dir. `Code.encodeCode` fonksiyonu, @prop:rgm-numbering önermesinin yazmaç programlarını numaralaması gibi, kodları numaralar.

@fig:murec-code-tree, `prec Code.id (comp succ (comp right right))` kodunu çizer; burada `Code.id = pair left right`'tır. `Nat.pair a n` girdisinde `a` ile başlar ve $n$ adımın her birinde $1$ ekler, böylece $a + n$ değerini hesaplar. `encodeCode` altındaki numarası $1\,215\,777\,621$'dir.

::: figure fig:murec-code-tree {fig=f5-murec-code-tree width=1.0}
`Nat.Partrec.Code` tipinin `prec Code.id (comp succ (comp right right))` kodu bir ağaç olarak. `Code.id = pair left right` tabanı `a`'ya uygulanır ve onu döndürür. Adım, `Nat.pair a (Nat.pair y h)` değerinin sağ yarısının sağ yarısını, yani `h` değerini okur ve $1$ ekler. `Nat.pair 3 4` = $19$ girdisinde $7$ verir. Her düğümün yanında `encodeCode` altındaki numarası vardır: $1$, $2$, $3$, $48$, $66$, $17\,434$ ve kökte $1\,215\,777\,621$.
:::

`Code.evaln : ℕ → Code → ℕ → Option ℕ` fonksiyonu, @alg:murec-eval algoritmasının bütçeli değerlendiricisidir. `evaln k c n`, `c` kodunun `n` girdisindeki çalışması `k` bütçesi içinde bittiğinde `some x`, aksi hâlde `none` olur. Mathlib'in bütçesi çağrıların girdilerini de sınırlar; bu girdiler `k` değerinin altında kalmalıdır. `evaln_sound` ve `evaln_complete` teoremleri, `x ∈ eval c n` önermesinin ancak ve ancak bir `k` için `evaln k c n = some x` ise doğru olduğunu söyler; `evaln_mono` ise daha büyük bir bütçenin cevabı koruduğunu söyler. @fig:murec-code-tree içindeki kodun `Nat.pair 3 4` girdisinde $1\,000$ bütçesi `none`, $2\,000$ bütçesi `some 7` verir: adım fonksiyonu `Nat.pair 3 (Nat.pair 3 6)` = $1\,524$ değerinde çağrılır ve bütçe bu değeri aşmalıdır.

## İspatlar bölümü nasıl izliyor

`Code.primrec_evaln` teoremi, `evaln` fonksiyonunun bütçenin, kodun ve girdinin fonksiyonu olarak ilkel özyinelemeli olduğunu söyler. @thm:murec-step-primitive teoreminin ve $T$ yükleminin rolü budur: sınırlı bir çalışma ilkel özyinelemelidir ve bütçe üzerinde sınırsız bir arama her kısmi özyinelemeli fonksiyonu verir. Mathlib'in yorumlayıcının kendisinin kısmi özyinelemeli olduğunu gösteren ispatı, yani `Code.eval_part` teoremi, bu yolla `evaln` üzerinden gider. Bu yüzden `eval`, Bölüm 6'daki anlamda evrensel bir fonksiyondur.

Öbür yön, yani terimlerden makinelere geçiş, `Turing.PartrecToTM2.tr_eval` teoremidir. Bir kodu birden çok yığınlı bir makineye derler ve makinenin ancak ve ancak kod tanımlıysa `eval` değeriyle durduğunu ispatlar. Onun kodları, çiftler yerine sayı listeleri üzerinde çalışan bir varyant olan `Turing.ToPartrec.Code` kodlarıdır. Bu yüzden teorem, `Nat.Partrec.Code`'un kendisi için değil, biraz farklı bir dil için @thm:murec-recursive-computable teoreminin benzeridir.

::: check chk:murec-mathlib
1. `Code.eval Code.id (Nat.pair 5 2)` nedir?
2. `Nat.Partrec` kurallarından hangisi, bu bölümdeki $g \circ (f_1, f_2)$ bileşkesinin yerini alır ve nasıl?
3. Değer tanımlı olduğu hâlde `evaln 20`, @fig:murec-code-tree içindeki kod için `Nat.pair 3 4` girdisinde neden `none` verir?
:::

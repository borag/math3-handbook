---
title: "Bir bildirimin kullandıkları"
source: content/F7-type-theory/12-lean-kernel/06-lkern-print-axioms.md
source_hash: "085e4596"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, `#print axioms` çıktısını bir ispat hakkında bir olgu olarak okudu (@fig:tac-axioms). Burada bu komutun neyi hesapladığını tanımlıyoruz, cevabın göründüğü anlama geldiğini ispatlıyoruz ve onu Lean'in yazdığı bir dosyadan, Lean'in dışında yeniden hesaplıyoruz.

## Bir bildirimin aksiyomları

`#print axioms` komutu, `Lean/Util/CollectAxioms.lean` dosyasındaki `CollectAxioms.collect` fonksiyonudur. Bir bildirimin adını andığı sabitleri, aşağıdaki ayrıtlarla dolaşır.

::: definition def:lkern-axiom-dependency (Bir bildirimin aksiyomları)
Bir ortamda, $c$ sabiti $d$ bildiriminin tipinde geçiyorsa $d$ bildirimi $c$ sabitini *kullanır*. $d$ bir tanım, bir teorem ya da bir opak sabit ise ve $c$ onun değerinde geçiyorsa, ya da $d$ bir tümevarımsal tip ise ve $c$ onun kurucularından biriyse de $d$, $c$'yi kullanır. Bir özyineleyici yalnızca tipinin sabitlerini kullanır ve bölüm tiplerinin dört sabiti hiçbir şey kullanmaz. Bir $d$ bildirimi için, $d$'den sıfır ya da daha fazla kullanımdan oluşan bir zincirle erişilen aksiyomlara **bildirimin aksiyomları** (axioms of a declaration) denir ve bunlar $D(d)$ ile yazılır.
:::

::: lean def:lkern-axiom-dependency
:::

::: proposition prop:lkern-print-axioms (#print axioms ne yazdırır) {lean="none: the statement is about the output of a command, which a statement in Lean cannot express"}
Ortamın bir $d$ bildirimi için `#print axioms d`, $D(d)$ kümesinin adlarını `Name.lt` sırasına göre sıralayıp `'d' depends on axioms: [a, b, c]` biçiminde yazdırır. $D(d)$ boşsa `'d' does not depend on any axioms` yazdırır.
:::

::: proof
`collect` fonksiyonu bir sabiti en çok bir kez ziyaret eder. Her sabit için bildiriminin türünü okur ve tipinin sabitlerini ziyaret eder. `defnInfo`, `thmInfo` ve `opaqueInfo` için değerinin sabitlerini, `inductInfo` için kurucularını da ziyaret eder. `ctorInfo` ve `recInfo` için yalnızca tipi, `quotInfo` için hiçbir şeyi ziyaret etmez. Bunlar @def:lkern-axiom-dependency içindeki kullanımlardır. Bir aksiyom kendi adını bir kümeye ekler. Bir sabitin ziyareti bittiğinde, onun kümesi, onu çağıran sabitin kümesine eklenir. Böylece sonunda $d$'nin kümesi, $d$'den erişilen her aksiyomu içerir ve başka hiçbir ad içermez. `collect`, bir sabitin kullandıklarını ziyaret etmeden önce onu boş bir listeyle işaretler. Bu yüzden bir tümevarımsal tip ve kurucuları gibi bir döngü, sonsuza dek dönmek yerine durur. Küme `Name.lt` ile sıralanır ve yazdırılır. Önceki dosyaların sabitleri, o dosyalar derlenirken aynı biçimde hesaplanmış bir tabloda aranır.
:::

`Name.lt` sırası, daha az parçalı bir adı öne koyar ve eşit sayıda parçası olan adları soldan karşılaştırır. Bu yüzden F4'teki satır `[propext, Classical.choice, Quot.sound]` biçiminde okunur.

::: theorem thm:lkern-axiom-closure (Bir bildirimin aksiyomları yeterlidir) {lean="none: this library has only the closure of the set of constants, not the claim that the kernel accepts the smaller environment"}
$E$, çekirdeğin kabul ettiği bir ortam ve $d$, $E$'nin bir bildirimi olsun. $E$'den, $D(e) \not\subseteq D(d)$ olan her $e$ bildirimini çıkarın ve sonuca $E'$ deyin. O zaman $d$, $E'$ içindedir ve çekirdek, bildirimleri $E$'deki sırayla olmak üzere $E'$ ortamını kabul eder. Yani $d$, $D(d)$ aksiyomlarıyla ve başka hiçbir aksiyom olmadan Lean'in bir teoremidir.
:::

::: proof
$D(d) \subseteq D(d)$ olduğundan $d$ bildirimi $E'$ içindedir. $e$, $c$'yi kullanıyorsa $D(c) \subseteq D(e)$ olur, çünkü $c$'den başlayan bir zincir $e$'den başlayan bir zincirdir. Bu yüzden $e$, $E'$ içindeyse $c$ de $E'$ içindedir. Bir $I$ tümevarımsal tipi $E'$ içindeyse onun $R$ özyineleyicisi de $E'$ içindedir. $R$'nin tipi $I$'yı ve küçük öncüllerinde $I$'nın kurucularını ve onların tiplerinin sabitlerini anar; bunların hepsi $I$ ya da kurucuları tarafından kullanılır. $K$, çekirdeğin kendi kodu ile getirdiği sabitler olsun: `Nat`, `Nat.zero`, `Nat.succ`, `String`, `String.ofList`, `Char`, `Char.ofNat`, `List`, `List.nil`, `List.cons`, `Bool`, `Bool.true`, `Bool.false` ve `Eq`. Lean 4.36.0'da `#print axioms` bunların her biri için hiçbir aksiyom vermez. Dolayısıyla $D(k) = \emptyset$ olur ve $K$, $E'$ içindedir. @prop:lkern-nat-literals içindeki işlemler $K$ içinde değildir, çünkü çekirdek bir işlemle yalnızca terim onu andığı yerde hesap yapar: `Nat.land`, `Nat.lor` ve `Nat.xor`, `propext`'e bağlıdır.

Şimdi $E'$ ortamını sırayla denetleyin ve $e$, onun sıradaki bildirimi olsun. $e$'nin $E$ içindeki denetimi yalnızca $e$'den önceki bildirimlere bakmıştır ve onun yalnızca $E'$ bildirimlerine baktığını gösteriyoruz. Denetim, $e$'nin tipinden ve değerinden başlayarak tipleri çıkarır, terimleri zayıf baş normal biçime getirir ve karşılaştırır (@def:lkern-defeq). Her adım yalnızca üç türden sabit getirir. Birincisi, zaten var olan bir sabitin tipinin ya da değerinin sabitleridir (çıkarım ya da bir δ-adımıyla). İkincisi, zaten var olan bir özyineleyicinin kuralının sabitleri ve karşılaştığı kurucudur (bir ι-adımıyla). Üçüncüsü $K$'nin sabitleridir (bir literalle, @prop:lkern-nat-literals içindeki aritmetikle, @def:lkern-defeq içindeki adım 2 ile ya da bölüm kuralıyla). Adımlar üzerinden tümevarımla her sabit $E'$ içindedir. $E'$ ortamının bir bildiriminin tipi ve değeri $E$'dekiyle aynıdır, bu yüzden her adım aynı cevabı verir ve $e$'nin denetimi, $E$'de olduğu gibi $E'$'de de başarılı olur.
:::

Teorem, `#print axioms` çıktısına bir liste olarak güvenilebilmesinin nedenidir: listenin dışındaki bir aksiyom silinebilir ve ispat yine kabul edilir. Teorem, listedeki her aksiyomun gerekli olduğunu söylemez: `Classical.em`, `Quot.sound`'u yalnızca `funext` ondan ispatlandığı için listeler. @fig:lkern-axioms, Mathlib'in üç teoremi için kapanışı gösterir.

::: figure fig:lkern-axioms {fig=f7-lkern-axioms width=1.0}
Mathlib'in üç teoreminin aksiyomları, math3-lean içinde `#print axioms` ile hesaplanmış ve her aksiyom için bir kullanım zinciriyle gösterilmiştir. `Nat.Prime.two_le`, `simp`'in bir lemması üzerinden `propext`'i kullanır. `Nat.gcd_comm` ise `Nat.gcd`'nin denklem lemması ve `funext` üzerinden `Quot.sound`'u da kullanır. `Nat.exists_infinite_primes` üçünü de kullanır ve `Classical.choice`, `Classical.propDecidable` üzerinden gelir.
:::

El kitabı bunu her Lean bağı için sınar: math3-lean'in `checkaxioms` adımı `#print axioms` çıktısını okur ve üçünün dışındaki bir ad görürse başarısız olur (@prop:m3l-axioms-check).

## Dışa aktarma biçimi

`lean4export` aracı, bir Lean dosyasının ortamını, her satırda bir JSON nesnesi olacak şekilde bir metin dosyasına yazar. Her ad, evren düzeyi ve ifade bir numara alır ve sonraki bir satır ona bu numarayla başvurur. Böylece birçok kez geçen bir terim bir kez yazılır. `"in"` satırı bir ad, `"il"` bir düzey, `"ie"` bir ifade ekler. Bu ifade, @def:lkern-expression içindeki kuruculardan biridir ve parçalarının yerinde numaralar vardır. Diğer satırlar bildirim ekler: `axiom`, `def`, `thm`, `opaque`, `quot` ya da kurucuları ve özyineleyicileriyle `inductive`. @fig:lkern-export, satırları kodladıkları terimin yanına koyar.

::: figure fig:lkern-export {fig=f7-lkern-export width=1.0}
`twice` tanımının dışa aktarımının son satırları ve yanında, tanımın $\lambda f.\,\lambda x.\,f\,(f\,x)$ değerinin ağacı. İfade tablosunun 9'dan 14'e kadar olan satırları ağacı aşağıdan yukarı kurar: iki de Bruijn indisi, iki uygulama ve iki λ-terimi; her biri daha önceki numaralara başvurur. `def` satırı 8 numaralı tipi ve 14 numaralı değeri, 1 yüksekliğiyle birlikte adlandırır.
:::

`Tiny.lean` Lean dosyasını prelude kapalı olarak yazdık: `N`, `z`, `s`, `P` ve `p0` aksiyomları, @fig:lkern-lazy içindeki `twice` ve `two` tanımları ve iki teorem. Lean 4.36.0'ın `leanexport` aracı, yani `lean4export` 3.1.0, dışa aktarımını 60 satırda yazar.

::: algorithm alg:lkern-export (Bir dışa aktarımı okumak) {lean="none: the algorithm parses export files in JSON, and no such parser is written in Lean"}
Girdi: bir dışa aktarım dosyası. Çıktı: onun tanımladığı ortam ya da ilk hatalı satır.

1. Üç tablo başlatın; boş ad ve sıfır düzeyi için 0 numarasını kullanın.
2. Her satır için JSON nesnesini ayrıştırın.
3. Satırda `in`, `il` ya da `ie` alanı varsa, adı, düzeyi ya da ifadeyi içindeki numaralardan kurun ve o alandaki numara altında saklayın. Bu numaraların her biri tablosunda zaten bulunmalıdır.
4. Aksi hâlde satır bir bildirimdir: onu tablolardan kurun, adının yeni olduğunu kontrol edin ve dosyadaki sırayla ortama ekleyin.
:::

```go file=examples/F7/lkern/export.go region=lkern-read
// Read reads an export in the format of lean4export 3.1, one JSON object
// a line, in which each line refers only to numbers of earlier lines.
func Read(r io.Reader) (*Env, error) {
    rd := &reader{
        names:  map[int]Name{0: {}},
        levels: map[int]*Level{0: {Op: "zero"}},
        exprs:  map[int]Expr{},
        env:    &Env{ByName: map[string]*Decl{}},
    }
    sc := bufio.NewScanner(r)
    sc.Buffer(make([]byte, 1<<20), 1<<26)
    for sc.Scan() {
        rd.env.Lines++
        line := strings.TrimSpace(sc.Text())
        if line == "" {
            continue
        }
        var o rec
        if err := json.Unmarshal([]byte(line), &o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
        if err := rd.line(o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
    }
    return rd.env, sc.Err()
}
```

Adım 3 ve 4, `line` fonksiyonudur. Henüz tanımlanmamış bir numaraya başvuran satır okuyucuyu durdurur, bu yüzden dosya bir döngü içeremez. `Tiny.lean` üzerinde okuyucu dokuz bildirimi bağımlılık sırasıyla bulur; `P` ve `p0`, `s`'den önce gelir.

::: algorithm alg:lkern-axioms (Her bildirimin aksiyomları) {lean="none: the algorithm uses the method of Tarjan on the graph of uses, which is long to write in Lean"}
Girdi: bir ortam. Çıktı: her $d$ bildirimi için $D(d)$, `#print axioms` biçiminde.

1. @def:lkern-axiom-dependency içindeki kullanım çizgesini aşağıdaki `Deps` fonksiyonuyla kurun.
2. Güçlü bağlantılı bileşenlerini Tarjan yöntemiyle bulun; böylece her bileşen, kullandığı bileşenlerden sonra biter.
3. Her bileşen için, bu sırayla, içindeki aksiyomların ve kullandığı bileşenlerin kümelerinin birleşimini alın ve bu kümeyi her üyeye verin.
4. Her kümeyi `Name.lt` ile sıralayın ve `#print axioms` gibi yazdırın.
:::

```go file=examples/F7/lkern/axioms.go region=lkern-deps
// Deps gives the constants that the declaration d uses, as #print axioms
// follows them.
func Deps(d *Decl) []Name {
    var out []Name
    add := func(n Name) { out = append(out, n) }
    if d.Kind != Quot {
        Consts(d.Type, add)
    }
    switch d.Kind {
    case Def, Thm, Opaque:
        Consts(d.Value, add)
    case Inductive:
        out = append(out, d.Ctors...)
    }
    return out
}
```

`Tiny.lean` dışa aktarımı üzerinde `lkern -axioms tiny.ndjson` komutu şunu yazdırır:

```text
read 60 lines, 9 declarations
'N' depends on axioms: [N]
'z' depends on axioms: [N, z]
'P' depends on axioms: [N, P]
'p0' depends on axioms: [N, P, p0, z]
's' depends on axioms: [N, s]
'twice' depends on axioms: [N]
'two' depends on axioms: [N, s, z]
'two_eq' depends on axioms: [N, P, s, z]
'lets' depends on axioms: [N, P, s, z]
```

Lean'deki `#print axioms` da aynı dokuz satırı yazdırır. Ayrıca `Classical.em`, `Nat.add_comm`, `funext` ve `native_decide` kullanan bir dosyayı da 13 637 satır olarak dışa aktardık. Program bu dosyada, adı bir komutla yazılabilen 397 bildirimin her biri için `#print axioms` ile aynı sonucu verir.

## Bağımsız denetleyiciler

Bir dışa aktarımı okuyan ve içindeki her bildirimi, @sec:lkern-checking kuralları için kendi kodunu kullanarak yeniden denetleyen programa **bağımsız denetleyici** (independent checker) denir. Lean'in çekirdeğiyle hiçbir kod paylaşmaz. Bu yüzden çekirdekteki bir hata, yalnızca denetleyicide de aynı hata varsa fark edilmeden geçer. Lean başvuru kılavuzu bunları listeler [@leanreference2026]:

- Lean ile yazılmış `con-leche` ve Rust ile yazılmış `con-ron`. Kılavuz bunlara doğrulanmış çekirdekler der. `con-leche`'nin yardım metni `ConLeche.no_proof_of_False` teoremini belirtir: kabul ettiği bir ortamda `False` tipinde bir sabit yoktur;
- Chris Bailey'nin Rust ile yazdığı `nanoda`;
- Carneiro'nun Lean çekirdeğini yeniden Lean ile yazdığı `lean4lean`; bazı parçaları tip teorisinin bir belirtimine karşı doğrulanmıştır [@carneiro2024].

Lean 4.36.0 araç zincirinin `bin` dizini dördünü de içerir. Ayrıca bir projenin dosyalarını Lean'in kendi çekirdeğinde yeniden oynatan `leanchecker` de oradadır.

`con-leche`, `con-ron` ve `nanoda` programlarını, `Classical.em`, `Nat.add_comm`, `funext`, `propext` ve `Quot.sound` bildirimlerinin bütün bağımlılıklarıyla birlikte dışa aktarımı üzerinde çalıştırdık; toplam 3981 satır. `con-leche` ve `con-ron` ikisi de 126 bildirimi kabul etti: 69 tanım, 37 teorem, 3 aksiyom ve 17 tümevarımsal tip. `nanoda` tip hatası olmadan 166 bildirimi denetledi, çünkü 19 kurucuyu, 17 özyineleyiciyi ve bölüm tiplerinin 4 sabitini de sayar. `lean4lean`, Lean 4.36.0 dosyalarını uyumsuz bir başlık nedeniyle reddetti. `Tiny.lean` üzerinde `con-leche` ve `con-ron`, standart olmayan bir aksiyom olduğu için `N` aksiyomunu reddetti.

::: algorithm alg:lkern-check (Bir dışa aktarımı Bölüm 9'daki çekirdekte denetlemek) {lean="none: the algorithm needs the reader of export files, alg:lkern-export, which is not written in Lean"}
Girdi: @alg:lkern-export ile okunmuş bir ortam. Çıktı: her bildirimin denetiminin izi ya da kabul edilmeyen ya da parçanın dışında kalan ilk bildirim.

1. Her $d$ bildirimi için, sırayla: $d$'nin evren parametreleri varsa ya da $d$ bir aksiyom, bir tanım, bir teorem ya da bir opak sabit değilse durun.
2. $d$'nin tipini Bölüm 9'daki bir terime çevirin: indisler ad olur, `forallE` ve `lam`, Π ve λ olur, `letE x A v b` ise $(\lambda x{:}A.\,b)\,v$ β-redeksi olur. Bir literal ya da bir izdüşüm yeniden oynatmayı durdurur.
3. $d$ bir aksiyomsa tipinin bir tip olduğunu kontrol edin ve onu ekleyin.
4. Aksi hâlde değeri çevirin, Bölüm 9'daki çekirdekle tipe karşı denetleyin, izi kaydedin ve $d$'yi bir tanım olarak, opaksa bir aksiyom olarak ekleyin.
:::

```go file=examples/F7/lkern/check.go region=lkern-check
val, err := Translate(d.Value, used)
if err != nil {
    return log, fmt.Errorf("%s: %v", name, err)
}
k := cic.NewKernel(env)
if err := k.Run(cic.Show(val), cic.Show(ty)); err != nil {
    return log, fmt.Errorf("%s %s rejected: %v", d.Kind, name, err)
}
log = append(log, fmt.Sprintf("%s %s : %s", d.Kind, name, cic.Show(ty)))
for _, l := range k.Log {
    log = append(log, "  "+l)
}
```

`Tiny.lean` üzerinde `lkern -check tiny.ndjson` komutu, aksiyomlardan ve iki tanımdan sonra şunu yazdırır:

```text
theorem two_eq : P (s (s z)) → P two
  λ(h : P (s (s z))). h : P (s (s z)) → P (s (s z))
  P (s (s z)) → P (s (s z)) ≡ P (s (s z)) → P two by δ two, δ twice, β, β
  ⊢ λ(h : P (s (s z))). h : P (s (s z)) → P two
theorem lets : P ((λ(y : N). s y) (s z)) → P two
  λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z))
  P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z)) ≡ P ((λ(y : N). s y) (s z)) → P two by β, δ two, δ twice, β, β
  ⊢ λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P two
all declarations checked
```

Teoremler, @fig:lkern-lazy içindeki sol panelin adımlarıyla çevrimle denetlenir. Adım 2, Lean'den daha katıdır: bir `let`'i β-redeksi olarak okur. Bu yüzden, iyi tipli olması için değişkeninin tanımına ihtiyaç duyan bir değeri, @sec:lkern-checking içindeki örnekte olduğu gibi reddeder. `lets` teoreminde böyle bir `let` yoktur ve bir β-adımı daha ile geçer.

::: check chk:lkern-print-axioms
1. `twice`'ın değeri hiçbir aksiyom kullanmadığı hâlde, neden `N` aksiyomuna bağlıdır?
2. `#print axioms` komutunun hiçbir aksiyom yazdırmadığı bir teorem hakkında @thm:lkern-axiom-closure ne söyler?
:::

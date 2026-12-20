---
title: Birinci mertebeden türetimleri denetlemek
source: content/F2-logic/06-first-order-deduction/07-fnd-checking.md
source_hash: "ba0d4c06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pnd-checking kısmındaki denetleyici birinci mertebeden türetimlere genişletilebilir. Bağlaçların kurallarında bir değişiklik gerekmez. Yeni kurallar formüller üzerinde iki test ister: biri bir $\varphi[t/x]$ örneği için, biri de bir denklemle yeniden yazma için. Özdeğişken koşulu ise her öncülün açık varsayımları üzerinde bir test ister.

## Metin biçimi

examples/F2/nd paketi birinci mertebeden türetimleri Bölüm 3'ün biçiminde, formülleri de Bölüm 5'in examples/F2/fol paketiyle okur. Yeni kural adları `allI`, `allE`, `exI`, `exE`, `eqI` ve `eqE`'dir. `exE` kuralı, ikinci öncülündeki $\varphi$ varsayımı için bir etiket alır. Öbür yeni kurallar etiket almaz. @fig:fnd-opening içindeki resimdeki türetim şudur:

```text
(impI 1 {∀x (P(x) ∧ Q(x)) → ∀x P(x)} (allI {∀x P(x)} (andE1 {P(x)}
    (allE {P(x) ∧ Q(x)} (hyp 1 {∀x (P(x) ∧ Q(x))})))))
```

${\forall}\mathrm{E}$ adımı $t$ terimini adıyla vermez: denetleyici onu kendisi bulur. `Instance` fonksiyonu, $\varphi$, $x$ ve $\psi$ verildiğinde $\varphi$ ile $\psi$'yi birlikte dolaşır. $\varphi$'de $x$'in serbest bir bulunuşu olan yerde, $\psi$'nin aynı yerdeki parçası $t$ olmalıdır ve bu parçaların hepsi eşit olmalıdır. Başka yerlerde iki formül aynı olmalıdır. Sonunda `Instance`, $t$'nin $\varphi$ içinde $x$ için yerine konabilir olduğunu sınar (@def:fol-substitutable). $x$, $\varphi$ içinde serbest değilse $\psi$, $\varphi$ olmalıdır ve herhangi bir terim işe yarar. ${=}\mathrm{E}$ adımı da $\varphi$ formülünü adıyla vermez. `Rewrites` fonksiyonu, sonucun, $t$'nin bazı bulunuşları $u$ ile değiştirilince ikinci öncülden çıktığını sınar. Ayrıca değiştirilen hiçbir bulunuşun, $t$ ya da $u$ içindeki bir değişken üzerindeki bir niceleyicinin kapsamında olmadığını sınar. Böyle bir bulunuş kümesi $\varphi$'yi verir: değiştirilen yerlere yeni bir değişken koyun.

## Özdeğişken testi

${\forall}\mathrm{I}$ ya da ${\exists}\mathrm{E}$ adımının koşulu, bir öncülün açık varsayımlarıyla ilgilidir. Bir varsayım yaprağı, $S$ adımının öncülünde ancak ve ancak $S$, yapraktan köke giden yol üzerinde, yaprağın altında bulunuyorsa açıktır. Bir adım yaprağı kapatıyorsa $S$, o adımın da üstünde bulunmalıdır. Denetleyici, @alg:pnd-check algoritmasındaki gibi kökten yürür ve yürürlükteki koşulların bir yığınını tutar. Kapsamdaki her etiket, onu kapatan adımda yığının yüksekliğini kaydeder. Bir yaprakta, bu yüksekliğin üstündeki koşullar tam olarak yaprak ile onu kapatan adım arasındaki adımların koşullarıdır.

::: algorithm alg:fnd-eigenvariable (Birinci mertebeden bir türetimi denetleyin)
Girdi: düğümlerden oluşan bir $D$ ağacı. Çıktı: açık varsayımlarının listesi ya da bir hata.

1. walk$(D)$ çağrısını boş kapsam ve boş $C$ yığınıyla yapın; yürüyüşün topladığı açık varsayımların listesini döndürün
2. $n$ etiketli bir $\gamma$ varsayımında: $n$, $\gamma$ formülü ve $h$ yüksekliğiyle kapsamdaysa $k = h$, değilse $k = 0$ olsun. $C$ içinde $k$ yüksekliğinin üstündeki her $(R, x)$ için: $x$, $\gamma$ içinde serbestse hata verin
3. $x$ üzerindeki bir ${\forall}\mathrm{I}$ adımında: $(\forall\mathrm{I}, x)$ çiftini yığına koyun, öncülü dolaşın, çifti çıkarın
4. $x$ üzerindeki, $\psi$ sonuçlu ve $n$ etiketli bir ${\exists}\mathrm{E}$ adımında: $x$, $\psi$ içinde serbestse hata verin. Birinci öncülü dolaşın. $(\exists\mathrm{E}, x)$ çiftini yığına koyun, ikinci öncülü, $n$ etiketi $\varphi$ için $|C|$ yüksekliğiyle kapsamda olacak şekilde dolaşın, çifti çıkarın
5. başka bir adımda: kuralı @alg:pnd-check algoritmasındaki gibi sınayın; ${\forall}\mathrm{E}$ ve ${\exists}\mathrm{I}$ için `Instance`, ${=}\mathrm{E}$ için `Rewrites` kullanın; öncülleri dolaşın, varsayımları kapatan kuralların etiketlerini $|C|$ yüksekliğiyle kapsama koyun
:::

Adım 4'te ${\exists}\mathrm{E}$ adımının etiketi kapsama kendi koşulundan sonra girer. Bu yüzden test, $x$'in serbest olabileceği kapatılmış $\varphi$ varsayımını atlar. Programda `test` adım 2'dir, `with` ise bir koşulu yığına koyar, bir öncülü dolaşır ve koşulu çıkarır:

```go file=examples/F2/nd/focheck.go region=fcheck
var conds []condition
// test checks the open assumption f against the conditions that came into force after the first k
test := func(f *fol.Formula, k int) error {
    for _, c := range conds[k:] {
        if f.IsFree(c.x) {
            return fmt.Errorf("nd: %s on %s breaks the eigenvariable condition: %s is free in the open "+
                "assumption %s", c.rule, c.x, c.x, f)
        }
    }
    return nil
}
```

Yeni kuralların durumları aşağıdadır. Her yorum kuralı belirtir. ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$ ve ${=}\mathrm{E}$ koşulları `Instance` ve `Rewrites` içindedir:

```go file=examples/F2/nd/focheck.go region=quantifiers
case "allI": // ∀x φ from φ; x is not free in an open assumption of the premise
    if c.Kind != fol.All || !fol.Equal(c.A, s[0]) {
        return bad()
    }
    return with(d.Sub[0], "allI", c.Var, 0, nil)
case "allE": // φ[t/x] from ∀x φ, for a term t substitutable for x in φ
    if s[0].Kind != fol.All {
        return bad()
    }
    if _, ok := Instance(s[0].A, s[0].Var, c); !ok {
        return bad()
    }
case "exI": // ∃x φ from φ[t/x], for a term t substitutable for x in φ
    if c.Kind != fol.Ex {
        return bad()
    }
    if _, ok := Instance(c.A, c.Var, s[0]); !ok {
        return bad()
    }
case "exE": // ψ from ∃x φ and a derivation of ψ from [φ]; x is not free in ψ nor in another open assumption
    if s[0].Kind != fol.Ex || !fol.Equal(s[1], c) {
        return bad()
    }
    x := s[0].Var
    if c.IsFree(x) {
        return fmt.Errorf("nd: exE on %s breaks the eigenvariable condition: %s is free in the "+
            "conclusion %s", x, x, d.Concl)
    }
    if err := walk(d.Sub[0]); err != nil {
        return err
    }
    return with(d.Sub[1], "exE", x, d.Labels[0], s[0].A)
case "eqI": // t = t
    if c.Kind != fol.Eq || !fol.EqualTerms(c.Args[0], c.Args[1]) {
        return bad()
    }
case "eqE": // φ[u/x] from t = u and φ[t/x]
    if s[0].Kind != fol.Eq || !Rewrites(s[1], c, s[0].Args[0], s[0].Args[1]) {
        return bad()
    }
```

@fig:fnd-faulty-forall içindeki resimdeki hatalı türetimde denetleyici $P(x)$ yaprağında durur. Yaprağın 1 etiketi kapsama, iç ${\forall}\mathrm{I}$ adımının altında, 1 yüksekliğinde girmiştir ve mesaj şudur:

```text
nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)
```

::: proposition prop:fnd-check (Denetleyici doğrudur)
@alg:fnd-eigenvariable, bir $D$ ağacını ancak ve ancak $D$ birinci mertebeden bir türetim ise kabul eder ve o zaman $D$'nin açık varsayımlarını döndürür. $n$, $D$'nin formüllerinin toplam uzunluğu ve $q$, bir yapraktan köke giden yolda ${\forall}\mathrm{I}$ ve ${\exists}\mathrm{E}$ adımlarının en büyük sayısı olsun. $D$'de ${=}\mathrm{E}$ adımı yoksa algoritma, bir $c$ sabiti için en çok $c \cdot n (1 + q)$ adım atar. Bir ${=}\mathrm{E}$ adımı buna en çok, formüllerinin uzunluklarının çarpımının $c$ katı kadar adım ekler.
:::

::: proof
Kuralların testleri @def:fnd-forall-rules, @def:fnd-exists-rules ve @def:fnd-equality-rules tanımlarındaki testlerdir ve kapsam @prop:pnd-check önermesindeki gibi çalışır. Koşullar için yürüyüş üzerinde tümevarımla, yığın kökten geçerli düğüme giden yol üzerindeki adımların koşullarını sırasıyla tutar. Kapsamdaki bir etiket, etiketi alan adımın altındaki bu adımların sayısını kaydeder. Bu yüzden bir yaprakta, kaydedilen yüksekliğin üstündeki koşullar (yaprak $D$ içinde açıksa hepsi), yaprağın öncülünde açık olduğu adımların koşullarıdır. Adım 2 bunların her birini sınar, adım 4 de ${\exists}\mathrm{E}$ adımının sonucunu sınar.

Maliyet için her düğüm bir kez ziyaret edilir. Bir kuralın testi, kendi adımındaki formülleri karşılaştırır. `Instance` içindeki ve öbür kuralların testindeki karşılaştırmalar formüllerin uzunluklarında doğrusaldır, çünkü bir formülün her parçası bir kez karşılaştırılır. `Rewrites` içinde formülün her yeri $t$ ile karşılaştırılabilir, bu da çarpımı verir. Bir $\gamma$ yaprağında adım 2 en çok $q$ koşulu sınar ve her biri $\gamma$'nın uzunluğunda doğrusal zamandadır.
:::

Bu bölümün türetimlerinde $q$ en çok 2'dir ve test ucuzdur. $q$'nun büyük olduğu bir türetimde niceleyici adımlarının uzun zincirleri vardır ve test her yaprağı her adım için bir kez okur.

::: check chk:fnd-checking
1. @prop:fnd-exchange önermesinin türetimini metin biçiminde yazın.
2. Denetleyici, @ex:fnd-exists-faulty örneğindeki ağacı hangi düğümde ve hangi mesajla reddeder?
3. `Instance`, $\varphi = P(x)$, $\psi = P(y)$ için ve $\varphi = R(x, x)$, $\psi = R(c, y)$ için ne döndürür?
:::

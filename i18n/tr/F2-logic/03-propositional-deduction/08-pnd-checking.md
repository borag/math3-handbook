---
title: İspat denetimi
source: content/F2-logic/03-propositional-deduction/08-pnd-checking.md
source_hash: "624fcbae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pnd-why kısmındaki 2. özellik, bir ispatın bir algoritmayla denetlenebilmesini ister. Bu kısım doğal çıkarım için bu algoritmayı verir ve algoritmanın doğrusal zamanda çalıştığını gösterir. Ayrıca aynı türetimlerin ikinci bir yazılışını, numaralı satırlarla, verir. Bu yazılış birçok ders kitabında ve bazı ispat asistanlarında kullanılır.

## Veri olarak türetimler

Bir program bir türetimi düğümlerden oluşan bir ağaç olarak saklar. Her düğüm kuralının adını, etiketlerini, sonucunu ve öncüllerinin türetimlerinin listesini tutar. Bir varsayım, `hyp` kuralına, kendi etiketine ve hiç öncüle sahip olmayan bir düğümdür. examples/F2/nd paketi türetimleri, her düğüm için bir çift parantez bulunan bir metin biçiminde okur:

```text
(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))
```

Bu, @ex:pnd-h1 örneğindeki türetimin $p$ ve $q$ için yazılmış hâlidir. Kural adları `andI`, `andE1`, `andE2`, `impI`, `impE`, `orI1`, `orI2`, `orE`, `botE` ve `raa` adlarıdır. `orE` kuralı iki etiket alır, kapatan diğer kurallar bir etiket alır, geri kalan kurallar hiç etiket almaz.

## Denetleyici

İlk akla gelen fikir, @def:pnd-derivation tanımının 2. adımının yaptığı gibi, açık varsayımları yapraklardan aşağıya doğru hesaplamaktır. Paketteki denetleyici ise ters yöne, kökten yukarıya doğru gider. Bir kapsam tutar: etiketlerden formüllere giden bir eşleme. Bir kuralın $n$ etiketiyle $\psi$ varsayımını kapattığı bir öncüle girerken $n$ etiketini $\psi$ olarak ayarlar ve öncülden çıkarken eski değeri geri yükler. Etiketi kapsamda bulunan bir varsayım kapsamdaki formülü taşımalıdır ve kapatılmıştır. Etiketi kapsamda bulunmayan bir varsayım açıktır.

::: algorithm alg:pnd-check (Bir türetimi denetleyin)
Girdi: düğümlerden oluşan bir $D$ ağacı. Çıktı: açık varsayımlarının listesi ya da bir hata.

1. boş $s$ kapsamıyla walk$(D, s)$ çağrısını yapın; yürüyüşün topladığı açık varsayımların listesini döndürün
2. walk$(D, s)$: $D$, $n$ etiketli bir $\varphi$ varsayımıysa:
3. $n \in s$ ve $s(n) \neq \varphi$ ise: hata; $n \notin s$ ise: $(\varphi, n)$ ikilisini listeye ekleyin
4. değilse: $D$'nin sonucu ile öncüllerinin sonuçları kuralının bir örneğini oluşturmuyorsa: hata
5. her $D_i$ öncülü için: kural onda $n \geq 1$ etiketiyle $\psi$ varsayımını kapatıyorsa walk$(D_i, s[n \mapsto \psi])$ çağrısını yapın, kapatmıyorsa walk$(D_i, s)$ çağrısını yapın
:::

Program algoritmayı izler. Programda `Norm`, $\neg \varphi$ yerine $\varphi \to \bot$ yazar ve $\varphi \leftrightarrow \psi$ yerine iki koşullu önermenin tümel evetlemesini yazar. Böylece kurallar yalnızca $\wedge$, $\vee$, $\to$ ve $\bot$ sembollerini görür. `under` fonksiyonu bir öncülü, kapsamda bir etiket daha olacak biçimde dolaşır.

```go file=examples/F2/nd/check.go region=check
var open []*formula.Formula
scope := map[int]*formula.Formula{}
var walk func(d *Derivation) error
// under walks d with the label l in scope for the formula f, and then restores the scope
under := func(d *Derivation, l int, f *formula.Formula) error {
    if l == 0 {
        return fmt.Errorf("nd: label 0 cannot be discharged")
    }
    old, had := scope[l]
    scope[l] = f
    err := walk(d)
    if had {
        scope[l] = old
    } else {
        delete(scope, l)
    }
    return err
}
walk = func(d *Derivation) error {
    c := Norm(d.Concl)
    s := make([]*formula.Formula, len(d.Sub))
    for i, p := range d.Sub {
        s[i] = Norm(p.Concl)
    }
    bad := func() error { return fmt.Errorf("nd: the rule %s does not give %s", d.Rule, d.Concl) }
    switch d.Rule {
    case "hyp":
        if f, ok := scope[d.Labels[0]]; ok {
            if !formula.Equal(f, c) {
                return fmt.Errorf("nd: the assumption %s has label %d, which discharges %s", d.Concl,
                    d.Labels[0], f)
            }
            return nil
        }
        open = append(open, d.Concl)
        return nil
    case "andI":
        if !formula.Equal(c, formula.Conj(s[0], s[1])) {
            return bad()
        }
    case "andE1", "andE2":
        if s[0].Kind != formula.And || !formula.Equal(c, part(s[0], d.Rule == "andE1")) {
            return bad()
        }
    case "impI":
        if c.Kind != formula.Imp || !formula.Equal(c.B, s[0]) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], c.A)
    case "impE":
        if !formula.Equal(s[0], formula.Impl(s[1], c)) {
            return bad()
        }
    case "orI1", "orI2":
        if c.Kind != formula.Or || !formula.Equal(s[0], part(c, d.Rule == "orI1")) {
            return bad()
        }
    case "orE":
        if s[0].Kind != formula.Or || !formula.Equal(s[1], c) || !formula.Equal(s[2], c) {
            return bad()
        }
        if err := walk(d.Sub[0]); err != nil {
            return err
        }
        if err := under(d.Sub[1], d.Labels[0], s[0].A); err != nil {
            return err
        }
        return under(d.Sub[2], d.Labels[1], s[0].B)
    case "botE":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
    case "raa":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], formula.Impl(c, bot))
    }
    for _, p := range d.Sub {
        if err := walk(p); err != nil {
            return err
        }
    }
    return nil
}
err := walk(d)
```

::: proposition prop:pnd-check (Denetleyici doğrudur ve doğrusaldır)
@alg:pnd-check algoritması, ancak ve ancak $D$ bir türetim değilse hata bildirir. $D$ bir türetimse, @def:pnd-open-assumption tanımındaki açık varsayımları döndürür. Her düğümü bir kez ziyaret eder ve zamanı, $D$'nin formüllerinin toplam uzunluğuna göre doğrusaldır.
:::

::: proof
$D$ üzerinde tümevarımla şunu gösteririz: ancak ve ancak $D$ bir türetimse ve $D$'nin $n \in s$ olan her açık $(\chi, n)$ ikilisi için $\chi = s(n)$ ise walk$(D, s)$ hatasız biter. Bu durumda yürüyüş, $D$'nin etiketi $s$ içinde olmayan açık ikililerini toplar. Bir yaprak için bu, 3. adımdır. Bir kuralı olan bir düğüm için 4. adım örneği denetler. Kural, $D_i$ öncülünde $n$ etiketiyle $\psi$ varsayımını kapatsın. Tümevarım hipotezi gereğince $D_i$ üzerindeki yürüyüş, ancak ve ancak $D_i$ bir türetimse, $n$ etiketli açık ikilileri $\psi$ formülüne sahipse ve diğer açık ikilileri $s$ ile uyuşuyorsa başarılı olur. Ortadaki kısım, @def:pnd-derivation tanımının 2. adımının koşuludur. Yürüyüş, $D_i$'nin $n$ etiketi taşımayan ve $s$ etiketlerini taşımayan açık ikililerini toplar. Bunlar $D$ içinde açık kalanlardır. Kökte kapsam boş olduğundan iddia budur. Her düğüm bir kez ziyaret edilir ve bir düğümdeki iş formüllerin bir karşılaştırmasıdır, yani uzunluklarına göre doğrusal zaman alır; bir eşleme, kapsamın her adımını ortalama olarak sabit zamanda verir.
:::

@fig:pnd-checker, H2 türetiminin her satırındaki kapsamı gösteriyor. Bir türetimi denetleyen bir programın aramaya da doğruluk tablosuna da ihtiyacı yoktur. Türetim bütün bilgiyi taşır ve denetleyici yalnızca her adımı doğrular. İspat asistanlarını güvenilir kılan budur: ispatları denetleyen program küçüktür ve ispat arama işinin tamamı onun dışında yapılır.

::: figure fig:pnd-checker {fig=f2-pnd-checker width=0.95}
H2 aksiyomunun türetimi üzerinde @alg:pnd-check. Sonuçtan yukarıya doğru her ${\to}\mathrm{I}$ etiketini kapsama ekler, kapsam sağda satır satır gösterilmiştir. Renkli olan her yaprak, kendi satırının kapsamında etiketini aynı formülle bulur. Böylece dört yaprağın hepsi kapatılmıştır ve türetimin açık varsayımı yoktur.
:::

## Kutulu satırlar

Bir türetim numaralı satırlar olarak da yazılabilir. Her satırın bir formülü ve bir gerekçesi vardır. Bir varsayım, dikey bir çubukla çizilen bir kutu açar ve varsayımı kapatan kural kutuyu kapatır: kuralın gerekçesi, bütün kutuyu bir satır aralığı olarak gösterir. Bir kutunun içindeki satır, aynı kutudaki ya da onu çevreleyen bir kutudaki yukarıdaki satırları kullanabilir ama zaten kapanmış bir kutunun içindeki satırları kullanamaz. Bu, F. B. Fitch'in yazılışıdır ve @fig:pnd-fitch aynı türetimi iki biçimde gösteriyor.

::: figure fig:pnd-fitch {fig=f2-pnd-fitch width=0.95}
$(p \vee q) \to (q \vee p)$ türetimi bir ağaç olarak (solda) ve kutulu yedi satır olarak (sağda). 1. satırın kutusu 6. satıra kadar uzanır ve 7. satırdaki ${\to}\mathrm{I}$ onu kapatır. 2. satırdan 3. satıra ve 4. satırdan 5. satıra kadar olan kutular, 6. satırdaki ${\vee}\mathrm{E}$ kuralının iki durumudur.
:::

İki yazılış aynı bilgiyi taşır. Satırları bir ağaca çevirmek için son satırdan başlayın ve her satırın üstüne, onun gerekçe olarak gösterdiği satırların ağaçlarını çizin. Bir kutunun kapattığı varsayımı kapatılmış bir yaprak olarak çizin. İki kez gösterilen bir satır iki kopya verir, bu yüzden ağaç satır listesinden büyük olabilir. Bir ağacı satırlara çevirmek için düğümlerini her öncül sonucundan önce gelecek biçimde sıralayın ve kapatılan her varsayım için, ona bağlı satırların çevresine bir kutu çizin. Satırları elle yazmak daha kolaydır, çünkü yukarıdan aşağıya doğru uzarlar. Ağaç ise her formülün hangi varsayımlara bağlı olduğunu bir bakışta gösterir.

::: check chk:pnd-checking
1. @fig:pnd-discharge içindeki sağ ağacı metin biçiminde yazın.
2. `(impI 1 {p → q} (hyp 1 {q}))` için @alg:pnd-check ne bildirir?
3. @fig:pnd-fitch içinde 5. satır 3. satırı gösterebilir mi? Neden gösteremez?
:::

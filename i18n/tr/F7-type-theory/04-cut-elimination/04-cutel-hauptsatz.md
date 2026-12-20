---
title: Kesme elemesi
source: content/F7-type-theory/04-cut-elimination/04-cutel-hauptsatz.md
source_hash: "b32364df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Gentzen'in [@gentzen1935] makalesindeki ana teorem olan Hauptsatz'ı ispatlar: LJ + Cut sisteminin türettiği her sekuent, kesme olmadan LJ'de de türetilir. İspat, bir türetimden kesmeleri teker teker çıkaran bir programdır ve program maliyeti gösterir: kesmeleri çıkarılan bir türetim üstel olarak büyüyebilir.

::: theorem thm:cutel-hauptsatz (Hauptsatz, Gentzen)
Bir sekuent LJ + Cut sisteminde türetilebiliyorsa, LJ'de de türetilebilir.
:::

Bu teoreme **kesme elemesi** (cut elimination) denir. Teoremin kalbi, öncüllerinde kesme bulunmayan tek bir kesme hakkındaki bir lemmadır. Bir $D$ formülünü bağlaç sayısı $|D|$ ile, bir $d$ türetimini ise yüksekliği $h(d)$ ile ölçeriz (@def:cutel-height).

::: lemma lem:cutel-cut (Tek kesme)
$d_1$, LJ'de $\Gamma \Rightarrow D$ sekuentini ve $d_2$, LJ'de $\Gamma, D \Rightarrow C$ sekuentini türetiyorsa, $\Gamma \Rightarrow C$ sekuenti LJ'de türetilebilir.
:::

::: proof
$(|D|, h(d_1) + h(d_2))$ ikilisi üzerinde sözlük sıralamasına göre tümevarım uygularız: iddia, daha az bağlaçlı bir kesme formülü için her yükseklikte, aynı kesme formülü için ise daha küçük yükseklik toplamında kullanılabilir. Üç durum vardır.

*Durum 1: $d_1$ bir aksiyomla ya da bir sol kuralla biter.* Bu durumda $D$, $d_1$'in son kuralında rol oynamaz ve kesme $d_1$'in içine yukarı taşınır. $d_1$, $\Gamma', p \Rightarrow p$ aksiyomuysa $D = p$ formülü $\Gamma$ içindedir ve daraltma (@thm:cutel-admissible), $\Gamma, D \Rightarrow C$ sekuentini $\Gamma \Rightarrow C$ sekuentine çevirir. $d_1$ bir $\mathrm{L}{\bot}$ ise $\bot$ formülü $\Gamma$ içindedir ve $\Gamma \Rightarrow C$ bir $\mathrm{L}{\bot}$ örneğidir. $d_1$, $\Gamma = \Gamma', A \wedge B$ olmak üzere $A \wedge B$ üzerinde $\mathrm{L}{\wedge}$ ile bitiyorsa öncülü $\Gamma', A, B \Rightarrow D$ sekuentini türetir ve terslenme (@prop:cutel-inversion), $d_2$'yi daha yüksek olmayan bir $\Gamma', A, B, D \Rightarrow C$ türetimine çevirir. Yükseklik toplamı daha küçük olan tümevarım hipotezi $\Gamma', A, B \Rightarrow C$ sekuentini, $\mathrm{L}{\wedge}$ ise $\Gamma \Rightarrow C$ sekuentini verir. $\mathrm{L}{\vee}$ ve $\mathrm{L}{\to}$ kuralları da aynı yolla gider: sağ tarafı $D$ olan her öncülü, uygun biçimde terslenmiş $d_2$ ile keseriz, $\mathrm{L}{\to}$ kuralının sol öncülünü ise olduğu gibi tutarız.

*Durum 2: $d_1$ bir sağ kuralla biter ve $d_2$, $D$ üzerinde işleyen bir sol kuralla bitmez.* Artık $D$ bileşiktir ve kesme $d_2$'nin içine yukarı taşınır. $d_2$ bir aksiyomsa atomu $C$, $\Gamma, D$ içindedir ve $D$ değildir, yani $\Gamma$ içindedir ve $\Gamma \Rightarrow C$ bir aksiyomdur; $\mathrm{L}{\bot}$ için de durum aynıdır. $d_2$ bir sağ kuralla bitiyorsa $d_1$'i her öncülle keseriz ve kuralı uygularız. $\mathrm{R}{\to}$ kuralının $\Gamma, D, A \Rightarrow B$ öncülü için önce $d_1$'i $A$ ile zayıflatırız. $d_2$, $\Gamma$ içindeki bir $E$ formülü üzerinde bir sol kuralla bitiyorsa her öncülün solunda hâlâ $D$ vardır. Bu öncülü, o öncülün sol tarafına göre terslenmiş $d_1$ ile keseriz ($\mathrm{L}{\to}$ kuralının sol öncülü için $d_1$'in kendisiyle keseriz) ve kuralı uygularız. Bu kesmelerin her birinde kesme formülü $D$'dir, $d_1$'den gelen türetim $d_1$'den yüksek değildir ve $d_2$'nin öncülü $d_2$'den alçaktır.

*Durum 3: $d_1$, $D$ için sağ kuralla ve $d_2$, $D$ için sol kuralla biter.* Kesme *esastır* ve onu $D$'nin parçaları üzerindeki kesmelerle değiştiririz.

$D = A \wedge B$ ise $d_1$'in öncülleri $\Gamma \Rightarrow A$ ve $\Gamma \Rightarrow B$ sekuentlerini, $d_2$'nin öncülü ise $\Gamma, A, B \Rightarrow C$ sekuentini türetir. $\Gamma, B \Rightarrow A$ (zayıflatma) ile $\Gamma, B, A \Rightarrow C$ arasındaki $A$ üzerindeki kesme $\Gamma, B \Rightarrow C$ sekuentini verir ve $\Gamma \Rightarrow B$ ile $B$ üzerindeki kesme $\Gamma \Rightarrow C$ sekuentini verir. İki kesme formülü de $D$'den az bağlaçlıdır.

$D = A \vee B$ ise ve $d_1$ $\mathrm{R}{\vee}_1$ ile bitiyorsa öncülü $\Gamma \Rightarrow A$ sekuentini türetir. Bunu $d_2$'nin sol öncülü $\Gamma, A \Rightarrow C$ ile $A$ üzerinde keseriz ve $\Gamma \Rightarrow C$ elde ederiz. $\mathrm{R}{\vee}_2$ kuralı da $B$ ile aynıdır.

$D = A \to B$ ise $d_1$'in öncülü $\Gamma, A \Rightarrow B$ sekuentini, $d_2$'nin öncülleri ise $\Gamma, A \to B \Rightarrow A$ ve $\Gamma, B \Rightarrow C$ sekuentlerini türetir. $D$ üzerindeki kesmenin yerine üç kesme geçer:

1. $d_1$ ile $d_2$'nin sol öncülü arasında $D$ üzerindeki kesme $\Gamma \Rightarrow A$ verir. Kesme formülü aynıdır ama $d_2$'nin öncülü $d_2$'den alçaktır;
2. $\Gamma \Rightarrow A$ türetimi ile $d_1$'in $\Gamma, A \Rightarrow B$ öncülü arasında $A$ üzerindeki kesme $\Gamma \Rightarrow B$ verir;
3. $\Gamma \Rightarrow B$ ile $d_2$'nin sağ öncülü $\Gamma, B \Rightarrow C$ arasında $B$ üzerindeki kesme $\Gamma \Rightarrow C$ verir.

İkinci ve üçüncü kesmelerin öncülleri her yükseklikte olabilir. Tümevarım buna izin verir, çünkü $|A| < |D|$ ve $|B| < |D|$. Tümevarım hipotezi her kesmeyi sırayla ortadan kaldırır.
:::

@fig:cutel-principal bir koşullu önerme durumunu çizer. İspatta kesme formülünün küçüldüğü adım budur. Durum 1 ve 2 gibi bu adım da türetimi büyütebilir: $d_1$ türetimi iki kez kullanılır, bir kez ilk yeni kesmede, bir kez de öncülü aracılığıyla ikincisinde.

::: figure fig:cutel-principal {fig=f7-cutel-principal width=1.0}
$A \to B$ üzerindeki esas kesme. Üstte kesme: sol öncülü $d_1$, $\Gamma, A \Rightarrow B$ sekuentinin bir $f_1$ türetiminden $\mathrm{R}{\to}$ ile biter. Sağ öncülü $d_2$ ise $\Gamma, A \to B \Rightarrow A$ sekuentinin $e_1$ türetimi ile $\Gamma, B \Rightarrow C$ sekuentinin $e_2$ türetiminden $\mathrm{L}{\to}$ ile biter. Altta, onun yerine geçen @lem:cutel-cut ispatındaki üç kesme: yine $A \to B$ üzerindeki kesme ama bu kez daha alçak $e_1$ öncülüyle; sonra $f_1$ ile $A$ üzerindeki kesme; sonra $e_2$ ile $B$ üzerindeki kesme. Her kesmenin kesme formülü adının yanındadır.
:::

::: proof (@thm:cutel-hauptsatz teoreminin ispatı)
Kesme sayısı üzerinde tümevarımla. Bir türetimde kesme varsa, üstünde kesme bulunmayan bir kesme seçin. Öncülleri LJ'de türetimlerdir, bu yüzden @lem:cutel-cut, kesmeyi ve üstündeki türetimleri aynı son sekuentli bir LJ türetimiyle değiştirir. Yeni türetimde bir kesme eksiktir.
:::

## Program

Lemmanın ispatı, aynı üç duruma sahip `elim` fonksiyonudur. Her çağrı bir adımdır ve adımlar sayılır.

```go file=examples/F7/seq/cut.go region=cutel-elim
// elim takes cut-free derivations d1 of Γ ⇒ D and d2 of Γ, D ⇒ C and gives a cut-free derivation of Γ ⇒ C, by the
// cases of the proof of lem:cutel-cut: d1 does not end with a rule for D (the cut moves up into d1); d2 does
// not end with a rule for D (the cut moves up into d2); or both do, and the cut is replaced by cuts on the parts
// of D. Each call is one step; steps counts them.
func elim(d1, d2 *Deriv, steps *int) *Deriv {
    *steps++
    g, dd, c := d1.Seq.Gamma, d1.Seq.C, d2.Seq.C
    switch d1.Rule {
    case Ax: // D is an atom of Γ: contract the two copies in d2
        return Contract(d2, dd)
    case LBot:
        return mk(g, c, LBot, nil)
    case LAnd:
        return mk(g, c, LAnd, d1.Main, elim(d1.Prem[0], InvAnd(d2, d1.Main), steps))
    case LOr:
        r0 := elim(d1.Prem[0], InvOr(d2, d1.Main, 0), steps)
        r1 := elim(d1.Prem[1], InvOr(d2, d1.Main, 1), steps)
        return mk(g, c, LOr, d1.Main, r0, r1)
    case LImp:
        return mk(g, c, LImp, d1.Main, d1.Prem[0], elim(d1.Prem[1], InvImpL(d2, d1.Main), steps))
    }
    // d1 ends with the right rule for D
    if !acts(d2, dd) {
        switch d2.Rule {
        case Ax:
            return mk(g, c, Ax, c)
        case LBot:
            return mk(g, c, LBot, nil)
        case RAnd, ROr1, ROr2:
            prem := make([]*Deriv, len(d2.Prem))
            for i, p := range d2.Prem {
                prem[i] = elim(d1, p, steps)
            }
            return mk(g, c, d2.Rule, nil, prem...)
        case RImp:
            return mk(g, c, RImp, nil, elim(Weaken(d1, c.A), d2.Prem[0], steps))
        case LAnd:
            return mk(g, c, LAnd, d2.Main, elim(InvAnd(d1, d2.Main), d2.Prem[0], steps))
        case LOr:
            r0 := elim(InvOr(d1, d2.Main, 0), d2.Prem[0], steps)
            r1 := elim(InvOr(d1, d2.Main, 1), d2.Prem[1], steps)
            return mk(g, c, LOr, d2.Main, r0, r1)
        }
        // L→ on a formula M of Γ: the left premise keeps Γ, the right one has B for M
        r0 := elim(d1, d2.Prem[0], steps)
        r1 := elim(InvImpL(d1, d2.Main), d2.Prem[1], steps)
        return mk(g, c, LImp, d2.Main, r0, r1)
    }
    // both premises end with a rule for D: cut on the parts of D
    switch dd.Kind {
    case cuho.And: // Γ ⇒ A and Γ ⇒ B against Γ, A, B ⇒ C
        r := elim(Weaken(d1.Prem[0], dd.B), d2.Prem[0], steps) // Γ, B ⇒ C
        return elim(d1.Prem[1], r, steps)
    case cuho.Or: // Γ ⇒ A against Γ, A ⇒ C, or Γ ⇒ B against Γ, B ⇒ C
        side := 0
        if d1.Rule == ROr2 {
            side = 1
        }
        return elim(d1.Prem[0], d2.Prem[side], steps)
    }
    // Γ, A ⇒ B against Γ, A → B ⇒ A and Γ, B ⇒ C
    a := elim(d1, d2.Prem[0], steps)  // Γ ⇒ A, a cut on D with a lower d2
    b := elim(a, d1.Prem[0], steps)   // Γ ⇒ B, a cut on A
    return elim(b, d2.Prem[1], steps) // Γ ⇒ C, a cut on B
}
```

::: algorithm alg:cutel-eliminate (Kesmeleri çıkarın)
Girdi: LJ + Cut sisteminde bir $d$ türetimi. Çıktı: aynı son sekuentin LJ'de bir türetimi ve her kesmenin kaydı.

1. $d$'nin son kuralının her öncülünün türetimini bu algoritmanın verdiği sonuçla değiştirin, böylece öncüllerde kesme kalmasın.
2. Son kural bir kesme değilse, yeni öncüllerle $d$'yi döndürün.
3. Son kural bir kesmeyse, @lem:cutel-cut lemmasının yöntemini (`elim` fonksiyonunu) iki öncüle uygulayın. Kesme formülünü, öncüllerin boyutlarını, adım sayısını ve sonucun boyutunu kaydedin ve sonucu döndürün.
:::

```go file=examples/F7/seq/cut.go region=cutel-eliminate
// Eliminate removes every cut of d, the upper cuts first, and records each one.
func Eliminate(d *Deriv) (*Deriv, []CutStep) {
    var log []CutStep
    var walk func(d *Deriv) *Deriv
    walk = func(d *Deriv) *Deriv {
        prem := make([]*Deriv, len(d.Prem))
        for i, p := range d.Prem {
            prem[i] = walk(p)
        }
        if d.Rule != Cut {
            return mk(d.Seq.Gamma, d.Seq.C, d.Rule, d.Main, prem...)
        }
        steps := 0
        r := elim(prem[0], prem[1], &steps)
        r = mk(d.Seq.Gamma, d.Seq.C, r.Rule, r.Main, r.Prem...)
        log = append(log, CutStep{d.Main, prem[0].Size(), prem[1].Size(), r.Size(), steps})
        return r
    }
    return walk(d), log
}
```

@sec:cutel-translation kısmındaki türetimde `seq -cut` komutu, türetimden sonra kesmenin kaydını, kesmesiz türetimi ve onun terimini yazdırır:

```text
cut on q ∧ p: premises of 5 and 2 rules, 5 steps, 2 rules after
cut-free: rules 3
R→   ⇒ p ∧ q → q
  L∧   p ∧ q ⇒ q
    Ax   p, q ⇒ q
term: λx1:p ∧ q.snd x1
```

Adımlar şöyledir. Sol öncül $\mathrm{R}{\wedge}$ ile, sağ öncül $q \wedge p$ üzerinde $\mathrm{L}{\wedge}$ ile biter, bu yüzden kesme esastır (Durum 3). Kesme, önce $q$ üzerinde bir kesmeye, sonra $p$ üzerinde bir kesmeye dönüşür. $q$ üzerindeki kesmenin sol öncülü $p \wedge q$ üzerinde $\mathrm{L}{\wedge}$ ile bittiği için kesme onun içine yukarı taşınır (Durum 1) ve bir daraltmaya dönüşen $p, q \Rightarrow q$ aksiyomuyla karşılaşır. $p$ üzerindeki kesme de aynı yolu izler. Toplam beş çağrı, bir aksiyomun üstünde bir $\mathrm{L}{\wedge}$ bırakır ve terim, Bölüm 3'teki indirgemenin verdiği normal biçimdir: $\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$. @fig:cutel-opening iki türetimi çizer.

## Kesmeleri çıkarmanın maliyeti

Bir kesme bir lemmadır ve onu çıkarmak, lemmanın kullanıldığı her yerde lemmayı yeniden ispatlamak demektir. Bir lemma iki dalda kullanılıyorsa ispatı kopyalanır. Bir lemmanın ispatı başka bir lemmayı iki kez kullanıyorsa kopyalar çarpılır. İşte bunun her düzeyde olduğu bir sekuent ailesi.

$n \geq 0$ için $\Gamma_n$, $q_0$ ve her $i = 1, \ldots, n$ için
$$ a_i \vee b_i, \qquad q_{i-1} \to a_i \to q_i, \qquad q_{i-1} \to b_i \to q_i, $$
formüllerini içeren çoklu küme olsun. Tüm atomlar birbirinden farklıdır. $\Gamma_n \Rightarrow q_n$ sekuenti türetilebilir: $q_{i-1}$'den başlayarak $a_i \vee b_i$ üzerindeki durum analizi, iki durumda da $q_i$ verir. `Family` fonksiyonunun $D_n$ türetimi her $q_i$'yi bir kez, lemma olarak ispatlar ve onu kesmeyle ekler:
$$ \dfrac{L_1 \qquad \dfrac{L_2 \qquad \dfrac{\vdots}{\Gamma_n, q_1, q_2 \Rightarrow q_n}}{\Gamma_n, q_1 \Rightarrow q_n}\ \mathrm{Cut}}{\Gamma_n \Rightarrow q_n}\ \mathrm{Cut} $$
Burada $L_i$, $\Gamma_n, q_1, \ldots, q_{i-1} \Rightarrow q_i$ sekuentini türetir. Bunu $a_i \vee b_i$ üzerinde $\mathrm{L}{\vee}$ ile yapar. $a_i$ dalında $q_{i-1} \to a_i \to q_i$ ve $a_i \to q_i$ üzerinde $\mathrm{L}{\to}$ kullanır ve üç aksiyomun üstüne oturur. $b_i$ dalı da aynıdır. Sağ sütunun tepesi, $\Gamma_n, q_1, \ldots, q_n \Rightarrow q_n$ aksiyomudur.

::: proposition prop:cutel-growth (Kesme elemesinin büyümesi)
$D_n$ türetiminde $n$ kesme ve $12n + 1$ kural vardır. @alg:cutel-eliminate algoritmasının ondan yaptığı kesmesiz türetimde $10 \cdot 2^n - 9$ kural vardır.
:::

::: proof
Her $L_i$ lemmasında $11$ kural vardır: $\mathrm{L}{\vee}$ ve $5$ kurallık iki dal. Kesmesiyle birlikte her düzeyde $12$ kural vardır ve en üstteki aksiyom toplamı $12n + 1$ yapar.

$r_i$, algoritmanın $D_n$'nin $q_{i-1}$ üzerindeki kesmenin üstündeki kısmından, yani $q_i$ üzerindeki kesmeyle başlayan kısımdan yaptığı kesmesiz türetimin boyutu olsun. Böylece en üstteki aksiyom için $r_{n+1} = 1$ olur ve yanıt $r_1$'dir. Algoritma önce üstteki kesmeleri çıkarır, bu yüzden $q_i$ üzerindeki kesme $L_i$'ye ve boyutu $r_{i+1}$ olan kesmesiz bir $R$ türetimine uygulanır. $R$'nin hiçbir kuralı $i$ düzeyindeki bir formül üzerinde ya da $q_i$ üzerinde işlemez. Bu yüzden bu formüller üzerindeki terslenme ve $q_i$'nin daraltılması yalnızca $R$'nin sol taraflarını değiştirir, boyutunu değiştirmez. Şimdi $L_i$ bir sol kural olan $\mathrm{L}{\vee}$ ile biter (Durum 1), bu yüzden kesme $R$'nin terslenmiş iki kopyasıyla birlikte iki dala da girer. Her dalda kesme $\mathrm{L}{\to}$ kuralından iki kez geçer, her seferinde sol öncülün aksiyomunu korur ve $R$'nin bir daraltmasına dönüşen $q_i \Rightarrow q_i$ aksiyomuyla karşılaşır. Her dal $2 + 2 + r_{i+1}$ kural verir ve $\mathrm{L}{\vee}$ ile birlikte şu bulunur:
$$ r_i = 2 r_{i+1} + 9. $$
Böylece $r_i + 9 = 2 (r_{i+1} + 9)$ ve $r_1 + 9 = 2^n (r_{n+1} + 9) = 10 \cdot 2^n$ bulunur.
:::

`seq -growth 10` komutu $n = 0, \ldots, 10$ için $D_n$'yi kurar, kesmelerini çıkarır ve ayrıca @sec:cutel-g4ip kısmındaki ispatlayıcıyı $\Gamma_n \Rightarrow q_n$ üzerinde çalıştırır:

```text
n  cuts  rules  cut-free  G4ip
0  0     1      1         1
1  1     13     11        9
2  2     25     31        27
3  3     37     71        75
4  4     49     151       195
5  5     61     311       483
6  6     73     631       1155
7  7     85     1271      2691
8  8     97     2551      6147
9  9     109    5111      13827
10 10    121    10231     30723
```

@fig:cutel-growth üç sütunu çizer. Önerme, tek bir algoritmanın çıktısı hakkındadır. $\Gamma_n \Rightarrow q_n$ sekuentinin her kesmesiz türetiminin büyük olduğunu söylemez ve bunu burada ispatlamıyoruz. $n = 3$'ten itibaren G4ip'in bulduğu türetimler daha da büyüktür ve kesmesiz sütuna oranı $n$ ile büyür (@exr:cutel-growth-g4ip), çünkü ispatlayıcı tikel evetlemeler üzerinde lemma kullanmadan ayrım yapar. $D_n$'deki her kesmenin kesme formülü bir atomdur, bu yüzden büyüme esas durumdan değil kopyalamadan gelir. Bileşik kesme formülleriyle ve yüklem mantığında büyüme çok daha fazla olabilir. Sınırları [@troelstra2000] verir.

::: figure fig:cutel-growth {fig=f7-cutel-growth width=0.8}
$\Gamma_n \Rightarrow q_n$ sekuentinin üç türetiminin boyutları, $n = 0, \ldots, 10$ için logaritmik ölçekte: $n$ kesmeli $D_n$ türetimi ($12n + 1$ kural), ondan @alg:cutel-eliminate algoritmasıyla yapılan kesmesiz türetim ($10 \cdot 2^n - 9$ kural) ve G4ip ispatlayıcısının bulduğu türetim. Değerler `seq -growth 10` komutunun yazdırdıklarıdır.
:::

@lem:cutel-cut ispatı, tümevarımın neden ikili üzerinde olduğunu da gösterir. $D$ üzerindeki bir kesme aynı $D$ formülü üzerinde kesmeler doğurabilir (Durum 1 ve 2) ama öncülleri daha alçaktır. Esas durum ise daha küçük formüller üzerinde kesmeler doğurur ama öncülleri her yükseklikte olabilir.

::: check chk:cutel-hauptsatz
1. @lem:cutel-cut ispatında, sol öncülü $p \Rightarrow p$ aksiyomu olan bir kesmeye hangi durum uygulanır? Kesme neye dönüşür?
2. $p \vee q$ üzerindeki bir esas kesmenin sol öncülü $\mathrm{R}{\vee}_2$ ile bitiyor. Onun yerine hangi kesme geçer?
3. @prop:cutel-growth gereğince $n = 11$ için kesmesiz türetimin boyutu nedir?
:::

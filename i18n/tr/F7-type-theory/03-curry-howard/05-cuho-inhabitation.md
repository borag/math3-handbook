---
title: Doluluk
source: content/F7-type-theory/03-curry-howard/05-cuho-inhabitation.md
source_hash: "7da8272b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:cuho-curry-howard gereğince, bir formül sezgici mantıkta ancak ve ancak bir tip olarak kapalı bir terimi varsa türetilebilirdir. Bu kısım ikinci soruyu doğrudan sorar: bir tip verildiğinde kapalı bir terim bulun ya da hiç olmadığını gösterin. $\vee$ içermeyen formüller için normal terimler üzerinde bir arama bu soruyu yanıtlar ve başarısız olan arama ağacı, Peirce yasası gibi bir formülün neden ispatı olmadığını açıklar.

## Problem

Bir $A$ tipi için $\vdash M : A$ olacak biçimde kapalı bir $M$ terimi varsa $A$ *dolu*dur ve $M$, $A$'nın bir sakinidir. Verilen bir tipin dolu olup olmadığını soran probleme **doluluk problemi** (inhabitation problem) denir. Bu, Bölüm 2'deki tip denetleme probleminin tersine çevrilmiş hâlidir: orada terim verilir ve tip aranır, burada tip verilir ve terim aranır. Eşleme altında bu, sezgici mantığın ispatlanabilirlik problemi olan $\vdash_{\mathrm{i}} A$ kararını verme problemidir.

Aramanın elinde iki olgu vardır. @thm:cuho-normalization gereğince $A$ doluysa normal bir sakini vardır, bu yüzden arama yalnızca normal terimlere bakabilir. @thm:cuho-subformula gereğince $A$'nın normal bir sakinindeki bütün tipler $A$'nın alt formülleridir, bu yüzden arama yalnızca $\operatorname{Sub}(A)$ içindeki sonlu sayıda formülü görür. Bu kısımda formüller $\vee$ içermez. Bütün formülleri @sec:cuho-kripke ele alır.

## Hedefler ve arama

Arama hedefler üzerinde çalışır. Bir $\Gamma \vdash A$ *hedefi*, bir $\Gamma$ formül kümesi ile bir $A$ formülünden oluşur ve $\Gamma$'nın her formülü için bir değişken içeren bir bağlamda $A$'nın bir terimini ister. Yalnızca formüllerin kümesi önemlidir: aynı formülün iki değişkeni aynı yerlerde kullanılabilir.

Normal bir terimin biçimi (@lem:cuho-normal-shape) bir hedefin nasıl karşılanabileceğini söyler. $A = B \to C$ ise terim $\lambda x{:}B.N$ olarak alınabilir ve hedef $\Gamma, B \vdash C$ olur. $A = B \wedge C$ ise terim bir ikili olarak alınabilir ve $\Gamma \vdash B$ ile $\Gamma \vdash C$ olmak üzere iki hedef vardır. $A$ bir değişken ya da $\bot$ ise terim bir $x\,E_1 \cdots E_k$ omurgasıdır ya da $\bot$ tipli bir omurganın abortudur. $x$ başı $\Gamma$'da bir $H$ tipine sahiptir ve $E_1, \dots, E_k$ elemeleri $H$ içinde bir *yol* izler: $D \to D'$ koşullu önermesinde yol $D'$'ye gider ve $D$'nin bir argümanını ister, $D \wedge D'$ tümel evetlemesinde ise $\operatorname{fst}$ ile $D$'ye ya da $\operatorname{snd}$ ile $D'$'ye gider. Yol ya $A$'nın kendisinde ya da $A$, $\bot$ değilse $\bot$'de bitmelidir. Argümanlar aynı $\Gamma$ ile yeni hedefler olur.

$A$ bir koşullu önerme ya da tümel evetleme olduğunda terimin bir $\lambda$ ya da ikili “olarak alınabilmesi” bir iddiadır, çünkü $B \to C$ tipli normal bir terim bir omurga da olabilir. Aşağıdaki @thm:cuho-inhabitation-decidable ispatı hiçbir şeyin kaybolmadığını gösterir.

::: algorithm alg:cuho-inhabit (Sakin arama)
Girdi: $\vee$ içermeyen bir $A$ formülü. Çıktı: $A$'nın kapalı bir normal terimi ya da hiç olmadığı yanıtı ve arama ağacı.

1. $\vdash A$ hedefini, üstünde boş bir hedef listesi ile arayın. Bir $\Gamma \vdash A$ hedefini aramak için:
2. Hedef, üstündeki hedeflerin listesindeyse başarısızlık bildirin.
3. $A = B \to C$ ise $B$ için yeni bir $x$ değişkeniyle $\Gamma, B \vdash C$ hedefini arayın. Bu $N$ verirse $\lambda x{:}B.N$ döndürün.
4. $A = B \wedge C$ ise $\Gamma \vdash B$ ve $\Gamma \vdash C$ hedeflerini arayın. Bunlar $N_1$ ve $N_2$ verirse $\langle N_1, N_2 \rangle$ döndürün.
5. $A$ bir değişken ya da $\bot$ ise: $\Gamma$'nın her $x$ değişkeni için, en sonuncudan başlayarak, ve tipinde $A$'da biten (ya da $A \neq \bot$ iken $\bot$'de biten) her yol için yolun argümanlarının $\Gamma \vdash D$ hedeflerini arayın. Hepsi terim verirse omurgayı döndürün. Yol $\bot \neq A$ olacak biçimde $\bot$'de bitiyorsa omurganın çevresine bir abort koyun.
6. Hiçbir durum terim vermezse başarısızlık bildirin.

3 ile 5 arasındaki adımlarda, $\Gamma \vdash A$ hedefi, başlattığı aramalar için üstteki hedeflerin listesine eklenir.
:::

```go file=examples/F7/cuho/inhabit.go region=cuho-inhabit
// Inhabit searches for a closed term of the type a, a formula built with →, ∧ and ⊥. It gives the term, or nil if
// there is none, and the search tree. A goal Γ ⊢ A → B becomes Γ, x : A ⊢ B, and Γ ⊢ A ∧ B becomes two goals. For
// a goal Γ ⊢ p with p a variable or ⊥, each y : H of Γ is tried with each way of eliminating H down to p, or down
// to ⊥ followed by abort, the latest y first, and the arguments become goals in the same Γ. A goal that is already
// on the path from the root fails.
func Inhabit(a *Prop) (*Term, *Node, error) {
    for _, b := range Subformulas(a) {
        if b.Kind == Or {
            return nil, nil, fmt.Errorf("the search is for formulas without ∨")
        }
    }
    onPath := map[string]bool{}
    var search func(g Context, a *Prop) (*Term, *Node)
    search = func(g Context, a *Prop) (*Term, *Node) {
        k := key(g, a)
        n := &Node{Goal: k}
        if onPath[k] {
            n.Note = "repeats a goal above: fail"
            return nil, n
        }
        onPath[k] = true
        defer delete(onPath, k)
        switch a.Kind {
        case Imp:
            x := fmt.Sprintf("x%d", len(g)+1)
            m, kid := search(g.extend(x, a.A), a.B)
            n.Kids = []*Node{kid}
            if m == nil {
                n.Note = "λ" + x + ": fail"
                return nil, n
            }
            n.Note = "λ" + x
            return La(x, a.A, m), n
        case And:
            m1, k1 := search(g, a.A)
            n.Kids = []*Node{k1}
            if m1 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            m2, k2 := search(g, a.B)
            n.Kids = append(n.Kids, k2)
            if m2 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            n.Note = "pair"
            return &Term{Kind: Pair, M: m1, N: m2}, n
        }
        var tried []string
        for i := len(g) - 1; i >= 0; i-- {
            b := g[i]
            for _, q := range paths(b.Type) {
                abort := false
                switch {
                case Equal(q.target, a):
                case q.target.Kind == Bot && a.Kind != Bot:
                    abort = true
                default:
                    continue
                }
                m := Va(b.Name)
                ok := true
                for _, s := range q.steps {
                    switch s.kind {
                    case "fst":
                        m = &Term{Kind: Fst, M: m}
                    case "snd":
                        m = &Term{Kind: Snd, M: m}
                    default:
                        arg, kid := search(g, s.arg)
                        n.Kids = append(n.Kids, kid)
                        if arg == nil {
                            ok = false
                        } else {
                            m = Ap(m, arg)
                        }
                    }
                    if !ok {
                        break
                    }
                }
                if abort {
                    m = &Term{Kind: Abort, T: a, M: m}
                }
                tried = append(tried, b.Name)
                if ok {
                    n.Note = "try " + strings.Join(tried, ", then ") + ": " + m.String()
                    return m, n
                }
            }
        }
        if len(tried) == 0 {
            n.Note = "no hypothesis ends in " + a.String() + ": fail"
        } else {
            n.Note = "try " + strings.Join(tried, ", then ") + ": fail"
        }
        return nil, n
    }
    m, root := search(nil, a)
    return m, root, nil
}
```

`key` fonksiyonu bir hedefi formülleri sıralanmış olarak yazar, böylece aynı formül kümesine sahip iki bağlam aynı hedefi verir. `paths` fonksiyonu bir tipteki yolları listeler. `ExampleInhabit`, kıyasın arama ağacını, her düğümün hedefi ve notuyla birlikte yazdırır:

```text
⊢ (p → q) → (q → r) → p → r   λx1
  p → q ⊢ (q → r) → p → r   λx2
    p → q, q → r ⊢ p → r   λx3
      p, p → q, q → r ⊢ r   try x2: x2 (x1 x3)
        p, p → q, q → r ⊢ q   try x1: x1 x3
          p, p → q, q → r ⊢ p   try x3: x3
term: λx1:p → q.λx2:q → r.λx3:p.x2 (x1 x3)
```

İlk üç adım, hedef $r$ değişkeni olana kadar $\lambda$'lar getirir. Sonra $r$'de biten tek formül $q \to r$ olduğundan terim, $x_2$'nin $q$ tipli bir argümana uygulanmasıdır ve aynı akıl yürütme $q$ için $x_1 x_3$ verir. Bu, @fig:cuho-opening içinde çizilen terimdir. $p \to p \to p$ için arama, en son değişkeni önce denediğinden $\lambda x_1{:}p.\lambda x_2{:}p.x_2$ döndürür. $\lambda x_1{:}p.\lambda x_2{:}p.x_1$ diğer normal sakindir. Bir hedef tekrar edebilir. $\neg\neg\neg p \to \neg p$ için ağaç $p, \neg p, \neg\neg\neg p \vdash p$ hedefine ulaşır ve önce $x_3 : \neg p$'yi dener, çünkü $p \to \bot$ ifadesi $\bot$'de biter ve bir abort $p$ verir. Ancak $x_3$'ün argümanı yine aynı hedeftir ve bu dal, arama $x_2 : p$'yi kullanmadan önce başarısız olur.

## Peirce yasası

F2, üç doğruluk değerli bir tabloyla Peirce yasasının $((p \to q) \to p) \to p$ sezgici bir türetimi olmadığını ispatladı (@prop:psc-peirce-not-intuitionistic). Tablo bir türetimin olmadığını gösterir ama nedenini göstermez. Arama ağacı nedenini gösterir:

```text
⊢ ((p → q) → p) → p   λx1: fail
  (p → q) → p ⊢ p   try x1: fail
    (p → q) → p ⊢ p → q   λx2: fail
      (p → q) → p, p ⊢ q   no hypothesis ends in q: fail
```

@fig:cuho-search bu ağacı kıyasın ağacının yanında çizer. Kıyasın ağacında her hedefin başarıya giden tek bir yolu vardır. Peirce yasasının ağacında her hedefteki tek yol, hiçbir varsayımın karşılayamadığı bir hedefe götürür.

::: figure fig:cuho-search {fig=f7-cuho-search width=1.0}
@alg:cuho-inhabit algoritmasının iki arama ağacı, kök üstte. Her düğüm bir $\Gamma \vdash A$ hedefidir ve her kenar aramanın yaptığı işle işaretlenmiştir: bir koşullu önerme için $\lambda$ ya da bir omurganın başındaki değişken. Solda: kıyas $(p \to q) \to (q \to r) \to p \to r$. Her hedef karşılanır ve $\lambda x_1.\lambda x_2.\lambda x_3.x_2(x_1 x_3)$ terimi kenarlardan okunabilir. Sağda: Peirce yasası $((p \to q) \to p) \to p$. Yaprak hedef $(p \to q) \to p, p \vdash q$ başarısız olur, çünkü hiçbir varsayım $q$'da bitmez ve başarısızlık köke kadar geri döner.
:::

::: proposition prop:cuho-peirce (Peirce yasası dolu değildir)
$((p \to q) \to p) \to p$ tipinin kapalı bir terimi yoktur. Yani $\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$.
:::

::: proof
Kapalı bir terimi olduğunu varsayalım. @thm:cuho-normalization gereğince kapalı bir normal $N$ terimi vardır ve @lem:cuho-normal-shape gereğince $N$ bir giriştir, çünkü kapalı bir terim omurga, abort ya da case değildir. Yani $N = \lambda x{:}(p \to q) \to p.N_1$ ve $x : (p \to q) \to p \vdash N_1 : p$ olur. $N_1$ bir giriş değildir, çünkü $p$ bir değişkendir. Bir case de değildir, çünkü $\vee$ yoktur. Bu bağlamdaki bir omurganın başı $x$'tir ve tipi $(p \to q) \to p$ ya da $p$'dir. Hiçbiri $\bot$'de bitmez, bu yüzden $N_1$ bir abort değildir ve $N_1 = x\,M$, $x : (p \to q) \to p \vdash M : p \to q$ olur. Bu bağlamdaki bir omurga $p \to q$ tipine sahip değildir. $M$ bir abort da değildir, çünkü hiçbir omurga tipi $\bot$'de bitmez, bir case de değildir, çünkü $\vee$ yoktur. Yani $M$ bir giriştir: $M = \lambda y{:}p.M_1$ ve $x : (p \to q) \to p, y : p \vdash M_1 : q$. Şimdi $M_1$ bir giriş değildir, çünkü $q$ bir değişkendir. $x$ ve $y$ başlı omurgaların tipleri $(p \to q) \to p$, $p$ ve $p$'dir ve hiçbiri $q$ ya da $\bot$ olmadığından $M_1$ bir omurga ya da bir omurganın abortu da değildir. Bu bir çelişkidir.
:::

İspat ağacı izler: $p$'yi ispatlamanın tek yolu $(p \to q) \to p$'yi kullanmaktır. Bu da $p \to q$ ister. Bunu ispatlamak için $p$'yi varsayabiliriz ama bundan sonra hiçbir şey $q$ vermez. Klasik ispat bu noktada üçüncü hâlin olmazlığını kullanır: $p$ doğruysa işimiz biter, $\neg p$ doğruysa $p \to q$ doğrudur ve varsayım $p$ verir.

## Karar verilebilirlik

::: theorem thm:cuho-inhabitation-decidable (Doluluk karar verilebilirdir)
$\vee$ içermeyen her $A$ formülü için @alg:cuho-inhabit durur ve $A$'nın kapalı bir terimini ancak ve ancak $A$ dolu ise döndürür. Yani sezgici önerme mantığında $\vee$ içermeyen formüllerin ispatlanabilirliği karar verilebilirdir.
:::

::: proof
Arama durur. Ağaçtaki her $\Gamma \vdash B$ hedefinde $B$ ve $\Gamma$'nın formülleri $\operatorname{Sub}(A)$ içindedir: bu kökte geçerlidir ve 3 ile 5 arasındaki adımlar hedefleri yalnızca $B$'nin ve $\Gamma$'nın formüllerinin parçalarından üretir. Bir dal boyunca $\Gamma$ kümesi yalnızca büyür, çünkü 3. adım bir formül ekler, 4. ve 5. adımlar $\Gamma$'yı korur. Yani $\Gamma$ en çok $s$ kez değişir, burada $s$, $\operatorname{Sub}(A)$ içindeki formül sayısıdır. $\Gamma$ aynı kaldığı sürece daldaki hedefler 2. adım yüzünden birbirinden farklıdır, dolayısıyla en çok $s$ tanedir. Yani her dalda en çok $s(s + 1)$ düğüm vardır ve her düğümün sonlu sayıda çocuğu vardır. Demek ki ağaç sonludur.

Arama sağlamdır: her adım tip kurallarına göre hedefin bir terimini döndürür, bu yüzden döndürdüğü terim $A$'nın kapalı bir terimidir.

Arama tamdır. Bir hedef için *arama ağacı*, 3 ile 5 arasındaki adımları izleyen ve her düğümde başarılı olan, 2. adımdaki test olmaksızın kurulan sonlu bir hedef ağacıdır. Üç şeyi gösteririz.

(a) $N$ normal olmak üzere $\Gamma \vdash N : B$ ise $\Gamma \vdash B$ hedefinin bir arama ağacı vardır. Zorluk, omurga olan, koşullu önerme ya da tümel evetleme tipli normal bir terimdir, çünkü 5. adım omurgaları yalnızca değişkenler ve $\bot$ için üretir. Önce şunu gösteririz: $\Gamma$'nın bir $H$ formülünün $B$'ye giden ve argüman hedeflerinin arama ağaçları olan bir yolu varsa $\Gamma \vdash B$'nin bir arama ağacı vardır. Yol $\bot$'de bitiyorsa her $C$ için $\Gamma \vdash C$'nin de vardır. İspat $B$ ya da $C$ üzerinde tümevarımladır. $B$ bir değişken ya da $\bot$ ise 5. adım yolu kullanır. $B = D \to D'$ ise 3. adım $\Gamma, D \vdash D'$ hedefini verir. $D$'nin bir argümanıyla uzatılmış yol $H$'den $D'$'ye gider. Yeni argümanın $\Gamma, D \vdash D$ hedefinin arama ağacı, $D$'den çıkan boş yolla, daha kısa olan $D$ formülü için iddiadan gelir. Eski argüman hedeflerinin ağaçları aynıdır, yalnızca her bağlama $D$ eklenmiştir. $D'$ için iddia bir ağaç verir. $B = D \wedge D'$ ise 4. adım ve $\operatorname{fst}$ ile $\operatorname{snd}$ ile uzatılmış yollar aynı biçimde ağacı verir. $C$ durumu da aynıdır. Bu iddiayla (a), case dışındaki @lem:cuho-normal-shape biçimleri kullanılarak $N$ üzerinde tümevarımla çıkar.

(b) Bir hedefin arama ağacı varsa, bir dalında hiçbir hedefin tekrar etmediği bir arama ağacı da vardır. Bir $G$ hedefi bir $u$ düğümünde ve $u$'nun altındaki bir $v$ düğümünde yine görünüyorsa $v$'deki alt ağacı $u$'daki alt ağacın yerine koyun. Bu, $u$'nun yerinde $G$ için bir arama ağacıdır, çünkü bir arama ağacı yalnızca hedeflere bağlıdır ve ağacın düğümleri daha azdır. Hiçbir hedef tekrar etmeyene kadar sürdürün.

(c) Bir $G$ hedefinin, hiçbir dalında hiçbir hedefin tekrar etmediği ve hiçbir hedefin bir $L$ listesinde olmadığı bir arama ağacı varsa, $G$'nin üstünde $L$ listesi ile araması bir terim döndürür. Bu, ağacın yüksekliği üzerinde tümevarımladır. Ağacın kökü 3 ile 5 arasındaki adımların bir durumunu bazı alt hedeflerle kullanır ve her alt hedefin, $G$ eklenmiş $L$ listesi için aynı özelliğe sahip bir alt ağacı vardır. Arama durumları belli bir sırayla dener. Ağacın kullandığı duruma ulaşırsa aynı alt hedefleri aynı listeyle arar ve tümevarım hipotezi gereğince hepsi terim döndürür. Yani arama, o durumda ya da daha önceki bir durumda bir terim döndürür.

$A$ doluysa @thm:cuho-normalization gereğince normal bir kapalı terimi vardır, (a) gereğince $\vdash A$ hedefinin bir arama ağacı vardır ve (b) gereğince tekrarlı hedefi olmayan bir arama ağacı vardır. Boş listeyle (c) gereğince arama bir terim döndürür.
:::

Bir dal kısadır ama ağaç geniş olabilir: bir düğüm birçok değişkeni ve yolu deneyebilir, her birinin kendi alt ağacı vardır ve aramanın süresi $A$ ile üstel olarak büyüyebilir. Statman, karmaşıklık teorisinin iyi bilinen bir açık sorusu beklenmedik bir yanıt almadıkça hiçbir yöntemin bundan çok daha iyi olamayacağını ispatladı.

::: theorem thm:cuho-statman (Statman)
Yalnızca $\to$ içeren basit tipli λ-hesabı için doluluk problemi, dolayısıyla sezgici önerme mantığının koşullu önerme parçasının ispatlanabilirlik problemi PSPACE-tamdır [@statman1979].
:::

PSPACE, bir makinenin girdinin boyutunun bir polinomuyla sınırlı bir bellek miktarıyla karar verebildiği problemlerin sınıfıdır. @alg:cuho-inhabit algoritmasının araması, yalnızca geçerli dalı, en çok $s(s + 1)$ hedefi, tutarsa ve her alt ağacı aradıktan sonra unutursa bu sınıftadır. Paketin programı ağacı yazdırabilmek için ağacın tamamını tutar, bu yüzden daha çok bellek kullanır. Statman'ın alt sınır ispatı, standart bir PSPACE-tam problem olan nicelenmiş Boole formüllerinin doğruluğunu koşullu tiplerin doluluğuna kodlar. Biz bunu ispatlamıyoruz. @exr:cuho-statman1979 aynı türden daha basit bir indirgeme verir.

Yirmi formül üzerindeki program, `cuho -twenty`, sakini olan her formül için bir terim ve sakini olmayan her formül için @sec:cuho-kripke içindeki bir karşı modeli yazdırır. Yirmi formülün on beşi doludur. Diğer beşi Peirce yasası, $\neg\neg p \to p$, $(\neg q \to \neg p) \to p \to q$, $(\neg p \to p) \to p$ ve $((p \to q) \to q) \to (q \to p) \to p$ formülleridir ve hepsi klasik totolojidir.

::: check chk:cuho-inhabitation
1. $(p \to q \to r) \to q \to p \to r$ formülünde aramayı elle yapın ve terimi yazın.
2. $p \wedge (q \to r)$ formülünün yolları hangi formüllerde biter ve her yol hangi argümanları ister?
3. $(p \to q) \to p, p \vdash q$ hedefi Peirce yasasının ağacında neden başarısız olur?
:::

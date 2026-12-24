---
title: Zayıf normalleşme
source: content/F7-type-theory/02-simple-types/05-stlc-weak.md
source_hash: "d4ea2e71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, tipli her terimin bir normal biçimi olduğunu ispatlar. İspat her redekse bir derece verir. Bu derece, redeksin fonksiyonunun tipinin boyutudur. İspat, en büyük dereceli bir redeksi indirger. Bir adım redeksleri kopyalayabilir ve yenilerini oluşturabilir, ama ispat, adımın oluşturduğu redekslerin derecelerinin daha küçük olduğunu gösterir. Kısım, normalleşmenin bedeliyle biter: adım sayısı üstel fonksiyonlardan oluşan bir kule olabilir.

Bu kısımdaki ve sonraki kısımdaki terimler, tek tip kurucusu ok olan, $\Gamma$ bağlamında tiplenmiş Church biçimindeki terimlerdir. @thm:stlc-subject-reduction gereğince tipli bir terimin her indirgenmiş terimi aynı tiple tiplidir. Bu yüzden her indirgenmiş terimin her alt terimi de tiplidir.

## Dereceler

::: definition def:stlc-degree (Derece)
$A$ tipinin $\delta(A)$ derecesi, onun bir ağaç olarak yüksekliğidir: bir atom için $\delta(A) = 1$ ve $\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$. $(\lambda x{:}A.P) Q$ redeksinin derecesi, fonksiyonu $\lambda x{:}A.P$'nin $A \to B$ tipinin $\delta(A \to B)$ derecesidir. Bir terimin derecesi, redekslerinin en büyük derecesidir. Terimin redeksi yoksa derecesi $0$'dır.
:::

::: lean def:stlc-degree
:::

Yani $\delta(o \to o) = 2$ ve $\delta((o \to o) \to o \to o) = 3$ olur ve her redeksin derecesi en az $2$'dir. $N_A$ ile $(A \to A) \to A \to A$ tipini, $N$ ile $N_o$'yu, $2_A = \lambda f{:}A \to A.\lambda x{:}A.f(f x)$ ile de $A$ tipindeki $2$ Church sayısını yazalım. Bu terimin tipi $N_A$'dır. $2_{o \to o}\,2_o$ terimi, $N_{o \to o}$ tipindeki “iki kez uygula” fonksiyonunu, $N$ tipindeki aynı fonksiyona uygular. Fonksiyonunun tipi $N_{o \to o} = ((o \to o) \to o \to o) \to (o \to o) \to o \to o$ olup derecesi $4$'tür. Bu yüzden tek redeksinin derecesi $4$'tür.

İspatın, bir adımdan sonra bir terimin redekslerinin nereden geldiğini bilmesi gerekir. $M \to_\beta M'$ adımı, $P$'nin tipi $B$ olan $R = (\lambda x{:}A.P) Q$ redeksini indirgesin. $M'$ içindeki bir redeks, $M$ içindeki bir $R'$ redeksinin dönüştüğü şeyse, $R'$ redeksinin bir artığı olur ve beş durum vardır. $R$'nin kendisinin artığı yoktur. $R'$, $R$'nin dışındaysa aynı yerde bir artığı vardır. $R'$, $R$'yi içeriyorsa aynı yerde bir artığı vardır ve bu artıkta $R$'nin yerinde $R$'nin indirgenmiş hâli bulunur. $R'$, $P$'nin içindeyse $P[x := Q]$ içinde bir artığı vardır ve bunda $x$ yerine $Q$ konmuştur. $R'$, $Q$'nun içindeyse, $P$'de $x$'in her serbest bulunuşu için bir tane olmak üzere, $Q$'nun her kopyasında bir artığı vardır. Yani hiç artığı olmayabilir, çok artığı da olabilir. $A$ tipli bir değişkenin yerine $A$ tipli bir terim koymak bir alt terimin tipini değiştirmediği için (@prop:stlc-substitution), bir artığın derecesi geldiği redeksin derecesiyle aynıdır.

::: lemma lem:stlc-created (Oluşan redeksler) {lean="none: the proof needs the residuals of redexes, which are not yet defined in Lean"}
$M \to_\beta M'$ adımı, derecesi $\delta(A \to B)$ olan $R = (\lambda x{:}A.P) Q$ redeksini indirgesin. $M'$ içindeki, $M$ içindeki bir redeksin artığı olmayan her redeksin derecesi $\delta(A)$ ya da $\delta(B)$'dir. Dolayısıyla derecesi $R$'nin derecesinden küçüktür.
:::

::: proof
$M'$ içindeki bir redeks, fonksiyonu bir $\lambda$ olan bir uygulamadır. Adım $M$'yi yalnızca $R$'de değiştirir. Bu yüzden artık olmayan bir redeks, $M$'de redeks olmayıp sonradan redeks olmuş bir uygulamadır. Fonksiyonu ya da uygulamanın kendisi, $P[x := Q]$ indirgenmiş hâlinin konduğu ya da $Q$'nun bir kopyasının konduğu yerdedir. Üç yol vardır.

1. $M$'de $R$, bir $R\,Q'$ uygulamasının fonksiyonudur ve $P$ bir $\lambda y{:}B_1.P'$ soyutlamasıdır. O zaman $R\,Q'$, fonksiyonunun tipi $P$'nin $B$ tipi olan $(\lambda y{:}B_1.P'[x := Q])\,Q'$ redeksine dönüşür.
2. $M$'de $R$, bir $R\,Q'$ uygulamasının fonksiyonudur, $P = x$'tir ve $Q$ bir soyutlamadır. O zaman $R\,Q'$, fonksiyonu $Q$'nun tipi $A$ olan $Q\,Q'$ terimine dönüşür.
3. $P$'nin bir $x\,P'$ alt terimi vardır ve $Q$ bir soyutlamadır. O zaman bu $x$ için konan $Q$ kopyası, $Q\,P'[x := Q]$ redeksinin fonksiyonudur ve $Q$'nun tipi $A$'dır.

Birinci durumda yeni redeksin derecesi $\delta(B)$, diğer ikisinde $\delta(A)$'dır. İkisi de $\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$'den küçüktür.
:::

## İspat

Turing bu ispatı yayımlamadığı bir notta yazdı ve Gandy onu 1980'de yayımladı [@gandy1980turing]. İspat her adımı özenle seçer.

::: theorem thm:stlc-weak-normalization (Zayıf normalleşme)
Basit tipli λ-hesabının her teriminin bir normal biçimi vardır. En büyük dereceli redeksler arasından en sağdan başlayanı indirgeyen strateji ona ulaşır.
:::

::: proof
$M$ tipli bir terim olsun. Her terime $(d, n)$ çiftini verelim. Burada $d$ terimin derecesi, $n$ da derecesi $d$ olan redekslerinin sayısıdır. Normal bir terimin çifti $(0, 0)$'dır. $M$'nin çifti $(d, n)$ olsun ve $d > 0$ olsun. $R = (\lambda x{:}A.P) Q$, derecesi $d$ olan ve en sağdan başlayan redeks olsun. $R$'nin içindeki, yani $P$ ya da $Q$ içindeki her redeks, $R$'nin başlangıcının sağında başlar. Bu yüzden derecesi $d$'den küçüktür. $R$'yi indirgeyin ve yeni $M'$ terimindeki derecesi $d$ olan redekslere bakın. @lem:stlc-created gereğince bunlar, $M$'deki derecesi $d$ olan ve $R$ dışındaki redekslerin artıklarıdır. $R$ ortadan kalkmıştır. Bunların hiçbiri $Q$'nun içinde değildir, bu yüzden her birinin tek bir artığı vardır. Böylece $M'$ teriminin derecesi $d$ olan $n - 1$ redeksi vardır ve daha büyük dereceli redeksi yoktur. Çifti, $n > 1$ ise $(d, n - 1)$'dir. $n = 1$ ise $d' < d$ olan bir $(d', n')$ çiftidir.

Demek ki çift, her adımda sözlük sırasında azalır. Bu sırada doğal sayı çiftlerinden oluşan sonsuz ve kesin azalan bir dizi yoktur. Birinci bileşen yalnızca sonlu kez azalabilir ve birinci bileşenin iki azalışı arasında ikinci bileşen her adımda azalır. Bu yüzden strateji sonlu adım sonra, çifti $(0, 0)$ olan bir terimde durur. Bu terim $M$'nin bir normal biçimidir.
:::

::: lean thm:stlc-weak-normalization
:::

Redeksin seçimi önemlidir. $Q$'nun içindeki derecesi $d$ olan bir redeks, adım tarafından $P$'deki her $x$ bulunuşu için bir kez kopyalanırdı ve $n$ sayısı artabilirdi. En büyük dereceli redekslerin en sağdakini seçmek bunu önler. İspat, bu stratejinin bir adımının en büyük dereceli bir redeksi ortadan kaldırdığını ve bu dereceden yeni bir redeks oluşturmadığını gösterir. İspat bir algoritma verir.

::: algorithm alg:stlc-normalize (Derecelerle normalleştirme) {lean="none: the algorithm needs the degree of each redex and the trace of the pairs, which are not yet defined in Lean"}
Girdi: tek tip kurucusu ok olan ve $\Gamma$ bağlamında tiplenmiş bir $M$ terimi. Çıktı: $M$'nin normal biçimi ve $(d, n)$ çiftlerinin bir izi.

1. $M$'nin redekslerini, ilk sembollerinin yerine göre soldan sağa listeleyin. Her birinin derecesini, fonksiyonunun tipinden hesaplayarak yazın.
2. Hiç redeks yoksa durun: $M$ normaldir.
3. $d$ en büyük derece, $n$ de derecesi $d$ olan redekslerin sayısı olsun. $(d, n)$ çiftini yazdırın.
4. Listede derecesi $d$ olan son redeksi indirgeyin ve yeni terimle 1. adıma gidin.
:::

`Redexes`, redeksleri yolları ve dereceleriyle birlikte listeler. Bir yol, Bölüm 1'deki gösterimle yazılır: `b` bir $\lambda$'nın gövdesi, `f` bir uygulamanın fonksiyonu, `a` bir uygulamanın argümanıdır. `Pick` en büyük dereceli olanların sonuncusunu alır, `WeakNormalize` bunu tekrarlar.

```go file=examples/F7/stlc/normalize.go region=stlc-weak
// Pick chooses the redex that the proof of weak normalization contracts: of
// the redexes of the largest degree, the one that starts furthest to the
// right. No redex of that degree lies inside it.
func Pick(rs []Redex) (Redex, bool) {
    d, _ := Measure(rs)
    for k := len(rs) - 1; k >= 0; k-- {
        if rs[k].Degree == d {
            return rs[k], true
        }
    }
    return Redex{}, false
}

// Step is one line of a trace of WeakNormalize.
type Step struct {
    Term     *Tm
    D, N     int   // the measure of Term
    Contract Redex // the redex contracted next, if Term is not normal
}

// WeakNormalize contracts the redex that Pick chooses until the term is
// normal or limit steps are done.
func WeakNormalize(g Context, m *Tm, limit int) ([]Step, bool) {
    var steps []Step
    for k := 0; ; k++ {
        rs := Redexes(g, m)
        d, n := Measure(rs)
        r, ok := Pick(rs)
        steps = append(steps, Step{Term: m, D: d, N: n, Contract: r})
        if !ok {
            return steps, true
        }
        if k == limit {
            return steps, false
        }
        m = Contract(m, r.Path)
    }
}

```

## Bir iz

Bu kısmın başındaki, derecesi $4$ olan tek redeksli $2_{o \to o}\,2_o$ terimini alın. `ExampleWeakNormalize` izi yazdırır: adımı, $(d, n)$ çiftini, sonra indirgenecek redeksi ve tipleri silinmiş terimi. Ardından normal biçime ulaşıldığını söyleyen `true` satırını yazdırır. Çıktısının geri kalanı sonraki başlıkta gösterilmiştir:

```text
0   (4,1)  contract degree 4 at ""  (λf.λx.f(fx))(λf.λx.f(fx))
1   (3,2)  contract degree 3 at "ba"  λx.(λf.λx.f(fx))((λf.λx.f(fx))x)
2   (3,1)  contract degree 3 at "b"  λx.(λf.λx.f(fx))(λx'.x(xx'))
3   (2,2)  contract degree 2 at "bba"  λx.λx'.(λx'.x(xx'))((λx'.x(xx'))x')
4   (2,1)  contract degree 2 at "bb"  λx.λx'.(λx'.x(xx'))(x(xx'))
5   (0,0)  normal  λx.λx'.x(x(x(xx')))
```

İlk adım derecesi $4$ olan redeksi indirger ve @lem:stlc-created lemmasının 3. durumuyla derecesi $3$ olan iki redeks oluşturur. $f(f x)$ gövdesinde $f$'nin fonksiyon yerinde iki bulunuşu vardır ve argüman bir soyutlamadır. 1. adımdaki terimde iki redeksin de fonksiyonu $2_o$'dur ve bu fonksiyonun tipi, derecesi $3$ olan $N$'dir. `ba` yolundaki redeks, `b` yolundakinin sağında başlar ve onun argümanının içindedir. Strateji önce onu indirger. Önce `b` yolundakini indirgemek, `ba` yolundakini iki kez kopyalardı. @fig:stlc-degrees içinde 1. adımın terimi bir ağaç olarak gösterilmiştir. Çiftler $(4,1)$, $(3,2)$, $(3,1)$, $(2,2)$, $(2,1)$, $(0,0)$ olarak her adımda azalır. Normal biçim $\lambda x.\lambda x'.x(x(x(x x')))$'tir, yani ilk bağlı değişkeni $x$ olan $4$ Church sayısıdır.

::: figure fig:stlc-degrees {fig=f7-stlc-degrees width=1.0}
İzin 1. adımındaki $\lambda x.2_o\,(2_o\,x)$ terimi, bir ağaç olarak. İki redeks, `b` ve `ba` yollarında, $3$ dereceleriyle işaretlenmiştir. Strateji, en büyük dereceli olup en sağdan başlayan redeksi, yani öbürünün argümanının içindeki `ba` redeksini indirger.
:::

`go run ./F7/stlc/cmd/stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(fx))'` komutu bu izi yazdırır. Ayrıştırıcı `N`'yi $N_o = (o\to o)\to o\to o$ olarak okur. Bu tip, $A = o\to o$ için aynı zamanda $A\to A$'dır. Bu yüzden ilk soyutlama $2_{o\to o}$'dur.

## Normalleşmenin uzunluğu

İspat adım sayısını sınırlar ve sınır büyüktür. Bir adım $(\lambda x.P) Q$'yü $P[x := Q]$ ile değiştirir. Bu, $x$'in en çok $|P|$ bulunuşunun her birine bir $Q$ kopyası koyar. Bu yüzden boyutu $s \ge 2$ olan bir terim, boyutu en çok $s^2$ olan bir terime dönüşür. Stratejinin bir turunda, yani derecenin $d$ kaldığı adımlarda, $n$ sayısı her adımda bir azalır. Boyutu $s$ olan bir terimle başlayan bir turun en çok $s$ adımı vardır ve en çok $s^{2^s} \le 2^{2^{2s}}$ boyutunda biter. Her redeksin derecesi en az $2$ olduğundan, derecesi $d$ olan bir terim en çok $d - 1$ tur ister. Yani adım sayısı en çok $d - 1$ boyutun toplamıdır ve her biri bir öncekinin çift üstelidir: yüksekliği $d$ ile artan bir üsteller kulesi.

Bazı terimlerde hiçbir strateji bundan çok daha iyi yapamaz. $2 \uparrow\uparrow k$ ile $k$ tane ikiden oluşan kuleyi yazalım: $2 \uparrow\uparrow 0 = 1$ ve $2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$. $T_k$ terimi, $k$ sayıyla yazılan $2\,2 \cdots 2$ terimidir. Uygulama soldan birleşir ve her sayı, bir sonrakinin uymasını sağlayan tipte alınır. Son sayı $2_o$'dur, diğer her biri $2_A$'dır ve burada $A \to A$ kendinden sonraki sayının tipidir. O zaman $T_k$'nin tipi $N$, boyutu $8k - 1$'dir. Bölüm 1'deki hesaba göre $\overline{m}\,\overline{n}$ terimi $\overline{n^m}$'ye indirgendiği için normal biçimi $2 \uparrow\uparrow k$'nin Church sayısıdır ve $2 \cdot (2 \uparrow\uparrow k) + 3$ düğümü vardır. Her adım boyutun en çok karesini aldığından, $t$ adım en çok $(8k)^{2^t}$ boyutuna ulaşır. Bu yüzden her strateji normal biçime ulaşmak için
$$ t \ge 2 \uparrow\uparrow (k - 2) - \log_2 \log_2 (8k) $$ {#eq:stlc-tower-lower}
adım ister. Paketin `Twos` fonksiyonu $T_k$'yi kurar.

`ExampleWeakNormalize`, @alg:stlc-normalize algoritmasının stratejisini ve normal sırayı $T_1$, $T_2$ ve $T_3$ üzerinde çalıştırır. Her biri için tipi, boyutu, derecesi, adımlarını, normal biçimin boyutunu ve onun hangi sayının Church sayısı olduğunu yazdırır:

```text
1 (o → o) → o → o 7 0 0 true 0 true 7 2
2 (o → o) → o → o 15 4 5 true 6 true 11 4
3 (o → o) → o → o 23 5 24 true 42 true 35 16
```

$k \ge 2$ için $T_k$'nin derecesi $k + 2$'dir. İspatın stratejisi $T_2$ ve $T_3$ üzerinde $5$ ve $24$ adım, normal sıra ise $6$ ve $42$ adım alır. $T_4$ teriminin normal biçimi $\overline{65\,536}$'dır ve $131\,075$ düğümü vardır. Program belleği içinde buna ulaşamaz. $T_5$'in normal biçimi, $19\,729$ ondalık basamaklı bir sayı olan $2^{65\,536}$'nın Church sayısıdır. @fig:stlc-tower büyümeyi çizer.

::: figure fig:stlc-tower {fig=f7-stlc-tower width=0.9}
$k = 1, \dots, 5$ için $k$ sayıdan oluşan $T_k = 2\,2 \cdots 2$ terimleri. Sütunlar, $T_k$'nin indirgendiği $2 \uparrow\uparrow k$ sayısının ondalık basamak sayısını logaritmik ölçekte gösterir: $1, 1, 2, 5, 19\,729$. Terim, bir $k$'den sonrakine $8$ düğüm büyür. Etiketler, programın hesapladığı yerlerde ispatın stratejisinin ve normal sıranın adımlarını verir.
:::

Demek ki normalleşme geçerlidir, ama bir hesabın maliyeti için bir ölçü değildir. $T_6$ teriminin $47$ düğümü vardır ve normal biçimi, yani $2 \uparrow\uparrow 6 = 2^{2^{65\,536}}$ sayısının Church sayısı, gözlenebilir evrendeki atom sayısından, yaklaşık $10^{80}$'den, daha çok düğüm içerir. @eq:stlc-tower-lower sınırı yalnızca normal biçimin boyutunu kullanır. Bu yüzden her strateji için geçerlidir ve @sec:stlc-tait içindeki güçlü normalleşme için de geçerlidir.

::: check chk:stlc-weak
1. $o \to o \to o$, $(o \to o) \to o$ ve $N_{o \to o}$ tiplerinin derecelerini hesaplayın.
2. Bağlamda $y : o$ varken $(\lambda x{:}o \to o.x\,y)(\lambda z{:}o.z)$ teriminde adım hangi redeksi oluşturur ve bu, @lem:stlc-created lemmasının hangi durumudur? Derecesi kaçtır?
3. @thm:stlc-weak-normalization ispatı, en büyük dereceli redekslerin en soldakini neden seçmez?
:::

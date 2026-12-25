---
title: Tipli terimlerin hesapladığı fonksiyonlar
source: content/F7-type-theory/02-simple-types/07-stlc-expressive.md
source_hash: "4c06b93a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tipsiz hesap, hesaplanabilir her fonksiyonu hesaplar. Bu kısımda tipli hesabın ne hesapladığını soruyoruz. Sayılar tek bir tipteki Church sayıları olarak kodlanır. Cevap küçük bir sınıftır: toplamlar, çarpımlar ve sıfır testi vardır, öncel fonksiyonu yoktur. Kısım, bu boşluğun nedeniyle biter: hiçbir tam hesabın kaçamadığı bir köşegen yöntemi. Sonra Gödel'in T sistemine geçilir. Bu sistem bir özyineleyici ekler.

## Bir tipteki sayılar

$n$ sayısının $A$ tipindeki Church sayısı, şu Church biçimindeki terimdir:
$$ \overline{n}_A = \lambda f{:}A \to A.\lambda x{:}A.f^n x, $$
Tipi $N_A = (A \to A) \to A \to A$ olan bu terimde $f^n x$, $f$'nin $x$'e $n$ kez uygulanmasıdır. Bu, Bölüm 1'in sonundaki Bağlantı kısmındaki gibidir. Terimin silmesi, tipsiz $\overline{n}$ sayısıdır. @sec:stlc-weak içindeki gibi $N$, $N_o$'dur ve o kısımdaki $2_A$ terimi $\overline{2}_A$'dır. Tip açık olduğunda $\overline{n}_o$ yerine $\overline{n}$ yazarız.

Bir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu şu koşulla $N$ tipinde tanımlanabilirdir: $N$ tipinde $k$ argümanı olan ve $\vdash F : N \to \cdots \to N \to N$ sağlayan öyle bir kapalı $F$ terimi vardır ki
$$ F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)} $$
eşitliği her $n_1, \dots, n_k \in \mathbb{N}$ için geçerlidir. @thm:stlc-strong-normalization ve Church-Rosser teoremi gereğince sol tarafın tek bir normal biçimi vardır ve bu, $N$ tipinde kapalı bir normal terimdir. Sonraki lemma bu terimleri listeler.

::: lemma lem:stlc-closed-normal (N tipinde kapalı normal terimler)
$N = (o \to o) \to o \to o$ tipindeki kapalı normal Church biçimindeki terimler, $n \ge 0$ için $\overline{n}$ sayıları ile $\lambda f{:}o \to o.f$ terimidir.
:::

::: proof
Soyutlama olmayan bir normal terim, başında bir $y$ değişkeni olan $y\,M_1 \cdots M_m$ uygulamasıdır, çünkü başta bir $\lambda$ olsaydı redeks oluşurdu. Kapalı bir terimin serbest değişkeni yoktur. Bu yüzden kapalı bir normal terim bir soyutlamadır ve @prop:stlc-generation gereğince $\lambda f{:}o \to o.P$ biçimindedir. Burada $f : o \to o \vdash P : o \to o$ ve $P$ normaldir. $P$ soyutlama değilse $P = y\,P_1 \cdots P_m$ ve bağlamdaki tek değişken $f$ olduğundan $y = f$'dir. $f$ ile $P$ aynı $o \to o$ tipinde olduğundan $m = 0$ ve $P = f$ olur. $P = \lambda x{:}o.Q$ ise $Q$, $f : o \to o, x : o$ bağlamında $o$ tipinde normal bir terimdir. $o$ bir ok tipi olmadığından $Q$ soyutlama değildir. Yani $Q = y\,Q_1 \cdots Q_m$. $y = x$ ise $x$'in tipi $o$ olduğundan $m = 0$'dır. $y = f$ ise $m = 1$ ve $Q = f\,Q_1$ olur. Burada $Q_1$, $Q$ ile aynı türdendir. $Q$'nun boyutu üzerinde tümevarımla, bir $n$ için $Q = f^n x$ bulunur ve $\lambda f{:}o \to o.\lambda x{:}o.f^n x = \overline{n}$'dir.
:::

::: lean lem:stlc-closed-normal
:::

$\lambda f{:}o \to o.f$ terimi, $\overline{1}$'in η-kısa biçimidir ve bir sayı değildir. Aşağıda rol oynar.

## Tanımlanabilen üç fonksiyon

Toplama, çarpma ve sıfır testi $N$ tipinde tanımlanabilirdir:
$$ \begin{aligned} \mathit{add} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.m\,f\,(n\,f\,x), \\ \mathit{mul} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.m\,(n\,f), \\ \mathit{zero} &= \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.x)\,(f\,x). \end{aligned} $$
Toplam, $f$'yi önce $n$ kez, sonra $m$ kez daha uygular. Çarpım, $n\,f$'yi $m$ kez uygular. Test, $\lambda y.x$ sabit fonksiyonunu $f x$'e $n$ kez uygular. $n = 0$ ise sonuç $f x$, yani $1$ sayısıdır. Aksi hâlde sonuç $x$, yani $0$ sayısıdır. `ExampleValue` tipleri kontrol eder ve değerleri $0, \dots, 3$ üzerinde hesaplar. Her ilk argüman için bir satır vardır. `Value`, silinmiş terimi tipsiz sayılara uygular, normal sırada normalleştirir ve sonucu bir sayı olarak okur.

```go file=examples/F7/stlc/expressive.go region=stlc-value
// Value applies the closed term m to the numerals of args, normalizes the
// result in normal order, and reads the normal form as a numeral. It gives
// false if there is no normal form within limit steps or the normal form is
// not a numeral.
func Value(m *ulc.Term, limit int, args ...int) (int, bool) {
    for _, a := range args {
        m = ulc.A(m, Church(a))
    }
    ts, ok := ulc.Reduce(ulc.NormalOrder, m, limit)
    if !ok {
        return 0, false
    }
    return ReadNumeral(ts[len(ts)-1])
}

```

```text
λm:N.λn:N.λf:o→o.λx:o.m f (n f x) true <nil>
0 1 2 3
1 2 3 4
2 3 4 5
3 4 5 6
λm:N.λn:N.λf:o→o.m (n f) true <nil>
0 0 0 0
0 1 2 3
0 2 4 6
0 3 6 9
λn:N.λf:o→o.λx:o.n (λy:o.x) (f x) true <nil>
1 0 0 0
```

`true` sözcüğü, `Check`'in terime $N \to N \to N$ ya da $N \to N$ tipini verdiğini söyler. @fig:stlc-numerals içindeki resim üç tabloyu gösterir.

::: figure fig:stlc-numerals {fig=f7-stlc-numerals width=1.0}
$\mathit{add}$, $\mathit{mul}$ ve $\mathit{zero}$ terimlerinin $N = (o \to o) \to o \to o$ tipindeki $0$'dan $3$'e kadar olan sayılar üzerindeki değerleri, paketin hesapladığı gibi. Solda $m + n$, ortada $m \cdot n$, sağda test: $0$'da $1$, başka yerlerde $0$. Her tablonun altında onu hesaplayan terim var, bağlı değişkenlerinin tipleri yazılmamış.
:::

Üs alma eksiktir. Bölüm 1'de $\overline{n}\,\overline{m}$ terimi $\overline{m^n}$'ye indirgenir ve @sec:stlc-weak içinde $2_{o \to o}\,2_o$ terimi $N$ tipindedir. Ama orada iki sayının tipleri farklıdır: $N_{o \to o}$ ve $N_o$. $N \to N \to N$ tipinde hiçbir terim $m^n$'yi hesaplamaz. Schwichtenberg teoremi neyin tanımlanabildiğini tam olarak söyler.

## Genişletilmiş polinomlar

Genişletilmiş polinomlar, her $k$ için $\mathbb{N}^k \to \mathbb{N}$ fonksiyonlarıdır ve şu kurallarla kurulur.

1. $0$ ve $1$ sabit fonksiyonları ile $(n_1, \dots, n_k) \mapsto n_i$ izdüşümleri genişletilmiş polinomlardır.
2. $f$ ve $g$, $k$ argümanlı genişletilmiş polinomlarsa $f + g$ ve $f \cdot g$ de öyledir.
3. $f$, $g$ ve $h$, $k$ argümanlı genişletilmiş polinomlarsa $\operatorname{ifzero}(f, g, h)$ fonksiyonu da öyledir. Bu fonksiyonun $\vec{n}$'deki değeri, $f(\vec{n}) = 0$ ise $g(\vec{n})$, değilse $h(\vec{n})$'dir.

3\. kural olmadan bunlar doğal katsayılı polinomlardır. Kuralla birlikte bir fonksiyon, sıfır testleriyle ayrılan sonlu sayıda bölgenin her birinde farklı bir polinom alabilir. Örneğin $\operatorname{ifzero}(n_1, n_2, n_1 \cdot n_2)$, $n_1 = 0$ ise $n_2$, değilse $n_1 n_2$'dir.

::: theorem thm:stlc-schwichtenberg (Schwichtenberg) {lean="none: the proof needs the normal forms of all closed terms from numerals to numerals and the extended polynomials, which is long"}
Bir $\mathbb{N}^k \to \mathbb{N}$ fonksiyonu ancak ve ancak genişletilmiş bir polinom ise basit tipli λ-hesabında $N$ tipinde tanımlanabilirdir.
:::

Teoremi ispatsız veriyoruz [@schwichtenberg1975]. Bir yön @exr:stlc-extended alıştırmasıdır: yukarıdaki üç terim, sabitler ve izdüşümlerle birlikte her genişletilmiş polinomu verir. Öbür yön, $N \to \cdots \to N \to N$ tipinde kapalı bir normal terim alır ve fonksiyonu terimin biçiminden okur. Bu, @lem:stlc-closed-normal içindeki türden normal terim çözümlemesiyle yapılır. Bir sonuç yalnızca teoremin ifadesini gerektirir.

::: proposition prop:stlc-no-predecessor (Öncel fonksiyonu yoktur) {lean="none: the proof needs the theorem of Schwichtenberg, which is not yet in Lean"}
$\operatorname{pred}(0) = 0$ ve $\operatorname{pred}(n + 1) = n$ ile verilen öncel fonksiyonu $N$ tipinde tanımlanamaz. $n \mapsto 2^n$ de tanımlanamaz.
:::

::: proof
Önce, tek argümanlı her genişletilmiş $f$ polinomunun, tüm $n \ge 1$ için doğal katsayılı bir $p$ polinomu ile uyuştuğunu gösterelim. Bu, kurallar üzerinde tümevarımla ispatlanır. Sabitler ve birim fonksiyon polinomdur, polinomların toplamları ve çarpımları da polinomdur. $\operatorname{ifzero}(f, g, h)$ için $f$, $g$ ve $h$'nin $n \ge 1$'de sırasıyla $p$, $q$ ve $r$ polinomlarıyla uyuştuğunu varsayın. $p$ sıfır polinomu ise tüm $n \ge 1$ için $f(n) = 0$ olur ve $\operatorname{ifzero}(f, g, h)$ orada $q$ ile uyuşur. Değilse $p$'nin bir $n^i$ kuvvetinde $c \ge 1$ katsayısı vardır ve tüm katsayıları doğal sayıdır. Bu yüzden $n \ge 1$ için $p(n) \ge c\,n^i \ge 1$ olur ve $\operatorname{ifzero}(f, g, h)$ orada $r$ ile uyuşur.

Öncel fonksiyonu tanımlanabilir olsaydı, @thm:stlc-schwichtenberg gereğince $p(n) = n - 1$ eşitliğini tüm $n \ge 1$ için sağlayan doğal katsayılı bir $p$ polinomu bulunurdu. $p(n) - n + 1$ polinomunun sonsuz çok kökü olurdu, dolayısıyla sıfır olurdu. O zaman $p(n) = n - 1$ polinomunun sabit katsayısı $-1$ olurdu ve bu bir doğal sayı değildir. $2^n$ için, tüm $n \ge 1$ değerlerinde $p(n) = 2^n$ olan $e$ dereceli bir $p$ polinomu olamaz, çünkü $2^n / n^e$ sınırsızdır.
:::

Church'ün öğrencisi Kleene, 1930'ların başında sayı çiftleriyle öncel fonksiyonunu tipsiz hesapta buldu. Tipli hesap aynı hileyi ancak sayının tipini değiştirerek yapabilir: girdi, çıktıdan daha büyük bir tipte olmalıdır. Tek bir tipte bu başarısız olur.

## Yorumlayıcı yoktur

Tam bir hesap kendisi için bir yorumlayıcı içeremez. İspat, Cantor'un [[diagonal-argument|köşegen yöntemi]]dir ve $N \to N$ tipindeki kapalı terimlere uygulanır.

::: proposition prop:stlc-no-interpreter (Yorumlayıcı yoktur)
$M \mapsto \ulcorner M \urcorner$, $N \to N$ tipindeki kapalı Church biçimindeki terimlerden $\mathbb{N}$'ye giden herhangi bir birebir dönüşüm olsun. $N \to N$ tipindeki her kapalı $M$ terimi ve her $n \in \mathbb{N}$ için
$$ E\,\overline{\ulcorner M \urcorner}\,\overline{n} =_\beta M\,\overline{n} $$
eşitliğini bunların hepsi için birden sağlayan, $N \to N \to N$ tipinde kapalı bir $E$ terimi yoktur.
:::

::: proof
$E$ böyle bir terim olsun. $\mathit{succ} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.f(n\,f\,x)$ ardıl fonksiyonu olsun ve $D = \lambda n{:}N.\mathit{succ}\,(E\,n\,n)$ olsun. O zaman $D$ kapalıdır ve $\vdash D : N \to N$. $d = \ulcorner D \urcorner$ olsun. Varsayım şunu verir:
$$ E\,\overline{d}\,\overline{d} =_\beta D\,\overline{d} =_\beta \mathit{succ}\,(E\,\overline{d}\,\overline{d}). $$
$E\,\overline{d}\,\overline{d}$ terimi $N$ tipindedir. Bu yüzden @thm:stlc-strong-normalization ve @thm:stlc-subject-reduction gereğince kapalı ve $N$ tipinde bir $P$ normal biçimi vardır. @lem:stlc-closed-normal gereğince $P$, bir $k$ için $\overline{k}$ ya da $\lambda f{:}o \to o.f$'dir. İlk durumda $\mathit{succ}\,\overline{k}$ terimi $\overline{k + 1}$'e indirgenir. İkinci durumda $\mathit{succ}\,(\lambda f{:}o \to o.f)$ terimi $\lambda f{:}o \to o.\lambda x{:}o.f(f x) = \overline{2}$'ye indirgenir. Her iki durumda da $P$, farklı bir normal terime β-çevrilebilirdir: $\overline{k + 1}$ ya da $\overline{2}$. Bu, normal biçimlerin tekliğiyle çelişir. Teklik, Church-Rosser teoreminden çıkar (@prop:ulc-unique-normal-form).
:::

::: lean prop:stlc-no-interpreter
:::

Tipsiz hesapta, hesaplanabilir bir kodlama için böyle bir $E$ terimi vardır, çünkü bu hesap hesaplanabilir her fonksiyonu hesaplar. Argüman orada geçersizdir. $E\,\overline{d}\,\overline{d}$'nin normal biçimi olmayabilir ve $X =_\beta \mathit{succ}\,X$ denkleminin çözümü $X = Y\,\mathit{succ}$'tır, bunun normal biçimi yoktur. Yani her terimin normalleştiği bir hesap kendisini yorumlayamaz. Kendisini yorumlayan bir hesabın da normalleşmeyen terimleri vardır. Lean bu anlamda tamdır, çünkü `partial` ve `unsafe` olanlar dışında, kontrol edilen tanımlar sonlanmak zorundadır. Çekirdeği ise Lean'in dışında yazılmıştır.

## T sistemine geçiş

Genişletilmiş polinomlarla hesaplanabilir fonksiyonlar arasındaki boşluk, kısmen, doğal sayıları bir özyineleyiciyle birlikte temel tip olarak eklemekle doldurulur. Bu, F4'teki gibidir ([[recursor|özyineleyici]]). Gödel'in T sisteminin $\mathbb{N}$ temel tipi vardır ve $0 : \mathbb{N}$ ile $S : \mathbb{N} \to \mathbb{N}$ sabitlerini içerir. Her $A$ tipi için $R_A : A \to (\mathbb{N} \to A \to A) \to \mathbb{N} \to A$ sabiti vardır ve iki adımı şunlardır:
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
Öncel fonksiyonu, $R_{\mathbb{N}}\,0\,(\lambda n.\lambda r.n)$ terimidir. Her ilkel özyinelemeli fonksiyon tanımlanabilirdir. $R_{\mathbb{N} \to \mathbb{N}}$ ile Ackermann fonksiyonu da tanımlanabilir ve bu fonksiyon bunların hepsinden hızlı büyür. Tait'in yöntemi yine güçlü normalleşmeyi ispatlar (@exr:stlc-tait1967). Yukarıdaki köşegen yöntemi gereğince T sisteminin hesaplanabilir her fonksiyonu tanımladığı yine doğru değildir. Lean'in `Nat.rec` terimi, bağımlı tipli $R_A$ özyineleyicisidir ve Bölüm 8 onu tümevarımsal tipin bildiriminden türetir.

::: check chk:stlc-expressive
1. $\mathit{zero}\,\overline{0}$ ve $\mathit{zero}\,\overline{2}$ terimlerini normal biçime indirgeyin.
2. $\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$ terimi hangi fonksiyonu tanımlar? Bu fonksiyon genişletilmiş bir polinom mudur?
3. $\lambda f{:}o \to o.f$ terimi neden bir sayı değildir ve hangi sayıyla η-eşittir?
:::

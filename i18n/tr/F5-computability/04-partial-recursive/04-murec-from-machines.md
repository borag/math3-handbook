---
title: "Makineler özyinelemelidir"
source: content/F5-computability/04-partial-recursive/04-murec-from-machines.md
source_hash: "ceee207f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:murec-recursive-computable teoreminin karşıtı, bir yazmaç programının çalışmasını özyinelemeli fonksiyonlarla anlatmanın bir yolunu ister. Yol F2'dekiyle aynıdır; orada Gödel formüllere ve ispatlara numara vermişti: her konfigürasyona bir sayı, her çalışmaya bir sayı verin. O zaman “$s$, $P_e$ programının $x$ girdisi üzerindeki duran bir çalışmasının numarasıdır” ifadesi $e$, $x$ ve $s$ için ilkel özyinelemeli bir yüklemdir. Çalışmanın değeri $s$'nin ilkel özyinelemeli bir fonksiyonudur. $s$ üzerinde tek bir arama çalışmayı bulur.

## Sayılar olarak konfigürasyonlar

$e$, bir $P_e$ programının numarası (@prop:rgm-numbering) ve $k \ge 1$ girdi sayısı olsun. $m(e, k)$, $k$ ile $P_e$'nin adını andığı en büyük yazmaç numarasından büyük olanı göstersin. @def:rgm-configuration içindeki bir $(\ell; r_0, \dots, r_m)$ konfigürasyonu, $m = m(e, k)$ için, Bölüm 1'deki dizilerin
$$ \ulcorner (\ell; r_0, \dots, r_m) \urcorner = \operatorname{code}(\ell, r_0, r_1, \dots, r_m) $$ {#eq:murec-config-code}
kodunu alır. Yani $\ell$ kodun 1. elemanıdır ve $r_j$ kodun $j + 2$. elemanıdır. @fig:murec-coding bir kodu hesaplıyor.

::: figure fig:murec-coding {fig=f5-murec-coding width=1.0}
Bölüm 1'deki Add programının $1, 0$ girdisi üzerindeki ilk konfigürasyonu $(1; 0, 1, 0, 0)$ ve kodu. Kod sağdan kurulur: $\operatorname{code}(0) = 1$, $\operatorname{code}(0, 0) = 1 + \pi(0, 1) = 3$, $\operatorname{code}(1, 0, 0) = 1 + \pi(1, 3) = 14$, $\operatorname{code}(0, 1, 0, 0) = 1 + \pi(0, 14) = 120$ ve $\operatorname{code}(1, 0, 1, 0, 0) = 1 + \pi(1, 120) = 7\,502$.
:::

Bir adım bir ya da iki elemanı değiştirir: sonraki komutun numarası $\ell$'yi ve belki bir yazmacı. Kodlanmış bir dizinin bir elemanını değiştirmek ilkel özyinelemelidir. $\operatorname{set}(z, i, a)$, $1 \le i \le \operatorname{lh}(z)$ için, $z$ dizisinin $i$. elemanı $a$ ile değiştirilmiş hâlinin kodu olsun.

::: lemma lem:murec-set (Bir elemanı değiştirmek) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
$\operatorname{set}$ fonksiyonu ilkel özyinelemelidir.
:::

::: proof
$\operatorname{code}(a_1, \dots, a_n) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_n))$ kodu, $\pi$ her argümanında artan olduğundan, $n$ üzerinden tümevarımla her elemanında artandır. $\pi(a, w) \ge a$ olduğundan $z$'nin her elemanı en çok $z$'dir. Böylece $\operatorname{set}(z, i, a)$'nın her elemanı en çok $v = \max(z, a)$'dır ve $\operatorname{set}(z, i, a)$, $v$'nin $n = \operatorname{lh}(z)$ kopyasının $\operatorname{rep}(v, n)$ kodundan büyük olamaz. $\operatorname{rep}$ fonksiyonu $\operatorname{rep}(v, 0) = 0$, $\operatorname{rep}(v, n + 1) = \operatorname{cons}(v, \operatorname{rep}(v, n))$ ilkel özyinelemesidir. O zaman şu olur:
$$ \begin{aligned} \operatorname{set}(z, i, a) &= \mu w \le \operatorname{rep}(v, n) \, [\, \operatorname{lh}(w) = n \wedge \operatorname{entry}(w, i) = a \\ &\wedge \forall j \le n \, (j \ne i \rightarrow \operatorname{entry}(w, j) = \operatorname{entry}(z, j)) \,], \end{aligned} $$
bu, ilkel özyinelemeli bir yüklemin sınırlı minimizasyonudur (@thm:prec-closure, @prop:prec-coding). Arama kodu bulur, çünkü bu elemanlara sahip tek bir dizi vardır ve kodu sınırın altındadır.
:::

::: theorem thm:murec-step-primitive (Bir adım ilkel özyinelemelidir) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
Her $k \ge 1$ için ilkel özyinelemeli $\operatorname{init}_k(e, x)$ ve $\operatorname{step}(e, c)$ fonksiyonları ile ilkel özyinelemeli bir $\operatorname{Halt}(e, c)$ yüklemi vardır ve bunlar her $P_e$ programı ve her $x \in \mathbb{N}^k$ girdisi için şunları sağlar:

1. $\operatorname{init}_k(e, x)$, $P_e$'nin $x$ üzerindeki çalışmasının ilk konfigürasyonu $(1; 0, x_1, \dots, x_k, 0, \dots, 0)$'ın kodudur;
2. $c$ bir konfigürasyonun kodu ise, $\operatorname{Halt}(e, c)$ ancak ve ancak bu konfigürasyon bir durma konfigürasyonuysa sağlanır, aksi hâlde $\operatorname{step}(e, c)$ sonraki konfigürasyonun kodudur.
:::

::: proof
Komutlar @prop:rgm-numbering içindeki gibi numaralanır: $\mathrm{halt}$ komutu $0$, $\mathrm{inc}(r)$ komutu $2r + 1$ ve $\mathrm{dec}(r, j)$ komutu $2\pi(r, j) + 2$'dir; $e$ ise komut numaralarının listesinin kodudur. Böylece $\ell$. komutun numarası $a = \operatorname{entry}(e, \ell)$'dir, yazmacı, $a$ tek sayı ise $\operatorname{reg}(a) = \operatorname{quot}(a \mathbin{\dot -} 1, 2)$, $a \ge 2$ çift sayı ise $\pi_1(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$'dir ve $\operatorname{reg}(0) = 0$'dır; bir $\mathrm{dec}$ komutunun hedefi $\pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$'dir. Bunlar ilkel özyinelemeli fonksiyonlardan durumlarla verilen tanımlardır.

1. $P_e$'nin adını andığı en büyük yazmaç, $1 \le i \le \operatorname{lh}(e)$ üzerinden $\operatorname{reg}(\operatorname{entry}(e, i))$ değerlerinin sınırlı maksimumudur ve bu, sınır üzerinde bir ilkel özyinelemedir. Yani $m(e, k)$ ilkel özyinelemelidir ve
$$ \operatorname{init}_k(e, x) = \operatorname{cons}(1, \operatorname{cons}(0, \operatorname{cons}(x_1, \dots \operatorname{cons}(x_k, \operatorname{rep}(0, m(e, k) \mathbin{\dot -} k)) \dots))) $$
olur; $\operatorname{rep}$, @lem:murec-set ispatındaki fonksiyondur.
2. $\ell = \operatorname{entry}(c, 1)$ ve $a = \operatorname{entry}(e, \ell)$ olsun. $\ell = 0$ ya da $\ell > \operatorname{lh}(e)$ ya da $a = 0$ olduğunda konfigürasyon durma konfigürasyonudur; bu $\operatorname{Halt}(e, c)$'dir. $r = \operatorname{reg}(a)$ ve $v = \operatorname{entry}(c, r + 2)$ olsun; $v$, $R_r$'nin içeriğidir. $\operatorname{step}(e, c)$'yi durumlara ayırarak tanımlayın:
   - $\operatorname{Halt}(e, c)$ ise: $c$;
   - $a$ tek sayı ise: $\operatorname{set}(\operatorname{set}(c, r + 2, v + 1), 1, \ell + 1)$;
   - $a$ çift sayı ve $v > 0$ ise: $\operatorname{set}(\operatorname{set}(c, r + 2, v \mathbin{\dot -} 1), 1, \ell + 1)$;
   - $a$ çift sayı ve $v = 0$ ise: $\operatorname{set}(c, 1, \pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2)))$.

   Bunlar @def:rgm-program içindeki üç durumdur. $r$ yazmacının adı $P_e$ içinde geçer, bu yüzden $r \le m(e, k)$ ve $r + 2 \le \operatorname{lh}(c)$ olur. Bu fonksiyonlar ilkel özyinelemeli fonksiyonların bileşkeleri ve durumlarla tanımlardır, dolayısıyla @thm:prec-closure ve @lem:murec-set gereğince ilkel özyinelemelidir.
:::

## Kleene yüklemi

$c_0, c_1, \dots, c_t$ biçiminde durmayla biten bir çalışma, konfigürasyonların sonlu bir dizisidir, bu yüzden onun da bir kodu vardır: konfigürasyonlarının kodlarından oluşan dizinin kodu.

::: definition def:murec-t-predicate (Kleene T yüklemi) {lean="none: the definition uses the coding of runs of register machines, which this library has not stated yet"}
$k \ge 1$, $e, s \in \mathbb{N}$ ve $x \in \mathbb{N}^k$ için **Kleene T yüklemi** (Kleene's T predicate) $T_k(e, x, s)$, şu eşitlik geçerli olduğunda sağlanır:
$$ s = \operatorname{code}(\ulcorner c_0 \urcorner, \ulcorner c_1 \urcorner, \dots, \ulcorner c_t \urcorner), $$
burada $c_0, c_1, \dots, c_t$, $P_e$'nin $x$ üzerindeki çalışmasıdır ve $c_t$ onun ilk durma konfigürasyonudur. *Çıktı fonksiyonu* $U(s) = \operatorname{entry}(\operatorname{entry}(s, \operatorname{lh}(s)), 2)$'dir; bu, $s$ içinde kodlanmış son konfigürasyondaki $R_0$'ın içeriğidir.
:::

Yani $T_k(e, x, s)$ “$s$, $P_e$'nin $x$ üzerindeki hesaplamasıdır ve durur” der. Her $e$ ve $x$ için en çok bir böyle $s$ vardır, çünkü bir çalışma program ve girdi tarafından belirlenir. Ancak ve ancak çalışma durursa böyle bir $s$ vardır. $T_1$ için $T$ yazarız.

::: algorithm alg:murec-t-predicate (Bir hesaplamayı kontrol edin)
Girdi: $e$, $x \in \mathbb{N}^k$ ve $s$. Çıktı: $T_k(e, x, s)$ sağlanıyor mu.

1. $s$'yi $z_1, \dots, z_n$ olarak çözün; $n = 0$ ise yanlış döndürün
2. $z_1 \ne \operatorname{init}_k(e, x)$ ise yanlış döndürün
3. $i = 1, \dots, n$ için: $\operatorname{Halt}(e, z_i)$ ise $i = n$ olup olmadığını döndürün; $i < n$ ve $z_{i + 1} \ne \operatorname{step}(e, z_i)$ ise yanlış döndürün
4. yanlış döndürün
:::

Paketin `T` fonksiyonu bunu büyük tam sayılar üzerinde yapar; bir adımı hesaplamak için konfigürasyonları çözer:

```go file=examples/F5/mu/kleene.go region=kleene
// History returns the code s of the computation of the program P_e on x:
// the code of the sequence of the codes of c_0, c_1, ..., c_t, where c_t is
// the first halting configuration. It returns false when the run does not
// halt within limit steps.
func History(e *big.Int, limit int, x ...int) (*big.Int, bool) {
    p := ProgramOf(e)
    tr := regm.Trace(p, limit, x...)
    if !p.Halted(tr[len(tr)-1]) {
        return nil, false
    }
    codes := make([]*big.Int, len(tr))
    for i, c := range tr {
        codes[i] = ConfigCode(c)
    }
    return SeqCode(codes...), true
}

// T is Kleene's predicate: s is the code of a halting computation of P_e
// on the input x. It checks the first configuration, each step, and that
// the last configuration halts and is the only one that does.
func T(e *big.Int, x []int, s *big.Int) bool {
    p := ProgramOf(e)
    cs := SeqDecode(s)
    if len(cs) == 0 {
        return false
    }
    want := ConfigCode(regm.Start(p, x...))
    for i, z := range cs {
        if z.Cmp(want) != 0 {
            return false
        }
        c, _ := ConfigOf(z)
        if p.Halted(c) {
            return i == len(cs)-1
        }
        p.Step(&c)
        want = ConfigCode(c)
    }
    return false
}

// U is the output of a computation: R0 in its last configuration.
func U(s *big.Int) int {
    cs := SeqDecode(s)
    c, _ := ConfigOf(cs[len(cs)-1])
    return c.Reg(0)
}
```

@fig:murec-t-predicate, Add'in $1, 0$ üzerindeki çalışmasını ve kodunu gösteriyor. Konfigürasyonların kodları dört basamaklıdır, çalışmanın $s$ kodu ise $210$ basamaklıdır. Her eşleme bir sayının büyüklüğünün kabaca karesini alır, bu yüzden $t$ adımlık bir çalışmanın kodunun basamak sayısı, tek bir konfigürasyonun kodununkinin yaklaşık $2^t$ katıdır. `TestKleene` testi, $x + y \le 2$ olan Add çalışmaları üzerinde $T$'yi kontrol eder; bu çalışmalar en çok dokuz konfigürasyondan oluşur. Test ayrıca $T$'nin $s \pm 1$, $s \pm 2$ ve $s \pm 3$ için sağlanmadığını kontrol eder.

::: figure fig:murec-t-predicate {fig=f5-murec-t-predicate width=1.0}
Add'in $1, 0$ girdisi üzerindeki çalışması: $(1; 0, 1, 0, 0)$ konfigürasyonundan durma konfigürasyonu $(7; 1, 0, 0, 0)$'a kadar altı konfigürasyon; kodları $7\,502$, $2\,413$, $3\,318$, $3\,159$, $3\,399$ ve $3\,648$'dir. Çalışmanın $s$ kodu bu altı sayının kodudur ve $210$ basamaklı bir sayıdır. $T_2(e, (1, 0), s)$ ilk kodu $\operatorname{init}_2$ ile, her oku $\operatorname{step}$ ile kontrol eder ve yalnızca son konfigürasyonun durduğunu kontrol eder. $U(s) = 1$, son koddaki $R_0$'ı okur.
:::

::: theorem thm:murec-normal-form (Kleene normal biçimi) {lean="none: the proof needs Kleene's T predicate, which this library has not stated yet"}
Her $k \ge 1$ için $T_k$ yüklemi ve $U$ fonksiyonu ilkel özyinelemelidir ve her $e$ ve her $x \in \mathbb{N}^k$ için şu geçerlidir:
$$ \varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,]). $$ {#eq:murec-normal-form}
Özellikle her hesaplanabilir fonksiyon kısmi özyinelemelidir.
:::

::: proof
$T_k(e, x, s)$ şuna denktir:
$$ \begin{aligned} &\operatorname{lh}(s) \ge 1 \wedge \operatorname{entry}(s, 1) = \operatorname{init}_k(e, x) \wedge \operatorname{Halt}(e, \operatorname{entry}(s, \operatorname{lh}(s))) \\ &\wedge \forall i < \operatorname{lh}(s) \, \bigl( i \ge 1 \rightarrow \neg \operatorname{Halt}(e, \operatorname{entry}(s, i)) \wedge \operatorname{entry}(s, i + 1) = \operatorname{step}(e, \operatorname{entry}(s, i)) \bigr). \end{aligned} $$
Gerçekten de bu koşullar, @thm:murec-step-primitive ile $i$ üzerinden tümevarımla, $s$'nin elemanlarının ilk durma konfigürasyonuna kadar $c_0, c_1, \dots$ konfigürasyonlarının kodları olduğunu söyler. Niceleyici $\operatorname{lh}(s)$ ile sınırlıdır, bu yüzden @thm:prec-closure ve @prop:prec-coding gereğince $T_k$ ilkel özyinelemelidir ve $U$, $\operatorname{entry}$ ile $\operatorname{lh}$'nin bileşkesidir.

Aramanın içindeki fonksiyon $\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$ tamdır. $P_e$'nin $x$ üzerindeki çalışması durursa, $T_k(e, x, s)$'yi sağlayan tek bir $s$ vardır, arama onu bulur ve $U(s)$, çalışmanın sonunda $R_0$'ın içeriğidir; bu da $\varphi^{(k)}_e(x)$'tir. Çalışma durmazsa hiçbir $s$, $T_k$'yı sağlamaz, arama hiç durmaz ve @eq:murec-normal-form eşitliğinin iki tarafı da tanımsızdır.

Hesaplanabilir bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ fonksiyonu bir $e$ için $\varphi^{(k)}_e$'dir. Bu $e$'yi sabitleyin. O zaman @eq:murec-normal-form eşitliğinin sağ tarafı, ilkel özyinelemeli fonksiyonların bir minimizasyonla bileşkesidir, dolayısıyla $f$ kısmi özyinelemelidir.
:::

@eq:murec-normal-form eşitliğinin sağ tarafı, $\varphi^{(k)}_e$'nin **Kleene normal biçimi**dir (Kleene normal form). Arama, ilkel özyinelemeli fonksiyonlarla kısmi özyinelemeli fonksiyonlar arasındaki bütün farktır. @fig:murec-normal-form şekli çiziyor. Arama, hesaplamak için umutsuz bir yoldur: Add'in $1, 0$ üzerindeki çalışmasını bulmak için $210$ basamaklı bir sayının altındaki her sayıyı denemesi gerekirdi. Teorem neyin tanımlanabileceğiyle ilgilidir, hızla ilgili değildir.

::: figure fig:murec-normal-form {fig=f5-murec-normal-form width=1.0}
Bir boru hattı olarak $U(\mu s \, [\, T_k(e, x, s) \,])$ normal biçimi. Arama, sabit $e$ ve $x$ ile $s = 0, 1, 2, \dots$ değerlerini ilkel özyinelemeli $T_k$ testine verir. Testi geçen ilk $s$'de durur ve onu değeri okuyan ilkel özyinelemeli $U$'ya iletir. $T_k$ çevresindeki döngü dışında her şey ilkel özyinelemelidir.
:::

::: proposition prop:murec-one-mu (Tek arama yeter)
Her kısmi özyinelemeli $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ fonksiyonu tek bir $\operatorname{Mu}$ içeren bir terimle gösterilir: $f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$ olacak biçimde ilkel özyinelemeli $g$ ve $u$ vardır. $f$ tam ise arama her $x$ için durur.
:::

::: proof
@thm:murec-recursive-computable gereğince bir $e$ için $f = \varphi^{(k)}_e$'dir. @thm:murec-normal-form gereğince $f(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$'dir. $g(x, s) = \overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$ ve $u = U$ alın; ikisi de ilkel özyinelemelidir ve onların terimleri $\operatorname{Mu}$ içermez. $f$ tam ise çalışma her $x$ için durur ve arama durur.
:::

::: lean prop:murec-one-mu
:::

Bir terim, birbirinin içine ve özyinelemelerin içine yerleştirilmiş birçok arama kullanabilir. @prop:murec-one-mu, terimi bir programa derleyip çalışmayı arama bedeliyle, bu aramaların hepsinin dışarıdaki tek bir aramayla değiştirilebileceğini söyler.

Evrensel fonksiyon bir başka sonuçtur. $(e, x) \mapsto \varphi^{(k)}_e(x)$ fonksiyonu, $e$ artık bir değişken olmak üzere $U(\mu s \, [\, T_k(e, x, s) \,])$'dir ve bu, $k + 1$ argümanlı kısmi özyinelemeli bir fonksiyondur. Dolayısıyla bir program tarafından hesaplanır. Bölüm 6 bu programı evrensel program olarak yazar.

::: check chk:murec-from-machines
1. $(2; 0, 0, 0, 0)$ konfigürasyonunun kodunu hesaplayın ve @fig:murec-t-predicate ile kontrol edin.
2. @fig:murec-t-predicate içindeki üçüncü konfigürasyondan dördüncüye geçen adım Add'in hangi komutunu yürütür ve bu, @thm:murec-step-primitive ispatındaki hangi durumdur?
3. @eq:murec-normal-form içindeki arama neden hiçbir zaman tanımsız bir değerle karşılaşmaz?
:::

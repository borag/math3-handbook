---
title: "Girard paradoksu"
source: content/F7-type-theory/10-universes/05-univ-girard-paradox.md
source_hash: "35614b72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım F4'te verilen sözü tutuyor: tüm tiplerin tipini içeren bir tip teorisi tutarsızdır (@prop:typ-no-type-in-type). Hurkens'in kısa terimini veriyoruz, onu elle ve programla kontrol ediyoruz ve terimin hiçbir zaman normal biçime ulaşmadığını gösteriyoruz.

## Sistemler

λ* saf tip sisteminin tek bir $*$ sırası, $* : *$ aksiyomu ve $(*, *)$ kuralı vardır (@def:dept-pts). Bu sistem, Martin-Löf'ün 1971 tarihli teorisinin diğer tipleri çıkarılmış hâlidir. **Girard paradoksu** (Girard's paradox), λ* sisteminin tutarsız olduğu gerçeğine ya da bunu ispatlayan terime denir. Hurkens daha zayıf bir sistemde çalıştı: λU⁻. Bu sistemin sıraları $*$, $\square$ ve $\triangle$; aksiyomları $* : \square$ ve $\square : \triangle$; kuralları da $(*, *)$, $(\square, *)$, $(\square, \square)$ ve $(\triangle, \square)$ kurallarıdır [@hurkens1995]. λU⁻'de hiçbir sıra kendisinin bir terimi değildir. $(\triangle, \square)$ kuralı yapılar hesabında bulunmayan kuraldır: bütün türler üzerinde niceleme yapan bir tür oluşturur.

$\bot = \Pi q{:}*.\,q$ ve $\neg A = A \to \bot$ yazın. Bir $X$ türü için $\mathcal{P}X$, $X \to *$ anlamına gelsin, yani $X$ üzerindeki yüklemler. Hurkens'in terimi şu tanımlardan kurulur:
$$ U = \Pi X{:}\square.\,((\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X), \qquad \sigma = \lambda s{:}U.\,s\,U\,\tau, $$
$$ \tau = \lambda t{:}\mathcal{P}\mathcal{P}U.\,\lambda X{:}\square.\,\lambda f{:}\mathcal{P}\mathcal{P}X \to X.\,\lambda p{:}\mathcal{P}X.\,t\,(\lambda x{:}U.\,p\,(f\,(x\,X\,f))), $$
$$ \Delta = \lambda y{:}U.\,\neg\,\Pi p{:}\mathcal{P}U.\,(\sigma\,y\,p \to p\,(\tau\,(\sigma\,y))), \qquad \Omega = \tau\,(\lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)). $$ {#eq:univ-hurkens-defs}
Burada $(\triangle, \square)$ kuralı gereğince $U : \square$ olur; ayrıca $\tau : \mathcal{P}\mathcal{P}U \to U$, $\sigma : U \to \mathcal{P}\mathcal{P}U$, $\Delta : \mathcal{P}U$ ve $\Omega : U$ olur. λ*'de aynı terimler, $\square$ yerine $*$ konarak tiplenir.

## Terimleri okumak

$U$'nun bir elemanını bir nokta, $p : \mathcal{P}U$ yüklemini bir nokta sınıfı, $\sigma\,x$'i de bir sınıflar sınıfı olarak okuyun. $y$, $\sigma\,x$'in her sınıfında bulunuyorsa $y$'ye $x$'in öncülü deyin. Her $x$ için $\sigma\,x\,p$, $p\,x$'i gerektiriyorsa $p$ sınıfına tümevarımsal deyin. $\Omega$ noktası, $\tau$'nun tümevarımsal sınıfların sınıfındaki değeridir. $\Delta$ ise, $\tau\,(\sigma\,y)$ noktası $y$'nin öncülü olmayan $y$ noktalarını tutar.

$\sigma$ dönüşümü, $U$'dan $\mathcal{P}\mathcal{P}U$ üzerine neredeyse bir retraksiyondur ve $\tau$ onun kesitidir. Bir β-adımı $\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$ verir, üç adım daha $\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$ verir ve $x\,U\,\tau$, $\sigma\,x$'in indirgenmişidir. Böylece $t : \mathcal{P}\mathcal{P}U$ ve $p : \mathcal{P}U$ için şu geçerlidir:
$$ \sigma\,(\tau\,t)\,p =_\beta t\,(\lambda y{:}U.\,p\,(\tau\,(\sigma\,y))). $$ {#eq:univ-sigma-tau}

Yani bir sınıfın $\tau \circ \sigma$ altındaki ters görüntüsü $t$'de bulunuyorsa, o sınıf $\sigma\,(\tau\,t)$'de bulunur. Kümelerde hiçbir $U$ böyle dönüşümler taşımaz. λU⁻'de ise $\mathcal{P}\mathcal{P}U$ bir alt kümeler kümesi değil, bir yüklemler tipidir ve bu dönüşümler vardır.

## Paradoks

::: theorem thm:univ-hurkens (Hurkens) {lean="none: this library has only a form of the argument in Lean itself, not the statement on the system λU⁻"}
λU⁻'de, @eq:univ-hurkens-defs içindeki tanımlarla
$$ \ell_1 = \lambda p{:}\mathcal{P}U.\,\lambda h_1{:}\Pi x{:}U.\,(\sigma\,x\,p \to p\,x).\,h_1\,\Omega\,(\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))) $$
$$ \ell_2 = \lambda h_0.\,h_0\,\Delta\,(\lambda x{:}U.\,\lambda h_2{:}\sigma\,x\,\Delta.\,\lambda h_3.\,h_3\,\Delta\,h_2\,(\lambda p{:}\mathcal{P}U.\,h_3\,p')) \, (\lambda p{:}\mathcal{P}U.\,h_0\,p'), $$
terimleri ($p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$ olmak üzere ve $h_0$ ile $h_3$'ün tanım kümeleri ispatta verilmek üzere) şu tiplere sahiptir:
$$ \ell_1 : \Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega, \qquad \ell_2 : \neg\,\Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega. $$
Dolayısıyla $\ell_2\,\ell_1 : \bot$, λU⁻'nin kapalı bir terimidir.
:::

::: proof
Birinci tip, $\Omega$'nın her tümevarımsal sınıfta bulunduğunu söyler. $p$ bir sınıf, $h_1$ de onun tümevarımsal olduğunun ispatı olsun. O zaman $h_1\,\Omega$ için $\sigma\,\Omega\,p$'nin bir ispatı gerekir. @eq:univ-sigma-tau gereğince $\sigma\,\Omega\,p$, $\Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$ ile β-eşittir ve bu, $p'$'nün tümevarımsal olduğunu söyler. Öyleyse $x : U$ ve $\sigma\,x\,p'$'nün bir ispatı olan $h$'yi alırız ve $p'\,x$'i, yani $p\,(\tau\,(\sigma\,x))$'i ispatlamamız gerekir. $h_1\,(\tau\,(\sigma\,x))$ terimi bunu, $\sigma\,(\tau\,(\sigma\,x))\,p$'nin bir ispatından çıkarır. Bu ifade, $t = \sigma\,x$ ile @eq:univ-sigma-tau gereğince $\sigma\,x\,p'$ ile β-eşittir. Böylece $h_1\,(\tau\,(\sigma\,x))$ terimi çevrim yoluyla $\sigma\,x\,p' \to p'\,x$ tipine sahiptir ve $\ell_1$ tiplenmiş olur.

$\ell_2$ için $h_0$, $\Omega$'nın her tümevarımsal sınıfta bulunduğunun ispatı olsun. Önce $\Delta$'nın tümevarımsal olduğunu gösterelim. $x : U$ ve $h_2 : \sigma\,x\,\Delta$ olsun, ayrıca $h_3 : \Pi p{:}\mathcal{P}U.\,\sigma\,x\,p \to p\,(\tau\,(\sigma\,x))$ olsun. $\bot$ önermesini türetiriz ve bu, $\Delta\,x$'i ispatlar. $h_3\,\Delta\,h_2$ terimi, bir değilleme olan $\Delta\,(\tau\,(\sigma\,x))$'i ispatlar. Bu yüzden her $p$ için $\sigma\,(\tau\,(\sigma\,x))\,p$'nin $p\,(\tau\,(\sigma\,(\tau\,(\sigma\,x))))$'i gerektirdiğinin bir ispatına ihtiyaç duyar. @eq:univ-sigma-tau gereğince hipotez $\sigma\,x\,p'$'dür ve $h_3\,p'$ onu sonuç olan $p'\,(\tau\,(\sigma\,x))$'e götürür. Böylece $h_0\,\Delta\,(\dots)$, $\Delta\,\Omega$'yı, yani $\neg\,\Pi p.\,\sigma\,\Omega\,p \to p\,(\tau\,(\sigma\,\Omega))$'yı ispatlar. Son olarak, her $p$ için $\sigma\,\Omega\,p$'nin bir ispatı, @eq:univ-sigma-tau gereğince $p'$'nün tümevarımsal olduğunu söyler ve $h_0\,p'$ bunu $p'\,\Omega = p\,(\tau\,(\sigma\,\Omega))$'ya çevirir. $\Delta\,\Omega$'nın çürüttüğü argüman budur ve $\ell_2$ tiplenmiş olur. Her adım yalnızca λU⁻'nin kurallarını ve β ile çevrimi kullanır.
:::

Yukarıdaki okumada $\Omega$, her tümevarımsal sınıfta bulunduğu için iyi temellidir. $\ell_2$'nin ispatı $\tau\,(\sigma\,\Omega)$'nin $\Omega$'nın bir öncülü olduğunu gösterir, $\Delta\,\Omega$ ise öncül olmadığını söyler. $\Omega$, bütün iyi temelli sıralamaların sıralamasıdır. Burali-Forti paradoksundaki gibi (@thm:wo-burali-forti), iyi temellidir ve kendisinden küçüktür. @fig:univ-hurkens terimler zincirini çiziyor.

::: figure fig:univ-hurkens {fig=f7-univ-hurkens width=1.0}
Hurkens paradoksunun adımları, bir terimler zinciri olarak. Soldan: $U$ evreni ile $\tau$ ve $\sigma$ dönüşümleri, $\sigma\,(\tau\,t)\,p = t\,(\lambda y.\,p\,(\tau\,(\sigma\,y)))$ eşitliği, sonra $\Omega$ noktası ve $\Delta$ sınıfı. Aşağıdaki iki kutu $\ell_1$'i, “$\Omega$ her tümevarımsal sınıfta bulunur”, ve $\ell_2$'yi, “bu yanlıştır”, verir. İkisi de eşitliği kullanır ve eşitlik kesikli oklarla çizilmiştir. Zincir $\ell_2\,\ell_1 : \bot$ ile biter.
:::

::: theorem thm:univ-girard (Girard) {lean="none: the closed term of the paradox in a pure type system and the proof of its type are long"}
Bir saf tip sisteminin $s : s$ aksiyomu ve $(s, s)$ kuralıyla bir $s$ sırası olsun. O zaman $\Pi q{:}s.\,q$ tipinin kapalı bir terimi vardır, dolayısıyla her bağlamda $A : s$ olan her tipin bir terimi vardır. λ*'de bu terimin normal biçimi yoktur.
:::

::: proof
$*$, $\square$ ve $\triangle$'nin her birini $s$'ye gönderin. Bu dönüşüm λU⁻'nin aksiyomlarını ve kurallarını $s : s$ aksiyomuna ve $(s, s)$ kuralına gönderir. λU⁻'deki bir türetim, adım adım yeni sistemdeki bir türetime dönüşür, çünkü @def:dept-pts içindeki her kural aynı kurala gider. Böylece $\ell_2\,\ell_1$'in görüntüsü $\Pi q{:}s.\,q$ tipine sahiptir ve $A$'ya uygulandığında $A$'nın bir terimini verir.

Bu terimin λ*'de bir $n$ normal biçimi olduğunu varsayalım. Özne indirgemesi gereğince (@thm:dept-subject-reduction) $\vdash n : \Pi q{:}*.\,q$ olur. Normal bir uygulamanın başında bir değişken, bir sıra ya da bir Π-tipi bulunur. Tipli bir terimde baş, sıra ya da Π-tipi değildir, çünkü tipi bir sıradır ve Church-Rosser teoremi gereğince bir sıra bir Π-tipi ile β-eşit değildir. Bu yüzden kapalı, tipli, normal bir terim bir sıra, bir Π-tipi ya da bir soyutlamadır. Bir sıranın ve bir Π-tipinin tipi bir sıradır, oysa $\Pi q{:}*.\,q$ sıra olmayan normal bir terimdir. Church-Rosser teoremi gereğince (@thm:ulc-church-rosser) farklı normal terimler β-eşit değildir, dolayısıyla $n = \lambda q{:}B.\,m$ olur. Üretim ve Π-birebirliği (@lem:dept-pts-basic) $m$ normal olmak üzere $q : * \vdash m : q$ verir. Yine $m$ bir sıra, bir Π-tipi ya da bir soyutlama değildir, çünkü bunların tipleri sıra ya da Π-tipidir. Bu yüzden yukarıdaki gözlem gereğince $m$ argümanlı bir değişkendir ve tek değişken $q$'dur, onun tipi $*$ ise bir Π-tipi değildir. Dolayısıyla $m = q$ olur ve onun tipi $*$, $q$ ile β-eşit değildir. Bu bir çelişkidir.
:::

## Paradoksu çalıştırmak

Bölüm 7'deki denetleyici `examples/F7/dept`, bir sistemin sıralarını, aksiyomlarını ve kurallarını veri olarak alır (@alg:dept-pts). Tek bir `*` sırası ve `* : *` aksiyomuyla λ* olur, üç sırayla λU⁻ olur. `univ`, @eq:univ-hurkens-defs tanımlarını açar, sonucu tipler ve adım sayısına bir sınır koyarak normal sırayla indirger.

::: algorithm alg:univ-hurkens (Type : Type ile Hurkens terimi) {lean="none: the algorithm runs the reduction of the term of Hurkens, which is not written as a term in Lean"}
Girdi: adım sayısı için bir $N$ sınırı ve iz için bir $K$ adımı. Çıktı: terimin tipleri, her $K$ adımda terimin boyutu ve çalışmanın nasıl bittiği.

1. Tanımları tek bir kapalı $P$ terimine açın.
2. @alg:dept-pts ile $P$'nin tipini λ*'de ve λU⁻'de çıkarın, yapılar hesabında da deneyin.
3. $P$'nin en soldaki en dıştaki β-redeksini en çok $N$ kez daraltın. Her $K$ adımda $P$'nin düğüm sayısını yazdırın.
4. Bir normal biçimde ya da $N$ adımdan sonra durun.
:::

Adım 3 ve 4, `Hurkens` döngüsüdür; `Step` bir redeksi daraltır:

```go file=examples/F7/univ/hurkens.go region=univ-hurkens
for n := 1; n <= limit; n++ {
    u, ok := Step(t)
    if !ok {
        return append(out, fmt.Sprintf("normal form after %d steps", n-1))
    }
    t = u
    if n%report == 0 {
        out = append(out, fmt.Sprintf("step %d: size %d", n, Size(t)))
    }
}
return append(out, fmt.Sprintf("no normal form within %d steps", limit))
```

`univ -hurkens 20000 -every 1000` şöyle başlar:

```text
λ*: paradox : Π(q : *). q (size 2553)
λU⁻: paradox : Π(q : Type0). q
λC: Π(X : *). (((X → *) → *) → X) → (X → *) → * does not fit *
step 1000: size 19175
step 2000: size 26083
```

ve `step 20000: size 79239` ile `no normal form within 20000 steps` satırlarıyla biter. λU⁻'de program $*$, $\square$ ve $\triangle$ için `Type0`, `Type1` ve `Type2` yazar. Yapılar hesabı, $\sigma$'nın $s : U$'yu $U$'nun kendisine uyguladığı yerde terimi reddeder: orada $X$, $*$ sırasının tipleri üzerinde değişir ve $U$ bir türdür. @fig:univ-loop çalışmayı çiziyor. @thm:univ-girard gereğince hiçbir sınır yeterli değildir.

::: figure fig:univ-loop {fig=f7-univ-loop width=1.0}
`* : *` ile çalışan denetleyicinin Hurkens terimi üzerindeki çalışması. Eksenler β-adımlarını ve terimin düğüm sayısını gösterir, her 1000 adımda bir. Boyut 2553'te başlar ve sınırda 79239'a ulaşır, yol boyunca küçük düşüşler vardır. Sağ alttaki bir kutu, terimin λ*'de ve λU⁻'de tiplendiğini, yapılar hesabında ise başarısız olduğunu kaydeder.
:::

## Lean içinde bir biçim

Lean'de tüm tiplerin tipi yoktur ama à la Tarski bir evren (@sec:univ-hierarchy) onun yerini tutabilir. `V : Type` tipinin, `Type`'ın her tipinin bir kodunu tuttuğunu, ayrıca bir `El` kod çözümü ile bir yönde birbirini geri alan `enc` ve `dec` fonksiyonlarının bulunduğunu varsayın. O zaman @thm:univ-hurkens ispatı `A` yerine `El (code A)` ile yürür ve şu önermeyi ispatlar:

```lean
def HurkensStatement : Prop :=
  ∀ (V : Type) (El : V → Type) (code : Type → V)
    (enc : ∀ A, A → El (code A)) (dec : ∀ A, El (code A) → A),
    (∀ A a, dec A (enc A a) = a) → False
```

Lean ispatı `P X := X → Prop` olmak üzere `UT := ∀ X : V, (P (P (El X)) → El X) → P (P (El X))` alır ve `U := El (code UT)` koyar. @eq:univ-sigma-tau eşitliği o zaman `h` ile bir yeniden yazmadır ve gerisi yukarıdaki ispatı izler. Lean 4.36.0 bunu kabul eder ve `#print axioms` hiçbir aksiyoma bağlı olmadığını bildirir. Dolayısıyla `Type`'ın hiçbir tipi, `Type`'ın bütün tiplerinin kodlarını tutamaz.

::: check chk:univ-girard-paradox
1. λ*'de $\Pi q{:}*.\,q$ tipinin tipi nedir? Bu tipin kapalı bir terimi neden her $A : *$ tipinin bir terimini verir?
2. Yapılar hesabında λU⁻'nin hangi kuralı bulunmaz ve Hurkens'in teriminin hangi tipi bu kurala ihtiyaç duyar?
:::

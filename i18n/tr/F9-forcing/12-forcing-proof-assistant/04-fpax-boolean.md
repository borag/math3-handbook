---
title: Boole değerli kümeler
source: content/F9-forcing/12-forcing-proof-assistant/04-fpax-boolean.md
source_hash: "5a14bcbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki atomlu $\mathbb{B} = \{0, a, b, 1\}$ cebirini alın; o hâlde $b = \neg a$ olur. Şimdi yine ağaçlar çizin ve her ayrıta $\mathbb{B}$'nin bir elemanını yazın. @fig:fpax-boolean-tree içindeki gibi $\sigma = \{(\emptyset, a)\}$, $\check{1} = \{(\emptyset, 1)\}$ ve $\tau = \{(\emptyset, 1), (\check{1}, b)\}$ olsun. Bir ayrıt bir vaattir: “$\emptyset$, $a$ değeriyle $\sigma$'nın bir elemanıdır”. $\sigma$, $\tau$'nun bir elemanı mıdır?

::: figure fig:fpax-boolean-tree {fig=f9-fpax-boolean-tree width=0.7}
$\{0, a, b, 1\}$ cebiri üzerindeki $\sigma$ ve $\tau$ adları. Her elemanın değeri kendi ayrıtında durur. $\check{1}$'in altında bir ayrıt daha vardır.
:::

$a$ ve $b$ diye iki dünya düşünün. $a$ dünyasında $\sigma$ ve $\tau$'nun her ikisi de $\{\emptyset\}$'dir, dolayısıyla $\sigma \notin \tau$. $b$ dünyasında $\sigma = \emptyset$ ve $\tau = \{\emptyset, 1\}$ olur, dolayısıyla $\sigma \in \tau$. $\sigma \in \tau$ önermesinin değeri $b$ olmalıdır. Bu kısım değeri $\mathbb{B}$ içinde bir hesapla bulur. Bu hesap, dünyaların bulunmadığı atomsuz bir cebir için de işe yarar.

## Tanım

$\mathbb{B}$, $0 \ne 1$ olan bir tam Boole cebiri (@def:fpos-complete-algebra) olsun. $\neg x \vee y$ için $x \Rightarrow y$ yazarız. Bir kural her zaman kullanılır:
$$ z \le (x \Rightarrow y) \quad \text{ancak ve ancak} \quad z \wedge x \le y . $$ {#eq:fpax-implies}
$z \wedge x \le y$ ise $z = (z \wedge x) \vee (z \wedge \neg x) \le y \vee \neg x$ olur. Öbür yön benzerdir. Kısım 4.6'daki $x \wedge \bigvee S = \bigvee \{x \wedge s : s \in S\}$ yasasını da kullanırız.

::: definition def:fpax-boolean-valued-model (Boole değerli model)
Bir *$\mathbb{B}$-adı*, $(\pi, a)$ ikililerinin bir kümesidir; burada $\pi$ bir $\mathbb{B}$-adıdır ve $a \in \mathbb{B}$'dir. Bütün $\mathbb{B}$-adlarının sınıfı $\mathbf{V}^{\mathbb{B}}$'dir. $\mathbb{B}$-adları için $\mathbb{B}$ içindeki *değerleri* şöyle tanımlarız:
$$ \lVert \pi \in \tau \rVert = \bigvee_{(\rho, b) \in \tau} b \wedge \lVert \pi = \rho \rVert, \qquad \lVert \sigma \subseteq \tau \rVert = \bigwedge_{(\pi, a) \in \sigma} \bigl( a \Rightarrow \lVert \pi \in \tau \rVert \bigr) , $$ {#eq:fpax-values}
ve $\lVert \sigma = \tau \rVert = \lVert \sigma \subseteq \tau \rVert \wedge \lVert \tau \subseteq \sigma \rVert$. Mantık işaretleri için $\lVert \bot \rVert = 0$ olsun, $\lVert \varphi \to \psi \rVert$ değeri $\lVert \varphi \rVert \Rightarrow \lVert \psi \rVert$ olsun ve $\lVert \forall x\, \varphi(x) \rVert$ değeri, $\lVert \varphi(\tau) \rVert$ değerlerinin bütün $\tau \in \mathbf{V}^{\mathbb{B}}$ üzerinden infimumu olsun. Bu değerlerle birlikte $\mathbf{V}^{\mathbb{B}}$ sınıfına $\mathbb{B}$ üzerindeki **Boole değerli model** (Boolean-valued model) denir.
:::

Öbür işaretler, Kısım 12.3'teki gibi kısaltmalardır. Bu, $\lVert \neg \varphi \rVert = \neg \lVert \varphi \rVert$, $\lVert \varphi \wedge \psi \rVert = \lVert \varphi \rVert \wedge \lVert \psi \rVert$ eşitliklerini, “veya” için bir supremumu ve $\lVert \exists x\, \varphi(x) \rVert = \bigvee_\tau \lVert \varphi(\tau) \rVert$ eşitliğini verir.

*Bu iyi tanımlı mıdır?* $\sigma = \tau$'nun değeri, $\pi = \rho$'nun değerlerine yalnızca $\pi, \rho \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ için ihtiyaç duyar. İki düzeyden büyük olanı, @eq:fnam-levels içindeki gibi küçülür, bu yüzden @thm:absm-recursion uygulanır. Bütün adlar üzerinden infimum, bir sınıf üzerinden infimumdur, ama değerler $\mathbb{B}$'nin bir alt kümesini oluşturur ve bu bir kümedir. Formüller için kurallar, ZFC'nin dışında bir özyinelemedir: her $\varphi$ formülü kendi tanımlanabilir fonksiyonunu alır.

::: example ex:fpax-membership (σ ∈ τ önermesinin değeri)
Yukarıdaki adlar için iki eşitliğe ihtiyacımız var. Boş adın hiç girdisi yoktur, dolayısıyla $\lVert \emptyset \subseteq \sigma \rVert = 1$ ve $\lVert \sigma = \emptyset \rVert = \lVert \sigma \subseteq \emptyset \rVert = (a \Rightarrow 0) = b$ olur. $\check{1}$ için $\lVert \sigma \subseteq \check{1} \rVert = (a \Rightarrow 1) = 1$ ve $\lVert \check{1} \subseteq \sigma \rVert = (1 \Rightarrow \lVert \emptyset \in \sigma \rVert) = a$ buluruz. Böylece $\lVert \sigma = \check{1} \rVert = a$ olur. Şimdi $\lVert \sigma \in \tau \rVert = (1 \wedge \lVert \sigma = \emptyset \rVert) \vee (b \wedge \lVert \sigma = \check{1} \rVert) = b \vee (b \wedge a) = b$. Bu, iki dünyanın verdiği cevaptır.
:::

Tip teorisinde bir ad, fazladan bir fonksiyonu olan bir ağaçtır; bu fonksiyon her daldaki değeri verir.

```lean
universe u

inductive BSet (B : Type u) : Type (u + 1)
  | mk (ι : Type u) (name : ι → BSet B) (val : ι → B)

namespace BSet

variable {B : Type u} [CompleteBooleanAlgebra B]

def eq : BSet B → BSet B → B
  | mk _ s p, mk _ t q =>
    (⨅ i, p i ⇨ ⨆ j, q j ⊓ (s i).eq (t j)) ⊓ ⨅ j, q j ⇨ ⨆ i, p i ⊓ (s i).eq (t j)

def mem (x : BSet B) : BSet B → B
  | mk _ t q => ⨆ j, q j ⊓ x.eq (t j)

end BSet
```

$B$'nin yalnızca $0$ ve $1$ elemanları varsa bu, yine Kısım 12.2'deki tanımdır. @exr:fpax-reflexive alıştırmasının çözümünde bu nesneler hakkında ilk bir teorem vardır.

## Eşitliğin yasaları

Kısım 12.3'te eşitliğin yasaları kurallardır. Burada eşitlik bir fonksiyondur ve yasalarını ispatlamamız gerekir.

::: proposition prop:fpax-bvm-equality (Eşitliğin yasaları)
$\sigma, \tau, \rho$ birer $\mathbb{B}$-adı olsun.

1. $\lVert \sigma = \sigma \rVert = 1$ ve her $(\pi, a) \in \sigma$ için $a \le \lVert \pi \in \sigma \rVert$.
2. $\lVert \sigma = \tau \rVert = \lVert \tau = \sigma \rVert$.
3. $\lVert \sigma = \tau \rVert \wedge \lVert \tau = \rho \rVert \le \lVert \sigma = \rho \rVert$.
4. $\lVert \sigma = \tau \rVert \wedge \lVert \sigma \in \rho \rVert \le \lVert \tau \in \rho \rVert$.
5. $\lVert \sigma = \tau \rVert \wedge \lVert \rho \in \sigma \rVert \le \lVert \rho \in \tau \rVert$.
6. İçinde başka adlar da bulunabilen her $\varphi(x)$ formülü için $\lVert \sigma = \tau \rVert \wedge \lVert \varphi(\sigma) \rVert \le \lVert \varphi(\tau) \rVert$.
:::

::: proof
*Madde 1.* $\sigma$'nın düzeyi üzerinde tümevarım kullanırız. $(\pi, a) \in \sigma$ olsun. Hipotez gereğince $\lVert \pi = \pi \rVert = 1$'dir, dolayısıyla $\lVert \pi \in \sigma \rVert \ge a \wedge \lVert \pi = \pi \rVert = a$. Bu, ikinci iddiadır. Bu iddia her girdi için $(a \Rightarrow \lVert \pi \in \sigma \rVert) = 1$ verir. Böylece $\lVert \sigma \subseteq \sigma \rVert = 1$ olur.

*Madde 2.* Tanım simetriktir.

*Madde 3.* Üç düzeyin en büyüğü üzerinde tümevarım kullanırız. $c = \lVert \sigma = \tau \rVert \wedge \lVert \tau = \rho \rVert$ olsun. $c \le \lVert \sigma \subseteq \rho \rVert$ olduğunu gösteririz. @eq:fpax-implies gereğince $c \wedge a \le \lVert \pi \in \rho \rVert$ olduğunu her $(\pi, a) \in \sigma$ için göstermeliyiz. $c \le \lVert \sigma \subseteq \tau \rVert$ eşitsizliğinden $c \wedge a \le \lVert \pi \in \tau \rVert$ elde ederiz ve bu sağ taraf, $b \wedge \lVert \pi = \upsilon \rVert$ elemanlarının $(\upsilon, b) \in \tau$ üzerinden supremumudur. Dolayısıyla $c \wedge b \wedge \lVert \pi = \upsilon \rVert \le \lVert \pi \in \rho \rVert$ olduğunu her $(\upsilon, b) \in \tau$ için göstermek yeterlidir. $c \le \lVert \tau \subseteq \rho \rVert$ eşitsizliğinden $c \wedge b \le \lVert \upsilon \in \rho \rVert$ elde ederiz. Buradan şu çıkar:
$$ c \wedge b \wedge \lVert \pi = \upsilon \rVert \le \bigvee_{(\xi, d) \in \rho} d \wedge \lVert \pi = \upsilon \rVert \wedge \lVert \upsilon = \xi \rVert \le \bigvee_{(\xi, d) \in \rho} d \wedge \lVert \pi = \xi \rVert = \lVert \pi \in \rho \rVert . $$
İkinci adım, $\pi, \upsilon, \xi$ için tümevarım hipotezidir. Böylece $c \le \lVert \sigma \subseteq \rho \rVert$ olur. $\sigma$ ile $\rho$'yu yer değiştirirsek $c$, madde 2 gereğince aynı kalır ve $c \le \lVert \rho \subseteq \sigma \rVert$ elde ederiz.

*Madde 4.* Sol taraf, $a \wedge \lVert \tau = \sigma \rVert \wedge \lVert \sigma = \pi \rVert$ elemanlarının $(\pi, a) \in \rho$ üzerinden supremumudur. Madde 3 gereğince bunların her biri en çok $a \wedge \lVert \tau = \pi \rVert \le \lVert \tau \in \rho \rVert$ olur.

*Madde 5.* Sol taraf, $\lVert \sigma = \tau \rVert \wedge a \wedge \lVert \rho = \pi \rVert$ elemanlarının $(\pi, a) \in \sigma$ üzerinden supremumudur. Burada $\lVert \sigma = \tau \rVert \wedge a \le \lVert \pi \in \tau \rVert$ eşitsizliği, $\lVert \sigma \subseteq \tau \rVert$ değerinin tanımı gereğince doğrudur. Madde 4 gereğince $\lVert \rho = \pi \rVert \wedge \lVert \pi \in \tau \rVert \le \lVert \rho \in \tau \rVert$ olur.

*Madde 6.* Formül üzerinde tümevarım kullanırız. $e = \lVert \sigma = \tau \rVert$ olsun. $\bot$ formülünün değeri iki tarafta da $0$'dır. $x \in \rho$, $\rho \in x$, $x = \rho$ ve $\rho = x$ için iddia 2, 3, 4 ve 5 numaralı maddelerden biridir. $x \in x$ ve $x = x$ içinde yerleri birbiri ardınca değiştiririz.

$\varphi \to \psi$ için $c = e \wedge \lVert \varphi(\sigma) \to \psi(\sigma) \rVert$ olsun. $\varphi$ için hipotez, $\sigma$ ile $\tau$ yer değiştirmiş olarak, $c \wedge \lVert \varphi(\tau) \rVert \le \lVert \varphi(\sigma) \rVert$ verir. Dolayısıyla $c \wedge \lVert \varphi(\tau) \rVert \le \lVert \psi(\sigma) \rVert \wedge e \le \lVert \psi(\tau) \rVert$. Şimdi @eq:fpax-implies kuralını kullanın.

$\forall y\, \varphi(y, x)$ için hipotez, $y$'nin yerindeki her $\pi$ adı için geçerlidir. Dolayısıyla $e \wedge \bigwedge_\pi \lVert \varphi(\pi, \sigma) \rVert$, her $\lVert \varphi(\pi, \tau) \rVert$ değerinin altındadır ve böylece onların infimumunun da altındadır.
:::

Bir adla sınırlanmış bir niceleyici, yalnızca o adın girdilerine ihtiyaç duyar.

::: lemma lem:fpax-bounded (Sınırlı niceleyiciler)
Her $\varphi(x)$ formülü ve her $\mathbb{B}$-adı $\sigma$ için
$$ \lVert \exists x \in \sigma\ \varphi(x) \rVert = \bigvee_{(\pi, a) \in \sigma} a \wedge \lVert \varphi(\pi) \rVert, \qquad \lVert \forall x \in \sigma\ \varphi(x) \rVert = \bigwedge_{(\pi, a) \in \sigma} \bigl( a \Rightarrow \lVert \varphi(\pi) \rVert \bigr) . $$
:::

::: proof
Birinci değer, bütün $\rho$ adları üzerinden $\bigvee_\rho \lVert \rho \in \sigma \rVert \wedge \lVert \varphi(\rho) \rVert$'dir. Girdilerden gelen $\rho = \pi$ adları “$\ge$” yönünü verir, çünkü $a \le \lVert \pi \in \sigma \rVert$'dir. “$\le$” için $\rho$ herhangi bir ad olsun. O zaman $\lVert \rho \in \sigma \rVert \wedge \lVert \varphi(\rho) \rVert$, $a \wedge \lVert \rho = \pi \rVert \wedge \lVert \varphi(\rho) \rVert$ elemanlarının $(\pi, a) \in \sigma$ üzerinden supremumudur. Bunların her biri, @prop:fpax-bvm-equality içindeki madde 6 gereğince, en çok $a \wedge \lVert \varphi(\pi) \rVert$'dir. İkinci formül, $\neg \varphi$ için birinciden çıkar; bkz. @exr:fpax-bounded.
:::

Demek ki $\lVert \sigma \subseteq \tau \rVert$, $\forall x \in \sigma\ (x \in \tau)$ formülünün değeridir ve gösterimimiz tutarlıdır.

## Bölüm 5'in adları

@def:fnam-name ile tanımlanan bir $\mathbb{P}$-adı, $p$ bir koşul olmak üzere $(\pi, p)$ ikililerinin bir kümesidir. Bir $\mathbb{B}$-adında $p$'nin yerinde $\mathbb{B}$'nin bir elemanı vardır. Şimdi, @thm:fpos-completion içindeki $e: \mathbb{P} \to \mathbb{B}$ dönüşümüyle birlikte $\mathbb{B} = \operatorname{RO}(\mathbb{P})$ olsun. Bir $\mathbb{P}$-adı $\sigma$ için $\sigma^e = \{(\pi^e, e(p)) : (\pi, p) \in \sigma\}$ olsun. Öbür yönde, bir $\mathbb{B}$-adı $\sigma$, $\sigma_- = \{(\pi_-, p) : (\pi, a) \in \sigma,\ e(p) \le a\}$ $\mathbb{P}$-adını verir. Bir $a$ elemanı, en az $a$'yı vaat eden bütün koşulların kümesine dönüşür.

::: proposition prop:fpax-forcing-values (Zorlama ve değerler)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi, $\mathbb{B} = \operatorname{RO}(\mathbb{P})$ ve $\varphi(\sigma)$, içinde bir $\mathbb{P}$-adı $\sigma$ bulunan bir formül olsun. O zaman

1. $p \Vdash^* \varphi(\sigma)$ ancak ve ancak $e(p) \le \lVert \varphi(\sigma^e) \rVert$ ise doğrudur;
2. $\lVert \varphi(\sigma^e) \rVert$, $p \Vdash^* \varphi(\sigma)$ olan bütün $e(p)$ elemanlarının supremumudur.
:::

Aynısı $\varphi$ içindeki birden fazla ad için de geçerlidir. @def:fnam-star içindeki maddeler, değerlerin bir supremum içerdiği yerde “$p$'nin altında yoğun”, $\Rightarrow$ işaretini içerdiği yerde ise “her $q \le p$ için” der. Madde 2, madde 1'den çıkar, çünkü $\mathbb{B}$'nin her elemanı, altındaki $e(p)$ elemanlarının supremumudur. Tam ispat @exr:fpax-supremum alıştırmasındadır. $M[G]$ içindeki önermeler için sonucu @prop:fnam-boolean-rules içindeki madde 1 olarak biliyoruz. @fig:fpax-dictionary sözcükleri karşılaştırır.

::: figure fig:fpax-dictionary {fig=f9-fpax-dictionary width=0.9}
Bölüm 5'in sözcükleri ve bu kısmın sözcükleri. Son satırın karşılığı yoktur: Boole değerli modelde hiç kimse bir filtre seçmez.
:::

Son satır asıl farktır. $\mathbf{V}^{\mathbb{B}}$ sınıfı, sayılabilir bir $M$ modeline ihtiyaç duymaz ve $a$ ile $\neg a$ arasında karar vermez.

## Bir program

Sonlu bir cebir üzerinde, sonlu adların bütün değerlerini hesaplayabiliriz.

::: algorithm alg:fpax-values (Sonlu bir cebir üzerinde Boole değerleri)
Girdi: sonlu bir Boole cebiri üzerinde sonlu $\mathbb{B}$-adları $\sigma$ ve $\tau$. Çıktı: $\sigma = \tau$ ve $\sigma \in \tau$ önermelerinin değerleri.

1. $\sigma \in \tau$ için: $v = 0$ ile başlayın. Her $(\rho, b) \in \tau$ için $v$'nin yerine $v \vee (b \wedge \lVert \sigma = \rho \rVert)$ koyun.
2. $\sigma \subseteq \tau$ için: $v = 1$ ile başlayın. Her $(\pi, a) \in \sigma$ için $v$'nin yerine $v \wedge (a \Rightarrow \lVert \pi \in \tau \rVert)$ koyun.
3. $\sigma = \tau$ için: $\sigma \subseteq \tau$ ve $\tau \subseteq \sigma$ değerlerinin infimumunu alın.
:::

Program `examples/F9/boolean` içindedir. Cebirin bir elemanını, bir sayının bitlerinde, atomların bir kümesi olarak saklar. `All` ve `Some` fonksiyonları, @lem:fpax-bounded içindeki iki değeri hesaplar.

```go file=examples/F9/boolean/boolean.go region=values
// Eq gives the value of the statement s = t.
func (B Algebra) Eq(s, t Name) uint64 { return B.Sub(s, t) & B.Sub(t, s) }

// Sub gives the value of the statement that each element of s is an element of t.
func (B Algebra) Sub(s, t Name) uint64 {
    return B.All(s, func(x Name) uint64 { return B.In(x, t) })
}

// In gives the value of the statement s in t.
func (B Algebra) In(s, t Name) uint64 {
    return B.Some(t, func(x Name) uint64 { return B.Eq(s, x) })
}
```

Testler, @prop:fpax-bvm-equality içindeki yasaları kontrol eder. İkinci bir test, Kısım 5.9'daki beş koşullu kısmi sıralı kümeyi alır; bunun tamlamasının üç atomu vardır. Bir atom bir önermenin değerinde ancak ve ancak Kısım 5.9'daki program, önermeyi bu atomun jenerik filtresi için doğru bulursa yer alır.

::: check chk:fpax-boolean
1. @ex:fpax-membership içindeki adlar için $\lVert \emptyset \in \sigma \rVert$ ve $\lVert \tau = \check{1} \rVert$ değerlerini hesaplayın.
2. $\lVert \rho = \emptyset \rVert = 1$ olan bir $\mathbb{B}$-adı $\rho \ne \emptyset$ bulun.
3. $\mathbb{B} = \{0, 1\}$ olsun. Adların yerini tuttuğu kümeleri betimleyin.
4. Önermenin 3. maddesinde tümevarım neden $\sigma$'nın düzeyi üzerinde değil de en büyük düzey üzerindedir?
:::

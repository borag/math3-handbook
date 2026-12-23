---
title: "Kartezyen kapalı kategoriler ve lambda hesabı"
source: content/F6-category-theory/10-monoidal-closed/07-mcc-lambda.md
source_hash: "f60535d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki sayıyı toplayan bir program, iki serbest değişkeni olan bir $x + y$ terimidir. Basit tipli $\lambda$-hesabı böyle terimler yazar ve $\lambda$-soyutlamasıyla onlardan fonksiyonlar oluşturur. Bu kısım, serbest değişkenleri olan her terimi Kartezyen kapalı bir kategorinin bir morfizması, her soyutlamayı da bir devrik olarak okur.

## Tipler ve terimler

Bir $o, o', \dots$ temel tipler kümesini sabitleyin. Tipler bunlardan üç kuralla kurulur: $1$ bir tiptir; $A$ ve $B$ tipleri için $A \times B$ çarpımı ve $A \to B$ fonksiyon tipi de birer tiptir. Bir $\Gamma = x_1 : A_1, \dots, x_n : A_n$ bağlamı, birbirinden farklı değişkenleri tipleriyle listeler. Terimler ve tipleri şu kurallardan gelir; burada $\Gamma \vdash t : B$, “$t$, $\Gamma$ bağlamında $B$ tipindedir” diye okunur.

1. Her $x_i$, $A_i$ tipindedir ve $\langle\rangle$ boş ikilisi $1$ tipindedir.
2. $s : A$ ve $t : B$ ise $\langle s, t \rangle : A \times B$'dir. $t : A \times B$ ise $\operatorname{fst} t : A$ ve $\operatorname{snd} t : B$'dir.
3. $s : A \to B$ ve $t : A$ ise $s \, t$ uygulaması $B$ tipindedir.
4. $\Gamma, x : A \vdash t : B$ ise $\Gamma \vdash \lambda x. t : A \to B$'dir.

Hesabın terimlerin yanında eşitlikleri de vardır. $\beta$ kuralı $(\lambda x. t) \, s = t[s / x]$, $x$'in yerine $s$'yi koyar; $\eta$ kuralı $\lambda x. g \, x = g$ ise $x$, $g$'de serbest olmadığında geçerlidir. İkililerin kuralları $\operatorname{fst} \langle s, t \rangle = s$, $\operatorname{snd} \langle s, t \rangle = t$ ve $\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$'dir ve $1$ tipindeki her terim $\langle\rangle$'ye eşittir.

## Morfizma olarak terimler

$\mathcal{C}$, her $o$ temel tipi için bir $[o]$ nesnesi seçilmiş Kartezyen kapalı bir kategori olsun. $[1] = 1$, $[A \times B] = [A] \times [B]$ ve $[A \to B] = [B]^{[A]}$ alın. Bir bağlam $[\Gamma] = [A_1] \times \dots \times [A_n]$ çarpımını verir; boş bağlam için bu $1$'dir. Kurallar üzerinde tümevarımla, bir $\Gamma \vdash t : B$ terimi bir $[t] \colon [\Gamma] \to [B]$ morfizması verir:
$$ [x_i] = \pi_i , \qquad [\langle s, t \rangle] = \langle [s], [t] \rangle , \qquad [\operatorname{fst} t] = \pi_1 \circ [t] , \qquad [s \, t] = \operatorname{ev} \circ \langle [s], [t] \rangle , \qquad [\lambda x. t] = \widehat{[t]} . $$ {#eq:mcc-interpretation}
Burada $\langle\rangle$, $[\Gamma] \to 1$ morfizmasına gider ve $\operatorname{snd}$, $\operatorname{fst}$ gibidir. Son formülde $[t]$ bir $[\Gamma] \times [A] \to [B]$ morfizmasıdır ve devriği (@eq:mcc-transpose) bir $[\Gamma] \to [B]^{[A]}$ morfizmasıdır.

$\mathsf{Set}$'te $[t]$ morfizması, $t$'nin değerini serbest değişkenlerinin değerlerinden hesaplayan fonksiyondur. @fig:mcc-lambda içindeki resim, $y : B$ bağlamında $\lambda x. f(x, y)$ terimini gösterir.

::: figure fig:mcc-lambda {fig=f6-mcc-lambda width=0.95}
Kartezyen kapalı bir kategorinin bir morfizması olarak $\lambda x. f(x, y)$ terimi ve $\mathsf{Set}$'teki değerleri. (a) $y : B, x : A$ bağlamında $f(x, y)$ terimi bir $[f(x, y)] \colon B \times A \to C$ morfizmasıdır. $y : B$ bağlamındaki $\lambda x. f(x, y)$ terimi, onun $B \to C^A$ devriğidir, yani kesikli oktur. (b) $A = \{0, 1\}$, $B = \{0, 1, 2\}$, $C = \{0, 1\}$ ve $f(x, y) = x + y \bmod 2$ için tablo, her $y$ için $\lambda x. f(x, y) \colon A \to C$ fonksiyonunu, $0$ ve $1$ noktalarındaki değerlerinin ikilisi olarak listeler. Program $\beta$ kuralını bütün $a$ ve $y$'ler için, $\eta$ kuralını da $64$ tane $g \colon B \to C^A$ fonksiyonunun hepsi için kontrol eder.
:::

Hesabın eşitlikleri her Kartezyen kapalı kategoride geçerlidir. İspat, $t$ üzerinde tümevarımla çıkan $[t[s / x]] = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle$ yerine koyma kuralını kullanır.

::: proposition prop:mcc-beta-eta ($\beta$ ve $\eta$ kuralları geçerlidir) {lean="none: Mathlib has no simply typed lambda calculus, no substitution of terms and no interpretation of terms in a cartesian closed category"}
$\Gamma, x : A \vdash t : B$, $\Gamma \vdash s : A$ ve $\Gamma \vdash g : A \to B$ olsun. O zaman $[(\lambda x. t) \, s] = [t[s / x]]$ ve $[\lambda x. g \, x] = [g]$ olur.
:::

::: proof
@eq:mcc-interpretation ve @eq:mcc-transpose gereğince şu olur:
$$ [(\lambda x. t) \, s] = \operatorname{ev} \circ \langle \widehat{[t]}, [s] \rangle = \operatorname{ev} \circ (\widehat{[t]} \times 1_{[A]}) \circ \langle 1_{[\Gamma]}, [s] \rangle = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle , $$
ve bu, $[t[s / x]]$'tir. $\Gamma, x : A$ bağlamında $g$ terimi $[g] \circ \pi_1$'dir, dolayısıyla $[g \, x] = \operatorname{ev} \circ \langle [g] \circ \pi_1, \pi_2 \rangle = \operatorname{ev} \circ ([g] \times 1_{[A]})$ olur. @eq:mcc-transpose içindeki teklik gereğince bunun devriği $[g]$'dir.
:::

İkililerin ve $1$'in kuralları, çarpımın ve son nesnenin tanımı gereğince geçerlidir. Demek ki kuralların eşit yaptığı terimler eşit morfizmalar verir.

## İspatlar, programlar ve morfizmalar

Bir tipi bir önerme olarak okuyun: $A \times B$'yi “$A$ ve $B$”, $A \to B$'yi “$A$, $B$'yi gerektirir”, $1$'i de “doğru” olarak. O zaman terimlerin kuralları, bu bağlaçlar için doğal çıkarım kurallarına dönüşür ve $\Gamma$ bağlamında $B$ tipindeki bir terim, $B$'nin $\Gamma$ varsayımlarından bir ispatıdır. İspatlar ile programlar arasındaki bu eşleme Curry ve Howard'a aittir. Lambek üçüncü yanı ekledi: ispatlar ve programlar, Kartezyen kapalı kategorilerin morfizmalarıdır.

Lambek'in sonucunun iki yönü vardır [@lambek1986]. Yukarıdaki eşitlikler farkıyla tipler ve terimler, temel tipler üzerindeki serbest Kartezyen kapalı kategoriyi oluşturur ve bunun $\mathcal{C}$'ye verdiği funktör $t \mapsto [t]$ yorumudur. Tersine, her Kartezyen kapalı kategorinin bir iç dili vardır; bu dilin tipleri kategorinin nesneleri, terimleri de morfizmalarıdır. Demek ki terimler arasındaki bir eşitlik, ancak ve ancak kurallar onu ispatlıyorsa bütün Kartezyen kapalı kategorilerde geçerlidir.

Bir Heyting cebiri, iki nesne arasında en çok bir morfizması olan Kartezyen kapalı bir kategoridir. Orada $[A \to B] = [A] \Rightarrow [B]$ olur ve bir terim yalnızca $[\Gamma] \le [B]$ olduğunu söyler: ispat unutulur, yalnızca ispatlanabilirlik kalır.

## Tip teorisi ve Lean {#sec:mcc-link-f7 link=F7,F4}

Bu kısım bu bölümü F7'ye ve F4'e bağlar ve kitabın geri kalanı ona dayanmaz.

F7, @def:stlc-type tanımındaki basit tipler, @def:stlc-context tanımındaki bağlamlar ve @def:stlc-typing tanımındaki tipleme yargılarıyla [[simply-typed-lambda-calculus|basit tipli $\lambda$-hesabını]] geliştirir. Kuralları, bu kısmın fonksiyon tipleri için olan kurallarıdır. F7 sonra ikilileri ekler ve @def:cuho-proof-term tanımındaki ispat terimleriyle [[curry-howard-correspondence|Curry-Howard eşlemesini]] (@thm:cuho-curry-howard) ifade eder. @eq:mcc-interpretation yorumu bu ispat terimlerini her Kartezyen kapalı kategorinin morfizmalarına gönderir ve @prop:mcc-beta-eta eşit terimlerin eşit morfizmalar verdiğini söyler.

Lean, çok daha fazla tip kurucusu olan tipli bir $\lambda$-hesabıdır. F4, Lean'in [[function-type|fonksiyon tiplerini]] tanıtır (@def:typ-function-type) ve iki argümanlı bir fonksiyonu iki yolla yazar (@ex:typ-two-ways): ikililer üzerinde bir fonksiyon olarak ve bir fonksiyon döndüren bir fonksiyon olarak. Mathlib'de @thm:mcc-set-ccc teoreminin birebir örten fonksiyonu, tipler için `Equiv.curry` olarak vardır.

```lean
example (A B C : Type) : (A × B → C) ≃ (A → B → C) := Equiv.curry A B C

example (A B C : Type) : (A × B → C) ≃ (A → B → C) :=
  ⟨fun f a b => f (a, b), fun g p => g p.1 p.2, fun _ => rfl, fun _ => rfl⟩
```

İkinci ispat @alg:mcc-curry algoritmasının iki fonksiyonunu yazar. $\beta$ ve $\eta$ kuralları Lean'de tanım gereği geçerlidir, dolayısıyla `rfl` bunların birbirinin tersi olduğunu ispatlar.

::: check chk:mcc-lambda
1. $y : B$ bağlamında $[\lambda x. \langle x, y \rangle] \colon [B] \to ([A] \times [B])^{[A]}$ morfizmasını, bir $[B] \times [A] \to [A] \times [B]$ morfizmasının devriği olarak bulun ve onu $\mathsf{Set}$'te açıklayın.
2. $x : A, y : B$ bağlamında $[\operatorname{fst} \langle x, y \rangle]$'yi hesaplayın ve $[x]$'e eşit olduğunu kontrol edin.
3. $\{0, 1\}$ Heyting cebirinde, $A \to (B \to A)$ tipi için $[\lambda x. \lambda y. x]$'i, $[A]$ ve $[B]$'nin dört seçiminin hepsi için hesaplayın.
:::

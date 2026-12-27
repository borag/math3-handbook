---
title: Adlarla hesaplama
source: content/F9-forcing/05-forcing-theorem/09-fnam-computing.md
source_hash: "e9193640"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.1'deki üç koşul için bütün değerleri elle buldunuz. Bir program aynısını her sonlu kısmi sıralı küme ve her sonlu ad için yapar. Program zorlama teoremini de test edebilir: “$p$, $\varphi$'yi zorlar” önermesini iki yolla hesaplar ve karşılaştırır. Programlar `examples/F9/names` içindedir. `NewPoset` fonksiyonu ağaç olan kısmi sıralı kümeler kurar. Başka bir kısmi sıralı küme için `Below` alanını kendiniz doldurun.

## Bu hangi model?

$\mathbb{P}$, sıralaması ters simetrik olan ve kalıtsal sonlu bir küme olarak verilen sonlu bir kısmi sıralı küme olsun; $M$ de ZFC'nin herhangi bir sayılabilir geçişken modeli olsun. O zaman $\mathbb{P} \in M$ olur ve $\mathbb{P}$'nin her alt kümesi $M$'dedir. Bu yüzden bir filtre ancak ve ancak $\mathbb{P}$'nin *bütün* yoğun alt kümeleriyle kesişiyorsa $M$ üzerinde jeneriktir. Böyle bir $G$ filtresi $M$'dedir ve @thm:fnam-extension, madde 4 gereğince $M[G] = M$ olur.

Yoğun bir küme her $m$ minimal koşulunu içerir, çünkü $m$'nin yalnız bir genişlemesi vardır, o da $m$'dir. Minimal koşulların kümesi de yoğundur. Bu yüzden jenerik bir $G$ filtresi minimal bir $m$ koşulu içerir. Her $p \in G$ koşulunun $m$ ile ortak bir genişlemesi vardır ve bu $m$'dir. Demek ki jenerik filtreler, $m$ minimal koşulları için $\{p : m \le p\}$ kümeleridir. Program bunları listeler.

Programdaki adlar sonludur: her ad, adları yine sonlu olan girişlerin sonlu bir listesidir. Değerleri kalıtsal sonlu kümelerdir. Önermeler sınırlı formüllerdir, bu yüzden ancak ve ancak $\mathbf{V}$'de doğru iseler $M[G]$'de doğrudurlar. Demek ki program, zorlamanın küçük bir kopyasıyla çalışmaz. Bu bölümün zorlama bağıntısını sonlu kısmi sıralı kümeler, sonlu adlar ve sınırlı formüller için hesaplar. Gösteremediği şey, $M$'de olmayan bir filtredir.

## Değerler

Bir değer, Ackermann kodu olarak saklanır (@thm:zfc-ackermann). $\emptyset$ kümesinin kodu $0$'dır ve kodu $y$ olan küme $x$'in bir elemanıysa $x$'in kodunun $y$ numaralı biti $1$'dir. $0, 1, 2$ kümelerinin kodları $0, 1, 3$'tür.

::: algorithm alg:fnam-evaluate (Bir adın değeri)
Girdi: sonlu bir $\tau$ adı ve bir $G$ filtresi. Çıktı: $\tau_G$'nin kodu.

1. $v = 0$ olsun.
2. $p \in G$ olan her $(\sigma, p) \in \tau$ girişi için:
   1. $\sigma_G$'nin $y$ kodunu bu algoritmayla hesaplayın;
   2. $v$'nin $y$ numaralı bitini $1$ yapın.
3. $v$'yi döndürün.
:::

Özyineleme sona erer, çünkü $\sigma$'nın düzeyi $\tau$'nunkinden küçüktür. İki giriş aynı $y$'yi verirse bit iki kez $1$ yapılır ve değer bu elemanı bir kez içerir. Programda `t` addır, filtre ise bitleri içindeki koşullar olan bir sayıdır.

```go file=examples/F9/names/names.go region=evaluate
value := uint64(0)
for _, e := range t {
    if filter>>e.Cond&1 == 1 {
        value |= 1 << e.Name.Value(filter)
    }
}
return value
```

Kısım 5.1'deki 8 ad için program oradaki tabloyu verir. @ex:fnam-level-two örneğindeki $\rho$ adı için her iki filtrede de $3$ kodunu verir; bu, $2$ kümesidir. Burada bir kod 64 bittir, bu yüzden bir adın düzeyi en çok $4$ olabilir. $V_4$'ün 16 kümesinin hepsinden oluşan kümenin kodu $2^{16} - 1$'dir ve bir düzey fazlası $2^{16}$ bit gerektirir.

## Sınırlı formüller için zorlama bağıntısı

@def:fnam-star, madde 5 bütün adlardan söz eder ve bunlar sonsuz çokluktadır. Sınırlı bir niceleyici için yalnızca bir tanım kümesindeki adlar önemlidir.

::: proposition prop:fnam-bounded (Sınırlı niceleyiciler)
$\tau \in M^{\mathbb{P}}$ olsun, $\varphi(x)$ zorlama dilinin $x$ serbest değişkenli bir önermesi olsun ve $p \in \mathbb{P}$ olsun.

1. $p \Vdash \forall x \in \tau\ \varphi(x)$ ancak ve ancak her $(\sigma, r) \in \tau$ girişi ve $q \le p$ ile $q \le r$ koşullarını sağlayan her $q$ için $q \Vdash \varphi(\sigma)$ ise geçerlidir.
2. $p \Vdash \exists x \in \tau\ \varphi(x)$ ancak ve ancak şu özelliği taşıyan $q \le p$ koşullarının kümesi $p$'nin altında yoğun ise geçerlidir: $q \le r$ ve $q \Vdash \varphi(\sigma)$ olacak şekilde bir $(\sigma, r) \in \tau$ girişi vardır.
:::

::: proof
*Madde 1.* $p$ önermeyi zorlasın ve $(\sigma, r) \in \tau$ ile $q \le p, r$ olsun. O zaman $q \Vdash \sigma \in \tau$ ve $q \Vdash \forall x \in \tau\ \varphi(x)$ olur, dolayısıyla $q \Vdash \varphi(\sigma)$ olur. Karşıtı için $G$, $p \in G$ olan jenerik bir filtre olsun ve $x \in \tau_G$ olsun. O zaman $r \in G$ olan bir $(\sigma, r) \in \tau$ girişi için $x = \sigma_G$ olur. $p$ ile $r$'nin ortak bir $q \in G$ genişlemesi $\varphi(\sigma)$'yı zorlar. Demek ki $\varphi(x)$, $M[G]$'de doğrudur.

*Madde 2.* Önerme $\neg \forall x \in \tau\ \neg \varphi(x)$ önermesidir. @cor:fnam-rules, kural 2 gereğince $p$ bunu ancak ve ancak hiçbir $s \le p$, $\forall x \in \tau\ \neg \varphi(x)$ önermesini zorlamıyorsa zorlar. Madde 1 gereğince bu şunu söyler: her $s \le p$ için öyle bir $(\sigma, r)$ girişi ve öyle bir $q' \le s, r$ vardır ki $q'$, $\neg \varphi(\sigma)$'yı zorlamaz. O zaman bir $q \le q'$, $\varphi(\sigma)$'yı zorlar. Demek ki küme $p$'nin altında yoğundur. Küme $p$'nin altında yoğunsa $q' = q$ alabiliriz.
:::

Demek ki sonlu bir kısmi sıralı küme, sonlu adlar ve sınırlı bir formül için her madde sonlu sayıda soru sorar ve bağıntı hesaplanabilir.

::: algorithm alg:fnam-force (Filtresiz zorlama bağıntısı)
Girdi: bir $p$ koşulu ve sonlu adlar içeren sınırlı bir önerme. Çıktı: $p$ önermeyi zorluyorsa evet, zorlamıyorsa hayır. $q$ ve $s$ harfleri koşulları gösterir.

1. $\sigma = \tau$ için: şu koşul sağlanıyorsa evet yanıtını verin: bütün $q \le p$ koşulları ve iki tanım kümesindeki bütün $\pi$ adları için $q$, $\pi \in \sigma$ önermesini ancak ve ancak $\pi \in \tau$ önermesini zorluyorsa zorlar.
2. $\pi \in \tau$ için: her $s \le p$ için, $q \le r$ olacak ve $q$, $\pi = \sigma$ önermesini zorlayacak şekilde bir $q \le s$ ve bir $(\sigma, r) \in \tau$ girişi varsa evet yanıtını verin.
3. $\neg \varphi$ için: hiçbir $q \le p$, $\varphi$'yi zorlamıyorsa evet yanıtını verin.
4. $\varphi \wedge \psi$ için: $p$ her ikisini de zorluyorsa evet yanıtını verin.
5. $\forall x \in \tau\ \varphi(x)$ için: @prop:fnam-bounded, madde 1'i kullanın.
:::

Programda aynı beş durum vardır. `each`, `dense`, `all` ve `some` fonksiyonları “her $q \le p$ için”, “$p$'nin altında yoğun”, “her giriş için” ve “en az bir giriş için” der.

```go file=examples/F9/names/force.go region=force
switch f := f.(type) {
case Eq:
    same := func(q int, x Name) bool { return P.Forces(q, In{x, f.A}) == P.Forces(q, In{x, f.B}) }
    return P.each(p, func(q int) bool {
        return all(f.A, func(e Entry) bool { return same(q, e.Name) }) &&
            all(f.B, func(e Entry) bool { return same(q, e.Name) })
    })
case In:
    return P.dense(p, func(q int) bool {
        return some(f.B, func(e Entry) bool { return P.Le(q, e.Cond) && P.Forces(q, Eq{f.A, e.Name}) })
    })
case Not:
    return P.each(p, func(q int) bool { return !P.Forces(q, f.F) })
case And:
    return P.Forces(p, f.F) && P.Forces(p, f.G)
case All:
    return P.each(p, func(q int) bool {
        return all(f.T, func(e Entry) bool { return !P.Le(q, e.Cond) || P.Forces(q, f.Body(e.Name)) })
    })
}
```

## Zorlama teoreminin bir testi

Beş koşulu $\mathbb{1}, a, b, a_1, a_2$ olan kısmi sıralı kümeyi alın. Burada $a$ ile $b$ bağdaşmaz ve $\mathbb{1}$'in altındadır; $a_1$ ile $a_2$ de bağdaşmaz ve $a$'nın altındadır. Üç jenerik filtre vardır: $\{\mathbb{1}, a, a_1\}$, $\{\mathbb{1}, a, a_2\}$ ve $\{\mathbb{1}, b\}$. $\tau = \{(\emptyset, a_1), (\check{1}, b)\}$ olsun. Program şu yanıtları bulur.

| önerme | onu zorlayan koşullar |
|---|---|
| $\tau = \check{0}$ | $a_2$ |
| $\check{0} \in \tau$ | $a_1$ |
| $\check{1} \in \tau$ | $b$ |
| $\neg\, \tau = \check{0}$ | $b$, $a_1$ |
| $\tau = \check{0} \vee \check{0} \in \tau$ | $a$, $a_1$, $a_2$ |
| $\exists x \in \tau\ (x = \check{0})$ | $a_1$ |
| $\forall x \in \tau\ (x = \check{0})$ | $a$, $a_1$, $a_2$ |

Beşinci satırda $a$ tikel evetlemeyi zorlar, ama iki parçasından hiçbirini zorlamaz. Her satırdaki küme bir Boole değeridir: bir koşulla birlikte ondan daha güçlü olanların hepsini içerir ve $a_1$ ile $a_2$'yi içeriyorsa $a$'yı da içerir.

İkinci hesaplama yolu tanımı kullanır: $p$'yi içeren her jenerik filtre için $\varphi$, adların değerleri için doğruysa $p$, $\varphi$'yi zorlar. Bir test, 8 ad hakkındaki 3237 sınırlı önermeden oluşan bir liste ve beş koşulun hepsi için iki yolu karşılaştırır. Zorlama teoreminin söylediği gibi, iki yol her zaman aynı sonucu verir.

Bu, programın bir kontrolüdür, teoremin bir ispatı değildir. Sonlu bir kısmi sıralı küme için her iki yol da sona erer. $\operatorname{Fn}(\omega, 2)$ için ikinci yol sayılamaz çoklukta filtreden söz eder ve yalnızca birinci yol $M$'de okunabilir. Kısım 5.4 ve 5.5 bunun içindir.

::: check chk:fnam-computing
1. $\{(\check{1}, \mathbb{1}), (\check{2}, \mathbb{1})\}$ adının değerinin kodu nedir?
2. Tabloda $\tau = \check{1}$ önermesini zorlayan koşulları bulun.
3. Program neden $\mathbb{P}$'nin bütün yoğun alt kümelerinin kümesine ihtiyaç duymaz?
:::

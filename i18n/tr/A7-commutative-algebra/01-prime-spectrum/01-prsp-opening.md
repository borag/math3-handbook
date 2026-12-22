---
title: "Bir halkanın noktaları"
source: content/A7-commutative-algebra/01-prime-spectrum/01-prsp-opening.md
source_hash: "adbbc581"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}[x]$ halkasıyla başlayalım. $\mathbb{C}[x]$'in her ideali esas idealdir (A4, @cor:ufd-polynomial-field) ve $\mathbb{C}$ üzerinde indirgenemez bir polinomun derecesi $1$'dir. Dolayısıyla $\mathbb{C}[x]$'in asal idealleri (A4, @def:rquo-prime-ideal) $(0)$ ideali ve $a \in \mathbb{C}$ için $(x - a)$ idealleridir. $(x - a)$ ideali $f \mapsto f(a)$ değerlendirmesinin çekirdeğidir, dolayısıyla maksimaldir ve $f$'nin $\mathbb{C}[x]/(x - a) \cong \mathbb{C}$ içindeki görüntüsü $f(a)$ sayısıdır. Yani $a$ noktası $(x - a)$ idealidir ve $f$'nin oradaki değeri, $f$'nin bu ideale göre sınıfıdır.

$\mathbb{Z}$ halkası da aynı biçimde davranır. Asal idealleri $(0)$ ve $p$ asal sayıları için $(p)$'dir ve $\mathbb{Z}/(p) = \mathbb{F}_p$'dir. Bir $n$ tam sayısının $(p)$'deki değeri $n \bmod p$'dir. Dolayısıyla $n$, ancak ve ancak $p$, $n$'yi bölüyorsa $(p)$'de sıfır olur ve $12$, $(2)$ ve $(3)$'te sıfır olur, başka hiçbir yerde sıfır olmaz. $(0)$ noktasında $n$'nin değeri, $\mathbb{Z} \subseteq \mathbb{Q}$ içinde $n$'nin kendisidir ve orada yalnızca $0$ sıfır olur. Bir tam sayının değerleri farklı cisimlerde, $\mathbb{F}_p$'lerde ve $\mathbb{Q}$'da yaşar.

Maksimal olmayan $(0)$ noktasını neden tutuyoruz? Bir $\varphi : A \to B$ halka homomorfizması $B$'nin bir asal idealini $A$'nın bir asal idealine geri çeker (A4, @exr:rquo-preimage-prime), ama bir maksimal ideali bir maksimal ideale geri çekmek zorunda değildir. $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü, $\mathbb{Q}$'nun $(0)$ maksimal idealini $(0)$'a geri çeker. Bu yüzden bütün asal idealleri nokta olarak alırız. O zaman her halka homomorfizması, noktalar arasında ters yönde bir dönüşüm verir.

::: definition def:prsp-spectrum (Asal spektrum)
$A$ bir değişmeli halka olsun. $A$'nın asal ideallerinin $\operatorname{Spec} A$ kümesine $A$'nın **asal spektrum**u (prime spectrum) denir. Elemanlarına $\operatorname{Spec} A$'nın noktaları deriz ve onları $\mathfrak{p}$, $\mathfrak{q}$ ya da bir maksimal ideal için $\mathfrak{m}$ olarak yazarız. $f \in A$'nın $\mathfrak{p}$'deki değeri, $f$'nin $A/\mathfrak{p}$ tamlık bölgesindeki $f(\mathfrak{p})$ görüntüsüdür; bu görüntü $A/\mathfrak{p}$'nin kesirler cismi içinde okunur. $f(\mathfrak{p}) = 0$, yani $f \in \mathfrak{p}$ olduğunda $f$ elemanı $\mathfrak{p}$'de sıfır olur.
:::

::: lean def:prsp-spectrum
:::

$A/\mathfrak{p}$'nin kesirler cismi, $\mathfrak{p}$'deki kalan sınıfı cismidir. Bir $\mathfrak{m}$ maksimal idealinde bu, $A/\mathfrak{m}$ cisminin kendisidir (A4, @thm:rquo-prime-maximal). Bu bölümde bütün halkalar $1$ elemanı olan değişmeli halkalardır. Sıfır halkasının asal ideali yoktur, dolayısıyla spektrumu boştur. Öteki her halkanın bir maksimal ideali vardır (A4, @prop:rquo-maximal-exists), dolayısıyla spektrumu boş değildir.

@fig:prsp-spec-z, $\operatorname{Spec}\mathbb{Z}$'yi, her asal sayı için bir tane olmak üzere noktalardan oluşan bir doğru olarak çizer; doğrunun üzerine yayılmış bir nokta daha, $(0)$, vardır. @fig:prsp-spec-cx, $\operatorname{Spec}\mathbb{C}[x]$'i, ek $(0)$ noktasıyla birlikte karmaşık doğru olarak çizer. Kısım 1.4, $(0)$'ın neden ayrı durduğunu gösterir: $(0)$ noktasının kapanışı bütün spektrumdur, bu yüzden ona jenerik nokta deriz. Şimdilik $f$'nin yalnızca $f = 0$ iken $(0)$'da sıfır olduğuna dikkat edin.

::: figure fig:prsp-spec-z {fig=a7-prsp-spec-z width=0.9}
$\operatorname{Spec}\mathbb{Z}$: her asal sayı için bir $(p)$ kapalı noktası ve bütün doğrunun üzerinde bir bulut olarak çizilen $(0)$ jenerik noktası. $12$ tam sayısı işaretli iki noktada, $(2)$ ve $(3)$'te sıfır olur.
:::

::: figure fig:prsp-spec-cx {fig=a7-prsp-spec-cx width=0.8}
$\operatorname{Spec}\mathbb{C}[x]$: karmaşık sayılar düzlemi olarak çizilen, her $a \in \mathbb{C}$ için bir $(x - a)$ kapalı noktası ve $(0)$ jenerik noktası. $x^2 + 1$ polinomu işaretli iki noktada, $(x - i)$ ve $(x + i)$'de sıfır olur.
:::

Bir eleman her zaman değerleriyle belirlenmez. Bu, fonksiyonlardan ilk farktır.

::: example ex:prsp-dual-numbers (Tek noktalı bir halka)
$k$ bir cisim ve $A = k[x]/(x^2)$ olsun. $x$'in sınıfına $\varepsilon$ diyelim. Bir $\mathfrak{p}$ asal ideali $\varepsilon^2 = 0$'ı içerir, dolayısıyla $\varepsilon$'u içerir. $A/(\varepsilon) \cong k$ olduğundan $(\varepsilon)$ ideali maksimaldir. Dolayısıyla $\operatorname{Spec} A$ tek bir noktadan, $(\varepsilon)$'dan oluşur ve $a + b\varepsilon$'un oradaki değeri $a \in k$'dir. $\varepsilon$ elemanının her noktadaki değeri $0$'dır, ama $\varepsilon \neq 0$'dır. Kısım 1.2, bütün değerleri $0$ olan elemanların tam olarak nilpotent elemanlar olduğunu gösterir.
:::

## $\mathbb{Z}[x]$'in noktaları

Şimdi $A = \mathbb{Z}[x]$ alalım. İşte bazı asal idealler; @exr:prsp-dim-zx listenin tam olduğunu ispatlar.

- $(0)$ ideali, çünkü $\mathbb{Z}[x]$ bir tamlık bölgesidir.
- Her $p$ asal sayısı için $(p)$ ideali, çünkü $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$ bir tamlık bölgesidir.
- Derecesi pozitif olan her indirgenemez $f \in \mathbb{Z}[x]$ için $(f)$ ideali; örneğin $(x)$ ya da $(x^2 + 1)$. $\mathbb{Z}[x]$ bir tek türlü çarpanlama bölgesi olduğundan indirgenemez bir eleman bir asal ideal üretir.
- Bir $p$ asal sayısı ve $p$ modülündeki $\bar{f}$ indirgemesi indirgenemez olan monik bir $f \in \mathbb{Z}[x]$ için $(p, f)$ ideali. Burada $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar{f})$, $p^{\deg f}$ elemanlı bir cisimdir, dolayısıyla $(p, f)$ maksimaldir.

Bir $p$ asal sayısını içeren asallar, karşılık teoremi gereğince (A4, @thm:rquo-correspondence), $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$'in asallarının ters görüntüleridir. Bunlar $(p)$ ve $(p, f)$ idealleridir. Mumford bunları, @fig:prsp-opening içindeki gibi, $\operatorname{Spec}\mathbb{Z}$'nin $(p)$ noktasının üstünde düşey bir doğru, yani $p$ üzerindeki lif olarak çizer. Bu doğru üzerinde $(p)$ jenerik noktadır, $(p, f)$ idealleri ise kapalı noktalardır.

Derecesi pozitif olan bir $g \in \mathbb{Z}[x]$ polinomu bir eğri verir: $g$'yi içeren asalların kümesi. $g$'nin en az bir katsayısı $p$ ile bölünmüyorsa eğri, $p$ üzerindeki lifle, $\bar{f}$, $\bar{g}$'nin indirgenemez bir çarpanı olmak üzere, $(p, f)$ noktalarında kesişir. $g = x^2 + 1$ alalım.

- $2$ modülünde $x^2 + 1 = (x + 1)^2$'dir, dolayısıyla eğri $2$ üzerindeki lifle yalnız bir noktada, $(2, x + 1)$'de kesişir ve kare, eğriyi orada life teğet yapar.
- $3$ modülünde $x^2 + 1$'in kökü yoktur, dolayısıyla indirgenemezdir ve eğri lifle yalnız bir noktada, kalan sınıfı cismi $\mathbb{F}_9$ olan $(3, x^2 + 1)$'de kesişir.
- $5$ modülünde $x^2 + 1 = (x - 2)(x - 3)$'tür ve eğri lifle iki noktada, $(5, x - 2)$ ve $(5, x - 3)$'te kesişir.
- $7$ modülünde $x^2 + 1$'in kökü yoktur ve eğri lifle yalnız bir noktada, $(7, x^2 + 1)$'de kesişir.

$\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ olduğundan bunlar, bir asalın Gauss tam sayılarında davrandığı üç biçimdir. $2$ asalı dallanır, $3$ ve $7$ asal kalır, $5 = (2 + i)(2 - i)$ ise parçalanır. Bölüm 10 buna geri döner.

Küçük $p$ için, monik polinomlar üzerinde bir arama $\bar{g}$'yi çarpanlarına ayırır ve bu noktaları bulur.

::: algorithm alg:prsp-fibre-zx (Bir eğrinin $\operatorname{Spec}\mathbb{Z}[x]$'in bir lifindeki noktaları)
Girdi: bir $g \in \mathbb{Z}[x]$ polinomu ve bir $p$ asal sayısı. Çıktı: $g$'yi içeren $(p, f)$ kapalı noktaları, her biri $\bar{f}$'nin $\bar{g}$ içindeki katlılığıyla birlikte, ya da $p$'nin $g$'nin her katsayısını böldüğü cevabı.

1. $h$'yi elde etmek için $g$'nin katsayılarını $p$ modülünde indirgeyin. $h = 0$ ise lifin her noktasının $g$'yi içerdiğini bildirin ve durun.
2. $h$ monik olsun diye $h$'yi baş katsayısının tersiyle çarpın.
3. $2d \le \deg h$ olduğu sürece $d = 1, 2, \dots$ için ve $\mathbb{F}_p$ üzerinde derecesi $d$ olan her monik $f$ için: kalan $0$ oldukça $h$'yi $f$'ye bölün ve bölme sayısı pozitifse $f$'yi bu sayıyla birlikte kaydedin.
4. Sonda $\deg h > 0$ ise $h$'yi $1$ katlılığıyla kaydedin.
:::

Kaydedilen her $f$ indirgenemezdir, çünkü arama $f$'ye ulaştığında derecesi daha küçük olan bütün çarpanlar $h$'den çıkmıştır. Aynı biçimde 4. adımdaki $h$'nin derecesi en çok $\frac12\deg h$ olan çarpanı yoktur, dolayısıyla indirgenemezdir. Arama, $\deg g = n$ için en çok $p + p^2 + \dots + p^{n/2}$ böleni dener.

```go file=examples/A7/spec/spec.go region=fibre-zx
h := reduce(f, p)
if h.Deg() < 0 {
    return nil, false // f is 0 modulo p
}
c := inverse(h[h.Deg()], p)
for i := range h {
    h[i] = h[i] * c % p // make h monic; a unit does not change the ideal (p, f)
}
var out []Factor
for d := 1; 2*d <= h.Deg(); d++ {
    for k := 0; k < pow(p, d); k++ {
        g := monic(d, k, p) // every monic g of degree d, in turn
        m := 0
        for {
            q, r := divmod(h, g, p)
            if r.Deg() >= 0 {
                break
            }
            h, m = q, m+1
        }
        if m > 0 { // g has no factor of smaller degree left in h, so g is irreducible
            out = append(out, Factor{G: g, Mult: m})
        }
    }
}
if h.Deg() > 0 { // what is left has no factor of degree at most half its own, so it is irreducible
    out = append(out, Factor{G: h, Mult: 1})
}
return out, true
```

`examples/A7/spec/spec_test.go` içindeki testler bunu $x^2 + 1$ ve $p = 2, 3, 5, 7, 13$ için çalıştırır. Program katsayıları $\{0, \dots, p - 1\}$ içinde yazar, bu yüzden $5$ modülünde $x - 2$ yerine $x + 3$ yazdırır.

::: check chk:prsp-opening
1. $60$, $\operatorname{Spec}\mathbb{Z}$'nin hangi noktalarında sıfır olur? $(7)$'deki değeri nedir?
2. $\operatorname{Spec}\mathbb{Z}[x]$'in, $13$ üzerindeki lifte bulunan ve $x^2 + 1$'in eğrisi üzerinde olan noktalarını listeleyin.
3. $(x^2 + 1)$, $\operatorname{Spec}\mathbb{R}[x]$'in bir noktası mıdır? $\operatorname{Spec}\mathbb{C}[x]$'in bir noktası mıdır?
:::

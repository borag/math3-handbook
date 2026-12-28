---
title: Kelimeler
source: content/A3-groups/11-free-groups/01-pres-words.md
source_hash: "4935e0a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grupta $a b a^{-1} a b^{-1} b^{-1} b a$ çarpımı, $a$ ve $b$ ne olursa olsun $a^2$'ye eşittir: önce $a^{-1} a$, sonra $b b^{-1}$, sonra $b^{-1} b$ sadeleşir. Sadeleştirmeyi başka bir sırayla da yapabilirsiniz. @fig:pres-reduction, aynı $a a$ kelimesinde biten iki sırayı gösterir. Bu kısım, son sonucun sıraya hiç bağlı olmadığını ispatlar. Serbest grubu mümkün kılan bu olgudur.

::: figure fig:pres-reduction {fig=a3-pres-reduction width=0.95}
$a b a^{-1} a b^{-1} b^{-1} b a$ kelimesinin iki sırayla indirgenmesi. (a) Her adım, bir harfle tersinin ilk çiftini sadeleştirir. (b) Her adım son çifti sadeleştirir. İki sıra da $a a$ ile biter.
:::

## Harfler ve kelimeler

Bir grubun elemanlarıyla değil, biçimsel sembollerle çalışırız. $S$ bir küme olsun. Her $s \in S$ için yeni bir $s^{-1}$ sembolü alın ve bu sembollerin kümesine $S^{-1}$ deyin. Harf, $S \cup S^{-1}$ kümesinin bir elemanıdır. Bir $x$ harfi için eşini $x^{-1}$ diye yazarız: $s$'nin eşi $s^{-1}$, $s^{-1}$'in eşi $s$'dir.

::: definition def:pres-word (Kelime)
$S$ bir küme olsun. $S$ üzerinde bir kelime, $S \cup S^{-1}$ kümesinden harflerin sonlu bir $x_1 x_2 \cdots x_n$ dizisidir. $n$ sayısı onun uzunluğudur. Uzunluğu 0 olan kelime boş kelimedir ve $1$ ile yazılır. İki kelimenin çarpımı, birini ötekinin arkasına yazarak elde edilen kelimedir.
:::

::: lean def:pres-word
:::

Buna göre $a b^{-1} a$ ve $a a b^{-1}$ uzunluğu 3 olan farklı kelimelerdir ve $a b$ ile $b^{-1} a$ kelimelerinin çarpımı $a b b^{-1} a$'dır. $a a a$ için $a^3$, $a^{-1} a^{-1}$ için $a^{-2}$ yazarız. $w = x_1 \cdots x_n$ kelimesinin tersi, $w^{-1} = x_n^{-1} \cdots x_1^{-1}$ kelimesidir.

## İndirgeme

::: definition def:pres-reduced (İndirgenmiş kelime)
İçindeki hiçbir harf eşinin yanında durmuyorsa, yani içinde hiç $x x^{-1}$ yoksa, kelimeye **indirgenmiş kelime** (reduced word) denir. Bir temel indirgeme, kelimeden böyle bir $x x^{-1}$ çiftini siler. Bir $w$ kelimesinin bir indirgenmiş biçimi, $w$'den temel indirgemelerle ulaştığınız bir indirgenmiş kelimedir.
:::

::: lean def:pres-reduced
:::

Her temel indirgeme kelimeyi 2 kısaltır, bu yüzden en çok $n/2$ adım sonra indirgenmiş bir kelimeye ulaşırsınız. Çiftleri farklı seçmek, @fig:pres-reduction içindeki gibi farklı yollar verir. Teorem, bütün yolların aynı yerde bittiğini söyler.

::: theorem thm:pres-reduced-unique (Tek indirgenmiş biçim)
Her kelimenin tek bir indirgenmiş biçimi vardır.
:::

::: proof
$R$, indirgenmiş kelimelerin kümesi olsun. Her $x$ harfi için $L_x : R \to R$ dönüşümünü şöyle tanımlayın:
$$ L_x(w) = \begin{cases} x w & \text{eğer } w \text{ şununla başlamıyorsa: } x^{-1}, \\ w' & \text{eğer } w = x^{-1} w' . \end{cases} $$
İlk durumda $w$ indirgenmiş olduğundan ve ilk harfi $x^{-1}$ olmadığından $x w$ indirgenmiştir. İkinci durumda $w'$, $w$'nin bir parçası olarak indirgenmiştir. Böylece $L_x$, $R$'yi $R$'ye gönderir.

$L_x$ ve $L_{x^{-1}}$ dönüşümleri birbirinin tersidir. $w \in R$ alın. $w$, $x^{-1}$ ile başlıyorsa $w = x^{-1} w'$ yazın. O zaman $L_x(w) = w'$ olur ve $w$ indirgenmiş olduğundan $w'$, $x$ ile başlamaz. Yani $L_{x^{-1}}(w') = x^{-1} w' = w$. $w$, $x^{-1}$ ile başlamıyorsa $L_x(w) = x w$ kelimesi $x$ ile başlar ve $L_{x^{-1}}(x w) = w$ olur. Bu, $L_{x^{-1}} \circ L_x = \mathrm{id}$ olduğunu gösterir. Aynı düşünce $x$ yerine $x^{-1}$ ile $L_x \circ L_{x^{-1}} = \mathrm{id}$ sonucunu verir.

$w = x_1 \cdots x_n$ kelimesi için $L_w = L_{x_1} \circ \cdots \circ L_{x_n}$ alın ve $L_1 = \mathrm{id}$ olsun. Bir temel indirgeme bir $x x^{-1}$ çiftini siler ve $L_x \circ L_{x^{-1}} = \mathrm{id}$ olduğundan $L_w$ değişmez. Bu yüzden $w$'nin her indirgenmiş biçimi $r$ için $L_w = L_r$ olur.

Son olarak, $r = y_1 \cdots y_m$ indirgenmiş kelimesi için $L_r(1) = r$ olur. Gerçekten, dönüşümleri sağdan uygulayın. $L_{y_m}(1) = y_m$. $L_{y_{k+1}} \circ \cdots \circ L_{y_m}(1) = y_{k+1} \cdots y_m$ ise, $r$ indirgenmiş olduğundan $y_{k+1} \neq y_k^{-1}$ olur ve $L_{y_k}$, $y_k$'yi öne koyar. Böylece $w$'nin her indirgenmiş biçimi $r$, $L_w(1)$'e eşittir ve $w$'nin yalnızca bir indirgenmiş biçimi vardır.
:::

::: lean thm:pres-reduced-unique
:::

$w$'nin indirgenmiş biçimini $\operatorname{red}(w)$ ile yazarız. Hemen iki sonuç çıkar. $w$, temel indirgemelerle $w'$ kelimesine indirgenirse $\operatorname{red}(w) = \operatorname{red}(w')$ olur. Ayrıca $\operatorname{red}(u v) = \operatorname{red}(\operatorname{red}(u) \operatorname{red}(v))$ olur, çünkü önce iki yarıyı indirgeyip sonra devam edebilirsiniz.

## Yığınla indirgeme

Çift aramanız gerekmez. Kelimeyi soldan sağa okuyun ve şimdiye kadar okunan harfleri bir yığında tutun.

::: algorithm alg:pres-reduce (Serbest indirgeme)
Girdi: $w = x_1 \cdots x_n$ kelimesi. Çıktı: $\operatorname{red}(w)$.

1. Boş bir yığınla başlayın.
2. $i = 1, \dots, n$ için: yığının üstündeki harf $x_i^{-1}$ ise onu çıkarın. Değilse $x_i$'yi üste koyun.
3. Yığını alttan üste doğru okuyarak döndürün.
:::

Yığın her adımda indirgenmiş bir kelimedir: yeni bir harf, eski üstteki harfin eşi değilse üste konur. Her çıkarma, “yığın, sonra okunmamış harfler” kelimesinin bir temel indirgemesidir. Böylece çıktı $w$'nin bir indirgenmiş biçimidir ve @thm:pres-reduced-unique gereğince tek indirgenmiş biçimdir. Algoritma $n$ adım sürer. `toddcoxeter` paketi bir harfi sıfırdan farklı bir tam sayı olarak yazar ve $x$'in eşi için $-x$ kullanır.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=reduce
var stack Word
for _, x := range w {
    if n := len(stack); n > 0 && stack[n-1] == -x {
        stack = stack[:n-1] // x cancels the letter on top
    } else {
        stack = append(stack, x)
    }
}
return stack
```

@fig:pres-reduction içindeki kelimede yığın $a b a^{-1}$ olacak kadar büyür, $a b$'ye ve sonra $a$'ya küçülür, $a b^{-1}$ olacak kadar büyür, yine $a$'ya küçülür ve $a a$ ile biter.

::: check chk:pres-words
1. $a b b^{-1} a^{-1} b$ ve $a^{-1} b a b^{-1} b a^{-1}$ kelimelerini indirgeyin.
2. Bir kelimenin ve tersinin indirgenmiş biçimlerinin birbirinin tersi olduğunu gösterin.
3. $a, a^{-1}, b, b^{-1}$ harflerinde uzunluğu 2 olan kaç indirgenmiş kelime vardır?
:::

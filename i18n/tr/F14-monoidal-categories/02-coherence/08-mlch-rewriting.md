---
title: İki başka ispat
source: content/F14-monoidal-categories/02-coherence/08-mlch-rewriting.md
source_hash: "5d17be43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tutarlılık teoremini @sec:mlch-opening kısmındaki çizgeden, yüz yüz ilerleyerek ispatlayabilir miyiz? Peki bir ispat asistanı iki formel morfizmanın eşit olduğuna nasıl karar verir?

## Parantezlemelerin çizgesi

$n$ farklı harfi sabit tutalım. Her harfi verilen sırayla bir kez içeren ve hiç $I$ içermeyen sözcükleri ele alıyoruz. Bir *adım*, bir sözcüğün $(x \otimes y) \otimes z$ parçasının yerine $x \otimes (y \otimes z)$ koyar; burada $x$, $y$ ve $z$ sözcüklerdir. Bu bölümün `coherence` paketinde bir sözcüğün `Left` ve `Right` alanları vardır; bunlar bir harf için `nil` olur. `Prod` ise bir çarpım kurar. `Steps` fonksiyonu bir sözcükten çıkan bütün adımları bulur. Önce dış parantezlere, sonra sol çarpana, sonra da sağ çarpana bakar:

```go file=examples/F14/coherence/coherence.go region=steps
if w.Left == nil {
    return nil
}
var out []*Word
if v := w.Left; v.Left != nil {
    out = append(out, Prod(v.Left, Prod(v.Right, w.Right)))
}
for _, v := range Steps(w.Left) {
    out = append(out, Prod(v, w.Right))
}
for _, v := range Steps(w.Right) {
    out = append(out, Prod(w.Left, v))
}
return out
```

Bütün parantezleri solda olan sözcükten başlayan bu tür adımlar, @fig:mlch-associahedron içindeki 14 noktaya ve 21 ayrıta ulaşır. Aynı sözcükten çıkan iki farklı adım tek bir yüzün başlangıcıdır ve program 3 kare ile 6 beşgen sayar. Bu yüzleri olan çokyüzlüye $3$ boyutlu **asosiyahedron** (associahedron) denir. Sayılar Euler formülüne uyar: $14 - 21 + 9 = 2$. Stasheff bu çokyüzlüleri, her çarpan sayısı için bir tane olmak üzere, topolojide ilmekleri incelerken buldu [@stasheff1963]. Dört çarpan için beşgen elde edilir.

Bir rota ne kadar uzundur? @sec:mlch-opening kısmında üç adımlı bir rota ve altı adımlı bir rota gördük.

::: proposition prop:mlch-routes (En kısa ve en uzun rotalar)
$n \ge 2$ olsun. Bütün parantezleri solda olan sözcükten bütün parantezleri sağda olan sözcüğe giden her rotanın en az $n - 2$ ve en çok $\frac{(n - 1)(n - 2)}{2}$ adımı vardır. Her iki sayı da ortaya çıkar.
:::

::: proof
$L_1 = x_1$ olmak üzere $L_n = L_{n - 1} \otimes x_n$ ilk sözcük, $R_n = x_1 \otimes R'$ de son sözcük olsun; burada $R'$, $x_2, \dots, x_n$ harflerinin bütün parantezleri sağda olan çarpımıdır.

*Alt sınır.* Bir harfin bir sözcükteki derinliği, onu içeren çarpımların sayısıdır. Bir $(x \otimes y) \otimes z \to x \otimes (y \otimes z)$ adımı $z$'nin harflerinin derinliğini $1$ artırır, $x$'in harflerininkini $1$ azaltır ve bütün diğerlerini korur. Son harf $x_n$'nin derinliği $L_n$ içinde $1$, $R_n$ içinde $n - 1$'dir. Bu yüzden en az $n - 2$ adıma ihtiyacımız vardır.

*Bir en kısa rota.* $L_{n - 1} \otimes x_n$ ile başlayın ve her zaman dış parantezlerin adımını yapın:
$$ (L_{k - 1} \otimes x_k) \otimes u \to L_{k - 1} \otimes (x_k \otimes u) \quad \text{şu değerler için: } k = n - 1, n - 2, \dots, 2 . $$
Bunlar $n - 2$ adımdır ve son sözcük, bütün parantezleri sağda olan $x_1 \otimes (x_2 \otimes \cdots)$ sözcüğüdür.

*Üst sınır.* Bir $w$ sözcüğü için $m(w)$, $w$ içindeki bütün $u \otimes v$ çarpımları üzerinden, sol çarpan $u$'nun harf sayısının toplamı olsun. Bir adım, çarpımların ikisini değiştirir. Adımdan önce bunların sol çarpanları $x \otimes y$ ve $x$'tir. Adımdan sonra $x$ ve $y$'dir. Demek ki adım $m$'yi $x$'in harf sayısı kadar azaltır ve bu sayı en az $1$'dir. $L_n$ içinde sol çarpanların $1, 2, \dots, n - 1$ harfi vardır. $R_n$ içinde $n - 1$ sol çarpanın her biri bir harftir. Bu yüzden bir rotanın adım sayısı en çok şudur:
$$ m(L_n) - m(R_n) = \frac{n(n - 1)}{2} - (n - 1) = \frac{(n - 1)(n - 2)}{2} $$

*Bir en uzun rota.* $n$ üzerinde tümevarım kullanıyoruz. $n = 2$ için yapılacak adım yoktur. $n \ge 3$ için önce $L_{n - 1} \otimes x_n$ sözcüğünün sol çarpanı içinde $L_{n - 1}$'den $R_{n - 1}$'e $\frac{(n - 2)(n - 3)}{2}$ adımla gidin. Sonra $x_n$'yi sağ uca itin:
$$ (x_1 \otimes (x_2 \otimes \cdots)) \otimes x_n \to x_1 \otimes ((x_2 \otimes \cdots) \otimes x_n) \to \cdots $$
$x_1, \dots, x_{n - 2}$ harflerinin her biri için bir adım $R_n$'yi verir. Toplam $\frac{(n - 2)(n - 3)}{2} + (n - 2) = \frac{(n - 1)(n - 2)}{2}$ olur.
:::

Beş çarpan için bu sayılar $3$ ve $6$'dır; bunlar @sec:mlch-opening kısmındaki iki rotadır. @fig:mlch-routes bu rotaları, $m$ ölçüsünü yükseklik alarak çizer.

::: figure fig:mlch-routes {fig=f14-mlch-routes width=0.95}
Beş çarpan için en kısa ve en uzun rota. Bir sözcüğün yüksekliği onun $m$ ölçüsüdür ve bu ölçü $10$'dan $4$'e iner. Kısa rota $3$, $2$ ve $1$ kadar iner; bunlar taşıdığı $x$ bloklarının büyüklükleridir. Uzun rotanın her adımında $x$ bloğu bir harftir, bu yüzden rota her adımda $1$ iner ve altı adım vardır.
:::

## Yeniden yazmayla bir ispat

Birim içermeyen sözcükler için tutarlılık teoremini çizgeden ispatlıyoruz. Her adım $m$'yi azaltır, bu yüzden sonsuz rota yoktur. $w$'de hiçbir adım başlamıyorsa $w$ içindeki bütün sol çarpanlar harftir ve $w$ normal biçimdir. Demek ki olabildiğince uzun sürdürdüğümüz her rota $r(\bar w)$ normal biçiminde biter. İddiamız şudur: $w$'den $r(\bar w)$'ye giden bütün rotalar aynı $n_w$ formel morfizmasını verir. $m(w)$ üzerinde tümevarım kullanıyoruz. İki rota $s \colon w \to w_1$ ve $t \colon w \to w_2$ adımlarıyla başlasın. $s = t$ ise $w_1$ için iddia ispatı bitirir. $s \neq t$ ise $s$ ve $t$'nin etki ettiği çarpımlar için iki durum vardır:

- Biri diğerinin sol çarpanıdır. O zaman $w$'nin bir parçası $((x \otimes y) \otimes z) \otimes u$ biçimindedir ve $s$ ile $t$, beşgenin iki tarafının ilk adımlarıdır.
- Bütün diğer durumlarda iki adım ayrı parçaları değiştirir ya da adımlardan biri diğerinin $x$, $y$, $z$ bloklarından birinin içinde gerçekleşir. O zaman adımları iki sıradan herhangi biriyle yapabiliriz. Kare değişmelidir, çünkü $\otimes$ bir funktördür ya da $\alpha$ doğaldır.

Her iki durumda da bir $w_3$ sözcüğü ile değişmeli bir yüzü kapatan $w_1 \to w_3$ ve $w_2 \to w_3$ rotalarını elde ederiz. $w_3$'ten normal biçime kadar devam edin. $w_1$ için ve $w_2$ için iddia gereğince, her iki rotanın da $w_3$'ten geçtiğini kabul edebiliriz. Yüz değişmeli olduğundan rotalar eşittir.

Geriye rotalardan bütün formel morfizmalara geçmek kalır. İddia gereğince her $s \colon v \to w$ adımı için $n_w \circ s = n_v$ olur. Bu, @eq:mlch-claim ile verilen türden bir eşitliktir ve terslere ve bileşkelere geçer. Demek ki birleştiricilerden kurulan her $v \to w$ formel morfizması $n_w^{-1} \circ n_v$'dir.

Funktörlerin ve doğal dönüşümlerin kurallarının vermediği biricik yüz beşgendir. Birimlerle daha fazla durum vardır ve üçgen ile @thm:mnct-kelly içindeki diğer iki üçgen gerekir. Mac Lane'in ispatı bu biçimdedir [@maclane1963natural].

## Normalleştirmeyle bir ispat

İkinci ispat hesap yapar. Bütün parantezleri *sola* koyun ve başta bir birim tutun: harflerden oluşan bir $p$ dizisi için şöyle tanımlayalım:
$$ \hat{p} = ((I \otimes s_1) \otimes s_2) \otimes \cdots \otimes s_n , \qquad \widehat{()} = I . $$
O zaman her $s$ harfi için $\widehat{p \, s} = \hat p \otimes s$ olur. Şimdi bir $v$ sözcüğü böyle nesneler üzerinde sağdan etki eder. Her $p$ ve $v$ için bir $c_{p, v} \colon \hat p \otimes v \to \widehat{p \, \bar v}$ formel morfizmasını $v$ üzerinde özyinelemeyle tanımlayalım:
$$ c_{p, s} = 1 , \qquad c_{p, I} = \rho_{\hat p} , \qquad c_{p, v \otimes w} = c_{p \bar v, w} \circ (c_{p, v} \otimes 1_w) \circ \alpha^{-1}_{\hat p, v, w} . $$ {#eq:mlch-normalize}
İddiamız şudur: her $f \colon v \to w$ formel morfizması ve bütün $p$ için
$$ c_{p, w} \circ (1_{\hat p} \otimes f) = c_{p, v} . $$ {#eq:mlch-normalize-claim}

- $f = \alpha_{u, v, w}$ için iki tarafı @eq:mlch-normalize ile açık olarak yazın. $\alpha$'nın doğallığı gereğince iki taraf arasındaki fark, $\hat p$, $u$, $v$ ve $w$ için beşgenin iki tarafı arasındaki farktır.
- $f = \lambda_v$ için $c_{p, I \otimes v} = c_{p, v} \circ (\rho_{\hat p} \otimes 1_v) \circ \alpha^{-1}$ olur. Bu, üçgen gereğince $c_{p, v} \circ (1 \otimes \lambda_v)$'dir.
- $f = \rho_v$ için $c_{p, v \otimes I} = \rho \circ (c_{p, v} \otimes 1_I) \circ \alpha^{-1} = c_{p, v} \circ \rho_{\hat p \otimes v} \circ \alpha^{-1}$ olur. Bu, @thm:mnct-kelly içindeki ikinci eşitlik gereğince $c_{p, v} \circ (1 \otimes \rho_v)$'dir.
- İddia terslere ve bileşkelere geçer. $f \otimes f'$ için, $f$ için iddiayı $p$ ile ve $f'$ için iddiayı $p \, \bar v = p \, \bar w$ ile kullanırız.

$p = ()$ için iddia, $1_I \otimes f = c_{(), w}^{-1} \circ c_{(), v}$ morfizmasının yalnızca $v$ ve $w$'ye bağlı olduğunu söyler. $\lambda$'nın doğallığı gereğince $f = \lambda_w \circ (1_I \otimes f) \circ \lambda_v^{-1}$ olur. Demek ki en çok bir $f \colon v \to w$ vardır. Bu, bütün sözcükler için yine tutarlılık teoremidir.

$c_{p, v}$ ailesi, $v$ sözcüğünün “$v$'nin harflerini sona ekleyin” işlemiyle aynı olduğunu söyler. Bu, bir kez daha Cayley'nin fikridir. Mathlib'deki ispat budur.

## Bir ispat asistanı ne yapar

Lean'de birleştiriciler açıkça yazılır ve bir eşitlik bunlardan birçoğunu içerebilir. `monoidal_coherence` taktiği, iki formel morfizma arasındaki bir eşitliği normalleştirme ispatıyla ispatlar. `monoidal` taktiği, $f$ ve $g$'nin başka $h_1, \dots, h_k$ morfizmalarını da içerdiği bir $f = g$ eşitliğini ele alır. İki tarafı da şu biçime getirir:
$$ a_0 , \; h_1 , \; a_1 , \; h_2 , \; \dots , \; h_k , \; a_k , $$
burada her $a_i$ formeldir ve her $h_i$ iki yandan birim morfizmalarla çarpılmıştır. Sonra iki listeyi karşılaştırır. Formel parçalar tutarlılık gereğince eşittir ve $h_i$ morfizmaları iki tarafta aynı olmalıdır. Daha eski bir taktik olan `coherence` hemen hemen aynı şeyi yapar. Böyle hiçbir taktik, $h_1 \circ h_2 = 1$ gibi, $h_i$'nin bir özelliğini gerektiren bir eşitliği bulmaz. Bu, kendiniz yapmanız gereken bir adımdır.

::: check chk:mlch-rewriting
1. $(ab)((cd)e)$'den $a(b(c(de)))$'ye giden bir rotanın kaç adımı vardır? Önce $m$ ölçüsünü kullanın.
2. $(((ab)c)d)e$ sözcüğünden üç adım çıkar. Bunların her ikilisi için yüzün bir beşgen mi yoksa bir kare mi olduğunu söyleyin.
3. $X \otimes X = X$ ise `monoidal` taktiği $\alpha_{X, X, X} = 1$ olduğunu ispatlayabilir mi?
:::

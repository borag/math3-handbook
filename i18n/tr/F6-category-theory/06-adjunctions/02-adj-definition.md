---
title: Eşleniklikler
source: content/F6-category-theory/06-adjunctions/02-adj-definition.md
source_hash: "07df01ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda eşleniklik üç yolla tanımlanır: hom-kümeleri arasında doğal birebir örten fonksiyonlarla, bir birim ve bir kobirimle ve evrensel oklarla. Üç tanım aynı kavramı verir ve her biri bazı örneklerde daha kolay kullanılır.

## Hom-kümeleri arasında doğal birebir örten fonksiyonlar

@prop:adj-free-group içindeki birebir örten fonksiyonda her yönde birer tane olmak üzere iki funktör ve hom-kümeleri arasında, iki yanda da doğal olan bir birebir örten fonksiyon vardır. Genel biçim şudur.

::: definition def:adj-adjunction (Eşleniklik)
$\mathcal{C}$ ve $\mathcal{D}$ yerel olarak küçük kategoriler, $F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{C}$ de funktörler olsun. $F$ ile $G$ arasındaki bir **eşleniklik** (adjunction), $\mathcal{C}$'nin her $X$ nesnesi ve $\mathcal{D}$'nin her $Y$ nesnesi için birer tane olmak üzere
$$ \varphi_{X, Y} \colon \mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y)) , $$
birebir örten fonksiyonlardan oluşan ve $X$'te ve $Y$'de doğal olan bir ailedir: $\mathcal{C}$'deki her $u \colon X' \to X$ morfizması, $\mathcal{D}$'deki her $h \colon F(X) \to Y$ ve $k \colon Y \to Y'$ morfizması için
$$ \varphi_{X', Y'}(k \circ h \circ F(u)) = G(k) \circ \varphi_{X, Y}(h) \circ u . $$ {#eq:adj-natural}
O zaman $F$'ye $G$ için bir **sol eşlenik** (left adjoint), $G$'ye de $F$ için bir **sağ eşlenik** (right adjoint) denir. Bunu $F \dashv G$ diye yazarız.
:::

::: lean def:adj-adjunction
:::

$\varphi(h) \colon X \to G(Y)$ morfizması, $h \colon F(X) \to Y$ morfizmasının devriğidir ve $\varphi^{-1}(f)$, $f$'nin devriğidir. $\varphi$'nin indislerini çoğunlukla yazmayız. Sol eşlenik $F$, bir hom-kümesinde soldaki, yani birinci yerde görünendir. Sağ eşlenik $G$ ise ikinci yerde görünür.

@eq:adj-natural eşitliği $u = 1_X$ ya da $k = 1_Y$ için geçerlidir ve bu iki durum genel durumu gerektirir. Böylece $\varphi$, Bölüm 2'deki anlamda $X$'te ve $Y$'de ayrı ayrı doğaldır: $\mathcal{C}^{\mathrm{op}} \times \mathcal{D}$'den $\mathsf{Set}$'e giden $\mathcal{D}(F(-), -)$ ve $\mathcal{C}(-, G(-))$ funktörleri doğal olarak izomorftur. Ters fonksiyon da doğaldır: @eq:adj-natural eşitliğinin iki yanına $\varphi^{-1}$ uygulamak, her $f \colon X \to G(Y)$ için
$$ \varphi^{-1}(G(k) \circ f \circ u) = k \circ \varphi^{-1}(f) \circ F(u) $$ {#eq:adj-natural-inverse}
eşitliğini verir.

Elimizde üç örnek var.

1. Serbest grup funktörü, @prop:adj-free-group gereğince, $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün sol eşleniğidir.
2. Serbest modül funktörü $S \mapsto R^{(S)}$, $U \colon \mathsf{Mod}_R \to \mathsf{Set}$ funktörünün sol eşleniğidir. $S \mapsto \mathbb{Z}[S]$ de $U \colon \mathsf{CRing} \to \mathsf{Set}$ funktörünün sol eşleniğidir. Bunlar @ex:adj-free-three ile gösterilmiştir.
3. Serbest monoid funktörü $S \mapsto S^\ast$, $U \colon \mathsf{Mon} \to \mathsf{Set}$ funktörünün sol eşleniğidir.

@fig:adj-hom-sets içindeki resim, üçüncü örneğin birebir örten fonksiyonunu $S = \{a, b\}$ kümesi ve toplamaya göre $\mathbb{Z}/2$ monoidi için gösterir. Bir homomorfizma, $a$ ve $b$ üzerindeki değerleriyle belirlenir. Dört değer ikilisi dört homomorfizmayı verir: sıfır fonksiyonu, $a$ harflerinin sayısının $2$ modülündeki değeri, $b$ harflerinin sayısının $2$ modülündeki değeri ve uzunluğun $2$ modülündeki değeri.

::: figure fig:adj-hom-sets {fig=f6-adj-hom-sets width=0.85}
Serbest monoid eşlenikliğinin hom-kümeleri arasındaki doğal birebir örten fonksiyon, iki ok sütunu olarak. Solda: $S = \{a, b\}$ üzerindeki serbest monoidden toplamaya göre $\mathbb{Z}/2$ monoidine giden dört monoid homomorfizması. Burada $|w|_a$, $w$ kelimesindeki $a$ harflerinin sayısıdır. Sağda: $S$'den $U(\mathbb{Z}/2)$'ye giden dört fonksiyon. Birebir örten fonksiyon, bir $h$ homomorfizmasını harflere kısıtlamasına, yani $U(h) \circ \eta_S$ fonksiyonuna gönderir. Program, uzunluğu en çok $3$ olan kelimelerden $\mathbb{Z}/2$'ye giden bütün fonksiyonları listeler ve boş kelimeyi $0$'a, bir $uv$ art arda yazımını $h(u) + h(v)$'ye gönderenleri tutar. Tam olarak dört tanesinin kaldığını, bunların sol sütundaki dört fonksiyon olduğunu ve kısıtlamanın $S \to \mathbb{Z}/2$ fonksiyonları üzerine birebir örten olduğunu kontrol eder.
:::

## Birim ve kobirim

$\varphi$ fonksiyonu birim morfizmaları iki özel morfizma ailesine gönderir. Her $X$ için $F(X)$'in birim morfizması bir $F(X) \to F(X)$ morfizmasıdır ve devriği bir $X \to G(F(X))$ morfizmasıdır. Her $Y$ için $G(Y)$'nin birim morfizması bir $G(Y) \to G(Y)$ morfizmasıdır ve devriği bir $F(G(Y)) \to Y$ morfizmasıdır.

::: definition def:adj-unit-counit (Birim ve kobirim)
$\varphi$, bir $F \dashv G$ eşlenikliği olsun. Şu aileye **eşlenikliğin birimi** (unit of an adjunction) denir:
$$ \eta_X = \varphi_{X, F(X)}(1_{F(X)}) \colon X \to G(F(X)) , $$
şu aileye de **eşlenikliğin kobirimi** (counit of an adjunction) denir:
$$ \varepsilon_Y = \varphi^{-1}_{G(Y), Y}(1_{G(Y)}) \colon F(G(Y)) \to Y . $$
Şu iki eşitliğe **üçgen özdeşlikleri** (triangle identities) denir:
$$ \varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)} , \qquad G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)} , $$
burada $X$, $\mathcal{C}$'nin, $Y$ de $\mathcal{D}$'nin herhangi bir nesnesidir.
:::

::: lean def:adj-unit-counit
:::

Serbest grupta $\eta_S \colon S \to U(F(S))$, @sec:adj-free içindeki gibi harflerin içerilmesidir. $\varepsilon_G \colon F(U(G)) \to G$ kobirimi, harflere kısıtlaması $U(G)$'nin birim fonksiyonu olan homomorfizmadır. $F(U(G))$'nin harfleri $G$'nin elemanlarıdır, bu yüzden $\varepsilon_G$, bir $g_1^{\pm 1} \cdots g_n^{\pm 1}$ kelimesini $G$'de hesaplanan $g_1^{\pm 1} \cdots g_n^{\pm 1}$ çarpımına gönderir. Yani kelimelerin değerini hesaplar. Serbest modülde $\varepsilon_N \colon R^{(N)} \to N$, bir $\sum r_n e_n$ biçimsel doğrusal bileşimini $N$'nin $\sum r_n n$ elemanına gönderir. Serbest monoidde $\varepsilon_M$, $M$'nin elemanlarından oluşan bir kelimenin çarpımını hesaplar.

Sıradaki teorem bu bölümün ana aracıdır. Birimin ve kobirimin eşlenikliği belirlediğini ve üçgen özdeşliklerini sağlayan herhangi iki doğal dönüşümün bir eşleniklikten geldiğini gösterir.

::: theorem thm:adj-unit-counit (Birim ve kobirimle eşleniklikler)
$F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{C}$ funktörler olsun.

1. $\varphi$, birimi $\eta$ ve kobirimi $\varepsilon$ olan bir $F \dashv G$ eşlenikliği olsun. O zaman $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ doğal dönüşümlerdir, üçgen özdeşlikleri geçerlidir ve her $h \colon F(X) \to Y$ ile $f \colon X \to G(Y)$ için
$$ \varphi(h) = G(h) \circ \eta_X , \qquad \varphi^{-1}(f) = \varepsilon_Y \circ F(f) $$ {#eq:adj-transpose}
olur.
2. Tersine, $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ üçgen özdeşliklerini sağlayan doğal dönüşümler olsun. O zaman $\varphi(h) = G(h) \circ \eta_X$ fonksiyonları, birimi $\eta$ ve kobirimi $\varepsilon$ olan bir $F \dashv G$ eşlenikliği oluşturur.
:::

::: proof
1. @eq:adj-natural içinde $u = 1_X$ ve $h = 1_{F(X)}$ alın, $k$'yi $h$ diye yeniden adlandırın: bu $\varphi(h) = G(h) \circ \varphi(1_{F(X)}) = G(h) \circ \eta_X$ verir. Aynı biçimde, @eq:adj-natural-inverse eşitliğinde $k = 1_Y$, $f$ yerine $1_{G(Y)}$ ve $u$ yerine $f \colon X \to G(Y)$ alınca $\varphi^{-1}(f) = \varepsilon_Y \circ F(f)$ bulunur.

$\eta$'nın doğallığı için $u \colon X \to X'$ olsun. $h = F(u)$ ile @eq:adj-transpose gereğince $\varphi(F(u)) = G(F(u)) \circ \eta_X$ olur. $h = 1_{F(X')}$ ile @eq:adj-natural gereğince $\varphi(1_{F(X')} \circ F(u)) = \eta_{X'} \circ u$ olur. Böylece $G(F(u)) \circ \eta_X = \eta_{X'} \circ u$ bulunur. $\varepsilon$'nun doğallığı ikinci formülden aynı biçimde çıkar: $k \colon Y \to Y'$ için hem $k \circ \varepsilon_Y$ hem $\varepsilon_{Y'} \circ F(G(k))$, $\varphi^{-1}(G(k))$'ya eşittir.

Üçgen özdeşlikleri için formülleri birim morfizmalarına uygulayın:
$$ 1_{F(X)} = \varphi^{-1}(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) , \qquad 1_{G(Y)} = \varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} . $$

2. $f \colon X \to G(Y)$ için $\psi(f) = \varepsilon_Y \circ F(f)$ olsun. $h \colon F(X) \to Y$ için $\varepsilon$'nun doğallığı ve birinci üçgen özdeşliği şunu verir:
$$ \psi(\varphi(h)) = \varepsilon_Y \circ F(G(h)) \circ F(\eta_X) = h \circ \varepsilon_{F(X)} \circ F(\eta_X) = h . $$
$f \colon X \to G(Y)$ için $\eta$'nın doğallığı ve ikinci üçgen özdeşliği şunu verir:
$$ \varphi(\psi(f)) = G(\varepsilon_Y) \circ G(F(f)) \circ \eta_X = G(\varepsilon_Y) \circ \eta_{G(Y)} \circ f = f . $$
Demek ki $\varphi$ ve $\psi$ birbirinin tersi olan birebir örten fonksiyonlardır. @eq:adj-natural için $u \colon X' \to X$ ve $k \colon Y \to Y'$ olsun. $\eta$'nın doğallığı gereğince şu olur:
$$ \varphi(k \circ h \circ F(u)) = G(k) \circ G(h) \circ G(F(u)) \circ \eta_{X'} = G(k) \circ G(h) \circ \eta_X \circ u = G(k) \circ \varphi(h) \circ u . $$
Son olarak $\varphi(1_{F(X)}) = \eta_X$ ve $\psi(1_{G(Y)}) = \varepsilon_Y$ olduğundan $\varphi$'nin birimi ve kobirimi $\eta$ ve $\varepsilon$'dur.
:::

::: lean thm:adj-unit-counit
:::

Böylece bir eşleniklik, üçgen özdeşliklerini sağlayan bir $(F, G, \eta, \varepsilon)$ dörtlüsüdür ve hiçbir birebir örten fonksiyon yazmadan bir eşlenikliği kontrol edebiliriz. @fig:adj-triangles içindeki resim iki özdeşliği çizer. Bir $X$ kümesi üzerindeki serbest monoidde $F(\eta_X)$ morfizması, bir $x_1 \cdots x_n$ kelimesini tek harfli kelimelerden oluşan $(x_1) \cdots (x_n)$ kelimesine çevirir ve $\varepsilon_{F(X)}$ bunları tekrar ardı ardına yazıp $x_1 \cdots x_n$ yapar. Bir $M$ monoidi için $\eta_{U(M)}$ fonksiyonu $m$'yi tek harfli $(m)$ kelimesine çevirir ve $U(\varepsilon_M)$ onu çarparak $m$'ye döndürür.

::: figure fig:adj-triangles {fig=f6-adj-triangles width=0.9}
Serbest monoid eşlenikliği için kontrol edilen iki üçgen özdeşliği. Solda: $F(\eta_X)$ ve ardından $\varepsilon_{F(X)}$, $F(X)$'in birim morfizmasıdır. Sağda: $\eta_{G(Y)}$ ve ardından $G(\varepsilon_Y)$, $G(Y)$'nin birim morfizmasıdır. Burada $F$ bir kümeyi kelimelerden oluşan serbest monoidine gönderir, $G$ yapıyı unutur, $\eta_X$ bir harfi uzunluğu bir olan kelimeye gönderir ve $\varepsilon_M$, bir $M$ monoidinin elemanlarından oluşan bir kelimenin çarpımını hesaplar. Program sol özdeşliği $X = \{a, b\}$ üzerinde uzunluğu en çok $3$ olan bütün kelimelerde kontrol eder: $F(\eta_X)$ bir kelimeyi tek harfli kelimelerinden oluşan kelimeye çevirir ve $\varepsilon_{F(X)}$ onları tekrar ardı ardına yazar. Sağ özdeşliği toplamaya göre $\mathbb{Z}/3$ monoidi ve çarpmaya göre $\{0, 1\}$ monoidi için kontrol eder: bir $m$ elemanı $(m)$ kelimesi olur ve bu kelime çarpılınca $m$ olur.
:::

## Üçgen özdeşliklerini makineyle kontrol etmek

Sonlu kategorilerde @thm:adj-unit-counit, “bu bir eşleniklik mi?” sorusunu sonlu bir kontrole çevirir. `galois` paketi sonlu bir kategoriyi @sec:cat-definition içindeki tablolarla, bir funktörü iki tablosuyla ve bir doğal dönüşümü bileşenlerinin listesiyle saklar. `Adjunction` tipinin `Check` yöntemi önce $F$ ile $G$'nin funktör olduğunu test eder. Sonra her $\eta_x$'in $x$'ten $G(F(x))$'e, her $\varepsilon_y$'nin $F(G(y))$'den $y$'ye gittiğini, $\eta$ ve $\varepsilon$'nun doğal olduğunu ve iki üçgen özdeşliğinin geçerli olduğunu test eder.

::: algorithm alg:adj-triangles (Sonlu kategoriler arasındaki bir eşlenikliğin üçgen özdeşlikleri)
1. $F$ ve $G$'nin funktör olduğunu, $\eta$ ve $\varepsilon$'nun bileşenlerinin uçlarının doğru olduğunu kontrol edin
2. $\mathcal{C}$'nin her $f \colon x \to x'$ morfizması için $G(F(f)) \circ \eta_x = \eta_{x'} \circ f$ olduğunu kontrol edin
3. $\mathcal{D}$'nin her $g \colon y \to y'$ morfizması için $g \circ \varepsilon_y = \varepsilon_{y'} \circ F(G(g))$ olduğunu kontrol edin
4. $\mathcal{C}$'nin her $x$ nesnesi için:
5. | $\varepsilon_{F(x)} \circ F(\eta_x) = 1_{F(x)}$ olduğunu kontrol edin
6. $\mathcal{D}$'nin her $y$ nesnesi için:
7. | $G(\varepsilon_y) \circ \eta_{G(y)} = 1_{G(y)}$ olduğunu kontrol edin
:::

::: lean alg:adj-triangles
:::

Son iki döngü paketin şu satırlarıdır.

```go file=examples/F6/galois/galois.go region=triangles
for x := 0; x < C.Objects; x++ {
    if D.Comp[a.Counit[F.Ob[x]]][F.Mor[a.Unit[x]]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("galois: the left triangle fails at %d", x)
    }
}
for y := 0; y < D.Objects; y++ {
    if C.Comp[G.Mor[a.Counit[y]]][a.Unit[G.Ob[y]]] != C.Id[G.Ob[y]] {
        return fmt.Errorf("galois: the right triangle fails at %d", y)
    }
}
```

`TestTriangles` testi, nesneleri $0$, $1$ ve $2$ olan ve morfizmaları $u \colon 0 \to 1$, $v \colon 0 \to 2$ ile $p \circ u = q \circ u = v$ koşulunu sağlayan $p, q \colon 1 \to 2$ olan bir $\mathcal{C}$ kategorisi alır. $0$ nesnesi başlangıç nesnesidir. $\mathsf{1}$, bir nesnesi ve bir morfizması olan kategori olsun, $F \colon \mathsf{1} \to \mathcal{C}$ funktörü $0$ nesnesini seçsin ve $G \colon \mathcal{C} \to \mathsf{1}$ bu yöndeki tek funktör olsun. $y$'deki kobirim $0 \to y$ morfizmasıdır ve `Check`, $F \dashv G$ eşlenikliğini kabul eder. $F$ bunun yerine $1$ nesnesini seçerse kobirim olacak bir $1 \to 0$ morfizması yoktur, bu yüzden hiçbir seçim geçemez ve `Check` testin denediği seçimi reddeder. Genel olarak, bir $X$ nesnesini seçen $\mathsf{1} \to \mathcal{C}$ funktörü, ancak ve ancak $X$ başlangıç nesnesi ise $\mathcal{C} \to \mathsf{1}$ funktörünün sol eşleniğidir. Gerçekten, $\mathcal{C}(X, Y) \cong \mathsf{1}(\ast, \ast)$ birebir örten fonksiyonu, her $Y$ için tek bir $X \to Y$ morfizması olduğunu söyler.

## Evrensel oklar

$\eta_S$ fonksiyonuyla birlikte $F(S)$ serbest grubu bir evrensel oktur: $S$'den bir gruba giden her fonksiyon onun üzerinden tek bir biçimde çarpanlara ayrılır. Bir sol eşlenik, her nesne için bir evrensel okun seçilmesidir.

::: definition def:adj-universal-arrow (Evrensel ok)
$G \colon \mathcal{D} \to \mathcal{C}$ bir funktör ve $X$, $\mathcal{C}$'nin bir nesnesi olsun. $X$'ten $G$'ye bir **evrensel ok** (universal arrow), $\mathcal{D}$'nin bir $A$ nesnesi ile bir $\eta \colon X \to G(A)$ morfizmasından oluşan ve şu özelliği taşıyan bir $(A, \eta)$ çiftidir: $\mathcal{D}$'nin her $Y$ nesnesi ve her $f \colon X \to G(Y)$ için $G(h) \circ \eta = f$ olan tek bir $h \colon A \to Y$ vardır. Dual olarak, bir $F \colon \mathcal{C} \to \mathcal{D}$ funktöründen $\mathcal{D}$'nin bir $Y$ nesnesine bir evrensel ok, $\varepsilon \colon F(B) \to Y$ olan ve her $f \colon F(X) \to Y$ morfizmasının tek bir $h \colon X \to B$ için $\varepsilon \circ F(h)$ olduğu bir $(B, \varepsilon)$ çiftidir.
:::

::: lean def:adj-universal-arrow
:::

$X$'ten $G$'ye bir evrensel ok, @def:yon-universal-element içindeki gibi $\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$ funktörünün bir evrensel elemanıdır: eleman $\eta \in \mathcal{C}(X, G(A))$'dır ve funktör $h$'yi $f \mapsto G(h) \circ f$ fonksiyonuna gönderir. Böylece @thm:yon-unique gereğince, $X$'ten $G$'ye giden iki evrensel ok $(A, \eta)$ ve $(A', \eta')$, $G(h) \circ \eta = \eta'$ olan tek bir $h \colon A \to A'$ ile ilişkilidir ve $h$ bir izomorfizmadır. Üç örnek:

1. $(F(S), \eta_S)$, @thm:pres-universal gereğince, $S$ kümesinden $U \colon \mathsf{Grp} \to \mathsf{Set}$ funktörüne giden bir evrensel oktur.
2. Bir $G$ grubu için $\pi \colon G \to G/G'$ bölüm dönüşümü, A3, @prop:hom-abelianization gereğince, $G$'den $\mathsf{Ab} \to \mathsf{Grp}$ içerme funktörüne giden bir evrensel oktur.
3. Tam regüler bir $X$ uzayı için $\iota \colon X \to \beta X$ gömmesi, G1, @def:tych-stone-cech gereğince, $X$'ten kompakt Hausdorff uzaylarının $\mathsf{Top}$ içine içerilmesine giden bir evrensel oktur.

::: theorem thm:adj-universal-arrows (Evrensel oklardan sol eşlenikler)
$G \colon \mathcal{D} \to \mathcal{C}$ bir funktör olsun. O zaman $G$'nin bir sol eşleniği, ancak ve ancak $\mathcal{C}$'nin her $X$ nesnesinin $G$'ye giden bir $(A_X, \eta_X)$ evrensel oku varsa vardır. Bu durumda $X \mapsto A_X$ atamasını, $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ doğal olacak biçimde bir $F$ funktörü yapmanın tek bir yolu vardır ve o zaman $F \dashv G$ olur ve birim $\eta$'dır.
:::

::: proof
$\varphi$, birimi $\eta$ olan bir $F \dashv G$ eşlenikliği olsun. @thm:adj-unit-counit gereğince $\varphi(h) = G(h) \circ \eta_X$ olur. $\varphi$ birebir örten olduğundan her $f \colon X \to G(Y)$, tek bir $h$ için $G(h) \circ \eta_X$'e eşittir. Demek ki $(F(X), \eta_X)$ bir evrensel oktur.

Tersine, her $X$ için bir $(A_X, \eta_X)$ evrensel oku seçin ve $F(X) = A_X$ alın. $u \colon X \to X'$ için $\eta_{X'} \circ u \colon X \to G(F(X'))$ morfizması, tek bir $h \colon F(X) \to F(X')$ için $G(h) \circ \eta_X$ biçiminde çarpanlara ayrılır ve $F(u) = h$ alırız. Böylece $G(F(u)) \circ \eta_X = \eta_{X'} \circ u$ olur, bu da $\eta$'nın doğallığıdır ve teklik, $F(u)$ için başka hiçbir seçimin $\eta$'yı doğal yapmadığını gösterir. $F$ bir funktördür: $1_{F(X)}$, $\eta_X$'i çarpanlara ayırır ve $F(u') \circ F(u)$, $\eta_{X''} \circ u' \circ u$'yu çarpanlara ayırır, bu yüzden teklik gereğince bunlar $F(1_X)$ ve $F(u' \circ u)$'dur.

$h \colon F(X) \to Y$ için $\varphi(h) = G(h) \circ \eta_X$ olsun. Evrensel özellik gereğince bu birebir örtendir. $\varphi(k \circ h) = G(k) \circ \varphi(h)$ olduğundan $Y$'de doğaldır. $X$'te de doğaldır, çünkü $u \colon X' \to X$ için şu olur:
$$ \varphi(h \circ F(u)) = G(h) \circ G(F(u)) \circ \eta_{X'} = G(h) \circ \eta_X \circ u = \varphi(h) \circ u . $$
Demek ki $\varphi$ bir eşlenikliktir ve $\varphi(1_{F(X)}) = \eta_X$ onun birimidir.
:::

::: lean thm:adj-universal-arrows
:::

İspat her nesne için bir evrensel ok seçer. Nesneler $\mathsf{Set}$'te olduğu gibi bir öz sınıf oluşturduğunda bu, seçim aksiyomunun sınıflar için bir biçimini kullanır ve temeller üzerine kitaplar bu noktayı ele alır. Bu bölümün örneklerinde indirgenmiş kelimelerin grubu gibi doğal bir seçim vardır. Dualite gereğince, $F \colon \mathcal{C} \to \mathcal{D}$ funktörünün bir sağ eşleniği, ancak ve ancak her $Y$ için $F$'den gelen bir $(B_Y, \varepsilon_Y)$ evrensel oku varsa vardır.

::: check chk:adj-definition
1. Serbest Abel grubu eşlenikliği $\mathbb{Z}^{(-)} \dashv U$ için $\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$ kobirimini tanımlayın ve $A = \mathbb{Z}/7$ için $\varepsilon_A(3 e_1 - 2 e_5)$ değerini hesaplayın.
2. Serbest grup eşlenikliğinin birinci üçgen özdeşliğini $s$ harfi üzerinde kontrol edin: $F(\eta_S)(s)$ değerini, sonra onun $\varepsilon_{F(S)}$ altındaki değerini hesaplayın.
3. Serbest grup eşlenikliğinde $f \colon S \to U(G)$ bir fonksiyon olsun. @eq:adj-transpose eşitliğinin öngördüğü gibi $\varepsilon_G \circ F(f)$ dönüşümünün, @thm:pres-universal içindeki $\bar f$ homomorfizması olduğunu gösterin.
:::

---
title: Funktörler
source: content/F6-category-theory/02-functors/01-fnt-functors.md
source_hash: "e83a5285"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grup homomorfizması çarpımı ve birimi korur. Funktör aynı fikrin bir üst düzeydeki hâlidir: bileşkeyi ve birim morfizmaları koruyan, kategoriler arasındaki bir dönüşümdür.

## Tanım

::: definition def:fnt-functor (Funktör)
$\mathcal{C}$ ve $\mathcal{D}$ birer kategori olsun. Bir **funktör** (functor) $F \colon \mathcal{C} \to \mathcal{D}$ şunları atar:

1. $\mathcal{C}$ kategorisinin her $X$ nesnesine, $\mathcal{D}$ kategorisinin bir $F(X)$ nesnesini ve
2. $\mathcal{C}$ kategorisinin her $f \colon X \to Y$ morfizmasına, $\mathcal{D}$ kategorisinin bir $F(f) \colon F(X) \to F(Y)$ morfizmasını.

Bunlar her $X$ nesnesi için $F(1_X) = 1_{F(X)}$ olacak biçimde ve $g \circ f$ tanımlı olduğunda $F(g \circ f) = F(g) \circ F(f)$ olacak biçimde atanır.
:::

::: lean def:fnt-functor
:::

Çoğu zaman $F(X)$ ve $F(f)$ yerine $FX$ ve $Ff$ yazarız. İki yasa, $F$'nin $\mathcal{C}$ kategorisinin her değişmeli diyagramını $\mathcal{D}$ kategorisinin bir değişmeli diyagramına götürdüğünü söyler. $h = g \circ f$ üçgeni, $F(h) = F(g) \circ F(f)$ üçgenine gider.

İki funktör her zaman vardır. Birim funktör $1_{\mathcal{C}}$ her nesneyi ve her morfizmayı kendisine gönderir. $\mathcal{D}$ kategorisinin bir $D$ nesnesi için, değeri $D$ olan sabit funktör her nesneyi $D$'ye, her morfizmayı $1_D$'ye gönderir. $F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{E}$ funktörlerinin bir $G \circ F$ bileşkesi vardır: $(G \circ F)(X) = G(F(X))$ ve $(G \circ F)(f) = G(F(f))$. Bu bir funktördür, çünkü $G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f))$ olur ve aynısı birim morfizmalar için de geçerlidir.

## Unutkan ve serbest funktörler

::: example ex:fnt-forgetful (Unutkan funktörler)
Bir **unutkan funktör** (forgetful functor), bir nesnenin yapısının bir kısmını tutar, gerisini unutur.

1. $U \colon \mathsf{Grp} \to \mathsf{Set}$, bir grubu eleman kümesine, bir homomorfizmayı da onun fonksiyonuna gönderir. Birim morfizmalar birim fonksiyonlara gider ve homomorfizmaların bileşkesi, fonksiyonlarının bileşkesidir.
2. $\mathsf{Ring} \to \mathsf{Ab}$, bir $R$ halkasını $(R, +)$ değişmeli grubuna gönderir ve çarpımı unutur. Bir halka homomorfizması toplamları korur, bu yüzden toplamsal grupların bir homomorfizmasıdır.
3. $\mathsf{Top} \to \mathsf{Set}$ topolojiyi unutur, $\mathsf{Vect}_K \to \mathsf{Ab}$ ise skalerleri unutur.
4. $\mathsf{Ab} \to \mathsf{Grp}$, çarpımın değişmeli olduğunu unutur. Bu funktör, bir alt kategorinin içerme funktörü gibi, her nesneyi ve her morfizmayı kendisine gönderir.
:::

Öbür yön daha zordur, çünkü yapının kurulması gerekir. Bir **serbest funktör** (free functor), bir küme üzerindeki serbest nesneyi kurar.

::: example ex:fnt-free (Serbest funktörler)
1. Serbest grup, bir $F \colon \mathsf{Set} \to \mathsf{Grp}$ funktörü verir. Bir $S$ kümesi, $S$ içindeki indirgenmiş kelimelerin $F(S)$ grubuna gider (A3, Bölüm 11). Bir $f \colon S \to T$ fonksiyonu, her $s$ harfini $f(s)$ ile değiştirip indirgeyen $F(f) \colon F(S) \to F(T)$ homomorfizmasına gider. Evrensel özelliğe göre $F(f)$, harfler üzerinde $f$ ile uyuşan tek homomorfizmadır. Funktör yasaları bu teklikten çıkar: $F(g) \circ F(f)$ ve $F(g \circ f)$ ikisi de harfler üzerinde $g \circ f$ ile uyuşur.
2. Serbest vektör uzayı $\mathsf{Set} \to \mathsf{Vect}_K$ funktörünü verir. Bir $S$ kümesi, bir sonlu küme dışında sıfır olan $S \to K$ fonksiyonlarının $K^{(S)}$ uzayına gider. Bu uzayın tabanı $e_s$, $s \in S$ elemanlarıdır. Bir $f$ fonksiyonu, $e_s \mapsto e_{f(s)}$ olan doğrusal dönüşüme gider.
3. Aynı biçimde $\mathbb{Z}^{(S)}$ serbest değişmeli grubu $\mathsf{Set} \to \mathsf{Ab}$ funktörünü verir.
:::

@fig:cat-opening içindeki (a) panelinin serbest grubunda iki tür ok vardı: kümeler arasındaki fonksiyonlar ve homomorfizmalar. $F$ ve $U$ funktörleri bu iki türü birbirine bağlar. Bölüm 6, bunların bir eşlenik funktör çifti olduğunu gösterir.

## Önceki kitaplardan funktörler

::: example ex:fnt-functors (Daha fazla funktör)
1. *Değişmelileştirme.* Bir $G$ grubunu, en büyük değişmeli bölüm grubu olan $G/G'$ grubuna gönderin (A3, @prop:hom-abelianization). Bir $f \colon G \to H$ homomorfizması komütatörleri komütatörlere götürür, bu yüzden $f(G') \subseteq H'$ olur ve $f$, $\bar f \colon G/G' \to H/H'$, $gG' \mapsto f(g)H'$ dönüşümünü doğurur. Yasalar geçerlidir, çünkü $\bar f$ temsilciler üzerinden hesaplanır. Bu bir $\mathsf{Grp} \to \mathsf{Ab}$ funktörüdür.
2. *Yol bileşenleri.* Bir $X$ uzayını, yol bileşenlerinin $\pi_0(X)$ kümesine gönderin (G1, @def:tcon-path-component). Sürekli bir $f \colon X \to Y$ dönüşümü, $x$'ten $x'$'ye giden bir yolu $f(x)$'ten $f(x')$'ye giden bir yola götürür. Böylece her yol bileşenini tek bir yol bileşeninin içine götürür ve bir $\pi_0(f) \colon \pi_0(X) \to \pi_0(Y)$ fonksiyonu verir. Bu bir $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$ funktörüdür.
3. *Kuvvet kümesi.* Bir $X$ kümesini kuvvet kümesi $\mathcal{P}(X)$'e, bir $f \colon X \to Y$ fonksiyonunu da doğrudan görüntü $\mathcal{P}(f) \colon S \mapsto f(S)$'ye gönderin. O zaman $\mathcal{P}(g \circ f)(S) = g(f(S))$ ve $\mathcal{P}(1_X)(S) = S$ olur. Bu, $\mathsf{Set} \to \mathsf{Set}$ kovaryant kuvvet kümesi funktörüdür.
4. *Monoidler ve ön sıralamalar.* $M$ ve $N$ birer monoid olsun. Bir $\mathsf{B}M \to \mathsf{B}N$ funktörü tek nesneyi tek nesneye, morfizmaları, yani $M$'nin elemanlarını, $N$'nin elemanlarına gönderir. Yasalar $F(1) = 1$ ve $F(ab) = F(a) F(b)$ olduğunu söyler. Yani bir $\mathsf{B}M \to \mathsf{B}N$ funktörü bir monoid homomorfizmasıdır. Aynı biçimde, iki ön sıralamanın kategorileri arasındaki bir funktör, @fig:fnt-functor içindeki gibi monoton bir dönüşümdür: $x \le y$ ise bir $x \to y$ oku vardır, dolayısıyla bir $F(x) \to F(y)$ oku da vardır.
:::

## Bir funktör neyi korur

Bir funktör, bileşkeler arasındaki her eşitliği korur. Bölüm 1'deki, böyle bir eşitlikle tanımlanan her kavram da korunur.

::: proposition prop:fnt-preserves-iso (Funktörler izomorfizmaları korur)
$F \colon \mathcal{C} \to \mathcal{D}$ bir funktör olsun. $f \colon X \to Y$, $\mathcal{C}$ kategorisinde bir izomorfizma ise $F(f)$, $\mathcal{D}$ kategorisinde bir izomorfizmadır ve $F(f)^{-1} = F(f^{-1})$ olur. Yani $X \cong Y$ ise $F(X) \cong F(Y)$ olur.
:::

::: proof
$F(f^{-1}) \circ F(f) = F(f^{-1} \circ f) = F(1_X) = 1_{F(X)}$ olur ve aynı biçimde $F(f) \circ F(f^{-1}) = 1_{F(Y)}$ olur.
:::

::: lean prop:fnt-preserves-iso
:::

Bu önerme, iki nesnenin izomorf olmadığını göstermek için hızlı bir testtir. $\mathbb{R}$ ve $\mathbb{R} \setminus \{0\}$ uzayları homeomorf değildir, çünkü $\pi_0$ onları $1$ ve $2$ elemanlı kümelere gönderir. $S_3$ ve $\mathbb{Z}/6$ grupları izomorf değildir, çünkü değişmelileştirme onları $\mathbb{Z}/2$ ve $\mathbb{Z}/6$'ya gönderir. Bölüm sonundaki Lean alıştırması bu önermeyi Mathlib'de ispatlar.

Aynı ispat, bir funktörün parçalanan monomorfizmaları ve parçalanan epimorfizmaları koruduğunu gösterir. Bütün monomorfizmaları korumaz. $\mathsf{2}$ kategorisinde $u \colon 0 \to 1$ oku bir monomorfizmadır, nitekim bir ön sıralamanın her oku öyledir. $F \colon \mathsf{2} \to \mathsf{Set}$ funktörü $0$'ı $\{a, b\}$'ye, $1$'i $\{c\}$'ye ve $u$'yu sabit fonksiyona göndersin. Bu bir funktördür ve $F(u)$ birebir değildir, dolayısıyla $\mathsf{Set}$ kategorisinin bir monomorfizması değildir.

## Bir funktörü kontrol etmek

Sonlu kategoriler için yasalar sonlu bir testtir. `functors` paketi bir funktörü iki liste olarak saklar: her nesnenin görüntüsü ve her morfizmanın görüntüsü. Bunlar `fincat` tablolarındaki sayılar olarak tutulur.

::: algorithm alg:fnt-check (Sonlu kategoriler arasındaki bir dönüşüm funktör müdür?)
1. $\mathcal{C}$ kategorisinin her $f \colon x \to y$ morfizması için
2. | $F(f)$, $F(x)$'ten $F(y)$'ye gitmiyorsa “hayır” döndürün
3. $\mathcal{C}$ kategorisinin her $x$ nesnesi için
4. | $F(1_x) \neq 1_{F(x)}$ ise “hayır” döndürün
5. $g \circ f$ tanımlı olan her $g, f$ çifti için
6. | $F(g \circ f) \neq F(g) \circ F(f)$ ise “hayır” döndürün
7. “funktör” döndürün
:::

::: lean alg:fnt-check
:::

```go file=examples/F6/functors/functors.go region=fcheck
for f := range C.Src {
    if D.Src[F.Mor[f]] != F.Ob[C.Src[f]] || D.Tgt[F.Mor[f]] != F.Ob[C.Tgt[f]] {
        return fmt.Errorf("F(%s) does not go from F(source) to F(target)", C.Name(f))
    }
}
for x := 0; x < C.Objects; x++ {
    if F.Mor[C.Id[x]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("F does not send the identity of %d to an identity", x)
    }
}
for g := range C.Src {
    for f := range C.Src {
        if gf := C.Comp[g][f]; gf != fincat.None && F.Mor[gf] != D.Comp[F.Mor[g]][F.Mor[f]] {
            return fmt.Errorf("F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(g), C.Name(f))
        }
    }
}
```

`TestMonotoneMapIsAFunctor` testi, @fig:fnt-functor içindeki funktörü kurar ve kontrol eder. `TestBrokenFunctor` testi, paralel çifti kendisine eşler, $1$ nesnesinin birim morfizmasını $0$'ın birim morfizmasına gönderir ve kontrolün başarısız olduğunu görür. Bu morfizma $F(1)$'den $F(1)$'e gitmez. $m$ morfizmalı kategoriler için kontrol yaklaşık $m^2$ adım yapar.

::: check chk:fnt-functors
1. Değişmelileştirme funktörü, bir permütasyonu işaretine gönderen $S_3 \to \{\pm 1\}$ homomorfizmasına ne yapar?
2. $F \colon \mathsf{B}(\mathbb{Z}, +) \to \mathsf{B}(\mathbb{Z}, +)$, $n$'yi $3n$'ye göndersin. $F$ bir funktör müdür? $n \mapsto n + 1$ bir funktör müdür?
3. Çemberin ve sekiz şeklinin, iki ayrık çemberden oluşan uzaya homeomorf olmadığını göstermek için $\pi_0$'ı kullanın.
:::

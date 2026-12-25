---
title: "Homotopi kategorisi üçgenlenmiştir"
source: content/A10-homological-algebra/11-triangulated-categories/03-tria-homotopy-category.md
source_hash: "ec6eaebb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

$\mathcal{A}$ toplamsal bir kategori olsun. $\mathsf{K}(\mathcal{A})$'da bir üçgene, $\mathsf{K}(\mathcal{A})$'da bir koni üçgenine izomorf ise seçkin deriz; koni üçgeni,
$$ A \xrightarrow{\ f\ } B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] $$
@eq:lexh-triangle içindeki gibidir.

::: theorem thm:tria-homotopy-category (Homotopi kategorisi)
$\mathsf{K}(\mathcal{A})$, komplekslerin kaydırması ve bu seçkin üçgenlerle, üçgenlenmiş bir kategoridir. Aynısı $\mathsf{K}^+(\mathcal{A})$, $\mathsf{K}^-(\mathcal{A})$ ve $\mathsf{K}^b(\mathcal{A})$ için de geçerlidir.
:::

::: proof
*TR1.* Sınıf izomorfizma altında kapalıdır ve her morfizmanın bir koni üçgeni vardır. @ex:lexh-cones gereğince $\operatorname{cone}(1_A)$ büzülebilirdir, dolayısıyla $1_A$'nın koni üçgeni $A \xrightarrow{1} A \to 0 \to A[1]$'e izomorftur.

*TR2.* $(u, v, w)$ bir koni üçgenine izomorf ise $(v, w, -u[1])$ onun döndürülmüş biçimine izomorftur; bu da @thm:lexh-rotation gereğince seçkindir. Tersine, $(v, w, -u[1])$ seçkin olsun. Onu iki kez daha döndürürüz ve $(-u[1], -v[1], -w[1])$ seçkin olur. Demek ki bu üçgenden bir $(g, \iota, \pi)$ koni üçgenine bir $(a, b, c)$ izomorfizması vardır. O zaman $(a, b, -c)$, $(u[1], v[1], w[1])$'den $(-g, \iota, \pi)$'ye bir izomorfizmadır. Onu $-1$ kadar kaydırın. Aynı $\iota$ ve $\pi$ ile $\operatorname{cone}(g)[-1] = \operatorname{cone}(-g[-1])$ olduğundan $(u, v, w)$ üçgeni $-g[-1]$'in koni üçgenine izomorftur.

*TR3.* İki koni üçgenini, $f\colon A \to B$ ile $f'\colon A' \to B'$'nün koni üçgenlerini ele almak yeter. $s^i\colon A^i \to B'^{i-1}$ olmak üzere $bf - f'a = ds + sd$ olsun. Şöyle koyun:
$$ c(x, y) = (ax,\ by + sx) . $$ {#eq:tria-fill}
O zaman $cd(x, y) - dc(x, y) = (0,\ bfx - sdx - f'ax - dsx) = 0$ olur, dolayısıyla $c$ bir kompleks morfizmasıdır. Ayrıca $c\iota = \iota' b$ ve $\pi' c = a[1]\pi$'dir.

*TR4.* @prop:tria-five için yalnızca TR1-TR3 aksiyomlarını kullandık. Onun ispatı gereğince @eq:tria-three içindeki üç üçgen, ilk iki nesne üzerinde birim dönüşümle, koni üçgenlerine izomorftur. Bu yüzden $u\colon X \to Y$ ve $v\colon Y \to Z$ kompleks morfizmaları, $P = \operatorname{cone}(u)$, $R = \operatorname{cone}(vu)$ ve $Q = \operatorname{cone}(v)$ olsun. Şöyle koyun:
$$ f(x, y) = (x,\ vy), \qquad g(x, z) = (ux,\ z) . $$ {#eq:tria-octahedron-maps}
İkisi de diferansiyellerle değişmelidir. @eq:tria-octahedron içindeki dört eşitlik kompleks morfizmaları için geçerlidir. Üçüncü dönüşüm $h = i[1]q\colon Q \to P[1]$'dir ve $h(y, z) = (0, y)$ olur.

$(f, g, h)$'yi $f$'nin $(f, \iota, \pi)$ koni üçgeniyle karşılaştırırız. $\operatorname{cone}(f)$ kompleksinin elemanları $(x', y', x, z)$'dir; burada $(x', y')$, $P[1]$'den, $(x, z)$ ise $R$'den gelir. Diferansiyeli şudur:
$$ d(x', y', x, z) = \bigl(dx',\ -ux' - dy',\ x' - dx,\ vy' + vux + dz\bigr) . $$
Şöyle koyun:
$$ \psi(x', y', x, z) = (y' + ux,\ z), \qquad \sigma(y, z) = (0, y, 0, z) . $$ {#eq:tria-octahedron-inverse}
O zaman $\psi$ ve $\sigma$, $\operatorname{cone}(f)$ ile $Q$ arasında kompleks morfizmalarıdır. $\psi$ için hem $\psi d$ hem $d\psi$, $(-dy' - udx,\ vy' + vux + dz)$ verir. $\sigma$ için hem $\sigma d$ hem $d\sigma$, $(0, -dy, 0, vy + dz)$ verir. $\psi\sigma = 1$'dir. $H(x', y', x, z) = (x, 0, 0, 0)$ ile şunu elde ederiz:
$$ \begin{aligned} (dH + Hd)(x', y', x, z) &= (dx,\ -ux,\ x,\ 0) + (x' - dx,\ 0,\ 0,\ 0) \\ &= (x', -ux, x, 0) = (1 - \sigma\psi)(x', y', x, z) . \end{aligned} $$
Demek ki $\psi$ bir homotopi denkliğidir. Son olarak $\psi\iota = g$ ve $\pi\sigma = h$'dir. Dolayısıyla $(1, 1, \psi)$, $\mathsf{K}(\mathcal{A})$'da $f$'nin koni üçgeninden $(f, g, h)$'ye bir izomorfizmadır.

Sınırlı komplekslerin bir konisi aynı yandan sınırlıdır, dolayısıyla ispat üç alt kategori için de geçerlidir.
:::

::: lean thm:tria-homotopy-category
:::

Sekizyüzlü, kompleksler için tam anlamıyla sağlanan eşitliklerle geçerlidir. Yalnızca son adım bir homotopi gerektirir.

## İki örnek

::: example ex:tria-octahedron (2 ile ve 3 ile çarpma)
$0$ derecesindeki $\mathbb{Z}$ üzerinde $u = 2$ ve $v = 3$ olsun. Üçüncü nesneler, $n = 2$, $3$ ve $6$ için, $-1$ ve $0$ derecelerindeki $P_n = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$ kompleksleridir. @eq:tria-octahedron-maps gereğince, $-1$ derecesindeki bileşen önce yazılırsa, şu bulunur:
$$ P_2 \xrightarrow{\ f = (1, 3)\ } P_6 \xrightarrow{\ g = (2, 1)\ } P_3 \xrightarrow{\ h\ } P_2[1] . $$
$H^0$ üzerinde bu, $0 \to \mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/6 \to \mathbb{Z}/3 \to 0$'dır. $h$ dönüşümü $P_3^{-1} = \mathbb{Z}$'den $P_2^0 = \mathbb{Z}$'ye $1$'dir. $0$'dan $h$'ye bir homotopi, $h = 3s^0 - 2s^{-1}$ olan bir tam sayı ikilisidir ve $s^0 = s^{-1} = 1$ işe yarar. Dolayısıyla $\mathsf{K}(\mathsf{Ab})$'de $h = 0$'dır ve @prop:tria-mono-splits gereğince $P_6 \cong P_2 \oplus P_3$ olur. Bu, $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$'tür.

$u = v = 2$ için koşul $1 = 2s^0 - 2s^{-1}$'dir ve bunun çözümü yoktur. Dolayısıyla $h \neq 0$'dır ve $P_4$, $P_2 \oplus P_2$ değildir.
:::

::: example ex:tria-vector-spaces (Kaydırması birim olan vektör uzayları)
$k$ bir cisim, $\mathcal{T} = \mathsf{Vect}_k$ ve $X[1] = X$ olsun. $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X$'e, $Y$'de, $Z$'de ve $X$'te tam ise seçkin deyin. Bu, üçgenlenmiş bir kategoridir.

Bunu görmek için *periyodik kompleksler* alın: tek bir $d\colon C \to C$ dönüşümü olan ve $d^2 = 0$ sağlayan $C$ uzayları. Kaydırma $(C, -d)$'dir ve homotopiler $ds + sd$'dir. Yukarıdaki ispatta hiçbir işaret bir dereceye bağlı değildir, dolayısıyla periyodik kompleksler de üçgenlenmiş bir kategori verir. Her $C$, $H(C) = \ker d/\operatorname{im} d$ ile büzülebilir bir kompleksin toplamıdır. Dolayısıyla $H$, $\mathsf{Vect}_k$'ye bir denkliktir ve kaydırma birim olur. $u\colon X \to Y$'nin konisinin kohomolojisi $\ker u \oplus \operatorname{coker} u$'dur. $u$ üzerindeki tam üçgenler, $X \to Y \to \operatorname{coker} u \oplus \ker u \to X$'e izomorf olanlardır.
:::

İkinci örneğin nesnelerinde kompleks yoktur. Üçgenlenmiş bir kategori, ek yapısı olan bir kategoridir ve yapı nereden geldiğini hatırlamaz. @exr:tria-no-model alıştırmasındaki kategori hiçbir kompleksten gelmez.

## Üç koni

::: algorithm alg:tria-octahedron (Dördüncü üçgen)
Girdi: $\mathbb{F}_p$ üzerindeki vektör uzaylarının sınırlı $X$, $Y$, $Z$ kompleksleri, $u$ ve $v$'nin matrisleriyle. Çıktı: $(f, g, h)$ üçgeni ve onu $f$'nin koni üçgeniyle karşılaştıran morfizmalar.

1. $P$, $R$ ve $Q$'yu @alg:lexh-cone ile kurun.
2. $f$, $g$ ve $h$'yi, @eq:tria-octahedron-maps eşitliklerinden, blok matrislerle yazın.
3. $\operatorname{cone}(f)$'yi kurun ve $\psi$, $\sigma$ ve $H$'yi blok matrislerle yazın.
:::

```go file=examples/A10/tria/octahedron.go region=octahedron
    o.F = func(i int) Matrix { // (x, y) -> (x, vy)
        return blocks([]int{X(i + 1), Z(i)}, []int{X(i + 1), Y(i)},
            one(X(i+1)), nil,
            nil, v(i))
    }
    o.G = func(i int) Matrix { // (x, z) -> (ux, z)
        return blocks([]int{Y(i + 1), Z(i)}, []int{X(i + 1), Z(i)},
            u(i+1), nil,
            nil, one(Z(i)))
    }
    o.H = func(i int) Matrix { // (y, z) -> (0, y)
        return blocks([]int{X(i + 2), Y(i + 1)}, []int{Y(i + 1), Z(i)},
            nil, nil,
            one(Y(i+1)), nil)
    }
    o.C = lexh.Cone(o.P, o.R, o.F)
    o.Psi = func(i int) Matrix { // (x', y', x, z) -> (y' + ux, z)
        return blocks([]int{Y(i + 1), Z(i)}, []int{X(i + 2), Y(i + 1), X(i + 1), Z(i)},
            nil, one(Y(i+1)), u(i+1), nil,
            nil, nil, nil, one(Z(i)))
    }
```

Test $500$ rastgele $(u, v)$ çifti alır. Bütün dönüşümlerin kompleks morfizması olduğunu, @eq:tria-octahedron eşitliklerini ve $1 - \sigma\psi = dH + Hd$'yi kontrol eder.

::: check chk:tria-homotopy-category
1. TR3'te kompleks morfizmaları olarak $bf = f'a$ olsun. İspat $s = 0$ için hangi $c$'yi verir ve $s$'nin öteki seçimleri onu nasıl değiştirir?
2. $u = 1$ ve keyfî bir $v$ için $f$, $g$ ve $h$'yi bulun.
3. @ex:tria-octahedron içinde $2$ ve $3$ yerine hangi $m$ ve $n$ konursa $h = 0$ olur?
:::

---
title: "Üçgeni döndürmek"
source: content/A10-homological-algebra/02-long-exact-sequences/06-lexh-rotation.md
source_hash: "a7a5aacb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir morfizmanın üçgeni

Bir toplamsal kategoride komplekslerin bir $f\colon A \to B$ morfizması şu diziyi verir:
$$ A \xrightarrow{\ f\ } B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] . $$ {#eq:lexh-triangle}
Buna $f$'nin *koni üçgeni* deriz. Kohomolojide bu, hiçbir terimin özel olmadığı @eq:lexh-cone-long dizisidir. Şimdi bunun, $\mathsf{K}(\mathcal{A})$'da, komplekslerin kendileri için de doğru olduğunu gösteriyoruz. $\iota\colon B \to \operatorname{cone}(f)$'nin koni üçgeninin üçüncü kompleksi, $B$'yi iki kez içeren $\operatorname{cone}(\iota)$'dır.

::: theorem thm:lexh-rotation (Döndürme)
$f\colon A \to B$ bir toplamsal kategoride komplekslerin bir morfizması ve $\iota\colon B \to \operatorname{cone}(f)$, @eq:lexh-iota-pi içindeki gibi olsun. Şu morfizma
$$ \rho\colon \operatorname{cone}(\iota) \to A[1], \qquad \rho(b', a, b) = a , $$
tersi $\sigma(a) = (-fa, a, 0)$ olan bir homotopi denkliğidir. $\operatorname{cone}(f) \to \operatorname{cone}(\iota)$'nın $\rho$ ile bileşkesi $\pi$, $\sigma$'nın $\operatorname{cone}(\iota) \to B[1]$ ile bileşkesi $-f[1]$'dir. Demek ki $\iota$'nın koni üçgeni $\mathsf{K}(\mathcal{A})$'da şuna izomorftur:
$$ B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] \xrightarrow{\ -f[1]\ } B[1] . $$ {#eq:lexh-rotated}
:::

::: proof
@eq:lexh-cone gereğince $\operatorname{cone}(\iota)^i = B^{i+1} \oplus A^{i+1} \oplus B^i$'dir ve diferansiyeli şudur:
$$ d(b', a, b) = (-db',\ -da,\ b' + fa + db) . $$
Demek ki $\rho d = -d\rho$'dur ve $\rho$, $A[1]$'e giden bir morfizmadır. $\sigma$ için $d\sigma(a) = (dfa,\ -da,\ -fa + fa) = (fda,\ -da,\ 0) = \sigma(-da)$ hesaplarız, dolayısıyla $\sigma$, $A[1]$'den çıkan bir morfizmadır. $\rho\sigma = 1$'dir. $h(b', a, b) = (b, 0, 0)$ alın. O zaman
$$ \begin{aligned} (dh + hd)(b', a, b) &= (-db,\ 0,\ b) + (b' + fa + db,\ 0,\ 0) \\ &= (b' + fa,\ 0,\ b) = (1 - \sigma\rho)(b', a, b) . \end{aligned} $$
olur. $\operatorname{cone}(f) \to \operatorname{cone}(\iota)$ morfizması $(a, b) \mapsto (0, a, b)$'dir ve $\rho$ bunu $a$'ya gönderir. $\operatorname{cone}(\iota) \to B[1]$ morfizması $(b', a, b) \mapsto b'$'dür ve $\sigma(a)$'yı $-fa$'ya gönderir.
:::

::: lean thm:lexh-rotation
:::

Eksi işareti zorunludur: diferansiyeldeki $b'$ terimi $fa$'yı götürmelidir. @fig:lexh-rotation üç döndürmeyi gösterir.

::: figure fig:lexh-rotation {fig=a10-lexh-rotation width=0.95}
Bir koni üçgeninin üç döndürülmesi. Her döndürme bir adım sağa gider. Yeni son morfizma, bir eksi işaretiyle, birincinin kaydırılmışıdır. Üç döndürmeden sonra üç nesne, $1$ kadar kaydırılmış olarak, geri gelir ve üç morfizmanın hepsinin işareti değişmiştir.
:::

Üç döndürmeden sonra şu üçgeni elde ederiz:
$$ A[1] \xrightarrow{-f[1]} B[1] \xrightarrow{-\iota[1]} \operatorname{cone}(f)[1] \xrightarrow{-\pi[1]} A[2] . $$
Bu, doğrudan bir hesapla uyumludur: $\operatorname{cone}(-f[1])$ kompleksi $\operatorname{cone}(f)[1]$'e eşittir, çünkü ikisinin de diferansiyeli $(a, b) \mapsto (da,\ -fa - db)$'dir. Bölüm 11 bu özellikleri bir üçgenlenmiş kategorinin aksiyomları olarak alır.

## Homotopi sınıflarının uzun tam dizileri

@thm:chcx-hom-cohomology gereğince, $R$-modüllerin bir $C$ kompleksi için $H^n(C) = \operatorname{Hom}_{\mathsf{K}}(R, C[n])$'dir. Demek ki sonraki sonuç @eq:lexh-cone-long dizisini içerir ve her toplamsal kategoride geçerlidir.

::: corollary cor:lexh-hom-sequence (Homotopi sınıfları ve koni)
$f\colon A \to B$ bir $\mathcal{A}$ toplamsal kategorisinde komplekslerin bir morfizması ve $X$ bir kompleks olsun. $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, Y)$ için $[X, Y]$ yazın. Değişmeli grupların şu dizileri
$$ \cdots \to [X, A[n]] \to [X, B[n]] \to [X, \operatorname{cone}(f)[n]] \to [X, A[n+1]] \to [X, B[n+1]] \to \cdots $$ {#eq:lexh-hom-out}
$$ \cdots \to [A[1], X[n]] \to [\operatorname{cone}(f), X[n]] \to [B, X[n]] \to [A, X[n]] \to [\operatorname{cone}(f), X[n+1]] \to \cdots $$ {#eq:lexh-hom-into}
tamdır. Morfizmalar $f$'nin, $\iota$'nın ve $\pi$'nin kaydırılmışlarıyla bileşkelerdir; @eq:lexh-hom-into dizisinde bu, işaret farkıyla geçerlidir.
:::

::: proof
Birinci dizi için $\operatorname{Hom}^\bullet(X, \operatorname{cone}(f))$'nin, $f_*\colon \operatorname{Hom}^\bullet(X, A) \to \operatorname{Hom}^\bullet(X, B)$ morfizmasının konisi olduğunu gösteriyoruz. Derecesi $n$ olan bir eleman, $u \in \operatorname{Hom}^{n+1}(X, A)$ ve $v \in \operatorname{Hom}^n(X, B)$ olan bir $(u, v)$ ikilisidir. @eq:chcx-hom-complex gereğince diferansiyeli şudur:
$$ \bigl(-d_A u - (-1)^n u d_X,\ fu + d_B v - (-1)^n v d_X\bigr) = (-d(u),\ f_*u + d(v)) , $$
çünkü $d(u) = d_A u - (-1)^{n+1} u d_X$'tir. Bu, @eq:lexh-cone eşitliğidir. Şimdi @prop:lexh-cone-sequence ve @thm:chcx-hom-cohomology, @eq:lexh-hom-out dizisini verir.

İkinci dizi için $\pi$ ve $\iota$ ile bileşke alın. Komplekslerin şu dizisi
$$ 0 \to \operatorname{Hom}^\bullet(A[1], X) \to \operatorname{Hom}^\bullet(\operatorname{cone}(f), X) \to \operatorname{Hom}^\bullet(B, X) \to 0 $$
her derecede tamdır, çünkü $\operatorname{cone}(f)^i = A^{i+1} \oplus B^i$'dir. Uzun tam dizisi $[B, X[n]] \to [A[1], X[n+1]] = [A, X[n]]$ bağlantı morfizmasını içerir. Derecesi $n$ olan bir $v\colon B \to X$ koçevrimi $(0, v)$'ye kaldırılır ve onun diferansiyelinin $A[1]$ üzerindeki bileşeni $-(-1)^n vf$'dir. Demek ki bu morfizma $v \mapsto (-1)^{n+1} vf$'dir.
:::

::: lean cor:lexh-hom-sequence
:::

@eq:lexh-hom-into dizisinin $n = 0$ durumunun doğrudan bir anlamı vardır: bir $v\colon B \to X$ morfizması ancak ve ancak $vf$, $0$'a homotop ise $\operatorname{cone}(f)$'ye genişler. Genişletmeler, $vf = ds + sd$ olan $(s, v)$ ikilileridir.

Sonuç, @thm:lexh-cone-contractible teoremini aynı anda bütün $X$'ler hakkında bir önermeye dönüştürür. $[X, \operatorname{cone}(f)[n]]$ gruplarının bütün $X$ ve $n$ için $0$ olması, ancak ve ancak her $[X, A[n]] \to [X, B[n]]$ birebir ve örten ise geçerlidir. Yoneda lemması gereğince bu, $f$'nin $\mathsf{K}(\mathcal{A})$'da bir izomorfizma olduğunu söyler.

## Bu bölümün işaretleri {#sec:lexh-signs}

Bu satırlar @sec:chcx-signs kısmındaki tabloyu genişletir.

| Nesne | Uzlaşım |
| --- | --- |
| Koni | $\operatorname{cone}(f)^i = A^{i+1} \oplus B^i$ ve $d(a, b) = (-da,\ fa + db)$; $\iota(b) = (0, b)$ ve $\pi(a, b) = a$ |
| Bir uzun tam dizinin bağlantı morfizması | $gb = c$ ve $fa = db$ için, işaretsiz olarak, $\delta[c] = [a]$; bir koninin dizisi için $H(f)$'dir |
| Bir kısa tam dizinin üçgeni | üçüncü morfizma, $\varphi^{-1}$ üzerinden, $\pi$'dir; kohomolojide $-\delta$'dır ve dizi her derecede parçalandığında $-\theta$'dır |
| Döndürme | $(f, \iota, \pi)$, $(\iota, \pi, -f[1])$'e döner |

Mathlib ve Weibel başka işaretler kullanır ve @sec:lexh-other-books onları karşılaştırır.

::: check chk:lexh-rotation
1. @thm:lexh-rotation teoreminde $A = 0$ olsun. Teorem ne söyler?
2. $f\colon \mathbb{Z} \to \mathbb{Z}$, $0$ derecesinde $n$ ile çarpma olsun. @eq:lexh-hom-out tam dizisini $X = \mathbb{Z}$ için yazın.
3. @eq:lexh-hom-out dizisinden $\iota f$'nin $0$'a homotop olduğunu gösterin ve homotopiyi bulun.
:::

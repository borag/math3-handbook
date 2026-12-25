---
title: "Karşılaştırma teoremi"
source: content/A10-homological-algebra/03-resolutions/03-resl-comparison.md
source_hash: "299aee72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir morfizmayı kaldırmak

@eq:resl-over-z4 çözülümünde $\mathbb{Z}/2$'nin birim dönüşümü, her derecede birim dönüşümlere, ama aynı zamanda $3$ ile çarpmalara kaldırılır. İki kaldırmanın farkı $2$ ile çarpmadır ve bu bir diferansiyeldir. Bu genel olarak geçerlidir ve her adım aynı lemmayı kullanır.

::: lemma lem:resl-lift (Bir tam dizi boyunca kaldırma)
$A \xrightarrow{f} B \xrightarrow{g} C$ bir Abel kategorisinde $B$'de tam ve $P$ projektif olsun. $gx = 0$ olan her $x\colon P \to B$ için $fy = x$ olan bir $y\colon P \to A$ vardır.
:::

::: proof
$x$ morfizması $\ker g$ üzerinden çarpanlara ayrılır ve $\ker g = \operatorname{im} f$'dir. $A \to \operatorname{im} f$ morfizması epidir, dolayısıyla $P \to \operatorname{im} f$, $A$'ya kaldırılır.
:::

::: lean lem:resl-lift
:::

::: theorem thm:resl-comparison (Karşılaştırma teoremi)
$f\colon M \to N$ bir $\mathcal{A}$ Abel kategorisinde bir morfizma olsun.

1. $P$, $i > 0$ için $P^i = 0$ olan, projektif nesnelerin bir kompleksi ve $\varepsilon\colon P \to M$ komplekslerin bir morfizması olsun. $\eta\colon Q \to N$, $i > 0$ için $Q^i = 0$ olan bir kompleksten çıkan bir kuazi izomorfizma olsun. O zaman $\eta\varphi = f\varepsilon$ olan, komplekslerin bir $\varphi\colon P \to Q$ morfizması vardır ve böyle herhangi iki morfizma homotoptur.
2. $I$, $i < 0$ için $I^i = 0$ olan, injektif nesnelerin bir kompleksi ve $\eta\colon N \to I$ komplekslerin bir morfizması olsun. $\varepsilon\colon M \to Q$, $i < 0$ için $Q^i = 0$ olan bir komplekse giden bir kuazi izomorfizma olsun. O zaman $\varphi\varepsilon = \eta f$ olan, komplekslerin bir $\varphi\colon Q \to I$ morfizması vardır ve böyle herhangi iki morfizma homotoptur.
:::

::: lean thm:resl-comparison
:::

Bu, **çözülümler için karşılaştırma teoremi**dir (comparison theorem for resolutions). Madde 1'de $Q$'nun terimlerinin projektif olması ve $P$'nin tam olması gerekmez. @fig:resl-lift ispatın bir adımını gösterir.

::: figure fig:resl-lift {fig=a10-resl-lift width=0.95}
İspatın bir adımı. Renkli $P_n \to P_{n-1} \to Q_{n-1}$ bileşkesi $Q_{n-2}$'de $0$'a gider. Alt satır $Q_{n-1}$'de tamdır ve $P_n$ projektiftir, dolayısıyla bileşke kesik çizgili $\varphi_n$ okuna kaldırılır.
:::

::: proof
Madde 2, $\mathcal{A}^{\mathrm{op}}$ kategorisinde madde 1'dir. Madde 1'i ispatlıyoruz ve $Q_n = Q^{-n}$ de yazıyoruz. $\cdots \to Q_1 \to Q_0 \xrightarrow{\eta} N \to 0$ satırı tamdır.

*Bir kaldırma vardır.* $\eta$ epi olduğundan $f\varepsilon\colon P_0 \to N$, $\varphi_0\colon P_0 \to Q_0$'a kaldırılır. $n = 1$ için $\eta\varphi_0 d = f\varepsilon d = 0$'dır. $n \geq 2$ için $d\varphi_{n-1}d = \varphi_{n-2}dd = 0$'dır. Demek ki her durumda @lem:resl-lift, $d\varphi_n = \varphi_{n-1}d$ olan bir $\varphi_n\colon P_n \to Q_n$ verir.

*İki kaldırma homotoptur.* İki kaldırma için $\theta = \varphi - \varphi'$ olsun. $s_{-1} = 0$ olmak üzere, şunu sağlayan $s_n\colon P_n \to Q_{n+1}$'leri kuruyoruz:
$$ \theta_n = d s_n + s_{n-1} d , $$ {#eq:resl-homotopy-step}
$n = 0$ için $\eta\theta_0 = 0$'dır, dolayısıyla @lem:resl-lift, $ds_0 = \theta_0$ olan bir $s_0$ verir. $n \geq 1$ için şu geçerlidir:
$$ d(\theta_n - s_{n-1}d) = \theta_{n-1}d - ds_{n-1}d = (\theta_{n-1} - ds_{n-1})d = s_{n-2}dd = 0 . $$
Demek ki $\theta_n - s_{n-1}d$, $s_n\colon P_n \to Q_{n+1}$'e kaldırılır. $s^{-n} = s_n$ ile bu morfizmalar bir homotopidir (@def:chcx-homotopy).
:::

::: corollary cor:resl-unique (Bir nesnenin iki çözülümü)
$P$ ve $P'$, $M$'nin projektif çözülümleri olsun. $\varepsilon'\varphi = \varepsilon$ olan bir $\varphi\colon P \to P'$ homotopi denkliği vardır ve homotopi farkıyla biriciktir. $M$'nin iki $I$ ve $I'$ injektif çözülümü için de, $\varphi\eta = \eta'$ olan bir $\varphi\colon I \to I'$ homotopi denkliğiyle, aynısı geçerlidir.
:::

::: lean cor:resl-unique
:::

@exr:resl-unique ispatı ister. $\mathcal{A}$'da yeterince projektif nesne olsun ve her $M$ nesnesi için bir $P_M$ projektif çözülümü seçin. Kaldırmaların bir bileşkesi bileşkenin bir kaldırmasıdır. Demek ki $P_M \to P_N$ kaldırmalarının sınıfları bir $\mathcal{A} \to \mathsf{K}(\mathcal{A})$ toplamsal funktörü oluşturur ve çözülümlerin başka bir seçimi izomorf bir funktör verir. İnjektif çözülümler için de aynısı geçerlidir.

## Her çözülümde ortak olan

::: proposition prop:resl-invariant (Seçimden bağımsızlık) {lean="none: the proof is long and is left to a later pass"}
$F\colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında bir toplamsal funktör ve $P$ ile $P'$, $M$'nin projektif çözülümleri olsun. O zaman her $i$ için $H^i(F(P)) \cong H^i(F(P'))$ olur. $H^{-n}(F(P)) \neq 0$ ise $M$'nin her projektif çözülümünün $-n$ derecesinde sıfırdan farklı bir terimi vardır. İnjektif çözülümler ve $n$ derecesi için de aynısı geçerlidir.
:::

::: proof
$F$ homotopi denkliklerini korur (@prop:chcx-additive-homotopy) ve homotop morfizmalar kohomolojide aynıdır (@prop:chcx-homotopy-cohomology). Sıfırdan farklı bir kohomoloji, sıfırdan farklı bir terim gerektirir.
:::

Bu, @sec:resl-opening kısmının sorusunu yanıtlar. Bölüm 4, $H^i(F(P))$ nesnelerine bir ad verir.

::: example ex:resl-infinite (Hiç bitmeyen satırlar)
$F = - \otimes \mathbb{Z}/2$ olsun. $\mathbb{Z}/4$ üzerinde @eq:resl-over-z4 dizisinin her dönüşümünü $0$'a dönüştürür. Demek ki her $n \geq 0$ için $H^{-n}(F(P)) = \mathbb{Z}/2$'dir. $R = \mathbb{Z}[C_2]$ üzerinde $2$, $1 - g$ ve $1 + g$ halka elemanlarının hepsi $\mathbb{Z}/2$ üzerinde $0$ olarak etki eder. Demek ki $F$, @eq:resl-over-zc2 içindeki her dönüşümü $0$'a dönüştürür ve her $n \geq 1$ için $H^{-n}(F(P)) = (\mathbb{Z}/2)^2$'dir. Demek ki iki halka üzerinde de $\mathbb{Z}/2$'nin hiçbir projektif çözülümü sonlu değildir.
:::

## İki kaldırma ve homotopileri

::: example ex:resl-compare (Kısa ve daha uzun bir çözülüm)
$k$ bir cisim ve $R = k[x]$ olsun ve $x$, $k$ üzerinde $0$ olarak etki etsin. $k$ modülünün, $P_1 = P_0 = R$ ve $d(r) = xr$ olan $P$ çözülümü vardır. İkinci bir kişi, ikisi de $1$'e eşit olan iki üreteç alır. Demek ki $d(u, v) = (xu + v, -v)$ ve $\eta(a, b) = a(0) + b(0)$ ile $Q_1 = Q_0 = R^2$'dir. Bu $Q$ bir çözülümdür. $d$ dönüşümü birebirdir ve $\eta(a, b) = 0$, bir $u$ için $a + b = xu$ demektir, dolayısıyla $(a, b) = d(u, -b)$ olur.

*Morfizmalar.* $k$'nin birim dönüşümünü iki yönde de, $\varphi_0(1) = \varphi_1(1) = (1, 0)$ ile ve $\psi_0(a, b) = a + b$, $\psi_1(u, v) = u$ ile kaldırıyoruz. O zaman $d\varphi_1(1) = (x, 0) = \varphi_0(x)$ ve $\psi_0d(u, v) = xu = d\psi_1(u, v)$'dir. Ayrıca $\psi\varphi = 1$'dir ve $\varphi\psi$ birim morfizma değildir. $s_0(a, b) = (0, -b)$ alın. $0$ derecesinde $ds_0(a, b) = (-b, b) = (a, b) - \varphi_0\psi_0(a, b)$ elde ederiz. $-1$ derecesinde $s_0d(u, v) = (0, v) = (u, v) - \varphi_1\psi_1(u, v)$ elde ederiz. Demek ki $1 - \varphi\psi = ds + sd$'dir ve $P$ ile $Q$ homotopi denktir.

*Başka bir kaldırma.* Birinci kişi $1$'i ikinci üretece de gönderebilir: $\varphi'_0(1) = (0, 1)$. O zaman $d(1, -x) = (0, x)$ olduğundan $\varphi'_1(1) = (1, -x)$'tir. $\varphi'$'den $\varphi$'ye homotopi $s_0(1) = (0, 1)$'dir. Gerçekten $ds_0(1) = (1, -1) = \varphi_0(1) - \varphi'_0(1)$ ve $s_0d(1) = (0, x) = \varphi_1(1) - \varphi'_1(1)$'dir. @fig:resl-homotopy içindeki resme bakın.
:::

::: figure fig:resl-homotopy {fig=a10-resl-homotopy width=0.95}
$R = k[x]$ üzerinde $k$'nin birim dönüşümünün, kısa çözülümden daha uzun olana iki kaldırması. Kesik çizgili $s_0$ oku onları birleştirir: sağda $\varphi_0 - \varphi'_0 = ds_0$, solda $\varphi_1 - \varphi'_1 = s_0d$'dir.
:::

::: algorithm alg:resl-lift (Bir dönüşümün kaldırması ve iki kaldırma arasında homotopi)
Girdi: sonlu bir cisim üzerindeki sonlu boyutlu bir cebir üzerinde, sonlu ranklı serbest modüllerin bir $P$ kompleksi ve $N$'nin böyle modüllerle bir $Q$ çözülümü. Ayrıca $P_0$ üzerinde, aynı $f\colon M \to N$'yi kaldıran $\varphi_0$ ve $\varphi'_0$ dönüşümleri ve bir son $L$ derecesi. Çıktı: $n \leq L$ derecelerinde $\varphi$ ve $\varphi'$ kaldırmaları ve $n < L$ derecelerinde $\varphi'$'den $\varphi$'ye bir $s$ homotopisi.

1. $n = 1, \dots, L$ ve $P_n$'nin her $e$ taban elemanı için $Q_n$'de $d(y) = \varphi_{n-1}(d(e))$ denklemini çözün ve $\varphi_n(e) = y$ alın. $\varphi'$'yü aynı biçimde bulun.
2. $n = 0, \dots, L - 1$ ve $P_n$'nin her $e$ taban elemanı için $Q_{n+1}$'de $d(y) = \varphi_n(e) - \varphi'_n(e) - s_{n-1}(d(e))$ denklemini çözün ve $s_n(e) = y$ alın.
:::

`examples/A10/resl` içinde adım 2, `t[n]` $= \varphi_n - \varphi'_n$ dönüşümleri üzerinde bir döngüdür.

```go file=examples/A10/resl/resl.go region=homotopy
var s []Map
for n := 0; n < len(t) && n < len(q); n++ {
    var rhs [][]int64
    for j, v := range t[n].Cols {
        if n > 0 {
            v = a.sub(v, a.Apply(s[n-1], p[n-1].Cols[j]), 1)
        }
        rhs = append(rhs, v)
    }
    sol, err := a.Solve(q[n], rhs)
    if err != nil {
        return nil, err
    }
    s = append(s, Map{Rank: len(q[n].Cols), Cols: sol})
}
```

::: check chk:resl-comparison
1. İspatta $P_n$'nin projektif olduğunu nerede, $Q$'nun satırının tam olduğunu nerede kullanırız?
2. Bu kısmın başındaki iki kaldırma, @eq:resl-over-z4 üzerinde $3$ ile ve $1$ ile çarpmadır. Bütün $n \geq 0$ için $2 = ds_n + s_{n-1}d$ olan $s_n$'leri bulun.
3. $\mathbb{Z}$'nin $\mathbb{Z}$ üzerinde $P_1 \neq 0$ olan bir projektif çözülümünü ve ondan $\mathbb{Z}$'ye bir homotopi denkliği bulun.
:::

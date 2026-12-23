---
title: "Daha uzun genişlemeler"
source: content/A10-homological-algebra/05-ext-tor/05-exto-yoneda.md
source_hash: "1488ed4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzunluğu n olan genişlemeler

$\operatorname{Ext}^2$'nin bir elemanı neyi betimler? Yoneda'nın cevabı daha uzun bir tam dizidir [@yoneda1954].

::: definition def:exto-yoneda (Yoneda genişlemesi) {lean="none: Mathlib has no Yoneda extensions of length n"}
$n \geq 1$ olsun. $A$'nın $B$ ile, uzunluğu $n$ olan bir **Yoneda genişlemesi** (Yoneda extension) şu biçimde bir tam dizidir:
$$ X\colon \quad 0 \to B \to X_{n-1} \to \cdots \to X_1 \to X_0 \to A \to 0 . $$ {#eq:exto-yoneda}
Bir $X \to X'$ morfizması, komplekslerin $A$ ve $B$ üzerinde birim olan bir morfizmasıdır. Uzunluğu $n$ olan iki genişleme, herhangi yönlerdeki morfizmalardan oluşan bir zincir onları birleştirdiğinde *denktir*.
:::

$n \geq 2$ için, bir morfizma var olsa da iç terimler farklı olabilir. Bu yüzden zincirlere ihtiyacımız var.

$X$'i, $K_0 = A$ ve $K_n = B$ olmak üzere, $0 \leq j < n$ için $0 \to K_{j+1} \to X_j \to K_j \to 0$ kısa tam dizilerine kesin. Her birinin bir $\operatorname{Ext}^j(A, K_j) \to \operatorname{Ext}^{j+1}(A, K_{j+1})$ bağlantı morfizması vardır. $c(X) \in \operatorname{Ext}^n(A, B)$ *sınıfı*, $1_A$'nın bunların $n$'sinin hepsi altındaki görüntüsüdür. $n = 1$ için bu, @def:exto-class tanımıdır.

::: lemma lem:exto-yoneda-class (Daha uzun bir genişlemenin sınıfı) {lean="none: the statement uses Yoneda extensions of length n, which Mathlib does not have"}
$P \to A$ bir projektif çözülüm olsun ve $\varphi\colon P \to X$, $j < n$ için $\varphi_j\colon P_j \to X_j$ ile $\varphi_n\colon P_n \to B$'den oluşsun; bunlar diferansiyellerle ve $A$'ya giden dönüşümlerle değişmeli olsun. O zaman $\varepsilon_n = (-1)^{n(n+1)/2}$ olmak üzere $c(X) = \varepsilon_n[\varphi_n]$'dir.
:::

::: proof
Böyle bir $\varphi$, @thm:resl-comparison gereğince vardır. $\bar\varphi_j\colon P_j \to K_j$, $\varphi_j$'nin $X_j \to K_j$ ile bileşkesi olsun. O zaman $\bar\varphi_0 = \varepsilon$ ve $\bar\varphi_n = \varphi_n$'dir. $\bar\varphi_j \in \operatorname{Hom}^j(P, K_j)$ koçevrimi $\varphi_j \in \operatorname{Hom}^j(P, X_j)$'ye kaldırılır ve $d(\varphi_j) = (-1)^{j+1}\varphi_jd = (-1)^{j+1}\bar\varphi_{j+1}$'dir. Demek ki bağlantı morfizması $[\bar\varphi_j]$'yi $(-1)^{j+1}[\bar\varphi_{j+1}]$'e gönderir. $j = 0, \dots, n - 1$ için işaretlerin çarpımı $\varepsilon_n$'dir.
:::

::: theorem thm:exto-yoneda (Yoneda) {lean="none: the statement uses Yoneda extensions of length n, which Mathlib does not have"}
$n \geq 1$ için $X \mapsto c(X)$ dönüşümü, $A$'nın $B$ ile uzunluğu $n$ olan genişlemelerinin denklik sınıflarından $\operatorname{Ext}^n(A, B)$'ye birebir örten bir dönüşümdür.
:::

::: proof
Bir $X \to X'$ morfizması $K_j$'lerin dizilerini $K'_j$'lerinkine gönderir. Demek ki doğallık gereğince $c(X) = c(X')$'tir.

*Örten.* $h\colon P_n \to B$, $hd_{n+1} = 0$ eşitliğini sağlasın. $K = \operatorname{im} d_n \subseteq P_{n-1}$ ve $\bar h\colon K \to B$ olmak üzere $h = \bar hd_n$ olsun. @eq:exto-pushout içindeki gibi $S = (B \oplus P_{n-1})/\{(\bar hk, -k) : k \in K\}$ koyun ve $X(h)$ şu olsun:
$$ 0 \to B \to S \to P_{n-2} \to \cdots \to P_0 \to A \to 0 . $$ {#eq:exto-xh}
Burada $S \to P_{n-2}$ dönüşümü $[b, x] \mapsto d_{n-1}x$'tir; $n = 1$ ise $A$'ya giden $\varepsilon x$'tir. Bu, aynı nedenlerle tamdır. $j \leq n - 2$ için $P_j$'lerin birim dönüşümleri, $x \mapsto [0, x]$ dönüşümü ve $h$ bir kaldırma oluşturur, dolayısıyla $c(X(h)) = \varepsilon_n[h]$'dir.

*Birebir.* Önce $X$, bir $\varphi$ kaldırması ve $h = \varphi_n$ ile, uzunluğu $n$ olan herhangi bir genişleme olsun. $j \leq n - 2$ için $\varphi_j$ dönüşümleri ve $S \to X_{n-1}$, $[b, x] \mapsto b + \varphi_{n-1}x$ dönüşümü bir $X(h) \to X$ morfizması oluşturur. Bu iyi tanımlıdır, çünkü $\varphi_{n-1}$, $K$ üzerinde $\bar h$'dir. Demek ki $X$, $X(h)$'ye denktir.

Şimdi $c(X) = c(X')$ olsun. O zaman bir $g\colon P_{n-1} \to B$ için $h' - h = gd_n$'dir. $[b, x] \mapsto [b - gx, x]$ dönüşümü $(\bar hk, -k)$'yi $[\bar hk + gk, -k] = [\bar h'k, -k] = 0$'a gönderir. Demek ki $B$ üzerinde ve bütün $P_j$'ler üzerinde birim olan bir $X(h) \to X(h')$ morfizması verir. Dolayısıyla $X$, $X(h)$, $X(h')$ ve $X'$ denktir.
:::

Demek ki uzunluğu $n$ olan genişlemelerin sınıfları, bir küme oluşturdukları zaman, projektif nesnesi de injektif nesnesi de olmayan bir Abel kategorisinde $\operatorname{Ext}^n$'nin bir tanımı olarak iş görebilir.

## Ekleme ve çarpım

$A$'nın $B$ ile uzunluğu $p$ olan bir $X$ genişlemesi ve $B$'nin $C$ ile uzunluğu $q$ olan bir $Y$ genişlemesi $B$'de buluşur. $Y \circ X$ *eklemesi* şudur:
$$ 0 \to C \to Y_{q-1} \to \cdots \to Y_0 \to X_{p-1} \to \cdots \to X_0 \to A \to 0 , $$ {#eq:exto-splice}
burada $Y_0 \to X_{p-1}$, @fig:exto-splice içindeki resimdeki $Y_0 \to B \to X_{p-1}$ bileşkesidir. Bu dizi tamdır ve uzunluğu $p + q$'dur.

::: figure fig:exto-splice {fig=a10-exto-splice width=0.95}
İki kısa tam dizinin eklemesi. $B$ üzerinden geçen renkli bileşke onları, iki iç terimi olan bir tam dizi hâlinde birleştirir. Uzunluğu $n$ olan her genişleme, $n$ kısa tam dizinin bir eklemesidir.
:::

Çözülümler ikinci bir çarpım verir. $P \to A$ ve $Q \to B$ projektif çözülümler olsun. @thm:exto-ext-balance ve @cor:resl-complex-projective gereğince
$$ \operatorname{Ext}^p(A, B) = \operatorname{Hom}_{\mathsf{K}}(P, B[p]) \cong \operatorname{Hom}_{\mathsf{K}}(P, Q[p]), \qquad \operatorname{Ext}^q(B, C) = \operatorname{Hom}_{\mathsf{K}}(Q, C[q]) . $$ {#eq:exto-product-groups}

::: definition def:exto-yoneda-product (Yoneda çarpımı) {lean="none: the definition is left to a later pass, with the results that use it"}
$\alpha \in \operatorname{Ext}^p(A, B)$ ve $\beta \in \operatorname{Ext}^q(B, C)$ olsun; $\tilde\alpha\colon P \to Q[p]$, $\alpha$'nın üzerinde olsun. $\beta\alpha \in \operatorname{Ext}^{p+q}(A, C)$ **Yoneda çarpımı** (Yoneda product), $\beta[p]\,\tilde\alpha\colon P \to Q[p] \to C[p + q]$'nun sınıfıdır.
:::

::: proposition prop:exto-yoneda-product (Yoneda çarpımının özellikleri) {lean="none: the proof is long and is left to a later pass"}
1. Çarpım iki çarpanda da toplamsaldır ve birleşmelidir; $1_A$ ve $1_B$ etkisizdir.
2. $A$'nın $B$ ile $X$ ve $B$'nin $C$ ile $Y$ genişlemeleri için, işaretsiz olarak, $c(Y \circ X) = c(Y)\,c(X)$'tir.
:::

@exr:exto-yoneda-product alıştırması ispatı ister. Demek ki $\operatorname{Ext}_R^\ast(A, A) = \bigoplus_n \operatorname{Ext}_R^n(A, A)$ bir dereceli halkadır; buna $A$'nın *Ext cebiri* denir. $p = 0$ ya da $q = 0$ için çarpım, @sec:exto-extensions kısmındaki $b_\ast$ ya da $a^\ast$ dönüşümüdür.

## İki Ext cebiri

::: example ex:exto-algebras (İki halka üzerinde cisim)
$k$, üzerinde $x$'in $0$ olarak etki ettiği bir cisim olsun.

1. *$R = k[x]$ üzerinde.* $R \xrightarrow{x} R$ çözülümü $\operatorname{Ext}_R^0(k, k) = \operatorname{Ext}_R^1(k, k) = k$ ve daha yüksek derecelerde $0$ verir. $\operatorname{Ext}_R^1$'in bir $\xi$ üreteci, $0 \to k \to k[x]/(x^2) \to k \to 0$ dizisinin sınıfıdır. Burada $\xi^2 = 0$'dır, çünkü $\operatorname{Ext}_R^2(k, k) = 0$'dır. Demek ki Ext cebiri $k[\xi]/(\xi^2)$'dir.
2. *$R = k[x]/(x^2)$ üzerinde.* $k$'nin çözülümünde $P_n = R$'dir ve bütün dönüşümler $x$'tir (@prop:proj-periodic). Demek ki $\operatorname{Hom}(P_n, k) = k$'dir, bütün dönüşümler $0$'dır ve her $n \geq 0$ için $\operatorname{Ext}_R^n(k, k) = k$'dir. $\xi$, $0 \to k \to R \to k \to 0$ dizisinin sınıfı olsun. $n$ kopyanın eklemesi, $n$ tane $R$ terimiyle şudur:
$$ 0 \to k \to R \xrightarrow{\ x\ } R \to \cdots \xrightarrow{\ x\ } R \to k \to 0 , $$ {#eq:exto-periodic-splice}
burada $P_0, \dots, P_{n-1}$'in birim dönüşümleri ve $P_n \to k$ genişletme dönüşümü bir kaldırma oluşturur. Demek ki $\xi^n = \varepsilon_n[P_n \to k] \neq 0$'dır. Ext cebiri $k[\xi]$ polinom halkasıdır.
:::

Demek ki iki halkadan her biri, ötekine benzeyen bir Ext cebiri verir. Bu, Koszul dualitesinin ilk durumudur. $k[x]/(x^3)$ halkası farklıdır (@exr:exto-truncated).

::: check chk:exto-yoneda
1. $X$, uzunluğu $2$ olan ve $X_1 \to X_0$ dönüşümü $0$ olan bir genişleme olsun. $X_1$ ve $X_0$ nedir ve $c(X)$ nedir?
2. $\mathbb{Z}$ üzerinde uzunluğu $2$ olan her genişleme $0 \to B \xrightarrow{1} B \xrightarrow{0} A \xrightarrow{1} A \to 0$'a denktir. Neden?
3. $\mathbb{Z}/4$ üzerinde, $\mathbb{Z}/2$'nin $\mathbb{Z}/2$ ile, uzunluğu $2$ olan ve sınıfı $0$ olmayan bir genişlemesini yazın.
:::

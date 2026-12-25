---
title: "Homolojik funktörler"
source: content/A10-homological-algebra/11-triangulated-categories/04-tria-homological.md
source_hash: "a92811ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki tür funktör

::: definition def:tria-homological (Homolojik ve üçgenlenmiş funktörler)
$\mathcal{T}$ ve $\mathcal{T}'$ üçgenlenmiş kategoriler olsun.

1. $\mathcal{T}$'den bir Abel kategorisine giden toplamsal bir $H$ funktörüne, her $X \to Y \to Z \to X[1]$ seçkin üçgeni için $H(X) \to H(Y) \to H(Z)$ tam ise **homolojik funktör** (homological functor) denir.
2. Bir **üçgenlenmiş funktör** (triangulated functor), doğal bir $\varphi_X\colon F(X[1]) \to F(X)[1]$ izomorfizmasıyla birlikte toplamsal bir $F\colon \mathcal{T} \to \mathcal{T}'$ funktörüdür; öyle ki her $(u, v, w)$ seçkin üçgeni için $(Fu,\ Fv,\ \varphi_X \circ Fw)$ seçkindir.
:::

::: lean def:tria-homological
:::

TR2 gereğince homolojik bir funktör şu uzun tam diziyi verir:
$$ \cdots \to H(X[n]) \to H(Y[n]) \to H(Z[n]) \to H(X[n+1]) \to \cdots . $$ {#eq:tria-homological}
$\operatorname{Hom}(W, -)$ funktörleri @prop:tria-long-exact gereğince homolojiktir. $\mathcal{A}$ bir Abel kategorisi ise $\mathsf{K}(\mathcal{A})$ üzerindeki $H^0$ funktörü @prop:lexh-cone-sequence gereğince homolojiktir ve $H^0(C[n]) = H^n(C)$'dir. Toplamsal bir $F\colon \mathcal{A} \to \mathcal{B}$ funktörü, $\varphi = 1$ ile, üçgenlenmiş bir $\mathsf{K}(\mathcal{A}) \to \mathsf{K}(\mathcal{B})$ funktörü verir, çünkü konileri konilere gönderir. Bunun için iki yandan tam olması gerekmez.

## Eşlenikler

Abel kategorileri arasında, iki yandan tam bir funktörün sağ eşleniği yalnızca soldan tamdır. Üçgenlenmiş kategoriler arasında hiçbir şey kaybolmaz.

::: theorem thm:tria-adjoint (Eşlenikler üçgenlenmiştir)
$F\colon \mathcal{S} \to \mathcal{T}$, sağ eşleniği $G$ olan üçgenlenmiş bir funktör olsun. O zaman $G$, doğal $\psi_T\colon G(T[1]) \to G(T)[1]$ izomorfizmalarıyla, üçgenlenmiş bir funktördür. Aynısı bir sol eşlenik için de geçerlidir.
:::

::: proof
$G$ toplamsaldır, çünkü eşlenikliğin birebir örten fonksiyonları toplamları korur. $h\colon FS \to T$'nin devriği için $h^\flat\colon S \to GT$, kobirim (@def:adj-unit-counit) için de $\varepsilon_T\colon FGT \to T$ yazın.

*Kaydırma.* $\chi_T\colon G(T)[1] \to G(T[1])$, $\varepsilon_T[1] \circ \varphi_{GT}\colon F(G(T)[1]) \to T[1]$'in devriği olsun. $T$'de doğaldır. $h\colon FS \to T$ için $h[1] \circ \varphi_S\colon F(S[1]) \to T[1]$'in devriği $\chi_T \circ h^\flat[1]$'dir, çünkü
$$ \varepsilon_T[1] \circ \varphi_{GT} \circ F(h^\flat[1]) = \bigl(\varepsilon_T \circ F(h^\flat)\bigr)[1] \circ \varphi_S = h[1] \circ \varphi_S . $$
Dolayısıyla $\chi_T$ ile bileşke almak şu birebir örten fonksiyondur:
$$ \operatorname{Hom}(S[1], G(T)[1]) \cong \operatorname{Hom}(FS, T) \cong \operatorname{Hom}(F(S[1]), T[1]) \cong \operatorname{Hom}(S[1], G(T[1])) . $$
$\mathcal{S}$'nin her nesnesi bir $S[1]$'dir. Demek ki $\chi_T$ bir izomorfizmadır ve $\psi_T = \chi_T^{-1}$ koyarız.

*Üçgenler.* $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$, $\mathcal{T}$'de seçkin olsun. Şu seçkin üçgeni seçin:
$$ GX \xrightarrow{\ Gu\ } GY \xrightarrow{\ v'\ } C \xrightarrow{\ w'\ } G(X)[1] . $$
$F$ onu $\mathcal{T}$'de seçkin bir üçgene gönderir. $\varepsilon_Y F(Gu) = u\varepsilon_X$ olduğundan TR3 şu eşitlikleri sağlayan bir $c\colon FC \to Z$ verir:
$$ c\,F(v') = v\varepsilon_Y, \qquad wc = \varepsilon_X[1]\,\varphi_{GX}\,F(w') . $$ {#eq:tria-adjoint}
Devrikleri alırız. Birinci eşitlik $c^\flat v' = Gv$ olur. İkincisinde sol taraf $G(w)c^\flat$, sağ taraf ise $\chi_X w'$ olur. Dolayısıyla $\psi_X G(w) c^\flat = w'$'dür ve $(1, 1, c^\flat)$ şu üçgen morfizmasıdır:
$$ (Gu, v', w') \longrightarrow (Gu,\ Gv,\ \psi_X G(w)) . $$

$c^\flat$'nin bir izomorfizma olduğunu gösterelim. $\operatorname{Hom}(S, -)$ uygulayın. Birinci üçgen bir tam dizi verir. Eşleniklik ve $\psi$ gereğince ikincisi, $W = FS$ ve $(u, v, w)$ üçgeni için @eq:tria-hom-out dizisini verir. O da tamdır. Beş lemması gereğince $\operatorname{Hom}(S, c^\flat)$ her $S$ için birebir örtendir, dolayısıyla $c^\flat$ bir izomorfizmadır. TR1 gereğince ikinci üçgen seçkindir.

Üçgenlenmiş bir kategorinin karşıt kategorisi, ters kaydırmayla, üçgenlenmiştir. Dolayısıyla sol eşlenik için olan ifade de çıkar.
:::

::: lean thm:tria-adjoint
:::

## Kompakt nesneler

::: definition def:tria-compact (Kompakt nesneler ve üreteçler) {lean="none: Mathlib has no compact objects of a triangulated category"}
$\mathcal{T}$ bütün koçarpımları olan üçgenlenmiş bir kategori olsun. Bir $C$ nesnesine, her $(X_i)$ ailesi için
$$ \bigoplus_i \operatorname{Hom}(C, X_i) \to \operatorname{Hom}\Bigl(C, \bigoplus_i X_i\Bigr) $$
dönüşümü birebir örten ise **kompakt nesne** (compact object) denir. Bir $\mathcal{G}$ nesneler kümesi, her $G \in \mathcal{G}$ ve her $n$ için $\operatorname{Hom}(G, X[n]) = 0$ olan biricik nesne $X = 0$ ise $\mathcal{T}$'yi *üretir*.
:::

$\mathsf{K}(\mathsf{Ab})$'de $\operatorname{Hom}(\mathbb{Z}, X[n]) = H^n(X)$'tir ve kohomoloji direkt toplamlarla değişmelidir. Dolayısıyla $\mathbb{Z}$ bir kompakt nesnedir. $\mathsf{K}(\mathsf{Ab})$'yi üretmez: $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$ kompleksi asikliktir, ama büzülebilir değildir. Bölüm 12 bütün asiklik kompleksleri sıfır yapar ve o zaman $\mathbb{Z}$ üretir.

## Üçgenlenmiş bir kategorinin grubu

::: definition def:tria-k0 (Grothendieck grubu) {lean="none: Mathlib has no the Grothendieck group of a triangulated category"}
$\mathcal{T}$, izomorfizma sınıfları bir küme oluşturan üçgenlenmiş bir kategori olsun. *Grothendieck grubu* $K_0(\mathcal{T})$, her izomorfizma sınıfı için tek bir $[X]$ üreteci ve her $X \to Y \to Z \to X[1]$ seçkin üçgeni için tek bir $[Y] = [X] + [Z]$ bağıntısı olan değişmeli gruptur.
:::

$1_X$'in üçgeni $[0] = 0$ verir. $X \to 0 \to X[1] \to X[1]$ üçgeni $[X[1]] = -[X]$ verir.

::: example ex:tria-k0 (Serbest Abel gruplarının sınırlı kompleksleri)
$\mathcal{T}$, sonlu üreteçli serbest Abel grupları kategorisinin $\mathsf{K}^b$'si olsun. O zaman $\chi(C) = \sum_i (-1)^i \operatorname{rank} C^i$ Euler karakteristiğiyle $K_0(\mathcal{T}) \cong \mathbb{Z}$ olur.

$\chi(C)$ sayısı $H^i(C)$'lerin ranklarının alterne toplamıdır da, dolayısıyla yalnızca izomorfizma sınıfına bağlıdır. @eq:lexh-cone gereğince $\chi(\operatorname{cone}(f)) = \chi(B) - \chi(A)$'dır. Dolayısıyla $\chi$ bir $K_0(\mathcal{T}) \to \mathbb{Z}$ homomorfizmasıdır ve $[\mathbb{Z}]$'yi $1$'e gönderir. Geriye $[\mathbb{Z}]$'nin grubu ürettiğini göstermek kalır. $n$, $C^n \neq 0$ olan son derece olsun. $i < n$ olan $C^i$ terimleri bir $C'$ kompleksi oluşturur ve $C^n[-n] \to C \to C'$ derece derece parçalanan bir dizidir. @thm:lexh-split-cone gereğince seçkin bir üçgen verir. Dolayısıyla $[C] = [C'] + (-1)^n [C^n]$'dir ve tümevarımla $[C] = \chi(C)[\mathbb{Z}]$ olur.
:::

Büyüklük üzerine bir koşul gerekir. $\mathcal{T}$'nin sayılabilir koçarpımları varsa $X^{(\mathbb{N})} \cong X \oplus X^{(\mathbb{N})}$ her $X$ için $[X] = 0$ verir.

::: check chk:tria-homological
1. $F\colon \mathcal{T} \to \mathcal{T}'$ üçgenlenmiş olsun. $F(X) = 0$ olan $X$ nesnelerinin, bir üçgenin iki nesnesini içerdiklerinde üçüncüsünü de içerdiğini gösterin.
2. $0$ derecesindeki sonlu üreteçli bir serbest Abel grubu $\mathsf{K}(\mathsf{Ab})$'nin kompakt bir nesnesi midir? $\mathbb{Z}^{(\mathbb{N})}$ öyle midir?
3. $P_6$'nın @ex:tria-k0 örneğindeki $K_0$'daki sınıfını hesaplayın. $P_6 \cong 0$ mıdır?
:::

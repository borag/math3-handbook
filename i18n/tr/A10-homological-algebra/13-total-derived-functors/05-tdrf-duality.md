---
title: "Dualite ve taban değişimi"
source: content/A10-homological-algebra/13-total-derived-functors/05-tdrf-duality.md
source_hash: "2098ee80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mükemmel bir kompleksin duali

Sol $R$-modüllerin bir $X$ kompleksi için şu olsun:
$$ X^\vee = \mathbf{R}\operatorname{Hom}_R(X, R) . $$ {#eq:tdrf-dual}
Bu, $(\xi r)(x) = \xi(x)r$ ile, sağ $R$-modüllerin bir kompleksidir. Aynı biçimde sağ modüllerin bir kompleksinin, sol modüllerden oluşan bir duali vardır. Sonlu üreteçli projektif bir modül için $P^\vee$, $0$ derecesindeki dual modüldür. Sonlu boyutlu doğrusal cebirin kuralları mükemmel komplekslere genişler (@def:dcat-perfect).

::: theorem thm:tdrf-perfect-dual (Mükemmel komplekslerin dualleri) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
$P$ sol $R$-modüllerin mükemmel bir kompleksi olsun.

1. $P^\vee$ sağ $R$-modüllerin mükemmel bir kompleksidir ve $\mathsf{D}(R)$'de doğal bir $P \to P^{\vee\vee}$ izomorfizması vardır.
2. $\mathsf{D}(R)$'deki her $X$ için şu doğal izomorfizma vardır:
$$ P^\vee \otimes^{\mathbf{L}}_R X \cong \mathbf{R}\operatorname{Hom}_R(P, X) . $$ {#eq:tdrf-evaluation}
:::

::: proof
$P$'yi sonlu üreteçli projektif modüllerin sınırlı bir kompleksi olarak alabiliriz. O zaman, $n$ derecesindeki terimi $\operatorname{Hom}_R(P^{-n}, R)$ olmak üzere, $P^\vee = \operatorname{Hom}^\bullet_R(P, R)$'dir. Bunlar sonlu üreteçli projektif sağ modüllerdir, çünkü $R$, $R$'ye, direkt toplamlar direkt toplamlara gider. Ayrıca $P$ ve $P^\vee$ K-projektiftir.

*Madde 2.* $P^\vee$'deki $\xi$ ve $X$'teki $x$ için şunu koyun:
$$ \vartheta(\xi \otimes x)(p) = (-1)^{|x||p|}\xi(p)x . $$ {#eq:tdrf-evaluation-sign}
Bu bir $P^\vee \otimes_R X \to \operatorname{Hom}^\bullet_R(P, X)$ morfizmasıdır. Bunu kontrol etmek için $|\xi| = m$ ve $|x| = j$ olsun. $\vartheta(d(\xi \otimes x))$'te $\xi(p)\,dx$ teriminin işareti $(-1)^m(-1)^{(j+1)m} = (-1)^{jm}$'dir, çünkü orada $|p| = -m$'dir. Bu, $d(\vartheta(\xi \otimes x)(p))$'deki işarettir. $\xi(dp)x$ teriminin işareti $\vartheta(d\xi \otimes x)$'te $-(-1)^m(-1)^{j(m+1)}$'dir. $-(-1)^{m+j}\vartheta(\xi \otimes x)(dp)$'de ise işareti $-(-1)^{m+j}(-1)^{jm}$'dir ve bu aynıdır.

Her derecede $\vartheta$, $\operatorname{Hom}_R(P^i, R) \otimes_R X^j \to \operatorname{Hom}_R(P^i, X^j)$ dönüşümlerinin sonlu bir direkt toplamıdır. Böyle bir dönüşüm $P^i = R$ için birebir örtendir, dolayısıyla sonlu toplamlar ve onların direkt toplam terimleri için de öyledir. Dolayısıyla $\vartheta$ komplekslerin bir izomorfizmasıdır.

*Madde 1.* $\operatorname{ev}(p)(\xi) = (-1)^{|p||\xi|}\xi(p)$ dönüşümü, aynı türden bir sayımla, bir $P \to P^{\vee\vee}$ morfizmasıdır. Her derecede, bir işaret farkıyla, sonlu üreteçli projektif bir modülden onun ikinci dualine giden dönüşümdür. $R$ için bir izomorfizmadır, dolayısıyla bu modüllerin hepsi için de öyledir.
:::

::: example ex:tdrf-dual-cyclic (Sonlu devirli bir grubun duali)
$R = \mathbb{Z}$ olsun, $P = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$ de $-1$ ve $0$ derecelerinde $\mathbb{Z}/n$'nin bir çözülümü olsun. O zaman $P^\vee$, $0$ ve $1$ derecelerindeki $\mathbb{Z} \xrightarrow{-n} \mathbb{Z}$'dir, dolayısıyla
$$ \mathbf{R}\operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z}) \cong \mathbb{Z}/n[-1] . $$ {#eq:tdrf-dual-cyclic}
$\operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z})$ dual modülü $0$'dır ve grubu unutur. Dual kompleks onu unutmaz ve ikinci dual yine $\mathbb{Z}/n$'dir (@fig:tdrf-dual).
:::

::: figure fig:tdrf-dual {fig=a10-tdrf-dual width=0.9}
Dualite $0$ derecesindeki bir aynadır. $\mathbb{Z}/n$'nin $P$ kompleksi $-1$ ve $0$ derecelerindedir. Ayna görüntüsünün $1$ derecesindeki kohomolojisi $\mathbb{Z}/n$'dir ve ikinci bir yansıma $P$'ye izomorf bir kompleks verir.
:::

@exr:tdrf-duality-groups, kohomoloji grupları sonlu üreteçli olan bütün kompleksleri ele alır.

## Halka değişimi

$\varphi\colon R \to S$ bir halka homomorfizması olsun. $S$-modüllerin bir kompleksi $\varphi$ ile $R$-modüllerin bir kompleksidir ve bu $\mathsf{D}(S) \to \mathsf{D}(R)$ kısıtlaması iki yandan tamdır. Öteki yönde $S \otimes^{\mathbf{L}}_R -$ vardır.

::: proposition prop:tdrf-base-change (İzdüşüm formülü ve taban değişimi) {lean="none: the statement uses the derived tensor product of complexes of modules, which Mathlib does not have"}
1. $S \otimes^{\mathbf{L}}_R -\colon \mathsf{D}(R) \to \mathsf{D}(S)$ kısıtlamanın sol eşleniğidir ve mükemmel kompleksleri mükemmel komplekslere gönderir.
2. **Türetilmiş kategoride izdüşüm formülü** (projection formula in the derived category) geçerlidir: $\mathsf{D}(S^{\mathrm{op}})$'deki $M$ ve $\mathsf{D}(R)$'deki $A$ için
$$ M \otimes^{\mathbf{L}}_S (S \otimes^{\mathbf{L}}_R A) \cong M \otimes^{\mathbf{L}}_R A . $$ {#eq:tdrf-projection}
3. $R$ değişmeli olsun, $R'$ ve $S$ değişmeli $R$-cebirleri olsun ve $S' = R' \otimes_R S$ olsun. Bütün $i > 0$ için $\operatorname{Tor}_i^R(R', S) = 0$ ise $\mathsf{D}(S)$'deki bütün $N$'ler için
$$ R' \otimes^{\mathbf{L}}_R N \cong S' \otimes^{\mathbf{L}}_S N \quad \text{şurada: } \mathsf{D}(R') . $$ {#eq:tdrf-base-change}
:::

@exr:tdrf-base-change ispatı ister. Birinci madde, $M = S$ çift modülü için @thm:tdrf-adjunction teoremidir. Bölüm 9'un @eq:dbcx-change-tor spektral dizisi, $S \otimes^{\mathbf{L}}_R A$'nın yalnızca kohomolojisini bildiğimizde @eq:tdrf-projection formülünden geriye kalandır.

::: example ex:tdrf-base-change (Tor üzerindeki koşul)
$R = \mathbb{Z}$ ve $R' = S = N = \mathbb{Z}/2$ olsun, dolayısıyla $S' = \mathbb{Z}/2$'dir. O zaman $S' \otimes^{\mathbf{L}}_S N = \mathbb{Z}/2$'dir, çünkü $S$ bir cisimdir. Ama $R' \otimes^{\mathbf{L}}_R N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2[1]$'dir. Burada $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/2, \mathbb{Z}/2) \neq 0$'dır ve @eq:tdrf-base-change geçersizdir.
:::

::: check chk:tdrf-duality
1. Mükemmel bir $P$ kompleksi için $(P[1])^\vee$'yi bulun.
2. $P$ mükemmel olsun. $\mathbf{R}\operatorname{Hom}_R(P, -)$'nin, komplekslerin bir direkt toplamını değerlerin direkt toplamına gönderdiğini gösterin.
3. $R = \mathbb{Z}/4$ olsun. $\mathbb{Z}/2$'nin $\mathsf{D}(R)$'de ikinci dualine izomorf olduğunu gösterin. Mükemmel bir kompleks midir?
:::

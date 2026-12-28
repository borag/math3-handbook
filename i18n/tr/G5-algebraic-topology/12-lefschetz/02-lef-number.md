---
title: "Lefschetz sayısı"
source: content/G5-algebraic-topology/12-lefschetz/02-lef-number.md
source_hash: "02bf86bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 12.1'in örnekleri her dönüşüm için bir sayı düşündürür. Bu kısım o sayıyı tanımlar, yalnızca homotopi sınıfına bağlı olduğunu gösterir ve onu hücrelerden hesaplar.

## Tanım

Katsayıları $\mathbb{Q}$'da olan homoloji, Kısım 9.2'deki homolojidir. $X$ sonlu bir CW kompleksi ise her $H_k(X; \mathbb{Q})$ sonlu boyutlu bir vektör uzayıdır ve $k > \dim X$ için $0$'dır. @thm:coh-uct-homology ve $\operatorname{Tor}(A, \mathbb{Q}) = 0$ gereğince bu uzay $H_k(X) \otimes \mathbb{Q}$'dur ve boyutu $b_k(X)$ Betti sayısıdır (@def:shom-betti). Aynısı, sonlu bir $Y$ CW kompleksinin bir $X$ retraktı için de geçerlidir. Gerçekten, $i$ içerme dönüşümü ve $r$ retraksiyonu için $r i = \mathrm{id}$, $H_k(X)$'i $H_k(Y)$'nin bir direkt toplam terimi yapar.

::: definition def:lef-number (Lefschetz sayısı)
$X$, $H_k(X; \mathbb{Q})$ rasyonel homoloji grupları sonlu boyutlu olan ve büyük $k$ için sıfır olan bir uzay olsun. Bir $f \colon X \to X$ dönüşümünün **Lefschetz sayısı** (Lefschetz number) şudur:
$$ L(f) = \sum_{k \ge 0} (-1)^k \operatorname{tr} \big( f_* \colon H_k(X; \mathbb{Q}) \to H_k(X; \mathbb{Q}) \big) . $$ {#eq:lef-number}
:::

::: lean def:lef-number
:::

$T_k$ burulma alt grubu olmak üzere $F_k = H_k(X) / T_k$ olsun; bu, rankı $b_k$ olan serbest bir gruptur. $f_*$ dönüşümü $T_k$'yi $T_k$'nin içine gönderir, dolayısıyla $F_k$'nin, $F_k$'nin bir tabanındaki matrisi bir tam sayı matrisi olan bir dönüşümünü indükler. Bu taban $H_k(X) \otimes \mathbb{Q}$'nun da bir tabanıdır ve $f_*$'ın orada matrisi aynıdır. Demek ki $L(f)$, $f_*$'ın $H_k(X)$'lerin serbest kısımları üzerindeki izlerinin alterne toplamıdır ve bir tam sayıdır.

::: proposition prop:lef-homotopy-invariance (Lefschetz sayısının kuralları) {lean="none: this library has not stated it yet"}
$X$ ve $Y$, @def:lef-number tanımındaki gibi olsun.

1. $f \simeq g \colon X \to X$ ise $L(f) = L(g)$'dir.
2. $L(\mathrm{id}_X) = \sum_k (-1)^k b_k(X)$'tir ve bu, sonlu bir $X$ CW kompleksi için $\chi(X)$'tir.
3. $X$ yol bağlantılı ise ve $f$ sabit bir dönüşüme homotop ise $L(f) = 1$'dir.
4. $h \colon X \to Y$ ve $g \colon Y \to X$ dönüşümleri için $L(g h) = L(h g)$'dir.
:::

::: proof
Madde 1, $f_* = g_*$ olduğundan geçerlidir (@thm:shom-homotopy-invariance) ve aynı ispat $\mathbb{Q}$ katsayılarıyla da işler. Madde 2'de her iz $\operatorname{tr} \mathrm{id} = b_k$'dir ve @eq:cell-euler-betti $\chi(X)$'i verir. Madde 3'te sabit bir $c$ dönüşümü bir nokta üzerinden çarpanlara ayrılır, dolayısıyla $k > 0$ için $H_k$ üzerinde $c_* = 0$'dır. Bir noktanın sınıfının gerdiği $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$ üzerinde $c_*$ birim dönüşümdür. Demek ki $L(c) = 1$'dir ve madde 1, $L(f) = 1$ verir. Madde 4, her derecede, Kısım 12.1'in 1. kuralı, yani $\operatorname{tr}(g_* h_*) = \operatorname{tr}(h_* g_*)$'dır.
:::

Kısım 12.1'in dönüşümleri için $L(f_d) = 1 - d$, $L(\rho) = 2$, $L(a) = 0$ ve $L(\tau) = 0$'dır. $n \ge 1$ olmak üzere bir $f \colon S^n \to S^n$ dönüşümü için
$$ L(f) = 1 + (-1)^n \deg f . $$ {#eq:lef-sphere}
$K$ Klein şişesi için, @prop:shom-klein gereğince, $H_1(K; \mathbb{Q}) \cong \mathbb{Q}$ ve $H_2(K; \mathbb{Q}) = 0$'dır. Demek ki, $f$ dönüşümü $H_1(K; \mathbb{Q})$'yu $t$ ile çarpıyorsa, $L(f) = 1 - t$'dir ve $L(\mathrm{id}_K) = 0 = \chi(K)$'dir.

## Hopf iz formülü

Tanım homolojiyi kullanır. Zincir gruplarıyla çalışmak çoğu zaman daha kolaydır, çünkü bir dönüşüm onlar üzerinde açıkça yazılan matrislerle etki eder. Sıradaki lemma doğrusal cebirdir.

::: lemma lem:lef-chain-trace (Bir zincir kompleksi üzerindeki izler) {lean="none: this library has not stated it yet"}
$C$, $\mathbb{Q}$ üzerinde vektör uzaylarının, bütün $k$'ler için $\dim C_k < \infty$ ve $k < 0$ ve $k > N$ için $C_k = 0$ olan bir zincir kompleksi olsun. $\varphi \colon C \to C$ bir zincir dönüşümü ve $\varphi_*$, $H_k(C)$ üzerinde indüklenen dönüşüm olsun. O zaman
$$ \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_k = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_* |_{H_k(C)} . $$ {#eq:lef-chain-trace}
:::

::: proof
$Z_k = \ker \partial_k$ ve $B_k = \operatorname{im} \partial_{k+1}$ olsun; dolayısıyla $B_k \subseteq Z_k \subseteq C_k$ ve $H_k(C) = Z_k / B_k$'dir. $\partial \varphi = \varphi \partial$ olduğundan $\varphi_k$ dönüşümü $Z_k$'yi $Z_k$'nin içine, $B_k$'yi $B_k$'nin içine gönderir. Kısım 12.1'in 2. kuralı, $Z_k \subseteq C_k$'ye ve $B_k \subseteq Z_k$'ye uygulanarak, şunu verir:
$$ \operatorname{tr} \varphi_k = \operatorname{tr} \varphi_k |_{B_k} + \operatorname{tr} \varphi_* |_{H_k(C)} + \operatorname{tr} \bar{\varphi}_k , $$
burada $\bar{\varphi}_k$, $C_k / Z_k$ üzerinde indüklenen dönüşümdür. $\partial_k$ sınırı bir $C_k / Z_k \to B_{k-1}$ izomorfizması indükler ve $\partial_k \varphi_k = \varphi_{k-1} \partial_k$'dir. Demek ki $\bar{\varphi}_k$ ve $\varphi_{k-1}|_{B_{k-1}}$ eşleniktir ve izleri aynıdır. $\beta_{-1} = \beta_N = 0$ olmak üzere $\beta_k = \operatorname{tr} \varphi_k |_{B_k}$ yazın. O zaman $\operatorname{tr} \varphi_k = \operatorname{tr} \varphi_* |_{H_k(C)} + \beta_k + \beta_{k-1}$'dir. Alterne toplamda her $\beta_k$, $(-1)^k$ ve $(-1)^{k+1}$ işaretleriyle geçer, dolayısıyla sadeleşir.
:::

$X$ sonlu bir CW kompleksi ve $f \colon X \to X$ hücresel bir dönüşüm olsun. @def:cell-cellular-map gereğince $f$, $C^{\mathrm{CW}}(X)$ hücresel zincir kompleksinin bir $f_k$ zincir dönüşümünü indükler ve bunun homoloji üzerindeki dönüşümleri, @thm:cell-cellular-singular teoreminin izomorfizması altında $f_*$'dır. Her hücrenin bir yönlendirmesini seçin; o zaman $C^{\mathrm{CW}}_k(X) = \mathbb{Z}^{c_k}$'dir ve $f_k$ bir tam sayı matrisidir.

::: theorem thm:lef-hopf-trace (Hopf iz formülü) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$X$, boyutu $N$ olan sonlu bir CW kompleksi ve $f \colon X \to X$ hücresel bir dönüşüm olsun. O zaman
$$ L(f) = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \big( f_k \colon C^{\mathrm{CW}}_k(X) \to C^{\mathrm{CW}}_k(X) \big) . $$ {#eq:lef-hopf-trace}
:::

::: proof
$f_k \otimes 1$ zincir dönüşümüyle $C = C^{\mathrm{CW}}(X) \otimes \mathbb{Q}$ olsun. Matrisleri $f_k$'nin matrisleridir, dolayısıyla @eq:lef-chain-trace eşitliğinin sol tarafı @eq:lef-hopf-trace eşitliğinin sağ tarafıdır. $C^{\mathrm{CW}}(X)$ kompleksi serbesttir, dolayısıyla @thm:coh-uct-homology, Tor terimi sıfır olduğundan, doğal olarak $H_k(C) \cong H_k^{\mathrm{CW}}(X) \otimes \mathbb{Q}$ verir. @thm:cell-cellular-singular ile bu, $H_k(X) \otimes \mathbb{Q} \cong H_k(X; \mathbb{Q})$'dur ve dönüşümler $f_*$'a karşılık gelir. Demek ki @eq:lef-chain-trace eşitliğinin sağ tarafı $L(f)$'dir.
:::

$f_k$'nin matrisinde, bir $e$ hücresindeki köşegen eleman, $f$'nin $e$'yi kendi üzerine gönderme derecesidir. Demek ki $L(f)$ yalnızca $f$'nin kendi üzerlerine gönderdiği hücreleri görür. Hesabın bir yordam olarak yazılışı şudur.

::: algorithm alg:lef-number (Hücresel bir dönüşümün Lefschetz sayısı)
1. girdi: serbest grupların sonlu bir zincir kompleksinin $D_1, \ldots, D_N$ sınır matrisleri ve bir $F$ zincir dönüşümünün $F_0, \ldots, F_N$ tam sayı matrisleri
2. $1 \le k \le N$ için $D_k F_k = F_{k-1} D_k$ olduğunu kontrol edin ve biri sağlanmazsa durun
3. $\sum_{k=0}^{N} (-1)^k \operatorname{tr} F_k$'yi döndürün
:::

`examples/G5/lefschetz/lefschetz.go` dosyasındaki `Number` fonksiyonu @alg:lef-number algoritmasını izler. `HomologyTraces` fonksiyonu aynı toplamı rasyonel homolojinin tabanlarından hesaplar. $S^2$'nin bir $0$-hücreli ve bir $2$-hücreli hücresel kompleksi üzerinde birim dönüşümün matrisleri $(1)$ ve $(1)$'dir ve `Number` $2$ döndürür.

::: example ex:lef-rp2-cells (Projektif düzlemin dönüşümleri)
$\mathbb{R}P^2$'ye, $d_1 = 0$ ve $d_2 = 2$ olan $e_0$, $e_1$, $e_2$ hücrelerini verin (@prop:cell-rpn). Hücresel bir $f$ dönüşümü için, $m$ ve $n$ tam sayılar olmak üzere $f_0 = (1)$, $f_1 = (m)$ ve $f_2 = (n)$'dir. $d_2 f_2 = f_1 d_2$ bağıntısı $2 n = 2 m$ demektir, dolayısıyla $m = n$'dir. O zaman, $H_k(\mathbb{R}P^2; \mathbb{Q})$'nun $k = 0$ için $\mathbb{Q}$, öteki durumlarda $0$ olmasıyla uyumlu olarak, @eq:lef-hopf-trace $L(f) = 1 - m + m = 1$ verir.
:::

::: check chk:lef-number
1. $a$ ilmeğini $a b$'ye, $b$ ilmeğini $b$'ye gönderen ve taban noktasını sabit bırakan $f \colon S^1 \vee S^1 \to S^1 \vee S^1$ için $L(f)$'yi hesaplayın.
2. $S^1$'in her $f$ dönüşümü için $L(f) = 1 - \deg f$ olduğunu @eq:lef-sphere ile gösterin.
3. Büzülebilir bir $X$ uzayının bütün dönüşümleri için $L(f)$'nin aynı olduğunu gösterin.
:::

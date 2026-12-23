---
title: "Durağan nokta yok"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/02-hos-nonstationary.md
source_hash: "5ed02cb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Faz ve genlik

::: definition def:hos-oscillatory-integral (Salınımlı integral) {lean="none: new; Mathlib has the Fourier integral but no general phase"}
$U \subseteq \mathbb{R}^n$ açık, $\varphi \colon U \to \mathbb{R}$ pürüzsüz olsun ve $a \in C_c^\infty(U)$ karmaşık değerli olsun.
$$ I(\lambda) = \int_U e^{i\lambda\varphi(x)} \, a(x) \, dx \qquad (\lambda > 0) $$ {#eq:hos-integral}
integraline, *fazı* $\varphi$ ve *genliği* $a$ olan bir **salınımlı integral** (oscillatory integral) denir. $\nabla\varphi(x) = 0$ olan bir $x$ noktası $\varphi$'nin bir *kritik noktası* ya da durağan noktasıdır.
:::

Kısım 10.8 bu türden operatörleri ele alır. Her zaman $|I(\lambda)| \le \lVert a \rVert_1$'dir. Soru, $\lambda \to \infty$ için $I(\lambda)$'nın ne kadar hızlı azaldığıdır.

$\omega$ bir birim vektör olmak üzere $-2\pi x \cdot \omega$ fazı $I(\lambda) = \hat a(\lambda\omega)$ verir ve bu, $\frac1\lambda$'nın her kuvvetinden daha hızlı azalır. Sıradaki teorem, kritik noktası olmayan her faz için aynı şeyi söyler.

::: theorem thm:hos-nonstationary (Durağan olmayan faz) {lean="none: new; Mathlib has only the lemma of Riemann and Lebesgue for linear phases"}
@def:hos-oscillatory-integral içinde, $a$'nın desteği üzerinde $\nabla\varphi \ne 0$ olsun. O zaman her $N \ge 0$ için öyle bir $C_N$ sabiti vardır ki
$$ |I(\lambda)| \le C_N \, \lambda^{-N} \qquad (\lambda > 0) . $$
$K \subset U$ kompakt ve $B, c > 0$ olsun. $\operatorname{supp} a \subseteq K$ olan, $\operatorname{supp} a$ üzerinde $|\nabla\varphi| \ge c$ olan ve $K$ üzerinde $\varphi$'nin mertebesi en çok $N + 1$ olan türevleri ile $a$'nın mertebesi en çok $N$ olan türevleri $B$'yi aşmayan bütün $\varphi$ ve $a$'ları alın. Tek bir $C_N$ sabiti bunların hepsi için geçerlidir.
:::

Kısım 10.1'deki gibi, $e^{i\lambda\varphi}$, kendisinin bir türevinin $\frac1\lambda$ katıdır. Demek ki her kısmi integrasyon bir $\frac1\lambda$ çarpanı verir. Bu, **durağan olmayan faz** (nonstationary phase) yöntemidir.

::: proof
$\nabla\varphi \ne 0$ olan açık küme üzerinde $v = \frac{\nabla\varphi}{|\nabla\varphi|^2}$ olsun. Bu vektör alanı pürüzsüzdür ve $v \cdot \nabla\varphi = 1$'dir. Demek ki $v \cdot \nabla e^{i\lambda\varphi} = i\lambda \, e^{i\lambda\varphi}$'dir. $a v$ alanı pürüzsüzdür ve desteği $\operatorname{supp} a$'nın içindedir; onu $0$ ile genişletiriz. Her değişkende kısmi integrasyonun sınır terimi yoktur, çünkü $av$ kompakt desteklidir. Kısmi integrasyon şunu verir:
$$ I(\lambda) = \frac{1}{i\lambda} \int a \, v \cdot \nabla e^{i\lambda\varphi} \, dx = \frac1\lambda \int e^{i\lambda\varphi} \, Da \, dx , \qquad Da = i \operatorname{div}(a v) . $$ {#eq:hos-parts}
$Da$ fonksiyonu yine $C_c^\infty(U)$'dadır ve desteği $\operatorname{supp} a$'nın içindedir. Demek ki adımı yineleyebiliriz. $N$ adımdan sonra $I(\lambda) = \lambda^{-N} \int e^{i\lambda\varphi} \, D^N a \, dx$'tir, dolayısıyla $|I(\lambda)| \le \lambda^{-N} \, \lVert D^N a \rVert_1$'dir.

Son iddia için $D^N a$'ya bakarız. Çarpım ve bölüm kuralları gereğince bu, çarpımların bir toplamıdır. Çarpanlar, $a$'nın mertebesi en çok $N$ olan türevleri, $\varphi$'nin mertebesi en çok $N + 1$ olan türevleri ve $|\nabla\varphi|^{-2}$'nin kuvvetleridir. Terimlerin sayısı yalnızca $n$ ve $N$'ye bağlıdır. $\operatorname{supp} a$ üzerinde her çarpanın $B$ ve $c$ cinsinden bir sınırı vardır ve desteğin dışında $D^N a = 0$'dır. Demek ki $\lVert D^N a \rVert_1$ en çok, yalnızca $n$, $N$, $|K|$, $B$ ve $c$'ye bağlı olan bir sabittir.
:::

## Genlik pürüzsüz olmalıdır

@eq:hos-linear gereğince $1_{[-1, 1]}$ genliği, sınır terimleri yüzünden, yalnızca $\frac1\lambda$ verir. $a \in L^1$ ve doğrusal bir faz için integral $0$'a yakınsar (@thm:ftr-riemann-lebesgue), ama bir hız verilmez.

## Yalnızca kritik noktalar önemlidir

Bir genliği sık sık, kritik noktaların yakınındaki bir parça ile onlardan uzaktaki bir parçaya ayıracağız. $K$ kompakt olsun ve $V_1, \dots, V_m$, $K$'yi örten açık kümeler olsun. O zaman şu fonksiyonlar vardır:
$$ \eta_j \in C_c^\infty(V_j) , \qquad 0 \le \eta_j \le 1 , \qquad \eta_1 + \dots + \eta_m = 1 \ \text{ şurada: } K . $$ {#eq:hos-partition}
Bunu görmek için, $K$'ye uzaklığı en çok $\delta$ olan bütün noktaları içeren ve yine örtülen kompakt bir $K'$ kümesi alın. @prop:rmk-partition-unity, $K'$ için bu özellikleri taşıyan sürekli $h_j$ fonksiyonlarını verir. O zaman $\rho$ bir yumuşatıcı olmak üzere $\eta_j = h_j * \rho_\varepsilon$ pürüzsüzdür (@prop:lcvx-bump). Küçük $\varepsilon < \delta$ için desteği $V_j$'nin içindedir ve $K$ üzerinde toplam $1$'dir.

::: corollary cor:hos-localization (Yerelleştirme) {lean="none: new; Mathlib has no asymptotics of integrals with a general phase"}
$a, b \in C_c^\infty(U)$, $\varphi$'nin her kritik noktasının bir komşuluğunda eşit olsun. O zaman her $N$ için, genlikleri $a$ ve $b$ olan @eq:hos-integral integrallerinin farkı en çok $C_N \lambda^{-N}$'dir.
:::

::: proof
$a - b$ fonksiyonu her kritik noktanın bir komşuluğunda $0$'dır. Demek ki desteğinde kritik nokta yoktur ve @thm:hos-nonstationary, $a - b$ için geçerlidir.
:::

::: check chk:hos-nonstationary
1. $n = 1$ ve $\varphi(x) = x$ için $Da$'yı hesaplayın ve @eq:hos-parts eşitliğini kontrol edin.
2. $\varphi(x) = x^3 + x$ fazının $\mathbb{R}$ üzerinde kritik noktası yoktur. @thm:hos-nonstationary hangi genlikler için uygulanabilir?
3. $\int_{-1}^1 (1 - |x|) \, e^{i\lambda x} \, dx = 2\lambda^{-2} (1 - \cos\lambda)$ olduğunu gösterin. Genliğin köşesi neye mal olur?
4. $0 < s \le 1$ olmak üzere $\mathbb{R}$ üzerinde $\varphi_s(x) = sx$ olsun ve $\int a \, dx \ne 0$ olan bir $a \in C_c^\infty(\mathbb{R})$'yi sabit tutun. Neden bütün $s$'ler için geçerli olan bir $C_1$ sabiti yoktur?
:::

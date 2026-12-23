---
title: "Doğrusal faz"
source: content/C6-signal-processing/04-filters/03-fltr-linear-phase.md
source_hash: "eb3d10ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir filtrenin bir kazancı ve bir gecikmesi vardır. Gecikme bütün frekanslar için aynı değilse bir sesin tonları birbirinden uzaklaşır ve keskin bir tık küçük bir cıvıltıya dönüşür. Simetrik katsayılar bunu önler.

::: definition def:fltr-linear-phase (Doğrusal fazlı filtre)
$h$, $0 \le n \le M$ dışında $h[n] = 0$ olan gerçek bir sinyal olsun. $h$ simetrikse, yani her $n$ için $h[M - n] = h[n]$ ise, ya da antisimetrikse, yani her $n$ için $h[M - n] = -h[n]$ ise, filtreye **doğrusal fazlı filtre** (linear-phase filter) denir. $M + 1$ katsayısı vardır. [Doğrusal faz]{.idx}dan söz eder ve dört tip ayırt ederiz:

| | $M$ çift sayı | $M$ tek sayı |
| --- | --- | --- |
| simetrik | I. tip | II. tip |
| antisimetrik | III. tip | IV. tip |
:::

::: lean def:fltr-linear-phase
:::

$e^{-i\omega M/2}$ çarpanını yanıttan dışarı alın. Simetrik katsayılar için $n$ ve $M - n$ terimleri kosinüsler hâlinde, antisimetrik katsayılar için sinüsler hâlinde birleşir:
$$ \hat h(\omega) = e^{-i\omega M/2} A(\omega), \quad A(\omega) = \sum_{n=0}^{M} h[n] \cos \big( (n - \tfrac M2)\, \omega \big) \qquad \text{(simetrik)}, $$ {#eq:fltr-symmetric}
$$ \hat h(\omega) = i\, e^{-i\omega M/2} A(\omega), \quad A(\omega) = \sum_{n=0}^{M} h[n] \sin \big( (\tfrac M2 - n)\, \omega \big) \qquad \text{(antisimetrik)}. $$ {#eq:fltr-antisymmetric}
Gerçek $A$ fonksiyonu filtrenin [genlik]{.idx}idir. Büyüklüğü kazançtır ve negatif olabilir. $A(\omega) \ne 0$ olan yerde $\frac{\hat h'}{\hat h} = -\frac{iM}{2} + \frac{A'}{A}$'dır. Demek ki @def:ltis-group-delay gereğince grup gecikmesi böyle her frekansta $\frac M2$'dir.

$h$ I. tipten olsun, geçirme bandının dışında $\hat x = 0$ ve bandın içinde $\lvert A - 1 \rvert \le \delta_p$ olsun. $h * x$ ile geciktirilmiş $S^{M/2} x$ sinyalinin dönüşümleri $A - 1$ çarpanı kadar farklıdır. Demek ki Parseval özdeşliği şunu verir:
$$ \lVert h * x - S^{M/2} x \rVert_2 \le \delta_p\, \lVert x \rVert_2 . $$ {#eq:fltr-delay-error}
Çıktı, en çok $\delta_p$ bağıl hatayla, girdinin $\frac M2$ adım gecikmiş hâlidir.

::: proposition prop:fltr-four-types (Dört tip ve sıfırları) {lean="none: the four types of linear-phase filters with their polynomials in cos and their forced zeros need trigonometric identities and the Chebyshev polynomials in a form that Mathlib does not give as a short proof"}
$h$, $M + 1$ katsayılı ve genliği $A$ olan bir doğrusal fazlı filtre olsun. Aşağıdaki özellikleri olan bir gerçek $p$ polinomu vardır.

(a) I. tip: $\deg p \le \frac M2$ ile $A(\omega) = p(\cos \omega)$. Böyle her $p$ ortaya çıkar.

(b) II. tip: $A(\omega) = \cos \frac{\omega}{2} \cdot p(\cos \omega)$, dolayısıyla $A(\pi) = 0$.

(c) III. tip: $A(\omega) = \sin \omega \cdot p(\cos \omega)$, dolayısıyla $A(0) = A(\pi) = 0$.

(d) IV. tip: $A(\omega) = \sin \frac{\omega}{2} \cdot p(\cos \omega)$, dolayısıyla $A(0) = 0$.
:::

::: proof
(a) $K = \frac M2$ olsun. @eq:fltr-symmetric içindeki $n = K \pm k$ terimleri eşittir, dolayısıyla şu geçerlidir:
$$ A(\omega) = \sum_{k=0}^{K} a_k \cos k\omega , \qquad a_0 = h[K], \quad a_k = 2h[K - k] \ (k \ge 1). $$ {#eq:fltr-type-one}
Burada, $T_k$ derecesi $k$ olan Chebyshev polinomu olmak üzere, $\cos k\omega = T_k(\cos \omega)$'dır. $T_0, \dots, T_K$ polinomları, derecesi en çok $K$ olan polinomların bir tabanıdır. Demek ki bu dereceden her $p$ tam olarak bir $a_0, \dots, a_K$ listesine ve tam olarak bir simetrik $h$'ye aittir.

(c) Aynı yolla $h[K] = 0$ ve $A(\omega) = \sum_{k=1}^{K} 2h[K - k] \sin k\omega$'dır. $\frac{\sin k\omega}{\sin \omega}$ oranı $\cos \omega$'nın bir polinomudur. Bu, $k = 1$ ve $k = 2$ için geçerlidir ve $\sin (k+1)\omega = 2 \cos \omega \sin k\omega - \sin (k-1)\omega$ bir sonraki $k$'yi verir.

(d) Şimdi $\frac M2 - n$ sayıları, $k \ge 0$ tam sayılarıyla $\pm(k + \frac12)$'dir ve $A$, $\sin (k + \frac12)\omega$ fonksiyonlarının bir bileşimidir.
$$ \sin (k + \tfrac12)\omega - \sin (k - \tfrac12)\omega = 2 \cos k\omega \, \sin \tfrac{\omega}{2} $$
eşitliğinden, tümevarımla, bunların her birinin $\sin \frac{\omega}{2}$ ile $\cos \omega$'nın bir polinomunun çarpımı olduğunu görürüz.

(b) Aynı akıl yürütme kosinüslerle işler ve @exr:fltr-type-two alıştırmasıdır.
:::

Sıfırlar katsayıların değerlerine bağlı değildir. Bir alçak geçiren filtrede $A(0) \approx 1$ olmalıdır, dolayısıyla tipi I ya da II'dir. Bir yüksek geçiren filtre $A(\pi) \approx 1$ gerektirir, dolayısıyla tipi I ya da IV'tür. Bu yüzden, simetri istersek, telefon için filtrenin tek sayıda katsayısı vardır. III. tip, yanıtı $0$'da ve $\pi$'de işaret değiştiren, @prop:ltis-hilbert-filter önermesindeki Hilbert filtresine uyar.

::: example ex:fltr-types (Her tipten bir filtre)
@fig:fltr-types, hepsinin en büyük kazancı $1$ olan dört kısa filtre gösterir.

| Tip | Filtre katsayıları | Genlik | Zorunlu sıfırlar |
| --- | --- | --- | --- |
| I | $\frac16 (1, 4, 1)$ | $\frac13 (2 + \cos \omega)$ | yok |
| II | $\frac18 (1, 3, 3, 1)$ | $\cos^3 \frac{\omega}{2}$ | $\pi$ |
| III | $\frac12 (1, 0, -1)$ | $\sin \omega$ | $0$ ve $\pi$ |
| IV | $\frac18 (-1, 3, -3, 1)$ | $\sin^3 \frac{\omega}{2}$ | $0$ |

II. tip için @eq:fltr-symmetric toplamı $\frac14 \cos \frac{3\omega}{2} + \frac34 \cos \frac{\omega}{2}$'dir ve $\cos 3t = 4 \cos^3 t - 3 \cos t$ üçüncü sütunu verir.
:::

::: figure fig:fltr-types {fig=c6-fltr-types width=1}
@ex:fltr-types örneğindeki dört filtrenin katsayıları, (a)-(d), ve genlikleri, (e)-(h). Büyük noktalar, tipin zorunlu kıldığı sıfırları işaretler.
:::

I. tipten bir $h$ alçak geçiren filtresinin bir eşi vardır. $S^{M/2} \delta - h$ filtresinin genliği $1 - A$'dır, dolayısıyla bu, iki hatanın yer değiştirdiği bir yüksek geçiren filtredir.

::: check chk:fltr-linear-phase
1. $(1, -1)$ filtresi hangi tiptendir? Hangi sıfır zorunludur?
2. I. tipten bir filtrenin 91 katsayısı vardır ve filtre bir saniyede 8000 örnekle çalışır. Çıktı kaç milisaniye gecikir?
3. $h$ ve $g$, $M + 1$ ve $N + 1$ katsayılı simetrik filtreler olsun. $h * g$ neden simetriktir? IV. tipten bir $h$ için $h * h$'nin tipi nedir?
:::

---
title: "Galois kohomolojisi"
source: content/A10-homological-algebra/06-group-cohomology/08-grco-galois.md
source_hash: "98550b88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir cisimden modüller {#sec:grco-link-galois link=A5}

*A5'ten anımsatma.* Sonlu bir $L/k$ Galois genişlemesinin, $L^G = k$ olan, $[L : k]$ otomorfizmadan oluşan bir $G = \operatorname{Gal}(L/k)$ grubu vardır (@thm:ftgt-galois-equiv). $G$'nin farklı elemanları, $L^\times$ üzerinde fonksiyonlar olarak, Dedekind teoremi gereğince $L$ üzerinde doğrusal bağımsızdır (@thm:ftgt-dedekind). $x \in L$'nin normu ve izi, bütün $\sigma(x)$'lerin çarpımı ve toplamıdır (@prop:kumm-norm-product). Sonsuz bir Galois genişlemesinin Galois grubu profinittir (@thm:igal-galois-limit).

*Homolojik cebirin kattığı.* $L$ ve $L^\times$ grupları, değişmezleri $k$ ve $k^\times$ olan $G$-modülleridir. Demek ki böyle modüllerin her tam dizisinin $k$ üzerinde bir uzun tam dizisi vardır. Bir Galois grubunun, değerleri bir ayrık modülde olan kohomolojisine **Galois kohomolojisi** (Galois cohomology) denir. Onun iki sıfır olma teoremi vardır ve temelini bunlar oluşturur.

::: theorem thm:grco-hilbert-90 (Noether'in biçiminde Hilbert 90 teoremi)
$L/k$, grubu $G$ olan sonlu bir Galois genişlemesi olsun. O zaman $H^1(G, L^\times) = 0$'dır.
:::

::: proof
$L^\times$'i çarpmayla yazın ve $f$ çaprazlanmış bir homomorfizma olsun, yani $f(\sigma\tau) = f(\sigma) \, \sigma(f(\tau))$ olsun. Dedekind teoremi gereğince $L^\times$ üzerindeki $\sum_{\tau} f(\tau)\tau$ fonksiyonu $0$ değildir. Demek ki $b = \sum_{\tau \in G} f(\tau) \, \tau(c) \neq 0$ olan bir $c \in L^\times$ vardır. O zaman
$$ \sigma(b) = \sum_{\tau} \sigma(f(\tau)) \, \sigma\tau(c) = f(\sigma)^{-1} \sum_{\tau} f(\sigma\tau) \, \sigma\tau(c) = f(\sigma)^{-1} b . $$
Demek ki $f(\sigma) = b/\sigma(b) = \sigma(b^{-1})/b^{-1}$'dir ve $f$ esastır.
:::

::: lean thm:grco-hilbert-90
:::

$G$, $\sigma$ üreteciyle devirliyse @thm:grco-cyclic, teoremi şu önermeye çevirir: normu $1$ olan bir eleman $\sigma(c)/c$ biçimindedir. Bu, Hilbert'in biçimidir (@thm:kumm-hilbert90). İspat, ağırlıkları $\tau(c)$ sayıları olan, önceki kısımlardaki ortalama değerdir. $k$'nin karakteristiği $\lvert G \rvert$'yi bölebilir, dolayısıyla eşit ağırlıklar iş görmezdi.

::: theorem thm:grco-additive (Bir cismin toplamsal grubu) {lean="none: the proof is long and is left to a later pass"}
$L/k$, grubu $G$ olan sonlu bir Galois genişlemesi olsun. O zaman bütün $n \geq 1$ için $H^n(G, L) = 0$'dır.
:::

::: proof
Dedekind teoremi gereğince $\sum_\sigma \sigma$ izi, $L$ üzerinde sıfır fonksiyonu değildir. Değerleri $k$'dedir ve $k$-doğrusaldır, dolayısıyla izi $1$ olan bir $\theta \in L$ vardır. $f$, $n \geq 1$ dereceli bir koçevrim olsun ve şöyle koyun:
$$ b(g_1, \dots, g_{n-1}) = \sum_{h \in G} f(g_1, \dots, g_{n-1}, h) \cdot (g_1 \cdots g_{n-1}h)(\theta) . $$
@lem:grco-average lemmasının ispatını yineleriz. $(df)(g_1, \dots, g_n, h) = 0$'ı $w_h = (g_1 \cdots g_nh)(\theta)$ ile çarpın ve $h$ üzerinden toplamını alın. $w_h = g_1((g_2 \cdots g_nh)(\theta))$ olduğundan birinci terim $g_1b(g_2, \dots, g_n)$ verir. Ortadaki terimlerde $w_h$, $b(\dots, g_ig_{i+1}, \dots)$'ye ait olan ağırlıktır. $g_nh$'li terimde, $b(g_1, \dots, g_{n-1})$'in $g_nh$ toplananının ağırlığıdır. Son terim $(-1)^{n+1}f(g_1, \dots, g_n) \sum_h w_h$'dir ve bu toplam $\theta$'nın izidir, yani $1$'dir. Demek ki $db = (-1)^nf$'dir.
:::

## İki satırda iki klasik teori

$k_s$, $k$'nin bir ayrılabilir kapanışı, yani $k$'nin, bir cebirsel kapanışın içindeki sonlu Galois genişlemelerinin birleşimi olsun. $G_k = \operatorname{Gal}(k_s/k)$ olsun. Açık normal bir $U$ alt grubu için $L = k_s^U$ cismi, grubu $G_k/U$ olan sonlu bir Galois genişlemesidir. $k_s$'nin her elemanı böyle bir cisimdedir, dolayısıyla $k_s$ ve $k_s^\times$ ayrık modüllerdir. Demek ki @thm:grco-profinite gereğince
$$ H^1(G_k, k_s^\times) = 0 , \qquad H^n(G_k, k_s) = 0 \quad (n \geq 1) . $$ {#eq:grco-separable}

::: corollary cor:grco-kummer (Kummer ve Artin-Schreier) {lean="none: the proof is long and is left to a later pass"}
1. $n$, $k$'de $0$ olmayan pozitif bir tam sayı olsun ve $\mu_n \subset k_s^\times$, $n$'inci birim köklerin grubu olsun. O zaman $H^1(G_k, \mu_n) \cong k^\times/(k^\times)^n$'dir. $\mu_n \subset k$ ise bu, $a$'yı $\sigma \mapsto \sigma(\sqrt[n]{a})/\sqrt[n]{a}$'ya gönderen bir $k^\times/(k^\times)^n \cong \operatorname{Hom}_c(G_k, \mu_n)$ izomorfizmasıdır.
2. $k$'nin karakteristiği $p > 0$ ve $\wp(x) = x^p - x$ olsun. O zaman $k/\wp(k) \cong \operatorname{Hom}_c(G_k, \mathbb{F}_p)$'dir ve $n \geq 2$ için $H^n(G_k, \mathbb{F}_p) = 0$'dır.
:::

::: proof
Madde 1 için: $a \neq 0$ olduğunda $x^n - a$ ayrılabilirdir, dolayısıyla $1 \to \mu_n \to k_s^\times \xrightarrow{n} k_s^\times \to 1$ tamdır. Uzun tam dizisi $k^\times \xrightarrow{n} k^\times \to H^1(G_k, \mu_n) \to H^1(G_k, k_s^\times) = 0$ ile başlar. Bağlantı dönüşümü $a$'yı $\sqrt[n]{a}$'ya kaldırır ve onun $d$'sini alır.

Madde 2 için: $x^p - x - a$'nın türevi $-1$'dir, dolayısıyla ayrılabilirdir ve $0 \to \mathbb{F}_p \to k_s \xrightarrow{\wp} k_s \to 0$ tamdır. $H^n(G_k, k_s)$ grupları $n \geq 1$ için $0$'dır. Demek ki dizi $k \xrightarrow{\wp} k \to H^1(G_k, \mathbb{F}_p) \to 0$ ve $1$'in üstündeki derecelerde $0$ verir.
:::

$G_k$'den $n$ mertebeli devirli bir gruba giden örten sürekli bir homomorfizmanın çekirdeği açıktır ve çekirdeğin sabit cismi $n$ dereceli bir devirli genişlemedir. Demek ki madde 1, $k$ birim kökleri içerdiğinde $k$'nin devirli genişlemelerini, madde 2 ise $p$ karakteristiğinde $p$ dereceli devirli genişlemeleri listeler. A5, birinci sonucu $0$ karakteristiğinde (@thm:kumm-cyclic), ikincisini ise cisim cisim (@prop:kumm-artin-schreier) ispatlar. Burada bütün işi iki sıfır olma teoremi yapar.

::: example ex:grco-quadratic (Kuadratik genişlemeler)
$n = 2$ ve karakteristiği $2$ olmayan bir cisim için $\mu_2 = \{1, -1\} \subset k$'dir. Demek ki $k$'nin kuadratik genişlemeleri, $a \mapsto k(\sqrt a)$ olarak, $k^\times/(k^\times)^2$'nin $\neq 1$ elemanlarına karşılık gelir. $q$ tek sayı olmak üzere $k = \mathbb{F}_q$ için yalnız bir tane vardır. $k = \mathbb{Q}$ için grubun, $\mathbb{F}_2$ üzerinde, $-1$'den ve bütün asallardan oluşan tabanı vardır. $k = \mathbb{F}_2$ için sözü madde 2 alır: $\mathbb{F}_2$ üzerinde $\wp = 0$'dır, dolayısıyla $k/\wp(k)$'nin iki elemanı vardır ve bir tek kuadratik genişleme vardır.
:::

::: check chk:grco-galois
1. $L = \mathbb{Q}(i)$ olsun. $\sigma$ karmaşık eşlenik alma olmak üzere, $\sigma(c)/c = (3 + 4i)/5$ olan bir $c \in L$ bulun.
2. $\mu \subset L^\times$, $L$'deki bütün birim köklerin grubu olsun. @thm:grco-hilbert-90 ispatının hangi adımı, $L^\times$ yerine $\mu$ konduğunda bozulur?
3. $k$ ayrılabilir kapalı bir cisim olduğunda, ayrıca $k = \mathbb{R}$ ve $p$ tek sayı olduğunda, $n \geq 1$ için $H^n(G_k, \mathbb{F}_p) = 0$ olması neden doğrudur?
:::

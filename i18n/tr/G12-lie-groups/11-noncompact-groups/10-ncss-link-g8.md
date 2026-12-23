---
title: "Simetrik uzaylar"
source: content/G12-lie-groups/11-noncompact-groups/10-ncss-link-g8.md
source_hash: "f59daadb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümü G8'in simetrik uzaylarına bağlar. $\mathfrak{g}$'nin kompakt bir basit ideali olmasın. Kompakt bir idealin alt grubu $G/K$'nin her noktasını sabit bırakır, dolayısıyla hiçbir şey kaybetmeyiz.

## $G/K$ uzayı {#sec:ncss-link-g8-space link=G8}

@thm:ncss-cartan gereğince, $K$ kompakt olmasa da, kompakt $K_1 = \operatorname{Ad}(K)$ grubuyla $G/K = \operatorname{Ad}(G)/K_1$'dir. Demek ki $(\operatorname{Ad}(G), K_1)$ bir simetrik çifttir (@def:rsym-pair). $[U, \mathfrak{p}] = 0$ olan $U \in \mathfrak{k}$'ler, $\mathfrak{g}$'nin $\mathfrak{k}$ içinde kalan bir idealini oluşturur. Bu, kompakt bir idealdir, dolayısıyla $U = 0$'dır ve çift efektiftir. $\mathfrak{p}$'yi $o = eK$'deki teğet uzayla özdeşliyoruz. Killing formu $\mathfrak{p}$ üzerinde $K$'nin koruduğu bir iç çarpımdır, dolayısıyla $G/K$ üzerinde $G$'nin koruduğu bir metrik verir ve $G/K$ bir simetrik uzaydır (@thm:rsym-pair).

Ortonormal $X, Y \in \mathfrak{p}$ için $\operatorname{sec}(X, Y)$, düzlemlerinin kesit eğriliği olsun; G8 bunu $K(X, Y)$ olarak yazar. @thm:rsym-curvature ve $\kappa$'nın değişmezliği gereğince
$$ \operatorname{sec}(X, Y) = -\kappa([[X, Y], Y], X) = \kappa([X, Y], [X, Y]) \le 0 . $$ {#eq:ncss-curvature}
İşaret doğrudur, çünkü $[X, Y] \in \mathfrak{k}$'dir ve orada $\kappa$ negatiftir. $SL(2, \mathbb{R})$ için $X = \operatorname{diag}(1, -1)/\sqrt8$ ve $Y = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}/\sqrt8$ alın. O zaman $[X, Y] = \frac14\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$'dır ve @eq:ncss-kappa-sl2, $-\frac12$ eğriliğini verir. Demek ki $G/K$, başka bir ölçekle yarı düzlemdir: $\kappa$, alışılmış metriğin iki katıdır.

@eq:rsym-ricci gereğince Ricci eğriliği $\mathfrak{p}$ üzerinde $-\frac12\kappa$'dır; bu, negatif tanımlıdır. Demek ki $G/K$ kompakt olmayan tiptendir (@def:rsym-types) ve @thm:rsym-types uygulanır. $o$'dan geçen jeodezikler, $X \in \mathfrak{p}$ ile $\exp(tX)o$'dur. Demek ki Cartan ayrışımının $\mathfrak{p} \to G/K$ difeomorfizması, Riemann geometrisinin üstel dönüşümüdür. @thm:ncss-maximal-compact teoreminin ispatındaki $p_t$ eğrileri jeodeziktir.

## Düz altmanifoldlar ve kutupsal koordinatlar {#sec:ncss-link-g8-flats link=G8}

$\exp(\mathfrak{a})o$ kümesi bir düz altmanifolddur, yani bir Öklid uzayının bir kopyasıdır ve gerçek rank, simetrik uzayın rankıdır (@lem:rsym-flats, @def:rsym-rank). @cor:ncss-kak gereğince her nokta, tek bir $H \in \overline{\mathfrak{a}^+}$ ile $k\exp(H)o$'dur. $o$'ya uzaklığı $\kappa(H, H)^{1/2}$'dir. @thm:ncss-haar teoremindeki $\prod\sinh(\alpha(H))^{m_\alpha}$ yoğunluğu, bir sabit çarpan farkıyla, $K$'nin bu noktadan geçen yörüngesinin alanıdır.

## Yine kompakt alt gruplar {#sec:ncss-link-g8-compact link=G8}

@thm:ncss-maximal-compact teoreminin ikinci bir ispatı için, kompakt bir $C$ alt grubu $G/K$ Hadamard manifoldu üzerinde etki etsin. Yörüngeleri sınırlıdır. @thm:chad-cartan-fixed-point gereğince bir $go$ sabit noktası vardır ve $g^{-1}Cg \subseteq K$'dir. G8, bir yörüngeyi içeren en küçük yuvarın merkezini alır. Cartan başka bir merkez kullandı [@bridson1999]: $d(x, co)^2$'nin $c \in C$ üzerinden ortalamasının en küçük olduğu $x$ noktası. Kısım 11.3'te, uzaklığın karesinin yerinde @eq:ncss-convex içindeki üstel fonksiyonların toplamı vardır. Üç ispatın üçü de, tek bir minimumu olan bir dışbükey fonksiyon kullanır.

Eğriliği sabit olan üç düzlem en basit durumlardır. $SU(2)/U(1)$ küresi, $\mathbb{H}^2 = SL(2, \mathbb{R})/SO(2)$'nin dualidir: cebiri $\mathfrak{k} \oplus i\mathfrak{p}$'dir ve eğriliğin işareti değişir (@prop:rsym-dual). Öklid düzlemi, hareketlerinin grubunun dönmelere göre bölüm uzayıdır. Orada $[\mathfrak{p}, \mathfrak{p}] = 0$'dır, dolayısıyla eğrilik $0$'dır ve grup yarı basit değildir.

::: check chk:ncss-link-g8
1. Hangi $X, Y \in \mathfrak{p}$ için @eq:ncss-curvature eğriliği $0$'dır?
2. $SL(n, \mathbb{R})/SO(n)$'de bir düz altmanifoldun en büyük boyutu nedir?
3. $SL(3, \mathbb{R})/SO(3)$'ün eğriliğinin negatif bir üst sınırı var mıdır?
:::

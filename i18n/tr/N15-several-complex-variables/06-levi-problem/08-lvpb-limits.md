---
title: "Teoremin söylemedikleri"
source: content/N15-several-complex-variables/06-levi-problem/08-lvpb-limits.md
source_hash: "16762e39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:lvpb-levi, $\Omega$ üzerinde, hiçbir sınır noktasının ötesine genişlemeyen bir fonksiyon verir. Bu fonksiyonun $\partial\Omega$ yakınındaki değerleri hakkında hiçbir şey söylemez ve $\mathbb{C}^n$'nin alt kümeleri üzerine bir teoremdir. Daha ileri giden üç sonucu yalnızca ifade ediyoruz. İspatları, üçüncünün bir parçası dışında, bu kitapta yoktur.

## Sınıra kadar pürüzsüz olan fonksiyonlar

@thm:lvpb-levi teoremindeki fonksiyonlar, @ex:lvpb-lucky içindeki $\frac1q$ gibi, sınırsız olabilir. Genişlemesi olmayan ve bütün türevleri sınıra kadar sürekli olan bir fonksiyon da var mıdır? Birim disk için $\sum_k 2^{-k^2} z^{2^k}$ bir örnektir. Sınırı pürüzsüz olan bölgeler için cevap evettir [@catlin1980].

- $\Omega \subset \mathbb{C}^n$, sınırı $C^\infty$ olan sınırlı ve sözde dışbükey bir bölge olsun. O zaman, $f$'nin bütün türevleri $\overline\Omega$'ya sürekli olarak genişleyecek ve $f$'nin hiçbir sınır noktasının bir komşuluğuna holomorf genişlemesi olmayacak biçimde bir $f \in \mathcal{O}(\Omega)$ vardır.

Aynı bölgeler için $\mathcal{A}$, bu düzenliliği taşıyan bütün $f \in \mathcal{O}(\Omega)$'ların cebiri olsun. Hakim ve Sibony [@hakimsibony1980], 0 olmayan her $\mathcal{A} \to \mathbb{C}$ cebir homomorfizmasının, $\overline\Omega$'nın bir noktasındaki değer olduğunu gösterir. Demek ki $\mathcal{A}$ kapalı bölgeyi belirler.

Pürüzsüz bir sınır burada gereklidir. Kısım 3.4'teki $\{ \lvert z \rvert < \lvert w \rvert < 1 \}$ Hartogs üçgeni için, sınıra kadar pürüzsüz olan her fonksiyon bidiske genişler: bu, @exr:dhol-triangle-smooth alıştırmasıdır.

## Manifoldların artan birleşimleri

@cor:lvpb-union, $\mathbb{C}^n$'nin alt kümeleri üzerine bir teoremdir. Karmaşık manifoldlar üzerinde holomorfluk bölgelerinin yerini Bölüm 10'un *Stein manifoldları* alır. Fornæss [@fornaess1976], birleşimi Stein olmayan, artan bir Stein manifoldları dizisi buldu. $\mathbb{C}^n$'de limiti $-\log d_\Omega$ fonksiyonu denetler; bir manifoldun ise genel olarak böyle bir fonksiyonu yoktur.

## Sınırlarla bölme

$g_1, \ldots, g_m \in \mathcal{O}(\Omega)$ olsun. Hangi $f$ fonksiyonları $h_j \in \mathcal{O}(\Omega)$ ile $f = \sum_j h_j g_j$ biçimindedir? $g_j$'lerin her ortak sıfırı $f$'nin bir sıfırı olmalıdır ve bu yeterli değildir. Skoda teoremi [@skoda1972, Théorème 1] bir integralle yeterli bir koşul verir. $\Omega$ sözde dışbükey, $\psi \in \operatorname{PSH}(\Omega)$, $\alpha > 1$, $q = \min(n, m - 1)$ ve $\lvert g \rvert^2 = \sum_j \lvert g_j \rvert^2$ olsun. Sağ taraf sonluysa şunu sağlayan böyle $h_j$'ler vardır:
$$ \int_\Omega \lvert h \rvert^2 \, \lvert g \rvert^{-2\alpha q} e^{-\psi} \, d\lambda \le \frac{\alpha}{\alpha - 1} \int_\Omega \lvert f \rvert^2 \, \lvert g \rvert^{-2\alpha q - 2} e^{-\psi} \, d\lambda . $$ {#eq:lvpb-skoda}

$g_j$'lerin ortak sıfırı yoksa uygun bir $\psi$, her $f$ için sağ tarafı sonlu yapar. Demek ki her $f$ bu biçimdedir. @exr:lvpb-two-functions ve @exr:lvpb-more-functions bu durumu bu bölümün yöntemleriyle ispatlar. $m = 2$ için @exr:lvpb-division, @eq:lvpb-skoda sınırını da ispatlar.

::: check chk:lvpb-limits
1. $\sum_k 2^{-k^2} z^{2^k}$'nin kapalı birim disk üzerinde her mertebeden sürekli türevi neden vardır?
2. @cor:lvpb-union sonucunun ispatının hangi adımının karmaşık bir manifold üzerinde anlamı yoktur?
3. @eq:lvpb-skoda içinde $m = 1$ olsun. Teorem ne söyler?
:::

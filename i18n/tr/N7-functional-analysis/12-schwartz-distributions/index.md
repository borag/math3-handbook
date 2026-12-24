---
title: "Yerel dışbükey uzaylar ve distribüsyonlar"
source: content/N7-functional-analysis/12-schwartz-distributions/index.md
source_hash: "4a1d3320"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f(x) = \frac12 |x|$ fonksiyonunun $0$'da bir köşesi vardır. Türevi $0$'ın solunda $-\frac12$, sağında $\frac12$'dir ve ikinci türevi her $x \ne 0$ noktasında $0$'dır. Köşeyi, örneğin $f_\varepsilon(x) = \frac12 \sqrt{x^2 + \varepsilon^2}$ ile, yumuşatın. O zaman $f_\varepsilon''$, $0$'ın yakınında dar bir tümsektir ve integrali her $\varepsilon$ için $f_\varepsilon'(\infty) - f_\varepsilon'(-\infty) = 1$'dir. @fig:lcvx-opening içindeki resim üç fonksiyonu gösteriyor.

::: figure fig:lcvx-opening {fig=n7-lcvx-opening width=0.95}
Solda: $f(x) = \frac12 |x|$ ve $\varepsilon = 0.3$ için yumuşatılmış hâli $f_\varepsilon$. Ortada: türevler, $-\frac12$'den $\frac12$'ye bir basamak ve pürüzsüz bir rampa. Sağda: $\varepsilon = 0.3$ ve $0.1$ için $f_\varepsilon''$. Her tümseğin alanı $1$'dir ve $\varepsilon$ azaldıkça tümsek daralır ve yükselir.
:::

$\varepsilon \to 0$ iken tümseklerin fonksiyon olarak bir limiti yoktur. Pürüzsüz bir $\varphi$ fonksiyonu üzerindeki etkilerinin ise bir limiti vardır: $\int f_\varepsilon'' \varphi \, dx \to \varphi(0)$. Demek ki $f$'nin ikinci türevi $\varphi \mapsto \varphi(0)$ dönüşümü olmalıdır. Bir distribüsyon, pürüzsüz test fonksiyonları üzerinde sürekli bir doğrusal fonksiyoneldir ve her distribüsyonun her mertebeden türevi vardır.

Test fonksiyonları uzayının, yakınsamasını veren bir normu yoktur. Bu yüzden bölüm önce topolojisi bir yarı norm ailesinden gelen uzayları inceler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yerel dışbükey uzaylar arasındaki bir doğrusal dönüşümün sürekli olup olmadığına yarı normlar arasındaki bir eşitsizlikle karar vermek;
- sayılabilir bir yarı norm ailesi olan bir uzayın metrik olduğunu göstermek ve Fréchet uzaylarını tanımak;
- test fonksiyonları ve yumuşatıcılar kurmak ve fonksiyonlara kompakt destekli pürüzsüz fonksiyonlarla yaklaşmak;
- bir distribüsyonun türevini almak, sıçramaları ve köşeleri olan fonksiyonların türevlerini hesaplamak ve distribüsyonların limitlerini bulmak;
- düzlemde ve uzayda Laplace operatörünün temel çözümünü hesaplamak ve $\Delta u = f$ denklemini çözmek;
- test fonksiyonları uzayının neden yakınsamasını veren bir normu olmadığını söylemek.

## Ön koşullar

Bu kitaptan Bölüm 1-5, özellikle ayırmayla birlikte Hahn-Banach teoremi (@thm:hahn-complex, @lem:hahn-point-open) ve açık dönüşüm teoremi (@thm:omap-open-mapping) gerekir. Bir örnek Bölüm 7'deki zayıf topolojiyi ve zayıf-yıldız topolojisini (@def:wtop-weak, @def:wtop-weak-star), bir alıştırma da Bölüm 6'daki $L^1$'in dualini (@thm:refl-l1-dual) kullanır. N6'dan baskın yakınsaklık (@thm:mct-dominated, @thm:mct-parameter-derivative), yumuşatıcılar (@prop:lsp-mollify) ve Radon ölçüleri (@def:rmk-radon) gerekir. N2'den Taylor formülüyle birlikte çoklu indisler (@thm:taylor-higher-order-rn) ile Green ve Gauss teoremleri (@thm:green-general, @thm:gauss-general) gerekir. N3'ten Baire kategori teoremi (@thm:baire-category), G1'den ise kompakt yakınsama topolojisi (@def:fsp-compact-convergence) gerekir. Kısım 12.8, N5'i kullanır.

Skalerler karmaşıktır. $\Omega$, $\mathbb{R}^n$'nin boş olmayan açık bir alt kümesidir ve $|x|$ Öklid normudur. Bir $\alpha = (\alpha_1, \dots, \alpha_n)$ çoklu indisi için, N2'deki gibi, $|\alpha| = \alpha_1 + \dots + \alpha_n$, $\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$, $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ ve $\alpha! = \alpha_1! \cdots \alpha_n!$'dir. Bir distribüsyon $u$ ile, bir test fonksiyonu $\varphi$, $\chi$ ya da $\theta$ ile, bir diferansiyel operatör $L$ ile ve bir temel çözüm $E$ ile gösterilir.
